Threat intelligence is information about adversaries — who they are, what they want, how they operate, and what traces they leave — gathered and analysed so that defenders can anticipate attacks instead of only reacting to alerts. It turns detection from "what does our tooling flag?" into "what would this attacker do here, and would we see it?" (see [[Threat Modeling]] for the design-time counterpart).

## Kinds of Intelligence

- **Strategic** — who targets organizations like ours and why; trends for management and risk decisions.
- **Operational** — campaigns and the tactics, techniques, and procedures (TTPs) of specific groups; for defenders planning detection.
- **Tactical** — concrete **indicators of compromise (IOCs)**: malicious IP addresses, domains, file hashes, email subjects; for tools to block and alert on.

IOCs are easy to share and easy to act on, but also easy for an attacker to change: a new domain or a recompiled file defeats them. Behaviours and techniques are harder for an attacker to change, so detection built on them lasts longer.

## The Cyber Kill Chain

The **Lockheed Martin Cyber Kill Chain** models an intrusion as seven sequential stages:

1. **Reconnaissance** — research the target: staff, systems, exposed services.
2. **Weaponization** — pair an exploit with a payload, such as a malicious document.
3. **Delivery** — send it: phishing email, malicious website, infected USB drive.
4. **Exploitation** — the exploit runs and takes advantage of a vulnerability.
5. **Installation** — malware establishes persistence on the system.
6. **Command and control (C2)** — the compromised system contacts the attacker for instructions.
7. **Actions on objectives** — the goal: data theft, encryption for ransom, destruction.

The defensive insight is that **breaking any one link stops the attack**, and the **earlier it is broken, the less damage is done**. Each stage offers a detection and prevention opportunity: awareness training against delivery, patching against exploitation, allowlisting against installation, egress filtering against C2 (see [[Egress Monitoring]]). The model's limit is that it is linear and centred on malware delivered from outside; insider threats and attacks that live off legitimate tools fit it poorly.

## MITRE ATT&CK

**MITRE ATT&CK** (Adversarial Tactics, Techniques, and Common Knowledge) is a knowledge base of how real attackers behave, built from observed intrusions and organized as a matrix:

- **Tactics** — the attacker's goal at a step, the *why*: initial access, execution, persistence, privilege escalation, defense evasion, credential access, discovery, lateral movement, collection, command and control, exfiltration, impact, and others.
- **Techniques and sub-techniques** — *how* each goal is achieved, such as phishing for initial access or credential dumping for credential access, with known groups that use them and ways to detect and mitigate them.

Unlike the kill chain, ATT&CK is **not a sequence**: attackers use tactics in any order and repeat them. Its use is mapping: which techniques can we detect, which can we prevent, where are our gaps? It also gives defenders, vendors, and intelligence reports a common vocabulary.

| | Cyber Kill Chain | MITRE ATT&CK |
|---|---|---|
| Structure | Seven linear stages | Matrix of tactics and techniques, no fixed order |
| Detail | High-level phases | Hundreds of specific techniques |
| Main use | Explaining where to break an attack | Mapping detection coverage and gaps |

## Threat Feeds

A **threat feed** is a continuous stream of intelligence, mostly IOCs, delivered for consumption by security tools.

- **Sources** — open-source and community feeds, commercial vendors, government agencies, and industry sharing groups (ISACs, information sharing and analysis centers).
- **Formats** — **STIX** (Structured Threat Information Expression) describes the intelligence; **TAXII** (Trusted Automated Exchange of Intelligence Information) transports it between systems.
- **Quality matters more than volume.** A feed full of stale or irrelevant indicators produces false positives that bury real alerts. Feeds should be evaluated for timeliness, accuracy, and relevance to the organization's industry and technology.

## Threat Hunting

**Threat hunting** is the proactive search for attackers who are already inside and have not triggered any alert. It starts from the **assumption of breach** and a hypothesis — "an attacker using this technique would leave these traces; are they here?" — usually drawn from intelligence or ATT&CK techniques, then searches logs and endpoint data to confirm or refute it. Hunting is human-led; findings that prove reliable become new automated detections, so each hunt improves the monitoring for the next attacker.

## Key Points

- **Strategic, operational, tactical**: who and why, how, and what traces.
- **IOCs are easy to act on and easy to evade; TTP-based detection lasts longer.**
- **Kill chain: reconnaissance, weaponization, delivery, exploitation, installation, C2, actions on objectives** — break any link, the earlier the better.
- **ATT&CK: tactics (why) and techniques (how), not a sequence** — used to map detection gaps.
- **STIX describes intelligence, TAXII transports it.**
- **Threat hunting assumes breach** and looks for what alerts missed.
