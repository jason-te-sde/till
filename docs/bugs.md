# Bugs found, and what found them

<table>
<tr><th>Bug</th><th>What caught it</th></tr>
<tr>
<td><b>One customer's retry could be answered with another customer's hold.</b> The first storefront
passed the browser's idempotency key straight to the ledger, whose key space is global. Two customers
whose browsers picked the same string would have been one key to the ledger — which, correctly by its
own rules, would have recognised the second as a retry of the first and handed over the first
customer's reservation.</td>
<td>Rebuilding checkout for signed-in customers, and asking what "the same key" means when there is
more than one of them. Invisible in every demo, because every demo had one user. Keys are now a digest
of purpose, customer, order and key, and a test sends the same key from two customers.</td>
</tr>
<tr>
<td><b>The session cookie was not <code>HttpOnly</code>.</b> Spring Boot 4 copies
<code>server.servlet.session.cookie.*</code> onto Spring Session's cookie only when it runs its own
embedded server. In any other deployment shape — a WAR, or the mock servlet environment tests run in
— it copies the container's defaults instead, and those are not <code>HttpOnly</code>. The cookie
that is the whole of a customer's authentication was readable from script in exactly the environment
that was supposed to prove it was not.</td>
<td>The sign-in test asserting the flag on the cookie it was actually sent, rather than trusting the
configuration. <code>HttpOnly</code> and <code>SameSite=Lax</code> are now set in code, for every
deployment shape.</td>
</tr>
<tr>
<td><b>A test helper silently changed what every later test was testing.</b> Spring Security's
<code>csrf()</code> post-processor works by replacing the CSRF token repository inside the filter
chain — and the chain belongs to the cached application context, so the replacement outlives the test
that made it. After the first test that used it, every other test in the JVM ran with session-based
CSRF, which production never does, and the order tests happened to run in decided which suite saw
which.</td>
<td>A CSRF test that passed alone and failed in the full suite. None of these tests use the helper
any more: they send the same value in the cookie and the header, which is the exchange the SPA really
performs.</td>
</tr>
<tr>
<td><b>The edge could serve one catalogue answer indefinitely.</b> nginx was told to serve stale
entries while refreshing them, with no upper bound. The refresh was a request without a CSRF cookie,
so the store answered it with one — and nginx never caches a response that sets a cookie. So the stale
entry was never replaced, and for as long as traffic kept it warm the storefront said 48 copies were
left while the ledger said 60.</td>
<td>The container job's check that a restock reaches the catalogue, run by hand against the stack.
Public responses now never set a cookie, the edge strips one regardless, and how stale is the origin's
decision: <code>stale-while-revalidate=30, stale-if-error=300</code>.</td>
</tr>
<tr>
<td><b>Every cover on every shelf had zero height.</b> The cover component put
<code>relative</code> on its root, and cards passed <code>absolute inset-0</code>. Two position
utilities on one element are resolved by the order of the generated stylesheet, not by intent, and
<code>relative</code> won — so the cover sat in the flow with no content height. The hero and the
thumbnails, sized differently, rendered perfectly, which is why it looked like the art itself.</td>
<td>A screenshot of the running store. No unit test would have caught it: jsdom applies no
stylesheet. The component's positioning now lives on an inner element, and the caller owns the
outer one.</td>
</tr>
<tr>
<td><b>The store accepted idempotency keys it could not store.</b> 200 characters were allowed; the
column that keeps the key an order was placed under is 128. A 150-character key would have passed
validation and failed the insert with a 500.</td>
<td>Reading the order service against the migration during review. One limit, 128, everywhere, and a
test that sends 129.</td>
</tr>
<tr>
<td><b>Seeding a game with no copies would have left every later game unstocked.</b> The demonstration
stock loop sends one adjustment per game and retries the loop on failure. The ledger refuses an
adjustment of zero, so a game configured with zero copies failed the loop — ten times, and then the
seeder gave up on every game after it.</td>
<td>Configuring a sold-out game for the demonstration and reading the kernel's validation before
starting the stack. Zero now means "leave it unstocked".</td>
</tr>
<tr>
<td><b>The Kafka image segfaulted on CI and not on a laptop.</b>
<code>apache/kafka-native</code> is a GraalVM build, and GraalVM resolves <code>user.home</code>
through <code>getpwuid</code> during class initialisation — which segfaults when the container's UID
has no <code>/etc/passwd</code> entry. That depends on the host's UID mapping, so it started every
time locally and died before logging a line on a GitHub runner, on one JDK of the matrix and not the
other.</td>
<td>Reading the container's own crash dump out of the CI log rather than assuming a flaky container
and retrying. Swapped for the JVM image, which also ships the CLI — so the compose health check
could go back to asking the broker to list topics, instead of the port check it had been reduced to
when the native image turned out not to have the script.</td>
</tr>
<tr>
<td><b>A background job started working before its application was ready, and stole another test's
events.</b> Test classes run in parallel; <code>@ResourceLock</code> guards test <i>methods</i>; and
Spring builds a context in <code>beforeAll</code>, which is <b>outside the lock</b>. So while one
suite held the lock and waited for its three events to reach Kafka, a second suite's context came up
beside it, its outbox publisher fired the instant the bean existed, drained those three rows to log
lines and marked them published. The events never reached the broker, and the suite that was
watching for them failed having done nothing wrong.</td>
<td>CI, on the first push, having passed locally twice — the interleaving is a race and the local
ordering happened to avoid it. The publisher now waits one interval before its first run, as
<code>RetentionSweeper</code> already did. A <code>@Scheduled</code> bean with no initial delay is
doing work before the application has said it is ready, which is a production smell as well as a
test one. Three consecutive full runs to confirm, because one green run proves nothing about a
race.</td>
</tr>
<tr>
<td><b>A broker outage would have held the publisher's thread for a minute per batch.</b>
<code>max.block.ms</code> bounds how long <code>send()</code> waits for cluster metadata and defaults
to sixty seconds <i>independently of the delivery timeout</i> — so a publisher configured to give up
after two seconds sat in <code>send()</code> for sixty, and the scheduled drain made no progress for
as long as Kafka was unreachable.</td>
<td>A test against a dead broker taking 60 seconds when its budget was 2. The fix derives the setting
from the budget; the test now asserts the bound, because otherwise the only symptom of a regression
is that a test got slower.</td>
</tr>
<tr>
<td><b>The service refused to start by default.</b> <code>@ConditionalOnProperty</code> asks whether
a property is <i>present</i>, and <code>bootstrap-servers: ${TILL_KAFKA_BROKERS:}</code> is present
and empty on every deployment that has not opted into Kafka — so a producer was built with no
brokers and Kafka's own validation failed the bean. The second time a Spring condition has been wrong
here in a way the annotation's name actively encouraged.</td>
<td>The integration suite, which could not build a context at all. It is an explicit
<code>Condition</code> class now, and <code>DefaultPublisherTest</code> asserts that an unset broker
list produces no producer bean rather than a half-configured one.</td>
</tr>
<tr>
<td><b>A jar that built, installed and shipped, and could not run.</b> This build does not use
<code>spring-boot-starter-parent</code>, so nothing supplies the <code>repackage</code> goal. Without
it the catalogue's jar passed every step — compile, test, install, <code>COPY</code> into the image —
and then failed at <code>docker compose up</code> with "no main manifest attribute".</td>
<td>Starting the stack, which is the only step that runs the artifact the image actually ships.</td>
</tr>
<tr>
<td><b>Pruning old idempotency records could wedge a command permanently.</b> An adjustment has no
identity of its own, so its event borrows the command's idempotency key:
<code>adjusted:&lt;key&gt;</code>. That name is unique only for as long as the ledger remembers the
key. Forget the record while the event is still in the outbox and the next execution of that command
writes an event whose deduplication key already exists — the insert conflicts, the decision can never
be applied, and the caller is told <b>503, for good</b>. A command that had worked an hour earlier
becomes impossible.</td>
<td>Writing the retention test, which is exactly what it looked like from the outside: a 503 with no
contention behind it. The delete now refuses while the event is present, the sweep does the outbox
first so one pass can still do both, and the resulting coupling — for adjustments the effective
window is the larger of the two — is written down rather than left to be rediscovered.</td>
</tr>
<tr>
<td><b>The published contract described every failure with the schema of the success.</b> springdoc
gives a declared response the return type of the method unless told otherwise, so
<code>POST /v1/reservations</code> published 404, 409, 422 <i>and</i> 503 as all returning a
<code>Reserved</code>. Not merely undocumented: actively wrong, and the generated TypeScript said so
too, so a client written against the contract would have destructured <code>id</code> off a problem
body.</td>
<td>Reading the generated types during a self-audit. There is now a <code>Problem</code> schema, one
customizer pointing every non-2xx at it, and a test that takes a <i>real</i> refusal off the wire and
asserts the contract declares every field in it — because a hand-written schema beside a
hand-assembled body is two declarations of one shape, and two declarations drift.</td>
</tr>
<tr>
<td><b>The console invented an error code the service never sent.</b> The shop front turned a 403
into an error carrying <code>code: 'FORBIDDEN'</code> so its notice component had something to match
on. The authentication filter's problem body carried no <code>code</code> at all — it writes its JSON
by hand, because it runs before Spring MVC exists — so the value existed only inside the browser.</td>
<td>Typing that field from the generated contract, which turned the invented value into a compile
error. The filter now sends <code>UNAUTHORIZED</code> or <code>FORBIDDEN</code>, which is a
distinction worth having anyway: by status alone a caller cannot tell "sign in" from "ask somebody
for a better token", and those call for opposite things.</td>
</tr>
<tr>
<td><b>The most important metric in the operations guide could not fire for the failure it was
written for.</b> <code>till_outbox_backlog</code> was a number the publisher pushed after each run.
So it was accurate exactly while the publisher was working, and frozen — or, with the publisher
disabled, absent — when it was not. A stalled publisher and an empty outbox reported the same
thing.</td>
<td>Rereading the alerting table and asking what each metric does when the component it describes is
the broken one. It is now a gauge read through to the table on scrape: one indexed
<code>count(*)</code>, correct whether the publisher is running, disabled, or dead.</td>
</tr>
<tr>
<td><b>Both administrative listings were sequential scans.</b> <code>order by sku collate "C"</code>
cannot use the primary key's index, because that index is built with the database's collation and the
query asks for another one — and the explicit collation is not optional, it is what makes the two
ledgers order rows identically. The reservation listing filtered on <code>state</code> using an index
that does not contain it, so filtering to a rare state read the whole index and threw most of it
away — and the rarest state is the one an operator clicks.</td>
<td><code>explain (analyze)</code> against 200,000 rows, during the same audit. Before: 100,000 rows
sorted to return 100. After: 100 rows read. The plans are in the migration, beside the indexes.</td>
</tr>
<tr>
<td><b>One timestamp came from a different clock than every other.</b> <code>markPublished</code>
stamped <code>published_at</code> with SQL <code>now()</code> while everything else in the system
takes the instant from an injected <code>Clock</code>. Harmless until retention had to compare the
two, at which point "delete rows published more than thirty days ago" was a comparison across two
clocks that nobody can reason about — or write a test for.</td>
<td>A retention test that moved its clock thirty-one days forward and found nothing had been pruned.
The instant is now passed in, like every other one.</td>
</tr>
<tr>
<td><b>Committing a hold that had already been written off gave its stock back a second time.</b>
<code>effectiveState</code> collapses two different situations into one answer — a hold still stored
as <code>HELD</code> whose deadline has passed, and one written off an hour ago — and the commit path
acted on the answer rather than on the stored state. Only the first still has stock to return; the
second took <code>reserved</code> to −4.</td>
<td>The simulator, at <b>seed 1, step 66, on the first run it ever did</b>. The hand-written tests
covered only the stored-<code>HELD</code> case, so they structurally could not reach it.</td>
</tr>
<tr>
<td><b>The service's migrations never ran, and the integration suite passed anyway.</b> Spring Boot 4
moved Flyway's auto-configuration into a module of its own, so <code>flyway-core</code> on the
classpath stopped being enough — and nothing said so. The suite kept passing because <i>another
module's test fixture</i> had created identically named tables in the same database, so the service
found the schema it needed and never noticed it had not built it.</td>
<td>Giving each module a database of its own, which removed the thing that had been covering for it.
Two mistakes hiding each other. <code>MigrationTest</code> now asserts the schema history says what
this build ships.</td>
</tr>
<tr>
<td><b>The service could not start at all.</b>
<code>@ConditionalOnMissingBean</code> on a <code>@Component</code> is only defined to work on a
<code>@Bean</code> method inside an auto-configuration; on a component it is evaluated against
whatever has been scanned so far. Used that way it produced no event publisher, and the outbox
publisher had nothing to inject.</td>
<td>Starting the service. The integration suite <i>structurally could not</i> see it: those tests
supply a publisher of their own so they can read what it was handed, and in doing so they satisfy the
very dependency whose absence stopped the service.
<code>DefaultPublisherTest</code> runs the production wiring.</td>
</tr>
<tr>
<td><b>PostgreSQL and Java disagreed about string order.</b> A database created with
<code>en_US.UTF-8</code> does not sort punctuation the way <code>String.compareTo</code> does, so the
two ledgers offered expired holds to the kernel in different orders and reclaimed different ones.</td>
<td>The differential test, which compares the two ledgers row for row. Every <code>order by</code> in
the adapter is now <code>collate "C"</code>.</td>
</tr>
<tr>
<td><b>The schema loader cut a comment in half.</b> It split the file on <code>;</code> and then
stripped comments — and one comment contained a semicolon, so the prose after it was glued to the
front of the next statement.</td>
<td>The adapter suite, the first time it ran against a real database. Now comments are stripped
first, and a test asserts every statement starts with <code>create</code>.</td>
</tr>
<tr>
<td><b>A test fixture hid its own failure.</b> It assigned the shared <code>DataSource</code> field
<i>before</i> creating the schema, so the creation failure was reported once and then every later
call found a non-null field and returned a pool pointing at half a schema.</td>
<td>Chasing the bug above, which is why that one presented as "relation does not exist" fifteen tests
later instead of as a syntax error in one.</td>
</tr>
<tr>
<td><b><code>-parameters</code> was missing from the build,</b> so Spring MVC could not bind a
<code>@PathVariable</code> without each name repeated as a string, and every path-variable endpoint
answered 400 at runtime telling you to set the flag. Spring Boot's own parent POM sets it; this build
does not use that parent.</td>
<td>The integration suite, on its first green context.</td>
</tr>
<tr>
<td><b>A deprecated status constant.</b> <code>HttpStatus.UNPROCESSABLE_ENTITY</code> is deprecated in
Spring 7, RFC 9110 having renamed 422. Trivial, and listed because of how it was found: the build
compiles with <code>-Werror</code>, so a deprecation warning is a build failure.</td>
<td><code>-Werror</code>.</td>
</tr>
<tr>
<td><b>The console took a hold while rendering.</b> The checkout screen reserved stock from a mount
effect. React's own lint rule objected, and the rule was right for a bigger reason than the one it
gives: reserving is a mutation, a component that mutates while rendering does it again on every
re-mount, and in development React mounts everything twice. The idempotency key was covering for it —
which is exactly why relying on that would have been the wrong reason not to fix it. The whole flow
moved into a hook driven by the click.</td>
<td><code>react-hooks/set-state-in-effect</code>, and then thinking about why it was complaining.</td>
</tr>
<tr>
<td><b>The published OpenAPI document described a URL nobody could use.</b> springdoc derives an
absolute <code>servers</code> entry from whichever request it happened to answer — behind a proxy
that is the proxy's view of itself, and in a test it is a random port.</td>
<td><code>OpenApiContractTest</code>, which could never have passed while it was there. The document
now declares a relative URL explicitly, which is both stable and correct in production.</td>
</tr>
<tr>
<td><b>The published contract said every response field was optional.</b> springdoc infers nothing
about nullability from a record component, not even a primitive one, so a generated client typed
every field as possibly-undefined and every call site would have grown a check for a case that
cannot happen.</td>
<td>Generating the TypeScript and reading it. Response fields now say they are required.</td>
</tr>
<tr>
<td><b>A filter button appeared to do nothing for two seconds.</b> The polling hook re-read on its
interval and nowhere else, so changing the query waited out the tick — long enough for somebody to
click it twice.</td>
<td>An operator-console test that clicked a filter and asserted the service was asked. It now reads
again the moment the question changes.</td>
</tr>
<tr>
<td><b>A concurrency test asserted something a concurrency test cannot promise.</b> "A hundred
threads on one row that never conflicted did not exercise the retry loop" — except that ninety of
those hundred are refused for want of stock, and a refusal writes no stock row and so has no version
to conflict on. The contending writers were only the ten that succeeded, and on a loaded machine ten
can be serialised. It failed twice in a full build and never once in twenty isolated runs.</td>
<td>Chasing an intermittent red build. The fix was <i>not</i> to relax the assertion: it moved to
where it is deterministic — one test constructs the conflict by hand, and the simulator requires
thousands of them from a seed — and the threaded test kept the job only it can do, which is checking
that the ledger's locking publishes what it wrote. A starting-gun latch went in alongside, so the
threads that are supposed to overlap actually do.</td>
</tr>
<tr>
<td><b>The end-to-end suite depended on the residue of the previous run.</b> Holds left by an earlier
run expired part-way through a later one and handed their units back, changing an availability count
underneath an assertion that was correct when it was written.</td>
<td>Running it twice. The fixture now releases every open hold before seeding, so each test starts
from a state it chose.</td>
</tr>
<tr>
<td><b>Vite's preview server binds to <code>::1</code> only,</b> so a health check or a CI URL
written against <code>127.0.0.1</code> cannot reach it. And Playwright's <code>hasText</code> is a
case-insensitive substring match, so a locator for the "Widget" card also matched the "Gadget" card,
whose description mentions a widget. And springdoc's generated operation ids were the Java method
names, so two controllers with a <code>list</code> method produced <code>list</code> and
<code>list_2</code> in every generated client.</td>
<td>Three small ones, grouped because each is a twenty-minute confusion the first time and never
again. All three are now explicit in configuration rather than inherited from a default.</td>
</tr>
<tr>
<td><b>Two major versions of Testcontainers were on the test classpath at once.</b> The parent
imported Spring Boot's BOM and then a Testcontainers BOM after it. The first import of a managed
version wins, so Boot's 2.0.5 took <code>org.testcontainers:testcontainers</code> while the later
import supplied <code>postgresql</code>, <code>jdbc</code> and <code>junit-jupiter</code> at 1.21.4 —
1.x modules against a 2.x core. It worked, for as long as the API surface happened to overlap.
<code>requireUpperBoundDeps</code> cannot see it: they are different artifacts, not two versions of
one.</td>
<td>Reading a Dependabot pull request instead of merging it. The second BOM is gone — Boot already
pins Testcontainers and is built against what it pins — and the modules moved to their 2.x names and
packages. Found only because the bump was inspected; a green tick on that pull request would have
hidden the mix rather than revealed it.</td>
</tr>
<tr>
<td><b>The container image could not be built at all.</b> The runtime stage created its service user
at uid and gid 1000, which <code>eclipse-temurin:21-jre</code> already has, so
<code>groupadd</code> exited 4 and the build stopped. A hard-coded low id is a collision waiting for
whichever base image picks it next.</td>
<td>The first CI run after the repository was pushed — the one job in this project that had never
been executed, failing on the first thing it did. The id is now 10001: still pinned, because a
Kubernetes <code>runAsUser</code> has to name a number, and out of the way of anything a distribution
assigns.</td>
</tr>
<tr>
<td><b>Every command line invocation printed a line about a JVM flag.</b>
<code>JAVA_TOOL_OPTIONS</code> in the image applies to every JVM it starts, and the JVM announces it
on stderr — so <code>tillctl stock widget</code> greeted its answer with
<code>Picked up JAVA_TOOL_OPTIONS</code> every time.</td>
<td>Running the compose stack and reading the output. The flag moved onto the server's entrypoint,
which is the only process it was ever about.</td>
</tr>
<tr>
<td><b>A fix for a problem that did not exist.</b> Chasing the CSRF failure above, I concluded that
Spring Security's <code>csrf.spa()</code> defers the token, so the SPA would have no cookie before its
first write, and added a filter to issue it eagerly. The real cause was the test helper. The handler
already loads the token on every request — it asks the deferred token for its parameter name, which
generates it — including on responses meant for a shared cache.</td>
<td>A later test asserting that public responses set no cookie, which failed for a reason the filter
could not explain. The token is now genuinely deferred, by a handler of our own, and the filter issues
it on every private response and no public one — which is what its documentation always said it
did.</td>
</tr>
<tr>
<td><b>Two of my own assertions were wrong, not the code.</b> A stale-version test asserted one outbox
row where the setup legitimately produced two adjustments; a client test expected an I/O failure
where reporting the service's own 503 is strictly more useful; a console-route test asserted a 404
that becomes a 200 the moment somebody builds with <code>-Pweb</code>.</td>
<td>Reading the failure instead of the assertion. Listed because "the test was wrong" is the most
common outcome of a failing test, and a bug list that omits it is a bug list that has been curated.</td>
</tr>
</table>

[`docs/testing.md`](testing.md) also lists what the suite does **not** cover — no torn writes, no
real process kill, no clock skew between instances, no fuzzing at the HTTP layer, no load test in
CI — because a testing document that only lists strengths is marketing.
