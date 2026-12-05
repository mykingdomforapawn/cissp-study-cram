You cannot protect, patch, or decommission what you do not know you have. Inventory is the operational foundation under classification ([[Identifying and Classifying Assets]]), vulnerability management ([[Vulnerability Management Workflow]]), and configuration management ([[Configuration Management]]).

## Ownership

Every asset has a named **owner** who is accountable for its classification, its protection requirements, and the decision to retire it, and a **custodian** who operates it day to day (see [[Organizational Roles and Responsibilities]] and [[Data Roles]]). Ownership that lands on "IT" in general is ownership by nobody: it is the gap where unpatched, unmonitored, and unbudgeted systems live.

## Hardware Inventory

- **Tagging and records** — asset tags tied to a record holding owner, location, classification, and lifecycle state. The record is what makes loss detectable.
- **Portable devices** — laptops, phones, and removable media are the hardest to track and the most likely to walk out. Check-in/check-out procedures and periodic verification apply (see [[Media Management]] and [[Mobile Device Deployment]]).
- **Lifecycle** — acquisition, deployment, maintenance, and disposal. Disposal must include sanitization before the hardware leaves organizational control (see [[Information and Asset Handling Requirements]]).
- **Discovery** — automated network discovery finds what the manual record missed. Devices known to the network but not to the inventory are the interesting findings.

## Software Inventory

- **License compliance** — a legal and financial exposure, not just an operations detail. Over-deployment invites audit penalties; under-use wastes budget.
- **Unauthorized and shadow IT** — software and cloud services bought or installed outside the process carry unassessed risk and are invisible to patching. Application allowlisting and discovery both help.
- **Patch scope** — the software inventory defines what the patch program is responsible for. Anything missing from it is unpatched by default (see [[Patch Management]]).
- **End-of-life tracking** — software past vendor support will not receive fixes, which converts a patchable issue into permanent risk (see [[Legacy Risk]]).

## Intangible Assets

Assets that have value but no physical form, and whose protection is largely legal rather than technical:

- **Patents** — protect an invention for a limited term in exchange for public disclosure.
- **Trademarks** — protect names, logos, and brand identity.
- **Copyrights** — protect expression: source code, documentation, media.
- **Trade secrets** — protect value through secrecy itself, with no registration and no expiry, but no protection at all once disclosed. This is the one where security controls are the protection mechanism.

See [[Laws]] for the legal detail. Intangible assets belong in the inventory because they need owners, valuation, and protection decisions like anything else.

## Key Points

- Inventory precedes every other control — **unknown assets are unmanaged assets**.
- Every asset needs a **named owner**, not a department.
- **Software inventory drives patch scope**; shadow IT is unpatched by definition.
- **Trade secrets lose all protection on disclosure**, unlike patents, trademarks, and copyrights, which are registered and time-bounded.
