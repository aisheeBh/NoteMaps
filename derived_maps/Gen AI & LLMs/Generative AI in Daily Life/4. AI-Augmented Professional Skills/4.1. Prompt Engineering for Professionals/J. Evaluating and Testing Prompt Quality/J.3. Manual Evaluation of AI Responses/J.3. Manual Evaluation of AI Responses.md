# J.3. Manual Evaluation of AI Responses

On Monday a product manager reads twenty replies from a new prompt and says they are fine. By Friday a customer complaint shows that every reply about refund timing in one product line has been wrong for a week. The twenty replies she read happened to come from the product lines that were simple to answer.

Nothing in her reading was careless. The sample was the problem, and the reading had no record that would have shown it. Manual evaluation is the discipline of reading outputs carefully, on a sample chosen on purpose, and recording what was found in a form that others can check and that can grow into decisions.

> **Definition — Manual evaluation:** the reading of model outputs by a person against stated criteria, on a deliberately designed sample, with each verdict and its reasons recorded so that the findings can be reviewed, aggregated and acted on.

**Why it matters**

- **Some qualities can only be read.** Whether a reply addresses the question asked, whether a summary weighs risks sensibly and whether an explanation would mislead a particular customer are judgements automated checks do not make reliably.
- **Reading finds failures nobody predicted.** Automated checks test the failures someone thought of in advance. Careful reading surfaces the ones nobody expected, which is often where the most serious problems lie.
- **Reading is the reference for everything else.** Any automatic score is only as good as its agreement with people who read the outputs carefully.
- **Reading is slow and easily done badly.** It is one of the most expensive forms of evaluation, and one of the most often done without a plan.

---

## What Reading Sees and What It Misses

A careful reader can check several things that automated methods cannot. They can notice that a reply answers an adjacent question rather than the one asked. They can see that a summary is accurate in every sentence but gives a misleading overall impression. They can judge whether an explanation would make sense to the person who will read it. These are judgements about meaning, relevance and context.

Reading has equally clear limits. It is slow, so it covers few outputs. It is inconsistent unless the reader has been given a clear procedure. It is affected by the reader's mood, expectations and fatigue. And readers tend to notice what they are primed to notice. A reader who has just been told that a model often invents citations will check citations and miss a wrong dosage. The method is strong on what is unexpected and weak on what is systematic, which is why the two are used together.

> **Key point:** reading is the instrument for discovering failures; automated checks are the instrument for monitoring them once they are known. Confusing the two is the most common error in this area.

**Study card — Chiang and Lee (2023), "Can Large Language Models Be an Alternative to Human Evaluations?" (ACL 2023)**

- **Design:** the authors asked language models to answer the same evaluation instructions and questions that human evaluators received, for open-ended story generation and for adversarial attack outputs, and compared the results with expert human judgements.
- **Finding:** the authors reported that the model-based evaluations agreed with the expert judgements on which texts were better, and that the results were stable across different formatting of the instructions.
- **Significance:** the authors began from the observation that human evaluation is hard to reproduce and that its quality is often unstable. Their work shows that the reference point for any alternative method is careful human judgement, which must be obtained and recorded first.
- **Caveat:** the comparison concerned relative rankings on two tasks. It does not establish agreement on absolute scores or on other tasks.

---

## Designing the Sample

The most important decision in manual evaluation is what to read. A convenient sample, such as the most recent outputs or the ones the author tried, answers a question about convenience. A designed sample answers a question about use.

- **Random sampling** from real use gives an unbiased picture of what users receive, and is the baseline for claims about typical quality.
- **Stratified sampling** divides the outputs into groups defined by input type, such as product line, customer segment, length or difficulty, and samples from each group. It ensures that rare but important groups are read.
- **Deliberate oversampling** of hard or high-risk inputs gives more reading to the cases where failure is most costly. Its results must be re-weighted before they are reported as a rate for all use.

**Figure 1.** How a designed sample can differ from the population of outputs it represents (illustrative figures).

![Figure 1. How a designed sample differs from the population of outputs it represents (illustrative figures)](fig-J3-stratified-sample.svg)

### How many to read

A sample gives an estimate, and the estimate has a margin. For a proportion estimated from a random sample, a common approximation for the 95 per cent margin is:

> **Formula — Approximate 95 per cent margin for a proportion:** margin = 1.96 × √(p × (1 − p) ÷ n), where *p* is the estimated proportion of outputs that pass and *n* is the number of outputs read.

> **Example (illustrative):** if 80 of 100 sampled replies pass, p is 0.8 and the margin is 1.96 × √(0.8 × 0.2 ÷ 100) = 1.96 × 0.04 = 0.078. The pass rate is therefore about 80 per cent, plus or minus 8 percentage points. Reading 400 replies with the same result would narrow the margin to about 4 points.

The approximation works best for moderate samples and proportions away from the extremes. It is a planning tool, and it assumes a random sample. A stratified or deliberately chosen sample needs its own calculation, and its rates must not be reported as if they came from a random sample.

**Figure 2.** The approximate margin of error for a pass rate near 50 per cent, by number of outputs read (computed from the formula above).

![Figure 2. The approximate margin of error for a pass rate near 50 per cent, by number of outputs read](fig-J3-margin-by-sample.svg)

> **Watch out:** a narrow margin measures how precisely a rate is estimated, not whether the sample represents use. A precise estimate from the wrong sample is precisely wrong.

---

## A Reading Protocol

A protocol is a fixed sequence of steps that every reader follows. It turns a personal habit into a repeatable procedure, which is what makes results comparable across readers and across time.

1. **Read the input and the criteria first.** The reader must know what the reply was asked to do and what counts as a pass before reading the output.
2. **Read the output once, in full,** without consulting the prompt author's notes or the expected answer, unless the criteria require a comparison.
3. **Record a verdict on each criterion,** using only the categories defined in advance, such as pass, fail or cannot tell.
4. **Locate the first failure** and quote the part of the output that caused it, so that the verdict can be checked by someone else.
5. **Assign a severity** where the criteria define one, such as minor, material or critical.
6. **Mark uncertain cases** for second reading rather than forcing a verdict.
7. **Note anything unexpected** in a free-text field, even if it does not fit a criterion. Unexpected observations are the raw material for discovering new failure types.
8. **Stop at a set time or number of outputs** and rest before continuing, so that the later verdicts are not systematically worse.

> **Watch out:** the first output a reader sees sets an expectation for the next. A reader who finds a good reply early tends to read the next one more generously. Shuffling the order of outputs within a session reduces this effect.

**Figure 3.** The reading protocol as a decision path, including the route for uncertain cases.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    I["Read input and criteria"]
    O["Read the output once, in full"]
    V{"Verdict clear on<br/>every criterion?"}
    F["Locate and quote<br/>the first failure"]
    U["Mark for second reading<br/>with a stated reason"]
    N["Record notes on<br/>anything unexpected"]
    R["Record the verdict row"]
    B{"Batch time or count<br/>reached?"}
    REST["Rest, then continue<br/>in shuffled order"]

    I ==> O ==> V
    V -- "yes" --> R
    V -- "no" --> U
    R ==> F
    U ==> N
    F ==> N
    N ==> B
    B -- "no" --> O
    B -- "yes" --> REST

    class I,O key
    class V,B key
    class F detail
    class U caution
    class N accent
    class R good
    class REST core
```

---

## Open Coding: Letting the Failures Name Themselves

Predefined categories are necessary for measurement, but they are also a limit: a reader who has only the categories can record only what they describe. Open coding is a method borrowed from qualitative research. The reader writes a short free-text description of each failure, and the descriptions are then grouped into categories that emerge from the material.

**Table 1.** Predefined categories compared with open coding.

| Attribute | Predefined categories | Open coding |
|---|---|---|
| Starting point | A list of failure types written in advance | Free-text notes on each failure |
| Strength | Consistent, quick to tally, comparable over time | Finds failure types nobody anticipated |
| Weakness | Blind to unanticipated failures | Slow to organise; categories can drift between coders |
| Best use | Monitoring known failure types | Discovering failure types in a new prompt or domain |

The working procedure has four stages.

- **Note** each failure in one sentence that says what was wrong and what it would cost.
- **Group** notes that describe the same kind of failure, working through a set of outputs before naming any group.
- **Name and define** each group in one line, with a clear example and a clear non-example.
- **Count** the groups and check whether new notes still fall into existing groups. When new failures stop producing new groups, the taxonomy is stable enough for use.

**Figure 4.** The open coding loop from failure notes to a stable failure taxonomy.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    N["Write one-sentence<br/>failure notes"]
    G["Group notes that describe<br/>the same kind of failure"]
    D["Name and define<br/>each group"]
    C["Count groups and<br/>check the new notes"]
    NEW{"Do new notes<br/>create new groups?"}
    T["Stable taxonomy<br/>for monitoring"]

    N ==> G ==> D ==> C ==> NEW
    NEW -- "yes" --> G
    NEW -- "no" --> T

    class N detail
    class G key
    class D accent
    class C key
    class NEW caution
    class T good
```

**Figure 5.** Failure counts by category from an illustrative reading of 120 replies.

![Figure 5. Failure counts by category from an illustrative reading of 120 replies](fig-J3-failure-taxonomy.svg)

> **Watch out:** a taxonomy built by one reader from one batch reflects that reader's attention. Two readers should code a shared batch independently, and their categories should be reconciled before counts are compared.

---

## Recording the Reading

A reading is useful only if it can be examined later. The record should allow someone who was not present to see what was read, how it was judged and why.

- **The input identifier** and the version of the prompt that produced the output.
- **The output** itself, or a stable reference to it.
- **The verdict on each criterion,** in the defined categories.
- **The quoted passage** that caused the first failure.
- **The failure category** and severity, if the taxonomy has been defined.
- **The reader's identifier** and the date.
- **Free-text notes,** kept separate from the verdict.

**Worked example (illustrative): one row of a reading log**

| Field | Entry |
|---|---|
| Input | Refund query, product line C, 14 March |
| Prompt version | 2.3 |
| Verdicts | Relevance pass; completeness fail; format pass; policy pass |
| First failure | "Refunds are processed within five days" — the policy says ten working days |
| Category | Missed or wrong policy detail |
| Severity | Material |
| Reader and date | Reader B, 18 March |

> **Example:** the row shows what happened, but also what would have been missed by a summary that recorded only "pass" or "fail". The quoted passage lets a second reader check the verdict in a minute.

---

## From Readings to Decisions

A reading has value only when it changes something. Its findings usually lead to one of three outcomes.

- **A new criterion** when a failure type recurs and no criterion covers it.
- **New test inputs** when a failure appears in a kind of input the test set does not contain.
- **A change to the prompt** when the cause of a failure can be located in the wording, the context or the examples.

The first two are decisions about measurement; the third is a decision about the prompt. All three should be recorded with the readings that prompted them.

---

## Case Study (illustrative): Reviewing Replies at a Pensions Helpline

- **Situation:** a pensions helpline with about thirty advisers piloted an AI prompt to draft written replies to members' questions. Advisers were to check every draft before sending, but the pilot was meant to show whether the drafts were reliable enough to send with lighter checks.
- **Problem:** the team's early judgement was that the drafts were "good". The advisers said the drafts read well and rarely needed editing, but a member wrote to complain that a reply had given the wrong age for a benefit.
- **Diagnosis:**
  - the pilot reviews had been done on the first ten drafts each adviser saw, which were mostly about contribution statements and simple enquiries;
  - no review had covered questions about early retirement or transfers, which were the most error-prone topics;
  - the reading had recorded only pass or fail, so the pattern was invisible.
- **Actions:**
  1. The team drew a stratified sample: a random subset of all drafts, plus deliberate oversampling of early retirement and transfer questions.
  2. Two advisers read a shared batch of forty drafts independently, using the protocol and recording the first failure with a quotation.
  3. They open-coded the failures, which produced seven categories. The largest was a missing condition on a benefit, and the second was an outdated age threshold.
  4. The categories became two new criteria and a set of test inputs for early retirement questions.
- **Result (illustrative):** the reading found the age-threshold error in the transfer and early retirement stratum, where the random sample alone would have found it in only a few cases. The team kept advisers checking drafts on those topics and relaxed checks on contribution statements.
- **Side effects / caveats:** the deliberate sample needed re-weighting before reporting a rate for all drafts, and the oversampling took advisers' time from other work.
- **Lesson:** the sample decided what the team could see. Reading was valuable only because it was designed, recorded and coded.

---

## Open Questions

- **How many readers and how many outputs are enough for a stable taxonomy?**
  - The answer depends on how varied the outputs are, and no general rule has been established.
- **How much of reading can be replaced by automated checks once a taxonomy is stable?**
  - Known failure types can be monitored automatically, but new types still need people to read. The balance is not settled.
- **Do readers who know the prompt's intended behaviour miss its failures?**
  - Familiarity may help readers see intended behaviour and may cause them to overlook deviations. The size of this effect in practice is not well measured.

---

## Summary

- **Manual evaluation** is careful reading of outputs against criteria, on a designed sample, with verdicts and reasons recorded.
- Reading sees meaning, relevance and context that automated checks miss, but it is slow, inconsistent without a protocol and blind to what it is not primed to see.
- Chiang and Lee (2023) reported that model-based evaluation can agree with expert judgements on relative rankings, which makes careful human reading the reference point.
- The **sample** decides what can be learned. Random, stratified and deliberately oversampled samples answer different questions.
- For a random sample, the approximate 95 per cent margin for a proportion is 1.96 × √(p(1 − p) ÷ n); 100 readings give a margin of about 10 points near 50 per cent.
- A **reading protocol** fixes the order of reading, the verdict categories and the way failures are located and quoted.
- **Open coding** lets failure types emerge from notes, and the taxonomy is stable when new notes stop creating new categories.
- Each reading should be recorded with its input, version, verdicts, quotation, category, severity and reader.
- Readings lead to new criteria, new test inputs or changes to the prompt, and each decision should cite the readings behind it.

---

## Self-Check

1. Define manual evaluation and name two things a careful reader can check that automated checks usually cannot.
2. Why is a convenient sample of recent outputs a poor basis for a claim about typical quality?
3. Distinguish random, stratified and deliberately oversampled samples, and say when each is appropriate.
4. A sample of 64 replies has 48 that pass. Estimate the pass rate and its approximate 95 per cent margin.
5. Why does a narrow margin not guarantee a representative sample?
6. Describe the steps of a reading protocol and explain why the criteria are read before the output.
7. What is the risk of reading a batch in the order it was generated, and how can it be reduced?
8. Explain open coding and the condition under which a taxonomy is considered stable.
9. Two readers code the same batch and produce different categories. What should the team do before comparing counts?
10. A reading log records only "pass" or "fail". Name two decisions it would make impossible to support.
11. A reader finds a wrong age threshold in one reply. What should be recorded, and what decisions might follow?
12. A team wants to skip manual reading because its automated checks pass on every output. Give the strongest argument for keeping some reading.

### Answer Key

1. Manual evaluation is careful reading of outputs against criteria, on a designed sample, with verdicts and reasons recorded. A careful reader can check whether a reply answers the question asked, whether a summary gives a misleading overall impression, and whether an explanation would make sense to its recipient.
2. Recent or convenient outputs answer a question about the convenience, not about use. They may come from the simplest inputs, so the estimate of quality is biased upwards for the inputs that matter most.
3. A random sample from real use gives an unbiased estimate of typical quality. A stratified sample reads each group defined by input type, so that rare groups are covered. A deliberately oversampled sample gives more reading to high-risk cases, and its results must be re-weighted before reporting a rate for all use.
4. The estimated pass rate is 48 ÷ 64 = 0.75, or 75 per cent. The margin is 1.96 × √(0.75 × 0.25 ÷ 64) = 1.96 × √0.002930 = 1.96 × 0.0541 = 0.106, so about 75 per cent plus or minus 11 points.
5. A margin measures the precision of an estimate from the sample taken. If the sample was drawn from the wrong population, or from the easy cases, the estimate can be precisely wrong.
6. The reader reads the input and the criteria, reads the output once in full, records a verdict per criterion, locates and quotes the first failure, assigns severity, marks uncertain cases, notes unexpected observations and stops at a set point. Reading the criteria first defines what counts as a pass before the output can influence the judgement.
7. Early outputs set expectations, and reviewers may become more lenient or more strict as a batch proceeds. Shuffling the order within a session reduces systematic effects of position.
8. Open coding writes short free-text notes on each failure, groups them into categories that emerge from the material, names and defines each category, and counts them. The taxonomy is stable when new notes stop creating new categories.
9. They should code the shared batch independently, reconcile the categories by agreeing definitions and examples, and recode where needed, before comparing counts. Otherwise the counts reflect differences in categorisation rather than differences in outputs.
10. It could not show which kinds of failure occur, so the team could not decide whether to add a criterion. It also could not show where failures cluster, so the team could not target oversampling or new test inputs.
11. Record the input, prompt version, the quoted passage, the verdict, the category, the severity and the reader and date. Decisions that may follow include a new criterion for the threshold, new test inputs covering the topic, and a prompt change if the wording caused the error.
12. Automated checks test only the failures someone anticipated. A reader may find unexpected failures such as a misleading overall impression or a wrong threshold that no check was written to detect. Some reading keeps the taxonomy current as use changes.

---

## Glossary

| Term | Meaning |
|---|---|
| Deliberate oversampling | Reading more outputs from a high-risk or hard group than its share of use, with re-weighting for overall rates. |
| Manual evaluation | Careful reading of outputs by a person against stated criteria, with verdicts and reasons recorded. |
| Margin of error | The range around an estimated rate within which the true rate is likely to fall, at a stated confidence level. |
| Open coding | Grouping free-text notes on failures into categories that emerge from the material. |
| Random sample | A sample in which every output has the same chance of selection. |
| Reading protocol | A fixed sequence of steps that every reader follows when judging outputs. |
| Severity | A rating of how serious a failure is, defined in advance. |
| Stratified sample | A sample drawn separately from groups defined by input type or difficulty. |
| Taxonomy | An organised set of named failure categories with definitions and examples. |
