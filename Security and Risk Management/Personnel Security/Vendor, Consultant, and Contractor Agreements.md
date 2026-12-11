Third parties who perform work alongside or inside the organization — vendors providing services, consultants on time-bound engagements, contractors filling skill gaps — are people-shaped extensions of the workforce. They get access, handle data, and can cause the same kinds of incidents as employees, but they sit outside the standard HR lifecycle. This note covers the personnel angle: agreements, access, and offboarding. Hardware/software supply risk and multiparty risk: [[Supply Chain Risk Management]].

## Why Treat Them Separately

- **No direct employment relationship** — HR controls (background checks, training, reviews) must be negotiated into the contract.
- **Divided loyalty** — a contractor's primary obligation is to their own employer.
- **Broad, time-bound access** — end dates slip, leaving stale privileged access.
- **Reduced visibility** — third-party staff may not appear in the HRIS, so lifecycle tracking is harder.

## Agreements

| Agreement | Binding? | Purpose |
|---|---|---|
| **MSA** (Master Services Agreement) | Yes | Umbrella contract for the overall relationship: security obligations, liability, IP ownership |
| **SoW** (Statement of Work) | Yes | One specific engagement under the MSA: scope, deliverables, duration, personnel |
| **SLA** (Service Level Agreement) | Yes | Expected service levels, uptime, and security requirements |
| **NDA** (Non-Disclosure Agreement) | Yes | Protects confidential information shared with the vendor; signed by the entity and often by individual contractors (scope variants in [[Employment Agreements and Policies]]) |
| **MOU** (Memorandum of Understanding) | No | Documents shared intent and expectations |
| **ISA** (Interconnection Security Agreement) | Yes | Security requirements for systems that directly interconnect |
| **BPA** (Business Partnership Agreement) | Yes | Formal terms of a partnership, may include security obligations |

Clauses to look for: **background check** (vendor screens its personnel to a defined standard), **right to audit** (client can verify controls and personnel practices), **data handling and breach notification** (how data is handled and how fast the client is told).

## Access Controls

- **Time-bound accounts** — accounts provisioned with an automatic expiry tied to the engagement end date. Manual revocation alone is unreliable.
- **Least privilege, tightly scoped** — access only to systems and data needed for the specific engagement, not the contractor's full role at their employer.
- **Separate identity** — contractors typically get a distinct account naming convention (e.g., `c-jdoe`) so they're visible in logs and access reviews.
- **No shared credentials** — each contractor has their own account; "the contractor account" used by a rotating team is unauditable.
- **MFA and session monitoring** — privileged third-party access is a known target; additional controls are warranted.

## Lifecycle Differences

- **Onboarding** — contractor signs NDA and AUP equivalents, completes any required training, receives time-bound access. Often compressed into hours rather than days.
- **Ongoing** — periodic access reviews verify the contractor is still on the engagement and still needs the access they have. Stale contractor access is one of the most common audit findings.
- **Offboarding** — engagement end triggers automated account disablement. Devices and credentials returned. The vendor's HR offboarding (the contractor leaving their employer) should also trigger client-side revocation, but rarely does without explicit contractual obligation.

## Vendor Management System (VMS)

Centralized system of record for third-party relationships, replacing scattered spreadsheets and inboxes:

- **Contract repository** — MSAs, SoWs, NDAs, insurance certificates, audit reports, with expiry tracking
- **Onboarding workflow** — background checks, training, and access requests as a checklist tied to the engagement
- **IAM integration** — contractor accounts inherit the engagement end date automatically
- **Performance and risk tracking** — SLA adherence, incidents, audit findings, renewals
- **Offboarding triggers** — engagement closure or contract expiry starts access removal and asset return

The value is visibility and uniform control: without one, each department manages third-party risk differently and nobody knows how many contractors are active.
