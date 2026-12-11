Most monitoring watches what comes into the network. **Egress monitoring** watches what leaves it — data being stolen, malware calling home, an insider walking off with customer records. Attacks almost always need to send something out eventually; that outbound step is the last point at which they can still be stopped (the actions-on-objectives and command-and-control stages in [[Threat Intelligence]]).

## Data Loss Prevention

**DLP** systems detect and block unauthorized transfer of sensitive data. They identify the data by:

- **Content inspection** — patterns such as card numbers or national ID numbers, keywords, and fingerprints of known sensitive documents.
- **Labels and classification** — metadata applied to files according to the classification scheme (see [[Identifying and Classifying Assets]]).

DLP is deployed at different points depending on where data must be caught:

- **Network DLP** inspects traffic leaving the network (email, web uploads, file transfers), but only what it can read.
- **Endpoint DLP** runs on the device and catches copying to USB, printing, and uploads, including content before it is encrypted.
- **Cloud DLP** monitors data moving to and from cloud services and SaaS applications, often delivered through a CASB (see [[Data Protection Methods]]).
- DLP is only as good as the **classification behind it**: data nobody has identified as sensitive will not be protected.
- Responses range from logging and warning the user to blocking the transfer and alerting security.

## Steganography and Watermarking

- **Steganography** hides data inside other files, typically images or audio, so that exfiltrated data looks like an ordinary picture. It is hard to detect; signs include files larger than they should be, or file hashes that differ from known originals. See [[Ciphers]] for how it works.
- **Watermarking** embeds an identifying mark into documents. For egress monitoring, a DLP system can detect watermarked documents leaving the network and block them — the watermark works as a classification label the DLP system can read.

## The Encryption Problem

Encrypted traffic hides its content from network DLP. An attacker or insider who encrypts data before sending it, or uses an encrypted channel, defeats content inspection. Responses:

- **TLS inspection** at an outbound proxy, so traffic can be inspected before it leaves (see [[Intrusion Detection and Prevention Systems]]).
- **Endpoint DLP**, which inspects data before encryption.
- **Blocking or flagging** unapproved encrypted channels and unknown destinations, and treating unexpected encryption as suspicious in itself.
- **Traffic analysis** — volumes, destinations, and timing can reveal exfiltration even when the content cannot be read (see [[Security Monitoring and SIEM]]).

## Outbound Filtering

Beyond DLP, simple egress filtering at the firewall limits what can leave at all:

- **Allow only required outbound traffic**; by default, internal hosts should not be able to reach arbitrary internet destinations on arbitrary ports.
- **Block spoofed source addresses** — outbound packets must carry internal source addresses, which also stops the network being used in reflection attacks (see [[Denial-of-Service Attacks]]).
- **Force outbound web traffic through a proxy** and DNS through internal resolvers, where it can be logged and filtered (see [[Firewalls and Proxies]] and [[DNS and DNS Attacks]]).
- Watch for **beaconing** — regular, small outbound connections to the same destination, typical of command and control.

## Key Points

- **Egress monitoring watches what leaves** — exfiltration and command-and-control are the last chances to stop an attack.
- **DLP finds sensitive data by content or by label, and depends on classification being done first.**
- **Steganography hides data in ordinary files; watermarks let DLP recognize documents that must not leave.**
- **Encryption blinds network DLP** — use TLS inspection, endpoint DLP, and traffic analysis.
- **Egress filtering: allow only required outbound traffic and block spoofed source addresses.**
