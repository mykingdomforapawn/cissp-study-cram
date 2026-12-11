The **systems lifecycle** (ISO/IEC/IEEE 15288, NIST SP 800-160) divides a system's life into stages, each with its own security activity, and applies the proactive stance of [[Secure Design Principles]] to the whole system. A flaw found in requirements or design costs far less to correct than one found in operation. Stage names vary between standards, and the order may repeat when a system is iterated.

| Stage | Purpose | Security focus |
|---|---|---|
| **Stakeholder needs and requirements** | Identify what the system must do and who it serves | Business objectives, regulatory and compliance needs, risk appetite, data sensitivity |
| **Requirements analysis** | Turn needs into specific, testable requirements | Explicit security and privacy requirements, with controls selected from the requirements (see [[Security Evaluation and Authorization]]) |
| **Architectural design** | Define the structure and how components interact | Apply the design principles (least privilege, secure defaults, defense in depth), threat modeling, boundaries, and trust relationships |
| **Development and implementation** | Build the components | Secure coding, code review, dependency and supply chain control, and protection of the build pipeline |
| **Integration** | Combine components into the working system | Check the interfaces and interconnections (see composition in [[Security Model Fundamentals]]), and ensure the integrated whole behaves securely |
| **Verification and validation** | **Verification**: was it built to its specified requirements. **Validation**: does it meet the stakeholders' actual needs | Security testing, penetration testing, and evaluation, which supply the assurance for authorization |
| **Transition and deployment** | Move into the production environment | Secure configuration and hardening, baselines, change control, and the authorization to operate |
| **Operations and maintenance (sustainment)** | Run, monitor, and support it | Patching, monitoring, incident response, and continual assessment, with reauthorization when things change |
| **Retirement and disposal** | Decommission it | Secure data sanitization and destruction, key and account revocation, and archiving of what must be retained |

Each control should trace back to a requirement and each requirement to a stakeholder need, so nothing is built without a reason and nothing needed is missing. Operations feeds back into earlier stages, since new threats, changes, and incidents prompt revised requirements and design. Disposal is often neglected, but data left on retired hardware is a common exposure (see [[Data Protection Methods]] and [[Information and Asset Handling Requirements]]).
