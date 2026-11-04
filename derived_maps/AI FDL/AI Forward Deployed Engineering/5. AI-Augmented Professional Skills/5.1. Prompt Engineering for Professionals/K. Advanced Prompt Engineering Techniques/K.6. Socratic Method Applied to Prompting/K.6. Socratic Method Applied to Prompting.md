# K.6. Socratic Method Applied to Prompting

A junior engineer asks an assistant to write a function that calculates a late-payment fee. The assistant returns clean code within seconds, and the code looks right. A Socratic teacher would respond differently: what must the function guarantee, which input would break it, and which assumption about the fee schedule is least certain? Applying the Socratic method to prompting means using questions rather than assertions to draw out what a model believes, test whether those beliefs hold together, and expose the premise on which an answer quietly depends.

> **Definition — Socratic method:** a form of inquiry, associated with Socrates as he appears in Plato's dialogues, in which a questioner draws out another person's beliefs through a sequence of questions, tests them for consistency and leads the other person to examine and revise them.

> **Definition — Elenchus:** a Socratic technique that tests a claim by drawing out its consequences and checking whether they contradict the claim or each other.

> **Definition — Socratic prompting:** a prompting strategy in which the user's input consists mainly of questions designed to make a model examine its definitions, premises and consequences before it commits to an answer.

**Why it matters**

- Most professional prompts ask for an output, so a model's premises are never examined. A question can make them visible before they are built on.
- Questions tend to reveal the step where an answer turns on an assumption, which is the step a reviewer most needs to see.
- The method is cheap to apply: it needs no special tools, only a deliberate choice of what to ask next.
- The method has real limits. A question that carries its own answer, or one that the model cannot answer, produces agreement or invention rather than insight.

---

## The Method Before the Machine

Socrates is known mainly through the dialogues that Plato wrote, in which he questions interlocutors about the meaning of courage, justice and piety. The dialogues rarely end with a settled answer. Their point is that a person who has been made to define a term, and to defend it against counterexamples, understands their own belief better than before.

### What the method does

- It starts from a claim that the respondent is willing to state.
- It asks what the claim's key terms mean, which often exposes that they mean different things to different people.
- It derives consequences from the claim and checks whether any of them contradict the claim or each other.
- It offers cases that the claim must cover, and revises the claim when a case breaks it.

### What the method is not

- It is not a debate in which the questioner wins. The aim is a better-examined belief for the person questioned.
- It is not a list of random questions. Each question depends on the previous answer.
- It does not guarantee truth. It tests consistency, which is weaker than correctness, but a claim that fails consistency tests is unlikely to be sound.

---

## Socratic Strategies for Prompt Design

Applying the method to language models needed a way to turn its moves into prompt templates. One of the earliest systematic attempts was made by Edward Chang.

**Study card — Chang (2023), "Prompting Large Language Models With the Socratic Method" (IEEE CCWC 2023)**

- **Design:** a method proposal rather than a controlled experiment. The author set out how the strategies of the Socratic method could be turned into prompt templates for large language models of the GPT-3 generation.
- **Strategies:** among them, definition, elenchus, dialectic, maieutics, generalisation and counterfactual reasoning. Each strategy gives a family of questions that a prompt can use.
- **Informal observation:** the author reported that stating the task's goal and the user's intent before a dialogue began appeared to improve the model's performance. This was an observation in the author's own use, not a result from a controlled comparison.
- **Limit:** because the paper proposes templates and reports informal observations, its claims should be treated as a design guide rather than as measured gains.

> **Watch out:** a Socratic prompt is not automatically better than a direct one. Its advantage depends on whether the questions expose a premise that matters. A set of questions that the answer does not need can add delay without adding insight.

### The six strategies in practice

- **Definition** asks what a key term means in this context. Many errors start with a word that the model has taken in a broader or narrower sense than the user intended.
- **Elenchus** asks what follows from a claim and whether any consequence contradicts it. It is the most direct test of consistency.
- **Dialectic** asks for the strongest opposing view. It is useful when a recommendation has a serious rival that has not been considered.
- **Maieutics** asks the model to draw out what it already implies. It is useful when an answer is correct in part, and the missing part lies in what the model has said implicitly.
- **Generalisation** asks whether a claim holds for other cases of the same kind, and what distinguishes the cases where it does not.
- **Counterfactual reasoning** asks what would change the conclusion. It identifies the conditions on which an answer depends.

**Figure 1.** The Socratic strategies arranged around the claim they test, with the question each strategy asks.

![Figure 1. The Socratic strategies arranged around the claim they test, with the question each strategy asks](fig-K6-strategy-hub.svg)

---

## Questions as Instruments

A question is useful in a prompt only if its answer changes what the model does next. The strategies above can be turned into concrete patterns.

### Definition questions

- Ask the model to define a term that will carry weight in the answer, before the answer is written.
- *e.g.* in a policy about "fair" pricing, the definition question asks what fairness means for the customer groups concerned, and whether the policy treats them equally.
- A definition given at the start of a response can then be checked against the rest of the response.

### Elenchus-style probes

- Ask the model to derive a consequence of its recommendation and to check it against a fact the user has supplied.
- A probe that exposes a contradiction is more useful than a general request to "double-check the answer", which tends to produce general approval.

### Counterfactual and boundary questions

- Ask what would change the conclusion. This identifies the assumptions the answer depends on, which is often the most useful information for a reviewer.
- Boundary questions ask for the case where the rule fails, and they are the fastest route to a counterexample.

### Maieutic questions

- Ask the model to state what its answer implies for a case it did not discuss. Implications are often correct, even when the explicit answer is incomplete.

### Worked example (illustrative): reviewing a late-payment rule

**Situation.** A finance team has drafted a rule: customers who pay late are charged a fee of 2 per cent of the outstanding balance, capped at 50 pounds per month. A prompt author wants the assistant to test the rule before it goes to the team.

1. **Definition question:** "What does late mean in this rule: after the due date, or after a grace period?" The answer reveals that the rule does not say.
2. **Premise question:** "Which assumption does the cap depend on?" The assistant identifies that the cap assumes a single invoice per month, which the rule does not state.
3. **Consequence question:** "What does the rule produce for a customer who pays a large balance in two instalments?" The assistant works through the arithmetic and finds the fee is charged on each instalment, which the team did not intend.
4. **Counterexample question:** "Is there a customer for whom the rule is unfair?" The assistant names a customer who is late by one day on a small balance and pays the fee in full.
5. **Revised claim:** the assistant proposes a rule that defines lateness, states the invoice assumption, applies the cap per billing period and sets a minimum balance below which no fee applies.

**Conclusion.** Each question changed what the assistant asserted. The final rule is more precise than the draft, and each change traces to a question that exposed a gap.

**Figure 2.** The five questions of the late-payment example as a ladder, from definition to revised claim.

![Figure 2. The five questions of the late-payment example as a ladder, from definition to revised claim](fig-K6-question-ladder.svg)

> **Example:** a short contrast. A directive prompt asks, "Write the late-payment rule." A Socratic sequence asks what late means, what the cap assumes and what the rule does to split payments, and then asks for the rule. The second produces a rule whose premises can be read.

**Figure 3.** The two approaches compared by the number of turns and the premises stated before the answer.

![Figure 3. The two approaches compared by the number of turns and the premises stated before the answer](fig-K6-directive-vs-socratic.svg)

---

## Recursive Questioning in Research

Chang's proposal was a method for designing prompts. A later study developed Socratic questioning into a full procedure for a model to follow on its own.

**Study card — Qi and colleagues (2023), "The Art of Socratic Questioning: Recursive Thinking with Large Language Models" (EMNLP 2023)**

- **Design:** the method divides a complex question into sub-questions. The model raises and answers the sub-questions, first exploring downward from the original question and then backtracking upward to combine the answers. A self-questioning module drives the process.
- **Results:** the authors report that the approach performed well on complex reasoning tasks when compared with prompting baselines.
- **Limit:** the method depends on the model's ability to generate useful sub-questions. When the sub-questions are wrong, the backtracking combines wrong answers in a way that looks orderly.

The distinction matters for professional use. In Chang's approach, the user asks the questions. In the study, the model asks them of itself, and the user sees only the result unless the trace is kept.

**Figure 4.** Recursive questioning as a tree: a question is split into sub-questions, which are answered and combined on the way back up.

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
    Q0["Original question"]
    Q1["Sub-question A"]
    Q2["Sub-question B"]
    Q11["Sub-question A1"]
    Q12["Sub-question A2"]
    A1["Answer to A1 and A2 combined"]
    A2["Answer to sub-question B"]
    FA["Answer to original question"]
    Q0 ==> Q1
    Q0 ==> Q2
    Q1 ==> Q11
    Q1 ==> Q12
    Q11 -. "answers return upward" .-> A1
    Q12 -. "answers return upward" .-> A1
    A1 ==> FA
    Q2 -. "answer returns upward" .-> A2
    A2 ==> FA
    class Q0 core
    class Q1,Q2 key
    class Q11,Q12 detail
    class A1,A2 accent
    class FA good
```

---

## Where Socratic Questions Fail

### Leading questions

- A question that contains its own answer, such as "Surely the cap applies per customer, not per invoice?", tends to produce agreement. The model may accept the premise because it was offered, not because it is right.
- The fix is to ask neutral questions first, and to ask for the alternative explicitly before the user's view is introduced.

### Endless questioning

- A sequence with no stopping rule can continue indefinitely, and each question can be defensible while the whole exchange achieves nothing.
- A useful sequence ends when a premise has been identified and tested, or when the remaining questions do not change the answer.

Figure 5 sets out a practical termination rule.

**Figure 5.** The decision that ends a Socratic sequence, distinguishing a premise that changes the answer from one that does not.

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
    S["Next question chosen from the last answer"]
    P{"Does the answer expose a premise"}
    T{"Does the premise change the conclusion"}
    R["Revise the claim and state its premises"]
    N["Ask a different question or stop"]
    U{"Can the model answer from the material given"}
    K["Supply the missing material or treat as open"]
    S ==> P
    P -- "no" --> N
    P -- "yes" --> T
    T -- "no" --> N
    T -- "yes" --> R
    R ==> U
    U -- "no" --> K
    U -- "yes" --> S
    class S key
    class P accent
    class T accent
    class U accent
    class R good
    class N muted
    class K caution
```

### Questions the model cannot answer

- A question that asks for facts the model does not have can produce a confident invented answer. A question about a rule published after the model's training, for example, cannot be answered from memory.
- Where the answer depends on material outside the conversation, the questions should be paired with that material, or the answer should be recorded as open.

> **Watch out:** a model asked "why was your answer wrong?" will usually produce a reason, but the reason is not guaranteed to be the cause of the error. Treat the explanation as a hypothesis to test, not as a finding.

---

## Professional Practice

### Case study (illustrative): Testing a benefits eligibility policy

- **Situation:** an HR team drafted a policy for granting a training allowance and wanted an assistant to review it before it was circulated to managers.
- **Problem:** an earlier review by a single prompt praised the policy and missed two problems: the eligibility test used a job title that had been renamed, and the allowance was payable twice for staff who changed roles in a single year.
- **Actions:**
  1. The team replaced the review prompt with a Socratic sequence of definition, premise and counterfactual questions, with the questions drafted by a policy specialist.
  2. Each answer had to quote the policy text it relied on, so that premises could be checked.
  3. The sequence ended under the termination rule, and any premise the model could not settle was listed as an open question for the specialist.
- **Result:** (illustrative figures) the sequence surfaced both problems and three smaller ambiguities in the first review, where the earlier prompt had surfaced none.
- **Side effects / caveats:** the sequence took longer, and the specialist's questions carried more weight than the model's own; a poorly drafted question would have made the review worse.
- **Lesson:** questions are most effective when a domain expert writes them, because the expert knows which premise matters.

### Using questions in a review workflow

- Keep the question sequence as part of the record, so that a later reviewer can see which premises were tested.
- Separate questions the model can answer from the material it has, and questions that need a person's judgement.
- Write the questions before the draft is seen, where possible, so that they are not shaped by a preferred answer.

---

## Open Questions

- **Which questions reliably expose the premise that matters?**
  - Chang's strategies give families of questions, but no general rule for choosing among them in a given domain.
- **Does recursive, model-generated questioning add reliability, or only more text?**
  - The reported gains on complex reasoning tasks are real for the tasks tested, but the quality of the generated sub-questions is the weak point of the method.
- **How should a Socratic sequence be evaluated?**
  - A sequence is judged by whether its questions change the answer. Measuring that across domains is harder than measuring a final answer.

---

## Summary

- The **Socratic method** draws out and tests a person's beliefs through questions, rather than asserting an answer.
- **Elenchus** tests consistency by deriving consequences; **definition**, **dialectic**, **maieutics**, **generalisation** and **counterfactual reasoning** are other families of questions that prompts can use.
- Chang's proposal turned these strategies into prompt templates, with informal observations rather than controlled comparisons.
- Qi and colleagues developed recursive Socratic questioning, in which the model divides a question and combines sub-answers, with reported gains on complex reasoning tasks.
- A question is useful when its answer changes the conclusion, and a sequence should stop when the remaining questions cannot.
- **Leading questions** produce agreement, and questions beyond the model's material produce invention.
- A Socratic sequence is most valuable when an expert writes the questions and the premises are recorded for review.

---

## Self-Check

1. Define the Socratic method and explain what it aims to change in the person questioned.
2. What is elenchus, and why is it a test of consistency rather than of truth?
3. Name four of the strategies in Chang's proposal and give a question each would ask.
4. Why does a question that contains its own answer tend to produce agreement?
5. In the late-payment example, which question revealed the assumption about invoices, and why was that assumption important?
6. What is the difference between Chang's approach and the recursive questioning studied by Qi and colleagues?
7. What does the backtracking step in recursive questioning do, and what happens if a sub-question is wrong?
8. Why is Chang's reported improvement from stating the task goal first best read as an informal observation?
9. A reviewer proposes asking "why was your answer wrong?" after a model's error. What should you check before accepting the explanation?
10. When should a Socratic sequence stop, and what should happen to a premise the model cannot settle?
11. Design a short Socratic sequence to test a proposed rule for booking meeting rooms, with at least one counterfactual question.
12. Why does the quality of the questions matter more than their number in a professional review?

### Answer Key

1. The Socratic method draws out a person's beliefs through a sequence of questions, tests their consistency and invites the person to examine and revise them. Its aim is a better-examined belief in the person questioned, not a win in argument.
2. Elenchus tests a claim by deriving its consequences and checking for contradictions with the claim or with each other. It tests consistency, which is weaker than correctness, because a claim can be consistent and still be false.
3. Definition asks what a key term means in context. Dialectic asks for the strongest opposing view. Maieutics asks the model to draw out what its answer implies. Generalisation asks whether the claim holds for other cases of the same kind. Counterfactual reasoning asks what would change the conclusion. Any four of these, with a matching question, are acceptable.
4. The answer is already in the question, so the model may accept the premise because it was offered rather than because it is supported. The response then reflects the user's view rather than an independent check.
5. The question "What does the cap assume?" revealed that the cap assumed a single invoice per month, which the rule did not state. It mattered because the rule could otherwise apply the cap incorrectly to customers with several invoices.
6. In Chang's approach the user asks the questions, and the strategies are templates for doing so. In the study by Qi and colleagues, the model generates and answers its own sub-questions in a recursive procedure, and the user sees the result rather than the questions.
7. Backtracking combines the answers to sub-questions upward into an answer to the original question. If a sub-question is answered wrongly, the combination can still look orderly, so the final answer inherits the error without visible signs of it.
8. The observation was made in the author's own use and was not tested against a controlled comparison, so it cannot establish the size or reliability of the effect.
9. The explanation is a plausible account the model generates after the event, not a guaranteed record of the cause. It should be treated as a hypothesis, to be checked against the policy text or the trace before it is accepted.
10. The sequence should stop when the remaining questions cannot change the conclusion, or when the premises have been identified and tested. A premise the model cannot settle from the material given should be recorded as open, and supplied material or a person's judgement should be sought.
11. A sound sequence might ask what counts as a booking conflict, which assumption about cancellations the rule depends on, what happens when two bookings are made in the same minute, and what would change the result if rooms were shared between teams. Each question should be followed by a check against the rule's text.
12. A few well-targeted questions expose the premises that matter, while many generic questions add length without changing the answer. In professional review, a question's value lies in whether its answer would change the conclusion.

---

## Glossary

| Term | Meaning |
|---|---|
| Counterfactual reasoning | Asking what would change a conclusion, to identify the conditions it depends on |
| Dialectic | Asking for the strongest opposing view of a claim |
| Elenchus | A Socratic technique that tests a claim by deriving and checking its consequences |
| Generalisation | Asking whether a claim holds for other cases of the same kind |
| Maieutics | Drawing out what a respondent already implies but has not stated |
| Premise | An assumption on which a claim or answer depends |
| Recursive questioning | Dividing a question into sub-questions, answering them and combining the answers |
| Socratic method | Inquiry through questions that draw out, test and revise a person's beliefs |
| Socratic prompting | A prompting strategy in which the input consists mainly of questions |
