# SecureBank gRPC Contracts Reference

Per-message and per-RPC documentation for every `.proto` in this module. The `.proto`
files (under `proto/` and `src/main/proto/`) remain the authoritative source; this
document is the prose companion.

All files are `proto3`. Generated Java lands under `com.securebank.contracts.<area>.v1`
with `java_multiple_files = true` (one top-level class per message/service).

---

## common.proto — `securebank.common.v1`

Shared types reused by every service so the wire format stays consistent.

### `Money`
The platform-wide monetary type. SecureBank never uses floating point for money.

| Field | Type | Meaning |
|---|---|---|
| `currency` | `string` | ISO-4217 code, e.g. `"INR"`, `"USD"`. |
| `units` | `int64` | Whole currency units (e.g. rupees). |
| `nanos` | `int32` | Fractional units in nanos (10⁻⁹). `1.25` → `units=1, nanos=250000000`. |

Services convert to `java.math.BigDecimal` at scale 4. See README "Money wire-format
convention" for the exact conversion code.

### `PageRequest`
Standard pagination request reused by list-style RPCs.

| Field | Type | Meaning |
|---|---|---|
| `page` | `int32` | Zero-/one-based page index (service convention). |
| `size` | `int32` | Page size. |

---

## auth.proto — `securebank.auth.v1`

`auth-service` is the identity authority. It issues JWTs over REST (for browsers via the
gateway) and exposes these RPCs so other services and the gateway can verify a token and
look up users **without** re-implementing JWT parsing or sharing the signing key — the
"trusted internal authority" pattern: validate centrally, propagate a small trusted
claims object.

### service `AuthService`

| RPC | Request → Response | Purpose |
|---|---|---|
| `ValidateToken` | `TokenRequest` → `TokenClaims` | Called by the gateway on every authenticated request; returns decoded, verified claims so the gateway can set `X-User-Id` / `X-Roles` downstream. |
| `GetUser` | `UserIdRequest` → `UserInfo` | Look up basic user info by id (for services that only store a user id). |

### Messages

**`TokenRequest`** — `access_token` (`string`): the JWT to verify.

**`TokenClaims`** — verified result of a token. `valid=false` means expired/forged and
callers **must** reject the request.

| Field | Type | Meaning |
|---|---|---|
| `valid` | `bool` | Whether the token is valid. |
| `user_id` | `string` | Subject user id. |
| `username` | `string` | Username. |
| `roles` | `repeated string` | Granted roles. |
| `preferred_locale` | `string` | `en` \| `hi` \| `mr`. |

**`UserIdRequest`** — `user_id` (`string`).

**`UserInfo`** — `user_id`, `username`, `email` (`string`), `roles`
(`repeated string`), `enabled` (`bool`).

---

## account.proto — `securebank.account.v1`

`account-service` owns balances and is the **only** service permitted to mutate one. It
does so inside `Debit`/`Credit` under a pessimistic row lock + `@Version` optimistic lock
+ a Redis distributed lock. `transaction-service` orchestrates transfers by calling these
RPCs; it never touches the accounts table directly (database-per-service).

### service `AccountService`

| RPC | Request → Response | Purpose |
|---|---|---|
| `GetAccount` | `AccountIdRequest` → `Account` | Fetch one account. |
| `ListAccounts` | `CustomerIdRequest` → `AccountList` | All accounts for a customer. |
| `OpenAccount` | `OpenAccountRequest` → `Account` | Open a new account. |
| `Debit` | `BalanceChangeRequest` → `BalanceChangeResult` | Locked, idempotent balance decrease. |
| `Credit` | `BalanceChangeRequest` → `BalanceChangeResult` | Locked, idempotent balance increase. |

`Debit`/`Credit` are idempotent on `transaction_ref` so a retry by transaction-service
does not double-apply (idempotency-key pattern).

### Messages

**`AccountIdRequest`** — `account_id` (`string`).
**`CustomerIdRequest`** — `customer_id` (`string`).

**`OpenAccountRequest`**

| Field | Type | Meaning |
|---|---|---|
| `customer_id` | `string` | Owning customer. |
| `type` | `string` | `SAVINGS` \| `CURRENT` \| `FIXED_DEPOSIT`. |
| `currency` | `string` | ISO-4217 currency. |

**`Account`**

| Field | Type | Meaning |
|---|---|---|
| `account_id` | `string` | Internal id. |
| `account_number` | `string` | Human-facing account number. |
| `customer_id` | `string` | Owner. |
| `type` | `string` | Account type. |
| `balance` | `common.v1.Money` | Current balance. |
| `status` | `string` | `ACTIVE` \| `FROZEN` \| `CLOSED`. |

**`AccountList`** — `accounts` (`repeated Account`).

**`BalanceChangeRequest`**

| Field | Type | Meaning |
|---|---|---|
| `account_id` | `string` | Target account. |
| `amount` | `common.v1.Money` | Amount to debit/credit. |
| `transaction_ref` | `string` | Idempotency key. |
| `description` | `string` | Free-text description. |

**`BalanceChangeResult`**

| Field | Type | Meaning |
|---|---|---|
| `applied` | `bool` | Whether the change was applied. |
| `new_balance` | `common.v1.Money` | Balance after the change. |
| `reason` | `string` | e.g. `INSUFFICIENT_FUNDS` when `applied=false`. |

---

## transaction.proto — `securebank.transaction.v1`

`transaction-service` is the **saga orchestrator** for money movement. A `Transfer`:

1. Scores the transfer via `FraudService.Score` (gRPC).
2. Debits the source via `AccountService.Debit` (locked + idempotent).
3. Credits the destination via `AccountService.Credit`.
4. If the credit fails, compensates by crediting the source back (saga compensation).
5. Writes its own double-entry ledger rows and publishes `TransactionCompleted` to Kafka.

It exposes `Transfer` both as REST (via the gateway) and as this gRPC RPC.

### service `TransactionService`

| RPC | Request → Response | Purpose |
|---|---|---|
| `Transfer` | `TransferRequest` → `TransferResult` | Execute a transfer saga. |
| `GetTransaction` | `TxRefRequest` → `Transaction` | Fetch a transaction by reference. |

### Messages

**`TransferRequest`**

| Field | Type | Meaning |
|---|---|---|
| `from_account_id` | `string` | Source account. |
| `to_account_id` | `string` | Destination account. |
| `amount` | `common.v1.Money` | Transfer amount. |
| `description` | `string` | Free-text description. |
| `initiated_by` | `string` | User id from the trusted gateway header. |

**`TransferResult`**

| Field | Type | Meaning |
|---|---|---|
| `reference` | `string` | Transaction reference. |
| `status` | `string` | `COMPLETED` \| `REJECTED` \| `FAILED`. |
| `reason` | `string` | Failure/rejection reason. |
| `fraud_score` | `double` | Score from fraud-service. |
| `source_balance_after` | `common.v1.Money` | Source balance after the transfer. |

**`TxRefRequest`** — `reference` (`string`).

**`Transaction`**

| Field | Type | Meaning |
|---|---|---|
| `reference` | `string` | Transaction reference. |
| `from_account_id` | `string` | Source. |
| `to_account_id` | `string` | Destination. |
| `amount` | `common.v1.Money` | Amount. |
| `status` | `string` | Current status. |
| `created_at` | `string` | ISO-8601 timestamp. |

---

## fraud.proto — `securebank.fraud.v1`

`fraud-service` is the AI brain. It scores transactions (Strategy pattern: rule-based +
statistical), answers "Ask SecureBank" assistant queries, and produces spending
insights. The LLM call is wrapped in a circuit breaker and degrades to a deterministic
provider when no API key is configured. `transaction-service` calls `Score` synchronously
during a transfer; the gateway routes `/assistant` and `/insights` here.

### service `FraudService`

| RPC | Request → Response | Purpose |
|---|---|---|
| `Score` | `ScoreRequest` → `ScoreResult` | Risk-score a transfer. |
| `Ask` | `AskRequest` → `AskReply` | Natural-language assistant query. |
| `Insights` | `InsightsRequest` → `InsightsReply` | Localized spending insights. |

### Messages

**`ScoreRequest`** — `from_account_id`, `to_account_id` (`string`),
`amount` (`common.v1.Money`), `customer_id` (`string`).

**`ScoreResult`**

| Field | Type | Meaning |
|---|---|---|
| `score` | `double` | `0.0` (safe) … `1.0` (fraud). |
| `decision` | `string` | `ALLOW` \| `REVIEW` \| `BLOCK`. |
| `reasons` | `repeated string` | Explanations. |

**`AskRequest`** — `user_id` (`string`), `question` (`string`), `locale`
(`string`, `en`\|`hi`\|`mr`).

**`AskReply`** — `answer` (`string`), `from_llm` (`bool`; `false` ⇒ deterministic
fallback was used).

**`InsightsRequest`** — `customer_id` (`string`), `locale` (`string`).

**`CategorySpend`** — `category` (`string`), `total` (`common.v1.Money`).

**`InsightsReply`** — `breakdown` (`repeated CategorySpend`), `summary` (`string`,
natural-language, localized).
