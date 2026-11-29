# Performance testing plan

Status: **plan, not implemented.** Decision: D-030. Written 2026-11-24 on branch `docs/performance-testing`.
Nothing here changes `prompt-battle-api` until the owner approves the open points in §10.

## 1. Goals

Answer, with numbers and on this machine only:

1. **How many concurrent requests does the API handle** before latency or errors leave the SPEC §13 targets (100 players = 2 cities × 50, plus 2 stages and 2 admins), and where is the knee (the load at which it degrades)?
2. **How do the third-party dependencies answer us**, and how does our code behave when they are slow or failing: Black Forest Labs (images), Gemini (embeddings), Anthropic (commentary); Cohere only if a key exists.
3. **Do we need to tune threading?** Virtual threads are already on (§3). The test must show whether anything else is needed, not assume it.

## 2. Rules

- **Local only, run on demand.** Never in CI, never in `./mvnw verify`, never against a deployed URL. The runner refuses a `--base-url` that is not loopback or a private address.
- **Never on event day** (2026-12-02) and never within 24 h before it: real runs spend Gemini's 1,000 requests/day and BFL credit (RUNBOOK §Real load test).
- **Real providers are capped at 40 images per run** (owner decision 2026-11-24, same as `--real` today), with a spending limit set in every console.
- **One exception, already done:** a single event-shape run on production with `--real-cap 310` on 2026-11-27 (D-030 point 5, results in `docs/reports/PERF-2026-11-27.md`). It does not change the rules above for any other run.
- **No secrets in the repo or in reports.** Keys and admin tokens come from the environment (`secrets/` is git-ignored); tokens, keys and prompt text are never printed.
- **Separate `DATA_DIR`** for every run (never `./data`, which holds the event). `--reset` deletes every city's data.
- Tests never call real providers *except* the explicit Layer-2 run in §6, which is opt-in with `--real`.

## 3. What exists today

| Item | State |
|---|---|
| `scripts/LoadTest.java` + `loadtest.sh` | JDK-only. 2 cities × 50 players × 3 attempts, phones poll `/api/me` with `If-None-Match` every 1.5 s, stages 1.5 s, admins 2 s (≈ 75 req/s), both cities close at once. Gates: p95 Generate→image ≤ 15 s, close→scored ≤ 15 s, no errors on `fake`. `--real` capped at 40. |
| Evidence so far (D-027) | On `fake`, 24 slots: p95 3.2 s / 6.6 s (realistic / everyone at once) at 1.5 s per image; 4.6 s / 12.5 s at 3 s. The real `--real` run is deferred to after the production deploy. |
| Gap | It measures our app against **fake** providers only. It cannot show how real provider latency, 429s, timeouts or polling behave, or find the knee (always 100 players), or run longer than ~3 minutes. |

### Threading model (read from the code, 2026-11-24)

| Component | Thread type | Bound |
|---|---|---|
| Tomcat request threads | **virtual** (`spring.threads.virtual.enabled: true`) | none; they block on the engine |
| `game-engine` (`GameEngine`) | 1 platform thread | serializes **every** state read and write, both cities |
| `generation-dispatcher` | 1 platform thread | starts jobs when a provider slot is free |
| Generation runners, workers (calibration, scoring, commentary, prefetch, prompt preparation), `ProviderHttp` client, scoring, probe | virtual, `newVirtualThreadPerTaskExecutor()` | provider slots (BFL 24, fal 10), embedding semaphore (8 per provider), Gemini RPM/TPM/RPD limiter |
| `game-timers`, `snapshot-writer` | 1 platform thread each | n/a |

**Reading:** the web layer already scales with virtual threads, so there is no thread pool to size. Concurrency is capped by (a) the provider slots and rate limiters and (b) the single engine thread. Two things are likely to matter and are untested:

- **H1 – engine queue.** Every request does a blocking `engine.execute`. Under load, the time a command waits for the engine thread is the real request latency. Virtual threads make waiting cheap but do not make the engine faster.
- **H2 – snapshot on the engine thread.** `periodicSnapshot` encodes the full state on the engine thread every 10 s. Its cost grows with players, attempts and entries, and it blocks every request while it runs.
- **H3 – virtual-thread pinning.** On JDK 25, `synchronized` no longer pins a virtual thread (JEP 491, JDK 24+), so the many `synchronized` blocks (`RateLimiter`, `CircuitBreaker`, `EmbeddingRateLimiter`, `LatencyStats`) should not pin. Expect no problem; confirm with JFR rather than assume.
- **H4 – unbounded workers.** `workers` has no limit; scoring after both cities close at once is bounded only by the embedding semaphore and the Gemini limiter. Check memory and the close→scored time.
- **H5 – platform vs virtual threads.** An A/B run with `SPRING_THREADS_VIRTUAL_ENABLED=false` (Tomcat's default 200 platform threads) shows whether virtual threads matter here. **No code change is planned from this; it is evidence for the record.**

## 4. Tool: Gatling (owner decision 2026-11-24)

- **Gatling Java DSL** (no Scala/Kotlin), run by the Maven plugin, in a **separate Maven project** `prompt-battle-api/perf/` with its own `pom.xml`. The API's `pom.xml` is not touched, so `./mvnw verify` and CI never download or run Gatling.
- Versions on Maven Central on 2026-11-24: `io.gatling.highcharts:gatling-charts-highcharts` **3.16.1**, `io.gatling:gatling-maven-plugin` **4.22.3**. Gatling's docs list Java 11–25 as supported. **Verify that this plugin/core pairing builds and runs on JDK 25 in step P1** before relying on it.
- Layer 1 also needs WireMock as a standalone server: `wiremock-standalone` 3.13.2, the version the API already uses for tests.
- `LoadTest.java` stays: it drives the full game flow (create round, calibrate, start, close, score) and has the gates. Gatling covers the load shapes, the knee search, soak and the per-provider views it cannot. Open point O1 asks whether to port it later.
- **New dependencies need the owner's approval (CLAUDE.md):** Gatling core, Gatling plugin, WireMock in `perf/` — see O2.

## 5. Scenarios

All use the existing public API only (`docs/API.md`). A virtual user = one phone: join → poll `/api/me` with ETag every 1.5 s → "Generate" → poll until the attempt is final → think 5–20 s → repeat (3 attempts). Stage and admin pollers run alongside, as in `LoadTest.java`.

| # | Scenario | Providers | Question it answers |
|---|---|---|---|
| S1 | **Smoke**: 1 city, 3 players | fake | Does the harness work end to end? |
| S2 | **Event shape**: 2 × 50, ramp 30 s | fake with real limits (BFL 24) | Does the event load meet the gates? Baseline for everything else. |
| S3 | **Burst**: 100 players start in the same second | fake | Worst case at the doors-open moment (`--ramp 0`). |
| S4 | **Capacity ramp**: 100 → 200 → 400 players, 5-min steps | fake | Where is the knee, and which resource (engine thread, slots, CPU, heap) hits first? Also a read-only variant (only polling) for raw requests/s. |
| S5 | **Soak**: event shape repeated for 45 min | fake | Memory, thread and GC trends; snapshot size and time growth (H2). |
| S6 | **Double close**: both cities close a scored round the same second | fake | Scoring fan-out, H4. Real embedding timing comes from Layer 2. |
| S7 | **Provider faults** (Layer 1, §6) | WireMock behind the real adapters | How do retries, polling, circuit breaker, queue and fallbacks behave? |
| S8 | **Real-provider probe** (Layer 2, §6) | BFL, Gemini, Anthropic | How do the real services answer us? |

Notes on the harness:
- **Per-IP join limit (120/min).** All virtual users share one local IP, so S4 would hit `RATE_LIMITED` on joins and confound the knee. Joins in S4 are either paced ≤ 120/min or sent with distinct `X-Forwarded-For` values (the API uses `FORWARD_HEADERS_STRATEGY=framework`); **confirm the second option works in P1**, it is not verified.
- **Per-token limit (30 writes/min)** is per virtual user and is part of what is being measured.
- Admin tokens come from `PB_ADMIN_TOKEN_<CITY>`, as in `LoadTest.java`.

## 6. The third-party dependencies, two layers

### Layer 1 – simulated, free, repeatable (S7)

Run the API **without** the `fake` profile (so the real adapters, `ProviderHttp`, `RetryPolicy`, polling and the circuit breaker are exercised) with dummy keys, and point the base URLs at a local WireMock server. The URLs are plain properties (`app.bfl.base-url`, `app.gemini.base-url`, `app.cohere.base-url`, `app.commentary.base-url`), so Spring's relaxed binding overrides them with environment variables and **no code change**. WireMock stubs follow the adapter tests (submit → `Pending` → `Ready` → sample download for BFL; embedding responses for Gemini; Messages API for Anthropic) and add a fault model:

| Fault | Provider | Expected behaviour to check |
|---|---|---|
| Latency 1 s / 3 s / 10 s / 30 s, with jitter | BFL | p95 vs the 15 s gate; queue positions; `IMAGE_TIMEOUT_SECONDS` (45 s) cut-off |
| 429 bursts with `Retry-After` | BFL, Gemini | One retry per call (D-023), no attempt consumed, no stuck slots |
| 5xx / timeouts for 30 s | BFL | Circuit opens after 3 failures in 30 s; with BFL as the only provider, attempts wait in the FIFO without consuming attempts (D-023); admin alert; recovery after the 60 s half-open trial |
| Free-tier exhaustion (RPM 90, TPM 27K, RPD 1000) | Gemini | `EmbeddingRateLimiter` waits instead of failing; `EMBEDDING_QUOTA_LOW` at 80 %; `SCORING_FAILED` path if no Cohere |
| 8 s timeout / 529 / refusal | Anthropic | Falls back to canned comments; **no reveal waits on an AI call** (CLAUDE.md rule) |
| Malformed JSON, expired BFL sample (404) | all | `INVALID_RESPONSE` / `PROVIDER_ERROR`, no leak of slots |

Measured on our side: slot use (peak vs max), time in the FIFO, Generate→visible, close→scored, errors by `code`.

### Layer 2 – real providers, capped (S8)

Opt-in (`--real`), run only on a day that is not within 24 h of the event, with the real keys from the environment. Total real images per run: **≤ 40** (target + calibration anchors + attempts, counted as `LoadTest.java` does).

- **BFL concurrency ladder** (images in flight at once, 40 in total): steps of **1, 3, 12, 24**. Records, per step, p50/p95/max of submit→image, polling count, and any 429 or error. This shows how BFL's latency changes as we approach its stated 24-slot limit.
  - **Limitation, by design of the cap:** 40 images cannot go above 24 concurrent, so **BFL's 429 behaviour past its limit is only covered by Layer 1**, not observed for real. If you want to observe it, the cap needs raising (O3).
- **Gemini embeddings:** one embedding per entry (mode `entries`) for the images above plus the determinism check; records latency per call and quota used. Cost is cents and well inside 1,000/day.
- **Anthropic:** the commentary calls triggered by two scoring closes and one final podium start (≈ 5–10 calls); records latency per call, refusals, fallbacks. Anthropic's account rate limits for this key have **not been checked**; read them in the Console before the run (O4).
- Data source for provider latency: the API's own `GET /api/admin/providers` (p50/p95 over the last 200 calls, success/failure counts, circuit state), polled before and after each step. Whether `LatencyStats` is also kept for embeddings and commentary is **not verified**; if it isn't, P4 records those timings in the runner from the observable attempt and round transitions.

## 7. Measurements

| Where | What | How |
|---|---|---|
| Client (Gatling) | Response-time percentiles per request type (join, `/me` 200 vs 304, attempt POST, stage, admin), throughput, errors by `code`, Generate→visible as a custom timer | Gatling HTML report + `simulation.log`, kept in the git-ignored `perf/target/` |
| API, built in | Per-provider p50/p95, failures, circuit state, slot use | `GET /api/admin/providers` |
| API, JVM | Threads (platform vs virtual), heap, GC pauses, CPU, `http.server.requests` | A config-only `perf` Spring profile (`application-perf.yml`) that exposes the actuator `metrics` endpoint. Prod keeps `health` only. **Needs owner approval, see O5.** |
| API, deep dive | Engine-thread wait and snapshot time (H1, H2), pinning (H3), allocation | Java Flight Recorder: `-XX:StartFlightRecording=filename=…,settings=profile` via `JAVA_TOOL_OPTIONS`; read with `jfr summary` / `jfr print` (events `jdk.VirtualThreadPinned`, `jdk.GCPhasePause`, `jdk.JavaMonitorEnter`). No new dependency. |
| Host | CPU and memory of the API container | `docker stats` sampled by the wrapper script |

### Proposed gates (owner to confirm, O6)

Already in SPEC §13 / PLAN I2: p95 Generate→image ≤ 15 s at 100 players; close→scored ≤ 15 s; no errors on `fake`. Proposed additions, not decided: p95 of `/api/me` and stage polling under a stated limit; zero `INTERNAL_ERROR`; engine-thread p99 wait under a stated limit during S2/S3; heap and thread count flat over S5. **Numbers are left for the first S2 baseline instead of guessed.**

## 8. Environment

- **Where the API runs:** Docker Compose with CPU and memory limits set to the production size, so the knee means something. A Mac with all cores overstates capacity. **The Railway service size is not in the repo; O7 asks for it.**
- **Where Gatling runs:** same machine, outside the container, on its own JVM. At 400 virtual users the load generator competes for CPU with the API, so the runner records its own CPU and the plan flags any run where it is above ~70 %. If that happens, lower the rate or move the generator to another machine on the LAN.
- **Profiles:** `fake` for S1–S6; no profile + WireMock for S7; no profile + real keys for S8.
- **Phone-realistic polling:** ETag/304 on `/api/me` as in `LoadTest.java`.

## 9. Delivery steps

Each step is its own branch in `prompt-battle-api` (D-028), starts only after approval, and ends with output shown, not just claimed.

| Step | Branch | Content | Gate |
|---|---|---|---|
| P0 | `docs/performance-testing` (this one, parent repo) | This plan, D-030 | Owner approves, answers O1–O8 |
| P1 | `perf/gatling-harness` | `perf/` project, S1, S2 ported from `LoadTest.java`, safety guard (loopback/private only), `scripts/perf.sh`, `.gitignore` for reports; verify plugin/JDK 25 and the `X-Forwarded-For` question | S2 on `fake` reproduces `LoadTest.java`'s numbers within noise |
| P2 | `perf/load-shapes` | S3, S4, S5, S6; `perf` profile; JFR wrapper; `docker stats` sampler | A baseline report: knee and first bottleneck, H1–H5 answered with data |
| P3 | `perf/provider-faults` | WireMock stubs and S7 | Each fault in §6 has an expected behaviour and a pass/fail |
| P4 | `perf/real-probe` | S8 with the 40-image cap and budget guard | One real run, numbers in a report |
| P5 | `docs/performance-report` (parent) | `docs/reports/PERF-<date>.md`, RUNBOOK/README commands, update D-030 | Results recorded; any tuning proposed as its own decision |

**Out of scope:** changing thread configuration, adding a second instance, a database or cache, load testing the UI (browser rendering), deployed environments.

## 10. Open points for the owner

| # | Question | Recommendation |
|---|---|---|
| O1 | Keep `LoadTest.java` (full game flow and gates) next to Gatling, or port it to Gatling later and delete it? | Keep both for now; port only if the two drift. |
| O2 | Approve the new dependencies in `prompt-battle-api/perf/` only: `gatling-charts-highcharts` 3.16.1, `gatling-maven-plugin` 4.22.3, `wiremock-standalone` 3.13.2. | Approve, pinned, separate pom. |
| O3 | Is the 40-image cap firm even for the BFL ladder? It cannot show 429s past 24 concurrent. | Keep 40; rely on Layer 1 for 429. |
| O4 | What are the Anthropic and BFL account rate limits and spending limits for the keys we use? | You read them in the consoles; I don't guess them. |
| O5 | OK to add `application-perf.yml` (config only, exposes actuator `metrics`, never active by default) to the API? | Yes; no new dependency. |
| O6 | Which numeric gates beyond SPEC §13 do you want (polling p95, engine wait, memory trend)? | Decide after the S2 baseline. |
| O7 | Production size (CPU/memory) of the Railway service, to size the container limits. | Needed before S4 means anything. |
| O8 | Is S5 (45-minute soak) worth its time, or should it be 15 minutes? | 45 min once, since H2 (snapshot growth) is the likeliest bottleneck. |
