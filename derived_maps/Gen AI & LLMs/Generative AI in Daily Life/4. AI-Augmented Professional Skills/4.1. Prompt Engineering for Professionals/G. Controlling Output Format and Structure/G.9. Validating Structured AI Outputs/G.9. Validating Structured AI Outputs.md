# G.9. Validating Structured AI Outputs

**Illustrative scenario.** An accounts-payable team uses an AI model to read supplier invoices and pass the supplier, the line items and the total to its payment system. Most extractions parse and look right. But one output stops halfway through, another states an amount as text, a third reports a supplier name that appears nowhere on the invoice, and a fourth lists line items that do not add up to its total. Each failure is different, and each would have passed a quick glance.

> **Definition — Validation of an output:** the checking of a generated output against stated requirements before it is used, with each failure recorded and sent to a decision.

> **Definition — Semantic check:** a check that the content of an output agrees with the source material and with the other values in the same output.

**Why it matters**

- A structured output is trusted by the program that consumes it. A malformed or wrong value passes silently unless something checks it.
- Failures differ in kind. A parse error, a wrong type and a fabricated value need different responses, so one generic check is not enough.
- Errors in structured data look plausible. A made-up supplier name is as neat as a real one, so only a check against the source can catch it.
- Checks cost time, but a missing check costs more when a wrong value reaches a payment, a record or a report.

---

## Three Layers of Checking

Validation proceeds in layers. Each layer asks a different question, and a failure at one layer usually makes the next layer's check meaningless.

### Syntax: does the output parse?

- The output must be readable by the program that will consume it.
- Typical failures: text placed before or after the structure, a reply cut off at a length limit, a missing closing mark, or a stray character that breaks the reader.
- **Watch out:** a model may introduce an explanation before the structure, such as an introductory sentence. That sentence is enough to make an otherwise correct output unreadable to a parser.

### Structure: is it the expected shape?

- All required fields are present, each holds the expected kind of value, and each value lies within its allowed range.
- Typical failures: a number arriving as text, a missing required field, a status outside the allowed set, or a list with no items where at least one was required.
- Structural checks are exact. A program can test them without judgement.

### Meaning: is it true to the source?

- Each value must be supported by the source, and the values must agree with one another.
- Typical failures: a supplier name not on the invoice, a total that does not equal its parts, an end date earlier than its start date, or an entry that the source never mentions.
- Meaning checks need the source material, so the source must be kept with the output.

**Figure 1.** The three layers of checking, in the order they are applied (schematic).

![Figure 1. The three layers of checking, in the order they are applied (schematic)](fig-G9-three-layers.svg)

---

## Parsing Failures and What They Reveal

### Common ways an output fails to parse

- **Surrounding text:** an introduction or a closing remark placed outside the structure.
- **Truncation:** the output stops at a length limit, so the closing parts never arrive.
- **Unescaped characters:** a raw line break or control character inside a text value. RFC 8259 requires control characters inside strings to be escaped, so an unescaped one is a defect, not a style choice.
- **Encoding:** RFC 8259 states that JSON text exchanged between systems outside a closed ecosystem must be UTF-8 encoded. A validator should check encoding at the point where the output enters the system.
- **Duplicate names:** RFC 8259 says the names within an object SHOULD be unique. A validator must decide what to do with a duplicate rather than assume that one copy wins.
- **Delimited text:** RFC 4180 describes the common format for CSV files. A validator can count the fields in each row and flag any row that differs from the header.

### Handling a parse failure

- Keep the raw output. A failed parse is evidence; discarding it removes the means to diagnose the cause.
- Do not repair silently by guessing what was meant. A guessed structure can pass later checks while carrying the wrong content.
- Count parse failures by cause. A rising count of truncations points to a length problem; a rising count of surrounding text points to an instruction problem.

---

## Structural Checks

### Presence, type and range

- **Presence:** every required field exists, and optional fields are marked as optional.
- **Type:** a number is a number, not a string that looks like one. An amount written as "1,250.00" in text fails a numeric check even though a reader sees the same figure.
- **Range:** a percentage lies between zero and one hundred; a date falls in a plausible period; a quantity is not negative where negatives are impossible.

### Closed sets and counts

- Statuses, currencies and categories come from a closed set. A value outside the set is a failure, even when it is a sensible synonym.
- Counts matter too: a summary with no action items, or a list longer than the consuming system can accept, fails a count check.

### Checks belong in code

- A structural check should be a program, not a reading. Programs do not tire, and they apply the same rule to every output.
- The IFEval benchmark (Zhou and colleagues, 2023) grades about 500 prompts containing 25 types of verifiable instruction automatically, rather than with a model judge. The same principle applies to structure: whatever can be tested by a program should be.

**Study card — OpenAI (2024), "Introducing Structured Outputs in the API" (dated 6 August 2024)**

- **Aim:** make model outputs match developer-supplied JSON Schemas.
- **Comparison:** JSON mode improves the validity of outputs, but does not guarantee that they conform to a particular schema.
- **Results:** in OpenAI's own evaluation of complex schemas, gpt-4o-2024-08-06 scored 100%, and gpt-4-0613 scored under 40%.
- **Conclusion:** validity and conformance are different properties. A stated schema must still be checked by the consuming program, whatever the generation method.

---

## Semantic Checks

### Grounding values in the source

- Each extracted value should appear in the source, or be a plain transformation of something that does, such as a date reformatted from a stated pattern.
- A simple test is to count the values that cannot be found in the source text. Any non-zero count goes to review.
- **Remember:** a value that appears in the source may still be attached to the wrong field. Grounding and placement are separate checks.

### Checking arithmetic and order

- A total must equal the sum of its parts, after rounding to the currency's smallest unit.
- Dates must be in order, and a closed item must not carry an open action.
- These checks are cheap, exact and easy to explain to a reviewer.

### Using a model as a judge

- Some meaning checks are hard to express in code, such as whether a summary keeps the sense of its source. A second model can judge them.
- A model judge carries its own biases. Dubois and colleagues (2024) report that automatic evaluators based on language models favour longer outputs.
- Judges should therefore be tested. Swap the order of the two candidates, compare on equal length, and check a sample of verdicts against a person.

> **Watch out:** a judge that approves an output has not validated it. The judge's own reliability must be measured, or its approvals are simply another unchecked output.

---

## Automatic Checks and Human Review

### Sampling the outputs that pass

- Automatic checks find the failures they were written to find. A new kind of failure passes them silently.
- A regular random sample of accepted outputs, reviewed by a person, is the only way to estimate how many wrong values slip through.
- The result of that sample is a false-accept rate, which is a more honest measure of validation than the pass rate alone.

### Calibrating checks against people

- Label a set of outputs with a person's verdict, then compare each automatic check's result with it.
- The disagreements matter most. A check that fails correct outputs wastes effort; a check that passes incorrect outputs gives false comfort.
- Recalibrate the checks whenever the prompt, the model or the source format changes.

---

## Retry, Repair and Escalation

### Retry with the specific error

- Return the failed output to the model with the precise defect named, such as "the total does not equal the sum of the line items".
- Bound the number of attempts, so that a stubborn input cannot loop forever.
- Each retry is another generation with its own risk of error. A retry that passes a check should still face the later checks.

### Repair only the mechanical

- **Mechanical repairs** are safe when the rule is known and exact: trimming surrounding whitespace, or converting a date from a stated pattern into a standard form.
- **Semantic repairs** must not be automated. Changing a line item so that the total agrees may hide the real error, which might be a wrong total or a missing line.

### Escalate with the evidence

- After the attempt limit, the output goes to a person, with the raw output, the source and the check that failed.
- A reviewer who receives the evidence can decide in minutes; one who receives only "failed" must start again.

> **Watch out:** a retry that eventually passes can hide a high first-attempt failure rate. Log the outcome of every first attempt, so that the underlying rate stays visible.

**Figure 2.** Bounded retry with the specific error returned to the model, and escalation to a person when the limit is reached (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant P as Pipeline
    participant M as Model
    participant C as Checks
    participant H as Reviewer
    P->>M: Generate output from source
    M-->>P: Output attempt
    P->>C: Run syntax, structure and meaning checks
    alt All checks pass
        C-->>P: Accept output
    else A check fails and attempts remain
        C-->>P: Name the specific defect
        P->>M: Retry with the defect named
        M-->>P: Revised output
        P->>C: Run every check again
    else Attempt limit reached
        C-->>H: Raw output, source and failed check
        H-->>P: Decision recorded
    end
```

---

## Deciding What Happens to a Failure

Each kind of failure has its own response. Using one response for all of them is the most common design error.

**Figure 3.** Routing each kind of failure to a mechanical repair, a bounded retry or a human decision (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    F["A check fails"]
    Q1{"Which layer failed?"}
    Q2{"Is the repair a known,<br/>exact rule?"}
    M["Mechanical repair<br/>logged with the rule used"]
    R["Bounded retry<br/>with the defect named"]
    H["Human decision<br/>with source and raw output"]
    X["Reject the record<br/>and count the cause"]

    F ==> Q1
    Q1 -- "syntax" --> R
    Q1 -- "structure" --> Q2
    Q1 -- "meaning" --> H
    Q2 -- "yes" --> M
    Q2 -- "no" --> R
    R -- "limit reached" --> H
    H -- "cannot be resolved" --> X

    class F core
    class Q1,Q2 key
    class M good
    class R,H detail
    class X caution
```

---

## Measuring Validation

### Count failures by layer and by cause

- Record, for each output: the first-attempt result, the layer that failed, the cause, whether a retry succeeded, and whether a person later found an error the checks had passed.
- The counts show where effort is needed. A dominant cause is a prompt or input problem; a scattered set of causes points to the checks or to the source.

### Keep a regression set of known failures

- Each failure seen in production becomes a test input with its expected outcome.
- Run the set after any change to the prompt, the model or the checks. A fix that reintroduces an old failure is then visible at once.

> **Key point:** a high pass rate on checks says that the outputs satisfy the checks. Only sampled human review says whether the outputs are right.

### Worked example (illustrative): validating 100 invoice extractions

1. **Run every extraction through the checks in order.** Syntax first, then structure, then meaning.
2. **Count first-attempt passes at each stage.** Each stage counts the outputs that passed every earlier stage.
3. **Send failures for retry.** Eleven outputs failed at least one check.
4. **Retry once.** Seven passed on retry; four went to a reviewer.
5. **Sample accepted records.** A reviewer checks a random sample against the source to estimate the false-accept rate.

**Figure 4.** First-attempt checks on 100 invoice extractions, with cumulative counts (illustrative figures).

![Figure 4. First-attempt checks on 100 invoice extractions, with cumulative counts (illustrative figures)](fig-G9-check-funnel.svg)

**Figure 5.** Validation checks placed by cost to run and by the defects they tend to catch (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
quadrantChart
    title Validation checks by cost and defects caught
    x-axis Cheap to run --> Costly to run
    y-axis Few defects caught --> Many defects caught
    quadrant-1 Costly and thorough
    quadrant-2 Cheap and thorough
    quadrant-3 Cheap and narrow
    quadrant-4 Costly and narrow
    Parse check: [0.12, 0.45]
    Required fields: [0.22, 0.62]
    Closed value sets: [0.3, 0.52]
    Arithmetic: [0.2, 0.3]
    Source grounding: [0.55, 0.8]
    Model judge: [0.82, 0.7]
    Human sample: [0.93, 0.92]
```

---

## Prevention Is Not Validation

Some generation methods constrain the output while it is produced, so that it follows a grammar. These methods reduce one class of failure, but they do not replace validation.

- **Willard and Louf (2023)** describe generation constrained by regular expressions and context-free grammars. The method uses a finite-state formulation and an index built over the model's vocabulary; it is model-agnostic and is implemented in the open-source Outlines library.
- **Geng and colleagues (2023)** show that formal grammars can describe output spaces for information extraction, entity disambiguation and constituency parsing. Grammar-constrained models substantially outperformed unconstrained ones, and in their experiments could beat task-specific finetuned models.
- **JSONSchemaBench (2025)** is a benchmark of about 10,000 real-world JSON schemas. It evaluates six constrained-decoding frameworks on efficiency, coverage and output quality, and the frameworks differ in how many real schemas they support.
- **The limit:** a grammar can guarantee that the output is well formed, but not that its values are true. Syntax checks may become unnecessary under constraint; meaning checks never do.

> **Remember:** constraint removes some failures at the source. The checks that remain are the ones that decide whether the content can be trusted.

Anthropic's documentation on XML tags in prompts notes that asking for tags in the output makes replies easier to post-process. A validator can then check that each expected tag is present and closed, which is a structural check written in a form that is simple to test.

### Case study (illustrative): invoice extraction in accounts payable

- **Situation:** a shared-service team extracted supplier, line items and totals from invoices and fed them to a payment system.
- **Problem:** a small number of records reached the payment queue with wrong totals, and a reviewer found a supplier name that did not appear on its invoice. (Illustrative figures.)
- **Diagnosis:**
  - the only check was that the output parsed;
  - amounts were sometimes returned as text and were compared as strings;
  - no check compared the totals with the line items, or the supplier name with the source.
- **Actions:**
  1. Structural checks were added for required fields, numeric types and the closed set of currencies.
  2. Arithmetic and grounding checks were added, with each total compared with its line items and each supplier name with the source text.
  3. Retries were limited to two attempts, with the failed check named in the retry prompt.
  4. A random sample of accepted records was reviewed each week, and the false-accept rate was tracked.
  5. Any semantic repair was blocked from automation and routed to a reviewer.
- **Result (illustrative):** the payment queue received no records that failed the arithmetic or grounding checks, and the weekly sample found a falling rate of wrong values.
- **Side effects:** the review queue grew, and reviewers needed a clear view of the source beside each record.
- **Lesson:** validation is a set of layered, different checks, each matched to a kind of failure, with a human sample that tests whether the checks are enough.

---

## Open Questions

- **How much checking is enough for a given consequence?**
  - The cost of a check and the cost of an undetected error vary by domain, and no general threshold exists.
- **Can a model judge be trusted for meaning checks at scale?**
  - Dubois and colleagues show that judges carry biases, such as favouring length. Their reliability on a given domain has to be measured, and that measurement is itself costly.
- **How much do constrained-generation methods reduce the need for syntax checks?**
  - The benchmark results show that frameworks differ in coverage, and the effect on meaning errors is less clear.
- **How should retry limits be set?**
  - Each retry costs time and may introduce new errors; the best limit depends on the failure rates observed in practice.

---

## Summary

- **Validation** checks an output against stated requirements before use, and routes each failure to a decision.
- Validation runs in three layers: **syntax**, **structure** and **meaning**. Each asks a different question.
- Parse failures come from surrounding text, truncation, unescaped characters, encoding and duplicate names; RFC 8259 and RFC 4180 supply the rules for JSON and CSV.
- Structural checks cover presence, type, range, closed sets and counts, and should be run by a program.
- Semantic checks test grounding in the source, arithmetic and order; a model judge needs its own validation.
- Repair only mechanical defects. Retry with the specific error, within a limit, and escalate the rest with the evidence.
- Count first-attempt results, keep a regression set and sample accepted outputs to estimate the false-accept rate.
- Constrained generation reduces syntax failures but cannot guarantee that values are true.

---

## Self-Check

1. What is the difference between a structural check and a semantic check?
2. Name three ways an output can fail to parse, and say what each reveals about the prompt or the input.
3. Why does an amount written as "1,250.00" in text fail a structural check even though a reader sees the same figure?
4. Explain why a validator should not silently repair a parse failure.
5. An output has every required field and a total that is correct, but one supplier name is not on the invoice. Which layer caught it, and which check would have caught it?
6. What did the OpenAI announcement's own evaluation find about schema conformance, and why does that not mean the consuming program can skip its checks?
7. Why does a model judge need its own validation, and what did Dubois and colleagues report about automatic evaluators?
8. A check passes ninety-five per cent of outputs. What further measure would tell you whether the accepted outputs are right?
9. When is a repair safe to automate, and when must a human decide?
10. A retry eventually passes after three attempts. Why might that still hide a problem?
11. A team says that constrained generation makes validation unnecessary. Evaluate the claim.
12. Design a validation pipeline for a model that extracts dates and amounts from contracts, naming the checks for each layer and the escalation route.

### Answer Key

1. A structural check tests the shape and form of a value: presence, type, range, closed set and count. A semantic check tests whether the content agrees with the source and with other values in the same output.
2. Surrounding text, truncation and unescaped characters. Surrounding text suggests an instruction that allows an introduction; truncation suggests a length limit; unescaped characters suggest a generation that did not follow the encoding rules.
3. The consuming program expects a number and receives a string. A reader sees the same amount, but a numeric comparison or sum fails on the text value, so the type check is necessary.
4. The raw output is evidence for diagnosing the cause, and a guessed repair can pass later checks while carrying the wrong content. The failure should be recorded and counted by cause.
5. The meaning layer caught it. A grounding check that searches the source for each supplier name would have caught it.
6. In OpenAI's own complex-schema evaluation, gpt-4o-2024-08-06 scored 100% and gpt-4-0613 scored under 40%; JSON mode improves validity but does not guarantee conformance to a particular schema. The consuming program must still check the output, because conformance to a schema is not the same as correctness of the values.
7. Model judges can be biased, for example toward longer outputs, so their verdicts can be decided by something other than quality. Dubois and colleagues report that automatic LLM-based evaluators favour longer outputs.
8. A random sample of accepted outputs, reviewed by a person against the source, gives an estimate of the false-accept rate, which shows how many wrong values pass.
9. A repair is safe when the rule is known and exact, such as normalising a date from a stated pattern. It must not be automated when it changes content to satisfy a check, because that can hide the real error.
10. The eventual pass hides a high first-attempt failure rate, which signals a prompt, input or model problem. Logging the first attempt keeps that rate visible.
11. The claim is partly right and mostly wrong. A grammar can guarantee well-formed output and reduce syntax checks, but it cannot guarantee that values are true, so structure and meaning checks remain necessary.
12. Syntax: the output parses for the consumer, with no surrounding text and no truncation. Structure: dates in a valid format and within a plausible period, amounts numeric with a currency from a closed set, required fields present. Meaning: each date and amount found in the contract, and arithmetic consistency where a total is given. Escalation: a failed meaning check, or two failed retries, goes to a reviewer with the contract and the raw output, and a weekly sample of accepted records is reviewed for false accepts.

---

## Glossary

| Term | Meaning |
|---|---|
| Closed set | A fixed list of allowed values, against which any other value fails. |
| False-accept rate | The share of accepted outputs that a person judges to be wrong. |
| Grounding | The property of a value being supported by the source material. |
| Mechanical repair | A change made by a known, exact rule, such as trimming whitespace. |
| Meaning check | A check that content agrees with the source and with other values in the output. |
| Parse failure | An output that the consuming program cannot read as its expected format. |
| Regression set | A fixed group of known failing inputs, re-run after every change. |
| Semantic check | A check of content against the source and across fields. |
| Structural check | A check of presence, type, range, closed sets and counts. |
| Syntax layer | The first validation layer, which asks whether the output parses. |
| Validation | Checking an output against requirements before use, and routing each failure to a decision. |
