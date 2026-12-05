Logs record what happened, when, and who did it. They are what makes accountability possible and what every investigation is reconstructed from. Log management is the operational discipline of generating, collecting, protecting, storing, and eventually disposing of logs; the process of reviewing them is covered in [[Log Review]], and the monitoring built on them in [[Security Monitoring and SIEM]].

## Common Log Types

- **Security logs** — authentication successes and failures, privilege use, access to protected resources, changes to permissions.
- **System logs** — operating system events: startups and shutdowns, service starts and stops, driver errors, configuration changes.
- **Application logs** — events the application developers chose to record; quality varies widely and often needs to be specified as a requirement.
- **Firewall logs** — allowed and blocked connections, with source, destination, and port.
- **Proxy logs** — which users visited which websites, and what was blocked.
- **Change logs** — records of approved changes, which let investigators separate authorized changes from unauthorized ones (see [[Change Management]]).

Logging everything is not possible: storage, performance, and the analysts' capacity set limits. What to log is a policy decision driven by the sensitivity of the system and legal requirements.

## Protecting Log Data

Logs are evidence, so attackers try to delete or alter them and insiders try to cover their tracks. Controls:

- **Forward logs to a central server** as they are created, so compromising a host does not destroy its record.
- **Restrict access** — read-only for most people, and **administrators cannot modify the logs of the systems they administer** (see [[Privileged Account Management]]).
- **Protect integrity** with write-once storage, hashing, or digital signatures, so tampering is detectable.
- **Synchronize clocks** across all systems using NTP; without a common time base, events from different systems cannot be put in order.
- **Protect confidentiality** — logs often contain sensitive data such as usernames, IP addresses, and sometimes data that should never have been logged (passwords, card numbers).
- **Archive and back up** logs like any other important data.

## Syslog

**Syslog** is the standard format and protocol for sending log messages across a network to a central collector, used by Unix and Linux systems and most network devices (see [[Network Devices]]).

- Traditionally sent over **UDP port 514**: lightweight, but unreliable and unencrypted, so messages can be lost, read, or forged in transit.
- Modern implementations use **TCP** for reliability and **TLS (port 6514)** for confidentiality and integrity.
- Each message carries a **facility** (the source subsystem) and a **severity** level from 0 (emergency) to 7 (debug).

Windows systems record to their own event log format, typically forwarded to the central collector by an agent.

## Retention and Disposal

- **Retention periods** come from law, regulation, contracts, and investigative need. Retaining too briefly loses the evidence of slow intrusions, which may be discovered months later; retaining too long increases cost, privacy exposure, and what can be demanded in litigation.
- **Rollover** — when local storage fills, logs either overwrite the oldest entries, stop logging, or halt the system. Each choice has a cost, and the setting must be deliberate; an attacker can flood a log to roll evidence off it.
- **Disposal** follows the same rules as other data at the end of its retention period (see [[Information and Asset Handling Requirements]]).

**NIST SP 800-92** is the reference guide for computer security log management.

## Key Points

- **Security, system, application, firewall, proxy, and change logs** each answer different questions.
- **Centralize immediately, restrict and integrity-protect, synchronize clocks.**
- **Administrators must not be able to alter the logs of their own systems.**
- **Syslog: UDP 514 traditionally (unreliable, unencrypted); TCP and TLS on 6514 for secure transport; severities 0 to 7.**
- **Retention is a balance** between losing evidence and keeping liability; rollover settings are a security decision.
