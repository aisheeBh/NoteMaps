# D.8. Retrieval-Augmented Generation Basics

A telecoms company (illustrative) has forty thousand pages of technical documentation, revised every quarter. Its support agents need answers that cite the current procedure for each product. No single request can hold the whole library, and pasting a guess of the relevant pages into every question is slow and unreliable.

The team builds a simple system.

When a question arrives, the system searches the documentation for passages likely to answer it, places those passages in the request, and asks the model to answer from them with citations. The model is unchanged. What changed is that the answer is built from material chosen for this question, at the moment the question is asked.

> **Definition — Retrieval-augmented generation (RAG):** a method in which a model's output is conditioned on passages that a retrieval step selects from an external collection of documents for each request, so that the model draws on current or specialised material without the material being part of its trained parameters.

**Why it matters**

- Many professional questions depend on a large, changing body of material that cannot be placed in one request.
- RAG lets the answer reflect current documents, and lets a builder show which passages were used.
- The method introduces a second system, the retriever, whose mistakes can be as damaging as the model's. A confident answer built from the wrong passage looks no different from one built from the right passage.
- RAG is therefore a combination of search, selection and generation, and each part must be designed and tested.

---

## The Origin of the Idea

**Study card — Lewis, Perez, Piktus, Petroni, Karpukhin, Goyal, Küttler, Lewis, Yih, Rocktäschel, Riedel and Kiela (2020), NeurIPS**

- **Title:** "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks" (arXiv, submitted May 2020; published at NeurIPS 2020).
- **Design:** a model combined two kinds of memory. The **parametric** memory was a pre-trained sequence-to-sequence model. The **non-parametric** memory was a dense vector index of Wikipedia, accessed by a pre-trained neural retriever.
- **Finding:** the authors reported state-of-the-art results on three open-domain question-answering tasks, and that their generation was more specific, diverse and factual than a parametric-only baseline.
- **Why it matters here:** the paper separated what a model stores in its weights from what it can look up, which is the distinction every later RAG system relies on.

**Figure 1.** The two kinds of memory described by Lewis and colleagues: knowledge in the weights, and knowledge in an index that is searched for each question. Schematic.

![Figure 1. The two kinds of memory described by Lewis and colleagues: knowledge in the weights, and knowledge in an index that is searched for each question](fig-D8-two-memories.svg)

> **Watch out:** the 2020 system was designed and evaluated for particular tasks and a fixed index. Modern systems differ in retriever, index, prompt and model, so the 2020 results describe a principle, not the performance of a present-day product.

---

## The Four Stages of a Basic System

1. **Index** — documents are split into pieces, each piece is converted into a numerical representation that captures its meaning, and the representations are stored so that similar pieces can be found quickly.
2. **Retrieve** — the question is converted into the same kind of representation, and the stored pieces most similar to it are returned. Keyword search may be combined with this, so that exact terms such as product codes are not missed.
3. **Augment** — the retrieved pieces are placed into the request, together with instructions, identifiers and the citation rule.
4. **Generate** — the model writes the answer from the request, ideally naming the pieces it used.

**Figure 2.** The four stages of a basic retrieval-augmented system, from indexing to a cited answer. Schematic.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    subgraph OFF["Offline, before questions"]
        D["Documents"]
        P["Split into pieces"]
        I["Index: stored meaning<br/>representations"]
    end
    subgraph ON["Online, for each question"]
        Q["Question"]
        R["Retrieve the most<br/>similar pieces"]
        A["Augment the request<br/>with pieces and rules"]
        G["Generate a cited answer"]
    end

    D ==> P ==> I
    Q ==> R
    I -. "searched by" .-> R
    R ==> A ==> G

    class D,P key
    class I accent
    class Q,R key
    class A key
    class G good
```

> **Definition — Embedding:** a list of numbers that represents the meaning of a piece of text, so that texts with similar meanings have similar representations.

> **Definition — Keyword ranking:** a way of scoring documents by how well their words match the words of the query. It is good at exact terms, and weaker at paraphrase.

---

## Retrieval Is the Hard Part

### Why the retriever matters

- The model can only answer from what the retriever returns. If the right passage is not returned, the model may answer from general knowledge or from a near-miss.
- A retriever can fail in two ways: it returns nothing useful, or it returns plausible but wrong passages that look relevant.
- Both failures produce confident answers. The output does not signal which failure occurred.

### Measuring retrieval

- A useful measure is whether the passage that answers the question appears among the top results returned.
- The measure must be built from real questions and known answering passages; a benchmark invented by the builder can flatter the system.
- Retrieval should be measured separately from generation, so that the source of a failure can be identified.

**Study card — Anthropic, "Contextual Retrieval" (September 2024)**

- **Setting:** the authors measured the share of cases in which the correct passage was missing from the top twenty chunks retrieved.
- **Baseline:** a failure rate of 5.7 per cent with the conventional approach.
- **Reported results:**
  - adding context generated for each chunk before embedding: failure rate reduced by 35 per cent, to 3.7 per cent;
  - adding that context to keyword indexing as well: reduced by 49 per cent, to 2.9 per cent;
  - adding reranking of the retrieved results: reduced by 67 per cent, to 1.9 per cent.
- **Mechanism:** the added context was usually 50 to 100 tokens per chunk, placed before the chunk so that a passage saying "the company's revenue grew" carries the name of the company and the period.
- **Caveat:** these figures come from one evaluation by the authors, on the collections they chose. They illustrate the size of the effect that context and reranking can have, not a general rule.

**Figure 3.** Retrieval failure rates reported in the Anthropic evaluation, from the baseline through each added step. Figures as reported by the authors for one evaluation.

![Figure 3. Retrieval failure rates reported in the Anthropic evaluation, from the baseline through each added step](fig-D8-retrieval-failure.svg)

> **Watch out:** a reduction "of 67 per cent" is a relative reduction. The absolute failure rate, from 5.7 to 1.9 per cent, is the figure that determines how many questions still fail.

---

## RAG Against Long Context

A large context window can hold more material, so a builder may ask whether retrieval is still needed.

**Study card — Li, Li, Zhang, Mei and Bendersky (2024), arXiv; "Retrieval Augmented Generation or Long-Context LLMs? A Comprehensive Study and Hybrid Approach"**

- **Design:** a comparison of retrieval-augmented generation with long-context models across several public datasets, using three recent models.
- **Finding:** with sufficient computational resources, long-context models scored higher on average. RAG remained much cheaper.
- **Proposed method:** Self-Route, which sends each query to RAG or to the long-context model based on the model's own self-reflection. The authors reported that it significantly reduced computation while keeping performance comparable to the long-context approach.
- **Interpretation:** the choice is a trade-off of quality, cost and latency, and a hybrid can be better than either alone.

**Figure 4.** A decision flow for choosing between retrieval and placing the material whole in the request. Schematic.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    Q["Question and its material"]
    S{"Does the material fit within<br/>a reliable, budgeted size?"}
    C{"Is the material large or<br/>changing too often to place whole?"}
    W{"Are many questions asked<br/>over the same material?"}
    WH["Place the material whole,<br/>with a budget and checks"]
    RG["Retrieve passages for<br/>each question, with citations"]
    HY["Hybrid: route each question<br/>and measure both"]
    M["Measure retrieval and<br/>answers separately"]

    Q ==> S
    S -- "yes" --> WH
    S -- "no" --> C
    C -- "yes" --> RG
    C -- "no" --> W
    W -- "yes" --> HY
    W -- "no" --> RG
    WH --> M
    RG --> M
    HY --> M

    class Q core
    class S,C,W key
    class WH good
    class RG accent
    class HY accent
    class M caution
```

---

## Designing a Basic System

- **Choose the unit of retrieval.** Pieces that are too small lose their context; pieces that are too large dilute relevance. The boundaries between pieces therefore decide what can be retrieved at all.
- **Keep identifiers.** Every piece must carry its document, version, section and date, so that the answer can cite it.
- **Set a top-k and a budget.** Decide how many pieces to retrieve, and ensure the total fits within the budget for the request.
- **Write the augmentation carefully.** Tell the model to answer from the pieces, to name the identifiers used, and to say when the pieces do not answer the question.
- **Evaluate in two parts.** Check whether the right piece was retrieved, and then whether the answer used it correctly.

**Figure 5.** The sequence of a single cited answer, showing where retrieval and generation each contribute. Schematic.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant U as Agent
    participant R as Retriever
    participant I as Index
    participant M as Model
    U->>R: Question about product X
    R->>I: Find the most similar pieces
    I-->>R: Pieces with identifiers and dates
    R->>M: Question, pieces, citation rule
    M-->>U: Answer naming the pieces used
    Note over R,M: Failure in R means the model never sees the answer
```

---

## Failure Modes

- **The right passage is never retrieved** — the question uses different words from the document, or the passage is split badly.
- **A near-miss is retrieved** — a similar passage from a superseded version or another product is returned, and the answer is built from it.
- **The passage is retrieved but ignored** — the model answers from general knowledge, or from the first passage rather than the decisive one.
- **The answer overreaches** — the passages say something partial, and the model states a conclusion they do not support.
- **Stale index** — the collection has changed, but the index has not been rebuilt.

> **Watch out:** a RAG system is often judged by how fluent its answers are. Fluency is not evidence of retrieval. Check the identifiers, quote the decisive passages, and test with questions whose answers are known.

---

## Worked Example (illustrative): A Failed Retrieval

- **Situation:** an agent asks about the refund rule for a bundled service (illustrative).
- **Retrieved passages:** the general refund policy and a page about a different bundle, both from the previous quarter.
- **Answer:** the model states a refund period that belongs to the other bundle, citing the general policy.
- **Diagnosis:** the correct page used a different term for the bundle, and the index was not rebuilt after the change of name. The retrieval test had used the old name.
- **Repair:** the index was rebuilt; keyword matching was added for product names; the test set was updated with the new name.
- **Conclusion:** the answer was fluent and wrong at the retrieval stage. Measuring retrieval separately is what revealed it.

---

## Case Study (illustrative): The Support Knowledge Assistant

- **Situation:** the telecoms company from the opening (illustrative) launched a RAG assistant for agents.
- **Problem:** in the first month, agents reported answers that were plausible but outdated, and two complaints reached a regulator about a misstated fee.
- **Diagnosis:**
  - the index was rebuilt monthly, but policy changes were effective immediately;
  - the top-k setting returned five pieces, and the decisive fee table was rarely among them, because tables were split into rows;
  - nobody measured retrieval separately from answers.
- **Actions:**
  1. Rebuilt the index on each publication of a policy change.
  2. Kept table rows with their headers, and added version and effective date to every piece.
  3. Built a test set of 300 real agent questions (illustrative), each with the known answering passage, and measured retrieval against it weekly.
  4. Added a rule that answers on fees must quote the passage and show its date, and must refuse if the passage is older than the latest change.
- **Result:** retrieval of the answering passage rose substantially on the internal test set; no further fee complaints were recorded in the following quarter (illustrative figures).
- **Side effects and caveats:**
  - the stricter refusal rule frustrated agents, who had to escalate more; the escalation path was staffed;
  - the test set needed updating whenever the product catalogue changed.
- **Lesson:** a RAG system is only as current and accurate as its index and its retrieval test.

---

## Open Questions

- **How should retrieval quality be measured when relevance is a matter of judgement?**
  - Test sets with known answering passages are useful, but relevance in real professional work is often disputed.
- **When does a hybrid of retrieval and long context beat either alone?**
  - Early studies suggest routing can reduce cost, but the thresholds depend on the material and the question mix.
- **How should retrieved passages from conflicting sources be weighed?**
  - Systems can retrieve both, but the rules for choosing between them are rarely tested.

---

## Summary

- **Retrieval-augmented generation** selects passages for each question from an external collection and places them in the request, so the model can answer from current or specialised material.
- Lewis and colleagues (2020) distinguished **parametric** memory in the weights from **non-parametric** memory in an index searched at answer time.
- A basic system has four stages: **index, retrieve, augment, generate**; the retriever can fail in ways that look like confident answers.
- Measure **retrieval separately from answers**, using known answering passages.
- Anthropic's 2024 evaluation reported that added context, keyword indexing and reranking each reduced retrieval failure in its tests; the figures come from one evaluation.
- Li and colleagues (2024) found that long-context models scored higher with sufficient resources, while retrieval was much cheaper; their Self-Route method routes queries between the two.
- Design units with identifiers, budget the number of passages, write the augmentation to cite and to refuse, and test the two stages separately.

---

## Self-Check

1. Define retrieval-augmented generation in your own words.
2. Distinguish parametric and non-parametric memory, as Lewis and colleagues did.
3. Name the four stages of a basic system and state what each does.
4. Why can a retriever failure produce an answer that looks just as confident as a success?
5. What is an embedding, and why is keyword ranking sometimes combined with it?
6. Describe the Anthropic evaluation's baseline and the three reported reductions.
7. Why is the caveat about the Anthropic figures important?
8. Explain why a relative reduction can be misleading for planning.
9. Summarise the finding of Li and colleagues on RAG and long-context models.
10. In the decision flow, when would you place the material whole?
11. Design a two-part evaluation for a RAG system.
12. Give three failure modes and one check for each.
13. In the telecoms case, why did keeping table rows with their headers matter?

### Answer Key

1. A method in which passages are selected from an external collection for each question and placed in the request, so the model's output draws on material not stored in its weights.
2. Parametric memory is what the model stores in its weights; non-parametric memory is an external index searched at answer time.
3. Index: convert pieces into searchable representations. Retrieve: find the pieces most similar to the question. Augment: place the pieces and rules in the request. Generate: write the answer, citing the pieces.
4. The model can only use what it receives. A near-miss or a wrong passage gives the model material that supports a confident but wrong answer, and nothing in the answer marks the failure.
5. An embedding is a list of numbers representing meaning. Keyword ranking is combined with it to catch exact terms, such as product codes, that meaning-based matching can miss.
6. A 5.7 per cent failure rate for the top twenty chunks; reductions of 35 per cent (to 3.7), 49 per cent (to 2.9) and 67 per cent (to 1.9) as contextual embeddings, contextual keyword indexing and reranking were added.
7. The figures come from one evaluation by the authors on the collections they chose. They show the scale of effect that is possible, not what a given system will achieve.
8. A 67 per cent relative reduction sounds large; the absolute change from 5.7 to 1.9 per cent is the figure that determines how many questions still fail.
9. With enough resources, long-context models scored higher on average, while RAG was much cheaper; Self-Route routed queries between the two and kept performance comparable at lower computation.
10. When the material fits within a reliable, budgeted size and is needed for many questions, or when it is small enough to place whole for each question with checks.
11. First, measure whether the answering passage is among those retrieved, using known questions and passages. Second, measure whether the answer uses that passage correctly and cites it.
12. Passage never retrieved: check question wording and splitting. Near-miss retrieved: check versions and product identifiers. Passage ignored: check the augmentation instruction and whether the decisive passage is included. Overreach: check that answers are limited to what the passages support.
13. Tables split into rows lose the column headings that give each figure its meaning, so a fee could be retrieved without the context that identifies it. Keeping headers with rows keeps the figure interpretable.

---

## Glossary

| Term | Meaning |
|---|---|
| Augment | Placing retrieved passages and instructions into a request. |
| Embedding | A list of numbers representing the meaning of a piece of text. |
| Index | A stored, searchable collection of representations of document pieces. |
| Keyword ranking | Scoring documents by how well their words match the query. |
| Non-parametric memory | Knowledge held in an external index, searched at answer time. |
| Parametric memory | Knowledge held in a model's trained weights. |
| Reranking | Reordering retrieved results with a second, more careful scoring step. |
| Retrieval-augmented generation | Conditioning a model's output on passages selected for each request. |
| Top-k | The number of retrieved pieces placed in a request. |
