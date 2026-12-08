Traditionally, developers wrote the software and then threw it over a wall to operations to run, and security reviewed it at the end, if at all. **DevOps** removes the walls: development, quality assurance, and operations work as one team with shared responsibility and heavy automation, so software is delivered in small changes, frequently. **DevSecOps** adds security as a full partner in that flow rather than a gate at the end.

## CI/CD

The automated pipeline that makes frequent delivery safe:

| Term | Meaning |
|---|---|
| **Continuous integration (CI)** | Developers merge changes into a shared repository often, and every merge triggers an **automated build and test** |
| **Continuous delivery** | Every successful build is automatically prepared as a release candidate, but a **person approves** the push to production |
| **Continuous deployment** | Every build that passes the automated checks goes **straight to production** with no manual step |

The pipeline is the process: the same steps run every time, so the checks cannot be skipped by a hurried person (see [[Software Change Management]] and [[Release Management and Code Repositories]]).

## DevSecOps: Shifting Security Left

"Shift left" means moving security checks **earlier** in the lifecycle, where flaws are cheapest to fix, and **automating** them so they run on every change:

- **Static analysis (SAST)** on source code at commit (see [[Code Review and Static Testing]]).
- **Software composition analysis** to find vulnerable libraries and dependencies (see [[Programming Languages and Development Tools]]).
- **Secret scanning** to catch credentials before they are committed.
- **Infrastructure as code scanning** to catch insecure templates (see [[Microservices, IaC, and Immutable Architecture]]).
- **Dynamic analysis (DAST)** and fuzzing against a running test build (see [[Dynamic Testing and Fuzzing]]).
- **Container image scanning** before images are deployed.
- **Automated gates**: a build that fails a security check does not proceed.

Automation does not replace human work. Threat modeling, design review, and penetration testing still need people (see [[Threat Modeling]] and [[Penetration Testing]]).

## Security Concerns in DevOps

- **Speed versus control** — releases many times a day cannot wait for a manual change advisory board, so approvals are **built into the pipeline** and low-risk changes are pre-approved as standard changes (see [[Change Management]]).
- **The pipeline is a high-value target** — it holds deployment credentials and decides what is shipped. A compromised pipeline compromises every system it deploys to. Restrict access, protect its secrets, log it, and require review of pipeline changes.
- **Separation of duties** can blur when one team writes, deploys, and operates. It is kept through automated approvals, peer review, and restricted production access.
- **Culture** — blame-free collaboration, and security teams that supply tools and guidance instead of acting as a bottleneck. A **security champion** within each team helps (see [[Organizational Roles and Responsibilities]]).
- **Everything is code**: infrastructure, configuration, and pipeline definitions are stored in version control and reviewed like application code.

## Key Points

- **DevOps unites development, QA, and operations**; **DevSecOps** builds security into that flow.
- **Continuous delivery has a manual approval before production; continuous deployment does not.**
- **Shift left:** automated security checks at every commit and build.
- **Protect the pipeline**, since it controls what runs in production.
