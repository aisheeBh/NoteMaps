# G.1. Why Output Format Matters for Workflows

**Illustrative scenario.** A programme manager asks an AI assistant to summarise six customer interviews. The reply is accurate and well written, but it arrives as one flowing essay. The team needs the findings in a shared tracker with one row per theme. A colleague spends most of the afternoon reshaping the text by hand, drops a caveat about one interviewee along the way, and pastes a count into the wrong column. Nothing in the content was wrong. The shape was the problem.

> **Definition — Output format:** the shape of a model's reply, including its layout, the markup that carries its structure, the order of its parts, the labels and delimiters it uses, and whatever surrounds the main content, such as a preamble or a closing offer.

> **Definition — Downstream consumer:** any person or program that takes an output and does something with it next, such as reading it, checking it, importing it or passing it to another prompt.

**Why it matters**

- Every output is handed on. Its format decides whether the next step can use it at all.
- Format is the cheapest property to specify before a request and among the most expensive to repair afterwards.
- An unspecified shape varies between runs, so a process built around one reply can fail on the next.
- Formatting work is often invisible. It is done quietly by people or by brittle scripts, and its errors are rarely recorded.
- A format chosen for its consumer makes outputs easy to check, compare and reuse.

---

## The Output Is Part of the Result

### What "format" covers

- **Layout** — paragraphs, lists, headings and grids of values.
- **Markup** — symbols that carry structure, such as heading marks, bullet markers, quotation marks and brackets.
- **Order** — where the answer sits relative to the reasoning, the caveats and the sources.
- **Labels and delimiters** — the names attached to values and the characters that separate them.
- **Surroundings** — greetings, preambles, sign-offs and offers of further help.

> **Watch out:** the surroundings are the most overlooked part of a format. A program that expects a bare value fails on "Here is the value:" just as surely as it fails on a wrong value.

### Why shape and content cannot be separated cleanly

- A list invites the reader to treat its items as independent; a paragraph invites them to connect the items. The shape therefore changes what the reader concludes, not only how the reply looks.
- Structure also reveals or hides gaps. A grid with an empty cell shows that a fact is missing, while a sentence can skip the same fact without any sign.
- Shape decides what the reader is likely to notice. A caveat in a closing sentence is easy to miss; the same caveat in its own labelled line is hard to overlook.

**Figure 1.** Where one model output is handed on, and what each mismatch of shape does at the point of use (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    R["Request with a stated<br/>output shape"]
    M["Model output"]
    H1["Person skims<br/>for the answer"]
    H2["Person checks<br/>each claim"]
    P1["Program reads<br/>fixed fields"]
    P2["Next prompt reads<br/>a labelled section"]
    C1["Mismatch: reshaped<br/>by hand, caveats lost"]
    C2["Mismatch: parse error<br/>or silent data loss"]
    C3["Mismatch: next step<br/>misreads its input"]

    R ==> M
    M ==> H1
    M ==> H2
    M ==> P1
    M ==> P2
    H2 -- "shape unclear" --> C1
    P1 -- "shape changed" --> C2
    P2 -- "heading moved" --> C3

    class R core
    class M key
    class H1,H2,P1,P2 detail
    class C1,C2,C3 caution
```

---

## Who Receives an Output

Four kinds of consumer appear in most professional workflows. Each needs something different first, and each is damaged by a different kind of shape.

### People who skim

- **Need:** the answer or decision first, and headings they can scan in seconds.
- **Harm:** a conclusion buried in the fifth paragraph, or a long undivided block with no visible joints.
- *e.g.* a director reading a status update between meetings looks for the decision and the date, and stops reading when neither appears near the top.

### People who check

- **Need:** each claim separated from its evidence, and a visible line between what came from a source and what was inferred.
- **Harm:** claims fused with their support in one sentence, or a reply that presents guesses in the same confident register as facts.
- *e.g.* a reviewer verifying a market-size statement needs to see which document the number came from, not just the number.

### Programs that parse

- **Need:** fixed field names, fixed order and fixed delimiters, every time.
- **Harm:** an introductory sentence, a renamed field, or a value containing the delimiter character.
- *e.g.* an import script that expects four columns fails, or worse, shifts every value one column to the right, when one answer contains an unquoted comma.

### Later prompts in a chain

- **Need:** stable, labelled sections that the next instruction can refer to.
- **Harm:** a heading that changes from run to run, so the following step searches for text that is no longer there.
- *e.g.* a second prompt asked to "use the risks heading" receives a reply with the risks under a new heading and produces a summary of nothing.

| Consumer | What it needs first | What breaks it |
|---|---|---|
| Skimming reader | The answer, then support | Conclusion buried; no visible structure |
| Checking reviewer | Claims joined to sources | Fused claims; unmarked inference |
| Parsing program | Exact names, order and delimiters | Preambles; renamed fields; unescaped delimiters |
| Next prompt in a chain | Stable labelled sections | Headings that move or change between runs |

**Figure 2.** One output, four consumers and the shape each one needs (schematic).

![Figure 2. One output, four consumers and the shape each one needs (schematic)](fig-G1-four-consumers.svg)

> **Key point:** a single reply usually serves several consumers at once. Specify the shape for the consumer that cannot adapt, which is almost always the program or the next step rather than the person.

---

## The Hidden Cost of Reshaping

### Reshaping is real work

- Turning an essay into rows, or a list into a grid, takes time that the reader rarely records.
- Reshaping by hand also changes the content. Caveats are dropped, figures are rounded, and attributions disappear because the person reshaping is looking only at the fields they need.
- The cost is therefore paid twice: once in time, and again in the quality of what reaches the next stage.

### Reshaping by script is brittle

- A script written for last week's shape fails on this week's, often without a clear message.
- A script that tolerates variation can hide real problems, because it quietly accepts an output that has lost a field.
- Either way, the team must maintain a parser for the output of a system whose output it does not control.

### Reshaping at scale multiplies errors

- One output reshaped by hand is an inconvenience. Several hundred outputs reshaped by hand form a process with its own error rate.
- Error rates in manual copying are rarely measured, so the team does not know how much data it has lost.

**Figure 3.** The reshaping loop that follows an output whose shape does not fit the next step (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant W as Writer
    participant M as Model
    participant D as Downstream step
    W->>M: Request a summary, shape not stated
    M-->>W: Fluent paragraphs with findings mixed together
    W->>W: Reshape into the tracker by hand
    W->>D: Import the reshaped rows
    D-->>W: Rejected, one field is missing
    W->>M: Ask again for the same content in tracker form
    M-->>W: Different row order and new wording
    W->>D: Import again, with manual checks
```

**Figure 4.** The costs that an unspecified output shape creates, grouped by type (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
mindmap
  root["Costs of an unspecified shape"]
    time["Time spent reshaping"]
      manual["Rewriting by hand"]
      repeat["Repeated for every output"]
    errors["Errors created in reshaping"]
      dropped["Caveats dropped"]
      moved["Values in the wrong column"]
    trust["Loss of trust"]
      untraceable["Claims cannot be traced"]
      drift["Shape changes between runs"]
```

### Worked example (illustrative): the same interviews, two requests

- **Request A:** "Summarise these six interviews for the team."
  - Output: four paragraphs with the themes mixed into the prose.
  - Next step: a person extracts themes and counts into a tracker; the counts are guessed from memory.
- **Request B:** "For each theme, give the theme name, how many interviewees raised it, one supporting quotation from the transcript and any caveat in its own labelled line. Use the same labels for every theme."
  - Output: one labelled block per theme.
  - Next step: a person pastes each block into a tracker row; the caveat has its own label and is kept.
- **Conclusion:** both replies are fluent. Request B costs more words to specify, and it removes the reshaping step that Request A leaves to chance.

> **Watch out:** a request that asks for a complete answer without naming its shape pays the reshaping cost later, when the next person is least able to do it well.

---

## Format Changes What Is Produced

The formatting of the prompt itself can change results, so output format cannot be treated as a cosmetic last step.

**Study card — Sclar, Choi, Tsvetkov and Suhr (ICLR 2024), "Quantifying Language Models' Sensitivity to Spurious Features in Prompt Design"**

- **Design:** small formatting changes were made to few-shot prompts, and accuracy was measured as model size, the number of examples and instruction tuning were varied.
- **Results:**
  - small formatting changes produced accuracy differences of up to 76 points for LLaMA-2-13B;
  - the sensitivity persisted across the changes in model size, number of examples and instruction tuning.
- **Conclusion:** the authors recommend reporting a range of results across plausible formats, rather than a single score for one chosen format.

> **Definition — Spurious feature:** a surface property of a prompt, such as its layout or punctuation, that does not change the meaning of the task but can still change the model's behaviour.

- **Implication for the writer:** the format of the instructions, examples and labels is part of the specification. If it matters for results, it matters for workflows too, because the same prompt will be reused.
- **Practical response:** when a result depends on a format, test two or three reasonable formats before trusting the winner, and record which format produced which result.

---

## Designing Format Around the Workflow

### Start from the consumer

- Name the consumer before writing the request: a person who skims, a person who checks, a program, or the next prompt.
- Ask what that consumer fears most: a missing field, an unsourced claim, a failed import, a broken reference.
- Let that fear decide which part of the shape is fixed and which part may vary.

### Write the shape at the point of request

- State the shape in the request itself, not in a later correction.
- Name the parts, their order and their labels, and say what must not appear outside them.
- Where the shape has an exact form, give one short example of it so that the model is not left to guess the layout.

### Decide what must be checkable

- Some properties can be checked by a person reading quickly; others need a program.
- A property that a program must check should be stated so that it can be tested, such as "each theme has exactly one label line" rather than "keep the format consistent".
- A property that cannot be checked mechanically needs a named reviewer and a sampling plan.

### Test across several runs

- A single good reply shows that the format is possible, not that it is reliable.
- Run the same request several times, on different inputs, and compare the shapes as well as the content.
- Keep a short record of the request, the inputs and the failures, so that the format can be improved on evidence.

**Figure 5.** A workflow for specifying output shape from the consumer backwards (schematic).

![Figure 5. A workflow for specifying output shape from the consumer backwards (schematic)](fig-G1-shape-workflow.svg)

> **Mnemonic — CRAFT:** **C**onsumer named, **R**eshaping cost estimated, **A**udit need stated, **F**ormat written into the request, **T**ested over several runs.

> **In practice:** a workflow team keeps one line per recurring output in a shared document: who receives it, what they do next, and which shape it must keep. The line is the specification, and it is cheap to revise when the next step changes.

---

## Case Study (illustrative): The Interview Tracker That Did Not Import

- **Situation:** a product research team (illustrative) used an AI assistant each week to summarise customer interviews. The summaries were pasted into a tracker that a planning tool imported every Monday.
- **Problem:** about one week in three the import failed. Staff then spent the morning correcting rows, and once a theme was attributed to the wrong product line for a month before anyone noticed.
- **Diagnosis:**
  - the request asked for "a clear summary", which allowed the model to choose its own layout each week;
  - the summaries sometimes opened with a sentence of thanks, which the import read as a theme;
  - theme names varied in wording, so the same theme was recorded under three labels;
  - nobody checked the shape before importing.
- **Actions:**
  1. The request was rewritten to state the exact labels, their order and the rule that the reply contains nothing outside them.
  2. One example block was added, with a fictional interview theme, so the layout was not left to chance.
  3. A short shape check was added before import, covering the labels and the count of theme blocks.
  4. The team reviewed a sample of five replies each week for six weeks.
- **Result (illustrative):** the failed imports stopped after the rewrite. Reviewers found two replies with a claim that was not in the transcripts, which the team then addressed through its checking step.
- **Side effects:** the rigid layout made some interviews with unusual findings harder to record, so the team added a labelled "other observations" block.
- **Lesson:** the shape of the output is part of the workflow's design. An unstated shape is a hidden dependency, and a dependency that nobody tests will fail in the most expensive place.

---

## Open Questions

- **How far does format sensitivity carry over to newer models and newer prompts?**
  - The study cited examined a particular set of models and formats; how large the effect is for current systems is not settled.
- **Where is the line between a format preference and a format requirement?**
  - A request for "bullets" may be a convenience for the reader or a hard requirement of a parser, and the request itself does not say which.
- **Should the shape serve the reader or the machine when both are served by one output?**
  - Serving both well is possible in some cases and impossible in others, and the trade-off depends on how the output is used next.

---

## Summary

- The **output format** is the shape of a reply: its layout, markup, order, labels, delimiters and surroundings.
- Every output has a **downstream consumer**, and each kind of consumer needs a different shape first.
- Skimming readers need the answer early; checkers need claims joined to evidence; programs need exact names and order; later prompts need stable labelled sections.
- An unspecified shape creates hidden reshaping work, which introduces errors and is rarely measured.
- The prompt's own formatting can change results. In the study cited, small formatting changes produced accuracy differences of up to 76 points for one model.
- The practical response is to test reasonable formats, report the range, and record which format produced which result.
- Specify the shape for the consumer that cannot adapt, usually the program or the next step.
- State the shape in the request, give one short example of it, and decide in advance what must be checked.
- Test a format over several runs and several inputs, because a single good reply shows only that the format is possible.

---

## Self-Check

1. What are the five parts of an output's format, and which of them is most often overlooked?
2. Why does a list change what a reader concludes, even when its content matches a paragraph?
3. Name the four kinds of downstream consumer and state the first thing each one needs.
4. A reviewer can see a number but not the source it came from. Which consumer is affected, and what shape would fix the problem?
5. Explain why a script written for last week's output can fail silently on this week's.
6. Describe the reshaping loop that follows a fluent reply whose shape does not fit the next step. Where does the cost enter, and where could it have been prevented?
7. What did Sclar and colleagues find about formatting changes in few-shot prompts, and what do they recommend?
8. Define a spurious feature and give an example of one in a prompt that a writer might change without thinking.
9. A team's output works in a demonstration but fails in a weekly import. Which two checks would you add first, and why?
10. How would you decide whether the shape of an output should serve a person or a program when both use it?
11. A request asks for "a clear summary". Rewrite it so that a program could check its shape, and explain what you have fixed.
12. Why does testing across several runs matter more than a single well-formatted reply when a process depends on the output?

### Answer Key

1. The five parts are layout, markup, order, labels and delimiters, and surroundings. Surroundings, such as preambles and sign-offs, are most often overlooked because they look harmless to a person but break a program that expects a bare value.
2. A list signals that items stand alone, so the reader does not look for connections between them. A paragraph signals that its sentences are linked. The shape therefore shapes the inference the reader draws.
3. Skimming readers need the answer or decision first; checking reviewers need claims joined to their sources; parsing programs need exact field names, order and delimiters; later prompts need stable labelled sections.
4. The checking reviewer is affected. The shape that fixes it is one in which each claim carries its source in a labelled place, so that the reviewer can trace it without searching.
5. A script that matches fixed positions or headings will read the wrong value, or no value, when the layout changes slightly. Some scripts also accept missing fields without complaint, so the error is silent.
6. The cost enters at the reshaping step, where a person rewrites a fluent reply into rows. It could have been prevented by stating the shape in the first request, so that the reply was already in row form.
7. Small formatting changes in few-shot prompts produced accuracy differences of up to 76 points for LLaMA-2-13B, and the sensitivity persisted across model size, number of examples and instruction tuning. The authors recommend reporting a range across plausible formats.
8. A spurious feature is a surface property of a prompt that does not change the meaning of the task but can change behaviour, such as the layout of examples or the choice of punctuation around labels. A writer might change the label punctuation during editing without realising that it matters.
9. Add a shape check before import, covering the labels and the count of required blocks, and add a sample review of replies from several runs. The demonstration used one good reply; the import fails on the variation that the demonstration did not show.
10. Identify which consumer cannot adapt. If a program must read the output, its needs set the fixed shape; a person's needs can then be met by labels and headings inside that shape. If neither can adapt, split the output into two parts.
11. For example: "Reply with the headings 'Decision', 'Reasons', 'Risks' and 'Next step', in that order, each followed by a bulleted list. Include nothing before the first heading or after the last list." This fixes names, order and boundary, so each part can be checked.
12. A process runs the output many times, so a rare shape variation will eventually reach the next step. A single good reply shows the format is possible; several runs across different inputs show how often it holds.

---

## Glossary

| Term | Meaning |
|---|---|
| Delimiter | A character or sequence that separates values or fields within an output. |
| Downstream consumer | Any person or program that takes an output and uses it next. |
| Output format | The shape of a model's reply, including layout, markup, order, labels and surroundings. |
| Reshaping cost | The time and error risk of converting an output into the shape the next step needs. |
| Shape check | A test that confirms an output has the required labels, order and parts before it is used. |
| Spurious feature | A surface property of a prompt that does not change the task's meaning but can change the model's behaviour. |
