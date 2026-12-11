Logs are the raw material of **accountability** (see [[AAA Framework]]), but **a log nobody reviews provides no detective control**, only evidence after the fact. Log protection, clock synchronization, retention, and NIST SP 800-92 are in [[Logging and Log Management]]; SIEM tooling is in [[Security Monitoring and SIEM]]. This note covers the review process.

## What Log Review Is For

Detecting incidents that preventive controls missed, reconstructing events after the fact, verifying that controls operate (evidence for [[Security Testing, Assessment, and Audit]]), and demonstrating compliance where review is mandated (see [[Compliance]]). Logs must record failures as well as successes, or an attack in progress is missed.

## Doing the Review

The volume problem is the central difficulty: no organization can read everything it logs.

- **Automated analysis first.** A SIEM handles the volume; humans handle the judgement.
- **Sampling** reviews a representative subset when full review is impractical. It is a reasonable assurance measure, but it is **statistical, so it will miss individual events** and cannot be relied on to catch a targeted attack.
- **Clipping levels** suppress routine noise by setting a threshold below which activity is not reported — a handful of failed logins is normal, thirty in a minute is not. The threshold is the trade-off: set too high, real attacks hide beneath it; set too low, analysts drown and begin ignoring alerts.
- **Prioritize by sensitivity.** Privileged account activity, authentication failures, configuration and policy changes, and access to classified data warrant closer and more frequent review than routine traffic.

**Reviewing privileged user activity is a specific control requirement**, because administrators hold the access that other controls cannot restrain — their actions are governed by monitoring rather than prevention.
