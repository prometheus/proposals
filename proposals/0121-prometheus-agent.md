## Prometheus Agent

* **Owners:**
  * Robert Fratto [@rfratto](https://github.com/rfratto)

* **Implementation Status:** `Implemented`

* **Related Issues and PRs:**
  * https://github.com/prometheus/proposals/issues/11
  * https://github.com/prometheus/prometheus/pull/8785
  * https://github.com/prometheus/prometheus/pull/7038

* **Other docs or links:**
  * [Original Google Doc](https://docs.google.com/document/d/1cCcoFgjDFwU2n823tKuMvrIhzHty4UDyn0IcfUHiyyI/edit)
  * [Prometheus Dev Summit notes (2020-12-17)](https://docs.google.com/document/d/1iO1QHRyABaIpc6xXB1oqu91jYL1QQibEpvQqXfQF-WA/edit)

> NOTE(bwplotka): This proposal was originally written on 2021-01-27 (approved by [@bwplotka](https://github.com/bwplotka) and [@RichiH](https://github.com/RichiH)) and migrated from the [original Google Doc](https://docs.google.com/document/d/1cCcoFgjDFwU2n823tKuMvrIhzHty4UDyn0IcfUHiyyI/edit) before we had the [unified proposal process](./0001-proposal-process.md), so it does not follow the current template. For new proposals, see [README](../README.md).

## Background

On December 17th, 2020, the Prometheus Team held a dev summit where they [agreed](https://docs.google.com/document/d/1iO1QHRyABaIpc6xXB1oqu91jYL1QQibEpvQqXfQF-WA/edit) to cover [Grafana Agent](https://github.com/grafana/agent)-like functionality within the official Prometheus project. As the primary maintainer of the Grafana Agent, I would like to propose how a Prometheus Agent may be formed by donating code upstream.

## Goals

* Describe a WAL-storage-only version of Prometheus to be used as a client for sending metrics via Remote Write.
* Donate Prometheus-related Grafana Agent code upstream to the Prometheus project.

## Non-Goals

* Donate any other Agent code (Loki, Tempo, Integrations)
* Support for the extra sharding mechanisms exposed by the Grafana Agent ([host filtering](https://grafana.com/docs/agent/latest/operation-guide/#host-filtering), [scraping service](https://grafana.com/docs/agent/latest/scraping-service/))
* Support for recording rules, alerts
* Support for querying

## Prometheus-Agent

The initial implementation for a prometheus-agent binary will be added to the project which:

* Uses the same config file as Prometheus
* Exposes the Prometheus API
* Exposes the Prometheus UI

While the same config file is supported, prometheus-agent will fail to start if any unsupported features are configured. This includes `remote_read`, recording rules, and alerting rules.

The entire set of routes from the Prometheus API (used by the Prometheus UI) will be exposed. Unsupported routes will fail with an HTTP 400 response.

A subset of the Prometheus UI will be exposed, containing only pages that are supposed by the new minimal agent. This will be detected by pulling the runtime info and looking for a new field that indicates the process is prometheus-agent. The classic UI will not be supported by prometheus-agent.

### Donating Grafana Agent WAL Package

Grafana Agent implements a WAL-only storage interface in its [WAL package](https://github.com/grafana/agent/tree/96376c6345ee181a14e6ccff5bb6a9e2c6cba14d/pkg/prom/wal). This package will be donated upstream, and will be imported downstream by the Grafana Agent. It currently covers the following behaviors:

1. Implements [storage.Appender](https://github.com/prometheus/prometheus/blob/275f7e7766f80648d6e63ed968685f3963b494e9/storage/interface.go#L137)
2. Implements a [series tracker](https://github.com/grafana/agent/blob/96376c6345ee181a14e6ccff5bb6a9e2c6cba14d/pkg/prom/wal/series.go#L99) to track active series, copied from the TSDB implementation

When to truncate the WAL is left as a responsibility of the caller. This behavior will change when donating the code to make the WAL storage package self-contained; see the [proposal](#truncating-wal-directly-in-wal-storage-interface) to migrate that logic below.

Once the Grafana Agent WAL package has been donated, the Grafana Agent will be changed to import the upstream package.

### Config Changes

To avoid fragmenting the config file, configuration specific to the prometheus-agent will be done by command line flags, similarly to how one may configure the TSDB.

These flags are:

* `--storage.wal.path`: WAL storage directory (default `wal/`)
* `--storage.wal.min-time`: Minimum time to keep data in WAL (default `5m`)
* `--storage.wal.max-time`: Maximum time to keep data in WAL (default `4h`)
* `--storage.wal.truncate-frequency`: How often to truncate the WAL (default `1m`)

These flags will be unique to the prometheus-agent binary. The prometheus-agent binary will include a subset of flags from Prometheus where it makes sense, namely flags for the web UI and config file.

## Changes from the Grafana Agent

### Determining Truncation Minimum Timestamp

The Grafana Agent internally polls the `queue_highest_sent_timestamp_seconds` metric to determine which series and samples may be purged from the WAL. The lowest value of the timestamp across all queues is used as the minimum truncation timestamp; any sample before this will be deleted.

The metric is retrieved by [programmatically gathering metrics](https://github.com/grafana/agent/blob/96376c6345ee181a14e6ccff5bb6a9e2c6cba14d/pkg/prom/instance/instance.go#L810) from a Gatherer and looking for the metric name with the `remote_write`-specific labels. This code is needlessly complicated and does not need to be donated; rather, the highest written timestamp should be exposed directly and read in when truncating the WAL.

### Truncating WAL directly in WAL Storage interface

Currently, truncation of the WAL is handled by an external component. When donating the code, calling `NewStorage` on the WAL storage mechanism will start a goroutine that handles its own truncation.

## Concerns

The Grafana Agent still uses a shared string interner, which was initially proposed upstream but eventually [closed unmerged](https://github.com/prometheus/prometheus/pull/7038). For memory utilization equivalence to the Grafana Agent, this PR should be reopened and eventually merged after addressing concerns from project maintainers.
