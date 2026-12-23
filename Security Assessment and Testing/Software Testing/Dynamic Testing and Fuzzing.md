**Dynamic testing** evaluates software **as it runs**, without needing the source code. It complements the static techniques in [[Code Review and Static Testing]]: it sees the real, deployed, configured system, but only the paths its inputs reach.

## Dynamic Application Security Testing

**DAST** tools interact with a running application the way a user or attacker would, submitting input and observing responses. For web applications this is the web vulnerability scanning described in [[Vulnerability Scanning]].

- It tests the system **as deployed** — including server configuration, platform patch level, and runtime behaviour that static analysis cannot see.
- It needs **no source code**, so it works against third-party and black-box software.
- Its findings are **concrete** — a reproduced response — so false positives are fewer.
- But it covers **only the paths it reaches**: untested branches, error handlers, and administrative functions behind authentication are easily missed.
- And it can **modify or destroy data**, since the inputs it submits are real. **Dynamic testing belongs in a test environment**; running it against production risks both damage and misleading results.

## Interactive Application Security Testing

**IAST** places an **agent or sensor inside the running application** and observes code execution, data flow, and library calls while the application is exercised by functional tests, QA, or a DAST scan. It combines the runtime view of DAST with the code-level visibility of SAST.

- Findings point to the **exact line of code and the request that triggered it**, with few false positives.
- Like DAST, it only sees the **paths that actually get exercised**.
- It needs access to the running application and adds instrumentation overhead, so it belongs in test environments and CI/CD pipelines, not production.

## Fuzz Testing

**Fuzzing** submits large volumes of **invalid, unexpected, malformed, or random** input to find inputs the software does not handle safely — crashes, hangs, memory corruption, or unhandled exceptions. It is looking for **failures of input handling**, which is where a large share of exploitable vulnerabilities live.

Two approaches:

| Type | How inputs are produced | Characteristics |
|---|---|---|
| **Mutation fuzzing** (dumb fuzzing) | Takes **real, valid sample inputs** and slightly modifies them — **bit flipping** and similar random alterations | Trivial to set up — needs only sample data, no knowledge of the format. Less efficient; deep paths behind checksums or strict parsing are rarely reached |
| **Generational fuzzing** (intelligent fuzzing) | **Builds inputs from scratch** using a model or specification of the expected format | Requires effort to model the protocol or format, but produces structurally valid inputs that pass early validation and reach far deeper code |

**Mutation modifies existing samples; generational constructs new ones from a model of the format.** Generational is more effective and more expensive.

**Zzuf** is a well-known mutation fuzzing tool. **Prefuzzing** — altering sample inputs before the run begins — is a technique for improving a mutation fuzzer's reach.

A fuzzer reports that the software **failed**, not whether the failure is exploitable; each crash needs triage.

## Website Monitoring

A **synthetic transaction** is a scripted, artificial interaction — logging in, searching, checking out against a test account. It is used as a test and, run continuously, as monitoring. Monitoring a live application comes in two forms:

| Approach | Mechanism | Sees |
|---|---|---|
| **Passive monitoring** — also **real user monitoring (RUM)** | Captures and analyzes the **actual traffic of real users**, through network capture or instrumentation in the page | What users genuinely experience, including conditions nobody thought to test. **Reactive** — a problem is observed only after it has already affected someone |
| **Synthetic monitoring** — also **active monitoring** | Runs **scripted synthetic transactions** on a schedule from defined locations | Problems **before a real user hits them**, and covers low-traffic paths. **Proactive**, but only measures what was scripted |

A mature practice runs both: RUM for what is actually happening, synthetic transactions to catch outages on critical paths during quiet periods.
