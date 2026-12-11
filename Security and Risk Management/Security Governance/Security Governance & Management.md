Governance is the oversight that aligns security strategy with business goals, from high-level vision down to daily tasks. Security supports the mission; it does not obstruct it. Roles: [[Organizational Roles and Responsibilities]]. Verification: [[Organizational Security Processes]]. Frameworks: [[Security Control Frameworks]].

Risk appetite (set by senior management, the boundary all decisions stay within) is covered in [[Risk Response]].

```text
	[ Strategic Plan ] (The "Vision" - Long Term) 
		   | 
		   v 
	[ Tactical Plan ] (The "Project" - Mid Term) 
		   | 
		   v 
   [ Operational Plan ] (The "Daily" - Short Term)
```

- **Strategic Plan (The "Vision")** 
	* Definition: A high-level document defining the organization's long-term security goals and risk appetite. It aligns security with business objectives. 
	* Timeframe: Long-term (3 to 5 years). 
	* Responsibility: Senior Management, Board of Directors, C-Level Executives. 
- **Tactical Plan (The "Project")** 
	* Definition: Specific initiatives and projects designed to implement the strategic goals. It bridges the gap between the broad vision and daily work. 
	* Timeframe: Mid-term (6 to 18 months).
	* Responsibility: Middle Management (e.g., Security Managers, Project Managers). 
- **Operational Plan (The "Daily")** 
	* Definition: Detailed, step-by-step procedures and tasks required to maintain security controls and keep systems running. 
	* Timeframe: Short-term (Daily, Weekly, Monthly). 
	* Responsibility: Operational Staff (e.g., SysAdmins, Security Analysts, Help Desk).

## Plan-Do-Check-Act

The **Deming cycle** is the continual-improvement loop behind management systems such as ISO 22301 (business continuity) and ISO 27001 (security management). The output of the last phase feeds the next round.

- **Plan** — establish the policy, objectives, targets, controls, and procedures that serve the goal.
- **Do** — implement and operate what was planned: put the policy, controls, and procedures into effect.
- **Check** — monitor and review performance against the policy and objectives, report to management, and decide what remediation is needed.
- **Act** — take corrective action based on management review, to maintain and improve the system.

Common mix-up: *Do* is implementation, *Check* is measurement and reporting. Applied to continuity in [[Continuity Planning]].

## Business Cases

A **business case** is a documented argument establishing a business-specific need for a decision or action. Security initiatives are funded this way: "this control closes a known exposure carrying this much risk" is a business case; "this is best practice" is not.

## Mergers, Acquisitions, and Divestitures

These raise risk because environments built under different assumptions are joined or split at speed. Risks:

- **Inappropriate information disclosure** — data visible to the other organization before anyone decided it should be
- **Data loss** — records fall between systems during migration or are orphaned
- **Downtime** — integration touches production systems never designed to interoperate
- **Insufficient return on investment** — integration and security cost underestimated in the valuation

Not risks of the activity: increased worker compliance (a precaution) and better insight into insider motivations (a result of investigating incidents).

## Policy Hierarchy

Governance produces a cascade of documents, each more specific than the last. The levels map directly onto the planning tiers above:

| Document | Mandatory? | Planning Level | Example |
|---|---|---|---|
| **Policy** | Yes | Strategic | "All sensitive data must be encrypted." |
| **Standard** | Yes | Tactical | "AES-256 must be used for data at rest." |
| **Baseline** | Yes | Tactical | "All Windows workstations must have BitLocker, antivirus, and auto-updates enabled." |
| **Guideline** | No | Tactical | "Consider using a password manager." |
| **Procedure / SOP** | Yes | Operational | Step-by-step instructions for encrypting a laptop before travel. |

Policies state *what* must be achieved; standards define *how* to measure compliance; baselines are the *minimum security configuration* for a platform or system type; guidelines are *recommended* approaches; procedures (SOPs) describe *exactly how* to carry out a task. Guidelines are the only non-mandatory level.