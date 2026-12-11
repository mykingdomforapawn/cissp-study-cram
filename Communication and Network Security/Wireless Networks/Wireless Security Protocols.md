## The Progression

Each wireless security protocol exists because the previous one was broken. The sequence, and what each fixed, is the core knowledge.

| Protocol | Year | Encryption | Authentication | Status |
|---|---|---|---|---|
| **WEP** | 1997 | RC4 with a 24-bit IV, 40- or 104-bit key | Open or shared key | **Broken**; crackable in minutes |
| **WPA** | 2003 | **TKIP** (RC4 with per-packet key mixing, longer IV, message integrity check) | PSK or 802.1X | Deprecated; TKIP is attackable |
| **WPA2** (802.11i) | 2004 | **CCMP** (AES in counter mode with CBC-MAC) | PSK or 802.1X | Acceptable with a strong passphrase or enterprise mode; vulnerable to **KRACK** (patched) and offline PSK cracking |
| **WPA3** | 2018 | AES-CCMP (personal) or AES-GCMP-256 (enterprise 192-bit mode) | **SAE** (personal) or 802.1X | Current standard |

## WEP

**Wired Equivalent Privacy** was the original 802.11 security. It used **RC4** with a static shared key and a **24-bit initialization vector** sent in cleartext. The short IV repeats on a busy network (see [[Wireless Attacks]] on IV abuse), the key never changes, the integrity check (CRC-32) is linear and does not detect tampering, and shared key authentication leaks keystream. Tools recover the key in minutes; WEP should never be used.

## WPA

**Wi-Fi Protected Access** was an interim fix that could run on WEP-era hardware. **TKIP** kept RC4 but added per-packet key mixing, a 48-bit IV, and a message integrity check (Michael). It bought time, but TKIP has known attacks and is now deprecated; any network still offering TKIP is effectively WPA-era.

## WPA2

**WPA2** implements the full **IEEE 802.11i** standard with **CCMP**, which uses **AES** for confidentiality and CBC-MAC for integrity. It comes in two modes:

- **Personal (WPA2-PSK)**: everyone shares one **pre-shared key** (passphrase). The passphrase derives the keys through a four-way handshake that can be captured and attacked **offline** by dictionary or brute force; a weak passphrase is crackable, a long random one is not. Anyone with the PSK can decrypt other users' traffic captured from the handshake on, and a departing employee means changing the key everywhere.
- **Enterprise (WPA2-EAP)**: each user authenticates individually through **802.1X** to a RADIUS server, and each session gets unique keys. This is the correct mode for organizations.

The **KRACK** attack (2017) exploited the four-way handshake to force nonce reuse; it was fixed in client and AP software, not in the protocol design.

## WPA3

**WPA3** replaces PSK with **Simultaneous Authentication of Equals (SAE)**, a password-authenticated key exchange based on Dragonfly. Benefits:

- **Resists offline dictionary attacks**: an attacker gets one guess per interaction with the network, not an offline capture to crack at leisure.
- **Forward secrecy**: capturing the passphrase later does not decrypt earlier sessions.
- **Enterprise 192-bit mode** with stronger cipher suites for government and high-security use.
- **Protected Management Frames** are mandatory, which blocks the deauthentication attacks that work against WPA2.
- **Enhanced Open (OWE)** for networks without a password: opportunistic encryption so that open hotspots are not sniffable.
- **Easy Connect (DPP)** replaces WPS for onboarding IoT devices using QR codes.

Early implementations had side-channel weaknesses (Dragonblood), and "transition mode" running WPA2 and WPA3 together inherits WPA2's weaknesses. Still, WPA3 is the target state.

## 802.1X and EAP in Wireless

**WPA2/WPA3-Enterprise is 802.1X applied to Wi-Fi**: the access point is the authenticator and a **RADIUS** server decides. Roles, EAP methods, and the strength of each are in [[Authentication Protocols]]. The wireless-specific failure is clients **not validating the RADIUS server's certificate**, which lets an evil twin harvest credentials (see [[Wireless Attacks]]).
