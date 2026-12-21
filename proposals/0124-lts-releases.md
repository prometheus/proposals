## Prometheus Long-Term Support release

* **Owners:**
  * Julien Pivotto [@roidelapluie](https://github.com/roidelapluie)

* **Implementation Status:** `Implemented`

* **Related Issues and PRs:**
  * https://github.com/prometheus/proposals/issues/24
  * https://github.com/prometheus/prometheus/pull/9980
  * https://github.com/prometheus/prometheus/pull/10166
  * https://github.com/prometheus/prometheus/issues/8877

* **Other docs or links:**
  * [Original Google Doc](https://docs.google.com/document/d/1wCXLnvh460UG10Mw019UbYMWDwSWWdvgwY61LHY0A0w/edit)
  * [Dev Summit discussion](https://youtu.be/CtnpN-_KssY?t=4277)

> NOTE(bwplotka): This proposal was originally written on 2022-03-02 and migrated from the [original Google Doc](https://docs.google.com/document/d/1wCXLnvh460UG10Mw019UbYMWDwSWWdvgwY61LHY0A0w/edit) before we had the [unified proposal process](./0001-proposal-process.md), so it does not follow the current template. For new proposals, see [README](../README.md).

### Providing bug fixes for Prometheus for a longer period of time

## What

This document contains a proposal to create a long term supported version of the Prometheus server.

## Why

Prometheus is released every 6 weeks. While some companies are able to upgrade their prometheus setups at such cadence, many of them are not able to keep up with that cadency.

Setting a clear policy on LTS releases will create trust in users that are seeking for stability rather than new features and help them mitigate the risk of keeping Prometheus releases up-to-date.

### Problems with the current state

Experience has shown us that some bug fixes might or might not be backported to previous releases. Users are often required to update to latest releases to get their bugfixes, and can face unexpected performance changes, or other be impacted by other bugs.

Some "niche" bug fixes have sometimes been backported multiple minor releases back (e.g. [#9980](https://github.com/prometheus/prometheus/pull/9980) was released in 2.30, 2.31 and 2.32), while others are not backported to latest minor releases, even when the next release is not out yet (e.g. [#10166](https://github.com/prometheus/prometheus/pull/10166) was not backported to 2.32, which means the agent is unusable in 2.32 release).

Additionally, distributions like Debian have marked their interest in having LTS-supported releases.

## Goals

* Maintain specific Prometheus server releases for 6 months, possibly extended to 1 year.
* Backport patches to the stable release:
  * Security fixes
  * Bug fixes
  * Documentation fixes (Documentation fixes are usually not backported. Within LTS releases, they would be.)
* Maintain an up-to-date supply chain (golang) in the stable branch.
* Maintain this officially, and upstream.

## Non-Goals

* Bring enhancements and performance optimization to the stable branch.
* Fully support experimental features in the stable branch.
* Changes in the stability guarantees or release cycle of regular prometheus releases.
* Bring LTS support for other prometheus projects.
* Some OS'es are built with prometheus by default but do not work ([openbsd](https://github.com/prometheus/prometheus/issues/8877)). Those OS/archs are excluded from the LTS promises.

## How

The LTS release of Prometheus starts like any other Prometheus release. In fact, it *is* exactly a regular minor release for the first 6 weeks. Julien would be the release shepherd. The release process remains identical, but over time, patches are backported to the release, and dependencies are kept up to date if they have bugs affecting the prometheus users.

Bugfixes are provided during 6 months. After 5 months, a decision will be taken to extend that period or to promote a new release to LTS. During some amount of time, two LTS releases will be maintained, so that users can upgrade from one LTS release to the other. No more that two LTS releases will be in flight. A LTS can be EOL'd at least one month after another LTS has been released.

LTS releases are subject to special blog posts, highlighting the key differences between the LTS releases.

The first long term supported release would ideally happen after the promotion of the Prometheus agent as a stable feature. This could happen in Q3 2022.

Changes that would qualify for backports:

* Security fixes that affect Prometheus.
* Security fixes that affect third party libraries, especially if they can be triggered within Prometheus. Both go & js dependencies.
* Bug fixes.
* Documentation fixes. Improvements would be backported upon release shepherd's best judgment.

Underlying go versions will be kept up-to-date as well, trying to avoid major version bumps, unless the version we use is no longer supported upstream.

In case of unexpected changes, such as golang minor releases, or necessary security changes, there might be a release candidate during the LTS lifetime (e.g. `2.45.3-rc.0`).

Bug fixes and backports can be submitted/proposed by the community on the LTS branch, like any other releases.

Releases on the LTS branch are released on a cadency based on release shepherd's best judgment. Ideally, trying to keep 1 week between bugfix releases, grouping multiple bugfixes in one release.

After 5 months, a decision is made to extend the LTS support to 1 year, or promote another release as "LTS".

This work is carried out by Julien Pivotto, who will be responsible for the LTS releases. This work is sponsored by his employer.

## Open Questions

* What better name can we use? LTS already means something in the prom world (long term storage).

## Alternatives

* Upgrading upon every minor release to get bug fixes. However, changes in performances or new features bring risks of "new" bugs. LTS is about risk management.

## Action Plan

Tasks:

* Setup CI to be able to publish "LTS" docker tag
* Adapt CI to not tag every release as "latest"
* Setup documentation website to be able to mark a version as "LTS".
* Setup Downloads page to add a link to "LTS" download
* Write a blog post about this new process
* Adapt `RELEASE.md` accordingly
* Adapt conformance documentation to link to this.

## References

Dev summit discussion: https://youtu.be/CtnpN-_KssY?t=4277
