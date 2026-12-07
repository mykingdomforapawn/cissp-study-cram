Evidence is anything used to establish a fact in an investigation or proceeding. Its value depends on more than what it shows: it must be **admissible**, **reliable**, and **traceable** from collection to presentation. Poorly handled evidence can be worthless however damning its content.

## Admissible Evidence

To be admitted, evidence must meet three tests:

- **Relevant** — it tends to prove or disprove a fact in dispute
- **Material** — the fact it addresses matters to the case
- **Competent** — it was obtained **legally** and is reliable; evidence gathered unlawfully (for example without a required warrant) can be excluded

Evidence that is relevant and material but obtained improperly, or that cannot be shown to be unaltered, fails on competence.

## Types of Evidence

| Type | What it is | Computer example |
|---|---|---|
| **Real (physical)** | Tangible objects | A seized laptop, drive, or USB stick |
| **Documentary** | Written or recorded content | Logs, emails, business records, printouts |
| **Testimonial** | Statements by witnesses, under oath | An administrator describing what they saw; an **expert witness** giving an opinion |
| **Demonstrative** | Aids that illustrate other evidence | A diagram of the network, a timeline chart |

Other distinctions:
- **Direct evidence** proves a fact by itself (a witness saw it, a recording shows it); **circumstantial evidence** supports an inference.
- **Corroborative evidence** supports other evidence; **conclusive evidence** is beyond dispute.
- Only **expert witnesses** may give opinions; ordinary witnesses are limited to facts they observed.

### Documentary Evidence Rules

- **Best evidence rule** — the **original** is preferred over a copy. For digital data, courts generally accept a copy that accurately reflects the original, which is why a verified forensic image is acceptable.
- **Parol evidence rule** — when a contract is written, it is presumed to hold the whole agreement; oral or side statements cannot be used to contradict it.
- **Hearsay** — a statement made outside the court, offered to prove its truth, is generally inadmissible because the speaker cannot be cross-examined. **Business records** (including logs) are a standard exception, provided they were made routinely, at or near the time of the events, by someone with knowledge, as part of normal operations. This is why logs must be generated and kept as a **routine** process (see [[Logging and Log Management]]).

## Chain of Custody

The **chain of custody** is the documented record of who held the evidence, when, where, and why, from collection to court. It shows that the evidence is the same as what was collected and has not been altered.

A record typically captures:
- What the item is, with a unique identifier and tag
- Who collected it, and when and where it was found
- Every transfer: who handed it over, who received it, and when
- How it was stored, and who had access

Each person who touches the evidence appears in the chain, and every gap is a point the other side can attack. Evidence is stored in a **secured, access-controlled location**, and digital evidence is protected by **hashes** taken at collection and re-checked later (see [[Digital Forensics]]).

## Key Points

- **Admissible = relevant, material, competent** (legally obtained).
- **Four types: real, documentary, testimonial, demonstrative.**
- **Best evidence** wants the original; accurate digital copies are generally accepted.
- **Hearsay** is excluded unless an exception applies; **routine business records** qualify.
- **Chain of custody** documents every hand-off; a gap weakens the evidence.
