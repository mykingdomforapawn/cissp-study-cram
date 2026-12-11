Data stored or processed in another country can fall under that country's laws. **Data sovereignty** and **data localization** are related but different, and **data residency** sits between them. **Data portability** is the counterweight: the ability to move data.

## Sovereignty vs Localization

| | Data sovereignty | Data localization |
|---|---|---|
| **Focus** | *Whose law* governs the data, and who has legal authority and access to it | *Where* the data physically is stored or processed |
| **Nature** | A principle: data is subject to the laws of the country where it is located or collected | A requirement: a law that data must stay within the country's borders |
| **Scope** | Any data under the jurisdiction; some laws reach beyond borders (the GDPR follows EU residents' data wherever the organization is based) | Usually named categories (citizens' personal, financial, health, or government data); may cover storage only, or storage and processing |
| **Drivers** | National security, citizens' privacy, control over government access | Easier law enforcement and regulator access, protection of critical infrastructure, promotion of the local data industry |
| **Implications** | Conflicting laws (a provider may be compelled by its home country to disclose data stored abroad); cross-border transfer restrictions; the provider's country of origin matters as well as the storage location | Higher cost and duplicated infrastructure, less freedom to use global cloud regions, reduced resilience if backups cannot leave |

**Data residency** is the plain location of the data, often a choice (selecting a cloud region) rather than a legal mandate. Residency is where the data sits, sovereignty is whose law applies to it, and localization is the law that forces it to stay.

Localization is one way a state asserts sovereignty, but sovereignty does not require localization: a country can allow data to leave while still imposing its law on it or restricting transfers to places without adequate protection (see [[Laws]]).

## Why It Is Hard in Practice

Distributed and cloud systems hide location. Data is replicated across regions, backups land elsewhere, content delivery networks cache copies near users, and support staff in other countries may reach the data remotely. Any of these can move regulated data across a border, or expose it to a foreign legal process, without anyone deciding to.

## Data Portability

**Data portability** is the ability to move data from one service, provider, or system to another in a usable form.

- **Individual right.** Under the GDPR, a data subject can obtain their personal data in a structured, machine-readable format and transfer it to another controller (see [[Laws]]).
- **Organizational concern.** Portability avoids **vendor lock-in**: data held in a proprietary format makes leaving a provider costly or impossible, which affects exit planning (see [[Supply Chain Risk Management]]).
- **Tension with localization.** Portability frees data to move, while localization restricts where it may go; the destination must still satisfy residency and transfer rules.

## Controls

- **Data mapping and inventory.** Know what data is where, including backups and replicas, before deciding what is permitted (see [[Identifying and Classifying Assets]]).
- **Region selection.** Pin storage and processing to approved locations, and constrain cross-region replication and backup for restricted data.
- **Contract terms.** Require the provider to state data locations, forbid relocation without consent, disclose subprocessors, and notify the customer of government access requests (see [[Contracting and Procurement]]). Include exit terms and open export formats for portability.
- **Customer-held encryption keys.** Keys kept under the customer's control in an approved location leave a foreign provider or authority with only ciphertext. This reduces exposure but does not satisfy a mandate that the data itself stay in-country. See [[Symmetric Key Management]].
- **Access restrictions.** Limit remote administrative and support access to personnel in approved locations.
