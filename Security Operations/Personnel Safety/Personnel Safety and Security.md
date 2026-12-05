Security operations protect people as well as assets, and when the two conflict, people win (see [[Physical Security Management]]). This note covers the three situations where that duty becomes an operational control: **duress**, **travel**, and **emergency management**.

## Duress

Duress is coercion — someone performing an authorized action under threat. The system sees a legitimate user doing a legitimate thing, so normal access control cannot detect it.

- **Duress code / panic code** — an alternate PIN or password that opens the door or disarms the alarm as expected while silently alerting security. The point is that it must look like compliance to the coercer.
- **Duress alarms** — a panic button or foot switch at reception, teller windows, and other exposed positions.
- **Covert signaling** — an agreed phrase on a call ("everything is fine here, Mr. Green") that signals distress to the listener and nothing to anyone else.
- The control only works if the response is **silent**: an alarm the attacker notices endangers the person it was meant to protect.

## Travel Security

Employees travelling, especially internationally, leave the organization's physical and network protections behind.

- **Devices** — carry a clean loaner with the minimum data needed rather than the primary laptop. Full-disk encryption, no sensitive data at rest, and a reimage on return.
- **Border and customs** — devices may legally be searched, copied, or confiscated in many jurisdictions, and refusing a decryption demand can mean denial of entry. Encryption does not guarantee the data stays private.
- **Networks** — hotel, airport, and conference Wi-Fi is hostile territory; assume interception and use a VPN for everything (see [[Virtual Private Networks]] and [[Wireless Attacks]]).
- **Physical exposure** — shoulder surfing on planes and in lounges, unattended devices in hotel rooms and hotel safes, theft of bags in transit. Privacy screens and a cable lock are cheap controls.
- **Personal safety** — pre-travel briefings on local risk, kidnapping and extortion exposure for executives, check-in procedures, and an emergency contact path that works across time zones.
- **Tracking** — knowing where travelling staff are is what makes a response possible, and is also a privacy obligation to manage carefully.

## Emergency Management

The operational side of keeping people safe when something goes wrong.

- **Occupant emergency plan** — evacuation routes, assembly points, roll call including visitors, and floor wardens, practised with drills. Covered in [[Physical Security Management]]; it protects people, while [[BCP vs DRP|BCP/DRP]] restores operations.
- **Emergency communication** — a mass notification path that does not depend on the systems that may be down, plus an out-of-band roster.
- **Training is what makes it work.** Plans people have never rehearsed fail under stress; drills are the control, the document is only the record.

## Key Points

- **Duress codes must appear to succeed** and alert silently — a visible alarm puts the coerced person at greater risk.
- **Travel:** minimal clean devices, expect border search, treat all public networks as hostile, brief staff before departure.
- **Emergency management protects people; continuity planning protects the business** — the two are separate plans with separate goals.
