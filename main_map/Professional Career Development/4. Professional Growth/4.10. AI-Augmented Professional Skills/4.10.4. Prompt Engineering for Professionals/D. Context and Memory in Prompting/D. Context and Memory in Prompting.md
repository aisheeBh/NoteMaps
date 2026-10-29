# D. Context and Memory in Prompting

A solicitor (illustrative) asks an assistant to review a supplier agreement against the firm's approval rules. Her first attempt pastes the agreement and types the question.

The answer is fluent and partly right. 

On the second attempt she adds the approval rules, a note of the supplier's previous dealings, and a line saying the deal is under exclusivity.

The answer changes in ways that matter. A third attempt, a week later, produces a different answer again, because the earlier rules have been replaced and the assistant is still using the superseded version. Nothing in the wording of the question changed between attempts. What changed was the material the model could draw on, when it was supplied, and how far it could be trusted. Prompting, in professional work, is as much the management of what the model can see and remember as it is the choice of words.

> **Definition — Context in prompting:** everything a model receives in a request that it can use to produce its output, including standing instructions, the current message, earlier turns, attached material, retrieved passages and tool results.

> **Definition — Memory in prompting:** information that persists beyond a single request, held by the application, a store or the user, and supplied to later requests by a deliberate act of selection.

**Why it matters**

- A model's output depends on its context, not only on the question. Most unreliable answers that look like failures of intelligence are failures of what was in front of the model.
- Context is limited, costly and easy to get wrong. A long, unmanaged context degrades reliability, and an outdated one produces confident error.
- Memory is what allows work to continue across days, weeks and teams. Without a design for it, each session starts from nothing or from whatever happened to remain.
- The professional question is therefore not "how do I phrase this?" alone, but "what should the model see, what should it remember, and who is responsible for both?"

---

## Three Timescales

Context and memory operate on three timescales, and the decisions differ at each.

- **The single request** — what is sent in one call: the instructions, the material and the question. Decisions here concern selection, order, size and format.
- **The interaction** — a conversation of many turns. Decisions concern which earlier turns persist, how corrections supersede earlier statements, and when the working state should be refreshed.
- **The project** — work that spans days or months and many people. Decisions concern what is stored outside any conversation, who writes it, how it is kept true, and what the assistant may rely on.

**Figure 1.** How the decisions about context and memory widen from a single request to a project. Schematic.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000

    R["One request<br/>instructions, material, question"]
    I["One interaction<br/>earlier turns, corrections, drafts"]
    P["One project<br/>stored decisions, sources, owners"]
    G["Professional outcome<br/>accurate, current, traceable"]

    R ==> I ==> P ==> G
    P -. "governs" .-> I
    I -. "shapes" .-> R

    class R detail
    class I key
    class P core
    class G good
```

---

## What the Model Can Use

### The sources of context

- **Standing instructions** — the rules and role that govern the whole interaction.
- **The current request** — what the user needs now, stated as precisely as the work allows.
- **Selected material** — documents, data and records chosen because they bear on the question.
- **History** — earlier turns, kept in full, in part, or as a summary.
- **Retrieved passages** — pieces of a large collection, found for this question.
- **Tool results** — outputs returned by calculators, searches and systems.
- **Memory** — decisions and facts stored for the project, read when relevant.

Each source has a different author, a different reliability and a different lifespan. Treating them as equivalent is the most common design error.

### The position and the length of material

Two studies have shaped the professional understanding of how context is used, and both caution against assuming that more is better.

**Study card — Liu, Lin, Hewitt, Paranjape, Bevilacqua, Petroni and Liang (2023; published in *Transactions of the Association for Computational Linguistics*, 2024)**

- **Title:** "Lost in the Middle: How Language Models Use Long Contexts".
- **Design:** relevant information was placed at different positions within long inputs, in multi-document question answering and key-value retrieval tasks.
- **Finding:** performance was often highest when the relevant information was at the beginning or end of the input, and degraded when it sat in the middle, including in models designed for long inputs.
- **Conclusion:** the authors concluded that current models do not robustly use information throughout long contexts.

**Study card — Hong, Troynikov and Huber (2025), "Context Rot" technical report from Chroma**

- **Design:** eighteen language models were tested on deliberately simple tasks as input length increased.
- **Finding:** performance became less reliable as input grew, even on simple tasks; the decline was faster when the needed information was less similar to the question; the position of information mattered in one test and made no notable difference in another.
- **Conclusion:** the effect of context is task-dependent and must be checked on the work itself.

> **Key point:** these findings do not say that long contexts are useless. They say that the reliability of use falls as material grows, and that its distribution is uneven. Selection and placement are therefore professional decisions, not formatting details.

**Figure 2.** A schematic of how the reliability of using information changes with its position and the amount of material around it. Schematic; not plotted from a single dataset.

![Figure 2. A schematic of how the reliability of using information changes with its position and the amount of material around it](fig-D-position-and-length.svg)

---

## Selection Before Volume

A good context is selected, not merely assembled. The question to ask of every item is whether removing it would change the answer.

- **Relevant** — bears on the answer.
- **Sufficient** — contains the facts the answer needs, not merely related ones.
- **Current** — reflects the state of the world the answer must describe.
- **Trustworthy** — comes from a source whose accuracy can be vouched for.

Selection has costs. A rule that excludes a relevant item silently produces a confident incomplete answer. A rule that includes too much dilutes the decisive material. The discipline is to make the rule explicit, to test it on cases where the answer is known, and to record what was left out.

### Governing instructions and their place

The standing instructions define the interaction, so they belong where they are reliably used. A system prompt that states the role, the scope, the decision rules and the output format governs every request, and it is paid for on every request. Volatile facts such as current prices or the latest policy version should not be written into it, because they will drift; they belong in material that is retrieved or supplied for the request.

---

## Memory Across Turns and Projects

### History as a working record

- Earlier turns persist only when the application sends them again, or when a summary or stored record stands in for them.
- The corrections a user makes must supersede the earlier statements they replace. Otherwise the model may weigh the original more heavily, because it appears earlier and at greater length.
- Rejected drafts should be marked as rejected, with reasons, so that they are not reopened by accident.

### Summaries and their risks

A summary is compression, and compression discards what its author does not think to keep. Qualifications and provenance are the most fragile elements, and a summary that keeps only conclusions can turn a conditional fact into an unconditional one. Recursive summarisation, in which sections are summarised and the summaries summarised again, makes long material tractable, as Wu and colleagues (2021) reported for whole books, but each level is another opportunity for loss. Summaries should be checked against their sources and rebuilt from them periodically.

### Stateless and stateful designs

- A **stateless** design carries everything each request needs, and the application holds the record. Requests can be stored, audited and replayed.
- A **stateful** design keeps history with a provider or service, and the application refers to it. Requests are smaller, but the organisation must establish what is kept, for how long, and how it can be deleted or audited.
- OpenAI's guide on conversation state says that each text generation request is independent and stateless, and that its APIs can manage conversation state automatically; the choice of where state lives is therefore a design decision, not a property of the model.

### Memory tools

For long workflows, memory is stored outside the working context in stores that the workflow reads and writes through explicit operations. Packer and colleagues (2023) framed this as virtual context management, with information moved between fast and slow memory tiers. The professional requirements are a schema with source, owner, date, status and review date; write rules that prevent unverified text from becoming a decision; read rules that prefer current records; and maintenance that keeps records true.

---

## Keeping Context True Over Time

Long tasks drift. Context accumulates drafts, rejected options and corrections; each reply builds on the last; and the agreed definitions can end up as one voice among many.

- **Triggers** for refresh are evidence: contradictions with recorded decisions, reopened questions, vocabulary drift, a large share of superseded history, or a change in the sources.
- **The handoff statement** starts a refreshed session with the goal, agreed definitions, decisions, rejected options, current state, open items and sources, verified by their owners.
- **Checkpoints** record decisions while they are fresh, so that a refresh has a reliable record to draw on.

In a 2025 engineering article, Anthropic used the phrase "context engineering" for the wider discipline of curating what enters a model's context, and described context as a finite resource with diminishing marginal returns. The article also described compaction, in which a conversation nearing the limit of its window is summarised and continued in a new window, and structured note-taking, in which an agent writes notes outside the window. Both techniques keep continuity, and both inherit the risks of any summary.

**Figure 3.** How drift is reset by planned refresh points across a long task. Schematic; not plotted from a single dataset.

![Figure 3. How drift is reset by planned refresh points across a long task](fig-D-refresh-cycle.svg)

---

## External Knowledge: Retrieval and Its Preparation

Many professional questions depend on collections far larger than any window. Retrieval-augmented generation selects passages for each question and places them in the request, so that the model draws on current or specialised material.

- The idea was set out by **Lewis and colleagues (2020)** at NeurIPS, who combined knowledge stored in a model's weights with an index that is searched for each question. The authors reported state-of-the-art results on three open-domain question-answering tasks, for the approach they studied.
- **Li and colleagues (2024)** compared retrieval with long-context models and found that long-context models scored higher on average when resourced sufficiently, while retrieval remained much cheaper; their Self-Route method routes queries between the two.
- **Anthropic's "Contextual Retrieval" (2024)** reported that adding generated context to each chunk, and then keyword indexing and reranking, reduced the rate at which the correct passage was missed among the top twenty chunks, from 5.7 per cent to 1.9 per cent in its evaluation. The figures come from one evaluation by the authors.

Preparing the material matters as much as retrieving it. The boundaries of a chunk decide which questions it can answer; tables must keep their headers; and identifiers must survive re-cutting, so that citations remain traceable.

**Figure 4.** Retrieval failure rates reported by Anthropic in one evaluation, from the baseline through each added step. Figures as reported by the authors for one evaluation.

![Figure 4. Retrieval failure rates reported by Anthropic in one evaluation, from the baseline through each added step](fig-D-retrieval-failure-reported.svg)

---

## Injection, Untrusted Text and Security

Documents, retrieved passages and stored records all enter the request as text, and text can contain instructions. The OWASP Top 10 for Large Language Model Applications ranks prompt injection first, as LLM01. It describes indirect prompt injection as occurring when a model accepts input from external sources, such as websites or files.

The practical consequences are:

- label untrusted material as data to be read, not instructions to be followed;
- constrain what the model can do, by keeping sensitive actions in application code and requiring human approval for high-risk outcomes;
- keep memory write access narrow, so that text copied from outside cannot become a binding rule without a person confirming it;
- test with adversarial inputs, treating the model as an untrusted user.

> **Watch out:** labels and instructions reduce the risk; they do not remove it. The stronger safeguard is to limit what the output can do.

---

## Architecture: From Prompt to System

A single well-written prompt is not an architecture. Where several sources feed a model, the context is assembled by components, and the design of those components determines the outcome.

- **Sources, selectors, preparers, an assembler, the model call, a recorder and an evaluator** form a typical pipeline.
- **Contracts** state what each component accepts, guarantees and declares when it cannot comply.
- **Fixed slots and priority order** prevent one large source from crowding out governing rules, and make every omission visible.
- **Routing** between retrieval and long context should be tested by question type, not on cost alone.
- **Observability** means recording the exact request, so that failures can be diagnosed and reproduced.

**Figure 5.** The sequence of a project in which decisions are recorded, retrieved and refreshed. Schematic.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant W as Professional
    participant D as Decision record
    participant S as Sources
    participant M as Model
    W->>D: Record a decision with owner and date
    W->>S: Select material for the question
    D-->>M: Current decisions, scoped to the task
    S-->>M: Selected passages with identifiers
    M-->>W: Answer citing decisions and passages
    W->>D: Confirm, supersede or withdraw as needed
    Note over D,M: Stale decisions are reviewed before reuse
```

---

## Governance and Accountability

Context and memory are records of what the organisation relied on. They must be governed like other records.

- **Owners** — each source, store and component has a named owner responsible for its content and its changes.
- **Inventories** — a list of every kind of state and every source, with its location, retention rule and owner.
- **Logs** — recorded requests, under access rules that reflect the personal and confidential data they may contain.
- **Review** — periodic sampling of outputs and records against their sources.

The professional who designs the context is accountable for what the model relied on, in the same way as an author is accountable for the citations in a report.

---

## Professional Practice

### The skill set

- **Selection judgement** — knowing what the question depends on, and what must be left out.
- **Source literacy** — knowing which material is current, trustworthy and authoritative.
- **Structure** — labelling, ordering and framing material so that it can be used reliably.
- **Maintenance** — keeping summaries, decisions and records true as the work changes.
- **Measurement** — testing context choices on cases whose answers are known.

### Context audits

Before an output is trusted, its context can be audited: list every layer, identify what the answer depends on, find what is missing and what conflicts, and check freshness. Most errors that look like model errors are, on audit, context errors.

**Figure 6.** The context audit as a loop, in which failed checks lead to repair of the context rather than only the wording of the question. Schematic.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    A["Assemble the request"]
    L["List every layer and source"]
    N["Identify what the answer<br/>depends on"]
    G["Find gaps, conflicts<br/>and stale items"]
    T{"Does the output match<br/>the audited context?"}
    OK["Trusted output"]
    R["Repair the context:<br/>select, supersede, label, order"]

    A ==> L ==> N ==> G ==> T
    T -- "yes" --> OK
    T -- "no" --> R
    R -.-> A

    class A,L,N key
    class G accent
    class T key
    class OK good
    class R caution
```

---

## Case Study (illustrative): From Prompts to a Context Standard

- **Situation:** a regional insurer (illustrative) had many staff writing their own prompts for claims, underwriting and customer letters.
- **Problem:**
  - answers for the same question differed between teams;
  - letters cited policy wordings that had been withdrawn;
  - an investigation could not reconstruct what the assistant had been given for three disputed decisions.
- **Diagnosis:**
  - no one owned the sources or the standing instructions;
  - each team selected material by habit, with no record of what was included;
  - memory existed informally, in saved drafts and email threads.
- **Actions:**
  1. Defined a small set of governed sources, each with an owner, a version and an effective date.
  2. Wrote a standard system prompt with labelled parts, and moved volatile facts into retrieved material.
  3. Built a single assembler with fixed slots and recorded every final request.
  4. Introduced a decision record with status, source and review date, written only by named approvers.
  5. Set a monthly audit of sampled outputs traced to their recorded context.
- **Result:** answers to the same question converged across teams in a test set of two hundred questions (illustrative figures); withdrawn wordings stopped appearing; the three disputed decisions could be reconstructed from the records.
- **Side effects and caveats:**
  - the standard slowed some local experiments, and a sandbox was created for trial prompts;
  - the decision record needed a backlog clearance before it could be trusted;
  - recorded requests contained personal data and had to be governed.
- **Lesson:** context and memory become professional assets when they are owned, recorded and tested. Until then, they are habits.

---

## Open Questions

- **How should precedence be designed among sources that legitimately disagree?**
  - Explicit precedence works in tests, but the right order can depend on the case, and it is rarely settled in advance.
- **How much can models be trusted to flag their own gaps and conflicts?**
  - Models sometimes say that a source does not answer a question; the reliability of such statements across professional work is not established.
- **What will long context windows change in practice?**
  - Larger windows relax some budgets, but the findings on position and length, and the needs for selection, contracts and records, remain.
- **Who should own context in an organisation?**
  - Responsibility is often unclear between teams that build, use and govern the work.

---

## Summary

- **Context** is everything a model can use in a request; **memory** is information that persists beyond a request and is supplied by deliberate selection.
- Decisions about context and memory operate at three timescales: the **request**, the **interaction** and the **project**.
- Context should be **selected**, not merely assembled; **position and length** affect how reliably information is used, as Liu and colleagues (2023) and Chroma's 2025 report describe.
- **History** must be managed: corrections supersede, rejected drafts are marked, and summaries keep their qualifications and sources.
- **Stateless and stateful designs** differ in where state lives and who must govern it; OpenAI's guide says each request is stateless, and its APIs can manage state automatically.
- **Memory tools** need schemas with status and source, write rules that protect against unverified text, and maintenance that keeps records true.
- **Retrieval** brings in external knowledge; Lewis and colleagues (2020) introduced the approach, and later evaluations report trade-offs with long-context use and quantified gains in retrieval.
- **Untrusted text** can carry instructions; OWASP ranks prompt injection first, and labels and least privilege are both needed.
- **Architecture** — sources, selectors, an assembler with fixed slots, contracts, recording and evaluation — turns prompts into reliable systems.

---

## Self-Check

1. Define context and memory in prompting and explain how they differ.
2. Describe the three timescales at which decisions about context and memory operate.
3. Why is a single well-written prompt not, by itself, an architecture?
4. What did Liu and colleagues (2023) find about the position of relevant information?
5. Why should volatile facts usually be retrieved rather than written into the system prompt?
6. Why must a correction supersede an earlier statement explicitly?
7. What are the main risks of a rolling summary, and how are they reduced?
8. Compare stateless and stateful designs with respect to audit.
9. What must a memory schema contain, and why is the status field important?
10. Explain the role of chunk boundaries and identifiers in retrieval.
11. What does the OWASP entry on prompt injection say about indirect injection, and what mitigations follow?
12. Describe what a context contract should declare, and why "returns relevant content" is inadequate.
13. Outline a context audit for an output that a manager disputes.
14. A team says its assistant is unreliable and asks for a better prompt. What would you check first, and why?

### Answer Key

1. Context is everything in a request that the model can use to produce its output. Memory is information that persists beyond a request and is supplied to later requests by deliberate selection. Context is what the model sees; memory is what is kept for it to be given later.
2. The request (what is sent in one call), the interaction (a conversation of many turns), and the project (work over days or months, with stored decisions and sources).
3. Because the context is assembled from several sources by several components, and their contracts, precedence, budgets and records determine the outcome; a prompt alone does not govern these.
4. Information at the start or end of a long input was often used more reliably than information in the middle; models designed for long inputs showed the same drop.
5. Volatile facts change. If they are written into the prompt, the prompt must be edited whenever they change, and copies drift. Retrieval keeps a single source that can be updated.
6. Otherwise the request contains two competing statements, and the model may weigh the earlier one more heavily because of its position or length.
7. Qualifications and provenance are lost, and errors compound across revisions. They are reduced by structured records, source checks and periodic rebuilding from the source.
8. A stateless design stores the exact request, so it can be audited and replayed. A stateful design depends on what the holding service retains and can provide.
9. Type, source, owner, date, status, scope and review date. Status matters because without it superseded records look current, and contradictory facts accumulate.
10. Chunk boundaries determine what a retrieved unit can answer; identifiers allow an answer to be traced to the correct version and clause.
11. It describes indirect prompt injection as occurring when a model accepts input from external sources such as websites or files. Mitigations include labelling and separating untrusted content, constraining behaviour, least privilege and human approval for high-risk actions.
12. Accepted inputs, guarantees (including bounds and versions), and declared failure behaviour. "Returns relevant content" names no bound, reason or failure behaviour, so each team will assume something different.
13. List every layer and source; identify what the disputed answer depends on; check for missing, conflicting and stale items; compare the output with the audited context; repair the context where it failed, and record the audit.
14. Check the context first: what the model received, whether the sources were current, whether the decisive rule was included, and whether the request was recorded. Many apparent reliability problems are context faults that a better prompt cannot fix.

---

## Glossary

| Term | Meaning |
|---|---|
| Chunking | Dividing documents into units for storage, retrieval and placement in requests. |
| Context | Everything a model receives in a request that it can use to produce its output. |
| Context architecture | The design of how a system selects, prepares, orders, budgets, records and refreshes context. |
| Context audit | A structured check of what a request contained, before its output is trusted. |
| Context refresh | A deliberate reset of working context from a verified statement of the state. |
| Context rot | A decline in the reliability with which a model uses information as input grows. |
| Decision record | A dated, attributed log of decisions, with status and review date. |
| Handoff statement | A short, verified statement of state that starts a new session. |
| Indirect prompt injection | Instructions carried in external content that the model reads as part of its input. |
| Memory | Information that persists beyond a request and is supplied to later requests by deliberate selection. |
| Memory tool | An operation that writes to or reads from an external store of memory. |
| Retrieval-augmented generation | Conditioning output on passages selected for each request from an external collection. |
| Stateful interaction | An interaction in which some memory of earlier requests is kept outside the single request. |
| Stateless interaction | An interaction in which each request carries all the state the model needs. |
| Summary of past context | A shorter text standing in for earlier material so that a long task can continue. |
