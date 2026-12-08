Most software in an organization was not written by it: commercial packages, open-source components, outsourced development, and cloud services. Buying or adopting software moves some of the work but **none of the accountability** — the organization owns the risk of what it runs. The general supply chain view is in [[Supply Chain Risk Management]] and the contract types in [[Vendor, Consultant, and Contractor Agreements]]; this note covers what is specific to software.

## Kinds of Third-Party Software

- **Commercial off-the-shelf (COTS)** — vendor-built and closed; you rely on the vendor's quality and patching.
- **Open source** — source is available and often free, but **no vendor is accountable**. Risks: unmaintained projects, undiscovered flaws, and malicious packages inserted into a dependency chain. License terms (permissive versus **copyleft**, which can require sharing derived code) create legal obligations (see [[Laws]]).
- **Custom or outsourced development** — written by a contractor to your specification; you are responsible for requiring the same secure-development practices you would apply internally.
- **Software as a service** — the provider runs it; the shared responsibility split applies (see [[Cloud Service and Deployment Models]]).

## Assessing Software Before Acquisition

- **Vendor due diligence** — the vendor's security record, its own secure development practices, how it handles vulnerability reports, and its financial stability.
- **Independent assurance** — certifications, formal evaluations, or SOC reports (see [[Security Evaluation and Authorization]] and [[Audit Types and Reporting Standards]]).
- **Know the contents** — request an **SBOM** and run **software composition analysis** to see the libraries inside and their known vulnerabilities.
- **Test it yourself** — vulnerability scanning, penetration testing, and code review where the source is available (see [[Vulnerability Scanning]] and [[Penetration Testing]]). Never deploy untested software into production.
- **Evaluate fit** — what data it will touch, what access it needs, and how it integrates (see [[Application Programming Interfaces]]).

## Source Code Escrow

If a vendor goes out of business or abandons a product, the customer may be left with software nobody can fix. In a **source code escrow** arrangement the vendor deposits the source code with a **neutral third party**, who releases it to the customer only on defined triggers such as bankruptcy or end of support. It protects continuity for critical custom or niche software; it is only useful if the escrowed code is verified to build and stays current.

## Service-Level Agreements

An **SLA** is the contract term that states what service the provider must deliver and how it is measured. For software and services it should cover:

- **Availability and performance** targets (uptime percentage, response time).
- **Security requirements**: patching and **vulnerability-fix timeframes**, incident notification deadlines, encryption and data handling, and breach responsibilities.
- **Support and maintenance**, including how long the product is supported (**end of life** is an unpatched-vulnerability risk).
- **Right to audit** and to receive evidence of the provider's controls.
- **Remedies** for missing targets, and **exit terms**: data return and deletion, and transition help.

An SLA only helps if it is **measured and monitored**; unverified commitments are just text.

## Key Points

- **You can outsource the work, never the accountability.**
- **Open source has no vendor to hold responsible**; know your dependencies through an SBOM and composition analysis.
- **Test acquired software before production**, regardless of vendor reputation.
- **Source code escrow** protects against vendor failure; **SLAs** set measurable security and service obligations and must be monitored.
