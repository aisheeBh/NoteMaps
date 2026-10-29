# E.7. Decomposing Large Tasks into Sub-Prompts

A pensions administrator needs a list of every rule change in a 400-page scheme document, with the section and effective date of each, so that the benefits team can check their calculations. A single request either fails outright because the document is too long, or succeeds on a summary that omits the rules in the middle of the text.

Neither result is acceptable. The team's solution was to cut the document into sections, run the same extraction on each section, and merge the results in code. The work became reliable because the size of each sub-task was matched to what the model could read carefully, and because the merge was designed rather than improvised.

Splitting work for scale means making a job too large for one call into jobs that each fit, and then reassembling the results. It differs from splitting a task into reasoning steps, where the aim is to make the thinking easier. Here the aim is to make the input manageable and to keep the output whole.

> **Definition — Sub-prompt:** a single model call that processes one part of a larger input, using the same or a related instruction, whose output is later combined with the outputs of the other parts.

**Why it matters**

- Every model accepts a limited amount of text in one request, and text near the middle of a long input is used less reliably than text near the edges.
- Large documents, large datasets and long conversation logs are common professional inputs, and a single request is often the least reliable way to process them.
- Splitting makes each part testable, retriable and attributable, but it creates new problems at the boundaries and in the merge.

---

## Deciding Whether to Split

- Split only when the whole input cannot be processed reliably in one call, or when a single call is measurably less accurate than the split version.
- A short input that fits comfortably is usually better handled whole, because splitting adds boundaries.
- Where the task requires a view of the whole input, such as "which clause contradicts the definition in section 1", splitting alone is not enough. Other designs are needed for that cross-cutting question.

**Figure 1.** Deciding between a single call, a split-and-merge design and a design for cross-cutting questions.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    Q1{"Does the input fit and is it<br/>read reliably in one call?"}
    Q2{"Can each part be answered<br/>without the other parts?"}
    Q3{"Does the question concern<br/>links across the whole input?"}
    ONE["Single call, tested on<br/>long and short inputs"]
    SM["Split and merge:<br/>one sub-prompt per part"]
    XR["Cross-cutting design:<br/>index, then targeted calls"]
    CHK["Check merged result<br/>against whole-input samples"]

    Q1 -- "yes" --> ONE
    Q1 -- "no" --> Q2
    Q2 -- "yes" --> SM ==> CHK
    Q2 -- "no" --> Q3
    Q3 -- "yes" --> XR
    Q3 -- "no" --> SM

    class Q1,Q2,Q3 key
    class ONE detail
    class SM good
    class XR accent
    class CHK caution
```

---

## Cutting the Input

### Boundaries

- **Fixed-size cuts** are simple, but they can split a sentence, a table or a numbered list in half.
- **Structural cuts** follow the document's own divisions: sections, articles, clauses, messages or records. They preserve meaning better but produce unequal sizes.
- A cut should never fall inside a unit that the extraction depends on. Where a unit must be split, the split is recorded so that the merge can rejoin it.

### Overlap

- An **overlap band** shares text between neighbouring chunks, so that a statement crossing a boundary appears whole in at least one chunk.
- Overlap costs money and time, because shared text is processed twice, and it creates duplicate outputs that the merge must remove.
- The band should be as small as the longest unit the extraction must see whole.

**Figure 2.** Overlapping chunks of a long document, with a shared band between neighbours (schematic; section numbers are illustrative).

![Figure 2. Overlapping chunks of a long document, with a shared band between neighbours](fig-E7-overlap-chunks.svg)

> **Watch out:** overlap hides boundary errors without fixing them. A rule that is split across two chunks and misread in both will still be wrong after the merge.

---

## Map, Merge and Reduce

The common pattern has three stages, often described as map, merge and reduce.

- **Map** — the same sub-prompt runs on each chunk and returns records in a fixed format.
- **Merge** — code combines the records, removes duplicates from overlap bands and checks that no chunk failed.
- **Reduce** — where a single answer is required, a further step produces it from the merged records. Reduce steps should work from records, not from prose summaries of the chunks.

**Figure 3.** Per-chunk extraction with a shared glossary, merged in code (schematic).

![Figure 3. Per-chunk extraction with a shared glossary, merged in code](fig-E7-glossary-merge.svg)

### Why summaries of summaries fail

- Summarising each chunk and then summarising the summaries removes detail at every level.
- A rule that appears once in a chunk may be dropped at the first summary, because it is not the main point of that chunk.
- A reduce step that counts or compares should read structured records, where every item has an identifier, a section and a value.

> **Remember:** a summary is a lossy compression. Use summaries for reading, and records for anything that will be counted, compared or checked.

---

## Keeping the Parts Consistent

Independent sub-prompts can disagree with each other in ways that no single prompt would.

- **Names drift** — the same party is named differently in different chunks.
- **Definitions diverge** — a term defined in one section is used loosely in another, and each chunk interprets it on its own.
- **Numbering restarts** — each chunk assigns its own identifiers, so records from different chunks collide.

Remedies, in order of cost:

1. Give every chunk the same short **glossary** of defined terms and canonical names, kept short enough to fit without displacing the chunk's own text.
2. Assign **identifiers in code** after the merge, not in the model's output.
3. Run a **consistency pass** over the merged records, checking names and definitions, using deterministic rules first and a model only for what rules cannot settle.

**Figure 4.** A consistency pass over merged records, with deterministic checks before any model judgement (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant M as Merge code
    participant R as Rule checks
    participant N as Name normaliser
    participant J as Model reviewer
    participant H as Person
    M->>R: Merged records with identifiers
    R->>N: Names differing only in punctuation or suffix
    N-->>R: Canonical name table
    R->>M: Records rewritten to canonical names
    M->>J: Only conflicts that rules cannot settle
    J-->>M: Proposed resolution with the two source quotations
    M->>H: Unresolved conflicts with both quotations
    H-->>M: Decision recorded in the log
```

---

## Cross-Chunk References

Some facts depend on text in another chunk: a term defined in section 1 and used in section 9, or an exception that qualifies a rule several sections earlier. Sub-prompts cannot see these links.

- **Index first** — a pass builds an index of defined terms and cross-references, which is then given to the chunks that need it. Retrieval of relevant passages is one way to do this.
- **Targeted second calls** — when a chunk refers to a term not in its glossary, the reference is recorded and a second call receives the defining passage.
- **Explicit unresolved list** — references that cannot be resolved are listed, not guessed.

**Study card — Khot and colleagues (2023), "Decomposed Prompting: A Modular Approach for Solving Complex Tasks" (ICLR 2023)**

- **Design:** a complex task is split into sub-tasks, each handled by a prompted language model drawn from a shared library, and each sub-task can be further decomposed or replaced.
- **Finding:** the approach was evaluated on eight challenging datasets, including letter-concatenation and multi-hop question-answering tasks.
- **Significance:** the same idea of a library of sub-task prompts can be applied to long inputs, and a sub-task may be replaced by a trained model or a symbolic function when that is more reliable.

**Figure 5.** Routing a cross-chunk question to an index and targeted calls (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    Q["Question that spans<br/>the whole document"]
    I["Build index of defined<br/>terms and cross-references"]
    S["Select passages the<br/>question refers to"]
    A["Targeted call on the<br/>selected passages only"]
    U["Unresolved references<br/>listed, not guessed"]
    R["Answer with the<br/>passages it used"]

    Q ==> S
    I -.-> S
    S ==> A ==> R
    A -- "missing passage" --> U

    class Q core
    class I key
    class S detail
    class A key
    class U caution
    class R good
```

---

## Worked Example (illustrative): Rule Changes in a Pension Scheme

- **Situation:** the benefits team of a pension scheme administrator, "Carrow Pensions" (illustrative), needs every rule change in a 400-page scheme document, with its section and effective date.
- **Design:**
  1. A structural cut by article heading, with a small overlap band of one paragraph.
  2. A map step, one sub-prompt per article, returning records with the article, the change, the quoted sentence and the effective date, or "not stated".
  3. A glossary of the scheme's defined terms, such as "normal retirement date", given to every chunk.
  4. A merge in code that removes records duplicated by the overlap, assigns identifiers and flags any article that returned no output.
  5. A reduce step that counts changes by effective date from the records alone.
- **Testing:** the team compared the records with a manual reading of six articles chosen to include cross-references, and checked each effective date against the quoted sentence.
- **Result (illustrative):** the records caught all the rule changes in the six sampled articles, and the two cross-article exceptions were listed as unresolved for a lawyer rather than assigned silently.
- **Lesson:** the split made the work reliable, and the unresolved list made its limits visible.

---

## Measuring the Split

- Compare the split design with a whole-input design on the same sample, where the whole-input design is feasible at all. Measure what each misses, not only the total count.
- Measure **recall by position**: the share of known rules found in each section, so that a systematic drop near chunk boundaries or in the middle of a chunk becomes visible.
- Measure **duplicates and merge failures** as separate numbers. A rising duplicate rate usually means the overlap band is too large; a rising failure rate suggests a chunk is too big or badly cut.
- Keep a small set of hand-checked items from every section, including the ones with cross-references, because an average hides the sections that fail.

> **Remember:** a split design is judged by what it misses in its weakest section, not by its average.

## Open Questions

- **Where is the best size for a chunk?**
  - Smaller chunks are read more carefully but create more boundaries. The right size depends on the task and the model, and general rules are not established.
- **How reliably can cross-chunk references be found?**
  - Indexing helps with named terms but may miss implicit links, such as a rule that depends on a convention never stated in words.
- **Does a split design still help as models read longer inputs?**
  - Longer inputs reduce the need for splitting in some cases but not, on current evidence, for every task. The position effects described in the research on long contexts still apply.

---

## Summary

- **Split for scale** only when one call cannot process the input reliably, and avoid splitting inputs that fit.
- Cut at **structural boundaries** where possible, and use an **overlap band** only as large as the longest unit that must be seen whole.
- The common pattern is **map, merge and reduce**: the same sub-prompt on each part, code-based merging, then a reduce step working from records.
- Avoid **summaries of summaries** for anything that will be counted or checked.
- Keep parts consistent with a **shared glossary**, identifiers assigned in code, and a **consistency pass** that uses rules before any model judgement.
- **Cross-chunk references** need an index, targeted second calls, and an explicit list of what could not be resolved.
- Decomposition for scale and decomposition for reasoning are different tasks, and each needs its own tests.

---

## Self-Check

1. Why might a single call on a long document be less reliable than a split design?
2. Give two reasons not to split an input that fits comfortably in one call.
3. Compare fixed-size cuts with structural cuts, and name one risk of each.
4. What is an overlap band for, and what does it cost?
5. Describe the map, merge and reduce stages in your own words.
6. Why should a reduce step work from records rather than from summaries?
7. Name three kinds of inconsistency that independent sub-prompts can produce.
8. Order the three remedies for inconsistency from cheapest to most costly, and explain the order.
9. What did the decomposed prompting study propose, and how does its idea apply to long inputs?
10. A question asks which clause in section 9 overrides a definition in section 1. Why can a per-chunk design not answer it alone?
11. Why is an explicit list of unresolved references better than a guessed resolution?
12. Design a split-and-merge process for a ten-thousand-row customer complaints file, stating the cut, the map output, the merge and the consistency checks.

### Answer Key

1. A long input may exceed what can be processed in one request, and text in the middle of a long input can be used less reliably than text at the edges. Splitting keeps each part within a size that can be read carefully.
2. Splitting adds boundaries, duplicated overlap and a merge step, each of which can introduce errors. A single call on a short input avoids these costs and is easier to test.
3. Fixed-size cuts are simple but can split sentences, tables or lists. Structural cuts preserve meaning but produce unequal sizes. Fixed cuts risk broken units; structural cuts risk very large or very small chunks.
4. An overlap band ensures that a statement crossing a boundary appears whole in at least one chunk. It costs extra processing and creates duplicates that the merge must remove.
5. Map runs the same sub-prompt on each part and returns structured records. Merge combines the records in code, removes duplicates and checks for failed parts. Reduce produces a single answer from the merged records when one is needed.
6. Records keep identifiers, sections and values, so counts and comparisons remain accurate. Summaries drop details, and a dropped detail cannot be recovered later.
7. Name drift, diverging definitions, and identifiers that restart in each chunk and collide after merging.
8. Shared glossary (cheapest, given to each chunk), identifiers assigned in code, and a consistency pass combining rules and, where needed, model judgement (most costly). The order follows cost and reliability: prevent drift first, then detect what remains.
9. It split a complex task into sub-tasks handled by prompted models from a shared library, which could be further decomposed or replaced by trained models or symbolic functions. For long inputs, the same modularity allows each part to be handled by a sub-prompt that can be tested and replaced.
10. The answer depends on two places far apart, and neither chunk contains both. A per-chunk design therefore cannot see the link, and it needs an index or a targeted call that receives both passages.
11. A guessed resolution looks like an answer and is trusted. An explicit list shows a reviewer where the design stopped, so the gap can be closed by a person.
12. For example: cut by complaint records in batches of a few hundred, with no overlap needed because each record is a unit. Map output per batch: one record per complaint with its identifier, category from a fixed list, product named, verbatim phrase and a status. Merge: assign identifiers in code, remove any duplicate identifiers, flag missing records. Consistency: normalise product names by rules, then sample a set for human review; conflicts in category go to a person.

---

## Glossary

| Term | Meaning |
|---|---|
| Consistency pass | A check over merged records for names, definitions and identifiers. |
| Glossary | A short set of defined terms and canonical names given to every chunk. |
| Map | The stage that runs the same sub-prompt on each part of an input. |
| Merge | Combining sub-prompt outputs in code, with duplicates removed. |
| Overlap band | Text shared between neighbouring chunks so that boundary units appear whole. |
| Reduce | A stage that produces one answer from merged records. |
| Sub-prompt | A single call processing one part of a larger input. |
| Structural cut | Dividing an input at its own divisions, such as sections or records. |
