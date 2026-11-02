# G.11. Building Schema-Driven Prompt Outputs

**Illustrative scenario.** An insurance firm wants every claim summary to arrive as a record that its claims system can store. The first prompt asks for "the key details", and the replies vary from one claim to the next: one uses "incident_date", another "date_of_loss", and a third buries the date in a paragraph under "details". Each reply is readable, and none of them fits the system. The prompt had no schema, so nobody had decided what the record was before asking the model to produce it.

> **Definition — Schema:** a formal description of the names, types, arrangement and permitted values that a reply must carry.

> **Definition — Field:** a single named value within a record, with its meaning, its type and a rule for when it is absent.

> **Definition — Enumeration:** a field whose value must come from a fixed, named list. It is also called a controlled vocabulary.

**Why it matters**

- The schema is the contract between a prompt and everything that consumes its output. A field the prompt never names cannot be relied on.
- Most schema failures are design failures: ambiguous names, unclear types, overlapping fields and no rule for absence. They surface later as bad data.
- A schema designed for checking is easier to check. Designing for checkability costs little at the start and a great deal to add afterwards.
- Every field is another place where the model can go wrong and another value a reviewer may need to inspect. Each field should earn its place.

---

## Start From the Consumer

### Work backwards from the use

- **Name the reader:** a parser, a database, a person, or a later model step.
- **List what each value is used for:** filtering, arithmetic, joining to other records, routing, display or audit.
- **Let the use decide the type.** A total used in arithmetic needs a number; a status used for routing needs an enumeration; a remark read only by people can be free text.

### Ask what each field decides

- **A field that drives a decision** needs a precise rule, a permitted set of values and a rule for absence.
- **A field read only by people** can be looser, but it still needs a stated scope: what it covers and what it must leave out.

### Stop at what the consumer needs

- **Resist fields "in case we need them".** Each extra field adds error and review cost now, for a use that may never arrive.
- **Remove fields that duplicate others.** Two fields that can disagree are a fault waiting to happen.

**Figure 1.** From the consumer's use to the design of each field.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    A["Consumer needs a value"]
    Q0{"Does it repeat for<br/>each item in a list?"}
    Q1{"Is it used<br/>in arithmetic?"}
    Q2{"Does a rule route<br/>or filter on it?"}
    Q3{"Must it be copied<br/>exactly, such as an identifier?"}
    Q4{"Is it read only<br/>by people?"}
    L["Array of one item type<br/>with the same keys each time"]
    N["Number with stated<br/>precision and unit"]
    E["Enumeration with an<br/>other value and a note"]
    S["String with an exact<br/>format and a rule for absence"]
    T["Free text with a<br/>stated scope"]
    D["Drop the field unless<br/>a consumer needs it"]

    A ==> Q0
    Q0 == "yes" ==> L
    Q0 -- "no" --> Q1
    Q1 == "yes" ==> N
    Q1 -- "no" --> Q2
    Q2 == "yes" ==> E
    Q2 -- "no" --> Q3
    Q3 == "yes" ==> S
    Q3 -- "no" --> Q4
    Q4 == "yes" ==> T
    Q4 -- "no" --> D

    class A core
    class Q0,Q1,Q2,Q3,Q4 key
    class L,N,E,S,T good
    class D caution
```

---

## Naming and Typing Fields

### Names

- **One name, one meaning.** A name that means the same thing in every prompt and every consumer is the only stable form.
- **Put the meaning in the name.** "total_gbp_excluding_vat" carries information that "total" does not.
- **Avoid names that invite synonyms.** "Date" invites a model to choose between issue, loss and due dates; distinct names prevent that choice.
- **Match the consumer's convention** for case and separators, and use it everywhere in the schema.

### Types

> **Definition — Type by use:** choosing a value's type from what the consumer does with it, rather than from how the value looks.

- **Common types:** string, integer, decimal number with stated precision, boolean, date in a stated format, array of a named item type, and object with named keys.
- **Type by use, not by appearance.** An invoice number that contains digits is still a string, because nobody sums invoice numbers.
- **Name the precision and unit** for numbers and the format for dates. A bare "number" leaves rounding and currency to chance.

### Absence

- **Absence is a decision, not a default.** A value can be missing because the source does not state it, because none exists, or because it does not apply. The schema should distinguish these where the consumer does.
- **Choose one representation and apply it everywhere:** null for a single missing value, an empty array for a list with no items, or a fixed token.
- **Mark optional and required fields** explicitly, so that absence in a required field is recognised as an error.

**Figure 2.** Anatomy of one field specification, using an illustrative invoice total (schematic).

![Figure 2. Anatomy of one field specification, using an illustrative invoice total (schematic)](fig-G11-field-card.svg)

| Field kind | Good for | Design rule | Main risk |
|---|---|---|---|
| Free text | Remarks, reasons and descriptions | State the scope and the length | Drifts into unrequested detail |
| Enumeration | Status, category and route | Fixed list, exact labels, an other value with a note | A forced choice that looks valid when it is a guess |
| Number | Totals, quantities and rates | Name the unit and precision; no separators | Unit or scale drift |
| Date | Events and deadlines | Stated format; time zone where relevant | Ambiguous order of day and month |
| Boolean | Yes-or-no facts | Define the condition exactly | A missing answer forced to false |
| Array | Repeated items | One item type; the same keys each time | Items merged, split or invented |

### Worked example (illustrative): a supplier invoice schema

1. **Consumer:** accounts payable, which pays invoices, codes them to cost centres and routes exceptions.
2. **Values and uses:** the invoice number is an identifier copied exactly; the total due is used in arithmetic; the due date drives scheduling; the line items are coded to cost centres, so they form an array; the status drives routing; the remark is read only by people.
3. **Decisions:** the total is a number with two decimal places, and the currency is named in the key; the due date is written year, month, day; each line item has the same keys; the status is an enumeration of received, approved, disputed and other, with a note required when other is chosen.
4. **Absence:** null for a single missing value, an empty array when an invoice has no lines.
5. **Removed:** a payment method field, because accounts payable did not route on it.
6. **Conclusion:** each field now has a use, a type and a rule. The design took one conversation with the consumer, not a guess about what the consumer needed.

---

## Nesting and Repetition

- **Flatten where possible.** Nesting is worth its cost only when the consumer expects a structure.
- **Use arrays for repeated items.** Each item in an array has the same keys. A list written as delimited text inside one value is not a list.
- **Move shared values upward.** A value that repeats identically for every line item, such as the currency, belongs on the parent record.

**Figure 3.** A nested schema for a supplier invoice, drawn as a tree of fields (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000

    I["Invoice record"]
    N["invoice_number<br/>string, copied exactly"]
    D["due_date<br/>date or null"]
    T["total_gbp<br/>number, two decimal places"]
    ST["status<br/>enumeration with other"]
    NT["remark<br/>string or null"]
    LI["lines<br/>array of line objects"]
    L1["description<br/>string"]
    L2["quantity<br/>integer"]
    L3["line_total_gbp<br/>number, two decimal places"]

    I --> N
    I --> D
    I --> T
    I --> ST
    I --> NT
    I --> LI
    LI --> L1
    LI --> L2
    LI --> L3

    class I core
    class N,D,T,ST,NT,LI key
    class L1,L2,L3 detail
```

> **Watch out:** a value repeated identically in every line item is a sign that it belongs on the parent record. Repeating it invites a line to disagree with its neighbours, and the disagreement is then the consumer's problem.

---

## Describing the Schema in the Prompt

A schema can reach the model in three forms, and each suits a different purpose.

- **Named list:** each field with its name, type, required status and meaning. Easy for people to edit; a loosely worded line can be misread.
- **Annotated shape:** one example in the target form, with placeholder values written as type descriptions. It shows structure well but carries no rules by itself.
- **Formal schema:** written in the vocabulary of JSON Schema. It is precise and machine-checkable, but longer and harder for a prompt's author to edit.

> **Key point:** combine the forms deliberately. Use a formal schema for checking, a short description beside each field for guidance and one annotated example for shape. A mismatch between the three is a fault the team will meet later.

### Descriptions are instructions

- **The text beside a field tells the model what to put there.** It is an instruction and should be written as one.
- **Weak:** "The date." **Stronger:** "The date on which the loss occurred, as stated in the claim form. If the form does not state it, null."
- **Stated scope:** say what the field covers and what it excludes, especially where two fields sit close together.

### Design fields that a program can check

- **A closed list, a fixed format or a stated range** can be checked by code.
- **A meaning that exists only in a reader's head** cannot. Turn it into a rule with a visible test, or drop the field.

**Figure 4.** Where the rule for each field should live, by whether the meaning needs words and whether a program can check the value (schematic).

![Figure 4. Where the rule for each field should live, by whether the meaning needs words and whether a program can check the value (schematic)](fig-G11-rule-placement.svg)

**Study card — Zhou and colleagues (2023), "Instruction-Following Evaluation for Large Language Models"**

- **Design:** about 500 prompts containing 25 types of verifiable instructions were assembled. Each instruction can be checked automatically rather than by an LLM judge.
- **Results:** because each instruction is checkable by code, compliance can be measured at scale without a second model acting as the judge.
- **Conclusion:** instructions with a checkable form make evaluation repeatable. A schema field that is equally checkable gains the same advantage.

> **Watch out:** a checkable field is not the same as a correct one. A closed list confirms that a status is one of the permitted labels; it cannot confirm that the label is the right one.

**Study card — Sclar, Choi, Tsvetkov and Suhr (2024), "Quantifying Language Models' Sensitivity to Spurious Features in Prompt Design"**

- **Question:** how much do small formatting choices change what a language model does with a few-shot prompt?
- **Design:** the formatting of few-shot prompts was varied, and accuracy was compared across the formats.
- **Results:** small formatting changes produced accuracy differences of up to 76 points for LLaMA-2-13B. The sensitivity persisted as model size, number of examples and instruction tuning changed.
- **Conclusion:** the authors recommend reporting results as a range across plausible formats, not as a single number.

Layout matters as much as wording. How a field name is capitalised, how a schema is indented and where it sits in the prompt are all part of the system. A change to them is a change to the output, and it should be tested and recorded like any other change.

> **Watch out:** the 76-point result comes from one model in a few-shot setting. Treat it as evidence that formatting is a real variable, not as a measure of how any particular schema will behave.

---

## Testing a Schema Before Trusting It

- **Build a small test set** of typical inputs, empty inputs, unusual inputs and adversarial inputs: quotation marks, accented names, long lists, missing fields and statements that conflict.
- **Read the optional fields closely.** A model may fill an optional field rather than leave it empty, so check whether each fill is supported by the source.
- **Treat a repeated misreading as a fault in the description** until shown otherwise. The field's wording is usually the first thing to change.
- **Freeze the schema before a pilot.** Any later change restarts the test set, or the results no longer describe the system that is running.

**Figure 5.** The loop that takes a schema from draft to pilot.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    A["Draft schema and<br/>field descriptions"]
    B["Run the test set<br/>typical, empty, unusual, adversarial"]
    C{"Types and required keys<br/>correct on every reply?"}
    D{"Values supported<br/>by the source?"}
    E["Revise the field<br/>description or the name"]
    F["Freeze the schema<br/>and record its version"]
    G["Pilot on live inputs<br/>with a reviewer"]

    A ==> B
    B ==> C
    C -- "no" --> E
    C == "yes" ==> D
    D -- "no" --> E
    D == "yes" ==> F
    F ==> G
    E -. "run again" .-> B

    class A core
    class B key
    class C,D detail
    class E caution
    class F,G good
```

### Case study (illustrative): claims intake

- **Situation:** a general insurer wanted claim summaries from a model to feed its claims system, which accepted only records with fixed fields. All figures in this example are illustrative.
- **Problem:** the first prompt asked for "the key details". Replies used different names for the same field, and the loss date appeared under four labels across a test batch of claims.
- **Diagnosis:**
  - no consumer had been asked which fields the system used;
  - "date" was ambiguous between the date of the event, the date reported and the date on the claim form;
  - status was free text, so the routing rules could not match it reliably.
- **Actions:**
  1. The team interviewed three consumers of the record and listed the operations performed on each field.
  2. They cut the schema from twelve fields to nine, removing two that no consumer used and merging two that duplicated each other.
  3. They gave each date its own name and definition, and made status an enumeration with an other value and a required remark.
  4. They wrote a formal schema for checking, a short rule beside each field, and one annotated example, and then tested the design on forty claims.
- **Result:** field names became consistent across replies. The other value caught cases the team had not anticipated, and the remarks showed which new labels were needed.
- **Side effects:** the design took longer than the first prompt, and some consumers had to accept a narrower record than they had asked for.
- **Lesson:** a schema is a product decision. Its names and types are settled by the use, and the prompt carries what was decided.

---

## Open Questions

- **How much of a schema belongs in the prompt, and how much in code?**
  - A field checked by code needs no prose rule, but a field that depends on judgement still needs one. The boundary for judgement-heavy fields is not settled.
- **Which field descriptions do models read reliably?**
  - Evidence on how wording affects output is limited, and testing on the system actually in use remains the practical answer.
- **How should a schema express uncertainty about a value?**
  - A separate confidence field may not be well calibrated, and a remark cannot be checked by code. No approach is clearly better.

---

## Summary

- **A schema** is the contract between a prompt and its consumers. Decide it from the consumer's use before writing the prompt.
- **Work backwards from use:** arithmetic needs numbers, routing needs enumerations, identifiers are copied exactly and people-only text needs a stated scope.
- **Name by meaning, type by use** and choose one absence rule for the whole schema.
- **Nest only where a consumer expects it.** Lists are arrays of one item type, and shared values move to the parent.
- **Describe the schema in three complementary forms:** a formal schema for checking, a short rule for each field and one annotated example for shape.
- **Design checkable fields.** A closed list, a fixed format or a stated range can be checked by code; an unstated meaning cannot.
- **Test before trusting.** Use a varied test set, read the optional fields closely, and freeze the schema before a pilot.

---

## Self-Check

1. Define a schema and a field in your own words. What does a schema let a consumer assume that a prompt asking for "the key details" does not?
2. A consumer adds a total to a sum of other invoices. Which type should the total have, and what should the key name state?
3. Why is an invoice number a string even though it contains digits?
4. A status field is needed for routing. Which field kind suits it, and what must the design include for the cases that fit no label?
5. Give three distinct reasons why a value might be absent, and explain why the schema should distinguish them where the consumer needs to.
6. Explain why a list of line items should be an array of one item type rather than a single delimited text value.
7. A currency code repeats identically on every line item. Where should it sit, and why?
8. Compare the named list, the annotated shape and the formal schema as ways of presenting a schema. Which would you use for each of checking, guidance and shape?
9. A field is described as "the date". Rewrite the description as an instruction a model can follow.
10. What does a closed list let a program check, and what can it not check?
11. Schema-related wording and layout changed in a prompt, and the output changed too, though the fields did not. What does this suggest, and what should the team do before the next change?
12. A team proposes twenty-five fields "in case we need them". Explain the cost of that design and the questions you would ask before accepting any of the fields.
13. Design a test set for a schema that extracts dates from contracts. Name at least four kinds of input and say what each is meant to reveal.
14. A reviewer says a schema is finished because every test reply matches its types. What is missing from that conclusion?

### Answer Key

1. A schema is a formal description of the names, types, arrangement and permitted values a reply must carry. A consumer can rely on a named field with a known type and a rule for absence. A prompt asking for "the key details" gives no such guarantee, so each reply may name and shape its values differently.
2. A number, with the currency and unit stated in the key name, such as total_gbp. A plain "total" invites an amount with tax, a multi-year sum or a different currency.
3. The value is used as an identifier, copied exactly and never summed or compared arithmetically. Its type follows its use, and the digits do not make it a number.
4. An enumeration suits routing. The design must include an other value and a required remark, so that a case fitting no label is recorded honestly rather than forced into a wrong one.
5. The source may not state the value, none may exist, or the value may not apply. Routing and reporting differ for each case. A schema that merges them cannot distinguish a claim with no date from a claim whose date was not given.
6. Each item needs the same keys so that a consumer can process every line in the same way. A delimited string inside one value cannot be checked or summed field by field without parsing it again.
7. On the parent record, because a shared value repeated on every line invites a line to disagree with its neighbours, and the parent states it once.
8. The named list is easy to edit and suits guidance, but a loose line can be misread. The annotated shape shows structure well and suits the target form. The formal schema suits checking because a validator can apply it, but it is harder to edit. Use the formal schema for checking, a short rule per field for guidance and an annotated example for shape.
9. For example: "The date on which the loss occurred, as stated in the claim form, in year-month-day form. If the form does not state it, null."
10. A closed list lets a program confirm that a value is one of the permitted labels. It cannot confirm that the label is the correct one for the content.
11. Wording and layout are part of the system. A change in them can alter values, so it counts as a change to the output and should be tested against the test set and recorded with a version.
12. Extra fields add error and review cost and may never be used. Ask which consumer operation each field supports, what happens if the field is wrong, and who will read it. Accept only the fields that answer those questions.
13. Useful kinds include: contracts with several dates, so the model must pick the right one; dates in mixed formats; contracts where a date is absent; documents where a date is mentioned as a future or conditional event; and long contracts that test truncation. Each reveals a different fault.
14. Type matching shows only structure. It does not show that each value is correct, that optional fields are supported by the source, or that the schema matches what the consumer needs. Content checks against sources and a review with the consumer are still required.

---

## Glossary

| Term | Meaning |
|---|---|
| Absence rule | The single convention a schema uses for a missing value, such as null or an empty array |
| Annotated shape | An example in the target form, with placeholder values written as type descriptions |
| Array | An ordered list of items, each of one named type |
| Controlled vocabulary | A fixed list of permitted labels for a field, also called an enumeration |
| Enumeration | A field whose value must come from a fixed, named list |
| Field | A single named value within a record, with its meaning, type and absence rule |
| Formal schema | A schema written in a vocabulary such as JSON Schema, so that a validator can apply it |
| Named list | A presentation of a schema as a list of fields, each with its type and meaning |
| Required field | A field that must be present in every reply |
| Schema | A formal description of the names, types, arrangement and permitted values of a reply |
| Type by use | Choosing a value's type from what the consumer does with it |
