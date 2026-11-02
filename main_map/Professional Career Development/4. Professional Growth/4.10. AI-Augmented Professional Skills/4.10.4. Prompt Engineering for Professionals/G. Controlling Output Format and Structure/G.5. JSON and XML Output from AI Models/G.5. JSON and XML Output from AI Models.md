# G.5. JSON and XML Output from AI Models

**Illustrative scenario.** An engineering team connects an AI model to an order-processing pipeline. The prompt asks for one JSON object per order. In testing, most replies parse, but some open with "Here is the JSON you asked for:", a few end with a trailing comma, and one stops mid-string when the reply reaches its length limit. The parser rejects each of them, and the nightly batch halts. The content of most replies was correct. The output was simply not yet machine-readable.

> **Definition — Machine-readable output:** text whose structure is precise enough that a program can read every value without guessing where the value starts, where it ends or what it belongs to.

> **Definition — JSON (JavaScript Object Notation):** a text format for structured data built from objects (sets of name and value pairs in braces), arrays (ordered lists in square brackets), strings, numbers, the booleans true and false, and null. RFC 8259, dated December 2017 and published as STD 90, defines the format.

> **Definition — XML (Extensible Markup Language):** a text format in which data is wrapped in named start and end tags. Tags nest, and a start tag may carry attributes.

> **Definition — JSON Schema:** the vocabulary used to describe the structure of JSON documents: which names may appear, which types their values must have and which are required.

**Why it matters**

- A program cannot act on a reply that a human would understand but a parser cannot read.
- A model reply is a boundary between two systems. Every boundary needs a format both sides agree on exactly.
- Syntax, structure and content are three separate tests. Passing one says little about the others.
- Prompts for machine-readable output are different from prompts for people: the reader is a program, which accepts no ambiguity and no decoration.
- Most failures are small punctuation or wrapping errors, which are cheap to fix once they are recognised and expensive to diagnose when they are not.

**Figure 1.** A reply passes several gates before its content reaches a system (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S["Prompt with shape, rules<br/>and an output container"]
    M["Model reply"]
    X{"Is the output container<br/>present and complete?"}
    P{"Does a strict parser<br/>read the text?"}
    V{"Do names, types and<br/>required keys match?"}
    C{"Do values match the source<br/>and the totals?"}
    A["Accept the record<br/>into the system"]
    R["Reject, log and retry<br/>in smaller batches"]

    S ==> M
    M ==> X
    X == "yes" ==> P
    P == "yes" ==> V
    V == "yes" ==> C
    C == "yes" ==> A
    X -- "no" --> R
    P -- "no" --> R
    V -- "no" --> R
    C -- "no" --> R

    class S core
    class X,P,V,C key
    class M detail
    class A good
    class R caution
```

---

## What JSON Is

JSON is simple enough to write by hand and strict enough that a parser can reject any text that breaks its rules. Its building blocks are few.

### The building blocks

- **Object** — a set of name and value pairs enclosed in braces. Names are strings in double quotes.
- **Array** — an ordered list enclosed in square brackets.
- **String** — text in double quotes. Quotation marks and backslashes inside the text are escaped with a backslash.
- **Number** — digits without quotation marks, such as `1080` or `12.50`.
- **Boolean** — `true` or `false`, in lower case.
- **Null** — `null`, in lower case, for a value that is deliberately empty.

A small valid object shows all of them at once.

```json
{
  "order_id": "A-20417",
  "total_gbp": 1080.00,
  "expedited": false,
  "lines": [
    {"sku": "PX-22", "quantity": 3},
    {"sku": "PX-40", "quantity": 1}
  ],
  "delivery_note": null
}
```

### What JSON does not allow

- **Comments** of any kind.
- **Single quotation marks** around strings or names.
- **Trailing commas** after the last item in an object or array.
- **Unquoted names**, such as a bare `order_id` on the left of a colon.
- **Values that JavaScript allows** but JSON does not, such as `undefined`.

> **Watch out:** a reply that looks like JSON to a person is not JSON if it contains any of the items above. The reader's eye forgives a comma that a parser will reject.

### Encoding

- **RFC 8259 states** that JSON text exchanged between systems outside a closed ecosystem must be encoded in UTF-8.
- **Practical effect:** accented letters, currency symbols and other non-ASCII text must arrive in the encoding both sides expect. A mismatch can corrupt a name or an address without any syntax error.

---

## What XML Is

XML solves the same problem with a different surface. Data sits between a start tag and an end tag, and the tags can nest to any depth.

### Elements and nesting

- **An element** is a start tag, its content and an end tag, such as `<order>` followed by content and `</order>`.
- **Well-formed** means every start tag has a matching end tag, and the tags nest without crossing. A single root element encloses the whole document.
- **Names are case-sensitive.** `<Total>` and `<total>` are different elements.
- **Attributes** sit inside the start tag, as in `<line sku="PX-22">`. They suit short labels; longer values usually belong in child elements.

### Where XML differs from JSON

- **Lists are repeated elements** rather than an array; a reader must know which elements belong to the same list.
- **Text and structure mix more freely,** which suits documents but makes data extraction harder.
- **XML is more verbose.** The same order takes more characters, because every value is wrapped in a named pair of tags.

**Figure 2.** The same order written as JSON and as XML (schematic).

![Figure 2. The same order written as JSON and as XML (schematic)](fig-G5-json-xml-order.svg)

### XML tags in prompts

The word "tag" in a prompt means something lighter than in an XML document. Prompt tags mark where a section begins and ends. They need not form a complete XML document, although they can be used that way. What matters is that the names are consistent and describe the content they enclose.

---

## Asking for JSON or XML

A good request makes four things explicit: the format and its boundaries, the names and types, the shape of the answer and the rules for absence.

### Name the format and its boundaries

- **State the rule plainly:** "Return a single JSON object and nothing else."
- **Forbid wrappers.** Ask the model not to add introductions, closing remarks or Markdown code fences, because each of these breaks a parser.
- **Say what counts as the whole answer.** If the object must sit inside a named tag, say so, and say that the tag is the only thing to output.

### Name the keys, types and required status

- **Spell each key exactly,** with the same case and punctuation the consuming system expects.
- **Give the type of each value:** string, integer, decimal number, boolean, array of a named type, or object with named keys.
- **Mark which keys are required.** A key that may be absent should be named as optional, so the reader knows whether absence is an error.
- **Fix the allowed values** for categorical keys, such as "status must be one of: open, closed, unknown".
- **Choose one rule for absence** and apply it everywhere: `null`, or an empty string, or omission. A pipeline that meets three different conventions has to handle all three.

### Show the target shape once

- **A single example** of the shape is more useful than a long list of rules. The model copies the structure reliably.
- **Use placeholders that cannot be mistaken for data.** Models copy example values. Writing the example's values as type descriptions, such as `"string"` or `"number, two decimal places"`, marks them as descriptions.
- **Show the empty case.** An example with an empty array tells the model what to do when there are no items.

```json
{
  "order_id": "string",
  "total_gbp": "number, two decimal places",
  "lines": [{"sku": "string", "quantity": "integer"}],
  "delivery_note": "string or null"
}
```

### Ask for XML by naming the elements

- **Name the root element** and each child element, with its order.
- **Say which values are attributes** and which are element text.
- **Say how repeated items are written:** one element per item, with the same name.
- **Ask for the same discipline as in JSON:** no text outside the root element, and no comments unless the consumer expects them.

---

## Tags That Separate Parts of a Prompt

A machine-readable prompt usually contains instructions, source material, a shape and an empty output container. When these run together, the model can confuse them. Anthropic's documentation on XML tags in prompts describes the remedy: tags help separate instructions, examples and context, and they can reduce misinterpretation. Asking for XML tags in the output makes replies easier to post-process.

**Figure 3.** Tags separate the prompt's parts, and the output is read only from the result section (schematic).

![Figure 3. Tags separate the prompt's parts, and the output is read only from the result section (schematic)](fig-G5-tagged-prompt.svg)

### Choosing tag names

- **Name by role, not by appearance:** `instructions`, `source_document`, `output_format`, `result`.
- **Keep names consistent** across all prompts that feed the same pipeline, so that a template can be reused.
- **Keep nesting shallow.** One level of tags around each section is easier to maintain than a deep tree.
- **Name the output container** in the instructions, and extract only its content. The parser then reads a predictable place.

### Using tags to extract the answer

- **The output tag marks the boundary.** Anything outside it is discarded by the code that reads the reply, not by the model.
- **The extracted content** is then parsed as JSON or XML and validated.
- **Removing prose by a loose pattern is risky.** A pattern that matches the first opening brace can capture part of an object or the wrong object if the reply contains two. Strict extraction, with the failure logged, is safer.

> **Watch out:** tags reduce misreading; they do not force obedience. A source document that itself contains a closing tag can end the section early. Replace or escape such text before the source is inserted.

---

## Parseable Is Not Correct

The most common mistake in machine-readable prompting is to treat a reply that parses as a reply that is right. Three separate tests are needed, and they fail in different ways.

| Layer | Question | How it is checked | Example failure |
|---|---|---|---|
| Syntax | Can a parser read the text at all? | A strict JSON or XML parser | A trailing comma, an unescaped quotation mark, a truncated reply |
| Structure | Do the names, types and required keys match the shape? | A validator working from the schema | A total returned as the string "1080" where a number is required |
| Content | Do the values match the source? | Tracing values, recalculating totals, sampling | A total of 1,800 where the source states 1,080 |

- **A reply can pass syntax and structure** and still fail content. The number is correctly typed and perfectly formed, and it is wrong.
- **JSON Schema vocabulary** describes the structure precisely enough for a validator to check it. A validator can confirm that a value is a number; it cannot confirm that the number is the right one.
- **Structure is a gate, not a guarantee.** Passing the gate means the reply can be used. It does not mean the reply can be trusted.

**Figure 4.** The three layers of checking, each with its own repair (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S["Model reply"]
    G1{"Syntax: does a strict<br/>parser read the text?"}
    G2{"Structure: do names, types<br/>and required keys match?"}
    G3{"Content: do values match<br/>the source and the totals?"}
    F1["Repair the prompt or<br/>the extraction rule"]
    F2["Tighten the type rules<br/>or add a validator"]
    F3["Trace a sample and<br/>correct the instruction"]
    U["Use the record"]

    S ==> G1
    G1 == "yes" ==> G2
    G2 == "yes" ==> G3
    G3 == "yes" ==> U
    G1 -- "no" --> F1
    G2 -- "no" --> F2
    G3 -- "no" --> F3

    class S core
    class G1,G2,G3 key
    class U good
    class F1,F2,F3 caution
```

### Constraining the generator

Prompts ask the model for a format; some systems also restrict the model while it writes. The studies below show the difference.

**Study card — Willard and Louf (2023), "Efficient Guided Generation for Large Language Models" (arXiv 2307.09702)**

- **Method:** generation is constrained by regular expressions and context-free grammars. The constraint is formulated as a finite-state machine, and an index is built over the model's vocabulary.
- **Properties:** the approach is model-agnostic and is implemented in the Outlines library.
- **Implication:** the shape of the output can be enforced at the point of generation, rather than checked afterwards.

**Study card — Geng, Josifoski, Peyrard and West (2023), "Grammar-Constrained Decoding for Structured NLP Tasks without Finetuning" (EMNLP 2023)**

- **Tasks:** information extraction, entity disambiguation and constituency parsing, each with its output space described by a formal grammar.
- **Finding:** grammar-constrained language models substantially outperformed unconstrained ones.
- **Implication:** constraining the output space can improve the usefulness of the output without retraining the model.

**Study card — JSONSchemaBench (arXiv 2501.10868, 2025)**

- **Design:** about 10,000 real-world JSON schemas were used to evaluate six constrained-decoding frameworks on efficiency, coverage and output quality.
- **Finding:** the frameworks differ in how many real schemas they support.
- **Implication:** a constraint method that works on a tutorial schema may not cover the schema an actual system uses. Test the real schema.

**Study card — OpenAI, "Introducing Structured Outputs in the API" (6 August 2024)**

- **Aim:** Structured Outputs aims to make the output match a developer-supplied JSON Schema.
- **Distinction:** JSON mode improves validity but does not guarantee conformance to a particular schema.
- **OpenAI's own evaluation:** on a complex-schema evaluation, gpt-4o-2024-08-06 scored 100 per cent and gpt-4-0613 scored under 40 per cent.

> **Watch out:** constraining the generator restricts the shape of the output. It does not check that the values are true. A correctly shaped order total can still be the wrong total.

**Figure 5.** How a constrained decoder and a validator divide the work (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','actorBkg':'#FFFFFF','actorBorder':'#222222','noteBkgColor':'#F2F2F2','noteBorderColor':'#555555','titleColor':'#111111'}}}%%
sequenceDiagram
    participant W as Writer
    participant M as Model
    participant G as Grammar mask
    participant V as Validator
    W->>M: Prompt with schema and rules
    loop Each token written
        M->>G: Propose the next token
        G-->>M: Allow only tokens that keep the output valid
    end
    M-->>W: Complete output
    W->>V: Check structure and values
    V-->>W: Pass, or fail with the fault named
```

---

## Failure Modes That Break Parsers

Most parser failures come from a small set of causes. Each has a recognisable symptom and a simple remedy.

**Figure 6.** Families of failure that stop a reply from parsing or from being used (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','cScale0':'#BCD5EE','cScale1':'#FFFFFF','cScale2':'#E6E6E6','cScaleLabel0':'#000000','cScaleLabel1':'#000000','cScaleLabel2':'#000000','titleColor':'#111111'}}}%%
mindmap
  root((Parser failures))
    Wrapping text
      Prose before or after the object
      Markdown code fences
    Punctuation
      Trailing commas
      Single quotation marks
    Characters
      Unescaped quotation marks
      Raw line breaks in strings
    Completeness
      Truncation at the length limit
    Types and names
      Numbers sent as strings
      Duplicate names in one object
```

### Prose around the object

- **Symptom:** the reply begins with "Here is the JSON" or ends with an explanation.
- **Remedy:** forbid the wrapper in the prompt, and extract only the content of the output tag in code.
- **Watch out:** a model that obeys most of the time will still add a preface occasionally. Design for the exception.

### Markdown code fences

- **Symptom:** the reply begins with three backticks and a language name, and ends with three backticks.
- **Why it breaks:** the fence is Markdown syntax. A JSON parser sees the backticks as invalid text.
- **Remedy:** either strip the fence in code before parsing, or forbid it in the prompt. Stripping must be strict, so that the fence is removed only when it is present at both ends.

### Trailing commas

- **Symptom:** a comma after the last item of an array or the last pair of an object.
- **Why it breaks:** many programming languages accept a trailing comma. JSON does not, so a parser that follows the standard rejects it.
- **Remedy:** the prompt should state that the last item has no comma after it. Where a pipeline repairs trailing commas automatically, count each repair, because a rising count signals a prompt problem.

### Unescaped quotation marks, backslashes and line breaks

- **Symptom:** a string containing a quotation mark ends early, or a line break splits the string.
- **Why it breaks:** a quotation mark inside a string must be written as a backslash followed by a quotation mark. A backslash must be doubled. A line break inside a string must be written as the two characters backslash and n. RFC 8259 requires control characters inside strings to be escaped.
- **Remedy:** a serialiser that writes the object, rather than the model writing raw text, avoids this family entirely. Where the model writes the text, test values that contain quotes, backslashes and line breaks.

> **Watch out:** a reply can look correct in a chat window and fail in code because of an invisible character or a line break inside a value. Test the output with the real parser, not by eye.

### Truncation

- **Symptom:** the reply ends in the middle of a string or without its closing brackets.
- **Why it breaks:** output stops when the length limit is reached. A reply cut off in this way is incomplete, and a parser rejects it. Truncation is a property of the length of the output, not of the format: JSON or XML can be cut off just as prose can.
- **Remedy:** treat a failed parse at the end of the text as a truncation until shown otherwise. Measure how long a typical reply is, and set batch sizes so that a typical reply stays well inside the limit. Split long inputs into smaller batches, ask for less output per item, and never accept a partial result silently. This is a design decision, not a property of JSON or XML.

### Wrong types

- **Symptom:** a number arrives as a string with a thousands separator, `"1,250.00"`; a boolean arrives as `"yes"`; a missing value arrives as the string `"null"`.
- **Why it breaks:** the parser accepts the syntax, but the consuming system expects a number, a boolean or a real null, and fails later or silently converts the value.
- **Remedy:** state the type of each key, forbid thousands separators in numbers, and validate types after parsing.

### Duplicate names

- **Symptom:** one object contains the same name twice, usually with different values.
- **Why it breaks:** RFC 8259 states that names within an object should be unique. Where they are not, the behaviour of parsers is unpredictable, and different systems may keep different values.
- **Remedy:** validate names for uniqueness as part of the structure check.

---

## Designing a Machine-Readable Prompt

A prompt for machine-readable output has a predictable structure. Each part does one job.

1. **Instructions:** the task, the rules for absence and the output-only requirement, in a short paragraph.
2. **Shape:** the target object or elements, with placeholder values and types.
3. **Source:** the material to be processed, inside its own tag.
4. **Output container:** an empty tag in which the answer must appear.
5. **Edge cases:** one example of an empty result and one of an unusual but valid input, where the rules are hard to infer.

### Principles for the design

- **One record per input.** Process one order, one invoice or one document per call, unless the schema is built to hold a list.
- **Arrays for lists.** Never encode a list as a delimited string inside a single value.
- **Stable names across versions.** A key renamed in a prompt revision breaks every consumer that reads it.
- **Explicit absence rules.** Decide once whether a missing value is `null`, an empty string or an omitted key, and state it.
- **Test the edges.** Include inputs with quotation marks, accents, long lists, empty fields and a deliberately large source, because most failures live there.

### Worked example (illustrative): extracting invoice data

1. **Keys:** invoice_number (string), issue_date (string in year-month-day form), total_gbp (number with two decimal places), lines (array of objects with description, quantity and line_total).
2. **Rules:** output only a JSON object inside the result tag; use null for missing values; no thousands separators in numbers; no trailing commas.
3. **First test:** twenty invoices are processed. Seventeen parse. Two have a trailing comma after the last line item. One stops after sixty lines of a long invoice.
4. **Repair the causes:** the prompt states the comma rule explicitly and the parser logs each failure. The long invoice is split into batches of smaller sections, and the batch rule is documented.
5. **Structure test:** nineteen pass. One has total_gbp as the string "1,250.00". The fix is the explicit rule on numbers, and the type validator now rejects this case before it reaches the system.
6. **Content test:** ten invoices are traced by hand. One total does not equal the sum of its line totals. The model has added the lines incorrectly. The fix is to ask for line totals only, and to compute the invoice total in code.
7. **Conclusion:** the reply passes syntax, then structure, then content. Each layer caught a different fault, and no single test would have caught all of them.

> **Key point:** the order of the tests matters. Syntax failures are cheap to detect and must be cleared first; content checks are expensive and should run on a sample once the structure is reliable.

### Case study (illustrative): an order pipeline that parsed but was wrong

- **Situation:** a distributor used an AI model to turn customer order emails into records for its order system. Each reply was parsed by the import code before it was written to the system.
- **Problem:** some replies failed to parse, and the import halted. The team added a pattern that removed any text before the first opening brace and after the last closing brace.
- **Actions:**
  1. The pattern removed the failures, and the import ran again.
  2. A later batch revealed that some replies contained a preface with a brace in it. The pattern captured a fragment of an object, which parsed as a valid but partial record.
  3. The team replaced the pattern with extraction of the output tag, and added strict parsing with logging of every rejected reply.
  4. They added a structure validator and a daily trace of a random sample of records against the emails.
- **Result:** parse failures became rare, and partial records stopped reaching the order system.
- **Side effects:** logging and validation added processing time. The sample trace found a second class of fault: occasional wrong quantities, which no parser or validator could detect.
- **Lesson:** a reply that parses is a gate, not a guarantee. The most dangerous outputs are the ones that pass every syntax check.

---

## Open Questions

- **How much of a schema belongs in the prompt, and how much should be enforced by constrained generation or validation?**
  - Each approach has a cost. The published evaluations of constrained methods differ in scope, and real schemas may not be covered.
- **Does a strict output format reduce the quality of reasoning?**
  - The study by Tam, Wu, Tsai, Lin, Lee and Chen (2024) reports a significant decline in reasoning under format restrictions, with stricter constraints generally causing greater degradation on reasoning tasks. How far this applies to extraction tasks is an open question that needs testing in each setting.
- **How should a legitimately long output be handled?**
  - Splitting input into batches works when items are independent, but it is less clear how to split a single document whose parts depend on one another.

---

## Summary

- **Machine-readable output** must be read by a program without guessing, so its syntax, names and types have to be exact.
- **JSON** has objects, arrays, strings, numbers, booleans and null. It allows no comments, no single quotation marks, no trailing commas and no unquoted names.
- **XML** wraps data in nested, well-formed tags, with lists written as repeated elements.
- **Specify the format, the names and types, the required keys, the absence rule and the shape,** then show the shape once with placeholders that cannot be mistaken for data.
- **Tags separate the parts of a prompt** and mark the output container, so the reply can be read from a known place.
- **A parseable reply is not a correct reply.** Test syntax, then structure, then content, and treat each layer as a separate gate.
- **Constrained generation** restricts the shape of the output while the model writes, but it does not check the values.
- **The common failures** are prose around the object, code fences, trailing commas, unescaped characters, truncation, wrong types and duplicate names. Each has a specific cause and remedy.

---

## Self-Check

1. Define machine-readable output in your own words, and give one example of a reply that a person can understand but a program cannot read.
2. Name the six kinds of value that JSON allows.
3. List three things that JSON does not allow, and explain why a reply containing one of them is not JSON.
4. What does RFC 8259 require for JSON text exchanged between systems outside a closed ecosystem?
5. Explain what it means for an XML document to be well-formed, and give an example of a repeated list written as elements.
6. Write the key rules you would state in a prompt that asks for an order record, including the rule for a missing value.
7. Why is it useful to show the target shape with placeholder values written as type descriptions rather than as realistic data?
8. Explain how tags separate a prompt's parts and why the output container should be named in the instructions.
9. A reply passes a JSON parser, and the total is correctly typed as a number, but the number is wrong. Which test should have caught this, and what kind of check does it require?
10. What is the difference between asking a model for a format and constraining the model while it generates?
11. A pipeline removes all text before the first opening brace and after the last closing brace. Describe two ways this can produce a wrong result.
12. A reply ends in the middle of a string. What should the pipeline conclude, and what three changes would reduce the chance of it happening again?
13. A team says its prompt is finished because every test reply parses. Explain why this conclusion is premature and what additional tests you would run.
14. A model returns a number as the string "1,250.00". Which layer of the three-layer test catches it, and what prompt rule prevents it?

### Answer Key

1. Machine-readable output is text whose structure is precise enough for a program to read each value without guessing. A reply that begins with "Here is the JSON you asked for:" is readable to a person but breaks a parser, which expects the first character to start the data.
2. Objects, arrays, strings, numbers, booleans (true and false) and null.
3. Comments, single quotation marks around strings or names, trailing commas, unquoted names and values that only JavaScript allows, such as undefined. A reply containing any of these breaks the rules of the standard, so a strict parser rejects it even though it resembles JSON.
4. Such text must be encoded in UTF-8.
5. A well-formed XML document has every start tag matched by an end tag, the tags nest without crossing, and a single root element encloses the whole. A repeated list is written as several elements with the same name, one per item.
6. The rules should state: return a single JSON object and nothing else; spell each key exactly; give the type of each value; mark required keys; fix allowed values for status; use null for a missing value everywhere; and forbid thousands separators in numbers.
7. Realistic data gets copied into the output as if it were real, so the model may return the example's values. Placeholders written as type descriptions make it clear that they are descriptions rather than data.
8. Tags mark where each part begins and ends, which reduces misreading. Naming the output container in the instructions tells the model where to write the answer, and it lets the code extract the answer from a known place.
9. The content test should have caught it. It requires tracing the value to the source or recalculating it, because a structure validator can confirm the type of a value but not whether it is the right number.
10. Asking is a request in the prompt that the model may or may not follow. Constraining restricts the tokens the model may produce at each step, so the output follows a grammar or schema by construction. Constraining does not check the values.
11. First, a preface that contains a brace can be captured, so the result is a fragment of an object that parses but is incomplete. Second, if the reply contains two objects, the pattern may capture from the first opening brace to the last closing brace, which produces an invalid or merged result.
12. The pipeline should conclude that the reply was truncated, because output stopped at the length limit, and should not accept it. Changes include splitting input into smaller batches, asking for less output per item, and logging truncations so the batch size can be tuned.
13. Parsing shows only that the syntax is valid. The prompt also needs structure tests against the schema, including types and required keys, and content tests that trace values to the source and recalculate totals. Edge cases such as quotation marks, long lists and empty fields should be included.
14. The structure layer catches it, because the type is a string where a number is required. The prompt rule is to state that numbers are written without thousands separators, with a fixed number of decimal places.

---

## Glossary

| Term | Meaning |
|---|---|
| Array | An ordered list of values in square brackets in JSON |
| Boolean | The value true or false |
| Constrained generation | Restricting, at each step, which tokens a model may produce so that the output follows a grammar or schema |
| Element | In XML, a start tag, its content and an end tag |
| Escape | A backslash sequence that lets a character appear inside a string, such as \" for a quotation mark |
| JSON | JavaScript Object Notation, a text format built from objects, arrays, strings, numbers, booleans and null |
| JSON Schema | The vocabulary used to describe the structure of JSON documents |
| Key | A name in a JSON object, written as a string in double quotes |
| Null | The JSON value that represents deliberate absence |
| Object | A set of name and value pairs in braces in JSON |
| Output container | A named tag or field in which the model must place its answer |
| Parseable | Readable by a parser, which checks syntax and nothing more |
| Prose wrapper | Introductory or closing text around a structured reply |
| Schema validation | Checking that a parsed document has the required names and types |
| Trailing comma | A comma after the last item of an object or array, which JSON does not allow |
| Truncation | Output that stops before it is complete, usually at the length limit |
| Well-formed | In XML, having matched and properly nested tags under a single root |
| XML | Extensible Markup Language, a text format in which data is wrapped in named, nesting tags |
