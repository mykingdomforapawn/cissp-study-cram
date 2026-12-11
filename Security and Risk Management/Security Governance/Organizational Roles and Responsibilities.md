Roles are themselves a governance control. See [[Security Governance & Management]] for the planning and policy context.

**Senior Manager (The Ultimate Responsibility)** 
* Goal: Bears the final responsibility for all security incidents and the protection of the organization's assets. 
* Key Task: Signing off on security policies, approving budgets, and accepting risk (Risk Acceptance). 
* Note: They can delegate the *work*, but they cannot delegate the *liability*. 

**Security Professional (The Advisor)** 
* Goal: Designing, implementing, and managing the security controls. 
* Key Task: Writing policies (for management to sign), configuring firewalls, incident response. 
* Note: They are the functional experts, but they do not "own" the risk—management does. 
 
**Asset Owner (The Classifier)** 
* Goal: The individual (usually a business unit manager) who is ultimately responsible for a specific subset of data or system.
* Key Task: Determining the data classification (e.g., "Top Secret" vs. "Public") and deciding who gets access (permissions).
* Note: They decide *what* needs to be protected and *how* sensitive it is.

**Custodian (The Implementer)** 
* Goal: The technical hands-on person who manages the data on behalf of the Asset Owner. 
* Key Task: performing backups, patching systems, implementing the access controls defined by the Owner. 
* Note: If the Owner is the "Architect," the Custodian is the "Builder/Maintenance Crew."

**User (The Operator)** 
* Goal: Any individual who accesses data or systems to perform their job duties. 
* Key Task: Following policies, using strong passwords, not sharing credentials, reporting suspicious activity. 
* Note: They are the "front line" and often the weakest link in security. 

**Auditor (The Validator)** 
* Goal: providing an independent assessment of the security controls to ensure compliance. 
* Key Task: Reviewing logs, checking policy adherence, reporting findings to Senior Management. 
* Note: Auditors must be independent to avoid conflicts of interest (they should not check their own work).

**Security Champion (The Advocate)**
* Goal: A member of a non-security team — often a developer, ops engineer, or analyst — who takes up the cause of driving security adoption within their own group.
* Key Task: Encouraging peers to follow secure practices, acting as the first point of contact for security questions on the team, surfacing concerns to the security function early.
* Note: Not a formal security role and carries no special authority — the value is peer influence, not enforcement. Distinct from the CISO (organization-wide authority) and the auditor (independent, compliance-focused).

## Personnel Governance Controls

These controls prevent fraud, limit abuse, and reduce over-reliance on individuals. They are mandated by governance and enforced through HR and management. This note is their home; lifecycle timing is in [[Personnel Security Lifecycle]].

- **Separation of Duties (SoD)**: no single person controls a sensitive process end to end; the process is split across roles so fraud requires **collusion**. Example: the person who initiates a wire transfer cannot approve it. Preventive.

- **Two-Person Control (Dual Control)**: one sensitive *action* needs two authorized people acting together at the same time (two keys turned simultaneously, two custodians present at the key vault). SoD splits a *process* across roles over time; two-person control requires simultaneous participation in *one* step, so it also stops a single approver acting alone within their own authority.

- **Job Rotation**: employees periodically move between roles, exposing irregularities that depended on one person's continuous presence, and cross-training staff. Detective.

- **Mandatory Vacation**: employees must take continuous leave (typically one to two weeks, with no system access) while a colleague covers. Fraud that needs daily intervention to stay hidden surfaces during the absence. Detective.

## Shared Responsibility

- **Everyone has some security responsibility**: users follow policy and report problems, managers enforce it, the security team designs and advises.
- **Third parties share responsibility.** With outsourcing, especially cloud, each side must know which part it operates and secures. The customer always keeps its data and accountability, because accountability cannot be delegated. Service-model split (IaaS/PaaS/SaaS): [[Cloud Service and Deployment Models]]; contractual side: [[Contracting and Procurement]] and [[Supply Chain Risk Management]].
- **Responsible disclosure.** Someone who discovers a new vulnerability reports it to the affected vendor or an information sharing center rather than publishing it before a fix or exploiting it.
