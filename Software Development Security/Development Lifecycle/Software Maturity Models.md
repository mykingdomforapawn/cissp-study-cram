A **maturity model** describes how disciplined and repeatable an organization's development process is, as a ladder of levels. The point is that quality and security come from a **managed, repeatable process** rather than from individual heroics, and the model gives a path for improving it. (For the same idea applied to risk, see [[Risk Frameworks]].)

## Capability Maturity Model (CMM / SW-CMM)

The **Software Capability Maturity Model**, from the Software Engineering Institute at Carnegie Mellon, defines five levels:

| Level | Name | Characteristic |
|---|---|---|
| **1** | **Initial** | Ad hoc, chaotic; success depends on individuals |
| **2** | **Repeatable** | Basic project management; earlier successes can be repeated |
| **3** | **Defined** | The process is documented, standardized, and organization-wide |
| **4** | **Managed** | The process is measured and quantitatively controlled |
| **5** | **Optimizing** | Continuous improvement driven by the measurements |

The successor **CMMI** (Capability Maturity Model Integration) generalizes the model beyond software; its levels run **Initial, Managed, Defined, Quantitatively Managed, Optimizing**. Both climb the same path: ad hoc, repeatable, standardized, measured, improving.

## IDEAL Model

**IDEAL** is not a ladder of levels but a **cycle for carrying out a process-improvement program**:

1. **Initiating** — set the context, sponsorship, and goals.
2. **Diagnosing** — assess the current state and find gaps.
3. **Establishing** — plan the improvements and priorities.
4. **Acting** — carry out the improvements.
5. **Learning** — analyze results and feed lessons into the next cycle.

CMM tells you *where you are* on the scale; IDEAL tells you *how to move* up it.

## Software Security Maturity Models

Two models assess the maturity of an organization's **software security** specifically:

- **OWASP SAMM (Software Assurance Maturity Model)** — **prescriptive**: gives a framework to assess and improve across five business functions (**governance, design, implementation, verification, operations**) with maturity levels in each.
- **BSIMM (Building Security In Maturity Model)** — **descriptive**: a measurement of what real organizations actually do, which lets a company compare its practices with its peers.

SAMM's five business functions and their practices:

| Function | Practices |
|---|---|
| **Governance** | Strategy and metrics, policy and compliance, education and guidance |
| **Design** | **Threat assessment, security requirements, security architecture** (threat modeling belongs here) |
| **Implementation** | Secure build, secure deployment, defect management |
| **Verification** | Architecture assessment, requirements-driven testing, security testing |
| **Operations** | Incident management, environment management, operational management |

## Key Points

- **CMM levels: Initial, Repeatable, Defined, Managed, Optimizing** — chaos to continuous improvement.
- **IDEAL is the improvement cycle** (Initiating, Diagnosing, Establishing, Acting, Learning), not a maturity scale.
- **SAMM prescribes; BSIMM describes.**
- **Higher maturity means a repeatable, measured process**, which is what makes secure software consistent.
