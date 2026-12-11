**Testing**, **assessment**, and **audit** are distinct. They differ in scope, in who performs them, and above all in **who the results are written for**. Evidence-gathering methods are in [[Organizational Security Processes]]; audit types are in [[Audit Types and Reporting Standards]].

## The Three Activities

| | Security Test | Security Assessment | Security Audit |
|---|---|---|---|
| **Question answered** | Does this control work? | Is our security posture adequate? | Can an independent party attest that controls operate as claimed? |
| **Scope** | Narrow — one control or system | Broad — a system, process, or whole organization | Defined by a standard or regulation |
| **Performed by** | Internal staff, often automated and continuous | Internal team or hired consultants | **Auditors independent of the function being examined** |
| **Audience** | The technical team that owns the control | Management | **Third parties** — regulators, customers, the board |
| **Output** | Pass/fail results, findings to remediate | Report with findings **and recommendations** | Formal **opinion** against a standard |

The key distinctions:

- An **assessment includes testing**, but adds analysis and recommendations; a test alone produces data.
- **An assessment recommends mitigation; it does not perform it.** Vulnerability scanning, risk assessment, and threat assessment are all part of an assessment. Fixing the findings is remediation work owned by the system owners.
- An **audit never recommends**. The auditor states whether controls meet the standard; recommending a fix and then auditing it would destroy independence.
- **Independence is what makes an audit an audit.** Internal staff can test and assess their own systems; they cannot credibly audit them.

### Writing the Report

**The assessment report is addressed to management**, which determines how it must be written:

- **Plain language, not technical jargon**, since the audience makes resourcing and risk decisions.
- **Lead with business risk and impact**, with technical detail supporting rather than driving the narrative.
- **Include recommendations** and the relative priority among them, so the reader knows what to act on first.

Detailed technical findings go in an appendix for the owners who will act on them (see [[Security Process Data and Indicators]]).

## Building a Testing Program

Security testing must be **scheduled by risk, not by convenience**. The factors that set the frequency for a given system:

- **Criticality and sensitivity** — the more valuable the asset, the more often it is tested.
- **Likelihood of technical failure** and **likelihood of attack** — exposed, complex, or frequently changed systems need more attention.
- **Regulatory or contractual requirement** — some cadences are not negotiable.
- **Difficulty, cost, and disruption** of testing — an expensive or disruptive test is done less often.

A mature program combines **continuous automated testing** with **periodic manual testing**, and feeds the results into risk management (see [[Risk Assessment]]).

## Reviewing and Acting on Results

The program must define **who reviews results** (technical owners for raw findings, management for trends and exceptions) and **how findings are prioritized** — by business risk, not by the scanner's severity label alone (see [[Describing Vulnerabilities]]). Remediation, exceptions, and re-testing to confirm a fix are in [[Vulnerability Management Workflow]].
