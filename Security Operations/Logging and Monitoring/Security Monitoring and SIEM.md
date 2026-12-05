Monitoring is the ongoing review of activity — through logs, alerts, and tools — to detect incidents, hold users accountable, and spot problems. Logging creates the record (see [[Logging and Log Management]]); monitoring is what makes the record a detective control.

## The Role of Monitoring

- **Audit trails** — a chronological record of events that lets an investigator reconstruct what happened, who did it, and when. Audit trails are built from logs; together with identification and authentication they deliver accountability (see [[AAA Framework]]).
- **Accountability** — users who know their actions are recorded and reviewed are less likely to misuse access. Monitoring is therefore also a **deterrent** control, and it depends on unique user identities: a shared account produces a trail that leads to the account, not to a person.
- **Investigations** — audit trails provide the evidence for internal investigations, disciplinary action, and prosecution, which is why their integrity and the time synchronization behind them matter.
- **Problem identification** — the same data reveals failing hardware, misconfigurations, and performance problems, so monitoring supports availability as well as security.

## Security Information and Event Management

A **SIEM** collects logs and events from across the environment into one system and analyses them:

- **Aggregation** — collect data from servers, network devices, security tools, cloud services, and applications.
- **Normalization** — convert different log formats into a common structure so they can be compared.
- **Correlation** — connect events from different sources that together indicate an attack: a failed login burst on the VPN, followed by a successful login, followed by a large file transfer, from the same account. No single source shows the pattern.
- **Alerting and dashboards** — notify analysts and show the state of the environment.
- **Retention and reporting** — keep the data for investigation and compliance.

A SIEM is only as good as its **data sources** (a system that does not send logs is invisible), its **time synchronization** (correlation depends on accurate timestamps), and its **tuning**. Untuned, it produces so many alerts that analysts suffer **alert fatigue** and miss the real ones. It is usually the hub that SOAR and threat intelligence connect to (see [[Security Orchestration and Automation]]).

## Reducing the Volume

The amount of data far exceeds what anyone can read. Two standard techniques, covered in detail in [[Log Review]]:

- **Sampling** — review a statistically representative subset; useful for assurance, but will miss individual events.
- **Clipping levels** — a threshold below which activity is not reported, such as five failed logins before an alert. Set too high, attacks hide below it; set too low, analysts drown.

## Other Monitoring Tools

- **Keystroke monitoring** — records what a user types. Highly intrusive, so it requires legal approval, a clear policy, and users informed in advance (see warning banners in [[Preventive Controls]]).
- **Traffic analysis and trend analysis** — studying patterns in communications, such as who talks to whom, when, and how much, rather than content. It works on encrypted traffic and can reveal exfiltration or command-and-control beaconing. **Flow data** (NetFlow and similar) records conversations between hosts without full packet capture (see [[Network Devices]]).
- **User and entity behaviour analytics (UEBA)** — baselines of normal behaviour per user and device, flagging anomalies such as a login at an unusual hour from an unusual country.
- **Continuous monitoring** — the ongoing, largely automated assessment of controls and security state, rather than periodic snapshots (see [[Security Process Data and Indicators]]).

## Key Points

- **Monitoring turns logs into detection, accountability, evidence, and troubleshooting.**
- **Audit trails reconstruct events; they need unique IDs, integrity, and synchronized time.**
- **Monitoring deters as well as detects** — users who know they are watched misbehave less.
- **SIEM: aggregate, normalize, correlate, alert, retain** — correlation finds patterns no single source shows.
- **Untuned monitoring causes alert fatigue**; sampling and clipping levels manage volume at the cost of missed events.
- **Keystroke monitoring needs legal approval and informed users.**
