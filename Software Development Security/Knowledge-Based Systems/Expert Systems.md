A **knowledge-based system** captures human expertise and uses it to reason about problems or support decisions. The earliest and clearest form is the **expert system**, which emulates how a specialist (a doctor diagnosing, a technician troubleshooting) reaches a conclusion. Modern machine learning is the other major branch (see [[Machine Learning and Neural Networks]]).

## Components

An expert system has two core parts:

- **Knowledge base** — the expert's knowledge, written as **if-then rules** (and facts). The quality of the system depends entirely on this content.
- **Inference engine** — the reasoning component that applies the rules to the facts of a case to reach a conclusion.

A person called a **knowledge engineer** interviews the human experts and encodes their knowledge into rules. The system works with a **user interface** through which the user enters the facts and receives a recommendation and, ideally, an explanation of how it was reached.

## Reasoning Methods

- **Forward chaining** — starts from the **known facts** and applies rules to derive new facts until a conclusion appears. Data-driven; suits monitoring and diagnosis ("what do these symptoms mean?").
- **Backward chaining** — starts from a **goal or hypothesis** and works backward, looking for the facts that would prove it. Goal-driven; suits checking a specific conclusion ("could this be condition X?").

**Fuzzy logic** lets a rule work with degrees of truth rather than strict true or false (a temperature is "somewhat hot"), which fits imprecise real-world inputs.

## Strengths and Limits

- **Strengths:** captures scarce expertise, answers consistently, works without fatigue, and provides an **explanation** of its reasoning that can be audited.
- **Limits:** only as good as the rules it was given; it **does not learn** by itself, so it needs updating by people; and it cannot handle cases outside its rules. A flawed or biased rule produces flawed results at scale.

Security uses include rule-based detection in intrusion detection systems and automated response playbooks (see [[Intrusion Detection and Prevention Systems]] and [[Security Orchestration and Automation]]).

## Key Points

- **Expert system = knowledge base (rules) + inference engine.**
- **Forward chaining goes from facts to a conclusion; backward chaining goes from a goal to the supporting facts.**
- **It does not learn on its own**, unlike machine learning.
- **Its quality is the quality of its rules.**
