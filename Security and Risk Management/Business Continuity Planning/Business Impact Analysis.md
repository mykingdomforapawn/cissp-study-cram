The Business Impact Analysis (BIA) is the second element of BCP (see [[BCP vs DRP]]): it identifies critical business functions and quantifies the cost of losing them, which drives every prioritization decision later in the plan. It runs in five stages:

1. **Identifying priorities** — catalog business functions and the assets/processes that support them
2. **Risk identification** — identify the threats that could disrupt each function (see [[Risk Management Concepts]])
3. **Likelihood assessment** — estimate how probable each threat is
4. **Impact analysis** — quantify the consequence if the threat materializes
5. **Resource prioritization** — rank functions/assets by criticality to guide where recovery resources go first

As with general risk assessment, this can be done **quantitatively** (dollar figures — EF, SLE, ALE) or **qualitatively** (relative ratings); see [[Risk Assessment]] for those techniques and formulas in full.

## Continuity Metrics

The priorities stage produces the key time-based metrics that continuity planning is built around:

- **MTD (Maximum Tolerable Downtime)** — the longest a business function can be unavailable before causing unacceptable harm to the organization
- **RTO (Recovery Time Objective)** — the target time to restore a function or system after disruption; must be less than MTD
- **RPO (Recovery Point Objective)** — the maximum acceptable amount of data loss, measured as a point in time (e.g., "last night's backup")

MTD is the business constraint; RTO and RPO are the technical targets set to satisfy it.

## External Dependencies

A critical function usually relies on things the organization does not control: suppliers, cloud and telecom providers, utilities, outsourced processing, and upstream partners. The BIA should map each critical function to these dependencies, because **a function cannot recover faster than the slowest thing it depends on**.

- A provider's recovery time must fit within the function's **MTD**; if it does not, the gap has to be closed with a contract (SLA with recovery commitments), a second supplier, or an in-house fallback.
- Dependencies can be **shared**: several functions relying on one provider is a concentration risk that a single outage turns into many.
- Dependencies reach down the chain to the provider's own suppliers, which is where [[Supply Chain Risk Management]] and [[Vendor, Consultant, and Contractor Agreements]] come in.
