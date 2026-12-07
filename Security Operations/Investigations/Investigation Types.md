An investigation is a structured effort to establish what happened, who is responsible, and what should follow. The **type** of investigation is set by the reason it exists, and it determines who leads it, how strictly evidence must be handled, and what the outcome can be. A single incident often triggers several types at once (see [[Categories of Law]]).

## The Five Types

| Type | Purpose | Led by | Standard of proof | Evidence rigor | Outcome |
|---|---|---|---|---|---|
| **Administrative** | Policy violations, operational problems, root cause | The organization (security, HR, management) | Lowest — internal judgement | Low to moderate | Discipline, termination, process change |
| **Criminal** | Violation of criminal law | Law enforcement | **Beyond a reasonable doubt** | **Strictest** | Prosecution: fines, imprisonment |
| **Civil** | Dispute between parties, damages, contract or liability | Attorneys and private parties | **Preponderance of the evidence** | Moderate | Compensation, injunction |
| **Regulatory** | Violation of a law or regulation enforced by an agency | The regulator, with the organization cooperating | Set by the regulator, typically preponderance | Moderate, with disclosure duties | Fines, sanctions, mandated remediation |
| **Industry standards** | Breach of a contractual or industry standard | Standard body, card brands, or their approved investigators | Contractual | Moderate | Penalties, higher fees, loss of ability to operate |

- **Administrative** investigations are the organization's own: an employee misusing resources, a policy breach, a failed process. They are **not** about law, so the organization decides how far to go, but HR and legal counsel should still be involved because the result may be a dismissal. If the findings suggest a crime, the case becomes a criminal one and evidence handling must tighten immediately.
- **Criminal** investigations carry the highest stakes, so evidence collection is the strictest and is normally done by law enforcement (see [[Investigation Process]]). Mishandled evidence is inadmissible.
- **Civil** investigations support litigation. Because the standard is lower, evidence rules are looser than for a criminal case, but **eDiscovery** obligations apply (below).
- **Regulatory** investigations are launched by agencies such as financial or health regulators. The organization usually has a legal duty to cooperate and to produce records on request.
- **Industry-standards** investigations arise from agreements rather than law. The usual example is **PCI DSS**: after a suspected card-data breach, the card brands can require an investigation by a qualified forensic investigator, and the penalties are contractual (see [[Compliance]]).

## Electronic Discovery (eDiscovery)

**eDiscovery** is the process of identifying, preserving, collecting, and producing **electronically stored information (ESI)** in response to a legal request, mostly in civil litigation. ESI means email, documents, chat, databases, logs, backups, and anything else stored digitally.

The **Electronic Discovery Reference Model (EDRM)** describes the stages:

1. **Information governance** — keep data managed in the ordinary course so it can be found later
2. **Identification** — locate the people and systems that may hold relevant ESI
3. **Preservation** — stop deletion of that ESI (a **legal hold**, see [[Information and Asset Handling Requirements]])
4. **Collection** — gather it in a defensible, forensically sound way
5. **Processing** — reduce volume and convert to reviewable formats
6. **Review** — check for relevance and privilege
7. **Analysis** — evaluate content, context, and patterns
8. **Production** — hand over to the requesting party
9. **Presentation** — use it as evidence at depositions, hearings, or trial

Points that matter:
- The duty to preserve begins when litigation is **reasonably anticipated**, not when the lawsuit is filed. Deleting data after that point is spoliation and can bring sanctions.
- Organizations with sound retention schedules and data maps find ESI faster and more cheaply, which is why [[Logging and Log Management]] and retention policy matter here.
- Cloud and third-party hosting complicate discovery: the data is in scope even though someone else holds it, so contracts should cover preservation and access (see [[Contracting and Procurement]]).

## Key Points

- **Type drives rigor**: criminal is strictest, administrative the loosest.
- **Criminal = beyond a reasonable doubt; civil and regulatory = preponderance.**
- **Industry-standards investigations are contractual**, e.g. PCI DSS, not statutory.
- **An administrative case can become a criminal one**; handle evidence as if it might.
- **eDiscovery covers ESI**; the preservation duty starts when litigation is reasonably anticipated.
