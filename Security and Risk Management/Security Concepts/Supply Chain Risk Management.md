Identifying, assessing, and mitigating security risks introduced through third-party vendors, suppliers, hardware manufacturers, and service providers. Every external dependency is a potential attack vector outside your direct control. Agreement types (SLA, MOU, ISA, MSA, ...) are in [[Vendor, Consultant, and Contractor Agreements]]; building security into acquisition is in [[Contracting and Procurement]].

## Key Risks

**Hardware Risks**
- **Counterfeit components** — fake hardware that may fail prematurely or contain backdoors
- **Firmware/BIOS tampering** — malicious code inserted during manufacturing or shipping
- **Hardware implants** — physical modifications to intercept or manipulate data
- **Silicon Root of Trust** — hardware-anchored mechanism (typically a dedicated chip) that validates firmware integrity before the OS loads; see [[Security Capabilities of Information Systems]]
- **Physically Unclonable Function (PUF)** — unique manufacturing variations in silicon form a hardware "fingerprint" that cannot be cloned; verifies chip authenticity and counters counterfeiting

**Software Risks**
- **Compromised open source libraries** — malicious code injected into widely-used dependencies (e.g., Log4Shell)
- **Malicious updates** — legitimate update mechanisms hijacked to distribute malware (e.g., SolarWinds)
- **Backdoors in commercial software** — intentional or coerced vulnerabilities introduced by the vendor
- **SBOM (Software Bill of Materials)** — inventory of all components, libraries, and dependencies in a product; enables rapid exposure assessment when a component vulnerability is disclosed (required by US Executive Order 14028)

**Vendor Access and Multiparty Risks**
- Third parties with privileged access extend your attack surface; a vendor breach can cascade directly into your environment
- **Multiparty risk** — when organizations interconnect, each party's posture is a risk to every other: one compromised contractor exposes all its clients, a joint venture is only as secure as its least mature partner, incident response must coordinate across legal entities, and liability is diluted ("whose breach was it?")
- Response: contractual (security baselines, right-to-audit, breach notification SLAs) plus technical isolation (segmented access, scoped credentials)

## Risk Controls

- **Due diligence in vendor selection** — vet security posture, certifications, and audit history before engagement
- **Minimum security requirements** — a baseline every vendor must meet as a condition of engagement, modeled on the organization's own policy (see [[Organizational Security Processes]])
- **Third-party audits and SOC reports** — independent verification that vendor controls work as claimed
- **End-of-life management** — unsupported hardware or software in the supply chain introduces unpatched vulnerabilities with no remediation path; must be tracked and replaced
- **Single-source dependency** — relying on one supplier creates a single point of failure; diversification reduces supply chain disruption risk
