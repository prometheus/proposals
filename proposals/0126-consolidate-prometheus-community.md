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

> TL;DR: Move all project repositories from `github.com/prometheus-community` (42 public repositories: 38 active, 4 archived) into `github.com/prometheus` (64 repositories: 57 active, 7 archived). Soft-archive `github.com/prometheus-community` by keeping it under Steering Committee ownership with no project repositories so transfer redirects stay intact and the org name cannot be squatted. Replace the ambiguous two-organization split with explicit repository maturity metadata (`core`, `ecosystem`, `incubating`) managed from `prometheus/org-infra`.

## Why

Prometheus currently operates two GitHub organizations under identical governance: `github.com/prometheus` (64 repositories: 57 active, 7 archived; 60 public, 4 private) and `github.com/prometheus-community` (42 public repositories: 38 active, 4 archived). Both organizations share the same Steering Committee, the same `members` roster ([ROLES.md](https://github.com/prometheus/governance/blob/main/ROLES.md) adds every new Member to both organizations), the same [PROM-95](./0095-teams-and-org-permissions.md) team layout, and the same Terraform config in `prometheus/org-infra`.

In practice, the split between the two organizations no longer matches stability, adoption, or domain:

* Widely deployed production projects sit in `prometheus-community`, including `helm-charts`, `windows_exporter`, `postgres_exporter`, `elasticsearch_exporter`, `pyrra`, and `yet-another-cloudwatch-exporter`.
* Closely related repositories are split across both organizations: `prometheus/cloudwatch_exporter` sits apart from `prometheus-community/yet-another-cloudwatch-exporter`; `prometheus/codemirror-promql` sits apart from `prometheus-community/monaco-promql`, `vscode-promql`, `highlightjs-promql`, and `sublimelsp-promql`; `prometheus/scrape.rs` sits apart from `prometheus-community/promql-rs` and `prometheus-community/prometheus.rs`.
* Early or ecosystem repositories such as `prometheus/scrape.rs`, `prometheus/prometheus-mcp`, and `prometheus/prometheus-opentelemetry-collector` already live in `github.com/prometheus` with no standardized maturity label.

Running a second GitHub organization was meant to separate "core" from "everything else". Today it might create more confusion than help, with inconsistencies and unclear boundaries. The main negative consequence is that we spend too much engineering time debating where we should put things when effectively the decision might not matter a lot.

### Pitfalls of the current solution

1. Miscommunication about governance and membership. Users and new contributors regularly ask whether `prometheus-community` has separate governance, a separate maintainer team model, weaker security handling, or unofficial status. Every Member already belongs to both organizations under the same rules.
2. Overloaded incubation signal. One binary organization name tries to express early-stage incubation, mature ecosystem tooling, and non-server scope at the same time. Readers cannot tell from the URL alone that `prometheus-community/windows_exporter` is mature while `prometheus/scrape.rs` is early-stage.
3. Duplicated organization administration. `prometheus/org-infra` maintains separate provider config, team structures, member reconciliation, legacy teams, GitHub App installations, organization Actions secrets, runners, and rulesets across two organizations.
4. Fragmented container image namespaces. Maintaining `quay.io/prometheuscommunity` and `ghcr.io/prometheus-community` alongside `quay.io/prometheus` and `ghcr.io/prometheus` splits publishing credentials and forces users to guess which namespace owns an image.
5. High-friction graduation. Moving a repository from `prometheus-community` to `prometheus` requires a GitHub transfer, Terraform detach and re-import in `prometheus/org-infra`, manual GitHub Pages fixes, OIDC trust-policy updates, and mismatched Go module or GHCR image paths.
6. Repeated placement debates. New proposals and repository adoptions, including [PROM-116](./0116-horizontally-scalable-prometheus.md) and [PROM-117](https://github.com/prometheus/proposals/pull/117), spend review cycles debating which organization should host a repository instead of documenting its actual maturity and support guarantees.

## Goals

* Move all project repositories from `github.com/prometheus-community` into `github.com/prometheus`.
* Soft-archive `github.com/prometheus-community` permanently under Steering Committee ownership so GitHub transfer redirects stay functional and the namespace stays safe from squatting and Go module repojacking.
* Replace the two-organization split with explicit, Terraform-managed maturity metadata (`core`, `ecosystem`, `incubating`) inside `github.com/prometheus`, making incubation and support expectations visible wherever users encounter a repository.
* Turn future promotion or demotion between maturity tiers into a metadata-only PR in `prometheus/org-infra` rather than a cross-organization transfer.
* Isolate organization-level Actions secrets, runners, and branch rulesets per repository or maturity tier inside `github.com/prometheus`.
* Execute the migration in phases without breaking existing git clones, web links, release asset downloads, Helm chart installs, cached Go modules, or existing container image pulls.

### Audience

Prometheus users and operators consuming repositories, Helm charts, Go modules, and container images; repository maintainers; Special Interest Group (SIG) leads; and the Steering Committee.

## Non-Goals

* Changing the contributor ladder, Steering Committee voting rules, or the [PROM-95](./0095-teams-and-org-permissions.md) team hierarchy (`members` -> `<repo>-maintainers` -> optional `<repo>-admins`).
* Deleting historical container images or shutting down read access to `quay.io/prometheuscommunity` or `ghcr.io/prometheus-community`.
* Moving independent GitHub organizations outside Prometheus `org-infra` management, such as `prometheus-operator`.
* Forcing immediate Go module import-path renames for transferred libraries.
* Replacing [PROM-117](https://github.com/prometheus/proposals/pull/117)'s adoption intake checklist or incoming maintainer fast-track rules.

## How

### 1. Mark maturity and incubation inside one organization

Instead of encoding maturity in the GitHub organization name, assign every active repository in `github.com/prometheus` one `maturity` tier declared in `prometheus/org-infra`. SIGs under [PROM-115](https://github.com/prometheus/proposals/pull/115) are optional. When no SIG owns a repository, the Steering Committee has the final say on tier changes.

| Tier         | Role                                                                                                       | Stability expectation                                                                                | Examples                                                                                                       | Changing tier                                                                                                                                                                                                                       |
|:-------------|:-----------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `core`       | Core server deliverables, specs, compliance suites, official client libraries, core exporters, core infra. | High stability, documented compatibility, coordinated releases and security response.                | `prometheus`, `alertmanager`, `node_exporter`, `client_golang`, `prometheus-specifications`, `governance`.     | Steering Committee majority vote on a `PROM-NNN` PR. If an optional owning SIG exists with Steering-Committee-approved criteria, the SIG can approve via 14-day lazy consensus; otherwise the Steering Committee has the final say. |
| `ecosystem`  | Mature, production-used exporters, integrations, deployment tooling, and operational utilities.            | Owned by repository maintainers; best-effort oversight from the wider Prometheus project.            | `helm-charts`, `windows_exporter`, `postgres_exporter`, `elasticsearch_exporter`, `pyrra`, `prom-label-proxy`. | Owning SIG leads and their Steering Committee liaison if a SIG exists. Where no SIG applies, the Steering Committee decides by majority vote.                                                                                       |
| `incubating` | Early-stage prototypes, working-group repos, and newly adopted projects not yet at `ecosystem` or `core`.  | APIs, flags, and formats may break without compatibility guarantees; prefer `v0.x` and pre-releases. | `prometheus.rs`, `parquet-wg`, `parquet-common`, `scrape.rs`, `prometheus-mcp`.                                | Default for newly created experimental work and newly adopted repos unless approved straight into `ecosystem`.                                                                                                                      |

Declare `maturity` and optional owning `sig` once in `prometheus/org-infra`, and project them onto five user-visible and enforceable surfaces so labels never drift:

1. **GitHub Organization Custom Properties.** Define two organization properties on `github.com/prometheus` (the Custom Properties API is already enabled on the org with zero schemas defined today): `maturity` (`single_select`: `core`, `ecosystem`, `incubating`) and `sig` (optional owning SIG slug from [PROM-115](https://github.com/prometheus/proposals/pull/115), `steering-committee`, or `none`). Manage schemas via `github_organization_custom_properties` and repo assignments via `github_repository_custom_property` in Terraform. Target organization rulesets (`github_organization_ruleset`) using `repository_property` conditions so `core` repositories get stricter branch protection and release rules while `incubating` repositories stay lightweight.
2. **Mirrored GitHub topics.** Sync one maturity topic (`maturity-core`, `maturity-ecosystem`, or `maturity-incubating`) and optional `sig-<name>` topic from `org-infra`. Topics appear directly in each repository sidebar and work in GitHub search filters.
3. **Description prefix for incubating repositories.** Prefix the GitHub repository description of every `incubating` repository with `[Incubating]`. The tag shows up in organization listings, search results, and chat link previews before anyone clicks into the README.
4. **Standardized README status banner.** Display a uniform badge and one-sentence notice at the top of each repository's README stating its tier, owning SIG when applicable, and support level, linking to a new `prometheus/governance/REPOSITORY_LIFECYCLE.md`. OpenTelemetry follows the same single-org pattern inside `github.com/open-telemetry`, declaring per-component maturity explicitly instead of splitting orgs. Reuse the existing `org-infra` sync automation that generates `MAINTAINERS.md` to keep banners aligned.
5. **Grouped organization profile and website catalog.** Publish `prometheus/.github/profile/README.md` and update `prometheus.io` listings to group repositories by `core`, `ecosystem`, and `incubating` (and by SIG where applicable), avoiding an undifferentiated alphabetical list of roughly 100 repositories.

#### Secret and runner isolation without a second organization

Keeping all repositories inside `github.com/prometheus` does not mean exposing core release credentials to incubating repositories. Every organization-level GitHub Actions secret and self-hosted runner group in `github.com/prometheus` must use explicit `selected` repository access, never `all` repositories. Repository secrets, deployment environment rules, cloud OIDC trust policies bound to specific `repo:prometheus/<name>` subjects, and [PROM-95](./0095-teams-and-org-permissions.md) per-repository maintainer teams provide tighter isolation than a coarse two-org boundary ever did.

### 2. Soft-archive `github.com/prometheus-community`

Keep `github.com/prometheus-community` permanently owned by the Prometheus Steering Committee in a locked-down, read-only state:

* Never delete or rename the `prometheus-community` organization. Deleting it breaks every repository redirect and exposes the namespace to squatting and Go module repojacking.
* Never create a new repository matching the name of any transferred repository. Reusing an old name immediately severs GitHub's web, API, git, and release-asset redirects for that repo.
* Keep only the following minimal repositories in `prometheus-community`:
  * `prometheus-community/.github` with a `profile/README.md` notice pointing visitors to `github.com/prometheus`.
  * `prometheus-community/prometheus-community.github.io` to host legacy GitHub Pages redirects and the `helm-charts` index mirror described below. That repository does not currently exist, so creating it creates no redirect collision.
  * `prometheus-community/prometheus-community`, which is already an empty archived repository, left archived in place so nothing reuses the name.
* Remove all regular `members` and maintainer teams from `prometheus-community` after transfers complete, retaining only Steering Committee org owners and the minimal scoped automation token needed to update `prometheus-community.github.io`. Disable member repository creation and stop syncing `prometheus-community` membership in `prometheus/org-infra` and `ROLES.md`.

Across all 106 repositories in both organizations (audited December 2026), transferring the remaining 41 repositories from `prometheus-community` hits **only one name collision**:

* **37 active non-colliding repositories:** transfer directly into `github.com/prometheus`.
* **1 colliding repository (`prometheus-community/prometheus`):** A fork of `prometheus/prometheus` described as `"testing prometheus repo for prometheus/test-infra"` (last pushed March 2026). Confirm with `test-infra` maintainers, then delete it if obsolete or rename it (for example, `prometheus-test-infra-fork`) before transferring.
* **3 archived project repositories (`jiralert`, `kitefactory`, `parmetheus`):** Transfer as archived repositories into `github.com/prometheus` so zero project repos remain in `prometheus-community` while keeping their redirects active.

### 3. Preserve user links and handle transfer edge cases

#### Git, web, issues, pull requests, stars, and release downloads

GitHub preserves commit history, issues, pull requests, stars, forks, and release assets during organization transfers and automatically redirects `github.com/prometheus-community/<repo>` requests (web, REST/GraphQL API, git HTTPS/SSH, and `/releases/download/...` URLs) to `github.com/prometheus/<repo>` indefinitely, provided the org stays alive and the repository name is never recreated.

#### GitHub Pages (7 active repositories)

GitHub does **not** automatically redirect `prometheus-community.github.io/<repo>/` URLs for transferred repositories without a custom domain. Seven active repositories in `prometheus-community` have GitHub Pages enabled, and none uses a custom domain (`cname: null`):

* **Six documentation sites** (`ansible`, `monaco-promql`, `parquet-common`, `promql-rs`, `windows_exporter`, `yet-another-cloudwatch-exporter`): add lightweight `index.html` meta-refresh and JavaScript redirect pages under `prometheus-community/prometheus-community.github.io/<repo>/` forwarding browsers (and sub-paths where feasible) to `https://prometheus.github.io/<repo>/`. Hosting redirects inside the single org-level Pages repo keeps every `github.com/prometheus-community/<repo>` redirect intact.
* **`helm-charts` (`https://prometheus-community.github.io/helm-charts/`):** The Helm CLI downloads `index.yaml` programmatically and ignores HTML meta-refresh redirects. Existing `urls` entries in `index.yaml` point to `https://github.com/prometheus-community/helm-charts/releases/download/...`, which GitHub keeps redirecting automatically. To keep existing `helm repo add prometheus-community https://prometheus-community.github.io/helm-charts` installations working with zero downtime, update the `prometheus/helm-charts` release workflow to publish `gh-pages` to `https://prometheus.github.io/helm-charts/` and mirror `index.yaml` into `prometheus-community/prometheus-community.github.io/helm-charts/`. Update ArtifactHub repository pointers after transfer.

#### Go module import paths

Of the 26 active Go repositories in `prometheus-community`, 22 declare `module github.com/prometheus-community/<repo>` in root `go.mod`, 2 already retain pre-transfer external paths (`pyrra` uses `github.com/pyrra-dev/pyrra` and `prometheus-elector` uses `github.com/jlevesy/prometheus-elector`), 1 is the colliding `prometheus` test fork (`module github.com/prometheus/prometheus`), and 1 (`prometheus-playground`) has no root `go.mod`.

Because `go` follows GitHub HTTP redirects and `proxy.golang.org` serves cached historical versions immutably, existing `go.mod` paths continue to resolve after transfer. Do not require renaming `go.mod` during the transfer itself. Standalone binary repositories can switch their module path to `github.com/prometheus/<repo>` on their own release schedule, and imported libraries (such as `pro-bing` and `parquet-common`) can wait until an appropriate minor or major release so downstream callers are not forced into synchronized churn.

#### Container image namespaces (`quay.io` and `ghcr.io`)

Container registries do not redirect pulls across organizations, and GHCR packages stay attached to `ghcr.io/prometheus-community/` rather than moving with a transferred repository.

* Keep `quay.io/prometheuscommunity` and `ghcr.io/prometheus-community` permanently owned by the Steering Committee and readable indefinitely so pinned manifests and digests stay working and cannot be squatted.
* Publish newly adopted repositories directly to `quay.io/prometheus/<repo>` and `ghcr.io/prometheus/<repo>`.
* Decouple legacy image namespace migration from the GitHub transfer: existing `quay.io/prometheuscommunity` pushes keep working via existing robot credentials during transfer, workflows pushing to GHCR switch to `ghcr.io/prometheus/<repo>` (leaving older tags under `ghcr.io/prometheus-community/`), and repositories can adopt dual-publishing to `quay.io/prometheus/<repo>` before deprecating the old namespace.
* Signal incubating status on images through pre-1.0 tags (`v0.x`, alpha/beta suffixes) and OCI annotations rather than keeping a second registry organization.

#### Secrets, OIDC trust policies, external tooling, and `org-infra`

Repository-level secrets, deploy keys, and webhooks move with the repository. Organization-level secrets, GitHub App repository allowlists, and external OIDC trust policies matching `repo:prometheus-community/<repo>:*` (cloud IAM roles, crates.io, PyPI, npm trusted publishers, and signing services) do not auto-rewrite.

Before transferring each repository:

1. Audit organization-level secrets, runners, and GitHub App installations and grant explicit selected-repository access under `github.com/prometheus`.
2. Add `repo:prometheus/<repo>:*` alongside the old subject in any external OIDC trust policy before the transfer, removing the old entry afterward.
3. Transfer the repository using the Terraform detach-and-reimport pattern from [prometheus/org-infra#182](https://github.com/prometheus/org-infra/pull/182) and [prometheus/org-infra#183](https://github.com/prometheus/org-infra/pull/183).
4. Update references in `prombot` repository sync config, CI workflows with hardcoded owner strings, and CNCF DevStats configuration.

### 4. Phased rollout

1. **Prepare `github.com/prometheus` and the redirect shell.** Add `maturity` and `sig` custom properties, org rulesets targeted by `repository_property`, `prometheus/.github/profile/README.md`, and README banner sync in `prometheus/org-infra`. Confirm no org-level Actions secret or runner group uses `all`-repository visibility. Create `prometheus-community/.github` and `prometheus-community/prometheus-community.github.io`, and review the initial `maturity` assignment for all active repositories in one `org-infra` PR.
2. **Pilot transfer (2 to 3 low-risk repos).** Move a small batch with no GitHub Pages and no Go library consumers (for example, `prometheus-elector` and `ux-research`) to verify Terraform automation, GHCR/CI behavior, and redirects.
3. **GitHub Pages pilot (1 docs site).** Move one documentation-only Pages repo (such as `monaco-promql` or `promql-rs`), publish its redirect under `prometheus-community.github.io/<repo>/`, and confirm both `.github.io` forwarding and `github.com` git/web redirects work.
4. **Batched migration.** Transfer remaining active repositories in small SIG- or domain-grouped batches, giving maintainers at least 7 calendar days of notice per batch to pause releases and double-check secrets and OIDC bindings. Resolve `prometheus-community/prometheus` with `test-infra` maintainers and move the 3 archived project repositories (`jiralert`, `kitefactory`, `parmetheus`).
5. **Transfer `helm-charts` last.** Dry-run the `index.yaml` mirror workflow into `prometheus-community/prometheus-community.github.io/helm-charts/`, verify `helm repo update` and tarball downloads end to end against a staging path, execute the transfer during a low-traffic window, and update ArtifactHub links.
6. **Lock down `prometheus-community`.** Remove regular `members` and maintainer teams from `prometheus-community`, disable member repository creation, simplify `prometheus/org-infra` to drop `prometheus-community` membership sync, and update `ROLES.md`, `GOVERNANCE.md`, and `prometheus.io`.

### 5. Interaction with PROM-116 and PROM-117

* **[PROM-116](./0116-horizontally-scalable-prometheus.md) (`prometheus.rs`).** This proposal supersedes only `PROM-116`'s repository-organization decision from the November 26, 2026 DevSummit. `prometheus-community/prometheus.rs` moves to `prometheus/prometheus.rs` marked `maturity: incubating`, `sig: prometheus-rs`, with the `[Incubating]` description prefix and README status banner. Every monolith-first technical guardrail, compliance suite requirement, and graduation gate in `PROM-116` stays intact.
* **[PROM-117](https://github.com/prometheus/proposals/pull/117) (project adoption and incoming maintainer onboarding).** If this proposal is accepted, `PROM-117`'s `PROJECT_ADOPTION.md` workflow applies directly to `github.com/prometheus` instead of `prometheus-community`. Newly adopted repositories enter as `maturity: incubating` (or `maturity: ecosystem` when already mature and agreed during adoption review).

### 6. Open questions

1. **Tier names.** Should the `maturity` custom property use `core`, `ecosystem`, and `incubating`, or match CNCF vocabulary (`graduated`, `incubating`, `sandbox`)? This proposal prefers `core`, `ecosystem`, and `incubating` because mature tools like `windows_exporter` and `helm-charts` are production ecosystem software rather than sandbox experiments.
2. **Initial classification of existing `github.com/prometheus` repos.** Should existing active repositories in `github.com/prometheus` start as `core` except clearly incubating repos (`scrape.rs`, `prometheus-mcp`, `prometheus-opentelemetry-collector`), with SIGs or the Steering Committee refining borderline repositories later?
3. **Retention period for the `helm-charts` mirror.** Should `prometheus-community.github.io/helm-charts/index.yaml` be mirrored indefinitely (low maintenance once automated), or placed on a formal deprecation window in favor of `prometheus.github.io/helm-charts/` and OCI charts?

## Alternatives

### 1. Keep both organizations and document placement and graduation rules

Write formal criteria separating `prometheus` from `prometheus-community`, plus a graduation workflow for mature repositories. Keeping both organizations avoids touching `helm-charts` Pages, OIDC bindings, and Terraform repo states, and matches the November 2026 DevSummit baseline used in `PROM-116`.

Even with written policy, a two-org split cannot distinguish mature ecosystem software from early-stage experiments, still implies separate governance and membership where none exists, keeps duplicated org plumbing and container namespaces indefinitely, and turns every future graduation into a disruptive repository transfer. Explicit maturity metadata solves the signaling problem directly at far lower ongoing cost.

### 2. Rename `prometheus-community` to `prometheus-incubator` and move mature repos to `prometheus`

Move mature repositories (`helm-charts`, `windows_exporter`, `postgres_exporter`, and similar projects) into `github.com/prometheus`, leaving only experimental repositories under a clearer `prometheus-incubator` organization.

Moving the mature repositories already incurs the hardest migration tasks, including `helm-charts`, the highest-traffic Go repositories, and container namespaces, yet leaves Prometheus operating two GitHub organizations, duplicated `org-infra` config, and cross-org transfers whenever an incubating project graduates.

### 3. Delete `github.com/prometheus-community` after migrating repositories

Remove the organization entirely once all repositories move to `github.com/prometheus`. Hard deletion is rejected because it permanently breaks every GitHub web, API, git, and release-asset redirect, kills `prometheus-community.github.io`, and lets any external party register `github.com/prometheus-community` to squat the name or repojack Go modules.

### 4. Create per-repository placeholder repos in `prometheus-community` for GitHub Pages

Recreate each of the 7 transferred GitHub Pages repositories under `prometheus-community/<repo>` solely to serve redirect pages. GitHub disables repository transfer redirects whenever a new repository reuses the old name, breaking git clones, issue URLs, and release tarball downloads. Hosting all 7 subdirectories inside a single `prometheus-community/prometheus-community.github.io` repository avoids that conflict completely.

### 5. Require immediate Go module and container registry renames during transfer

Rename all 22 `go.mod` module paths and cut over all `quay.io/prometheuscommunity` images at the same time each repository transfers. Coupling breaking downstream coordinates to the GitHub move slows migration, risks outages for clusters pulling pinned images, and forces unnecessary major releases for library repositories.

## Action Plan

* [ ] Discuss this proposal at the Prometheus DevSummit, hold at least a 2-week public comment window, and approve the governance update (including updating `ROLES.md` membership provisioning and superseding `PROM-116`'s org placement) with a 2/3 Steering Committee vote per [GOVERNANCE.md](https://github.com/prometheus/governance/blob/main/GOVERNANCE.md#changes-to-the-governance).
* [ ] Add `REPOSITORY_LIFECYCLE.md` to `prometheus/governance` defining the `core`, `ecosystem`, and `incubating` maturity tiers, support expectations, and promotion or demotion rules.
* [ ] Configure `maturity` and `sig` GitHub Organization Custom Properties, property-targeted organization rulesets, explicit `selected`-repo secret and runner scoping, topic sync, and README status banner sync in `prometheus/org-infra`.
* [ ] Publish `prometheus/.github/profile/README.md` grouping repositories by maturity tier and optional owning SIG.
* [ ] Create `prometheus-community/.github` (soft-archive notice) and `prometheus-community/prometheus-community.github.io` (redirect host and `helm-charts` mirror target).
* [ ] Approve the initial `maturity` and optional `sig` assignments for all existing active repositories via a `prometheus/org-infra` PR.
* [ ] Run the pilot batch (2 to 3 low-risk repos) and the GitHub Pages redirect pilot (1 docs repo) and verify redirects, CI, secrets, and OIDC trust policies.
* [ ] Migrate the remaining active repositories in maintainer-notified batches, resolve the `prometheus-community/prometheus` test fork with `test-infra` maintainers, and transfer the 3 archived project repositories (`jiralert`, `kitefactory`, `parmetheus`).
* [ ] Stage, verify, and execute the `helm-charts` transfer with automated `index.yaml` mirroring into `prometheus-community/prometheus-community.github.io/helm-charts/`, updating ArtifactHub links.
* [ ] Lock down `prometheus-community` (remove `members` and maintainer teams, disable repository creation) and update `ROLES.md`, `GOVERNANCE.md`, `PROJECT_ADOPTION.md` (from [PROM-117](https://github.com/prometheus/proposals/pull/117)), CNCF DevStats config, and `prometheus.io` docs.
* [ ] Coordinate optional, per-repository dual-publishing to `quay.io/prometheus` and `ghcr.io/prometheus` and gradual `go.mod` module-path updates while leaving legacy namespaces readable indefinitely.
