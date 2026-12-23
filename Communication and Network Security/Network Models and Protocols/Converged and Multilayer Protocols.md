## Multilayer Protocols

TCP/IP is a **multilayer protocol** suite: a web request is HTTP inside TCP inside IP inside Ethernet. The same mechanism that lets any application ride over any medium has security implications:

- **Encapsulation can hide traffic.** A protocol can be wrapped in another to pass a filter: HTTP tunneled in DNS, SSH in HTTPS, or an entire IP packet inside an encrypted VPN. **Covert channels** and firewall bypass exploit this; so does legitimate VPN use.
- **Filters are layer-specific.** A control that inspects only one layer misses what is encapsulated above it. Defense in depth across layers, and deep packet inspection, respond to this.
- **Logical segmentation is only as strong as the lowest layer.** VLAN hopping (double tagging) abuses the tag encapsulation of 802.1Q to cross a layer 2 segment boundary.
- **Legacy protocols inherit the problem.** Wrapping an unauthenticated industrial protocol in TCP/IP exposes it to every IP attack.

## Converged Protocols

**Converged protocols** merge specialty or proprietary protocols with standard TCP/IP so that **one network** carries storage, voice, and data instead of separate dedicated infrastructures. The benefit is cost and simplicity; the cost is that a failure or compromise of the shared network now affects everything, and that traffic which previously ran on an isolated physical network is now reachable from the data LAN.

| Protocol | What converges | Notes |
|---|---|---|
| **Fibre Channel over Ethernet (FCoE)** | Storage area network traffic over 10 Gbps+ Ethernet | Replaces dedicated Fibre Channel switching; operates at layer 2, not routable |
| **iSCSI** | SCSI storage commands over IP | Routable, cheaper SAN; needs isolation (dedicated VLAN) and CHAP authentication, as it is cleartext by default |
| **InfiniBand over Ethernet (RoCE)** | High-performance, low-latency data center and HPC interconnect carried over Ethernet | Used for clusters and storage; assume a trusted, isolated fabric with little authentication |
| **Compute Express Link (CXL)** | High-speed interconnect that lets CPUs, accelerators, and memory share resources | Extends the system bus across devices, so memory and devices are exposed beyond a single machine; isolation and access control matter |
| **MPLS** (Multiprotocol Label Switching) | Carrier WAN transport for any protocol | Private but **not encrypted**; see [[Switching and WAN Technologies]] |
| **VoIP** | Voice over the data network | See below |
| **SDN** | Network control over the data network | See below |

Storage protocols deserve emphasis: a SAN that was once physically separate becomes a target on the data network, and most of these protocols have weak or no authentication. Segmentation, dedicated interfaces, and encryption where supported are the controls.

## Storage Area Network Considerations

A **storage area network (SAN)** gives servers block storage over a dedicated or converged fabric. Two efficiency features matter for security and recovery:

- **Deduplication** stores one copy of identical data and replaces the others with pointers. It saves space where many users hold the same files, but **the single remaining copy becomes a single point of failure**: if it is corrupted, encrypted by malware, or lost, every pointer to it is affected, so recovery of many "separate" files fails together. Backups must be verified independently of the primary store, and dedup combined with encryption works only when applied in the right order (deduplicate before encrypting).
- **Whole-volume or drive encryption** is the usual fit for shared SAN storage; per-file encryption by individual users defeats deduplication and is rarely how group data is protected.

## VoIP

**Voice over IP** rides the ordinary data network, so voice inherits every IP attack, and when the network or its power is down, so are the phones. SIP, RTP, the attacks, and the controls are in [[Voice Communications]].

## Software-Defined Networking

**SDN** centralizes network control in a software controller, so the controller and its **northbound** (applications to controller) and **southbound** (controller to devices) APIs become the high-value target. Concepts, benefits, and controls are in [[Virtual Networking and Software-Defined Everything]]; SD-WAN is in [[Switching and WAN Technologies]].

**Virtual SAN (VSAN)** is the storage analogue: a logical SAN carved out of shared fabric, isolating storage traffic logically rather than physically.
