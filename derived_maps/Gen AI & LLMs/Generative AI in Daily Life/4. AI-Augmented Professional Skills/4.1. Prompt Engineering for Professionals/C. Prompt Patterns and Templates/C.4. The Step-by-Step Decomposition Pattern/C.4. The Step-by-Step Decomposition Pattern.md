# C.4. The Step-by-Step Decomposition Pattern

A building contractor asks an AI model for the cost of refurbishing a three-storey office block. The reply is a single number, presented with confidence. When the quantity surveyor checks it, the number omits the scaffolding hire, applies the wrong labour rate to the second floor and forgets that the lift must be shut down for a week. Each omission is small. Together they make the estimate unusable, and the single number gave no clue where any of them had occurred.

The step-by-step decomposition pattern asks the model to break the task into an explicit sequence of steps, to work through them in order, and to keep each intermediate result visible, so that the final answer can be traced back to the steps that produced it and each step can be checked.

> **Definition — Step-by-step decomposition pattern:** a prompt structure that asks the model to state the sub-tasks a problem requires, to work through them in a stated order within a single request, to keep each intermediate result visible, and to produce the final answer only from those intermediate results.

**Why it matters**

- Many professional errors are omissions, not miscalculations. A decomposed plan makes it possible to see whether a required step is absent at all.
- Intermediate results can be checked one at a time. A wrong number found at step three is far easier to correct than a wrong total found at the end.
- Ordered steps let a later step use an earlier result, which suits tasks where the answer to one question determines what the next question should be.
- The pattern is a common first tool for complex requests, and it prepares the ground for workflows in which each step is run separately.

---

## Two Forms of Decomposition

Two forms of the pattern are used in practice. They differ in when the steps are chosen.

- **Plan first, then execute.** The model lists the steps it will take before doing any of them. The plan is reviewed, and then the steps are carried out in order.
  - *e.g.* listing the cost categories of a refurbishment before pricing any of them.
- **Progressive sub-questions.** A hard question is broken into a sequence of easier questions. Each sub-question is answered in turn, and each answer is available to the next.
  - *e.g.* first establishing the floor areas, then the labour hours per area, then the cost of those hours.

The two forms can be combined. A plan may be produced first and then executed as progressive sub-questions, with the plan checked before execution begins.

> **Key point:** the value of the pattern lies less in the length of the answer than in the **visibility of its steps**. A step that is absent, mislabelled or wrong can be seen and corrected.

---

## The Mechanisms Behind the Pattern

### Separating finding steps from doing steps

- A model asked for a final answer must, in effect, decide the steps and carry them out at once. Errors can arise in either part.
- A plan-first prompt splits the work. The plan is checked for completeness, and the execution can then focus on accuracy.
- Researchers have described the main failure modes of unstructured step-by-step reasoning as calculation errors, missing-step errors and misreading of the problem. Plan-first prompting was designed to address the second of these.

### Easy-to-hard progression

- Some problems are harder than any example the model has seen. Solving them directly can fail, even when each part is easy.
- A progressive decomposition solves the easiest sub-problem first and uses its answer to solve the next, climbing toward the full problem.
- This is the central idea of least-to-most prompting, which reported much higher accuracy than standard chain-of-thought prompting on a benchmark of compositional generalisation.

**Study card — Zhou and colleagues (2022), "Least-to-Most Prompting Enables Complex Reasoning in Large Language Models" (ICLR 2023)**

- **Design:** a complex problem was broken into simpler sub-problems, which were solved in sequence, each answer being fed into the next prompt. The method was compared with standard chain-of-thought prompting on symbolic and mathematical tasks, including a compositional generalisation benchmark called SCAN.
- **Finding:** on SCAN, including its length split, least-to-most prompting achieved far higher accuracy than chain-of-thought prompting, which performed poorly on problems longer than the examples in its prompt.
- **Significance:** the order of the steps matters, and a decomposition can enable generalisation to problems harder than those shown in the prompt.
- **Caveat:** the results were obtained with a specific model and set of tasks. They should not be read as a general improvement on every problem.

**Study card — Wang and colleagues (2023), "Plan-and-Solve Prompting" (ACL 2023)**

- **Design:** the model was first asked to devise a plan that divided the task into sub-tasks, and then to carry out the plan, in a zero-shot setting with no worked examples. The method was tested across ten datasets covering three types of reasoning.
- **Finding:** the plan-first approach outperformed zero-shot chain-of-thought prompting on all datasets tested and was competitive with an eight-example version of chain-of-thought on mathematical reasoning.
- **Significance:** a stated plan reduces missing-step errors, one of the three error types that the authors analysed.
- **Caveat:** the study used an earlier model family, and its results describe the method on the datasets tested.

**Figure 1.** The two forms of the pattern, with a checkpoint between planning and execution.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    Q["Complex task"]
    subgraph PLAN["Stage one: plan"]
        P1["List the sub-tasks<br/>the answer requires"]
        P2["State the order<br/>and dependencies"]
    end
    CK{"Checkpoint:<br/>is any required step missing?"}
    subgraph EXEC["Stage two: execute in order"]
        E1["Step one result"]
        E2["Step two uses<br/>the step one result"]
        E3["Step three uses<br/>the step two result"]
    end
    F["Final answer built only<br/>from the stated results"]

    Q ==> P1 ==> P2 ==> CK
    CK -- "no, complete" --> E1
    CK -- "yes, add the step" --> P1
    E1 ==> E2 ==> E3 ==> F

    class Q core
    class P1,P2 key
    class CK accent
    class E1,E2,E3 detail
    class F good
```

---

## Writing the Pattern

### The plan block

- **Task statement** — the question in one sentence, including the output required.
- **Required sub-tasks** — a request to list the sub-tasks needed, before any is carried out.
- **Dependencies** — a request to say which steps need an earlier result.
- **Stopping rule** — a statement of what the final answer must contain, so that the decomposition has a defined end.

### The execution block

- **Order** — the steps are carried out in the stated sequence, each labelled.
- **Visible results** — each step ends with its result in a fixed form, such as a number with its unit or a named item.
- **Assumptions** — any assumption made at a step is stated, so that it can be challenged.
- **Final assembly** — the answer is built from the stated results, and any result not used is named.

> **Watch out:** asking for steps does not guarantee that the steps are the right ones. The plan must be reviewed by someone with the domain knowledge to see what is missing. The pattern makes the omission visible; it does not prevent it.

---

## Worked Example (illustrative): Estimating a Refurbishment

**Situation.** A contractor needs a first estimate for refurbishing one office floor of 800 square metres. The request is to "estimate the cost", which the model answers with a number. The pattern is then applied.

1. **Plan.** The model lists the sub-tasks: strip-out and disposal, scaffolding or access hire, labour by trade, materials, specialist services, programme time and related costs, and contingency. It states that the labour cost depends on the strip-out duration and that the contingency depends on the total.
2. **Checkpoint.** The reviewer notes that the plan omits the lift shutdown, which affects programme time, and adds it as a step.
3. **Execute.** Each step is worked in order. For example, illustratively, strip-out takes 60 labour hours at a rate of 45 per hour, giving 2,700. Access hire is a fixed 1,200 for the period. Materials are priced per square metre, and so on.
4. **Assemble.** The total is built from the named results, and contingency is applied as a stated percentage of the subtotal.

*Illustrative figures.*

**Conclusion.** The stepwise estimate exposed an omission and made each figure checkable. The final total is still only as good as the rates used, which the contractor must supply and verify.

> **Watch out:** a stepwise calculation can give a false sense of rigour when each step is confidently stated but a rate is wrong. Each input that comes from the model rather than the user must be marked and checked.

---

## Case Study (illustrative): Decomposing Grant Assessments at a Charity

- **Situation:** a charity assesses many grant applications, each with a budget, a timeline, a risk section and a set of outcomes. Assessors had varied standards, and some proposals were marked down for missing items that were in fact present in an appendix.
- **Problem:** a request to "assess this application" gave an overall impression, and the impression depended on which parts the model had read closely.
- **Actions:**
  1. The team wrote a plan-first prompt that listed the sub-tasks: check the budget totals, check the timeline against the outcomes, check each risk against its mitigation, and check the outcomes against the stated measures.
  2. The execution block required each sub-task to end with a stated finding, a location in the application and a status of present, absent or unclear.
  3. A plan review by a senior assessor was introduced for the first ten applications, to confirm that no required sub-task was missing.
  4. Final scores were assembled only from the findings, and any finding marked unclear was sent to a human assessor.
- **Result (illustrative):** the number of applications marked down for supposedly missing items fell, because the status "present, at location" made the appendix material visible. Assessors could see at once which finding a score depended on.
- **Side effects:** the plan sometimes listed sub-tasks that did not apply to a particular application, and assessors had to remove them. The charity added a rule that irrelevant steps were to be marked not applicable rather than silently dropped.
- **Lesson:** the decomposition was valuable because it made the assessment's structure explicit and checkable. The review of the plan caught the gaps that the pattern could not catch on its own.

---

## Failure Modes

- **Missing step** — the plan omits a sub-task that the answer requires. The remedy is a checkpoint by someone who knows the domain.
- **Compounding error** — an error at step two propagates through every later step. The remedy is a stated result at each step, which lets a reviewer stop the chain early.
- **Spurious step** — the plan adds steps that do not apply, which lengthens the output and may introduce wrong content. The remedy is a rule for marking steps as not applicable.
- **Plausible but unfaithful account** — the steps read well, but they do not describe how the result was actually reached. The steps are a reviewable draft of the reasoning, not a verified record of it.
- **Over-decomposition** — the task is split so finely that the coherence of the answer is lost. The remedy is to decompose only where the steps have distinct checks.

**Figure 2.** A staircase of sub-problems, from the easiest to the full question, as in progressive decomposition (schematic).

![Figure 2. A staircase of sub-problems, from the easiest to the full question, as in progressive decomposition](fig-C4-staircase.svg)

**Figure 3.** Where errors enter a chain of steps and how a stated result at each step limits their spread.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S1["Step one<br/>labour hours"]
    S2["Step two<br/>labour cost"]
    S3["Step three<br/>subtotal"]
    S4["Step four<br/>contingency and total"]
    X["Error in step one<br/>wrong hours"]
    R["Stated result at step one<br/>reviewer sees 60 hours"]
    H["Reviewer stops the chain<br/>and corrects the input"]

    S1 ==> S2 ==> S3 ==> S4
    X -. "without a stated result" .-> S2
    X ==> R ==> H
    H -. "corrected result" .-> S2

    class S1,S2,S3,S4 key
    class X caution
    class R detail
    class H good
```

**Figure 4.** Common shapes of a decomposed answer, and the check that suits each.

![Figure 4. Common shapes of a decomposed answer, and the check that suits each](fig-C4-check-matrix.svg)

**Figure 5.** The sequence of exchanges between the requester, the model and a reviewer in a plan-first workflow.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','actorBkg':'#FFFFFF','actorBorder':'#222222','actorTextColor':'#111111','signalColor':'#333333','signalTextColor':'#111111','noteBkgColor':'#F2F2F2','noteBorderColor':'#555555','titleColor':'#111111'}}}%%
sequenceDiagram
    participant Q as Requester
    participant M as Model
    participant V as Reviewer
    Q->>M: Task and required output
    M-->>Q: Proposed sub-tasks and order
    Q->>V: Plan for review
    V-->>Q: Missing step added
    Q->>M: Execute the agreed plan step by step
    M-->>Q: Labelled results with a final assembly
    Q->>V: Results and the assumptions used
    V-->>Q: Accepted or sent back to a named step
```

---

## Open Questions

- **Does a stated plan reliably reduce missing steps across tasks?**
  - The evidence shows gains on the benchmarks studied, but it is less clear how far the gains carry over to professional tasks with unusual structure.
- **How much decomposition is enough?**
  - Too little leaves the omissions invisible; too much adds cost and fragmentation. No general rule has been agreed, so the right granularity is found by testing.
- **Should the visible steps be trusted as an account of the reasoning?**
  - Visible steps are useful for checking, but they are not guaranteed to describe what produced the answer. Independent checks of the result remain necessary.

---

## Summary

- The **step-by-step decomposition pattern** asks for explicit sub-tasks, worked in order, with each intermediate result kept visible.
- It has two main forms: **plan first, then execute**, and **progressive sub-questions**, in which each answer feeds the next.
- The pattern addresses **missing-step errors**, makes **compounding errors** easier to stop and makes each result checkable.
- Least-to-most prompting showed substantial gains on compositional generalisation over standard chain-of-thought prompting, and plan-and-solve prompting outperformed zero-shot chain-of-thought on the datasets tested.
- A **checkpoint** on the plan, by someone with domain knowledge, is the most effective safeguard against omissions.
- Visible steps are a reviewable draft of the reasoning, not proof that the answer is correct.

---

## Self-Check

1. Define the step-by-step decomposition pattern and name its two main forms.
2. Explain why many professional errors are omissions, and how a plan can reveal them.
3. A contractor's estimate is a single number with no working. Describe how you would restructure the request.
4. What is the difference between plan-first decomposition and progressive sub-questions? Give an example of a task that suits each.
5. Explain how a stated result at each step limits the spread of a compounding error.
6. The least-to-most study compared its method with chain-of-thought on problems harder than the examples. Why does that comparison matter?
7. What did the plan-and-solve study identify as one of the main error types, and how does the pattern address it?
8. A plan lists a step that does not apply to the task. Describe the risk and how to handle it.
9. Why is it a mistake to treat the visible steps as a proof that the answer is correct?
10. Where in a decomposed workflow would you place a human checkpoint, and what should the checker look for?
11. How does a decomposition differ in purpose from a template that fixes the output format?
12. A team decomposes every request, including simple ones. What problem does this create, and how would you decide when to stop?

### Answer Key

1. The pattern asks the model to state sub-tasks, work through them in order within one request, keep each result visible and build the answer only from those results. The two forms are plan first, then execute, and progressive sub-questions.
2. Many errors arise because a required step is never taken, rather than because a calculation is wrong. A plan lists the steps, so a reviewer can see which are absent.
3. Ask for the cost categories first, then for each category its quantity, rate and subtotal, each stated, and finally the total with contingency shown as a stated percentage. Require each assumption to be labelled.
4. Plan-first decomposition lists all steps before any is executed, which suits tasks where completeness matters, such as an estimate. Progressive sub-questions answer easier questions in sequence, which suits problems where each answer determines the next, such as a multi-stage calculation.
5. A stated result at each step gives the reviewer a point at which to notice an error. Once the error is found, the chain can be stopped and the input corrected, rather than the error carrying through to the total.
6. The comparison shows that the order of solving can enable generalisation to harder problems than those shown in the prompt. Standard chain-of-thought failed on those harder problems, which is the gap the method was designed to close.
7. The study identified missing-step errors. The plan-first approach addresses them by requiring the sub-tasks to be listed before any are executed.
8. The risk is that the output becomes longer and may include wrong content for a step that does not apply. Handle it by requiring steps that do not apply to be marked not applicable, so that they are visible rather than silently dropped.
9. Visible steps show what the model says it did, which may not match the process that produced the answer. They are a useful draft for checking, but the result still needs independent verification.
10. The checkpoint belongs between planning and execution, and optionally after execution. The checker should look for missing steps, wrong dependencies, unstated assumptions and results that do not follow from earlier steps.
11. A decomposition governs the order and visibility of the work, whereas a format template governs the shape of the final output. They can be combined, but they solve different problems.
12. Decomposing simple requests adds cost, delay and clutter without improving the answer. Stop when the task has no sub-steps with separate checks, or when the answer can be verified directly.

---

## Glossary

| Term | Meaning |
|---|---|
| Checkpoint | A point at which a person reviews a plan or an intermediate result before work continues |
| Compounding error | An error at one step that carries through and affects every later step |
| Dependency | A relationship in which one step needs the result of an earlier step |
| Missing-step error | A failure in which a required sub-task is never carried out |
| Plan-first decomposition | A form of the pattern in which all sub-tasks are listed before any is executed |
| Progressive sub-questions | A form of the pattern in which a hard question is answered through a sequence of easier questions |
| Stated result | An intermediate answer written in a fixed, checkable form |
