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

In an experiment at Grafana Labs it was shown that transferring NHCB over the wire instead of classic histograms reduced the bandwidth required by 22% without noticeable degradation in the sender (Grafana Alloy), which saves money on cross-zone transfers. The experiment used Remote-Write 2.0 in both the baseline and the test. Also, transferring NHCB is atomic, so there cannot be partial information loss as with independent classic histogram series.

### Pitfalls of the current solution

* Transferring classic histograms is inefficient and not atomic.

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
   1. The per scrape config and global configuration option `wrap_classic_in_nhcb` enables wrapping classic histograms in NHCB.
   2. The global configuration option `wrap_classic_in_nhcb_label` defines what label to use, defaults to `__unwrap_nhcb__`.
2. During scrape parsing, if `wrap_classic_in_nhcb` is enabled, do the following:
   1. The scrape cache needs to keep track of the type of the series (float/native histogram) and also keep track of classic histogram buckets, otherwise known as [custom values](https://prometheus.io/docs/specs/native_histograms/#custom-values) for NHCBs (1).
   2. If the metric is not a histogram, the feature does nothing further.
   3. If the histogram only has exponential buckets or it is already an NHCB, the feature does nothing further.
   4. If the histogram only has classic buckets:
      1. If `convert_classic_histograms_to_nhcb` is disabled, then convert the classic histogram to NHCB, drop the classic histogram and set the configured label with value `classic`.
      2. If `convert_classic_histograms_to_nhcb` is enabled, but `always_scrape_classic_histograms` is disabled, then convert the histogram to NHCB and drop the classic histogram. No label needs to be attached in this case.
      3. If both `convert_classic_histograms_to_nhcb` and `always_scrape_classic_histograms` is enabled, then convert the histogram to NHCB, drop the classic histogram and set the configured label with value `both`.
   5. If the histogram has both exponential and classic buckets:
      1. If `always_scrape_classic_histograms` is disabled, then this feature does nothing.
      2. If `always_scrape_classic_histograms` is enabled, then convert the classic histogram to NHCB, drop the classic histogram and set the configured label with value `classic`. On the receiver the NHCB and the exponential histogram would share one series name, so the value must be `classic` (the NHCB is turned into classic series), never `both`. The `convert_classic_histograms_to_nhcb` setting is irrelevant here.
3. During staleness detection for scrape configs where `wrap_classic_in_nhcb` is enabled:
   1. Scrape must emit the correctly typed staleness marker (see [Issue 20236](https://github.com/prometheus/prometheus/issues/20236)), which means is a float staleness marker for float series, a native histogram staleness marker for native histogram series.
   2. For NHCB histograms, the staleness marker must contain the custom values. So that the receiver can generate the correct staleness marker for the classic histogram series. Custom values may be omitted for series that don't carry the `wrap_classic_in_nhcb_label` (2).
4. In the Remote-Write receiver, let the user enable the feature and set the same label name via the CLI flags `--web.remote-write-receiver.unwrap-classic-in-nhcb` and `--web.remote-write-receiver.unwrap-classic-in-nhcb-label` (defaults to `__unwrap_nhcb__`). What the feature does depends on whether the label is attached to a metric and what its value is:
   1. No label: feature does nothing. In particular when the user migrated over to NHCB in storage, the feature has no overhead, since NHCB will be stored as is.
   2. Label value is `classic`: drop the label. If the sample is an NHCB, then convert it to classic histogram and drop the NHCB, otherwise pass through.
   3. Label value is `both`: drop the label. If the sample is an NHCB, then convert it to classic histogram and keep the NHCB as well, otherwise pass through.
   4. Label value is other: log a warning, but otherwise the feature does nothing.

(1) The memory overhead in the scrape cache must be kept at the minimum. Proposed solution is to store the type of sample in the highest 8 bits of the `cacheEntry.lastIter uint64` field: 0 for floats, 1, 2 for integer and float exponential native histograms, 3, 4 for integer and float NHCB. This can already solve [Issue 20236](https://github.com/prometheus/prometheus/issues/20236). For keeping the custom values, replace `cacheEntry.st *stCache` with a pointer to a more generic struct.

(2) The [Native Histograms specification](https://prometheus.io/docs/specs/native_histograms/#staleness-markers) says that in a histogram staleness marker, where the `sum` is the special stale NaN value, all other fields are ignored. It also says that all versions of a staleness marker (float, integer histogram, float histogram) must be treated as equivalent by the TSDB. This needs to be relaxed for this use case: the custom values of an NHCB staleness marker must be preserved and be meaningful, so that they can be sent over Remote-Write 2.0.

The feature will store/transfer NHCB, a kind of native histogram, even if the configuration option `scrape_native_histograms` is disabled. The option `scrape_native_histograms` is about the scrape, not storage/transfer.

## Modes

### Agent mode

In agent mode the Prometheus agent scrapes metrics and sends them to a Remote-Write receiver.

To enable the feature for transferring classic histograms as NHCB, the following steps need to be taken:

1. Ensure that Remote-Write 2.0 protocol is used between the agent and the receiver.
2. Enable the feature with `--web.remote-write-receiver.unwrap-classic-in-nhcb` on the receiver.
   * Optionally set `--web.remote-write-receiver.unwrap-classic-in-nhcb-label` on the receiver. The label name must not conflict with any existing label name.
3. Stop the agent (3).
4. Configure the feature in scrape by enabling the `wrap_classic_in_nhcb` scrape configuration.
   * Optionally set the global `wrap_classic_in_nhcb_label` configuration option to the same label name as on the receiver.
5. Start the agent.

(3) When the feature is enabled while the agent is running, it means that the agent starts tracking NHCB series instead of classic histograms series. Different time series in turn mean that *the original series will be discontinued and get a staleness marker*. On the receiver side the new NHCB series are unwrapped to classic histogram series, so there is no change, however the staleness markers would still be inserted causing a small discontinuity. Stopping the agent clears the in-memory state (scrape cache) thus avoids sending the staleness markers.

### Server mode

Enabling `wrap_classic_in_nhcb` means that the server tracks NHCB series instead of classic histogram series, which means different time series.

1. This means that queries over the classic histograms no longer work and the user has to change their rules and dashboards, unless they employ [PROM-105: Querying native histograms as classic histograms in PromQL](https://github.com/prometheus/proposals/pull/105) via the `--enable-feature=promql-native-histograms-as-classic` and `--query.convert-classic-histograms-from=nhcb` CLI flags.
2. This also means that the new series have an extra label, `__unwrap_nhcb__` by default which might break some PromQL queries, in particular ones using the `without` modifier or ones depending on label matching between series.

In general it is not advised to use this feature in server mode.

### Federation

[Federation](https://prometheus.io/docs/prometheus/latest/federation/) is out of scope.

That said, when a Prometheus server exposes histograms, it always converts NHCB to classic histograms, thus the information about the storage format is lost. A similar feature to this proposal could be considered to attach a label to the exposed metrics and also to be able to take into account during scraping.

## Alternatives

The section stating potential alternatives. Highlight the objections reader should have towards your proposal as they read it. Tell them why you still think you should take this path [[ref](https://twitter.com/whereistanya/status/1353853753439490049)]

### Do nothing

### Use metric relabel config on the sender side

### Use predefined label

### Use HTTP header

## Action Plan

The tasks to do in order to migrate to the new idea.

* [ ] Task one `<GH issue>`
* [ ] Task two `<GH issue>` ...
