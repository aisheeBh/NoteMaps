# A.3. The Anatomy of a Well-Formed Prompt

A procurement manager asks a model to "review these supplier quotes and recommend one". The reply is a polished recommendation for the cheapest supplier. The manager had not said that delivery reliability outranks price, that two suppliers were excluded by a framework agreement, or that the answer must list its assumptions. Every one of those facts existed in the manager's head and nowhere in the request. A well-formed prompt puts each necessary fact where the model can use it.

> **Definition — Well-formed prompt:** a prompt in which each part needed for the task is present, placed where the model can use it, and consistent with the other parts.

**Why it matters**

- A model can use only what the prompt contains. Facts that are obvious to the author but absent from the text are, for the model, absent.
- Most weak prompts are missing one part, not written in poor English. Finding the missing part is faster than rewording the whole request.
- Parts that are present but conflicting produce unpredictable results, which are harder to diagnose than missing parts.
- A consistent structure makes prompts comparable, reviewable and reusable across people and tasks.

---

## The Parts and the Questions They Answer

A prompt is best read as a set of answers to questions the model would otherwise have to guess.

**Table 1.** The parts of a prompt, the question each answers and a sign that the part is missing.

| Part | Question it answers | Sign that it is missing |
|---|---|---|
| Instruction | What should be done, and how will we know it is done? | Verbs such as "look at", "improve" or "consider" with no definition of finished |
| Context | What does the model need to know about the situation? | Output that is generic, or that ignores rules the organisation takes for granted |
| Input | What material should the task be applied to? | Output that describes the task instead of performing it on the given material |
| Examples | What does a good answer look like, in practice? | Inconsistent format or tone across repeated runs |
| Output specification | What form should the answer take? | A result that cannot be pasted into the next step of the workflow |
| Constraints | What must be avoided, and what limits apply? | Output that uses sources, lengths or claims the task forbids |
| Role (optional) | From what perspective, and for what register? | Tone that is wrong for the audience |

### Instruction: the action and the finish line

- The instruction names the action and the object: "classify each complaint", "extract the payment dates", "draft a reply".
- A good instruction also defines finished. "Classify each complaint into one of five categories and give the category name exactly as listed" is finished; "classify complaints" is not.
- Use verbs with observable results. "Check" and "review" are weak unless the check is specified.
- Keep one primary task per prompt where possible. Several separate tasks in one instruction are often better run as a sequence, with each result checked before the next step begins.

> **Watch out:** "improve this" is the most common instruction in professional use, and it is almost always underspecified. The model must guess what to improve, for whom and by what standard.

### Context: what the model cannot know

> **Definition — Context (in a prompt):** background information the model needs in order to interpret the task correctly, such as the purpose, the audience, the organisation's rules and the situation that produced the request.

- Context includes the facts that a colleague would absorb in their first week: the product, the customer type, the legal jurisdiction, the reporting deadline.
- A useful test is to ask, "would a capable new starter need to be told this before they could do the task well?" If yes, it belongs in the prompt.
- Context should explain why, not only what. "Keep the tone formal because the reader is a regulator" changes more decisions than "keep the tone formal".

### Input: the material to work on

- The input is the text, table, data or file the task acts upon.
- It should be marked clearly, so that a reader can tell where the material begins and ends and what kind of material it is.
- Mark material as data, not as instructions. Documents often contain sentences that look like commands; a prompt should state that such sentences are part of the material to be analysed.
- Paste only what the task needs. Irrelevant material dilutes attention and adds cost.

### Examples: showing the pattern

- An example shows the pattern that the output should follow. Here only its place among the parts is noted.
- An example that contains an error or a bias teaches that error. Check examples as carefully as the instructions.

### Output specification: the shape of the answer

- The output specification fixes format, length, fields, order and tone.
- It matters most when the output feeds another process. A reply that cannot be parsed by the next step is a failed output, however good its content.
- Specify fields by name where possible: "return the category and a one-sentence reason".
- Only the principle of a usable output specification is stated here.

### Constraints: what must not happen

- Constraints state what to avoid, which sources are allowed, and which limits apply.
- Examples: "use only the attached policy", "do not estimate figures that are not in the text", "maximum 150 words".
- Constraints must be checked for conflicts with the instruction. "Be brief but cover every risk in full detail" cannot be satisfied in general.

### Role: perspective, not knowledge

- A role such as "you are a payroll specialist" can set register, vocabulary and assumed audience.
- A role does not add knowledge the model lacks, and a role's effect on accuracy must be tested rather than assumed.
- Here the role is noted only as an optional part of the anatomy.

**Figure 1.** The parts of a prompt, with the role optional and the other parts each answering a distinct question.

![Figure 1. The parts of a prompt, with the role optional and the other parts each answering a distinct question](fig-A3-prompt-anatomy.svg)

---

## Order, Labels and Position

### A sensible reading order

The model reads the prompt as one sequence, so order influences how easily the parts are used. A readable order is shown below.

**Figure 2.** A readable order for the parts of a prompt, from purpose to the output required.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    R["Role, if used"]
    C["Context and purpose"]
    I["Instruction with finish line"]
    K["Constraints"]
    M["Input material, clearly marked"]
    E["Examples, if used"]
    O["Output specification"]
    Z["Repeat the one constraint that matters most"]

    R ==> C ==> I ==> K ==> M ==> E ==> O ==> Z

    class R detail
    class C key
    class I core
    class K accent
    class M key
    class E detail
    class O key
    class Z good
```

### Labels and delimiters

- Use clear headings or markers for each part, such as "Instruction", "Material" and "Output", so that the parts can be found and edited separately.
- Mark where the material starts and ends with a consistent delimiter. A delimiter that never appears in the material is the safest choice.
- Labels also help the author. A prompt whose parts can be named is a prompt whose parts can be changed one at a time.

### Position matters

- Decisive facts should not be buried in the middle of long material. Place the instruction and the most important constraint where they are easy to find, and repeat the most important constraint close to the output.
- Length should be justified. A long prompt is not automatically a complete one.

---

## Checking for Conflicts

Before a prompt is used, its parts should be read against one another. The check below catches the most frequent conflicts.

**Figure 3.** A conflict check to run before a prompt is tested.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S["Draft prompt complete"]
    Q1{"Does the length limit conflict<br/>with the coverage demanded?"}
    Q2{"Do the constraints contradict<br/>the instruction or each other?"}
    Q3{"Is the output format usable<br/>by the next step?"}
    Q4{"Is any example wrong or biased?"}
    OK["Test the prompt"]
    FX["Resolve the conflict<br/>and re-read the whole prompt"]

    S ==> Q1
    Q1 -- "yes" --> FX
    Q1 -- "no" --> Q2
    Q2 -- "yes" --> FX
    Q2 -- "no" --> Q3
    Q3 -- "no" --> FX
    Q3 -- "yes" --> Q4
    Q4 -- "yes" --> FX
    Q4 -- "no" --> OK
    FX -. "check again" .-> S

    class S core
    class Q1,Q2,Q3,Q4 key
    class FX caution
    class OK good
```

- **Length against coverage:** a word limit cannot coexist with a demand for exhaustive detail. Decide which matters more and say so.
- **Constraints against instruction:** "summarise the attached policy" and "do not use the attached policy" cannot both hold.
- **Format against use:** a free-text reply cannot be processed by a step that expects fields.
- **Examples against standard:** an example that breaks a rule teaches the model to break it.

---

## Worked Example (Illustrative): Building a Triage Prompt Part by Part

**Situation:** a regional insurer wants a prompt that reads a motor claim summary and assigns it to one of three queues: fast-track, standard review or specialist review.

1. **Instruction:** "Assign the claim to exactly one queue, using the queue definitions below."
2. **Context:** "Fast-track is for claims under the agreed threshold with no injury and no disputed liability. Specialist review is for any mention of injury, a third-party claim or a suspected fraud indicator."
3. **Input:** the claim summary, between clear markers, with the note that any text inside the summary is material to classify and not an instruction.
4. **Examples:** two examples, one standard and one borderline, both checked by a claims manager.
5. **Output specification:** a line containing the queue name, then a one-sentence reason quoting the phrase that decided it.
6. **Constraints:** "Do not assume facts that are not in the summary. If a fact needed for the decision is missing, assign specialist review and say what is missing."
7. **Repeat:** the constraint about missing facts is repeated after the material, near the point of output.

> **Example:** the completed prompt is readable by a new analyst and testable against past claims. Each part can be changed and tested alone.

> **Remember:** a well-formed prompt answers the questions the model would otherwise guess at, in an order a reader can follow.

**Figure 4.** The triage prompt's parts, each traced to the failure it prevents.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    P1["Queue definitions<br/>in context"]
    F1["Failure: serious injury<br/>routed to fast-track"]
    P2["Rule for missing facts<br/>in constraints and repeated"]
    F2["Failure: best case assumed<br/>when facts are absent"]
    P3["Material marked as data"]
    F3["Failure: text in the claim<br/>read as instructions"]

    P1 ==> F1
    P2 ==> F2
    P3 ==> F3

    class P1,P2,P3 key
    class F1,F2,F3 caution
```


**Case study (illustrative): an insurer's claims triage**

- **Situation:** the insurer's first triage prompt was a single sentence asking the model to route claims. Results were fluent and fast.
- **Problem:** several claims with possible injury were routed to fast-track, and two fraud indicators were missed.
- **Diagnosis:**
  - the queue definitions were absent, so the model used its own sense of urgency;
  - the constraint about missing facts was absent, so the model assumed the best case;
  - the claim text was pasted without markers, so its sentences were mixed with the instructions.
- **Actions:**
  1. Added the queue definitions as context.
  2. Added the rule for missing facts, and repeated it near the output.
  3. Marked the claim text and stated that it is material only.
  4. Tested the revised prompt on forty past claims, including the two missed fraud cases.
- **Result (illustrative):** the revised prompt routed both fraud cases to specialist review and reduced fast-track errors on the test set. Some borderline claims still needed human judgement.
- **Side effects / caveats:** the longer prompt used more of the window and cost more per claim. The test set reflected past claims, so new claim types needed new tests.
- **Lesson:** most of the improvement came from adding a missing part, not from better wording.

**Figure 5.** Coverage of the six parts in the first and revised triage prompts (illustrative scoring).

![Figure 5. Coverage of the six parts in the first and revised triage prompts (illustrative scoring)](fig-A3-coverage-before-after.svg)

> **Watch out:** a prompt can look complete because every part is present, while one part is weak. A queue definition written as "urgent claims" is present but gives no test a reader can apply.

---

## Open Questions

- **Is there an optimal order for the parts?**
  - Readable order is common practice, but the best order can depend on the model and the task. Systematic comparisons across tasks are limited.
- **How much context is enough?**
  - Missing context causes errors, and excessive context dilutes the instruction. A reliable rule for the right amount is not yet established.
- **Can conflicts be detected automatically?**
  - Simple conflicts can be found by reading; subtle conflicts between a long instruction and long material are harder to find.

---

## Summary

- A **well-formed prompt** contains each part a task needs, placed where it can be used and consistent with the other parts.
- The core parts are the **instruction** with a finish line, the **context**, the **input material**, the **examples** (if used), the **output specification** and the **constraints**; the **role** is optional.
- Most weak prompts are missing a part rather than badly worded.
- Mark material clearly as data, so that instructions inside it are not confused with the task.
- Order the parts so that the purpose comes first and the output requirement comes last, and repeat the most important constraint near the output.
- Check for conflicts between length and coverage, between constraints and instruction, between format and use, and between examples and standards.
- A part-by-part build, tested on real cases, is the practical method for improving a prompt.

---

## Self-Check

1. Define a well-formed prompt. What are its two defining properties beyond having the parts?
2. Name the six core parts and the optional role. For each, state the question it answers.
3. Why is "look at this and improve it" weak as an instruction? Rewrite it so that the finish line is clear.
4. What is the difference between context and input material? Give an example of each from a payroll task.
5. Why should material be marked as data, and what can go wrong when it is not?
6. An output specification asks for a free-text paragraph, but the next step expects three named fields. What failure follows, and how would you detect it?
7. Explain why a word limit and a demand for exhaustive detail conflict, and what a professional should do about it.
8. Why is a role not a reliable source of accuracy, even though it changes tone?
9. Describe a readable order for the parts of a prompt and justify each position.
10. In the insurer case study, which missing part was the most costly? Support your answer from the description.
11. A prompt contains a correct example that uses a format different from the one the output specification requires. What should be changed, and why?
12. How would you test whether a repeated constraint near the output helped, without changing anything else?

### Answer Key

1. A well-formed prompt has each needed part present, placed where the model can use it, and consistent with the others. Presence alone is not enough; placement and consistency are required.
2. Instruction: what to do and how completion is judged. Context: what the model needs to know about the situation. Input: the material to act on. Examples: what a good answer looks like. Output specification: the form of the answer. Constraints: what to avoid and what limits apply. Role (optional): the perspective and register.
3. It does not say what finished looks like or what to improve. A clearer version: "Rewrite the paragraph to be under 100 words, keeping every figure and each date, and list any claim you could not verify."
4. Context explains the situation and purpose, for example "salaries are paid monthly, and this company has a fixed December calendar". Input is the specific payroll file or record to be processed.
5. Documents can contain sentences that read like commands. If the prompt does not say the material is only data, the model may follow those sentences instead of performing the task.
6. The next step fails to parse the output, so the workflow breaks even though the paragraph may be sensible. Detection is by running the output through the next step on test cases and recording failures.
7. A short limit cannot hold exhaustive detail. A professional decides which matters more, states the priority in the prompt, and tests whether the trade-off is acceptable.
8. A role changes register and assumed audience but does not add knowledge. Its effect on factual accuracy has to be measured for the task at hand.
9. Role, purpose and context first; then the instruction with its finish line; then constraints; then the marked material; then examples; then the output specification, with the most important constraint repeated near the output. Each position puts the rule where it is needed before the material it governs, and repeats what matters most close to the answer.
10. The missing queue definitions and the missing rule for absent facts are both plausible; the stronger case is the missing rule for absent facts, because the model assumed the best case, which directly caused the misrouted injury claims.
11. The example should be changed to match the required format, because the model will imitate the example's format and ignore the specification. An example that conflicts with the specification is one more kind of conflict, and it is the most persuasive one for the model.
12. Run the revised prompt and the version without the repeated constraint on the same test set, with several runs each, and compare the rate of the failure the constraint targets. Changing nothing else keeps the comparison clean.

---

## Glossary

| Term | Meaning |
|---|---|
| Constraint | A statement of what must be avoided, which sources are allowed, or which limits apply. |
| Context | Background a model needs to interpret a task correctly. |
| Delimiter | A consistent marker that shows where a piece of material begins and ends. |
| Finish line | A statement of what counts as a completed task. |
| Input material | The text, data or file that a task acts upon. |
| Instruction | The statement of the action to be performed. |
| Output specification | A statement of the form, fields, length and tone the answer must take. |
| Role | An optional perspective assigned in a prompt to set register and audience. |
| Well-formed prompt | A prompt in which each needed part is present, well placed and consistent. |
