# G.12. Production-Ready Structured Output Design

**Illustrative scenario.** A claims-intake service runs for months with almost no parse failures. Then a batch of long documents arrives, a share of replies stop partway through an object, and the import halts for hours. Later, a prompt edit changes how one date is written, and every reply still parses. Production-ready design treats each of these events as ordinary: it detects the failure, sends it down a defined route and keeps watching for the faults that never announce themselves.

> **Definition — Production-ready structured output:** an output path in which every failure is detected, classified, sent down a defined route and monitored over time.

> **Definition — Constrained decoding:** a method that restricts, at each generation step, which tokens a model may produce, so that the output follows a grammar or a schema.

> **Definition — Fallback route:** a defined alternative path for an output that cannot be accepted automatically, such as a split and retry, a hold for review or a logged rejection.

> **Definition — Schema version:** an identifier for one exact schema, recorded with every output produced under it.

**Why it matters**

- A prompt tested on a sample is evidence about that sample. Production brings rarer inputs, longer inputs, time, and changes on both sides of the pipeline.
- Consumers of structured output often act automatically. A bad value can reach a ledger or a case file before any person sees it.
- Failures have different causes (syntax, structure, content, completeness and operations), and each needs its own detection.
- Reliability belongs to the whole path, from the request to the stored record, not to any one component in it.

---

## What Changes Between Testing and Production

- **Inputs:** rare shapes become common; long documents, scanned text and mixed languages arrive; an empty field becomes a daily event.
- **The model:** the model, or its settings, may change, and replies change with them, sometimes subtly.
- **The schema:** consumers ask for new fields and rename old ones. Each change alters the output.
- **The consequence:** an error that once wasted a reviewer's time can now enter a system of record unless a route stops it.
- **The volume:** a failure rate too small to see in a test becomes a steady trickle at production volume.

**Figure 1.** Families of production failure, grouped by where they arise.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','cScale0':'#BCD5EE','cScale1':'#FFFFFF','cScale2':'#E6E6E6','cScaleLabel0':'#000000','cScaleLabel1':'#000000','cScaleLabel2':'#000000','titleColor':'#111111'}}}%%
mindmap
  root(("Production failures"))
    Shape
      Unparseable replies
      Missing or extra keys
      Wrong types
    Completeness
      Truncated replies
      Empty required fields
    Meaning
      Valid but wrong values
      Invented content
      Drifted classifications
    Operations
      Timeouts and outages
      Duplicate writes on retry
      Unreadable inputs
    Change
      Prompt edits
      Schema changes
      Model updates
```

---

## Constrained Decoding in Production

Constrained decoding changes the odds of a fault at the point where it arises. Its limits are as important as its benefits.

### What the constraint guarantees

- **Shape while writing:** with a supported schema, the output follows the grammar or structure as it is generated. This removes a whole family of syntax faults.
- **Not values:** a correctly shaped total can still be the wrong total.
- **Not completeness:** if generation stops at a length limit, the output can still be incomplete.
- **Not the truth of an answer:** a constraint can force a field to take a permitted value, which can hide that the model had no good basis for choosing it.

> **Watch out:** a constraint that always succeeds can hide a fault. A forced value looks valid, and a dashboard that counts only parse failures will report no problem at all.

**Study card — Willard and Louf (2023), "Efficient Guided Generation for Large Language Models"**

- **Method:** generation is constrained by regular expressions and context-free grammars, using a finite-state formulation and an index built over the model's vocabulary.
- **Properties:** the approach is model-agnostic and is implemented in the open-source Outlines library.
- **Production implication:** the constraint lives inside the generation step, so the schema must be expressible in the supported formalism, and the implementation must be tested against the schema actually in use.

**Study card — JSONSchemaBench (2025)**

- **Design:** about 10,000 real-world JSON schemas were used to evaluate six constrained-decoding frameworks on efficiency, coverage and output quality.
- **Results:** the frameworks differ in how many real schemas they support.
- **Production implication:** a framework that handles a tutorial schema may not handle the schema in production. Coverage depends on the schema and the framework together, so both must be tested.

**Study card — OpenAI (2024), "Introducing Structured Outputs in the API"**

- **Aim:** outputs that match a developer-supplied JSON Schema.
- **Distinction:** JSON mode improves validity but does not guarantee conformance to a particular schema.
- **Vendor evaluation:** on a complex-schema evaluation run by the vendor, one model scored 100 per cent and an earlier model scored under 40 per cent.
- **Production implication:** these figures come from one vendor's evaluation of one schema set. They show why conformance must be tested rather than assumed, but they do not measure your schema.

Geng and colleagues (2023) reported a related result for grammar-constrained decoding on information extraction, entity disambiguation and constituency parsing, where constrained models substantially outperformed unconstrained ones. Those gains were measured on those tasks, so a production task still needs its own test.

---

## The Failure Paths That Remain

No constraint removes the need for gates. Each reply should pass through an explicit sequence of checks, and each failure should have a route.

**Figure 2.** The gates a reply passes before it is accepted, and the route each failure takes.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    A["Reply received"]
    G1{"Closes cleanly at the<br/>top level?"}
    G2{"Parses and matches<br/>the schema version?"}
    G3{"Status field says<br/>answered?"}
    OK["Accept and record<br/>the schema and prompt versions"]
    T["Split the input and retry<br/>once, then hold"]
    S["Route the non-answer<br/>to its own queue"]
    R["Reject, keep the raw reply,<br/>log and hold for review"]

    A ==> G1
    G1 == "yes" ==> G2
    G1 -- "no" --> T
    G2 == "yes" ==> G3
    G2 -- "no" --> R
    G3 == "yes" ==> OK
    G3 -- "no" --> S

    class A core
    class G1,G2,G3 key
    class OK good
    class T,S detail
    class R caution
```

### Truncation

- **Symptom:** the reply ends inside a string, or before the closing of the top-level object.
- **Cause:** generation stopped at a length limit, whatever the method used.
- **Design:** measure the length of typical replies, set batch sizes so that a typical reply sits well inside the limit, and treat an unclosed reply as a failure, never as a partial success.
- **Watch out:** long documents are the usual trigger. A design can pass tests on short samples and fail only in the first long batch.

### Non-answers and refusals

- **Symptom:** the reply declines, says the source does not contain the value, or fills every field with empty values.
- **Design:** include a typed status field with values such as answered, not in source and cannot determine. A non-answer then becomes data that the pipeline can route, rather than an error or an invented value.
- **Watch out:** a schema that demands a value for every required field forces an answer. The forced answer is often a guess that looks valid.

### Valid but wrong

- **Symptom:** every reply parses, every field has the right type, and some values are wrong.
- **Detection:** content checks on samples, reconciliation with source records, and monitoring of value distributions.
- **Watch out:** this is the failure that a production team tends to meet last, and it does most of the damage.

### Source-driven failures

- **Symptom:** a scanned page yields no text, a document arrives in an unexpected language, or an attachment is corrupt.
- **Design:** classify inputs before generation, and route unreadable ones to a separate path rather than through the schema.

---

## Versioning Schemas and Prompts

- **Identify every version.** Each schema and each prompt carries a version identifier, and every output records the versions that produced it.
- **An additive change is compatible.** A new optional field is safe for consumers that ignore fields they do not use.
- **Renaming, changing a type or making an optional field required is breaking.** So is a change in what a label means, even when its spelling stays the same.
- **Deprecate in steps.** Run the old and new versions side by side, let consumers move, and retire the old version on a stated date.
- **A prompt edit is a schema change** whenever it alters what a value means. Review it as one.

**Figure 3.** The rollout of a breaking change, from drafting to retirement of the old version.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant P as Producer team
    participant Q as Quality check
    participant C as Consumer system
    P->>Q: New schema and prompt versions drafted
    Q->>P: Replay past inputs and compare with expected records
    P->>C: Shadow run with new output logged but not used
    C->>P: Mismatches reviewed and consumer updated
    P->>C: Old version still serves production
    C->>P: Cut over to the new version
    P->>C: Old version retired on a stated date
```

---

## Monitoring Over Time

A single success rate hides which layer failed, and a parse rate can stay steady while content quality falls. Each signal below reveals one kind of fault and misses the others.

| Signal | What it reveals | What it misses |
|---|---|---|
| Parse and structure failure rate | Syntax and shape breakage | Valid replies with wrong values |
| Missing-value rate per field | Silent omission, or a field that stopped being filled | Cases where an empty value is correct |
| Distribution of enumeration values | Drift in classification | Whether each label is the right one |
| Truncation count | Replies that reached the length limit | The meaning of the replies that did not |
| Non-answer rate | Inputs the schema cannot serve | Non-answers wrongly recorded as answers |
| Sampled content audit | Wrong values and invented content | Anything outside the sample; slow and costly |
| Consumer rejection rate | Real impact on downstream systems | Problems the consumer tolerates silently |

**Figure 4.** Parse failures can stay flat while content errors rise after a prompt change (schematic; not plotted from data).

![Figure 4. Parse failures can stay flat while content errors rise after a prompt change (schematic; not plotted from data)](fig-G12-monitoring-divergence.svg)

- **Track each layer separately.** Report syntax, structure, completeness, non-answers and content as distinct series.
- **Watch distributions.** Shifts in the spread of values often reveal drift before failures do.
- **Audit a random sample** of accepted records against their sources, on a fixed schedule.
- **Set thresholds by consequence.** A small rise in a field that feeds a payment matters more than a larger rise in a free-text field.

> **Watch out:** the typical pattern of silent failure is a flat parse rate with a rising content error rate. It appears when a prompt change alters values rather than shape, and a team that watches only parsing will not see it.

---

## Fallbacks and Routes for Failed Output

- **Accept:** the reply passes every gate and enters the system, with its versions recorded.
- **Retry once:** only when the failure looks transient, such as a timeout. Retries repeat the cost and can duplicate a record, so the write must be idempotent: running it twice must leave one record.
- **Split and retry:** for truncation, divide the input and process each part against the same schema.
- **Hold for review:** a person checks the output before it is used.
- **Reject and log:** the raw reply is kept with its input, so the failure can be studied.
- **Keep the last known good:** for a summary or dashboard, the previously accepted value can stand until the new one is confirmed.

Choosing between these routes is a question of frequency and consequence. A rare fault with serious consequences should fail closed, meaning it stops and waits for a person. A frequent, minor fault can be handled automatically, with its trend logged.

**Figure 5.** Choosing a fallback route by how often a fault occurs and how serious its consequence is (schematic).

![Figure 5. Choosing a fallback route by how often a fault occurs and how serious its consequence is (schematic)](fig-G12-fallback-matrix.svg)

> **Watch out:** a retry that succeeds on a second try is not proof that the first failure was harmless. Log the first failure, or the trend that would reveal a systematic problem disappears.

### Fail closed or fail open

- **Fail closed** when a wrong record would be costly to undo: payments, legal positions, medical or safety information.
- **Fail open with flags** when a partial result is still useful and clearly marked, such as an analytics summary that notes which fields were missing.
- **Never fail silently.** Both routes must leave a visible trace.

---

## Release Discipline

- **Test every change against past inputs** with known expected records, and compare the old and new outputs field by field.
- **Roll out in steps:** a small share of traffic first, then the rest, with the monitoring signals watched between steps.
- **Keep raw replies for a stated period,** so that a fault can be reproduced. Retention needs a policy and access controls, because raw replies may hold personal data.
- **Record the versions with every output,** so that a fault found later can be traced to the prompt and schema that produced it.

### Case study (illustrative): claims intake after a long-document spike

- **Situation:** an insurer's intake service used a model to turn claim documents into records for its claims system. Each reply was parsed and imported automatically.
- **Problem:** parse failures had been rare. After a batch of long documents, a noticeable share of replies ended partway through, and the import halted each time.
- **Diagnosis:**
  - truncated replies were treated as ordinary parse failures and retried whole, which repeated the cost and produced the same truncation;
  - the records that imported successfully were not monitored for content;
  - a later prompt edit changed how one date was written, and the schema accepted both forms because the field allowed any string.
- **Actions:**
  1. The team detected truncation at the top-level closing, split long documents by page range, and held a part that failed again.
  2. They added a status field with the values answered, not in source and cannot determine.
  3. They kept raw replies for a stated period and made the import idempotent, so that a retry could not duplicate a record.
  4. They recorded the prompt and schema versions with each output, and changed the date field to a single format with a type check.
  5. They added a weekly audit of a random sample of accepted records against their source documents.
- **Result:** no partial records reached the claims system after the change. The audit later caught the date drift that the parser had accepted, and the team rolled back to the previous prompt version.
- **Side effects:** split retries took longer for long documents, and the raw-reply store needed a retention policy and access controls.
- **Lesson:** a production system is judged by what it does when it fails. The parser was not the weak point. The weak points were the absence of routes and the absence of content monitoring.

### Worked example (illustrative): choosing a route for a failed reply

1. **Input:** a long contract. The reply stops inside its line items.
2. **Gate one, completeness:** the top-level object never closes. The fault is classified as truncation.
3. **Route:** the contract is split by page range into two parts, and each part is processed against the same schema.
4. **Gate two, structure:** part one parses. Part two parses, but its line totals are strings with thousands separators.
5. **Route:** part two is held. The structure fault is not transient, so it is not retried; the raw reply is logged and counted against the prompt version.
6. **Gate three, content:** part one's totals are reconciled with the contract's stated totals and agree. The reconciliation for part two cannot run until its structure is corrected.
7. **Conclusion:** each fault took a route that matched its class. A single retry rule would have repeated the truncation and discarded the structure fault.

---

## Open Questions

- **How can a production system detect valid but wrong values at scale?**
  - Sampled audits are slow and cannot cover everything. Automated reconciliation works only where an independent source exists to check against.
- **How long can a schema stay stable while the model and the consumers change?**
  - Compatibility rules help, but a change in a model's behaviour can alter values without any change to the schema.
- **Are fallback routes safer with people or with a second automated pass?**
  - A second model pass can repeat the first pass's blind spot. Human review is slower and costs more, and its reliability depends on the reviewer's workload.

---

## Summary

- **Production-ready output** detects every failure, classifies it, routes it and monitors it over time.
- **Constrained decoding** removes many syntax faults, but it does not check values, completeness or the honesty of a forced answer.
- **Coverage is specific:** a framework's support for a schema must be tested on the schema in use.
- **Gates and routes:** check completeness, structure and status in order, and give each failure a route such as split and retry, hold, reject or accept.
- **Non-answers are data.** A typed status field lets the pipeline route a refusal or a missing source without inventing a value.
- **Version everything.** Breaking changes need a shadow run, a side-by-side period and a stated retirement date.
- **Monitor by layer.** A flat parse rate can hide rising content errors, so audit a random sample against sources.
- **Choose fallbacks by frequency and consequence.** Rare, serious faults fail closed; frequent, minor faults are handled and trended.

---

## Self-Check

1. Define production-ready structured output in your own words. What must happen to every failure?
2. Name four kinds of production change that can alter structured output without a change to the code.
3. What does constrained decoding guarantee, and what does it leave unchecked?
4. A framework supports a tutorial schema but not a production schema. What does this tell you, and what would you test first?
5. Why is a status field such as "cannot determine" better than a schema that demands a value for every required field?
6. A reply ends in the middle of a string. What should the pipeline conclude, and which route should it take?
7. Why must an import be idempotent before a retry is allowed?
8. Distinguish an additive change from a breaking change, and give an example of a change to a label's meaning that is breaking even though its spelling is unchanged.
9. Describe the steps of a shadow run for a breaking schema change and say what each step protects against.
10. Parse failures are flat, but a sampled audit finds a rising rate of wrong amounts. Explain how this is possible and what the team should change in its monitoring.
11. Why might a retry that succeeds still need to be logged?
12. When would you choose to fail closed, and when would you fail open with flags?
13. A consumer proposes that every reply should be retried three times before any human sees it. Evaluate the proposal.
14. A team says its production design is complete because all tests parse. Identify what the conclusion leaves out.

### Answer Key

1. An output path in which every failure is detected, classified, sent down a defined route and monitored over time. Every failure must reach a route that leaves a visible trace, never silent acceptance or silent loss.
2. Any four of: changed inputs (longer or rarer documents); a changed model or setting; a changed prompt; a changed schema or consumer requirement; a changed upstream source format, such as a new scanning tool.
3. It guarantees, while the model writes, that the output follows the supported grammar or schema. It does not check that values are correct, that the output is complete when a length limit is reached, or that a forced answer has any basis.
4. Coverage depends on the schema and the framework together, so the tutorial result does not carry over. Test the production schema first, on the frameworks under consideration, including its most complex parts.
5. A required-value rule forces an answer, and the forced answer is often a guess that looks valid. A typed status lets the reply say honestly that the source does not contain the value, and the pipeline can route that case.
6. The pipeline should conclude that the reply was truncated, because generation stopped at the length limit. It should take the split-and-retry route, with the reply counted as a failure rather than accepted in part.
7. A retry repeats the write. Without idempotency, the same record can be stored twice, so running the write again must leave exactly one record.
8. An additive change, such as a new optional field, is compatible for consumers that ignore unused fields. A breaking change alters what existing consumers rely on. Changing the meaning of a label, for example from "approved" meaning checked to meaning signed off, is breaking even though the spelling is the same.
9. The producer replays past inputs against expected records to catch regressions. The shadow run logs the new output without using it, so the team sees real behaviour safely. Consumer mismatches are reviewed and the consumer updated, the old version keeps serving until cut-over, and retirement on a stated date ends the period of dual running.
10. Parse failures measure shape, not value. Wrong amounts are valid numbers, so only content checks or distribution monitoring can reveal them. The team should add sampled reconciliation against sources and monitor value distributions, alongside the parse rate.
11. A successful retry can hide a systematic fault. If each first attempt fails and the retry succeeds, the logs must still show the first failure, or the trend that signals a prompt or input problem disappears.
12. Fail closed when a wrong record would be costly to undo, such as payments or safety information. Fail open with flags when a partial result is still useful and clearly marked.
13. Three automatic retries can multiply cost and, without idempotency, duplicate records. A retry suits a transient fault, not a structural or content fault that will repeat. The proposal should be limited to transient failures, with each first failure logged and a route defined for the rest.
14. The conclusion leaves out content checks, completeness, non-answer handling, monitoring over time, version tracking, fallback routes and the behaviour of the system under load and in changes. Parsing is only one gate.

---

## Glossary

| Term | Meaning |
|---|---|
| Breaking change | A change that alters what existing consumers rely on, such as a rename or a changed type |
| Constrained decoding | A method that restricts the tokens a model may produce at each step so that output follows a grammar or schema |
| Coverage | The share of real schemas that a constrained-decoding framework supports |
| Fail closed | Stopping and holding an output for a person when a wrong record would be costly |
| Fail open with flags | Accepting a partial result only when it is clearly marked as partial |
| Fallback route | A defined alternative path for an output that cannot be accepted automatically |
| Idempotent write | A write that leaves exactly one record however many times it runs |
| Non-answer | A reply that declines, or reports that the source does not contain the value |
| Production-ready | Detecting, classifying, routing and monitoring every failure over time |
| Schema version | An identifier for one exact schema, recorded with each output |
| Shadow run | Running a new version alongside the old one, logging its output without using it |
| Truncation | Output that stops before it is complete, usually at the length limit |
