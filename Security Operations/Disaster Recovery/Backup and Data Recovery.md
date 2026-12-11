Backups are the last line of defense against data loss from disasters, hardware failure, human error, and ransomware. **RAID and replication are availability, backups are recovery**: only a backup lets you go back to a point before the damage (see [[Fault Tolerance and High Availability]]). The backup schedule is set by the **RPO**: the interval between backups is the most data the organization can lose (see [[Business Impact Analysis]]).

## Backup Types

Backup types differ in what they copy and how they treat the **archive bit** (a file attribute set when a file changes).

| Type             | Copies                                        | Archive bit     | Backup time            | Restore                                                |
| ---------------- | --------------------------------------------- | --------------- | ---------------------- | ------------------------------------------------------ |
| **Full**         | **Everything**                                | Cleared         | Longest                | Fastest: one set                                       |
| **Incremental**  | Changes since the **last backup of any type** | Cleared         | Shortest               | Slowest: last full **plus every incremental** in order |
| **Differential** | Changes since the **last full** backup        | **Not** cleared | Grows through the week | Last full **plus the latest differential** only        |

- Incremental and differential are used between full backups: incremental is quick to make but slow to restore, differential makes the opposite trade.
- With **incremental**, a missing or corrupt set in the chain breaks the restore of everything after it.
- **Snapshots** capture a point-in-time state of a volume or VM almost instantly and support quick rollback, but live on the same storage and are not a substitute for off-site copies.

## Backup Media and Locations

- **Tape** is cheap, dense, portable for off-site storage, and has a long shelf life, but is slow and sequential (see [[Data Storage Devices]]).
- **Disk-to-disk** is fast to back up and restore and supports **deduplication**, but disks stay online and so can be encrypted or deleted by ransomware unless isolated. Many designs use disk first and tape or cloud second (**disk-to-disk-to-tape**).
- **Cloud storage** gives off-site, scalable copies with no hardware to manage. Concerns are bandwidth (restoring terabytes is slow), cost, encryption, provider access, and data location (see [[Data Localization and Sovereignty]]).

## Best Practices

- **3-2-1 rule**: **3** copies, on **2** different media types, **1** off-site.
- At least one copy **offline or immutable** (write-once) so ransomware cannot reach it.
- **Test restores** regularly: a backup that was never restored is a hope, not a control. The restore test also measures the real RTO.
- **Encrypt** backups and protect them like the original data, with the same access control and **chain of custody** in transit (see [[Media Management]]).
- Store off-site **far enough** to avoid the same disaster (see [[Disaster Types]]).
- Keep backups according to the **retention policy**, and destroy expired media properly (see [[Information and Asset Handling Requirements]]).
- **Log and monitor** backup jobs; silent failures are common.
- **Vendor failure** is covered by source code escrow, not backups (see [[Third-Party Software and Service-Level Agreements]]).

## Tape Rotation

A **rotation scheme** decides which media to reuse and when:

- **Grandfather-Father-Son (GFS)** — **daily** (son), **weekly** (father), and **monthly** (grandfather) sets, reusing the oldest set. The most common scheme.
- **Tower of Hanoi** — a pattern of reuse that keeps a long history with few tapes.
- Rotation also **retires** media after a set number of uses, since tape wears out.
