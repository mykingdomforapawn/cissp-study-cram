The **systems development lifecycle (SDLC)** is the structured sequence a software project moves through, from the first idea to retirement. Security is cheapest and most effective when it is part of every phase; a flaw found in requirements costs far less than one found in production. The SDLC is the software-focused counterpart of the broader [[Information System Lifecycle]], and it describes *what* happens, independent of the *model* that arranges it (see [[Development Lifecycle Models]]).

## The Phases

| Phase | What happens | Security activity |
|---|---|---|
| **Conceptual definition** | The purpose and scope of the system are stated at a high level | Basic security objectives and the data classification involved |
| **Functional requirements determination** | Specific functions the system must perform are listed | Security functions and compliance obligations become explicit requirements |
| **Control specifications development** | The controls the system will need are specified (also called protection specifications) | Select access control, encryption, audit and other controls; threat modeling (see [[Threat Modeling]]) |
| **Design review** | The design is examined before any code is written | Review architecture against the control specifications — the cheapest point to catch a design flaw |
| **Coding** | The system is built | Secure coding standards, protected repository |
| **Code review walk-through** | Peers read the code against the requirements and standards | Find defects and insecure code (see [[Code Review and Static Testing]]) |
| **System test review** | The assembled system is tested | Security testing, and user acceptance testing that the system does what users need (see [[Dynamic Testing and Fuzzing]]) |
| **Maintenance and change management** | The system is operated, patched, and modified | Controlled change, patching, and reassessment (see [[Software Change Management]]) |

Government guidance (NIST SP 800-64) names the same arc as **initiation, development/acquisition, implementation, operations and maintenance, and disposal**. Disposal is the phase most often forgotten: data and keys must be sanitized and the system retired deliberately (see [[Information System Lifecycle]]).

## Principles That Run Through Every Phase

- **Security is built in, not bolted on**, and requirements trace to controls and controls to tests.
- **Separate environments** — development, test (or staging), and production are kept apart, and developers do not have unreviewed access to production. This is separation of duties applied to software (see [[Organizational Roles and Responsibilities]]).
- **Never test with live data** unless it is masked or anonymized; test environments are usually less protected (see [[Data Protection Methods]]).
- **Testing happens at several levels**: units, integration, system, and acceptance. The techniques are covered in [[Security Testing, Assessment, and Audit]] and the Software Testing notes.
- **Verification versus validation**: verification asks whether the system was built to specification; validation asks whether the specification matches what the stakeholders needed.

## Key Points

- **The phases run from concept to maintenance**, and security belongs in every one — earliest is cheapest.
- **Control specifications** are decided before design and coding, not after.
- **Maintenance is not the end:** change management governs everything after release.
- **Separate development, test, and production**, and keep live data out of test.
