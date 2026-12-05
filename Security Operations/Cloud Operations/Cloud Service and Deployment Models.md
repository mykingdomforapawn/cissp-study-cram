Moving a service to the cloud moves the work, not the accountability. The service model determines **how much of the stack the provider operates**, and therefore how much of the security responsibility is theirs; the deployment model determines **who else shares the infrastructure**. Accountability for the organization's own data never transfers (see the shared responsibility section of [[Organizational Roles and Responsibilities]]).

## Service Models

| Model | Provider operates | Customer secures | Typical example |
|---|---|---|---|
| **IaaS** | Facilities, hardware, network, hypervisor | OS, patching, applications, data, access | Virtual machines, block storage |
| **PaaS** | All of the above plus OS and runtime | Application code, configuration, data, access | Managed database, app runtime |
| **SaaS** | The entire stack including the application | Data, user accounts and permissions, configuration | Email, CRM, collaboration suites |

The gradient is the point: **IaaS → PaaS → SaaS shifts work to the provider and control away from the customer**. In every model the customer keeps responsibility for its **data, identities, and the configuration choices it makes** — and most real cloud breaches come from customer-side misconfiguration, not provider failure.

Related acronyms follow the same logic: anything-as-a-service (XaaS), security-as-a-service (SECaaS, e.g. outsourced monitoring), and managed security service providers (MSSPs) all outsource operation while leaving accountability behind.

## Deployment Models

- **Public** — provider-owned infrastructure shared by unrelated tenants. Cheapest and most elastic; the trade-off is multitenancy (isolation depends on the provider) and limited visibility for audit.
- **Private** — infrastructure dedicated to one organization, on-premises or hosted. Most control and the easiest path for strict regulatory requirements; highest cost and the elasticity benefit largely disappears.
- **Community** — shared by several organizations with common requirements (a sector, a regulator, a government tier). Costs and compliance effort are shared among parties with aligned needs.
- **Hybrid** — a composition of two or more, usually private for regulated or sensitive workloads and public for burst capacity. The hard part is the boundary: data flow between the parts, consistent identity, and consistent policy across environments.

## Scalability and Elasticity

- **Scalability** — the ability to handle growth by adding capacity. *Vertical* scaling makes an instance bigger (simple, bounded, usually needs a restart); *horizontal* scaling adds more instances (unbounded in practice, requires stateless design and load balancing, see [[Load Balancing and Quality of Service]]).
- **Elasticity** — capacity that expands **and contracts automatically** with demand, in both directions. Scalability is a capability; elasticity is an automatic behaviour.
- Security consequences: capacity that appears automatically must also be **secured automatically**, so new instances come from a hardened image and register with monitoring themselves (see [[Configuration Management]]). Elasticity is also an availability control — it absorbs load spikes, including some denial-of-service traffic — and a cost risk, since an attacker can inflate the bill.

## Serverless

Code runs in functions the provider schedules on demand; there is no server for the customer to patch, harden, or even see.

- **Removes**: OS patching, instance hardening, capacity planning, idle-cost exposure.
- **Keeps**: application code vulnerabilities, dependency risk, secrets handling, and above all the **permissions granted to each function** — an over-privileged function is the main serverless failure mode.
- **Adds**: heavy reliance on provider controls and logging, difficult forensics (nothing persists after execution), and strong vendor lock-in.

## Key Points

- **IaaS → PaaS → SaaS**: provider responsibility rises, customer control falls; the customer always keeps **data, identity, and configuration**.
- **Accountability cannot be outsourced**, only the work.
- **Public/private/community/hybrid** is about who shares the infrastructure, not about what the provider operates.
- **Scalability = can grow; elasticity = grows and shrinks automatically** with demand.
- Serverless removes the server, not the **application security and function permissions**.
