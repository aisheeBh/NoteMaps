# G. Controlling Output Format and Structure

**Illustrative scenario.** A discharge coordinator at a hospital asks an AI model to turn a patient's ward records into two outputs: a readable summary for the patient's general practitioner, and a structured entry for the electronic record system. The summary reads well. The entry, however, gives a drug dose with no unit, writes one date as 3 March and another as 03/04, and closes with a sentence of commentary that stops the import. Each defect is small, but together they decide whether the reply can be used at all.

> **Definition — Controlled output:** a model reply whose form is specified in advance, checked after generation and, where the stakes justify it, enforced during generation. Form means the layout, markup, order, labels, delimiters and surrounding text of the reply.

**Why it matters**

- Form is part of the answer. A correct reply in the wrong shape fails at the point where someone or something tries to use it.
- Two kinds of reader depend on form: people who scan and compare, and programs that parse. Each fails in a different way when the form drifts.
- Reshaping by hand costs time and introduces new errors, such as a figure moved into the wrong column or a caveat dropped on the way.
- Form controls are only partly reliable. Instructions can be ignored, decoding constraints guarantee syntax but not truth, and the form itself may affect how well a model reasons.
- The same skill scales from one reader to a production pipeline: specify the form, test it, enforce what can be enforced and check what cannot.

---

## Form Is Part of the Answer

### What form covers

- **Form** is everything about a reply other than the ideas it expresses: its layout, the markup that carries its structure, the order of its parts, its labels and delimiters, and any preamble or closing offer.
- Two replies with identical content can differ greatly in usefulness. One is a paragraph a reader must interpret; the other has a named place for each value.
- Surrounding text matters most when it is least noticed. "Here is the summary you asked for" is harmless to a reader and fatal to a parser.
- Output form is not a cosmetic choice made at the end. It is a property the content must have before it can be used.

> **Definition — Downstream consumer:** any person or program that takes an output and does something with it next, such as reading it, checking it, importing it or passing it to another prompt.

Every output has at least one downstream consumer, even when the consumer is the person who asked. Identifying that consumer before writing the prompt is the most useful single step in controlling form, because the consumer decides which properties matter: whether a reader can skim the reply, whether a program can locate each value, or whether a second model can use the reply as its input.

### Two readers, two tolerances

- **People** tolerate variation. A reader can skip a repeated phrase, find the point of a paragraph and infer that "Urgent" and "urgent" mean the same thing.
- **Programs** tolerate almost none. A parser needs the same delimiters, field names and value types on every reply, or it stops.
- Many outputs have both kinds of reader. A summary may be read by a manager and imported by a dashboard, so its form must satisfy the less tolerant of the two.
- A form that suits a person can be useless to a machine, and the reverse is also true. A tidy JSON object is unreadable to most managers.

> **Definition — Structured output:** a reply whose parts follow a defined pattern of names, positions or delimiters, so that a person or program can locate each value without interpreting the prose around it.

> **Watch out:** the most common error is to design for the reader present during testing and forget the reader added later. Outputs drift into pipelines long after their prompts were written for a person, and the prompt is rarely revisited.

### How the expectations arose

- Early conversational use treated replies as text for a person. Form was whatever the model chose, and users adjusted it by asking again.
- Once developers wanted replies to feed software, they needed formats with published rules. Several formats now used in professional work were defined in documents of the Internet Engineering Task Force and related bodies.
  - **JSON** was published in RFC 8259 in December 2017 as STD 90.
  - **CSV** was described in RFC 4180 in October 2005, as an informational document.
  - **Markdown** syntax was given a precise specification in the CommonMark specification, version 0.31.2, dated 28 January 2024.
- These standards matter because a model's output is judged against them. A reply that breaks a standard is not a stylistic lapse; it is an input that the consumer cannot read.

> **Key point:** form is one of the properties that content must have to be used, and it is judged by the consumer, not by how polished the text looks.

---

## The Spectrum from Free Prose to Strict Output

Forms can be placed along a spectrum. At one end the reply is free prose that a person must interpret. At the other it is a strictly defined data structure that a program can read without interpretation. Most professional work sits between the two, and the right position depends on who reads the output and what they will do with it.

**Figure 1.** The spectrum from free prose to strictly constrained machine output (schematic; positions show relative control of form, not measured quality).

![Figure 1. The spectrum from free prose to strictly constrained machine output (schematic; positions show relative control of form, not measured quality)](fig-G-spectrum.svg)

### Six points on the spectrum

- **Free prose** — sentences and paragraphs with no fixed pattern. It gives nuance and flow, but its structure exists only in the reader's head, so nothing can be checked mechanically.
- **Prose with conventions** — a short opening sentence, headings or bold labels. A person can scan it, but the conventions tend to drift from one reply to the next.
- **Lists and outlines** — items at one level, or items nested under headings. Separate ideas are easy to see, but a flat list hides which items depend on which.
- **Tables** — rows for units and columns for attributes. A grid allows direct comparison, yet it can look complete while some of its cells have no source.
- **Markup** — Markdown or XML-style tags that a renderer or parser can read. Structure becomes visible to both people and software, but the same symbols may be displayed differently in different places.
- **Strict data formats** — JSON or CSV with rules on names, types and delimiters. Programs can read every value reliably, and when generation itself is constrained the reply is guaranteed to parse; a single stray character otherwise breaks the whole reply.

### Choosing a form

- Choose the form after the consumer is known and before any wording is drafted. Deciding between free prose and structured output is the first decision, and it shapes everything after it.
- Ask three questions in order: who or what reads the reply, whether readers must compare items, and what an error would cost.
- Items that share attributes may suit a table better than a list, but a table generated by a model needs checks of its own, because each cell may be invented.
- Where a program depends on the reply, the form is fixed by a schema; where people depend on it, the form is fixed by a template.

**Figure 2.** Choosing an output form by who reads it, whether items are compared and whether a program depends on it (schematic decision path).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    Q1{"Will a program read<br/>the reply?"}
    Q2{"Does every reply repeat<br/>the same fields?"}
    Q3{"Does a reader need to<br/>compare items?"}
    J["Strict data format<br/>fixed by a schema"]
    M["Consistent headings<br/>or markup for scanning"]
    T["Table for items that<br/>share attributes"]
    P["Plain prose with a<br/>clear opening"]
    V["Check the form against<br/>the consumer before release"]

    Q1 -- "yes" --> Q2
    Q1 -- "no" --> Q3
    Q2 -- "yes" --> J
    Q2 -- "no" --> M
    Q3 -- "yes" --> T
    Q3 -- "no" --> P
    J ==> V
    M ==> V
    T ==> V
    P ==> V

    class Q1,Q2,Q3 key
    class J good
    class M,T detail
    class P accent
    class V core
```

> **Remember:** a chosen form is a hypothesis until a test confirms that real replies have it, across the awkward inputs as well as the typical ones.

---

## Four Levers That Control Form

Form is set through four levers. They act at different points in the process and they enforce with different strength. Instructions and examples influence the model; delimiters help it read the prompt; decoding constraints act on each token as it is produced.

**Figure 3.** Where the four levers act between the request and the checked reply (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    I["Instructions<br/>name the format and fields"]
    E["Examples<br/>show the exact shape"]
    D["Delimiters and tags<br/>separate parts of the prompt"]
    G["Generation<br/>model chooses each token"]
    K["Decoding constraint<br/>removes tokens that break the grammar"]
    O["Reply"]
    C["Parser and schema check<br/>after generation"]
    A["Accepted reply<br/>used by the consumer"]

    I ==> G
    E ==> G
    D ==> G
    K -. "applies at every step" .-> G
    G ==> O
    O ==> C
    C ==> A

    class G core
    class I,E,D key
    class K accent
    class O detail
    class C,A good
```

### Instructions

- An instruction names the format, the fields, their order and their labels, and says what may not appear, such as a preamble or a closing offer.
- Precise wording helps: "Return only a JSON object with the keys category and urgency, each taking one value from the list below" is checkable, whereas "Reply in a helpful format" is not.
- Instructions have clear limits. A model may follow the letter of a format while missing its purpose, and long lists of instructions are followed less reliably than short ones.
- Instructions compete with the content of the task. A reply asked to be short and complete at once will usually favour one of the two without saying so.

**Study card — Zhou and colleagues (2023), "Instruction-Following Evaluation for Large Language Models" (IFEval)**

- **Design:** about 500 prompts, each containing one or more instructions drawn from 25 types of verifiable instruction, such as word counts, required keywords, formatting rules and forbidden words.
- **Results:** the instructions were checked automatically by code rather than by a model acting as judge, so each result could be reproduced without an opinion.
- **Conclusion:** formatting requirements can be written so that a program can check them. A format instruction that cannot be checked by code should be treated as a request, not a specification.

> **Watch out:** "Be concise" cannot be verified. "No more than 80 words, in five bullets" can, and the difference matters when the reply is consumed without a person reading it first.

### Examples

- An example shows the exact shape of the reply more precisely than any description. A single well-formed example often settles questions that three paragraphs of instruction leave open.
- Examples are copied, including their errors, their odd punctuation and their omissions. An example that puts a unit in the wrong field teaches the wrong field.
- The formatting of the examples is itself an influence. Changing separators, capitalisation or spacing in an example has been shown to change the result.

**Study card — Sclar and colleagues (2024), "Quantifying Language Models' Sensitivity to Spurious Features in Prompt Design" (ICLR 2024)**

- **Design:** the same tasks were presented in many plausible formats, varying features such as separators, capitalisation and spacing, in few-shot settings.
- **Results:** for LLaMA-2-13B, formatting changes alone produced accuracy differences of up to 76 points. The sensitivity persisted as model size, the number of examples and instruction tuning changed.
- **Conclusion:** a result obtained in one format may say more about the format than about the model's ability. The authors recommend reporting a range of results across plausible formats.

> **In practice:** write examples in exactly the format the reply must take, choose their separators and spacing deliberately, and test at least two equivalent formats before trusting a result.

### Delimiters and tags

> **Definition — Delimiter:** a marker that shows where one part of a prompt or reply begins and ends, such as a heading, a line of dashes, quotation marks or an opening and closing tag.

- Delimiters separate the instructions from the material to be processed, so the model does not mistake a sentence inside a document for a command.
- Anthropic's documentation on prompting describes XML-style tags as a way to separate instructions, examples and context, which can reduce misinterpretation. It also notes that asking for tags in the output makes replies easier to post-process.
- Delimiters have limits. The material may itself contain the marker, a tag may be left unclosed or renamed, and a delimiter does not enforce anything by itself.
- A useful habit is to choose delimiters that cannot appear in the data, and to check for collisions when the data is sampled.

### Decoding-level constraints

> **Definition — Constrained decoding:** a method that restricts, at each generation step, which tokens a model may produce, so that the completed output follows a stated grammar or schema.

- A model chooses each token from a probability distribution. A decoding constraint removes, at each step, the tokens that would break the grammar at that point, so the model can continue only along valid paths.
- The approach is most powerful where the form is rigid and the consumer depends on it absolutely, such as a machine-readable record.
- Constraints operate on form only. They cannot make a value true, and they cannot ensure that the value was drawn from the right part of the source.

**Study card — Willard and Louf (2023), "Efficient Guided Generation for Large Language Models"**

- **Design:** generation was constrained by regular expressions and context-free grammars. The method used a finite-state machine formulation and built an index over the model's vocabulary, so that the permitted next tokens could be looked up at each step.
- **Results:** the approach was model-agnostic, meaning it did not depend on the internal design of one model, and it was implemented in the Outlines library.
- **Conclusion:** constrained generation can be attached to many models, which made it a practical option rather than a research curiosity.

**Study card — Geng and colleagues (2023), "Grammar-Constrained Decoding for Structured NLP Tasks without Finetuning" (EMNLP 2023)**

- **Design:** formal grammars described the output spaces of information extraction, entity disambiguation and constituency parsing, and the model's generation was restricted to those spaces without any finetuning for the tasks.
- **Results:** grammar-constrained models substantially outperformed unconstrained ones, and in some settings they beat task-specific finetuned models.
- **Conclusion:** a grammar can be a powerful specification of structure, even when the model has not been trained for the task. The result concerns structure, and it does not establish that every extracted value was correct.

**Study card — OpenAI (2024), "Introducing Structured Outputs in the API" (6 August 2024)**

- **Design:** the company announced a feature that aims to make outputs match developer-supplied JSON Schemas. The announcement compared it with JSON mode, which it describes as improving validity.
- **Results:** the company stated that JSON mode improves validity but does not guarantee conformance to a particular schema. In its own evaluation of complex schemas, gpt-4o-2024-08-06 scored 100% and gpt-4-0613 scored under 40%.
- **Conclusion:** schema conformance is a distinct property from valid JSON, and the figures were reported by the vendor, on its own evaluation. They show the direction of the difference, not an independent benchmark.

**Study card — JSONSchemaBench (2025)**

- **Design:** about 10,000 real-world JSON schemas were used to evaluate six constrained-decoding frameworks, including Outlines and XGrammar, on efficiency, coverage and output quality.
- **Results:** the frameworks differ in how many of the real schemas they support.
- **Conclusion:** a schema that works with one decoder may fail with another. Portability has to be tested, not assumed.

> **Watch out:** a constraint that guarantees a well-formed reply is not a guarantee of a correct one. A reply can be perfectly valid JSON, follow the schema exactly and still record the wrong amount, the wrong supplier or a figure the source never contained.

The two approaches are complementary, and the differences between them are set out below.

**Table 1.** Prompt-level instruction compared with a decoding-level constraint.

| Property | Instruction in the prompt | Decoding-level constraint |
|---|---|---|
| Who enforces the form | The model, by following the request | The decoder, at every generation step |
| What is guaranteed | Nothing; replies usually but not always match | A completed reply follows the grammar or schema |
| Access needed | The prompt alone | Control of the decoding step, or a provider feature that offers it |
| Effect on content | None directly | Can restrict choices, and so can affect what is said |
| Typical failure | Preamble, renamed field, unclosed tag | Grammar too narrow for the schema, or well-formed but wrong values |

---

## Does Constraining Form Cost Reasoning?

Asking for a particular form is often assumed to be free. A reply in strict form appears to change only how an answer is presented, not what the model works out. The evidence suggests that, for some tasks, this assumption is wrong, and the question is now one of the central debates in the field.

### The evidence

**Study card — Tam and colleagues (2024), "Let Me Speak Freely? A Study on the Impact of Format Restrictions on Performance of Large Language Models" (EMNLP 2024 Industry Track)**

- **Design:** the reasoning performance of language models was compared under format restrictions of differing strictness.
- **Results:** the authors reported a significant decline in reasoning abilities under format restrictions. Stricter format constraints generally led to greater performance degradation on reasoning tasks.
- **Conclusion:** constraining form can cost reasoning, and the cost tends to grow with strictness. The reported evidence is qualitative in the summary available, so the size of the effect and its dependence on task and model are not settled by it.

> **Watch out:** the finding is a warning to test, not a rule to apply everywhere. Some tasks depend little on intermediate reasoning, and some formats are close to what a model would write anyway.

### Possible mechanisms

These explanations are plausible and have not been established as the cause of the reported effect.

- **Competing demands:** a strict format may require the model to spend its choices on syntax, leaving less capacity for the reasoning that produces the answer.
- **No room to work:** if the format forbids any text other than the final value, the intermediate steps that help a model reason have nowhere to appear.
- **Mismatch:** the shape of the answer may suit the consumer but not the way the answer is worked out.

### Separating reasoning from output

- A two-stage design lets the model reason in free prose and then produces the final value in the required form, either in a second request or by extraction and formatting with a deterministic tool.
- The second stage adds cost and a point where drift can enter, so its output must be checked against the reasoning it came from.
- The design should be tested on the actual task before it is adopted, because an apparent gain in reasoning may be offset by a loss elsewhere.

**Figure 4.** Stricter format constraints and reasoning performance, as one qualitative study reports the direction of the effect (schematic; not plotted from data).

![Figure 4. Stricter format constraints and reasoning performance, as one qualitative study reports the direction of the effect (schematic; not plotted from data)](fig-G-reasoning-tradeoff.svg)

> **Key point:** a reply that is perfectly formed may be the product of a weaker argument. Measure success end to end on the real task, counting both parse failures and wrong answers, rather than judging the form or the reasoning on its own.

---

## Controlling Length

Length is among the most frequent complaints about model output and among the least controlled by ordinary prompts. A request for "a short summary" produces a summary whose length depends on the content, the model and chance, and nobody can say in advance whether it will fit the space available.

### Why length drifts

- Length matters to preference-based training and to the people and programs that evaluate outputs. Evidence from both directions suggests that length is rewarded unless it is bounded.
- **Study card — Singhal and colleagues (2023), "A Long Way to Go: Investigating Length Correlations in RLHF" (COLM 2024)**
  - **Design:** reward models trained on helpfulness preference data were analysed for their relation to response length.
  - **Results:** length correlated strongly with reward, and improvements in reward were largely driven by increases in response length.
  - **Conclusion:** a training signal can reward longer answers for reasons unrelated to quality, so length can drift upwards without anyone asking for it.
- **Study card — Dubois and colleagues (2024), "Length-Controlled AlpacaEval: A Simple Way to Debias Automatic Evaluators"**
  - **Design:** the study examined automatic evaluators that use language models to judge outputs.
  - **Results:** the evaluators were found to favour longer outputs.
  - **Conclusion:** a length-based improvement may be an artefact of the judge, so comparisons of output length must be made with care.

> **Watch out:** a prompt that asks for "thorough" or "comprehensive" pushes length upwards on purpose, and a judge that favours length will then reward the push. Length should be a stated decision, measured and tested.

### Countable and uncountable limits

> **Definition — Length budget:** a limit on an output stated in a unit that a reader can count, such as words, sentences, items or paragraphs, and allocated to each part of the output where the parts differ in importance.

- "Brief", "short" and "concise" are judgements. "Under 120 words" is a count that a person or a program can check.
- Words and items are the most reliable units. Sentences need a simple rule for what counts as a sentence, and paragraphs depend on how the reply is laid out.
- A limit on the reply as a whole is easy to state but hard to enforce, because the reply may spend its budget on the wrong parts.

**Table 2.** Common length techniques, whether they can be counted, and their main risks.

| Technique | Countable | Main risk |
|---|---|---|
| Word limit for the whole reply | Yes | The budget may be spent on the wrong parts |
| Budget for each part | Yes | A part may be too short for what it must hold |
| Fixed number of items | Yes | Items may be padded, or invented, to reach the number |
| Stated order of priority | Partly | The model may cut the wrong item if the order is not stated |
| "Brief" or "concise" | No | Meaning varies from one reply to the next |

### Techniques

1. Set a budget for each part of the reply, not only for the whole.
2. Order content by priority, so that the most important point comes first and survives any cut.
3. Ask for a fixed number of items when the consumer is a program, and say what happens when there are fewer.
4. Name what may be omitted, so that omission is a decision and not an accident.
5. Measure the replies that come back, compare them with the budget and record the spread.

### Worked example (illustrative): a summary for a procurement committee

- **Situation:** a procurement team needs a 120-word summary of a supplier contract for a committee that reads only the first half of a page.
- **Budgets:**
  - purpose of the contract, 20 words;
  - key obligations, up to four items, 40 words;
  - financial terms, 30 words;
  - main risks, up to three items, 20 words;
  - renewal date, 10 words, which must appear.
- **Steps:**
  1. State the total and the budget for each part in the prompt.
  2. Order the parts so that the renewal date and the financial terms come before the less urgent material.
  3. Count the words of each reply and check that the renewal date is present.
  4. Test on five contracts of different lengths and record how many replies stayed within budget.
- **Conclusion:** the counts make the length checkable, and the required renewal date makes the most important omission detectable.

> **Watch out:** a reply cut off by a generation limit is not a shorter reply. It may stop in the middle of a sentence or an object, leaving the output unusable. Length limits belong in the prompt and must be checked afterwards; a technical cap is a separate safeguard.

---

## Keeping Structure Consistent

A single reply with the right structure is a success of the prompt. Many replies with the same structure are a success of the process. Structure drifts when headings are renamed, dropped or added, when the order of parts changes, when units switch from thousands to millions, and when the register of each part shifts from one reply to the next.

> **Definition — Structural consistency:** the property that repeated outputs for comparable inputs share the same parts, names, order and value types, so that a reader or a program can rely on where each part will be.

### What drifts, and why it matters

- Each change may be harmless alone. Across a batch of replies, changes prevent comparison, trend reading and automatic extraction.
- A model asked the same question on different days may choose a new heading each time, because nothing in the prompt fixed the name.
- Structure is also sensitive to the surrounding prompt. The sensitivity documented for formats in few-shot settings means that a template which works for one model version should be retested after any change.

### Mechanisms that hold structure steady

- **A fixed template** with named parts in a stated order.
- **An allowed list** of headings or categories, with a statement that no others may be used.
- **An example** in the same format, one for each common case, including a case where a part has no content.
- **An explicit rule for empty parts**, such as "If a part has no content, write None this week", so that absence is recorded rather than hidden.
- **A schema** for machine use, which fixes names, types and order in the same way (described later).
- **A fixed set of test inputs** run after every change, with the rate of deviation recorded.

### Worked example (illustrative): a weekly status report

- **Situation:** a programme manager asks an AI model for a weekly status report for a steering group.
- **First prompt:** "Write a weekly status update." The replies varied in headings, in length and in whether risks were reported at all.
- **Revised prompt:**
  1. The template names four parts in order: Progress, Risks, Decisions needed, Next steps.
  2. Each part has a one-line rule: Risks lists only items with a named owner and a date for review.
  3. An empty part is written as None this week, not omitted.
  4. One example report is given, in the exact layout expected.
- **Testing:** the revised prompt was run on five weeks of past inputs, and each reply was checked against the template by eye and by a script that counted headings.
- **Conclusion (illustrative):** deviations fell from most replies to a small minority, and the remaining deviations were easy to see and to correct.

> **Watch out:** consistent structure can hide wrong content. A report that always has a Risks heading may list no risks because the model did not look for them. A structural check confirms that a part is present, not that it is right.

---

## Validating Structured Output

A reply can be checked at three layers. Each layer asks a different question, catches different failures and can be automated to a different degree.

**Table 3.** The three layers of checking structured output, with an example failure and a typical check at each layer.

| Layer | Question asked | Example failure | Typical check |
|---|---|---|---|
| Syntax | Does the reply parse in the declared format? | A trailing comma, an unclosed tag or an object cut off mid-way | A parser |
| Schema | Are the fields present, typed and permitted? | An amount written as text, a category outside the list, a missing required field | A schema validator |
| Semantic | Do the values agree with the source and with each other? | A supplier name absent from the invoice, or line items that do not sum to the total | Comparison with the source text and arithmetic |

> **Definition — Validation of an output:** the checking of a generated output against stated requirements before it is used, with each failure recorded and sent to a decision.

> **Definition — Semantic check:** a check that the content of an output agrees with the source material and with the other values in the same output.

### What can be checked automatically

- Syntax and schema checks are cheap, fast and repeatable, so they should apply to every output without exception.
- Semantic checks are partly automatic. Arithmetic, membership in an allowed list and the presence of a quoted span in the source can all be tested by code.
- Whether a classification is the right one, or whether a summary has the right emphasis, requires a person, or a carefully designed comparison with reference answers.

**Figure 5.** Schematic placement of common output properties by how automatically they can be checked and how much a consumer depends on them.

![Figure 5. Schematic placement of common output properties by how automatically they can be checked and how much a consumer depends on them](fig-G-checkability.svg)

### Failure routing

- A failure should lead to a defined route, not to a silent fix.
- A retry that names the specific error, such as "the amount must be a number", often succeeds where a repeat of the original request would not.
- A failure that persists after one retry goes to a named person, with the input and the output logged.
- A repair must never change a value quietly. A repair that rounds an amount or invents a missing field hides the very failure that validation exists to catch.

**Figure 6.** Routing a generated output through the three layers of checking, with retry and escalation (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    R0["Model output"]
    P{"Parses as the<br/>declared format?"}
    S{"Fields present, typed<br/>and permitted?"}
    M{"Values agree with<br/>the source and each other?"}
    A["Accept and log<br/>the checks passed"]
    RT["Retry once, stating<br/>the specific error"]
    H["Route to a named person<br/>and record the failure"]

    R0 ==> P
    P -- "yes" --> S
    S -- "yes" --> M
    M -- "yes" --> A
    P -- "no" --> RT
    S -- "no" --> RT
    M -- "no" --> H
    RT -. "new reply is checked again" .-> P
    RT -- "fails again" --> H

    class R0 core
    class P,S,M key
    class A good
    class RT accent
    class H caution
```

> **Watch out:** validity is not truth. A reply with a valid schema and a wrong amount passes the syntax and schema layers. Only the semantic layer, or a sample reviewed by a person, can catch it.

---

## Reformatting for Downstream Use

Many outputs need to exist in several forms. A product update may be needed as a web page, a slide, a customer email and a spreadsheet row, and the usual habit is to ask the model for each form in turn. The four results then agree on most facts and disagree on some, because each request is a separate act of generation.

> **Definition — Reformatting:** the transformation of content that already exists into another shape, layout or syntax, while leaving what it says unchanged.

> **Definition — Canonical record:** the single reviewed version of a piece of content, from which every other form is derived.

### One record, many forms

- Create one canonical record, reviewed by the person accountable for its facts, and derive every other form from it.
- Where the transformation is mechanical, such as turning named fields into a CSV row, use deterministic code. Code does not drift from one run to the next.
- Use a model for reformatting only where the transformation is fuzzy, such as turning a dense paragraph into a short email. Then check the output against the record, field by field.
- Validate every form, including the ones produced by code, with the same rules that apply to the record.

**Table 4.** Three ways of producing several forms from the same content, compared on consistency and main risk.

| Approach | Consistency across forms | Main risk |
|---|---|---|
| Ask for each form separately | Low: facts can diverge between replies | Each request introduces its own errors |
| Ask a model to reformat the reviewed record | Usually good, but not guaranteed | Silent changes to values, dates or emphasis |
| Derive forms by code from a canonical record | High for the fields the record covers | Covers only what the record structure can express; needs maintenance |

**Figure 7.** One reviewed record feeding several forms, all checked by one validator (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    C["Canonical record<br/>one reviewed version"]
    W["Web page text"]
    S["Slide bullets"]
    E["Customer email"]
    X["Spreadsheet row<br/>CSV with a header"]
    V["Shared validator<br/>same rules for every form"]

    C --> W
    C --> S
    C --> E
    C --> X
    W ==> V
    S ==> V
    E ==> V
    X ==> V
    V -. "differences go back to the record" .-> C

    class C core
    class W,S,E,X detail
    class V good
```

### Renderers and markup

> **Definition — Markdown:** a set of plain-text conventions in which symbols such as hash signs, asterisks and hyphens mark structure and emphasis, so that a separate program can display them as formatting.

> **Definition — Renderer:** the software that reads markup and displays it as formatting, such as a chat window, a wiki page or a web browser.

- Markup is only formatting when a renderer interprets it. Where no renderer exists, the symbols appear as raw characters, and the reader sees hash signs and asterisks instead of headings and emphasis.
- The CommonMark specification gives a precise account of Markdown's syntax, but the text a model produces may still be displayed differently by a ticket system, a wiki or a chat window.
- Decide the target renderer before asking for markup. Where the destination is a plain-text field, ask for plain text and convert it deliberately, rather than pasting markup and hoping.

> **In practice:** when an output will be pasted into several systems, keep the canonical record in plain text with explicit field labels, and add markup only in the forms whose renderer is known.

---

## Schemas and Production Design

### Schemas as contracts

> **Definition — Schema:** a formal description of the names, types, arrangement and permitted values that a reply must carry.

> **Definition — Field:** a single named value within a record, with its meaning, its type and a rule for when it may be absent.

- A schema is a contract between the prompt and its consumer. It states what the consumer will accept, and it is the reference against which every reply is checked.
- Each field needs a name, a type, a rule for whether it is required, the permitted values, the unit and the format of dates. The rule for absence matters: a field may be null, omitted or present with a placeholder, and each choice has different consequences downstream.
- JSON has its own rules. RFC 8259 says that names within an object SHOULD be unique, that control characters in strings must be escaped, and that JSON text exchanged outside a closed ecosystem must be encoded in UTF-8.
- CSV has its own rules. RFC 4180 says that fields may be enclosed in double quotes, and that a header line is optional; the header parameter of the text/csv media type can declare whether one is present.
- A schema is written before the prompt, agreed with the consumer and versioned with the prompt, because each changes the other.

> **Watch out:** a schema that is valid for one decoder is not necessarily valid for another. The schemas used in practice vary widely, and JSONSchemaBench shows that frameworks differ in how many real schemas they support. Test the schema on the decoder that will be used.

### Production design

> **Definition — Production-ready structured output:** an output path in which every failure is detected, classified, sent down a defined route and monitored over time.

- Treat failure as an ordinary event. Parse failures, schema failures, semantic failures, truncation and refusals will all occur, and each should have a route.
- Routes may include an automatic retry with the error stated, a logged repair under a defined rule, a holding queue for human review, or a stop that halts a batch when the failure rate crosses a threshold.
- Monitor the rate of each failure class over time, and sample real outputs regularly, because inputs change and models change.
- Version the prompt, the schema, the decoder setting and the model together. Re-run the regression tests after any change, including a change made by the model's provider.
- Long inputs and long outputs often raise failure rates, so batch design should include a test on the longest documents expected.

### Case study (illustrative): a county planning register

- **Situation:** a county council's planning office, with a small data team, uses an AI model to extract key facts from planning applications for a public register.
- **Problem:**
  - Extractions parsed in only some cases, and the register import halted on roughly one batch in five (illustrative figures).
  - Dates were written in mixed formats, and the category names had been typed inconsistently.
  - One summary gave a site area that appeared nowhere in the application.
- **Diagnosis:**
  1. The prompt asked for "the key details", with no schema.
  2. Failures were not counted, so no one saw the pattern.
  3. Semantic errors were being treated as parse errors, so the fix aimed at the wrong layer.
- **Actions:**
  1. Wrote a schema with named fields, types, a fixed category list and one date format.
  2. Applied the schema as a constraint during generation, and kept a validator after generation.
  3. Required each extracted value to quote the sentence it came from, and checked that the quoted sentence was present in the application.
  4. Routed failures to a named officer, logged each one and reviewed a weekly sample.
- **Result (illustrative):** import halts became rare. The remaining failures were mostly semantic, and the weekly sample found them quickly.
- **Side effects / caveats:** quoting added cost to each record, and the category list needed changing twice in the first year as policy changed.
- **Lesson:** the parse rate was the easiest number to improve and the least informative one. The quotations made semantic errors checkable.

### Worked example (illustrative): from a request to a validated record

- **Situation:** an accounts team wants a record of supplier name, invoice date, total and currency from each invoice.
- **Steps:**
  1. Define the schema: supplier as text, invoice date as an ISO date, total as a number, currency from a three-letter list, and a flag that is true only if the total appears verbatim in the invoice.
  2. Write the prompt with the schema, one example invoice and its correct record, and a rule for missing values.
  3. Run the prompt on a fixed set of invoices, including one with a total written in words and one with two currencies.
  4. Check syntax and schema for every record, and check the total and supplier against the source for a sample.
- **Conclusion:** the schema catches a total stored as text; the verbatim flag makes a semantic failure visible; the sample shows whether the flag itself can be trusted.

> **Watch out:** a flag that the model sets about its own output is a self-report, not a check. It helps only when something outside the model confirms it.

---

## Professional Practice

- The output specification is written before the prompt. It names the consumer, the form, the fields, the length budget, the failure route and the owner of the output.
- Each form is tested on a fixed set of inputs that includes awkward cases, and results are reported as a spread across equivalent formats rather than as a single success.
- The form decisions are kept in version control with the prompt, so that a change in results can be traced to a change in specification.
- Ownership follows consumption. The person who depends on a value owns the rule that defines it, and the person who writes the prompt does not decide the rule alone.
- Format does not change data-handling rules. Personal or confidential material placed in a structured field is still personal or confidential, and it needs the same approval as free text.

> **In practice:** when a team can afford only one check, check the consumer's hardest requirement first. For a program, that is parsing against the schema. For a person who will act on a figure, it is agreement with the source.

---

## State of the Field and Its Debates

### Native structured-output features

- Model providers increasingly offer ways to request output that conforms to a schema. The announcement of OpenAI's Structured Outputs, dated 6 August 2024, aimed at output that matches a particular schema, rather than output that is only valid JSON.
- Open tools for constrained decoding, such as Outlines and XGrammar, expose the same idea to developers who control the decoding step.
- The two routes differ in what they guarantee, in which schemas they support and in whether they can be run on a model the developer does not control.

### Debates that remain open

- **Does constraining form cost reasoning?** Tam and colleagues report a significant decline under format restrictions, with greater loss under stricter constraints. Replication across tasks and models is needed before the size of the cost is known.
- **Are format scores measuring ability?** Sclar and colleagues show that formatting alone can move accuracy by very large amounts, and recommend reporting a range across plausible formats. Many published comparisons report a single format, and so they may overstate or understate differences.
- **Is length a proxy for quality?** Singhal and colleagues show that length correlates strongly with reward in preference-trained reward models. Dubois and colleagues show that automatic evaluators favour longer outputs. Length-controlled comparison is therefore a precondition for trusting either measure.
- **Are guarantees enough?** Grammar-constrained decoding gives strong guarantees about syntax and schema, but none about the truth of values. The field has not settled how much semantic checking, and how much human review, a constrained output still requires.

### How the field measures form

- Automatic checks of verifiable instructions, as in IFEval, show that many format requirements can be tested by code.
- Benchmarks of real-world schemas, as in JSONSchemaBench, show that decoders differ in coverage, which makes portability a measurable property rather than a promise.
- Practice is moving from single-run demonstrations towards repeated tests over fixed sets, which is the only way to see the spread that format sensitivity produces.

---

## Open Questions

- **Will the reasoning cost of strict form persist as methods improve?**
  - The qualitative evidence comes from a small number of studies, and the tasks and models they cover vary; the cost may shrink, shift or disappear under other designs.
- **Can semantic checks be automated for open-ended content?**
  - Checking a value against a source is tractable for extracted fields, but judging whether a summary is faithful or well emphasised still needs people or carefully designed reference answers.
- **How stable is structured output across model updates?**
  - Providers change models, and a template or schema tuned on one version may behave differently on the next; the tests needed to detect such changes reliably are not yet standard.
- **Should form be specified by schema, by example or by both?**
  - Schemas are precise but hard to write for loose content, while examples are easy to write but carry their own errors and formatting sensitivities.
- **Who is accountable when a schema-valid output is wrong?**
  - A reply can be valid in every technical sense and still mislead a consumer, and the responsibility is spread across the user, the organisation, the tool provider and the owner of the schema.

---

## Summary

- **Form** is part of a reply's usefulness; the **downstream consumer** decides which properties of form matter.
- Forms lie on a spectrum from **free prose** to **strict data formats**, and the right position depends on who reads the output and what they will do with it.
- Four levers shape form: **instructions**, **examples**, **delimiters** and **decoding-level constraints**. Only the last can guarantee syntax, and none guarantees truth.
- **Constrained decoding** has strong support for structure, but support differs across decoders, and its guarantees are about form rather than content.
- Strict form may cost reasoning. One qualitative study reports a significant decline under format restrictions, and a two-stage design is worth testing.
- **Length budgets** in countable units work where "brief" does not, because length drifts upwards unless it is bounded and because evaluators can favour length.
- **Structural consistency** needs fixed templates, allowed lists, examples and repeated tests; consistent structure does not imply correct content.
- Validation has three layers: **syntax**, **schema** and **semantic**. Only the last can catch a wrong value that is well formed.
- Failures need defined routes; repairs must never change values silently.
- Derive several forms from one **canonical record**, and validate every form with the same rules.
- A **schema** is a contract between prompt and consumer; decoders differ in the schemas they support, so schemas must be tested where they will run.
- **Production-ready** design treats failure as expected, routes it, monitors it and retests after every change.

---

## Self-Check

1. Define controlled output and name the two elements of form that a reader can see most easily.
2. What is a downstream consumer, and why should it be identified before any prompt is written?
3. Describe the spectrum from free prose to strict data formats, and say where a reply that a manager will scan would sit.
4. Name the four levers that control form, and state which one can guarantee syntax.
5. Explain the difference between a prompt-level instruction and a decoding-level constraint, covering who enforces the form, what is guaranteed and what each approach cannot control.
6. The Tam and colleagues study reports a decline in reasoning under format restrictions. Why is this not sufficient evidence that every structured output is worse, and what would you measure before deciding?
7. Why does length drift upwards in model outputs, and why does it matter when an automatic evaluator is used?
8. Distinguish a countable length limit from a judgement such as "brief". Give an example of a budget that would work for a three-part summary.
9. A status report has the same content every week but three different headings in three weeks. Diagnose the cause and propose a fix that does not rely on wording alone.
10. Distinguish the syntax, schema and semantic layers of checking. For each, give one failure that only that layer would catch.
11. A validator passes every output, but an analyst finds a wrong amount in one record. What does this reveal about the checks, and what would you add?
12. A team generates the same product update as a web page, an email and a spreadsheet by asking a model for each form separately. Explain the risk and redesign the process.
13. What does a schema specify beyond field names, and why do the rules for absent values matter to a downstream system?
14. A supplier of a decoding framework reports strong results on its own schemas. What would you check before adopting it for a new schema, and why?

### Answer Key

1. Controlled output is a reply whose form is specified, checked and, where necessary, enforced. The most visible elements of form are the layout and the labels or markup that carry structure; the order of parts and surrounding text such as a preamble are also part of form.
2. A downstream consumer is any person or program that takes an output and acts on it. Identifying the consumer first matters because it determines which properties of form are essential, such as scannability for a reader or parseability for a program.
3. The spectrum runs from free prose, which a person must interpret, through conventions, lists, tables and markup, to strict data formats that a program reads without interpretation. A reply a manager will scan belongs near the prose-with-conventions end, with clear headings and a short opening.
4. The levers are instructions, examples, delimiters and decoding-level constraints. Only decoding-level constraints can guarantee syntax, because they restrict each token as it is produced; the others influence the model without enforcing anything.
5. An instruction asks the model to follow a form and may be ignored; a decoding constraint restricts the tokens at each step, so a completed reply follows the grammar or schema. The constraint does not control whether values are true, and a narrow grammar may fail on schemas it cannot express.
6. The finding is qualitative in the summary and concerns reasoning tasks, not every use. Before deciding, one should measure end-to-end success on the actual task, counting parse failures and wrong answers under both free and constrained forms, and test whether a two-stage design recovers the lost reasoning.
7. Preference-trained reward signals have been reported to correlate strongly with length, and automatic evaluators have been reported to favour longer outputs. Length can therefore rise without any quality gain, and a judge that favours length will reward the rise, so comparisons must control for it.
8. A countable limit, such as a word count, can be checked by code; "brief" depends on the reader's judgement. A workable budget for a three-part summary would allocate, for example, a count for purpose, a count for key findings and a count for the recommendation, with the most important part first.
9. The likely cause is that the prompt did not fix the heading names, the order or the rule for empty parts, so the model chose again each time. The fix is a fixed template with named parts in a stated order, a rule for empty parts, one example, and a repeated test on past inputs.
10. The syntax layer catches a trailing comma or an unclosed tag. The schema layer catches an amount given as text or a missing required field. The semantic layer catches a supplier name that does not appear in the source, which both other layers would pass.
11. It shows that the checks are structural and do not compare values with the source. The team should add a semantic check against the source, such as requiring a quoted span for each value and testing whether the quote supports it, plus a sample reviewed by a person.
12. Separate requests can disagree on facts, and each generation introduces its own errors. The process should be redesigned around one reviewed canonical record, from which the other forms are derived by deterministic code where possible and by a checked model step where needed, with one shared validator for every form.
13. A schema specifies names, types, whether each field is required, permitted values, units and date formats, and the rules for absent values. Absence matters because a downstream system may treat null, an omitted key and a placeholder differently, and an unexpected choice can corrupt its records.
14. The vendor's results apply to its own schemas and conditions. Before adoption, one should test the framework on the new schema, on the target decoder and model, measure coverage of the schema's features and check that valid output is also correct on a sample of real inputs.

---

## Glossary

| Term | Meaning |
|---|---|
| Canonical record | The single reviewed version of a piece of content, from which every other form is derived. |
| Constrained decoding | A method that restricts, at each generation step, which tokens a model may produce, so that the output follows a grammar or schema. |
| Controlled output | A model reply whose form is specified, checked and, where needed, enforced. |
| Delimiter | A marker showing where one part of a prompt or reply begins and ends. |
| Downstream consumer | Any person or program that takes an output and acts on it next. |
| Field | A single named value within a record, with its meaning, type and rule for absence. |
| Form | Everything about a reply other than its ideas: layout, markup, order, labels, delimiters and surrounding text. |
| Grammar | A set of rules describing which sequences of symbols count as valid output. |
| JSON | A text format for structured data built from objects, arrays, strings, numbers, booleans and null, defined by RFC 8259. |
| Length budget | A limit on an output in a countable unit, allocated to each part where parts differ in importance. |
| Markdown | Plain-text conventions in which symbols mark structure and emphasis for a renderer to display. |
| Production-ready structured output | An output path in which every failure is detected, classified, routed and monitored. |
| Reformatting | Transforming existing content into another shape or syntax without changing what it says. |
| Renderer | Software that reads markup and displays it as formatting. |
| Schema | A formal description of the names, types, arrangement and permitted values a reply must carry. |
| Semantic check | A check that an output's content agrees with the source and with its other values. |
| Structural consistency | The property that repeated outputs share the same parts, names, order and value types. |
| Structured output | A reply whose parts follow a defined pattern, so that each value can be located without interpreting prose. |
| Validation of an output | Checking a generated output against stated requirements before use, recording failures and routing them. |
| XML | A markup format that uses matched opening and closing tags to nest and label data. |
