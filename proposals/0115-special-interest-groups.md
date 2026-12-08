## Prometheus Special Interest Groups

* **Owners:**
  * Arthur Sens [@ArthurSens](https://github.com/ArthurSens)

* **Implementation Status:** `Not implemented`

* **Other docs or links:**
  * [Prometheus governance](https://prometheus.io/governance/)
  * [Prometheus contributor roles](https://github.com/prometheus/governance/blob/main/ROLES.md)
  * [Prometheus proposal process](https://github.com/prometheus/proposals#proposal-process)
  * [PROM-95: GitHub teams and repository access](0095-teams-and-org-permissions.md)
  * [Kubernetes community governance](https://github.com/kubernetes/community/blob/master/governance.md)
  * [OpenTelemetry Technical Committee charter](https://github.com/open-telemetry/community/blob/main/tech-committee-charter.md)
  * [CNCF Technical Advisory Groups](https://contribute.cncf.io/community/tags/)

> Special Interest Groups (SIGs) give contributors a clear place to work together. Each SIG has an agreed scope, leads, and a Steering Committee liaison. Leads serve the group, help it make informed decisions, and develop its community. Maintainers keep responsibility for strategy, policy, and implementation in their areas.

## Why

Prometheus contributors already work in groups around repositories and shared concerns. As a group grows, it takes more effort to involve the right people and reach agreement. New contributors can also find it difficult to identify useful work or people who can help them.

A SIG gives this work a clear home. Contributors can find its purpose, current work, leads, and public discussions. Leads help people with different goals find solutions they can support. They keep decisions close to the people who understand the work.

SIGs can also help develop an area that needs more contributors. The Steering Committee can identify a need and help people form a group. Its leads then build participation and help turn shared goals into progress.

The main benefits are easier participation and faster, informed decisions. Leads need time and judgment to achieve these benefits. This proposal defines their responsibilities and the support they can expect.

## Goals

* Give contributors a clear place to participate in each recognized area.
* Help groups reach informed decisions through leadership and consensus.
* Support leads who have a vision for their area and will work to develop it.
* Define a simple process to recognize SIGs and support their work.

## Non-Goals

* Create the first SIGs or assign existing repositories to them.
* Add a level to the contributor ladder or change contribution counts.
* Create new repository access rules or infrastructure automation.
* Define a procedure for every dispute, vacancy, or change in membership.

## How

### SIG scope and participation

A SIG is a recognized group with responsibility for an agreed area of Prometheus. Its scope can cover related repositories, a shared technical concern, or a community function. This framework covers `prometheus` and `prometheus-community`.

The SIG's public charter states its purpose, scope, and responsibilities. A SIG can form around an existing informal group or an emerging area. It does not need assigned repositories or an established group of implementers.

Anyone can participate. Participants do not need to be Prometheus Members. Work and discussions are public by default. Leads keep the charter, communication channels, and important decisions easy to find.

The SIG chooses how to organize its work. This proposal does not require a meeting schedule or a written internal decision process. If desired, large SIGs can organize sub-groups between themselves.

### Leads

Each SIG has at least two leads who are Prometheus Members. Leads serve the group. They bring affected maintainers and contributors into discussions, help people understand different goals, and build consensus.

Leads should have a clear vision for what their area can become. They develop that vision with the group and commit to doing the work to get there. They welcome contributors, help them develop their skills, and grow participation.

Lead candidates and the Steering Committee discuss their experience and ability to serve the group. Relevant experience includes expertise in the area, guiding discussions and proposals, and leading projects. Selection depends on judgment and the group's needs.

**Limitations on Company Representation:** At least two leads must have different company affiliations. Employment and contracting relationships count as affiliation. Companies in the same conglomerate count as one company, as defined in [GOVERNANCE.md](https://github.com/prometheus/governance/blob/main/GOVERNANCE.md#limitations-on-company-representation). Independent contributors without a company affiliation count separately from companies and from one another. The Steering Committee resolves questions about affiliation without the involvement of members who have a conflict of interest.

### Maintainers and decisions

Maintainers retain responsibility for strategy, policy, and implementation in their repositories or parts of the codebase. Leads help maintainers and other contributors develop shared direction. Within its approved scope, the SIG can organize work and make decisions without separate Steering Committee approval for each decision. It must follow project governance and policies.

Consensus is the normal way to make decisions. Leads help the group find solutions that people can support. When genuine efforts to reach agreement fail, leads can use judgment to make a decision within the SIG's scope. They must hear affected people, consider opposing views, and explain their reasoning. This is a last resort. Frequent reliance on authority is a sign that the group needs leadership support.

Participants can ask the liaison for help or a decision. If the community cannot resolve the issue, it can ask the full Steering Committee to decide. A contested change must wait while the full committee considers an escalation. Other work can continue.

### Steering Committee liaison

Each SIG has a liaison who is a Steering Committee member. The liaison cannot also lead that SIG.

The liaison helps leads develop their leadership, resolve disagreements, and keep work within the charter and project mission. They bring the group's needs to the committee and share wider community priorities with the group. They also help arrange community resources through existing policies and administrators.

The liaison supports the group without approving each routine decision. Participants can ask the full committee to review a liaison decision. The liaison does not take part in deciding an appeal of their own decision.

### SIG creation

Any Prometheus Member can propose a SIG. The Steering Committee can also help form one. Informal groups can continue their work without recognition.

The proposer opens a public charter pull request in `prometheus/governance`, under `sigs/`. Copy this template and replace the instructions in angle brackets:

```markdown
# <SIG name> Charter

## Purpose

<Describe the SIG's purpose and the need it meets.>

## Scope

<Define the areas where the SIG can make decisions.>

### Exclusions

<List the areas outside the SIG's scope.>

## Repositories and responsibilities

<List the initial repositories or other responsibilities.>
<For shared repositories, identify the parts or concerns within this SIG's scope.>
<If no repositories are assigned, state that here.>

## Leads

<!-- List at least two leads who are Prometheus Members and meet the company representation requirement. -->

| Name | GitHub username | Affiliation |
| ---- | --------------- | -------- |
| <Name> | <@username> | <Affiliation> |
| <Name> | <@username> | <Affiliation> |

## Public communication channels

<List the public channels and links that people can use to participate.>

## Steering Committee liaison

<!-- The liaison must be a Steering Committee member who volunteers to serve. -->
<!-- The liaison cannot also lead this SIG. -->

<Name and GitHub username of the liaison.>
```

During review, the proposed leads and liaison discuss the charter with affected maintainers and groups. Assigning an actively maintained repository requires consent from its maintainers. The charter must make responsibilities clear where groups share a repository.

The leads and liaison agree to serve. The Steering Committee reviews the group's purpose, leadership, and scope. It votes on recognition through its decision process. The approved charter records recognition when the pull request is merged.

SIG leadership does not grant repository maintainership or higher repository permissions. Access requests follow existing policies and approval processes.

### Changes and exceptional situations

Leads keep the charter current as people and responsibilities change. Changes to scope require committee approval and agreement from affected maintainers. This includes consent before expanding a SIG's authority over an actively maintained repository.

The Steering Committee handles exceptional situations with the affected community and within project governance. Examples include leadership vacancies, changes in company representation, inactive groups, and dissolution. The committee also arranges support if no liaison is available.

This proposal defines normal SIG operation. It leaves detailed procedures for exceptional cases outside its scope. The community can propose additional rules when experience shows a repeated need.

## Alternatives

* **Keep all groups informal.** Informal groups can work well. Recognition adds a public scope, named leads with clear responsibilities, and committee support. This can help a growing group or an area that needs more contributors.
* **Ask the Steering Committee to direct each area.** SIGs keep discussions close to the relevant expertise. The committee can support leads and resolve issues that the community cannot resolve.

## Action Plan

* [ ] Reach agreement on this proposal.
* [ ] Adopt the required governance amendments through the existing amendment process. Document SIG recognition, leadership responsibilities, liaison support, and committee responsibility for exceptional situations.
* [ ] Update `ROLES.md` to describe Member eligibility for SIG leadership. Preserve maintainer responsibilities, contribution counts, and existing access policies.
* [ ] Add the charter template and an index under `prometheus/governance/sigs/`.
* [ ] Announce the process and invite SIG proposals. Use experience from the first groups to assess whether more guidance is needed.
