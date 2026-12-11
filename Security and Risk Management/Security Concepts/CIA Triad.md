The three security objectives. If any one is breached, the system is considered insecure. They guide what to protect and how much.

```text
		 Confidentiality
			 /    \
			/      \
		   /        \
		  /          \
	Integrity ---- Availability
```

- **Confidentiality** — information is disclosed only to authorized parties. Mechanisms: encryption, access control, MFA.
- **Integrity** — data is accurate and unaltered by unauthorized people or by accident. Mechanisms: permissions, version control, hashing/checksums.
- **Availability** — authorized users can reach information and resources when needed. Mechanisms: backups, redundancy, DoS protection.
- **Non-repudiation** — a party cannot deny an action it performed. Rests on integrity plus proof of origin: digital signatures, audit logs, timestamps. It is the answer to **Repudiation** in STRIDE (see [[Threat Modeling]]) and is enabled by the auditing step of [[AAA Framework]].

## DAD: the Anti-Model

CIA is the goal; **DAD** (Disclosure, Alteration, Destruction) is what results when it fails and what an attacker aims for.

- Confidentiality prevents **Disclosure**.
- Integrity prevents **Alteration**.
- Availability prevents **Destruction**.

```text
			Disclosure
			  /    \
			 /      \
		    /        \
		   /          \
	Alteration ---- Destruction
```

## Context-Dependent Prioritization

| Domain | Top priority | Reasoning |
|---|---|---|
| Military / intelligence | Confidentiality | Disclosure of secrets causes the greatest harm |
| Financial systems | Integrity | Altered transaction data is catastrophic |
| Emergency services / healthcare | Availability | Systems must be reachable when lives depend on it |

## Trade-offs Between Pillars

Strengthening one pillar can weaken another; the balance is set by the asset's business context, not by maximizing all three.

- **Confidentiality vs. availability** — heavy encryption and strict access controls slow or block legitimate access.
- **Integrity vs. availability** — checksums, approval workflows, and write locks add latency and friction.
- **Availability vs. confidentiality** — replication and redundancy put more copies in more places, widening the disclosure surface.
