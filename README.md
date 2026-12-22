# till

[![CI](https://github.com/jason-te-sde/till/actions/workflows/ci.yml/badge.svg)](https://github.com/jason-te-sde/till/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

till is a full-stack game store built on an inventory ledger that cannot oversell. A React storefront and a Spring Boot backend sell games through a separate ledger service that holds stock until a deadline, answers retries once, and publishes every change to Kafka.

![The till storefront: a featured-game carousel, the store's promises and the first shelf of games on sale](docs/images/storefront.jpg)

The store cannot move stock itself. It asks the ledger for a hold over HTTP with an ordinary client token, so a bug in the shop can refuse a checkout but cannot sell a copy twice. The ledger's rules are a pure function with no I/O and no clock. Its output (the stock change, the reservation, the events and the idempotency record) is written in one transaction, and PostgreSQL constraints refuse an impossible row whatever the code does.

## Features

- Storefront and operator console in React 19 and TypeScript: search with facets, a cart that survives sign-in, checkout with a 15-minute hold, order history, live stock.
- Holds with a deadline, all or nothing across SKUs, then commit, release or expiry. A hold past its deadline is expired whether or not a sweeper has run.
- Idempotency keys from the button to the database, so a retried checkout or payment is answered once.
- Concurrent commands decided together against one snapshot and written in one statement; a busy SKU's stock is split across up to 64 rows.
- A transactional outbox to a three-broker Kafka cluster, read through an idempotent inbox.
- OpenID Connect with PKCE, run on the server (Keycloak locally, Amazon Cognito on AWS). The browser holds only an HttpOnly session cookie.
- A deterministic simulator of crashes, lost answers and clock jumps, and planted flaws the test suite must catch.
- Docker Compose for the whole stack; Terraform and one script for AWS (ECS Fargate, Aurora, ElastiCache, Cognito, CloudFront).

## Quick start

With Docker running:

```bash
docker compose up -d --wait
open http://localhost:8080
```

| Account    | Password   | Can                                          |
| ---------- | ---------- | -------------------------------------------- |
| `player`   | `player`   | shop, check out, see its orders              |
| `operator` | `operator` | the same, and the operator console at `/ops` |

These demonstration accounts come from [`docker/keycloak/till-realm.json`](docker/keycloak/till-realm.json). The ledger also has a CLI, `tillctl`; `docker compose run --rm tillctl <command>` runs it against the stack's ledger:

```console
$ tillctl adjust widget 100
widget                   onHand=100      reserved=0        available=100

$ tillctl reserve widget:2 --key=checkout-8123
cf1acbe9-547c-44fb-b091-446707131095  expires 2026-09-11T07:37:48.612585Z  widgetx2

$ tillctl reserve widget:2 --key=checkout-8123      # a retry: the same hold, not a second one
cf1acbe9-547c-44fb-b091-446707131095  expires 2026-09-11T07:37:48.612585Z  widgetx2

$ tillctl stock widget
widget                   onHand=100      reserved=2        available=98
```

The full tour of the store and the CLI is in [docs/overview.md](docs/overview.md#a-tour). Building from source needs JDK 21+ and Maven 3.9+, and Node 24+ for the storefront; see [CONTRIBUTING.md](CONTRIBUTING.md).

## Use it as a library

`till-core` holds the rules, the storage port and an in-memory ledger. Its one runtime dependency is `slf4j-api`.

```xml
<dependency>
  <groupId>io.github.jason-te-sde</groupId>
  <artifactId>till-core</artifactId>
  <version>0.1.0</version>
</dependency>
```

```java
Till till = Till.on(new InMemoryLedger());          // or new JdbcLedger(dataSource)
till.adjust(IdempotencyKey.of("delivery-41"), Sku.of("widget"), 100);

Outcome outcome = till.reserve(
        IdempotencyKey.of("checkout-8123"),
        ReservationId.random(),
        List.of(Line.of("widget", 2)),
        Duration.ofMinutes(15));
```

The modules are not on Maven Central yet. `mvn install` puts them in your local repository, and each release has the runnable jars attached.

## Performance

The load test ran on AWS against a protocol written before the first run: 8,000 concurrent shoppers, each with its own session, browsing, searching, signing in and checking out through the edge.

| Run of 7 October 2026 | Result | Target        |
| --------------------- | ------ | ------------- |
| Requests per second   | 3,498  | 3,000 or more |
| p99, every request    | 134 ms | under 1 s     |
| Unexpected responses  | 0.04%  | under 0.1%    |

ECS Fargate, both services on Aurora PostgreSQL at 4 ACU, three Kafka brokers. The first run on AWS had a p99 of 20.8 s and 41.5% unexpected responses. All 18 runs, and what changed after each, are in [docs/load-test.md](docs/load-test.md). Laptop benchmarks (contention, the simulator, the 10,000-seed soak) are in [docs/benchmarks.md](docs/benchmarks.md).

## Modules

| Module         | What it is                                                                |
| -------------- | ------------------------------------------------------------------------- |
| `till-core`    | the rules as a pure function, the storage port, an in-memory ledger       |
| `till-jdbc`    | PostgreSQL: optimistic concurrency and a transactional outbox             |
| `till-testkit` | the simulator and the invariants, usable against a `Ledger` of your own   |
| `till-client`  | an HTTP client and `tillctl`                                              |
| `till-kafka`   | publishes the outbox to Kafka with plain `kafka-clients`                  |
| `till-rds-iam` | signs in to Aurora PostgreSQL with a short-lived IAM token                |
| `till-server`  | the ledger service, the only thing that may decide a sale                 |
| `till-store`   | the game store's backend: catalogue, search, orders, sign-in              |
| `till-web`     | the storefront and operator console                                       |

## Documentation

- [Overview](docs/overview.md): a tour, what is implemented, the stack
- [Architecture](docs/architecture.md): the system, the kernel, the store and the edge, and where to start reading the code
- [Testing](docs/testing.md) and [bugs found](docs/bugs.md), with what caught each
- [Operations](docs/operations.md): settings, sign-in, alerting, retention, backup, a symptom-to-cause table
- [Load test](docs/load-test.md) and [benchmarks](docs/benchmarks.md)
- [AWS deployment](infra/README.md): Terraform and the script that starts, checks and stops it
- [Design records](docs/design/), [Contributing](CONTRIBUTING.md), [Security](SECURITY.md), [Changelog](CHANGELOG.md), [Releasing](RELEASING.md)

## Limitations

- Payment is simulated: paying commits the hold. There is no shipping, tax or multi-currency.
- Sign-in through Cognito has been checked only up to Cognito accepting the store's redirect. The load test signs its shoppers in through a stand-in provider.
- The AWS result was measured with both Aurora clusters at their 4 ACU ceiling, the most the free plan allows. It is this deployment's limit, not a load with room to spare.
- Deployment is a script run by hand, not a pipeline.

## License

MIT. See [LICENSE](LICENSE).
