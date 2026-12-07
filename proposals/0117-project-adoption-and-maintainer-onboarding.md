## Project adoption and incoming maintainer onboarding

* **Owners:**
  * Bartek Plotka [@bwplotka](https://github.com/bwplotka)

* **Implementation Status:** `Not implemented`

* **Related Issues and PRs:**
  * [prometheus/org-infra#180: Import prometheus-elector and add its maintainers team](https://github.com/prometheus/org-infra/pull/180) (private repo, visible to Prometheus Members)
  * [prometheus/org-infra#176: Add Pyrra maintainers and generate its MAINTAINERS.md](https://github.com/prometheus/org-infra/pull/176) (private repo)
  * [prometheus/org-infra#150: Import pyrra and promql-rs and add their maintainer teams](https://github.com/prometheus/org-infra/pull/150) (private repo)
  * [PROM-95: Standardize Prometheus GitHub teams and repository access](https://github.com/prometheus/proposals/pull/95)
  * [PROM-114: Nominate maintainers via pull requests to org-infra](https://github.com/prometheus/proposals/pull/114)
  * [PROM-115: Establish Prometheus Special Interest Groups](https://github.com/prometheus/proposals/pull/115)
  * [PROM-116: Horizontally scalable Prometheus in Rust](https://github.com/prometheus/proposals/pull/116)

* **Other docs or links:**
  * [Prometheus Governance](https://github.com/prometheus/governance/blob/main/GOVERNANCE.md)
  * [Prometheus Community Roles](https://github.com/prometheus/governance/blob/main/ROLES.md)
  * [PROM-95: Standardize Prometheus GitHub teams and repository access](./0095-teams-and-org-permissions.md)
  * [PROM-116: Horizontally scalable Prometheus in Rust](./0116-horizontally-scalable-prometheus.md)
  * [Current prometheus-community REPOSITORIES.md](https://github.com/prometheus-community/community/blob/master/REPOSITORIES.md)

> TL;DR: Define a single governance process for adopting external projects into `github.com/prometheus-community` (default home for ecosystem tools, exporters, and incubating work) or `github.com/prometheus` (core deliverables, specifications, foundational libraries, and graduated projects). Fold a verified fast-track onboarding check for existing non-Member maintainers directly into the adoption review. Proven maintainers keep access on day one while Steering Committee elections stay protected from abuse.

## Why

The Prometheus project operates two main GitHub organizations under [Prometheus Governance](https://github.com/prometheus/governance/blob/main/GOVERNANCE.md): `github.com/prometheus` (64 active repositories in `org-infra`) and `github.com/prometheus-community` (40 active repositories). Governance 2.0, the elected Steering Committee, [PROM-95](./0095-teams-and-org-permissions.md), and [prometheus/org-infra](https://github.com/prometheus/org-infra), a private repository visible only to Prometheus Members, gave us clear rules for individual contributors joining the org and becoming maintainers.

We still lack an up-to-date process for adopting external repositories into either organization, and for onboarding the existing maintainers who arrive with them.

Before Governance 2.0, adopting projects like [prometheus-community/helm-charts](https://github.com/prometheus-community/helm-charts) happened informally, with existing maintainers added straight to GitHub teams. When Governance 2.0 took effect in 2026, existing `MAINTAINERS.md` rosters were grandfathered into Member status. New donations arriving today have no equivalent path.

Two recent imports hit this wall immediately:

* In [prometheus/org-infra#150](https://github.com/prometheus/org-infra/pull/150), `prometheus-community/pyrra` was imported with an empty maintainer roster (`pyrra: []`). When [@metalmatze](https://github.com/metalmatze) opened [prometheus/org-infra#176](https://github.com/prometheus/org-infra/pull/176) to add Pyrra's UX/UI co-maintainer [@nadinevehling](https://github.com/nadinevehling), the PR stalled because she had no separate Membership Application in `prometheus/governance`.
* In [prometheus/org-infra#180](https://github.com/prometheus/org-infra/pull/180), [@jlevesy](https://github.com/jlevesy) transferred `jlevesy/prometheus-elector`, a mature Apache-2.0 tool he built and maintained since 2022, to `prometheus-community/prometheus-elector`. Adding him to `prometheus-elector-maintainers` stalled for the same reason. `org-infra` nests every `<repo>-maintainers` team under `members`, and [ROLES.md](https://github.com/prometheus/governance/blob/main/ROLES.md) requires a separate Membership Application first.

### Pitfalls of the current solution

1. Outdated and contradictory adoption docs. The only written repo-adoption doc is [prometheus-community/community/REPOSITORIES.md](https://github.com/prometheus-community/community/blob/master/REPOSITORIES.md). That file still links to the pre-Governance-2.0 team list, tells a single sponsor to create GitHub teams manually in the UI with `Admin` access, and instructs sponsors to edit `MAINTAINERS.md` by hand. Every step contradicts [PROM-95](./0095-teams-and-org-permissions.md) and `prometheus/org-infra`.
2. No written boundary between `prometheus` and `prometheus-community`. Nothing in `prometheus/governance` defines when an adopted or new project belongs in `prometheus-community` versus `prometheus`, or how a project graduates between them. Each case turns into an ad-hoc debate, as happened during [PROM-116](./0116-horizontally-scalable-prometheus.md).
3. Maintainers lose access to their own donated project. Under [PROM-95](./0095-teams-and-org-permissions.md), only Prometheus Members can sit in `<repo>-maintainers`. Transferring a repository before completing a separate Membership Application leaves the repository without its author in `org-infra` while paperwork catches up.
4. Standard `ROLES.md` thresholds do not fit external donations. `ROLES.md` expects at least 20 qualifying contributions in the past year, usually checked via CNCF DevStats. Pre-transfer commits in an external repository do not appear in Prometheus DevStats yet. Mature, low-churn tools like `prometheus-elector` (21 commits over four years) and non-code co-maintainers like Pyrra's UX/UI maintainer fail a raw 20-commit trailing-year check, even though their stewardship is why we adopted the repo.
5. No safeguards against unverified bulk onboarding. Automatically granting full voting Member status to everyone listed in a donated `README.md` would create an election-gaming loophole for Steering Committee votes and let stale or unvetted accounts into both GitHub organizations.

## Goals

* Define clear criteria for placing an adopted project in `prometheus-community` versus `prometheus`, plus a predictable graduation path between them.
* Replace the obsolete `prometheus-community/community/REPOSITORIES.md` workflow with an `org-infra`-native adoption process covering licensing, CNCF IP hygiene, sponsorship, review, and archival.
* Provide a verified fast-track onboarding path for existing non-Member maintainers of adopted projects. Proven maintainers keep access on day one without opening election-gaming loopholes or creating a second-class maintainer tier.
* Keep the process light enough to encourage high-value community donations, such as exporters and operational tools, while preserving Governance 2.0 accountability.

### Audience

External project authors and maintainers considering donating a repository to Prometheus, Prometheus Maintainers sponsoring an adoption, Special Interest Group (SIG) leads, and the Steering Committee.

## Non-Goals

* Reorganizing or transferring repositories already hosted in `prometheus` or `prometheus-community`. Existing repositories in `prometheus`, including core exporters, stay where they are.
* Changing the regular contributor ladder in [ROLES.md](https://github.com/prometheus/governance/blob/main/ROLES.md) for individual contributors joining existing Prometheus repositories.
* Redefining the [PROM-95](./0095-teams-and-org-permissions.md) team hierarchy (`members` -> `<repo>-maintainers` -> optional `<repo>-admins`).
* Replacing CNCF legal processes when trademark transfers or non-Apache-2.0 licenses require Linux Foundation legal review.

## How

### Choosing the target organization: `prometheus-community` vs. `prometheus`

The two GitHub organizations signal different expectations to users and carry different approval bars. As established in [PROM-116](./0116-horizontally-scalable-prometheus.md), users associate `github.com/prometheus` with core Prometheus deliverables and strong production stability guarantees, even when a README marks a project as experimental.

| Dimension                       | `github.com/prometheus-community` (default)                                                                                                                                                                                                        | `github.com/prometheus` (primary / core)                                                                                                                                                                                                                                                                                                                                                                                   |
|:--------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Primary role                    | Ecosystem projects, new exporters, integrations, deployment tools, and incubating initiatives.                                                                                                                                                     | Core Prometheus deliverables, official client libraries, core and graduated exporters, specs, compliance suites, core project infra, and other graduated projects.                                                                                                                                                                                                                                                         |
| Typical examples                | Community exporters (`windows_exporter`, `postgres_exporter`, `smartctl_exporter`), operational tools (`helm-charts`, `ansible`, `pyrra`, `prometheus-elector`, `prom-label-proxy`), IDE plugins, incubating work (`prometheus.rs`, `parquet-wg`). | Core binaries (`prometheus`, `alertmanager`, `pushgateway`), core exporters (`node_exporter`, `blackbox_exporter`, `mysqld_exporter`, `exporter-toolkit`), official SDKs (`client_golang`, `client_java`, `client_python`, `client_rust`), specs and interop (`prometheus-specifications`, `compliance`, `otlptranslator`), core infra and governance (`governance`, `proposals`, `org-infra`, `docs`, `promu`, `social`). |
| Stability expectation           | Owned by repository maintainers; best-effort oversight from the broader Prometheus project.                                                                                                                                                        | High stability, documented compatibility, and coordinated release and security-response expectations.                                                                                                                                                                                                                                                                                                                      |
| Minimum maintainership at entry | At least 1 active, committed maintainer (2+ preferred).                                                                                                                                                                                            | At least 2 active maintainers not all affiliated with the same employer, checked at entry (exceptions only for Steering-Committee-run project infra such as `prometheus/social`).                                                                                                                                                                                                                                          |
| Approval mechanism              | Adoption issue in `prometheus/governance` with a 7-day lazy-consensus review, led by the relevant SIG's leads and SC liaison (per PROM-115) or, when no SIG applies, by 2 cross-employer Maintainer sponsors and an SC member.                     | SIG-led graduation (when a SIG has SC-approved criteria): public graduation issue with a 14-day lazy-consensus review, approved by SIG leads and the SC liaison. Direct adoption or no-SIG fallback: `PROM-NNN` PR in `prometheus/proposals` with a 14-day review, affected maintainer/SIG consensus, and Steering Committee majority vote.                                                                                |

Use four placement rules when deciding where a project goes:

1. Default to `prometheus-community` for all adopted external projects. New exporters, Helm charts, operators, leader-election sidecars, SLO tools, editor plugins, proxies, and incubating experiments all start in `prometheus-community`. Starting there gives the project a neutral CNCF home, DevStats credit, and `org-infra` management without over-promising core stability on day one.
2. Reserve direct adoption into `prometheus` for narrow core cases. Direct entry into `prometheus` applies only to official specifications or compliance suites, core project infrastructure, official tier-1 client libraries, or foundational libraries directly depended on by core `prometheus/*` repositories. Every direct adoption requires an approved `prometheus/proposals` PR.
3. Graduate from `prometheus-community` to `prometheus` once proven. Instead of debating upfront whether a donation is "core enough", adopt it into `prometheus-community` first. Mature projects, including exporters that serve as core ecosystem deliverables, can graduate later once they demonstrate core strategic fit, stable releases, security readiness, conformance where applicable, and at least 2 active maintainers not all affiliated with the same employer. A recognized SIG with Steering-Committee-approved graduation criteria can drive and approve promotions within its scope. Otherwise, graduation uses a `prometheus/proposals` PR and a Steering Committee majority vote.
4. Keep the same placement bar for brand-new repositories. Creating an empty repository in either organization follows the same placement rules and approval mechanism, simply without external maintainers to onboard.

```mermaid
flowchart TD
    A["External project proposed for adoption"] --> B{"Core spec, official SDK, core infra, or shared core dependency?"}
    B -- "No (default)" --> C["Target: prometheus-community"]
    B -- "Yes" --> D["Target: prometheus"]

    C --> E["Open adoption issue in prometheus/governance (relevant SIG or 2 cross-employer Maintainer sponsors)"]
    D --> F["Open PROM-NNN PR in prometheus/proposals (2+ maintainers, not all from one employer)"]

    E --> G["7-day public lazy-consensus review + incoming maintainer verification (SIG leads and SC liaison, or SC fallback)"]
    F --> H["14-day public review + maintainer/SIG consensus + Steering Committee majority vote"]

    G --> I["SC liaison or Steering Committee member executes repo transfer"]
    H --> I

    I --> J["Single atomic prometheus/org-infra PR: import repo, create maintainer team, add verified members"]
    J --> K["Post-transfer hygiene PR (LICENSE, CoC, SECURITY.md, DCO, registry handover)"]
    K -. "Later, when mature and multi-company" .-> L{"Relevant SIG with SC-approved graduation criteria?"}
    L -- "Yes" --> M["14-day public lazy-consensus review approved by SIG leads and SC liaison"]
    L -- "No (fallback)" --> F
    M --> I
```

### Adoption prerequisites

Every external project proposed for adoption into either organization must meet four baseline checks before transfer:

1. Ecosystem fit and non-duplication. The project solves a real need in the Prometheus ecosystem and does not duplicate an actively maintained repository already in `prometheus` or `prometheus-community`. If the project intentionally replaces an older repo, the adoption request must state the migration or deprecation plan.
2. Licensing, CNCF IP, and release ownership. The repository uses Apache-2.0. Any other OSI-approved license requires Steering Committee and CNCF legal review. Copyright holders and any sponsoring employer confirm consent to transfer under CNCF and Prometheus governance without a restrictive CLA, adopting DCO going forward. If the project publishes packages, images, or domains (such as container registries, crates.io, PyPI, npm, Go modules, or Helm repos), the request must include a handover plan to org-owned namespaces (`quay.io/prometheuscommunity`, `ghcr.io/prometheus-community`) or Steering-Committee-managed publishing credentials.
3. Working baseline. The repository contains working code or content, documentation, and basic automated tests or CI, backed by real-world usage or clear community demand. Prometheus does not adopt empty ideas or abandoned forks with no active maintainer.
4. Standards alignment. Incoming maintainers agree to follow the [CNCF Code of Conduct](https://github.com/cncf/foundation/blob/master/code-of-conduct.md), the [Prometheus Security Policy](https://prometheus.io/docs/operating/security/), DCO sign-off, and [PROM-95](./0095-teams-and-org-permissions.md) team and Terraform management via `prometheus/org-infra`.

### Step-by-step adoption process

#### Path A: Adopting into `prometheus-community`

Three roles participate in a `prometheus-community` adoption:

* **Adoption sponsors.** Either the leads of a recognized SIG covering the project's area under [PROM-115](https://github.com/prometheus/proposals/pull/115), or two sponsoring Prometheus Maintainers when no relevant SIG exists. At least two approving leads or sponsors must not be affiliated with the same employer, following [GOVERNANCE.md](https://github.com/prometheus/governance/blob/main/GOVERNANCE.md#limitations-on-company-representation), so at least one sponsor is always independent of any donating vendor. When an adoption fast-tracks incoming maintainers who are not yet Prometheus Members, two Prometheus Maintainers not affiliated with the same employer must endorse them to satisfy [ROLES.md](https://github.com/prometheus/governance/blob/main/ROLES.md). SIG leads who are Maintainers count toward those two sponsors; if a SIG lead is not a Maintainer, another Maintainer co-sponsors.
* **Incoming maintainers.** Existing maintainers of the donated repository who will own it after transfer.
* **Steering Committee liaison.** The SIG's Steering Committee liaison under [PROM-115](https://github.com/prometheus/proposals/pull/115). When no relevant SIG exists, a Steering Committee member volunteers during issue triage in `prometheus/governance`, or the committee assigns one. When possible, that liaison should not be affiliated with the donating vendor.

Adoption follows six steps:

1. Open an adoption issue in [prometheus/governance](https://github.com/prometheus/governance/issues) using a new `repo-adoption` issue template.
2. Complete the adoption checklist. Include the source repository URL, ecosystem fit summary, license and IP confirmation, artifact handover plan, proposed incoming maintainers, and the adoption sponsors.
3. Review and endorse. The adoption sponsors and Steering Committee liaison evaluate the repository against the baseline prerequisites and any domain-specific SIG criteria. If they agree to proceed, adoption sponsors comment with explicit endorsement of the repository and any incoming maintainers, and guide incoming maintainers through verification.
4. Run a 7-calendar-day public review window. Announce the issue in `#prometheus-dev` on CNCF Slack, and on `prometheus-developers` if notable. Approval uses lazy consensus once the adoption sponsors and Steering Committee liaison confirm and incoming maintainer checks pass. The Steering Committee liaison approves the transfer if neither a Steering Committee member nor two or more Maintainers raise an unresolved objection within 7 days. Unresolved objections, or disagreements between the adoption sponsors and Steering Committee liaison, escalate to a Steering Committee majority vote per [GOVERNANCE.md](https://github.com/prometheus/governance/blob/main/GOVERNANCE.md#decision-process). Non-Apache-2.0 license exceptions and fast-tracks exceeding 3 incoming non-Member maintainers always require a Steering Committee majority vote.
5. Transfer and onboard atomically. The Steering Committee liaison coordinates and accepts the GitHub transfer into `prometheus-community`. Immediately afterward, the Steering Committee liaison or automation opens one `prometheus/org-infra` PR referencing the approved adoption issue. That PR imports the repository and branch protection, creates `<repo>-maintainers`, adds verified incoming maintainers to `members` and `<repo>-maintainers`, and enables `MAINTAINERS.md` sync. If adopted under a SIG, update the SIG's charter repository assignments per PROM-115.
6. Complete post-transfer hygiene. Within 30 days of transfer, incoming maintainers align `CODE_OF_CONDUCT.md`, `SECURITY.md`, `LICENSE`, DCO checks, and planned package or container registry migrations. Keep the adoption issue open until these cleanup items are done.

#### Path B: Direct adoption into `prometheus` or graduation from `prometheus-community`

Every project entering `github.com/prometheus` must meet the same baseline bar at entry: core strategic fit, stable releases, test or compliance coverage, security-response readiness, and at least 2 active maintainers not all affiliated with the same employer. Employer affiliation follows [GOVERNANCE.md](https://github.com/prometheus/governance/blob/main/GOVERNANCE.md#limitations-on-company-representation). This maintainership check applies at entry or graduation, so later employer changes do not trigger automatic demotion; ongoing health is covered by the archival rules below.

##### Track B1: SIG-led graduation from `prometheus-community` to `prometheus`

A recognized SIG under [PROM-115](https://github.com/prometheus/proposals/pull/115) can define domain-specific graduation criteria, such as maturity requirements from an Exporter SIG. The Steering Committee approves those criteria in the SIG's charter or in an accepted `prometheus/proposals` PR. SIG graduation criteria must preserve the baseline bar above. Once those criteria are approved, promoting a qualifying project within the SIG's scope does not require a full Steering Committee vote:

1. Open a graduation issue in [prometheus/governance](https://github.com/prometheus/governance/issues) documenting how the repository meets both the baseline bar and the SIG's approved graduation criteria, with agreement from the repository's maintainers.
2. Run a 14-calendar-day public review window announced on `prometheus-developers` and `#prometheus-dev`.
3. Approve via SIG lead consensus (following PROM-115 lead approval rules) and Steering Committee liaison sign-off under lazy consensus. If any Steering Committee member or two or more Maintainers raise an unresolved objection within 14 days, or if the SIG and its liaison disagree, the graduation escalates to a Steering Committee majority vote.
4. The Steering Committee liaison executes the transfer and `org-infra` update, detaching the repository from `prometheus-community` first before re-importing under `prometheus`, matching the pattern in [prometheus/org-infra#182](https://github.com/prometheus/org-infra/pull/182) and [prometheus/org-infra#183](https://github.com/prometheus/org-infra/pull/183).

##### Track B2: Direct adoption into `prometheus` or no-SIG graduation fallback

All direct adoptions into `prometheus`, and any graduation where no relevant SIG has Steering-Committee-approved graduation criteria, follow the proposal process:

1. Open a `PROM-NNN` proposal PR in `prometheus/proposals`. Explain why the project belongs in `prometheus` rather than `prometheus-community`, and document how it meets the baseline bar above.
2. Leave the proposal open for at least 14 calendar days, announced on `prometheus-developers` and `#prometheus-dev` (and discussed at the DevSummit if contested).
3. Obtain approval from affected maintainers and any relevant SIG leads (per PROM-115), plus a majority vote of the Steering Committee per [GOVERNANCE.md](https://github.com/prometheus/governance/blob/main/GOVERNANCE.md#decision-process).
4. A Steering Committee member (or the SIG's Steering Committee liaison) executes the transfer and `org-infra` update. When graduating from `prometheus-community`, detach the repository first before re-importing under `prometheus`, matching the pattern in [prometheus/org-infra#182](https://github.com/prometheus/org-infra/pull/182) and [prometheus/org-infra#183](https://github.com/prometheus/org-infra/pull/183).

#### Unmaintained repositories and archival

Adopting a project is not a permanent obligation to carry unmaintained code. A repository triggers archival review if it sits without active maintainers for 6 months, either with an empty roster in `org-infra` or with maintainers who are inactive per [GOVERNANCE.md](https://github.com/prometheus/governance/blob/main/GOVERNANCE.md#inactivity) and unresponsive to security reports. The relevant SIG and its Steering Committee liaison, or the Steering Committee when no SIG applies, post a public call for maintainers via a repository issue, `#prometheus-dev`, and `prometheus-developers` for at least 30 days. If no qualified maintainers step forward, the Steering Committee archives the repository in `org-infra`, or considers transferring it out when an external community asks to continue it and CNCF trademark rules allow.

### Onboarding existing maintainers of adopted projects

The hardest governance question in project adoption is what happens to existing maintainers of the donated repository who are not yet Prometheus Members. Should they climb the regular [ROLES.md](https://github.com/prometheus/governance/blob/main/ROLES.md) contributor ladder from scratch, or should adoption include an "acquihire" fast-track?

We propose a **verified fast-track onboarding path embedded directly inside the adoption review**. The verified fast-track avoids both failure modes: authors never lose access to their own donated repository, and Steering Committee elections stay protected from unverified bulk imports.

Concretely, we add a "Becoming a Member and Maintainer via Project Adoption" section to [ROLES.md](https://github.com/prometheus/governance/blob/main/ROLES.md) with six rules:

1. Pre-transfer stewardship on the adopted repository counts as qualifying contributions. Once a repository is approved for adoption, verifiable past work on that repository satisfies `ROLES.md`'s contribution bar immediately, without waiting for CNCF DevStats to index it. Qualifying stewardship includes code commits, PR reviews, release management, issue triage, documentation, and UX or design leadership. Consistent with the mature-project exception in [GOVERNANCE.md](https://github.com/prometheus/governance/blob/main/GOVERNANCE.md#inactivity), sustained maintenance over the life of a stable, low-churn repository qualifies even with fewer than 20 commits in the trailing 12 months.
2. Review happens inside the adoption issue or proposal, not in two separate ceremonies. Incoming non-Member maintainers do not file a separate Membership Application issue or wait for a separate Maintainer nomination PR. Each proposed incoming maintainer is listed directly in the adoption issue or proposal with their GitHub handle, employer or affiliation, project role, and links to representative work on the donated repo.
3. Every fast-tracked maintainer must pass four individual checks before merge:
   * Verifiable history of substantial stewardship on the repository being adopted. Casual contributors and recently added coworkers with no history on the repo do not qualify.
   * An explicit public comment by the nominee on the adoption issue confirming three items: GitHub 2FA is enabled, they agree to the CNCF Code of Conduct, and they accept Prometheus Member and Maintainer responsibilities in `ROLES.md`, including employer-independent judgment.
   * Explicit endorsement from 2 sponsoring Prometheus Maintainers (SIG leads who are Maintainers qualify), with at least one sponsor employed by a different organization than the nominee.
   * Verification by the relevant SIG leads and Steering Committee liaison, or by the Steering Committee (or its delegates, matching step 7 of the standard `ROLES.md` membership flow) when no SIG applies, that the nominee's contributions are genuine and non-trivial.
4. Apply a default soft cap of 3 fast-tracked non-Member maintainers per adopted repository. Most exporter and tool donations bring 1 to 3 active maintainers. Capping the default fast-track at 3 prevents a single company from donating a small repository with an inflated roster to mint instant Steering Committee voters. Larger multi-company donations on the scale of `helm-charts` can onboard more than 3 incoming maintainers through an explicit Steering Committee majority vote. Inactive past authors go under `emeritus` in `team-members.yaml`, which `org-infra` renders into `MAINTAINERS.md` without granting org membership. Occasional contributors follow the normal `ROLES.md` ladder after transfer, with their commits in the transferred repo now counting in DevStats.
5. Grant Member and Maintainer access atomically in `org-infra`. The `prometheus/org-infra` PR that imports the repository adds approved incoming maintainers to top-level `members` and `<org>.maintainers.<repo>` in `team-members.yaml`, citing the adoption issue or proposal. Incoming maintainers enter the standard [PROM-95](./0095-teams-and-org-permissions.md) hierarchy (`members` -> `<repo>-maintainers`) on day one with zero lockout gap and no special-case Terraform plumbing.
6. Handle maintainers who decline org membership cleanly. Keep `prometheus/org-infra` strictly team-only with no Outside Collaborator grants. If a donating author steps back or cannot join the Prometheus GitHub organizations due to employer policy, list them under `emeritus` in `team-members.yaml` without org membership. They can still assist with the handoff by opening PRs as regular Contributors.

Once onboarded, fast-tracked maintainers hold ordinary Prometheus Member and Maintainer status with identical privileges and obligations. Their Steering Committee voting eligibility follows the normal electoral roll cutoff in [GOVERNANCE.md](https://github.com/prometheus/governance/blob/main/GOVERNANCE.md#timeline), which publishes the eligible voter list at least 4 weeks before an election. They follow the same `GOVERNANCE.md` inactivity rules, mature-project exception, emeritus process, and involuntary-removal rules as every other Member.

### Migrating in-flight adoptions

Repositories already transferred to `prometheus-community` whose maintainers are currently blocked in `prometheus/org-infra`, specifically [prometheus/org-infra#176](https://github.com/prometheus/org-infra/pull/176) for `pyrra` and [prometheus/org-infra#180](https://github.com/prometheus/org-infra/pull/180) for `prometheus-elector`, do not need to re-transfer. Because `prometheus/org-infra` is private, incoming non-Member maintainers cannot view or comment on those PRs. Once this proposal is accepted and `ROLES.md` is updated, sponsors and incoming maintainers complete the fast-track verification checklist publicly in a short tracking issue in `prometheus/governance`. Completing the 2 cross-employer sponsor endorsements, nominee 2FA/CoC attestation, and Steering Committee verification unblocks both `org-infra` PRs immediately.

### Open questions

1. Intake repository for `prometheus-community` adoptions. Routing all adoption issues to `prometheus/governance/issues` keeps memberships, SIGs, and repo adoptions in one Steering-Committee-triaged queue while `prometheus-community/community/REPOSITORIES.md` redirects there. An alternative is keeping `prometheus-community/community/issues` as the intake repo and configuring Steering Committee triage there.
2. Default fast-track cap. Should the soft cap before requiring an explicit Steering Committee majority vote be 3 incoming non-Member maintainers per donation, 2, or pure Steering Committee discretion with no fixed number?

## Alternatives

### 1. Require incoming maintainers to follow the standard `ROLES.md` ladder unchanged

Under the status quo, every non-Member maintainer of a donated repository must separately open a Membership Application in `prometheus/governance`, prove 20 contributions in the past year inside Prometheus orgs, collect 2 sponsors, wait for review, and pass a separate Maintainer nomination PR.

Keeping the standard ladder unchanged leaves one uniform rule with zero exceptions. In practice, strict enforcement breaks code donations in three ways:

* Pre-transfer commits do not appear in Prometheus DevStats.
* Mature low-churn tools (`prometheus-elector`) and non-code co-maintainers (`pyrra` UX/UI) fail a raw 20-commit trailing-year check.
* Transferring a repository locks its own authors out of maintaining it until separate governance issues clear.

Those hurdles discourage the exact ecosystem donations Prometheus wants to welcome.

### 2. Unconditional "acquihire" (automatic Member and Maintainer for all listed authors)

Whenever a repository is accepted into `prometheus-community` or `prometheus`, automatically add everyone listed in its existing `README.md` or `MAINTAINERS.md` to `members` and `<repo>-maintainers` without individual verification.

Automatic import is the lowest-friction option and matches how projects like `helm-charts` joined before Governance 2.0. Under Governance 2.0, however, Member status grants Steering Committee voting and candidacy rights. Rubber-stamping unverified external rosters creates a ballot-stuffing loophole for corporate donors, risks inviting inactive former authors who lack 2FA, and skips explicit opt-in to the CNCF Code of Conduct and Prometheus maintainer duties. The verified fast-track keeps onboarding just as fast for legitimate maintainers while closing every one of those holes.

### 3. Repository-only "Outside Collaborator" access without Prometheus `Member` status

Instead of making incoming maintainers Prometheus Members on day one, add them as GitHub Outside Collaborators with `Maintain` permission scoped strictly to the donated repository. Incoming maintainers would earn full Prometheus Member status later via the standard `ROLES.md` ladder once their ongoing commits accumulate in DevStats.

Outside Collaborator access is the strongest alternative because it completely decouples maintaining a donated repository from Steering Committee voting rights, removing election-gaming risk even for large single-vendor donations. We rejected Outside Collaborators for four concrete reasons:

* Direct Outside Collaborator grants break the core invariant of [PROM-95](./0095-teams-and-org-permissions.md) (`members` -> `<repo>-maintainers` with no direct per-user repository grants) and the ladder principle in [ROLES.md](https://github.com/prometheus/governance/blob/main/ROLES.md) that every Maintainer is also a Member.
* GitHub Outside Collaborators cannot belong to organization teams, so they cannot sit in `@prometheus-community/<repo>-maintainers`, cannot receive team-based `CODEOWNERS` review requests, and require a parallel non-team provisioning path in `prometheus/org-infra`.
* Scoped outsider access creates a second-class maintainer caste for people who donated valuable software to Prometheus and actively maintain it under our brand.
* Governance representation matters: once a repository is under the Steering Committee's authority, its active maintainers should have a voice in electing that Steering Committee.

### 4. Host all repositories in a single GitHub organization

Stop distinguishing between `prometheus` and `prometheus-community`, either putting every adopted project directly in `prometheus` or placing all non-server projects in `prometheus-community`.

A single organization removes placement debates and future repo transfers. However, as maintainers confirmed during [PROM-116](./0116-horizontally-scalable-prometheus.md), users treat `github.com/prometheus` as a signal of core production stability. Putting every community exporter or early experiment under `github.com/prometheus` dilutes that signal, while moving mature core deliverables out of `github.com/prometheus` would cause needless churn. Keeping the two-org split with a clear default (`prometheus-community`) and a written graduation bar gives us the best of both worlds.

### 5. Keep the single-sponsor `prometheus-community/community/REPOSITORIES.md` process

Update `REPOSITORIES.md` only to mention `org-infra` Terraform, while keeping single-sponsor approval and leaving maintainer onboarding unspecified.

Single-sponsor approval makes it too easy for one employee to import their own company's repository without cross-employer validation. Leaving `prometheus` primary-org adoption, graduation, and `ROLES.md` onboarding unspecified also fails to resolve the collision blocking [prometheus/org-infra#176](https://github.com/prometheus/org-infra/pull/176) and [prometheus/org-infra#180](https://github.com/prometheus/org-infra/pull/180).

## Action Plan

* [ ] Reach consensus on this proposal in `prometheus/proposals`, hold at least a 2-week public comment window, and approve the `prometheus/governance` amendment with a 2/3 Steering Committee vote per [GOVERNANCE.md](https://github.com/prometheus/governance/blob/main/GOVERNANCE.md#changes-to-the-governance).
* [ ] Add a `PROJECT_ADOPTION.md` policy document to `prometheus/governance` (linked from `GOVERNANCE.md` and `ROLES.md`) defining `prometheus-community` vs. `prometheus` placement, SIG-led adoption and graduation with no-SIG fallbacks, adoption prerequisites, step-by-step intake, and archival rules.
* [ ] Update `prometheus/governance/ROLES.md` with the "Becoming a Member and Maintainer via Project Adoption" fast-track path, covering pre-transfer contribution credit, mature-project and non-code stewardship, the 4 individual checks, and the default cap of 3 fast-tracked maintainers per donation.
* [ ] Add a `.github/ISSUE_TEMPLATE/repo-adoption.yml` issue template and `repo-adoption` label in `prometheus/governance`.
* [ ] Replace the obsolete instructions in `prometheus-community/community/REPOSITORIES.md` with a pointer to `prometheus/governance/PROJECT_ADOPTION.md` and triage or close stale adoption issues in `prometheus-community/community/issues`.
* [ ] Document the atomic repository-import and verified-maintainer-onboarding runbook in `prometheus/org-infra/README.md`.
* [ ] Apply the fast-track verification checklist to unblock the in-flight adoptions in [prometheus/org-infra#176](https://github.com/prometheus/org-infra/pull/176) (`pyrra`) and [prometheus/org-infra#180](https://github.com/prometheus/org-infra/pull/180) (`prometheus-elector`).
