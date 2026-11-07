# B.4. Comparing AI tools on cost and value

Two tools arrive on a procurement shortlist with pricing pages that look almost identical. One charges per person each month; the other charges for each unit of work it processes. A team that compares the headline figures will choose the cheaper-looking one and will be surprised twice: once when the usage charges rise in a busy month, and again when the saving in staff time turns out to be smaller than the time spent checking the output.

Cost and value have to be compared on the same basis, over the same period, with every cost counted, before a choice is made.

> **Definition — Total cost of ownership:** the full cost of acquiring, running, governing and eventually retiring a tool over the period it will be used, including direct fees, set-up and integration, training, review time, governance and exit costs.

> **Definition — Net value:** the benefit a tool produces, measured in the same units as its costs, minus the total cost of ownership over a stated period, counting only the benefit that is actually accepted and used.

**Why it matters**

- A headline price shows only the cost that the vendor invoices. It omits the costs the organisation bears itself.
- A benefit that is not measured is an assertion. Benefits claimed in vendor material or in internal enthusiasm should be checked against observed use.
- The same tool can be a good purchase for one team and a poor one for another, because the volume, the error cost and the review load differ.
- Procurement decisions are often revisited at renewal, and the terms that govern cost change over the life of a contract.

> **Key point:** compare tools by net value per period, under stated assumptions, and test how sensitive that result is to each assumption.

---

## What a price is, and what it is not

Pricing structures vary. The structure matters because it determines how cost behaves when use changes, and it is more stable than any particular price.

- **Per-person pricing:** a fixed fee for each named user. Cost is predictable and rises in steps as people are added. Value depends on how many of the paid users actually use the tool.
- **Usage-based pricing:** a charge that grows with the amount of work processed, such as the number of requests, the amount of text or the number of documents. Cost follows use, which may be good for light users and hard to budget for heavy ones.
- **Platform tiers:** packages with different limits on features, data retention, administration or the number of connections. The cheapest tier may lack the controls that the organisation requires.
- **Bundled features:** AI features included in software that the organisation already pays for. The marginal fee may be zero, but the bundle may carry costs in other forms, such as a larger licence or a dependence on the host vendor's roadmap.
- **Outcome-based pricing:** a charge per completed outcome, such as a resolved request. It aligns cost with value when the outcome is measured well, and it requires a clear definition of what counts as an outcome.

> **Watch out:** prices, tiers and included features change frequently. A comparison should cite the vendor's terms as they stood on a stated date, and should be repeated at renewal. Free trials and free tiers often carry different terms on data use and retention, which should be read before any work data is entered.

---

## The cost stack

Most of a tool's cost is not on the invoice. The table lists the categories, and the figure shows how they add up.

**Table 1.** Cost categories, examples and how each is estimated.

| Cost category | Examples | How to estimate it |
|---|---|---|
| Direct fees | Seats, usage charges, platform tier | Vendor terms on a dated basis, multiplied by expected volume |
| Set-up and integration | Connectors, templates, permissions, data preparation | Hours of technical and business time, costed at a stated rate |
| Training and change | Guides, sessions, time away from work | Attendance times and the time to reach acceptable use |
| Review and correction | Checking outputs, fixing errors, rework | Timed sample of outputs, before and after the tool |
| Governance | Security review, data agreements, policy updates, audit | Hours of specialist time for the first review and for each renewal |
| Risk | Breach response, errors reaching customers, remediation | Expected cost of incidents, with the uncertainty stated |
| Exit | Data export, migration, contract ending, retraining | Estimated effort to move work to another tool or back to manual |

**Figure 1.** The cost stack of an AI tool: direct fees are only one layer beneath the time, governance and risk costs that the organisation carries.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    T["Total cost of ownership"]
    D["Direct fees<br/>on the invoice"]
    S["Set-up and training<br/>one-off and recurring"]
    R["Review and correction<br/>staff time after output"]
    G["Governance<br/>review, agreements, audit"]
    K["Risk and exit<br/>incidents, migration"]
    T --> D
    T --> S
    T --> R
    T --> G
    T --> K
    D -.-> R
    R ==> T
    class T core
    class D key
    class S detail
    class R caution
    class G accent
    class K caution
```

### Costs that are easy to miss

- **Review time.** An assistant that produces a draft in a minute may still need twenty minutes of checking. Review is often the largest recurring cost and the least visible one.
- **Shadow use.** When staff use tools outside approval, the organisation pays the risk without the governance. Breach-cost analyses have linked high levels of shadow AI to higher costs when a breach occurs. The size of the difference depends on the baseline, so it should be checked against the primary report before any figure is quoted.
- **Integration maintenance.** Connections break when either system changes, so an integration has a recurring cost after the first build.
- **Exit.** Moving work out of a tool can be expensive if prompts, templates and data are stored only in its format.

---

## Measuring value

Value is what the organisation gains after the costs of checking, correcting and governing the output have been subtracted.

- **Time saved, net of review.** The useful measure is the gross time saved minus the review and correction time. Gross time measured by the tool's own usage report is not the same thing.
- **Quality change.** The rate of errors or rework before and after the tool, measured on the same kind of work. A faster output that is wrong more often has negative value in many workflows.
- **Throughput and cycle time.** The number of completed items and the elapsed time from request to completion. These measures include waiting time, which many tools do not change.
- **Customer or user outcomes.** Where the work reaches customers, changes in response time, resolution or satisfaction are real value, but they also depend on factors outside the tool.
- **Risk reduction.** A control that prevents an error or a breach has value, which is real but hard to quantify. It should be stated qualitatively unless there is evidence for a figure.
- **Counterfactual.** The value is the difference from what would have happened without the tool, including the people who would have done the work anyway.

> **Watch out:** self-reported time savings are a weak basis for value. A controlled trial of experienced developers found that their estimates of how much a tool sped them up diverged from timed results. That finding is contested as to how far it generalises, but it supports checking a benefit claim by timing the work.

---

## Net value and the formula for comparing

The comparison is easiest to make with a single formula that uses the same units throughout.

> **Formula — Net monthly value:** (active users × net hours saved per active user per month × value per hour) − (monthly fees + monthly share of one-off costs + monthly governance allowance)

- **Active users** are the people who use the tool for a real task in the period, not the people with a licence.
- **Net hours saved per active user** is gross time saved minus review and correction time.
- **Value per hour** is the agreed value of an hour of the relevant work. It should be set by the organisation and stated.
- **Monthly share of one-off costs** spreads set-up and integration over the period the tool is expected to last.

**Worked example (illustrative figures)**

A team of forty people is offered a drafting assistant.

1. **Active users:** the team expects 40 people to use it, a figure that is later tested by sensitivity analysis.
2. **Net hours saved:** gross saving of 3 hours a week, minus 1.2 hours of review and correction, gives 1.8 hours a week net.
3. **Monthly net hours:** 40 people × 1.8 hours × 4 weeks = 288 hours a month.
4. **Monetary value:** 288 hours × £30 an hour (agreed value) = £8,640 a month.
5. **Costs:** monthly fees of £1,600; set-up and integration of £12,000 spread over 24 months (£500 a month); a governance allowance of £400 a month. Total £2,500 a month.
6. **Net value:** £8,640 − £2,500 = £6,140 a month.

> **Example:** if only 24 of the 40 people become active users, the net hours fall to 172.8 a month, the value to £5,184, and the net value to £2,684 a month. The result is still positive, but it depends heavily on activation, which is why activation is tested before the purchase rather than assumed.

> **Watch out:** the value per hour is an assumption. If a team values an hour at a lower rate, or if the saved time is not redeployed to valuable work, the monetary benefit may not appear in the accounts even though the work has been done.

---

## Break-even and sensitivity

**Break-even** is the number of active users at which net value is zero.

> **Formula — Break-even active users:** (monthly fees + monthly share of one-off costs + monthly governance allowance) ÷ (net hours saved per active user per month × value per hour)

Using the same illustrative figures, the break-even number is £2,500 ÷ (1.8 × 4 × £30 = £216) ≈ 11.6, so about twelve active users cover the costs. The break-even figure is more useful than the net value alone, because it shows how much of the expected use must be achieved for the purchase to pay.

**Sensitivity** tests how much the result changes when each assumption changes. The variables to test are the number of active users, the net hours saved, the value per hour, the review time and the fees, one at a time and in combination. The variable with the largest effect on the result is the one to measure most carefully before the decision.

**Figure 2.** Deciding whether a tool's comparison is strong enough to act on, from break-even to sensitivity.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    C["Compute net value per period"]
    Q1{"Is expected activation<br/>above break-even?"}
    Q2{"Does the sign of the result<br/>survive the sensitivity tests?"}
    G["Proceed to a pilot with<br/>the measured assumptions"]
    M["Measure the largest driver<br/>before deciding"]
    N["Do not proceed<br/>on current evidence"]
    C --> Q1
    Q1 -- "no" --> N
    Q1 -- "yes" --> Q2
    Q2 -- "yes" --> G
    Q2 -- "no" --> M
    M --> C
    class C core
    class G good
    class M accent
    class N caution
```

---

## How cost behaves as use grows

Cost structure determines the risk of surprises.

- **Per-person pricing** has a known cost per month but may waste money on licences that are not used. Its value is only as high as the activation of the seats.
- **Usage-based pricing** rewards light use and can produce large bills after a successful rollout. A single workflow that calls the model many times per task can multiply the cost of each task.
- **Multi-step automation** is the case where the cost of a single task is hardest to predict, because each step adds calls, and an error may trigger a retry.
- **Budget caps and alerts** are controls, not optimisations. Their absence is a risk in any usage-based arrangement.

The cost of a poor choice is not limited to the subscription. Forecasters have predicted that many agentic AI projects will be cancelled before the end of the decade, with escalating costs and unclear business value among the reasons given. The prediction is a forecast and is best read as a sign that cost and value uncertainty is a common reason for stopping projects, not as a measured failure rate.

**Figure 3.** How cost behaves under the two common pricing structures as use grows. Schematic; the arrows show the direction of cost, not measured amounts.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    U["Rising use<br/>more tasks and more people"]
    P["Per-person pricing<br/>cost steps up with each seat"]
    V["Usage-based pricing<br/>cost follows every call"]
    W["Multi-step workflow<br/>several calls per task"]
    B["Budget cap and alerts<br/>limit the surprise"]
    U ==> P
    U ==> V
    V ==> W
    W -.-> B
    V -.-> B
    class U core
    class P key
    class V accent
    class W caution
    class B detail
```

---

## Comparing two options on the same basis

Two options are compared on the same attributes and the same assumptions. The next table compares two common shapes of purchase on attributes that matter for the decision. The figures are illustrative.

**Table 2.** Two purchase shapes compared on the same attributes (illustrative figures).

| Attribute | Per-person assistant | Usage-based automation |
|---|---|---|
| Cost behaviour as use grows | Rises in steps with each licence | Rises with each unit of work |
| Predictability of monthly cost | High, provided licences match users | Low, unless capped |
| Expected active users (illustrative) | 40 of 60 licensed | 12 of 60 expected to trigger the workflow |
| Net hours saved per active user (illustrative) | 1.8 a week | 2.5 a week gross, 0.9 net after checking |
| Review load | Moderate, on drafted text | High, on each automated action |
| Set-up and integration | Low | High, with recurring maintenance |
| Exit cost | Low to moderate | Moderate to high |

**Figure 4.** Two purchase shapes placed by how predictable their cost is and how well their value is evidenced. Schematic placement; not measured.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
quadrantChart
    title Purchase shapes by cost predictability and value evidence
    x-axis Low cost predictability to High cost predictability
    y-axis Weak value evidence to Strong value evidence
    quadrant-1 Predictable and evidenced
    quadrant-2 Evidenced but variable cost
    quadrant-3 Variable and unproven
    quadrant-4 Predictable but unproven
    Per-person assistant: [0.8, 0.7]
    Usage-based automation: [0.25, 0.3]
```

> **Example:** the automation tool saves more gross time per user, but its net saving is lower once checking is counted, and its usage will be lower because few people trigger it. The assistant may therefore give the higher net value, even though its features look less impressive.

---

## Case study (illustrative): A consultancy choosing between two tools

- **Situation:** Ashdown Partners (illustrative), a 60-person consultancy, needed to reduce the time spent on proposal drafting and on updating its client records after meetings.
- **Problem:** the two options on the shortlist were a per-person writing assistant and a usage-based automation that created client-record updates from call notes. Each was priced on a different basis, and no one had compared them on net value.
- **Diagnosis and actions:**
  1. The team defined the net value formula and agreed the value per hour with the finance lead.
  2. Active users were estimated from a two-week trial with twelve volunteers (illustrative figures).
  3. Review time was timed on a sample of outputs from each tool.
  4. Governance costs were estimated from the time required to approve each tool's data arrangements.
  5. Sensitivity tests were run on activation and review time, the two assumptions with the largest effect.
- **Result:** the writing assistant produced the higher net value under the central assumptions and remained positive under most sensitivity tests. The automation was positive only if activation exceeded a level that the trial did not reach (illustrative figures).
- **Decision:** the consultancy bought the writing assistant, limited the automation to a single pilot with a budget cap, and set a quarterly review of both.
- **Side effects and caveats:** the trial was short, and the value per hour was a judgement rather than a measurement. The team recorded these caveats in the decision paper.
- **Lesson:** the comparison was decided by activation and review time, which the headline prices did not reveal, and the decision was defensible because each assumption was stated and tested.

**Figure 5.** The decision steps in the illustrative consultancy case, from the agreed formula to a dated decision.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    A["Agree the net value formula<br/>and the value per hour"]
    B["Estimate active users<br/>from a two-week trial"]
    C["Time review on sampled outputs"]
    D["Estimate governance cost<br/>for each option"]
    E["Run sensitivity tests<br/>on activation and review"]
    F{"Does one option stay ahead<br/>under the tests?"}
    G["Buy the writing assistant<br/>with a quarterly review"]
    H["Pilot the automation<br/>with a budget cap"]
    M["Measure the largest driver<br/>before deciding"]
    A ==> B
    B ==> C
    C ==> D
    D ==> E
    E ==> F
    F -- "yes" --> G
    F -- "no" --> M
    G -.-> H
    M -.-> B
    class A key
    class B key
    class C detail
    class D detail
    class E accent
    class F accent
    class G good
    class H caution
    class M accent
```

---

## Watch out: headline prices and vendor claims

- **Headline prices** omit the time, governance and risk costs, and they may not show the terms that drive cost at volume.
- **Vendor case studies** report benefits under favourable conditions. They are a source of hypotheses to test, not measured evidence for the organisation's own work.
- **Renewal terms** can change the economics of a contract after the first year. The renewal should be evaluated as a new decision.
- **Sunk cost** can keep a poor tool in use. A tool that failed its tests should be retired on the evidence, not kept because it has already been paid for.

---

## Mastery: how experienced buyers compare tools

- **Use one currency.** Express costs and benefits in the same units, over the same period, under the same assumptions.
- **Count review as a cost.** A tool is only as valuable as the accepted output it produces.
- **Make the value per hour explicit.** Finance and operations should agree it before the comparison, so that the result is not chosen to fit the answer.
- **Test activation before scaling.** Most of the value of a tool depends on how many people use it routinely.
- **Budget for variance.** Usage-based costs need caps and alerts, and multi-step workflows need estimates of calls per task.
- **Record the decision basis.** A dated record of assumptions, pricing terms and test results makes the renewal decision far easier and reveals which assumptions turned out wrong.

> **In practice:** the most useful output of a cost comparison is often the list of assumptions that most affect the result. These become the measures for the pilot.

---

## Open Questions

- **How should quality and risk reduction be valued?**
  - Both are real benefits, but converting them into money requires assumptions that few organisations can test. Until there is more agreed practice, the safest course is to state them separately from the net value.
- **How durable is the value after the novelty fades?**
  - Early enthusiasm can inflate early results. It is not yet clear how much of the value persists after the first months, across different kinds of work.
- **How stable will pricing structures be?**
  - Structures and tiers have changed frequently. It is unclear whether usage-based pricing will become the norm, and how far per-person pricing will survive.

---

## Summary

- **Total cost of ownership** includes direct fees, set-up, training, **review time**, governance, risk and exit, not only the invoice.
- **Net value** is the benefit actually accepted and used, minus the total cost, over a stated period, in the same units.
- Pricing structures differ in how cost **behaves as use grows**, so cost predictability and budget caps matter.
- Value must be **measured**, and self-reported time savings are a weak basis for it.
- The **break-even** number of active users and a **sensitivity** analysis show how much the decision depends on each assumption.
- Vendor claims, headline prices and sunk costs should not replace a dated comparison on a stated basis.

---

## Self-Check

1. Define total cost of ownership and name four cost categories that a headline price does not show.
2. What is the difference between gross time saved and net time saved, and why does the difference matter?
3. Why is the value per hour an assumption that should be agreed in advance?
4. In the worked example, why does the net value fall when active users fall, even though the monthly fees stay the same?
5. Explain how break-even active users is calculated and what it tells a decision-maker.
6. Why might a per-person assistant give a higher net value than a usage-based automation that saves more gross time per user?
7. What does sensitivity analysis test, and how should its results be used?
8. Why does usage-based pricing make budgeting harder, and what controls reduce the risk?
9. What is shadow use, and how does it change the cost of a tool?
10. A vendor's case study reports large time savings. What would you need before using it in a purchase decision?
11. A tool's net value is positive only if activation exceeds a level the pilot did not reach. What should the team do?
12. Why should a renewal be evaluated as a new decision rather than an extension of the original purchase?
13. How would you express a reduction in error rates in the net value formula, if the organisation has no agreed monetary value for errors?

### Answer Key

1. Total cost of ownership is the full cost of acquiring, running, governing and retiring a tool over the period it will be used. Four categories a headline price does not show are set-up and integration, training, review and correction time, governance, and exit costs. Risk costs are also omitted.
2. Gross time saved is the time the tool reduces before checking. Net time saved subtracts the time spent reviewing and correcting the output. The difference matters because a tool that produces a fast draft can save little net time if its output needs heavy checking.
3. The value per hour converts time into money, and different organisations value the same hour differently. If it is agreed in advance, the comparison is not shaped to fit the answer, and the assumption can be tested in sensitivity analysis.
4. Fees are fixed, but the benefit depends on the number of people who use the tool. With fewer active users, the hours saved and their value fall, so the same fixed costs take a larger share of a smaller benefit.
5. Break-even active users is the monthly cost divided by the value each active user generates in a month. It tells a decision-maker how many people must use the tool for the costs to be covered, which is a more useful threshold than a single net value.
6. Per-person assistants may have higher activation and a lower review load, so the net hours per user and the number of active users can outweigh a larger gross saving with a low activation and a heavy review load.
7. It tests how the result changes when each assumption varies, singly and in combination. The results show which assumption most affects the decision, and that assumption should be measured most carefully before the purchase.
8. Usage-based cost depends on how much the tool is used, which may be hard to forecast, and a successful rollout can increase the bill quickly. Budget caps, alerts and estimates of calls per task reduce the risk.
9. Shadow use is the use of tools outside approval. It adds cost in the form of governance gaps and risk, which the organisation carries even though the tool was never purchased. Breach-cost analyses link high shadow use to higher costs when a breach occurs, which should be checked in the primary report.
10. The basis of the case study: the population, the task, whether the results were timed or self-reported, whether the vendor funded the study, and whether the result is likely to transfer to the organisation's own work. Ideally, the team would test the claim on its own workflow.
11. The team should not accept the tool on the current evidence. It should either improve activation before a wider rollout, test a narrower use where activation is likely to be higher, or reject the option. The break-even threshold is the measure to monitor.
12. Prices, terms, features and the organisation's use change over time. A renewal should use current evidence, the observed value and the current alternatives, because the original purchase assumptions may no longer hold.
13. The team can express the reduction as a number of errors avoided and state the value per error as an explicit, separate assumption, or report it qualitatively beside the net value without converting it. Either way the assumption must be stated and tested.

---

## Glossary

| Term | Meaning |
|---|---|
| Activation rate | The share of people who use a tool for a real task in a given period |
| Break-even active users | The number of active users at which net value is zero |
| Gross time saved | The time a tool reduces before the output is checked |
| Net hours saved | Gross time saved minus review and correction time |
| Net value | The accepted benefit of a tool minus its total cost of ownership over a stated period |
| Outcome-based pricing | A charge per completed outcome, such as a resolved request |
| Per-person pricing | A fixed fee for each named user over a period |
| Sensitivity analysis | Testing how the result changes when each assumption varies |
| Shadow AI | Use of AI tools without the approval of the organisation responsible for the data |
| Total cost of ownership | The full cost of acquiring, running, governing and retiring a tool |
| Usage-based pricing | A charge that grows with the amount of work a tool processes |
