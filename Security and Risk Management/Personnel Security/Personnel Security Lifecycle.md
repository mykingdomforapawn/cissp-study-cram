People are the largest and least patchable attack surface. The personnel security lifecycle is the set of HR-driven controls governing someone's relationship with the organization from before hire to after departure. See [[AAA Framework]], [[Organizational Roles and Responsibilities]].

```text
   Pre-employment           Employment              Termination
   ─────────────────        ─────────────────       ─────────────────
   Job description     →    Onboarding         →   Offboarding
   Screening                Oversight              Exit procedure
                            (rotation, SoD,
                             mandatory vacation)
```

## Pre-employment

- **Job description and responsibilities** — define duties, data touched, privileges needed, sensitivity level, and required clearance *before* posting. Drives screening depth and later access provisioning, and is the foundation of **least privilege** and **separation of duties**; without it access drifts and accountability blurs.
- **Pre-employment screening** — verify identity and surface disqualifying history before granting access: background, reference, criminal record, credit history (finance roles), education and certification, employment history. Depth scales with role sensitivity (a credit check matters for treasury, not for a graphic designer).

## Onboarding

- **Employment agreement signing** — NDA, AUP, code of conduct, and role-specific agreements (NCA, conflict-of-interest disclosure) are signed *before* any access is granted. Agreement types and NDA variants: [[Employment Agreements and Policies]].
- **Identity provisioning and initial access** — account created under least privilege from the team's role template (not a copy of the manager's permissions), badge issued, initial awareness training ([[Security Awareness, Training, and Education]]). First login only after agreements are signed.

## Employment (Oversight)

Ongoing controls that detect misuse, deter fraud, and limit the damage any one person can do.

- **Periodic role and access review** — catches drift between what a role requires today and the access still held (accumulated from transfers, absorbed work, side projects). Without it least privilege erodes silently and offboarding misses unrecorded entitlements. Example: a developer who left the payments team still has its production database access.
- **Separation of duties, two-person control, job rotation, mandatory vacation** — defined in [[Organizational Roles and Responsibilities]].
- **Performance and behavior monitoring** — regular reviews and supervisor escalations, plus analytics: **UBA** baselines user accounts and flags deviations; **UEBA** extends this to service accounts, devices, and applications (see [[Security Monitoring and SIEM]]).

## Termination / Offboarding

- **Exit procedure** — disable accounts (not just change the password), collect badge and devices, hold an exit interview, and remind the employee in writing that the NDA and other agreements survive termination.
- **Friendly vs. unfriendly termination**
	* **Friendly** (resignation, retirement): standard offboarding over a notice period; access normally kept until the last day.
	* **Unfriendly** (firing, layoff, suspected misconduct): immediate access revocation, escorted exit, no system access during any remaining notice. Sabotage and exfiltration risk is highest here, so speed matters more than ceremony: disable accounts *before* the termination meeting, not after.
