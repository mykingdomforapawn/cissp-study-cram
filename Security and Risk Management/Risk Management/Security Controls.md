Controls are selected after the risk response decision to mitigate. They are classified by *category* (what the control is) and *function* (what it does). See [[Risk Response]] and [[Defense in Depth]] for how controls layer.

## Categories

- **Administrative** — policies, procedures, standards, training, background checks, separation of duties, job rotation. Management-level controls that govern behavior.
- **Technical/Logical** — access control systems, encryption, firewalls, IDS/IPS, MFA. Implemented in hardware or software.
- **Physical** — locks, guards, fences, cameras, badge readers, mantraps. Protect physical access to facilities and assets.

## Functional Types

Apply across all three categories — the same control can serve multiple functions, and category and function are independent (a camera is Physical and Detective; a firewall is Technical and Preventive).

| Function | Purpose | Example |
|---|---|---|
| **Preventive** | Stop an incident before it occurs | Firewall, door lock, access control |
| **Detective** | Identify an incident in progress or after the fact | IDS, audit logs, cameras |
| **Corrective** | Reduce the impact of an incident and restore normal operations | Patching, incident response |
| **Deterrent** | Discourage threat agents from attempting an attack | Visible cameras, warning banners, guards |
| **Recovery** | Restore systems and operations after an incident | Backups, alternate site |
| **Compensating** | Substitute for a primary control that cannot be implemented | Extra monitoring where MFA cannot be deployed |
| **Directive** | Guide behavior through policy or instruction | Acceptable use policy, signage |

## Security Control Assessment (SCA)

Formal evaluation of controls against a baseline or reliability expectation: are they implemented correctly, operating as intended, and producing the desired outcome? Selection decides what to implement; assessment checks that it works.

## Monitoring and Measurement

Controls are monitored continuously after deployment to quantify their benefit and detect degradation, not just checked once. Metrics feed back into risk assessments and decide whether to adjust, replace, or add controls.

- A control whose benefit cannot be **quantified, evaluated, or compared** cannot be shown to provide security, so every control needs a way to measure it.
- Effectiveness is often a **degree of improvement** (fewer incidents, shorter detection time), not an absolute count of breaches prevented or attacks thwarted.
- Monitoring can be **native** to the control (its own logs and reports) or **external**, supplied by another system when the control cannot report on itself.
