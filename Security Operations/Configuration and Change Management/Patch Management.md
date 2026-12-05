Patch management is the operational routine of getting vendor fixes onto systems in a controlled way. It is **one remediation path within vulnerability management**, not a substitute for it: vulnerability management finds and prioritizes weaknesses of every kind, while patch management handles those a vendor has supplied a fix for (see [[Vulnerability Management Workflow]]).

## What Has to Be in Scope

The scope is everything in the asset inventory, not just the obvious servers (see [[Asset Inventory and Ownership]]):

- Servers and workstations, operating systems and applications alike
- **Network and security devices** — routers, switches, firewalls, VPN concentrators. Internet-facing and frequently forgotten.
- **Mobile devices** (see [[Mobile Device Deployment]]) and remote or rarely connected laptops, which miss scheduled deployment windows
- **Hypervisors and container images** — patching a container means rebuilding the image, not updating the running container (see [[Containerization]])
- **Embedded, IoT, and OT/ICS devices**, where patching may be rare, vendor-gated, or operationally impossible (see [[Industrial Control Systems]] and [[Embedded and Cyber-Physical Systems]])
- **Firmware and BIOS/UEFI** (see [[Firmware]])
- Cloud services, limited to the layers the customer actually operates (see [[Cloud Service and Deployment Models]])

Anything outside the inventory is unpatched by default. That is why inventory completeness is a patching control.

## The Cycle

1. **Monitor** — track vendor advisories, feeds, and vulnerability notifications for the deployed software.
2. **Evaluate** — does this apply to us, what does it affect, how severe is it, is it being exploited? Severity ratings ([[Describing Vulnerabilities|CVSS]]) inform priority but do not set it alone — exposure and asset criticality do.
3. **Test** — apply in a test environment matching production. Patches break things; an untested patch can cause the very outage it was meant to prevent.
4. **Approve** — through change management, with a back-out plan (see [[Change Management]]).
5. **Deploy** — in prioritized waves: critical and internet-facing first, pilot group before the fleet.
6. **Verify** — confirm the patch is actually installed and effective, by scanning rather than by trusting the deployment tool's report. The common failure is a patch that is reported as applied but needs a reboot that never happened.
7. **Document** — record the state, and feed exceptions back into risk management.

## When Patching Isn't Possible

Legacy systems, vendor-certified medical or industrial equipment, and anything past end of support may have no patch available (see [[Legacy Risk]]). The response is documented, approved, time-bounded **compensating controls** — isolation and segmentation, tighter access control, additional monitoring — plus a formally accepted risk and a plan to replace the system. An undocumented "we'll fix it later" is unmanaged risk, not an exception.

## Key Points

- Patch management is **one remediation option** inside the broader vulnerability management program.
- Scope follows the **asset inventory**; network gear, firmware, mobile, and OT are the commonly missed categories.
- **Test before deploying, verify by scanning after** — a deployment report is not evidence.
- No patch available → **isolate, monitor, compensate, document, and accept the risk formally**.
