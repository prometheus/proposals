## Transfer classic histograms as Native Histograms with Custom Buckets

* **Owners:**
  * György (krajo) Krajcsovits [@krajorama](https://github.com/krajorama/) <[gyorgy.krajcsovits@grafana.com](mailto:gyorgy.krajcsovits@grafana.com)>

* **Implementation Status:** `Not implemented`

* **Related Issues and PRs:**
  * [Issue-20236: Scrape: append native histogram stale markers for native histograms](https://github.com/prometheus/prometheus/issues/20236)
  * [PR-20261: scrape: preserve native histogram stale marker types](https://github.com/prometheus/prometheus/pull/20261)

* **Other docs or links:**
  * [Native Histograms specification](https://prometheus.io/docs/specs/native_histograms/)
  * [Remote-Write 2.0 specification](https://prometheus.io/docs/specs/prw/remote_write_spec_2_0/)
  * [PROM-31: Store and query classic histograms as native histograms with custom buckets](./0031-classic-histograms-stored-as-native-histograms.md)
  * [PROM-105: Querying native histograms as classic histograms in PromQL](https://github.com/prometheus/proposals/pull/105)

> TL;DR: Transferring classic histograms as Native Histograms with Custom Buckets (NHCB) is more efficient than transferring them as classic histograms. This proposal explains how to achieve it.

## Why

In an experiment at Grafana Labs it was shown that transferring NHCB over the wire instead of classic histograms reduced the bandwidth by 22% without noticeable degradation in the sender (Grafana Alloy), which saves money on cross-zone transfers. The experiment used Remote-Write 2.0 in both the baseline and the test. Also, transferring NHCB is atomic, so there cannot be partial information loss as with independent classic histogram series.

### Pitfalls of the current solution

* Transferring classic histograms is inefficient and not atomic.
* Migrating to NHCB outright is a breaking change: queries, rules and dashboards must be rewritten, even with [PROM-31: Store and query classic histograms as native histograms with custom buckets](./0031-classic-histograms-stored-as-native-histograms.md).
* PROM-31 does not cover histograms that have both an exponential native histogram and a classic histogram. The NHCB cannot be stored next to the exponential native histogram, so the classic histogram is lost and cannot be recreated on the receiver side.

## Goals

Goals and use cases for the solution as proposed in [How](#how):

* The primary goal is for use in [agent mode](https://prometheus.io/docs/prometheus/latest/prometheus_agent/).
* Define the technical solution for using NHCB to transfer classic histograms.
* Define the configuration options for setting up the solution.
* Define the upgrade path for replacing classic histograms with NHCB on the receiver side.
* Document the limitations of the solution.

### Audience

Operators of Prometheus. Observability departments.

## Non-Goals

* Support for Remote-Write 1.0.
* Solve [OM 2.0: Federation: allow distinguishing classic histograms and NHCB](https://github.com/prometheus/OpenMetrics/issues/312), although we will discuss federation.

## How

1. Let the user configure the following:
   1. The configuration option `wrap_classic_in_nhcb`, available globally and per scrape config, enables wrapping classic histograms in NHCB.
   2. The global configuration option `wrap_classic_in_nhcb_label` defines what label name to use; it defaults to `__unwrap_nhcb__`.
2. During scrape parsing, if `wrap_classic_in_nhcb` is enabled, do the following:
   1. The scrape cache needs to keep track of the type of the series (float/native histogram) and also keep track of classic histogram buckets, otherwise known as [custom values](https://prometheus.io/docs/specs/native_histograms/#custom-values) for NHCBs (1).
   2. If the metric is not a histogram, the feature does nothing further.
   3. If the histogram only has exponential buckets or it is already an NHCB, the feature does nothing further.
   4. If the histogram only has classic buckets:
      1. If `convert_classic_histograms_to_nhcb` is disabled, then replace the classic histogram with an NHCB and set the configured label with value `classic`.
      2. If `convert_classic_histograms_to_nhcb` is enabled, but `always_scrape_classic_histograms` is disabled, then replace the classic histogram with an NHCB. No label needs to be attached in this case.
      3. If both `convert_classic_histograms_to_nhcb` and `always_scrape_classic_histograms` are enabled, then replace the classic histogram with an NHCB and set the configured label with value `both`.
   5. If the histogram has both exponential and classic buckets:
      1. If `always_scrape_classic_histograms` is disabled, then this feature does nothing.
      2. If `always_scrape_classic_histograms` is enabled, then replace the classic histogram with an NHCB and set the configured label with value `classic`. On the receiver the NHCB and the exponential histogram would share one series name, so the value must be `classic` (the NHCB is turned into classic series), never `both`. The `convert_classic_histograms_to_nhcb` setting is irrelevant here.
3. During staleness detection for scrape configs where `wrap_classic_in_nhcb` is enabled:
   1. Scrape must emit the correctly typed staleness marker (see [Issue 20236](https://github.com/prometheus/prometheus/issues/20236)), which means a float staleness marker for float series and a native histogram staleness marker for native histogram series.
   2. For NHCB histograms, the staleness marker must contain the custom values (2), so that the receiver can generate the correct staleness marker for the classic histogram series. Custom values may be omitted for series that don't carry the `wrap_classic_in_nhcb_label`.
4. In the Remote-Write receiver, let the user enable the feature and set the same label name via the CLI flags `--web.remote-write-receiver.unwrap-classic-in-nhcb` and `--web.remote-write-receiver.unwrap-classic-in-nhcb-label` (defaults to `__unwrap_nhcb__`). What the feature does depends on whether the label is attached to a metric and what its value is:
   1. No label: feature does nothing. In particular when the user has migrated to NHCB in storage, the feature has no overhead, since NHCB will be stored as is.
   2. Label value is `classic`: drop the label. If the sample is an NHCB, then convert it to a classic histogram and drop the NHCB; otherwise pass it through.
   3. Label value is `both`: drop the label. If the sample is an NHCB, then convert it to a classic histogram and keep the NHCB as well; otherwise pass it through.
   4. Label value is other: log a warning, but otherwise the feature does nothing.

Whenever the receiver converts an NHCB to a classic histogram, the `le` labels must be formatted as Prometheus 3.x scrape formats them.

(1) The memory overhead in the scrape cache is kept to a minimum. The proposed solution is to store the type of sample in the highest 8 bits of the `cacheEntry.lastIter uint64` field: 0 for floats, 1, 2 for integer and float exponential native histograms, 3, 4 for integer and float NHCB. This can already solve [Issue 20236](https://github.com/prometheus/prometheus/issues/20236). For keeping the custom values, replace `cacheEntry.st *stCache` with a pointer to a more generic struct. Note that all series of a metric family normally have the same custom values, and these rarely change, so consecutive histograms in the same scrape can share one deduplicated copy.

(2) The [Native Histograms specification](https://prometheus.io/docs/specs/native_histograms/#staleness-markers) says that in a histogram staleness marker, where the `sum` is the special stale NaN value, all other fields are ignored. It also says that all versions of a staleness marker (float, integer histogram, float histogram) must be treated as equivalent by the TSDB. This needs to be relaxed for this use case: the custom values of an NHCB staleness marker must be preserved and be meaningful, so that they can be sent over Remote-Write 2.0.

The feature will store/transfer NHCB, a kind of native histogram, even if the configuration option `scrape_native_histograms` is disabled. The option `scrape_native_histograms` is about the scrape, not storage/transfer.

## Modes

### Agent mode

In agent mode the Prometheus agent scrapes metrics and sends them to a Remote-Write receiver.

To enable the feature for transferring classic histograms as NHCB, the following steps need to be taken:

1. Ensure that Remote-Write 2.0 protocol is used between the agent and the receiver.
2. Ensure that `send_native_histograms` is enabled in the `remote_write` config of the agent. Otherwise all histograms, including the wrapped NHCBs, are silently not sent. Note that if the option was disabled before, enabling it also starts sending the agent's exponential native histograms.
3. Enable the feature with `--web.remote-write-receiver.unwrap-classic-in-nhcb` on the receiver.
   * Optionally set `--web.remote-write-receiver.unwrap-classic-in-nhcb-label` on the receiver. The label name must not conflict with any existing label name used by your metrics.
4. Stop the agent (3).
5. Configure the feature in scrape by enabling the `wrap_classic_in_nhcb` scrape configuration.
   * Optionally set the global `wrap_classic_in_nhcb_label` configuration option to the same label name as on the receiver.
6. Start the agent.

(3) When the feature is enabled while the agent is running, it means that the agent starts tracking NHCB series instead of classic histogram series, which are different time series. This in turn means that *the original series will be discontinued and get a staleness marker*. On the receiver side the new NHCB series are unwrapped to classic histogram series, so there is no change; however, the staleness markers would still be inserted, causing a small discontinuity. Stopping the agent clears the in-memory state (scrape cache) and thus avoids sending the staleness markers.

#### Agent mode limitations

1. The agent must use Remote-Write 2.0 with `send_native_histograms` enabled, and the receiver must be a Prometheus Remote-Write receiver with the feature enabled. Any other receiver stores the NHCB with the extra label instead of classic histogram series.
2. The receiver must be configured before the agents, and the agents must be stopped while their configuration is changed, otherwise the receiver sees staleness markers for the original series, see footnote (3).
3. The scrape cache holds the type and the custom values of NHCB series, which adds a small memory overhead, see footnote (1).
4. The transfer is atomic, but for the label values `classic` and `both` the receiver converts the NHCB back into separate classic histogram series, so atomicity does not extend to storage.
5. For a histogram exposed with both exponential and classic buckets, only the label value `classic` is possible, because the NHCB cannot be stored next to the exponential histogram under the same series name.
6. The feature depends on scrape emitting correctly typed staleness markers ([Issue 20236](https://github.com/prometheus/prometheus/issues/20236)) and on the relaxation of the Native Histograms specification described in footnote (2).

### Server mode

Enabling `wrap_classic_in_nhcb` means that the server tracks NHCB series instead of classic histogram series, which means different time series.

#### Server mode limitations

1. Queries over the classic histograms no longer work and the user has to change their rules and dashboards, unless they employ [PROM-105: Querying native histograms as classic histograms in PromQL](https://github.com/prometheus/proposals/pull/105) via the `--enable-feature=promql-native-histograms-as-classic` and `--query.convert-classic-histograms-from=nhcb` CLI flags.
2. The new series have an extra label, `__unwrap_nhcb__` by default, which might break some PromQL queries, in particular ones using the `without` modifier or ones depending on label matching between series.
3. In general it is not advised to use this feature in server mode.

### Federation

[Federation](https://prometheus.io/docs/prometheus/latest/federation/) is out of scope.

That said, when a Prometheus server exposes histograms, it always converts NHCB to classic histograms, thus the information about the storage format is lost. A similar feature to this proposal could be considered to attach a label to the exposed metrics and to take it into account when scraping.

## Alternatives

### Do nothing

The only drawback is missing out on bandwidth reduction and atomicity in transfer.

### Use predefined label

A predefined label may clash with a user's existing label.

### Use relabel config on the scraper side for all series

In this alternative, the user would enable NHCB conversion with `convert_classic_histograms_to_nhcb` and all series would get the new label with a value of `classic` or `both` via relabeling. The receiver side would stay mostly the same, except it needs to check the new label for all series to be able to drop it.

The scrape implementation still has to change:

* Histograms that only have classic buckets and need to be unwrapped into classic histograms face the same issue with staleness markers as the proposed solution.
* When `convert_classic_histograms_to_nhcb` is enabled and a histogram has both exponential and classic buckets, no NHCB is created currently. If the user wants to keep the classic histograms, they have to enable `always_scrape_classic_histograms`; however, that also means that all classic histograms come back, even for histograms without exponential buckets. This defeats the purpose of the feature, which is to transfer only NHCBs.

### Use HTTP header

Doesn't offer the granularity of a per-series label.

### Convert to NHCB before sending in the queue manager

This is even more complicated than the proposed solution.

**1. It's an N:1 aggregation, not a 1:N expansion.**
The existing `convert_nhcb_to_classic` option in the queue manager is simple: one NHCB sample becomes N float samples. Each sample is handled on its own, and the only state is a cache of bucket layouts. Classic→NHCB is the reverse. All `_bucket`, `_count` and `_sum` samples of one histogram at one timestamp must be collected before anything can be sent, which means buffering and grouping state inside the queue manager.

**2. The queue manager can't reliably tell which series belong to a histogram.**
In the WAL, `foo_bucket{le="..."}`, `foo_count` and `foo_sum` are separate float series with no link between them. Scrape-time conversion knows the type from the parser. The queue manager would have to rely on one of:

* WAL metadata records, which exist only with `--enable-feature=metadata-wal-records`;
* the `__type__` label, which exists only with type-and-unit labels;
* name suffixes, which are unreliable: summaries also have `_count`/`_sum`, and any gauge can be named `*_bucket`.

**3. It can't know when a histogram is complete.**
A single scrape commit currently writes its float samples as one WAL `Samples` record, so grouping within a record works for scraped data. That's a side effect of how the head appender works, not a guarantee. It doesn't hold for rule evaluation, the remote-write or OTLP receivers, agent mode, appender batches split by a sample type change, or `write_relabel_configs` dropping some buckets. The options are then:

* send partial or incorrect histograms;
* drop them;
* hold samples back across records, which adds delay and memory and still gives no guarantee.

**4. Every output histogram needs a new series that doesn't exist in the WAL.**
Each NHCB needs a made-up series ref and label set. That ref has to work with sharding (`shardKey`, `shard_by_labels`), `seriesLabels`/`droppedSeries`, and the series cleanup in `UpdateSeriesSegment`. All of these currently assume one WAL ref maps to one output series.

**5. Many edge cases would need defined behavior:**

* stale markers: a histogram is stale only when all its parts are stale;
* start timestamps;
* exemplars on `_bucket` series, which need to move onto the NHCB;
* parsing `le`, and handling non-monotonic buckets or a missing `+Inf`;
* rewriting metadata;
* dropping the original classic series;
* interaction with `send_native_histograms` and the stateless remote-write modes, where `convert_nhcb_to_classic` is already rejected.

**6. It partly defeats the point of NHCB.**
NHCB's main advantage is that a histogram is written in one piece. Rebuilding it from separate float samples after they've been written gives up some of that.

**7. Existing features already cover the use cases.**

* *Classic locally, NHCB remotely:* scrape with `convert_classic_histograms_to_nhcb: true` and `always_scrape_classic_histograms: true` so both forms are stored, then drop the classic series in `write_relabel_configs`. With type-and-unit labels, match on `__type__="histogram"` and `__name__=~".+_(bucket|count|sum)"`. The cost is storing each histogram twice locally.
* *NHCB locally, classic for some endpoints:* store NHCB only and set `convert_nhcb_to_classic` on the remote-write endpoints that need classic histograms.

In general: convert classic→NHCB at ingestion, where the histogram's structure is known, and turn it back into classic at the edge if needed, which loses nothing. The queue manager is the wrong place to rebuild structure that the WAL no longer has.

## Action Plan

The tasks to do in order to migrate to the new idea.

* [ ] Make scrape emit correctly typed staleness markers: [Issue-20236](https://github.com/prometheus/prometheus/issues/20236), [PR-20261](https://github.com/prometheus/prometheus/pull/20261).
* [ ] Update the Native Histograms specification so that the custom values of an NHCB staleness marker are preserved and meaningful.
* [ ] Implement the receiver side.
* [ ] Implement the scrape side.
