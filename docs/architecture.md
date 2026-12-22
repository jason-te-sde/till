# Architecture

Two services, a storefront, and a ledger underneath that decides every sale. Eight modules, and the
dependency arrows all point the same way — the only structural rule the project has:

```
till-core      the rules, as a pure function.      no Spring, no I/O, no threads, no clock
   ^
   |-- till-jdbc      PostgreSQL: reads a snapshot, writes a decision, or neither
   |-- till-testkit   a deterministic simulator and the invariants it checks
   |-- till-kafka     the outbox to Kafka: plain kafka-clients, no Spring
   |-- till-client    an HTTP client and tillctl
        ^
        |-- till-server   the ledger service: REST, OpenAPI, metrics, the sweeper, the publisher
        |-- till-store    the store: catalogue, orders, sign-in, the operator API — a backend-for-frontend
                 ^
                 |-- till-web   the storefront and operator console, served by the edge
```

`till-core` has one runtime dependency, `slf4j-api`, and it is an API-only facade. Nothing below the
two services knows Spring exists, nothing but `till-web` knows a browser exists, and `till-store`
reaches the ledger only through `till-client`, over HTTP, with an ordinary client token.

What runs, and who may talk to whom:

```
browser ──> edge (nginx) ──> till-store ──> till-server ──> PostgreSQL (till)
   │                            │   │                          │
   │                            │   └──> PostgreSQL (store), Redis (sessions)
   │                            │                              │
   └──> identity provider <─────┘   Kafka <── the outbox ──────┘
        (Keycloak locally,          │
         Cognito in production)     └──> till-store's consumer ──> the store's projection
```

## The system at a glance

```mermaid
flowchart LR
    B["browser<br/><i>React · Redux Toolkit</i>"]
    IDP["Keycloak · Amazon Cognito<br/><i>OpenID Connect</i>"]

    subgraph edge["edge · nginx"]
        E["storefront files · CSP · rate limits<br/><i>5 s catalogue microcache</i>"]
    end

    subgraph store["till-store · backend-for-frontend"]
        S["catalogue · search · orders<br/>sign-in · operator API"]
        C["event consumer<br/><i>inbox: applied once</i>"]
    end

    R[("Redis<br/><i>sessions and tokens</i>")]
    SDB[("PostgreSQL · store<br/><i>catalogue, orders, projection</i>")]

    subgraph ledger["till-server · the ledger"]
        L["REST · the loop · Kernel.decide"]
        P["outbox publisher<br/><i>at least once</i>"]
    end

    LDB[("PostgreSQL · till<br/><i>stock, holds, outbox</i>")]
    K[["Kafka<br/><i>keyed by entity</i>"]]

    B -- "one origin · session cookie<br/>+ X-XSRF-TOKEN" --> E
    B -. "sign in (redirects)" .-> IDP
    E --> S
    S -- "code exchange" --> IDP
    S --> R
    S --> SDB
    S -- "reserve · commit · release<br/><i>client token, no shortcut</i>" --> L
    L --> LDB
    LDB --> P
    P --> K
    K --> C
    C --> SDB
```

The load-bearing rule is one sentence: **the rules are a function, and the adapter writes all of its
output or none of it.** Everything else follows from those two.

**The browser talks to one origin.** The edge serves the storefront's files and proxies the rest to
the store — the API, the sign-in round trip, the API docs. The ledger is not reachable through it at
all, and nothing a browser can reach holds a ledger token.

**The store is a backend-for-frontend.** It owns everything a customer sees that is not a stock level
— the catalogue, search, orders, sign-in — and the operator console's API, which answers only the
identity provider's `admins` group. It runs the OpenID Connect flow itself, keeps the tokens in a
Redis session, and gives the browser a cookie no script can read.

**The two services are split so that exactly one of them can be wrong about stock.** `till-server`
owns the ledger. `till-store` owns the shop, keeps a read model of availability it builds by consuming
the ledger's events, and reserves by calling the ledger over HTTP with an ordinary client token, on a
separate database, with no privileged path of any kind. Its `available` is therefore allowed to be
stale, and the worst a stale number can do is cost one customer a refused checkout. It cannot cause an
oversell, because it is not consulted when a sale is decided. Orders converge on the ledger's answer
whichever way the news arrives first — the HTTP response or the event.

`Decision` is the seam. The kernel returns a batch — one outcome for the caller, the row changes that
make it true, the events that describe them, and the idempotency record — and a `Ledger` applies the
whole batch in one transaction. Splitting that transaction is the failure the type exists to make
hard to express: a stock level lowered without its reservation moving to `COMMITTED` is stock that has
left the building and is still promised to somebody.

<details>
<summary><b>Signing in without giving the browser a token</b></summary>

```mermaid
sequenceDiagram
    participant B as browser
    participant S as till-store
    participant P as identity provider
    participant R as Redis

    B->>S: GET /oauth2/authorization/idp?returnTo=/checkout
    S->>R: session: state, nonce, PKCE verifier, returnTo (checked: a path on this site)
    S-->>B: 302 to the provider, with code_challenge (S256), state, nonce
    B->>P: sign in on the provider's own page
    P-->>B: 302 /login/oauth2/code/idp?code&state
    B->>S: the callback, with the session cookie
    S->>P: code + verifier + client secret (server to server)
    P-->>S: ID token and access token
    Note over S: signature, issuer, audience, nonce checked;<br/>cognito:groups → roles
    S->>R: new session id; tokens stay here
    S-->>B: 302 /checkout, HttpOnly SameSite=Lax cookie, new CSRF token
```

The browser ends up holding a session id it cannot read from script and a CSRF token it must echo in
a header on every write. A script injected into the page could make requests while the page is open,
but it could not take a token anywhere, because there is no token on the page to take.

Two things a first version of this gets wrong, and both are tested: **where to return after signing
in** has to be a path on this site, or the sign-in link becomes a way to send customers anywhere the
moment after they have typed their password; and **the state has to be bound to the session that
started the flow**, or an attacker can finish their own sign-in in a victim's browser and collect
whatever the victim buys next.
</details>

<details>
<summary><b>The path of a reservation</b></summary>

```mermaid
sequenceDiagram
    participant C as client
    participant T as Till
    participant K as Kernel
    participant D as PostgreSQL

    C->>T: reserve(key, lines, ttl)
    T->>D: read: record? reservation? stock
    Note over D: one statement, in autocommit —<br/>PostgreSQL gives one statement one instant
    D-->>T: Snapshot
    T->>K: decide(snapshot, command, now)
    Note over K: check availability, all lines or none
    K-->>T: Decision
    opt short of stock
        T->>D: read again, with the expired holds in the way
        Note over D: this read does open a transaction:<br/>what it reads next depends on what it finds
        T->>K: decide again: write them off, check availability
    end
    T->>D: one transaction: stock, reservation, events, record
    Note over D: every statement carries the version it expects.<br/>If one moved, nothing is written
    D-->>T: applied
    T-->>C: Reserved(id, expiresAt)
```

If the apply is refused, `Till` loads again and decides again. There is no sleep between attempts: a
conflict means somebody else's transaction committed, which means progress was made by somebody.
</details>

<details>
<summary><b>Outbox, inbox, and why both are needed</b></summary>

An event is written in the same transaction as the change it describes, so there is no window where
stock moved and nobody downstream will hear about it. A publisher drains the table afterwards and
delivers **at least once** — which is not a caveat but a design choice, because the alternative
(marking published before delivering) loses events instead of repeating them.

That choice is only affordable because the reader can absorb it. So the consumer has the mirror:
every event is inserted into an inbox table by the producer's deduplication key **in the same
transaction** as the numbers it moves. A redelivery hits the primary key, the transaction is
abandoned, nothing shifts.

This matters more than it sounds. The reservation events carry *deltas* — a list of lines — so a
duplicate does not merely waste work, it moves `reserved` twice and the projection is quietly and
permanently wrong. An outbox without an inbox is half a design, and the missing half is the half
that keeps the reader correct.

Two more details:

- **Records are keyed by the entity the event is about** — the reservation, or the SKU for an
  adjustment — so one reservation's reserve-then-commit cannot arrive backwards. There is no global
  order; the outbox sequence rides in a header for a consumer that needs to notice. The key is
  chosen by an exhaustive switch over the sealed `Event`, so a sixth event type breaks the build
  rather than silently defaulting to round-robin partitioning.
- **Offsets are committed after the projection commits.** Auto-commit acknowledges on a timer,
  including records not yet applied, so a crash loses them silently. Committing after makes the
  failure mode a replay, which the inbox makes free.

`StockAdjusted` is the only event carrying absolute levels rather than a delta, which makes it the
only thing that can repair a projection that has drifted — so it is applied as a set, deliberately.
</details>

<details>
<summary><b>Why a retry is safe</b></summary>

Two copies of one request arrive at two servers at the same instant. Both load a snapshot with no
idempotency record, both decide to act, and both try to insert it. One transaction wins. The other is
refused by the primary key, returns "conflict", reloads, finds the record, and replays it. No lock,
and no window in which both succeed.

Two details are where this usually goes wrong, and both are tested:

1. **A reserve's fingerprint excludes the reservation id.** The server mints one per HTTP request, as
   a stateless server must, so including it would give every retry a different fingerprint and every
   retry would be rejected as a key reuse.
2. **Lines are canonicalised first** — sorted by SKU, duplicates refused — so a body listing the same
   SKUs in a different order is the same request.

A key reused for a genuinely *different* request is refused rather than served, because the two
cannot both be the one the key names. That is the one rejection never recorded under its own key:
recording it would make the mistake permanent.

And rejections *are* recorded. A retry of a request refused for want of stock is told the same "no" —
because the alternative is a client that retried a timeout being told "out of stock" and then
"created", having been charged for one order and shipped two.
</details>

## The three-bucket model

Stock is two stored numbers and one derived one:

```
onHand      units the warehouse holds
reserved    units held by open reservations
available   onHand - reserved
```

A reservation raises `reserved`. Committing lowers **both** — the goods left and the hold on them
went with them. Releasing or expiring lowers only `reserved`. Nothing else moves either number
except an explicit adjustment.

That is the whole model, and it is worth being explicit about what it is not. It is not
`UPDATE stock SET quantity = quantity - ? WHERE sku = ? AND quantity >= ?`, which is how this is
usually written and which has no way to say "set this aside for fifteen minutes while the customer
finds their card". The three buckets exist so that the window between "I want this" and "I have paid
for this" is a state the system can hold, expire, and report on.

## The kernel is a function

```java
Decision decide(Snapshot snapshot, Command command, Instant now)
```

No fields. No connection. No thread. No clock — the instant arrives as an argument, exactly like the
rows do. Two calls with equal arguments return equal results, on any machine, in any order, forever.

That is not purity for its own sake. It is what makes the simulator in `till-testkit` possible: a
whole day of contention between eight callers, with crashes and clock jumps, becomes a function of
one integer seed, running at about sixty thousand steps a second (59,927 in the soak recorded in [benchmarks.md](benchmarks.md)), checking every invariant
after every step. Rules that live inside a transaction can only be tested at the speed of a database,
which is about four orders of magnitude slower and not reproducible.

The cost is that the kernel cannot fetch what it needs. Everything a command could touch has to be
loaded first, and getting that wrong has to be a loud failure rather than a quiet one — hence
`IncompleteSnapshotException`, which says "the adapter did not load this" rather than letting a
missing row look like a SKU that is out of stock.

## Decision is the seam

`decide` returns three things and a fourth that matters as much:

| | |
| --- | --- |
| `outcome` | what the caller is told |
| `mutations` | row changes, each carrying the version it expects |
| `events` | outbox rows |
| `outcomeRecord` | the idempotency record to insert |

A `Ledger` applies **all of it or none of it, in one transaction**. That is the contract the type
exists to make hard to break, because every way of breaking it is a real failure:

- Stock lowered without the reservation moving to `COMMITTED` is stock that has left the building and
  is still promised to somebody.
- An outbox row written outside the transaction can describe a change that was rolled back, and one
  written after it can be missing for a change that was not.
- An outcome recorded without the mutations beside it turns a retry into a confirmation of something
  that never happened.

A rejection can still carry mutations. Committing a hold that ran out of time is refused, and the
same decision writes that hold off, because the kernel has just established that it is expired and
throwing that away would mean discovering it again on the next command.

## The loop

```java
for (int attempt = 1; attempt <= maxAttempts; attempt++) {
    Instant now = clock.instant().truncatedTo(MICROS);
    Decision decision = Kernel.decide(ledger.load(command, now, 0), command, now);
    if (decision.outcome() is Rejected(INSUFFICIENT_STOCK))                 // short: only now
        decision = Kernel.decide(ledger.load(command, now, reclaimLimit), command, now);
    if (!decision.writes()) return decision.outcome();   // a replay, or an empty sweep
    if (ledger.apply(decision)) return decision.outcome();
}
throw new ConflictException(command, maxAttempts);
```

Each line is load-bearing. The second load is the newest: see below.

**Optimistic, not locked.** The contended case in a flash sale is thousands of callers on one SKU,
and a row lock turns that into a queue whose length is everyone's latency. Nothing is held between
the read and the write, so a caller that thinks for a second blocks nobody.

**No backoff.** A conflict means the row moved, which means somebody else's transaction committed,
which means progress was made. Sleeping would only add latency to a system that is making progress.
Where backoff belongs is in the caller that catches `ConflictException`; `TillClient` has it, and it
retries with the same idempotency key, which is the only reason retrying is safe — inside a deadline
that covers every attempt, so that its caller hears within a bounded time. The store's is five
seconds: before it had one, a ledger too busy to answer cost a checkout four five-second attempts.

**The deadline is not only the client's.** Each attempt sends what is left of it as
`Till-Timeout-Ms`, a relative budget in milliseconds rather than an absolute instant, so that clock
skew between the store's host and the ledger's cannot matter. `Till.execute` refuses to load, and
refuses to apply a decision it has already made, once its caller's budget has passed — so a database
already behind does not do work for a customer who has been told to try again. What it does not
bound is time spent before the header is read (a request still queued in the servlet container) or
a statement already running in PostgreSQL once `apply` has started. This is a different deadline
from the hold's own fifteen minutes ([ADR 4](design/0004-deadline-is-the-truth.md)): that one is
"may this commit?", decided by the kernel from a stored `expiresAt`; this one is "is anyone still
waiting for this call?", decided by `Till` before the kernel is ever invoked.
[ADR 11](design/0011-request-deadlines.md) has the rest.

**Truncated to microseconds** because that is the resolution PostgreSQL stores. An instant that loses
precision on the way to disk comes back different, and a recorded outcome that no longer equals the
one that was returned is not a recorded outcome.

## Batches

Under load the server does not run the loop once per command. Every command goes through a
**batcher**: a bounded queue, and one worker that takes whatever has queued, up to
`till.batch.max-size`, and runs it through `Till.executeAll` ([ADR 16](design/0016-batched-commands.md)).
The batch is loaded in one statement; each command is decided in turn against an in-memory copy of
that snapshot, seeing what the ones before it did; and the net change is written in one call, every
row checked against the version the batch read. A row that moved refuses the whole write, and the
batch is decided again, as a single command would be. The answers are the ones the commands would
have had one at a time, in the order they arrived: for random histories in batches of random sizes,
the suite checks the answers and the final state, row for row and version for version, on both
ledgers.

Nothing waits on purpose. A command that reaches an idle worker is a batch of one, and batches grow
only while the one before them is being written, which is when there is something to share. A
command short of stock while expired holds might cover it, and a sweep, run on their own through
`execute`, at the place in the batch where they arrived. A full queue is refused at once with 503
`OVERLOADED`, before anything reaches the database, and `till.batch.enabled=false` sends every
command through `execute` again.

## The adapter

`till-jdbc` reads a snapshot and writes a decision. A snapshot has to be one instant — at read
committed, several statements taken to assemble one would each see a different instant, each row
correct, the set of them describing a state that never existed, and no version check catches that
because every row individually is at the version it was read at — but how a load gets there depends
on what it needs.

Most loads reclaim nothing: the lean first decision of every reserve, commit and release
(`reclaimLimit == 0`; "The loop", above), which never asks for expired holds and so has nothing
whose scope depends on what a read finds. That load is **one statement, in autocommit, with no
transaction of its own** ([ADR 12](design/0012-one-statement-snapshot.md)): a `union all` of the
idempotency record, the named reservation and its lines, and the stock of every SKU in scope,
including the SKUs the reservation's lines add. PostgreSQL takes one snapshot per statement, not per
row scanned, so every arm of one statement — subqueries and `union all` branches alike — already
sees the one instant a snapshot needs, without a transaction to say so. A load test found a `SET
TRANSACTION` that read nothing responsible for 10% of the database's statement time
([`docs/load-test.md`](load-test.md)); the common load now sends no `SET`, no `BEGIN` and no `COMMIT`
at all.

A load that reclaims, and the sweep, still open a **read-only repeatable-read** transaction. What
they read next depends on what the first read found — a reclaim limit widens the set of expired
holds a decision might write off, and the sweep does not know which rows those are until it asks —
so their later statements cannot be folded into the first, the way the lean statement adds the SKUs
of a reservation's lines to the stock it reads. The transaction sets its own isolation, as its first
statement, rather than the connection's being changed around it; changing the connection instead cost
three statements a load, each a transaction of its own.

Writing is **one statement too** ([ADR 14](design/0014-one-round-trip-apply.md)). `till_apply`, a
PL/pgSQL function the schema's fourth migration added and its fifth replaced, takes the whole
decision as arrays — a column of them to an argument, so a decision of any size is the same
statement — and `apply` calls it once, in autocommit: the transaction begins, writes and commits
inside one round trip, and no row it has written stays locked while anything crosses the network. It
used to be `BEGIN`, a statement for each row and `COMMIT`, seven statements for a reserve, with its
stock row locked from the first to the last; Database Insights found backends waiting for the
application's next statement, locks held, 16% of the database's load. The function applies and
decides nothing: it writes the values the kernel computed, at **read committed**, every update
carrying the version the kernel read. If a row moved, its update matches no row, the function raises,
the statement takes everything it wrote with it, and `apply` returns `false`. The stock rows go first,
because they are the rows most likely to have moved: every command on a SKU writes its row. Finding
that out before inserting the reservation saves the inserts a conflict would roll back.

A batch is the same two statements with longer arrays. `loadBatch` reads the records, reservations,
lines and stock of every command in one `union all`, and `applyBatch` writes the batch's net change
with one call to `till_apply`, which the sixth migration taught to move a stock row's version by as
many commands as wrote it and to insert an idempotency record for each command. `apply` sends the same
statement as a batch of one. The batch's load is the one statement planned on every call: a plan made
without its arrays, on tables that were small at the time, reads the tables instead of looking keys
up, and goes on doing so as they grow.

**A hold commits without waiting for the disk** ([ADR 15](design/0015-async-commit-for-holds.md)).
A decision that takes a hold, gives one back, writes expired ones off or refuses a command tells
`till_apply` it need not be durable, and the function turns `synchronous_commit` off for that
transaction alone: `apply` returns once its WAL is in the server's buffers rather than on disk. A
crash can lose the last few hundred milliseconds of those, each one whole, and never one that a
durable decision depended on, because a durable commit flushes all the WAL written before its own. A
lost hold is a hold that never happened, and a lost release or expiry leaves a hold that expires
again. A sale, an adjustment and a split wait for the disk, as every decision used to.

A busy SKU's stock can be **split across rows** ([ADR 9](design/0009-hot-sku-shards.md)).
`till_stock` is keyed by SKU and shard, a snapshot reads every shard of a SKU in scope, and a decision
writes only the shards it changed — so two holds on one SKU conflict only when they took their units
from the same row. The rows go in SKU and then shard order, the same order in every transaction, so
two of them never wait for each other in a cycle.

`false` is not an error. It is the ordinary outcome of two callers reaching the same row, and the loop
answers it by loading again. A **check constraint violation** is not treated that way and raises
instead, because that means the application tried to write a level the database knows is impossible,
and retrying it would spin around a real bug forever.

A taken key is found with `on conflict do nothing` and a row count, and refused with the function's
own SQLState, `TL001`, rather than by letting PostgreSQL's unique violation through. Only `TL001` is
read as a refusal, so a unique violation where none was expected — a reservation's line written
twice — is a bug, and raises like one. The refusal costs one thing the old `ROLLBACK` did not:
PostgreSQL logs it as an error, about a kilobyte a time.

## Where the idempotency actually happens

The interesting part is not the table. It is the unique constraint on it.

Two copies of one request arrive at two servers at the same instant. Both load a snapshot with no
record, both decide to act, both try to insert. One transaction wins. The other is refused by the
constraint, returns `false`, reloads, finds the record, and replays it. Neither the database nor the
kernel needs a lock for that to be true, and there is no window in which both succeed.

Two details are easy to get wrong and are both tested:

- A `Reserve` fingerprint **excludes the reservation id**. A stateless server mints an id per HTTP
  request, so including it would make every retry look like a different request and be rejected as a
  key reuse.
- Lines are canonicalised — sorted by SKU, duplicates refused — before the fingerprint is taken, so a
  body that lists the same SKUs in a different order is the same request.

## Deadlines, and why the sweeper is optional

A hold past its deadline is expired **whether or not anything has written that down**. Reading
`state = 'HELD'` straight out of the row is the bug this rule exists to prevent: it would make the
answer to "may this commit?" depend on whether a background job happened to have run, which is not a
property a caller can reason about and not one a test can reproduce.

So `Reservation.effectiveState(now)` is the truth and the stored state is a cache of it. A command
that would be short of stock writes off the expired holds standing in its way and decides again,
which means:

- The sweeper returns stock to `available` sooner. It never makes a wrong answer right.
- Turning the sweeper off makes stock come back later, never never.
- A SKU under load reclaims itself, because the next reservation to need those units does it.

The reclaim is scoped to the SKUs the command is about. Writing off an unrelated hold would touch a
row the command has no reason to touch and turn an unrelated caller's commit into a conflict.

Until the load tests, every command wrote them off, short or not. At eight thousand shoppers that
was where the database's time went: the commands on one SKU all loaded the same expired holds, all
tried to write them off, and all but one lost the race and started again, once per attempt
([`docs/load-test.md`](load-test.md)). Now a command with stock to spare is decided on a snapshot
without them — they could not change its answer — and leaves them to the sweeper, which drains a
backlog in one run. Only a shortfall loads them. The simulator takes the same two steps, with other
callers free to move between them, and counts how often the second one happened.

## Threads

`Till` and `JdbcLedger` are immutable and safe to share. `Kernel` has no state at all. With batching
on, one worker thread an instance loads and writes every command, and the request threads wait for
their answers; so one instance keeps one database session busy with commands, and a second instance's
batches meet the first's on the same rows. The load test runs one ledger task with the cores two had
(ADR 16, "One writer"). The server runs the sweeper and the publisher on Spring's scheduler, and both
are safe on every instance at once: two sweepers reaching the same hold produce one write and one conflict, and the conflict is
answered by doing nothing, because the hold is now in the state the loser wanted.

The publisher is at-least-once by construction — it marks rows **after** delivering them, so a crash
in between repeats the send. Two publishers can deliver the same batch. That is the consumer's to
drop, which it can, because every event carries a deduplication key that is a function of what
happened rather than of when it was published. It flushes the WAL before it sends: a hold's commit is
visible before it is on disk, and an event already sent cannot be called back if a crash then takes
its hold.

## The store

`till-store` owns everything a customer sees that is not a stock level: the catalogue, search,
orders, sign-in, and the operator console's API. It is a backend-for-frontend — the one server the
storefront talks to — and three decisions shape it.

**It cannot move stock.** It reserves, commits and releases through the ledger's public API with a
client token, exactly as any other client would, on a database of its own. The admin token it also
holds is used only behind `/api/ops`, which answers only members of the identity provider's admin
group. So the worst a bug in the store can do to stock is fail to ask for it.

**It believes the ledger, eventually.** Availability on a store page comes from a projection of the
ledger's events, consumed from Kafka through an inbox that applies each event once. It lags, and it
says so — every level carries the ledger's decision instant — and a stale number costs one customer
a refused checkout, never an oversell, because it is not consulted when a sale is decided. Orders
converge the same way: the HTTP answer moves an order to paid, and if that answer is lost, the
commit event does it. Every transition is guarded by the state it expects, so a late event can never
walk an order backwards.

**The browser holds no token.** Signing in is the OpenID Connect authorization-code flow with PKCE,
run on the server; the tokens stay in the session, in Redis; the browser gets an `HttpOnly`,
`SameSite=Lax` cookie and nothing it could leak. Every write also needs the `X-XSRF-TOKEN` header,
copied from a cookie only a script on the store's own origin can read. Locally the provider is
Keycloak and in production it is Amazon Cognito; the same code runs against both, because Keycloak
is configured to name its groups claim the way Cognito does.

A customer's idempotency key is never passed to the ledger as sent. The ledger's key space is global
and a browser's is not, so two customers could send the same string — and the ledger would, correctly
by its own rules, hand the second customer the first one's hold. The store sends a digest of the
purpose, the customer and the key instead (`LedgerKeys`): a retry is still a retry, and two customers
can no longer collide. That was a real bug in the first storefront, invisible because every demo had
one user.

## The storefront

`till-web` is a React and TypeScript single-page application: browse, search and filter the
catalogue, a page per game, a cart, a two-step checkout with a visible hold, order history, and — for
the admin group — the operator console. It holds no token of any kind, and every request it makes
goes to its own origin.

**State is Redux Toolkit, and server state is RTK Query.** Four unrelated parts of the page read the
cart, and one of them — checkout — has to rewrite it when the store reports a shortfall, so the cart
is a slice. Everything fetched is an RTK Query endpoint with cache tags, so paying for an order makes
the order list stale in one declaration rather than in every component that happens to pay.

**The two headers that are its whole security story are set in one place.** `storeApi.ts` copies the
CSRF token into every write and passes the caller's idempotency key. Which key counts as "the same
attempt" is the caller's decision, and checkout makes it carefully: the key for placing an order is
the attempt plus a fingerprint of the cart, so a retry of the same cart replays the order already
placed, a changed cart is a new request, and a paid order starts a new attempt.

**The types are generated.** `openapi/store.json` is the store's contract; `OpenApiContractTest`
regenerates it from the running service and fails when the committed copy is stale, and the SPA's
types are generated from it. A renamed field is a compile error, not an `undefined` on a page.

**The cover art is painted, not shipped.** Each game names a motif, and its SKU seeds the details, so
thirty-two games get thirty-two distinct covers from twelve small SVG scenes, with no image the
project does not own.

## The edge

nginx is the only thing a browser talks to. It serves the SPA's files and proxies the API, the
sign-in round trip and the API documentation to the store; the ledger is not reachable through it at
all.

- **One origin**, so the session cookie is first-party and the API needs no CORS.
- **Security headers from one place**, including a Content-Security-Policy that forbids inline
  script — which is why the pre-paint theme script is a file.
- **Rate limits** per address, generous for reads and strict for writes, answered with a `429`
  problem in the store's own shape rather than an HTML page.
- **A five-second microcache** for the catalogue. The store marks those responses `public` with a
  bounded `stale-while-revalidate`, and sets no cookie on them — a shared response must never carry
  one. How stale the cache may serve is the origin's decision: an earlier configuration let nginx
  serve stale "while updating", with no upper bound, and one refetch it could not store froze an
  entry for as long as traffic kept it warm.

## Reading the code

Fifteen minutes, in this order:

| File | Why |
| --- | --- |
| [`core/Kernel.java`](../till-core/src/main/java/io/till/core/Kernel.java) | the rules, as one pure function |
| [`core/Decision.java`](../till-core/src/main/java/io/till/core/Decision.java) | the contract that makes "all of it or none of it" structural |
| [`core/Till.java`](../till-core/src/main/java/io/till/core/Till.java) | the four-line loop, and why there is no backoff in it |
| [`testkit/Invariants.java`](../till-testkit/src/main/java/io/till/testkit/Invariants.java) | the properties, and what each one catches |
| [`testkit/Sim.java`](../till-testkit/src/main/java/io/till/testkit/Sim.java) | why a command is three phases rather than one |
| [`jdbc/JdbcLedger.java`](../till-jdbc/src/main/java/io/till/jdbc/JdbcLedger.java) | a lean load and an apply in one statement each, a reclaiming load in one transaction, and why |
| [`server/CommandBatcher.java`](../till-server/src/main/java/io/till/server/CommandBatcher.java) | one writer behind a bounded queue, and the watchdog that found a database swapping |
| [`store/ledger/LedgerKeys.java`](../till-store/src/main/java/io/till/store/ledger/LedgerKeys.java) | why a customer's idempotency key never reaches the ledger as it was sent |
| [`store/orders/OrderService.java`](../till-store/src/main/java/io/till/store/orders/OrderService.java) | no transaction across a call to another service, and why that is safe |
| [`store/events/Projector.java`](../till-store/src/main/java/io/till/store/events/Projector.java) | three read models, one transaction, and the inbox that makes at-least-once affordable |
| [`store/auth/SecurityConfiguration.java`](../till-store/src/main/java/io/till/store/auth/SecurityConfiguration.java) | the backend-for-frontend, in one class |
| [`web/api/storeApi.ts`](../till-web/src/api/storeApi.ts) | the two headers that are the storefront's whole security story |
| [`web/features/checkout/useCheckoutAttempt.ts`](../till-web/src/features/checkout/useCheckoutAttempt.ts) | one checkout attempt, one key per cart, and why a changed cart is a new request |

| Document | |
| --- | --- |
| [`docs/architecture.md`](architecture.md) | the layering, the seam, the store and the edge |
| [`docs/testing.md`](testing.md) | what each layer proves, and the known gaps |
| [`docs/operations.md`](operations.md) | running it: settings, sign-in, the edge, alerting, retention, backup |
| [`docs/load-test.md`](load-test.md) | the load-test protocol, and every run on AWS: what it found and what changed because of it |
| [`infra/README.md`](../infra/README.md) | the AWS deployment: Terraform, the script that starts, checks and stops it, and what it costs |
| [`docs/design/`](design/) | one note per decision, each with its costs and rejected alternatives |

## Further reading

| | |
| --- | --- |
| [`testing.md`](testing.md) | what each layer proves, and what the suite does not cover |
| [`operations.md`](operations.md) | running it: tuning, monitoring, retention, backup, upgrades |
| [`design/`](design/) | one note per decision, each with its costs and rejected alternatives |
