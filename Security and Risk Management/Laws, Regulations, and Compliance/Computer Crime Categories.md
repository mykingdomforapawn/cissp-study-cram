Computer crimes are classified by the attacker's **motive**, because motive predicts the target, the skill and persistence, and the likely damage. It is the human side of [[Threat Modeling]], and it shapes which defenses and which investigation type fit (see [[Investigation Types]]). The statutes themselves are in [[Laws]].

| Category | Motive | Typical target | Typical attacker | Notes |
|---|---|---|---|---|
| **Military and intelligence** | Gather classified or strategic information; disrupt defense | Military, government, and defense-contractor systems | Foreign intelligence, nation-states, spies | Highly skilled, patient, well funded; the most serious category |
| **Business** | Competitive advantage | Trade secrets, plans, pricing, customer data | Competitors, insiders, **industrial espionage** | Targets confidentiality; sometimes sabotage of a rival |
| **Financial** | Money or free services | Payment card data, banking systems, accounts | Organized crime, fraudsters | Fraud, theft, carding, and abuse of telecom services |
| **Terrorist** | Cause fear, damage, and disruption | Critical infrastructure, public services, the economy | Terrorist groups | Goal is **impact**, not profit |
| **Grudge** | Revenge | The specific employer or person | Disgruntled employees, ex-employees, ex-partners | Often an **insider** with knowledge and access; aims to harm or embarrass |
| **Thrill** | Fun, challenge, bragging | Whatever is easy | **Script kiddies**: unskilled users of others' tools | No clear goal; still dangerous because the tools are powerful |
| **Hacktivism** | A political or social cause | Organizations the attacker opposes | Activist groups | Defacement, DoS, and leaking of data to make a statement |

## What Follows from the Category

- **Military and intelligence** attackers are the hardest to stop and the most damaging; strong classification, compartmentalization, and monitoring are the response. Detection is often late.
- **Business and financial** attacks follow value. Protect what is worth money: trade secrets, card data, and payment flows.
- **Grudge** attacks come from people with legitimate access, so the controls are those against insiders: least privilege, monitoring, and prompt revocation of access at termination (see [[Personnel Security Lifecycle]]).
- **Thrill** and **hacktivist** attackers are often opportunistic and use public tools, so patching and basic hygiene remove much of the risk.
- **Terrorist** attacks on critical infrastructure link to industrial control system risk and to national-level reporting.

## Key Points

- **Motive defines the category**: intelligence, competitive advantage, money, fear, revenge, fun, cause.
- **Grudge = insider revenge; thrill = script kiddies; hacktivism = a cause; terrorism = disruption without profit.**
- **Military and intelligence attacks are the most skilled and serious.**
- **Category guides the defense**: insider controls for grudge, hygiene for thrill, strong secrecy controls for espionage.
