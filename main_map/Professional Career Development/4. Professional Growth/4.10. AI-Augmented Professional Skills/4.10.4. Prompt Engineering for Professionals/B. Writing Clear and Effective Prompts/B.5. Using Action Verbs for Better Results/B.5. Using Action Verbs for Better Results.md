# B.5. Using Action Verbs for Better Results

A procurement analyst types "look at this supplier contract" into an AI tool and receives a fluent paragraph about payment terms. The termination clause she needed is missing. The tool did what the words allowed: it looked at the contract and described what it found. Changing one verb, to "list every termination condition with its clause number", turns the same request into an output she can check in a minute.

> **Definition — Checkable verb:** a verb that names a specific operation on the material, so that a reader can tell whether the output performed that operation and whether it was done properly.

**Why it matters**

- The verb is the operation word of an instruction. It decides what the model is asked to do, before the object, the output format or any constraint is considered.
- A vague verb does not stop the model from answering. It leaves the model to decide what the task is, and it will decide without telling you.
- A fluent answer to a vague request looks like success, so the gap is easy to miss unless the verb itself promised something that can be checked.
- Most rework in prompting is caused by a small number of verbs that were never defined. Choosing the verb carefully costs seconds and removes a large share of that rework.

---

## The Verb as the Core of an Instruction

### What the verb does

- A verb tells the model which **operation** to perform on the material: find, sort, rewrite, count or compare.
- The verb sets the **scope** of the work. "Find" implies a search with a bounded result. "Improve" implies an open-ended revision with no fixed end.
- The verb also implies an **output shape**. A list is the natural result of "list"; a rewritten text is the natural result of "rewrite". When the verb and the output disagree, the output is usually the part that fails.

### Why vague verbs cause trouble for models

- A person given a vague instruction would ask a question: "improve in what way?" A model generally does not ask. It resolves the ambiguity itself, usually toward the most generic reading of the request.
- The generic reading produces fluent, plausible text. Fluency fills the space that the missing definition should have occupied, so the omission is hidden.
- A model has no access to what the writer had in mind. Everything the writer meant by the verb must be carried by the words, or it is lost.

> **Key point:** a vague verb does not make the model do nothing. It makes the model decide what the task is, and the decision is made without reference to your purpose.

---

## Vague Verbs and What They Hide

### Verbs that name no operation

- **Inspection verbs** — "look at", "think about", "consider", "have a look".
  - They describe attention, not output. Nothing in the words says what should come back.
- **Evaluation verbs with no criterion** — "improve", "make better", "polish", "enhance".
  - They require a standard. Without one, the model chooses its own, often a generic one.
- **Handling verbs** — "deal with", "work on", "sort out", "take care of".
  - They can mean almost any operation, so they describe the problem rather than the task.
- **General study verbs** — "review", "analyse", "study".
  - These are not always vague. "Review" becomes checkable once the object and output are named: "review the contract's termination clauses and list each condition."

### The three decisions a vague verb leaves open

- **Which aspect** — accuracy, tone, length, structure, completeness or a combination.
- **What counts as done** — when the output is complete enough to stop.
- **What shape the output takes** — a list, a paragraph, a table, a revised text or a single judgement.

> **Watch out:** a vague verb can be made acceptable by defining it. "Improve this paragraph" is still vague, but "improve this paragraph by shortening it to 80 words, keeping every figure and replacing passive constructions with active ones" uses "improve" as a label for three listed operations, each of which can be checked.

### A worked contrast

- **Vague:** "Think about the risks in this project plan."
  - The model must decide which risks, how many, how serious, and whether to rank them.
- **Checkable:** "List up to five risks in this project plan. For each, give the plan's heading as the source and say which milestone it threatens."
  - The output is a bounded list, each item has a source, and a reader can see whether any item lacks one.

---

## Pairing a Verb With an Object and an Output

### The three-part instruction

A checkable instruction usually has three parts, read as one sentence.

- **Verb** — the operation: extract, classify, compare.
- **Object** — the material the operation acts on: the eligibility criteria, the twelve complaints, the two supplier bids.
- **Output** — the shape and content of the result: a numbered list with page references, one label per item, a table with one row per criterion.

> **Definition — Verb–object–output pairing:** the practice of stating an operation, the material it acts on and the form of the result together, so that each part can be checked against the others.

> **Remember:** if any of the three parts is missing, the model must supply it. The more it supplies, the less likely the output is to be what you need.

### A defined output for each operation

- **Extract** — a list of items, each with a location in the source.
  - *e.g.* "extract each eligibility criterion, with the part number where it appears".
- **Classify** — one label from a named set for each item.
  - *e.g.* "classify each invoice query as billing, delivery or account, and use no other label".
- **Rank** — an ordered list with the ranking criterion stated.
  - *e.g.* "rank the three bids by total cost over five years, lowest first".
- **Compare** — items set side by side across named attributes.
  - *e.g.* "compare the two proposals on cost, delivery date and named staff".
- **Count** — a number, followed by the items counted.
  - *e.g.* "count the clauses that mention a fixed penalty, and list their numbers".
- **Flag** — the items that meet a stated condition, each with the reason.
  - *e.g.* "flag any invoice above the approval threshold and give the threshold it exceeds".
- **Rewrite** — the revised text, with the scope of the change stated.
  - *e.g.* "rewrite the introduction for a reader new to the field, keeping the three findings unchanged".

**Table 1.** Vague instructions, what each leaves for the model to guess, and a checkable alternative.

| Vague instruction | What the model must guess | Checkable instruction |
|---|---|---|
| "Look at the meeting minutes" | Which items matter, in what form, and for whom | "List each action in the minutes with the owner's name and due date; write 'not stated' where either is missing" |
| "Improve this paragraph" | Which quality to improve and how far to change the text | "Shorten this paragraph to 80 words, keep every figure, and replace passive constructions with active ones" |
| "Think about the risks" | Which risks, how many, and how serious | "List up to five risks in the project plan, each with its source and the milestone it threatens" |
| "Consider the candidates" | Which criteria, and what the decision is for | "Compare the three candidates against the four criteria in the brief, one row per criterion" |
| "Make this email better" | Better for whom, and for which goal | "Rewrite this email for a supplier who has not met us, in under 120 words, with one request and one deadline" |

**Figure 1.** Turning a vague instruction into a checkable one.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    W["Weak instruction<br/>Look at this supplier contract"]
    Q1{"Does the verb name<br/>a specific operation?"}
    Q2{"Is the object named<br/>and bounded?"}
    Q3{"Is the output form<br/>defined?"}
    Q4{"Could a second reader<br/>check the result?"}
    R["Replace the verb<br/>with an operation"]
    F["Revise the weakest part<br/>and test again"]
    D["Checkable instruction"]

    W ==> Q1
    Q1 -- "no" --> R
    R ==> Q1
    Q1 -- "yes" --> Q2
    Q2 -- "no" --> F
    Q2 -- "yes" --> Q3
    Q3 -- "no" --> F
    Q3 -- "yes" --> Q4
    Q4 -- "no" --> F
    F -.-> Q2
    Q4 -- "yes" --> D

    class W caution
    class Q1,Q2,Q3,Q4 key
    class R,F accent
    class D good
```

### Why each part needs its own definition

- **The object needs boundaries.**
  - "The contract" is one document; "clauses 9 to 14 of the contract" is a bounded object.
- **The output needs a form.**
  - A list, a label set, a number or a revised text can each be inspected in a different way.
- **The three parts must agree.**
  - "Count" with an output that is a paragraph of discussion is a contradiction; the model will resolve it unpredictably.

> **Watch out:** a verb that names one operation but asks for an output of another kind, such as "list" followed by "explain why each item matters at length", is two tasks in one sentence. Each task needs its own verb and its own output.

---

## A Vocabulary of Checkable Operations

### Select verbs: extract, list, flag

- **Extract** takes items out of a source, keeping them as they were written.
  - The check is whether each item appears in the source and whether any item is missing.
- **List** produces a set of items without a judgement attached to each.
  - The check is completeness: compare the list with the source by hand or by a count.
- **Flag** marks items that meet a condition.
  - The check is precision and recall: did it flag what should be flagged, and nothing else?

### Sort verbs: classify, rank

- **Classify** assigns each item to one of a named set of categories.
  - The check is whether each label comes from the set and whether borderline items are handled consistently.
- **Rank** orders items by a criterion that the instruction states.
  - The check is whether the order follows the stated criterion when someone recomputes it.

### Relate verbs: compare

- **Compare** sets two or more items side by side on named attributes.
  - The check is whether every attribute is covered for every item, and whether the comparison is fair, that is, whether each item was assessed on the same terms.

### Transform verbs: rewrite, translate

- **Rewrite** changes the form of a text while keeping its content, or changes the content for a stated reader.
  - The check is in two parts: whether the content survived, and whether the change matches the stated reader or aim.
- **Translate** changes the language and keeps the meaning.
  - The check is whether terms of art, figures and names survive the translation unchanged, unless the instruction says otherwise.

### Measure verbs: count, test

- **Count** returns a number.
  - The check is to list the items that were counted, because a bare number cannot be inspected.
- **Test** asks whether a property holds.
  - The check is to name the property precisely and to say what result counts as passing.

**Table 2.** The verb families, the form of output each produces and how a reader checks it.

| Family | Typical verbs | Output the model produces | How a reader checks it |
|---|---|---|---|
| Select | extract, list, flag | A set of items, each traceable to the source | Compare the items with the source for presence and completeness |
| Sort | classify, rank | One label or position per item | Confirm each label or position against the stated rule |
| Relate | compare | Items set side by side on named attributes | Check that every attribute is covered for every item |
| Transform | rewrite, translate | A changed text | Check the content survived and the change matches the stated aim |
| Measure | count, test | A number or a yes or no result, with its items | Recount or retest the listed items |

**Figure 2.** The spectrum from vague verbs to checkable operations.

![Figure 2. The spectrum from vague verbs to checkable operations](fig-B5-verb-spectrum.svg)

### Choosing the family from the task

- Begin by describing what the task does to the material, in one plain phrase.
- Ask whether the task picks items out of the source, puts them in groups, orders them, sets them side by side, changes their wording, or counts or tests them.
- The first answer that fits gives the family, and the verb is chosen from that family.

**Figure 3.** The three parts of a checkable instruction, read as one sentence.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000

    V["Verb<br/>names the operation"]
    O["Object<br/>names the material"]
    S["Scope<br/>bounds the material"]
    F["Output<br/>defines the shape"]
    C["Check<br/>a reader can verify it"]

    V ==> O ==> S ==> F ==> C

    class V core
    class O,S key
    class F key
    class C good
```

**Figure 4.** Choosing a verb family by asking what the task does to the material.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000

    T["Describe in one phrase<br/>what the task does to the material"]
    Q1{"Does it pick items<br/>out of the source?"}
    Q2{"Does it put items<br/>into named groups?"}
    Q3{"Does it order items<br/>by a stated criterion?"}
    Q4{"Does it set two or more<br/>things side by side?"}
    Q5{"Does it change the<br/>wording or language?"}
    E["Select: extract, list or flag"]
    C1["Sort: classify"]
    C2["Sort: rank"]
    K["Relate: compare"]
    X["Transform: rewrite or translate"]
    N["Measure: count or test"]

    T ==> Q1
    Q1 -- "yes" --> E
    Q1 -- "no" --> Q2
    Q2 -- "yes" --> C1
    Q2 -- "no" --> Q3
    Q3 -- "yes" --> C2
    Q3 -- "no" --> Q4
    Q4 -- "yes" --> K
    Q4 -- "no" --> Q5
    Q5 -- "yes" --> X
    Q5 -- "no" --> N

    class T core
    class Q1,Q2,Q3,Q4,Q5 key
    class E,C1,C2,K,X,N detail
```

---

## How the Verb Sets the Scope of Work

### The same material under different verbs

- The verb decides how much work the model will do and how much it will leave out.
- The source does not change; the scope changes entirely with the verb.

**Figure 5.** One source document under three verbs, with the relative scope of each output.

![Figure 5. One source document under three verbs, with the relative scope of each output](fig-B5-verb-scope.svg)

### Case study (illustrative): one grant call, three requests

- **Situation:** an academic adviser at a university research office (illustrative) needs to brief three research teams on the same funder's call for proposals.
- **Problem:** the first attempt asked the tool to "summarise the call". The result was a readable overview that omitted the eligibility rule that excluded two of the teams.
- **Diagnosis:**
  - "Summarise" is an open-ended verb; the model chose which parts of the call were worth keeping.
  - The brief did not say which decisions the teams were making, so the summary optimised for general readability.
- **Actions:**
  1. Replaced the request with three verb-led instructions, one for each decision: "extract" the eligibility criteria with their part numbers; "flag" any criterion that requires a named partner; "list" the deadlines with the stage each one governs.
  2. Gave each output a fixed shape: a numbered list, each item carrying a part number.
  3. Checked each list against the call by hand for omissions, using the part numbers as the trail.
- **Result (illustrative):** the eligibility criterion that had been omitted appeared in the extracted list with its part number, and the two excluded teams were identified before they started drafting.
- **Side effects / caveats:** the three verbs needed three outputs, so the adviser spent longer on setup; a summary remained useful for a general audience, which needed a separate instruction.
- **Lesson:** the verb chose the scope of the work. A readable summary was the wrong instrument for a decision that depended on one exact clause.

### Compound verbs hide several tasks

- A verb pair such as "review and improve" asks for two operations, each with its own output.
- The model will often perform only one of them well, or blend them so that neither can be checked.
- The remedy is to name each operation and its output, or, where the operations are stages of a process, to ask for each stage in turn.

### Verbs that promise a check the model cannot make

- "Check the figures" is a request for a comparison, but it does not say against what.
- A check is only as good as the information it can access. A model asked to check against its own memory is making a claim, not performing a check.
- The corrected instruction names the source: "compare each figure in the summary with the table pasted below and list every figure that differs, with its row number".

> **Watch out:** a verb that sounds like verification ("verify", "validate", "confirm") needs a named reference. Without one, the output may read as verified while nothing was compared.

---

## Positive and Negative Instructions

### What a negative instruction asks the reader to do

- "Do not use jargon" asks the reader to represent the jargon in order to avoid it.
- The reader must hold the forbidden behaviour in mind, which is the opposite of what the writer wanted.
- A positive instruction names the behaviour to produce, so the reader has a target rather than a prohibition.

### What research on people shows

**Study card — Wegner, Schneider, Carter and White (1987), "Paradoxical Effects of Thought Suppression" (Journal of Personality and Social Psychology)**

- **Design:**
  - participants were told not to think of a white bear, and to ring a bell whenever the thought came to mind;
  - afterwards they were asked to think about the bear for five minutes, and were compared with a group that had been asked to think about it from the start.
- **Finding:**
  - participants who had tried to suppress the thought produced more thoughts of the bear in the later phase than the comparison group.
  - A second experiment added a specific distracting thought during suppression; those participants showed less later preoccupation with the bear.
- **Significance:** attempted suppression can raise the frequency of the thought it targets. The effect is called ironic process theory.
- **Caveat:** the result concerns human thought. It does not show how a language model processes an instruction, and it should not be transferred to models without evidence.

> **Definition — Ironic process:** the tendency for an attempt to suppress a thought to make that thought more frequent.

> **Watch out:** the white bear study is about human thought control. It is a reason to be cautious about negated wording, not evidence that models rebound in the same way.

### What research on language models shows

**Study card — Jang, Ye and Seo (2022), "Can Large Language Models Truly Understand Prompts? A Case Study with Negated Prompts" (arXiv 2022; published in 2023 in the proceedings of a workshop on transfer learning for natural language processing)**

- **Design:**
  - nine tasks were given in their original and negated forms;
  - the models tested ranged from 125 million to 175 billion parameters, including pretrained, instruction-tuned and few-shot prompted models.
- **Finding:**
  - models performed worse on negated prompts than on the original prompts;
  - the usual gain from larger models did not hold for negated prompts, and the authors reported an inverse scaling trend in that setting.
- **Significance:** a negated prompt may not be read as the writer intended, and making the model larger does not reliably fix this.
- **Caveat:** the models and tasks date from 2022. Newer models may behave differently, so the finding should be treated as a pattern to test in your own setting.

**Study card — Truong, Baldwin, Verspoor and Cohn (2023), "Language Models Are Not Naysayers: An Analysis of Language Models on Negation Benchmarks" (*SEM 2023)**

- **Design:** open autoregressive models, including GPT-neo, GPT-3 and InstructGPT, were tested on a range of negation benchmarks.
- **Finding:** the authors reported three weaknesses: insensitivity to whether negation is present, difficulty capturing what negation means, and failure to reason correctly under negation.
- **Significance:** negation is a documented weak point for generative models, not a quirk of one older system.
- **Caveat:** the benchmarks and models are from 2023; the pattern is the lasting part of the finding.

> **Remember:** keep a negation where a boundary must be stated for safety, legal or policy reasons, and always pair it with the permitted alternative.

### Rewriting a prohibition as an action

Most prohibitions can be rewritten in three steps.

1. **Name the wanted behaviour.** Ask what the output should do instead of what it should avoid.
2. **Name the permitted set.** Where a choice is restricted, list what is allowed.
3. **State the boundary only if it is essential.** Where a rule is a legal, safety or policy requirement, keep it, and say what to do in its place.

Examples:

- "Do not include personal data" becomes "Replace each name, contact detail and identifier with the word 'redacted'."
- "Do not be too technical" becomes "Explain each term in words a first-year student would know."
- "Never guess" becomes "Where a value is not in the source, write 'not stated'."
- "Do not use American spelling" becomes "Use British spelling throughout."

**Figure 6.** Rewriting a prohibition as a positive, testable instruction.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    P["Prohibition<br/>Do not use jargon"]
    Q{"What should the reader<br/>do instead?"}
    A["Name the wanted behaviour<br/>Explain each term in plain words"]
    B{"Is a boundary essential<br/>for safety, law or policy?"}
    S["State the permitted set<br/>Use only the agreed terms"]
    G["Positive instruction<br/>ready to test"]

    P ==> Q ==> A
    A --> B
    B -- "yes" --> S ==> G
    B -- "no" --> G

    class P caution
    class Q,B key
    class A,S accent
    class G good
```

---

## Worked Example (illustrative): From a Vague Brief to a Checkable Prompt

- **Starting brief:** "Look at the grant call and tell me what matters."
- **Step 1, choose the operation.** The task picks criteria out of the source, so the verb family is select, and the verb is "extract".
- **Step 2, name the object.** "The eligibility criteria in the part of the call headed 'Applicants'."
- **Step 3, define the output.** A numbered list, each item carrying the part number where it appears and the exact wording of the criterion.
- **Step 4, positive wording for gaps.** "Where the call does not state a criterion, write 'not stated' and do not infer one."
- **Step 5, make it checkable.** A reader can compare the list with the part of the call named in the instruction, count the items and confirm each part number.

The result reads: "Extract each eligibility criterion from the part of the call headed 'Applicants'. Give each as a numbered item with its part number and exact wording. Where a criterion is not stated, write 'not stated'."

> **Example:** the final instruction contains one verb, one object, one output and one positive rule for gaps. Every element can be checked against the source.

> **Watch out:** the two most common errors are a verb that names no operation and an output that is not defined. Fixing the verb alone often leaves the output free to drift.

---

## Common Errors and What They Cause

- **Verb without object** — "analyse this" leaves the model to choose the material and the purpose.
- **Object without verb** — "the grant call" tells the model what to attend to but not what to do.
- **Verb without output** — "compare the two bids" leaves the form of the comparison open, so the result cannot be checked row by row.
- **Verb contradicting output** — "summarise in one sentence every risk in full detail" asks for two incompatible results.
- **Negation without alternative** — "do not mention prices" tells the model what to avoid but not what to include in its place.

> **Key point:** each error has a fix that names the missing part. The verb is usually the first place to look, but the object and output are often the reason an apparently correct verb still fails.

---

## Open Questions

- **Do verb effects hold across models and versions?**
  - Verb choice is widely recommended in practice, but the size and direction of its effect on different models are not well mapped.
- **Does ironic rebound occur in language-model outputs?**
  - The human finding concerns thought control in people. Whether a similar rebound appears in model outputs is not established. The negation findings are about difficulty in following, which is a different claim.
- **How much does negation cost in real tasks?**
  - Studies have tested negation on benchmark tasks. How much it affects the everyday tasks of professionals, such as drafting or reviewing, is less clear.
- **How should verb clarity be measured?**
  - Spot checks are practical, but a repeatable measure of whether an instruction is checkable is still a matter of professional judgement.

---

## Summary

- A **checkable verb** names a specific operation, so a reader can tell whether the output did it.
- **Vague verbs** such as "look at", "think about", "consider" and "make better" leave the task, the criterion and the output shape for the model to decide.
- Pair each verb with an **object** and an **output** form; a missing part is one the model must supply.
- Verb families — **select**, **sort**, **relate**, **transform** and **measure** — each produce a different kind of output and call for a different check.
- The verb sets the **scope** of the work: the same source yields very different outputs under "extract", "summarise" and "rewrite".
- **Compound verbs** and verbs that promise a check the model cannot make hide tasks and produce claims rather than checks.
- Research on people shows that suppression can make a thought more frequent; research on language models shows that negated prompts are harder for models to follow.
- Rewrite a prohibition as a **positive instruction**, and keep a negation only where a boundary is essential, paired with the permitted alternative.

---

## Self-Check

1. What is the difference between a verb that names an operation and one that describes an attitude? Give one example of each.
2. Why does a vague verb tend to produce a fluent answer rather than an obvious failure?
3. Rewrite "Improve this report" as a checkable instruction with a stated criterion and output.
4. Name the three parts of a checkable instruction and explain what goes wrong when one is missing.
5. For each of the verbs "extract", "classify", "rank" and "count", state the form of output you would expect and how a reader would check it.
6. Why does "review and improve" count as two tasks, and what is the remedy?
7. A team writes "verify the figures" and the output reads as confirmed. What is missing from the instruction, and how would you correct it?
8. Describe the Wegner and colleagues (1987) experiment and explain why its finding is about human thought rather than model behaviour.
9. What did Jang, Ye and Seo (2022) report about negated prompts, and what caveat applies to applying that finding to current models?
10. Rewrite "Do not use technical language" as a positive instruction.
11. Under what circumstances should a negation be kept in an instruction, and what should accompany it?
12. A colleague says that "consider" and "think about" are harmless because they are polite. Explain why they are still problematic.
13. Given the same grant call, explain how changing the verb from "summarise" to "extract" changes the scope of work and the risk of omission.
14. Explain why a checkable verb is not sufficient on its own, and what else the instruction needs.

### Answer Key

1. A verb that names an operation specifies what is done to the material, such as "extract" or "rank". A verb that describes an attitude, such as "think about" or "be mindful of", names no operation and leaves the output undefined. Example: "rank the bids by cost" versus "be mindful of the bids".
2. A fluent answer is produced whenever the model can generate plausible text. The missing definition is filled by generic content, which reads as an answer. The omission is therefore hidden rather than visible as an error.
3. For example: "Shorten this report's summary to 150 words, keep every figure, and list each change you made as a numbered item." The criterion is the word limit and the retained figures; the output is the revised summary and a list of changes.
4. Verb (the operation), object (the material) and output (the shape of the result). A missing verb leaves the task unknown; a missing object leaves the material open; a missing output makes the result impossible to inspect row by row.
5. Extract: a list of items with source locations, checked against the source for presence and completeness. Classify: one label per item from a named set, checked against the rule. Rank: an ordered list, checked by recomputing the order from the stated criterion. Count: a number with the items counted, checked by recounting the items listed.
6. It names two operations, each with its own output, and the model may do one well or blend both. The remedy is to name each operation and its output, or to request each stage separately where the operations form a sequence.
7. The instruction names no reference. Correct it by stating the source to compare against and the output: "compare each figure in the summary with the table pasted below and list every figure that differs, with its row number."
8. Participants told not to think of a white bear and to ring a bell whenever it came to mind later produced more thoughts of the bear when asked to think about it, compared with a group that had thought about it from the start. The study concerns human thought control, so it does not show how a model processes an instruction.
9. Models performed worse on negated prompts; the usual gain from scale did not hold for negated prompts, and the authors reported an inverse scaling trend. The caveat is that the models and tasks are from 2022, so the pattern should be tested on current models rather than assumed.
10. For example: "Explain each technical term in words a first-year student would know, and give the term in brackets after the plain explanation."
11. A negation should be kept where a boundary is required for safety, legal or policy reasons. It should be accompanied by the permitted alternative, so that the reader knows what to produce instead.
12. Both verbs name attention rather than output, and nothing in them says what should come back. Politeness does not make an instruction checkable; the object and output must be named.
13. "Summarise" leaves the model to choose what to keep, so a criterion needed for a decision can be dropped. "Extract" with a named criterion limits the output to the listed items, each traceable to a part number, so omissions can be found by comparing the list with the source.
14. A checkable verb names the operation, but the object, the output form and any boundary or criterion are still needed. Without them the model still decides scope and shape, and the output may be correct in form yet wrong in content.

---

## Glossary

| Term | Meaning |
|---|---|
| Checkable verb | A verb that names an operation whose output a reader can inspect. |
| Compound verb | A pair or chain of verbs that asks for several operations in one instruction. |
| Ironic process | The tendency for an attempt to suppress a thought to make it more frequent. |
| Negated prompt | A prompt that states what should not happen rather than what should. |
| Negative instruction | An instruction phrased as a prohibition, such as "do not include". |
| Object | The material an instruction's verb acts on. |
| Output form | The shape of the result: a list, a label, a number, a table or a revised text. |
| Positive instruction | An instruction that names the behaviour to produce. |
| Scope | The extent of the work that an instruction asks for. |
| Select verb | A verb family covering extract, list and flag, which takes items from a source. |
| Vague verb | A verb that names no operation, such as "look at" or "consider". |
| Verb family | A group of verbs that produce the same kind of output and call for the same kind of check. |
| Verb–object–output pairing | Stating the operation, the material and the form of the result together. |
