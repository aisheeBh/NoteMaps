# H.6. Systematic Prompt A/B Testing

A team has written a new version of a prompt, and on the first five inputs it looks better than the old one. Adopting it on that impression tests five inputs, in the order they happened to be read, by a reader who knew which version was which. A/B testing makes the comparison fair: the same inputs for both versions, the same settings, a random order, a decision rule fixed before any output is seen, and an analysis that respects the pairing of each input.

> **Definition — Prompt A/B test:** a comparison of two prompt versions on the same test set, under identical settings, with a decision rule written down before the outputs are judged.

**Why it matters**

- A comparison made by reading a few outputs favours whichever version was read first, most recently or most vividly.
- Two versions that differ in one sentence can give different results, and a single run of each rarely shows how far results would move on another day.
- A fair comparison answers a narrow question: does this change make a measurable difference on these inputs, under these conditions?
- A written decision rule stops the team from choosing the measure, the inputs or the stopping point after seeing which version is ahead.

---

## Why a Controlled Comparison Is Needed

Refinement produces many versions, and each one is tempting to adopt. The comparison has to rule out three ordinary ways of being fooled.

- **Selection of inputs.** The inputs that were tried first are often the ones the writer remembered, and they are rarely typical or awkward in the proportions that matter.
- **Order and memory.** An output read after a poor one looks better, and an output recalled from a good session looks better than it did at the time.
- **Chance.** Outputs vary between runs, so a single run of each version may reflect the luck of that run.

> **Study card — Kohavi, Tang and Xu (2020), *Trustworthy Online Controlled Experiments* (Cambridge University Press)**
>
> - **Design:** a practical guide to A/B tests, in which variants of a product are compared by randomly assigning users to them, written by practitioners of online experimentation.
> - **Finding:** the book treats the definition of key metrics and the checking of a result's trustworthiness as part of the experiment itself, and it catalogues pitfalls such as carryover effects that can make an apparent difference unreliable.
> - **Significance:** a comparison of two variants is a designed experiment, and its conclusions depend on the design as much as on the numbers.
> - **Caveat:** the subject is controlled experiments on users of online products, not prompt outputs. The transfer of its principles to prompt testing is a reasonable application, not a result the book reports.

Atil and colleagues (2024) configured five language models to be deterministic, ran eight tasks ten times on each, and reported that accuracy still varied across runs. A single run of a version is therefore one draw from a spread, and the comparison has to be designed around that spread.

---

## Designing the Comparison

### Fix the two versions

- A **prompt version** is one fixed wording together with its settings. Once a version is named, its wording is not edited for the duration of the test.
- Where possible, the two versions differ by one change, so that any difference in results can be attributed to it. If several changes are bundled, the test compares the bundle, and the log should say so.
- **Freeze every setting** that can alter output: the model identifier, the sampling settings, the output length limit, the tools available and any system text. A difference in settings is a difference between versions, however small it looks.

### Build the test set

- The **test set** is a fixed set of inputs used to compare versions. It should resemble the inputs the prompt will meet in use, and it should include the awkward cases, such as missing data, conflicting sources and unusual wording.
- Inputs are chosen before either version is run, and they are not swapped out once results appear. A test set changed after a result is no longer a test.
- The inputs that were used to diagnose a weakness during refinement should be kept separate from those used for the comparison. An input that has guided a change has already influenced it.

### Write the decision rule first

A decision rule states, before any output is judged, what result will lead to adopting a version. It has four parts.

- **The measure:** for example, the share of inputs on which every gating criterion is met.
- **The smallest difference that would matter:** a difference too small to change a decision does not justify the work of a release.
- **The sample size:** the number of inputs and runs, chosen from the first part of the plan and not from the result.
- **The stopping point:** the single point at which the result is read and the rule is applied.

> **Watch out:** a rule written after the results is a description of the result, not a test of it. Any rule that changes after an output has been seen should be treated as a new test.

---

## Randomised Order and Blinding

Randomisation and blinding protect the comparison from the rater's expectations and from the order in which outputs are seen.

**Figure 1.** The sequence of one A/B test, from fixed versions and a written rule to a logged decision.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    A["1. Freeze both versions<br/>and every setting"]
    B["2. Fix the test set<br/>and the decision rule"]
    C["3. Randomise the order<br/>for each input"]
    D["4. Run each version<br/>several times per input"]
    E["5. Judge blinded outputs<br/>against the criteria"]
    F["6. Pair the outcomes<br/>input by input"]
    G{"7. Does the result meet<br/>the pre-set rule?"}
    H["Adopt the version<br/>and log the full test"]
    I["Keep the current version<br/>and log the result"]

    A ==> B ==> C ==> D ==> E ==> F ==> G
    G -- "yes" --> H
    G -- "no" --> I

    class A,B key
    class C,D,E,F detail
    class G key
    class H good
    class I accent
```

### Practical steps

- **Randomise per input.** For each input, a random draw decides which version's output is shown first. A fixed order for the whole session lets a reader learn a pattern that has nothing to do with the outputs.
- **Strip the labels.** Version numbers, file names and any sign of authorship are removed before a rater sees an output.
- **Ask for a guess.** After the ratings, each rater says which version they think produced each output. Guesses that are right more often than chance would give show that blinding has leaked.
- **Use the same criteria for both versions.** The rater applies one set of written criteria to every output, without any allowance for the version.

> **Key point:** randomisation and blinding do not make a rater objective. They prevent the rater's expectations from deciding which version scores better.

---

## Running Each Version Several Times

Because outputs vary between runs, a version's result on an input is a sample, not a fact. Running each version several times on each input shows the spread, and the spread is part of the result.

- **Run each version the same number of times** on each input, and record every run, including failures and any runs that were discarded for a stated reason.
- **Summarise per input first.** For each input, the share of runs that pass is the input's result for that version. A version that passes four runs in five on an input has a different profile from one that passes all five, even if the averages match.
- **Look at the tail.** The mean can hide a version that fails badly on a few runs. The worst runs often show the failures that matter most in use.
- **Compare inputs, not runs.** Runs of the same input are related to one another. Treating every run as an independent case overstates the evidence, because the number of effectively independent cases is the number of inputs.

**Figure 2.** Five runs of each version over the same test set, shown as the pass rate in each run, with the means marked (schematic; not plotted from a single dataset).

![Figure 2. Five runs of each version over the same test set, shown as the pass rate in each run, with the means marked (schematic; not plotted from a single dataset)](fig-H6-run-spread.svg)

> **Watch out:** a difference in means that is smaller than the spread of either version is not evidence that one version is better. In the figure above, the ranges overlap, and a single run of each version could rank them either way.

---

## The Paired Pass and Fail Comparison

When both versions are run on the same inputs, the data are paired. Each input produces two outcomes, and the comparison should use that pairing. Comparing the total number of passes for each version as if they were two unrelated groups throws away information about which inputs were hard.

- **Concordant pairs** are inputs on which both versions pass or both fail. They show that the inputs were easy or hard, and they say nothing about which version is better.
- **Discordant pairs** are inputs on which exactly one version passes. Only these carry information about the difference between the versions.
- **Let b be the count of inputs where only version A passes, and c the count where only version B passes.** If the two versions were equally good, b and c would be expected to be similar.

**Table 1.** Three ways of comparing two versions, what information each uses, and where each goes wrong.

| Approach | Information used | Sensitivity to input difficulty | Typical error |
|---|---|---|---|
| Reading a few outputs from each version | An impression of a handful of cases | Very low; the cases read decide the result | Choosing the inputs or order that favour one version |
| Comparing totals as two unrelated groups | The overall pass count for each version | Low; hard inputs can fall unevenly on one side | Treating paired results as independent and losing power |
| Paired comparison of outcomes by input | Each input's pass or fail under both versions | High; each input serves as its own control | Stopping early or testing many comparisons without correction |

**Figure 3.** Pass and fail outcomes for two versions on ten inputs, with each row showing one input run through both (illustrative outcomes).

![Figure 3. Pass and fail outcomes for two versions on ten inputs, with each row showing one input run through both (illustrative outcomes)](fig-H6-paired-outcomes.svg)

### The McNemar test for paired outcomes

McNemar's 1947 paper, "Note on the sampling error of the difference between correlated proportions or percentages" (*Psychometrika*), gave a test for comparing two proportions that come from the same subjects. The procedure became known as McNemar's test, and it is the standard starting point for paired pass or fail data.

> **Study card — McNemar (1947), "Note on the sampling error of the difference between correlated proportions or percentages" (Psychometrika)**
>
> - **Design:** the paper addresses the sampling error of a difference between two proportions that are correlated because they come from the same subjects, and it gives significance tests for that difference.
> - **Finding:** the paper proposes two tests for this situation, one of which has a chi-square equivalent.
> - **Significance:** the test is widely used for paired nominal outcomes, such as pass and fail for two versions on the same inputs.
> - **Caveat:** the full text is not reproduced here; the description above rests on the paper's title and abstract. The test compares discordant pairs and assumes that the inputs are independent of one another.

### Worked example (illustrative): fifty inputs

- **Situation:** version A and version B are each run once on fifty inputs in the test set, with the order randomised per input.
- **Counts:** only A passes on 12 inputs (b = 12); only B passes on 3 (c = 3); the remaining 35 inputs are concordant.
- **Step 1, the difference:** the discordant pairs favour A by 12 − 3 = 9 inputs, which is 9 of 50, or 18 percentage points on this test set.
- **Step 2, an exact test:** with 15 discordant pairs, under no difference each would be equally likely to fall on either side. The probability of 3 or fewer on one side, doubled for a two-sided test, is about 0.035.
- **Step 3, the chi-square form:** (|12 − 3| − 1)² / (12 + 3) = 64 / 15 ≈ 4.27, which gives a two-sided p-value of about 0.039.
- **Reading the result:** both calculations are below the usual threshold of 0.05, so this result would meet a pre-set rule that uses that threshold. The margin is narrow, and the decision should rest on whether the rule was set in advance, not on whether the p-value falls just under the line.

> **Watch out:** the test uses only the discordant inputs. A test set of fifty inputs with only 15 discordant pairs has far less information than fifty independent judgements would suggest.

### Sample size for a paired test

- **Power depends on discordant pairs,** not on the total number of inputs. If most inputs are passed or failed by both versions, adding more of them adds little to the comparison.
- **A pilot run is the usual way to estimate the discordance rate.** The planned sample size is then chosen so that the number of discordant pairs is likely to be large enough to detect the smallest difference that matters.
- **A pilot that looked promising should not be reused as the test.** An effect chosen because it was large in a pilot is likely to be overstated, and the final test should use inputs that did not shape the pilot.
- **Count the runs as well as the inputs.** The sample has to be planned in inputs, because the runs for each input are related.

---

## Repeated Looks and Many Comparisons

Two habits inflate the chance of a false result in a comparison: looking at the results repeatedly while the test is running, and making many comparisons. Both are easy to fall into, and neither is visible in the final number.

### Peeking at results

Peeking means reading the results at intervals and stopping when they look favourable. Each look is another chance for chance to produce a favourable result, so a test stopped at the first favourable look has a false-positive rate above its nominal level, even though each individual look appears honest.

**Figure 4.** What happens when a team reads an interim result and stops on a favourable look, compared with a test that runs to a fixed sample size.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S["Results look favourable<br/>after an interim look"]
    Q{"Is the stopping point<br/>fixed in the plan?"}
    X["Stop now and adopt the version<br/>false-positive risk is inflated"]
    Y["Continue to the<br/>pre-set sample size"]
    Z{"Does the pre-set rule<br/>pass at that point?"}
    R["Adopt the version and log<br/>the test and every interim look"]
    N["Keep the current version<br/>and log the result"]

    S ==> Q
    Q -- "no" --> X
    Q -- "yes" --> Y ==> Z
    Z -- "yes" --> R
    Z -- "no" --> N

    class S detail
    class Q,Z key
    class X caution
    class Y accent
    class R good
    class N detail
```

- **Fix the stopping point before the test begins,** and read the result once, at that point.
- **Where interim reads are needed,** for example to stop a test that is causing harm, use a method designed for repeated looks and chosen before the test starts. Ad hoc interim reads do not provide that protection.
- **Log every look,** including those where nothing was decided. A record of interim reads lets a later reader see how many chances there were.

> **Watch out:** a team that checks each morning and releases the first version that looks ahead has run a test with an unknown number of stopping points, and its result cannot be read as a test with the stated error rate.

### Many comparisons

Every additional comparison is another chance for a false result. If twenty independent comparisons are each made at the five per cent level, and none of the versions is in fact better, the chance of at least one favourable result is about 1 − 0.95²⁰, or roughly 64 per cent.

**Figure 5.** How a set of comparisons is reduced to one decision, with the other comparisons labelled and logged.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S["Several versions or criteria<br/>to compare"]
    Q1{"Is one comparison named<br/>in advance as the decision?"}
    P["Decide on that comparison<br/>at the pre-set threshold"]
    M["Label every other comparison<br/>exploratory and keep it"]
    C["Confirm any surprising winner<br/>on fresh inputs before release"]
    L["Log every comparison made,<br/>including those not used"]

    S ==> Q1
    Q1 -- "yes" --> P ==> L
    Q1 -- "no" --> M ==> C ==> L

    class S core
    class Q1 key
    class P good
    class M accent
    class C caution
    class L detail
```

- **Name one primary comparison** in the plan, and decide on it alone.
- **Treat other comparisons as exploration.** They can suggest what to test next, but they should not be the basis for release.
- **Confirm a surprising winner on fresh inputs.** A result found by searching among many comparisons is most likely to shrink when the search is repeated.
- **Where several comparisons must be decided together,** the threshold for each has to be adjusted for their number, using a correction chosen in advance.

---

## Case Study (illustrative): A/B Testing an Invoice Extraction Prompt

### Case study (illustrative): reading results daily and releasing early

- **Situation:** a finance operations team uses a model to extract supplier name, invoice number, due date and total from scanned invoices. Version B adds a definition of "due date" and a worked example, and the team wants to replace version A.
- **Problem:**
  - The first check, on eight invoices, showed version B ahead, and the team looked at results each morning for a week.
  - On the fourth morning, version B's advantage appeared clear, and it was released.
  - Nobody had fixed the number of invoices or the stopping point, and the order of the invoices read had not been randomised.
- **Diagnosis / Actions:**
  1. The team reviewed the release and found that the test had stopped at the first favourable look, with no fixed sample size.
  2. They drew a fresh set of 60 invoices, including scans with poor quality and invoices with two due dates, and froze both versions and all settings.
  3. Each version was run three times on each invoice, with the order randomised per invoice, and the person checking each extraction was not told which version produced it.
  4. The rule was written before the check: version B must be ahead on the share of invoices on which all four fields were correct, by at least the margin the team had agreed to be worth a release.
  5. The result was read once, at the planned point, and recorded with the stopping rule and the list of earlier reads.
- **Result (illustrative):** on the fresh set, the difference in favour of version B was small, and the paired test did not reach the agreed threshold. The team kept version A and added a targeted correction for the due-date field, which was then tested with the same method.
- **Side effects / caveats:** the second check took about two weeks, and the team had to freeze settings that others wanted to change in the meantime. The fresh set also took time to assemble.
- **Lesson:** the early release was not wrong because version B was worse; it was wrong because the result had no fixed reading point. The fixed rule and fresh inputs made the second decision one that could be defended.

---

## Open Questions

- **How many repetitions per input are enough when the run-to-run spread is wide?**
  - The answer depends on the spread and on the size of the difference that matters, and neither is known in advance for most new tasks.
- **Do paired tests on pass rates remain appropriate when criteria are scored on a scale?**
  - Pass and fail is the simplest case. Scores on a scale can be analysed in other ways, and the choice affects power and interpretation.
- **When is a difference that is statistically clear also large enough to matter?**
  - A small difference can be real and still not justify a change in a live process. The threshold for practical importance is a judgement, and it is rarely written down in advance.
- **How should comparisons be corrected when the number of versions grows over months?**
  - A team that tests a new version every week accumulates comparisons over time, and the right correction across that history is not settled.

---

## Summary

- **A/B testing** compares two prompt versions on the same test set, under identical settings, with a decision rule written beforehand.
- **Freeze the versions and every setting,** and change one thing at a time where possible.
- **Randomise the order per input** and strip labels, so that expectations and position do not decide the result.
- **Run each version several times per input,** because outputs vary; analyse by input, not by run.
- **Use paired outcomes.** Only inputs on which the versions disagree carry information about which is better.
- **McNemar's test** is the standard starting point for paired pass and fail data, and the power depends on the number of discordant pairs.
- **Peeking** and **many comparisons** both inflate false results; fix the stopping point, name one primary comparison and confirm surprising winners on fresh inputs.
- **Log every test,** including interim reads and comparisons that were not used.

---

## Self-Check

1. Define a prompt A/B test and name the four parts of a decision rule.
2. Why is a comparison made by reading the first few outputs unreliable, even when the reader is careful?
3. What must be frozen in both versions before a test begins, and why does a change in a setting count as a difference between versions?
4. Why should the inputs for a comparison be chosen before either version is run?
5. Explain why the order of outputs should be randomised per input rather than for the whole session.
6. A version passes 4 of 5 runs on one input and another passes 5 of 5. Why should both runs be recorded, and how should the input's result be summarised?
7. Why does treating every run as an independent case overstate the evidence from a test?
8. In a paired comparison, which inputs carry information about which version is better, and which do not?
9. A paired test has 200 inputs but only 12 discordant pairs. Explain why the test may be weak, and what you would change in the plan.
10. A team reads results every day and releases the first version that looks significantly better. Describe the problem, and say what the team should have fixed in advance.
11. Twenty comparisons are made at the five per cent level, and none of the versions is truly better. Estimate the chance of at least one favourable result, and describe two ways to reduce the risk.
12. A test shows a small but statistically clear advantage for version B on a fresh set of inputs. What further questions would you ask before releasing it?

### Answer Key

1. A prompt A/B test compares two prompt versions on the same test set, under identical settings, with a decision rule set before judgement. The four parts are the measure, the smallest difference that matters, the sample size and the stopping point.
2. Reading a few outputs favours the cases that were read, the order in which they were read and the memory of a good or bad output. Careful reading does not remove these effects, because the sample itself is too small and too selected.
3. The wording, the model identifier, the sampling settings, the output length limit, the tools and any system text must be frozen. A changed setting alters the output as much as a changed wording does, so it is a difference between versions even when it looks minor.
4. If inputs are chosen after the results are seen, the comparison can be steered toward the version the team prefers. Fixing the inputs first keeps the test a test.
5. A fixed order across the session lets a reader pick up a pattern unrelated to the outputs, such as a version always appearing first. Randomising per input spreads any position effect across both versions.
6. Both runs should be recorded because the spread is part of the result. The input's result for each version is the share of runs that pass, so 4 of 5 and 5 of 5 are different profiles even though both mostly pass.
7. Runs of the same input are related, so they do not supply independent evidence. The number of effectively independent cases is the number of inputs, and the analysis should be based on that.
8. Inputs on which both versions pass or both fail are concordant and give no information about which version is better. Inputs on which exactly one version passes are discordant and carry that information.
9. Power depends on the discordant pairs, so 12 of 200 gives little to work with. The plan should estimate the discordance rate from a pilot and choose the sample to make the smallest meaningful difference detectable, or change the inputs so that more of them discriminate between versions.
10. Reading repeatedly and stopping at the first favourable look gives the test an unknown number of chances to be wrong. The team should have fixed the sample size and stopping point, and written the decision rule before the first look.
11. The chance of at least one favourable result is about 1 − 0.95²⁰, or roughly 64 per cent. Two ways to reduce the risk are to name one primary comparison and decide on it alone, and to adjust the threshold for the number of comparisons or confirm any winner on fresh inputs.
12. Ask whether the rule and the sample size were fixed in advance, whether the advantage is large enough to matter in practice, whether the fresh inputs resemble real use, whether runs were repeated enough to show the spread, and whether any other comparisons were made before this one.

---

## Glossary

| Term | Meaning |
|---|---|
| Concordant pair | An input on which both versions pass or both fail. |
| Decision rule | A criterion, written before judgement, that states what result will lead to adopting a version. |
| Discordant pair | An input on which exactly one of the two versions passes. |
| Interim look | A reading of results made before the planned sample size has been reached. |
| McNemar's test | A test for a difference between two proportions measured on the same subjects, based on discordant pairs. |
| Paired comparison | A comparison in which each input produces an outcome under both versions, and the analysis uses that pairing. |
| Peeking | Reading results repeatedly and stopping when they look favourable, which inflates false results. |
| Prompt version | One fixed wording of a prompt together with its settings. |
| Randomised order | A random choice, made for each input, of which version's output is shown first. |
| Test set | A fixed set of inputs used to compare prompt versions, kept stable so that results can be compared. |
