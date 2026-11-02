# H.9. Prompt Regression Testing Basics

A support team edits a prompt that summarises customer letters, asking for shorter output. The new summaries read more cleanly in the three examples the editor tried, and the change goes live on Monday. On Thursday a summary omits a payment deadline that the letter stated clearly. Nobody had tested that case, because the editor had only looked at the examples that were easy to judge. A small fixed set of inputs, each with a stated expectation, would have caught the loss before release.

Improving a prompt almost always fixes something and can break something else. A regression is the case where an earlier success has become a failure, and regression testing is the practice of re-checking the cases that used to work every time the wording or the model changes. It is the basic safeguard that keeps an iterative cycle from trading one visible problem for an invisible one.

> **Definition — Regression (prompt regression):** a case that a previous prompt version handled reliably and that the new version now handles unreliably or not at all, beyond the variation that repeated runs would normally show.

> **Definition — Golden set:** a fixed collection of inputs, each with one or more stated expected properties, kept unchanged so that every prompt version and every model is judged against the same cases.

> **Definition — Pass/fail criterion:** a written test, decided before the run, that says what counts as a pass for a given case.

**Why regression testing matters for prompts**

- A prompt is a set of instructions that a model reads together with the input, so a small edit can change how the model handles cases unrelated to the edit.
- The cases most likely to break are the ones that were not looked at, which is why a fixed set is needed rather than a memory of what was checked.
- Model providers can change the model behind an unchanged prompt, so a passing result last month is not evidence about today's behaviour.
- A team that can show which cases were checked, and how they came out, can release changes with a stated level of confidence.

**Scope.** The treatment covers the golden set, the criteria that decide pass and fail, the separation of real regressions from run-to-run variation, three kinds of behavioural test, and the recording and handling of regressions once they are found. The practical design of a release workflow, and what happens to a failure after it is logged, are separate concerns and are not covered in detail here.

---

## The Golden Set

The golden set is the anchor of the practice. Its value lies in being small enough to run often, stable enough to compare over time, and representative enough that a failure in it matters.

### What the set contains

- **Typical cases** — ordinary inputs that the prompt must handle every time.
  - These are the bulk of the set. They show whether the prompt still does its normal job.
- **Edge cases** — unusual lengths, missing fields, mixed languages, or inputs that contradict themselves.
  - These are where prompts usually fail first.
- **Past failures** — every failure that has been reproduced and fixed.
  - A fixed failure must stay fixed, so each one is kept as a case.
- **Must-never-fail cases** — inputs where an error has serious consequences, such as a safety mention, a legal deadline or a sensitive personal detail.
  - These carry a stricter criterion than the rest of the set.

### Expected properties, not expected strings

- A case records what a correct output must have, not the exact words it must produce.
- Exact-string matching fails on harmless changes of wording, so it produces noise rather than information.
- Properties can be checked by rule, by a rubric or by comparison with a reference fact.

**Table 1.** Types of expected property, how each is usually checked, and what each check can and cannot catch.

| Property | How it is usually checked | Strength | Limit |
|---|---|---|---|
| Format and required fields | Automated rule | Fast, cheap and exact | Cannot tell whether the content is right |
| A fact from the source appears | Comparison with the source text | Objective where the answer is in the input | Misses correct facts stated differently |
| A forbidden item is absent | Automated search for the item | Catches invented names and banned terms | Only the terms listed are caught |
| Tone, completeness or judgement | Rubric applied by a person | Captures what rules cannot | Slow, and raters must agree |
| A severity or category label | Comparison with the agreed list | Easy to check at scale | Borderline cases need a rule |

> **Watch out:** a golden set that contains only easy cases will report stability while the prompt is failing on the cases that matter. Review the set when new kinds of input appear.

### Keeping the set fixed

- Changing a case changes the comparison, so a case is edited only with a note in the change log and a fresh baseline for every version.
- Add cases by appending them. Retire a case only when its property no longer applies to the task, and record the reason.
- Store the set with a version number, so that a result can always be traced to the exact set that produced it.

---

## Running the Set After Every Change

The golden set is useful only if it is run. There are two triggers, and both are needed.

- **A prompt change** — any change, including a change to one word, a reordering of instructions or a change in settings.
- **A model change** — including a change the provider made without notice, which can alter behaviour under an unchanged prompt.

**Figure 1.** The regression-testing cycle, run after each prompt change and each model change.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    T["Trigger<br/>prompt change or model change"]
    RUN["Run every golden-set case<br/>several times, same settings"]
    SC["Score each run<br/>against the written criteria"]
    CMP["Compare pass rates<br/>with the previous version"]
    Q{"Does the difference exceed<br/>the spread of repeated runs?"}
    NO["Treat as noise<br/>record and keep watching"]
    RG["Candidate regression<br/>confirm with more runs"]
    CF{"Confirmed<br/>regression?"}
    ACT["Act on it<br/>revert, revise or accept"]
    REC["Record in the change log<br/>and the failure log"]
    OK["Release with the<br/>recorded results"]

    T ==> RUN ==> SC ==> CMP ==> Q
    Q -- "no" --> NO
    Q -- "yes" --> RG
    RG ==> CF
    CF -- "yes" --> ACT
    CF -- "no" --> NO
    ACT ==> REC
    NO ==> OK
    REC -.-> RUN

    class T core
    class RUN,SC,CMP key
    class Q,CF key
    class NO detail
    class RG caution
    class ACT accent
    class REC good
    class OK good
```

- **Same conditions every time.** Use the same model identifier, settings, harness and case order. A change in conditions is itself a change that must be recorded.
- **One change at a time.** If several things change together, a result cannot be attributed to any one of them.
- **Run before release, not after.** A check that happens once the change is live reports a problem that users have already met.

---

## Pass and Fail Criteria

A criterion is only useful if it is written before the run. Writing it afterwards lets the result shape the rule.

- **Per-run result** — each case in each run is a pass (1) or a fail (0), decided by its criterion.
- **Per-case pass rate** — the number of passing runs divided by the number of runs. Ten runs of a case that passed in eight give a pass rate of 0.8.
- **Threshold** — the pass rate a case must reach to count as healthy. The threshold is a team decision and should be stated for each case group.
- **Hard cases** — must-never-fail cases usually require every run to pass, or a stated near-total rate, because one failure is serious.
- **Soft cases** — ordinary cases may use a lower threshold, provided the threshold was agreed before the run.

**Formula:** pass rate for a case = passing runs ÷ total runs. The set-level result is the list of cases that fell below their thresholds, not the average across the set.

> **Watch out:** an average across cases hides a regression. A prompt that loses the payment deadline in every run can still show a high average if its other cases improve.

**Worked example (illustrative): a criteria sheet for a letter summary**

1. **Case:** a letter with a stated payment deadline.
2. **Criterion:** the summary contains the deadline as written in the letter, with the date unchanged.
3. **Group:** must-never-fail, so the threshold is every run.
4. **Run:** ten runs on each version.
5. **Result:** the deadline is missing in two of ten runs on the new version, against none on the previous one.
6. **Decision:** the new version fails a must-never-fail case in a repeatable way, so the change is held and not released.

---

## Separating Regression From Noise

A language model's output varies between runs, and the variation is not always small. A study by Atil and colleagues (2024) tested five language models configured to be deterministic, on eight tasks across ten runs, and reported accuracy variations of up to 15 per cent between runs. A single run therefore cannot tell a real regression from ordinary variation.

### Why repeated runs are needed

- A case that truly passes most of the time will still fail some runs by chance.
- Ten runs of a case that passes with probability 0.9 produce six or fewer passes in about 1.3 per cent of batches, computed from the binomial distribution.
- A case that truly passes with probability 0.8 produces seven or fewer passes in about a third of batches of ten. A drop from eight passes to seven is therefore not evidence of anything by itself.

> **Formula — Binomial spread:** for a case with true pass probability p, the number of passes in n runs varies around n × p, with a standard deviation of √(n × p × (1 − p)). With n = 10 and p = 0.8, the standard deviation is about 1.3 runs.

**Figure 2.** Pass and fail outcomes over ten repeated runs of two cases, on a previous and a new prompt version (schematic).

![Figure 2. Pass and fail outcomes over ten repeated runs of two cases, on a previous and a new prompt version (schematic)](fig-H9-repeated-runs.svg)

### Rules for calling a regression

- **Compare distributions, not single runs.** The new version's runs are compared with the previous version's runs on the same case.
- **Require a difference larger than the spread.** A difference that sits within the run-to-run variation of the previous version is noise until more runs show otherwise.
- **Confirm before acting.** A candidate regression is run again, with more runs, before it is treated as confirmed.
- **Look for consistency.** A case that fails in most runs of the new version and in few of the previous version is a clear regression; one that fails in one run in four is more likely to be variation that the criterion catches inconsistently.
- **Correct for the number of cases.** A set of forty cases will contain a few that appear to drop by chance alone. Treat these as candidates to confirm, not as findings.

> **Watch out:** judging a case by one output, read by eye, is the most common way a team mistakes noise for regression, and the reverse. A single output that looks worse may be typical, and a single output that looks fine may be lucky.

> **Remember:** fix the number of runs before the test. Adding runs until the result looks right is a way of choosing the answer.

---

## Behavioural Test Types

Some expectations are not best written as property checks on one output. They describe how the prompt should respond to a change in the input.

The three behavioural test types below come from a method called CheckList, which Ribeiro and colleagues (2020) proposed for testing language systems by their behaviour, borrowing from software testing. In a user study reported in that paper, practitioners using the method created twice as many tests and found almost three times as many bugs as those who did not. The three test types transfer directly to prompts.

**Table 2.** The three behavioural test types compared across what they check, how a case is built and what a failure looks like.

| Test type | What it checks | How a case is built | What a failure looks like |
|---|---|---|---|
| Minimum functionality | A single capability on simple, clear input | A short input with a known correct answer | The capability is missing even in the easiest case |
| Invariance | Stability under changes that should not matter | The same input with a harmless change, such as a typo or a reordered list | The substance of the answer changes |
| Directional expectation | Movement in a predictable direction under a meaningful change | A pair of inputs differing in one important way | The answer does not move, or moves the wrong way |

### Minimum functionality tests

- **Purpose** — confirm that a prompt performs one capability that the task depends on.
- **Construction** — write the simplest input that exercises the capability, with a known answer, and include a few negative examples where the right answer is "not stated".
- **Example (illustrative):** an invoice that states a due date in plain words must yield that date; an invoice with no due date must yield "not stated", not a guessed date.

### Invariance tests

- **Purpose** — confirm that the prompt is not sensitive to surface features that carry no meaning.
- **Construction** — apply label-preserving changes: correct a typing error, change capitalisation, swap the order of two listed items that are unordered, or replace a name with another name of the same kind.
- **Expectation** — the substance of the answer stays the same. The wording may vary slightly.
- **Example (illustrative):** a complaint classified as "billing" should remain "billing" when the customer's name is changed and a typing error is introduced.

> **Watch out:** an invariance test can pass trivially when the model ignores the input and returns a generic answer. Pair invariance tests with minimum functionality tests, so that a stable answer is also a correct one.

### Directional expectation tests

- **Purpose** — confirm that the prompt responds to a meaningful change as it should.
- **Construction** — write two inputs that differ in one important respect, and state the direction in which the output must move.
- **Example (illustrative):** when a clause that imposes a late-payment charge is added to the source, the summary must mention the charge; when the amount of the charge is raised, the summary must show the higher amount.

> **Key point:** an invariance test asks whether something unimportant has been left alone; a directional test asks whether something important has been registered. A prompt can pass the first and fail the second.

**Figure 3.** Choosing which behavioural test to write for an expectation.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222

    E["Expectation to test"]
    Q1{"Is it one capability with<br/>a known answer?"}
    MF["Minimum functionality test<br/>simple clear input"]
    Q2{"Should a harmless change<br/>leave the answer unchanged?"}
    INV["Invariance test<br/>typo, reorder, rename"]
    Q3{"Should a meaningful change<br/>move the answer one way?"}
    DIR["Directional expectation test<br/>pair of inputs differing in one way"]
    PC["Property check on one output<br/>as in the golden set"]

    E ==> Q1
    Q1 -- "yes" --> MF
    Q1 -- "no" --> Q2
    Q2 -- "yes" --> INV
    Q2 -- "no" --> Q3
    Q3 -- "yes" --> DIR
    Q3 -- "no" --> PC
    MF -. "pair with" .-> INV

    class E core
    class Q1,Q2,Q3 key
    class MF good
    class INV detail
    class DIR accent
    class PC muted
```

---

## Recording Results and Spotting Trends

A regression test that is run but not recorded cannot support a later decision. The record must show which version and which model produced each result, under which criteria, and how each case came out.

**Table 3.** The fields each regression record should carry.

| Field | Why it matters |
|---|---|
| Prompt version identifier | Ties results to one fixed wording and its settings |
| Model identifier and settings, as run | Separates a prompt change from a model change |
| Golden-set version | Shows that the same cases were compared |
| Criteria version | Shows which rule decided each pass or fail |
| Runs per case | Shows whether the comparison has enough runs to be read |
| Pass rate and threshold per case | Shows which cases are below their thresholds |
| Case status | Records a stable pass, an intermittent result or a fail |
| Date and environment | Allows results to be compared over time |
| Reviewer and decision | Records who accepted the outcome and on what basis |

- **Keep every run.** Summaries hide patterns. A case that passed nine times and failed once has a different meaning from one that passed nine times in a row and then failed ten.
- **Watch for drift in the baseline.** A new model can lower the pass rate of a case that has not changed, so the previous version's results must be re-run on the same model before a comparison is made.

**Figure 4.** Status of six golden-set cases across three prompt versions and then a model update, with the prompt unchanged after the update (schematic).

![Figure 4. Status of six golden-set cases across three prompt versions and then a model update, with the prompt unchanged after the update (schematic)](fig-H9-regression-trace.svg)

> **Watch out:** a model update can produce a regression with no change to the prompt. If the model identifier is not recorded, the failure will look like a prompt problem and the wrong fix will be tried.

Chen, Zaharia and Zou (2023), in a study titled "How Is ChatGPT's Behavior Changing over Time?", compared the March and June 2023 versions of GPT-3.5 and GPT-4 on tasks that included maths problems, sensitive questions, opinion surveys and code generation. The same questions were put to each version, and the behaviour changed substantially between versions. The authors called for continuous monitoring of such services.

These are particular model versions from 2023, so the finding is evidence that version changes can alter behaviour, not a forecast about any later model.

---

## Acting on a Confirmed Regression

Once a regression is confirmed, the team chooses among a small number of responses. The choice should be made in writing, by the person who owns the prompt.

**Table 4.** The responses available after a confirmed regression, compared across when they fit, their cost and their main risk.

| Response | When it fits | Cost | Main risk |
|---|---|---|---|
| Revert to the last good version | The change had no justified purpose, or the purpose can wait | Loses the intended improvement | Repeats the earlier problem the change was meant to fix |
| Revise with one further change, then re-run the full set | The cause is clear and a single change addresses it | One more cycle of testing | Fixing the failing case while breaking another |
| Accept with a recorded trade-off | The loss is in a low-stakes group and the gain is large | Requires owner sign-off and monitoring | The accepted loss grows unnoticed |
| Hold the model and keep the previous identifier | The regression followed a model update | Possibly delayed access to newer models | Staying on a version the provider later withdraws |

**Figure 5.** The decision path after a regression is confirmed.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    C["Confirmed regression<br/>with recorded run data"]
    M{"Did the model<br/>change in the period?"}
    PIN["Hold the previous model<br/>identifier if available"]
    D{"Is the cause clear<br/>and fixable in one change?"}
    FX["Revise, then re-run<br/>the whole golden set"]
    J{"Is the loss low-stakes and<br/>accepted in writing?"}
    AC["Accept with a recorded<br/>trade-off and monitoring"]
    RV["Revert to the last<br/>good version"]
    KP["Keep the failing case<br/>in the set"]

    C ==> M
    M -- "yes" --> PIN
    M -- "no" --> D
    PIN ==> D
    D -- "yes" --> FX
    D -- "no" --> J
    J -- "yes" --> AC
    J -- "no" --> RV
    FX ==> KP
    AC ==> KP
    RV ==> KP

    class C core
    class M,D,J key
    class PIN detail
    class FX good
    class AC accent
    class RV caution
    class KP detail
```

- **Diagnose before fixing.** A new instruction written to pass the failing case is a patch to the test, and it usually breaks something else. Find the cause first.
- **Re-run everything.** A fix is confirmed only when the full set has been re-run. Checking the failing case alone is not enough.
- **Keep the failing case.** A case that has failed once remains in the set, so that the same failure cannot return unnoticed.
- **Add the missing kind of case.** If the regression came from an input type that was not covered, add cases of that type as well as the one that failed.

> **Remember:** a regression is a finding about the prompt, not a failure of the person who wrote it. The record is what allows the next change to be judged fairly.

---

## Case Study (illustrative): A Brevity Change in a Claims Team

- **Situation:** a claims team uses a prompt to summarise letters from policyholders. The prompt's owner asks for shorter summaries, because readers found them long.
- **Problem:**
  - The editor tests the new wording on three letters and judges the summaries better.
  - The new version is released, and within a week a summary omits a payment deadline stated in a letter.
- **Diagnosis:**
  1. The three test letters were typical and did not include a deadline, so the editor never saw the loss.
  2. The team had no golden set, so there was no fixed collection of cases to compare against.
  3. On re-examining the release, the deadline case failed in most runs of the new version and in almost none of the previous one, so the loss was real and not chance.
- **Actions:**
  1. The team built a golden set of forty letters, including typical, edge and past-failure letters, and six must-never-fail cases covering deadlines, amounts and safety mentions.
  2. Each case received a written criterion, a fixed threshold and ten runs per version.
  3. The new version was held and the brevity change was revised to keep dates and amounts, and the revised version was re-run on the full set.
  4. Invariance tests were added, in which the same letter was re-typed with typing errors and a different policyholder name; the summary had to keep the same deadline and category.
- **Result (illustrative):** the revised version kept every must-never-fail case in every run, and the summaries stayed shorter. Two invariance failures were found and fixed in the same cycle, which had not been visible in the original examples.
- **Side effects / caveats:** each release now costs more model calls and more reviewer time for the rubric items. The golden set had to be extended after the first release, which the team recorded in the change log.
- **Lesson:** the value of the set lies in the cases nobody thought to look at. A test that was written after a failure is worth more than an impression formed from examples chosen by the person who made the change.

---

## Open Questions

- **How many runs are enough?**
  - The answer depends on the size of the difference that matters and on the cost of a run, and there is no general rule for choosing the number.
- **How should thresholds be set?**
  - Thresholds are a judgement about acceptable risk. Methods that link them to the cost of an error are still developing.
- **Can a model judge the rubric items at scale?**
  - Automated judgement is cheaper, but its agreement with human raters on a given task must be checked before its results are relied on.
- **Do behavioural tests predict failures in live use?**
  - Tests built from imagined variations may miss the variations that occur in practice, and this gap is not yet well measured.
- **How should a team detect silent changes in a model it does not control?**
  - Re-running the golden set on a schedule helps, but the frequency that catches changes in time is not settled.

---

## Summary

- A **regression** is a case that a previous version handled reliably and the new one does not, beyond normal variation.
- The **golden set** is a fixed collection of typical, edge, past-failure and must-never-fail cases, each with a stated expected property rather than an exact string.
- Run the set after **every prompt change and every model change**, under the same conditions and with one change at a time.
- Write **pass and fail criteria** before the run; judge each case by its pass rate, not by the average across the set.
- **Repeated runs** separate a real regression from noise. A difference inside the spread of the previous version's runs is not evidence on its own.
- **Minimum functionality**, **invariance** and **directional expectation** tests check a single capability, stability under harmless change and movement under meaningful change.
- A behavioural test needs its partner: an invariance test that passes on a generic answer proves nothing without a minimum functionality test.
- **Record** the prompt version, model identifier, criteria, runs and per-case results, because a model update can cause a regression with no change to the prompt.
- When a regression is confirmed, **diagnose before fixing**, re-run the whole set, keep the failing case and record the decision.

---

## Self-Check

1. Define a regression for a prompt, and explain why it is more than a case that gets worse on one run.
2. What is a golden set, and why are expected properties preferred to exact strings?
3. Name two triggers for running the set and explain why a model change is one of them.
4. Why must criteria be written before a run?
5. Explain why an average across cases can hide a regression.
6. A case passes eight of ten runs on the previous version and seven of ten on the new one. Is this a regression? Explain.
7. Why is a single run unreliable as evidence of a change in a case's behaviour?
8. Distinguish a minimum functionality test from an invariance test, with an example of each.
9. Describe a directional expectation test for a complaint classifier.
10. Why must an invariance test be paired with a minimum functionality test?
11. A team records only the prompt version and the date. Which fields are missing, and what can go wrong because of it?
12. A regression appears after the provider updated the model, although the prompt is unchanged. What should the team do first, and why?
13. A new instruction makes the failing case pass, but a different case begins to fail. What does this indicate, and what should be done?
14. Judge the following response: "The new version looks better on the five examples I tried, so I released it." Identify at least three weaknesses.

### Answer Key

1. A regression is a case that the previous version handled reliably and the new one handles unreliably or not at all, beyond the variation that repeated runs would show. One bad run is not enough, because a case that usually passes can fail once by chance.
2. A golden set is a fixed collection of inputs with stated expected properties, used to compare every version against the same cases. Exact strings fail on harmless changes of wording, so they produce noise, while properties check what matters.
3. The set should be run after every prompt change and after every model change. A model change matters because providers can alter behaviour under an unchanged prompt, so a previous pass is not evidence of current behaviour.
4. A criterion written after the result can be shaped to fit the result. Writing it first makes the test an honest check.
5. An average can stay high while one case fails in every run, because improvements elsewhere offset the loss. The per-case pass rate and the threshold reveal the loss.
6. Probably not, on its own. With ten runs, a case with a true pass rate near 0.8 often shows seven or eight passes by chance. The difference should be checked with more runs before it is called a regression.
7. A case that truly passes most of the time will fail some runs by chance, so one run can mislead in either direction.
8. A minimum functionality test checks one capability on a simple input with a known answer, for example that an invoice's stated due date is extracted. An invariance test checks that the answer does not change when a harmless change, such as a typing error, is made to the same input.
9. Write two complaints that differ in one important respect, such as a stated threat of legal action in one and not the other, and require the classifier's severity label to move up in the first. Failure is a label that does not move in the stated direction.
10. An invariance test passes trivially if the model returns the same generic answer for every input. The minimum functionality test confirms that the stable answer is also correct.
11. The model identifier and settings, the golden-set and criteria versions, the runs per case, and the per-case pass rates. Without them a model change looks like a prompt change, and the comparison cannot be reproduced.
12. The team should re-run the previous version on the current model, as a baseline, and compare. Without that baseline, the change in results cannot be attributed to the model rather than the prompt.
13. The new instruction has fitted the test rather than fixing the cause, and it has broken another case. The team should diagnose the cause, re-run the whole set and keep both cases in it.
14. Five examples are too few to show anything, and they were chosen by the author, so they may be typical or favourable. There is no fixed set, no criteria written beforehand, no repeated runs and no check on must-never-fail cases.

---

## Glossary

| Term | Meaning |
|---|---|
| Binomial spread | The variation in the number of passes expected from repeated runs of a case with a given pass probability. |
| Directional expectation test | A test in which a meaningful change to the input should move the output in a stated direction. |
| Golden set | A fixed collection of inputs, each with stated expected properties, used to compare versions. |
| Intermittent result | A case that passes in some runs and fails in others. |
| Invariance test | A test in which a harmless change to the input should leave the substance of the output unchanged. |
| Minimum functionality test | A test of one capability on a simple input with a known correct answer. |
| Must-never-fail case | A case in which any failure has serious consequences, and which carries a stricter criterion. |
| Pass rate | The share of runs in which a case passes, computed per case and per version. |
| Pass/fail criterion | A written rule, decided before a run, that says what counts as a pass for a case. |
| Regression | A case that a previous version handled reliably and the new version does not, beyond normal variation. |
| Run-to-run variation | The difference in outputs or results between repeated runs of the same case under the same conditions. |
| Threshold | The pass rate a case must reach to count as healthy. |
