Structured approaches for implementing, measuring, and communicating security controls; a common language and baseline underpinning [[Security Governance & Management]] and the audits in [[Organizational Security Processes]]. They are not a hierarchy but complement each other: COBIT aligns IT with the business, ISO/NIST define security standards, ITIL manages IT operations.

**ISO/IEC 27000 series** — international standard for an Information Security Management System (ISMS); commercial (paid) and broad/flexible.
- **ISO 27001** — the *requirements* for an ISMS; the certifiable standard (you get audited and certified against it).
- **ISO 27002** — code of practice with *implementation guidance* for controls (the how-to).
- ISO 27005 (risk management) is in [[Risk Frameworks]].

**NIST**
- **SP 800 series** — originally for US federal agencies, now the de-facto standard for detailed technical controls. Free and more prescriptive than ISO.
- **Cybersecurity Framework (CSF)** — higher-level risk lifecycle organized into functions rather than controls. Functions and version history are in [[Risk Frameworks]], as is the **RMF** (SP 800-37).

**FedRAMP (Federal Risk and Authorization Management Program)** — a US government-wide program that standardizes security assessment, authorization, and **continuous monitoring** for the cloud products and services federal agencies use. Unlike the CSF (critical infrastructure and commercial organizations), ISO 27001 (nation- and industry-agnostic ISMS), or CIS (configuration benchmarks for operating systems, applications, and hardware), it is specific to cloud services sold to the federal government.

**COBIT (Control Objectives for Information and Related Technologies)** — a *governance* framework aligning IT goals with business goals ("does this IT project help the business?"). Heavily used by auditors and for regulatory compliance (SOX). Six principles:
- **Provide stakeholder value** — IT exists to deliver value to those with a stake
- **Holistic approach** — people, process, and technology together
- **Dynamic governance system** — adapts as the organization and environment change
- **Governance distinct from management** — governance sets direction and monitors; management plans and runs; conflating them removes oversight
- **Tailored to enterprise needs** — adapted, not adopted wholesale
- **End-to-end governance system** — all information and technology, not just the IT department

**ITIL (Information Technology Infrastructure Library)** — IT service management (ITSM), focused on quality and customer satisfaction through processes such as change, incident, and problem management. Security is only one part (Service Design).

**PCI DSS (Payment Card Industry Data Security Standard)** — protects cardholder data wherever it is stored, processed, or transmitted. Imposed **contractually by the card brands**, not by government or a standards body, and a condition of processing card payments. Prescriptive (specific requirements, where ISO and COBIT set flexible objectives); non-compliance brings commercial penalties (fines, higher fees, loss of processing rights). The clearest **industry-imposed** framework, distinct from voluntary standards and legal requirements.
