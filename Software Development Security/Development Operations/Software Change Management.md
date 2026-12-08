Software changes constantly after release: fixes, features, and patches. Without control, each change risks breaking the system or introducing a vulnerability, and the team loses track of what is actually running. This note covers the **development side** of change. The general operational process (change advisory board, back-out plans, emergency changes) is in [[Change Management]], and the two should agree.

## Three Controls

Software change is governed by three linked controls:

| Control | Question | What it does |
|---|---|---|
| **Request control** | *What* change is wanted, and is it worth doing? | Users and stakeholders submit requests through a defined channel. Requests are recorded, prioritized, and costed, so work follows business need and users get a status. |
| **Change control** | *How* is it done safely? | The developers analyze the request, build the change in the **development environment**, test it, and prepare a way to **roll back**. Stops unauthorized or untested modification and keeps each change traceable to a request. |
| **Release control** | *When and by whom* does it go live? | The approved, tested change is released to production by an authorized party (see [[Release Management and Code Repositories]]). |

The sequence mirrors the operational process in [[Change Management]]: **request, review, test, implement, document**.

What change control must guard against: a change that **works but weakens security** (a fix that opens a hole), a change **made outside the process** by someone with access, and a change that **cannot be undone**.

## Software Configuration Management (SCM)

**Software configuration management** tracks and controls the state of the software through its life, so that the exact contents of every version are known and reproducible. It has four parts:

1. **Configuration identification** — define what is under control: source files, libraries, build scripts, documents, and each version of them.
2. **Configuration control** — changes to those items go only through the change process.
3. **Configuration status accounting** — record the current state, version, and history of every item, so "what is deployed?" always has an answer.
4. **Configuration audit** — verify that the real system matches the records, to find unauthorized or undocumented changes.

SCM is the software-specific form of [[Configuration Management]], and it is what makes patch decisions possible: knowing exactly which version and components are deployed lets you answer "are we affected?" when a flaw is disclosed (see [[Patch Management]]).

## Why It Matters for Security

- Without change control, **backdoors, logic bombs, and unreviewed code** can enter by one person's decision. Requiring review and a separate approver applies separation of duties (see [[Organizational Roles and Responsibilities]]).
- Traceability from request to code to release gives **accountability** and speeds up investigation.
- Controlled, versioned changes let a bad release be **rolled back** quickly.
- Rapid delivery methods do not remove the need; they **automate the controls** inside the pipeline (see [[DevOps and DevSecOps]]).

## Key Points

- **Request control** (what and why), **change control** (how, tested, reversible), **release control** (approved deployment).
- **SCM's four parts: identification, control, status accounting, audit.**
- **No change outside the process**, and every change traceable to a request.
- **Rollback must always be possible.**
