Recovery strategy turns the [[Business Impact Analysis]] into decisions about **what to recover first, who is in charge, where to recover, and how fast**. Every choice trades **cost against recovery time**: the closer a strategy gets to zero downtime, the more it costs, so the strategy is sized to each function's RTO and MTD, not to the most critical one.

## Business Unit and Functional Priorities

- The BIA ranks functions by criticality and sets each one's **RTO** and **RPO**. Recovery proceeds in that order, **not** in order of which department is loudest or senior.
- **Life safety systems come first** (fire suppression, alarms, evacuation, environmental controls that protect people), ahead of any business system, because people are always the highest priority.
- Recovery also follows **dependencies**: a function cannot come up before the network, authentication, and data it relies on.
- Priorities must be agreed with business unit leaders in advance, because nobody can negotiate them during a disaster.

## Crisis Management

The disaster response is led by a **crisis management team** with clear authority, a defined chain of command, and **alternates** for each role.

- **Declaration** — a named person decides that a disaster exists and the plan is activated, so activation is not delayed by debate.
- **Command center** — an agreed location (with an alternate) where decisions are made.
- **Succession** — every key role has a deputy, because the primary may be unreachable or injured.
- **Staff training** matters: people must know their role and how to reach the team (see [[Approval and Implementation]]).
- **Human safety comes first**, before systems and data.

## Emergency Communications

Normal channels (email, VoIP, chat) may be down or in the affected building. The plan needs:

- A **call tree** (each person calls a few others) or an **automated notification** service, and current **contact lists** stored off-site.
- **Out-of-band channels**: personal phones, text, satellite phones, radio, an external status page.
- **Pre-approved messaging** and a single spokesperson for customers, regulators, and the press, so statements are consistent.

## Workgroup Recovery

Recovery is not only the data center. Staff need a **place to work** and the tools to do it: **workgroup recovery** relocates teams (a different office, a recovery site, or **home**) with their equipment, data access, and phones. Remote work, VPN capacity, and cloud-based collaboration make this far easier (see [[Remote Access and Telecommuting]]).

## Alternate Processing Sites

An alternate site takes over when the primary is unusable. It must be **far enough away** to avoid the same regional disaster (see [[Disaster Types]]) but near enough for staff to reach, and it needs the **same security controls** as the primary, not a weaker copy.

| Site | State | Activation | Cost |
|---|---|---|---|
| **Hot site** | Fully equipped, current data, mirrored or near-real-time | **Seconds to hours** | Highest |
| **Warm site** | Hardware and connectivity in place, **no current data** | **Hours to days** (restore data from backup) | Medium |
| **Cold site** | Space, power, and cooling only; **no equipment** | **Weeks** (buy, install, restore) | Lowest |
| **Mobile site** | Self-contained **trailer** with equipment, trucked to a location | Days | Medium; useful for regional disasters and flexible placement |

- A **hot site** supports an RTO near zero and often runs in active-active with production; its weakness is cost and the work of keeping it **identical** to production.
- A **cold site** has the classic trap: it is cheap on paper but its real recovery time is long and untested, and may never meet the RTO.
- **Multiple sites** can be mixed: a hot site for critical systems and cold space for the rest.
- A **service bureau** is a **commercial company** that provides processing capacity on demand; the contract must guarantee capacity, since other customers recover from the same regional event.
- The site must be tested regularly (see [[Approval and Implementation]]).

## Cloud Computing

Cloud infrastructure can act as a **hot, warm, or cold site** without owning a facility.

- **Location independence**: cloud-stored backups are reachable from **whichever site** recovery ends up at, which suits plans that have not fixed the recovery location.
- **Cost**: pay for capacity when needed, with only data replication running continuously (a "pilot light" approach); no idle hardware.
- **Speed and geography**: resources start in minutes and can run in several **regions**, so a regional disaster does not take all of them.
- **Responsibility**: the customer still owns recovery of its **own data, configuration, and backups**; the provider's availability SLA does not replace a DR plan (see [[Cloud Service and Deployment Models]]).
- **Concerns**: provider outages, data location rules (see [[Data Localization and Sovereignty]]), exit planning, and a recovery path that does not depend on the same cloud account or identity provider that failed.

## Mutual Assistance Agreements

A **mutual assistance agreement (MAA, reciprocal agreement)** is a pact between two organizations to **host each other's processing** after a disaster. It costs almost nothing, but is **rarely reliable**:

- The partner may lack **spare capacity** or be affected by the **same disaster**.
- **Confidentiality**: each party gets access to the other's systems and data.
- **Compatibility** of hardware and software is needed, and it is **hard to enforce** legally. Few organizations use it for critical systems.

## Database Recovery

Backups alone lose all data since the last backup. These techniques move data off-site **closer to real time** to shrink the RPO (see [[Backup and Data Recovery]]):

| Technique | What is sent off-site | Data loss on failure |
|---|---|---|
| **Electronic vaulting** | **Batch** transfer of backup files to a remote vault, usually on a schedule | Everything since the last transfer |
| **Remote journaling** | **Transaction logs** sent in near-real-time, applied to a remote database copy | Very little (the last log not yet shipped) |
| **Remote mirroring** | A **live, synchronized duplicate** database at a remote site, updated with every write | Almost none; most expensive, needs a hot site |

The order is vaulting (cheapest, largest data loss) → journaling → mirroring (most expensive, least data loss). Mirroring copies **corruption and malicious deletion** as fast as legitimate changes, so it complements point-in-time backups.

## Key Points

- **Recovery order follows the BIA**, with dependencies, and the strategy is sized to the **RTO**.
- **Hot: seconds-hours, warm: hours-days (no data), cold: weeks (empty space), mobile: trailer.**
- A **cold site** is cheap but the least likely to meet an RTO.
- **Cloud** gives flexible recovery, but responsibility for data stays with the customer.
- **Mutual assistance agreements** are cheap and unreliable.
- **Vaulting** = batch files, **journaling** = transaction logs, **mirroring** = live duplicate.
- **Crisis management**: declare, command center, succession; **safety first**.
