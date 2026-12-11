Access control attacks aim at the one thing every other control depends on: the link between a **subject** and the authority it holds. Either steal a legitimate identity, or acquire more authority than the identity should have.

## Risk Elements

An attack needs an **asset** worth taking, a **threat** that would act, and a **vulnerability** that makes the action work. Of the three, the vulnerability (weak credentials, excessive privilege) is the element most under the organization's control, so access control reduces risk by removing vulnerabilities and limiting what any one compromised identity reaches. Definitions are in [[Risk Management Concepts]].

## Privilege Escalation

Gaining authority beyond what the compromised account should hold. Usually the second step of an intrusion, after an initial foothold.

- **Vertical escalation** — a normal user acquires administrative rights. Through an unpatched local kernel or service flaw, a misconfigured service running as system, an exposed credential, or a token stolen from memory.
- **Horizontal escalation** — moving sideways into a **different account at the same level** to reach data the original account could not. Common in web applications where an object identifier in a request can simply be changed to another user's (an **insecure direct object reference**, see [[Web Application Attacks]]).

Defenses: least privilege and separation of administrative accounts from daily-use accounts, prompt patching, removing local administrator rights, and server-side authorization checks on every request rather than only at the interface (see [[Authorization Mechanisms]] on constrained interfaces).

## Password Attacks

| Attack | How it works | What actually stops it |
|---|---|---|
| **Dictionary** | Tries a word list, with common mutations | Breach-list screening, length requirements |
| **Brute force** | Tries the whole keyspace; feasible offline against fast hashes | Length, and a **slow** hash (bcrypt, scrypt, Argon2, PBKDF2) |
| **Hybrid** | A dictionary word plus appended digits or symbols — how people actually build passwords | Same as dictionary; passphrases |
| **Password spraying** | **One** common password tried across **many** accounts, staying under each account's lockout threshold | Detection across accounts, not per account; MFA; breach screening |
| **Credential stuffing** | Username and password pairs from **another site's breach** replayed here, exploiting reuse | MFA, breach-credential monitoring, password managers that make reuse unnecessary |
| **Birthday attack** | Exploits the collision probability in a hash function, so a **collision** is found far faster than a preimage | Long hash outputs and a collision-resistant algorithm |
| **Rainbow table** | Precomputed hash-to-plaintext lookup tables, reversing a stolen hash instantly | A **per-password salt**, which makes any precomputed table useless |

**Spraying is one password against many accounts; stuffing is breached pairs reused against a new site.** That contrast is the one most often tested.

Cryptographic background is in [[Cryptographic Attacks]] and [[Hashing Algorithms]]; password policy and storage in [[Knowledge-Based Authentication]].

### Credential Theft from Memory

Cracking is unnecessary when the credential can be lifted intact.

- **Mimikatz** and comparable tooling read credential material out of memory on a compromised host: plaintext passwords, NTLM hashes, and Kerberos tickets.
- **Pass-the-hash** then authenticates with the **hash itself**, since legacy NTLM authentication proves knowledge of the hash, not of the password. Changing the password invalidates it; nothing else does.
- **Pass-the-ticket** is the Kerberos equivalent; see [[Kerberos]] for the ticket attacks.

Defenses: credential guard and similar memory protections, disabling legacy NTLM, tiered administration so that a high-privilege credential is never typed on a lower-trust machine, and privileged access workstations.

### Running Privileged Commands

Administrators need elevated rights occasionally, and how that elevation is held decides what an attacker inherits:

| Approach | What an attacker who owns the user's session gets | Accountability |
|---|---|---|
| **Standing administrator rights** on the daily account | Everything, immediately | Poor — the account is always privileged |
| **`sudo` / "run as administrator"** from the user's own session | The same elevation, because it runs **in the context of that already-authenticated session** — no separate secret is required | Good — the log names the individual |
| **A separate privileged credential entered on demand** (root password, second admin account) | Nothing extra: the attacker lacks the secret and cannot elevate | Good if the credential is per-person, poor if root is shared |

The exchange is real: **`sudo` gives the better audit trail, a separately-held credential gives the better containment**, and the usual answer is a **separate named administrative account** that gets both — individually attributable and not reachable from a compromised standard session. A shared root password gives containment but destroys accountability, since the log cannot say who used it (see [[AAA Framework]]).

## Sniffing, Spoofing, and Hijacking

- **Sniffing** captures credentials passed in the clear (Telnet, FTP, plain LDAP, HTTP, PAP). The defense is encryption in transit, not network trust. See [[Network Attacks]] and [[Wireless Attacks]].
- **Spoofing** falsifies an identifier that was never designed to be verified (IP, MAC, caller ID, email sender, evil twin, phishing login page); see [[Network Attacks]].
- **Session hijacking** takes over an authenticated session with a stolen or predicted token, bypassing authentication; see [[Network Attacks]] and [[Credential and Session Management]].
- **Social engineering and phishing** remain the most productive route to a working credential, because they attack the user rather than the mechanism ([[Social Engineering]]).

## Core Protection Methods

**Prevention is layered because every individual control has a bypass.** **MFA** is the single highest-value addition, since it defeats every attack that ends in a working password (spraying, stuffing, phishing, cracking). **Least privilege and tiered administration** contain a compromised account and limit what escalation yields. **Access reviews and prompt deprovisioning** remove privilege creep and orphaned accounts ([[Identity and Access Provisioning Lifecycle]]). **Logging and monitoring of authentication events** cover what prevention misses, and **awareness training** addresses the phishing that no technical control fully closes.
