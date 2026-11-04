# K.3. Self-Consistency Sampling Techniques

A risk analyst asks a model to estimate how many person-days a data migration will take. She runs the same request three times and receives 41, 47 and 41. The spread is itself informative: the model is not certain, and a single reply would have hidden that. Self-consistency sampling turns this variation into a method. The model produces several independent reasoning paths for the same question, and the answer that the largest number of paths reach is selected, with the share of agreement reported alongside it.

> **Definition — Self-consistency sampling:** a technique in which a language model generates several reasoning paths for the same question by random sampling, extracts the final answer from each, and selects the answer that occurs most often.

**Why it matters**

- A single chain of reasoning is one draw from a distribution of possible chains. It may be a typical one or an unusual one, and the reader cannot tell which.
- Majority selection reduces the influence of individual chains that go wrong, provided that correct answers are reached by more routes than any one wrong answer.
- The share of agreement gives a rough measure of how settled the model's answer is, which is useful when a decision depends on it.
- The method is simple to implement, but it multiplies the number of requests, so its value depends on the stakes of the answer.

---

## Why One Answer Can Mislead

Most prompting described in this subject assumes that the model produces one reply per request. In practice, the reply depends on how the model selects each word. A common baseline is greedy decoding, in which the most probable next token is chosen at every step.

> **Definition — Greedy decoding:** a generation method that selects the single most probable next token at each step, producing one deterministic reply for a given prompt.

Greedy decoding is consistent, which is an advantage for repeatability, but it commits to one path. If the path contains an early slip, the reply will be fluent and wrong. A reviewer who reads only that reply has no second opinion.

> **Key point:** a single greedy chain answers the question once, along one route. Self-consistency asks the same question along several routes and compares the destinations.

---

## The Core Method: Sample, Extract, Vote

Sampling selects tokens with probability rather than always taking the most likely one. The randomness produces different reasoning paths, some of which take different routes to the same answer. The process has three stages.

**Figure 1.** The three stages of self-consistency sampling, from sampled reasoning paths to a selected answer.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    Q["One question, one prompt"]
    S1["Sample reasoning path 1"]
    S2["Sample reasoning path 2"]
    S3["Sample reasoning path N"]
    X["Extract the final answer<br/>from each path"]
    V["Count how often each<br/>answer occurs"]
    M["Select the most frequent answer"]
    R["Report the answer with<br/>its share of agreement"]
    W["Low agreement: review<br/>before relying on it"]

    Q ==> S1
    Q ==> S2
    Q ==> S3
    S1 --> X
    S2 --> X
    S3 --> X
    X ==> V
    V ==> M
    M ==> R
    R -.-> W

    class Q core
    class S1,S2,S3 key
    class X,V accent
    class M good
    class R detail
    class W caution
```

- **Sample** — the same prompt is sent several times, with random sampling enabled, so each reply can take a different route.
  - The number of paths is a design choice. The study discussed below tested between one and forty.
- **Extract** — the final answer is separated from each reasoning path.
  - This works best when the output has a fixed format, such as a labelled final line.
- **Vote** — the answers are counted, and the most frequent one is selected.
  - The count gives the share of agreement, which is a measure of how consistently the model reached the same answer.

> **Definition — Reasoning path:** one complete chain of intermediate steps, ending in a final answer, produced for a single sampled reply.

> **Definition — Majority vote:** selecting the answer that occurs more often than any other among a set of candidate answers.

Invented answers are used to contrast a single chain with several sampled chains.

**Figure 2.** A single greedy chain compared with three sampled chains that are combined by majority vote.

![Figure 2. A single greedy chain compared with three sampled chains that are combined by majority vote](fig-K3-paths-fan.svg)

### Worked example (illustrative): a vote over ten samples

Suppose ten sampled chains answer one arithmetic question. Seven give 412, two give 421 and one gives 402.

1. The most frequent answer is 412, which occurs in 7 of 10 chains.
2. The share of agreement is 7 ÷ 10 = **70%**.
3. The answers 421 and 402 are kept in the record, because the pattern of disagreement may show where the reasoning is fragile.

*Conclusion.* The selected answer is 412, with 70% agreement. The two minority answers point to specific routes that deserve inspection.

> **Watch out:** agreement is not accuracy. A model can agree with itself on a wrong answer, especially when its errors come from a shared misconception. The vote measures consistency of the reasoning, not its correctness.

**Figure 3.** The vote tally from the worked example, with illustrative counts.

![Figure 3. The vote tally from the worked example, with illustrative counts](fig-K3-vote-tally.svg)

---

## What the Evidence Shows

**Study card — Wang and colleagues (2023), "Self-Consistency Improves Chain of Thought Reasoning in Language Models" (ICLR 2023)**

- **Design:** the standard chain-of-thought method, which uses a single greedy chain, was compared with self-consistency, which samples several diverse chains and selects the most consistent answer. The comparison covered arithmetic and commonsense reasoning benchmarks.
- **Main result:** the authors reported that self-consistency "boosts the performance of chain-of-thought prompting with a striking margin". Gains reported on the benchmarks are shown in the table below.
- **Sample count:** the authors tested 1, 5, 10, 20 and 40 sampled paths, and reported that accuracy rose consistently as more paths were sampled, up to 40.
- **Conclusion:** choosing the most consistent answer across diverse reasoning paths improves on a single greedy chain on these tasks.

| Benchmark | Type of task | Reported improvement |
|---|---|---|
| GSM8K | Grade-school maths word problems | +17.9% |
| AQuA | Algebra word problems | +12.2% |
| SVAMP | Arithmetic word problems with varied wording | +11.0% |
| StrategyQA | Multi-step yes or no questions | +6.4% |
| ARC (challenge set) | Science reasoning questions | +3.9% |

**Figure 4.** The shape of the reported trend as the number of sampled paths increases, in schematic form.

![Figure 4. The shape of the reported trend as the number of sampled paths increases, in schematic form](fig-K3-samples-curve.svg)

> **Watch out:** every gain in the table is relative to a single greedy chain on specific benchmarks with fixed answer formats. The numbers do not transfer directly to open-ended professional questions, where the answer format and the notion of a correct answer are less clear.

---

## Choosing the Number of Samples

The number of samples controls both the reliability of the vote and the cost of the request. The study above found that accuracy continued to rise up to 40 paths, but that does not mean that 40 is the right number for a given task. Each additional sample costs a full reply, and the practical gain from later samples depends on how much the paths agree.

- **Few samples** are cheap, but a small sample can produce a tie or an unrepresentative majority.
  - Two or three paths can produce an apparent majority from chance alone, so a larger count gives a firmer reading.
- **Many samples** give a steadier estimate of the model's preferred answer.
  - The cost grows in direct proportion to the number of paths.
- **Ties and close counts** are signals to add samples, to change the prompt, or to escalate the question for review.
- **Parallel requests** reduce waiting time, but not the total cost.

> **Remember:** the number of paths is a trade-off between confidence in the vote and the cost of the request. Decide it before the run, and record it with the answer.

---

## Answers That Cannot Be Compared Directly

Majority voting needs candidate answers that can be compared. A number, a category label or a yes or no answer can be compared exactly. A paragraph of advice cannot, because two paragraphs can be the same in substance and different in wording.

| Answer form | How candidates are compared | Main risk |
|---|---|---|
| Single number | Exact match after the same rounding and units | Two correct answers written in different units appear to disagree |
| Category or label | Exact match against an agreed list of labels | Labels that overlap or are written inconsistently |
| Yes or no | Exact match | Hedged answers that are neither yes nor no |
| Free text or advice | A rule for equivalence, or a second model or person judging whether two answers agree | The judgement of equivalence is itself uncertain |
| Ranked list or plan | Agreement on the top item, or on a set of key items | Two plans can agree on most items and differ on the one that matters |

**Figure 5.** How the form of the answer determines how candidate answers can be compared before the vote.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    A["Extracted candidate answers"]
    Q1{"Is the answer a number,<br/>label or yes or no?"}
    Q2{"Are the candidates in<br/>one agreed format?"}
    E1["Exact match counts<br/>as agreement"]
    E2["Apply a written equivalence rule<br/>before counting"]
    E3["Check a sample of equivalence<br/>decisions by a person"]
    R["Majority vote with<br/>share of agreement"]
    X["Advice or open judgement:<br/>voting is weak evidence"]

    A ==> Q1
    Q1 == "yes" ==> Q2
    Q1 -- "no" --> E2
    Q2 == "yes" ==> E1
    Q2 -- "no" --> E2
    E2 ==> E3
    E1 ==> R
    E3 ==> R
    Q1 -.-> X

    class A core
    class Q1,Q2 key
    class E1,E2 detail
    class E3 key
    class R good
    class X caution
```

> **Watch out:** when answers are free text, the vote counts the agreement of the equivalence judge as much as the agreement of the model. Check the judge's decisions on a sample before trusting the tally.

### Normalising answers before the vote

- **Fix the output format** in the prompt, so that numbers, dates and labels come out in one agreed form.
- **Strip units and commentary** from the extracted answer, and keep the units in the record.
- **Record the rejected answers** so that a reviewer can see what the minority paths concluded.

---

## Where the Method Fits Among Other Techniques

Self-consistency aggregates answers. It does not, by itself, check each reasoning path, and it does not make the model review its own work. A consistent majority can therefore be built from paths that all share the same flaw.

**Study card — Huang and colleagues (2024), "Large Language Models Cannot Self-Correct Reasoning Yet" (ICLR 2024)**

- **Design:** models were asked to revise their own answers on reasoning tasks, without external feedback.
- **Main result:** without outside help, the models generally did not improve their reasoning through self-correction, and accuracy sometimes fell after revision.
- **Relevance:** voting over independent samples is a different operation from asking a model to correct itself, but the same caution applies. A method that relies on the model's own judgement needs an external check where one is available.

> **Key point:** self-consistency is most useful when the answer can be checked against a source, a calculation or a second method, and least useful when the answer is a judgement that no one can check.

---

## Case Study (illustrative): Estimating a Migration Effort

- **Situation:** an IT team must estimate the effort to migrate fourteen services from an old data platform to a new one. The estimate affects the staffing plan for the next quarter.
- **Problem:** a single request returned 38 person-days. The lead engineer wanted to know how firm the figure was before committing staff.
- **Diagnosis and actions:**
  1. The team wrote a fixed prompt that listed the services, the dependencies between them and the required output: a single integer in person-days, on a labelled final line.
  2. Nine samples were requested. The final integers were extracted automatically.
  3. The answers were 38, 41, 41, 44, 41, 38, 47, 41 and 44, so 41 appeared in four of nine samples.
  4. The team reviewed the paths that gave 47 and 38, because they were the outer values and the most likely to hide a missed dependency.
- **Result:** the review found that the 47 path counted a shared authentication service twice, and the 38 path omitted one service's data-quality checks. The majority of 41 person-days was adopted, with the two outlier paths documented as open issues.
- **Side effects and caveats:**
  - The team spent more time reviewing paths than reading the vote.
  - Nine paths cost nine requests, which the team judged acceptable for a decision of this size.
  - The engineer's own estimate was consistent with 41 but was not derived from the model, so it was used as a separate check.
- **Lesson:** the vote gave a clear answer and a visible spread, and the spread pointed reviewers to the parts of the plan that needed a human decision.

---

## Cost, Latency and Design Choices

- **Cost is multiplicative.** Nine samples cost roughly nine times one reply, plus the cost of extraction and review.
  - Budget for this in advance, particularly for high-volume work.
- **Latency can be managed.** Samples are independent, so they can be sent in parallel, which shortens waiting time but not cost.
- **Temperature sets diversity.** The degree of randomness determines how different the paths are.
  - Too little randomness gives near-identical paths and little benefit. Too much can produce paths that are unhelpfully varied. The right setting is found by testing on the task.
- **Prompt design still matters.** Sampling does not repair a prompt that asks the wrong question, so the exemplars and format described for chain-of-thought prompting still apply.

---

## Open Questions

- **How should the number of samples be chosen for a given task?**
  - Published experiments tested fixed counts. Rules that adapt the count to observed agreement are plausible but need their own evaluation.
- **Does agreement predict correctness on open-ended professional tasks?**
  - Evidence comes mainly from benchmarks with fixed answers. The relationship for advice, drafting or judgement is not established.
- **Can consistent majorities hide shared misconceptions?**
  - The Turpin and colleagues findings on biased explanations suggest that consistency can follow a bias, but the frequency of such failures in ordinary professional use is not well measured.
- **How should free-text answers be compared fairly?**
  - Equivalence judgements are themselves noisy, and no widely accepted standard has emerged.

---

## Summary

- **Self-consistency sampling** draws several reasoning paths for one question and selects the most frequent final answer.
- It improves on a **single greedy chain** because the vote reduces the influence of any one path that goes wrong.
- In the original study, gains were reported on arithmetic and commonsense benchmarks, with the largest reported improvement on GSM8K.
- The **share of agreement** is a useful signal, but it measures consistency, **not accuracy**.
- Majority voting works best with **answers that can be compared exactly**, so the output format must be fixed.
- For free-text answers, the **equivalence rule** becomes part of the method and needs checking.
- The cost grows with the **number of samples**, so the count should be chosen and recorded before the run.
- Self-consistency does not check reasoning paths, so **external verification** remains necessary where it is possible.

---

## Self-Check

1. Why is a single greedy reply a weak basis for a decision that depends on it?
2. What are the three stages of self-consistency sampling, and what does each produce?
3. In the worked example, what is the share of agreement for the answer 412, and what should be done with the minority answers?
4. Why does agreement among samples not guarantee that the selected answer is correct?
5. What did Wang and colleagues report about the number of sampled paths they tested, and what did they find as that number increased?
6. Which benchmark showed the largest reported improvement in the original study, and which showed the smallest?
7. Why can majority voting over free-text answers be harder than over single numbers?
8. Name two design decisions that must be fixed before running self-consistency sampling.
9. In the migration case study, why were the outlier paths reviewed rather than discarded?
10. How does voting over samples differ from asking a model to correct its own answer, and why does the caution still apply to both?
11. Why does greater randomness not always improve self-consistency?
12. A colleague proposes running twenty samples for every request in a routine task. What questions should be answered before accepting this?

### Answer Key

1. A greedy reply reflects one route through the model's most likely choices. If that route contains an early error, the reply will look fluent and be wrong, and the reader has no second route to compare against.
2. Sampling produces several independent reasoning paths. Extraction separates the final answer from each path. Voting counts the answers and selects the most frequent one, together with its share of agreement.
3. Seven of ten paths give 412, so the share of agreement is 70%. The minority answers, 421 and 402, should be inspected, because they show where the reasoning is fragile or where a different interpretation was made.
4. The model can reach the same wrong answer by several routes, especially if the error comes from a shared misconception or a biased prompt. Agreement measures consistency, not correctness.
5. They tested 1, 5, 10, 20 and 40 sampled paths and reported that accuracy rose consistently as more paths were sampled, up to 40.
6. GSM8K showed the largest reported improvement, at +17.9%. ARC (challenge set) showed the smallest, at +3.9%.
7. Single numbers can be compared exactly, while free-text answers that are the same in substance may differ in wording. The vote then depends on a rule or judge for equivalence, which is itself uncertain.
8. Any two of the following: the output format and the units, the labelled final line used for extraction, the number of paths, the sampling setting, and the rule for equivalence where answers are free text.
9. Outliers often show a specific error, such as a double-counted service or a missing check. Discarding them would hide the errors that the review needed to find.
10. Voting counts independent samples of the model's answer, while self-correction asks the model to revise its own work. Both rely on the model's own outputs, so both need an external check where one is available.
11. Greater randomness produces more varied paths, but paths that are too varied can be unhelpful, and the benefit depends on whether correct answers still form the largest group. The right setting depends on the task and must be tested.
12. The team should ask whether the routine task has fixed answers that can be compared, what the extra cost of twenty requests per case adds in accuracy on a test set, whether latency and budget allow it, and whether a smaller count would produce the same decision.

---

## Glossary

| Term | Meaning |
|---|---|
| Self-consistency sampling | Sampling several reasoning paths for one question and selecting the most frequent final answer. |
| Greedy decoding | Choosing the most probable next token at every step, producing one deterministic reply. |
| Reasoning path | One complete chain of intermediate steps ending in a final answer. |
| Majority vote | Selecting the answer that occurs more often than any other candidate. |
| Share of agreement | The proportion of sampled paths that reach the selected answer. |
| Sampling temperature | A setting that controls how much randomness is used when choosing each token. |
| Answer extraction | Separating the final answer from a reasoning path, usually from a labelled line. |
| Equivalence rule | A rule for deciding whether two differently worded answers count as the same. |
| Self-correction | Asking a model to revise its own answer, without or with external feedback. |
| Consistency is not accuracy | The point that agreement among samples does not establish that the answer is correct. |
