## Consolidate `prometheus-community` into `prometheus`

* **Owners:**
  * Bartek Plotka [@bwplotka](https://github.com/bwplotka)

* **Implementation Status:** `Not implemented`

* **Related Issues and PRs:**
  * [PROM-95: Standardize Prometheus GitHub teams and repository access](https://github.com/prometheus/proposals/pull/95)
  * [PROM-115: Establish Prometheus Special Interest Groups](https://github.com/prometheus/proposals/pull/115)
  * [PROM-116: Horizontally scalable Prometheus in Prometheus Organization and Governance](https://github.com/prometheus/proposals/pull/116)
  * [PROM-117: Project adoption and incoming maintainer onboarding](https://github.com/prometheus/proposals/pull/117)
  * [prometheus/org-infra#182](https://github.com/prometheus/org-infra/pull/182) and [prometheus/org-infra#183](https://github.com/prometheus/org-infra/pull/183) (private repo, cross-org transfer detach and re-import pattern)

* **Other docs or links:**
  * [Prometheus Governance](https://github.com/prometheus/governance/blob/main/GOVERNANCE.md)
  * [Prometheus Community Roles](https://github.com/prometheus/governance/blob/main/ROLES.md)
  * [PROM-95: Standardize Prometheus GitHub teams and repository access](./0095-teams-and-org-permissions.md)
  * [PROM-116: Horizontally scalable Prometheus in Rust](./0116-horizontally-scalable-prometheus.md)
  * [CNCF Project Lifecycle](https://contribute.cncf.io/projects/lifecycle/)

> TL;DR: Move all project repositories from `github.com/prometheus-community` (42 public repos) into `github.com/prometheus` (64 repos). Keep `github.com/prometheus-community` soft-archived under Steering Committee ownership with no project repositories so transfer redirects stay intact and the org name cannot be squatted. Replace the two-organization split with explicit repository maturity stages (`graduated`, `incubating`, `sandbox`, `archived`, matching CNCF lifecycle names) managed in `prometheus/org-infra`.

## Why

Prometheus currently runs two GitHub organizations under identical governance: `github.com/prometheus` (64 repositories: 57 active, 7 archived; 60 public, 4 private) and `github.com/prometheus-community` (42 public repositories: 38 active, 4 archived). Both share the same Steering Committee, the same `members` roster ([ROLES.md](https://github.com/prometheus/governance/blob/main/ROLES.md) adds every new Member to both orgs), the same [PROM-95](./0095-teams-and-org-permissions.md) team layout, and the same Terraform config in `prometheus/org-infra`.

In practice, the org split no longer matches stability, adoption, or domain:

* Widely deployed production projects live in `prometheus-community`, including `helm-charts`, `windows_exporter`, `postgres_exporter`, `elasticsearch_exporter`, `pyrra`, and `yet-another-cloudwatch-exporter`.
* Closely related repositories are split across both organizations: `prometheus/cloudwatch_exporter` sits apart from `prometheus-community/yet-another-cloudwatch-exporter`; `prometheus/codemirror-promql` sits apart from `prometheus-community/monaco-promql`, `vscode-promql`, `highlightjs-promql`, and `sublimelsp-promql`; `prometheus/scrape.rs` sits apart from `prometheus-community/promql-rs` and `prometheus-community/prometheus.rs`.
* Early or ecosystem repositories such as `prometheus/scrape.rs`, `prometheus/prometheus-mcp`, and `prometheus/prometheus-opentelemetry-collector` already live in `github.com/prometheus` with no standardized maturity label.

Running a second GitHub organization was meant to separate "core" from "everything else". Today it might create more confusion than help, with inconsistencies and unclear boundaries. The main negative consequence is that we spend too much engineering time debating where we should put things when effectively the decision might not matter a lot.

### Pitfalls of the current solution

1. Users and new contributors regularly assume `prometheus-community` has separate governance, weaker security handling, or unofficial status, even though every Member belongs to both organizations under the same rules.
2. One binary org name tries to signal early-stage incubation, mature ecosystem tooling, and non-server scope at once, so URLs do not tell readers that `prometheus-community/windows_exporter` is mature while `prometheus/scrape.rs` is early-stage.
3. `prometheus/org-infra` duplicates provider setup, team structures, member sync, GitHub Apps, org secrets, runners, and rulesets across two organizations.
4. Container namespaces are split across `quay.io/prometheuscommunity` and `ghcr.io/prometheus-community` alongside `quay.io/prometheus` and `ghcr.io/prometheus`.
5. Promoting a repository between orgs requires a GitHub transfer, Terraform detach/re-import, manual Pages fixes, OIDC updates, and mismatched Go module or image paths.
6. New proposals and adoptions ([PROM-116](./0116-horizontally-scalable-prometheus.md), [PROM-117](https://github.com/prometheus/proposals/pull/117)) spend review cycles debating which org should host a repo instead of documenting its maturity and support expectations.

## Goals

* Consolidate all project repositories into `github.com/prometheus`.
* Soft-archive `github.com/prometheus-community` permanently under Steering Committee ownership to keep redirects working and block squatting and Go module repojacking.
* Replace the two-org split with explicit, Terraform-managed maturity stages (`graduated`, `incubating`, `sandbox`, `archived`) inside `github.com/prometheus`.
* Make future maturity promotions, demotions, or retirements a metadata-only PR in `prometheus/org-infra`.
* Scope organization secrets, runners, and rulesets per repository or maturity stage rather than relying on a second organization.
* Migrate without breaking existing git clones, web links, release downloads, Helm chart installs, cached Go modules, or existing container image pulls.

### Audience

Prometheus users and operators consuming repositories, Helm charts, Go modules, and container images; repository maintainers; Special Interest Group (SIG) leads; and the Steering Committee.

## Non-Goals

* Changing the contributor ladder, Steering Committee voting rules, or the [PROM-95](./0095-teams-and-org-permissions.md) team hierarchy (`members` -> `<repo>-maintainers` -> optional `<repo>-admins`).
* Deleting historical container images or disabling read access to `quay.io/prometheuscommunity` or `ghcr.io/prometheus-community`.
* Moving independent organizations outside Prometheus `org-infra` management, such as `prometheus-operator`.
* Forcing immediate Go module import-path renames for transferred libraries.
* Replacing [PROM-117](https://github.com/prometheus/proposals/pull/117)'s adoption intake checklist or incoming maintainer fast-track rules.

## How

### Main intention

The core proposal has four parts:

1. **One organization for all Prometheus repositories.** Move all project repositories from `github.com/prometheus-community` into `github.com/prometheus`.
2. **Soft-archive `github.com/prometheus-community`.** Keep the organization permanently owned by the Steering Committee with no project repositories, so GitHub redirects remain active and the namespace cannot be squatted.
3. **Track maturity explicitly instead of by organization.** Declare one `maturity` stage per repository in `prometheus/org-infra` reusing the [CNCF project lifecycle](https://contribute.cncf.io/projects/lifecycle/) names (`graduated`, `incubating`, `sandbox`, `archived`), plus an optional owning `sig` under [PROM-115](https://github.com/prometheus/proposals/pull/115), and surface them where users find repositories. SIGs are optional; when no SIG owns a repository, the Steering Committee has the final say on stage changes.
4. **Preserve compatibility and isolate access.** Keep existing git/web links, release downloads, Helm installs, Go modules, and historical container images working without forced renames. Isolate org-level Actions secrets, runners, and branch rulesets per repository or maturity stage inside `github.com/prometheus`.

| Stage        | Role                                                                                                            | Stability expectation                                                                                | Examples                                                                                                       | Changing stage                                                                                                                                                                                                                      |
|:-------------|:----------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `graduated`  | Core server deliverables, specs, compliance suites, official client libraries, core exporters, core infra.      | High stability, documented compatibility, coordinated releases and security response.                | `prometheus`, `alertmanager`, `node_exporter`, `client_golang`, `prometheus-specifications`, `governance`.     | Steering Committee majority vote on a `PROM-NNN` PR. If an optional owning SIG exists with Steering-Committee-approved criteria, the SIG can approve via 14-day lazy consensus; otherwise the Steering Committee has the final say. |
| `incubating` | Mature, production-used exporters, integrations, deployment tooling, and operational utilities.                 | Owned by repository maintainers; best-effort oversight from the wider Prometheus project.            | `helm-charts`, `windows_exporter`, `postgres_exporter`, `elasticsearch_exporter`, `pyrra`, `prom-label-proxy`. | Owning SIG leads and their Steering Committee liaison if a SIG exists. Where no SIG applies, the Steering Committee decides by majority vote.                                                                                       |
| `sandbox`    | Early-stage prototypes, working-group repos, and newly adopted projects not yet at `incubating` or `graduated`. | APIs, flags, and formats may break without compatibility guarantees; prefer `v0.x` and pre-releases. | `prometheus.rs`, `parquet-wg`, `parquet-common`, `scrape.rs`, `prometheus-mcp`.                                | Default for newly created experimental work and newly adopted repos unless approved straight into `incubating`.                                                                                                                     |
| `archived`   | Retired or unmaintained repositories kept read-only for history and link preservation.                          | Unmaintained; no releases or security fixes. Repository is archived on GitHub.                       | `jiralert`, `kitefactory`, `parmetheus`.                                                                       | Repository maintainers with owning SIG leads, or Steering Committee majority vote when no SIG applies.                                                                                                                              |

#### Interaction with PROM-116 and PROM-117

* **[PROM-116](./0116-horizontally-scalable-prometheus.md) (`prometheus.rs`).** Supersedes only `PROM-116`'s org-placement decision. `prometheus-community/prometheus.rs` moves to `prometheus/prometheus.rs` as `maturity: sandbox` (`sig: prometheus-rs`), keeping all technical guardrails and graduation gates intact.
* **[PROM-117](https://github.com/prometheus/proposals/pull/117) (project adoption).** `PROJECT_ADOPTION.md` applies directly to `github.com/prometheus`. Newly adopted repos enter as `sandbox` (or `incubating` when already mature and agreed during adoption review).

### Implementation details

> Note: The mechanics below outline one concrete way to execute the migration and display maturity metadata. These details are secondary to the main intention above and can be adjusted during implementation without revisiting this proposal.

#### Surfacing maturity and isolating access

Declare `maturity` and optional `sig` once in `prometheus/org-infra` and project them onto GitHub and web surfaces so labels stay in sync:

* **GitHub Organization Custom Properties and rulesets.** Define `maturity` (`graduated`, `incubating`, `sandbox`, `archived`) and `sig` (`<sig-slug>`, `steering-committee`, or `none`) on `github.com/prometheus` via Terraform. Target organization rulesets by `repository_property` so `graduated` repos get stricter branch and release rules while `sandbox` repos stay lightweight.
* **Topics and descriptions.** Sync `maturity-*` and optional `sig-*` GitHub topics, and prefix `sandbox` repository descriptions with `[Sandbox]` so status is visible in search results and link previews (`archived` repos already carry GitHub's native Archived badge).
* **README banner and catalog.** Sync a uniform top-of-README status notice linking to `prometheus/governance/REPOSITORY_LIFECYCLE.md` (reusing `org-infra`'s `MAINTAINERS.md` sync pattern), and publish a stage-grouped `prometheus/.github/profile/README.md` alongside updated `prometheus.io` listings. OpenTelemetry uses the same single-org pattern inside `github.com/open-telemetry`.
* **Secret and runner scoping.** Every org-level Actions secret and self-hosted runner group in `github.com/prometheus` uses explicit `selected` repository access, never `all`. Repo secrets, deployment environments, OIDC subject bindings (`repo:prometheus/<name>`), and [PROM-95](./0095-teams-and-org-permissions.md) teams provide tighter isolation than a two-org split.

#### Soft-archiving `github.com/prometheus-community`

* Never delete or rename the organization, and never recreate a repository with a transferred repo's name (reusing a name breaks GitHub's transfer redirects).
* Keep only three non-project repos in `prometheus-community`: `.github` (pointing visitors to `github.com/prometheus`), `prometheus-community.github.io` (hosting legacy Pages redirects and the `helm-charts` index mirror), and the already-archived `prometheus-community` repo.
* After transfers finish, remove regular `members` and maintainer teams from `prometheus-community`, disable member repository creation, keep only Steering Committee owners plus the scoped Pages mirror token, and drop `prometheus-community` membership sync from `org-infra` and `ROLES.md`.
* Across all 106 repos audited in December 2026, moving the 41 remaining repos hits **one name collision**:
  * **37 active non-colliding repos:** transfer directly into `github.com/prometheus`.
  * **1 colliding repo (`prometheus-community/prometheus`):** a `test-infra` test fork (last pushed March 2026). Confirm with `test-infra` maintainers, then delete or rename it (for example, `prometheus-test-infra-fork`) before transferring.
  * **3 archived project repos (`jiralert`, `kitefactory`, `parmetheus`):** transfer as archived repos so zero project repos remain in `prometheus-community` while redirects stay active.

#### Preserving user links and transfer edge cases

* **Git, web, issues, PRs, stars, and release downloads.** GitHub preserves history and redirects `github.com/prometheus-community/<repo>` requests indefinitely as long as the org stays alive and repo names are not reused.
* **GitHub Pages (7 active repos, none with custom domains).** GitHub does not auto-redirect `prometheus-community.github.io/<repo>/`. Host lightweight HTML redirect pages for the 6 docs sites (`ansible`, `monaco-promql`, `parquet-common`, `promql-rs`, `windows_exporter`, `yet-another-cloudwatch-exporter`) under `prometheus-community/prometheus-community.github.io/<repo>/` rather than recreating per-repo placeholder repos (which would break repo redirects). For `helm-charts`, publish `gh-pages` to `prometheus.github.io/helm-charts/` and mirror `index.yaml` into `prometheus-community/prometheus-community.github.io/helm-charts/` so existing `helm repo add` users keep working (tarball URLs under `/releases/download/...` redirect automatically), then update ArtifactHub pointers.
* **Go modules.** Of 26 active Go repos in `prometheus-community`, 22 declare `module github.com/prometheus-community/<repo>`. Existing paths keep resolving via GitHub redirects and `proxy.golang.org`, so do not couple `go.mod` renames to the transfer. Binaries and libraries can switch paths on their own release cadence.
* **Container image namespaces (`quay.io` and `ghcr.io`).** Registries do not redirect across orgs, and GHCR packages stay attached to `ghcr.io/prometheus-community/`. Keep both legacy namespaces under Steering Committee ownership and readable indefinitely. Publish new repos to `quay.io/prometheus` and `ghcr.io/prometheus`, let existing repos migrate or dual-publish gradually, and signal `sandbox` status via `v0.x`/pre-release tags and OCI annotations.
* **Secrets, OIDC, and `org-infra`.** Repo secrets, deploy keys, and webhooks move with the repo; org secrets, GitHub App allowlists, and external OIDC trust policies do not. Before each transfer: audit org secrets/runners/apps and grant `selected` access in `github.com/prometheus`, add `repo:prometheus/<repo>:*` alongside the old OIDC subject, run the Terraform detach-and-reimport flow ([prometheus/org-infra#182](https://github.com/prometheus/org-infra/pull/182), [prometheus/org-infra#183](https://github.com/prometheus/org-infra/pull/183)), and update `prombot`, hardcoded workflow owners, and CNCF DevStats.

#### Phased rollout

1. **Prepare `github.com/prometheus` and the redirect shell.** Configure custom properties, rulesets, `selected`-only secrets/runners, profile README, banner sync, and initial maturity assignments in `org-infra`; create `prometheus-community/.github` and `prometheus-community/prometheus-community.github.io`.
2. **Low-risk pilot (2 to 3 repos).** Transfer repos without Pages or Go library consumers (such as `prometheus-elector` and `ux-research`) to verify Terraform, CI, and redirects.
3. **GitHub Pages pilot (1 docs site).** Transfer one docs repo (such as `monaco-promql` or `promql-rs`), publish its redirect under `prometheus-community.github.io/<repo>/`, and verify both `.github.io` and `github.com` redirects.
4. **Batched migration.** Move remaining active repos in domain-grouped batches with at least 7 calendar days of maintainer notice, resolve the `prometheus-community/prometheus` test fork, and transfer the 3 archived repos.
5. **Transfer `helm-charts` last.** Dry-run `index.yaml` mirroring against a staging path, verify `helm repo update` and chart downloads end to end, execute during a low-traffic window, and update ArtifactHub.
6. **Lock down `prometheus-community`.** Remove regular members and maintainer teams, disable repo creation, simplify `org-infra`, and update `ROLES.md`, `GOVERNANCE.md`, and `prometheus.io`.

#### Open questions

1. **Initial classification of existing `github.com/prometheus` repos.** Should existing active repos in `github.com/prometheus` start as `graduated` except clearly `sandbox` repos (`scrape.rs`, `prometheus-mcp`, `prometheus-opentelemetry-collector`), with already-archived repos marked `archived` and SIGs or the Steering Committee refining borderline cases later?
2. **Retention of the `helm-charts` mirror.** Should `prometheus-community.github.io/helm-charts/index.yaml` be mirrored indefinitely, or given a formal deprecation window in favor of `prometheus.github.io/helm-charts/` and OCI charts?

## Alternatives

### 1. Keep both organizations and document placement and graduation rules

Writing formal criteria avoids migrating `helm-charts` Pages, OIDC bindings, and Terraform states. Even with written rules, a two-org split still cannot distinguish mature ecosystem software from early-stage experiments, still implies separate governance where none exists, keeps duplicated org plumbing and container namespaces indefinitely, and turns every future graduation into a disruptive repo transfer.

### 2. Rename `prometheus-community` to `prometheus-incubator` and move mature repos to `prometheus`

Moving mature repos (`helm-charts`, `windows_exporter`, `postgres_exporter`) already triggers the hardest migration work while leaving Prometheus with two organizations, duplicated `org-infra` config, and cross-org transfers whenever an incubating project graduates.

### 3. Delete `github.com/prometheus-community` after migrating repositories

Hard deletion permanently breaks every GitHub web, API, git, and release-asset redirect, kills `prometheus-community.github.io`, and opens the org name to squatting and Go module repojacking.

## Action Plan

* [ ] Discuss at the Prometheus DevSummit, hold at least a 2-week public comment window, and approve the governance update (including `ROLES.md` and `PROM-116` org placement) with a 2/3 Steering Committee vote per [GOVERNANCE.md](https://github.com/prometheus/governance/blob/main/GOVERNANCE.md#changes-to-the-governance).
* [ ] Add `REPOSITORY_LIFECYCLE.md` to `prometheus/governance` defining maturity stages (`graduated`, `incubating`, `sandbox`, `archived`), support expectations, and transition rules.
* [ ] Configure maturity/SIG metadata, property-targeted rulesets, `selected`-only secrets/runners, grouped profile README, and banner sync in `prometheus/org-infra`, and approve initial repo assignments.
* [ ] Set up `prometheus-community/.github` and `prometheus-community/prometheus-community.github.io`, then run the low-risk and GitHub Pages pilot transfers.
* [ ] Migrate remaining active repos in maintainer-notified batches, resolve the `prometheus-community/prometheus` test fork, and transfer the 3 archived repos.
* [ ] Stage, verify, and execute the `helm-charts` transfer with automated `index.yaml` mirroring and updated ArtifactHub links.
* [ ] Lock down `prometheus-community`, update governance docs (`ROLES.md`, `GOVERNANCE.md`, `PROJECT_ADOPTION.md`), DevStats, and `prometheus.io`, and let repos migrate container registries and `go.mod` paths on their own schedule.
