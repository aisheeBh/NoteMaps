# A.8. Token Limits and Prompt Length Management

A contracts team pastes a fifty-page agreement and a schedule of amendments into a model and asks for a summary of every obligation. The reply is fluent and confident, and it covers the first half of the agreement well. It says nothing about the amendments, which were cut off at the end of the input. Nobody saw an error message. The request simply did not fit in the space the model could use, and the portion that was lost was the portion the team most needed.

> **Definition — Token budget:** the total number of tokens available for one request, which must cover the instructions, the material, any examples and the output the model is expected to produce.

> **Definition — Truncation:** the loss of text that falls outside the space a model can use in one request, so that the model does not see it at all.

**Why it matters**

- A model can use only the text that fits in its window. Anything beyond the limit is absent from the request, and the output may not reveal that absence.
- Length affects cost, speed and the attention a model can give to each part, so a longer prompt is not free even when it fits.
- Long prompts are often long because they contain material the task does not need. Managing length is therefore also a matter of relevance.
- Limits and prices differ between tools and change over time, so budgets must be planned for the tool actually used.

---

## Counting What a Request Contains

### Tokens, not words

- Length is measured in tokens. OpenAI's published guidance for English gives a rough rule of thumb of about 100 tokens to about 75 words, and about four characters to a token.
- The ratio is only an estimate. Code, tables, identifiers, numbers, legal citations and non-English text often take more tokens per word, so a document that looks modest can be expensive.
- Exact counts require the tokeniser of the model in use. A professional who needs a precise figure uses the count the tool reports or the tokeniser for that model.

> **Watch out:** a request can look short in words and still overflow the window. Pasted spreadsheets, logs and long identifiers are the usual culprits.

### The budget has four parts

A budget is not only the material. It has four parts that must fit together.

1. **Instructions and standard** — the purpose, the rules and the output requirement.
2. **Source material** — the text, data or extracts the task acts on.
3. **Examples**, if used — each example consumes budget on every request.
4. **Reserved output** — the space the answer needs. A request that fills the window leaves nothing for the reply.

**Figure 1.** A token budget shared by the instructions, the material, the examples and the reserved output (schematic).

![Figure 1. A token budget shared by the instructions, the material, the examples and the reserved output (schematic)](fig-A8-token-budget.svg)

> **Key point:** the output must be budgeted before the material is added. Planning the input alone can leave the answer with no room.

---

## Planning a Request That Is Too Long

When the material does not fit, a professional has a small set of options. Each has a cost.

- **Trim** — remove material the task does not need, such as boilerplate, repeated tables and unrelated appendices. This is the cheapest option and the one most often overlooked.
- **Divide by structure** — process the document section by section, using its headings as boundaries, and combine the results afterwards.
- **Summarise in stages** — summarise each part with the same standard, then ask for a combined answer from the summaries. The intermediate summaries must be checked, because errors in them carry forward.
- **Select relevant passages** — include only the passages that bear on the question. Here the point is only that selection reduces the budget.
- **Ask a narrower question** — a question about one clause fits where a question about the whole agreement does not.

**Figure 2.** The decision path for a request whose material does not fit the budget.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    Q0["Request with material"]
    Q1{"Does the whole request,<br/>with reserved output, fit?"}
    GO["Send the request"]
    T1{"Is some material<br/>irrelevant to the task?"}
    TR["Trim the irrelevant material"]
    Q2{"Can the task be split<br/>by section?"}
    SP["Process sections separately,<br/>then combine"]
    Q3{"Can the question be<br/>narrowed?"}
    NQ["Ask the narrower question"]
    ST["Summarise in stages<br/>and check each stage"]

    Q0 ==> Q1
    Q1 -- "yes" --> GO
    Q1 -- "no" --> T1
    T1 -- "yes" --> TR
    TR -. "measure again" .-> Q1
    T1 -- "no" --> Q2
    Q2 -- "yes" --> SP
    Q2 -- "no" --> Q3
    Q3 -- "yes" --> NQ
    Q3 -- "no" --> ST

    class Q0 core
    class Q1,T1,Q2,Q3 key
    class TR,NQ detail
    class SP accent
    class ST caution
    class GO good
```

---

## Why Length Affects Quality, Not Only Fit

- Material that fits can still be used unevenly. Information placed in the middle of a long input can receive less use than information near the start or end, a point that matters more as inputs grow.
- Long prompts also contain more places for an instruction to be lost among material. A repeated constraint near the output is a simple remedy.
- Longer prompts tend to hide the purpose. A reader, human or model, who must search through pages for the task may act on the wrong part.

**Figure 3.** How output quality can change with input length, as a schematic pattern rather than a measured curve.

![Figure 3. How output quality can change with input length, as a schematic pattern rather than a measured curve](fig-A8-length-quality.svg)

> **Watch out:** a prompt that is "long enough" by token count can still be too long to use well. Test the same task with a shorter and a longer version of the material before deciding how much to include.

---

## Worked Example (Illustrative): Summarising an Amended Agreement

**Situation:** the contracts team must summarise the obligations in a 50-page agreement and its amendments, for a reviewer who needs them within a day.

1. **Measure:** the agreement and amendments together are far above the budget for a single request once the instructions and reserved output are added.
2. **Trim:** the appendices of standard definitions and the repeated signature blocks are removed; the team keeps a note that they were excluded.
3. **Divide:** the agreement is split by clause group, with each group summarised against the same standard: obligation, party, deadline, consequence of breach.
4. **Include the amendments in full:** the amendments are short and every one is relevant, so they are sent in one piece, placed at the end of the request with a note to check them against the summaries.
5. **Combine and check:** the section summaries are combined into one table. The reviewer checks each deadline against the source clause, and the amendments are checked against the table.
6. **Record:** the method, the excluded material and the check results are recorded with the prompt version.

> **Example:** the final summary covers every clause group and every amendment, and it states what was excluded and why.

> **Remember:** a long document is managed by a method that is written down, not by hoping that the whole fits.

**Figure 4.** Stages of processing a long agreement, with the check that follows each stage.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    A["Measure against the budget"]
    B["Trim excluded material<br/>and record it"]
    C["Summarise each clause group<br/>with one standard"]
    D["Send amendments whole<br/>with a check note"]
    E["Combine into one table"]
    F["Check deadlines and<br/>amendments against source"]

    A ==> B ==> C ==> D ==> E ==> F

    class A core
    class B detail
    class C key
    class D accent
    class E key
    class F good
```

---

## Common Length Mistakes

- **Filling the window.** The material uses all the budget and the answer is cut short.
- **Pasting everything.** Irrelevant pages dilute the request and increase cost.
- **Summarising without a standard.** Each section is summarised in a different style, and the combined result is hard to use.
- **Trusting a stage summary.** An omission in an early summary is invisible in the final answer.
- **Forgetting repeated costs.** Examples and long instructions are sent with every request, so their cost multiplies with use.

> **Remember:** length is a design variable, to be measured against the task and the budget, not a sign of thoroughness.

**Figure 5.** How a single early omission travels through a staged summary to the final answer.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S1["Clause 14 omitted<br/>from its stage summary"]
    S2["Combined table<br/>has no row for clause 14"]
    S3["Final answer reads<br/>complete and fluent"]
    R["Reviewer compares the table<br/>with the source clauses"]
    OK["Omission found<br/>and the stage redone"]

    S1 ==> S2 ==> S3
    S3 -. "without a source check" .-> X["Omission reaches the reader"]
    S3 ==> R ==> OK

    class S1,S2 caution
    class S3 detail
    class X caution
    class R key
    class OK good
```

---

## Budgeting a Request on Paper (Illustrative)

Suppose a tool has an illustrative window of 8,000 tokens. A team plans a request as follows: the instructions and standard take about 800 tokens, two examples take about 1,200, and the reserved output takes about 1,500. Those 3,500 tokens leave 4,500 for the material.

- **The material:** the agreement and its amendments together are estimated at 14,000 tokens.
- **The gap:** the material exceeds the space by about 9,500 tokens before anything else is counted.
- **The options:** removing the examples frees 1,200 tokens but removes the pattern; trimming the appendices may free a few thousand; dividing the agreement by clause group lets each part fit beside the instructions and the reserved output.

The arithmetic is simple, but it is usually skipped. Writing the budget down before the request is sent turns a vague sense of "a lot of text" into a number that can be checked and revised.

> **Formula — Budget check:** instructions plus examples plus reserved output plus material must be no greater than the window. If the left side is larger, the request must change before it is sent.

### Dividing material without losing its boundaries

- When a document is divided, a clause that straddles a boundary can be split between two parts and read by neither.
- A small overlap between consecutive parts, with the overlapping text repeated at the start of each, allows boundary text to be read whole.
- The overlap adds cost, so it should be only as large as the boundaries require.

### Material that is heavy in tokens

Some material takes more tokens for the same number of words.

- Tables of codes, identifiers and numbers, where each entry may split into several tokens.
- Source code and markup, which contain many short symbols.
- Text in languages and scripts the tokeniser has seen less often, where the ratio of tokens to words differs from English.
- Repeated boilerplate, which costs tokens without adding information.

> **Watch out:** the words-to-tokens ratio is a planning figure, not a measurement. Measure the actual material with the tool's own count before deciding how to divide it.

## Open Questions

- **How should budgets be planned when limits and tokenisers change?**
  - Planning for a single tool may not transfer. Whether there is a stable way to describe length across tools is not settled.
- **When does splitting a document lose more than it saves?**
  - Dividing text can lose cross-references and shared definitions. The point at which the loss outweighs the gain depends on the document.
- **How should quality be checked after summarising in stages?**
  - Checking the final summary alone may miss errors introduced early. Systematic methods for tracing errors through stages are still being developed.

---

## Summary

- A **token budget** must cover the instructions, the material, any examples and the reserved output.
- **Truncation** removes text beyond the window, and the output may not show that anything is missing.
- Length is measured in tokens, and the words-to-tokens ratio varies with content; exact counts come from the tokeniser in use.
- Plan the output before the input, and count the examples and instructions as well as the material.
- When material does not fit, trim, divide by structure, summarise in stages, select relevant passages or narrow the question.
- Length affects use as well as fit; test shorter and longer versions of the material.
- Record the method, what was excluded and the checks made, so the result can be reviewed.

---

## Self-Check

1. Define token budget and truncation. Why can truncation be hard to notice?
2. Using the rough guidance of about 100 tokens to 75 English words, estimate the tokens in a 3,000-word document. Why is the estimate unreliable for a table of codes?
3. List the four parts of a token budget and explain why the reserved output comes first in planning.
4. Name the five options for a request that does not fit, and give the main cost of each.
5. Why is trimming usually the first option, and what should be recorded when material is removed?
6. What is the risk of summarising sections without a shared standard?
7. Explain how an error in an early stage summary can survive into the final answer.
8. Why are examples and long instructions a cost that multiplies with use?
9. How does input length affect use of material, beyond whether the material fits?
10. In the worked example, why were the amendments sent whole rather than summarised?
11. A team proposes sending the entire document collection in every request "to be safe". Give two objections.
12. Describe how you would test whether a shortened version of a document still supports the same answer.

### Answer Key

1. A token budget is the total number of tokens available for one request, covering instructions, material, examples and output. Truncation is the loss of text beyond the window. It is hard to notice because the model answers from what it received and the output is often fluent.
2. Roughly 4,000 tokens, since 3,000 words at about 100 tokens to 75 words gives about 4,000. The estimate is unreliable for codes because short, unusual strings often split into many tokens, so the true count can be much higher.
3. Instructions and standard, source material, examples and reserved output. The reserved output comes first in planning because the answer needs room, and planning only the input can leave none.
4. Trim, divide by structure, summarise in stages, select relevant passages and narrow the question. Trimming risks losing needed material if done carelessly; dividing risks losing cross-references; staged summaries risk carrying errors forward; selection risks omitting relevant passages; narrowing risks answering a smaller question than the one asked.
5. It is cheap and reduces the material without changing the task. The removed material and the reason should be recorded so that the exclusion can be reviewed.
6. Each section would be summarised differently, so the combined result is inconsistent and hard to check or use.
7. An early summary that omits a clause will pass that omission to the combined answer, and the final summary will not show that the clause was ever missing.
8. They are sent with every request, so the same cost recurs across all uses of the prompt.
9. Material that fits may still be used unevenly, with information in the middle of a long input receiving less attention than information near the start or end. Long prompts also hide the purpose and make instructions easier to lose.
10. The amendments were short and each was relevant, so summarising them would risk losing detail, while sending them whole kept their wording available for checking.
11. First, it may exceed the window and cause truncation without anyone noticing. Second, it adds irrelevant material that dilutes the task and raises cost on every request.
12. Create a shortened version with the irrelevant material removed, run both versions on the same questions several times, and compare the answers against the source. If the shortened version gives the same supported answers, the removed material was not needed for those questions.

---

## Glossary

| Term | Meaning |
|---|---|
| Context window | The maximum amount of text, in tokens, a model can use in one request. |
| Reserved output | Budget set aside for the model's answer so that the input does not fill the window. |
| Staged summarising | Summarising parts of a document with one standard and then combining the summaries. |
| Token budget | The total tokens available for instructions, material, examples and output in one request. |
| Token | A unit of text, often part of a word, that a model reads and produces. |
| Tokeniser | The procedure that splits text into tokens for a particular model. |
| Truncation | Loss of text outside the window, so the model does not see it. |
