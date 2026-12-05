An **intrusion detection system (IDS)** monitors activity and raises alerts when it sees signs of an attack; an **intrusion prevention system (IPS)** does the same but sits in the traffic path and can stop the attack. Both are only as useful as their tuning and the people who respond to them: an alert nobody reads is not a control. The physical-security counterpart, door sensors and motion detectors, is covered in [[Intrusion Detection and Monitoring]].

## Detection Methods

| | Knowledge-based | Behaviour-based |
|---|---|---|
| Also called | Signature-based, pattern-matching | Anomaly-based, statistical, heuristic |
| How | Compares activity to a database of known attack signatures | Learns a baseline of normal activity and flags deviations |
| Strength | Few false positives; alerts are specific and explainable | Can detect new and unknown attacks, including zero-days |
| Weakness | Misses anything not yet in the database; needs constant signature updates | More false positives; needs a clean baseline and re-baselining after legitimate change |

Most products combine both. Behaviour-based detection increasingly relies on machine learning (see [[Security Orchestration and Automation]]).

**Errors in both directions matter:**

- A **false positive** is an alert on benign activity. Too many and analysts start ignoring alerts, which is how real ones get missed.
- A **false negative** is an attack that raises no alert. It is the more dangerous error, because nobody knows it happened.

Tuning trades one against the other, much like the clipping levels in [[Log Review]].

## Response: Passive and Active

- **Passive response** — the IDS logs the event and alerts an administrator. A human decides what to do.
- **Active response** — the system acts by itself: modifies firewall rules or ACLs to block the source, sends TCP resets to tear down the connection, or redirects the attacker to a honeypot or padded cell (see [[Preventive Controls]]).

Active response is fast but can be turned against the organization: an attacker who spoofs a partner's address can trigger the IDS into blocking that partner.

## Host-Based and Network-Based

- **Network-based IDS (NIDS)** watches traffic on a network segment, fed by a **SPAN/mirror port** or a **network tap** (see [[TCP-IP Model and Transport Protocols]]). One sensor covers many hosts and is invisible to attackers. But it **cannot read encrypted traffic**, struggles with high volumes, and usually cannot tell whether an attack succeeded.
- **Host-based IDS (HIDS)** runs on an individual system and watches its logs, processes, files, and traffic. It sees what happens *after* decryption and whether an attack succeeded. But it must be deployed and maintained on every host, uses host resources, and an attacker who gains administrative control of the host can disable it. Modern EDR tools are the evolved form of HIDS (see [[Network Access Control and Endpoint Security]]).

Deployments use both: NIDS for broad visibility at network boundaries, HIDS on critical servers.

## Monitoring Encrypted Traffic

Encryption protects traffic from attackers and from the IDS alike; much attack traffic, including malware command and control, now uses TLS. Options:

- **TLS inspection** (break-and-inspect) at a proxy or next-generation firewall that decrypts, inspects, and re-encrypts, with the organization's certificate trusted on managed devices (see [[Firewalls and Proxies]]). It restores visibility but concentrates sensitive data at one device, breaks certificate pinning, and raises privacy and legal questions — certain categories, such as banking and health sites, are often exempted.
- **Host-based monitoring** sees the data before encryption or after decryption on the endpoint.
- **Metadata analysis** — connection patterns, destinations, certificate details, and traffic volumes can reveal malicious activity without decrypting the content.

## Intrusion Prevention Systems

An IPS is placed **inline**: traffic passes through it, so it can drop malicious packets before they reach the target. An IDS sits out-of-band and can only react after the traffic has already passed. The trade-off is that the IPS becomes part of the network path:

- A **false positive blocks legitimate traffic**, not just raises an alert.
- If the IPS fails, it must either **fail open** (traffic flows uninspected) or **fail closed** (traffic stops), a choice between security and availability.
- It must keep up with line speed or it becomes a bottleneck.

## Key Points

- **Knowledge-based: few false positives, misses the unknown. Behaviour-based: catches the unknown, more false positives.**
- **A false negative is worse than a false positive** — the attack goes unnoticed.
- **Passive response alerts; active response blocks or resets** — and can be tricked into blocking legitimate parties.
- **NIDS: broad and invisible but blind to encrypted traffic. HIDS: sees decrypted activity and outcomes, but per host and can be disabled.**
- **IPS is inline and prevents; IDS is out-of-band and detects.**
