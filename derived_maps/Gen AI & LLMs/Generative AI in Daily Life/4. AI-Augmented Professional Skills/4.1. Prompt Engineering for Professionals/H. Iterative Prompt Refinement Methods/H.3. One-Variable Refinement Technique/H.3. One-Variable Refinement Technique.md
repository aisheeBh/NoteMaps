# H.3. One-Variable Refinement Technique

In an illustrative case, a claims team revised its summary prompt on a Friday afternoon. The author added a persona line, replaced an example and tightened the length limit, all in one edit. The next day's summaries were better and the team was pleased. A week later a new kind of claim produced a broken summary, and nobody could say whether the persona, the example or the length limit had earned the earlier gain, or whether they were now working against one another.

> **Definition — One-variable change:** an edit that alters exactly one component of a prompt version, while the test set, settings and procedure stay as they were.

> **Definition — Component:** one separable part of a prompt, such as its instruction, one of its examples, its context, its output specification, one constraint, its role line or the order in which material is placed.

> **Definition — Baseline version:** the unchanged prompt version against which every candidate change is compared.

> **Definition — Test set:** a fixed set of inputs used to compare prompt versions. Its contents do not change while versions are being compared.

> **Definition — Confound:** any difference between two versions, other than the intended change, that could account for a difference in results.

> **Definition — One-factor-at-a-time experimentation:** a design in which one factor is varied while every other factor is held at a baseline value, and each change is compared with that baseline.

> **Definition — Interaction:** a situation in which the effect of one change depends on the state of another part of the prompt.

> **Definition — Change log:** the record of what changed in each version, why it changed, and the test results before and after.

This method covers how to change one part of a prompt at a time, compare the result with an unchanged version and decide what to keep. Judging outputs with rubrics, and deciding whether a difference is statistically reliable, are separate matters and are not treated here.

**Why it matters**

- A single change has a single candidate cause for any difference in results, so the writer can say what helped and what harmed.
- Several edits at once make the result a mixture. A later failure then cannot be traced to any of the edits.
- Each step is slower than a bundled rewrite, but each step leaves a result that can be used again.
- The method turns repair into a sequence of decisions that a colleague can follow, question and reverse.

---

## Why Change One Thing at a Time

The idea of varying one thing while holding the rest constant is older than prompting. It is the basic logic of controlled comparison, and it is the reason a clean before-and-after pair means more than a pile of edits.

### An old idea in experimental design

**Study card — Fisher (1935), *The Design of Experiments* (book)**

- **Design:** a treatise on planning experiments, drawing mainly on field trials, rather than a report of one experiment. It sets out randomisation and the factorial design.
- **Finding:** several factors can be varied together in a factorial design, so that the effect of each factor, and of their interactions, is estimated from the same set of trials. The trials need no more runs than would be needed to measure any one factor with the same precision.
- **Significance:** Fisher argued against the older practice of varying one factor at a time, because that practice cannot reveal how factors combine.
- **Caveat:** the book's examples come from the experimental practice of its time. Applying its argument to prompts is an inference that this method makes, not a result the book tested on language models.

One-factor-at-a-time work was the common practice before the factorial argument gained ground. It has two properties that matter for prompts. Its results are easy to attribute, because each step has one cause. Its blind spot is that it cannot show when two parts of a prompt work only in combination. The method inherits both properties, so it keeps the first and must guard against the second.

**Table 1.** One-variable testing compared with a factorial design, for a prompt with several components that each have two states.

| Attribute | One-variable (one-factor-at-a-time) | Factorial |
|---|---|---|
| Versions needed for k components, each in two states | k + 1 (the baseline and one change per component) | 2 to the power k (every combination) |
| Attribution of a change | Direct: one change, one candidate cause | Shared among components, and needs analysis |
| Detects interactions | No | Yes |
| Practical to run by hand | Yes, with a readable record at each step | Rarely, once more than a few components are involved |
| Best suited to | Diagnosing a prompt and repairing it step by step | Mapping which combinations of components matter |

> **Key point:** one-variable refinement is a disciplined way to diagnose and repair a prompt. It is not a complete way to search for the best combination of its parts.

---

## The Procedure in Order

The procedure has a fixed order. Each step exists to protect the comparison that follows it.

**Figure 1.** A baseline version and a candidate that differs in one component, both run under identical conditions.

![Figure 1. A baseline version and a candidate that differs in one component, both run under identical conditions](fig-H3-baseline-vs-change.svg)

1. **Freeze the baseline.** Fix the wording and settings, and run it several times on the test set.
2. **Choose one component.** Select it because the failure evidence points to it, not because it is the easiest to edit.
3. **Make one change.** Write the change in one sentence before running it.
4. **Run the candidate on the same test set.** Use the same settings, the same number of runs and the same input order.
5. **Check that nothing else differs.** Compare the two versions word for word, and confirm that only the chosen component changed.
6. **Compare by criterion and by input.** Record which inputs passed and failed under each version.
7. **Keep or revert, and log the decision.** A kept change becomes the new baseline.

**Figure 2.** The sequence of single-change steps, with the check for unintended differences and the return to the log.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    A["Freeze the baseline V0<br/>and record its results"]
    B["Choose one component<br/>by failure evidence"]
    C["Make one change<br/>and state it in one sentence"]
    D["Run V1 on the same test set<br/>with the same settings and runs"]
    E{"Does the candidate differ<br/>only in that component?"}
    K["Remove the extra difference<br/>and run again"]
    F["Compare results by criterion<br/>and by input"]
    G{"Is the change better than<br/>the run-to-run spread?"}
    H["Keep the change<br/>and make it the new baseline"]
    I["Revert the change<br/>and record why"]
    J["Log the version, the change,<br/>the reason and both results"]

    A ==> B ==> C ==> D ==> E
    E -- "no" --> K -.-> D
    E -- "yes" --> F ==> G
    G -- "yes" --> H ==> J
    G -- "no" --> I ==> J
    J -. "choose the next component" .-> B

    class A core
    class B,C,D,F key
    class E,G key
    class K caution
    class H good
    class I detail
    class J accent
```

### Freeze the baseline

- The baseline is a prompt version: one fixed wording plus its settings. Record it exactly, including the model identifier and the date of the runs.
- Run the baseline several times on the test set before any change. Without its spread, no later difference can be read as a difference.
- Keep the baseline unchanged while candidates are tested against it. If the baseline is edited, every earlier comparison is lost.

### Change exactly one component

- A change is one component serving one purpose. Two sentences that both state the same instruction count as one component. A new example and a new length limit count as two, even if they were written in the same minute.
- The component list is short in practice: the instruction, one example, the context, the output specification, one constraint, the role line, and the order in which material is placed.
- **Watch out:** a change to one component can alter more than its meaning. It can change the length of the prompt, the order of the material, the separators or the capitalisation, and each of these can move the output on its own.

### Hold everything else fixed

- Keep the model version, the settings, the test set, the number of runs, the scoring rules and the input order identical between the two versions.
- A provider may update a model between runs. If that happens, the comparison is no longer controlled, and the baseline must be rerun on the new model before any candidate is judged.

---

## Avoiding Confounding

A confound is anything that moves with the change. When a confound is present, a difference in results cannot be assigned to the component the writer edited. Most confounds in prompt work are not in the wording at all.

**Table 2.** Common confounds in prompt comparisons, how each one appears and how to prevent it.

| Source of confound | How it appears | How to prevent it |
|---|---|---|
| Two edits in one step | An improvement cannot be assigned to either edit | Make one change, test it, and hold the second edit for its own step |
| Hidden change in length | A new example makes the prompt longer, and length moves the output | Record the length of each version; where length is not the question, keep it matched |
| Formatting change | Separators, capitalisation, spacing or line breaks differ | Treat formatting as a component, and keep it unchanged unless it is the variable |
| Test-set drift | An input is added or replaced between the two versions | Freeze the test set and record its identifier |
| Model change | The provider updates the model between runs | Rerun the baseline on the same day and on the same model |
| Scoring change | The criteria are reworded while the outputs are judged | Write the criteria before the first run and do not change them during comparison |

- Formatting is the least visible confound, and it can matter a great deal. Sclar and colleagues (2024) found that changes in formatting alone, such as separators and capitalisation, could move accuracy substantially in a few-shot setting.
- Order is a confound too. Lu and colleagues (2022) found that changing only the order of the same few examples could move few-shot performance from near the best reported result to close to chance.
- **Key point:** if an example is the variable, its order, its format and its length must be held as they were, or the example's effect is merged with theirs.

---

## Limits: When One Variable Misses the Answer

One-variable testing has a blind spot. When two components work only in combination, changing each on its own from the baseline shows a modest effect for each and misses the large effect of the pair. This is an interaction, and it is the reason the factorial argument matters for prompt work.

**Figure 3.** Four prompt versions across two factors, with the path that a one-at-a-time sequence takes (illustrative pass rates).

![Figure 3. Four prompt versions across two factors, with the path that a one-at-a-time sequence takes (illustrative pass rates)](fig-H3-interaction-grid.svg)

**Table 3.** Illustrative pass rates for four versions, and whether a one-at-a-time sequence from the baseline reaches each one.

| Version | Instruction | Example | Pass rate (illustrative) | Reached by one-at-a-time steps |
|---|---|---|---|---|
| V0 (baseline) | Plain | None | 40% | Yes, as the baseline |
| V1 | Specific | None | 45% | Yes, as step 1 |
| V2 | Plain | One | 50% | Yes, as step 2 |
| V3 | Specific | One | 80% | No |

### Worked example (illustrative): the pair that a sequence misses

1. **Step 1:** changing the instruction from plain to specific moves the pass rate from 40% to 45%, a gain of 5 points.
2. **Step 2:** starting again from the baseline and adding one example moves the pass rate from 40% to 50%, a gain of 10 points.
3. **Sum of single gains:** 5 plus 10 is 15 points.
4. **The pair:** a specific instruction with one example reaches 80%, a gain of 40 points over the baseline.
5. **Reading:** the gain from the pair is larger than the sum of the single gains, by 25 points. That excess is the mark of an interaction. A sequence of single changes concludes that each part helps modestly and never tests the combination.

> **Watch out:** the one-at-a-time sequence can also be misleading about order. Whether the instruction is changed before or after the example can change what the sequence finds, so the path itself should be recorded.

> **Remember:** a large gain from a combination, which no single change predicted, is a reason to test the combination directly, not to assume the single effects add up.

---

## Choosing Which Component to Change First

The order of the sequence matters, because early changes set the baseline for later ones. The choice rests on three pieces of evidence.

- **Failure evidence.** Start with the component linked to the most frequent failure in the failure log, using the symptom types and probable causes from the diagnosis step.
- **Likely effect.** Prefer components whose change could plausibly move the failing criterion. A component that cannot affect the failure is a poor first test, however interesting it is.
- **Cost and reversibility.** Prefer components that are cheap to change and easy to revert. A large rewrite is harder to undo and hides more differences.

- **Content before style.** Components that decide what content is required usually come before those that shape style, because a style change cannot repair missing content.
- **One failure at a time.** Choose the component for the failure that matters most. Do not pick the change that seems most elegant.

**Figure 4.** Candidate components placed by their likely effect and their cost to test (illustrative placement).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
quadrantChart
    title Choosing which component to test first
    x-axis Low cost to test --> High cost to test
    y-axis Low likely effect --> High likely effect
    quadrant-1 Test early
    quadrant-2 Plan with care
    quadrant-3 Defer or bundle
    quadrant-4 Test when convenient
    Output format specification: [0.15, 0.82]
    Missing constraint: [0.22, 0.72]
    Placement of material: [0.32, 0.64]
    Example order: [0.38, 0.52]
    Role line: [0.10, 0.22]
    Full instruction rewrite: [0.76, 0.66]
    Added background document: [0.86, 0.80]
    Separator and formatting: [0.14, 0.38]
```

> **In practice:** teams keep a short candidate list drawn from the failure log, ordered by this kind of judgement. The list is written before testing begins, so that the order is not chosen after seeing which change happened to work.

---

## Comparing Against the Baseline

A candidate is compared with the baseline on the same inputs, item by item and criterion by criterion. Counting passes for each run gives a rate, and the rates from repeated runs give a spread.

- Record the passes for each run of each version, not an average alone.
- A change counts as an improvement only if its results lie clearly outside the spread of the baseline runs.
- Look at the individual inputs. A change that helps one input and harms another is a trade-off, and both halves must be recorded.

**Figure 5.** Criteria passed in six runs of the baseline and six runs of a one-change candidate, on the same ten-item test set (illustrative figures).

![Figure 5. Criteria passed in six runs of the baseline and six runs of a one-change candidate, on the same ten-item test set (illustrative figures)](fig-H3-spread-comparison.svg)

- In the illustrative runs, the candidate's median is higher, but its lowest run equals the baseline's highest. The result suggests a real gain that is not yet clearly separated from the spread, and more runs or inputs are the next step.
- Formal comparison of two versions, with its own statistical logic, is a separate matter and is not covered here.

> **Watch out:** reading a difference from a single input. A change that improves the example the writer had in mind may not improve the test set as a whole.

> **Watch out:** deciding the test set after seeing the results. The inputs must be chosen before the comparison begins, or the comparison is tuned to them.

---

## When to Stop a Sequence of Single Changes

A sequence of single changes has no natural end. Each candidate can be justified by some imagined failure, and the prompt grows while its reliability does not improve. The stopping conditions below are specific to a one-variable sequence.

- **The criteria pass.** The current baseline meets the criteria across repeated runs on the test set.
- **The last change is within the spread.** A candidate that does not clearly exceed the baseline spread has reached a plateau for this component.
- **The remaining failures are not wording problems.** If they trace to missing material, a model limit or an ill-posed task, further single changes to the wording will not repair them.
- **The untested candidates are low value.** The components left to test are unlikely to move the failing criterion.
- **Two changes conflict.** When an improvement on one criterion costs another, the priority between the criteria must be settled in writing before testing continues.

**Figure 6.** The decision after each single-change test, from continuing to stopping.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    A["Baseline and candidate tested<br/>on the same test set"]
    B{"Do the criteria pass<br/>on repeated runs?"}
    C["Accept the version<br/>and log the changes"]
    D{"Does the last change lie<br/>outside the baseline spread?"}
    E{"Do the remaining failures<br/>trace to an untested component?"}
    F["Test the next component<br/>chosen by failure evidence"]
    G["Stop the wording changes<br/>and change the material or task"]
    K["Stop this line of change<br/>and record the plateau"]

    A ==> B
    B -- "yes" --> C
    B -- "no" --> D
    D -- "yes" --> E
    D -- "no" --> K
    E -- "yes" --> F
    E -- "no" --> G
    F -. "run the same test set" .-> A

    class A key
    class B,D,E key
    class C good
    class F accent
    class G caution
    class K detail
```

> **Remember:** stop when a sequence stops producing evidence, not when a change seems reasonable. A change that cannot be measured has no place in the baseline.

> **Watch out:** stopping after the first change that works. A single success says nothing about the components that were not tested, or about combinations that were never reached.

---

## Recording Each Change in a Change Log

A change log is the record that makes a sequence of single changes usable later. Without it, the reasons for each edit are lost, and the next person repeats the test.

- **Version:** the identifier of the candidate and the baseline it was compared with.
- **Component:** the one part that changed, named from the list of components.
- **Before and after:** the exact text of the component in each version.
- **Reason:** the failure identifier from the failure log that prompted the change.
- **Test set and runs:** the identifier of the test set and the number of runs for each version.
- **Results:** the passes per run and per criterion, for both versions.
- **Decision and date:** whether the change was kept or reverted, and when.

> **Remember:** a change log entry that does not record the baseline it was compared with cannot be interpreted. The comparison is the evidence; the edit is only the claim.

---

## Case Study (illustrative): A Claims Summary Prompt Revised One Step at a Time

- **Situation:** a claims team uses a model to summarise claim files for senior adjusters. The summaries must state the claim type, the amount, the policy clause and any safety concern.
- **Problem:**
  - the bundled edit from the opening improved the summaries of common claims but broke the summaries of a new claim type;
  - the team could not say which of the three edits caused the improvement, or which caused the breakage;
  - the adjusters asked for the summaries to be shorter, and no one had tested whether shortness and completeness conflicted.
- **Diagnosis and actions:**
  1. Restored the earlier version as the baseline and ran it six times on a fixed set of twelve claim files, including the new claim type.
  2. Tested the persona line alone. The pass count stayed within the baseline spread, so the team recorded no gain and removed it.
  3. Tested the replaced example alone. It improved the claim-type field on the new claim type, and the change was kept.
  4. Tested the length limit alone. It shortened the summaries and dropped the policy clause in several files, so it was reverted and replaced with a rule that the clause must always be stated.
  5. Logged each step with its test result and its reason.
- **Result (illustrative):** the final version passed the criteria on the fixed set in most runs, and the new claim type was handled correctly. The shortness the adjusters wanted was achieved only by listing the required fields compactly.
- **Side effects / caveats:** the sequence took longer than the bundled edit would have, and the fixed set reflected only the claim types the team had seen.
- **Lesson:** the persona and the length limit were not useful on their own. The example did the work, and the length limit had been silently removing a required element. Single steps exposed both.

---

## Open Questions

- **How many components should a sequence test before stopping?**
  - The answer depends on how many interactions are likely, and that is usually unknown before testing.
- **When is a one-at-a-time sequence enough, and when is a combined search needed?**
  - A large unexplained gain from a pair suggests interaction, but no general rule identifies it in advance.
- **How many repetitions are needed before a difference can be read?**
  - The spread varies between tasks, models and criteria, and no standard number has been settled.
- **Do the effects of one component persist when another changes?**
  - Interaction makes that uncertain, and the answer may differ between models and between versions of the same model.

---

## Summary

- **One-variable refinement** changes exactly one component of a prompt version and compares the result with an unchanged baseline on the same test set.
- **The procedure** freezes the baseline, chooses one component, makes one change, holds everything else fixed, compares by criterion and input, and logs the decision.
- **Confounds** are anything that moves with the change, including hidden changes in length, formatting, test-set membership, model version and scoring rules.
- **Formatting and order** can change results on their own, so they must be treated as components.
- **Fisher's argument** in 1935 was that factorial designs estimate interactions that one-factor-at-a-time designs cannot see.
- **Interactions** appear as a combined gain larger than the sum of the single gains, and a one-at-a-time sequence can miss them.
- **Choose the first component** by failure evidence, likely effect and cost to test, and prefer content-defining components before style components.
- **Compare by spread:** a change counts only if its results lie clearly outside the spread of the baseline runs.
- **Stop** when the criteria pass, when the last change is within the spread, when remaining failures are not wording problems, or when the untested candidates are low value.
- **Record** every change with its reason, its before and after text, its test result and its decision.

---

## Self-Check

1. Define a one-variable change and name four components a prompt may contain.
2. Why does a bundled edit make a later failure hard to trace? Give one example.
3. List the seven steps of the procedure in order, and say which step protects against a confound.
4. What is the difference between a baseline version and a candidate version?
5. Name three hidden confounds that are not in the wording itself, and say how each would be prevented.
6. Explain why changing only the order of examples can count as a change to a component.
7. What did Fisher argue about one-factor-at-a-time experiments, and what does the argument imply for prompt work?
8. Using the illustrative pass rates in the worked example, calculate the sum of single gains and the excess gained from the pair. What does the excess indicate?
9. Give two reasons to test a content-defining component before a style component.
10. A candidate's pass count is six, seven and eight across three runs, and the baseline's is five, six and seven. Is the change clearly an improvement? What would you do next?
11. Name four stopping conditions for a sequence of single changes, and say which one should prevent further wording changes.
12. A team changes two components in one step and gets a gain. What should they do before accepting it, and what should the change log record?

### Answer Key

1. A one-variable change alters exactly one component while the test set, settings and procedure stay fixed. Examples of components are the instruction, one example, the context, the output specification, a constraint, the role line and the order of material.
2. When two edits are made together, a result cannot be assigned to either. A later failure then has no reliable candidate cause, because the writer does not know which edit produced the behaviour that now fails.
3. Freeze the baseline; choose one component; make one change; run the candidate on the same set; check that nothing else differs; compare by criterion and input; keep or revert and log. The check that nothing else differs protects against confounds.
4. The baseline is the unchanged version against which others are judged. A candidate is a version that differs from the baseline in one component, tested on the same conditions.
5. Length (a new example lengthens the prompt), formatting (separators, capitalisation or spacing), test-set drift (an input added between versions), model change (an update during the runs) and scoring change (criteria reworded during judging). Prevention is to match or record length, treat formatting as a component, freeze the test set, rerun the baseline on the same model and write the criteria before testing.
6. The order of examples is part of how the examples are presented. A change in order alters the prompt in a way that can move the output, so it is a change to a component in its own right.
7. Fisher argued that factorial designs estimate the effect of several factors and their interactions with no more trials than one factor needs at the same precision, and that one-factor-at-a-time designs cannot reveal interactions. For prompts, it implies that a sequence of single changes can miss combinations that matter, and that a large unexplained gain from a combination should be tested directly.
8. The single gains are 5 and 10 points, a sum of 15. The pair gives 40 points over the baseline, so the excess is 25 points. The excess indicates an interaction: the parts work better together than their separate effects predict.
9. A content-defining component decides what must be present, and a style change cannot repair missing content. Testing content first also avoids spending effort on style differences that are masked by content failures.
10. The candidate's range is six to eight and the baseline's is five to seven, so they overlap at six and the change is not clearly an improvement. The next step is more runs or more inputs, not acceptance, and the team should record the result as unresolved.
11. The criteria pass on repeated runs; the last change lies within the spread; the remaining failures are not wording problems; the untested candidates are low value. The condition that should prevent further wording changes is that the remaining failures are not wording problems, because more rewording cannot repair missing material, a model limit or an ill-posed task.
12. Before accepting, they should test each component separately, or test the combination against the baseline with repeated runs, to see whether the gain reflects an interaction or a confound. The log should record both changed components as one step, state that they were not separated, and record the test results and the decision.

---

## Glossary

| Term | Meaning |
|---|---|
| Baseline version | The unchanged prompt version against which candidate changes are compared. |
| Change log | A record of what changed in each version, why, and the test results before and after. |
| Component | One separable part of a prompt, such as its instruction, an example or its output specification. |
| Confound | A difference between versions, other than the intended change, that could explain a result. |
| Factorial design | An experimental design that varies several factors together and estimates their interactions. |
| Interaction | A situation in which the effect of one change depends on another part of the prompt. |
| One-factor-at-a-time experimentation | Varying one factor while holding the others at baseline, and comparing each change with the baseline. |
| One-variable change | An edit that alters exactly one component while everything else stays fixed. |
| Spread | The range of results across repeated runs of the same version on the same test set. |
| Test set | A fixed set of inputs used to compare prompt versions. |
