Risk management is a continuous process with four activities: *risk assessment* (identifying assets, threats, and vulnerabilities), *risk analysis* (quantifying or qualifying the resulting risk), *risk response* (deciding what to do about it), and *risk awareness* (keeping stakeholders informed so decisions are grounded in shared understanding of exposure). See [[Threat Modeling]] for how threats are enumerated.

The same process is often grouped into two primary elements: **risk assessment** (examining the environment, rating each threat by likelihood and severity, and costing countermeasures) and **risk response** (weighing countermeasures by cost/benefit, adjusting for priorities and resources, and proposing options to senior management). Risk awareness is a separate effort and is about informing, not deciding.

## Terminology

- **Asset** — anything of value to the organization (data, systems, reputation, people).
- **Asset Valuation** — quantifying that value: replacement cost, revenue impact, regulatory consequence.
- **Threat** — a potential event that could cause harm to an asset.
- **Threat Agent** — the actor behind a threat: person, group, system, or natural force (attacker types: [[Computer Crime Categories]]).
- **Threat Event** — a specific instance of a threat materializing.
- **Threat Vector** (attack vector) — the path or method a threat agent uses to reach a target.
- **Vulnerability** — a weakness that a threat can exploit.
- **Exposure** — the condition of being open to loss if a threat materializes.
- **Risk** — the probability that a threat exploits a vulnerability, combined with the resulting impact (conceptually threat × vulnerability × impact).
- **Safeguard** — a control that reduces risk; also called countermeasure or control.
- **Attack** — a deliberate act that attempts to exploit a vulnerability.
- **Breach** — a successful unauthorized access or data loss event.
- **Hazard** — a condition that increases the likelihood or impact of a threat (e.g., running unpatched software).

## Asset Valuation

Assets are valued before assessment, because value decides what gets protected and how much spending is justified. Factors:

- **Replacement/purchase cost**
- **Productivity impact** — revenue or output lost if unavailable
- **Competitive advantage** — proprietary data, IP, processes
- **Legal and regulatory liability** — fines, penalties, litigation
- **Reputation** — hard to quantify, often the largest consequence

Tangible assets can usually be valued directly; intangibles (reputation, trade secrets) are estimated. Consistency matters more than precision: the value only has to rank one asset above another.

## Identifying Threats and Vulnerabilities

Build a complete list; anything missed here is never assessed or treated.

- **Source**: internal (employees, misconfiguration) vs. external (attackers, partners, regulators)
- **Nature**: human/deliberate, human/accidental, natural/environmental
- **Threat references**: NIST SP 800-30 threat-source and threat-event tables; MITRE ATT&CK for adversary techniques
- **Vulnerabilities**: patch levels, configuration gaps, process weaknesses, physical exposures

## The Risk Cycle

Threat agents exploit vulnerabilities in assets, creating risk; unaddressed risk becomes an attack and a breach; safeguards reduce it to a **residual** level; new threats and changes restart the cycle. Risk management is a continuous program (**continuous improvement**), not a one-time assessment: a risk accepted last year may be unacceptable today.

## Asset-Focused vs. Threat-Focused Approaches

Both approaches converge on the same output — a prioritized risk picture — but the starting point shapes what you find.

**Asset-focused**: inventory and value assets first, then identify what threatens each one. Suits organizations protecting specific high-value targets (e.g., a financial institution protecting customer data).

**Threat-focused**: profile threat agents and events first, then determine which assets they would target. Suits environments with a well-defined threat landscape (e.g., critical infrastructure facing sector-specific adversaries).
