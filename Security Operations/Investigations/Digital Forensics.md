Digital forensics is the collection, preservation, and analysis of digital evidence in a way that holds up under challenge. Its guiding principle is that **the evidence must not be changed**, and anything that is changed must be understood, minimized, and documented. It supplies the technical side of the legal requirements in [[Evidence]].

## Forensic Procedures

The standard flow is: **identify → preserve → collect → examine → analyze → report**.

- **Preserve the scene.** First responders avoid unnecessary actions. Isolating a system from the network is better than powering it off, because power-off loses **volatile** data (see [[Incident Response Process]]).
- **Collect in order of volatility**, most fleeting first:
  1. CPU registers and cache
  2. RAM, running processes, network connections, routing and ARP tables
  3. Temporary files and swap space
  4. Disk contents
  5. Remote logs and monitoring data
  6. Physical configuration and network topology
  7. Archival media and backups
- **Work from a copy.** Acquire a **forensic image** (a bit-for-bit copy including deleted and unallocated space) and analyze the copy, never the original.
- **Block writes.** A **write blocker** lets the examiner read a drive without modifying it.
- **Verify with hashes.** Hash the original and the image; matching values prove the image is exact, and re-hashing later proves nothing has changed (see [[Hashing Algorithms]]).
- **Document everything**: tools, steps, times, and who did them, so another examiner could repeat the work and get the same result.
- **Use qualified people.** Poor handling by untrained staff can destroy evidence or taint it; larger or criminal cases go to trained forensic examiners.

**Live acquisition** (the system is running) captures memory and active connections but changes the system; **dead acquisition** (powered off) is cleaner for the disk but loses volatile data. The choice is a judgement made and recorded at the time.

## Forensic Analysis Areas

- **Media analysis** — disks and removable storage: files, deleted data, hidden and slack space
- **Memory analysis** — RAM: running processes, encryption keys, malware that never touches disk
- **Network analysis** — captured traffic and network device logs: who talked to whom, and what was sent
- **Software analysis** — code and logs: malware behavior, application activity, timelines
- **Hardware and embedded device analysis** — phones, IoT devices, and other specialized hardware

## Artifacts and Collection

**Artifacts** are the traces that activity leaves behind. Examples: log entries, file metadata and timestamps, browser history, email, registry and configuration entries, swap files, and cached data.

- **Time** is critical. Records from different systems must be correlated, so clock synchronization and time zones matter (see [[Security Monitoring and SIEM]]).
- **Virtual and cloud systems** can be captured as **snapshots**, but the provider controls much of the infrastructure, so access to the evidence depends on the contract and the provider's cooperation (see [[Cloud Service and Deployment Models]]).
- **Mobile devices** need specialized tools, and encryption and remote wipe make quick isolation important.
- **Do not trust the suspect system.** Run tools from trusted media, because its own programs may have been altered.

## Key Points

- **Preserve, collect, examine, analyze, report**, with documentation throughout.
- **Collect the most volatile data first**; isolate rather than power off.
- **Analyze a verified copy**, behind a **write blocker**, never the original.
- **Hashes prove integrity**, and the chain of custody covers the handling.
- **Artifacts must be correlated** with reliable time.
