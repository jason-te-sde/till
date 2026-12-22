# Overview

What till is, what it does for a customer and an operator, and a tour of the running stack. The [README](../README.md) is the short version.

till is a complete store you can run with one command, built the way a store that takes real money
would have to be:

- **A customer** browses thirty-two games with full-text search, facets and sorting; signs in through
  an identity provider; places an order that holds the copies for fifteen minutes behind a live
  countdown; pays; and finds it in their order history. Payment is simulated. Nothing else is.
- **An operator** — a member of the identity provider's `admins` group — watches the ledger live: the
  stock, the holds against it (including the ones past their deadline that nothing has written off
  yet), and the event outbox, and restocks a game with a click. The storefront hears about it through
  Kafka within seconds.
- **Underneath, one service decides every sale.** The store asks it for a hold with an ordinary client
  token and cannot move stock any other way — so a bug anywhere in the storefront can cost a customer
  a refused checkout, and cannot oversell.

<table>
<tr>
<td width="33%"><img src="images/game-page.jpg" alt="A game's page: cover art, price with its discount, live stock, quantity and Add to cart"></td>
<td width="33%"><img src="images/checkout-hold.jpg" alt="Checkout: the order is held, with a fifteen-minute countdown and a Pay button"></td>
<td width="33%"><img src="images/operator-console.jpg" alt="The operator console: games stocked, units on hand and held, the outbox backlog, and a stock table with an available/reserved split"></td>
</tr>
<tr>
<td align="center">A game's page, with stock streamed from the ledger</td>
<td align="center">Checkout: the copies are held while you pay</td>
<td align="center">The operator console: the ledger, live</td>
</tr>
</table>

## Highlights

- **It cannot oversell, by construction.** One service decides every sale, and the storefront reaches
  it the way any client would — an HTTP call with an ordinary token, no shortcut — so a bug anywhere in
  the shop can cost a customer a refused checkout and never an oversold copy. The rules themselves are
  a pure function: no Spring, no I/O, no threads, no clock. Below them, the database refuses an
  impossible row whatever the code does. Two hundred threads racing for twenty units sell exactly
  twenty.
- **p99 from 20.8 s to 134 ms, one measured bottleneck at a time.** The first run on AWS, at 8,000
  shoppers, got an unexpected answer to 41.5% of its requests. Every change after it was made
  because a measurement pointed there — the edge's connections, a Redis read cache that cut the
  average catalogue read from 398 ms to 34 ms, expired holds written off only when they are in the
  way, hot-SKU shards, request deadlines, one round trip per write, batching, and finally a database
  with room to breathe. [The runs, below](benchmarks.md#from-208-seconds-to-134-milliseconds).
- **Concurrent checkouts decided in one write.** A single worker takes whatever commands have queued,
  decides them in order against one snapshot, and writes the net change with one statement. In the
  contention benchmark that took checkouts from 1,009–1,307 a second to 4,022–4,260, and their p99
  from 1.17–1.32 s to 83–106 ms — and every caller still gets exactly the answer its command alone
  would have had, which an equivalence suite checks row for row against PostgreSQL.
  ([ADR 16](design/0016-batched-commands.md))
- **Seven-second stalls on an idle-looking database, root-caused.** After batching, the order p99 sat
  at the store's five-second deadline while the database reported nothing running. A watchdog on the
  batch worker caught it mid-stall: reading a reply off the socket for up to 7.6 s, while Database
  Insights sampled no active session and keepalives on other connections were answered. The 1 GB
  server was swapping. On Aurora the order p99 fell from 4.8 s to 295 ms and the load balancer saw no
  5xx at all. ([The write-up](load-test.md#6-and-7-october-commands-decided-together-and-a-server-that-swaps))
- **Tested like a distributed system.** A deterministic simulator plays a day of contention between
  eight callers — crashes, lost answers, clock jumps — as a function of one integer seed, so a bug
  found at seed 1 is still there at seed 1 tomorrow. The soak runs 10,000 seeds and 30 million
  invariant checks with zero violations; four plausible mistakes are planted on purpose and the suite
  is asserted to catch each; the simulator found a real bug on its first run. 753 tests, 89% line
  coverage on the Java, and [38 bugs written up](bugs.md) with what caught
  each one.
- **A retry is safe from the button to the database.** One idempotency key per checkout attempt and
  cart, one per payment, namespaced per customer before it reaches the ledger and replayed by it —
  each asserted on the wire. Every stock change commits in the same transaction as its event, a
  transactional outbox, which goes to a three-broker Kafka cluster keyed by entity and lands in an
  inbox, so a redelivery moves nothing.
- **The browser never holds a token.** Sign-in is OpenID Connect with PKCE, run on the server; the
  tokens stay in a Redis session and the browser holds a cookie no script can read. PKCE, nonces,
  forged tokens, login CSRF, session fixation and open redirects are each tested against an
  in-process identity provider, and the whole round trip again in a browser against Keycloak.
- **One command to run it, one script to deploy it.** `docker compose up` starts the whole platform
  with health checks. `scripts/aws.sh up` builds the images, applies the Terraform — ECS Fargate,
  Aurora or RDS, ElastiCache, Cognito, CloudFront — checks what it deployed, and schedules every
  service to stop three hours later in case nobody runs `down`. The [operations guide](operations.md) is
  written for three in the morning.

## Why a ledger

Almost every e-commerce backend writes the checkout path like this:

```sql
update stock set quantity = quantity - ? where sku = ? and quantity >= ?
```

It does not oversell, and it is still wrong. It has nowhere to put the fifteen minutes between "I
want this" and "I have paid for this", so either the stock goes when the customer clicks — and comes
back by hand if they do not pay — or it goes when they pay, and two customers can both reach that
point. Add a retried request on a flaky mobile network and one of them is charged once and shipped
twice.

till is that path done properly — a hold with a deadline, an idempotency key that means a retry is a
retry, an audit log that cannot disagree with the balance — with a store built on top of it the way
it would be in production. The rules are one function that never reads a clock — time arrives as an
argument — and returns every row a command changes, the events that describe them and the caller's
answer, which the database then writes together or not at all.

## A tour

```bash
docker compose up -d --wait
open http://localhost:8080
```

| Account | Password | What it can do |
| --- | --- | --- |
| `player` | `player` | shop: browse, check out, see its orders |
| `operator` | `operator` | the same, and the operator console at `/ops` |

Demonstration accounts, from [`docker/keycloak/till-realm.json`](../docker/keycloak/till-realm.json).
New accounts can be registered from the sign-in page; Keycloak's own console is at
`http://localhost:8180` (`admin` / `admin`).

A tour:

1. **Add a game or two and check out.** You are sent to sign in and brought straight back to checkout,
   with the cart intact — it lives in the browser, not the session.
2. **Place the order.** The copies are held, and the countdown is the ledger's deadline. The game's
   availability drops for everybody else.
3. **Pay**, and the order is in your history. Or let the timer run out, and the copies go back on sale.
4. **Sign in as `operator` in a private window, open `/ops` and restock a game.** Its page catches up
   within seconds: ledger → outbox → Kafka → the store's projection.

The ledger also stands on its own, with its own CLI — this transcript is copied from a real run, not
written by hand:

```console
$ tillctl adjust widget 100
widget                   onHand=100      reserved=0        available=100

$ tillctl reserve widget:2 --key=checkout-8123
cf1acbe9-547c-44fb-b091-446707131095  expires 2026-09-11T07:37:48.612585Z  widgetx2

$ tillctl stock widget
widget                   onHand=100      reserved=2        available=98     # on-hand has not moved

# the same key again, from a client that never saw the answer
$ tillctl reserve widget:2 --key=checkout-8123
cf1acbe9-547c-44fb-b091-446707131095  expires 2026-09-11T07:37:48.612585Z  widgetx2

$ tillctl stock widget
widget                   onHand=100      reserved=2        available=98     # two units held, not four

$ tillctl commit cf1acbe9-547c-44fb-b091-446707131095
committed cf1acbe9-547c-44fb-b091-446707131095 at 2026-09-11T07:23:33.035481Z

$ tillctl stock widget
widget                   onHand=98       reserved=0        available=98     # now it has

$ tillctl reserve widget:500
409 INSUFFICIENT_STOCK: not enough stock for widget (wanted 500, have 98)
  widget                   wanted 500, have 98

$ tillctl reserve widget:1 --ttl=1 --key=abandoned
75dc0fa9-9541-4b98-9939-845a4dd6aeab  expires 2026-09-11T07:23:35.597144Z  widgetx1

$ tillctl get 75dc0fa9-9541-4b98-9939-845a4dd6aeab
75dc0fa9-...  EXPIRED (stored HELD)  created ...  expires 2026-09-11T07:23:35.597144Z  widgetx1

$ tillctl commit 75dc0fa9-9541-4b98-9939-845a4dd6aeab
410 RESERVATION_EXPIRED: reservation 75dc0fa9-... expired at 2026-09-11T07:23:35.597144Z
```

That `EXPIRED (stored HELD)` is the design in one line. The row still says the hold is live because
no background job has been round yet, and it makes no difference: the deadline decides, so the answer
never depends on whether a sweeper happened to run. `scripts/demo.sh` walks through all of it.

`docker compose run --rm tillctl <command>` runs it against the stack's ledger. Without containers, the
ledger needs only a PostgreSQL you already have:

```bash
mvn package -DskipTests
java -jar till-server/target/till-server-0.1.0.jar \
    --server.address=127.0.0.1 \
    --spring.datasource.url=jdbc:postgresql://localhost:5432/till
```

Docker runs the whole platform. Building needs JDK 21+ and Maven 3.9+, and Node 24+ only to work on
the storefront — [`CONTRIBUTING.md`](../CONTRIBUTING.md) has the development loop.

**Before putting it anywhere real:** the ledger refuses to listen on a non-loopback address without a
token, unless `--till.insecure=true` is passed, and the store refuses to start without an identity
provider. [`docs/operations.md`](operations.md) covers the settings — Cognito included — what to
alert on, retention, sizing, backup, and a symptom-to-cause table.

## What is implemented

**The store**

| | Notes |
| --- | --- |
| A storefront | home with a featured carousel and shelves; browse with search, filters, sort and pages, all in the URL; a page per game; a cart that survives reloads and the sign-in round trip; a two-step checkout with a visible hold; order history. Dark and light, responsive, keyboard- and screen-reader-friendly |
| Cover art | an SVG scene per game from twelve motifs, seeded by the SKU — thirty-two distinct covers, and no image the project does not own |
| Search | PostgreSQL full text over weighted fields with a GIN index, plus prefix matching on titles; facets that count each genre under every other filter |
| Orders | placed by holding stock in the ledger, priced on the server from the catalogue, paid and cancelled through commit and release, and reconciled from the event stream so a lost response still ends up paid |
| Sign-in | OpenID Connect code flow with PKCE on the server; tokens in Redis sessions; an `HttpOnly` `SameSite=Lax` cookie; CSRF by double submit; Cognito's groups claim turned into roles |
| The operator console | stock with an available/reserved split, holds with their effective state, the outbox backlog, and stock adjustment — behind `/api/ops`, for the admin group only, enforced on the server |
| Best sellers | a daily roll-up of the ledger's commit events, by the ledger's clock, in UTC, kept in a table partitioned by month so a seven-day read touches one or two partitions and a retired month is a dropped table |
| An edge | nginx: the only public entry point; long-lived caching for hashed assets; a Content-Security-Policy with no inline script; rate limits answered as problems; a five-second catalogue microcache whose staleness the store bounds |
| One error shape | every failure is an RFC 9457 problem with a `code` — the ledger's refusals with their shortfalls, validation with every bad field, the security layer's, the framework's, and a bug's |
| Typed end to end | the storefront's TypeScript is generated from `openapi/store.json`, which the store's own test regenerates and fails on when it goes stale |

**The ledger**

| | Notes |
| --- | --- |
| Holds with a deadline | all-or-nothing across SKUs, with every shortfall reported rather than the first |
| Commit, release, expire | committing lowers on-hand and reserved; releasing and expiring lower only reserved |
| Deadlines over stored state | a hold past its deadline is expired whether or not anything wrote that down, so the sweeper is an optimisation and never a requirement |
| Reclaim on demand | a command that would be short of stock writes off the expired holds standing in its way, scoped to its SKUs, and decides again; one with stock to spare leaves them to the sweeper |
| Idempotency | keyed by the caller, with a fingerprint that ignores the server-minted id and the line order |
| Optimistic concurrency | a version per row, no locks, no backoff, bounded attempts |
| Commands decided together | one worker takes whatever has queued, up to 64 commands, decides them in order against one snapshot and writes the net change in one call, every row checked against the version it read; each caller gets the answer its command alone would have had, and a full queue is answered 503 at once |
| Hot-SKU shards | a busy SKU's stock split across up to 64 rows, so two holds on it contend only in the same row; answers stay the SKU's, and a hold is refused only when the whole SKU is short. Sixteen rows: 7% of decisions conflicting where one row had 54% |
| Transactional outbox | events in the same transaction as the change, delivered at least once, with stable deduplication keys; drained until caught up, by one ledger instance at a time under an advisory lock, so they leave in order and are not sent twice by design |
| Kafka, and an idempotent reader | `acks=all` with producer idempotence, records keyed by entity so one reservation's lifecycle stays ordered, a topic the ledger declares with twelve partitions so every store's consumer has some to read, and an inbox on the consumer so a redelivery moves nothing |
| Oversell impossible at the database | `check (reserved >= 0 and on_hand >= 0 and reserved <= on_hand)` |
| Two bearer tokens | separate, because ejecting stock is not the same privilege as holding it |
| Secure by default | refuses to listen on a non-loopback address with no token, unless `--till.insecure` |
| Prometheus, OpenAPI, probes | metrics tagged by outcome rather than by status code; readiness and liveness answer different questions; latency published as a histogram so a quantile across instances is a real one |
| Retention that runs itself | three growing tables pruned on a schedule, in bounded batches, with the dangerous window defaulted long and the safe ones defaulted to *keep forever* |
| A request id on everything | `X-Request-Id` in, out, in every log line, and in the body of every error |

Not implemented, on purpose: real payment (paying commits the hold; no card, no money), shipping,
reviews, multi-currency and tax; and in the ledger, multi-tenancy, partial fulfilment, backorders,
reserving a specific unit, scheduled availability, read replicas, and any database but PostgreSQL.
[`docs/design/0005-scope.md`](design/0005-scope.md) gives the reasoning and
[`SECURITY.md`](../SECURITY.md) states what the project does and does not defend against.

**Not done yet, and said so.** The platform runs locally, in CI and on AWS:
[`infra/`](../infra/README.md) is the deployment — Terraform, and a script that checks what it
deployed. A sign-in through Cognito has not yet been completed end to end, only up to Cognito
accepting the store's redirect; the load test signs its shoppers in through a stand-in provider of
its own. The load test met every target on 7 October 2026, with both databases on Aurora at their
4 ACU ceiling — all the free plan allows — so that is the most this deployment holds, not a load it
carries with room to spare. Deployment is a script run by hand rather than a pipeline, and the
libraries are not on Maven Central yet ([why](../README.md#use-it-as-a-library)).

## Built with

| Layer | Technology |
| --- | --- |
| **Storefront** | React 19, TypeScript, Redux Toolkit, React Router, Tailwind CSS 4, Vite — with its API types generated from the store's OpenAPI contract |
| **Services** | Java 21, Spring Boot 4, Spring Security (OpenID Connect with PKCE), Spring Session, Flyway, Micrometer and Prometheus |
| **Data** | PostgreSQL 17 — full-text search, monthly partitions, PL/pgSQL; Aurora PostgreSQL with IAM authentication; Redis, and Valkey on AWS |
| **Events** | Apache Kafka, three brokers and twelve partitions, fed by a transactional outbox and read through an idempotent inbox |
| **Edge and identity** | nginx with a Content-Security-Policy, rate limits and a microcache; Keycloak locally, Amazon Cognito on AWS |
| **Infrastructure** | Docker Compose; Terraform on AWS — ECS Fargate, CloudFront in front of an internal load balancer, ElastiCache, ECR, EventBridge Scheduler |
| **Testing** | JUnit, Testcontainers, a deterministic simulator, Vitest, Testing Library, MSW, Playwright, k6, JaCoCo, GitHub Actions |

## Layout

```
till-core       the rules: a pure function, the storage port, an in-memory ledger
till-jdbc       PostgreSQL: optimistic concurrency, a transactional outbox, the schema
till-testkit    a deterministic simulator, the invariants, and the flaws it is proven to catch
till-client     an HTTP client and tillctl, with no serialisation dependency
till-kafka      the outbox to Kafka: plain kafka-clients, no Spring, keyed by entity
till-rds-iam    IAM-token sign-in to Aurora: a pgjdbc authentication plugin
till-server     the ledger service: REST, OpenAPI, metrics, the batcher, the sweeper, the outbox publisher
till-store      the store: catalogue, search, orders, sign-in, the operator API
till-web        the storefront and operator console: React, Redux Toolkit, Vite
till-loadtest   the load test: a k6 scenario, a stand-in OpenID provider, and every run's results
openapi/        the two services' published contracts, kept current by their own tests
docker/         the edge's nginx configuration, the Keycloak realm, database initialisation
infra/          the AWS deployment: Terraform for ECS Fargate, the databases, the cache, Cognito, CloudFront
scripts/        aws.sh, which builds, starts, checks, load-tests and stops it; the demo; the build on every JDK
```
