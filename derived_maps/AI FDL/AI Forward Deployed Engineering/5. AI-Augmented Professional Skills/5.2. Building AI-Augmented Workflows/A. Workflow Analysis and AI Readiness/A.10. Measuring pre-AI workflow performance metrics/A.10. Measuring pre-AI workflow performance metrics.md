# A.10. Measuring pre-AI workflow performance metrics

A helpdesk team (illustrative) adopts an AI tool that drafts ticket summaries. Three months later its average handling time has fallen by a quarter, and the team celebrates. The quality lead then notices that tickets are reopening more often, and that the customers who reopen tickets are the ones with the most complicated problems.

The team had measured speed carefully and quality loosely, and it had no measurement of quality taken before the tool arrived. It could show that the work was faster, but not whether it was better, and it had no way to tell which change the tool had caused.

The lesson is that a metric is only useful as a baseline if it was defined, collected and validated before the change, and if it covers what the change might damage as well as what it might improve.

> **Definition — Performance metric:** a number that summarises an aspect of a workflow's outcome, efficiency, quality, flow or cost, produced by a stated rule for counting or timing.

> **Definition — Pre-AI baseline metric:** a performance metric measured on the workflow as it operated before any AI tool, under documented conditions, and retained as the reference for later comparison.

**Why it matters**

- A metric that is not defined before the change will be defined after it, usually in ways that favour the change.
- Efficiency metrics are easy to collect and tempting to use alone; they are blind to quality, and quality is where AI tools most often introduce hidden costs.
- The baseline sets the **minimum detectable change**: an improvement smaller than the normal variation in the baseline cannot be distinguished from chance.
- Metrics chosen to show success distort the work they measure, so the design of measurement is part of the design of the change.

---

## What a Metric Has to Do

A useful performance metric meets four requirements.

- **Relevance** — it tracks a result that matters to the people who depend on the workflow.
- **Operational definition** — it states exactly what starts the clock, what stops it, which units are counted, which cases are excluded and where the data come from.
- **Validity** — it measures what it claims to measure. A "resolution time" that ignores reopened tickets does not measure resolution.
- **Reliability** — two people applying the definition to the same records obtain the same value.

> **Watch out:** a metric with a label but no operational definition is not a metric. "Turnaround time" means something different to the person who starts the clock at receipt and the person who starts it at assignment.

### The main families of measures

Workflows are usually assessed through five families of measures, each of which hides something.

- **Lead time** — elapsed time from request to completion, as the requester experiences it.
- **Cycle time** — elapsed time from the moment work starts on a unit to its completion. It is sometimes confused with lead time, which includes waiting before work begins.
- **Processing time** — time spent actively working on a unit. Time-and-motion studies, which date back to Frederick Winslow Taylor's work on scientific management, aimed at this quantity.
- **Throughput** — units completed per period. Little's law links throughput, lead time and work in progress.
- **Quality measures** — first-time-right rate, rework rate, defect or error rate, and customer-rated quality.

> **Formula — Little's law:** average work in progress = throughput × average lead time. *Example:* if a team completes 20 requests a week and each takes on average 3 weeks from start to finish, about 60 requests are in progress at any moment. The relationship holds under stable conditions and is a useful check on data consistency.

> **Formula — Process cycle efficiency:** processing time ÷ lead time. The value is often very low where most elapsed time is waiting. Sources differ on whether the numerator is processing time or value-adding time, so any reported figure must state which was used.

**Table 1.** Common workflow metrics compared

| Metric | What it captures well | What it hides | Typical source | Main risk as a target |
|---|---|---|---|---|
| Average lead time | Requester experience | Which stage causes delay | System timestamps | Cases closed early, or split to look faster |
| Median and percentile times | Typical and tail behaviour | Causes of the tail | System timestamps | Few, if any; hard to game |
| Processing time | Effort in active work | Waiting and handoffs | Observation, self-logs | Under-reporting of active time |
| Throughput | Capacity | Quality and difficulty mix | System counts | Easy cases taken first |
| First-time-right rate | Quality at first pass | Quality of accepted work | Review records | Narrow review that passes everything |
| Reopen or rework rate | Hidden failure | Failures that never return | Ticket history | Reopen field left unset |
| Customer rating | Stakeholder experience | Internal quality | Surveys | Response bias; rating only the best cases |

---

## Choosing a Small Set of Metrics

A workflow can produce dozens of measures, and collecting all of them is costly and distracting. A small set is better, built on three principles.

1. **Pair every efficiency measure with a quality guardrail.** If the target is cycle time, the guardrail is rework or error rate. If the target is throughput, the guardrail is the first-time-right rate. The guardrail is the measure that will reveal damage if the target is achieved by cutting corners.
2. **Include a measure of the outcome that the workflow exists for.** Efficiency is a means; a claims process exists to settle claims fairly, a hiring process to fill roles well. Where the outcome is delayed, use a leading indicator and say so.
3. **Include a measure of how work is experienced** by the people who receive it and the people who do it, because a workflow can be efficient and corrosive at once.

### Why targets distort measures

When a measure is used to judge people or teams, behaviour adapts to the measure. The economist Charles Goodhart stated the idea in a 1975 article on UK monetary policy: a statistical regularity tends to break down once it is used for control. The popular form, "when a measure becomes a target, it ceases to be a good measure", is usually credited to the anthropologist Marilyn Strathern, who generalised Goodhart's idea in a 1997 paper. The mechanism is familiar in workflow settings:

- **Gaming the definition** — tickets are closed quickly and then reopened under a new number.
- **Selecting the easy cases** — the fastest items are taken first, which improves throughput while leaving the difficult work to accumulate.
- **Changing the clock** — the start point is moved so that waiting is no longer counted.
- **Narrowing the review** — checks are reduced so that first-time-right rates rise.

> **Key point:** a baseline measured on a stable workflow is more trustworthy than one measured under pressure. Before an AI pilot, measure without making the measure a target.

**Figure 1.** Pairing each efficiency target with a quality guardrail.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222

    O["Outcome the workflow<br/>exists to deliver"]
    E["Efficiency measure<br/>lead time or throughput"]
    G["Quality guardrail<br/>rework or error rate"]
    X["Experience measure<br/>requester or staff view"]
    D{"Did the efficiency gain<br/>come with a quality loss?"}
    OK["Gain is credible"]
    BAD["Gain is an artefact<br/>of the measure"]

    O ==> E
    O ==> G
    O ==> X
    E ==> D
    G ==> D
    X ==> D
    D -- "no" --> OK
    D -- "yes" --> BAD

    class O core
    class E,G,X key
    class D accent
    class OK good
    class BAD caution
```

---

## Designing the Measurement

Once the metrics are chosen, the way they are collected determines whether they can bear weight. Four design choices matter most.

### Operational definitions and clocks

Write down, for each metric, the start event, the stop event, the unit, the inclusions and the exclusions. Where the data come from a system, verify that the status fields are used consistently. Common errors include:

- **Reopened items** that receive a new identifier and are counted as new work;
- **Pauses** such as "waiting for customer" that are excluded from one team's clock but included in another's;
- **Time zones** and batch updates that misplace events by hours or days;
- **Status fields** left at their default value because nobody updates them.

### Period and conditions

A baseline must cover enough time to include the normal variation of the workflow. Weekly cycles, month-end surges, seasonal demand, staff holidays and policy deadlines all change the numbers. A baseline taken during one quiet fortnight is not representative, however carefully it is measured. The period and its conditions must be recorded with the metric, not kept in someone's memory.

### Sample size and sampling

Where data are taken from a log, all cases in the period can usually be used. Where the data are gathered by observation or timing, the sample must be large enough to estimate the typical value and its spread, and it must cover the range of case types. Rare but expensive cases need deliberate sampling; otherwise the baseline will miss the work that consumes the most time.

### Measurement error

Every metric carries measurement error. Some is random, such as a timer started a few seconds late. Some is systematic, such as a field that is never updated for a particular team. Systematic error is more dangerous because it shifts the baseline in one direction and makes the post-AI comparison look better or worse than it is.

**Figure 2.** Checks that reveal measurement error before a baseline is accepted.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    R["Raw timestamps<br/>from the system"]
    T1{"Do start and stop<br/>events exist for every case?"}
    T2{"Do reopened cases keep<br/>their original identifier?"}
    T3{"Do hand-timed samples<br/>agree with the log?"}
    F["Fix or exclude,<br/>and record the rule"]
    A["Accepted measurement<br/>for the baseline"]

    R ==> T1
    T1 -- "no" --> F
    T1 == "yes" ==> T2
    T2 -- "no" --> F
    T2 == "yes" ==> T3
    T3 -- "no" --> F
    T3 == "yes" ==> A
    F -.-> R

    class R key
    class T1,T2,T3 accent
    class F caution
    class A good
```

---

## Statistics for Baselines

Workflow times are rarely symmetrical. Most cases take a moderate time, and a minority take much longer because of rework, escalation or a missing approval. Under these conditions the arithmetic mean is a poor summary, because a few long cases pull it upwards.

- **Median** — the middle value; unaffected by a few extreme cases.
- **Percentiles** — the 90th percentile shows the tail, which is often where the customer complaints and the overtime come from.
- **Mean** — still useful for totals and for Little's law, but it must be reported alongside the median and the spread.
- **Spread** — standard deviation or interquartile range; a baseline with wide spread needs a larger sample to detect a given change.

**Worked example (illustrative figures): handling time for 300 tickets**

| Summary | Value | What it reveals |
|---|---|---|
| Mean | 11.8 minutes | Pulled upwards by a long tail |
| Median | 6 minutes | The typical ticket |
| 90th percentile | 38 minutes | The tickets that cause most of the waiting and most of the complaints |
| Share over 60 minutes | 4% | A small group worth studying separately |

*Illustrative figures.* A report that gave only the mean would suggest a typical ticket takes about twelve minutes. Most tickets take about half that, and a small group takes several times longer. An AI tool that speeds up the typical ticket may leave the tail unchanged, so the baseline must report both.

### Control charts and common-cause variation

Walter Shewhart's work on quality control in manufacturing, published in 1931, introduced the control chart: a plot of a measure over time with limits set from the observed variation. Shewhart framed the distinction in terms of chance-cause and assignable-cause variation.

Points inside the limits reflect **common-cause variation**, the normal noise of the system. Points outside the limits, or systematic patterns such as runs of points on one side of the mean, suggest **special-cause variation**, which has an identifiable reason. The practical use for a baseline is simple: a baseline should be stable before it is used. If it is not, the instability must be explained, and the baseline period adjusted.

**Figure 3.** Schematic run chart of weekly cycle time with the baseline mean and control limits. Schematic; illustrative values, not plotted from a real dataset.

![Figure 3. Schematic run chart of weekly cycle time with the baseline mean and control limits](fig-A10-baseline-run-chart.svg)

> **Watch out:** a single week after an AI pilot that looks better than the baseline is not evidence of improvement. The question is whether the post-change values fall outside the range of common-cause variation for a sustained period.

### Quantifying gains

Two measures are common in other fields and transfer to workflows with care.

- **Raw change** — post-value minus baseline value. Simple, but it ignores the starting level.
- **Relative change** — (post − baseline) ÷ baseline. Easier to compare across workflows, but unstable when the baseline is small.

Any reported gain should come with its baseline, its period, its sample size and its spread. A gain without these is a claim, not a measurement.

**Figure 4.** Choosing which summary of a baseline to report.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000

    Q{"Is the distribution skewed<br/>or does it have a long tail?"}
    M["Report median and<br/>90th percentile"]
    N["Report mean with<br/>standard deviation"]
    S["Always state sample size,<br/>period and conditions"]
    G["Baseline ready for comparison"]

    Q == "yes" ==> M
    Q -- "no" --> N
    M ==> S
    N ==> S
    S ==> G

    class Q accent
    class M key
    class N detail
    class S core
    class G good
```

---

## Reactivity and the Observer Effect

Measurement changes what is measured. People who know their work is being timed may work faster, more carefully, or differently in other ways. This phenomenon is called **reactivity**, and it has a famous, contested history.

The "Hawthorne effect" takes its name from a series of studies at the Hawthorne Works of the Western Electric Company between 1924 and 1932. The popular account holds that workers became more productive whenever they were observed, whatever the change in conditions. The accuracy of that account has been questioned.

**Study card — Levitt and List (2011)**

- **Design:** a re-analysis of the archival data from the Hawthorne illumination experiments, recovered and examined by the authors.
- **Finding:** the authors found that the popular descriptions of the data's patterns did not hold. They attributed the pattern that appears in a naive reading of the raw data to a day-of-week effect.
- **Caveat:** they did not rule out reactivity altogether, and they reported weak evidence consistent with more subtle effects.
- **Conclusion:** the classic story is weak evidence for a strong and general observer effect. Reactivity remains a plausible concern whose size is uncertain. *Contested.*

> **Definition — Reactivity:** a change in behaviour caused by awareness of being measured or observed.

> **In practice:** treat reactivity as a reason to design measurement carefully rather than as a reason to avoid it. Measure for long enough that the novelty wears off, use system logs where possible, and state in the baseline when and how observation was carried out.

A related problem is that a metric announced as a target changes behaviour in the same way that observation does. The baseline must be collected before the target is set.

**Figure 5.** Checking whether observation has distorted the baseline.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    O["Observation or timing<br/>begins"]
    E["Early weeks<br/>most aware of measurement"]
    L["Later weeks<br/>novelty has worn off"]
    C{"Do early and late weeks differ<br/>beyond normal variation?"}
    W["Suspect reactivity<br/>and report it"]
    B["Baseline taken from<br/>the stable period"]

    O ==> E
    O ==> L
    E -.-> C
    L ==> C
    C -- "yes" --> W
    C == "no" ==> B

    class O core
    class E detail
    class L key
    class C accent
    class W caution
    class B good
```

---

## Case Study (Illustrative): Recalibrating a Helpdesk Baseline

- **Situation:** an IT helpdesk planned a pilot of AI-assisted ticket summaries. The team's headline baseline was an average handling time of 11.8 minutes and a customer satisfaction score of 4.2 out of 5 (illustrative figures).
- **Problem:** the quality lead wanted to know whether a reopened ticket counted as a failed resolution. The team's reopen rate came from a field that agents often did not update, so it was not a reliable measure.
- **Diagnosis:**
  1. The mean hid a long tail: the median was about six minutes, and the 90th percentile about 38 minutes (illustrative figures).
  2. The reopen rate reported in the dashboard was 9 per cent, computed from the field. A recount from the full ticket history gave 14 per cent (illustrative figures).
  3. The baseline period had been a quiet fortnight. Month-end data showed a surge with longer handling times.
  4. Some tickets were closed and reopened under a new identifier, so the same problem was counted twice as fast work.
- **Actions:**
  1. Replace the mean with the median and 90th percentile as the primary speed measures.
  2. Compute reopen rate from ticket history, using the original identifier.
  3. Extend the baseline to eight weeks including one month-end.
  4. Add a guardrail pair: reopen rate and satisfaction, with the same definitions as the efficiency measures.
  5. Record the conditions: staffing level, product release dates and the ticket categories in scope.
- **Result:** the revised baseline gave a different picture. Speed for the typical ticket was as before, the tail was longer than reported, and the quality baseline was worse than the dashboard had shown. The pilot's success criteria were rewritten to require no increase in reopen rate.
- **Side effects and caveats:** the recount delayed the pilot by three weeks, and the eight-week baseline still missed the annual peak in demand.
- **Lesson:** a baseline must be validated before it is used. A measure that looks precise can be systematically wrong, and an efficiency gain announced without its guardrail can be a loss.

---

## Common Errors in Baseline Measurement

- **Measuring only what is easy.** Timestamps are easy; judgement quality is not. Acknowledge the gap rather than letting easy measures stand for hard ones.
- **Reporting averages alone.** Always accompany a mean with a median, a percentile and a spread.
- **Switching definitions.** A metric redefined after the baseline is a different metric; keep the original definition and add the new one separately.
- **Mistaking a rate for a count.** Ten reopened tickets in a week means little without the denominator.
- **Ignoring the sample's composition.** A baseline dominated by simple cases will overstate the gains a tool achieves on complex ones.

---

## Open Questions

- **How should quality be measured in knowledge work without a gold standard?**
  - Expert ratings are costly and disagree; automated checks miss what matters. The reliability of expert judgement in such settings is a research question in its own right.
- **How long must a baseline be to detect a meaningful change?**
  - The answer depends on the variance and the size of change sought; general rules are not well established for most workflows.
- **Do guardrails catch the damage AI causes?**
  - Some harms, such as a gradual loss of expertise among staff, may not appear in any short-term metric. Evidence on long-term effects is limited.
- **Can a measure be used as a target without distorting it?**
  - The evidence suggests distortion is common, but how much depends on the stakes, the design of incentives and the transparency of the measure.

---

## Summary

- A **performance metric** needs an operational definition, validity and reliability; a label is not enough.
- The main families are **lead time, cycle time, processing time, throughput** and **quality**, and each hides something the others reveal.
- **Little's law** (work in progress = throughput × lead time) is a consistency check; **process cycle efficiency** shows how much of the elapsed time is spent working, with its formula stated.
- Pair every **efficiency** measure with a **quality guardrail** and an **experience** measure; the guardrail is what reveals gaming.
- When measures become targets, behaviour adapts; the tendency is often summarised as the measure ceasing to be good when it becomes a target.
- Use the **median, percentiles and spread** alongside the mean, because workflow times are skewed.
- A baseline should be **stable** before use; **control charts** separate common-cause from special-cause variation.
- **Reactivity** is plausible but its size is contested; the classic Hawthorne evidence has been re-analysed and found weaker than popularly believed.
- **Measurement error** is systematic as often as random; validate timestamps, identifiers and fields before accepting a baseline.

---

## Self-Check

1. Write an operational definition for "resolution time" that handles reopened tickets.
2. Distinguish lead time, cycle time and processing time with a workplace example for each.
3. A team completes 20 requests a week, and each takes an average of three weeks. Using Little's law, how many requests are in progress on average? What does the answer suggest about the process?
4. Why might a low process cycle efficiency be informative, and what must be stated when reporting it?
5. Choose one efficiency measure for a claims process and propose two guardrails. Justify each choice.
6. Explain how a metric can be gamed without any person acting dishonestly.
7. Why is the mean a poor summary of a skewed workflow, and what should be reported instead?
8. What is the difference between common-cause and special-cause variation, and why does it matter before an AI pilot?
9. A pilot shows a 20 per cent improvement in one week. What further evidence would you need before concluding the tool caused it?
10. Describe the Levitt and List re-analysis of the Hawthorne illumination data and what it does and does not establish.
11. What systematic measurement errors are common in ticket systems, and how would you detect them?
12. Explain why a baseline gathered during a quiet fortnight can mislead, and what should have been done instead.
13. Why should a metric be defined before it is announced as a target?
14. Critique the claim: "Our average handling time fell by 25 per cent, so the tool is working." Identify at least three weaknesses and propose a better evaluation design.

### Answer Key

1. For example: "Time from the first customer request to the moment the ticket is closed for the last time, using the original identifier. Reopened tickets continue the same clock, and pauses for customer response are recorded separately." The key features are a start event, a stop event, a rule for reopening and an explicit rule for pauses.
2. Lead time is request-to-delivery, the requester's experience. Cycle time is from starting work to completion. Processing time is active work alone. Example: a request waiting five days in a queue, then two days of work and one day of review, has a lead time of eight days, a cycle time of three days and a processing time of perhaps two.
3. About 60 requests (20 × 3). This suggests that a large share of the work is waiting, or that the workflow carries a large backlog that should be examined.
4. It shows that most elapsed time is waiting rather than work, which points to where improvement might be found. The formula must be stated because sources differ on whether the numerator is processing time or value-adding time.
5. An example efficiency measure is median cycle time. Guardrails might be rework rate, to detect hidden quality loss, and a stakeholder rating of claim fairness, to detect damage to the outcome. Each guardrail is chosen because it would reveal the specific harm that speed might cause.
6. Definitions can be adjusted, for example by starting the clock later or splitting one item into several. Workers following reasonable local incentives can produce the same effect, such as taking the easiest cases first.
7. Because a few long cases pull the mean upwards and the mean describes almost none of the typical cases. Report the median, the 90th percentile and a spread measure, together with the mean where totals matter.
8. Common-cause variation is the normal noise of a stable system; special-cause variation has an identifiable reason. A baseline containing special causes is unstable, and comparing a post-AI value with it is unreliable until the cause is understood.
9. Evidence of stability over a longer period, a comparison with a control group not using the tool, checks that the measure has not changed definition, and a check that the week was not unusual in volume or staffing.
10. The authors re-analysed archival data and found that the popular descriptions of the data did not hold; they attributed the apparent pattern to a day-of-week effect. They did not rule out reactivity and reported weak evidence of subtler effects. It does not establish that observation reliably changes behaviour, nor that it does not.
11. Common errors include reopened tickets with new identifiers, status fields left unset, pauses counted inconsistently and time-zone or batch-update misplacement. Detect them by checking that start and stop events exist for every case, tracing reopened tickets, and comparing a hand-timed sample with the log.
12. The quiet period may not represent normal volume, staffing or the tail of complex cases. The baseline should have covered a full cycle including peaks, with conditions recorded.
13. Defining the metric first prevents the definition being chosen to flatter the change. Once a metric is a target, behaviour adapts to it, so a baseline gathered afterwards cannot be trusted.
14. Weaknesses include: mean rather than median, which may hide a tail; no guardrail for quality, so speed may come from cutting corners; no check of whether the case mix changed; possible reactivity during the pilot; and no delayed measure of reopening or customer outcomes. A better design compares median and tail times against a stable baseline, pairs them with reopen rate and satisfaction, uses a comparison group where possible and measures over a full seasonal cycle.

---

## Glossary

| Term | Meaning |
|---|---|
| Common-cause variation | Normal, expected variation arising from the system itself. |
| Control chart | A plot of a measure over time, with limits set from observed variation. |
| Cycle time | Elapsed time from starting work on a unit to completing it. |
| Goodhart's law | The tendency for a measure to lose its value when it becomes a target. |
| Guardrail metric | A measure that detects harm an efficiency target might cause. |
| Lead time | Elapsed time from a request to its completion, as experienced by the requester. |
| Little's law | Average work in progress equals throughput multiplied by average lead time. |
| Measurement error | Difference between a recorded value and the true value; random or systematic. |
| Median | The middle value of a set of observations. |
| Minimum detectable change | The smallest change a baseline and sample could reliably distinguish from noise. |
| Operational definition | A precise rule for what a metric measures and how it is collected. |
| Percentile | The value below which a stated share of observations falls. |
| Process cycle efficiency | Processing time divided by lead time, expressed as a share. |
| Processing time | Time spent actively working on a unit. |
| Reactivity | Change in behaviour caused by awareness of being observed or measured. |
| Special-cause variation | Variation with an identifiable reason, outside the normal pattern. |
| Throughput | Number of units completed in a period. |
| Work in progress | Number of units started but not yet completed at a point in time. |
