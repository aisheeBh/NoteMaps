# B.9. Vendor support and roadmap assessment for AI tools

Consider a marketing team that signs a twelve-month contract for an AI writing tool because the demonstration was impressive and the presentation described a brand-voice feature as coming soon. Six months later the feature has slipped twice, the model behind the tool has a retirement date, and the support queue answers in several days. The contract is still running, the team's templates depend on behaviour that has already changed, and nobody checked what the vendor had actually promised in writing.

> **Definition — Vendor support:** the commitments a supplier makes to diagnose, fix, advise on and migrate a product that a buyer depends on, together with the channels, timings and remedies that back those commitments.

> **Definition — Product roadmap:** a supplier's statement of intended future capabilities, usually with approximate timing that the supplier may revise.

> **Definition — Model deprecation:** a provider's decision to stop recommending a specific model version, and later to stop serving it.

**Why it matters**

- AI tools can change under the buyer in ways conventional software seldom does, because their behaviour depends on a model the buyer does not control.
- Buying a tool is a bet on the vendor's future as well as its present features.
- A roadmap is a forecast; a contract is a commitment. Most disappointments happen where the two are confused.
- The assessment must test promises, not presentations.

---

## Support Is a Set of Commitments, Not a Help Desk

### What a support commitment contains

- **Scope** — which problems are covered: the application, the integration, the administration of accounts, or the quality of the model's output.
- **Severity levels** — categories of problem, each with its own response target. An outage that stops a team and a question about formatting should not share a queue.
- **Response versus resolution** — a response is an acknowledgement; a resolution is a fix or a workaround. The two are often confused, and only the second protects the business.
- **Remedies** — service credits, escalation rights or termination rights when targets are missed. Without a remedy, a commitment is an aspiration.
- **Exclusions** — third-party components, beta features and output quality are frequently excluded. Each exclusion moves risk back to the buyer.
- **Measurement and reporting** — who measures the breach, from which data, and whether the buyer can see the same data.

> **Key point:** a service level is only as strong as its scope, its remedy and its measurement. Read all four before comparing vendors on the headline numbers.

### Watch out: support for the product is not support for the output

- A vendor can close an incident inside its target while the model's answers have drifted in tone, accuracy or format.
- Many AI-specific failures are gradual and statistical. They do not look like outages, so they may never open a ticket.
- The buyer therefore needs its own monitoring of output quality, using its own test cases that are run again after every change.

### Preview and beta status

- Products described as preview or beta usually carry weaker commitments than generally available products.
- OpenAI's deprecations page, checked on 8 November 2026, states that generally available models receive "at least 6 months" of notice, unless "safety or compliance concerns require a faster timeline". It says that models with "preview" in the name may be retired on "much shorter notice, such as 2 weeks", and advises against using them for business-critical production work unless migration can happen on short notice.
- Rule of thumb: a preview product can support experiments; it should not carry a process that the business cannot pause.

---

## Model Lifecycles and Deprecation

AI tools are usually built on models supplied by someone else. When that supplier retires a model, the tool built on it may change, degrade or stop working. The lifecycle of the underlying model is therefore part of the vendor assessment.

**Figure 1.** Lifecycle stages of a publicly released model, as one API provider defines them.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
stateDiagram-v2
    [*] --> Active
    Active --> Legacy: no further updates
    Legacy --> Deprecated: replacement recommended
    Deprecated --> Retired: retirement date reached
    Retired --> [*]
```

- **Active** — fully supported and recommended.
- **Legacy** — no longer updated; deprecation may follow.
- **Deprecated** — still works but no longer recommended; a replacement and a retirement date are assigned.
- **Retired** — requests fail.

> **Watch out:** Anthropic's documentation states that "deprecated models are likely to be less reliable than active models". Moving early is therefore a quality decision, not only a compliance one.

### Notice terms differ by provider

The two providers below were checked on 8 November 2026. Their terms change, so the figures must be re-checked before any contract is negotiated.

**Table 1.** Stated retirement notice terms, as published on each provider's deprecations page.

| Term | Anthropic (Claude API documentation) | OpenAI (API deprecations page) |
|---|---|---|
| Minimum notice, general or publicly released models | "At least 60 days' notice before model retirement" | "At least 6 months" |
| Notice for preview models | Not stated on the page checked | "Much shorter notice, such as 2 weeks" |
| Stated exceptions | Not stated on the page checked | Faster timelines where "safety or compliance concerns" require |
| Who is told | Customers "with active deployments" | Customers "actively using the model", by email, and the page is updated |

> **Key point:** each figure is a **minimum**. A provider may give more notice, and a buyer that has not started its migration by the minimum date has lost the window, whatever the policy says.

> **Watch out:** the two providers' terms are not directly rankable. They describe different products, timings and exceptions. The useful question is whether the buyer can complete a migration inside the stated minimum, with its own testing.

> **Watch out:** read the right document. Anthropic's post "Commitments on model deprecation and preservation", dated 4 November 2025, commits to "preserving the weights of all publicly released models" for "at minimum, the lifetime of Anthropic as a company". As checked, that post does not state an advance-notice period; the 60-day figure sits on the documentation page. Preserving weights is also not the same as offering access. The documentation says Anthropic "hopes to make past models publicly available again" at some point, which is an aim, not a commitment.

### Channel matters as much as provider

- Anthropic's documentation states that partner-operated platforms "set their own retirement schedules, so a model's lifecycle status and dates can differ".
- A buyer that reaches the same model through a cloud marketplace may face a different retirement date from a buyer that uses the provider's own API.
- The assessment must therefore record the channel as well as the model name.

### Worked example (illustrative): is a migration window long enough?

A team receives a retirement notice on day 0. The provider's minimum is 60 days. The team's plan:

1. **Inventory dependent workflows and users** — 15 days, because the tool's usage logs are incomplete.
2. **Build and test a replacement against the team's evaluation set** — 20 days.
3. **Change control and staff briefing** — 10 days.
4. **Cut over and watch output quality** — 10 days.
5. **Buffer for surprises** — 5 days.

- The plan totals 60 days, exactly the stated minimum, with no margin.
- If the inventory starts on day 10 rather than day 0, the plan finishes on day 70 — after the retirement date.
- **Conclusion:** the window is only as long as its least-controlled step. Start the inventory on receipt of the notice, not when the work is scheduled.

**Figure 2.** Steps in a migration after a retirement notice.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    A["Retirement notice received<br/>(day 0)"]
    B["Inventory every dependent<br/>workflow and user"]
    C["Select and test a replacement<br/>against the evaluation set"]
    D["Change control and<br/>staff briefing"]
    E["Cut over and watch<br/>output quality"]
    F["Old model retired"]
    X["Late start: window<br/>may be missed"]

    A ==> B ==> C ==> D ==> E ==> F
    B -.-> X

    class A core
    class B,C,D,E key
    class F good
    class X caution
```

---

## Roadmap Credibility

### Why a roadmap is not a commitment

- A roadmap describes intent. Its timing is an estimate, and vendors rightly revise estimates as they learn.
- A roadmap becomes an obligation only when a contract says so, with a remedy attached.
- Phrases such as "coming soon", "later this year" or "planned for next quarter" carry no legal weight unless written into the agreement.

### A practical test of roadmap claims

The following test does not measure how likely a feature is. It sorts claims by how much the buyer can rely on them, using the evidence available at the time of assessment.

**Figure 3.** Roadmap items placed by written commitment and delivery evidence.

![Figure 3. Roadmap items placed by written commitment and delivery evidence](fig-B9-roadmap-evidence.svg)

**Figure 4.** Testing a roadmap claim before planning around it.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222

    S["Roadmap item stated<br/>in a presentation"]
    Q1{"Is it written into<br/>the contract?"}
    Q2{"Is there a dated<br/>release or beta?"}
    Q3{"Has the vendor met<br/>earlier dates?"}
    Q4{"Can a reference customer<br/>confirm the capability?"}
    C["Contracted obligation<br/>with a remedy"]
    E["Credible but unproven<br/>re-check at each review"]
    I["Intention only<br/>plan without it"]
    X["Marketing language<br/>do not plan on it"]

    S ==> Q1
    Q1 -- "yes" --> C
    Q1 -- "no" --> Q2
    Q2 -- "no" --> I
    Q2 -- "yes" --> Q3
    Q3 -- "no" --> X
    Q3 -- "yes" --> Q4
    Q4 -- "yes" --> E
    Q4 -- "no" --> I

    class S core
    class Q1,Q2,Q3,Q4 key
    class C good
    class E detail
    class I muted
    class X caution
```

### Signals that a vendor's roadmap is credible

- **Release history** — a changelog with dated entries that match earlier promises.
- **Deprecation record** — how the vendor has handled retirements in the past: notice given, migration help offered, and whether dates were kept.
- **Documentation quality** — features that are documented and versioned are more likely to be real than features that exist only in slides.
- **Pricing history** — sudden changes to plans or limits signal that the product strategy may be shifting.
- **Staffing and product focus** — a product that is repeatedly merged, renamed or moved between teams may be losing priority. Such signals are indirect and should be weighed, not treated as proof.
- **Reference customers** — the buyer should ask a customer already using the capability in production what it does, not what it was promised to do.

> **Watch out:** a roadmap item that depends on another supplier's model, data or platform inherits that supplier's timetable as well as its own.

---

## Vendor Viability and Dependency Chains

### Financial viability

- Private companies rarely publish accounts, so the buyer cannot always judge viability directly.
- Practical proxies include: how the vendor treats data on exit, whether it accepts step-in or exit-assistance clauses, whether it discloses material changes in ownership or control, and whether its pricing and terms have been stable.
- A contract that makes the buyer's data recoverable on termination is a more useful protection than a financial statement the buyer cannot verify.

### Change of ownership

- An acquisition can change support, data handling, pricing and the product roadmap within a short period.
- The contract should give the buyer the right to review, and where necessary exit, after a change of control.

### Fourth-party dependency

- Many AI tools are a product layer built on a model from another provider.
- The buyer therefore depends on **two** lifecycles: the tool vendor's and the model provider's.
- Both must be recorded. A tool vendor that is well supported may still have to migrate when its model provider retires a model.

---

## Exit and Portability

> **Definition — Lock-in:** a condition in which the cost of leaving a supplier, in money, time or lost capability, is high enough to make staying the practical choice.

- Carl Shapiro and Hal Varian, in *Information Rules*, described lock-in through durable, system-specific assets that users accumulate.
- In AI tools the accumulated assets include prompts and templates tuned over months, workflow definitions, integrations, stored conversations, evaluation sets, staff habits and retained fine-tuning data.
- Some of these assets are portable. Others are bound to one product and vanish on exit.

> **Definition — Switching cost:** the expense, in effort, money or disruption, of moving from one supplier to another.

### What to inventory before signing

1. **Data** — export formats, completeness and whether exported data can be re-imported elsewhere.
2. **Configuration** — prompts, templates, policies and workflow definitions held as text the buyer can keep.
3. **Evaluation assets** — test cases and acceptance criteria that would judge a replacement.
4. **Integrations** — the interfaces the tool uses, and whether they follow an open standard.
5. **People** — the skills and habits built around one product.

**Figure 5.** Whether an orderly exit is possible, decided before a contract is signed.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S["Decision to leave a tool"]
    Q1{"Can all data be exported<br/>in a usable format?"}
    Q2{"Can prompts, templates and<br/>workflows be re-created?"}
    Q3{"Is there an evaluation set<br/>to judge a replacement?"}
    Q4{"Has an export been tested<br/>by re-import elsewhere?"}
    G["Orderly exit possible"]
    R["Exit at risk<br/>start remediation now"]

    S ==> Q1
    Q1 -- "yes" --> Q2
    Q1 -- "no" --> R
    Q2 -- "yes" --> Q3
    Q2 -- "no" --> R
    Q3 -- "yes" --> Q4
    Q3 -- "no" --> R
    Q4 -- "yes" --> G
    Q4 -- "no" --> R

    class S core
    class Q1,Q2,Q3,Q4 key
    class G good
    class R caution
```

> **Watch out:** an export that exists but cannot be imported into anything else is a backup, not a portability route.

> **In practice:** rehearse the exit. A buyer that has never exported its configuration and re-imported it does not yet know whether it can leave.

---

## Contract Protections

Contracts cannot create capability, but they can make the vendor's commitments enforceable and make the buyer's exit less costly.

- **Change notification** — advance notice of model changes, retirements, pricing changes and breaking changes to interfaces. The notice period should be at least as long as the vendor's own published minimum, and the buyer should be able to test during the notice period.
- **Data return and deletion** — the format, timing and certification of return, and deletion at the end of the term.
- **Processing instructions** — the EU General Data Protection Regulation requires a processor to act "only on documented instructions from the controller" (Article 28(3)(a)) and to be chosen for "sufficient guarantees" of compliance (Article 28(1)). The contract should spell out the processing, not merely refer to it.
- **Sub-processor and incident notice** — who else handles the data, and how quickly the buyer learns of a breach.
- **Roadmap items as obligations** — written as "the vendor will provide", with a date, a remedy and a right to terminate if the item is materially withdrawn.
- **Exit assistance** — support for migration, and a period in which the service continues after notice of termination.

> **Watch out:** a roadmap promise without a remedy is a sales statement. Ask for the remedy before accepting the promise.

---

## A Practical Assessment Method

1. **Trace dependencies** — record the tool vendor, the model provider, the hosting channel and any other supplier in the chain.
2. **Record support commitments** — scope, severity levels, response and resolution targets, remedies and exclusions, for each supplier.
3. **Record lifecycle terms** — the minimum notice for each model in use, the channel that applies, and the date of the check.
4. **Test roadmap claims** — sort each claim using the test in Figure 4.
5. **Assess viability and ownership signals** — including the contractual rights that would apply on a change of control.
6. **Assess exit cost** — inventory the portable and non-portable assets, and rehearse an export.
7. **Negotiate the protections** — notice, data return, processing instructions, roadmap obligations and exit assistance.
8. **Schedule reviews** — at each renewal, after each published lifecycle change, and whenever a roadmap item is due.

**Table 2.** Illustrative comparison of two vendors on the criteria in this assessment. *Illustrative figures; the vendors are invented.*

| Criterion | Vendor X (illustrative) | Vendor Y (illustrative) |
|---|---|---|
| Support scope | Covers the application and integration; output quality excluded | Covers the application only; administrative help included |
| Lifecycle terms recorded | Minimum notice stated for each model in use; channel recorded | No model-level notice stated in the proposal |
| Roadmap items | Two items written into the order form with dates and remedies | Four items in a presentation, none contracted |
| Exit | Full export tested by re-import | Export offered on request; format not stated |

> **Key point:** the stronger vendor is not the one with the best slides. It is the one whose commitments are written down, measured and testable.

---

## Case Study (illustrative): A Claims Summariser Loses Its Model

- **Situation:** a regional insurer uses a vendor's tool to summarise claim files for adjusters. The vendor's product was built on a model from a third-party provider.
- **Problem:** the model provider announced retirement with the stated minimum notice. The vendor had not yet announced a replacement.
- **Diagnosis:**
  1. The insurer's contract said nothing about model changes; the vendor was under no obligation to keep the model.
  2. Adjusters' templates had been tuned to the old model's phrasing. No one had recorded the tuning.
  3. The evaluation set was a handful of examples checked by eye. It could not show whether a replacement was equivalent.
- **Actions:**
  1. The insurer started an inventory on receipt of the vendor's notice, not after the replacement was announced.
  2. It asked the vendor for the replacement's timetable, and for a written commitment to a migration date.
  3. It built a test set of past claim files, with reviewed summaries as reference.
  4. It ran the replacement against that set and found a shift in how risks were ordered, which it corrected in the templates before cut-over.
- **Result:** the migration finished inside the window, but only because the inventory had started early.
- **Side effects / caveats:** the vendor's replacement behaved differently on rare claim types; the insurer added those to the test set.
- **Lesson:** the vendor's support obligation does not extend to the behaviour the buyer depends on. The buyer must own the test set and the record of its configuration.

---

## Open Questions

- **How can roadmap language be made measurable?**
  - Vendors use time ranges and qualitative terms; there is no common standard for expressing confidence in a roadmap item.
- **What notice is adequate for regulated uses?**
  - Minimum notice periods are set by providers for their own reasons; whether they suffice for regulated workloads depends on each regulator and each process, and the evidence is still developing.
- **How should support be defined for stochastic output?**
  - A model may give different answers to the same input. Vendors can resolve incidents, but what counts as a defect in the output is not settled.
- **How far down the chain should assessment go?**
  - Fourth-party dependencies are common, but few buyers can trace their full chain or obtain commitments from every link.

---

## Summary

- **Vendor support** is a set of commitments defined by scope, severity, response and resolution, remedy and exclusions; a closed incident does not prove the output is sound.
- **Preview products** usually carry weaker commitments than generally available ones.
- **Model lifecycles** run from Active through Legacy and Deprecated to Retired; a deprecated model may be less reliable.
- **Notice terms are minimums**, differ between providers and between channels, and must be checked against the buyer's own migration time.
- **A roadmap** is a forecast; only a contract with a remedy makes it an obligation.
- **Credibility** comes from dated release history, deprecation record, documentation, pricing history and reference customers.
- **Fourth-party dependencies** mean the buyer inherits the timetable of every model provider in the chain.
- **Lock-in** is created by accumulated, product-specific assets; the exit test is an export that has been re-imported elsewhere.
- **Contracts** should set notice, data return, processing instructions, roadmap remedies and exit assistance.

---

## Self-Check

1. Distinguish a support response from a support resolution. Why does the distinction matter for an AI tool?
2. Why can a vendor meet its outage target while the tool's output quality has declined?
3. Explain the difference between a generally available model and a preview model in terms of the notice a buyer can expect.
4. Using the lifecycle stages, describe what changes between Legacy and Deprecated, and between Deprecated and Retired.
5. Why is a stated notice period a minimum rather than a guarantee of a safe migration?
6. A provider publishes a commitment to preserve model weights. Why does that not tell the buyer when a model will stop being served?
7. A tool is built on a third-party model. Describe the two lifecycles the buyer must track.
8. A vendor says a feature "is coming later this year". Using Figure 4, what would you need to see before planning around it?
9. Name three signals that a roadmap is credible and explain why each is indirect.
10. Define lock-in and give three examples of assets that accumulate in an AI tool.
11. Design an exit test for a tool that holds prompts, templates and an evaluation set. What would count as a pass?
12. Which contract protections address the risks in the insurer case, and which cannot be addressed by contract alone?
13. Why does the GDPR require a processor contract to specify documented instructions, and how does that affect a vendor assessment?

### Answer Key

1. A response acknowledges the report; a resolution restores service or gives a workaround. A buyer that counts only responses can report compliance while the business remains stopped.
2. Outage targets measure availability and time to fix an incident. Gradual changes in tone, accuracy or format do not look like outages and may never open a ticket, so the buyer needs its own output checks.
3. Generally available models carry a stated minimum of at least six months' notice on OpenAI's page, subject to safety or compliance exceptions. Preview models may be retired on much shorter notice, such as two weeks, and are not recommended for business-critical production use.
4. Legacy means no further updates but no replacement has yet been assigned. Deprecated means the model still works, a replacement is recommended and a retirement date is set. Retired means requests fail. The migration decision must be complete before the Retired date.
5. The notice is the least the provider commits to. A migration needs inventory, testing, change control and cut-over time, so a buyer that starts late can miss the date even when the notice was correctly given.
6. Weight preservation concerns whether a model's parameters are kept; it does not promise continued service, a notice period or access. The buyer's dates come from the deprecation schedule.
7. The tool vendor's lifecycle, for its product and contracts, and the model provider's lifecycle, for the model the tool uses. A tool vendor may migrate only when its model provider retires a model.
8. Whether the item is written into the contract with a remedy; whether there is a dated release or beta; whether earlier dates were met; and whether a reference customer uses the capability in production. Without these, treat the item as intention only.
9. A dated changelog, a deprecation record that matches promises, and documentation that is versioned. Each is indirect because a vendor can publish dated entries or documentation without a feature being robust, and a track record may not predict future delivery.
10. Lock-in is a condition in which leaving is costly enough that staying is the practical choice. Examples: tuned prompts and templates, workflow definitions, stored conversations, evaluation sets, integrations and staff habits.
11. Export the configuration and the evaluation set; re-import them into a second environment or tool; run the evaluation set on the result and compare outputs with the original. A pass means the assets are complete and usable, and the results are within the agreed tolerance. An export that cannot be re-imported fails.
12. Change notification, data return, roadmap obligations and exit assistance can be written into a contract. Whether the vendor's model remains equivalent to the old one cannot be guaranteed by contract, so the buyer must own its tests and records.
13. Article 28(3)(a) requires processing only on documented instructions, and Article 28(1) requires sufficient guarantees. In assessment, the buyer should check that the vendor can state the processing it performs, and that the contract records it, rather than accepting a general statement of compliance.

---

## Glossary

| Term | Meaning |
|---|---|
| Deprecation | A provider's decision to stop recommending and then serving a model or feature. |
| Exit assistance | Support from a vendor to move data and configuration to another supplier. |
| Fourth-party dependency | A reliance on a supplier of a supplier, such as the model provider behind a tool. |
| Legacy model | A model that no longer receives updates and may later be deprecated. |
| Lock-in | A condition in which leaving a supplier is costly enough that staying is practical. |
| Model lifecycle | The sequence of stages a model passes through, from active use to retirement. |
| Notice period | The minimum time between a provider's notice of retirement and the retirement date. |
| Preview product | A product offered for evaluation, usually with weaker commitments than general availability. |
| Product roadmap | A supplier's statement of intended future capabilities, usually with approximate timing. |
| Remedy | A consequence the contract provides when a commitment is missed, such as credits or termination rights. |
| Severity level | A category of support problem, each with its own response target. |
| Support commitment | A supplier's promise to diagnose, fix, advise on or migrate a product, with defined scope and remedies. |
| Switching cost | The effort, money or disruption of moving from one supplier to another. |
