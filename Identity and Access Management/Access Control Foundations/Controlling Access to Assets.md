Access control is the practice of deciding which **subjects** may act on which **objects**, and in what way. Everything in this domain is a variation on that sentence.

Subjects (active requesters) and objects (passive targets) are defined in [[Secure Design Principles]]; the roles are relative to the request, not fixed.

## Assets Worth Protecting

Access control protects **information**, **systems**, **devices** (endpoints, mobile, removable media), and **facilities** (buildings, floors, cabinets). Controls are selected against the asset's classification — see [[Identifying and Classifying Assets]].

## Physical vs. Logical Access Controls

| | **Physical** | **Logical (technical)** |
|---|---|---|
| Restricts | Movement of people and hardware | Actions of subjects on data and systems |
| Examples | Fences, mantraps, badge readers, locks, guards | Authentication, ACLs, firewalls, encryption, MFA |
| Failure mode | Someone walks in | Someone logs in |
| Detail in | [[Physical Access Controls]], [[Perimeter Security Controls]] | This domain |

The two enforce the **same policy at different layers**, and neither substitutes for the other: full-disk encryption does not stop a stolen server, and a locked cabinet does not stop a stolen password. Physical access generally **wins** — a subject with unrestricted physical access can eventually defeat the logical controls on a device, which is why physical compromise is treated as total compromise.

**Administrative** controls (policies, training, access reviews) direct how the other two are applied; see [[Security Controls]]. Access control mainly enforces **confidentiality** and **integrity**, while over-restriction harms **availability** ([[CIA Triad]]).
