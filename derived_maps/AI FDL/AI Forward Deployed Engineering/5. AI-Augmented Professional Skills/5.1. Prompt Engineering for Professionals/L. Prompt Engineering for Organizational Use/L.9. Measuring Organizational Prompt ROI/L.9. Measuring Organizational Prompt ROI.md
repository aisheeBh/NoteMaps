# L.9. Measuring Organizational Prompt ROI

Six months after an insurer's claims team began drafting correspondence with prompts, its operations director is asked for the return on the work.

The team has a headline figure: a survey in which staff estimated that drafting took much less time. The same period also shows a rise in review hours, a handful of letters that had to be corrected after they were sent, and a backlog of prompt changes nobody had the time to test. Each of those facts belongs in the answer, and the headline figure alone does not answer the question.



> **Definition — Return on investment:** the gain attributable to an activity, less its total cost, divided by its total cost. Expressed as a formula, (gains − costs) ÷ costs.

**Why it matters**

- Prompt-based work is cheap to start and easy to expand, so its costs tend to be spread across many budgets and hidden in staff time.
- Gains are often reported as time saved, which is not the same as cash saved, capacity freed or outcomes improved.
- Organisations that cannot measure return tend to fund what is visible and stop what is not, whether or not it is valuable.
- A poorly measured programme can look successful while concealing errors, rework and risk that will return later.

---

## Separating Sector Estimates From Organisational Returns

Large estimates of the value of generative AI are often quoted in planning documents. They are useful for framing, but they answer a different question.

- **Sector-wide estimates.** In June 2023 McKinsey estimated that generative AI could add roughly 2.6 to 4.4 trillion US dollars a year, across 63 use cases. The estimate describes potential across the economy.
- **Organisational returns.** An organisation's return depends on its own tasks, its own staff, its own error costs and its own costs of governance and maintenance. A sector estimate cannot be inserted into a business case without that translation.
- **Potential is not realised value.** A use case that is technically possible may not produce a return if staff do not adopt it, if review consumes the saving, or if errors are costly.

> **Watch out:** citing a sector-wide figure in an organisation's own return calculation is a category error. It may justify looking at the opportunity; it cannot show what the organisation has gained.

> **Key point:** the organisational question is narrower and harder. It asks what changed, for whom, at what cost, compared with what would otherwise have happened.

---

## Baseline and Counterfactual

A return is a difference between two states of the world: what happened with the prompt-based work and what would have happened without it. The second state is the **counterfactual**, and it is never observed directly.

- **A before-and-after comparison is weak.** Volumes, staff, products and seasons change at the same time. A rise in productivity in a busy month may have nothing to do with the prompts.
- **A baseline is a measurement taken before the change.** It should cover the same measures, over a comparable period, and it should be recorded before anyone knows the result.
- **A control group is the best approximation.** Some staff or teams continue with the existing method while others adopt the prompts. Comparing the two groups over the same period removes much of the seasonal noise.
- **A staggered rollout creates natural comparison groups.** Adoption in waves means that, at any moment, some groups have the tool and others do not.

**Study card — Brynjolfsson, Li and Raymond (2023; *Quarterly Journal of Economics* 2025)**

- **Design:** a generative AI conversational assistant was rolled out in a staggered way across 5,179 customer support agents, and the researchers compared outcomes across groups and over time.
- **Finding:** issues resolved per hour rose by about 14% on average. Novice and low-skilled workers gained about 34%, while experienced and highly skilled workers saw minimal gains.
- **Interpretation:** the authors suggested the assistant spread the practices of stronger workers to newer staff, helping them move faster along the experience curve.
- **Significance:** the design shows that a return can be measured with comparison groups, and that a single average hides very different experiences across staff.

> **Watch out:** an average gain is a summary of a distribution. A programme that helps novices and does nothing for experts has a different return from one that helps everyone equally, even if the averages match.

---

## Time Saved Versus Quality Changed

Time is the most common measure and the easiest to misread. A task completed in half the time is a gain only if its output is as good, and if the saved time is put to use.

- **Measure speed and correctness together.** Each task type should have both a time measure and a quality measure, with the same standard applied to both groups.
- **Expect different effects in different tasks.** The same tool may speed up one task and make another less accurate.

**Study card — Dell'Acqua and colleagues (2023), "Navigating the Jagged Technological Frontier" (Harvard Business School working paper, with Boston Consulting Group)**

- **Design:** 758 consultants were randomly assigned to work without AI, with GPT-4, or with GPT-4 and an overview of prompt engineering. The tasks included some inside and some outside the range the model handled well.
- **Inside the frontier:** consultants using AI completed 12.2% more tasks, completed them 25.1% faster, and produced work of higher quality.
- **Outside the frontier:** consultants using AI were 19% less likely to produce correct solutions than those without AI.
- **Interpretation:** the same tool could improve some work and degrade other work, and the boundary between the two was not obvious in advance. Lower-skilled consultants gained more from AI on the tasks inside the frontier.
- **Significance:** a return measure that records only speed would have counted the outside-frontier work as a gain.

> **Watch out:** a time saving on a task where errors are not caught can be a net loss. The measure must include the error rate on the same tasks, not only the time.

**Figure 1.** Gains and losses can appear together when a tool is used across tasks of different difficulty.

![Figure 1. Gains and losses can appear together when a tool is used across tasks of different difficulty.](fig-L9-gains-losses-by-task.svg)

---

## Hidden Costs

The cost side of the calculation is usually incomplete. Costs that do not appear on an invoice still consume budget and staff time.

**Table 1.** Cost items that are often missing from a prompt-based return calculation.

| Cost item | What it includes | Why it is missed |
|---|---|---|
| Review time | Checking outputs before release, and second reviews for high-consequence work | Counted as the reviewer's normal job, not as the cost of the tool |
| Rework | Correcting outputs that were released in error, and handling the resulting complaints | Appears in another team's figures, or as a one-off |
| Prompt maintenance | Revising prompts, updating templates, retiring old versions | Treated as minor until the library grows |
| Retesting after change | Re-running test sets after a model, template or source change | Not budgeted, because changes appear without warning |
| Governance and records | Approvals, version control, audit trails | Treated as overhead rather than as part of the work |
| Training and support | Teaching staff, answering questions, sharing good practice | Often funded from a separate training budget |

- **Hidden costs grow with scale.** A few prompts can be maintained informally. A library used by many teams needs ownership, testing and records.
- **Review is the largest hidden cost in many settings.** If every output is reviewed, the time saved in drafting may be partly consumed by checking.

**Formula — Net value of a prompt-based workflow (definition):** net value = (time or error benefits, valued in money) − (direct costs + review + rework + maintenance + retesting + governance). The return is the net value divided by the total cost.

**Figure 2.** The visible and hidden costs that enter the net value of a prompt-based workflow.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    subgraph V["Visible costs"]
        TL["Tool charges<br/>and licences"]
        TR["Initial set-up<br/>and prompt writing"]
    end

    subgraph H["Hidden costs"]
        RV["Review of every<br/>released output"]
        RW["Rework after<br/>released errors"]
        MT["Prompt maintenance<br/>and retesting"]
        GV["Governance and<br/>records"]
        TN["Training and support"]
    end

    BN["Benefits valued in money<br/>time, error reduction, capacity"]
    NV["Net value<br/>benefits minus all costs"]

    TL ==> NV
    TR ==> NV
    RV -.-> NV
    RW -.-> NV
    MT -.-> NV
    GV -.-> NV
    TN -.-> NV
    BN ==> NV

    class NV core
    class BN good
    class TL,TR detail
    class RV,RW caution
    class MT,GV,TN accent
```

> **Watch out:** valuing time saved at a standard hourly rate assumes that the time is redeployed to paid work. If staff use the time for lower-value tasks, or it is absorbed by a larger backlog, the financial gain is much smaller than the time figure suggests.

---

## Error Costs

Some errors are cheap to correct. Others are expensive, slow to discover, or damaging to trust. An average error rate hides the difference.

- **Frequency multiplied by cost.** A small number of costly errors can outweigh a large number of cheap ones. The measure must record both.
- **Detection delay.** An error found within a day can be corrected quickly. One found after a complaint may require case review, notification and compensation.
- **Liability can arise from what an output says.** In *Moffatt v. Air Canada* (2024), a tribunal held an airline responsible for wrong advice given by its website chatbot. The claim was small, but the principle that the organisation answers for its automated statements applies regardless of size.
- **Professional sanctions.** In *Mata v. Avianca* (2023), a court sanctioned lawyers for filing fabricated citations generated by an AI tool, which shows that the cost of an error can fall on the professional who relied on the output.

> **Example (illustrative):** a team saves ten minutes per letter but produces one letter in two hundred with an incorrect fee. If that error leads to a complaint, a case review and a refund, its cost may exceed the value of the time saved across all letters in the same period.

---

## Distribution of Gains

Averages obscure who benefits. Gains may concentrate among novices, among experts, among particular tasks or among teams with better prompts.

- **Break results down by role, experience and task.** The question is not only whether the average improved, but for whom.
- **Look for concentration.** If most of the gain sits with a few staff, the programme's value depends on those people, and it may be fragile.
- **Look for harm.** A small group may see worse outcomes. Averages can hide a group whose error rate has risen.
- **Connect gains to the mechanism.** If novices gain, is that because they reuse good prompts, or because they rely on the output without the judgement that experts apply? The first is a return; the second may be a return that hides a risk.

---

## Results Versus Activity

Activity measures are easy to collect and easy to mistake for return.

- **Activity measures:** number of prompts run, number of active users, number of templates created, hours of training delivered, satisfaction scores.
- **Outcome measures:** cost per completed case, time to resolution, error rate on released outputs, complaints per thousand letters, revenue retained or lost.
- **Behaviour measures:** whether staff use the approved prompts in practice, and whether they check outputs as the process requires.

**Study card — Kirkpatrick's four levels of training evaluation**

- **Origin:** Donald Kirkpatrick published his ideas in articles in 1959 and popularised them in the 1994 book *Evaluating Training Programs*.
- **The four levels:** reaction (how participants respond), learning (what they know or can do), behaviour (whether they apply it on the job), and results (outcomes for the organisation).
- **Observation:** trainers often stop at reaction and learning, and the most useful evidence is at the higher levels.
- **Significance:** for prompt programmes, satisfaction and usage counts belong to the lower levels. Results require outcome data linked to behaviour, which is harder to collect and is where the return is found.

**Figure 3.** The four levels of evaluation, with the measures that prompt programmes often report at each.

![Figure 3. The four levels of evaluation, with the measures that prompt programmes often report at each.](fig-L9-four-levels.svg)

---

## Designing a Measurement Plan

A measurement plan decides in advance what will count as a return, so that the answer is not chosen after the results are known.

1. **State the outcome.** Name the outcome the work is meant to change, such as cost per case or error rate on released correspondence.
2. **Record the baseline.** Measure the outcome and its components before the change, using the same definitions that will be used afterwards.
3. **Create a comparison.** Use a control group or a staggered rollout, and agree the comparison before the rollout begins.
4. **Include the costs.** Record review, rework, maintenance, retesting and governance time from the start.
5. **Measure error costs.** Track released errors, their detection time and their consequences.
6. **Report the distribution.** Show results by role, experience and task type, not only the average.
7. **Review at fixed intervals.** Repeat the measures after a model, template or policy change, because the return can change without any visible event.

**Figure 4.** The measurement sequence, from the outcome to a reported range.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    O["1. State the outcome<br/>what should change"]
    B["2. Record the baseline<br/>same definitions, before change"]
    C["3. Create a comparison<br/>control group or staggered rollout"]
    K["4. Include all costs<br/>review, rework, maintenance, governance"]
    E["5. Measure error costs<br/>released errors and their consequences"]
    D["6. Report the distribution<br/>role, experience, task type"]
    R["7. Repeat at fixed intervals<br/>after model or template change"]
    V["Reported range of return<br/>with its assumptions stated"]

    O ==> B ==> C ==> K ==> E ==> D ==> R ==> V
    R -. "change detected" .-> B

    class O core
    class B,C key
    class K,E detail
    class D accent
    class R key
    class V good
```

---

## Deciding Whether a Return Is Real

Before a return is reported to decision-makers, it should pass a set of tests.

**Figure 5.** Tests a reported return must pass before it is relied on.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    R["Reported return"]
    Q1{"Is there a baseline recorded<br/>before the change?"}
    Q2{"Is there a comparison group<br/>or staggered rollout?"}
    Q3{"Are review, rework and<br/>maintenance costs included?"}
    Q4{"Are error costs included<br/>and measured on the same tasks?"}
    Q5{"Is the distribution reported<br/>by role and task?"}
    OK["Report as a range<br/>with assumptions stated"]
    NP["Report as an indication only<br/>and name what is missing"]

    R ==> Q1
    Q1 -- "yes" --> Q2
    Q1 -- "no" --> NP
    Q2 -- "yes" --> Q3
    Q2 -- "no" --> NP
    Q3 -- "yes" --> Q4
    Q3 -- "no" --> NP
    Q4 -- "yes" --> Q5
    Q4 -- "no" --> NP
    Q5 -- "yes" --> OK
    Q5 -- "no" --> NP

    class R core
    class Q1,Q2,Q3,Q4,Q5 key
    class OK good
    class NP caution
```

A staggered design gives the comparison that these tests look for. The schematic below shows one way to lay it out.

**Figure 6.** A staggered rollout, in which each group has a baseline period and a later adoption date.

![Figure 6. A staggered rollout, in which each group has a baseline period and a later adoption date.](fig-L9-staggered-rollout.svg)



---

## Case Study (illustrative): Brookfield Mutual's Claims Correspondence

- **Situation:** Brookfield Mutual (illustrative) is a general insurer. Its claims team of about ninety staff began using prompts to draft correspondence on routine claims, with a review step before release.
- **Problem:**
  - The team reported, from a staff survey, that drafting time had fallen sharply. Illustrative figures: the survey showed an estimated 40% reduction in drafting time.
  - No baseline had been recorded for drafting time, and the survey was taken after adoption.
  - Review hours had risen, and corrections to released letters were not recorded against the programme.
- **Diagnosis:**
  - The return had been calculated from a self-reported time saving, without a comparison group or a baseline.
  - Review and rework were treated as normal work, so their increase did not appear in the calculation.
  - Error costs were not tracked, so a small number of costly errors were invisible.
- **Actions:**
  1. Recorded baseline measures for four weeks, covering drafting time, review time, corrections and complaints per thousand letters.
  2. Introduced the prompts in two waves, so that one group of teams served as a comparison for a period.
  3. Measured review and rework time from the same systems that held the claims, and tracked each released correction against its prompt version.
  4. Reported results by experience level and claim type, because the team leaders suspected that newer staff gained most.
  5. Repeated the measures after the next template change, which the team had not previously done.
- **Result (illustrative figures):** drafting time fell by a smaller amount than the survey suggested. Newer staff gained more than experienced staff. Corrections fell on simple claims but rose on claims with multiple parties, and the net return was positive only for the simple claims. The team reported a range, with the assumptions stated, and restricted the prompts to the simple claims until the multi-party template was reworked.
- **Side effects / caveats:** the measurement itself took staff time for four weeks. The two-wave design delayed the benefits for one group. The team could not assign a money value to fewer complaints without an agreed method, and reported that figure separately.
- **Lesson:** the survey had measured a plausible effect, but not the return. The return was found by measuring costs and errors on the same tasks, and by reporting the distribution rather than the average.

> **Example (illustrative):** the programme's report gave three figures side by side: time saved on simple claims, rework on multi-party claims, and the number of complaints per thousand letters, each with its baseline and comparison period.

---

## Open Questions

- **How should quality and risk reduction be valued in money?**
  - Some benefits, such as fewer complaints or lower regulatory exposure, have no market price. Organisations use different conventions, and no common method is established.
- **How can attribution be made when many changes happen together?**
  - Tools, staffing, policies and volumes change at once. Comparison groups help, but they cannot always remove every confounding change.
- **How durable are measured gains?**
  - Gains measured at one time may fade as staff change, models change or prompts drift. Evidence on long-run durability is limited.
- **Does a time saving become a financial saving?**
  - It does only when capacity is redeployed to paid work or costs fall. How often organisations actually achieve this is not well documented.

---

## Summary

- An organisation's **return** on prompt-based work is a difference between what happened and a **counterfactual**, and it must be measured against a **baseline** and a comparison.
- Sector-wide estimates, such as McKinsey's 2023 range of 2.6 to 4.4 trillion US dollars a year, describe potential across the economy. They do not show an organisation's return.
- **Time saved** is not a return unless the output is at least as correct and the time is put to use. Measure speed and correctness on the same tasks, because the Dell'Acqua and colleagues study found gains inside and losses outside the capability boundary.
- **Hidden costs** include review, rework, maintenance, retesting after change and governance. Review is often the largest.
- **Error costs** depend on frequency, detection delay and consequence; a rare costly error can outweigh many small gains.
- Report the **distribution** of gains by role, experience and task. The Brynjolfsson and colleagues study found large gains for novices and minimal gains for experts.
- **Activity** measures such as prompts run or users active are not returns. Kirkpatrick's levels show that satisfaction and learning sit below results.
- Report a return as a **range with its assumptions**, and mark it as an indication when the baseline, comparison or cost data are missing.

---

## Self-Check

1. Define return on investment as a formula, and explain what each term must include in a prompt-based workflow.
2. Why is a sector-wide estimate of the value of generative AI not evidence of an organisation's return?
3. Distinguish a baseline from a counterfactual, and explain why a before-and-after comparison is weak on its own.
4. What does a staggered rollout provide that a simple before-and-after comparison does not?
5. Describe the Dell'Acqua and colleagues finding for tasks inside and outside the capability boundary, and say what this implies for measuring a return.
6. A team reports a forty per cent time saving on drafting. List three questions to ask before accepting the figure as a return.
7. Name four hidden costs of a prompt-based workflow, and explain why review is often the largest.
8. Why does an average gain in productivity conceal important information about who benefits?
9. A programme reports that ninety per cent of staff were satisfied with its training. Which of Kirkpatrick's levels does this measure, and what evidence would move the evaluation up a level?
10. Explain how a rare but costly error can outweigh many small time savings, and how the measurement plan should capture it.
11. Under what conditions does a time saving become a financial saving, and how should a report state the difference when the conditions are not met?
12. An organisation is asked to report prompt-based returns to its board in one page. Describe the content and the conditions under which the report should state that the return is only an indication.

### Answer Key

1. Return on investment is (gains − costs) ÷ costs. In a prompt-based workflow, gains must be attributable to the work and valued consistently; costs must include direct costs, review, rework, maintenance, retesting after change and governance time.
2. It describes potential across the economy, using assumptions that do not apply to a particular organisation's tasks, staff, error costs or costs of governance. It cannot show what the organisation has gained.
3. A counterfactual is what would have happened without the change, which is never directly observed. A baseline is a measurement taken before the change. A before-and-after comparison is weak because other things change over the same period, such as volumes, staff and seasons.
4. A staggered rollout provides comparison groups at the same time, because some groups have the tool and others do not. That separates the effect of the tool from changes that affect everyone at once.
5. Inside the capability boundary, consultants using AI completed more tasks faster and produced higher-quality work. Outside it, consultants using AI were 19% less likely to produce correct solutions. A return measure must therefore record correctness alongside speed, and separate task types.
6. Questions: was there a baseline and a comparison group; were review, rework and error costs included; was the time saved redeployed or did it reduce cost; was the output as correct as before, measured on the same tasks.
7. Four of: review time, rework after released errors, prompt maintenance, retesting after model or template change, governance and records, training and support. Review is often the largest because every output may need checking, and that time is counted as normal work rather than as a cost of the tool.
8. An average can hide groups that gain a great deal and groups that gain little or are harmed. The Brynjolfsson and colleagues study found large gains for novices and minimal gains for experienced staff, so the average describes neither group well.
9. It measures reaction, the first level. Evidence that moves the evaluation up includes tests of the skill, observed use of approved prompts in the job (behaviour), and outcome data such as error rates or cost per case (results).
10. The expected cost of an error is its frequency multiplied by its consequence. A rare error with a large consequence, such as a wrong fee sent to a customer that leads to a complaint, can exceed the total value of many small savings. The plan should record released errors, their detection time and their consequences, rather than only the average error rate.
11. A time saving becomes a financial saving when the freed time is put to paid work that would otherwise have been bought, or when costs actually fall. Where neither holds, the report should show the time figure separately, state that it is not a cash saving, and say what would have to change for it to become one.
12. The report should give the outcome measures, the baseline and comparison used, the costs included, the errors and their consequences, the distribution of gains, and the assumptions. It should state that the return is an indication, and name what is missing, when a baseline, a comparison group, the review and rework costs, or the error data are absent.

---

## Glossary

| Term | Meaning |
|---|---|
| Activity measure | A count of use, such as prompts run or users active, which does not by itself show return. |
| Baseline | A measurement of the outcome taken before a change, using the same definitions as later measures. |
| Counterfactual | What would have happened without the change; it is not directly observed. |
| Distribution of gains | How a gain is spread across roles, experience levels, tasks or teams. |
| Error cost | The consequence of an incorrect output, including correction, complaints, compensation and liability. |
| Hidden cost | A cost that does not appear on an invoice, such as review, rework or maintenance time. |
| Kirkpatrick's levels | A four-level framework for evaluating training: reaction, learning, behaviour and results. |
| Net value | Benefits valued in money minus all costs of the work. |
| Return on investment | The gain attributable to an activity, less its total cost, divided by its total cost. |
| Staggered rollout | Introducing a change to different groups at different times, so that comparison groups exist. |
| Time saved | Reduction in the time a task takes, which is a return only if output quality holds and the time is used. |
