Most incidents exploit weaknesses that were already known and fixable. The cheapest incident response is the incident that never happens, so the operational baseline is a set of routine preventive measures applied everywhere, with more specialized controls layered on top (see [[Defense in Depth]] and [[Security Controls]]).

## Basic Preventive Measures

- **Keep systems and applications patched** (see [[Patch Management]]).
- **Remove or disable unneeded services and protocols** — every running service is attack surface.
- **Use intrusion detection and prevention** (see [[Intrusion Detection and Prevention Systems]]).
- **Run current antimalware** on every system that can run it.
- **Use firewalls** at the perimeter, between internal zones, and on hosts (see [[Firewalls and Proxies]]).
- **Apply least privilege and manage configuration** (see [[Configuration Management]]).

None of these is sophisticated. Each is routinely neglected, and that neglect is what most attacks rely on.

## Honeypots, Honeynets, and Pseudo-Flaws

- A **honeypot** is a decoy system made to look valuable and vulnerable. No legitimate user has any reason to touch it, so **any activity on it is suspicious by definition** — which makes it an alert source with almost no false positives. It diverts attackers from real systems and lets defenders observe their tools and techniques (the diversion principle in [[Secure Design Principles]]).
- A **honeynet** is two or more networked honeypots simulating a whole network.
- A **padded cell** is an isolated environment an IDS transfers a detected attacker into, so their activity continues to be observed without risk to production.
- A **pseudo-flaw** is a deliberately planted apparent vulnerability that wastes an attacker's time and reveals them.
- **Darknets** are unused address space monitored for any traffic, which by definition should not exist.

**Enticement versus entrapment** is the legal line. **Enticement** is passive: the honeypot is there, and an attacker who has already decided to intrude finds it — legal and ethical. **Entrapment** is inducing someone to commit a crime they otherwise would not have committed, for example advertising free downloads on the decoy to lure people in. Entrapment is illegal when done by law enforcement and undermines any later prosecution. Honeypots must also be isolated so an attacker cannot use them as a launch point against others. Legal counsel should approve a honeypot deployment.

## Warning Banners

A **warning banner** is a notice displayed at login or connection stating that the system is for authorized use only, that activity is monitored, and that misuse may be prosecuted. It:

- **Removes any reasonable expectation of privacy**, so monitoring is legally defensible.
- **Deters** casual misuse (a deterrent control, see [[Defense in Depth]]).
- **Supports prosecution**: an intruder cannot claim they did not know access was unauthorized — the digital equivalent of a "no trespassing" sign.

Users should acknowledge the banner, and the same message belongs in the acceptable use policy (see [[Employment Agreements and Policies]]).

## Antimalware

The threats are described in [[Malware Types]]. **No platform is immune**: Windows is the most targeted because of its share, but macOS, Linux, mobile devices, IoT and industrial systems, virtual machines, and cloud workloads are all attacked, so protection is not limited to the desktop.

Antimalware combines **signature detection** (known malware) with **heuristic and behavioural detection** (suspicious behaviour from unknown code). Signatures must be updated constantly, ideally automatically and centrally managed so users cannot disable protection.

Deploy it at several layers — **email and web gateways**, **servers**, and **endpoints** — so that malware missed at one point is caught at another. Using different vendors at different layers means one vendor's blind spot is not everyone's. Antimalware is most effective combined with least privilege: malware running with a standard user's rights can do far less than malware running as an administrator. Ransomware is the case that shows antimalware is not enough on its own: tested offline backups are the control that makes recovery possible.

Beyond signatures, **advanced threat protection** layers behavioral and machine-learning detection, sandbox detonation, reputation and threat intelligence, and endpoint detection and response on top of basic antimalware to catch **unknown and fileless** threats (see [[Network Access Control and Endpoint Security]] for EPP, EDR, and XDR). Products marketed as **next-generation endpoint protection (NGEP)** are this combination in one agent: signature detection plus behavioral analysis and response.

Match the tool to the question being asked:

| Question | Tool |
|---|---|
| Is this file or behavior a **known** malware? | **Signature** detection |
| Is this **endpoint** behaving suspiciously, and can I contain it? | **EDR** |
| Is this **user** acting unlike their normal profile, or is the account compromised? | **UEBA** (see [[Security Monitoring and SIEM]]) |
| Did a **file or configuration change** without authorization? | **Integrity monitoring** |
| Who watches the alerts and responds, so my team does not have to? | **MDR** (managed detection and response), which pairs these tools with a provider's analysts |

## Integrity Monitoring

**Integrity monitoring** records a **known-good baseline** (hashes and attributes of system files, configuration, and registry) and **alerts when something changes** that should not. It detects what antimalware misses, such as a modified system binary, a changed configuration, or a rootkit, and it supports change control by showing which changes were not authorized (see [[Configuration Management]]). The baseline and the monitoring tool must themselves be protected, and routine legitimate change creates noise unless it is tied to approved changes. Tripwire-style file integrity monitoring is the classic example.

## Allowlisting and Denylisting

- **Denylisting (blacklisting)** — block known-bad applications; everything else runs. Easy to maintain, but anything new or unknown gets through.
- **Allowlisting (whitelisting)** — only approved applications run; everything else is blocked. Much stronger, especially against unknown malware and zero-days, but needs ongoing maintenance as software changes. Approved applications are usually identified by **hash** or **digital signature** rather than by file name, which an attacker can simply copy.

The same choice — default allow versus default deny — appears in firewall rules and is the reason **implicit deny** is the stronger default (see [[Secure Design Principles]]).

## Sandboxing

A **sandbox** runs untrusted code in an isolated environment where it cannot affect the real system. Uses: detonating suspicious email attachments before delivery, running untrusted applets, and analysing malware safely. Its limit is that some malware detects sandboxes and stays dormant until it reaches a real system. See [[Email Security]] and [[Client-Based Systems]] for its use in those settings.

## Third-Party Security Services

Organizations outsource parts of security operations to specialists: **managed security service providers (MSSPs)**, security-as-a-service offerings, outsourced security operations centres, and managed detection and response (**MDR**). These provide round-the-clock monitoring and expertise many organizations cannot staff themselves. The provider takes on the **work, never the accountability**: the organization still owns the risk, must define requirements and response authority in the contract and SLA, and must verify the provider's controls, for example through SOC reports (see [[Audit Types and Reporting Standards]] and [[Vendor, Consultant, and Contractor Agreements]]).

## Key Points

- **The basics — patching, removing unneeded services, IDPS, antimalware, firewalls — prevent most incidents.**
- **Any activity on a honeypot is suspicious**; honeynets, padded cells, pseudo-flaws, and darknets extend the idea.
- **Enticement is legal; entrapment (inducing a crime) is not.**
- **Warning banners remove the expectation of privacy and support prosecution.**
- **Antimalware at multiple layers, centrally managed; combine with least privilege.**
- **Match the tool to the question: signatures for known malware, EDR for endpoint behavior, UEBA for user behavior, integrity monitoring for unauthorized change, MDR for outsourced monitoring and response.**
- **Integrity monitoring compares against a known-good baseline** and catches unauthorized change that signatures miss.
- **Allowlisting beats denylisting** against unknown malware, at a higher maintenance cost.
- **Outsourcing transfers the work, not the accountability.**
