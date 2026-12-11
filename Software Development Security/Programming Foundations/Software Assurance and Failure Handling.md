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
- **Error handling** — the language construct is **try...catch**: code that might fail runs in the `try` block, and the `catch` block handles the failure. `if...then`, `case`, and loops are control flow, not error handling. Errors must be caught and handled, and the message shown to users must say little. Verbose errors (stack traces, database errors, paths) are reconnaissance for an attacker; the detail belongs in a protected log.
- **Authentication and session management** — do not invent them; use vetted mechanisms (see [[Credential and Session Management]]).
- **Logging** — record security-relevant events so failures and attacks can be detected afterwards (see [[Logging and Log Management]]).

## Secure Coding Practices

- **Secure code comments** — comments and documentation must not contain credentials, internal addresses, architecture details, or notes about known weaknesses. Comments in client-side code ship to the user, and source can leak, so review and strip them before release (see [[Release Management and Code Repositories]]).
- **No hard-coded credentials** — passwords, API keys, and tokens embedded in source or configuration travel with every copy of the code, appear in repositories and history, and cannot be rotated without a rebuild. Keep secrets in a **secrets manager or protected configuration**, load them at run time, and scan repositories for them.
- **Memory management** — flaws here crash programs or hand control to an attacker (see [[Common Architecture Flaws]]):
  - **Resource exhaustion** — a program that does not release memory (a **memory leak**), file handles, or connections slowly or suddenly uses up what it needs, causing a denial of service. Release resources on every path, including errors, and limit what any one request can consume.
  - **Pointer dereferencing** — a pointer that is **null** or points to freed or invalid memory crashes the program when it is used, or, if the attacker controls what it points to, lets them read or change memory. Check pointers before use, and prefer languages with managed memory.

## Mitigating Failure

Failure cannot be eliminated, so the system's **failure state** is a design decision:

| Behaviour | Meaning | Chosen when |
|---|---|---|
| **Fail-soft** | Terminate non-critical functions, keep core service running at reduced capability | Graceful degradation |
| **Failover** | Switch to a redundant component | High availability (see [[Fault Tolerance and High Availability]]) |

Fail-secure and fail-open, and how to choose between them, are in [[Secure Design Principles]]; **human life overrides** both. Whatever is chosen, it should be explicit and tested, not left to whatever the code happens to do.

## Key Points

- **Assurance is built through the whole lifecycle** and expressed as evidence, not proof.
- **Secure coding avoids secrets and sensitive detail in code and comments, and releases memory and resources on every path.**
- **Validate input on the server, with allowlists**, and keep error messages quiet while logging the detail.
- **Fail-secure denies on failure; fail-open permits.** Choose deliberately, with safety first.
