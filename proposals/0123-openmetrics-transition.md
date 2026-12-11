## Transition to OpenMetrics

* **Owners:**
  * Björn Rabenstein [@beorn7](https://github.com/beorn7)

* **Implementation Status:** `Partially implemented`

* **Related Issues and PRs:**
  * https://github.com/prometheus/proposals/issues/19
  * https://github.com/prometheus/client_java/pull/615
  * https://github.com/prometheus/client_java/pull/791
  * https://github.com/prometheus/client_python/pull/774
  * https://github.com/prometheus/client_python/issues/438
  * https://github.com/prometheus/client_golang/issues/829
  * https://github.com/prometheus/prometheus/issues/8367

* **Other docs or links:**
  * [Original Google Doc](https://docs.google.com/document/d/1VuUBdRyIDR2uID2j2abWGt6PbWu7o-s06btZgrwH4vQ/edit)
  * [OpenMetrics spec](https://github.com/OpenObservability/OpenMetrics/blob/main/specification/OpenMetrics.md)
  * [2019-05-24_26 Prometheus 2019 Dev Summit 1](https://docs.google.com/document/d/1NQIX78nwBhfLZD3pAb0PK-uBKYqnkzjjVhOQ-kIaEGU/edit#heading=h.51b9wi628xtk)
  * [Prometheus 2019 Dev Summit 2](https://docs.google.com/document/d/1VVxx9DzpJPDgOZpZ5TtSHBRPuG5Fr3Vr6EFh8XuUpgs/edit)
  * [PROM-29: Created Timestamps](./0029-created-timestamp.md)
  * [PROM-60: TSDB Support for Start Timestamp (ST)](./0060-st-storage.md)

> NOTE(bwplotka): This proposal was originally written on 2022-06-24 (in draft/in-progress state) and migrated from the [original Google Doc](https://docs.google.com/document/d/1VuUBdRyIDR2uID2j2abWGt6PbWu7o-s06btZgrwH4vQ/edit) before we had the [unified proposal process](./0001-proposal-process.md), so it does not follow the current template. For new proposals, see [README](../README.md).

## What

Define best practices on how to transition the Prometheus ecosystem to OpenMetrics (OM).

## Why

OpenMetrics (OM) was introduced with some deliberate breaking changes, but the general assumption was that the implications would be mild enough so that the transition would be smooth. Despite content negotiation, a number of serious issues got reported, so that a better plan for the transition is needed.

* https://github.com/prometheus/client_java/pull/615 is an example for many angry users.
* TODO: add more if needed

### Problems with the current state

*(This is for now just a wild collection of reported problems. More structure might be needed.)*

* Content negotiation is a valuable tool to help in the transition. However, the Prometheus server itself always tries to negotiate OpenMetrics. The user cannot change this priority, neither globally nor for specific targets. Instrumentation libraries might or might not offer an opt-in into OM, but even if they do, the instrumented binary might not make this option available to the user of the binary.
* Even with content negotiation being utilized, there has been unclarity what that actually means:
  * The one view is that the instrumentation library should behave "as before" if the classic text format is negotiated, i.e. before the library was converted to support OM (e.g. no `_created` metrics (see below), old-style float formatting (see below), ...).
  * The other view is that content negotiation should have no effect on what's actually ingested into Prometheus. For example, `_created` metrics needed to be created even with the classic text format, and floats still needed to be formatted in OM style. Just other details would follow the classical text format (timestamps in milliseconds, `_total` suffix in HELP and TYPE, ...).
  * TODO: Add link to discussion of the above somewhere in a GH issue.
* The newly added magic suffix `_created` can create name collisions. For example, a counter `foo_total` will automatically create a new metric `foo_created`. If there was an unrelated metric called `foo_created` before, it now collides with the automatically created one.
* The newly added `_created` metrics come as a surprise for many. In the most extreme case, they double the cardinality (if you have only counters). At the same time, they aren't terribly useful for Prometheus as of now. This upsets users because they "pay for nothing". It is easy to drop `_created` metrics via the scrape config, but this is already somewhat advanced usage and, obviously, has to be an option communicated to the users. Many might desire that Prometheus drops these metrics by default (but again, they might be unrelated metrics that end on `_created`, see above). A less relevant, but existing issue exists for users scraping via limited bandwidth: They would like the instrumentation library to not emit `_created` metrics in the first place, so that they don't increase the size of the scrape.
  * `client_java` has recently introduced an option to not emit `_created` metrics (via an env var): https://github.com/prometheus/client_java/pull/791
  * Similar for `client_python`: https://github.com/prometheus/client_python/pull/774 So we do have a pattern here already.
  * https://github.com/prometheus/client_python/issues/438 is a complaint about the bandwidth.
* The now mandatory `_total` suffix for counters creates an obvious breakage for legacy counters not using it (with all the required changes for PromQL queries stored somewhere).
* There is also a more subtle breakage around the `_total` suffix: The *name* of the counter metric now *excludes* the `_total` suffix, i.e. a formerly correctly named counter `foo_total` is now called just `foo` in the HELP and TYPE line, and it is occupying the namespace accordingly. That's a problem if there is a pre-existing non-counter metric called `foo`. This happens not just by bad luck, but there is a moderately common pattern to create a gauge for "the current number of things" together with a paired counter for "the number of things added". For example, you might have a gauge `items_enqueued` for the current number of items in a queue. Then there is a counter `items_equeued_total` for the total number of items ever added to the queue. This pattern even exists in `client_golang` for the Go runtime metrics: `go_memstats_alloc_bytes` vs `go_memstats_alloc_bytes_total`. This pattern is plainly impossible in OM.
  * https://github.com/prometheus/client_golang/issues/829 is the relevant `client_golang` issue with a bit of discussion of possible solutions (but only less than ideal options so far).
* OM has some requirements for the float formatting in the `le` and `quantile` label values where instrumentation libraries have followed a variety of approaches in the past. Some instrumentation libraries therefore have to change the float formatting here, which creates new time series during the transition and requires the user to adjust PromQL queries. This is most relevant for `client_golang`.
  * Example for reported issue: https://github.com/prometheus/prometheus/issues/8367
* Migrating the `node_exporter` textfile collector to OM will create a lot of pain because OM is very strict about whitespace and doesn't allow comments anymore. Presumably, a lot of the text files for the textfile collector are generated by makeshift scripts that have made use of the whitespace liberties and the comment feature of the classical Prometheus text format.

## Goals

* Find a way to transition to OpenMetrics without causing trouble to our users and without destroying the trust our users have in the project.

## Non-Goals

* Change OpenMetrics (but see *Alternatives* below).

## How

TODO

## Open Questions

TODO

## Alternatives

### Do not transition at all but wait for OpenMetrics v2

We could stop efforts to transition to OpenMetrics immediately and wait for the next version of OpenMetrics. In a way OM v1 is already obsolete because it needs breaking changes to accommodate the new native histograms planned for Prometheus. Since OM doesn't allow a compatible upgrade path, the transition to OM v2 will be breaking again. An argument can be made that we should only break our users every so often, so that we should perhaps save it up for OM v2, and that the return value of OM v1 is perhaps not worth the transition effort anyway. We could also try to influence the OM v2 design so that the transition won't trigger the same amount of problems as listed above.

### Implement better handling of `_created` series in the Prometheus server

Many of the problems related to `_created` series listed above come from the fact that Prometheus treats them as time series and doesn't do anything useful with them.
Instead of disabling them in the client libraries, we could as well implement proper support in the Prometheus server: Use them for detecting counter resets, and do not store them as time series.

## Action Plan

TODO

## References

Dev summit discussion: TODO (add link)
