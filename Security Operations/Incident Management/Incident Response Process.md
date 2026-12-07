Incident response is the organized process of detecting a security incident, limiting its damage, restoring normal operations, and learning from it. Its value comes from being **prepared before it is needed**: decisions about authority, escalation, evidence, and communication made calmly in advance, rather than improvised while systems are down. It sits beside continuity planning: incident response handles the security event itself, while [[BCP vs DRP|BCP/DRP]] keeps the business running and restores it after a disruption.

## Events, Adverse Events, and Incidents

- **Event** — any observable occurrence in a system or network: a login, a file access, a firewall decision. Systems generate millions of them.
- **Adverse event** — an event with a negative consequence: a system crash, unauthorized use of privileges, malware execution.
- **Security incident** — an event or series of events that **compromises, or threatens to compromise, the confidentiality, integrity, or availability** of information or systems, or that violates security policy. An incident is declared; it is a judgement, made by someone with the authority to set the response in motion.

Every incident is an event; very few events are incidents. The organization's incident response policy defines the line, so that staff know what to report and responders know when to escalate. Incidents in this sense are computer security incidents; a fire or a flood is handled by emergency management and continuity planning (see [[Personnel Safety and Security]]).

## Preparation

- **Policy and plan** — what counts as an incident, who has authority to declare one and to disconnect systems, and when to involve legal counsel, senior management, law enforcement, and public relations.
- **The incident response team** — a designated team (often a **CSIRT**, computer security incident response team) with technical, legal, HR, communications, and management representation. Senior management must grant the team its authority in advance; a team that needs permission to isolate a server during the incident is not a response capability.
- **Tools and training** — forensic kits, out-of-band communication, contact lists, and practised procedures (see [[Approval and Implementation]] for the exercise types).
- Preparation also includes the preventive controls that reduce how often incidents happen at all (see [[Preventive Controls]]).

## The Response Steps

Different references divide the process differently, but they describe the same flow. A common breakdown into seven steps:

1. **Detection** — an alert from an IDS, antimalware, or SIEM, an anomaly in logs, or a report from a user. Many alerts are false positives, so the first job is **triage**: decide whether this is a real incident and how severe it is (see [[Security Monitoring and SIEM]]).
2. **Response** — activate the team. Responders begin collecting evidence and documenting every action they take, from the start.
3. **Mitigation (containment)** — limit the scope and stop the damage spreading: isolate the affected system from the network, disable a compromised account, block an attacking address. **Isolate rather than power off** where possible: shutting a system down destroys the volatile memory that may hold the evidence of what happened.
4. **Reporting** — internally, up the chain to management; externally where law, regulation, or contract requires it, such as breach notification to regulators and affected individuals within a set deadline (see [[Laws]]). Reporting runs in parallel with the other steps rather than waiting until the end.
5. **Recovery** — return systems to normal operation, typically by rebuilding from a known-good image or backup and restoring data. A rebuilt system must be **configured securely before it returns to service**, or the same attacker walks back in (see [[Configuration Management]]).
6. **Remediation** — **root cause analysis**: find the underlying weakness that allowed the incident and remove it everywhere it exists, not just on the affected system. A missing patch on one server usually means the same patch is missing on others.
7. **Lessons learned** — a review after the incident closes: what happened, what worked, what failed, and what to change. The output is an improved plan, new controls, and training. Skipping it guarantees the same incident again.

**NIST SP 800-61** groups the same work into four phases: **preparation; detection and analysis; containment, eradication, and recovery; post-incident activity**. The seven steps map onto them: detection is detection and analysis; mitigation, recovery, and remediation are the containment-eradication-recovery phase; lessons learned is post-incident activity. Revision 3 of the guide reorganizes the advice around the NIST Cybersecurity Framework functions (see [[Risk Frameworks]]), but the underlying sequence is the same.

## Evidence During Response

Anything gathered during an incident may end up in court or a disciplinary hearing, so it is collected as evidence from the start: preserved unaltered, documented, and tracked through a **chain of custody**. The tension is real: containment and recovery want systems cleaned and back in service quickly; investigation wants them left untouched. The incident response plan decides in advance which takes priority for which kinds of system. Evidence rules and handling are in [[Evidence]], [[Digital Forensics]], and [[Investigation Process]].

## Counterattacks

**Responders do not attack back.** "Hacking back" against an attacking system is illegal in most jurisdictions, the apparent source is often an innocent compromised machine, and it can escalate the attack. Responders block, contain, collect evidence, and involve law enforcement where appropriate.

## Insider Incidents and Sabotage

**Sabotage** is deliberate damage by an insider: deleting data, planting a logic bomb, disrupting systems. It is most likely from disgruntled employees, especially around termination (see [[Personnel Security Lifecycle]]). It is hard to prevent because the insider holds legitimate access; the controls are least privilege, separation of duties, monitoring of privileged activity, and prompt revocation of access when employment ends (see [[Privileged Account Management]] and [[Identity and Access Provisioning Lifecycle]]). An insider incident involves HR and legal counsel from the start.

## Key Points

- **Event → adverse event → incident**: an incident threatens CIA or violates policy, and is formally declared.
- **Preparation and authority come first** — the team must be empowered before the incident.
- **Seven steps: detection, response, mitigation, reporting, recovery, remediation, lessons learned**; NIST SP 800-61 groups them into four phases.
- **Contain by isolation, not shutdown** — powering off destroys volatile evidence.
- **Recovery restores; remediation removes the root cause** everywhere it exists.
- **Never counterattack** — block, preserve evidence, involve law enforcement.
- **Lessons learned feeds the next round of preparation.**
