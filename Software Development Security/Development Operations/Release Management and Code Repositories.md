The point at which code leaves development and becomes what users run is where an organization decides what it trusts. The code itself lives in a repository, and that repository and the release path are both targets.

## Release Control

Release control governs what reaches production and who puts it there (see [[Software Change Management]]):

- **Approval and final testing** — only code that passed testing and acceptance is released, by an authorized person. **Developers do not deploy their own code into production**; separation of duties keeps one person from slipping in unreviewed code.
- **Remove what must not ship** — debug code, test accounts, default credentials, verbose logging, and **maintenance hooks and backdoors** left by developers (see [[Common Architecture Flaws]]).
- **Code signing** — the release is **digitally signed** with the publisher's private key. The user or the operating system verifies the signature, which proves the **origin** (who published it) and **integrity** (it was not altered after signing). It does not prove the code is *safe*, only that it is what the publisher released (see [[Digital Signatures]]). The signing key must be tightly protected; a stolen signing key lets an attacker ship malware that looks trusted.
- **Integrity checks** — publishing a **hash** alongside the download lets a recipient confirm the file is unmodified.
- **Staged rollout** — releasing to a small group first limits the damage of a faulty release (see [[Change Management]]).

## Code Repositories

A **code repository** (Git hosted on GitHub, GitLab, Bitbucket, or an internal server) stores source code and its full history, and lets many developers collaborate through branches and reviews.

**What it provides:** version history and rollback, authorship and accountability, collaboration with **pull requests** where changes are reviewed before merging, and a single source of truth for the build.

**What goes wrong:**

- **Secrets committed to code** — passwords, API keys, tokens, and private keys pushed into the repository, then readable by anyone with access, and **kept forever in the history** even after the file is deleted. Any exposed secret must be treated as compromised and rotated.
- **Public exposure** — a repository accidentally made public leaks source code and anything in it.
- **Excess access** — too many people can modify or merge code, so one stolen account becomes a supply chain attack (see [[Supply Chain Risk Management]]).
- **Unreviewed merges** — code that reaches the main branch without a second pair of eyes.

**Controls:**

- Access control by least privilege and **multi-factor authentication** for every developer account.
- **Branch protection**: no direct commits to the main branch, required reviews, and required passing checks before merge.
- **Secret scanning** before and after commit, and secrets kept in a vault rather than in code (see [[Credential and Session Management]]).
- **Signed commits** so each change is attributable to a verified developer.
- Audit logging of repository activity (see [[Logging and Log Management]]).

The repository and the **build pipeline** together are crown jewels: whoever can change either can change what is shipped (see [[DevOps and DevSecOps]]).

## Key Points

- **Release control: authorized deployer, final testing, nothing left in from development.**
- **Code signing proves origin and integrity, not safety**, and the signing key must be protected.
- **Secrets in repositories persist in history**; rotate them, and keep secrets out of code.
- **Protect the repository and the pipeline** with MFA, least privilege, branch protection, and review.
