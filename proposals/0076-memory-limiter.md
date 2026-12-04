## Memory Limiter

* **Owners:**
  * @dashpole

* **Implementation Status:** `Not implemented`

* **Related Issues and PRs:**
  * https://github.com/prometheus/prometheus/issues/17109
  * https://github.com/prometheus/prometheus/issues/13939
  * https://github.com/prometheus/prometheus/issues/11306
  * https://github.com/prometheus/prometheus/issues/16917

* **Other docs or links:**
  * Promcon 2025 - Scrape Trolley Dilemma talk (credit to @bwplotka)
    * [YouTube Recording](https://www.youtube.com/watch?v=ulHQUCarjjo)
    * [Slides](https://docs.google.com/presentation/d/1jKrUklPdAor9292HrPWtJkIa6ruUhOGo9IFO7fNj-DE/edit?slide=id.p#slide=id.p)

> TL;DR: This proposal introduces a Memory Limiter for Prometheus. It allows the server to proactively and gracefully apply mitigations (such as pausing compaction, pausing recording rules, and dropping scrapes or rejecting OTLP metrics) when memory usage approaches configured limits, preventing out-of-memory (OOM) crashes.

## Why

Memory exhaustion is a common cause of Prometheus crashes (OOM kills). This can be triggered by many factors:
- Spikes in scrape load or metric cardinality (e.g., new workloads spun up in Kubernetes).
- Expensive PromQL queries or recording rules.
- High volume of incoming OTLP metrics, remote write, remote read, or federation requests.
- TSDB compaction requiring significant memory.

When Prometheus runs out of memory and crashes, it causes total monitoring unavailability, affecting all targets and users.

### Pitfalls of the current solution

Current mitigations are fragmented and often static:
- `sample_limit` applies on a per-scrape basis and requires prior knowledge of target sizes.
- There is no global mechanism to coordinate load shedding across different sources of memory usage (scrapes, OTLP, rules, etc.).
- Relying on OS-level boundaries (like cgroup limits) guarantees a hard crash of the entire process.

## Goals

- Prevent Prometheus from crashing due to memory exhaustion by applying graceful mitigations.
- Provide a unified global configuration under the runtime section to coordinate load shedding across all subsystems.
- Support both "soft" limits (non-destructive mitigations like pausing compaction) and "hard" limits (destructive mitigations like dropping data).
- Allow operators to enable/disable specific mitigations based on their needs.
- Provide clear debuggability when mitigations are triggered.

### Audience

Prometheus operators running in memory-constrained environments who need to protect the server from unpredictable memory spikes from various sources.

## Non-Goals

- Fairness and per-job QoS controls are out of scope for the initial implementation.
- This does not address long-term memory leaks. It is designed to handle spikes and overload scenarios.
- This proposal bounds sustained global memory intake across subsystems rather than bounding the peak allocation of any individual scrape. Per-target peak burst bounds remain the responsibility of existing controls like `body_size_limit` (note that `body_size_limit` defaults to `0` / unlimited, so on a default Prometheus instance nothing bounds this peak unless explicitly configured).
- Long-term cardinality growth (where retained time series permanently exceed available RAM) cannot be solved by load shedding alone and belongs in separate proposals (such as per-job label churn limiting in #17109 and selective series head eviction). This proposal focuses on preventing OOM crashes from transient overload and bursts.

## How

The Memory Limiter acts as a proactive circuit breaker. Because post-GC live heap does not decrease when load is shed (skipping scrapes stops new allocations but does not remove existing series from the TSDB Head), the limiter monitors **in-use total memory** (`/memory/classes/total:bytes` minus `/memory/classes/heap/released:bytes` minus `/memory/classes/heap/free:bytes`) relative to `GOMEMLIMIT` (`/gc/gomemlimit:bytes`) via lightweight `runtime/metrics`. Subtracting `/memory/classes/heap/free:bytes` matches how Go's own `memoryLimitHeapGoal` excludes free unscavenged spans: below 95% of `GOMEMLIMIT`, Go's background scavenger disables its memory-limit goal and retains a 10% headroom buffer above the GC goal, so excluding `heap/free` lets the limiter observe GC recovery immediately once temporary scrape buffers are swept rather than waiting on OS scavenging.

By stopping the intake of new scrape responses and unparsed payloads, transient parsing allocations immediately cease. This allows Go's garbage collector to rapidly reclaim temporary buffers on subsequent GC cycles, enabling the server to achieve a dynamic equilibrium where mitigations engage during acute bursts, in-use memory recovers, and normal scraping disengages and resumes cleanly.

Periodically (default `check_interval: 100ms`, consuming ~0.001% CPU at 10 Hz), a background routine calculates the memory pressure ratio:
`pressure_ratio = in_use_memory / GOMEMLIMIT`

The limiter maintains two state thresholds:
* **Soft Limit**: Reached when `pressure_ratio >= soft_limit_ratio` (default `0.70`).
* **Hard Limit**: Reached when `pressure_ratio >= hard_limit_ratio` (default `0.85`), or if Go's runtime GC CPU limiter engages while `pressure_ratio >= soft_limit_ratio`. Because `/gc/limiter/last-enabled:gc-cycle` is a `uint64` cycle counter (where `0` indicates it was never enabled, and Go stores `memstats.numgc + 1` when enabled), latching on GC cycle counts could keep Hard Limit stuck for minutes under Go's 2-minute `forcegcperiod` once allocations stop; meanwhile, `gcCPULimiter` can also fire on idle multi-core hosts at low memory (`runtime/mgclimit.go`). To avoid both pitfalls, the limiter tracks when `/gc/limiter/last-enabled:gc-cycle` advances to a new non-zero value and escalates to Hard Limit only when `pressure_ratio >= soft_limit_ratio`, holding that escalation for a short wall-clock window rather than waiting for additional GC cycles. These default ratios provide a balanced safety margin: 70% triggers early, non-destructive load shedding, while 85% leaves enough remaining heap headroom for Go's garbage collector to reclaim transient memory before hitting an OOM crash.

To prevent rapid oscillation and state flapping during borderline memory spikes, the controller applies internal damping across evaluation cycles before transitioning between states. Furthermore, while starting new on-disk block compactions is paused under the Soft Limit, automatic Head compaction (`db.compactHead` and `db.compactOOOHead` inside `DB.Compact`) and WAL truncation continue uninterrupted, ensuring active Head memory and WAL disk size remain bounded throughout extended mitigation periods.

### Mitigations

Mitigations are divided into non-destructive actions that delay work (Soft Limit) and lossy actions that discard data (Hard Limit):

**At Soft Limit (Delay work without data loss):**
- **Pause Block Compaction**: Skip starting new on-disk block merges (`DB.compactBlocks`) rather than canceling an in-flight merge (avoiding wasted partial compaction work, backoff delays, and livelock under flapping pressure). Automatic head-to-block compaction (`db.compactHead` and `db.compactOOOHead` inside `DB.Compact`) and WAL truncation continue uninterrupted so active Head memory and WAL size remain bounded. Note that because an already-running `DB.compactBlocks` merge holds `db.cmtx` and only checks the DB shutdown channel, an in-flight merge will run to completion before releasing `db.cmtx` (temporarily delaying subsequent head compaction and retention deletion until it finishes).
- **Reject Remote Read & Federation**: Reject incoming remote read and federation requests at HTTP middleware entry in `web/api/v1` and `web` (wrapping outside `remoteReadGate` on `/read` and outside the `/federate` handler) with a 503 Service Unavailable and `Retry-After` header, shedding heavy series materialization overhead. Unlike local recording rules (where missed evaluations create silent permanent data gaps in TSDB), returning a 503 gives callers an explicit fast-fail signal rather than timing out under load. Client retry behavior varies: Prometheus's own remote read client fails immediately on non-2xx without retrying or reading `Retry-After`, downstream scrapers hitting `/federate` treat 503 as a failed scrape (marking federated series stale) and retry on their normal scrape interval, and clients that support 503 retries can back off until load subsides.

**At Hard Limit (Discard work to prevent crashes):**
- **Fail Scrapes**: Skip scrapes to prevent allocation of memory for new samples. Specifically, within `scrapeLoop.scrapeAndReport`, the memory limit check runs before calling `sl.scraper.scrape(ctx)`: when tripped, it sets `scrapeErr = errMemoryLimitExceeded` and skips the HTTP fetch and `readResponse` buffer allocations while preserving Prometheus's existing order where `sl.appender()` and `defer sl.report(...)` run after the HTTP phase (so slow scrapes never hold open storage appenders during network I/O). Once `app` is acquired and `defer sl.report(...)` is registered (recording target health, `up = 0`, and `errMemoryLimitExceeded`), the limiter takes an explicit short-circuit return before `app.append([]byte{}, ...)` / `sl.append`. Unlike standard scrape failure paths, this skips walking `seriesPrev` to append per-series staleness markers, preventing a synchronized WAL append storm when memory is exhausted and letting values carry forward under the standard 5-minute lookback. Crucially, this skip path **must preserve the existing `scrapeCache`** (bypassing cache flush/eviction paths); clearing the cache on a skipped scrape would trigger a severe re-allocation storm when scraping resumes upon recovery, defeating the limiter's purpose.
- **Reject OTLP & Remote Write**: Reject incoming OTLP and remote write requests with a 503 and a jittered `Retry-After` header (to avoid synchronized client retry storms). Because `storage/remote.NewWriteHandler` delegates to `client_golang`'s `remoteapi.NewWriteHandler`, whose `SnappyDecodeMiddleware` reads and decompresses the request body before calling `writeHandler.Store()`, the limiter middleware must wrap outside these handlers in `web/api/v1` and `web` so requests are rejected before reading or decoding the body.
- **Pause Recording Rules**: Pause evaluation of recording rules (alerting rules are not paused). Because missed evaluations leave permanent data gaps, this is treated as lossy. To prevent dependent alerting rules from silently resolving when lookbacks expire, only recording rules with **no local dependent rules** are paused. Because Prometheus's existing `Rule.NoDependentRules()` only checks forward declaration order within a single rule group (`rules/group.go`), implementation requires a manager-wide cross-group dependency graph across all loaded groups and files (such as kube-prometheus mixins where alerting rules live in separate groups). Skipped rules must preserve `seriesInPreviousEval` untouched so pausing does not emit staleness markers. Because Prometheus cannot detect when external evaluation engines (such as Thanos Ruler or centralized alerting architectures) depend on derived rules over Remote Read or Federation, operators running distributed alerting pipelines are strongly advised to disable this mitigation (`enforcement.pause_recording_rules: false`).

### Configuration

The configuration is placed under the runtime configuration section alongside gogc, and provides granular toggles for specific mitigations.

```yaml
runtime:
  memory_limiter:
    # Time between checks of memory pressure ratio. Recommended value is 100ms.
    check_interval: 100ms

    # Fraction of GOMEMLIMIT (in-use memory) at which non-destructive mitigations engage.
    soft_limit_ratio: 0.70

    # Fraction of GOMEMLIMIT (in-use memory) at which destructive mitigations engage.
    hard_limit_ratio: 0.85

    # Granular controls to enable/disable specific mitigations
    enforcement:
      # Soft Limit
      pause_block_compaction: true
      reject_remote_read: true
      reject_federation: true
      # Hard Limit
      fail_scrapes: true
      reject_otlp: true
      reject_remote_write: true
      pause_recording_rules: true
```

Like other fields under `runtime:`, `runtime.memory_limiter` is hot-reloadable (for example, flipping `pause_block_compaction` to `false` on reload immediately unpauses block compaction). Partial `enforcement:` YAML overrides must preserve default `true` values for unspecified toggles rather than zeroing them to `false`. In Agent Mode (`--agent`), server-only toggles (such as Soft Limit toggles and `pause_recording_rules`) are treated as no-ops rather than validation errors.

#### Relationship to Existing Scrape Limits

Prometheus already provides per-scrape and per-job limits: `body_size_limit`, `sample_limit`, `label_limit`, `label_name_length_limit`, `label_value_length_limit`, and `target_limit`.

These existing limits are **static per-target bounds**: they protect against individual misconfigured or malicious endpoints returning massive payloads. However, they cannot coordinate load shedding across thousands of concurrent targets or protect against aggregate memory spikes when many normal-sized targets are scraped concurrently or when memory is consumed by other subsystems (rules, compactions, remote traffic).

The Memory Limiter complements existing limits:
* `body_size_limit` can bound response buffer allocations for individual targets, though it defaults to `0` (unlimited). Meanwhile, `sample_limit` bounds ingested sample count into the TSDB Head but cannot bound response allocation, as it is evaluated in the parser loop after `readResponse` has already buffered the entire decompressed response body in memory.
* The Memory Limiter provides global, dynamic circuit-breaking to protect the overall Go runtime memory budget under aggregate load spikes across all subsystems.

#### Relationship to Go Runtime Parameters and Capacity Planning

The limiter follows a simple rule: **it reads runtime parameters, but never writes them.** Both `GOMEMLIMIT` and `GOGC` (`runtime.gogc`) are treated purely as read-only **inputs**. The limiter manages application load while letting the Go runtime natively manage memory and garbage collection scheduling.

Unlike designs that derive or lower `GOMEMLIMIT` from configured memory thresholds, Prometheus continues to automatically set `GOMEMLIMIT` from `--auto-gomemlimit` (defaulting to 90% of total container memory), and the limiter reads this value directly. This ensures that enabling the memory limiter never silently reduces the available memory budget or forces unnecessary GC CPU churn to defend an artificially lowered heap ceiling.

Importantly, `runtime/metrics` exclusively tracks memory managed by the Go runtime allocator (heap, goroutine stacks, runtime metadata). It excludes off-heap memory, such as mmap'd TSDB chunk files and kernel page cache. The reserve buffer between `GOMEMLIMIT` and the hard container cgroup limit (the 10–20% buffer preserved by `--auto-gomemlimit`) is specifically intended to absorb this off-heap and mmap'd footprint.

If `GOMEMLIMIT` is unset (returning `math.MaxInt64` in `runtime/metrics`, which occurs if `--no-auto-gomemlimit` is passed without an explicit `GOMEMLIMIT` environment variable or if auto-detection fails), Prometheus will **fail to start** with an explicit error rather than operating with a silently inert limiter where `pressure_ratio ≈ 0`. Because `config.LoadFile` runs before `memlimit.Set` (and also runs inside `promtool check config`), this validation must happen in `cmd/prometheus/main.go` after `memlimit.Set` rather than during config parsing. In addition, the limiter loop re-reads `/gc/gomemlimit:bytes` on every check tick (updating `prometheus_memory_limiter_limit_bytes` accordingly) so dynamic updates from `--auto-gomemlimit.refresh-interval` (e.g., Vertical Pod Autoscaler) take effect automatically.

##### Baseline Capacity & `GOGC` Tuning

Because Go triggers garbage collections based on target heap expansion over the surviving live set (`live_heap * (1 + GOGC/100)`), the limiter can only remain disengaged during steady-state operation if normal GC oscillations do not breach the Soft Limit threshold:
`live_heap * (1 + GOGC/100) < soft_limit_ratio * GOMEMLIMIT`

At Prometheus's default settings (`GOGC=75`, via `DefaultGoGCPercentage` in `config/config.go`, and `soft_limit_ratio: 0.70`), Go permits the heap to grow by 75% between collections (`1 + 75/100 = 1.75x`). Thus, to avoid engaging soft load shedding during normal operations, an operator's gross baseline live heap must remain below **40% of `GOMEMLIMIT`** (`0.70 / 1.75`, before accounting for non-heap runtime overhead such as goroutine stacks and runtime metadata).

If persistent time-series growth pushes baseline live heap above this 40% boundary, operators have three clear ways to adapt without the limiter needing complex runtime heuristics:
1. **Provision more container memory:** Increases total available RAM to support higher baseline time series cardinality.
2. **Statically lower `GOGC`:** Configuring `runtime.gogc: 50` compresses allowable heap expansion between collections, raising the clean baseline live heap ceiling from 40% up to ~46% of `GOMEMLIMIT` at the cost of additional GC CPU usage.
3. **Raise limit ratios:** Increasing `soft_limit_ratio` creates extra breathing room before non-destructive delays engage.

Running with `GOGC=off` (`runtime.gogc: -1`) is unsupported when `--enable-feature=memory-limiter` is enabled: Go lets dead heap grow to ~97% of `GOMEMLIMIT` before collecting and disables `forcegcperiod`, which trips Hard Limit at 85% and deadlocks recovery once allocations stop. Like an unset `GOMEMLIMIT`, Prometheus fails startup and rejects config reloads when `GOGC < 0`.

### Feature Flag

While the feature is experimental, the Memory Limiter will be gated behind a command-line feature flag: `--enable-feature=memory-limiter`, and will follow the usual process for feature graduation.

If this flag is absent, the memory limiter will not be active and the configuration block will be ignored, even if configured in the prometheus configuration.

### Debuggability and User Experience

Understanding that data is missing or delayed and *why* is critical. This feature caters to two personas:

**1. The Application Owner:**
Application owners need to understand why their specific application failed to be scraped or why their OTLP metrics were rejected.
* **Up Metric:** The `up` metric for their dropped target will record a `0`.
* **UI /targets Page:** A descriptive scrape error (e.g., `memory limit exceeded`) will be attached to the target's state.
* **OTLP/Remote-Read/Remote-Write Rejections:** Requesting clients receive a 503 Service Unavailable error with a `Retry-After` header indicating overload. OTLP and Remote Write clients can back off and retry using `Retry-After`, while Prometheus's own remote read client fails fast on non-2xx responses.

**2. The Prometheus Server Operator:**
Server operators need to understand the global impact of mitigations, including:
* **Limiter State & Thresholds:** [New] Introduces a boolean gauge, `prometheus_memory_limiter_active{limit="soft|hard"}`, indicating when mitigations are currently engaged, alongside `prometheus_memory_limiter_limit_bytes{limit="soft|hard"}` to expose the evaluated byte thresholds. Because Soft Limit mitigations remain engaged during Hard Limit, `prometheus_memory_limiter_active{limit="soft"}` stays `1` whenever `{limit="hard"}` is `1` (so soft-limit alerts do not falsely resolve on escalation). Because configured percentage ratios (e.g., `0.70`) vary across servers and `--auto-gomemlimit` detects container RAM dynamically, exposing explicit byte limits allows operators managing large fleets to build unified alerts and dashboards without fine-tuning queries per server configuration. Following Prometheus conventions against exporting pre-calculated percentage ratios, and because `cmd/prometheus/main.go` configures `collectors.NewGoCollector` with `MetricsGC` and `MetricsScheduler` rather than `MetricsMemory`, operators monitor real-time memory pressure against these thresholds using existing `go_memstats_*` metrics already exposed on `/metrics` (comparing `go_memstats_sys_bytes - go_memstats_heap_idle_bytes`, which excludes both `heap/released` and `heap/free`, against `prometheus_memory_limiter_limit_bytes` and `go_gc_gomemlimit_bytes`).
* **Compaction Status:** [Existing] Relies on `prometheus_memory_limiter_active{limit="soft"}` alongside existing `prometheus_tsdb_blocks_loaded` to observe block compaction backlog (without adding a separate compaction pause gauge or counter, since `prometheus_tsdb_compactions_skipped_total` only increments when `db.autoCompact` is disabled).
* **Scrape Skips:** [New] `prometheus_target_scrapes_skipped_total`: Tracks how many scrapes the server has skipped.
* **Rule Evaluation Pipeline:** [New] `prometheus_rule_evaluations_skipped_total` (labeled `rule_group`, matching `prometheus_rule_evaluations_total`): Tracks individual independent recording rule evaluations skipped due to memory limits (existing missed metrics only increment when group ticks fall behind schedule, and mixed groups still evaluate alerting or dependent rules on each tick).
* **Rejected Traffic:** [Existing] `prometheus_http_requests_total`: Tracks rejections of OTLP, remote write, remote read, and federation requests.

## How We Test and Verify

To ensure the limiter protects against OOM crashes without introducing false positives during normal operations, implementation requires the following validation suite:
1. **False-Positive Steady-State Test:** A healthy Prometheus operating at realistic steady-state utilization (<40% gross baseline live heap before non-heap runtime overhead, matching the maximum allowable threshold before default `GOGC=75` oscillations breach the 70% Soft Limit) under continuous scrape and rule evaluation load must remain in normal operating state indefinitely, with `prometheus_memory_limiter_active{limit="soft|hard"}` remaining zero.
2. **Dynamic Equilibrium & Recovery Test:** Under an acute load burst, the server must shed load, stabilize in-use memory below the limit, and return cleanly to `ok` state (with targets returning to `up == 1`) within a bounded recovery window once the burst ends.
3. **Skip-Path Regression Test:** Asserts that a memory-limited skipped scrape performs O(1) appends (reporting `up = 0` without walking `seriesPrev` to emit per-series staleness markers) and preserves the `scrapeCache` without flushing or re-allocating cached series entries.
4. **Compaction Scoping Test:** Drives automatic compaction via `DB.Compact(ctx)` (not manual `DB.CompactHead`, which bypasses `db.autoCompact`) and asserts that when on-disk block compaction is paused by the Soft Limit, head-to-block compaction (`db.compactHead` and `db.compactOOOHead`) and WAL truncation still execute unimpeded, keeping active head memory and WAL disk size bounded.
5. **Cross-Group Rule Dependency & Staleness Test:** Asserts that recording rules queried by alerting or recording rules in another group or file are never paused under Hard Limit, and that pausing an independent recording rule preserves `seriesInPreviousEval` without emitting staleness markers.
6. **Pre-Decode HTTP 503 Rejection Test:** Asserts that memory-limited rejections on Remote Write, OTLP, Remote Read, and `/federate` return HTTP 503 with jittered `Retry-After` while reading zero bytes from the request body (wrapping outside `SnappyDecodeMiddleware` and `remoteReadGate`).
7. **Startup & Live Reload Validation Test:** Asserts that Prometheus fails fast in `cmd/prometheus/main.go` after `memlimit.Set` when `GOMEMLIMIT` is unset (while `promtool check config` still succeeds), rejects startup and config reloads when `GOGC < 0` (`runtime.gogc: -1` or `GOGC=off`), updates limits dynamically on `--auto-gomemlimit.refresh-interval`, hot-reloads `runtime.memory_limiter` changes (including immediately unpausing block compaction when disabled), preserves unspecified `enforcement` defaults on partial YAML overrides, and treats server-only toggles as no-ops in `--agent` mode.

## Future Enhancements

### Reject PromQL Queries

Rejecting expensive PromQL queries (or all queries) when memory pressure is high. This was deferred from the initial proposal because determining which queries to reject is complex, and intermittent query failures make debugging hard.

### Gradual Degradation

Future support for degrading scrape load gradually before the hard limit is reached. Instead of a binary drop-everything approach, the limiter would drop an increasing percentage of scrapes as memory usage approaches the hard limit.

### Fairness and Criticality Mechanisms

The initial implementation of the memory limiter proposed above might inadvertently starve small, critical targets when a noisy neighbor introduces memory pressure. Future iterations could introduce scheduling algorithms like Deficit Round Robin (DRR) to help distribute throttling across targets.

However, purely size-based or cost-proportional fairness schemes fail when target size is anticorrelated with importance—a frequent reality in observability where massive endpoints like `kube-state-metrics` or Prometheus's own `/metrics` endpoint are simultaneously the largest consumers of transient parsing memory and the most critical telemetry during an incident. Because **size does not equal criticality**, future load shedding will need to pair sample count heuristics with explicit Quality of Service (QoS) or priority metadata to prevent noisy neighbors from starving critical infrastructure monitoring.

### Per-Job Controls

Future enhancements could provide support for overriding or specifying memory bounds at the individual scrape-job level. This would grant operators granular control to protect critical monitoring jobs at the expense of less important jobs during memory shortages.
To implement this, Prometheus could leverage Quality of Service (QoS) or criticality metadata (e.g., `severity="critical"`) attached to specific metrics or jobs. This would allow the limiter to intelligently determine which scrapes or series are safe to drop. There is a weighted variant of [DRR](https://en.wikipedia.org/wiki/Deficit_round_robin) that could be used to implement this mechanism.

## Alternatives

1. **Do nothing**: Relying on unhandled OOM kills and OS-level container restarts causes total monitoring unavailability across all targets and queries during memory spikes.
2. **Rejecting only new series ([#16917](https://github.com/prometheus/prometheus/issues/16917), [PR #11124](https://github.com/prometheus/prometheus/pull/11124))**: Instead of dropping the entire scrape, Prometheus would accept updates for time series it already knows about but reject the allocation of *new* series. This violates scrape transactionality, as scrapes should be ingested in full or not at all. Partial ingestion leads to unpredictable query skew (e.g., a success rate query where the success metric is ingested but the newly created error metric is dropped) and breaks fundamental system behavior assumptions. This creates confusing, inconsistent data for the application owner that goes against the principle of least surprise.
3. **Slowing down scrapes**: Dynamically backing off the scrape interval (e.g., from 15s to 60s) for targets under memory pressure. While this might temporarily reduce memory intake, skipping scrapes entirely sends a clearer signal to users (`up = 0`) that something is wrong. Skipping a single scrape is usually acceptable because the query window generally covers at least twice the scrape interval. Conversely, dynamically slowing down scrapes might silently break assumptions users have built into their alerts and recording rules.
4. **Post-GC live heap ratio as the control signal**: Using post-GC retained live heap (`/gc/heap/live:bytes`) instead of total in-use memory to prevent false positives caused by Go's normal garbage collection sawtooth curve. While this accurately measures retained data, it creates a feedback loop problem: skipping scrapes stops new allocations, but it does not remove resident series structures from the TSDB Head. In software experiments, post-GC live heap remains flat when load is shed and only declines when TSDB Head compaction (`Truncate`) eventually executes hours later. Using a live heap sensor would trap the limiter in an extended brownout because the sensor cannot observe the real memory recovery caused by its own load-shedding mitigations.
5. **Forcing manual garbage collections (`runtime.GC()`) or OS page scavenging**: Automatically invoking `runtime.GC()` or manual OS page unmapping (`debug.FreeOSMemory()`) when memory pressure rises to force early memory reclamation before shedding load. Modern Go (since 1.19) already automatically accelerates collection frequency and background memory scavenging (`runtime.bgscavenge`) as total heap approaches `GOMEMLIMIT`. Simply calling `runtime.GC()` adds stop-the-world and mark CPU overhead on top of Go's `GOMEMLIMIT`-aware pacer while leaving freed spans mapped in container RSS until the background scavenger returns them. Furthermore, forcing synchronous OS page unmapping (`debug.FreeOSMemory()`) turns an otherwise smooth background cleaning task into a blocking CPU stall (costing hundreds of milliseconds on large heaps), which can cause CPU thrashing and lock up the scheduler during traffic spikes.
6. **Pressure-driven dynamic scrape limits (`body_size_limit` / `sample_limit`)**: Dynamically scaling down per-target byte or sample limits when memory pressure rises. Exceeding these limits drops the entire scrape, preserving scrape transactionality, but scaling them down dynamically would disproportionately throttle the largest endpoints first. Large endpoints would suffer total outages while smaller endpoints continue scraping unaffected. However, in observability, the largest endpoints are often the most critical (e.g., `kube-state-metrics` or Prometheus's own metrics), and endpoint size does not correlate with lower importance.
7. **Churn-rate heuristic on new series (`scrape_series_added` / `increase(prometheus_tsdb_head_series_created_total[5m])`)**: Triggering load shedding when the rate of newly created time series spikes. While series churn metrics effectively identify long-term cardinality expansion (addressed separately in #17109), churn rate alone cannot detect acute memory pressure caused by transient scrape parsing buffers, large PromQL/rule evaluation sets, or incoming OTLP write bursts when active cardinality is already high and stable. Measuring direct Go runtime memory pressure provides a holistic and immediate protection signal across all allocating subsystems.
8. **Per-mitigation memory ratio thresholds**: Replacing `soft_limit_ratio`, `hard_limit_ratio`, and the boolean `enforcement` toggles with an individual float ratio per mitigation (e.g., `pause_block_compaction_ratio: 0.70`, `fail_scrapes_ratio: 0.85`, with `0` to disable). While this allows staging individual mitigations at distinct pressure levels, it makes common tuning harder (adjusting the soft or hard boundary requires overriding up to seven separate fields instead of one), complicates the 3-state hysteresis controller and the GC CPU limiter fallback (which maps cleanly to the Hard Limit tier), and replaces the two fleet-wide `limit="soft|hard"` threshold metrics with per-mitigation thresholds.

### Complementary Ideas

The following ideas are compatible and complementary with a Scrape Memory Limiter, but do not try to prevent memory exhaustion from scraping. They instead deal with recovering from an OOM crash loop, or target other sources of memory usage:
1. **Automated WAL Deletion on OOM ([#13939](https://github.com/prometheus/prometheus/issues/13939))**: Automatically deleting the Write-Ahead Log (WAL) when Prometheus is recovering from an OOM crash. While this allows the server to eventually start again, it is a reactive measure that still allows the server to crash (causing global monitoring downtime) and forces the deletion of recent data.
2. **Force Head Compaction/WAL Truncation Before Scraping ([#11306](https://github.com/prometheus/prometheus/issues/11306))**: Pausing scraping on startup until the WAL is fully replayed and compacted. This helps break a specific OOM crash cycle during startup but does not prevent the process from exhausting memory during normal operation.
3. **Limit Label Churn / New Series Over Time ([#17109](https://github.com/prometheus/prometheus/issues/17109))**: Introduce a per-instance or per-job configuration that tracks and limits the number of *new* series a specific target can introduce into the TSDB over a given time window. A Scrape Memory Limiter protects the *active heap* from sudden bursts during a scrape, while a label churn limiter protects the *TSDB* from slow cardinality growth memory leaks over time. They are complementary safeguards.
4. **Early TSDB Head Compaction**: Proactively triggering an early TSDB Head compaction when memory pressure builds to flush data to disk and free memory. While this might temporarily relieve pressure, the primary driver of OOMs in sudden-growth scenarios is new series cardinality, not just sample volume. Thus, the new series would immediately cause memory to balloon again.

## Action Plan

To simplify review and merging, implementation will be staged from core controller logic to individual mitigations:

**Stage 1: Controller & Scrape Mitigation**
* [ ] Propose and finalize initial design
* [ ] Expose configuration via feature flag and implement memory tracking logic
* [ ] Implement scrape-abort logic without staleness marker injection (Hard Limit)
  * Metric to add: `prometheus_target_scrapes_skipped_total`.

**Stage 2: Deferrable Mitigations (Soft Limit)**
* [ ] Implement logic to pause/resume on-disk block compaction only
* [ ] Implement Remote Read and Federation request rejection logic with 503 / `Retry-After`

**Stage 3: Lossy Mitigations (Hard Limit)**
* [ ] Implement OTLP and Remote Write request rejection logic at handler entry
* [ ] Implement logic to pause/resume independent recording rules
  * Metric to add: `prometheus_rule_evaluations_skipped_total`.
