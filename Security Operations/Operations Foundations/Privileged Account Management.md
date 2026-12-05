Privileged accounts — administrators, root, service accounts, database owners, security tooling — can bypass the controls that constrain everyone else. They are the accounts an attacker actually wants, and the accounts whose misuse ordinary access reviews are least likely to catch. Managing them is a distinct discipline, not just least privilege applied harder (see [[Authorization Mechanisms]]).

## Why They Are Treated Separately

- **They can erase their own tracks.** A privileged user can alter or delete the logs that would show what they did, which breaks the accountability in [[AAA Framework]] unless logs go somewhere they cannot reach (see [[Log Review]]).
- **They are shared by default.** Built-in accounts like `root` or `Administrator` are generic, so an action traces to the account, not a person.
- **Privilege creep concentrates here.** Admins accumulate access across systems over years, and nobody wants to be the one who breaks production by removing it (see [[Identity and Access Provisioning Lifecycle]]).

## Controls

- **Inventory and ownership.** Every privileged account has a named owner. Unowned admin accounts are the ones left behind after someone leaves.
- **Separate admin identities.** Administrators hold a normal account for daily work and a distinct privileged account used only for administrative tasks, so routine email and browsing never run with elevated rights.
- **Just-in-time elevation.** Privilege is granted for a bounded window on request and automatically revoked, rather than held permanently. The standing attack surface shrinks to near zero between tasks.
- **Credential vaulting.** Shared and service account passwords live in a vault that checks them out per use, rotates them afterward, and records who had them — restoring individual accountability for a shared account.
- **Enhanced monitoring.** Privileged sessions are logged in more detail than ordinary ones, often recorded in full, and reviewed rather than merely retained.
- **Separation of duties applied to administration.** The person who grants privileged access is not the person who reviews the access logs (see [[Organizational Roles and Responsibilities]]).
- **Frequent recertification.** Privileged access is reviewed on a shorter cycle than standard access, and revoked on role change rather than only on termination.

## Service and Machine Accounts

Non-human accounts are the easiest privileged accounts to forget: they have no manager, rarely expire, often hold passwords that never change because something would break, and are frequently over-privileged because the quickest path to making an integration work is to grant it everything. They need the same ownership, scoping, and rotation as human accounts (see [[Device and Service Authentication]] and [[Credential and Session Management]]).

## Key Points

- Privileged accounts need **separate admin identities**, **just-in-time elevation**, **vaulted shared credentials**, and **deeper logging to a system the admin cannot alter**.
- A shared account only supports accountability if checkout is recorded per person.
- **Service accounts are privileged accounts** — ownerless, non-expiring, over-scoped ones are a standing risk.
