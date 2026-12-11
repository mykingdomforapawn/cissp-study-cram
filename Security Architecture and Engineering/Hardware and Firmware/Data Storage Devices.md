Storage devices hold data over the long term. Their security concerns are persistent data and who can reach the media. Sanitization and disposal are covered in [[Information and Asset Handling Requirements]].

## Classifying Storage

| Dimension | Types |
|---|---|
| **Primary vs secondary** | **Primary** storage is memory the CPU addresses directly, namely RAM and ROM (see [[Memory]]), and is fast and small. **Secondary** storage is larger, slower, persistent storage that the CPU cannot address directly, such as hard disks, SSDs, tape, optical discs, and USB drives |
| **Volatile vs nonvolatile** | **Volatile** storage loses its content without power (RAM). **Nonvolatile** storage keeps it (ROM, flash, disks, tape, optical) |
| **Random vs sequential** | **Random access** devices reach any location directly and about equally fast (RAM, disks, SSDs). **Sequential access** devices must be read in order from the start (magnetic tape), so reaching data far along is slow. Tape is cheap and dense, so it remains common for backup and archive |

## Common Media

- **Magnetic hard disk drives (HDDs)** store data magnetically on spinning platters.
- **Solid state drives (SSDs)** store data in flash memory with no moving parts, and are faster. They spread writes evenly across cells (**wear leveling**) and keep spare capacity, so data may remain in cells the operating system cannot address.
- **Magnetic tape** is sequential and used for backup and archive.
- **Optical discs** (CD, DVD, Blu-ray) are written by a laser. Many are write-once.
- **Removable media**, such as USB flash drives and memory cards, is small, easy to lose, and a route for both data theft and malware.
- **Network storage**, such as SAN and NAS, puts storage behind a network and so adds the usual network access controls to the concerns.

## Storage Media Security

- **Data remanence.** Deleting a file only removes its reference, so the data stays on the media until overwritten, and sometimes even then. SSDs are the hard case because of wear leveling. Sanitization methods by media type are in [[Information and Asset Handling Requirements]].
- **Theft and loss.** Portable and removable media is the most common source of exposure. **Encryption** (full-disk or file-level) makes a lost device a lesser incident, as it protects the data at rest (see [[Portable Devices and TPM]]).
- **Handling and availability.** Media handling, access control, and removable-media risks are in [[Media Management]], backups in [[Backup and Data Recovery]], and redundancy such as RAID in [[Fault Tolerance and High Availability]].
