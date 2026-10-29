# D.4. Managing Long Context Windows

A legal team (illustrative) gives an assistant a due-diligence bundle of two hundred contracts and asks which ones contain a change-of-control clause. The model accepts the whole bundle without complaint. The answer comes back quickly, fluent and confident, and lists forty-one contracts.

A lawyer checks a sample and finds that several clauses that are plainly there were missed, while two contracts flagged as positive contain nothing of the kind. Nothing in the system reported an error. The window was large enough to hold the bundle, but holding it was not the same as using it. The team learns that a long context is a resource with a cost in reliability, not a free container.

> **Definition — Context window:** the maximum amount of text, measured in tokens, that a model can take in and produce in a single request. A long context window is one that allows very large inputs; using it well is a separate skill.

**Why it matters**

- The size of a window is a capacity, not a guarantee. A request that fits can still produce unreliable output.
- Long inputs cost more to process and take longer to answer. The cost is paid whether or not the extra material helps.
- Errors in long inputs are often silent. The output reads as complete, so the problem is discovered late, when a person checks a sample.
- Managing length is therefore a matter of accuracy, cost and accountability, not only of fitting material in.

---

## What a Window Is Made Of

A window is shared between several demands at once. Each of them competes for the same space.

- **Standing instructions** — the rules and background that apply throughout.
- **Conversation history** — earlier turns, if they are resent.
- **Attached material** — documents, data, search results and pasted text.
- **Working material** — intermediate notes, tool outputs and calculations.
- **Output space** — the room reserved for the answer. An output that is cut short is a common and avoidable failure.

> **Key point:** the usable size of a window for input is what remains after the output space and the standing instructions are reserved. A request that uses ninety-eight per cent of the window leaves almost nothing for the answer.

**Figure 1.** One window shared between its demands, with reserved space for the answer. Schematic proportions; not measured.

![Figure 1. One window shared between its demands, with reserved space for the answer](fig-D4-window-budget.svg)

---

## How Accuracy Changes with Length

### Length is not neutral

- Studies of language models have found that performance on tasks that require locating and using information can fall as the input grows, even when the task itself is unchanged.
- **Study card — Liu, Lin, Hewitt, Paranjape, Bevilacqua, Petroni and Liang (2023)**
  - Relevant information was placed at different positions in long inputs.
  - Reliability was often highest at the start or end of the input and lower in the middle, including in models built for long inputs.
  - The authors concluded that models do not robustly use information throughout long contexts.
- **Study card — Hong, Troynikov and Huber (2025), "Context Rot" technical report from Chroma**
  - Eighteen models were tested on deliberately simple tasks as input length increased.
  - Performance became less reliable as length grew, and the decline was faster when the needed information was less similar to the question.
  - The report's authors note that the difficulty of the questions was held roughly constant, so length alone affected performance.

> **Definition — Context rot:** a decline in the reliability with which a model uses information as the amount of input it must handle increases. The term was used in a 2025 technical report from Chroma.

**Figure 2.** A schematic of reliability falling as input length increases. Schematic; not plotted from a single dataset.

![Figure 2. A schematic of reliability falling as input length increases](fig-D4-length-decline.svg)

> **Watch out:** the decline is not a cliff at a fixed length. It depends on the task, on how easily the needed information can be distinguished from the rest, and on the model. A window that works for one task may fail for another of the same length.

### Anthropic's framing of context as a finite resource

- In a 2025 engineering article, Anthropic described context as a resource that must be treated as **finite, with diminishing marginal returns**.
- The article described context rot as a decline in the model's ability to recall information accurately as the window fills.
- The practical conclusion is that the aim is the material that gives the desired result, not the largest set that fits.

---

## Strategies for Long Inputs

### Reduce before you send

- **Select** only the parts that bear on the question. Use a clear rule for inclusion, not a general sense of "might be useful".
- **Remove** duplicates, boilerplate and superseded versions.
- **Shorten** material that is verbose without losing facts, such as repeated disclaimers in contracts.
- **Split** a very large task into several requests, each with its own bounded context. This trades coherence across parts for focus within each part, so each part must carry forward the conclusions that the next part needs.

### Place with care

- Put the material that matters most near the beginning or the end of the input, where the studies above found reliability to be higher.
- Keep instructions close to the material they govern, and repeat a short statement of the question after long material if the task is complex.
- Give each item a clear label, so that the model can locate it and refer to it.

> **Remember:** placing key material at the edges is a tendency in the evidence, not a guarantee. It is one reason to test the actual arrangement rather than assume it.

### Structure the input

- Use headings, numbered items and explicit delimiters so that the boundaries between documents are clear.
- Give each document an identifier, a date and a version, and ask for answers to cite the identifier.
- Avoid mixing a draft and a final version in the same undifferentiated block.

**Figure 3.** A decision flow for whether a large input should be sent whole, reduced or split.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S["Large input to send"]
    Q1{"Can most of it be<br/>removed without loss?"}
    Q2{"Does the task need every part<br/>at once to reach an answer?"}
    Q3{"Can each part be answered<br/>independently?"}
    RED["Reduce: select, remove<br/>duplicates, label"]
    WHOLE["Send whole, with<br/>placement and labels"]
    SPLIT["Split into bounded requests<br/>with a carried summary"]
    RET["Retrieve only the parts<br/>needed for each question"]

    S ==> Q1
    Q1 -- "yes" --> RED
    Q1 -- "no" --> Q2
    Q2 -- "yes" --> WHOLE
    Q2 -- "no" --> Q3
    Q3 -- "yes" --> SPLIT
    Q3 -- "no" --> RET

    class S core
    class Q1,Q2,Q3 key
    class RED,WHOLE good
    class SPLIT accent
    class RET caution
```

---

## Budgeting the Window

A budget makes the trade-offs explicit before a request is built.

1. **Reserve the output.** Decide how long the answer must be, and set that space aside.
2. **Fix the standing instructions.** Measure them, and keep them stable across requests.
3. **Allocate the material.** Divide the remaining space among the items, in order of importance.
4. **Set a ceiling below the limit.** Keep a margin, so that a slightly longer input or answer does not fail.
5. **Measure the outcome.** Check that the answers remain accurate at the chosen size, not only that the request fits.

**Figure 4.** The budgeting steps as a sequence, with the check that closes the loop.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    R["Reserve the output"]
    I["Fix standing<br/>instructions"]
    M["Allocate material<br/>by importance"]
    C["Set ceiling<br/>below the limit"]
    T["Measure accuracy<br/>at this size"]
    OK{"Accurate with<br/>margin to spare?"}
    G["Use this budget"]
    A["Reduce or split<br/>the material"]

    R ==> I ==> M ==> C ==> T ==> OK
    OK -- "yes" --> G
    OK -- "no" --> A
    A -.-> M

    class R,I,M,C key
    class T accent
    class OK key
    class G good
    class A caution
```

**Figure 5.** A diagnostic map of common symptoms of long-context failure, and where to look first.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    SYM["Symptom observed"]
    A["Answers miss items<br/>that are plainly present"]
    B["Answers cut off mid-sentence"]
    C["Answers blend two documents"]
    D["Answers slower or costlier<br/>than expected"]
    FA["Check placement and<br/>whether the item is labelled"]
    FB["Check the output reserve"]
    FC["Check labels and versions"]
    FD["Check selection and<br/>standing instructions"]

    SYM ==> A ==> FA
    SYM ==> B ==> FB
    SYM ==> C ==> FC
    SYM ==> D ==> FD

    class SYM core
    class A,B,C,D key
    class FA,FB,FC,FD good
```

> **Watch out:** a window that is filled to the limit gives no margin. Real inputs vary in length, so a budget that works for the average request will fail for the largest one.

---

## Worked Example (illustrative): Two Ways to Search a Bundle

- **Situation:** a bundle of 200 contracts (illustrative); the question is which contain a change-of-control clause.
- **Option A — send everything:**
  - the whole bundle, in arbitrary order, with a single instruction;
  - the output is fast and complete in form, but lawyers find misses and false positives on sampling;
  - nothing in the output indicates which contracts were actually examined in depth.
- **Option B — reduce and label:**
  1. the team first uses a register of contract identifiers and dates to confirm the bundle is complete;
  2. each contract is sent with its identifier, and the instruction asks for a yes or no answer with the exact clause quoted;
  3. contracts are processed in bounded batches, with a check that every identifier receives an answer;
  4. a sample of positive and negative answers is checked by a lawyer each week.
- **Result:** Option B requires more steps, but the team can say which contracts were examined and can measure errors in the sample.
- **Conclusion:** the window was never the constraint; the lack of a per-document answer and check was.

> **Watch out:** a batch approach can hide a missing answer. Always check that the output covers every input item, and treat a missing entry as a failure.

---

## Case Study (illustrative): A Support Assistant That Read Too Much

- **Situation:** a software company (illustrative) gave its support assistant the full product manual, the complete release history and the customer's entire ticket log for every question.
- **Problem:**
  - answers were often accurate in general but mixed up versions of features;
  - responses sometimes ended abruptly;
  - latency rose sharply for customers with long histories.
- **Diagnosis:**
  - the output reserve was not set, so long answers were cut short;
  - the release history had no version labels in the excerpts, so answers blended releases;
  - the ticket log included resolved issues that had nothing to do with the question.
- **Actions:**
  1. Set an explicit output reserve and a ceiling below the window limit.
  2. Labelled every excerpt with product version and date.
  3. Selected only the ticket entries from the last ninety days (illustrative) and those tagged with the same product area.
  4. Added a sample review of version-sensitive answers each month.
- **Result:** version-mixing errors fell in the monthly sample, and truncated answers became rare; latency for the longest histories fell (exact measures were not published in the team's review).
- **Side effects and caveats:**
  - the selection rule sometimes excluded older tickets that mattered, and an exception route was added;
  - the reviewers needed training to recognise version errors.
- **Lesson:** the team did not need a bigger window. It needed a budget, labels and a selection rule, all of which made long inputs usable.

---

## Open Questions

- **Where does reliability begin to fall for a given task?**
  - The studies show that it falls, but no general threshold is established, and it varies by task and model.
- **Can models be trained or prompted to attend evenly across long inputs?**
  - Several approaches have been proposed; their reliability in everyday professional use is not yet clear.
- **How should the cost of long inputs be weighed against the cost of errors?**
  - Organisations measure the first directly, the second only when a failure is discovered.

---

## Summary

- A **context window** is a capacity measured in tokens; a request that fits can still be used unreliably.
- The window is shared among instructions, history, attached material, working material and the **output reserve**.
- Studies by Liu and colleagues (2023) and by Chroma (2025) report that reliability falls with length, and that position and similarity to the question matter.
- Anthropic's 2025 framing treats context as **a finite resource with diminishing marginal returns**.
- Reduce, label and place material with care; split large tasks into bounded requests where the task allows.
- **Budget** the window: reserve the output, fix the standing instructions, allocate material, keep a margin and measure accuracy at the chosen size.
- Check that answers cover every input item; silent omission is the most common symptom.

---

## Self-Check

1. Define a context window and explain why a request that fits may still produce unreliable output.
2. List five demands that share one window.
3. Why is reserving space for the output a separate decision from choosing the input?
4. Describe the placement finding reported by Liu and colleagues and state its limits.
5. What did the 2025 Chroma report find about input length on simple tasks?
6. Explain "context rot" in your own words.
7. Give three ways to reduce a large input before sending it.
8. When would you split a large task into several requests, and what must be carried between them?
9. In the bundle example, why did the batch approach with a per-document answer check perform better?
10. What symptom suggests that the output reserve is too small?
11. A team sets its ceiling exactly at the window limit. What is the risk, and how would you fix it?
12. Why is "the output looks complete" a poor test of long-context reliability?
13. Name two symptoms that point to labelling problems rather than length problems.

### Answer Key

1. The window is the maximum amount of text the model can take in and produce in one request. Fitting is a capacity condition; reliability depends on how well the model uses the material, which the studies show falls with length.
2. Standing instructions, conversation history, attached material, working material and the output reserve.
3. The output needs its own space. If the input uses it all, the answer is cut short or not produced. The two decisions must be made together.
4. Relevant information placed at the start or end of a long input was used more reliably than information in the middle, in the reported tasks. The effect varied by task and model, so it is a tendency to test, not a rule.
5. Performance became less reliable as input length increased, even though the questions were simple and their difficulty was held roughly constant.
6. A decline in how reliably a model uses information as the amount of input it must handle grows.
7. Select only the relevant parts by a clear rule; remove duplicates and superseded versions; shorten verbose material without losing facts.
8. When the task can be answered in parts independently, or when the input is too large to be used reliably in one request. Carry forward the conclusions and open questions each part needs.
9. Each document received an explicit answer, and the output could be checked for coverage. Sending everything at once allowed silent omissions that looked like complete answers.
10. Answers that stop mid-sentence or end abruptly, especially for long requests.
11. Any input slightly longer than planned, or any longer answer, fails. Set a ceiling below the limit to leave a margin.
12. Silent omission and blending produce fluent, complete-looking output. Accuracy must be checked against a sample with known answers.
13. Answers that blend two versions of a document, or that cite the wrong section, usually point to missing labels or version markers rather than to length alone.

---

## Glossary

| Term | Meaning |
|---|---|
| Context rot | A decline in how reliably a model uses information as the amount of input increases. |
| Context window | The maximum amount of text, in tokens, a model can take in and produce in one request. |
| Finite resource | A resource with a limited supply that must be allocated with care. |
| Output reserve | Space in the window kept free for the model's answer. |
| Selection rule | An explicit criterion for including material in a request. |
| Window budget | A plan that allocates the window among its demands, with a margin below the limit. |
