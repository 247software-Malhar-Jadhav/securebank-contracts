# securebank-contracts

The **canonical gRPC / Protobuf contracts** for the SecureBank microservices platform.

This module is the single source of truth for the synchronous (gRPC) wire format
between SecureBank services. It contains no application logic — only `.proto`
definitions and the Maven build that compiles them into Java message classes and gRPC
service stubs, packaged as a reusable jar (`com.securebank:securebank-contracts`).

> Synchronous inter-service calls use gRPC (contracts here). Asynchronous eventing uses
> Kafka / RabbitMQ and is **not** modelled in this module.

---

## What's in here

```
securebank-contracts/
├── proto/                     # Human-facing canonical source (read this first)
│   ├── common.proto
│   ├── auth.proto
│   ├── account.proto
│   ├── transaction.proto
│   └── fraud.proto
├── src/main/proto/            # Build input — the copies protoc actually compiles
│   └── (same five files)
├── pom.xml                    # Maven build: protoc + grpc-java codegen → jar
├── docs/contracts.md          # Per-message / per-RPC documentation
├── .github/workflows/ci.yml   # CI: `mvn -B verify`
└── .gitignore
```

### Canonical source layout — why two copies of the protos?

The top-level `proto/` directory is the **human-facing source** that the platform spec
(`MICROSERVICES_SPEC.md`) and other repos reference by that path. The Maven plugin,
however, expects its inputs under a source root (`src/main/proto`). Rather than rely on
a symlink (which does not survive a Windows `git clone` or some CI checkouts), we keep
a **plain copy** in `src/main/proto/`. The two are kept identical; `proto/` is what you
edit and review, then copy into `src/main/proto/` (or re-run the copy below):

```bash
cp proto/*.proto src/main/proto/
```

`src/main/proto/` is the build's authority — `pom.xml` points `protoSourceRoot` there.

> Note: the `.proto` files use **flat imports** (`import "common.proto";`), so all five
> files must sit in the same directory. That is why `src/main/proto/` is flat rather
> than nested by package.

---

## The four services and their RPCs

Proto packages: `securebank.common.v1`, `securebank.auth.v1`, `securebank.account.v1`,
`securebank.transaction.v1`, `securebank.fraud.v1`.
Java packages: `com.securebank.contracts.<area>.v1`.

| Service | Proto | RPCs |
|---|---|---|
| **AuthService** | `auth.proto` | `ValidateToken(TokenRequest) → TokenClaims`, `GetUser(UserIdRequest) → UserInfo` |
| **AccountService** | `account.proto` | `GetAccount`, `ListAccounts(CustomerIdRequest) → AccountList`, `OpenAccount`, **`Debit`**, **`Credit`** (both `BalanceChangeRequest → BalanceChangeResult`) |
| **TransactionService** | `transaction.proto` | `Transfer(TransferRequest) → TransferResult`, `GetTransaction(TxRefRequest) → Transaction` |
| **FraudService** | `fraud.proto` | `Score(ScoreRequest) → ScoreResult`, `Ask(AskRequest) → AskReply`, `Insights(InsightsRequest) → InsightsReply` |

Key flows (see `docs/contracts.md` for full detail):

- The **gateway** calls `AuthService.ValidateToken` on every authenticated request and
  forwards `X-User-Id` / `X-Roles` to downstream services.
- **transaction-service** orchestrates a transfer as a saga: `FraudService.Score` →
  `AccountService.Debit` (source) → `AccountService.Credit` (destination), compensating
  with a reverse `Credit` if the destination credit fails.
- `Debit` / `Credit` are the **only** balance-mutating RPCs and are idempotent on
  `transaction_ref` (idempotency-key pattern), so a retry never double-applies.

---

## How the stubs are generated

The build uses three pinned, mutually-compatible pieces:

- **protoc** `3.25.5` — compiles `.proto` → protobuf-java message classes.
- **protoc-gen-grpc-java** `1.65.1` — emits the `*Grpc.java` service stubs.
- **protobuf-maven-plugin** `0.6.1` — orchestrates both, downloading the native
  binaries for the current OS.

`os-maven-plugin` (a build *extension*) detects the platform and exposes
`${os.detected.classifier}` (e.g. `linux-x86_64`) so the right native protoc binary is
fetched. Generated sources land in `target/generated-sources/protobuf/{java,grpc-java}`
and are compiled into the jar.

Pinned runtime versions (in `pom.xml`): protobuf-java `3.25.5`, grpc `1.65.1`,
javax.annotation-api `1.3.2` (needed for the `@Generated` annotation grpc-java emits).

Build the jar:

```bash
mvn -DskipTests package      # generates stubs + builds the jar into target/
mvn install                  # also installs it into your local ~/.m2 repo
```

> First run downloads protoc / grpc-java binaries from Maven Central; subsequent runs
> are cached. **Network is required for that first download.**

---

## How a service consumes the contracts

There are two supported approaches. **Pick one per service and note it in that repo.**

### Option A — depend on the published jar (recommended)

`mvn install` this module once, then add the dependency. The consuming service gets the
already-generated stubs on its classpath; it does **not** run protoc itself.

```bash
# in this repo, once:
mvn install
```

```xml
<!-- in the consuming service's pom.xml -->
<dependency>
  <groupId>com.securebank</groupId>
  <artifactId>securebank-contracts</artifactId>
  <version>1.0.0</version>
</dependency>
```

The consuming service still needs the gRPC *server*/*client* wiring — per the platform
spec that is `net.devh:grpc-spring-boot-starter` (server) and
`net.devh:grpc-client-spring-boot-starter` (client). Those bring the gRPC runtime; this
jar brings the generated stubs and the `protobuf-java` / `grpc-stub` / `grpc-protobuf`
APIs transitively.

**Pros:** one canonical build, no drift, no protoc in every service.
**Cons:** services share a release cadence; you must `install`/publish before consumers
can pick up a contract change.

### Option B — vendor the protos

Copy only the `.proto` files a service needs into that service's own `src/main/proto/`
and let it run `protobuf-maven-plugin` itself (same plugin config as here). Each service
then builds fully independently.

**Pros:** every repo builds with zero dependency on this module being published first.
**Cons:** the protos are duplicated; you must keep the vendored copies in sync with the
canonical ones here (this repo remains the source of truth).

The platform spec explicitly allows either; `securebank-contracts` is the canonical
source regardless of which a given service uses.

---

## Money wire-format convention

SecureBank **never** puts floating-point money on the wire or in a database. All
monetary amounts use the shared `Money` message from `common.proto`:

```proto
message Money {
  string currency = 1;  // ISO-4217, e.g. "INR", "USD"
  int64  units    = 2;  // whole currency units (e.g. rupees)
  int32  nanos    = 3;  // fractional units in nanos (10^-9)
}
```

- **units** = the whole-number part; **nanos** = the fractional part in billionths.
- Example: `1.25 INR` → `currency="INR", units=1, nanos=250000000`.
- Negative amounts: both `units` and `nanos` carry the sign consistently.

Services convert to/from `java.math.BigDecimal`:

```java
// Money -> BigDecimal (scale 4 per the platform convention)
BigDecimal amount = BigDecimal.valueOf(money.getUnits())
        .add(BigDecimal.valueOf(money.getNanos(), 9))   // nanos are 10^-9
        .setScale(4, RoundingMode.HALF_EVEN);

// BigDecimal -> Money
long units = amount.longValue();
int nanos  = amount.subtract(BigDecimal.valueOf(units))
        .movePointRight(9).intValueExact();
Money money = Money.newBuilder()
        .setCurrency("INR").setUnits(units).setNanos(nanos).build();
```

This mirrors Google's `google.type.Money` design and keeps every service's
interpretation of an amount identical.

---

## CI

`.github/workflows/ci.yml` runs `mvn -B verify` on push/PR. Because this module's value
is "the protos still generate valid stubs", a proto change that breaks codegen fails CI.
