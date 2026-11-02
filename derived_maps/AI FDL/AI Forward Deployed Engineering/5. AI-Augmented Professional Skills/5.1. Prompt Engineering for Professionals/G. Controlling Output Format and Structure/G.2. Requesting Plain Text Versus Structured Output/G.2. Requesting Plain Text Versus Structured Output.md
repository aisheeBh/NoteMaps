# G.2. Requesting Plain Text Versus Structured Output

In an illustrative case, a support analyst asks an AI assistant to classify two hundred customer messages by sentiment and urgency. One reply is a warm paragraph describing the messages in general terms. Another is a JSON object preceded by a sentence of introduction. A third is a bulleted list in which "urgent" is spelt three different ways. Each reply answers the question, but only one can feed the dashboard without rework, and the request never said which kind of output was wanted.

> **Definition — Plain text output:** a reply whose structure is carried by sentences and paragraphs, without markup or delimiters that a program is expected to read.

> **Definition — Structured output:** a reply whose parts follow a defined pattern of names, positions or delimiters, so that a person or program can locate each value without interpreting the prose around it.

> **Definition — Constrained decoding:** generation in which, at each step, only the next tokens that keep the output valid under a stated pattern or grammar may be chosen.

**Why it matters**

- The choice between prose and structure decides who or what can use the reply without further work.
- A structure that is only requested can be ignored, partly followed or followed with extra material added around it.
- Plain text is more forgiving for people, but it hides errors that a parser would catch at once.
- Structure is more brittle, but it makes absences visible: a missing value is an empty field, not a sentence that quietly skipped the point.
- The request should name the form, because the model cannot know whether a reader or a program comes next.

---

## Two Kinds of Output, and the Middle Ground

### Plain text

- **Strength:** flexible, read directly, and able to carry nuance, qualification and connected argument.
- **Weakness:** a program cannot locate values reliably, and errors are hard to see in fluent prose.
- *e.g.* a risk memo written as three paragraphs, where the owner of each risk appears somewhere in the second sentence.

### Structured text

- **Strength:** each value has a named place, so parsing, comparison and storage are direct.
- **Weakness:** small deviations break it. One extra sentence before the data can stop a parser, and the form constrains what each value can say.
- *e.g.* a JSON object with fixed keys, or a set of labelled fields in a fixed order.

### Delimited text: the middle ground

- Delimited text is plain text with rules. RFC 4180 (IETF, 2005), an informational document on comma-separated values, allows fields to be enclosed in double quotes and allows an optional header line to state the field names.
- A value that contains a comma is safe only when it is quoted. Without quoting, one sentence with a comma splits into two fields and shifts every value after it.
- Labelled sections and short labelled lines sit between these two forms. They suit people who will read the reply and also copy parts of it into another system.

**Figure 1.** Choosing between plain text, a labelled middle form and a structured form, depending on who or what reads the reply (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    A["A reply is needed<br/>for a stated purpose"]
    Q1{"Will a program<br/>read the reply?"}
    Q2{"Will a person copy<br/>values elsewhere?"}
    Q3{"Does the reply need<br/>connected reasoning?"}
    S["Structured form with<br/>named fields"]
    L["Labelled sections<br/>with short lines"]
    P["Plain prose<br/>with clear headings"]
    R["Free reasoning first,<br/>then a format step"]
    V["Shape checked<br/>before use"]

    A ==> Q1
    Q1 == "yes" ==> Q2
    Q1 -- "no" --> Q3
    Q2 -- "yes" --> S
    Q2 -- "no" --> L
    Q3 -- "yes" --> R
    Q3 -- "no" --> P
    S ==> V
    L ==> V

    class A core
    class Q1,Q2,Q3 key
    class S,L good
    class P detail
    class R accent
    class V good
```

### Choosing a form

The four common forms differ on the attributes that matter most, so the comparison below is genuine rather than decorative.

| Form | Easy for a person to read | Easy for a program to parse | Typical failure |
|---|---|---|---|
| Paragraphs | High | Very low | Values buried in sentences; inconsistent wording |
| Labelled sections | High | Medium | Labels reworded between runs |
| Delimited rows | Medium | High | Unquoted delimiter inside a value |
| JSON object | Medium | High | Text added before or after the object |

> **Key point:** a form is chosen for the reader who comes next. If nobody and nothing will transfer the reply, plain prose is usually the better request.

---

## When Plain Text Is the Right Request

- **Explanation and argument**, where the connections between claims are the content.
- **Judgement**, where the reader needs the reasons as well as the verdict.
- **Customer-facing or persuasive text**, where a structured layout would feel mechanical.
- **Replies read directly and then discarded**, where no later step depends on finding a value.

## When Structure Is the Right Request

- **Batch work**, where the same fields must be produced for hundreds of items.
- **Comparison**, where values must line up across items.
- **Import** into a system that expects named fields.
- **Audit**, where each value should be traceable to a named place in the reply.
- **Chained prompts**, where a later instruction will refer to a particular value.

### Worked example (illustrative): classifying a batch of messages

1. **Define the output.** One record per message, with a message identifier, a sentiment label, an urgency label and a one-line reason.
2. **Fix the labels.** Sentiment is one of three named values; urgency is one of two. Anything else is an error.
3. **State the missing value.** If a message does not show a sentiment, the field carries a stated token rather than being left out.
4. **Forbid extra material.** Nothing appears before the first record or after the last.
5. **Check the result.** Count the records, confirm the identifiers and reject any label outside the list.

> **Watch out:** a rule such as "return the results" leaves open the field names, the order, the missing-value treatment and whether any text may surround the data. Each open point becomes a difference between runs.

---

## Asking for Structure in Words

A structure that is only named is easily half-followed. A better request does five things.

- **Names the form** — "a numbered list of records" or "one labelled block per theme".
- **Gives one example** of the form, using invented content, so that the layout is shown rather than guessed.
- **States the fixed labels** and the values each label may take.
- **States the boundary** — what may and may not appear outside the form.
- **States the missing-value rule** — the exact token to use when a value is unavailable.

**Figure 2.** Ways a requested structure fails, and the rule that prevents each failure (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    A["Request names a structure<br/>but not its rules"]
    B["Preamble before the data"]
    C["Closing remark after the data"]
    D["Keys renamed or reordered"]
    E["Missing value written as a<br/>blank, a dash or nothing"]
    F["Value contains the delimiter"]
    G["Parser error or silent shift"]
    H["Boundary and missing-value<br/>rules added to the request"]
    I["Shape checked before use"]

    A ==> B
    A ==> C
    A ==> D
    A ==> E
    A ==> F
    B --> G
    C --> G
    D --> G
    E --> G
    F --> G
    G ==> H
    H ==> I

    class A core
    class B,C,D,E,F detail
    class G caution
    class H key
    class I good
```

> **Watch out:** asking for "clean JSON" or "only the table" is an instruction about appearance. It does not settle whether a fenced code block counts as part of the output, which keys are required, or what a missing value should look like.

Anthropic's documentation on prompts describes XML-style tags as a way to separate instructions, examples and context, which can reduce misinterpretation and make sections easier to edit. The same guidance notes that asking for tags in the reply makes the reply easier to post-process. Tags are one labelled form among several, and the same five elements apply to them.

---

## Reasoning Under Format Restriction

Structure has a cost when the task needs careful reasoning. Forcing an answer into a fixed shape can take capacity away from the thinking that produces it.

**Study card — Tam, Wu, Tsai, Lin, Lee and Chen (2024), "Let Me Speak Freely? A Study on the Impact of Format Restrictions on Performance of Large Language Models" (EMNLP 2024 Industry Track)**

- **Design:** the study examined performance on reasoning tasks under format restrictions of differing strictness.
- **Results:**
  - reasoning ability declined significantly under format restrictions;
  - stricter format constraints generally produced greater performance degradation on reasoning tasks.
- **Conclusion:** the form requested can change the quality of the reasoning, not just its presentation, so format requirements should be tested against the task they are meant to serve.

> **Watch out:** a reply that is perfectly formatted is not evidence that its reasoning was sound. A tidy grid can carry a wrong inference in every cell.

**Figure 3.** The reported relationship between format strictness and reasoning performance, with a hypothetical design shown for comparison (schematic; not plotted from data).

![Figure 3. The reported relationship between format strictness and reasoning performance, with a hypothetical design shown for comparison (schematic; not plotted from data)](fig-G2-reasoning-curve.svg)

### A design to test, not a finding

- **Separate the two jobs.** Let the model reason in free text, then request the structured form in a second step that uses only the reasoning already produced.
- **Check the conversion.** The second step can still change the answer, so compare the structured result with the free-text answer.
- **Test on your own task.** The benefit, if any, depends on the task, the model and the form. This is a suggestion to test, and the study cited does not establish it.

**Figure 4.** A two-stage design that reasons first and formats afterwards, with a comparison at the end (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant W as Writer
    participant M as Model
    participant C as Checker
    W->>M: Stage one, reason freely about the case
    M-->>W: Reasoning and a plain answer
    W->>M: Stage two, fill the agreed fields from that answer only
    M-->>W: Structured fields
    W->>C: Compare fields with the plain answer
    C-->>W: Mismatches listed for review
```

---

## Enforcing a Structure Rather Than Requesting It

A request expresses a preference. An enforcement mechanism restricts what can be produced. The difference matters most when a program depends on the form.

### Constraining each token

**Study card — Willard and Louf (2023), "Efficient Guided Generation for Large Language Models" (arXiv 2307.09702)**

- **Design:** generation is constrained by regular expressions and context-free grammars. The approach uses a finite-state machine formulation and an index built over the model's vocabulary.
- **Results:**
  - the method is model-agnostic;
  - it is implemented in the open-source Outlines library;
  - the authors state that it adds little overhead to token generation.
- **Conclusion:** the shape of an output can be enforced during generation, so that invalid continuations are never chosen, rather than checked only after the reply is complete.

**Figure 5.** One generation step, unconstrained and constrained by a structure rule, using invented candidate tokens (schematic).

![Figure 5. One generation step, unconstrained and constrained by a structure rule, using invented candidate tokens (schematic)](fig-G2-constrained-step.svg)

### Grammars for information tasks

**Study card — Geng, Josifoski, Peyrard and West (2023), "Grammar-Constrained Decoding for Structured NLP Tasks without Finetuning" (EMNLP 2023)**

- **Design:** formal grammars describe the output space for information extraction, entity disambiguation and constituency parsing, and grammar-constrained language models are compared with unconstrained ones.
- **Results:** grammar-constrained language models substantially outperform unconstrained ones, and in the tasks studied they can beat task-specific finetuned models.
- **Conclusion:** a formal description of the permitted outputs can do real work, without retraining the model for each task.

### Structured-output features in commercial interfaces

**OpenAI (2024), "Introducing Structured Outputs in the API" (6 August 2024)**

- **Aim:** Structured Outputs makes a model's outputs match a JSON Schema supplied by the developer.
- **Distinction:** JSON mode improves the validity of the output as JSON, but does not guarantee conformance to a particular schema.
- **Reported evaluation:** on OpenAI's own complex-schema evaluation, gpt-4o-2024-08-06 scored 100 per cent and gpt-4-0613 scored under 40 per cent.

> **Watch out:** three properties must be kept apart. Valid syntax means the text parses. Schema conformance means the parsed fields match the agreed design. Correctness means the values are true. Enforcement improves the first two and does nothing to guarantee the third.

---

## Case Study (illustrative): The Classifier That Returned Prose

- **Situation:** a retail operations team (illustrative) asked an AI assistant to label each returned-item complaint with a reason code, so that a weekly report could count reasons automatically.
- **Problem:** the report stopped matching the complaints. Some weeks the reason codes were missing, and some were written as sentences in the middle of a paragraph that the report script could not read.
- **Diagnosis:**
  - the request asked for "the reason for each complaint", which invited free text;
  - no reason codes were named, so each run chose its own wording;
  - the missing-value rule was absent, so unclear complaints were described rather than labelled;
  - the report script read the first word of each line, which failed whenever a line began with a sentence.
- **Actions:**
  1. The request named a fixed list of reason codes and the exact form of each record.
  2. A missing reason was assigned a stated code that means "unclear", so the record remained countable.
  3. One example record with invented content was added to the request.
  4. Each weekly output passed a check for record count and code membership before the report ran.
- **Result (illustrative):** the report matched the complaints in the following weeks, and the check caught two runs where a code had been invented.
- **Side effects:** a fixed list hid some new kinds of complaint for a month, so a monthly review of the "unclear" category was added.
- **Lesson:** a structure that a program reads needs named labels, a missing-value rule and a check. The request that names only a topic will be answered in the form the model prefers, not the one the report needs.

---

## Open Questions

- **Does a free-reasoning, then-format design help on a given task?**
  - The study cited establishes the risk of strict formats on reasoning tasks; whether a two-stage design recovers the lost performance is a question for each task to test.
- **How should a structure be checked when its values are true only in context?**
  - Schema conformance can be checked by a program, but a value can conform perfectly and still misstate the source.
- **Will enforcement at generation time remove the need for later checks?**
  - Enforcement guarantees shape, not content. How much checking remains necessary depends on the stakes of the output and on how often the content is wrong.

---

## Summary

- A **plain text** reply is flexible and readable, but a program cannot reliably locate its values.
- A **structured** reply has named places for its values, which makes it parseable, but it is brittle to small deviations.
- **Delimited** text follows rules: RFC 4180 allows quoted fields and an optional header, and an unquoted comma breaks the row.
- The right form depends on who or what reads the reply next, not on what looks most organised.
- Tam and colleagues (2024) report that format restrictions significantly reduced reasoning performance, and that stricter restrictions generally caused greater degradation.
- A two-stage design, reasoning first and formatting afterwards, is a suggestion to test on the task at hand, not a finding of that study.
- A strong request names the form, gives one example, states the fixed labels, the boundary and the missing-value rule.
- Enforcement mechanisms restrict generation rather than request it. Willard and Louf, and Geng and colleagues, describe approaches that do this, and Geng and colleagues report that grammar-constrained models substantially outperform unconstrained ones on the tasks studied.
- Valid syntax, schema conformance and correctness are three separate properties. Enforcement secures the first two only.

---

## Self-Check

1. What are the defining features of plain text output and of structured output, and what does each do well?
2. Why is a list of comma-separated values fragile when a value contains a comma, and what rule from RFC 4180 addresses it?
3. A reply is read only by a person who will paste the key figures into a slide. Which form would you request, and why?
4. Name the five things a strong request for structure should state.
5. What does the Tam and colleagues study report about format restrictions and reasoning, and how far does the finding extend?
6. Describe the two-stage design that reasons first and formats afterwards. What must the checker compare, and why?
7. What is the difference between requesting a structure and enforcing one?
8. Explain how constraining each token differs from checking the reply after it is complete.
9. The OpenAI announcement distinguishes JSON mode from schema conformance. Explain the difference with an example of a reply that satisfies one but not the other.
10. A team concludes that its output is reliable because every reply is valid JSON. What three properties has it not yet tested?
11. A request asks for "a table of the main risks". Rewrite it so that a program could check its shape, including the handling of a missing value.
12. When would you accept some loss of reasoning quality in exchange for a strict structure, and when would you refuse?

### Answer Key

1. Plain text carries structure through sentences and paragraphs, so it reads naturally and handles nuance well, but a program cannot find its values reliably. Structured text places each value in a named position, so it parses and compares directly, but small deviations break it.
2. A value containing a comma splits into two fields unless it is enclosed in double quotes, which shifts every later value in the row. RFC 4180 allows fields to be enclosed in double quotes, and an optional header line can state the field names.
3. A labelled form with short lines, or a delimited form if the values will be copied as rows. Both are readable by a person and can be copied without rewriting. The reader will paste values, so a form that keeps each value on its own line serves that purpose.
4. The form name, one example with invented content, the fixed labels and their allowed values, the boundary of what may appear outside the form, and the exact missing-value token.
5. Tam and colleagues report a significant decline in reasoning ability under format restrictions, and report that stricter constraints generally cause greater degradation on reasoning tasks. The finding is about the tasks and models studied, so it should be tested rather than assumed for every task.
6. The writer asks the model to reason freely, then asks it to fill the agreed fields using only that answer. The checker compares the fields with the plain answer, because the conversion step can itself change the answer.
7. A request states a preference that the model may not follow. Enforcement restricts the generation so that only outputs matching the rule can be produced, at least for the properties the rule covers.
8. Constraining each token removes invalid continuations during generation, so the reply is valid as it is produced. Checking after completion detects a bad reply that has already been generated and must be discarded or repaired.
9. A reply that is valid JSON may have keys that differ from the schema, such as a renamed field or an extra one. It parses, but it does not conform to the designed structure. Schema conformance requires the fields to match the design as well as the syntax.
10. It has not tested schema conformance, meaning whether the fields and their types match the design, and correctness, meaning whether the values are true.
11. For example: "Return a table with the columns Risk, Owner, Likelihood and Mitigation, in that order, with one row per risk. Write 'not stated' in any cell where the source does not give a value. Include nothing outside the table." The missing-value token and the boundary make the output checkable.
12. Accept some loss when the output feeds a program or a batch process where shape errors are costly, and when a separate check can catch reasoning errors. Refuse when the task depends on careful reasoning that the structure would hamper, and when the reader needs the reasoning to judge the answer.

---

## Glossary

| Term | Meaning |
|---|---|
| Constrained decoding | Generation in which only the next tokens that keep the output valid under a pattern or grammar may be chosen. |
| Delimited text | Plain text whose values are separated by a stated character, such as a comma, under quoting rules. |
| Enforcement | A mechanism that restricts what can be generated, as opposed to a request that the model may ignore. |
| Missing-value token | A stated marker written in place of a value that is unavailable, so that the field is still present. |
| Plain text output | A reply whose structure is carried by sentences and paragraphs rather than by fields. |
| Schema conformance | The property of a parsed output whose fields, types and structure match the agreed design. |
| Structured output | A reply whose parts follow a defined pattern of names, positions or delimiters. |
| Valid syntax | The property of a reply that it parses under the rules of its format, without the fields being checked against any design. |
