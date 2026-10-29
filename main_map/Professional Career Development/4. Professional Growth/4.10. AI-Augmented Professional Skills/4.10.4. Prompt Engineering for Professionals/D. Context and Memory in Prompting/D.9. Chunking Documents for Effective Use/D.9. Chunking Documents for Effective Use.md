# D.9. Chunking Documents for Effective Use

A regulator's guidance document runs to four hundred pages (illustrative). A compliance team builds an assistant that answers questions about it, and the first version splits the text into pieces of a fixed length, every two thousand characters, without regard to the text.

A question about the reporting threshold for a particular category of firm returns a piece that begins in the middle of a sentence about the threshold and ends in the middle of the next paragraph. The threshold figure sits in the piece that starts just before it, and the category name sits in the piece that precedes that. Neither piece alone answers the question, and the model, given one of them, gives a plausible but wrong threshold.

The documents were fine. The cuts were not.

> **Definition — Chunking:** dividing a document into pieces that can be stored, retrieved and placed into a request as units. The way a document is cut decides which pieces can answer which questions.

**Why it matters**

- A piece is the smallest unit a retrieval step can return and a request can contain. If a piece does not contain the facts that answer a question, no later step can recover them.
- A piece that is too large dilutes the relevant content and uses budget; one that is too small loses the context that gives its facts meaning.
- Chunking is a design decision made once and used for every question. Its errors are systematic, so they show up across many answers rather than in a single case.

---

## What a Chunk Must Preserve

- **Coherent meaning** — a chunk should contain a complete statement of the point it makes: a rule with its condition, a definition with its term, a procedure with its steps.
- **Context** — the heading path, the defined terms, and the entity to which a statement refers.
- **Identity** — the document, version, section and date, so that an answer can be traced.
- **Structure** — tables with their headers, lists with their introductory sentence, and figure captions with their figures.

> **Key point:** a chunk should be interpretable on its own. If the reader needs the previous page to understand it, the chunk has lost the context it needs.

---

## Fixed-Size and Structure-Aware Cuts

### Fixed-size cuts

- The text is divided into equal lengths, usually by characters or by tokens.
- *Strength:* simple, predictable and cheap to build; uniform sizes make budgeting easy.
- *Weakness:* cuts fall in the middle of sentences, paragraphs and tables, so meaning is split.

### Structure-aware cuts

- The text is divided at natural boundaries: headings, paragraphs, list items and table rows, with the heading path attached.
- *Strength:* each piece is more likely to be complete; the structure of the source is preserved.
- *Weakness:* sizes vary, so some pieces are very long or very short; the structure must be parsed correctly, which is harder for scanned or poorly formatted documents.

**Figure 1.** The same passage cut at fixed length and at its natural boundaries. Schematic; the cut positions are illustrative.

![Figure 1. The same passage cut at fixed length and at its natural boundaries](fig-D9-cut-comparison.svg)

> **Watch out:** a structure-aware cut can still be wrong. A heading that is detected in the wrong place, or a section that is split across pages, produces pieces that look orderly and carry the wrong context.

---

## Size and Overlap

### Choosing a size

- There is no universal size. The right size depends on the kind of question, the density of the material, and the budget for each request.
- Questions about a single fact favour smaller pieces that contain the fact and its condition.
- Questions about reasoning across a section favour larger pieces, or a structure that can return a parent section along with the matching child piece.

### Overlap

- **Overlap** repeats a stretch of text at the boundary between neighbouring pieces, so that a statement split across the boundary appears whole in at least one piece.
- Overlap protects against cuts, but it increases the total stored material, and it can return near-duplicates that waste budget.
- Overlap is a remedy for poor boundaries. Structure-aware boundaries reduce the need for it.

### Parent and child pieces

- A **child** piece is small and precise, and is used for matching a question.
- Its **parent** is the larger section it belongs to, and is returned with the child when the question needs the surrounding context.
- The design separates the unit that is matched from the unit that is shown, so that precision and context do not have to be traded against each other.

**Figure 2.** Parent and child pieces: small pieces are matched, and their parent section is returned for context. Schematic.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000

    Q["Question"]
    subgraph SEC["Parent section 4.2: reporting thresholds"]
        C1["Child: the threshold<br/>for category A"]
        C2["Child: the condition<br/>that applies to it"]
        C3["Child: the exception<br/>for small firms"]
    end
    M["Match children<br/>to the question"]
    R["Return the matched child<br/>with its parent heading"]
    A["Answer with the heading path<br/>and the exception"]

    Q ==> M
    C1 -. "matched" .-> M
    C2 -. "matched" .-> M
    M ==> R ==> A
    R -. "adds context from" .-> SEC

    class Q core
    class M key
    class C1,C2,C3 detail
    class R key
    class A good
```

---

## Tables, Figures and Lists

- **Tables** should be kept whole where they are small. Where they are large, each row should carry its column headings, because a row without headings can be misread, as a figure without its unit can.
- **Lists** should carry their lead-in sentence; a list of conditions without the sentence that says "all of the following apply" loses its logic.
- **Figures** carry their captions and the text that refers to them, so that the meaning of the image is available as text.
- **Footnotes and annexes** should be attached to the passage they qualify, or identified as belonging to it.

> **In practice:** many failures in document assistants are table failures. Test a sample of table-based questions specifically, because a generic test set may contain few of them.

---

## Adding Context to Each Piece

A piece can be prefixed with a short description of where it sits in the document and what it is about, before it is embedded or indexed. This is a form of context enrichment.

**Study card — Anthropic, "Contextual Retrieval" (September 2024)**

- **Method:** before each chunk is embedded and indexed, a short context of usually 50 to 100 tokens is generated and prepended to it, situating the chunk within its document.
- **Reported effect:** in the authors' evaluation, adding context reduced the share of cases where the correct passage was missed among the top twenty chunks, from 5.7 per cent to 3.7 per cent for contextual embeddings alone, and further with contextual keyword indexing and reranking.
- **Caveat:** the figures come from one evaluation by the authors. The principle, that a chunk without its situation can be ambiguous, is more general than the numbers.

**Figure 3.** The same chunk with and without a situating prefix, and the question it can and cannot answer. Schematic.

![Figure 3. The same chunk with and without a situating prefix, and the question it can and cannot answer](fig-D9-context-prefix.svg)

> **Watch out:** a generated prefix is itself a model output, and can be wrong. It should be checked against the document, and regenerated when the document changes.

---

## Chunk Quality Checks

Chunking is tested by reading the pieces, not only by measuring retrieval.

1. **Read a sample.** Take a random set of pieces and ask whether each one can be understood alone.
2. **Check the boundaries.** Look for pieces that begin or end mid-sentence, mid-table or mid-list.
3. **Check the identities.** Each piece should carry its document, version, section and date.
4. **Test the hard questions.** Write questions whose answers depend on a condition, an exception or a table, and check that some piece contains the whole answer.
5. **Check the duplicates.** Overlap and repeated boilerplate can crowd out distinct content.

**Figure 4.** The sequence of checks, from reading a sample to re-cutting the document when a check fails. Schematic.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S["Read a random sample<br/>of pieces"]
    B{"Do boundaries split<br/>sentences, tables or lists?"}
    I{"Does each piece carry its<br/>identity and heading path?"}
    H{"Do hard questions find a<br/>piece with the whole answer?"}
    D{"Is content duplicated<br/>and crowding the results?"}
    OK["Accept the chunking"]
    FIX["Re-cut the document<br/>and repeat the checks"]

    S ==> B
    B -- "yes" --> FIX
    B -- "no" --> I
    I -- "no" --> FIX
    I -- "yes" --> H
    H -- "no" --> FIX
    H -- "yes" --> D
    D -- "yes" --> FIX
    D -- "no" --> OK
    FIX -.-> S

    class S key
    class B,I,H,D key
    class OK good
    class FIX caution
```

---

## Keeping Chunks Current

- When a document changes, the affected pieces must be re-cut, re-labelled and re-indexed; partial updates can leave pieces from two versions side by side.
- Identifiers should be stable across versions, so that a citation can be followed to the right text.
- Retired pieces should be removed from the index, not merely ranked lower, because a low ranking can still return them for some questions.

**Figure 5.** Where versioned pieces live over time: a changed section replaces its earlier pieces, and the earlier version is retained for audit only. Schematic.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222

    V1["Version 1 pieces<br/>indexed and current"]
    NEW["Version 2 of section 4.2<br/>published"]
    RE["Re-cut the changed section<br/>keep the same identifiers"]
    IDX["Replace its pieces in the index"]
    OLD["Version 1 pieces<br/>retained for audit only"]
    CUR["Current index serves<br/>all questions"]

    V1 ==> RE
    NEW ==> RE
    RE ==> IDX ==> CUR
    V1 -.-> OLD

    class V1 key
    class NEW key
    class RE good
    class IDX core
    class OLD muted
    class CUR good
```

---

## Worked Example (illustrative): Re-cutting the Reporting Guidance

1. **Problem:** questions about the threshold for category A returned pieces that split the figure from its condition.
2. **Step 1 — structure:** the document was re-cut at headings and paragraphs, with the heading path attached to every piece.
3. **Step 2 — tables:** the threshold table was kept whole, with its headers in each row.
4. **Step 3 — parent and child:** each rule was a child piece, and its section was the parent returned for context.
5. **Step 4 — identity:** each piece carried document, version, section and effective date.
6. **Step 5 — hard questions:** twenty questions requiring conditions and exceptions were written; each was checked to be answerable from one returned piece (illustrative test set).
7. **Result:** the threshold question returned a single piece containing the figure, its condition and its heading, and the answer quoted all three.

> **Watch out:** the test set was written by the team that built the chunks, and reflected its own understanding. An independent reader should write some of the questions.

---

## Case Study (illustrative): A Chunking Change That Broke Citations

- **Situation:** an insurer (illustrative) maintained an assistant over policy wordings that were revised several times a year.
- **Problem:** after a re-indexing project, answers were accurate but citations pointed to clauses that had moved; auditors could not follow them to the current wording.
- **Diagnosis:**
  - the new chunking used different boundaries, so the chunk identifiers changed for every policy;
  - the identifiers were positional, based on the chunk's order in the file, rather than based on the clause numbers;
  - the old identifiers were not mapped to the new ones.
- **Actions:**
  1. Changed the identifiers to clause numbers, with version and effective date.
  2. Built a mapping from old identifiers to new, for the audit trail.
  3. Re-cut the wordings and checked a sample of two hundred citations against the signed versions (illustrative).
  4. Set a rule that identifiers may not change when chunking changes, only when clauses are renumbered.
- **Result:** the citation check passed on the sample; auditors could trace each answer to a clause and version.
- **Side effects and caveats:**
  - the migration took several weeks, and two policies needed manual correction;
  - the mapping file became a maintained artefact with its own owner.
- **Lesson:** chunk identity must be designed separately from chunk boundaries, or a change of cutting strategy breaks every citation.

---

## Open Questions

- **What is the best way to cut documents that mix prose, tables and images?**
  - Practitioners use combinations of structure and size rules; systematic comparisons are scarce.
- **How much context should a prefix add before it stops helping?**
  - The reported gains come from short prefixes, but the right length depends on the document type.
- **Can chunk boundaries be tested without expensive human reading?**
  - Automatic checks catch some faults; the subtler failures of meaning still need reading by people.

---

## Summary

- A **chunk** is the unit that retrieval returns and a request contains; its boundaries decide which questions it can answer.
- **Fixed-size** cuts are simple but split meaning; **structure-aware** cuts follow headings, paragraphs and tables and are more complete.
- **Overlap** protects against bad cuts at a cost in duplication; **parent and child** pieces separate the unit that is matched from the unit shown.
- Keep **tables with headers**, lists with their lead-in, and figures with their captions.
- A **situating prefix** can help a chunk be interpreted; Anthropic's 2024 evaluation reported gains, from one set of tests.
- Check chunks by **reading samples**, testing hard questions and watching for duplicates.
- Keep **chunk identity** stable across re-cutting, and retire superseded pieces from the index.

---

## Self-Check

1. Define chunking and explain why the cut decides which questions a chunk can answer.
2. What must a chunk preserve, and why is its interpretability alone important?
3. Compare fixed-size and structure-aware cutting. Give one weakness of each.
4. Why does overlap help, and what does it cost?
5. Describe the parent and child design and the problem it solves.
6. Why should a table row carry its column headings?
7. What did the Anthropic 2024 study card report about a situating prefix, and what caveat applies?
8. Why is a generated prefix itself a risk?
9. List the five chunk quality checks.
10. In the regulator example, why did the threshold question fail, and which change fixed it?
11. Why should identifiers be based on clause numbers rather than on position in a file?
12. A team re-cuts its documents and all citations break. Diagnose the likely cause and propose the fix.
13. Design a set of hard questions for a document with many exceptions.

### Answer Key

1. Chunking divides a document into units that are stored, retrieved and placed in requests. A question can only be answered by a chunk that contains the facts it needs, so the cut decides coverage.
2. Coherent meaning, context (heading path and defined terms), identity (document, version, section, date) and structure (tables, lists, captions). Interpretability alone matters because a reader or model must understand a chunk without the rest of the document.
3. Fixed-size cuts are uniform but split sentences, tables and rules. Structure-aware cuts keep meaning intact but produce uneven sizes and depend on correct parsing of the structure.
4. Overlap repeats text at boundaries so a statement cut in two still appears whole somewhere. It increases the stored material and can return near-duplicates that waste budget.
5. Small child pieces are matched to the question, and their larger parent section is returned for context. This separates precision in matching from the context shown.
6. Without headings, a value in a row cannot be interpreted, for example a number without its unit or period.
7. In Anthropic's evaluation, a generated context of usually 50 to 100 tokens prepended to each chunk reduced failures, from 5.7 to 3.7 per cent for contextual embeddings alone. The figures come from one evaluation by the authors.
8. The prefix is generated by a model and can be wrong; a wrong prefix misleads retrieval and must be checked against the source and regenerated when the document changes.
9. Read a sample; check boundaries; check identities; test hard questions; check duplicates.
10. The threshold, its condition and its category were in separate pieces, so no single piece answered the question. Structure-aware cutting, with the heading path and a whole table, put them together.
11. Position-based identifiers change whenever the cutting changes, which breaks every citation. Clause numbers are tied to the document's own structure and persist across re-cutting.
12. The likely cause is that identifiers were regenerated from chunk position. Fix by making identifiers independent of cut boundaries, mapping old identifiers to new ones, and keeping identifiers stable across re-cuts.
13. Include questions that depend on an exception applying to a sub-category; a condition stated in an earlier clause; a table row that is overridden by a footnote; and a question whose correct answer is that no exception applies. Check that one piece contains each complete answer.

---

## Glossary

| Term | Meaning |
|---|---|
| Child piece | A small piece matched to a question, linked to a larger parent. |
| Chunking | Dividing a document into units for storage, retrieval and placement in requests. |
| Fixed-size cut | A division into equal lengths, without regard to the text's structure. |
| Overlap | Repeated text at the boundary between neighbouring pieces. |
| Parent piece | A larger section returned with a matched child for context. |
| Situating prefix | A short description of where a chunk sits in its document, added before indexing. |
| Structure-aware cut | A division at natural boundaries such as headings, paragraphs and table rows. |
