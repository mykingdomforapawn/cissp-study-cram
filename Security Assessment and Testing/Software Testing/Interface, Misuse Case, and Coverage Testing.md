Three techniques address what static and dynamic analysis miss: **the seams between components**, **what an attacker would do**, and **how much of the code was tested**.

## Interface Testing

**Defects concentrate at the boundaries between components**, where one team's assumptions meet another's. Interface testing exercises those boundaries rather than testing each component in isolation.

Three interface categories:

| Interface | What is tested |
|---|---|
| **Application Programming Interfaces (APIs)** | The contract exposed to other software: authentication, authorization on every call, parameter validation, error handling, rate limiting, versioning |
| **User interfaces (UIs)** | What a human touches — GUI, CLI, web. Includes whether client-side validation is enforced again on the server |
| **Physical interfaces** | Connections to hardware and the physical world — critical in ICS, SCADA, and embedded systems where a software defect moves something (see [[Industrial Control Systems]]) |

The security point about APIs: **a control enforced in the user interface is not enforced at all if the API beneath it can be called directly.** Interface testing is how that gap is found.

It matters most in microservices, where independent deployment can silently break a contract (see [[Microservices, IaC, and Immutable Architecture]]).

## Misuse Case Testing

A **use case** describes what a user is supposed to do. A **misuse case** (or abuse case) describes **what an attacker would try to do** — and testing them means deliberately attempting those actions to confirm the system refuses.

The method:

1. Model the normal use cases.
2. Identify the **misuse cases** that threaten them — who would attack this, and how.
3. Test that the system **blocks, detects, and logs** each attempt.

Examples: submitting someone else's order ID to see another customer's data; replaying a password reset token; ordering a negative quantity to produce a refund; skipping directly to the payment-confirmation step.

Misuse case testing is the **testing-phase counterpart to [[Threat Modeling]]**. Its particular value is finding **business logic flaws**, which scanners and static analysis miss because the code works as written but permits something it should not.

## Test Coverage Analysis

**Coverage analysis measures how much of the software the tests actually exercised**, expressed as:

```
coverage = ( items tested / total items ) × 100
```

Coverage criteria, roughly from weakest to strongest:

| Criterion | Requires |
|---|---|
| **Statement (line)** coverage | Every line of code executed at least once |
| **Branch (decision)** coverage | Every decision evaluated **both true and false** |
| **Condition** coverage | Every individual boolean sub-expression evaluated both ways |
| **Loop** coverage | Loops executed zero times, once, and many times |
| **Function** coverage | Every function or procedure called at least once |

**Coverage measures what was executed, not what was verified**: a suite can run every line while asserting almost nothing, so 100% coverage says nothing about correct behaviour. Low coverage is still a warning — **untested code is where defects survive**, and error handling, authentication failure, and authorization denial are the branches normal testing tends to skip.
