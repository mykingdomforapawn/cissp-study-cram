Investigations are planned and legally constrained. The process below follows [[Incident Response Process]], which finds the incident and contains it, then leads into the forensic work in [[Digital Forensics]]. The recurring tension is between speed (get systems running again) and care (keep evidence usable).

## Gathering Evidence

Ways evidence can be obtained, from the least to the most forceful:

- **Voluntary surrender** — the owner hands it over, such as an employee giving up a device. Within the organization, policy and **consent** (acceptable use policies, logon banners, and monitoring notices) let it collect evidence from company systems without further permission (see [[Employment Agreements and Policies]]).
- **Subpoena** — a court order to produce documents or records. The recipient is **warned**, so the evidence can be destroyed, and a subpoena is a poor choice when that risk is real.
- **Search warrant** — issued by a court on **probable cause**, it lets law enforcement search and seize **without warning**, which preserves evidence. It is the strongest option because the target cannot tamper in advance.
- **Exigent circumstances** — if evidence is about to be destroyed, law enforcement may act without a warrant.

The **Fourth Amendment** limits government search and seizure (see [[Laws]]). A private organization searching its own systems under its own policies is generally not bound by it, but if a private party acts **at the direction of law enforcement**, it can become a government agent and the same limits apply.

## Calling in Law Enforcement

Whether to involve law enforcement is a **management and legal** decision, not a technical one. It should be settled in the incident response plan, before an incident.

| Reason to call | Reason to hesitate |
|---|---|
| Authority to obtain warrants and subpoenas | **Loss of control** over the investigation and its timing |
| Investigative skills, tools, and jurisdictional reach | Possible **publicity** and reputational harm |
| Prosecution may deter future attacks | Seized equipment may be kept for a long time |
| Some incidents must be reported by law | Investigators' goals may not match the business's |

Involve law enforcement **early**, before evidence is disturbed, if the incident is serious or may be a crime. Once they are involved, follow their guidance, because untrained staff can contaminate evidence.

## Conducting the Investigation

- **Approval and scope first.** Written authority, a defined scope, and legal counsel involved from the start. Confidentiality matters: need-to-know only.
- **Preserve before analyzing.** Collect and secure evidence, with chain of custody, before conclusions are drawn.
- **Follow the evidence**, not a theory. Keep an open mind about who is responsible; insiders and external attackers look alike at first.
- **Separate roles**: investigators collect and analyze; management decides what to do about the results.
- **Never investigate by retaliating** or by accessing systems you are not authorized to touch.

## Interviewing Individuals

- An **interview** is a non-accusatory conversation to gather information from witnesses and employees. An **interrogation** is accusatory and aims to obtain a confession; it is done by **law enforcement**, not by company staff.
- Corporate interviews should include **HR or legal counsel**, be documented, and be conducted by people who are not conflicted. Interviewees should be told the purpose and treated consistently.
- Do not make promises or threats, and do not accuse before the facts are established.

## Data Integrity and Retention

- **Integrity** — evidence is protected by hashes, access controls, and write protection, and kept in a secure location with the chain of custody maintained.
- **Retention** — evidence is kept **until the matter is fully closed**, including appeals, and for as long as law, regulation, or a **legal hold** requires (see [[Information and Asset Handling Requirements]]). It is then disposed of securely under the retention schedule.

## Reporting and Documenting

- **Document continuously**: what was done, by whom, when, with which tools, and what was found. Notes are made at the time, not reconstructed later.
- The **final report** states the scope, methods, findings, and conclusions, written for its audience: management needs a clear summary without jargon, courts and regulators need defensible detail.
- Stick to **facts**; label opinion as opinion. Reports can be demanded in litigation, so wording should be careful, and **legal counsel** should direct it where privilege may apply.
- Findings feed back into the **lessons learned** step of incident response.

## Key Points

- **Subpoena warns the target; a search warrant does not.**
- **Calling law enforcement is a management and legal decision**, and costs the organization control.
- **Interviews gather information; interrogations seek confessions** and belong to law enforcement.
- **Retain evidence until the case is closed**, including appeals.
- **Reports are factual, audience-appropriate, and may be discoverable.**
