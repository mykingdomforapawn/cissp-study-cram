## Internet Protocol

**IP** provides **logical addressing and routing** between networks at the network layer. It is connectionless and best-effort; reliability comes from TCP above it, if at all. Every packet carries source and destination addresses, and routers forward on the destination address alone.

## IPv4 vs IPv6

| | IPv4 | IPv6 |
|---|---|---|
| Address size | 32 bits (4 bytes), dotted decimal (192.168.1.10) | 128 bits (16 bytes), hexadecimal groups (2001:db8::1) |
| Loopback | An entire block, 127.0.0.0/8 | A single address, ::1 |
| QoS | Type of service field | Traffic class and flow label fields |
| Address space | About 4.3 billion, exhausted | Effectively unlimited |
| NAT | Needed to stretch the address space | Designed to be unnecessary |
| IPsec | Optional add-on | Built into the specification (though still optional to use) |
| Configuration | Manual or DHCP | **Stateless autoconfiguration (SLAAC)** or DHCPv6 |
| Broadcast | Yes | No; multicast and anycast instead |
| Loop prevention | **Time to live (TTL)** field | **Hop limit** field |
| Header | Variable, with checksum and fragmentation by routers | Fixed 40 bytes, simpler, fragmentation only by the sender |

**TTL** (IPv4) and **hop limit** (IPv6) are counters that each router decrements; at zero the packet is dropped. This stops a packet from circulating forever in a routing loop, and it is also what traceroute exploits. Sliding windows and acknowledgment numbers are TCP fields (transport layer), not protection against looping packets.

Security notes on IPv6: it is often **enabled by default and unmonitored**, so an attacker can use it to bypass IPv4-only filters; **dual stack** doubles the attack surface; the loss of NAT exposes hosts directly; and link-local **neighbor discovery** can be spoofed like ARP. **Scope** also matters: an address can be link-local (fe80::), unique local (fc00::/7, the private range), or global.

**Coexistence.** Networks rarely switch from IPv4 to IPv6 at once, so three mechanisms let both run together:

| Mechanism | How it works |
|---|---|
| **Dual stack** | Hosts and devices run both protocols and use whichever suits each conversation. Simple, but doubles configuration and attack surface |
| **Tunneling** | Hosts run one protocol and wrap packets of the other inside it (IPv6 inside IPv4), so islands of one protocol can cross a network of the other |
| **NAT-PT** (network address translation, protocol translation) | A translator converts between IPv4 and IPv6 segments, much as NAT converts between internal and external addresses. Deprecated in favor of the other two, but still the named translation approach |

IPsec is not a coexistence mechanism: it secures IP traffic of either version.

## IPv4 Address Classes and Private Ranges

Original **classful** addressing split the space by first octet:

| Class | First octet | Default mask | Use |
|---|---|---|---|
| A | 1 to 126 | /8 | Very large networks |
| B | 128 to 191 | /16 | Large networks |
| C | 192 to 223 | /24 | Small networks |
| D | 224 to 239 | n/a | **Multicast** |
| E | 240 to 255 | n/a | Experimental |

**CIDR** (classless inter-domain routing) replaced classes with variable-length masks written as a prefix length (/22), allowing subnets of any size and route aggregation.

The RFC 1918 private ranges, loopback (127.0.0.0/8), APIPA (169.254.0.0/16), and translation are in [[Network Address Translation]].

## ICMP

The **Internet Control Message Protocol** carries **error and diagnostic messages** at the network layer: echo request/reply (**ping**), destination unreachable, time exceeded (**traceroute**), redirect. It has no ports and no authentication.

Abuse:

- **Denial of service**: ping floods, Smurf (echo requests to a broadcast address with the victim's spoofed source), and the ping of death all abuse ICMP; see [[Denial-of-Service Attacks]].
- **ICMP redirect** can alter a host's routing; **ICMP tunneling** hides data in echo payloads.
- **Reconnaissance**: ping sweeps and traceroute map the network.

Defense is to filter ICMP selectively at the perimeter (block inbound echo and redirects, allow needed types such as fragmentation needed), not to block it entirely, since path MTU discovery depends on it.

## IGMP

The **Internet Group Management Protocol** lets hosts **join and leave multicast groups** so that routers forward multicast streams only where there are listeners. It is a network layer management protocol and has no security of its own; multicast content that needs protection must be encrypted at a higher layer.

## ARP

The **Address Resolution Protocol** maps an **IP address to a MAC address** on the local network. A host broadcasts "who has 192.168.1.1?" and the owner replies with its MAC; the answer is cached in the **ARP table**.

The problem is that ARP has **no authentication and accepts unsolicited replies**. **ARP poisoning** (ARP spoofing, cache poisoning) sends forged replies claiming the attacker's MAC for the gateway's IP (and vice versa). Traffic is then routed through the attacker, enabling **on-path (man-in-the-middle)** interception, modification, or a denial of service (if the attacker drops it).

Defenses:

- **Static ARP entries** for critical hosts (does not scale).
- **Dynamic ARP Inspection (DAI)** on switches, which validates ARP against the DHCP snooping binding table (see [[Switch and VLAN Security]], which also covers MAC flooding and MAC spoofing).
- **Encryption** of traffic end to end, so interception yields nothing readable.
- Detection tools that alert when a MAC-to-IP mapping changes (arpwatch, XArp).
