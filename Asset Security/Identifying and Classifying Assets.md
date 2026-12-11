Protection starts with an **asset inventory**, since a classification scheme is meaningless applied to an incomplete list (inventory practice is in [[Asset Inventory and Ownership]]). Classification is then assigned by the **Asset Owner** (see [[Organizational Roles and Responsibilities]]), based on value, sensitivity, criticality to operations, and any regulatory requirement that mandates a specific level.

## Classification Tiers

Classification labels are not standardized across organizations or sources. Two common sets:

- **Commercial** — Confidential/Proprietary, Private, Sensitive, Public (highest to lowest)
- **Government/Military** — Top Secret, Secret, Confidential, Unclassified

Every tier maps to a defined set of handling rules (see [[Information and Asset Handling Requirements]]), and higher tiers mean stricter rules.

## Special Data Categories

Some data carries classification requirements independent of the general scheme, because a specific law applies to it:

- **PII (Personally Identifiable Information)** — data that can identify a specific individual (name, SSN, address); triggers privacy law obligations (see [[Laws]], [[State Privacy Laws]])
- **PHI (Protected Health Information)** — health-related data tied to an individual; regulated under HIPAA
- **Proprietary data** — information that gives the organization a competitive edge (formulas, source code, business processes); overlaps with the trade secret protections in [[Laws]]

## Data States

Protection differs by where data currently sits; the controls in [[Data Protection Methods]] are organized around these states:

- **At rest** — stored on disk, in a database, or on backup media
- **In transit** — moving across a network
- **In use** — actively being processed in memory; the hardest state to protect because it must be readable to be useful
