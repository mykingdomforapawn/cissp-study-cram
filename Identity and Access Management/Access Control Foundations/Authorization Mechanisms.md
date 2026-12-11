Authentication establishes **who** a subject is; authorization decides **what** that subject may do. This note covers the vocabulary and the mechanisms that implement the decision — the models that choose *who sets the rules* are in [[Access Control Models]].

## Permissions, Rights, and Privileges

The three words are used loosely in practice, but the distinction is precise:

| Term | Means | Example |
|---|---|---|
| **Permission** | Access granted to an **object** — what a subject may do to a resource | Read and write on a file, select on a database table |
| **Right** | The ability to take an **action on the system** itself, independent of any one object | Change the system time, install a driver, shut down the server |
| **Privilege** | The **combination** of permissions and rights a subject holds | An administrator's full set of file permissions plus system rights |

**Permissions are about objects, rights are about actions, privileges are the sum of both.** A user can hold wide permissions and almost no rights (a data analyst reading every report but unable to change a setting), or the reverse.

## Authorization Mechanisms

These are the building blocks a system uses to arrive at an allow-or-deny decision. Several usually operate together.

- **Implicit deny** — anything not **explicitly** allowed is denied. The default rule at the bottom of every firewall ruleset and ACL. Its value is that a gap in the policy fails closed; a system that defaults to allow grants access nobody ever decided to give. See [[Secure Design Principles]] on secure defaults.
- **Access control matrix** — subjects as rows, objects as columns, allowed operations in the cells. It describes a policy rather than enforcing one. The table and its slices (a column is an **access control list**, a row a **capability list**) are in [[Security Model Fundamentals]].
- **Constrained interface** — the application shows or enables **only the functions the subject may use**: menu items are hidden or greyed out, commands are absent from the shell, fields are read-only. It reduces errors and probing, but it is an interface restriction and **not a substitute for enforcing the permission server-side** — a crafted request bypasses a hidden button.
- **Content-dependent control** — the decision depends on **the data inside the object**. A database view that returns only the rows for the user's own department; an email filter that blocks messages containing card numbers. Expensive, because every access requires inspecting content.
- **Context-dependent control** — the decision depends on the **circumstances of the request**, not its content: time of day, location, device posture, the sequence of prior actions. A payroll clerk allowed to run reports only during business hours from an office workstation. Transaction sequencing (no checkout without a prior add-to-cart) is the same idea.

**Content-dependent asks what is in the object; context-dependent asks what is going on around the request.**

## Principles and Policy

**Need-to-know** and **least privilege** are defined in [[AAA Framework]] (need-to-know is about data, least privilege covers rights and duration); **separation of duties** in [[Organizational Roles and Responsibilities]].

The **security policy** states what the organization requires; models, ACLs, and interfaces implement it. Without it access decisions are ad hoc, and an access review or audit has no stated intent to judge a configuration against (see [[Identity and Access Provisioning Lifecycle]]).
