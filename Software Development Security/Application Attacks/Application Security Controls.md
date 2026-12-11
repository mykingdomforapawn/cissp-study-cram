Application attacks succeed when untrusted input is trusted, so the controls make that input **harmless by design** and add layers for what slips through. The attacks they address are in [[Injection Attacks]], [[Web Application Attacks]], and [[Common Architecture Flaws]]; secure coding habits are in [[Software Assurance and Failure Handling]].

## Input Validation

All input is untrusted. Check it on the **server** against an **allowlist** of acceptable type, length, range, and format, and reject the rest; client-side checks are a convenience, not a control. **Escaping metacharacters** (neutralizing characters with special meaning to the interpreter, such as the single quote in SQL) is part of validation. Validate at the point where data enters, and **encode output** for the context it lands in (HTML, SQL, shell). Validation reduces the attack surface; it is not enough alone against injection, which is why the next control exists.

## Parameterized Queries and Stored Procedures

- **Parameterized (prepared) queries** send the SQL statement **and** the values separately. The database compiles the statement first and treats the values only as data, so input can never change the query's structure. This is the **primary defense against SQL injection**.
- **Stored procedures** keep the SQL **inside the database** and the application only passes parameters. They also let permissions be given on the procedure instead of the tables. They are safe only if the procedure does not build dynamic SQL from its parameters.

## Web Application Firewall

A **WAF** sits in front of a web application and inspects HTTP(S) for attack patterns such as SQL injection, XSS, and traversal (see [[Firewalls and Proxies]]). It can block, log, or **virtually patch** a known flaw while the code is being fixed. It is a **compensating control**: it can be bypassed, and it does not remove the flaw.

## Database Protection: Obfuscation and Camouflage

If an attacker reaches the data, make it **less useful** (see [[Database Security]] and [[Data Protection Methods]]):

- **Obfuscation** — hides the real value or meaning: **masking** (showing only part of a value), **tokenization**, hashing, and encryption.
- **Camouflage** — substitutes **realistic but fake data** (for example in test or development copies) so the real records are not exposed and the data still looks and behaves normally.

## Code Security

- **Code signing** proves who published code and that it was not altered (see [[Release Management and Code Repositories]]). It does not prove safety.
- **Code reuse** — libraries, frameworks, and open-source components save effort but **import their vulnerabilities and supply-chain risk**. Track what is used (a software bill of materials), keep components patched, and obtain them from trusted sources (see [[Third-Party Software and Service-Level Agreements]]).
- **Software diversity** — using different implementations, compilers, or randomized memory layouts so that **one exploit does not work everywhere**. It counters a monoculture, at the cost of more to maintain.
- **Code repositories** — access-controlled, with review and history, so unauthorized changes are visible (see [[Release Management and Code Repositories]]).
- **Integrity measurement** — measuring (hashing) code and configuration against a **known-good baseline** at load or boot and flagging changes, as in measured boot and attestation with a root of trust (see [[Security Capabilities of Information Systems]]).
- **Application resilience** — the application keeps working or recovers under attack and failure: rate limiting, resource limits, redundancy, scaling, and graceful failure (see [[Software Assurance and Failure Handling]] and [[Fault Tolerance and High Availability]]).

## Key Points

- **Server-side allowlist input validation is the baseline; parameterized queries are the specific fix for SQL injection.**
- **Stored procedures help only if they do not build dynamic SQL.**
- **A WAF compensates and can virtually patch; it does not fix the code.**
- **Obfuscation hides real values; camouflage replaces them with realistic fakes.**
- **Reused code brings its vulnerabilities; diversity avoids a single point of exploit; integrity measurement detects tampering.**
