The disaster recovery plan (DRP) is the technical, executable part of continuity (see [[BCP vs DRP]]). It must be usable by **people under stress who may not be the ones who wrote it**, so it is specific, short on prose, and kept where it can be reached **without the systems it describes** (printed copies, off-site, an offline or cloud copy). It implements the strategy in [[Recovery Strategy]] and the data side in [[Backup and Data Recovery]].

## Plan Contents

- **Emergency response** — immediate actions and **checklists** for the first minutes: protect life first, then evacuate, shut off utilities where needed, call emergency services, and activate the plan. Responders may be the first to arrive, so each step should be short enough to follow under stress.
- **Personnel and communications** — who is on the recovery teams, their **call tree**, alternates, and how to contact everyone. Teams are defined by function (infrastructure, applications, data, facilities, communications) and each has a leader and a backup. Includes **notification** of management, staff, customers, regulators, and the press through a single spokesperson (see [[Recovery Strategy]]).
- **Assessment** — a team **assesses the damage** to decide what is affected, how long recovery will take, and whether to **declare a disaster**. Declaring triggers alternate sites, which cost money and effort, so the decision rule should be written down in advance.
- **Utilities** — the plan lists the power, water, cooling, and telecom each recovery location needs, with providers and emergency contacts (see [[Utilities and Equipment Failure]]).
- **Logistics and supplies** — everything staff need to work: **transport** to the site, food, lodging, equipment, forms, **spare hardware**, and cash. Also **vendor** and **service-level agreement** contacts, plus pre-arranged emergency purchasing authority.
- **Documentation** — current **network diagrams, system inventories, configurations, restore procedures, and credentials**, stored securely off-site. A plan with stale diagrams recovers a system that no longer exists. Documentation and training also need **change control** so they follow changes in the environment (see [[Change Management]]).

## Plan Documents

One plan serves several audiences, so it is usually a **set of documents**:

- **Executive summary** — a high-level, non-technical view of the whole effort, for senior management and for **public relations and others who need an overview** while recovery is underway.
- **Technical guides** — detailed procedures for the IT staff doing the recovery.
- **Department-specific plans** — what each business unit does to continue or restore its own function.
- **Checklists** — short, step-by-step lists for the first actions and for each recovery task.

## Recovery vs Restoration

These are two separate phases with **separate teams**:

- **Recovery** — getting **critical functions running again**, often at the **alternate site** or in a degraded mode. The goal is meeting the RTO.
- **Restoration** — **returning to the primary site** (repaired or new) and to normal operations. This is done **after** recovery, carefully and without rushing, because production must be moved back without losing data.

- Recovery brings up the **most critical** systems **first**; restoration moves back the **least critical** first, so a mistake costs the least.
- A recovery team keeps the business running while a separate **salvage** team assesses and rebuilds the primary facility.
- The disaster is **over** when operations are back at the primary site and normal.
- Moving back needs a **return plan**, data **synchronization**, and tested **cutover**.

## Training, Awareness, and Documentation

Everyone with a role in the plan needs **training** on it, and everyone else needs **awareness** of what to do, where to go, and whom to call (see [[Security Awareness, Training, and Education]]). Recovery team members need **hands-on** practice, **cross-training** so no role depends on one person, and the plan itself must be **up to date and accessible** to those who need it.

## After the Event: Lessons Learned

After any test or real disaster, a **lessons-learned review** (an after-action report) records what **worked, what did not, and what to change**, and the plan is **updated** accordingly (see [[Approval and Implementation]]). The review should be **blameless** and happen soon, while memory is fresh.

## Key Points

- **Life safety first**, then assess, declare, and recover.
- **Declaring** a disaster is a deliberate decision with written criteria.
- **Recovery** restores critical functions (often at an alternate site); **restoration** returns to the primary site, least critical first.
- **Keep copies off the affected systems**: a plan stored only on the failed servers is useless.
- **Lessons learned** after every test or event feed back into the plan.
