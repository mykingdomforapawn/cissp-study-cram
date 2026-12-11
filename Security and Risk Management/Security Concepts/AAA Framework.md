The lifecycle of access control: every subject is identified, verified, limited to permitted actions, and held accountable for them.

```text
	Identification (I am User X)
		  |
	Authentication (Prove it)
		  |
	Authorization (Access Granted)
		  |
	  [ Action ]
		  |
	   Auditing (Log the details)
		  |
	  Accounting (Review and hold accountable)
```

- **Identification** — claiming an identity (username, user ID, account number, swipe card). A claim, not proof.
- **Authentication** — proving the claim with a factor: Type 1 (something you know), Type 2 (something you have), Type 3 (something you are). **MFA** requires two or more *different* types. See [[Authentication Factors]] and [[Multifactor and Passwordless Authentication]].
- **Authorization** — what the authenticated subject may do (ACLs, group policy, file permissions).
	* **Least privilege** — only the minimum permissions needed for the job. Limits the damage of a compromised or malicious account.
	* **Need-to-know** — clearance only makes a subject *eligible*; access is granted only to the specific data the current task requires. Two people with the same clearance on different projects cannot read each other's files.
- **Auditing** — recording what happened (event logs, syslog, camera footage). Supports **accountability** only if identification and authentication were sound: a log entry naming a shared or spoofable account proves nothing.
- **Accounting (accountability)** — reviewing the audit trail to detect violations and tie actions to a specific identity (SIEM, log analysis, forensic audits).

Mapping to CIA: authentication and authorization enforce confidentiality; auditing supports integrity and **non-repudiation** (see [[CIA Triad]]).

## AAA Protocols

**RADIUS** — network access (VPN, Wi-Fi). **TACACS+** — device administration (routers, switches); separates authentication, authorization, and accounting, whereas RADIUS combines authentication and authorization. **Kerberos** — user single sign-on inside a network. See [[Authentication Protocols]] and [[Kerberos]].

## Abstraction

**Abstraction** — grouping similar subjects or objects into roles, classes, or categories and assigning controls to the group rather than to individuals.

- Makes authorization administrable: the access policy lives in one reviewable role instead of being the sum of individual grants made over the years.
- Applies to objects too: file types, system categories, and data classifications are abstractions.
- Trade-off: a role approximates what its members need, so any useful role over-grants to someone. Abstraction and least privilege pull against each other.
- Distinct from **classification** (grouping by sensitivity) and **need-to-know** (restricting within a group).
