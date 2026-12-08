An **application programming interface (API)** is a defined way for one piece of software to request services or data from another. APIs are how modern applications, mobile apps, cloud services, and microservices talk to each other (see [[Microservices, IaC, and Immutable Architecture]]). Each API is a **doorway into data and functions**, usually exposed to a network, so it needs the same security as any other entry point.

## Common Styles

| Style | Character |
|---|---|
| **REST** | Uses ordinary web requests (GET, POST, PUT, DELETE) against resources, is **stateless**, and usually carries **JSON**. Lightweight and dominant for web and mobile |
| **SOAP** | A stricter protocol with **XML** messages and a formal contract, with built-in security standards (WS-Security). Heavier, common in older enterprise integrations |

Both belong to the web services family that grew out of service-oriented architecture and distributed objects (see [[Object-Oriented Programming]]).

## Why APIs Are a Risk

- They expose **application logic and data directly**, bypassing the user interface that may have held the controls.
- They are designed for programs, so they are easy to **automate attacks against**: scraping, brute force, abuse at scale.
- They are often **undocumented or forgotten**: old versions and unlisted "shadow" endpoints stay reachable without anyone defending them.
- They tend to return **more data than the caller needs**, leaving filtering to the client.
- A weakness in one widely called API affects every application that uses it.

## Securing APIs

- **Authenticate every call** — API keys identify an application but are weak on their own; use stronger mechanisms such as **OAuth 2.0 tokens** (see [[Federated Identity Management]]). Service-to-service calls use mutual TLS or workload identities (see [[Device and Service Authentication]]).
- **Authorize each request** at the object level — checking that the caller may access *this specific record*, not merely that they are logged in. Missing this check (broken object-level authorization) is the most common API flaw.
- **Encrypt in transit** with TLS.
- **Validate all input**, including structure and size, and return only the data needed (see [[Software Assurance and Failure Handling]]).
- **Rate limiting and throttling** to blunt abuse and denial of service.
- **An API gateway** as a single enforcement point for authentication, rate limits, and logging.
- **Inventory and retire** old versions, and keep a list of every exposed endpoint.
- **Log and monitor** API activity (see [[Security Monitoring and SIEM]]).
- **Test APIs specifically** — interface testing and fuzzing (see [[Interface, Misuse Case, and Coverage Testing]]).

## Key Points

- **An API is a programmatic doorway** and needs authentication, authorization, encryption, validation, and monitoring.
- **REST is lightweight, JSON, stateless; SOAP is XML with built-in security standards.**
- **Check authorization per object**, not just per login.
- **Keep an inventory** so forgotten API versions are not left open.
