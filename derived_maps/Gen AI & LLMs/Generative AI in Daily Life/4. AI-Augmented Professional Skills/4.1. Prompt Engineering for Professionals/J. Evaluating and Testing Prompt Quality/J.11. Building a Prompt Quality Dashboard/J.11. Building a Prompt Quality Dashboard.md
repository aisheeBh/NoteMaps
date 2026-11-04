# J.11. Building a Prompt Quality Dashboard

A bank's contact centre uses a prompt to summarise customer calls for the advisers who follow them up. The team's dashboard has fourteen tiles, and on a Monday morning every one of them is within its limit. Two weeks later a senior adviser reports that summaries have begun to omit the customer's stated vulnerability, which is a serious gap.

The dashboard had no tile for it. The tiles measured what the team had thought to measure: the pass rate on format, the length of summaries, the response time and the number of runs. Each was accurate. None of them asked whether the summaries contained what advisers needed. A dashboard shows what someone decided to watch, and its value depends on that decision.

> **Definition — Prompt quality dashboard:** a regularly updated display of selected evaluation measures for a prompt or family of prompts, with stated definitions, sources, thresholds and owners, designed to show whether quality is within limits and to trigger review when it is not.

**Why it matters**

- **Quality is otherwise invisible in use.** Between tests, a prompt's behaviour is known only from the outputs people happen to notice. A dashboard makes the state of quality routinely visible.
- **Decisions need a shared view.** Developers, reviewers and managers read the same measures, which reduces disagreement about whether something has changed.
- **A dashboard can mislead as easily as it informs.** Measures that are easy to collect tend to be shown, while the measures that matter most may be harder to obtain. The choice of tiles is therefore a decision about what counts as quality.
- **Each tile should lead to an action.** A measure that no one reviews, and no threshold triggers, is decoration.

---

## What the Dashboard Should Show

A useful dashboard covers several families of measure. Each answers a different question, and a tile from one family cannot stand in for another.

**Table 1.** Families of measure for a prompt quality dashboard, with a typical example and the caution that applies to each.

| Family | Question it answers | Example measure | Caution |
|---|---|---|---|
| Quality on criteria | Are outputs meeting the agreed criteria? | Gate pass rate on the monitoring sample, by category | Sampling must reflect current use, not last quarter's |
| Coverage of required content | Are the required items present? | Share of required items covered, sampled | Needs an up-to-date required-item list |
| Stability | Do similar inputs get similar treatment? | Share of inputs with modal agreement at or above the agreed minimum | Requires repeated runs, which cost money |
| Operations | Is the service working as expected? | Infrastructure error rate, latency, cost per output | Operational health does not show output quality |
| Feedback | What do the people who use outputs say? | Escalations, overrides and complaints per thousand uses | Silence is not approval; low volume hides trends |
| Input drift | Has the work changed? | Shift in the mix of input categories against a baseline | The baseline must be recorded and justified |

- **Quality on criteria** is the centre of the dashboard, and it should be broken down by input category, because averages hide the categories where failure concentrates.
- **Feedback** is often the earliest warning of a problem that no criterion covers. The bank's missing tile was a feedback measure in disguise: adviser comments about gaps were not counted anywhere.
- **Input drift** explains why a stable prompt can begin to fail. When the mix of calls changes, a prompt tested on the old mix may no longer be adequate.

> **Key point:** the dashboard should include at least one measure that could reveal a failure nobody has yet defined. Feedback and drift measures do this best, because they record what the criteria did not anticipate.

---

## Leading and Lagging Measures

Measures differ in when they signal a problem. A leading measure changes before a failure reaches users, and a lagging measure confirms an outcome after it has happened.

**Figure 1.** Example measures placed by whether they lead or lag, and whether they concern the prompt or the wider use (illustrative placements).

![Figure 1. Example measures placed by whether they lead or lag, and whether they concern the prompt or the wider use (illustrative placements)](fig-J11-leading-lagging.svg)

- **Leading measures** include stability, drift and the gate pass rate on a fresh sample, which can move before complaints arrive.
- **Lagging measures** include complaints and formal escalations, which confirm that harm has occurred.
- A balanced dashboard includes both, and it uses the leading measures to decide when to look more closely.

---

## Defining Each Measure

A tile without a definition will be read differently by different people. Each measure should be written down in a short specification with the following parts.

- **Name and question** — the measure's name and the question it answers, in plain words.
- **Definition** — the exact calculation, including what counts as a case, the population it covers and any exclusions.
- **Source and sample** — where the data come from, how the sample is drawn and how many items it contains. Every rate should be shown with its count.
- **Refresh and owner** — how often the value is updated and the named person accountable for it.
- **Thresholds** — the agreed limits that define within-limit, review and urgent states.
- **Action** — what the owner does when a threshold is crossed, and who must be told.
- **Retirement condition** — when the measure will be reviewed for continued use.

> **Watch out:** a measure whose definition changes without a record cannot show a trend. If the sampling frame, the criteria or the categories change, the history must be marked, or the old and new values must be re-computed on the same basis.

---

## Thresholds and Alerts

A threshold turns a number into a decision. It should be set before the measure is observed, because a threshold set after a bad week will be set to exclude it.

- **Within limits, review, urgent.** Three states, each with an agreed action, are usually enough.
- **Respect the measured variation.** A change smaller than the variation seen on repeated measurement is not a signal. A dashboard that alerts on every small movement teaches its readers to ignore alerts.
- **Use counts with rates.** A failure rate that jumps from 0 to 5 per cent on a sample of 20 is not the same as a jump on a sample of 2,000. The count should appear beside the rate.

**Figure 2.** A weekly series with an agreed threshold and the band of variation expected from repeated measurement (schematic).

![Figure 2. A weekly series with an agreed threshold and the band of variation expected from repeated measurement (schematic)](fig-J11-threshold-series.svg)

**Figure 3.** A dashboard layout for a summary prompt, with each tile showing its status in words as well as in colour (illustrative values).

![Figure 3. A dashboard layout for a summary prompt, with each tile showing its status in words as well as in colour (illustrative values)](fig-J11-dashboard-layout.svg)

**Figure 4.** From a threshold breach to a recorded decision.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    M["Measure read at its<br/>scheduled refresh"]
    C{"Beyond the agreed threshold<br/>and the measured variation?"}
    N["No action: recorded<br/>in the series"]
    O["Owner reviews the sample<br/>and the category breakdown"]
    U{"Urgent state?"}
    E["Urgent: stop or restrict use,<br/>inform the accountable lead"]
    R["Review: root cause, change<br/>or accept with a reason"]
    L["Decision recorded in the log"]

    M ==> C
    C -- "no" --> N
    C -- "yes" --> O ==> U
    U -- "yes" --> E ==> L
    U -- "no" --> R ==> L

    class M core
    class C,U key
    class N detail
    class O key
    class E caution
    class R accent
    class L good
```

---

## Reading and Designing the Display

A dashboard is read quickly and often by people with other things to do. Its design should make the important states obvious and the detail available on request.

- **Put the summary first.** A single line stating whether any measure needs review is more useful than fourteen tiles to a busy reader.
- **Show status in words as well as colour.** Colour alone fails for readers with colour vision deficiency and is lost on some displays and in some reproductions, so each status should also carry a label.
- **Show trend against a baseline.** A value means little without the level it is compared with, and the baseline should be stated.
- **Allow drill-down by category.** An overall rate can be stable while one category deteriorates, so every quality measure should be breakable by input type.
- **Limit the tiles.** A dashboard of six well-defined measures is more useful than one with thirty that nobody reads.

---

## Governance

A dashboard needs owners, a review rhythm and a record of decisions.

- **Each measure has an owner** who answers for its accuracy and acts on its thresholds.
- **A decision log** records each review, what was seen, the decision taken and the reason. Without it, the dashboard becomes a display rather than a basis for accountability.
- **Metrics are reviewed for continued relevance.** Measures that never trigger action, or that persistently mislead, are retired or redesigned.
- **Changes to definitions are versioned** like changes to a prompt, with the reason and the effect on history.

**Figure 5.** The life of a dashboard measure, from proposal to retirement.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    P["Proposed measure<br/>with a question"]
    DEF["Specification written:<br/>definition, owner, thresholds"]
    PIL["Pilot on past data<br/>and current use"]
    ADO["Adopted onto the dashboard"]
    REV["Reviewed on a fixed rhythm"]
    RET{"Still informing a<br/>decision?"}
    OUT["Retired with the reason recorded"]

    P ==> DEF ==> PIL ==> ADO ==> REV ==> RET
    RET -- "yes" --> REV
    RET -- "no" --> OUT

    class P detail
    class DEF key
    class PIL accent
    class ADO good
    class REV key
    class RET key
    class OUT caution
```

---

## Common Pitfalls

- **Vanity measures.** Counts of prompts run or outputs produced show activity, not quality, and reward volume.
- **Gaming.** When a measure becomes a target, the team may optimise the measure rather than the quality it was meant to show. Measures should be paired with checks that are hard to game, such as a fresh sample reviewed by people.
- **Aggregation that hides categories.** An overall rate can be steady while a vulnerable group of inputs fails.
- **Stale samples.** A sample drawn from last quarter's use describes last quarter's work.
- **Tiles without owners or actions.** A tile that no one owns will drift out of date, and one that triggers no action will be ignored.

> **Watch out:** a dashboard built from easily available data will show the easily available. In the case below, the missing measure was not hard to define; it had simply never been proposed.

---

## Case Study (illustrative): A Call-Summary Dashboard at a Bank

- **Situation:** Harlow Savings (illustrative) uses a prompt to summarise contact-centre calls for advisers who follow up. The dashboard has fourteen tiles, covering format, length, latency, cost and the number of runs.
- **Problem:** advisers reported that some summaries omitted customers' stated vulnerabilities, such as a bereavement or a health condition. The dashboard showed all tiles within limits.
- **Diagnosis:**
  - the dashboard had no quality-on-criteria tile for required content, and no feedback tile for adviser corrections;
  - the monitoring sample was drawn from calls handled in one month and had not been refreshed;
  - no owner had been named for the content criteria.
- **Actions:**
  1. A coverage measure for vulnerability disclosure was defined, with a sample of two hundred calls a fortnight reviewed by a trained reviewer.
  2. A feedback measure counted adviser corrections to summaries, broken down by correction type.
  3. A drift measure tracked the share of calls in each product category against the baseline, which showed a rise in a new product line.
  4. The coverage measure was given an owner in the risk team, with an urgent threshold set at any missed disclosure in a reviewed sample.
  5. Fourteen tiles were reduced to nine, with the operational tiles grouped on a separate page.
- **Result (illustrative):** the coverage measure showed the gap within the first fortnight, and the prompt was revised to place disclosures at the start of the summary. The drift measure later flagged the new product line before complaints rose.
- **Side effects / caveats:** the reviewer's time was a recurring cost, and the new measures needed a decision log to show why the tile count had changed.
- **Lesson:** the dashboard had measured activity and speed. Adding measures of what advisers needed, and naming their owner, was what made it useful.

---

## Open Questions

- **How should a team choose which measures to include?**
  - Decisions about measures are judgements about quality. Systematic methods for deciding what to watch are not established.
- **How often should a dashboard be refreshed for different kinds of measure?**
  - Refresh rates depend on the cost of sampling and the speed at which failures can harm users, and no common rule exists.
- **Can drift be detected reliably from input data alone?**
  - Changes in input mix are visible, but a change in input mix that does not change output quality is not necessarily a problem, and the link is hard to establish.

---

## Summary

- A **prompt quality dashboard** displays selected evaluation measures with definitions, sources, thresholds and owners.
- A dashboard covers quality on criteria, coverage, stability, operations, feedback and input drift; no single family is enough.
- **Feedback** and **drift** measures are the most likely to reveal failures that no criterion anticipated.
- **Leading** measures move before harm; **lagging** measures confirm it. A balanced dashboard uses both.
- Every measure needs a written **specification**: its question, definition, source, sample, owner, thresholds and action.
- Thresholds are set in advance and respect the **variation** seen on repeated measurement; counts are shown beside rates.
- Status should be shown in words as well as colour, with a summary first and drill-down by category.
- Dashboards need **owners**, a **decision log** and a regular review, and measures that inform no decision should be retired.

---

## Self-Check

1. Define a prompt quality dashboard and name two things it must have for each measure.
2. Why is a dashboard of operational measures insufficient to show prompt quality?
3. Which family of measures would most likely have revealed the bank's missing disclosure, and why?
4. Distinguish leading and lagging measures, with one example of each for a summary prompt.
5. What should a measure's specification contain?
6. Why should thresholds be set before a measure is observed?
7. A failure rate moves from 0 to 5 per cent. What additional information decides whether this is a signal?
8. Explain why colour alone is not a sufficient way to show status.
9. A tile has been unchanged for six months and no one has acted on it. What should the owner do?
10. A definition of a measure is changed mid-year. What must be recorded, and how should the history be treated?
11. Name two common pitfalls and a way to reduce each.
12. Why does a measure become less reliable as a target than as an indicator?

### Answer Key

1. A dashboard is a regularly updated display of selected evaluation measures for a prompt, with stated definitions, sources, thresholds and owners. Each measure needs a definition and an owner, and it should also have a source and sample, an agreed threshold and an action.
2. Operational measures show whether the service runs, such as errors, latency and cost, but not whether the outputs meet their criteria. A prompt can run quickly and cheaply while producing wrong or incomplete outputs.
3. A coverage measure of required content, or a feedback measure of adviser corrections, would most likely have revealed the missing disclosure. The bank had neither.
4. A leading measure, such as stability or drift, changes before harm reaches users. A lagging measure, such as complaints, confirms harm after it has occurred. For a summary prompt, a drift measure is leading and a complaint count is lagging.
5. The name and question, the exact definition, the source and sample with counts, the refresh rate and owner, the thresholds, the action on crossing a threshold, and the condition for retirement.
6. A threshold chosen after a bad period will be set to exclude it. Setting thresholds in advance keeps the decision honest and prevents the limit from following the data.
7. The count of cases behind each rate, and the variation expected from repeated measurement. A change from 0 to 5 per cent on a sample of 20 may be noise, while the same change on 2,000 cases is more likely to be real.
8. Colour is not perceived by every reader and can be lost on some displays. Status should also be shown as a word or a symbol.
9. The owner should review whether it still informs a decision. If it does, it needs an action attached; if not, it should be retired with the reason recorded.
10. The change, its reason and its effect on the history must be recorded. The old and new values should be re-computed on the same basis if possible, or the history should be marked as not comparable.
11. Vanity measures, which show activity rather than quality, can be reduced by requiring each measure to inform a decision. Gaming, where the measure becomes a target, can be reduced by pairing it with a fresh sample reviewed by people.
12. Once a measure is a target, people have an incentive to raise it directly, which may improve the number without improving the quality it stood for. As an indicator it is only observed, so it is less subject to this distortion.

---

## Glossary

| Term | Meaning |
|---|---|
| Dashboard | A regularly updated display of selected measures with definitions, thresholds and owners. |
| Decision log | A record of each review of a dashboard, what was seen, the decision and the reason. |
| Drift measure | A measure of change in the mix or nature of inputs against a recorded baseline. |
| Feedback measure | A measure built from the corrections, escalations or complaints of people who use outputs. |
| Lagging measure | A measure that confirms an outcome after it has happened. |
| Leading measure | A measure that changes before a failure reaches users. |
| Measure specification | The written definition of a measure, including its question, source, owner, thresholds and action. |
| Threshold | An agreed limit that separates within-limit, review and urgent states of a measure. |
| Vanity measure | A measure of activity that does not indicate quality. |
