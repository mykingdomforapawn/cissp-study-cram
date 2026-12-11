Automation takes over repetitive, well-understood response work so that analysts can spend their time on judgement calls. Its value rests on the quality of the processes being automated: automating a bad procedure only makes it fail faster.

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

- Supervised and unsupervised learning are defined in [[Machine Learning and Neural Networks]]; unsupervised detection can surface unknown attacks but produces more false positives.

Limits: a model trained during an undetected compromise learns the attacker's activity as normal; legitimate change (a new business process, a reorganization) looks anomalous; attackers can move slowly to stay inside the baseline; and model decisions can be hard to explain, which matters when an alert must be justified. AI systems are also targets themselves, through poisoned training data or manipulated inputs.
