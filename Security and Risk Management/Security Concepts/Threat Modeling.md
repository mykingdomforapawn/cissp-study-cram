A structured process for identifying, analyzing, and prioritizing threats to a system before they are exploited. Terminology (asset, threat, vulnerability, risk, threat agent, threat vector) is in [[Risk Management Concepts]]; attacker types and motives are in [[Computer Crime Categories]].

## Proactive vs. Reactive

- **Proactive (defensive)** — during design and development. Threats are removed by changing the design, the cheapest point to fix a flaw.
- **Reactive (adversarial)** — after deployment, often triggered by an incident or a penetration test. The design is fixed, so the responses are compensating controls and patches.

Neither replaces the other: proactive catches design flaws; reactive catches what the design assumptions got wrong.

## Process

1. **Define scope** — which system, component, or feature.
2. **Decompose** — reduction analysis maps the attack surface.
3. **Identify threats** — enumerate per component with a methodology such as STRIDE.
4. **Prioritize** — score by impact and likelihood, e.g. DREAD.
5. **Respond** — mitigate, transfer, accept, or avoid (see [[Risk Response]]).

## Reduction Analysis

Decomposing the system to see where it is exposed. Five things are mapped:

- **Trust boundaries** — where data crosses between zones of different trust
- **Dataflow paths** — how data moves through the system
- **Input points** — every place data enters, so every place an attacker can reach
- **Privileged operations** — actions with elevated permissions, where compromise costs most
- **Security stance and approach** — the assumptions the design makes about what protects what; without them, reviewers cannot tell which exposures were accepted deliberately

## Methodologies

**STRIDE** (Microsoft) — categorizes threats by type, applied per component:

| Threat                     | Violates        | Example                                     |
| -------------------------- | --------------- | ------------------------------------------- |
| **S**poofing               | Authentication  | Attacker impersonates a legitimate user     |
| **T**ampering              | Integrity       | Attacker modifies data in transit           |
| **R**epudiation            | Non-repudiation | User denies performing an action            |
| **I**nformation Disclosure | Confidentiality | Sensitive data exposed in error messages    |
| **D**enial of Service      | Availability    | Flood attack takes down a service           |
| **E**levation of Privilege | Authorization   | User gains admin rights they shouldn't have |

**PASTA** (Process for Attack Simulation and Threat Analysis) — seven-stage, **risk-centric**. Countermeasures are chosen in proportion to the *value of the assets* protected, so it fits where security spending must be justified against business impact.

**VAST** (Visual, Agile, and Simple Threat) — integrates threat and risk management into Agile development at scale; built for breadth, so many teams can use it repeatedly inside their normal workflow.

**Attack trees** — branching model with the attacker's goal at the root and the ways to achieve it below; good for analyzing one high-value target in depth.

In short: STRIDE categorizes, DREAD rates, PASTA weighs against asset value, VAST scales across an organization.

## DREAD

Rates each identified threat 1–10 on five factors; the average sets response priority (higher = higher priority).

| Factor | Question |
|---|---|
| **D**amage | How severe is the impact if exploited? |
| **R**eproducibility | How easily can the attack be repeated? |
| **E**xploitability | How little skill or effort does exploitation need? |
| **A**ffected users | How many users or systems are impacted? |
| **D**iscoverability | How easy is the vulnerability to find? |
