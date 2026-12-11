**Security process data** is the evidence that security processes are running and working, reported upward so management can act. The processes are documented elsewhere; this note covers **what data each one yields** and **how it is measured and reported**.

## Account Management

The process is in [[Identity and Access Provisioning Lifecycle]]. It yields:

- **Access review and recertification results** — how many entitlements were revoked at review, which is a direct measure of accumulated **privilege creep**.
- **Provisioning and deprovisioning timeliness** — especially **time from termination to account disablement**, which is the metric that exposes a broken offboarding handoff.
- **Counts of dormant, orphaned, and shared accounts** outstanding.

## Backup Verification

Restore testing is in [[Backup and Data Recovery]]. The process data is **restore tests actually performed** and whether the data was usable — successful backup jobs are not evidence of recoverability — plus **measured restore time against the RTO** and data loss against the RPO (see [[Business Impact Analysis]]).

## Disaster Recovery and Business Continuity

The exercise ladder, from tabletop to full interruption, is in [[Approval and Implementation]]. The process data is **whether exercises occurred on schedule**, **findings and whether they were closed** before the next one, and **measured recovery times** against the [[Business Impact Analysis]] objectives. An exercise with no findings usually means it was not realistic enough.

## Training and Awareness

The programme is in [[Security Awareness, Training, and Education]]. It yields **completion rates by population** and, more meaningfully, **behavioural outcomes** such as phishing simulation click and report rates trended over time.

## Key Performance and Risk Indicators

Two distinct kinds of measure, and the distinction is **direction in time**:

| | Key Performance Indicator (KPI) | Key Risk Indicator (KRI) |
|---|---|---|
| **Measures** | How well a process is **performing** | How much **risk exposure** is building |
| **Direction** | **Lagging** — reports what has already happened | **Leading** — signals what may happen |
| **Question** | "Is our security program working?" | "Where is risk increasing?" |
| **Examples** | Mean time to detect and respond, patch compliance percentage, percentage of systems scanned, training completion | Number of unpatched critical vulnerabilities, count of exception approvals outstanding, privileged accounts without review, failed change rate |

**KPIs are lagging measures of performance; KRIs are leading indicators of risk.** A program needs both: KPIs show whether what is being done is done well, KRIs give warning while there is still time to act.

Properties of a useful indicator:

- **Tied to an objective** — a number with no decision attached is reporting, not measurement.
- **Measurable and consistently defined**, so a trend across periods means something.
- **Outcome-oriented rather than activity-oriented** — *time to detect and respond* beats *number of alerts generated* (physical examples in [[Physical Security Management]]).
- **Trended over time**, since a single value has no context.

## Management Review and Approval

Process data has no effect until management acts on it. A formal **management review** is a scheduled meeting at which leadership examines the security program's results, and it is a requirement of management system standards such as ISO 27001 (see [[Audit Types and Reporting Standards]]).

- **Inputs** — assessment and audit findings, metrics and indicator trends, incidents, exercise results, outstanding exceptions, and the status of previous review actions.
- **Outputs** — decisions: approving remediation and resources, accepting residual risk, directing changes to the program (see [[Risk Response]]).
- **The output must be recorded**, because the record is what demonstrates that leadership exercised oversight — the due care argument in [[Organizational Security Processes]].

**Report to the audience.** Technical owners need finding detail; executives need trends, business risk, and the decisions being asked of them. Raw scanner counts delivered to a board cannot be acted on.
