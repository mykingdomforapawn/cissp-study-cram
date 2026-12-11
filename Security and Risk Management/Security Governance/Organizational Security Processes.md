Formal activities that confirm the controls defined in [[Security Governance & Management]] and [[Security Control Frameworks]] actually work.

- **Assessment** — evaluates whether controls are effective; typically collaborative, internal or external
- **Audit** — formal, independent examination for compliance; the auditor has no stake in the outcome

## Due Diligence and Due Care

Two concepts that define legal and ethical responsibility in security:

- **Due Diligence** — investigating and understanding risk; knowing what you *should* do (reviewing the inventory and finding unpatched systems).
- **Due Care** — implementing controls to address known risks; *doing* it (applying the patches).

Diligence without care is negligence: an organization that identified a vulnerability and did nothing is liable when a breach results.

## Assessment and Audit Methods

- **On-site assessment** — visit the site, interview personnel, observe routines to see how policy is implemented in practice (e.g., walking the server room to check physical controls against the documents).
- **Document exchange and review** — review data flow documentation, data exchange agreements, and prior assessments to evaluate how data is handled and shared.
- **Process/policy review** — check that written policies are complete, current, and enforceable against a compliance framework (e.g., an AUP that misses cloud storage).
- **Third-party audit** — an independent external auditor with no stake in the outcome examines controls against a standard (ISO 27001, SOC 2); the report is evidence customers can rely on.

Technical testing (vulnerability scanning, penetration testing) is covered in [[Vulnerability Scanning]] and [[Penetration Testing]].

## Third-Party Governance

External oversight applied to an organization, or by an organization to its own suppliers. The obligation can come from law, regulation, industry standards, contract, or licensing. It generally involves an outside investigator or auditor, using the methods above. An organization is both subject (regulators and customers oversee it) and exerciser (it oversees its vendors).

**Authorization to operate (ATO)** — formal permission for a system or supplier to be used in an environment, granted on evidence that security requirements are met. Failing to provide sufficient documentation can cost an ATO, and when a review finds a supplier below its minimum requirements, **withdrawing the authorization** is the right response (writing a report leaves an inadequately secured supplier in production).

Minimum security requirements for a third party are modeled on the organization's **own security policy**: a party handling your data should meet at least your own standard. An audit or scan of the vendor shows its current state, not what it ought to meet.
