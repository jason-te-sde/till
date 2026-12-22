# Benchmarks

The headline numbers, with the run or command behind each. The load-test protocol and every AWS run are in [load-test.md](load-test.md).

## From 20.8 seconds to 134 milliseconds

The targets were written down before the first run, in [the protocol](load-test.md): 8,000
concurrent shoppers, each its own customer with its own session — browsing, searching, signing in and
checking out through the edge — at 3,000 requests a second or more, with a p99 under a second and
fewer than 0.1% unexpected responses.

| Run | What changed | Requests/s | p99 | Errors |
| --- | --- | ---: | ---: | ---: |
| 30&nbsp;Sep | the first run: two tasks a service, one `db.t4g.micro` | 2,855 | 20.8&nbsp;s | 41.5% |
| 30&nbsp;Sep | the edge with an nginx configuration of its own, and twice the CPU | 2,497 | 21.1&nbsp;s | 4.6% |
| 1&nbsp;Oct | deadlines on the store's calls to the ledger, stock rows written first, twelve Kafka partitions | 3,177 | 5.0&nbsp;s | 4.5% |
| 2&nbsp;Oct | the store on a database server of its own | 3,312 | 5.0&nbsp;s | 1.6% |
| 6&nbsp;Oct | concurrent commands decided together and written in one call | 3,460 | 844&nbsp;ms | 0.17% |
| 7&nbsp;Oct | four ledger connections instead of sixteen | 3,473 | 404&nbsp;ms | 0.08% |
| 7&nbsp;Oct | each service on Aurora PostgreSQL, 4 ACU | **3,498** | **134&nbsp;ms** | **0.04%** |

Seven of eighteen runs; [all eighteen](load-test.md#results) link to their raw results, and each
has a section saying what it found and what changed because of it. The last run met every target,
with the order class's own p99 at 295 ms. It is also the most this deployment holds as it stands:
both Aurora clusters ran at their 4 ACU ceiling, which is all the free plan allows.

## Numbers

Measured on an Apple M-series laptop, PostgreSQL 17, JDK 21 and 25, except the rows that say AWS.
Every figure has the command or the run that produced it.

| | |
| --- | --- |
| On AWS, 8,000 shoppers | **3,498 requests/s**, a p99 of **134 ms**, **0.04%** unexpected — [the run](../till-loadtest/results/20261007T213235Z.json), and [the seventeen before it](load-test.md#results) |
| The catalogue's Redis cache, on AWS | the average catalogue read **397.67 ms → 34.42 ms**, 91% less, under the same load |
| Checkouts decided together | **4,022–4,260 checkouts/s** against 1,009–1,307 one at a time, p99 **83–106 ms** against 1.17–1.32 s, in `ContentionBenchmark` |
| The event stream, end to end | about **390 → 3,000 events/s** once the outbox drains and the topic has twelve partitions ([ADR 6](design/0006-outbox.md)) |
| Tests | **753** — 674 Java (one of them the soak, off by default), 74 storefront, 5 end-to-end against the whole stack |
| Coverage | **89.2% / 80.5%** lines / branches on the Java, **87.4% / 77.8%** on the storefront |
| `mvn verify`, whole reactor | **about a minute**, including the store's PostgreSQL, Redis and Kafka containers |
| Simulation throughput | **59,927 steps/s** (the soak below: 30,216,501 steps in 504 s), every shard of every SKU checked after every step |
| Soak | 10,000 seeds, **30,216,501 invariant checks**, 4,447,884 conflicts, 4,390,387 answers, **504s**, zero violations |
| Real threads, real PostgreSQL | 200 callers, 20 units, **exactly 20 sales** — and again with the SKU split eight ways |
| The whole stack, from `up` to healthy | **about 25 s** once the images are built |
| Sign in, hold, pay | **8 s** end to end in a real browser, including Keycloak's login page |
| Ledger to storefront | a restock shows in the catalogue within **about 6 s** — Kafka, the projection, and the five-second edge cache |
| Ledger start to ready | **2.0s** |
| Storefront bundle | 446 kB, **139 kB gzipped**, plus 4 kB for the operator console, loaded only by operators |
| Hand-written Java | 18,493 lines main, 17,495 lines test, the load test's own aside |
| Hand-written TypeScript | 6,003 lines source (918 of them painting cover art), 1,505 lines test, 272 lines CSS |
| SQL | 1,118 lines across thirteen migrations: the catalogue, and the functions that write a decision in one call |
| Runtime dependencies | `till-core`: **one**, `slf4j-api`. `till-web`: **five** — React, its DOM renderer, a router, Redux Toolkit and its React bindings |

```bash
mvn verify -Dcoverage                                       # Java tests and coverage
cd till-web && npm run check && npm run test:coverage       # the storefront
docker compose up -d --wait && (cd till-web && npm run e2e) # end to end
mvn test -pl till-testkit -Dtill.sim.seeds=10000 \
    -Dtest=SoakTest -Dsurefire.failIfNoSpecifiedTests=false  # soak
```

The soak number is the one worth reading. Thirty million invariant checks in eight minutes is possible
only because the rules never touch a database, and that is the whole argument for writing them as a
function: the same coverage through a transaction would take about a month.

The 4.4 million conflicts matter as much. A simulation of contending callers that produced *no*
conflicts would have tested the happy path four million times, and would go on passing after the
concurrency control was deleted. Every chaos test here asserts the run was hostile — conflicts,
replays, injected crashes, lost answers, expiries and refusals all have to have happened.

The services' throughput is not measured on the laptop, on purpose: one laptop against one
PostgreSQL would say more about the laptop than about till. It comes from a written load-test
protocol run against a deployed stack. [`docs/load-test.md`](load-test.md) is the protocol —
8,000 concurrent shoppers, 3,000 requests a second, a p99 under a second — and every result, and
[`till-loadtest`](../till-loadtest) the k6 scenario and the stand-in sign-in it runs with.

What a laptop can measure is a *ratio*, and the contention benchmark does: the same checkouts on the
same PostgreSQL, with one change between runs. Its numbers are in
[ADR 9](design/0009-hot-sku-shards.md), where they decided how busy SKUs are stored.
