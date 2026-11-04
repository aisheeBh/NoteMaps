# J.7. Consistency Testing Across Similar Inputs

A housing association uses a prompt to triage repair requests. A tenant who sends a report about damp in a bedroom gets "urgent" on one attempt and "routine" on the next, with the same text. A colleague who sends the same report an hour later gets a third answer. Each run, checked on its own, looked reasonable, and the prompt's test set had passed.

Nobody had asked whether the same request, run several times, or similar requests, treated alike, produce the same decision. A prompt can be accurate on average and still unreliable for any individual case, and a tenant who receives the wrong triage on one attempt is not reassured by the average.

> **Definition — Consistency testing:** the measurement of whether a prompt gives the same substantive outcome when the same input is run more than once, and whether inputs that should be treated alike receive the same treatment.

**Why it matters**

- **An average hides variation.** A prompt that is right 90 per cent of the time may be right for some inputs every time and wrong for others about half the time. The average does not show which.
- **Variation is a cost in itself.** Reviewers who see different answers for the same case lose confidence, and automated processes built on the prompt may behave unpredictably.
- **Consistency is a condition for interpretation.** A change in one run's result cannot be attributed to a change in the prompt if the same prompt gives different results on its own.
- **Inconsistency can reveal ambiguity.** When a prompt gives different answers to similar cases, the instructions often leave a term undefined, and the model fills the gap differently each time.

---

## Two Kinds of Consistency

Consistency testing examines two things that are related but distinct.

- **Repeat consistency** asks whether the same input, run several times with the same prompt and settings, gives the same substantive outcome.
  - *e.g.* the damp report receives "urgent" in seven runs out of ten.
- **Matched consistency** asks whether inputs that should be treated alike are treated alike.
  - *e.g.* two reports of damp in bedrooms of the same size, with the same reported symptoms, receive the same priority.

Each kind needs its own measurement, and a prompt can pass one while failing the other. A prompt can give the same answer every time to an input and still treat matched inputs differently, because it applies a stable but wrong rule.

> **Key point:** repeat consistency is about the model's variation; matched consistency is about the prompt's rule. Diagnosis depends on which is failing.

---

## Measuring Repeat Consistency

The basic measure is simple. Run the same input several times, record the verdict each time, and count how often the most common verdict appears.

> **Formula — Modal agreement:** modal agreement = number of runs giving the most common verdict ÷ total runs.

> **Example (illustrative):** the damp report is run ten times. "Urgent" appears seven times and "routine" three times. The modal agreement is 7 ÷ 10 = 0.70. An input with modal agreement of 1.0 is perfectly stable across these runs. An input at 0.5 for two verdicts is effectively a coin toss.

Three practical points follow.

- **Run more than once.** A single run says nothing about stability. The number of runs should be chosen so that a flip would be likely to be seen if it occurs at a rate that matters.
- **Measure per input.** Averages across inputs hide the cases where variation is concentrated. A distribution of modal agreement across the test set shows whether variation is widespread or confined to a few inputs.
- **Record the reasons where possible.** When a verdict changes, the reasons given in the two runs often show which part of the input the model treated differently.

**Figure 1.** Stability across ten repeated runs for ten inputs, with each cell showing the verdict in one run (illustrative).

![Figure 1. Stability across ten repeated runs for ten inputs, with each cell showing the verdict in one run (illustrative)](fig-J7-run-grid.svg)

**Figure 2.** How modal agreement is distributed across a test set of sixty inputs before the change (illustrative figures).

![Figure 2. How modal agreement is distributed across a test set of sixty inputs before the change (illustrative figures)](fig-J7-agreement-distribution.svg)

---

## Why Repeat Runs Differ

Several sources of variation are present, and a team should know which apply.

- **Sampling.** A model generates output from a probability distribution. A setting such as temperature controls how widely the choice varies, and a setting of zero reduces but does not always remove variation.
- **Configuration and infrastructure.** The same nominal settings may run on different hardware or batch sizes, which can change results.

**Study card — Atil and colleagues (2024), "Non-Determinism of 'Deterministic' LLM Settings" (arXiv, 2024; revised 2025)**

- **Design:** five language models were configured with their most deterministic settings and run ten times on each of eight tasks, in zero-shot and few-shot conditions.
- **Finding:** the authors reported large differences between the best and worst accuracy across the ten runs for the same model and task, and reported that the variation was present even under the presumed deterministic configuration.
- **Significance:** a deterministic setting is not a guarantee of identical output. Consistency must be measured by repeated runs rather than assumed from the configuration.
- **Caveat:** the figures depend on the models, tasks and time at which they were run. The paper's details should be read directly.

- **Model updates.** A provider may change a model without changing its name, so a prompt can become less consistent over time with no change on the team's side.
- **Ambiguous criteria.** A term that the model reads in different ways gives different verdicts for borderline inputs. This is the most common cause of variation that the team can fix directly.

> **Watch out:** a team that sees variation must first determine whether the cause is the model's sampling or the prompt's wording. The fix for the first is repeated measurement and settings; the fix for the second is a clearer instruction.

---

## Matched Consistency: Treating Like Cases Alike

Matched consistency tests the rule the prompt encodes. The method is to define groups of inputs that should be treated alike, and to check whether the outcome is the same within each group.

- **Define equivalence.** The team states which features of an input should matter and which should not. For a triage prompt, the size of the room and the reported symptom matter; the tenant's writing style does not.
- **Build matched sets.** Each matched set contains cases that differ only in features that should not matter, or that are equal in the features that should matter.
- **Measure agreement within each set.** The proportion of matched cases receiving the same verdict is the consistency rate for that group.
- **Investigate differences.** A difference that follows an irrelevant feature is an error in the rule. A difference that follows a protected characteristic, such as age, sex or disability, is a fairness failure, and must be treated as such.

**Figure 3.** The steps for building and testing matched sets.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    E["Define which features<br/>should change the verdict"]
    M["Build matched sets: cases equal<br/>on those features, varied elsewhere"]
    RUN["Run each case several times"]
    A{"Verdicts agree within<br/>each matched set?"}
    OK["Rule is applied consistently"]
    IRR["Difference follows an irrelevant feature:<br/>revise the rule"]
    FAIR["Difference follows a protected<br/>characteristic: fairness review"]
    AMB["Difference on borderline cases:<br/>define the term"]

    E ==> M ==> RUN ==> A
    A -- "yes" --> OK
    A -- "no" --> IRR
    A -- "no" --> FAIR
    A -- "no" --> AMB

    class E core
    class M,RUN key
    class A key
    class OK good
    class IRR accent
    class FAIR caution
    class AMB detail
```

---

## Consistency of Facts Across Phrasings

A related question concerns whether a model's knowledge is stable. A model asked the same factual question in different phrasings may give different answers, and that instability affects any prompt that depends on the model's recall.

**Study card — Elazar and colleagues (2021), "Measuring and Improving Consistency in Pretrained Language Models" (TACL 2021)**

- **Design:** the authors built ParaRel, a set of cloze-style paraphrases of factual statements, containing 328 paraphrases across 38 relations, and tested whether pretrained models gave consistent answers across paraphrases of the same fact.
- **Finding:** the authors reported that consistency was weak for every model they tested, and that it varied considerably between relations. They also proposed a method for improving consistency and reported gains from it.
- **Significance:** a model's answer to a fact should not be taken as stable because one phrasing produced it. Factual claims in a prompt's output should be checked in more than one form where the stakes justify it.
- **Caveat:** the study concerned pretrained models on cloze-style queries, not chat prompts, and the consistency measures are specific to the paper.

> **Watch out:** a fact that a model recalls correctly in one phrasing is not thereby reliable. Consistency under rewording is a property to test, not to assume.

**Figure 4.** One fact asked three ways can produce three answers (schematic).

![Figure 4. One fact asked three ways can produce three answers (schematic)](fig-J7-phrasing-consistency.svg)

---

## Reporting Consistency

A consistency result is a distribution, not a single number. A useful report contains the modal agreement distribution across the test set, the rate of matched-set agreement for each group, and the list of inputs that flip under repeated runs, with the reasons where known.

- **Set a minimum agreement** for inputs that drive decisions, agreed before the test is run.
- **Report variation by category.** A prompt that is consistent on routine inputs but unstable on borderline ones should say so.
- **Keep unstable inputs visible.** Each one is a candidate for a clearer criterion or a human check.

**Figure 5.** Deciding what to do with an input whose verdict varies.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    R["Report with modal agreement<br/>for every input"]
    T{"Modal agreement at or above<br/>the minimum set in advance?"}
    K["Keep: stable for decisions"]
    D{"Is the variation in the model<br/>or in the wording?"}
    S["Model variation: repeat runs,<br/>fix settings, or route to a person"]
    W["Wording variation: define the term<br/>and re-run the same inputs"]
    H["Route to staff with recorded reasons"]

    R ==> T
    T -- "yes" --> K
    T -- "no" --> D
    D -- "model" --> S
    D -- "wording" --> W
    S ==> H
    W ==> H

    class R core
    class T,D key
    class K good
    class S accent
    class W detail
    class H caution
```

> **In practice:** where a decision must be the same for the same input, the design should either make the variation impossible, for example by using a fixed rule for a borderline category, or route unstable cases to a person.

---

## Case Study (illustrative): Triage at a Housing Association

- **Situation:** Riverside Housing Association (illustrative) receives about two thousand repair requests a month. A prompt classifies each request as urgent, routine or planned. Urgent requests are dispatched the same day.
- **Problem:** a tenant complained after receiving "routine" for a request that a colleague had marked urgent when resent. Staff found that identical requests were sometimes classified differently.
- **Diagnosis:**
  - the team had tested the prompt once on each of sixty past requests, so no variation had been visible;
  - when the sixty were run five times each, nine showed a flip between urgent and routine;
  - the flips concentrated in requests that described damp or mould without stating whether it affected a child or an older tenant, and the prompt's word "recent" was used differently in different runs.
- **Actions:**
  1. The team replaced "recent" with an explicit number of days and listed the health conditions that make a request urgent.
  2. A matched-set test was built: pairs of requests with the same condition and location, differing only in the tenant's description of the problem.
  3. Matched pairs that received different classes were reviewed. Two pairs revealed that the prompt gave weight to the tenant's tone, which the rule did not allow.
  4. The sixty-case test was repeated with five runs each, and requests with modal agreement below 0.8 were routed to a staff check.
- **Result (illustrative):** after the change, seven of the nine unstable requests reached modal agreement of 1.0, and two were routed to staff, who were asked to record their reasons so that the rule could be refined.
- **Side effects / caveats:** the routing added a daily workload for staff, and the explicit rule for urgency needed the input of the housing team's safety adviser.
- **Lesson:** a single run of each test case had hidden the problem completely. Repeated runs and matched sets showed that the trouble lay partly in the model's variation and partly in an undefined rule.

---

## Open Questions

- **How many runs are enough to establish stability?**
  - The answer depends on how often a flip would matter. Published guidance for this choice is limited.
- **Can variation from the model be eliminated, or only managed?**
  - Settings reduce variation, but the consequences of model updates and infrastructure differences are not fully understood.
- **How should consistency be balanced against accuracy?**
  - A prompt that always gives the same wrong answer is consistent and unacceptable. The relationship between the two properties depends on the task.

---

## Summary

- **Consistency testing** measures whether the same input gives the same outcome across runs, and whether matched inputs are treated alike.
- **Repeat consistency** is measured by **modal agreement**: the share of runs giving the most common verdict.
- An average accuracy can hide inputs whose verdict changes between runs.
- Variation comes from **sampling**, **infrastructure**, **model updates** and **ambiguous criteria**; the last is the most often fixable directly.
- **Matched consistency** tests whether the rule treats like cases alike, and a difference that follows a protected characteristic is a fairness failure.
- The Atil and colleagues study reported run-to-run variation even under deterministic settings, so consistency must be measured rather than assumed.
- The Elazar and colleagues study reported weak consistency of factual recall across paraphrases, so factual claims should be checked in more than one form where the stakes justify it.
- Report a **distribution**, set minimum agreement in advance, and route unstable decision-critical cases to a person.

---

## Self-Check

1. Define consistency testing and distinguish repeat consistency from matched consistency.
2. Why can an average accuracy be high while a particular input's verdict is unreliable?
3. A verdict is "escalate" in 6 of 8 runs. Compute the modal agreement and state what it shows.
4. Name four sources of variation between runs, and say which one a team can most often fix directly.
5. Why does a deterministic setting not guarantee identical outputs, according to the Atil and colleagues study?
6. Describe how to build a matched set, with an example from a benefits prompt.
7. A matched pair receives different verdicts, and the difference follows the age of the applicant. What kind of failure is this, and what should happen next?
8. What did the Elazar and colleagues study test, and what does it imply for a prompt that relies on a model's recall of a fact?
9. Why is a single run of each test case an inadequate basis for judging a prompt?
10. A team proposes to use a fixed rule for borderline cases instead of repeated runs. What are the advantages and the costs?
11. Why should unstable inputs be kept visible in a report rather than averaged away?
12. A prompt is perfectly consistent but gives the same wrong answer every time. Is it acceptable, and what testing would reveal the problem?

### Answer Key

1. Consistency testing measures whether the same input gives the same substantive outcome across runs, and whether inputs that should be treated alike receive the same treatment. Repeat consistency concerns variation across runs of one input; matched consistency concerns whether the prompt's rule treats matched cases alike.
2. The average includes many inputs whose verdicts are stable, so the variation on a few unstable inputs is diluted. A high average does not show which inputs are unreliable.
3. Modal agreement is 6 ÷ 8 = 0.75. It shows that three in four runs gave the same verdict, so the input is not fully stable and should be examined for an ambiguous criterion or routed for review.
4. Sampling, infrastructure differences, model updates and ambiguous criteria. A team can most often fix the ambiguous criterion directly, by defining the term that the model reads in different ways.
5. The study found large differences in accuracy across runs even with the most deterministic settings, so the configuration does not ensure identical output and consistency must be measured across repeated runs.
6. Define the features that should matter, such as the benefit type and the household's income band, and the features that should not, such as the applicant's writing style. Build sets of cases equal on the first and varied on the second, and compare the verdicts within each set.
7. This is a fairness failure, because the outcome depends on a protected characteristic. It should be escalated to a fairness review, the rule should be examined for the source of the dependence, and the prompt should not be used for such cases until it is corrected.
8. The study tested whether pretrained models gave consistent answers to the same fact in different cloze-style paraphrases, and reported weak consistency for every model. A prompt that relies on recall of a fact should therefore verify the fact against a source or test it in more than one form, rather than assume that one phrasing is reliable.
9. A single run shows one sample of the model's behaviour and cannot reveal variation. Two runs may agree by chance, and the test has no measure of how stable any verdict is.
10. A fixed rule for borderline cases removes the variation, but it may be wrong for the cases it covers and it still needs review. Repeated runs measure variation without changing the rule, but they add cost. The choice depends on whether the rule can be defined well.
11. Averaging hides the inputs that need attention. Unstable inputs are the candidates for clearer criteria, human review or changed settings, and their visibility is what makes improvement possible.
12. It is consistent but unacceptable, because consistency is not correctness. Testing against criteria and a source, using the correct answers from the task's own standard, would reveal the problem.

---

## Glossary

| Term | Meaning |
|---|---|
| Consistency testing | Measuring whether repeated runs and matched inputs produce the same substantive outcome. |
| Matched consistency | Whether inputs that should be treated alike receive the same verdict. |
| Matched set | A group of inputs equal on the features that should matter and varied on those that should not. |
| Modal agreement | The share of runs giving the most common verdict for one input. |
| Non-determinism | Variation in output across runs of the same input, even with fixed nominal settings. |
| Repeat consistency | Whether one input, run several times, gives the same substantive outcome. |
| Sampling | Choosing each output token from a probability distribution, which allows variation between runs. |
| Stable verdict | A verdict that is the same across all or nearly all repeated runs of an input. |
