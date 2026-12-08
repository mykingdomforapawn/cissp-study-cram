Databases concentrate sensitive data, serve many users with different clearances, and answer arbitrary queries. That creates two kinds of risk beyond ordinary access control: users combining **allowed** information to learn something **forbidden**, and information at different classification levels sharing one store.

## Multilevel Databases

A **multilevel database** holds data of **different classification levels** and shows each user only what their clearance allows. Labels can apply to a table, row, column, or individual cell, and the DBMS enforces them as mandatory access control (see [[Access Control Models]] and [[Security Model Fundamentals]]). The hard part is not hiding the data; it is hiding the *existence* of the data and what can be *deduced* from what is visible.

## Aggregation and Inference

| Threat | What it is | Example |
|---|---|---|
| **Aggregation** | **Combining many individually harmless pieces** of data to produce information at a **higher sensitivity** than any piece | Individual employees' locations are public; the whole set reveals a secret facility's staffing |
| **Inference** | **Deducing** restricted information from allowed data **without direct access**, by reasoning | A user cannot see the salary column, but sees average salary and headcount for a department of one |

A third problem is **contamination**: data of a **higher classification or need-to-know gets mixed with lower-level data**, so the combined record is handled or exposed at the wrong level. It comes from poor design or careless data loading rather than from a user's cleverness, and is prevented by labeling and keeping levels separate.

Aggregation and inference are possible even when every single access control is satisfied, and both are classic problems in data warehouses and statistical databases (see [[Database Architectures]]).

**Controls:**

- **Polyinstantiation** — see below.
- **Cell suppression** — hide cells that would reveal restricted values.
- **Query restrictions** — limit what queries are allowed and require a **minimum result-set size**, so a query matching only one person is refused.
- **Noise and perturbation** — deliberately add small errors or false data so individual values cannot be reconstructed while overall statistics stay useful.
- **Partitioning** — split the database into separate parts by classification, so a query cannot span levels.
- **Content- and context-dependent access control** — decide based on the data itself or on the circumstances of the request (see [[Authorization Mechanisms]]).
- **Limit what a user can see in the first place** with views and least privilege.

## Polyinstantiation

**Polyinstantiation** stores **multiple versions of the same record at different classification levels**, with the same key but different values. A low-clearance user sees the **cover story** version, so they do not learn that a secret version exists, and no error message tells them the record is "already there" (which would itself be a leak). It prevents inference from a refused or conflicting entry, at the cost of data that is deliberately inconsistent across levels and harder to maintain.

## Other Database Security Mechanisms

- **Views** — restrict users to selected rows and columns without granting access to the underlying table.
- **Access control by role and by privilege** — least privilege for users, applications, and DBAs; administrators are privileged accounts and are monitored accordingly (see [[Privileged Account Management]]).
- **Encryption** — at rest (including transparent database encryption), in transit, and at the field level for the most sensitive columns, plus **tokenization or masking** for non-production copies (see [[Data Protection Methods]]).
- **Auditing and logging** of queries and administrator activity (see [[Logging and Log Management]]).
- **Parameterized queries and stored procedures** so user input is never executed as SQL; the attacks are covered with application attacks (see [[Software Assurance and Failure Handling]]).
- **Hardening and segmentation** — remove default accounts and samples, keep the database off untrusted networks, and allow only application servers to reach its port (see [[Application Layer Protocols]]).
- **Integrity controls** — referential and semantic integrity, transaction controls, and locking (see [[Database Transactions and Concurrency]]).
- **Backup and recovery** protected like the live data (see [[Backup and Data Recovery]]).

## Key Points

- **Aggregation combines low-sensitivity facts into a high-sensitivity result; inference deduces restricted data from allowed data.**
- **Polyinstantiation keeps multiple versions of a record per classification level** (a cover story) to defeat inference.
- **Cell suppression, minimum result sizes, noise and perturbation, and partitioning** limit aggregation and inference.
- **Views, least privilege, encryption, auditing, parameterized queries, and segmentation** are the baseline.
