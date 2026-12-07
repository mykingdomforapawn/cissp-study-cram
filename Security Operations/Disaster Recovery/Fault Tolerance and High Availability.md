**Resilience** is a system's ability to keep working through failure. **Fault tolerance** means a single component failure causes **no interruption**, and **high availability (HA)** is the broader goal of minimizing downtime through redundancy and fast failover. Both come from removing **single points of failure** (SPOFs): disks, servers, power, network paths, and sites. This is the preventive side of recovery: a fault that never causes an outage never needs a recovery plan. Equipment failure metrics (MTTF, MTBF, MTTR) are in [[Utilities and Equipment Failure]].

## Protecting Hard Drives: RAID

**RAID** (Redundant Array of Independent Disks) combines several disks into one logical volume for performance, redundancy, or both. **RAID is availability, not backup**: it survives a disk failure, not deletion, corruption, ransomware, or fire, which are copied to every disk.

| Level | Method | Fault tolerance | Notes |
|---|---|---|---|
| **RAID 0** | **Striping** across disks | **None** | Speed only; one disk failing loses everything |
| **RAID 1** | **Mirroring**, identical copy | One disk | 50% usable capacity; simple and fast to read |
| **RAID 5** | Striping with **distributed parity**, 3+ disks | **One** disk | Most common; slow rebuild, a second failure during rebuild loses the array |
| **RAID 6** | Striping with **dual parity**, 4+ disks | **Two** disks | Safer for large arrays |
| **RAID 10** (1+0) | Mirrored pairs, **striped** | One per mirror | Fast and resilient; 50% capacity, costs the most |

- **Parity** is calculated data that lets the array **rebuild** a lost disk's contents from the survivors.
- **Hot-swappable** disks can be replaced while running, and a **hot spare** starts rebuilding automatically.
- Hardware RAID uses a dedicated controller, software RAID uses the OS. A failed controller is itself a SPOF.

## Protecting Servers

- **Failover cluster** — two or more servers share a workload; if one fails, another takes over. Active-active vs active-passive, virtual IPs, and split-brain are in [[Load Balancing and Quality of Service]].
- **Clustering** adds **shared state or storage** between nodes, so the survivor can continue the work, not just accept new requests.
- A **load balancer in front of multiple servers** protects against **any cause** of a single server failing, while dual power supplies or RAID each cover only one failure type. RAID protects the **disks** only, while clustering and load balancing protect **server compute**.
- **Redundant components** inside one server: dual power supplies, multiple network cards, hot-swappable fans and memory.
- **Virtualization** moves a VM to another host on failure or for maintenance (see [[Virtualization and Hypervisors]]).
- **Geographic redundancy** extends the same idea across sites (see [[Recovery Strategy]]).

## Protecting Power Sources

Power failure is the most common cause of facility outages. The details are in [[Utilities and Equipment Failure]]: a **UPS** bridges the gap, a **generator** provides long-term power through an automatic transfer switch, and critical gear gets **redundant feeds** and **dual power supplies** on separate circuits. The designed order is utility power, then UPS, then generator, with the UPS covering the seconds the generator needs to start.

## Trusted Recovery

**Trusted recovery** ensures that when a system **fails or crashes, it recovers into a secure state** and security controls are not bypassed in the process. A failure must not leave the system open, with files unprotected or access controls off.

- **Fail-secure** (fail closed) mechanisms halt or deny on error so confidentiality and integrity are preserved (see [[Secure Design Principles]]).
- After a failure the system should come back in a **secure state**, typically a **single-user or maintenance mode** with limited access, so an administrator can **check for integrity damage** and then restore normal operation.
- Four recovery types, from least to most automated:
	- **Manual recovery** — an administrator must intervene to bring the system back to a secure state.
	- **Automated recovery** — the system recovers itself with **no administrator**, for at least one type of failure.
	- **Automated recovery without undue loss** — as automated, but also ensures **no sensitive objects are lost or damaged**, using mechanisms such as transaction rollback and checkpoints.
	- **Function recovery** — individual **functions** are recovered securely, and if a function **cannot be recovered securely it is rolled back or terminated**, so the system never continues in an insecure state.
- The recovery sequence: **restore** from a known state, **verify** files and permissions, then **resume** normal operation.
- Common triggers: an unexpected system reboot or crash, media failure, or a discovered security violation.

## Quality of Service

QoS keeps critical traffic working under contention and is covered in [[Load Balancing and Quality of Service]].

## Key Points

- **RAID is availability, not backup.** RAID 0 has no redundancy, 1 mirrors, 5 survives one disk, 6 two, 10 is mirrored stripes.
- **Parity** lets an array rebuild a failed disk; rebuilds are vulnerable windows.
- **Clustering** removes the server as a SPOF; the load balancer and the shared storage can still be SPOFs.
- **Trusted recovery** returns a failed system to a secure state with controls intact, usually via restricted maintenance mode and an integrity check.
- **Manual** needs an administrator, **automated** does not, **without undue loss** also protects objects from damage, **function recovery** rolls back or terminates what it cannot recover securely.
