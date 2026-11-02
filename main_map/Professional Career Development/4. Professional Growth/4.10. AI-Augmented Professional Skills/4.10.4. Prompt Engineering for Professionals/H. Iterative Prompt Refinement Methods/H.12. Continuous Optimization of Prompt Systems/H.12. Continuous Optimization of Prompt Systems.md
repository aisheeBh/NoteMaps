# H.12. Continuous Optimization of Prompt Systems

A procurement team's supplier-risk prompt scored well in March. By September the supplier documents had grown longer, the model behind the tool had been replaced, and a colleague had added two instructions that nobody tested. Nobody could say whether the prompt was still improving or had only changed. Continuous optimisation is the discipline of letting a prompt improve on a planned schedule through automated search, while keeping the search cheap, measurable and under human control.

> **Definition — Automated prompt search:** a procedure in which a language model, or a program that calls one, proposes candidate versions of a prompt, each candidate is scored against a fixed set of inputs, and the best candidates seed the next round.

> **Definition — Dev set:** the fixed set of inputs, with agreed criteria or reference answers, that scores candidates during a search. It is kept apart from the test set, which is held back to check the result.

> **Definition — Drift:** a change over time in the relation between what a prompt receives and what it should produce, caused by changing inputs, changing models or changing expectations.

> **Definition — Stopping rule:** a condition written down before a search begins that ends the search or a re-optimisation cycle, such as a budget, a plateau in scores or a failed confirmation.

> **Definition — Re-optimisation trigger:** a measured signal that the current prompt version should be searched again, as opposed to being watched or repaired by hand.

**Why it matters**

- A released prompt is not a finished object. The inputs it meets, the model that reads it and the people who judge its output all move, so a prompt that passed last year's checks may fail this year's.
- Hand refinement does not scale across dozens of prompts. Search can propose wordings a person would not think to try, and it can run while people do other work.
- Search is cheap per candidate but expensive in total. Without a written budget, a search that looks productive can consume a large share of the team's calls and attention.
- Search optimises whatever score it is given. The risk therefore sits in the scorer, in the dev set and in the step that decides what reaches users.

---

## The Search Loop

An automated search repeats the same four moves until a stopping rule ends it: propose candidates, score them, select the best and check the winner against inputs it has not seen. The loop is simple to describe and easy to run badly, because each move hides a decision about what counts as better.

**Figure 1.** The cycle of automated prompt search, from a starting version to a proposed version that awaits review.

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
    A["Start from the current<br/>prompt version"]
    B["Generate candidate versions<br/>by proposing edits"]
    C["Score every candidate<br/>on the dev set"]
    D["Keep the best candidates<br/>for the next round"]
    E{"Stopping rule<br/>met?"}
    F["Check the best candidate<br/>on a held-out test set"]
    G{"Gain larger than<br/>the noise band?"}
    H["Proposed version<br/>for human review"]
    I["Keep the current version<br/>and record the failed search"]
    A ==> B
    B --> C
    C --> D
    D --> E
    E -- "no" --> B
    E -- "yes" --> F
    F --> G
    G -- "yes" --> H
    G -- "no" --> I
    class A,B,C,D key
    class E,G accent
    class F detail
    class H good
    class I muted
```

**Candidate generation**

- **Edit proposals.** The model reads the current version, sometimes with a critique of its recent outputs, and writes one or more rewritten versions. This is the simplest form and the one most teams can run first.
- **Populations.** Several versions are kept at once, and each round recombines or mutates the strongest. This widens the search and makes it more expensive.
- **Governing instructions.** Some methods also change the instructions that govern how edits are made. This is powerful and hard to audit, because a change at this level can alter every later candidate.
- **Fixed parts.** Candidates must keep the required output format, the forbidden content rules and any fixed definitions. A candidate that drops a fixed part is rejected before scoring, because a score cannot repair a missing field.

> **Key point:** generation is the cheap part of the loop. Scoring is where the cost, the judgement and most of the risk sit.

**Scoring on the dev set**

- **Defined before the search.** The scoring method, the dev set and its version are fixed before the first candidate is proposed. A score that changes its meaning mid-search cannot be compared across rounds.
- **Automatic checks.** Format, length, required fields and forbidden terms can be checked by a program. These checks are cheap, repeatable and easy to explain, and they should run first.
- **Criteria or references.** For content quality, the dev set needs either reference answers or a written rubric applied by people or by a model judge. A model judge needs its own checking against human judgements before its scores steer a search.
- **Repeated runs.** A model may give different outputs for the same prompt and input. A single run per candidate can therefore rank candidates by luck, so the number of runs is part of the design.

> **Watch out:** a search that repeatedly scores against one dev set can fit the quirks of that set rather than the task it stands for, which is why every winner is checked on inputs the search never saw.

**Selecting winners**

- **Keep several.** Carrying two or three strong candidates into the next round protects against a single lucky score.
- **Beat the noise.** A candidate counts as better only when its gain exceeds the spread seen when the current version is run several times.
- **Prefer explained gains.** A candidate that wins on the dev set but cannot be explained in terms of the failures it fixes deserves suspicion.

**Figure 2.** Best dev-set score across search rounds, with the noise band that a gain must clear before it counts.

![Figure 2. Best dev-set score across search rounds, with the noise band that a gain must clear before it counts](fig-H12-selection-band.svg)

---

## Published Search Methods

Three published methods show how the loop has been built in research. A one-off study by Zhou and colleagues (2023) used a language model to propose and score instructions for a task; the question here is how such a search can be kept running over the working life of a prompt, which that kind of study does not settle.

**Study card — Yang and colleagues (2023; ICLR 2024), "Large Language Models as Optimizers" (arXiv 2309.03409)**

- **Design:** the model receives, in each round, a text describing the optimisation task together with earlier candidate solutions and their scores. It proposes new candidates, which are scored and added back for the next round. The authors apply the method to prompt optimisation on GSM8K and Big-Bench Hard, using more than one language model.
- **Finding:** the best prompts found by the method beat human-designed prompts on both benchmarks, with the larger gains on the Big-Bench Hard tasks, and the authors report the pattern across several models.
- **Significance:** the scores of earlier candidates act as the feedback that steers the next proposals, so the model's proposals improve as the record grows.
- **Caveat:** a gain measured on the examples that guided the search needs a separate check on inputs held back from it.

**Study card — Pryzant and colleagues (2023), "Automatic Prompt Optimization with 'Gradient Descent' and Beam Search" (EMNLP 2023)**

- **Design:** the method works on small minibatches of training data. For each batch the model writes a natural-language critique of the current prompt, which the authors call a textual gradient, and the prompt is edited in the direction opposite to that critique. The search is guided by beam search with a bandit selection step. The method is tested on three benchmark NLP tasks and on a newly introduced task of detecting jailbreak attempts.
- **Finding:** the authors report that the method outperforms earlier prompt-editing techniques and substantially improves on an initial hand-written prompt.
- **Significance:** critique-driven editing gives the search a direction, not only a random walk through wordings.
- **Caveat:** the authors' own analysis attributes much of the gain to turning vague task descriptions into precise annotation instructions. A search of this kind may mostly repair vague wording, which a reviewer can check by reading the proposed change.

**Study card — Fernando and colleagues (2023), "Promptbreeder: Self-Referential Self-Improvement via Prompt Evolution" (arXiv 2309.16797)**

- **Design:** the method keeps a population of task prompts and also a population of mutation prompts, which govern how the task prompts are changed. Both are evolved by a language model, so the instructions for changing prompts are themselves subject to change.
- **Finding:** the authors report that the method outperforms Chain-of-Thought and Plan-and-Solve prompting on arithmetic and commonsense reasoning benchmarks, and that it can develop task prompts for a harder problem, hate speech classification.
- **Significance:** the search can change its own method of changing prompts, which widens what is reachable and makes the process harder to audit.
- **Caveat:** the reported results are for particular benchmarks and models. They do not show that an evolved prompt will keep working after the model that produced it is replaced.

The three published methods are compared below by what changes, how candidates are kept and what the authors report.

| Method | What the model changes | How candidates are kept | What the authors report |
|---|---|---|---|
| Yang and colleagues (2023) | Candidate instructions, from a record of earlier scores | The best scoring candidates are fed back into the proposal prompt | Gains over human-designed prompts on two benchmarks |
| Pryzant and colleagues (2023) | Prompt edits, guided by critiques of minibatch errors | Beam search with bandit selection | Gains over earlier editing methods and over an initial prompt |
| Fernando and colleagues (2023) | Task prompts and the instructions that change them | Evolutionary populations of prompts | Gains over two prompting baselines on reasoning tasks |

> **Remember:** each published method reports results under its own benchmark and scorer. A result is evidence that the search can work on that task, not a forecast for a production prompt.

---

## The Cost and Budget of Automated Search

Search is paid for in model calls, in money, in waiting time and in the attention of whoever reviews the result. Most of the cost is in scoring rather than in generating candidates, because each candidate is run against every dev input, sometimes several times, and each output may then be judged by a second model call.

> **Formula — Calls per round:** candidates × dev inputs × runs per input × (1 + judge calls per output) + held-out checks.

**Worked example (illustrative figures)**

- A team generates 20 candidates per round, scores them on 100 dev inputs with 2 runs each, and uses one judge call per output.
- Output calls: 20 × 100 × 2 = 4,000. Judge calls: 4,000. Candidate generation: 20. Held-out check: 100.
- One round therefore costs about 8,120 calls. Ten rounds cost about 81,200 before any review time is counted.
- Moving to 3 runs per input raises the round to about 12,120 calls, so a change that looks small in the design multiplies the bill.

**Figure 3.** Model calls per search round under three illustrative designs, split by component.

![Figure 3. Model calls per search round under three illustrative designs, split by component](fig-H12-cost-per-round.svg)

- **Set the budget in advance.** A budget should state calls or money, elapsed time, and the hours of human review, all agreed before the search starts.
- **Record the spend per round.** A round that costs more than expected should be visible in the log, with the number of candidates it produced and whether any of them survived.
- **Cut scoring before generation.** Fewer dev inputs in early rounds, with the full set reserved for finalists, usually saves more than generating fewer candidates.
- **Watch the judge.** A model judge doubles or triples the calls for each output. A cheaper automatic check should be used wherever it can measure the criterion.

> **Watch out:** the cost of a search is not the cost of its winner. A search that spends a large budget and finds a small gain may still be the right choice, but only if the gain is worth the calls to a team that will maintain the prompt for a year.

---

## Monitoring Drift Over Time

A search tuned to last quarter's inputs is tuned to a world that has moved. Drift is the general name for that movement, and it has to be watched for because nothing in a working prompt announces that its relation to its inputs has changed.

**Study card — Gama, Žliobaitė, Bifet, Pechenizkiy and Bouchachia (2014), "A Survey on Concept Drift Adaptation" (ACM Computing Surveys, 46(4))**

- **Design:** a survey of methods for learning systems that receive data over time, classifying the strategies used to adapt when the relation between inputs and the target variable changes, reviewing representative algorithms and discussing how adaptive systems should be evaluated.
- **Finding:** the survey defines concept drift as a change over time in the relation between input data and the target variable, and it sets out the adaptation strategies that have been developed for it.
- **Significance:** it gives a vocabulary for asking whether the inputs changed, whether the right answer changed, or whether the system's own behaviour changed.
- **Caveat:** the survey concerns statistical learning systems trained on data streams. Applying the idea to prompts is an analogy the reader should test, not a result the survey established.

**Three sources of change**

- **Input drift.** The material a prompt receives changes: new product lines, longer documents, a new language, a different customer mix. The prompt was tested on yesterday's inputs.
- **Model drift.** The model behind the tool is updated or replaced, possibly under an alias that now points somewhere new. Outputs change although the prompt text is identical.
- **Expectation drift.** What counts as a good output moves: a regulator changes a requirement, a reader asks for a shorter summary, or a standard for tone is revised. The old scorer now measures the wrong thing.

Four kinds of drift signal call for different first checks.

| Signal | What it looks like | First check |
|---|---|---|
| Input drift | Failures cluster on a new input type, or the input length distribution shifts | Compare the failing inputs with the dev set and add missing types |
| Model drift | Outputs change after a provider change, with an unchanged prompt | Re-run the current prompt version on the fixed test set |
| Expectation drift | Outputs pass the old criteria but reviewers reject them | Check whether the criteria, not the outputs, have changed |
| Scorer drift | The judge model's scores move while output quality does not | Re-score a fixed sample against human judgements |

**Monitoring what matters**

- **Sample live outputs on a schedule.** A random sample is reviewed against the same criteria used for the dev set, so that the two scores can be compared.
- **Keep the dev set current.** When a new input type appears in production, it joins the dev set in a new version rather than silently replacing old items.
- **Log suspected causes.** Each failure is recorded with the cause it is thought to have, so that a cluster of similar causes is visible.

**Figure 4.** Decision path for drift signals observed in monitored outputs.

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
    M["Sample live outputs<br/>and inputs this period"]
    N{"Has the input<br/>mix changed?"}
    R["Add the new input types<br/>to the dev set"]
    O{"Scores below the<br/>agreed band?"}
    P["Continue the<br/>scheduled monitoring"]
    Q{"Has the model<br/>been changed?"}
    S["Re-run the current version<br/>on the fixed test set"]
    T["Diagnose the failures<br/>in the failure log"]
    U{"Is the wording<br/>the likely cause?"}
    V["Start a bounded search<br/>from the current version"]
    W["Repair the input or<br/>the process first"]
    M ==> N
    N -- "yes" --> R
    N -- "no" --> O
    R --> O
    O -- "no" --> P
    O -- "yes" --> Q
    Q -- "yes" --> S
    Q -- "no" --> T
    S --> U
    T --> U
    U -- "yes" --> V
    U -- "no" --> W
    class M key
    class N,O,Q,U accent
    class P muted
    class R,S,T detail
    class V good
    class W caution
```

> **Key point:** a drop in scores is a reason to diagnose, not automatically a reason to search. Search suits a diffuse, measurable fall in quality; a specific, explained failure is usually better fixed by hand.

---

## When to Re-optimise

A re-optimisation should start because a signal has crossed a line set in advance, not because someone noticed a bad output and felt the prompt should change.

- **A sustained fall.** The score on the scheduled sample stays below the agreed band for more than one review period, and the fall is spread across input types rather than concentrated in one.
- **A new input type failing.** A new kind of input is found to fail in a way the current wording cannot explain, and the failures are numerous enough to count as a pattern.
- **A confirmed model change.** The provider has announced a change, or the fixed test set shows a shift with the prompt unchanged. The trigger is then the confirmed shift, not the announcement alone.
- **A repeated cause.** Several separate reports trace back to the same weakness in the wording, and the cause is recorded in the failure log.
- **A changed requirement.** A new rule, a regulator's guidance or a revised standard means the old criteria no longer measure what matters.

**What does not trigger a search**

- A single bad output, which may be an unusual input or a random variation between runs.
- A rise in cost or latency alone, which calls for a different fix.
- An idea that nobody has tested, which should be tested by hand first.

> **Watch out:** re-optimising after every complaint tunes the prompt to the most recent complaint. The next search then proposes a version that fixes the last failure and quietly damages a case that nobody reported.

**Schedules and triggers together**

- A calendar review still matters, because some drift is slow and triggers may never fire. The review asks whether any trigger has been close to firing.
- The schedule should match the pace at which inputs and models change. A prompt for a fast-moving product line is reviewed more often than a prompt for a stable form.

---

## Stopping Rules and When to Stop

Stopping is the part of continuous optimisation most often left out. Without a rule, a search keeps proposing small gains that are indistinguishable from noise, spends the budget, and gradually fits the dev set more closely than the task.

Stopping rules should be written before the search begins, so that the decision is not made by whoever is most attached to the result.

Common stopping rules differ in the condition they use and in the risk they guard against.

| Stopping rule | Stops the search when | Guards against |
|---|---|---|
| Plateau rule | The best gain falls below the threshold for a set number of rounds | Spending calls on noise |
| Budget rule | Calls, money or review hours reach the agreed limit | Unbounded cost |
| Held-out rule | A winner fails confirmation on the held-out test set | Fitting the dev set |
| Round limit | A fixed number of rounds has been run | Endless refinement |
| Dev set exhausted | No new failures appear in fresh samples | Chasing a closed set of cases |

**Figure 5.** Gain from each search round, against a stop threshold, with the stopping point marked.

![Figure 5. Gain from each search round, against a stop threshold, with the stopping point marked](fig-H12-stop-threshold.svg)

- **Pick the threshold from the noise.** The threshold for a meaningful gain should come from the spread of repeated runs, not from a round number chosen for convenience.
- **Require two rounds, not one.** A single small round may be bad luck; two in a row below the threshold is a clearer sign of a plateau.
- **Stop is different from pause.** A search that has stopped can be restarted at the next trigger. A search that has been paused tends to be restarted by habit.
- **Record the stop.** The change log states which rule ended the search, the best candidate's scores and what was not tried.

> **Remember:** the stopping decision is part of the method. A search that ends because the budget is spent has not failed; it has finished what it was allowed to do.

---

## Case Study (illustrative): Supplier-Risk Summaries

- **Situation:** a procurement team uses a prompt to summarise supplier risk documents for a monthly review. The prompt was written by one analyst, scored well on a dev set of 60 documents in March, and has been released unchanged since.
- **Problem:** by September the documents are longer, two suppliers use a new report layout, and reviewers report that some summaries omit the contract expiry date. Scores on a monthly sample have fallen from the band set at release.
- **Diagnosis:** the failure log shows that the omissions cluster on the new layout, which the dev set does not contain. Input drift, not a fault in the wording, is the main cause.
- **Actions:**
  1. The new layout is added to the dev set as version 2, with 25 documents from the two suppliers.
  2. A search is started from the current version with a budget of 40,000 calls, a plateau rule of two rounds below a 1.5-point threshold, and a judge checked against three human reviewers beforehand.
  3. The search proposes four candidates. The best improves the new-layout score without losing the old one, and it wins by more than the noise band.
  4. The winner is checked on a held-out set of 40 recent documents. It passes, but one reviewer notes that a sentence now calls the expiry date "confirmed" when the document only states it.
  5. The candidate is sent to the analyst who owns the prompt, who rewrites the sentence and records the reason.
- **Result:** the revised version is released with the dev set version, search settings and judge version recorded in the change log.
- **Side effects / caveats:** the search cost about a third of the budget, and the new wording was longer, which raised the token count per request.
- **Lesson:** the search found the gain, but the reviewer found the error. Automated proposals need a reader who checks what changed, not only whether the score went up.

**Worked example (illustrative): reading a stop decision**

- Round 1 gains 9 points, round 2 gains 6, round 3 gains 3.5, round 4 gains 1.5.
- Round 5 gains 0.8 and round 6 gains 0.4, both below the 1.0-point threshold.
- The plateau rule ends the search after round 6. The best candidate from round 4 is not discarded, because it was the best seen; it is checked on the held-out set before any release.

---

## Governance of Automatically Changed Prompts

A machine-proposed change is a proposal, not a release. Automated search can produce a better score and a worse prompt at the same time, so the path from a proposal to live use needs the same gates that a person's edit would pass, with extra attention to what the search could not see.

**Figure 6.** The gates a machine-proposed prompt change passes before it can be released.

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
    G1["Search proposes<br/>a version"]
    G2["Record the search settings<br/>model, dev set, judge, seed"]
    G3{"Automatic checks<br/>pass?"}
    G4["Reviewer reads the change,<br/>the failures and the losers"]
    G5{"Reviewer approves<br/>the change?"}
    G6["Confirm on the held-out<br/>test set"]
    G7{"Held-out result agrees<br/>with the search?"}
    G8["Release with an entry<br/>in the change log"]
    G9["Return to search<br/>or reject"]
    G1 ==> G2
    G2 --> G3
    G3 -- "yes" --> G4
    G3 -- "no" --> G9
    G4 --> G5
    G5 -- "yes" --> G6
    G5 -- "no" --> G9
    G6 --> G7
    G7 -- "yes" --> G8
    G7 -- "no" --> G9
    class G1 key
    class G2 detail
    class G3,G5,G7 accent
    class G4 caution
    class G6 detail
    class G8 good
    class G9 muted
```

**What the record must contain**

- The prompt version that started the search, and the proposed version it produced.
- The model identifier, the dev set version, the judge version and any settings that affect output.
- The number of rounds, the calls spent, the random seeds where they were used, and the stopping rule that ended the search.
- The candidates that lost, with their scores. A reviewer who sees only the winner cannot judge what the search rejected or why.

**What the reviewer checks**

- **The difference itself.** The reviewer reads the change word by word, because a change of two words can alter meaning in a way no score registers.
- **The failures it fixes and the ones it may create.** The reviewer looks at cases where the candidate lost ground, not only at the average.
- **The fixed parts.** Required fields, definitions and prohibited content are checked against the rules, even though automatic checks should already have run.
- **Ownership.** A named owner signs off the release. The owner is not the person who ran the search by default.

> **Watch out:** a reviewer shown only a single winning candidate and a higher score will tend to approve it. Showing the losers and the diff in the same view makes the review real.

**Bounds set in advance**

- Some teams allow search to propose changes only within bounds: a maximum length, a fixed set of required fields, a list of terms that must not appear. Changes outside the bounds are rejected automatically.
- Bounds reduce the review load but do not replace it. A change that stays within the bounds can still change the meaning of a sentence.

The routine steps of drafting, testing and releasing a single change belong to ordinary change control. What the automated case adds is the record of the search itself and the need for a reader who did not run it.

---

## Open Questions

- **Can automated search be trusted to find improvements that a person would not have noticed, or does it mostly find those a person would have tried anyway?**
  - Published results compare search against human prompts on fixed benchmarks, and the answer on live work is not yet settled.
- **How many dev inputs are needed before a search's gains are reliable?**
  - The answer depends on the spread of outputs, the size of the expected gain and the cost of each input, and no general figure is established.
- **How should a judge model be re-checked as the model it judges changes?**
  - A judge that agreed with people last year may not agree this year, and checking it costs human time that teams often do not budget.
- **When does an evolved prompt become too opaque to maintain?**
  - Population-based and self-referential methods can produce wording that works but that nobody on the team can explain.
- **Should a search ever be allowed to change its own scorer?**
  - Allowing this makes the search more flexible and much harder to audit, and the consequences are not well studied.

---

## Summary

- **Automated prompt search** proposes candidates, scores them on a dev set, selects the best and confirms the winner on a held-out test set.
- **Scoring** must be defined before the search starts. Its method, its dev set version and its judge version are part of the result.
- **Dev set fit** is a real risk: winners are always checked on inputs the search did not see.
- **Published methods** such as OPRO, ProTeGi and PromptBreeder show that search can work on particular benchmarks; they do not show it will work on every production prompt.
- **Cost** is dominated by scoring. A budget, set in calls, money, time and review hours, should be written before the search starts.
- **Drift** comes from inputs, models and expectations. Each needs a different first check.
- **Re-optimisation** should start from a measured trigger, not from a single bad output or a calendar alone.
- **Stopping rules** such as a plateau rule, a budget rule and a held-out rule should be written in advance and recorded when they end a search.
- **Governance** treats a machine-proposed change as a proposal, with a complete record, a reviewer who sees the losers and a named owner who approves the release.

---

## Self-Check

1. Name the four moves that repeat in an automated prompt search, in order.
2. Define the dev set and explain why it is kept separate from the test set.
3. Why is a single run per candidate a weak basis for choosing a winner?
4. What does it mean for a gain to be "larger than the noise band", and where should the band come from?
5. Using the formula for calls per round, estimate the calls for a round with 10 candidates, 50 dev inputs, 1 run per input and 1 judge call per output, with 50 held-out checks.
6. Why is generating candidates usually the cheaper part of a search than scoring them?
7. Distinguish input drift, model drift and expectation drift, and give one first check for each.
8. A score falls by a small amount across a monthly sample, and one reviewer reports a single bad output. Which of these should trigger a search, and why?
9. Explain why a plateau rule that waits for two rounds below the threshold is safer than one that waits for a single round.
10. A search ends with a winner that passes the held-out check, but the reviewer finds a sentence that now states something the source does not say. What does this show about governance?
11. What should a change log record about a search that ended without a release?
12. A colleague proposes letting the search also rewrite the scorer. Give two reasons to be cautious and one condition under which it might be reasonable.

### Answer Key

1. The four moves are: propose candidates, score every candidate on the dev set, select the best candidates for the next round, and check the winner on a held-out test set. The loop repeats until a stopping rule ends it. The held-out check comes after the loop, not inside it, because the dev set has already shaped the winner.
2. The dev set is the fixed set of inputs, with criteria or references, that scores candidates during a search. The test set is held back so that the result can be checked on inputs that did not guide the search. If the two are the same, the reported score measures how well the search fitted the set, not how well the prompt will work.
3. A model can give different outputs for the same prompt and input. With one run, a candidate may rank above another by chance. Repeated runs show the spread, and the winner should beat that spread, not just the other candidate's single score.
4. A gain is larger than the noise band when it exceeds the variation seen between repeated runs of the current version. The band should come from measured repeated runs of the current version on the same dev set, not from a round number.
5. Output calls: 10 × 50 × 1 = 500. Judge calls: 500. Candidate generation: 10. Held-out checks: 50. The total is 1,060 calls per round.
6. Generation is usually a few calls per candidate, while scoring runs every candidate against every dev input, possibly several times, and each output may need a judge call. Scoring therefore multiplies with the size of the dev set and the number of runs.
7. Input drift is a change in what the prompt receives; a first check is to compare failing inputs with the dev set. Model drift is a change in the model's behaviour with the prompt unchanged; a first check is to re-run the current version on the fixed test set. Expectation drift is a change in what counts as good output; a first check is to see whether the criteria have changed.
8. A small fall across a sample, if sustained and spread across input types, may justify a diagnosis and, if the cause is diffuse, a search. A single bad output is not a trigger, because it may be an unusual input or random variation. The sample and the band define the difference between a signal and noise.
9. A single small round can be bad luck, since the scores of any one round vary with the candidates proposed. Two rounds in a row below the threshold give stronger evidence of a plateau and reduce the chance of stopping too early.
10. It shows that a score cannot replace a reader. The search optimised the score, which did not register the change in meaning. Governance requires a reviewer who reads the diff and the failures, and who can reject a winner that passes the automatic checks.
11. The change log should record the search settings, the dev set and judge versions, the number of rounds and calls spent, the stopping rule that ended the search, the best candidate and its scores, and the reason no release followed. Recording the outcome of a failed search prevents the same search being repeated without knowing what it found.
12. Two reasons for caution: the scorer defines what success means, so changing it removes the fixed standard by which progress is judged, and a change to the scorer is hard to audit because the old and new scores no longer measure the same thing. A reasonable condition is a scorer change that is itself versioned, reviewed by people and tested against human judgements before it is used to compare any prompt versions.

---

## Glossary

| Term | Meaning |
|---|---|
| Automated prompt search | A procedure that proposes, scores and selects prompt versions in repeated rounds. |
| Concept drift | A change over time in the relation between inputs and the outcome a system should produce. |
| Dev set | The fixed inputs and criteria used to score candidates during a search. |
| Drift | A change over time in what a prompt receives or should produce, from inputs, models or expectations. |
| Held-out test set | Inputs kept back from the search and used to check its winner. |
| Noise band | The spread of scores seen across repeated runs, which a gain must exceed to count. |
| Plateau rule | A stopping rule that ends a search after several rounds of gains below a threshold. |
| Re-optimisation trigger | A measured signal that the current version should be searched again. |
| Stopping rule | A condition, written before a search begins, that ends it. |
| Textual gradient | A natural-language critique of a prompt that guides the direction of an edit. |
