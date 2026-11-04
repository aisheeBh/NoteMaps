# K.5. Metacognitive Prompting Strategies

A tax adviser reads a client's question about the allowance on a new van and answers at once, with complete assurance.

A good adviser then pauses: has the question been understood, is the first answer consistent with the rules that apply to vans, and how sure should anyone be? That pause is metacognition, thinking about one's own thinking. Metacognitive prompting asks a language model to take the same pause in explicit, ordered stages, so that its answer shows what was understood, what was doubted and how confident the model is.

> **Definition — Metacognition:** knowledge about one's own cognitive processes, together with the monitoring of those processes and the regulation of how they are carried out.

> **Definition — Metacognitive prompting:** a prompt that structures a response into stages: comprehension of the input, a preliminary judgement, a critical evaluation of that judgement, a final answer with reasoning, and a statement of confidence.

> **Definition — Calibration:** the degree to which stated confidence matches the observed frequency of correct answers. A model is well calibrated when answers it rates at 80 per cent are right about 80 per cent of the time.

**Why it matters**

- A fluent answer looks checked even when nothing has been checked, so an explicit pause changes what a reader can see.
- Confidence is often the signal that decides whether an answer is acted on, escalated or ignored, so its accuracy matters as much as the answer itself.
- Staged prompts make failures easier to locate: a wrong final answer can be traced to a misunderstood input, a poor preliminary judgement or an unexamined doubt.
- Metacognitive prompting also has limits. It can change the form of an answer without improving its correctness, and professionals need to know which is happening.

---

## Thinking About Thinking

Metacognition is a term from developmental psychology before it was applied to machines. Its most cited framework was set out by John Flavell, whose work on children's memory and comprehension in the 1970s led to a general model of how people monitor their own thinking.

### Flavell's model

**Study card — Flavell (1979), "Metacognition and cognitive monitoring: A new area of cognitive-developmental inquiry" (American Psychologist)**

- **Design:** a conceptual account, drawing on earlier studies of children's memory and comprehension, that proposed a way to describe cognitive monitoring.
- **Main claims:**
  - **Metacognitive knowledge** is what a person believes about their own cognition, for example a child's belief that she is better at arithmetic than at spelling.
  - **Metacognitive experiences** are conscious feelings during a task, often about how well it is going.
  - **Goals or tasks** and **actions** complete the account, because monitoring is tied to what a person is trying to do and what they do about it.
- **Developmental finding:** the studies he drew on suggested that young children have limited knowledge about their own memory and comprehension, and that they often believe they have learned material they have not.
- **Limit:** the paper is a framework rather than an experiment, and the regulation side of the model is less fully developed than the knowledge and experience side.

### Monitoring and control

- **Monitoring** is the noticing of how a task is going: a gap in understanding, a result that does not fit, or a feeling of being unsure.
- **Control** is what a person does next: rereading, slowing down, choosing another method, or stopping to check.
- Monitoring without control notices problems and does nothing. Control without monitoring acts blindly. Metacognitive prompting tries to build both into the output.

**Figure 1.** Monitoring and control as a loop: a person notices how a task is going, then chooses what to do next, and the result feeds the next check.

![Figure 1. Monitoring and control as a loop: a person notices how a task is going, then chooses what to do next, and the result feeds the next check](fig-K5-monitor-control.svg)

### Why a fluent answer is not a checked one

- A language model produces each word from the words before it, and fluency is a property of the text rather than evidence that the text is right.
- A prompt that asks for an answer alone gives no opportunity to notice that the question was misread, that a rule was misapplied or that the answer rests on a guess.
- The staged format creates those opportunities by making each judgement visible before the final answer is written.

> **Key point:** metacognition is not a separate capability that a prompt can switch on. It is a pattern of visible checks, and a prompt can only make such checks visible, not guarantee that they are sound.

---

## The Five Stages

Metacognitive prompting, as proposed by Yuqing Wang and Yun Zhao, breaks a response into five stages. Each stage asks for a different kind of thinking, and each can be read separately by a reviewer.

**Figure 2.** The five stages of a metacognitive prompt, from comprehension to a confidence statement.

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
    S1["Stage 1: restate what the input asks"]
    S2["Stage 2: make a preliminary judgement"]
    S3["Stage 3: critically evaluate that judgement"]
    S4["Stage 4: give the final answer with reasoning"]
    S5["Stage 5: state confidence and why"]
    S1 ==> S2
    S2 ==> S3
    S3 ==> S4
    S4 ==> S5
    S3 -. "revise if the evaluation fails" .-> S2
    class S1 key
    class S2 detail
    class S3 accent
    class S4 core
    class S5 good
```

### Stage 1: comprehension

- The model restates the input in its own words, identifies what is being asked and notes any terms, dates or conditions that matter.
- *e.g.* for a question about a vehicle allowance, the restatement names the vehicle type, the date of purchase and whether the vehicle is used for business.
- A misunderstanding caught here costs one stage. Caught at the end, it costs the whole answer.

### Stage 2: preliminary judgement

- The model proposes a first answer before it has examined it.
- Making this judgement explicit is what allows the next stage to test it. Without a stated first answer there is nothing to evaluate.

### Stage 3: critical evaluation

- The model asks whether the preliminary judgement follows from the restated question, whether a rule has been misapplied, and what assumption it depends on.
- This is the stage that most distinguishes metacognitive prompting from a plain reasoning prompt. It can also fail, as the later section on self-correction explains.

### Stage 4: final answer with reasoning

- The model gives an answer that reflects the evaluation, with the reasoning shown.
- If the evaluation found a problem, the final answer should differ from the preliminary one. A final answer identical to the first judgement, with no change despite a listed doubt, is a warning sign.

### Stage 5: confidence

- The model states how confident it is and gives the reason. A confidence statement without a reason adds little.
- The confidence statement is only as useful as its calibration, which is the subject of a later section.

> **Watch out:** the five stages are a format, not a proof. A model can write a convincing comprehension stage that restates the question wrongly, or an evaluation that repeats the judgement in other words. A reviewer should read the stages as claims to be checked.

### The study that introduced the method

**Study card — Wang and Zhao (2024), "Metacognitive Prompting Improves Understanding in Large Language Models" (NAACL 2024)**

- **Design:** the authors introduced a five-stage prompt inspired by human introspection and compared it with chain-of-thought prompting and its variants, in both zero-shot and few-shot settings, on ten natural language understanding datasets.
- **Results:** the paper reports that metacognitive prompting outperformed chain-of-thought and its variants across those datasets and settings.
- **Limit:** the tasks are understanding tasks, such as classification and inference, rather than open-ended professional work. The gains are reported for the datasets and models tested, and the study does not show that the method improves every kind of task.
- **Reading the result:** the comparison is with reasoning prompts, not with checks against outside information, so it says little about whether the stages catch factual errors.

---

## A Worked Example (illustrative): Triaging a Customer Message

**Situation.** A customer service team receives the message, "I was charged twice this morning, but the second charge says pending." The triage assistant must choose between "duplicate charge" and "authorisation hold" so that the case reaches the right queue.

1. **Comprehension:** the customer reports two charges and describes one as pending. The question is whether the pending charge is a real second payment or a temporary hold that will fall away.
2. **Preliminary judgement:** this looks like a duplicate charge, because the customer reports two charges.
3. **Critical evaluation:** a pending status usually means an authorisation, not a settled payment. The preliminary judgement treated both charges as settled, which the message does not say. The judgement should be revised to "authorisation hold, pending confirmation".
4. **Final answer:** route to the authorisation queue, with a note that the customer should be told the hold normally clears on its own when the payment is not completed.
5. **Confidence:** moderate. The message does not show whether the second charge has settled, and the reason for moderate confidence is named.

The evaluation stage changed the answer. Without it, the case would have gone to the queue for duplicate payments and taken longer to resolve.

**Figure 3.** The triage example as a sequence of checks, showing where the preliminary judgement was revised.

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
    C1["Message: two charges, one pending"]
    J1["Preliminary: duplicate charge"]
    E1{"Does a pending status mean a settled payment"}
    J2["Revised: authorisation hold, pending confirmation"]
    R1["Route to authorisation queue"]
    R2["Route to duplicate payments queue"]
    C1 ==> J1
    J1 ==> E1
    E1 -- "no, it is usually an authorisation" --> J2
    E1 -- "yes, both settled" --> R2
    J2 ==> R1
    class C1 detail
    class J1 caution
    class E1 accent
    class J2 key
    class R1 good
    class R2 muted
```

---

## Confidence Is a Claim That Needs Checking

The final stage asks the model to state its confidence. Whether that statement can be trusted is a separate question, and the research on it has been sobering.

### Verbalised confidence

- A **verbalised confidence** is a number or phrase the model writes, such as "I am 90 per cent sure".
- Such numbers are easy to request and easy to read, which is why they are attractive. They are not guaranteed to match the chance of being right.

**Study card — Xiong and colleagues (2024), "Can LLMs Express Their Uncertainty? An Empirical Evaluation of Confidence Elicitation in LLMs" (ICLR 2024)**

- **Design:** the authors evaluated black-box methods for eliciting confidence from language models, grouped into three parts: prompting for verbalised confidence, sampling several responses, and aggregating the samples.
- **Main finding:** verbalised confidence was consistently inflated, with stated confidence often sitting high even where accuracy was lower.
- **Mitigation:** human-inspired prompting strategies and consistency-based methods reduced overconfidence, with diminishing returns for the more capable models tested.
- **Limit:** calibration improved with model capability but remained far from ideal, and no method won on every task. Tasks requiring specialist professional knowledge were hard for all of them.

**Figure 4.** Schematic of stated confidence against accuracy: an inflated pattern lies above the line of good calibration.

![Figure 4. Schematic of stated confidence against accuracy: an inflated pattern lies above the line of good calibration](fig-K5-calibration-schematic.svg)

### Reading a calibration check

- To check calibration, group a set of answers by the confidence stated for each, then compare the proportion correct in each group with the stated level.
- A model that states high confidence in groups where half its answers are wrong is overconfident for that task, whatever its average is.
- Calibration is task-specific. A model can be reasonable on common questions and poor on unfamiliar ones, so one check on one kind of question says little about another.

### The decision to act on confidence

Figure 5 sets out a practical rule for what to do with a stated confidence. It treats the number as a prompt for review rather than as a verdict.

**Figure 5.** How a stated confidence should route an answer: low confidence and high stakes go to a person, while confidence alone does not license action.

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
    A["Answer with stated confidence"]
    H{"Is the consequence of error serious"}
    C{"Has calibration been checked for this task"}
    P["Route to a person with the reasoning"]
    U["Accept with routine spot checks"]
    X["Check the claim against an outside source"]
    A ==> H
    H -- "yes" --> P
    H -- "no" --> C
    C -- "no" --> X
    C -- "yes, and well calibrated" --> U
    C -- "yes, and overconfident" --> P
    class A key
    class H accent
    class C accent
    class P caution
    class U good
    class X detail
```

---

## Self-Correction and Its Limits

Stage 3 asks the model to evaluate its own preliminary answer and revise it if needed. This resembles self-correction, the revision of an answer without outside feedback, and the research on that behaviour has been cautious.

**Study card — Huang and colleagues (2024), "Large Language Models Cannot Self-Correct Reasoning Yet" (ICLR 2024)**

- **Design:** the authors studied intrinsic self-correction, in which a model revises its own answers using only its own abilities and no external feedback, across reasoning tasks.
- **Main finding:** models generally did not improve their answers this way, and their accuracy sometimes fell after revision.
- **Methodological point:** several earlier studies that reported gains used oracle labels, meaning knowledge of the correct answer, to decide when to stop revising. That information would not be available in practice, so those gains were overstated.
- **Limit:** the conclusion concerns prompted self-correction in the models tested. It does not rule out models trained specifically to revise their answers.

> **Watch out:** a stage 3 that restates the preliminary judgement in other words is common, and so is a stage 3 that changes a correct answer into an incorrect one. The format does not guarantee improvement, and a reviewer should compare the preliminary and final answers.

> **Key point:** stage 3 is most useful when it draws on something outside the model's own belief, such as a rule quoted from a source, a calculation or a check against each condition in the question. Without such an anchor it mostly re-expresses what the model already thinks.

---

## Choosing Between Reasoning, Sampling and Metacognitive Prompts

Three approaches are often confused, because each produces intermediate text. They check different things and cost different amounts.

**Table 1.** Three approaches to a question that requires judgement, compared by what they check and what they cost.

| Attribute | Chain-of-thought | Self-consistency | Metacognitive prompting |
|---|---|---|---|
| What is checked | Nothing explicitly; steps follow from one another | Agreement across several independent answers | The preliminary judgement, against the restated question |
| Shape of output | One reasoning path and one answer | Many answers, reduced to the most common | One structured response with a confidence statement |
| Typical cost | One response | Several responses | One longer response |
| Main weakness | An early error is carried forward unchallenged | A consistent wrong answer still wins the vote | Stage 3 may repeat stage 2, and confidence may be inflated |

- A reasoning chain shows how an answer was reached, but nothing in it asks whether the premises were right.
- Sampling several answers catches some random errors, but it cannot catch a mistake that the model makes consistently.
- A metacognitive prompt asks a specific question at a specific point, which makes it easier to see whether a doubt was raised and resolved.

> **Remember:** the three approaches check different things. A metacognitive prompt does not replace a check against outside information, and it does not replace a sample of verified outcomes.

---

## Designing Metacognitive Prompts

### Keep the stages distinct

- Ask for each stage under its own label. When stages are merged, the model tends to skip the evaluation and proceed straight to an answer.
- Ask for the preliminary judgement in full before the evaluation begins, so that the evaluation has a fixed target.

### Ask what would make the answer wrong

- A general request to "evaluate the answer" often produces general approval. A question such as "what condition would make this answer wrong?" produces a doubt that can be checked.
- Where a source is available, ask the model to name the rule or passage it relies on, and to say whether the evaluation found that it applied.

### Use confidence bands with criteria

- An exact percentage invites false precision. Bands such as low, medium and high, each with a written criterion, are easier to interpret and to compare across runs.
- The criteria should name the evidence that would move an answer from one band to another, such as whether the relevant rule was quoted or the question contained a conflicting condition.

### Require the final answer to reflect the evaluation

- Ask the model to state whether stage 3 changed the preliminary judgement and why. An answer that lists a doubt and then ignores it is a visible failure.

> **Example:** a prompt that asks a model to restate the question, propose an answer, name the condition that would make the answer wrong, check that condition against the text, give the answer, and then choose a confidence band from three defined criteria.

---

## Professional Practice

### Case study (illustrative): Escalation rules in a tax help desk

- **Situation:** a firm wanted an assistant to draft first-line answers to clients' questions about capital allowances. Advisers would review the drafts before they were sent.
- **Problem:** the assistant gave high-confidence answers to questions about recent rule changes. The material it could consult did not yet cover those changes, and the confidence statements did not reflect that gap.
- **Actions:**
  1. The team adopted a staged prompt. Stage 3 had to name the rule relied on and say whether it was in the consulted material.
  2. Confidence was limited to three bands with written criteria. Any answer that relied on material outside the consulted set was capped at medium.
  3. Answers at medium confidence, or on matters with serious consequences, went to an adviser before release.
  4. Each month, a sample of answers was compared with the adviser's final view, and the results were used to adjust the criteria.
- **Result:** (illustrative figures) advisers corrected a larger share of medium-confidence drafts than high-confidence drafts, which showed that the bands carried information. The rate of corrections on high-confidence drafts fell after the criteria were tightened.
- **Side effects / caveats:** responses were longer and took more time to review, and advisers reviewed more cases in the first months than planned.
- **Lesson:** a confidence statement is useful once it is checked against outcomes, and a staged evaluation is useful when it has something outside the model's belief to test.

### Logging stated confidence against outcomes

- For each answer, record the preliminary judgement, whether stage 3 changed it, the confidence band and the outcome once verified.
- Over time, these records show whether the bands mean what they say. A band whose answers are rarely corrected may be set too high, or may simply be applied to easy questions.

### Cost and form

- Staged responses are longer and cost more than a direct answer.
- They suit decisions in which a reviewer reads the reasoning and acts on the confidence. They suit a short factual answer poorly.

---

## Open Questions

- **Does stage 3 ever improve correctness without an outside anchor?**
  - The research on prompted self-correction suggests little benefit. What counts as an anchor, and how much improvement it can produce, remains unsettled.
- **Can stated confidence be made calibrated for a given task?**
  - Human-inspired prompts and consistency methods reduce overconfidence, but the remaining gap, and whether it can be closed for unfamiliar problems, is not clear.
- **How should calibration be measured when the correct answer is itself contested?**
  - Many professional questions, such as points of law or interpretation, have no single agreed answer, so a measure of accuracy may penalise a reasonable answer.

---

## Summary

- **Metacognition** is knowledge about one's own thinking, together with the monitoring and regulation of it.
- **Metacognitive prompting** structures a response into five stages: comprehension, preliminary judgement, critical evaluation, final answer with reasoning, and confidence.
- The method was reported to outperform chain-of-thought prompting on understanding tasks, but the gains do not show that every stage catches factual errors.
- **Verbalised confidence** is often inflated, so a stated confidence needs calibration against outcomes before it is used.
- Research on **self-correction** without outside feedback has found that models often fail to improve their answers, and sometimes get worse.
- Stage 3 is most useful when it is anchored to a rule, a calculation or a condition in the question.
- Confidence bands with written criteria, routed decisions and logged outcomes make the method usable in professional work.

---

## Self-Check

1. Define metacognition in your own words, and name the two aspects of Flavell's model that concern what a person knows and feels about their own thinking.
2. Why does a fluent answer provide weak evidence that it was checked?
3. Describe the five stages of a metacognitive prompt and the purpose of each.
4. In the triage example, what changed the answer, and why would the original answer have been costly?
5. Explain the difference between monitoring and control, and give an example of each in a prompted response.
6. What did the study introducing the method compare it with, and what kinds of task did it use?
7. Why is verbalised confidence not automatically a measure of the chance of being right?
8. How would you check whether a model's stated confidence is calibrated for a particular kind of question?
9. What did the research on intrinsic self-correction find, and what was the methodological problem with several earlier positive results?
10. Why is a stage 3 that restates the preliminary judgement a failure, even though it looks like evaluation?
11. A colleague proposes replacing a verified-outcome review with a longer metacognitive prompt. What would you say?
12. Design a routing rule for an assistant that answers questions about a contract clause, and explain how stated confidence and stakes interact.

### Answer Key

1. Metacognition is knowledge about one's own cognitive processes, together with the monitoring and regulation of those processes. In Flavell's model, metacognitive knowledge is what a person believes about their own thinking, and metacognitive experiences are the conscious feelings that arise during a task, such as a sense of how well it is going.
2. Fluency reflects the form of the text rather than its accuracy, and a prompt that requests an answer alone provides no opportunity to notice a misreading or a misapplied rule. The fluent answer therefore looks checked when nothing has been examined.
3. Stage 1 restates the input and what it asks. Stage 2 proposes a preliminary answer. Stage 3 critically evaluates that answer. Stage 4 gives the final answer with reasoning. Stage 5 states the confidence and why. Each stage makes a different kind of thinking visible to a reviewer.
4. The evaluation stage recognised that a pending status usually means an authorisation rather than a settled payment, so the judgement changed from duplicate charge to authorisation hold. The original answer would have sent the case to the duplicate payments queue, slowing its resolution.
5. Monitoring notices how a task is going, such as a gap in understanding or a result that does not fit. Control is the response, such as rereading the input, choosing another method or stopping to check. In a prompted response, noting that a rule may not apply is monitoring, and changing the answer in response is control.
6. The study compared the five-stage prompt with chain-of-thought prompting and its variants, in zero-shot and few-shot settings, on ten natural language understanding datasets. It did not test open-ended professional work.
7. A stated number is generated text, and it may not track the probability of being correct. Research on verbalised confidence has found that it is often inflated, so it must be compared with outcomes.
8. Group answers by stated confidence, compare the proportion correct within each group with the stated level, and do this for the specific kind of question in question. A model can be calibrated on common questions and poor on unfamiliar ones.
9. The research found that models generally did not improve their answers through self-correction without external feedback, and sometimes became less accurate. Several earlier positive results used oracle labels to decide when to stop, which leaked information about correctness.
10. A restatement of the judgement adds no new check, so the final answer is no better supported than before. It only looks like evaluation, and a reviewer who reads it as a check will be misled.
11. The longer prompt changes the form of the answer but does not show whether answers are correct. Verified-outcome review is the only way to learn whether stated confidence means anything, so it should be kept, and the prompt can be used alongside it.
12. A reasonable rule routes an answer to a person when the stakes are high, regardless of confidence, and when confidence is low or the task has not been calibrated. A high-confidence answer on a low-stakes question about a settled clause can be accepted with spot checks. The rule should be tested against outcomes before it is trusted.

---

## Glossary

| Term | Meaning |
|---|---|
| Calibration | The degree to which stated confidence matches the observed frequency of correct answers |
| Control | Action taken in response to monitoring, such as rereading or choosing another method |
| Metacognition | Knowledge about one's own cognitive processes, with monitoring and regulation of them |
| Metacognitive prompting | A prompt that structures a response into comprehension, judgement, evaluation, answer and confidence |
| Monitoring | Noticing how a task is going, including gaps, misfits and uncertainty |
| Oracle label | The correct answer made available to a process that would not have it in practice |
| Self-correction | Revising an answer without outside feedback |
| Verbalised confidence | A confidence number or phrase written by the model as part of its answer |
