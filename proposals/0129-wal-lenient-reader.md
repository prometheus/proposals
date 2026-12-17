# Lenient WAL Reader

* **Owners:** Ayoub Mrini [@machine424](https://github.com/machine424)
* **Implementation Status:** `In progress`
* **Related Issues and PRs:**
  * https://github.com/prometheus/prometheus/pull/20821

> TL;DR: Currently, any WL corruption causes Prometheus to either truncate the
> WL and lose all data after the corrupted point, or block TSDB operations and
> let the WL grow until it fills the disk. Adding a lenient mode that
> skips corrupted records trades minor data inconsistencies for
> significantly less data loss.

## Why

During WL (WAL and WBL) reading, whether in server or agent mode, whether during
replay at startup or during checkpoint, Prometheus is strict about
corruptions or what it considers to be a corruption.

We can distinguish three types of corruptions:

- I/O errors: short reads or unexpected EOF are treated as corruptions.
  Can be caused by writes that did not complete, or by reads that fail on
  their own.
- Record-level errors: torn writes, CRC mismatches, decompression errors.
  Can be caused by process crashes, power loss, storage pressure, filesystem
  issues, or storage backend failures.
- Application-level errors: errors during record decoding.

Upon any of those errors, WL reading results in losing all data after the
corruption (the case for WL replay) or blocking the operation that
triggered the read (the case for checkpoint), requiring manual intervention
which means deleting and losing data.

With default settings, a corruption during WAL replay can result in loss of
up to 3h of data.

For checkpoint, the corruption causes repeated failures, preventing old WL
segments from being removed. The WL then may grow without bound, consuming
all disk space and bringing Prometheus down.

This has affected many users and the [Related issues](#related-issues)
confirm it.

### Known trade-offs

What results from discussions is that some use cases have no problems with
the inconsistency trade-offs that skipping corruptions may lead to:

- Data gaps: the corrupted entry is lost, queries over that period may
  behave unexpectedly.
- Previously deleted data may reappear: if a tombstone is among the
  corrupted entries, the samples it covered become queryable again. The
  default behavior is also prone to this,
  the lenient reader may just resurrect more. We can consider exposing
  tombstones via an API so users can reapply lost ones.
- Less atomicity: different metric types from the same scrape are stored as
  separate entries, corruption may lose one and keep others. When a Series
  record is skipped, subsequent Samples/HistogramSamples become orphans.
  Prometheus handles this already and exposes those via
  `prometheus_tsdb_{wal,wbl}_replay_unknown_refs_total`.

Note that the current behavior of deleting all data after the first
corruption creates the same inconsistencies on a smaller scale, mainly
because WL writing itself is not atomic.

### Scope

This proposal adds a mode where Prometheus skips corruptions during WL reading,
but not all types mentioned above.

The scope covers record-level errors, where valid data typically exists
after the corrupted records. Keeping that data is valuable, especially when
the metrics in the WL may be helpful to understand what went wrong in
Prometheus and other systems.

Application-level errors are excluded as those are rare, and we do not
want them to get missed: these are bugs we should fix on our side.

I/O errors are also excluded for now. They are rare and Prometheus already
handles many of them, especially short reads, so it already skips many
I/O-related corruptions in the default reader.

### Goals

- Provide a WL reader mode that skips corrupted records instead of aborting.

## Non-Goals

- Preventing WL corruption during writing.
- Making the lenient reader the default.
- Fixing the corruptions while reading.

### Related issues

- [prometheus/prometheus#13027](https://github.com/prometheus/prometheus/issues/13027): Disk space exhaustion causes
  unrecoverable WAL error.
- [prometheus/prometheus#13152](https://github.com/prometheus/prometheus/issues/13152): Corruption causes repeated
  checkpoint failures, WAL grows without bound.
- [prometheus/prometheus#17833](https://github.com/prometheus/prometheus/issues/17833): Corruption stops compaction
  indefinitely, unbounded disk growth beyond retention.
- [prometheus/prometheus#18552](https://github.com/prometheus/prometheus/issues/18552): Corruption not detected on startup,
  or erroneous corruption report during Head compaction.

### How

Prometheus gains a lenient WL reader mode
(`--enable-feature=wal-lenient-reader`). When enabled, the reader skips
corrupted records instead of aborting: on a corruption error, it advances
to the next fragment or page boundary and continues reading.

The flag does not repair the corruption on disk. If Prometheus is restarted
without the flag, the default reader will encounter the same corruptions if
the affected segments are still present.

In strict mode (the default), behavior is unchanged.

#### Observability

A new metric `prometheus_tsdb_corruptions_skipped_total` (labeled by
`operation`, e.g. `wal_replay`) counts each skipped corruption. The
existing `prometheus_tsdb_wal_corruptions_total` continues to count hard
corruptions only.

Skipped corruptions are also included in log lines where possible.

#### Testing

Existing WL corruption and replay tests will be parameterized to run under
both strict and lenient modes. New reader-level tests will cover the skip
and recovery logic. Integration tests will demonstrate the tradeoffs
(tombstone resurrection, orphaned samples, lost histograms, lost metadata).
An e2e test will start Prometheus with the feature flag against a corrupted
WL and verify that it starts, skips the corruption, and continues
ingesting.

See [prometheus/prometheus#20821](https://github.com/prometheus/prometheus/pull/20821) for the proposed implementation.

### Alternatives

- Do nothing: WL corruption remains a data-loss event or a blocker to
  some TSDB operations.
- Reduce corruption at write time (fsync, pre-allocate segments, block
  writes on error): Prometheus intentionally does not fsync every write
  because it would severely degrade ingestion performance. Even
  with all of these, corruption from process crashes, storage failures,
  or disk exhaustion would still occur. Achieving zero corruption across
  all environments and storage backends is not realistic.
- Repair or skip on a per-operation basis (checkpoint e.g.):
  treats a specific symptom rather than offering a general corruption
  handling strategy across all WL reading paths. Can introduce data
  inconsistencies silently. Approaches based on `Repair()` still
  discard all data after the corrupted point.

## Action Plan

- [ ] Phase 1: WAL replay and Repair. Feature flag `wal-lenient-reader`,
  metric `prometheus_tsdb_corruptions_skipped_total`, reader changes,
  Head.Init wiring. Test coverage: reader-level,
  integration, e2e binary test, recovery tradeoff tests.
- [ ] Phase 2: extend to WBL replay, checkpoint replay, checkpoint
  creation, findLastSeriesID, ReadMinValidTime, and agent mode.
- [ ] Future: expose skipped corruption count in the RuntimeInfo API
  (`/api/v1/status/runtimeinfo`).
- [ ] Future: provide an API to inspect current tombstones.
