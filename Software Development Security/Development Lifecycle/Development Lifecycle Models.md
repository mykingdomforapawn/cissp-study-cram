A **lifecycle model** arranges the SDLC phases into a working method: in what order, how often they repeat, and how much change is tolerated. No model is best; each fits a kind of project. The question is how well a model handles **changing requirements** and **risk**, and how security work is fitted in.

## Waterfall

Phases run **in sequence**, each finishing before the next starts: requirements, design, implementation, testing, operations.

- **Strengths:** clear milestones, thorough documentation, and a predictable plan. Suits stable, well-understood requirements.
- **Weakness:** testing comes late, so flaws and misunderstood requirements are found when they are most expensive. Changing requirements is hard.
- The classic model has **seven stages**: system requirements, software requirements, preliminary design, detailed design, code and debug, testing, and operations and maintenance.
- **Iterative (modified) waterfall** adds a **feedback loop that allows a step back to the previous phase** to correct defects found in the following one. **Sashimi** allows phases to overlap.

## Spiral

Development proceeds in **repeated loops**, each producing a more complete prototype. Every loop passes through four activities: **set objectives, evaluate and reduce risk, develop and test, plan the next iteration**.

- **Strength:** it is **risk-driven**; risks are identified and addressed every iteration, which makes it suitable for large, expensive, or uncertain projects.
- **Weakness:** needs real risk-analysis skill, and the project can drift without a firm endpoint.

## Prototyping and RAD

**Prototyping** builds a working sample early so users can react to something real. A **throwaway** prototype is discarded once requirements are understood; an **evolutionary** prototype is refined into the final product. **Rapid application development (RAD)** compresses planning in favour of fast prototype iterations with heavy user involvement. The risk is that a prototype becomes production code without its security and quality having been designed.

## Agile

Agile favours **short iterations** that deliver working software and adapt to change. The Agile Manifesto values:

- **Individuals and interactions** over processes and tools
- **Working software** over comprehensive documentation
- **Customer collaboration** over contract negotiation
- **Responding to change** over following a plan

Its twelve principles include: satisfy the customer through **early and continuous delivery** (the highest priority), welcome changing requirements, deliver working software frequently, have **businesspeople and developers work together daily**, maintain a sustainable pace, pay continuous attention to **technical excellence**, and keep things simple. **Security is not named as a priority over the others**, which is why it must be added deliberately.

Common Agile methods:

- **Scrum** — work in fixed **sprints** (typically weeks) with a **product owner** (sets priorities), a **scrum master** (removes obstacles), and a short daily stand-up.
- **Kanban** — visualize work on a board and limit work in progress.
- **Extreme Programming (XP)** — pair programming, test-first development, and continuous integration.

Security risk with Agile: **security tasks get dropped as the team chases working features**, and documentation is thin. The fix is to build security into the process — security stories and acceptance criteria, automated testing in the pipeline, and a security champion in the team (see [[DevOps and DevSecOps]] and [[Organizational Roles and Responsibilities]]).

## Scaled Agile Framework (SAFe)

**SAFe** applies Agile across **large organizations** with many teams. It coordinates teams working toward shared goals through planning cycles and aligned release schedules, and adds portfolio-level governance that a single Scrum team does not need. Its purpose is to keep Agile's speed while providing the coordination, compliance, and oversight that large enterprises require.

## Project Scheduling Tools

- **Gantt chart** — a bar chart of tasks against a timeline, showing start, duration, and **dependencies**. It shows what is scheduled when, and who is responsible.
- **PERT (Program Evaluation and Review Technique)** — a network diagram of tasks with a time estimate for each, from an **optimistic, most likely, and pessimistic** estimate (expected time = (optimistic + 4 × most likely + pessimistic) / 6). It reveals the **critical path**, the longest chain of dependent tasks, which sets the minimum project duration. PERT is also used to estimate software size and effort.

## Key Points

- **Waterfall is sequential and plan-driven; spiral is iterative and risk-driven; Agile is iterative and change-tolerant.**
- **Agile's weak point for security is skipped security work** — build it into stories, tests, and the pipeline.
- **SAFe scales Agile to large enterprises** with coordination and governance.
- **Gantt shows the schedule; PERT estimates time and finds the critical path.**
