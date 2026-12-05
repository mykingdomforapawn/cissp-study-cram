Unmanaged change is one of the most common causes of outages and of security regressions — more systems are broken by their own administrators than by attackers. Change management makes change **deliberate, reviewed, reversible, and recorded**, so that availability is protected and the documented state stays true (see [[Configuration Management]]).

## Goals

- **Protect availability and security** by reviewing the effect of a change before it happens, not after.
- **Preserve the baseline's accuracy** — an undocumented change silently invalidates every assumption built on the documentation.
- **Make rollback possible**, so a bad change is an inconvenience rather than an incident.
- **Create accountability** — who requested, who approved, who implemented, and when.

## The Process

1. **Request** — a change request stating what changes, why, the systems affected, the security impact, and the back-out plan. A change with no back-out plan is not ready.
2. **Review and approval** — a **change advisory board (CAB)** with technical, business, and security representation evaluates risk, impact, and timing. Routine low-risk changes may be pre-approved as *standard changes* to keep the process from becoming a bottleneck that people route around.
3. **Test** — validated in a non-production environment that resembles production. Untested changes are how a security patch causes the outage. Testing has two audiences: technical testing confirms the change works and breaks nothing else, and **user acceptance testing (UAT)** has the business users confirm it still supports their work. UAT happens **before** implementation; a cost-benefit review afterwards is evaluation, not part of approving the change.
4. **Schedule and communicate** — a maintenance window, with affected parties notified.
5. **Implement** — by someone other than the approver where separation of duties applies (see [[Organizational Roles and Responsibilities]]).
6. **Verify** — confirm the change worked and nothing else broke; roll back if not.
7. **Document** — update the baseline and configuration documentation. The change is not complete until the record matches reality.

## Where the Process Comes From

The request-review-test-implement-document sequence is the change management practice of **ITIL** (see [[Security Control Frameworks]]), the IT service management framework: change, configuration, and release management are all ITIL processes. Delivery methods such as Kanban or Lean Six Sigma organize work and remove waste but are not service management frameworks.

## Emergency Changes

Some changes cannot wait for the next CAB — an actively exploited vulnerability, a production outage. An emergency path exists, with a reduced approval set, but it **defers documentation and review rather than skipping them**: the change is recorded and retroactively reviewed afterwards. An emergency path used routinely is simply a broken process.

## Versioning

- **Version numbers** identify which iteration of a system, document, or piece of software is in use. The common convention is **major.minor.patch** (semantic versioning): a patch release fixes defects, a minor release adds compatible functionality, a major release may break compatibility.
- **Version control systems** keep the full history of code and configuration, with authorship, diffs, and the ability to return to any previous state — which is what makes rollback practical and gives configuration-as-code its audit trail.
- Security relevance: knowing exactly which version is deployed is what lets you answer "are we affected by this advisory?" (see [[Patch Management]]), and prevents the silent regression of an older build being redeployed over a fixed one.

## Configuration Documentation

The record of what is deployed, how it is configured, and why — including dependencies and interconnections. It is what makes incident response, recovery, and audit possible, and it is only useful if change management keeps it current. Documentation that is out of date is worse than none, because decisions get made on it.

## Key Points

- Change management protects **availability** above all, and keeps **documentation true**.
- Core sequence: **request → review/approve (CAB) → test → implement → verify → document**, with a **back-out plan** throughout.
- **Emergency changes defer paperwork, never skip it.**
- **major.minor.patch**; version control is what makes rollback and "which version are we running?" answerable.
