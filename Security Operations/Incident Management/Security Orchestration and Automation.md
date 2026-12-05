Security teams receive far more alerts than people can investigate, and many responses are the same few actions repeated. Automation takes over the repetitive, well-understood work so that analysts can spend their time on the judgement calls. Its value rests entirely on the quality of the processes being automated: automating a bad procedure only makes it fail faster.

## SOAR

**SOAR (security orchestration, automation, and response)** connects the organization's security tools and runs predefined responses across them.

- **Orchestration** — integrating separate tools (SIEM, firewall, EDR, email gateway, ticketing, threat intelligence) so they can be driven from one place.
- **Automation** — executing steps without human action: enrich an alert with intelligence, look up the user, quarantine the host, block the sender.
- **Response** — case management that tracks the incident from alert to closure.

**Playbooks and runbooks:**

- A **playbook** is a documented set of steps for responding to a specific situation, such as a phishing report or a malware alert. It says *what* to do and in what order, and may be followed manually.
- A **runbook** implements the playbook in the automated tool, so the steps run with little or no human involvement.

Benefits: faster and consistent response, analysts freed from repetitive triage, fewer missed alerts. Risks: an automated response can itself cause harm — blocking a critical business partner, isolating a production server — so high-impact actions usually keep a human approval step. Automation acting on false positives turns detection errors into self-inflicted outages.

## Artificial Intelligence and Machine Learning

- **Artificial intelligence (AI)** is the broad field of systems that perform tasks normally needing human intelligence.
- **Machine learning (ML)** is a subset of AI: systems that learn patterns from data rather than following explicitly programmed rules.

In security operations, ML is mostly used for **behaviour-based detection**: it learns a baseline of normal activity for users, hosts, and networks and flags deviations (see [[Intrusion Detection and Prevention Systems]]). This is the core of **UEBA** (user and entity behaviour analytics).

- **Supervised learning** trains on labelled examples (known malicious, known benign) and classifies new data; it is only as good as its labels.
- **Unsupervised learning** finds clusters and outliers without labels, which can surface unknown attacks but produces more false positives.

Limits: a model trained during an undetected compromise learns the attacker's activity as normal; legitimate change (a new business process, a reorganization) looks anomalous; attackers can move slowly to stay inside the baseline; and model decisions can be hard to explain, which matters when an alert must be justified. AI systems are also targets themselves, through poisoned training data or manipulated inputs.

## How the Pieces Fit Together

The components reinforce each other in one loop:

1. **Threat feeds** supply indicators and context about current attacker behaviour (see [[Threat Intelligence]]).
2. **ML and the SIEM** use that context and behavioural baselines to detect and prioritize suspicious activity (see [[Security Monitoring and SIEM]]).
3. **SOAR** enriches the alert, runs the playbook, and contains the threat in seconds rather than hours.
4. **Analysts** handle what automation cannot decide, and the outcome of each incident tunes the detections, feeds, and playbooks (see [[Incident Response Process]]).

## Key Points

- **SOAR = orchestration (integrate tools) + automation (act without humans) + response (case management).**
- **Playbook = documented steps; runbook = the playbook implemented in automation.**
- **Keep a human approval step for high-impact automated actions**; automation amplifies false positives.
- **ML is a subset of AI**; in security it mostly powers behavioural baselines and anomaly detection.
- **Baselines learned during a compromise treat the attacker as normal.**
