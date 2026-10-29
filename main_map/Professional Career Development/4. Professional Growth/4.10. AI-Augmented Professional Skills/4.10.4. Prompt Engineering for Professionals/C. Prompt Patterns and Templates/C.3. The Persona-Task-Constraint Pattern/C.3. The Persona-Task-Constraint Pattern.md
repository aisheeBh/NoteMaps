# C.3. The Persona-Task-Constraint Pattern

A university's research office receives a draft ethics application from a postgraduate student and wants a first reading before a committee meets. The student asks an AI model to "review this application". The reply praises the writing, says the methods look sound and mentions nothing about consent for interviews with patients, which is the point the committee will challenge. The request had no perspective, no clear task and no limits on what the review should cover. The model answered a general question, and the answer looked like a review.

The persona-task-constraint pattern sets out three parts that make the request specific: who the output should be written from, what exactly must be done, and the limits within which it must be done.

> **Definition — Persona-task-constraint pattern:** a prompt structure in which a persona sets the perspective, audience and register of the output, a task states the action and its purpose, and a separate set of constraints bounds the scope, evidence, conduct and style of the response, so that the output is shaped by a defined viewpoint and kept within agreed limits.

**Why it matters**

- A reviewer's usefulness depends on whose point of view they take. A reviewer who thinks like a committee member asks different questions from one who thinks like a copy editor.
- A task stated as "review" is open to many readings. A task stated as "list every point at which the application does not describe how participants give consent" can be checked.
- Constraints prevent the output from drifting into areas where it is weak, unsupported or inappropriate, such as giving a legal opinion or inventing a regulation.
- The pattern makes role-based prompting explicit. It is a common habit, and it is useful only when its effects and limits are understood.

---

## The Three Parts

### Persona

The persona sets a perspective. It describes the kind of reader the output is written for and the lens through which the material is read.

- **Role** — the position the writer takes, such as a committee member, a copy editor, a customer or a risk manager.
- **Audience** — the people who will read the result and what they already know.
- **Register** — the formality, reading level and tone the output should adopt.
- **Stance** — whether the writer is sympathetic, sceptical, cautious or constructive.

A persona describes a reader. It is not a claim about the model's expertise, and it does not add knowledge the model does not have.

> **Key point:** a persona reliably shapes **register and perspective**; it has not been shown to reliably improve factual accuracy. The persona should be chosen for how the output reads and whom it serves, not for an expected gain in correctness.

### Task

The task states the action on the material. It is the same idea as the instruction in the other blocks, but here it is tied directly to the persona's perspective.

- **Action** — review, compare, summarise, identify, draft or challenge.
- **Object** — the specific material, passage or question.
- **Purpose** — the decision the output informs, which tells the writer which points matter most.
- **Coverage** — the set of items the task must address, such as each section of an application or each clause in a contract.

> **Remember:** a task that names its coverage is far easier to check than one that asks for a general view. "Check every section for the consent procedure" can be answered yes or no; "review the application" cannot.

### Constraints

Constraints bound the output. They are the limits within which the task must be done, and they are kept separate from the format, which governs shape.

- **Scope** — what is in and out of the review.
  - *e.g.* "review the methods and ethics sections only; do not comment on the literature review".
- **Evidence** — what the output may rely on.
  - *e.g.* "base each point on a sentence in the application; say when a point is absent rather than inferring it".
- **Conduct** — what the output must not do.
  - *e.g.* "do not give a legal opinion; do not state that a procedure is compliant with a regulation".
- **Uncertainty** — how to express doubt.
  - *e.g.* "mark any point as unclear where the wording could support two readings".
- **Style** — language rules that do not belong to the format, such as avoiding jargon the committee does not use.

> **Watch out:** constraints must be **testable**. "Be thorough" is not a constraint; "list every missing consent detail, even if minor" is.

---

## Three Elements in One Prompt

Each element answers a different question, and the table below shows how the same request reads when each element is weak or strong.

| Element | Question it answers | Strong version | Weak version |
|---|---|---|---|
| Persona | From whose view is this read? | A committee member who must decide whether the study is safe for participants | "Be an expert" |
| Task | What exactly must be done? | Find every point at which consent for interviews is not described | "Review this" |
| Constraints | Within what limits? | Use only the application text; no legal opinion; mark unclear points | "Be accurate and thorough" |

**Figure 1.** How the three parts combine into one request, and what each contributes to the output.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    P["PERSONA<br/>perspective, audience, register"]
    T["TASK<br/>action, object, purpose, coverage"]
    C["CONSTRAINTS<br/>scope, evidence, conduct, uncertainty"]
    M["Model response<br/>read from the persona's view"]
    R{"Is every item covered<br/>within the limits?"}
    A["Accept for review"]
    X["Revise the constraint<br/>that was breached or missing"]

    P --> M
    T ==> M
    C --> M
    M ==> R
    R -- "yes" --> A
    R -- "no" --> X
    X -. "back to the prompt" .-> C

    class P key
    class T core
    class C accent
    class M detail
    class R key
    class A good
    class X detail
```

---

## The Persona as a Lens

A persona changes what the model attends to and how it phrases its judgement. It is most useful where the output must read as coming from a particular position.

**Figure 2.** The persona as a lens that frames the task, with constraints as the boundary around both.

![Figure 2. The persona as a lens that frames the task, with constraints as the boundary around both](fig-C3-persona-lens.svg)

### What a persona does well

- **Register** — a persona for a non-specialist reader tends to produce shorter sentences and fewer technical terms.
- **Priorities** — a persona for a funder foregrounds value for money and deliverables; a persona for a participant foregrounds burden and safety.
- **Perspective** — a persona for a sceptical committee member encourages the output to ask what is missing, not only what is present.

### What a persona does not do

- **It does not supply knowledge.** A persona of "an ethics committee chair" does not give the model the institution's policies.
- **It does not reliably improve accuracy.** A study of personas placed in system prompts found that they did not reliably improve performance on factual questions.

**Study card — Zheng and colleagues (2024), "When 'A Helpful Assistant' Is Not Really Helpful" (Findings of EMNLP 2024)**

- **Design:** the researchers placed a large set of personas, 162 roles across several kinds of relationship and expertise, into system prompts and tested their effect on factual questions across several model families.
- **Finding:** personas did not reliably improve accuracy compared with no persona. The effect of a given persona looked largely random. When the best persona for each question was chosen in hindsight, accuracy rose, but predicting the best persona in advance was hard and often no better than chance.
- **Significance:** a persona is an untested variable. For a given task, its effect has to be measured rather than assumed.

> **In practice:** when a persona is used for a task where accuracy matters, the professional runs the same inputs with and without the persona and compares the results against the criteria. If the persona changes only the tone, it is serving its purpose; if it changes the answers, the change must be checked.

---

## Constraints in Detail

Constraints are the most neglected part of most prompts, and the most useful when they are written well.

**Figure 3.** A test that separates the persona's effect on tone from any effect on the answer.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S["Same inputs, same task,<br/>same constraints"]
    A["Run A with persona"]
    B["Run B without persona"]
    CMP["Compare against<br/>the agreed criteria"]
    Q1{"Only tone differs?"}
    K1["Keep persona<br/>for register"]
    Q2{"Answers differ?"}
    K2["Check each difference<br/>against the source"]
    K3["Drop the persona<br/>for this task"]

    S ==> A
    S ==> B
    A ==> CMP
    B ==> CMP
    CMP ==> Q1
    Q1 -- "yes" --> K1
    Q1 -- "no" --> Q2
    Q2 -- "yes" --> K2
    Q2 -- "no" --> K3

    class S core
    class A,B detail
    class CMP key
    class Q1,Q2 key
    class K1 good
    class K2 caution
    class K3 detail
```

### Types of constraint

Constraints fall into a few families, each guarding against a different failure. The figure below shows where they sit around the task.

**Figure 4.** Four families of constraint, each guarding against a different kind of failure.

![Figure 4. Four families of constraint, each guarding against a different kind of failure](fig-C3-constraint-types.svg)

- **Scope constraints** prevent the output from wandering into adjacent questions. Without them, a review of one section tends to comment on every section.
- **Evidence constraints** tie each claim to the source. They also require the output to say when the source is silent.
- **Conduct constraints** prevent the output from taking a position it has no standing to take, such as a legal conclusion or a clinical recommendation.
- **Uncertainty constraints** tell the model how to report doubt. Without them, a model tends to give confident phrasing to uncertain points.

### Writing constraints that can be tested

- **Name the item.** "Every point about consent" is testable; "all relevant points" is not.
- **Name the boundary.** "Only the methods and ethics sections" is testable; "focus on the important parts" is not.
- **Name the response to uncertainty.** "Write NOT STATED where the source is silent" can be checked on every output.
- **Keep the number small.** A short list of strong constraints is easier to check than a long one, and every added constraint increases the chance that two of them will conflict.

### Conflicts between constraints

- A requirement to cover every point conflicts with a limit of two hundred words, unless the trade-off is stated and the priority is named.
- A persona of a sceptical reader conflicts with a style constraint to be encouraging, unless the constraint specifies that scepticism is expressed as questions.
- An evidence constraint that forbids inference conflicts with a task that asks for implied risks. The task should say whether implied risks count.

**Figure 5.** The cycle for revising a constraint set after a review has found a breach or a gap.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    G["Output reviewed<br/>against the constraints"]
    B["Breach found<br/>an unsupported claim or out-of-scope comment"]
    M["Gap found<br/>an item not covered"]
    R["Rewrite one constraint<br/>with a testable boundary"]
    T["Re-run the same inputs"]
    D{"Breach or gap<br/>gone?"}
    OK["Constraint set kept"]

    G ==> B
    G ==> M
    B ==> R
    M ==> R
    R ==> T ==> D
    D -- "no" --> R
    D -- "yes" --> OK

    class G core
    class B caution
    class M caution
    class R key
    class T detail
    class D key
    class OK good
```

> **Watch out:** a constraint that the model cannot check, such as "only use information you know to be true", gives an appearance of control without any actual control. Constraints work by directing attention to the source and to the stated limits, not by changing what the model knows.

---

## Worked Example (illustrative): Reviewing an Ethics Application

- **Situation:** a research office wants a first reading of a draft application before a committee meets, to identify gaps that would delay approval.
- **Persona:** an experienced committee member who reads applications for a panel that includes lay members and clinicians.
- **Task:** identify every point at which the application does not describe how participants give consent, how they can withdraw, or how their data will be stored.
- **Constraints:**
  1. Use only the text of the application; write NOT STATED where a point is absent.
  2. Review the methods and participant sections only.
  3. Do not give a legal or regulatory opinion.
  4. Mark as UNCLEAR any sentence that could be read in two ways.
- **Result:** the output lists four missing points, each with a quotation or the words NOT STATED, and two unclear sentences. It does not comment on the literature review, which was out of scope.
- **Conclusion:** the persona set the reader's concern for participants; the task named what to find; the constraints kept the output checkable. The committee member then verified each point against the document, as the pattern requires.

> **Watch out:** the output here is only as reliable as the reviewer's check of it. A list of four missing points is a starting point, and an absent point may be present in an appendix the model was not given.

---

## Case Study (illustrative): A Vendor-Review Prompt at a Public Body

- **Situation:** a public body's procurement team reviewed responses to tenders. Reviewers had different standards, and one reviewer's summaries were routinely more favourable than another's.
- **Problem:** the review prompt was a general request to "assess the bid", and each reviewer used a different unstated perspective.
- **Actions:**
  1. The team wrote a fixed persona for each review type, describing the reader on the evaluation panel and what that reader needed.
  2. The task was rewritten to name the evaluation criteria and the required coverage of each.
  3. Constraints were added: evidence from the bid only, a required NOT EVIDENCED marker, and no commentary on the price beyond the stated figures.
  4. Before adoption, the team ran three past bids through the prompt with and without the persona and compared the differences.
- **Result (illustrative):** the persona changed the tone and priorities of the summaries but not the set of evidenced points, which the test showed was the same with and without it. The NOT EVIDENCED marker exposed several bids whose claims had no support in the submission.
- **Side effects:** reviewers initially found the strict evidence rule slow, and the team agreed to review the NOT EVIDENCED lines as a separate step.
- **Lesson:** the persona was kept for the reader's perspective, while accuracy depended on the evidence rule and on the human review that followed it.

---

## Open Questions

- **When does a persona help enough to justify its cost in review time?**
  - The study of personas suggests that the effect is task-dependent and often small, so measurement on each task type is the only reliable guide.
- **Can constraints be made reliable for long documents?**
  - Constraints that refer to specific passages are easier to follow in short inputs; how they perform in very long material is less well understood.
- **Should the persona be disclosed to the people who read the output?**
  - Practice varies, and the answer depends on whether readers might mistake a simulated perspective for a real one.

---

## Summary

- The **persona-task-constraint pattern** separates a request into a perspective, a task and a set of limits.
- The **persona** shapes register, audience and priorities. It has not been shown to reliably improve factual accuracy, so its effect must be tested.
- The **task** names the action, object, purpose and coverage, which makes the output checkable.
- The **constraints** bound scope, evidence, conduct and uncertainty, and each should be testable.
- Constraints that conflict must be resolved in the prompt, and a long list of weak constraints is less useful than a short list of strong ones.
- A with-and-without comparison separates a persona's effect on tone from any effect on the answer.

---

## Self-Check

1. Describe the three parts of the pattern and state the question each one answers.
2. Explain the difference between a persona and a claim of expertise, and say which one the pattern uses.
3. A colleague writes "Be an expert and review this carefully." Identify what is missing and rewrite the request using the three parts.
4. What does the study of personas suggest about using a persona to improve factual accuracy?
5. Explain why a constraint such as "write NOT STATED where the source is silent" is more useful than "be accurate".
6. Name four families of constraint and give an example of each.
7. A persona of a sceptical committee member conflicts with a constraint to be encouraging. Explain how you would resolve the conflict.
8. Describe how you would test whether a persona changes the answers as well as the tone.
9. Why is a persona that is described as a senior specialist potentially misleading?
10. How does the constraint block differ from the format block of the instruction-context-format pattern?
11. An output reports a missing consent procedure that was present in an appendix the model did not receive. What does this show about the limits of constraints?
12. Explain why the task should name the coverage, and give an example of coverage that makes a review checkable.

### Answer Key

1. The persona sets the perspective, audience and register from which the output is written. The task states the action, object, purpose and coverage. The constraints bound the scope, the evidence, the conduct and the handling of uncertainty.
2. A persona is a description of a reader or viewpoint; a claim of expertise asserts that the model knows more. The pattern uses the first. The second has not been shown to improve accuracy and can give false confidence.
3. The request lacks a clear reader, a named task and any limits. A better version might be: "Write as a committee member who must decide whether participants are safe. Identify every point at which the application does not describe consent. Use only the application text and write NOT STATED where it is silent."
4. The study suggests that personas did not reliably improve accuracy on factual questions, and that the effect of a persona looked largely random, so any use for accuracy should be measured.
5. "Be accurate" cannot be checked, whereas a marker for absent information can be seen on every output, and it tells the reviewer where the source is silent.
6. Scope (what is in and out), evidence (what the output may rely on), conduct (what it must not do) and uncertainty (how to express doubt). For example, scope: "methods only"; evidence: "quote the sentence used"; conduct: "no legal opinion"; uncertainty: "mark UNCLEAR".
7. Resolve the conflict by saying how scepticism is expressed, for example as questions rather than criticism, so that both the persona and the style rule can be followed.
8. Run the same inputs, task and constraints with and without the persona, and compare the answers against the agreed criteria. If the differences are only in tone, the persona is serving its purpose; if the set of supported points changes, check each difference against the source.
9. A senior specialist persona suggests authority that the model does not have. It may encourage readers to trust an output that has not been verified.
10. The format block governs the shape of the output, such as headings, order and length. The constraint block governs what the output may include and how it may reason about the material.
11. The constraint required evidence from the application, but the model had no access to the appendix. The constraint cannot give the model information it was never given, so the input completeness has to be checked separately.
12. Coverage names the items that must be addressed, so that a reviewer can tick off each one. For example, "every section headed Participants" gives a checkable scope, whereas "the important parts" does not.

---

## Glossary

| Term | Meaning |
|---|---|
| Constraint | A limit on scope, evidence, conduct or uncertainty within which a task must be done |
| Coverage | The set of items a task must address |
| Conduct constraint | A rule about what the output must not do or claim |
| Evidence constraint | A rule requiring each claim to be tied to the supplied source |
| Persona | A description of the perspective, audience and register from which an output is written |
| Register | The formality, reading level and tone of an output |
| Scope constraint | A rule defining what is in and out of the task |
| Uncertainty constraint | A rule for how doubt should be expressed |
