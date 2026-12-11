Media — tapes, disks, USB drives, optical discs, and printed output — is the one place where sensitive data physically leaves the controlled environment. It carries the classification of the most sensitive data ever written to it, and keeps it until the media is sanitized or destroyed (see [[Information and Asset Handling Requirements]]).

## The Media Life Cycle

1. **Acquisition** — media enters the inventory and gets an owner and a record (see [[Asset Inventory and Ownership]]).
2. **Labeling** — marked with the highest classification it holds (see [[Information and Asset Handling Requirements]]). Unlabeled media is treated as sensitive, not as public.
3. **Storage** — in a secured, access-controlled location, environmentally suited to the medium (temperature, humidity, magnetic fields); facility design is in [[Secure Areas]]. Off-site copies need the same protection as on-site ones.
4. **Use and tracking** — a librarian or custodian logs check-out and check-in, so possession is always attributable and absence is noticed. Reusable media returned is sanitized, not hashed, since the goal is to remove its content rather than preserve it.
5. **Maintenance** — periodic verification that the media is still readable, and migration before the format or the drive to read it disappears.
6. **Retirement** — sanitization matched to classification, or destruction when the medium must not survive. Methods and the degaussing limits are in [[Information and Asset Handling Requirements]].

## Media-Specific Risks

- **USB flash drives** — small, cheap, high capacity, and trivially lost. They are the classic exfiltration channel and a malware entry path (dropped devices in car parks). Controls: endpoint DLP, port blocking or allowlisting by device ID, mandatory encryption, and a policy that only organization-issued media may be connected.
- **Tape** — still common for backup because of capacity and cost. The risk is concentration: one tape may hold everything. Encrypt tapes before they leave the building, track them through the off-site courier chain, and test restores, since an unverified backup is an assumption.
- **Printed output** — needs secure print release, clean-desk rules, and cross-cut shredding.
- **Mobile devices** — effectively removable media with a radio attached. Full-device encryption and remote wipe are the baseline (see [[Mobile Device Security Features]]).

## Key Points

- Media inherits the **highest classification ever stored on it**, and keeps it until sanitized.
- The custodian/librarian model gives **accountable possession**: logged check-out, check-in, and periodic inventory.
- **Retirement method follows classification** (see [[Information and Asset Handling Requirements]]).
- Removable media is the **most common deliberate exfiltration path** and a standard malware entry point.
