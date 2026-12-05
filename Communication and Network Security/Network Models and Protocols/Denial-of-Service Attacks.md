A **denial-of-service (DoS)** attack prevents legitimate users from using a system or service. It targets **availability**, not confidentiality or integrity: nothing is stolen, but the service stops working. Most DoS attacks either **exhaust a resource** (bandwidth, connection tables, processing) or **exploit a flaw** that crashes the target.

## DoS, DDoS, and DRDoS

- **DoS** — one attacking system against one target. Easy to block once the source is identified.
- **Distributed DoS (DDoS)** — many systems attack at once, usually a botnet. There is no single source to block, and the combined volume can exceed any single organization's bandwidth.
- **Distributed reflective DoS (DRDoS)** — the attacker sends requests with the victim's spoofed source address to many third-party servers, which all reply to the victim. When the replies are much larger than the requests (DNS, NTP, memcached over UDP), it is an **amplification** attack (see [[TCP-IP Model and Transport Protocols]]).

## Botnets

A **botnet** is a network of compromised computers (**bots** or **zombies**) controlled by an attacker (the **bot herder**) through **command-and-control (C2)** servers or a peer-to-peer structure. Botnets are rented out and used for DDoS, spam, credential stuffing, and cryptocurrency mining. Insecure IoT devices with default passwords made botnets of hundreds of thousands of devices possible (Mirai; see [[IoT, Edge, and Fog Computing]]).

Defending against becoming part of one: patching, antimalware, changing default credentials, and **egress filtering** to detect and block C2 traffic (see [[Egress Monitoring]]). Defending against being attacked by one: see the defenses below.

## Specific Attacks

- **SYN flood** — the attacker sends many TCP SYN packets, often with spoofed sources, and never completes the three-way handshake. The server holds each half-open connection until its connection table is full and it cannot accept legitimate connections. Defenses: **SYN cookies** (the server keeps no state until the handshake completes), shorter timeouts, rate limiting, and upstream filtering.
- **TCP reset attack** — the attacker injects a forged packet with the RST flag set into an existing connection, with the right addresses, ports, and an acceptable sequence number. Both ends tear down the session. It disrupts specific long-lived connections, such as the sessions between routers. Defenses: unpredictable sequence numbers, and authenticated or encrypted sessions.
- **Smurf** — ICMP echo requests are sent to a network's **broadcast address** with the victim's spoofed source address, so every host on that network replies to the victim at once. Defense: **disable directed broadcasts** on routers, so the network cannot act as an amplifier, and filter ICMP at the perimeter.
- **Fraggle** — the same idea as Smurf using **UDP** (traditionally echo port 7 and chargen port 19) instead of ICMP. Defense: disable directed broadcasts and the obsolete UDP services.
- **Ping flood** — overwhelms the victim with ICMP echo requests, consuming its bandwidth. Defense: rate-limit or block inbound ICMP echo.
- **Ping of death** — an oversized, malformed ICMP packet that crashed older network stacks. Modern systems are patched, but it is the classic example of DoS through a flaw rather than through volume.
- **Teardrop** — fragmented packets with overlapping offsets that crash systems trying to reassemble them; also a flaw-based attack fixed by patching.
- **LAND attack** — a SYN packet with the victim's own address as both source and destination, which caused old systems to loop.

## Defending Against DoS

- **Patch** — flaw-based attacks (ping of death, teardrop, LAND) are stopped by fixing the flaw.
- **Filter at the edge** — block spoofed source addresses inbound and outbound, disable directed broadcasts, rate-limit ICMP, and drop malformed packets.
- **Absorb the volume** — DDoS scrubbing services, content delivery networks, and upstream ISP filtering handle traffic too large for the organization's own link (see [[Edge Networks and CDNs]]). Elastic cloud capacity absorbs some load but at a cost (see [[Cloud Service and Deployment Models]]).
- **Detect** — an IDS or traffic monitoring recognizes the start of an attack (see [[Intrusion Detection and Prevention Systems]]).
- **Plan** — an incident response playbook for DoS, including contacts at the ISP and scrubbing provider (see [[Incident Response Process]]).
- **Be a good neighbour** — egress filtering of spoofed addresses ensures the organization's own network cannot be used as a reflector or botnet source.

## Key Points

- **DoS targets availability** — by exhausting resources or exploiting a flaw.
- **DDoS uses many sources (usually a botnet); DRDoS reflects spoofed requests off third parties, often amplified.**
- **SYN flood: half-open connections fill the table; SYN cookies are the defense.**
- **Smurf = ICMP to a broadcast address; Fraggle = the same with UDP; both stopped by disabling directed broadcasts.**
- **TCP reset attacks tear down existing sessions with a forged RST.**
- **Flaw-based attacks (ping of death, teardrop, LAND) are fixed by patching; volume attacks need filtering and upstream capacity.**
