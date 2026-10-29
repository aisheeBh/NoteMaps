# D.1. Why Context Matters in Prompting

A procurement manager asks an AI assistant, "Is this supplier contract acceptable?" The answer she receives depends less on her wording than on what else sits in the same request: the contract itself, the company's approval policy, an email from last year in which the supplier broke a promise, and a system instruction that says the assistant works for the legal team.

Remove the policy and the answer may read as sensible but miss the company's real limits. Add a hundred pages of unrelated correspondence and the answer may fixate on a clause that does not matter. In both cases the words of the question were identical. The **context** changed, and so did the result.

> **Definition — Context (in prompting):** everything a model receives in a single request that it can draw on when producing its output, including instructions, the user's message, earlier turns, attached documents and tool results.

**Why it matters**

- A language model produces its output from the text it is given at the moment of generation. Anything not in that text is, for that request, unavailable to it.
- Most failures that look like "the model is not smart enough" are really failures of **what was in front of it**: a missing policy, an outdated figure, a contradictory instruction, or a relevant passage buried under irrelevant ones.
- Context is therefore a design decision. Whoever builds a prompt, a tool or a workflow decides what the model sees, and that decision shapes quality as much as the instruction itself.
- The same principle governs work that is much larger than a single question: drafting a policy from a body of rules, reviewing a codebase, or answering customer enquiries against a product catalogue.

---

## What the Model Actually Receives

### The layers of a request

A single request is usually assembled from several layers. Each layer has a different author, a different lifespan and a different claim on the model's attention.

- **Standing instructions** — the rules that govern the whole interaction, written by the builder of the application or by the person configuring it.
  - *e.g.* "Answer only from the supplied policy; say so when the policy is silent."
- **The current request** — what the user has typed for this turn.
  - *e.g.* "Can we accept a 60-day payment term from this supplier?"
- **Earlier turns** — the preceding messages of the conversation, if the application sends them again.
  - *e.g.* the user earlier said the deal is worth a large sum and the supplier is new to the company.
- **Attached material** — documents, data extracts, search results or database rows placed in the request.
  - *e.g.* the contract, the policy, a table of past payment terms.
- **Tool results** — output returned by a calculator, a search, or a system the model queried.
  - *e.g.* the supplier's credit rating retrieved from an internal system.
- **The model's own earlier output** — text generated before, now treated as input.
  - *e.g.* a draft summary the model produced an hour ago, which may contain an error that the next answer then repeats.

> **Key point:** the layers are not weighted by who wrote them. A pasted paragraph from an old email can carry as much apparent authority as a carefully written instruction, which is why context needs to be inspected, not just assembled.

**Figure 1.** How the layers of one request combine into the context the model uses.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000

    subgraph REQ["One request"]
        S["Standing instructions"]
        T["Earlier turns, if resent"]
        D["Attached material"]
        R["Tool results"]
        M["Model's own earlier output"]
        U["Current user message"]
    end
    C["Context the model uses<br/>for this output"]
    O["Output"]
    W["Pasted text with<br/>unclear authority"]

    S ==> C
    U ==> C
    T --> C
    D ==> C
    R --> C
    M -. "may carry<br/>earlier errors" .-> C
    W -.-> D
    C ==> O

    class C core
    class S,U key
    class D,R,T detail
    class M,W caution
    class O good
```

### Context is not memory

- **Within one request**, the model can use everything in its context at once.
- **Between requests**, the model holds nothing unless the application sends the material again. What feels like remembering is usually the application resending earlier text.
- The distinction matters for diagnosis: if the information was not in the request, the model could not have used it, however capable it is.

> **Watch out:** a model that answers correctly on Tuesday and wrongly on Wednesday is not necessarily "forgetting". The two requests may simply have carried different context.

---

## Relevance Is the Real Constraint

### More is not the same as better

- Adding material can help: it supplies facts the model lacks and narrows the range of plausible answers.
- Adding material can also hurt in three ways:
  - **dilution** — the useful part is a small fraction of what is supplied;
  - **distraction** — an irrelevant passage that resembles the question pulls the answer away from the right one;
  - **conflict** — two passages disagree and the model must choose, sometimes without saying so.
- The useful question is never "how much can I include?" but "which items would change this answer, and can the model find them?"

**Definition — Signal and noise (in context):** the part of the context that bears on the answer (signal) versus the part that does not but is still processed (noise).

> **Remember:** every item in the context competes with every other item for influence on the output. Relevance is a property of the item **in relation to the task**, not a property of the item alone.

**Figure 2.** A practical test for whether a piece of context belongs in a request.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    Q["Candidate item for<br/>the context"]
    A{"Would removing it<br/>change the answer?"}
    B{"Is it current and<br/>trustworthy?"}
    C{"Does it conflict with<br/>a stronger source?"}
    IN["Include it, and<br/>note its role"]
    OUT["Leave it out"]
    FIX["Correct or resolve<br/>before including"]

    Q ==> A
    A -- "no" --> OUT
    A -- "yes" --> B
    B -- "no" --> FIX
    B -- "yes" --> C
    C -- "yes" --> FIX
    C -- "no" --> IN

    class Q core
    class A,B,C key
    class IN good
    class OUT,FIX caution
```

### Position matters

**Study card — Liu, Lin, Hewitt, Paranjape, Bevilacqua, Petroni and Liang (2023; published in *Transactions of the Association for Computational Linguistics*, 2024)**

- **Title:** "Lost in the Middle: How Language Models Use Long Contexts".
- **Design:** models answered questions where the information needed was placed at different positions within a long input, including multi-document question answering and key-value retrieval tasks. The position of the relevant information was varied while the rest of the input was held in place.
- **Result:** performance was often highest when the relevant information sat at the beginning or end of the input and fell when it sat in the middle.
- **Scope:** the drop appeared even in models designed for long inputs.
- **Conclusion:** in the authors' words, current models do not robustly make use of information in long input contexts.

**Figure 3.** Where relevant information sits in a long input affects how reliably it is used. Schematic; not plotted from a single dataset.

![Figure 3. Where relevant information sits in a long input affects how reliably it is used](fig-D1-position-curve.svg)

> **Definition — Primacy and recency effects (in models):** a tendency to use content near the start or the end of a long input more reliably than content buried in its middle. The name borrows from human memory research.

> **Watch out:** the position effect is a tendency, not a law. Its strength depends on the task, the model and how the relevant item is worded. Designing around it is sensible; treating it as a fixed rule is not.

### Distractors and similar material

**Study card — Hong, Troynikov and Huber (2025), "Context Rot" technical report from Chroma**

- **Design:** eighteen language models were tested on deliberately simple tasks, including a repeated-words task and a conversational question-answering test, as the input length was increased.
- **Result:**
  - performance varied significantly as input length changed, even on these simple tasks;
  - performance became less reliable as input grew;
  - the decline was faster when the question was less similar to the piece of information that answers it;
  - in the repeated-words task, accuracy was highest when the unique word appeared early in the sequence, especially at greater lengths;
  - in a needle-in-a-haystack test, the position of the needle made no notable difference.
- **Interpretation:** the difficulty of the question was held roughly constant, so the decline cannot be blamed on harder questions appearing in longer inputs. The authors also note that real applications are usually more complicated than these tests.

> **Watch out:** the report's results depend on the task. Position made a clear difference in one test and no notable difference in another, which is itself the lesson: the effect of context is task-dependent and must be checked on the actual work.

---

## Working Model: How Context Shapes Output

### A simplified account

- A model generates text by repeatedly estimating what comes next, given everything in its context.
- Each piece of context shifts those estimates. Helpful, specific material shifts them towards the right content; irrelevant or conflicting material shifts them elsewhere.
- Processing a longer input requires more computation, and the model must allocate its attention across more material. Evidence from the studies above suggests that this allocation is not uniform.

> **Key point:** context does not inform the output in the way a reader's memory informs their answer. It conditions the output. The practical consequence is that the **selection, ordering and wording** of context are design choices with measurable effects.

### Four properties of good context

- **Relevant** — bears on the answer.
- **Sufficient** — contains the facts needed, not merely related ones.
- **Current** — reflects the state of the world the answer must describe.
- **Trustworthy** — comes from a source whose accuracy the builder can vouch for.

**Worked example (illustrative): a contract review assistant**

1. **Situation:** a legal team asks an assistant to flag clauses that breach the company's liability cap.
2. **Version A** — the whole contract, 80 pages, and no policy: the assistant flags several clauses that look risky but are within the cap, and misses one that exceeds it because the cap is defined in an annex it was not given.
3. **Version B** — the contract, the one-page liability policy and the annex defining the cap, with a plain instruction to compare each clause against the stated cap: the flags match the lawyers' review.
4. **Version C** — Version B plus three unrelated contracts for other suppliers: the flags return, with one spurious flag traced to a clause from a different contract.
5. **Conclusion:** the decisive input was the policy and the definition, not volume. Irrelevant contracts cost accuracy.

> **Watch out:** the errors in Version A look like the model's fault, but the root cause is that the context lacked the one fact that defined the test. Before blaming the model, check what it was given.

---

## Context Audits

A context audit is a deliberate check of what a request contains before it is trusted. It is a professional habit, not a technical trick.

**Figure 4.** Two requests with the same question but different context compositions. Schematic proportions; not measured.

![Figure 4. Two requests with the same question but different context compositions](fig-D1-context-composition.svg)

1. **List every layer** in the request, including those added automatically.
2. **Mark what the answer depends on.** For each item, ask whether removing it would change the answer.
3. **Find what is missing.** Ask what a competent human expert would need to see to answer the same question.
4. **Check conflicts.** Look for passages that disagree, and decide in advance which source takes precedence.
5. **Check freshness.** Confirm that dates, prices and rules in the context are current.
6. **Test the output against the audit.** If an answer is wrong, first check whether the context was wrong, incomplete or misleading.

> **In practice:** teams that regularly audit context find that most "model errors" are context errors. Fixing the context is usually cheaper than changing models or rewriting instructions.

**Figure 5.** The audit cycle from request assembly to a trusted output.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    A["Assemble the<br/>request"]
    L["List every layer"]
    N["Mark what the<br/>answer depends on"]
    G["Find missing<br/>facts and conflicts"]
    F["Check freshness"]
    T{"Output consistent<br/>with the audit?"}
    OK["Trusted output"]
    R["Repair the context,<br/>not only the prompt"]

    A ==> L ==> N ==> G ==> F ==> T
    T -- "yes" --> OK
    T -- "no" --> R
    R -.-> A

    class A,L,N,G,F key
    class T accent
    class OK good
    class R caution
```

### Common context mistakes

- **Stale material** — an old policy that was superseded last quarter.
- **Silent omission** — the decisive definition is in an annex nobody attached.
- **Accidental inclusion** — a confidential client name pasted into a shared workflow.
- **Ordering by accident** — the most important passage lands in the middle of a long bundle.
- **Authority confusion** — a draft and a final version are both present, with no rule saying which governs.

> **Watch out:** a context that looks complete to its author may be unreadable to the model. Asking a colleague to answer the question using only the supplied material is a quick way to find what is missing.

---

## Case Study (illustrative): The Policy Assistant That Kept Getting Leave Wrong

- **Situation:** a 2,000-person services firm (illustrative) deployed an internal assistant to answer staff questions about leave, expenses and travel.
- **Problem:**
  - staff received confident answers that conflicted with the current policy;
  - the assistant had been given a bundle of the handbook and every old circular, because "more material seemed safer".
- **Diagnosis:**
  - the bundle contained three versions of the leave rules;
  - the current version was buried near the end of a very long input;
  - no rule said which version governed;
  - the travel policy overlapped with the expenses policy, and the assistant mixed them.
- **Actions:**
  1. Replaced the bundle with the current policy only, with dates and version numbers attached to each section.
  2. Added a standing instruction to cite the section used, and to say when the policy is silent.
  3. Moved the most frequently needed rules to the start of the material.
  4. Ran a test set of two hundred questions drawn from real staff queries, scored by HR staff.
- **Result:** wrong answers fell sharply on the test set; several staff questions that had no policy answer were correctly flagged for HR.
- **Side effects and caveats:**
  - the test set reflected the firm's own questions and would need refreshing;
  - some staff found the citations verbose.
- **Lesson:** more context was the wrong fix. Curating the right context, with version control and precedence rules, fixed the problem.

---

## Open Questions

- **How much does ordering matter across different models and tasks?**
  - The position effect has been reported in several settings, but its size varies and new models may change it.
- **Where is the boundary between useful and distracting material?**
  - Studies show that irrelevant or similar items can reduce accuracy, but there is no general measure of how much a given distractor will cost.
- **Can models reliably signal when context is insufficient?**
  - Practitioners rely on models saying "the policy does not say", but this behaviour is inconsistent.

---

## Summary

- **Context** is everything the model receives in one request; the output depends on it, not on the user's intention.
- A request is built from **layers**: standing instructions, the current message, earlier turns, attached material, tool results and the model's own earlier output.
- Models do not remember between requests unless the application resends material; a missing item cannot be used.
- **Relevance** is the constraint; extra material can dilute, distract or conflict.
- The **position** of information affects how reliably it is used; Liu and colleagues (2023) reported a drop for information in the middle of long inputs.
- Chroma's 2025 technical report found that performance becomes less reliable as input length grows, even on simple tasks, with task-dependent effects of position.
- A **context audit** lists layers, identifies what the answer depends on, finds gaps and conflicts, and checks freshness before blaming the model.

---

## Self-Check

1. Define context in prompting and list at least four layers that can make up a single request.
2. Why can a model that answered correctly yesterday fail today without any change in its capability?
3. Explain the difference between signal and noise in a context, with a workplace example.
4. Why is "include everything, just in case" a weak strategy?
5. Describe the position effect reported by Liu and colleagues in 2023 in your own words.
6. Why must position findings be checked on the actual task rather than assumed?
7. In the contract example, why did adding unrelated contracts reduce accuracy?
8. A model gives a confident answer that contradicts the current policy. Describe the first three diagnostic questions you would ask.
9. Distinguish a stale context from a silently omitted context.
10. A colleague says the model "forgot" a decision made in a meeting last week. What is the more likely explanation, and what would you change?
11. Why does a context that looks complete to its author sometimes fail for the model?
12. Explain why fixing context is often cheaper than changing models or rewriting instructions.

### Answer Key

1. Context is everything in a single request that the model can use to generate its output. Layers include standing instructions, the current message, earlier turns, attached documents, tool results and the model's own earlier output.
2. The model holds nothing between requests unless the application resends material. If the decision was not in the new request, the model could not use it. The change is in the context, not the capability.
3. In a complaints-handling assistant, the relevant refund policy is signal; a long history of unrelated customers' cases is noise. The noise still competes for influence on the answer.
4. Extra material dilutes useful content, can distract the model with similar but irrelevant passages, and can introduce conflicts. Each item competes with the others.
5. When the needed information was placed at the start or end of a long input, models used it more reliably; when it was placed in the middle, accuracy fell, even in models built for long inputs.
6. The effect was task-dependent in the reported studies: in one simple test an early position helped most, while in another the position made no notable difference. The effect of context must be measured on the work at hand.
7. The unrelated contracts were distractors. They competed for the model's attention and one contained a clause that resembled a clause under review, producing a spurious flag.
8. First, what did the model receive? Second, is the current policy in the context, and is it the latest version? Third, is there any conflicting material that might have taken precedence?
9. Stale context is present but out of date. Silently omitted context is needed for the answer but was never included. Both produce wrong answers, but they are fixed differently: by replacing or versioning the first, and by adding the missing item to the second.
10. The likely explanation is that the decision was not in the request, so the model could not use it. The fix is to attach a record of the decision, or to have the application include it in the context for relevant requests.
11. The author knows background that is not written down, and may not realise which definition or annex the answer depends on. The model sees only the text provided.
12. Context changes are usually local, inexpensive and reversible, and they address the cause in most cases; model changes and rewritten instructions often fix symptoms.

---

## Glossary

| Term | Meaning |
|---|---|
| Context | Everything a model receives in one request that it can use to produce its output. |
| Context audit | A structured check of what a request contains before its output is trusted. |
| Context window | The maximum amount of input and output, measured in tokens, that a model can handle in one request. |
| Dilution | Reduction of the useful share of a context by surrounding irrelevant material. |
| Distractor | Material in the context that resembles the target but does not answer the question. |
| Layer | One source of content in a request, such as instructions, the user's message or retrieved material. |
| Position effect | The tendency for information placed in the middle of a long input to be used less reliably. |
| Signal and noise | The part of a context that bears on the answer, and the part that does not. |
| Stale context | Material that was once accurate but has been superseded. |
| Token | A unit of text, often a word or part of a word, in which model input and output are measured. |
