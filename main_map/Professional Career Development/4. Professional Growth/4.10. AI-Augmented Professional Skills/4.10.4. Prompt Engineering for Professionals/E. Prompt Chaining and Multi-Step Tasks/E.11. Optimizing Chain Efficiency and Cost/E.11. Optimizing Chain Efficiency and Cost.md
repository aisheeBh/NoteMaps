# E.11. Optimizing Chain Efficiency and Cost

An insurance claims unit runs a chain of seven stages on every incoming claim. When the chain is first released, the monthly bill for model use is far higher than the team's estimate. The run time for a batch of overnight claims has also grown until the morning review starts before the batch finishes. Nobody can say which stage is responsible.

An audit of the calls shows something more specific. Four of the seven stages receive the entire claim file every time, including scanned notes that no stage uses, and that two stages that could run side by side are run one after the other. The chain was correct, but it was built without any view of what each stage consumed.

Efficiency in a chain means getting the same correct result with less time, less computing and less money, and with fewer points of failure. Where a chain's cost and time come from, the design changes that usually reduce them, and how to make each change without weakening the checks that justify the chain are set out below.

> **Definition — Chain efficiency:** the ratio of useful, validated results to the time, computing and money a chain consumes, measured per item or per batch.

**Why it matters**

- Cost and time scale with the number of calls and the amount of text each call receives, so a small design choice repeated across thousands of items becomes a large expense.
- Optimisation that removes a check saves money by making the output less trustworthy, which is a loss, not a saving.
- Efficiency is a property of the whole chain. A cheap stage that causes many retries can make the chain more expensive than an expensive stage that succeeds first time.

---

## Measuring Before Changing

- **Measure per stage**, not per chain: calls, input size, output size, elapsed time and retries, for each stage on the same sample.
- **Measure per item class**: a cheap average can hide a few items that consume most of the cost, usually the long or unusual ones.
- **Measure quality alongside cost**: every saving is recorded with the error rate on the standing test set before and after the change.
- **Keep the baseline**: the measurements taken before any change are retained, so that a later regression can be compared with the design it replaced.

> **In practice:** a stage that is cheap per call but retried on a tenth of items is usually more expensive than a stage that is dearer per call and succeeds first time.

## Where Cost and Time Come From

- **Number of calls** — each stage, retry, repair and judge call is a separate request with its own overhead.
- **Size of each input** — each call is charged and slowed according to the text it receives, so repeated long context is the most common waste.
- **Size of each output** — long outputs take longer to produce, and a stage that returns more than its successor uses adds cost for nothing.
- **Sequence** — stages that could run at the same time are often run one after another, adding waiting time without adding cost.
- **Retries** — a failing stage that is retried several times can cost more than the stage it was meant to protect.

**Figure 1.** The main drivers of cost and time in a chain (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    COST["Cost and time of a run"]
    CALLS["Number of calls<br/>stages, retries, judges"]
    SIZE["Size of inputs<br/>repeated context"]
    OUT["Size of outputs<br/>unused fields"]
    SEQ["Sequence<br/>independent stages in a row"]
    RET["Retries<br/>repeats of a failing stage"]
    M1["Fewer calls where<br/>tests show no loss"]
    M2["Pass records, not sources"]
    M3["Trim outputs to what<br/>the next stage uses"]
    M4["Run independent stages<br/>in parallel"]
    M5["Fix the failing stage<br/>rather than repeat it"]

    COST ==> CALLS
    COST ==> SIZE
    COST ==> OUT
    COST ==> SEQ
    COST ==> RET
    CALLS --> M1
    SIZE --> M2
    OUT --> M3
    SEQ --> M4
    RET --> M5

    class COST core
    class CALLS,SIZE,OUT,SEQ,RET key
    class M1,M2,M3,M4,M5 good
```

---

## Passing Less Text

The commonest saving is to stop resending the source. A stage that needs only the extracted facts should receive the facts, and a stage that needs the source should receive only the sections that the task requires.

**Figure 2.** Resending the full source at every stage, compared with reading the source once and passing the record (schematic).

![Figure 2. Resending the full source at every stage, compared with reading the source once and passing the record](fig-E11-context-passing.svg)

- A record passed onward is usually a small fraction of the source. Its completeness, not its size, is the constraint.
- Before removing text from a stage, test the stage on a sample where the removed text was used. A stage that depends on an omitted clause will fail silently otherwise.
- Keep the source reachable by reference, so that a later check can open the original when the record is challenged.

> **Watch out:** trimming the input can remove the context that makes a rule correct. Measure the error rate before and after the change on the same sample, not only the cost.

---

## Running Stages in Parallel

Independent stages, which do not need each other's outputs, can run at the same time. Anthropic's guidance on building effective agents, published on 19 December 2024, describes parallelisation as a workflow in which "LLMs can sometimes work simultaneously on a task and have their outputs aggregated programmatically." It gives two variations: sectioning, in which independent subtasks run in parallel, and voting, in which the same task runs several times to obtain diverse outputs.

**Figure 3.** Three independent checks run in parallel on one record, and a code join combines their results (schematic).

![Figure 3. Three independent checks run in parallel on one record, and a code join combines their results](fig-E11-parallel-join.svg)

- Parallel runs shorten elapsed time. They do not reduce the number of calls, and they can increase the rate at which requests are made, which some services limit.
- The join is code, and it must define what happens when one branch fails before the others have finished.
- Voting multiplies cost for a measured gain. It should be used only where the gain has been shown on the task.

---

## Choosing a Model Setting for Each Stage

Not every stage needs the same capability. Extraction of a plain field may be served well by a simpler configuration than a judgement that weighs competing evidence. The choice should be made per stage, on evidence.

**Figure 4.** Deciding whether a stage can use a less capable configuration (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    S["Stage under review"]
    Q1{"Is the task a literal<br/>extraction or format change?"}
    Q2{"Does the stage weigh<br/>competing evidence?"}
    T1["Test the lighter setting on<br/>the stage's full sample"]
    Q3{"Error rate within the<br/>agreed limit on every stratum?"}
    USE["Use the lighter setting<br/>and monitor its error rate"]
    KEEP["Keep the current setting"]

    S ==> Q1
    Q1 -- "yes" --> T1
    Q1 -- "no" --> Q2
    Q2 -- "yes" --> KEEP
    Q2 -- "no" --> T1
    T1 ==> Q3
    Q3 -- "yes" --> USE
    Q3 -- "no" --> KEEP

    class S core
    class Q1,Q2,Q3 accent
    class T1 key
    class USE good
    class KEEP detail
```

> **Remember:** a cheaper setting that is tested only on easy cases will look successful and fail on the cases that matter. Stratify the test by difficulty and by category.

---

## Caching and Reuse

- **Identical requests** — when the same stage receives an identical input under identical settings, the earlier output can be reused, provided the cache key includes the prompt version and the model version.
- **Shared prefixes** — where many calls begin with the same long instructions, providers and tools may offer ways to reuse the shared part. Whether this helps depends on the service, so it should be measured rather than assumed.
- **Stored results** — a result computed once, such as a classification of a standard document, can be stored and reused, with an expiry date that forces re-checking when the source changes.

> **Watch out:** a cache can serve a stale answer after a prompt or model change if its key does not include the version. A silent cache hit is a fault that no stage will report.

**Figure 5.** Deciding whether a stage's output may be reused (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    R["Stage about to run"]
    K["Build key: input, settings,<br/>prompt version, model version"]
    H{"Stored output for<br/>this key exists?"}
    AG{"Stored output younger<br/>than the expiry rule?"}
    USE["Reuse stored output<br/>and log the reuse"]
    RUN["Run the stage"]
    ST["Store output with key,<br/>time and validation status"]

    R ==> K ==> H
    H -- "no" --> RUN
    H -- "yes" --> AG
    AG -- "yes" --> USE
    AG -- "no" --> RUN
    RUN ==> ST

    class R core
    class K key
    class H,AG accent
    class USE good
    class RUN detail
    class ST key
```

---

## Reducing Retries

- Retries should be bounded per item and per batch, with a stated limit.
- Count retries by stage. A stage that accounts for most retries is the first candidate for repair, not for a larger budget.
- Prefer a repair with the validator message to a blind retry, because it changes the input to the model.

---

## Worked Example (illustrative): The Claims Chain

- **Situation:** the claims unit, "Ashgrove Mutual" (illustrative), runs seven stages on every claim.
- **Findings from the audit of calls:**
  - four stages received the whole claim file, including scanned notes that none of them used;
  - two independent checks ran one after the other;
  - one stage was retried up to five times on items where its output was an empty list, which the retry could not change.
- **Changes:**
  1. Stages were given only the sections they used, and the extraction stage wrote a record that later stages read.
  2. The two independent checks were run in parallel, with a code join.
  3. The empty-list case was changed from a retry to a labelled "no items found" result.
  4. The lighter setting was tested on the extraction stage and kept only where its error rate on every category was within the agreed limit.
- **Result (illustrative):** the overnight batch finished before the review began, and the monthly use fell well below the original forecast. Error rates on the saved test set were unchanged for the stages that had been modified.
- **Lesson:** most of the saving came from removing text that no stage used, and most of the risk came from the one change that was not tested per category.

---

## Open Questions

- **How should efficiency be weighed against accuracy when the two conflict?**
  - Organisations set their own thresholds, and the right level of risk for a given task is a judgement rather than a measurement.
- **Will providers' pricing and caching features change the trade-offs?**
  - Such features change often. Design choices that depend on them should be reviewed when they change.
- **How should the cost of review be counted?**
  - Human review is often the largest cost in a chain, but it is seldom included in the efficiency measure.

---

## Summary

- Cost and time come from **the number of calls**, **the size of inputs and outputs**, **sequence** and **retries**.
- The commonest saving is to **stop resending the source** and pass the record, after testing that the record is complete.
- Run **independent stages in parallel** and join the results in code; parallelisation shortens time, not the number of calls.
- Choose a **model setting per stage** on evidence, and stratify the test by difficulty and category.
- **Cache** only with versioned keys, and treat a silent cache hit as a possible fault.
- Replace **blind retries** with repairs that change the input, and fix the stage that causes most retries.
- Efficiency that removes a check is a loss; measure error rates before and after every change.

---

## Self-Check

1. Define chain efficiency and name the four main drivers of cost and time.
2. Why is repeated long context the most common source of waste?
3. What must be tested before a stage stops receiving part of its input?
4. Describe what Anthropic's 2024 guidance says about parallelisation, including its two variations.
5. Why does parallelisation not reduce the number of calls?
6. What does a parallel join need to define?
7. Why is a cheaper model setting that is tested only on easy cases misleading?
8. How should a cache key be built, and what is the risk of a silent cache hit?
9. Why might a blind retry be wasteful, and what should replace it?
10. In the claims example, which change produced most of the saving, and which change carried the most risk?
11. A team proposes to remove a check to save time. What would you ask them to measure first?
12. Design a plan to reduce the cost of a chain by a meaningful share without increasing its error rate on a saved test set.

### Answer Key

1. Chain efficiency is the ratio of useful, validated results to the time, computing and money a chain consumes. The main drivers are the number of calls, the size of inputs and outputs, the sequence of stages and retries.
2. Each call is charged and slowed by the text it receives, so repeating a long source at every stage multiplies the cost of the same content.
3. The stage's error rate on a sample where the removed text was used must be measured before and after the change, across the relevant categories.
4. It describes parallelisation as a workflow in which LLMs can work simultaneously on a task and have their outputs aggregated programmatically. Sectioning runs independent subtasks in parallel; voting runs the same task several times for diverse outputs.
5. Each call is still made, so the count is unchanged; parallelisation reorders the calls to reduce elapsed time.
6. It must define how the results are combined and what happens when one branch fails before the others finish.
7. The cheaper setting may fail on harder or rarer cases, which the easy sample does not include. Stratifying by difficulty and category reveals this.
8. The key should include the input, the settings, the prompt version and the model version. A silent hit after a prompt or model change serves an answer produced by a different process, and nothing reports it.
9. A blind retry sends the same input and so often reproduces the same failure, which costs time and money without changing the outcome. A repair that includes the validator message changes what the model receives.
10. Removing text that no stage used produced most of the saving. The change with most risk was the switch to a lighter setting, which had to be tested category by category.
11. Ask them to measure the error rate that the check currently catches, the consequence of the errors it catches, and the saving the removal would produce, all on the saved test set, before any change is released.
12. For example: measure the cost per stage on a saved set; remove unused context and test completeness; parallelise independent checks with a defined join; test lighter settings stratified by category and keep only those within the limit; replace retries with repairs; re-run the full saved set and confirm error rates are unchanged per stratum before release.

---

## Glossary

| Term | Meaning |
|---|---|
| Cache key | The combination of inputs, settings and versions that identifies a reusable result. |
| Chain efficiency | Useful, validated results per unit of time, computing and money. |
| Join | The code step that combines the outputs of parallel branches. |
| Parallelisation | Running independent stages at the same time and aggregating their outputs. |
| Repair | A corrective request that includes the failure message, so the input to the model changes. |
| Sectioning | Parallelisation in which independent subtasks run at the same time. |
| Voting | Parallelisation in which the same task is run several times to obtain diverse outputs. |
