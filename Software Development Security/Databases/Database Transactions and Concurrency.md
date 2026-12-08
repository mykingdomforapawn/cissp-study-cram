A **transaction** is a group of database operations that must succeed or fail as a unit, such as moving money between accounts: the debit and the credit belong together. Databases are shared by many users at once, so they need rules that keep data correct when transactions fail halfway or collide.

## ACID

The properties of a reliable transaction:

| Property | Meaning |
|---|---|
| **Atomicity** | All of the transaction happens or **none of it** does. A failure partway rolls everything back |
| **Consistency** | The transaction takes the database from one **valid state to another**, obeying all integrity rules |
| **Isolation** | Simultaneous transactions do **not interfere**; each behaves as if it were running alone |
| **Durability** | Once **committed**, the result **survives** crashes and power loss |

## Transaction Controls

- **Commit** makes a transaction's changes permanent; **rollback** undoes them to the state before it started.
- **Savepoint** — an intermediate point within a transaction that can be rolled back to without abandoning the whole thing.
- **Checkpoint** — a point where the DBMS writes its in-memory changes to disk, shortening recovery.
- **Transaction log (journal)** — a record of every change, used to **recover** after failure by replaying or undoing operations, and to audit activity.
- **Two-phase commit** — used for **distributed databases** so that a transaction spanning several sites commits at all of them or at none: first every site confirms it can commit (prepare), then all commit together.

For recovering the database after a disaster see [[Backup and Data Recovery]], whose database-specific techniques (**electronic vaulting**, **remote journaling**, **remote mirroring**) copy data or transaction logs to another site.

## Concurrency Problems

**Concurrency control** prevents users working on the same data at the same time from corrupting it. Without it:

- **Lost update** — two transactions read the same value and both write back; the second overwrites the first.
- **Dirty read** — a transaction reads another transaction's **uncommitted** change, which then rolls back, so the first used data that never existed.
- **Nonrepeatable read** — reading the same row twice in one transaction returns different values because another transaction changed it in between.
- **Phantom read** — repeating a query returns new rows that another transaction inserted in the meantime.

These are timing flaws of the same family as **time-of-check to time-of-use** (see [[Common Architecture Flaws]]).

**Controls:**

- **Locking** — a transaction locks the data it is using so others must wait. Too much locking slows everything and can cause **deadlock**, where two transactions wait on each other forever, and the DBMS must detect it and abort one.
- **Isolation levels** — a setting that chooses how strictly transactions are separated. Stricter isolation prevents more of the problems above at a cost in speed.
- **Timestamps** — ordering transactions by time to decide which change wins.

The trade-off is always **correctness versus performance**.

## Key Points

- **ACID: Atomicity, Consistency, Isolation, Durability.**
- **Commit makes permanent; rollback undoes;** the transaction log supports recovery.
- **Two-phase commit** keeps distributed transactions all-or-nothing.
- **Concurrency problems: lost update, dirty read, nonrepeatable read, phantom read**, controlled by locking and isolation levels.
