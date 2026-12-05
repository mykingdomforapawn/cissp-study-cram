Configuration management keeps systems in a known, documented, approved state. Its security value is that **deviation becomes detectable**: if every system should look a certain way, anything that does not is either an error or an intrusion.

## Provisioning

Bringing a system into service in a secure state from the first moment. A system that is built first and hardened afterwards is exposed in between — long enough to be compromised before it is protected. Secure provisioning means the hardened state is the starting state, and the system registers with inventory, patching, logging, and monitoring as part of being built, not as a follow-up ticket (see [[Asset Inventory and Ownership]]).

## Baselining

A **configuration baseline** is the documented, approved configuration of a system: services enabled, accounts present, settings applied, software installed. Two distinctions worth keeping straight:

- A **configuration baseline** is the technical state of a specific system type. A **security control baseline** is the set of controls selected from a framework, then scoped and tailored (see [[Security Baselines]]). The control baseline says *what must be true*; the configuration baseline is *how it is set on this platform*.
- The baseline is also the **reference point for change**: every approved change updates the baseline, so the documented state and the real state stay aligned.

Baselines are usually derived from published hardening guidance (vendor guides, CIS Benchmarks, DISA STIGs) and then adjusted to the organization's needs.

## Images and Golden Masters

A **master image** captures an entire hardened, configured system so it can be deployed repeatedly and identically.

- **Benefits** — consistency across hundreds of systems, fast deployment and rebuild, much simpler verification (one image audited rather than every host), and quick recovery since reimaging is a known-good restore.
- **Trade-offs** — the image is a single point of failure: a flaw or a backdoor in it propagates everywhere. Images also go stale, so a newly deployed system can be months behind on patches the moment it comes up; images need their own maintenance cycle, and deployment must be followed by patching.

## Automation

- **Infrastructure as code** — configuration expressed as version-controlled definitions and applied by tooling, so the configuration is reviewable, diffable, and reproducible (see [[Microservices, IaC, and Immutable Architecture]]).
- **Continuous enforcement** — tooling reapplies the baseline on a schedule, so manual changes are reverted rather than merely noticed.
- **Immutable infrastructure** — systems are never modified in place; a change means deploying a replacement built from a new image, which eliminates drift by construction.
- Automation is also what makes **elastic** environments safe: capacity that appears on its own must be hardened and monitored on its own (see [[Cloud Service and Deployment Models]]).

## Configuration Drift

The gradual divergence of real systems from their documented baseline, caused by emergency fixes, manual tuning, and undocumented changes. Drift erodes the ability to detect intrusions (everything looks a bit unusual), breaks the assumption that testing one system represents the rest, and makes rebuilding a failed system unreliable. The responses are detection (periodic compliance scanning against the baseline, see [[Vulnerability Management Workflow]]), enforcement, and change management.

## Key Points

- **Provision secure, don't harden later** — the gap is the exposure.
- **Configuration baseline** = approved technical state of a system; **control baseline** = scoped and tailored framework controls.
- **Images give consistency and fast recovery** but propagate flaws and go stale — patch after deployment.
- **Drift is the core problem** configuration management exists to prevent; detect it by scanning against the baseline.
