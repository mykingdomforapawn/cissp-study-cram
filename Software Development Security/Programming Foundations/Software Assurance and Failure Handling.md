**Software assurance** is the confidence that software behaves as intended, contains no exploitable flaws, and fails safely when something goes wrong. It is built by process (secure development, review, testing) and cannot be added at the end. The specific coding flaws are in [[Common Architecture Flaws]]; this note covers how assurance is established and how failure is contained.

## Building Assurance

- **Security requirements from the start** — what must be protected and how, set during the early lifecycle stages (see [[Systems Development Lifecycle]]).
- **Secure design** — least privilege, defense in depth, secure defaults, and threat modeling before code is written (see [[Secure Design Principles]] and [[Threat Modeling]]).
- **Secure coding standards** — a defined set of practices that developers are trained on and reviewers check against.
- **Review and testing** — peer code review, static analysis, dynamic testing, and fuzzing (see [[Code Review and Static Testing]] and [[Dynamic Testing and Fuzzing]]).
- **Independent evaluation** — for high-assurance systems, a formal evaluation against stated criteria (see [[Security Evaluation and Authorization]]).
- **Protecting the code itself** — access-controlled repositories and code signing (see [[Release Management and Code Repositories]]).

Assurance is evidence, not a guarantee: testing shows the presence of flaws, never their complete absence.

## Avoiding Failure

The most common root causes of failure are **inputs the developer did not expect**, so most defences are about handling input and errors deliberately:

- **Input validation** — treat all input as untrusted, check it against what is allowed (type, length, range, format), and reject everything else. Validate **server-side**: client-side checks improve usability but an attacker bypasses them. Prefer allowlisting valid input over denylisting bad input.
- **Bounds and limit checking** — confirm values and buffer sizes before use.
- **Error handling** — errors must be caught and handled, and the message shown to users must say little. Verbose errors (stack traces, database errors, paths) are reconnaissance for an attacker; the detail belongs in a protected log.
- **Authentication and session management** — do not invent them; use vetted mechanisms (see [[Credential and Session Management]]).
- **Logging** — record security-relevant events so failures and attacks can be detected afterwards (see [[Logging and Log Management]]).

## Mitigating Failure

Failure cannot be eliminated, so the system's **failure state** is a design decision:

| Behaviour | Meaning | Chosen when |
|---|---|---|
| **Fail-secure** (fail-closed) | On failure, deny access and keep protection in place | Confidentiality and integrity matter most — a failed firewall or authentication service blocks everything |
| **Fail-open** | On failure, allow access and keep operating | Availability or safety matters most — doors unlock for a fire, see [[Personnel Safety and Security]] |
| **Fail-soft** | Terminate non-critical functions, keep core service running at reduced capability | Graceful degradation |
| **Failover** | Switch to a redundant component | High availability (see [[Fault Tolerance and High Availability]]) |

The choice is a trade-off between security and availability or safety, and **human life overrides** both. Whatever is chosen, it should be explicit and tested, not left to whatever the code happens to do.

## Key Points

- **Assurance is built through the whole lifecycle** and expressed as evidence, not proof.
- **Validate input on the server, with allowlists**, and keep error messages quiet while logging the detail.
- **Fail-secure denies on failure; fail-open permits.** Choose deliberately, with safety first.
