## Special Interest Groups (SIGs) and Working Groups (WGs)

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

> TL;DR: This proposal defines how Prometheus creates Special Interest Groups (SIGs). Each SIG can make decisions within an approved scope. SIGs have continuing responsibilities. Working Groups (WGs) work toward a specific goal and disband when they meet that goal. Each SIG has a public charter, at least two leads, and a Steering Committee liaison. SIG leads guide shared work. Repository maintainers decide how to implement that direction. The Steering Committee approves SIG creation and scope changes. It also supports SIGs and resolves disagreements that groups cannot resolve themselves.

## Why

Prometheus contributors already form groups around repositories, projects, and shared concerns. These groups have the knowledge needed to do the work. As the community grows, they need clear responsibilities and authority to make decisions together.

The Steering Committee guides the project and manages its governance. It should help groups use their knowledge to make decisions that support the wider community. If the committee must approve routine decisions, work can slow down. Decisions can also move away from the people who do the work.

The contributor ladder gives maintainers responsibility for strategy and policy in their repository or part of the codebase. This proposal gives SIGs authority over shared direction. Maintainers remain responsible for how their areas implement that direction.

### Problems with the current approach

* **The path into the community is unclear.** People who want to help can struggle to find where to start or whom to ask. SIGs provide groups with clear scopes, public communication channels, and named leads. Contributors can use these channels to meet people, understand shared goals, and find useful work. Continued participation can help them build relationships and take on more responsibility in the community.
* **Decision boundaries are unclear.** Contributors sometimes ask the Steering Committee to make technical decisions while the relevant knowledge can already exist among maintainers. A recognized group with a clear scope would help contributors find the right place for discussion.
* **Shared concerns have no recognized owner.** For example, an exporter or SDK group could define expectations and processes for its area. It could help evaluate and support proposed project donations. The Steering Committee does not always have the knowledge needed to do these evaluations.
* **Related repositories can develop without shared direction.** Contributors can create related repositories without a shared understanding of their purposes. A SIG could help them discuss direction and coordinate work.

> These examples explain why Prometheus should delegate authority. This proposal does not decide the donation process or create a particular SIG.

## Goals

* Define how people propose, review, and recognize SIGs.
* Give recognized groups authority to make decisions within a clear scope.
* Let these groups try new approaches and coordinate work within that scope.
* Make responsibilities and communication channels easy for the community to find.

### Audience

This proposal is for Prometheus Members, maintainers, Steering Committee members, and anyone who wants to participate in a SIG.

## Non-Goals

* Create the first SIGs or assign existing repositories to them.
* Add a level to the contributor ladder.
* Define a general policy for inactive SIGs.
* Implement automation or specify its design.

Changes to governance documents and infrastructure will follow acceptance of this proposal.

## How

### Purpose and authority

A SIG is a recognized group responsible for a continuing area of Prometheus. It has no planned end date. Its scope can include related repositories, a shared technical concern, or a project function.

This framework covers two GitHub organizations: `prometheus` and `prometheus-community`. Each SIG charter defines the group's actual responsibilities and limits of authority.

A SIG can have no assigned repositories. Several SIGs can work on the same repository if their scopes are clear. A charter can cover only part of a repository. The SIG decides how to organize work within that scope.

Working Groups (WGs) bring people together to meet a specific goal. A WG can include representatives from several SIGs. It disbands when it meets its goal. Creation of a WG does not change the approved scopes of the SIGs involved.

Each recognized SIG has the same basic authority within its approved scope. It can set shared direction, define shared practices, organize work, and try improvements. It must follow project governance and policies. It does not need Steering Committee approval for each decision.

SIG leads guide the group and work with repository maintainers. Shared direction and practices apply within the SIG's approved scope. Maintainers decide how to implement that direction in their repositories or parts of the codebase. They can challenge SIG direction through discussion. They explain their concerns and work with leads to find agreement.

Leads and maintainers should try to resolve disagreements together. If they cannot agree, they can ask the Steering Committee to resolve the issue. SIGs can use the same process for disagreements between groups. Groups that agree directly do not need committee approval for their work together. Once a disagreement is escalated to the Steering Committee, the contested change must wait until the committee resolves it. Unrelated work can continue.

### SIG leadership and company representation

Each SIG must have at least two leads who are Prometheus Members.

**Limitations on Company Representation:** At least two leads must have different company affiliations. Company affiliation includes employment or contracting relationships, and companies within the same conglomerate count as one company, following [GOVERNANCE.md](https://github.com/prometheus/governance/blob/main/GOVERNANCE.md#limitations-on-company-representation). Independent contributors without a company affiliation count separately from companies and from one another.

Proposal approval must include at least two leads from each affected SIG who meet this company representation requirement. This also applies when other leads do not respond.

Questions about company affiliation are decided by a majority of non-involved Steering Committee members.

### Proposals that affect SIGs

Design proposals in `prometheus/proposals` must identify each SIG they affect. Each affected SIG's leads must approve the proposal.

The preferred outcome is approval from all leads of each affected SIG. Approval must meet the company representation requirement above.

Some leads might not respond in a reasonable time after a request for review. In that case, approval from at least half of each affected SIG's leads is sufficient. Round up when the number of leads is odd. The company representation requirement still applies.

This alternative applies only when leads do not respond. Contributors must discuss explicit objections. If they cannot resolve an objection, they can ask the Steering Committee to resolve it. The same process applies when affected SIGs cannot agree. A proposal with an escalated objection must not merge until the Steering Committee resolves the objection.

Affected maintainers are encouraged to join proposal discussions. SIG leads give formal approval for their SIG's scope. Maintainers remain responsible for implementation decisions.

Areas without a recognized SIG keep their existing approval process. A proposal can affect both SIG and non-SIG areas. It needs the applicable approvals for each area.

Proposals, developer summits, and other public discussions help contributors develop and record agreement. These forums do not themselves change the authority given through governance and SIG charters. The proposals README will describe the new approval rules.

### How to propose a SIG

Any [Prometheus Member](https://github.com/prometheus/governance/blob/main/ROLES.md#member) can propose a SIG. The Steering Committee can also identify a need and help form a group. Both approaches use the same public review and approval process.

The proposer opens a pull request in [prometheus/governance](https://github.com/prometheus/governance). The pull request adds a SIG charter to the `sigs/` folder. Copy this template and replace the instructions in angle brackets:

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

A group does not need a written decision process before recognition.

During public review, the proposed leads and the Steering Committee seek agreement from affected repository maintainers. Assigning an actively maintained repository to a SIG requires consent from its maintainers. They discuss boundaries with other affected groups. They update the charter until the responsibilities and authority are clear.

The Steering Committee cannot assign an actively maintained repository to a SIG over its maintainers' objections. For repositories without active maintainers, the committee decides the assignment. Proposed leads must agree to serve. A Steering Committee member must volunteer as liaison.

SIG creation requires a Steering Committee vote. The same requirement applies to SIG scope changes and dissolution. For ordinary SIG decisions, approval requires more than half of the non-recused committee members. Recused members do not count toward this threshold.

These are ordinary committee decisions under this framework. They do not change the governance rules themselves. They require public review and discussion with affected maintainers and groups. There is no fixed review period. Changes to governance rules still follow the existing governance amendment process.

The approved charter records the SIG's recognition and scope when it is merged. Informal groups can work together before recognition or without requesting it.

The Steering Committee can reject a SIG proposal. Possible reasons include:

* The purpose or scope is unclear.
* The proposal conflicts with the project mission or policies.
* The scope substantially overlaps another SIG without a clear reason for a separate group.
* The proposed leadership does not meet the eligibility or company representation requirements.
* No Steering Committee liaison is available.

Other reasons are possible. The committee should explain its reasons in the charter pull request. It should state whether changes could resolve its concerns.

If scopes overlap, the committee can suggest that contributors join an existing SIG or propose a change to its scope. Proposers can revise their charter or submit a new proposal when circumstances change.

### Participation and public information

Anyone can participate in a SIG. Participants do not have to be Prometheus Members.

SIG work, meetings, and communication are public by default. This follows the existing Prometheus approach. The community should be able to find charters, current leads, assigned repositories, communication channels, and important decisions. Leads organize participation and keep this information current.

SIGs can develop their own processes as their needs change. This proposal does not require a meeting schedule. It does not require a specific decision process at creation.

Rules for counting contributions stay the same. Work done through a SIG can qualify under existing contribution categories. There is no separate count for SIG membership or participation.

### SIG lead access

SIG leadership is separate from the contributor ladder. Leads receive GitHub Triage permission on assigned repositories while they serve.

Triage permission supports coordination. It does not make a lead a repository Maintainer. Leads who need higher repository permissions must follow the existing maintainer process.

GitHub permissions apply to a whole repository. This remains true when a SIG charter covers only part of it. Access does not increase the SIG's approved authority.

SIG lead teams are separate from repository maintainer teams. SIG leadership does not add a person to maintainer lists or code-owner assignments. The access policy created by PROM-95 must change to allow these separate teams. The infrastructure implementation will define team names and automation.

Access through SIG leadership follows the SIG's approved repository assignments. When a lead leaves, access given through that role is removed. When a repository leaves the scope, access given through that assignment is removed. Access and maintainership held for separate reasons continue.

### Steering Committee liaison

Each SIG has a liaison who is a Steering Committee member. The liaison supports the SIG and helps its work follow the wider community's direction. Prometheus Members have given the committee responsibility for that direction. The liaison helps leads apply it while preserving the SIG's authority within its scope.

The liaison has these responsibilities:

* Bring the SIG's needs, ideas, and concerns to the Steering Committee. Share community direction and priorities with the SIG.
* Help leads keep SIG work within the charter and project mission. Help identify work that groups can do together.
* Approve substantive charter changes to internal organization. Check that these changes support the project mission and vision and stay within scope.
* Approve and coordinate infrastructure and access changes that follow governance rules. Examples include communication channels, GitHub teams, permissions, and specialized code-review groups. Make the changes or arrange for the relevant administrators to make them.
* Help with scope changes and requests for committee decisions.
* Discuss the SIG's health, support needs, and community direction with leads.

The leads and liaison agree on how and when to meet. If the liaison has concerns about direction, they discuss those concerns with the leads. They try to find agreement. They can refer unresolved concerns to the Steering Committee.

The SIG manages everyday coordination within its charter. Liaison approval is needed when work requires substantive charter changes or infrastructure or access changes. Editorial charter updates, such as corrections to contact details, follow the SIG's normal process.

A SIG can disagree with its liaison's decision. It can ask the full Steering Committee to review the issue.

The liaison cannot also lead the same SIG. Committee members who lead a SIG must recuse themselves from decisions on its creation, scope changes, dissolution, escalations, and their own involuntary removal as lead.

A liaison must recuse themselves when the committee reviews an appeal of their own decision. Recused members can provide relevant information before the remaining members discuss and vote.

The committee manages liaison assignments. If a liaison leaves the committee or cannot continue, the committee arranges replacement support. It can reassign SIGs as new committee members join. A SIG keeps its existing authority while the liaison position is vacant. Until a replacement is assigned, the Steering Committee handles liaison responsibilities or appoints another committee member as interim liaison.

### Charter changes and leadership continuity

A SIG proposes scope or repository assignment changes through a charter pull request in the governance repository. Changes can increase or reduce scope. They can also add or remove repositories.

The Steering Committee reviews these changes publicly. It seeks agreement from affected maintainers and groups. Adding an actively maintained repository or expanding a SIG's authority over it requires its maintainers' consent. For repositories without active maintainers, the committee decides the assignment. It uses the ordinary voting threshold described above. The liaison coordinates the related access and infrastructure changes.

A SIG can create subgroups or change its internal structure within its approved scope. Substantive charter changes about this structure require liaison approval. They do not require a full committee vote. Liaison approval does not permit a larger scope.

The SIG selects new or replacement leads, including for planned rotations. The liaison must approve the selection. The incoming leads must agree to serve. All leads must be Members. The group must continue to meet the minimum lead count and company representation requirements.

A lead who leaves voluntarily must give notice. The public charter must be updated. The full Steering Committee decides involuntary removal through its existing removal process. That process must be extended to include SIG leads.

A person who loses Member status is no longer eligible to lead a SIG. Departures or affiliation changes can also leave a SIG unable to meet the minimum lead count or company representation requirements. In these cases, the committee oversees work to restore leadership that meets these requirements. It discusses the situation with participants and affected maintainers. It decides whether to reorganize or dissolve the SIG. These changes do not automatically dissolve the SIG.

The committee can dissolve or reorganize a SIG if its purpose disappears or its responsibilities need to move. A SIG can also request dissolution. Dissolution and scope changes follow the ordinary committee approval process. The public charter or index must record the result. Dissolution does not itself remove repository maintainers or end repository maintenance.

### Access and resource continuity

Access and resources need review when a lead leaves, a repository leaves a SIG's scope, or a SIG dissolves. The liaison coordinates that review. They arrange removal or transfer of access and resources given through the role or assignment. This responsibility covers GitHub and other community services.

People keep access held for separate reasons. Resources needed for continuing work transfer to the responsible people or groups. The Steering Committee is responsible if no liaison is available. Infrastructure documentation will contain operational checklists, including when to rotate credentials.

## Alternatives

* **Use working groups for all coordination.** WGs are useful for goals with an end. SIGs provide continuing responsibility and authority for areas that need shared direction. WGs can bring people from several SIGs together for a specific goal.
* **Require full committee approval for internal organization.** Liaison approval helps organizational changes follow the community mission. SIGs can choose their own structures. The full committee still approves scope changes.
* **Give leads automatic Maintain access or require them to be repository Maintainers.** Triage supports coordination and keeps leadership separate from implementation access. Leads can use the existing maintainer process when they need higher permissions.
* **Keep proposal approval only with repository maintainers.** Approval by affected SIG leads makes their authority over shared direction clear. Maintainers join discussions and keep implementation authority. Areas without a SIG keep their existing proposal approval process.

## Action Plan

* [ ] Reach agreement on this proposal.
* [ ] Adopt the required governance amendments through the existing process. Allow at least two weeks for public comments before a vote. Get approval from at least two-thirds of all current Steering Committee members.
* [ ] Update Member privileges in `prometheus/governance/ROLES.md`. Include the right to propose a SIG and eligibility to serve as a lead.
* [ ] Describe SIG leadership separately from the contributor ladder in `prometheus/governance/ROLES.md`. Include direction, coordination, proposal approval, and Member eligibility. Require at least two leads and document the company representation requirement. Keep contribution-counting rules unchanged.
* [ ] Clarify maintainer responsibilities in `prometheus/governance/ROLES.md`. Maintainers keep implementation authority and work with SIGs on shared direction and practices.
* [ ] Document Triage access in `prometheus/governance/ROLES.md`. Keep the existing maintainer process for higher permissions. Update the PROM-95 access policy and `prometheus/org-infra` configuration for separate SIG lead teams in the applicable organizations. Exclude these teams from maintainer lists and code-owner assignments. Remove access when the role or assignment ends. Preserve access held for separate reasons. Leave team names and automation design to implementation.
* [ ] Update `prometheus/governance/GOVERNANCE.md` to recognize SIGs and distinguish them from WGs. Update Roles, Charter, Decision process, Changes to the Governance, and Authority, Facilitation, and Decision-Making. Describe ordinary voting for SIG creation, scope changes, and dissolution. Require public review and consultation without a fixed review period. Describe liaison approval for internal organization and escalation of unresolved disagreements. Distinguish these decisions from changes to governance rules.
* [ ] Document liaison responsibilities and leadership continuity in `prometheus/governance/GOVERNANCE.md`. Cover liaison assignment, approval, infrastructure changes, separation from leadership, and replacement. Include the rules that exclude involved committee members from discussions and votes. Cover SIG-selected leads with liaison approval, departures, eligibility changes, affiliation changes, restoration of leadership, and dissolution. Extend Involuntary Removal or Demotion to SIG leads.
* [ ] Update `prometheus/proposals/README.md` with SIG proposal approval rules. Require proposals to identify affected SIGs and get approval from their leads. Describe the preference for approval from all leads. Describe the alternative for leads who do not respond: at least half of each affected SIG's leads, rounded up. Require approval from at least two leads in each affected SIG who meet the company representation requirement, including when this alternative applies. Cover objections, escalation, maintainer participation, and existing approvals for areas without SIGs.
* [ ] Add a SIG creation process and charter template under `prometheus/governance/sigs/`. Include required charter fields and clear shared responsibilities. Require maintainer consent to assign an actively maintained repository or expand a SIG's authority over it. Keep Steering Committee authority to assign repositories without active maintainers. Include leadership requirements, including the company representation requirement, and a separate volunteer liaison from the committee. Cover both organizations. Do not require repository assignments.
* [ ] Add an index under `prometheus/governance/sigs/`. Link approved charters. Make current leads, repository assignments, communication channels, and liaisons easy to find.
* [ ] Document the liaison's responsibility for access and resource removal or transfer. Assign responsibility to the committee when no liaison is available. Keep service checklists and credential rotation procedures in infrastructure documentation.
* [ ] Announce the process. Members can then propose SIGs, and the committee can help organize groups where needed.
