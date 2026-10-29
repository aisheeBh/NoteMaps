# A.5. Zero-Shot Prompting for Beginners

A new team member types one sentence into an AI tool: "Summarise this client email in three bullet points for my manager, and flag any deadline." No example is given. The reply is a usable summary with the deadline flagged. The request is a zero-shot prompt: an instruction with no examples of the answer. It is the form most people use first, and for many everyday tasks it is the right form to use.

> **Definition — Zero-shot prompting:** asking a model to perform a task from an instruction alone, with no worked examples of the expected answer in the prompt.

> **Definition — Instruction:** the statement of the action to be performed, such as "classify", "translate" or "summarise", together with the object it applies to.

**Why it matters**

- A zero-shot prompt is the cheapest to write, the easiest to change and the quickest to run. Those advantages make it the sensible first attempt.
- Many routine tasks, such as rewriting a sentence in plainer English or converting a list into a table, are well covered by a clear instruction alone.
- Starting with zero-shot shows what a model does by default. That baseline is needed before anything is added.
- Its limits matter as much as its strengths. A zero-shot prompt that works on one input can fail on the next, and beginners often do not know which case they are in.

---

## What Zero-Shot Means in Practice

- The prompt contains the instruction and the material to work on. It contains no sample answers.
- The model relies on what it learned in training and on any further training that taught it to follow instructions.
- The term describes the number of examples, not the difficulty of the task. A zero-shot prompt can ask for something very demanding if the model is capable of it.

**Typical zero-shot tasks**

- **Rewriting** — "Rewrite this paragraph in plain English for a school leaver."
- **Classification** — "Label this review as positive, negative or mixed."
- **Extraction** — "List every date mentioned in this letter."
- **Conversion** — "Turn these meeting notes into a table with owner and due date."
- **Summarising** — "Summarise this report in five bullets for an executive."

> **Example:** "Label this review as positive, negative or mixed. Reply with one word only." is a complete zero-shot prompt. It has a clear action, a closed set of answers and an exit format.

---

## Why Plain Instructions Often Work

Early descriptions of large models emphasised examples in the prompt. Training on instructions, described below, strengthened the case for plain instructions.

**Study card — Wei and colleagues (2022), "Finetuned Language Models are Zero-Shot Learners" (ICLR 2022)**

- **Design:** a large pretrained model was further trained on more than sixty datasets, each rewritten as a natural-language instruction. It was then tested on task types it had not been trained on.
- **Finding:** the instruction-trained model performed better on unseen task types than the base model, and it outperformed zero-shot GPT-3 on most of the datasets evaluated.
- **Significance:** training on many instructions made plain zero-shot prompting far more dependable. A clear instruction is now often enough for a well-defined task.
- **Caveat:** the gains were not uniform across tasks, and a clear instruction does not guarantee correct content.

> **Key point:** zero-shot prompting works best when the task is one the model has been trained to recognise from its description.

---

## Writing a Zero-Shot Instruction, Step by Step

A beginner can write a dependable zero-shot instruction by working through five decisions.

1. **Choose the action.** Use a verb with a clear result: classify, extract, rewrite, compare, list.
2. **Name the object.** State exactly what the action applies to: "this email", "the table below", "each sentence".
3. **Define the success.** Say what a good result looks like, such as the number of items or the criteria to apply.
4. **Fix the form.** Say how the answer should be presented: one word, a table, five bullets, a single paragraph.
5. **Allow for silence.** Say what to write if the answer is not in the material, such as *not stated*.

> **Mnemonic — "ACODE":** Action, Object, Outcome defined, Output form, Exit for silence.

**Worked example (illustrative): sorting customer emails**

- **Situation:** a support lead wants each incoming email sorted into one of three queues.
- **First attempt:** "Sort this email." The model returned a sentence describing the email, not a queue.
- **Step 1, action:** "Classify this email."
- **Step 2, object:** "...the customer email below..."
- **Step 3, outcome:** "...into exactly one of three queues: billing, technical or account changes."
- **Step 4, form:** "Reply with the queue name only."
- **Step 5, exit:** "If the email fits none of the queues, reply *unclassified*."
- **Result:** the revised instruction produces one of four consistent answers on a set of test emails.

> **Watch out:** a beginner's first instruction often omits the form and the exit. The model then invents both, and the result varies from one email to the next.

---

## When Zero-Shot Works and When It Struggles

**Table 1.** Typical results from zero-shot prompting across kinds of task, and the reason for each.

| Kind of task | Typical result | Reason |
|---|---|---|
| Well-defined rewriting or summarising | Usually good | The action and the success are clear to a capable model |
| Classification with clear categories | Good, if the categories are defined | Definitions remove the guesswork |
| Classification with vague or overlapping categories | Inconsistent | The model chooses its own boundary between categories |
| Output in an unusual or house-specific format | Often wrong | The format was never shown |
| Tasks that follow an organisation's convention | Plausible but unreliable | The convention is absent from the prompt |
| Tasks that require a multi-step calculation | Unreliable without a method | The steps are not stated |

> **Key point:** when zero-shot output is inconsistent, the cause is usually an undefined term, an unshown format or a missing exit, not the model's ability.

**Figure 1.** A decision path for choosing zero-shot prompting before adding examples.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    T["A task to perform"]
    Q1{"Is the action clear<br/>and the result defined?"}
    Q2{"Are the categories or<br/>the format defined?"}
    Z["Write a zero-shot instruction"]
    EX["Add a few worked examples"]
    TEST["Test on a set of inputs"]
    OK["Keep the zero-shot prompt"]

    T ==> Q1
    Q1 -- "no" --> Z
    Z ==> Q2
    Q1 -- "yes" --> Q2
    Q2 -- "yes" --> TEST
    Q2 -- "no" --> EX
    EX ==> TEST
    TEST -- "consistent" --> OK
    TEST -. "inconsistent, revise" .-> Z

    class T core
    class Q1,Q2 key
    class Z detail
    class EX accent
    class TEST key
    class OK good
```

---

## Reasoning Without Examples

A zero-shot prompt can also ask for reasoning. Kojima and colleagues showed that a short cue can have that effect.

**Study card — Kojima and colleagues (2022), "Large Language Models are Zero-Shot Reasoners" (NeurIPS 2022)**

- **Design:** the phrase "Let's think step by step" was added to the question, with no worked examples. The results were compared with asking the same question directly.
- **Finding:** on several arithmetic and reasoning benchmarks, the added phrase produced substantial gains over the direct question.
- **Significance:** step-by-step reasoning could be elicited without task-specific examples, which made the method cheap to adopt.
- **Caveat:** the result depended on the model and the benchmark, and it did not remove errors. The reasoning shown may not describe what produced the answer.

**Figure 2.** The zero-shot reasoning cue, from question to checked answer.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    Q["Question with its material"]
    C["Add the cue<br/>Let's think step by step"]
    R["Model writes intermediate steps"]
    A["Final answer"]
    V["Check the steps and the answer<br/>against the material"]
    OK["Use only after checking"]
    NO["Do not treat fluent steps<br/>as proof"]

    Q ==> C ==> R ==> A ==> V
    V -- "matches the source" --> OK
    V -- "does not match" --> NO

    class Q core
    class C accent
    class R key
    class A detail
    class V key
    class OK good
    class NO caution
```

> **Watch out:** the cue does not turn a zero-shot prompt into a reliable calculator. Written steps can look orderly and still contain an error, so the answer must be checked independently.

---

## Scenario (illustrative): When Zero-Shot Is Enough

A research assistant needs a glossary from a set of definitions that are already written. The task is well defined: extract each term and its definition in a two-column table, keep the author's wording, and mark any term without a definition as *missing*. A single zero-shot prompt does this reliably, because the structure of the source is clear and the required output is simple. Adding examples would not improve the result and would add length.

**Figure 3.** Clarity of the instruction against consistency of the output (schematic).

![Figure 3. Clarity of the instruction against consistency of the output (schematic)](fig-A5-clarity-consistency.svg)

**Figure 4.** Two outputs from one zero-shot instruction before and after the instruction was made specific (illustrative).

![Figure 4. Two outputs from one zero-shot instruction before and after the instruction was made specific (illustrative)](fig-A5-before-after-outputs.svg)

**Case study (illustrative): a helpdesk's first AI pilot**

- **Situation:** a helpdesk of about twenty agents tried a zero-shot prompt to write replies to routine password-reset emails.
- **Problem:** the replies were polite but inconsistent. Some offered steps that did not match the company's procedure, and some promised a time for resolution that agents could not guarantee.
- **Diagnosis:**
  - the procedure was not in the prompt, so the model wrote a generic one;
  - the instruction did not forbid promises about timing;
  - the output format was free text, which varied in length.
- **Actions:**
  1. Pasted the current procedure into the prompt as material.
  2. Added the rule: do not give a time for resolution.
  3. Fixed the format: greeting, three numbered steps, one closing sentence.
  4. Tested the revised prompt on twenty past emails and recorded where it departed from the procedure.
- **Result (illustrative):** the revised replies followed the procedure in all twenty test cases, and the agents spent less time editing them.
- **Side effects / caveats:** the fixed format made replies feel more formal, and a few unusual emails still needed a human reply.
- **Lesson:** the zero-shot prompt worked once the procedure and the forbidden promise were written into it.

**Figure 5.** How the helpdesk instruction was revised, from the first draft to the tested version.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    D["First draft: reply to password-reset email"]
    P1["Add the current procedure as material"]
    P2["Forbid any promise of a resolution time"]
    P3["Fix the form: greeting, three steps, closing"]
    T["Test on twenty past emails"]
    F{"Every reply follows<br/>the procedure?"}
    OK["Release with the recorded test"]

    D ==> P1 ==> P2 ==> P3 ==> T ==> F
    F -- "no" --> P1
    F -- "yes" --> OK

    class D caution
    class P1,P2,P3 accent
    class T key
    class F key
    class OK good
```

---

## Writing Instructions for Consistent Classification

Classification is where zero-shot prompting most often produces inconsistent results, because the boundary between two categories is decided by wording rather than by the model's knowledge. The same five categories can be requested in three different ways, and the results differ in predictable ways.

- **Version A** — "Classify this message." The categories are unnamed, so the model invents labels, and the format varies from one message to the next.
- **Version B** — "Classify this message as billing, technical or account." The labels are fixed, but no boundaries are given, so a message about a failed payment caused by a service fault is split unpredictably between two categories.
- **Version C** — the exact category names, a one-line definition of each, a precedence rule for messages that fit two categories and a rule for messages that fit none.

> **Example:** a precedence rule such as "if a message mentions both a payment and a fault, choose technical, because a fault stops the service" removes an ambiguity that no rewording of the category list would remove by itself.

A classification instruction is built in five steps.

1. **Name each category exactly** as it must appear in the output, including capitalisation and punctuation.
2. **Define each category in one line**, saying what belongs and what does not.
3. **State a precedence rule** for messages that fit two categories, with the reason for the order.
4. **State the fallback** for a message that fits none, such as *unclassified*, and what a reviewer should do with it.
5. **Test on boundary messages**, not only typical ones, because boundary messages reveal where the instruction is unclear.

Asking for a short justification that quotes the phrase that decided the category helps reviewers. A justification that quotes nothing from the message is a warning sign that the model is guessing.

> **Watch out:** a category list that is correct on the page can still fail if the names differ from the expected output in spelling, case or punctuation. Check every output against the exact allowed values, mechanically if possible.

## Open Questions

- **How far does zero-shot performance extend to unfamiliar task types?**
  - Instruction training broadened what models can do without examples, but the boundary of that broadening is not well mapped for every domain.
- **Does a reasoning cue help reliably beyond the benchmarks studied?**
  - Results vary by model and task, and the faithfulness of the steps is not settled.
- **When should a beginner move from zero-shot to examples?**
  - There is no fixed threshold. The practical signal is inconsistency across test inputs, but the right point to switch is still a matter of judgement.

---

## Summary

- **Zero-shot prompting** gives an instruction with no examples. It is the cheapest and most common first attempt.
- Instruction training made plain instructions far more dependable for well-defined tasks.
- A dependable instruction names the **action**, the **object**, the **outcome**, the **output form** and an **exit for silence**.
- Zero-shot works well for clear rewriting, summarising and labelling with defined categories; it struggles with vague categories, unusual formats and unshown conventions.
- A cue such as "Let's think step by step" can elicit reasoning without examples, but the steps must be checked, not trusted.
- Inconsistent results usually point to an undefined term, an unshown format or a missing exit.
- Test a zero-shot prompt on several inputs before deciding it is reliable.

---

## Self-Check

1. Define zero-shot prompting. Does it mean the task is easy? Explain.
2. List the five decisions in writing a zero-shot instruction, and say which one beginners most often omit.
3. Give two tasks suited to zero-shot prompting and explain why each suits it.
4. What did Wei and colleagues (2022) show about training on instructions, and why does it matter for beginners?
5. Why does "Sort this email" produce unreliable results? Rewrite it so that the result is consistent.
6. In the worked example, which step was responsible for the invented format, and how was it fixed?
7. Explain why an undefined category boundary causes inconsistent classification.
8. What does the Kojima and colleagues (2022) cue do, and what is its main limitation?
9. A colleague says the reasoning steps prove the answer is right. Give two reasons the claim is not justified.
10. A beginner's zero-shot prompt works on five test emails and fails on the sixth. What should they do next, and why?
11. When would you choose to add examples rather than refine the instruction? Give one signal that would make you switch.
12. Describe how the helpdesk case study would have differed if the team had tested only one email before deploying.

### Answer Key

1. Zero-shot prompting gives an instruction with no examples. It does not mean the task is easy; a demanding task can be asked zero-shot if the model can perform it. The term describes the absence of examples.
2. Choose the action; name the object; define success; fix the form; allow for silence. Beginners most often omit the form and the exit for silence.
3. Rewriting a sentence in plainer English and listing dates in a letter are both well defined, with clear actions, objects and outputs, so the model can recognise the task from the instruction.
4. Training on many instructions made a model perform better on task types it had not been trained on, and it outperformed zero-shot GPT-3 on most of the datasets evaluated. It matters because a clear instruction is now often enough for a well-defined task without examples.
5. The instruction names no action beyond "sort", no categories and no output form, so the model invents them. A consistent version names the categories, the output form and the exit for unclassified emails.
6. The output format was invented because it was not stated. The fix was to specify the reply form, such as "reply with the queue name only".
7. Where the boundary between two categories is undefined, the model chooses a boundary for each input, so similar inputs can be placed differently.
8. The cue asks for intermediate steps before the answer. Its main limitation is that the steps may not describe what produced the answer, and they can contain errors.
9. First, fluent steps are text and can contain errors. Second, the steps may not reflect the process that generated the answer, so they are not proof.
10. Test more inputs and record which fail. Then identify the cause of each failure, usually an undefined term, an unshown format or a missing exit, and revise one part at a time.
11. Add examples when the output pattern is hard to describe in words, or when the instruction and its refinements still give inconsistent results. A signal to switch is repeated disagreement on the same kind of input after the instruction has been made specific.
12. A single test would not reveal inconsistent procedural steps or the forbidden promise about timing. Testing on several past emails is what exposed both problems, so the difference would likely have been an unreliable deployment.

---

## Glossary

| Term | Meaning |
|---|---|
| Exit for silence | An instruction telling the model what to write when the material does not support an answer. |
| Instruction | The statement of an action and the object it applies to. |
| Output form | The shape an answer must take, such as one word, a table or bullets. |
| Reasoning cue | A phrase such as "Let's think step by step" that asks the model to show intermediate steps. |
| Zero-shot prompting | Asking for a task from an instruction alone, with no worked examples. |
