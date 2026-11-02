# H.1. Why First-Draft Prompts Often Need Revision

In an illustrative case, a marketing manager asks a model to "summarise these customer interviews for the leadership team". The reply is tidy, balanced and fluent. It gives equal weight to dozens of minor remarks and leaves out the one pattern the leadership team needed: three of the five largest accounts described a recent pricing change as a reason to look at competitors. The request was carried out as written. It still failed, because nothing in the request said what the summary was for.

A first draft of a prompt is a guess about what the model needs in order to produce an acceptable output. The writer holds the purpose, the criteria and the background in mind, and none of these reach the model unless the text carries them. Revision is the process of finding which parts of the guess were wrong, and it is the only reliable way to find out.

> **Definition — First-draft prompt:** the first complete wording of a prompt, written before its behaviour has been observed and therefore treated as a hypothesis about what will produce an acceptable output.

> **Definition — Hypothesis about the reader:** a claim that a given wording, read by a model with no access to the writer's intentions, will lead to outputs that meet the stated criteria. Like any hypothesis, it can be false, and it can be tested.

**Why it matters**

- A first draft is usually written quickly, from the writer's memory of the task, so its gaps are invisible to the person who wrote it.
- A draft that produces fluent output gives no signal about which of its assumptions were right. Fluency looks the same whether the draft is good or poor.
- A revision that starts from a correct diagnosis takes fewer rounds than one made by impression, and it leaves a record of why each change was made.

Scope: this section concerns why a draft that looks finished may not yet be fit for use. It is about what the writer has left out, not about how each sentence reads.

---

## Why a First Draft Predicts Poorly

### The draft is written from inside the task

- The writer knows the purpose of the output, who will read it, the material behind it, the history of the request and what each key word is meant to cover.
- While drafting, the writer supplies all of this silently. The words on the page feel complete because the writer's knowledge fills each gap as the text is read.
- A model has none of that knowledge. It receives the text, and only the text.

**Study card — Camerer, Loewenstein and Weber (1989), "The Curse of Knowledge in Economic Settings: An Experimental Analysis" (Journal of Political Economy)**

- **Design:** experiments in which some participants held private information that others did not, with individual decisions compared against market settings.
- **Finding:** better-informed participants often failed to set their private knowledge aside when predicting how less-informed participants would judge a situation. Setting that knowledge aside would have served their own interests. Market conditions reduced the effect but did not remove it.
- **Significance:** knowledge that the writer cannot easily unlearn distorts the writer's picture of what others will understand. This is the mechanism behind most missing context in prompts.
- **Caveat:** the experiments concerned economic decisions. Applying the same mechanism to prompt writing is an inference, not a result the study tested.

> **Watch out:** a writer who rereads a draft is the worst-placed judge of whether it is complete. The knowledge that makes the draft feel clear is the same knowledge that hides what is missing from it.

### A first draft is still worth writing

- The first draft is the cheapest probe available. It shows quickly whether the model understands the task at all, which material it uses and where it departs from what was wanted.
- Its value lies in testing an assumption. Treated as a finished product, it skips the only stage where its assumptions are checked.
- A first draft therefore has a job to do: to produce evidence. Whether it succeeds at that job is measured by what it reveals, not by how good the first output looks.

---

## Five Gaps Between Intent and Text

A gap between intent and text is the distance between what the writer means and what the words actually state. Five gaps account for most first-draft failures in professional work. They overlap, and one draft often has several at once.

**Table 1.** The five common gaps, what the writer knows, what the draft says and the symptom each one produces.

| Gap | What the writer knows | What the draft says | Typical symptom |
|---|---|---|---|
| Unstated success criteria | What a good result looks like | "Summarise", "review" or "improve" | Output looks plausible, and two reviewers disagree about whether it is good |
| Assumed background | The organisation, its history and its audience | Little or nothing about them | Output is generically right but wrong for this organisation |
| Private meanings | What "urgent" or "significant" excludes | The bare word | Labels applied inconsistently across items |
| Untested edge cases | The awkward inputs that actually arrive | Written with typical inputs in mind | Failures on missing, contradictory or unusual material |
| No stopping point | When the task is finished | No length, count or completion condition | Output stops arbitrarily or runs on |

### Gap 1: the success criteria are unstated

- **Mechanism:** an undefined target is filled with the most typical version of the task. The model has no way to know which version the writer had in mind.
- **Symptom:** the output is competent but generic, and a reviewer's verdict depends on what the reviewer personally expected.
- **Direction of repair:** state tests that a reader could apply to the output, such as "names each pricing complaint and the number of accounts raising it".

### Gap 2: the background is assumed

- **Mechanism:** the organisation's definitions, earlier decisions and the audience's existing knowledge exist only in the writer's head.
- **Example (illustrative):** a draft that says "the leadership team already knows about the Q2 change" leaves the model to decide whether to re-explain the change, treat it as new, or ignore it.
- **Direction of repair:** write down what a capable newcomer to the organisation would need in order to do the task correctly, and no more.

### Gap 3: the words carry private meanings

- **Mechanism:** words such as "significant" or "high-risk" have boundaries in the writer's mind that never reached the page.
- **Symptom:** the same word is applied to different items in different ways, and the writer cannot tell from the output which boundary was used.
- **Direction of repair:** define the words that decide the outcome, with one boundary case each. Precision of wording in general is a separate matter; the concern here is only the words on which the result turns.

**Figure 1.** The same request as the writer means it, as it is stated, and as the model reads it (schematic).

![Figure 1. The same request as the writer means it, as it is stated, and as the model reads it (schematic)](fig-H1-intent-gap.svg)

### Gap 4: the edge cases are untested

- **Mechanism:** the first draft is written with typical inputs in mind, so its wording is shaped by the cases the writer has already imagined.
- **Symptom:** failures appear only with missing fields, contradictory sources, unusual language or very long material.
- **Direction of repair:** list the awkward inputs before the first run and check how the draft treats each one. Edge cases are not a remote risk. They are the cases most likely to arrive in production, because the typical cases were the ones the writer chose.

### Gap 5: the stopping point is unspecified

- **Mechanism:** "make it better" and "analyse this" define no end. Either the model stops at an arbitrary point or the writer does.
- **Symptom:** outputs vary greatly in length and completeness, and revisions keep producing new changes with no clear reason to accept or reject any of them.
- **Direction of repair:** define completion through a count, a list of required fields, or a condition that the output must satisfy.

**Figure 2.** A first draft checked for each gap before its first run.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    D["First draft<br/>one wording and its settings"]
    A1{"Is the purpose<br/>written in the text?"}
    A2{"Are the success criteria<br/>written as checks?"}
    A3{"Is the background a newcomer<br/>would need written down?"}
    A4{"Are awkward inputs<br/>listed and tested?"}
    A5{"Is the stopping point<br/>defined?"}
    G["Gap located<br/>add the missing element"]
    R["Run the draft and<br/>record the output"]

    D ==> A1
    A1 -- "no" --> G
    A1 -- "yes" --> A2
    A2 -- "no" --> G
    A2 -- "yes" --> A3
    A3 -- "no" --> G
    A3 -- "yes" --> A4
    A4 -- "no" --> G
    A4 -- "yes" --> A5
    A5 -- "no" --> G
    A5 -- "yes" --> R
    G -. "check the draft again" .-> A1

    class D core
    class A1,A2,A3,A4,A5 key
    class G caution
    class R good
```

---

## Why One Good Output Proves Little

A first output that looks right is the most persuasive evidence a writer will ever see, and it is the weakest. Three mechanisms explain why.

### The first output comes from the easiest case

- The first test is usually the input the writer had in mind when drafting. That input is typically clean, complete and similar to the examples that shaped the wording.
- A draft is therefore tested on the cases it was designed for. Its behaviour on other cases is still unknown.
- **Watch out:** a draft that handles the writer's own example has shown that it can work on that example. It has shown nothing about the inputs the writer did not imagine.

### Outputs vary between runs

- Even with an unchanged prompt and settings, a model may produce different outputs on different runs. Settings that reduce randomness narrow the variation but do not, in general, remove it.
- A single good run is therefore one sample from a spread. Its quality tells the writer that the spread includes good outputs, not how often they occur.
- Run-to-run variation is measured by repeating the same input several times and recording every result.

> **Definition — Run-to-run variation:** the difference in output between two runs of the same prompt on the same input. It is the first thing to measure before judging whether a change in wording has made a difference.

**Figure 3.** Scores from two draft versions on the same ten-item test set, over five runs each (illustrative figures; schematic, not plotted from a single dataset).

![Figure 3. Scores from two draft versions on the same ten-item test set, over five runs each (illustrative figures; schematic, not plotted from a single dataset)](fig-H1-run-spread.svg)

### A success does not reveal its cause

- A good output may owe its quality to the wording, to the order of the material, to an example that happened to be typical, or to a lucky sample.
- Without a second run and a second input, these explanations cannot be separated.
- **Key point:** a good output is a reason to keep testing, not a reason to stop.

---

## Revision as Testing a Hypothesis

If a first draft is a hypothesis about the reader, revision is the process of testing it and changing it where it fails. The cycle has four steps: observe the output, diagnose a probable gap, change the draft and test again. The steps are called the refinement cycle in this subject, and each one is only as good as the evidence behind it.

> **Definition — Refinement cycle:** the repeated sequence of observing a prompt's outputs, diagnosing why they fall short, changing the prompt and testing whether the change helped, with each step recorded.

**Figure 4.** A draft treated as a hypothesis, tested on a fixed set and revised where its predictions fail.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    H["Draft as hypothesis<br/>predicts what the output will contain"]
    O["Run on the fixed test set<br/>several times"]
    C{"Does the output match<br/>the prediction and the criteria?"}
    OK["Accept this version<br/>and record the evidence"]
    DG["Diagnose the gap<br/>which element is missing or unclear"]
    CH["Change one element<br/>of the draft"]

    H ==> O ==> C
    C -- "yes" --> OK
    C -- "no" --> DG ==> CH
    CH -. "test the same set again" .-> O

    class H core
    class O,C key
    class DG accent
    class CH detail
    class OK good
```

### Self-critique helps only with outside information

- A model can be asked to critique its own draft and then revise it. The idea has real support. Madaan and colleagues (2023) showed that an output can be improved by a loop of generation, feedback and refinement, with the same model supplying the feedback.
- Whether such a loop helps depends on what the critic can check. A critique that draws only on the draft's own wording can repeat the draft's blind spots.

**Study card — Madaan and colleagues (2023), "Self-Refine: Iterative Refinement with Self-Feedback" (arXiv, 2023)**

- **Design:** one language model produced a first output, gave feedback on that output and revised it, repeating the cycle. No extra training or labelled data was used. Seven tasks, from dialogue responses to mathematical reasoning, were tested with several models, including GPT-4.
- **Finding:** the refined outputs were on average about 20 percentage points better, in absolute terms, than one-step generation by the same model.- **Significance:** a first output is rarely the limit of what a model can do when a structured revision is applied.
- **Caveat:** the gains were measured on the authors' tasks, with feedback supplied by the same model. Whether they transfer to a given professional task has to be tested on that task.

Huang and colleagues (2024) tested the same idea in a narrower form: models asked to revise their own reasoning without any external feedback, such as an answer key or a tool result, did not reliably improve, and sometimes got worse.

> **Watch out:** a request to "check your work" is useful only when the check uses information the model can access and the writer cannot easily replicate. Otherwise the revision is another draft, written with the same blind spots.

**Table 2.** Two ways of checking a revised draft, compared on what each one checks against.

| Check | What it is checked against | Strength | Limit |
|---|---|---|---|
| Model self-critique | The draft and the model's own judgement | Cheap, fast, can catch obvious slips | Shares the draft's blind spots; cannot see what the writer knows |
| External check | The source material, a written criterion or a fixed test set | Shows whether the output meets a standard someone else can apply | Requires the writer to define the standard and build the set |

---

## When to Stop Revising

Revision has no natural end. Each change can be justified by some imagined failure, and the draft grows longer while its reliability does not. A stopping rule is needed before the work begins.

> **Definition — Stopping rule:** a condition, written in advance, that decides when a prompt version is accepted or when revision ends.

- **Criteria met on the fixed set:** the version passes the written checks on every item of the test set, across repeated runs, and not only on the best run.
- **Fresh inputs also pass:** a small set of new inputs, not used to shape the wording, also meets the criteria. A version that passes only the set it was built on has been tuned to it.
- **Remaining failures are acceptable:** the failures that remain are rare, low-cost and visible to a reviewer, given the stakes of the task.
- **The failures are not wording problems:** the remaining errors come from missing data, a model limit or a task that is ill-posed. Further rewording will not fix these, and the response is to change the material, the task or the process.
- **Gains have flattened:** the last two or three changes produced no measurable improvement across repeated runs.

**Figure 5.** Measured quality against the number of revision rounds, with the acceptance threshold marked (schematic; not plotted from a single dataset).

![Figure 5. Measured quality against the number of revision rounds, with the acceptance threshold marked (schematic; not plotted from a single dataset)](fig-H1-stopping-curve.svg)

**Figure 6.** The decision after a version is tested: accept it, change the task or the material, or accept the limit and document it.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    T["Version tested on the fixed set<br/>and on fresh inputs"]
    P{"Does it meet the stopping rule<br/>across repeated runs?"}
    W{"Are the remaining failures<br/>wording problems?"}
    A["Accept the version<br/>and record the evidence"]
    RW["Make one further wording change<br/>and retest"]
    M["Change the material, the task<br/>or the process"]
    X["Accept the limit<br/>and document it for reviewers"]

    T ==> P
    P -- "yes" --> A
    P -- "no" --> W
    W -- "yes" --> RW
    RW -. "retest the same sets" .-> T
    W -- "no" --> M
    M -. "retest after the change" .-> T
    W -- "accepted as a limit" --> X

    class T,P,W key
    class A good
    class RW accent
    class M detail
    class X caution
```

**Table 3.** Signals that revision should stop, and what each signal calls for.

| Signal | What it suggests | What to do |
|---|---|---|
| Passes the criteria on repeated runs and on fresh inputs | The version has reached the stopping rule | Accept, record, and monitor sample outputs in use |
| The same failure returns after each rewording | The cause lies outside the wording | Examine the material and the task before rewriting again |
| Each change trades one failure for another | The criteria conflict | Settle the priority between the criteria, in writing |
| Several changes in a row produce no measurable gain | Diminishing returns | Stop, and decide whether the limit is acceptable |

---

## Case Study (illustrative): The Leadership Summary

- **Situation:** a consumer software firm's marketing team used a model to summarise about sixty customer interviews each quarter for the leadership team.
- **Problem:**
  - the first draft produced summaries that were fluent and balanced but did not highlight decisions the leadership team needed;
  - two team members, asked to judge the same summary, reached different verdicts on whether it was useful.
- **Diagnosis:**
  - the draft did not state the decision the summary served, so the model gave every remark equal weight;
  - "useful" had no written criteria;
  - the draft had only been run on one quarter's interviews, which had no pricing complaints.
- **Actions:**
  1. Added the purpose: the summary informs a decision on the price of the next product tier.
  2. Wrote three criteria: every pricing complaint is named with the number of accounts raising it; every claim is traceable to an interview; the summary states when the evidence is thin.
  3. Built a test set of four quarters' interviews, including one quarter with a known pricing problem.
  4. Ran each version three times on the set and recorded the results.
- **Result (illustrative):** the revised version named the pricing complaints in all three runs for the quarter that contained them. The first version named them in only one of three runs, and only by accident.
- **Side effects / caveats:** the criteria added length to the prompt, and the test set took two days to assemble. The team accepted that a new kind of interview would need new test items.
- **Lesson:** the first draft failed because its purpose was missing, not because its wording was poor. Stated purpose and checkable criteria did more than any rewording.

### Worked example (illustrative): three drafts of one request

A team asks a model to "list the risks in this supplier contract". The table shows how three drafts changed what was tested and what remained open. Figures are illustrative.

**Table 4.** Three drafts of one request, tested on the same ten contracts over three runs each, with illustrative results.

| Draft | Change from the previous draft | Contracts with all risks listed (of 10) | Failures that remained |
|---|---|---|---|
| 1 | None; the first wording | 4 | Missed termination clauses; invented a clause in two contracts |
| 2 | Defined "risk" as an obligation or right that could cost the client money, and required quotation of each clause | 7 | Missed renewal terms buried in schedules |
| 3 | Added instruction to read schedules and appendices, and to write "not stated" when a clause is absent | 9 | One contract with scanned pages that were not readable |

Reading the table: the second draft changed the meaning of the task, not its tone, and it improved the result most. The third draft addressed material that the earlier drafts had never been shown. The last failure is not a wording problem, so no further rewording of the draft would be expected to fix it.

**Watch out:** a worked example that improves at each step can encourage the belief that every step will do the same. The second revision here worked because it fixed a specific gap, and the next revision would need its own evidence.

---

## Open Questions

- **How many revision rounds are enough in general?**
  - The answer depends on the cost of an error, the variation between runs and the size of the test set. No general rule has been established.
- **Can a model reliably identify its own gaps?**
  - Self-critique can help, but how often it finds the gaps that matter, and how often it invents new ones, varies by task and is not well mapped.
- **How much of a first draft's failure is the writer's gap, and how much is the model's limit?**
  - The two often look alike in the output. Separating them requires a controlled test that few teams run.
- **Do stopping rules hold when the model changes?**
  - A version accepted on one model may behave differently on the next. Whether revision history transfers across model versions is still uncertain.

---

## Summary

- A **first-draft prompt** is a **hypothesis about the reader**, not a finished specification.
- Five **gaps between intent and text** account for most first-draft failures: unstated success criteria, assumed background, private meanings, untested edge cases and no stopping point.
- The **curse of knowledge** explains why the writer cannot easily see these gaps: knowledge the writer holds silently fills what the text omits.
- A **single good output** shows that a draft can work, not how often it works. Measure **run-to-run variation** before judging a change.
- Revision is a **refinement cycle** of observing, diagnosing, changing and testing. Self-critique helps only when the critic can check against outside information.
- A **stopping rule**, written in advance, decides when revision ends: criteria met on repeated runs and fresh inputs, acceptable remaining failures and no further gains.
- Some remaining failures are not wording problems and cannot be fixed by rewording; they call for a change in material, task or process.

---

## Self-Check

1. Why is a first-draft prompt best treated as a hypothesis rather than a specification?
2. Name the five gaps between intent and text and give one symptom of each.
3. Explain the curse of knowledge in your own words. Why does rereading a draft fail to reveal it?
4. Why can a fluent output be a poor guide to whether a draft is good?
5. What does a single good run tell a writer, and what does it not tell them?
6. Define run-to-run variation and describe how it is measured.
7. Why does a model's self-critique help less when it has no information beyond the draft?
8. Describe the four steps of the refinement cycle and say which step is most often skipped.
9. A team's second draft passes its own examples. What evidence would show that it is ready for use?
10. Give two reasons why revision should have a stopping rule written before it begins.
11. A revision removes one error but introduces another. What does this suggest about the criteria?
12. Scenario: a legal team's draft gets good results on five contracts it was built from, and fails on a sixth with an unusual schedule. Diagnose the probable gap and say what to add to the test set.
13. Scenario: after three rounds of rewording, the same two failures remain on every version. What should the team examine next, and why is further rewording unlikely to help?

### Answer Key

1. A specification would claim that the wording determines the output. A first draft is a guess about what the model needs, and its predictions can fail. Treating it as a hypothesis makes it testable: the writer states what the output should contain, runs it and checks the result.
2. Unstated success criteria: a plausible output that reviewers disagree about. Assumed background: generic output that is wrong for the organisation. Private meanings: inconsistent labels across items. Untested edge cases: failures on missing or unusual material. No stopping point: output that stops arbitrarily or runs on.
3. The writer knows the purpose, audience and material, and reads the draft with that knowledge filling each gap. The text seems complete to the author because the author supplies what it lacks. A model has only the text, so the omission is invisible to the writer and obvious to the model.
4. Fluency is produced whether or not the output meets the criteria. A fluent, confident answer can therefore hide a missing element, a wrong count or an invented detail. Fluency tells the reader about style, not about correctness.
5. It shows that the draft can produce a good output. It does not show how often this happens, what the typical output looks like, or whether the success was caused by the wording or by chance.
6. It is the difference between outputs of the same prompt on the same input across repeated runs. It is measured by running the same input several times, recording each output and scoring each against the same criteria, then comparing the spread.
7. A critique that draws only on the draft can repeat the draft's blind spots, because it has no new information. The critic cannot find a gap that it cannot see from the same text. External evidence, such as the source material or a fixed criterion, gives the check something to compare against.
8. Observe the output, diagnose a probable gap, change one element, test again on the same set. Diagnosis is the step most often skipped; writers move from observation straight to rewording, which makes the cause of any improvement unclear.
9. Passing its own examples shows only that the draft works on those cases. Evidence of readiness would be repeated runs on a test set that includes unusual cases, plus a fresh set not used to shape the wording, both meeting the written criteria.
10. Without a stopping rule, each change can be justified by an imagined failure, so revision never ends. A rule written in advance also prevents a team from accepting a version because it was the last one tried, and makes the decision reviewable.
11. The criteria conflict or are incomplete. One criterion, such as completeness, is pulling against another, such as brevity, or a criterion is missing that would decide between the two outputs. The priority between the criteria needs to be stated in writing.
12. The probable gap is an edge case: the draft was built from contracts with a standard schedule layout, so it never met an unusual one. The test set should add a contract with an unusual schedule and other layout variants, and the draft should state what to do when the relevant clause is in an unfamiliar place.
13. The remaining failures are probably not wording problems: the material may be unreadable, the task may be ill-posed, or the model may lack the needed information. The team should examine the input files, the task definition and whether the information exists in the material, and decide whether the limit is acceptable. Rewording repeatedly without a change of cause tends to produce the same result.

---

## Glossary

| Term | Meaning |
|---|---|
| Curse of knowledge | The difficulty of imagining what another person does not know, once one knows it oneself. |
| Edge case | An unusual or awkward input that a draft may handle poorly and that tests its limits. |
| First-draft prompt | The first complete wording of a prompt, treated as a hypothesis until tested. |
| Gap between intent and text | The distance between what the writer means and what the words state. |
| Hypothesis about the reader | A claim that a given wording will lead a model to outputs meeting the stated criteria. |
| Refinement cycle | Repeated observing, diagnosing, changing and testing of a prompt, with each step recorded. |
| Run-to-run variation | The difference in outputs between repeated runs of the same prompt on the same input. |
| Self-critique | A model's review of its own output, used as a basis for revision. |
| Stopping rule | A condition, written in advance, that decides when revision ends. |
| Success criterion | An observable test that the output must pass to be accepted. |
| Test set | A fixed set of inputs used to compare prompt versions in the same way each time. |
