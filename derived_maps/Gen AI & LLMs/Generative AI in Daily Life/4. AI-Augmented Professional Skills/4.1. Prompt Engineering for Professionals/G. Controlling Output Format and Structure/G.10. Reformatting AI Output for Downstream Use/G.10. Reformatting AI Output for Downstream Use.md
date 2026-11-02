# G.10. Reformatting AI Output for Downstream Use

**Illustrative scenario.** A marketing team asks an AI model for a product update written as prose. The same facts are then needed on a web page, in a slide deck, in a customer email and in a spreadsheet that the analytics team imports every week. The usual habit is to ask the model for each format in turn, and the four results agree on most facts but not all: two prices differ, and the spreadsheet holds a launch date that appears in none of the originals.

> **Definition — Reformatting:** the transformation of content that already exists into another shape, layout or syntax, while leaving what it says unchanged.

> **Definition — Canonical record:** the single reviewed version of a piece of content, from which every other form is derived.

> **Definition — Serialiser:** a program that writes data into a text format and applies that format's quoting, escaping and separator rules exactly.

**Why it matters**

- Every fresh generation is a new act of writing. It can change facts, emphasis and what is left out, even when the instruction says only "reformat".
- Downstream systems are less forgiving than readers. A person can read "about £1,200"; a spreadsheet cannot sort it, and a database cannot store it as a number.
- The cost of an error grows with each destination, because one wrong value is copied into every channel that draws on it.
- Reformatting is a task of its own, with its own failure modes. Treating it as a side effect of writing is how those failures go unnoticed.
- A canonical record makes change cheap: one edit to the record changes every output, and nothing is patched by hand.

---

## Separate the Content from Its Presentation

### One record, many renderings

- **Write or verify the content once,** as a record: named fields with values, plus any prose that must appear word for word.
- **Derive each output from the record.** A rendering is a view of the record. It is not a new version of the content.
- **Keep the record in one place** that every rendering reads from, so that nobody has to ask which copy is current.

**Example (illustrative):** a product update record holds the product name, the launch date, the price in pounds excluding VAT, three benefits in the order they must appear, and an availability note. The web page, the slide, the email and the spreadsheet row are four views of those five fields.

**Figure 1.** From one canonical record to four published forms, with a parity check before publication.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    W["Writer or reviewer<br/>edits the facts once"]
    R["Canonical record<br/>named fields and locked prose"]
    C1["Web page<br/>serialised with escaping"]
    C2["Slide bullets<br/>rendered within the length rule"]
    C3["Customer email<br/>approved wording around facts"]
    C4["Spreadsheet row<br/>serialised with quoting"]
    P{"Parity check against<br/>the record passes?"}
    OK["Publish every channel"]
    X["Hold, fix the record,<br/>then render again"]

    W ==> R
    R ==> C1
    R ==> C2
    R ==> C3
    R ==> C4
    C1 --> P
    C2 --> P
    C3 --> P
    C4 --> P
    P == "yes" ==> OK
    P -- "no" --> X
    X -. "re-render" .-> R

    class W,R core
    class C1,C2,C3,C4 key
    class P detail
    class OK good
    class X caution
```

### Four layers of any output

- **Content** — the facts, figures, claims and qualifiers.
- **Structure** — which fields exist, their order and any nesting.
- **Syntax** — the characters that make the text valid in its format: quotation marks, separators and escapes.
- **Presentation** — layout, line length, font, slide size and the tone of surrounding text.

- A good reformatting step changes the outer layers and leaves the content layer alone.
- **Structure** changes to suit the destination; **syntax** must match the destination's rules exactly; **presentation** changes freely.
- A change to the content layer is an edit, not a reformatting, and it needs a reviewer who can see it.

**Figure 2.** The four layers of an output, and which of them a reformatting step may change (schematic).

![Figure 2. The four layers of an output, and which of them a reformatting step may change (schematic)](fig-G10-four-layers.svg)

> **Watch out:** an instruction to reformat that also asks the model to "tighten the wording" has changed the content layer. A reviewer comparing the two versions will struggle to spot where the facts moved.

---

## Choosing Who Makes Each Change

### Mechanical change belongs in code

> **Definition — Mechanical change:** a change fully specified by a rule, such as renaming a key, reordering columns, converting a date format or escaping a quotation mark.

- **Code applies the rule exactly.** The same input always yields the same output.
- **Typical cases:** renaming keys to a system's names; writing dates in a fixed local format; joining list items with a fixed separator; quoting values that contain commas.
- **Code does not drift.** A model asked to do the same conversion may vary from run to run, and the variation may be invisible in any single reply.

### Semantic change may need the model

> **Definition — Semantic change:** a change that alters the wording or meaning of content by design, such as summarising, adapting tone or mapping a phrase to a category.

- **A model is useful** where no rule can be written down: turning a long status paragraph into a single status label, or rewriting a paragraph for a customer audience.
- **Each semantic change needs a check** against the record, because by design its words are no longer the source's words.
- **Keep semantic steps small.** One narrow mapping is easier to check than a rewrite of a whole document.

| Attribute | Mechanical change | Semantic change |
|---|---|---|
| Who should perform it | Code | A model, with the record as its only input |
| Repeatability | Identical on every run | Varies from run to run |
| Typical error | A wrong rule or an unhandled edge case | An added fact, a dropped qualifier or a shifted emphasis |
| Check needed | Count and value parity | Each output compared with the record |

**Figure 3.** Deciding whether a change belongs in code or in a model step.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    A["Required change to<br/>a piece of content"]
    Q1{"Is the change fully<br/>specified by a rule?"}
    Q2{"Does it change wording<br/>or meaning by design?"}
    M["Mechanical: code applies<br/>the rule exactly"]
    S["Semantic: model step with<br/>the record as sole input"]
    K["Check: count and value parity"]
    H["Check: each output compared<br/>with the record by a reviewer"]
    X["Not a reformatting task:<br/>make it an edit to the record"]

    A ==> Q1
    Q1 == "yes" ==> M
    Q1 -- "no" --> Q2
    Q2 == "yes" ==> S
    Q2 -- "no" --> X
    M ==> K
    S ==> H

    class A core
    class Q1,Q2 key
    class M,S detail
    class K,H good
    class X caution
```

### Worked example (illustrative): the analytics spreadsheet

1. **Request:** the model is asked to write CSV rows for the analytics import, one row per product update.
2. **Fault:** one row holds the date "1 March" and another "2026-03-01". One price contains a comma and is not quoted, so that row gains an extra field.
3. **Diagnosis:** the model performed mechanical changes by hand, and it performed each one slightly differently.
4. **Fix:** the model extracts the field values only. A serialiser writes the rows, applying one date format and the quoting rule in code.
5. **Conclusion:** the model extracts and the code formats. Neither step is trusted to do the other's job.

> **Key point:** the more exact a rule is, the less it should depend on a model.

---

## Keeping Meaning While the Shape Changes

### Qualifiers are the first casualties

> **Definition — Qualifier:** a word or phrase that limits a claim, such as "may", "up to", "excluding VAT", "in the UK only" or "subject to approval".

- **Compression removes qualifiers first.** A bullet has less room than a sentence, and a summary tends to keep the headline number and lose its limits.
- **Example (illustrative):** the source says "from £120 per seat per year, excluding VAT, subject to change". The slide says "£120 per seat". A customer who sees the slide may hold the company to a price that was never offered.
- **Qualifiers are facts.** Treat them as part of the content layer, and protect them like numbers.

**Figure 4.** One price traced through four renderings, with the slide dropping its qualifiers (schematic; values illustrative).

![Figure 4. One price traced through four renderings, with the slide dropping its qualifiers (schematic; values illustrative)](fig-G10-price-trace.svg)

### Invariants to protect

> **Definition — Invariant:** a property of the content that must be identical in every rendering, such as a number, a date, a name or a condition.

- **Numbers and units:** the amount, the currency and the period it covers.
- **Dates and time zones:** the day, the month, the year and the zone to which they apply.
- **Names and identifiers:** spelt exactly as in the record.
- **Negations and conditions:** "not", "unless", "only if" and "except".
- **Scope:** which products, regions or customers a statement covers.

### Parity checks after reformatting

- **Count parity:** the number of records or items in the output equals the number in the record.
- **Value parity:** every number, date and name in the output appears in the record, unchanged.
- **Reverse check:** where practical, convert the output back into a record and compare it with the original.
- **Limits:** these checks catch changed or missing values. A qualifier made of words rather than numbers needs a different test, which is why a reviewer still reads each semantic output.

### Study card — Tam, Wu, Tsai, Lin, Lee and Chen (2024)

**Study card — Tam, Wu, Tsai, Lin, Lee and Chen (2024), "Let Me Speak Freely?"**

- **Question:** does requiring a fixed output format change how well a large language model reasons?
- **Design:** reasoning performance was measured under format restrictions of varying strictness.
- **Results:** reasoning declined significantly under format restrictions. Stricter constraints generally caused greater degradation on reasoning tasks.
- **Conclusion:** a reformatting step that must also calculate, group or infer may lose accuracy that the same step keeps when it is free to reason in ordinary prose.

> **Watch out:** the study establishes a risk, not a method. Separating the steps, so that reasoning happens before formatting, is a design choice to test on the actual task. It is not a result the study proves.

---

## Prompting a Reformatting Step

- **Name the source as the only authority.** For example: "Use only the record inside the source tags. Do not add facts from elsewhere."
- **Name the target exactly:** format, field names, order, length limit and, for delimited text, the delimiter and whether a header row is present.
- **Forbid unrequested change.** Numbers, dates, names, qualifiers and negations are copied, not reworded.
- **Give one absence rule.** For example: "If a field is empty in the record, write 'not stated'. Never estimate or infer."
- **Delimit the parts.** Source, instructions and the output placeholder sit in separate, named tags. Anthropic's documentation on XML tags describes tags as a way to separate instructions, examples and context, and notes that asking for tagged output makes replies easier to post-process.
- **Freeze the template.** A change to the wording of a template changes the output, so version it.

> **Watch out:** "reformat this" is an underspecified request. Without the rules above, the model fills the gaps with its own judgement, and the gaps are where drift happens.

---

## Destinations and Their Hazards

Each destination has a characteristic way of breaking a faithful rendering. The protection should sit in code or in a fixed rule, not in the model's discretion.

| Destination | Main hazard | Protection |
|---|---|---|
| Web page | Characters with a special meaning in markup alter or break the page | Escape text with a serialiser or template engine |
| Slide | Qualifiers, units and dates are lost to length limits | Set the length rule first, and keep qualifiers in a notes field |
| Customer email | Promises, dates and prices soften into friendlier wording | Lock commitments to approved wording; copy numbers from the record |
| Spreadsheet import | Unquoted commas, line breaks and locale-specific decimal marks | Serialise with RFC 4180 quoting; fix date and number formats in code |
| Ticketing or CRM field | Labels that do not match the system's permitted list | Map to the permitted list with an explicit table; unmatched labels become errors |

### Mapping to controlled vocabularies

> **Definition — Controlled vocabulary:** a fixed list of permitted labels for a field, also called an enumeration.

- **Models paraphrase.** A ticket system may accept only "high", "medium" and "low", while the source says "urgent" or "serious".
- **Use an explicit mapping table** in the instructions: each phrase that may appear in the source, and the label it becomes.
- **Unmapped phrases are errors.** Route them to review; do not let the model choose a nearby label.

### Case study (illustrative): one update, four channels

- **Situation:** a software company wrote its product updates as prose and asked an AI model to produce a web page, a slide, a customer email and a spreadsheet row from each one.
- **Problem:** over one quarter the four channels diverged. The web page said a feature was available in all regions; the email named two regions; the spreadsheet carried a date that was not in the original announcement.
- **Diagnosis:**
  - each channel was generated from the prose, so each was a new act of writing;
  - no record held the agreed facts;
  - the spreadsheet step was asked to extract and format at the same time.
- **Actions:**
  1. The team defined a record template with named fields and a "not stated" token for each.
  2. Writers edit only the record, and every channel is derived from it.
  3. Code serialises the web page and the spreadsheet. The model writes only the email and slide wording, with the record's facts supplied and locked.
  4. Parity checks compare numbers, dates and names in each rendering with the record. A failure blocks publication.
- **Result:** in the following quarter, no published channel carried a price or date that differed from the record. One slide still dropped a qualifier, because the qualifier was words, and the parity check looks only at numbers and names.
- **Side effects:** writing the record took longer, and drafts went through an extra review.
- **Lesson:** the cheapest place to fix a fact is the record. The dropped qualifier shows that some checks must stay human, because a parity test cannot see every meaning.

### Worked example (illustrative): a ticket update from a status report

1. **Source:** a three-paragraph status report on a data migration.
2. **Extraction (model):** the record fields are status (one of on track, at risk or blocked), next milestone (a date, or "not stated") and open risks (a list of short phrases, each copied from the source).
3. **Mapping (model, checked):** the phrase "slipping by a few days" maps to "at risk" by the mapping table. A phrase not on the table is returned as an error.
4. **Rendering (code):** a serialiser writes the ticket update with fixed labels and the date in one format.
5. **Parity check (code and reviewer):** the milestone date and each risk appear in the source, and the mapped status is supported by a phrase in the source.
6. **Conclusion:** the one semantic step, the status mapping, is made visible and checked. Every other change is mechanical.

---

## Failure Modes That Change Silently

Reformatting faults rarely announce themselves. Each family below looks like a finished output.

**Figure 5.** Families of silent change in reformatted output.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','cScale0':'#BCD5EE','cScale1':'#FFFFFF','cScale2':'#E6E6E6','cScaleLabel0':'#000000','cScaleLabel1':'#000000','cScaleLabel2':'#000000','titleColor':'#111111'}}}%%
mindmap
  root(("Silent changes in reformatted output"))
    Meaning
      Dropped qualifiers
      Added facts
      Changed units or currencies
    Shape
      Lost sort order
      Merged or duplicated items
      Escaping faults
    Completeness
      Truncated output
      Items missing from the list
    Consistency
      Stale copies
      Manual fixes lost on re-render
```

- **Dropped qualifiers:** "may", "up to" and "excluding" disappear in compression.
- **Added facts:** a plausible detail, such as a region or a feature, appears because it fits the pattern of the other updates.
- **Changed units or currencies:** a number is converted, rounded or moved to another period.
- **Lost order:** a sorted list comes back in a different order, and the sort rule no longer holds.
- **Merged or duplicated items:** two benefits are combined, or one is repeated under new wording.
- **Escaping faults:** a quotation mark or line break inside a value breaks the target format.
- **Truncated output:** a long rendering stops at the length limit and ends mid-sentence.
- **Stale copies:** a channel is edited by hand, so it no longer matches the record, and the next run from the record restores the old fact.

> **Watch out:** a fix made by hand in one channel is lost on the next run from the record. Make the fix in the record, then render again.

---

## Repeatable Conversions

- **Version the template.** Each output records which template version produced it.
- **Keep the record beside its renderings,** so that any output can be traced back to the facts it came from.
- **Re-render every channel** when the record changes, rather than patching the one that was noticed.
- **Log each step** with the change it made: extraction, mapping, rendering and check.
- **Store the destination's rules** (length, permitted labels, delimiter) with the template, so that the two cannot drift apart.

---

## Open Questions

- **Where should the line fall between model work and code?**
  - Semantic steps such as tone adaptation resist exact rules, so the boundary depends on how much a team can check.
- **How far should a reformatting step be allowed to compress?**
  - Length limits differ by destination, and no shared rule says when compression starts to change meaning.
- **When is a fresh generation better than a re-render?**
  - A record cannot anticipate every change in the source. Whether to regenerate or to update the record is a judgement the field has not settled.

---

## Summary

- **Reformatting** changes shape, not content. Start from a **canonical record** and derive every output from it.
- **Four layers** (content, structure, syntax and presentation): a reformatting step should change only the outer layers.
- **Mechanical changes** belong in code, where the same input gives the same output. **Semantic changes** may need a model and must be checked against the record.
- **Qualifiers, invariants and parity** are what to protect: numbers, dates, names, negations and scope.
- **Each destination** has its own hazard: markup, length limits, quoting, permitted labels and tone.
- **Prompt a reformatting step** with the source as the only authority, the target named exactly, no unrequested change and one absence rule.
- **Repeat conversions** by versioning the template, keeping the record beside its outputs and re-rendering rather than patching.

---

## Self-Check

1. Define reformatting in your own words, and say what it must not change.
2. What is a canonical record, and why is a rendering a view of it rather than a new version?
3. Name the four layers of an output. Which may change during reformatting, and which must match the destination exactly?
4. Give two examples of mechanical change and two of semantic change. For each semantic example, say what check it needs.
5. Why do qualifiers disappear during compression, and why is that more dangerous than losing decoration?
6. List four invariants that must be identical in every rendering.
7. A status report says a migration "may slip by a week", and the slide says "a one-week slip". Identify the fault and the layer where it occurred.
8. Why is a mapping from phrases to a permitted list safer than asking the model to pick the nearest label?
9. A spreadsheet import fails because a value contains an unquoted comma. Which destination hazard is this, and which fix belongs in code rather than in the prompt?
10. A reformatting task also asks the model to calculate totals. Why may it be less reliable than the same calculation done in free text, and what would you test to find out?
11. A team fixed a date by hand in the email, and a later run from the record restored the wrong date. What went wrong in the process, and what should change?
12. Design the rules for a reformatting step that turns a record into a slide with five bullets. Which rules protect the content, and which protect the layout?
13. A numeric parity check passes, but a reviewer finds a dropped "subject to approval". Why did the check pass, and what kind of test would catch the fault?
14. When would you accept a fresh generation over a re-render of the record, and what would you check before accepting it?

### Answer Key

1. Reformatting transforms existing content into another shape, layout or syntax. It must not change the facts, numbers, names, qualifiers or conditions that the content carries.
2. The canonical record is the one reviewed version of the content. A rendering is derived from it, so an edit to the record changes every rendering. A fresh generation would create a new, unreviewed version of the facts.
3. Content, structure, syntax and presentation. Structure, syntax and presentation may change for the destination, although syntax must match that destination's rules exactly. Content should not change in a reformatting step.
4. Mechanical examples: renaming keys; converting a date format. Semantic examples: summarising a paragraph into a status label; adapting tone for a customer. The mechanical examples need count and value checks. The semantic examples need each output compared with the record.
5. Compression keeps the headline and drops limits, because a short line has little room and a summary favours the main claim. It is more dangerous because a limit changes what the reader is entitled to conclude, whereas lost decoration changes only the look.
6. Any four of: numbers and units; dates and time zones; names and identifiers; negations and conditions; scope.
7. The fault is a changed qualifier: "may slip" became a certain "one-week slip". It occurred in the content layer, during a semantic step, and a comparison with the record should catch it.
8. A fixed mapping makes each choice visible and reviewable, and unmapped phrases can become errors. Asking the model to pick the nearest label lets it choose silently, and a nearby label can look correct while being wrong.
9. It is a syntax hazard: an unquoted comma inside a field. The fix belongs in code. A serialiser applies the quoting rule exactly, so the prompt does not need to teach it.
10. A calculation under a fixed format may get less room for working, and the study by Tam and colleagues reports reduced reasoning under format restrictions. To test it, run the same calculations in free text and in the required format on cases with known answers, and compare the results.
11. The correction was made in one channel, not in the record, so the record still held the wrong date. Every correction should be made in the record and then re-rendered in every channel.
12. Content rules: use only the record; copy numbers, dates, names and qualifiers; add no facts. Layout rules: exactly five bullets; a maximum length per bullet; one idea per bullet.
13. A numeric parity check cannot see words. The dropped qualifier is a change in meaning carried by a word. A check that compares each rendering against a list of required qualifiers, or a reviewer's pass over the qualifiers, would catch it.
14. Accept a fresh generation only when the source has changed in a way the record cannot express, and only after the record has been updated to match. Before accepting it, run the parity checks and have a person read every semantic change against the record.

---

## Glossary

| Term | Meaning |
|---|---|
| Canonical record | The single reviewed version of content from which every other form is derived |
| Controlled vocabulary | A fixed list of permitted labels for a field, also called an enumeration |
| Count parity | Agreement between the number of items in the record and in the output |
| Invariant | A property of content that must be identical in every rendering |
| Mapping table | An explicit list that links each phrase in the source to a permitted label |
| Mechanical change | A change fully specified by a rule and suited to code |
| Presentation layer | The layout, length, font and surrounding tone of an output |
| Qualifier | A word or phrase that limits a claim, such as "may" or "excluding VAT" |
| Reformatting | Transforming existing content into another shape or syntax without changing what it says |
| Reverse check | Converting an output back into a record and comparing it with the original |
| Semantic change | A change to wording or meaning by design, such as summarising |
| Serialiser | A program that writes data into a text format using that format's exact rules |
| Structure layer | The fields, their order and their nesting in an output |
| Syntax layer | The characters that make an output valid in its format |
| Value parity | Agreement between each number, date and name in the output and in the record |
