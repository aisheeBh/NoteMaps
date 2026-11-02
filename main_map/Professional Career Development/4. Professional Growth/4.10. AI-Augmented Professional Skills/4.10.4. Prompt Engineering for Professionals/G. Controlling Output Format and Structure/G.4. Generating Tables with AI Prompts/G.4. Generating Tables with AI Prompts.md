# G.4. Generating Tables with AI Prompts

**Illustrative scenario.** A sales operations manager asks an AI assistant to compare four software vendors on annual price, contract length, support hours and data-hosting region. The answer arrives as a tidy grid that looks finished. On a closer read, one vendor appears twice under slightly different names, one price has no source anywhere in the documents, and a support-hours cell combines weekday and weekend cover in a way that a spreadsheet cannot sort. The table looked authoritative, and nothing about its appearance revealed any of these faults.

> **Definition — Generated table:** a grid produced by a model in which each row describes one unit of a stated kind, each column holds one attribute with a stated value type, and every value can be traced to the material the model was given.

**Why it matters**

- A table is read as evidence. Its rows and columns look like a database, so readers trust the same facts more in a grid than in prose.
- A table is usually moved somewhere else: into a spreadsheet, a slide, a report or a system. A single misplaced separator or merged-looking cell breaks everything downstream.
- An unspecified table can change its number of rows, its columns and its sort order from one run to the next.
- Most table errors are invisible on a quick read, because an invented row or value looks just as plausible as a correct one.
- A precise specification makes checking cheap. A vague one makes checking slow, or impossible.

---

## Deciding Whether a Table Is the Right Form

A table earns its place when the reader must compare several items across the same attributes. Prose forces the reader to hold many values in memory at once. A grid lets the eye move down a column to compare items on one attribute, and across a row to see everything known about one item.

**Figure 1.** Deciding whether a generated table is the right form for the content.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    A["Content with several items<br/>to be presented"]
    Q1{"Are the items compared<br/>across the same attributes?"}
    Q2{"Would most cells hold<br/>a real value?"}
    Q3{"Is there only one attribute<br/>per item?"}
    T["Table: specify row unit,<br/>columns, sort and missing token"]
    W["Sparse grid: use records<br/>or a list instead"]
    L["Bulleted list"]
    P["Prose with a connected<br/>argument or caveats"]

    A ==> Q1
    Q1 == "yes" ==> Q2
    Q1 -- "no" --> Q3
    Q2 -- "yes" --> T
    Q2 -- "no" --> W
    Q3 -- "yes" --> L
    Q3 -- "no" --> P

    class A core
    class Q1,Q2,Q3 key
    class T good
    class W caution
    class L,P detail
```

### The comparison test

- **Imagine the answer as a grid.** Rows are items; columns are attributes.
- **If most cells will hold a value,** a table is probably right.
  - *e.g.* four vendors measured on four attributes: sixteen cells, nearly all filled.
- **If most cells would be empty,** the content is a set of records. The table will look thorough without informing anyone.
  - *e.g.* one vendor with twelve unrelated facts, each relevant to a different question.

### When a list or prose is better

- **One attribute per item** — a bullet list is clearer.
- **A sequence of actions** — a numbered list shows the order directly.
- **Reasoning, caveats or conditions** — prose can hold a connected argument; a grid cuts the connections between cells.
- **Very wide grids** — beyond six or seven columns, a table is hard to read on an ordinary screen. Split the material or reduce the attributes.
- **A single row** — a one-row table is a list in disguise.

> **Watch out:** a table implies that every item has been measured on every attribute. Forcing unlike items into the same columns suggests a comparability that does not exist. A fixed-price licence and a usage-based subscription placed in one "price per year" column is an example: the cell looks like a comparison but is not one.

---

## Specifying the Table Before Asking for It

A table request is underspecified unless it states four things: the row unit, the columns, the sort order and the treatment of missing values. Each one prevents a class of error that is otherwise left to the model's discretion.

### The row unit

- **The row unit** is the single thing that one row describes: one vendor offer, one contract, one invoice, one month.
- **Name it explicitly.** "A table of suppliers" is ambiguous. A supplier with three contracts can produce one row or three, and the count will differ depending on which the model chooses.
- **State the key.** The key is the column, or combination of columns, that uniquely identifies a row. "Supplier name plus contract start date" is a key; "supplier name" usually is not.
- **Without a key,** duplicates pass unnoticed and counts cannot be trusted.

### The columns

For each column, the specification should give:

- **Name** — the exact header text, so the table can be imported without editing.
- **Meaning** — what the value represents, including the period or scope it covers.
- **Value type** — text, whole number, decimal, currency with its unit, or date in a stated format.
- **Allowed values** — for categories, a fixed list such as "yes", "no" or "not stated".
- **Position** — the order of the columns is part of the specification, because a reader and a parser both rely on it.

> **Example:** a column called "Annual price (GBP, excluding VAT)" is specific. A column called "Price" invites a monthly figure, a multi-year total or a figure that includes tax.

### The sort order

- **A sort rule** names the key, the direction and a tie-breaker: "sorted by annual price, lowest first; ties broken by vendor name, alphabetically".
- **A description such as "sorted by importance"** is not a sort order. The model must invent the criterion, and the reader cannot reproduce it.
- **Sorting is checkable.** A correct sort can be verified in seconds by reading the key column from top to bottom.

### Missing and uncertain values

- **Give a fixed token for absence,** such as "not stated in source".
- **Separate three cases:** the value is absent; the value is zero; the value is uncertain. A reader who sees a blank cell cannot tell them apart. A zero is a measurement; "not stated" is a fact about the document.
- **Forbid estimation.** Tell the model that it must not estimate, round or infer a missing value.
- **Ask for a note column** where uncertainty must be explained, rather than hiding caveats inside values.

> **Key point:** the specification is the cheapest form of quality control. Every ambiguity left in it becomes a choice the model makes silently.

**Figure 2.** Anatomy of a specified vendor table: row unit, key, value types, provenance and missing-value token (schematic).

![Figure 2. Anatomy of a specified vendor table: row unit, key, value types, provenance and missing-value token (schematic)](fig-G4-table-anatomy.svg)

### Worked example (illustrative): specifying a vendor comparison

1. **Row unit:** one vendor offer, identified by vendor name and offer reference.
2. **Columns, in order:** Vendor; Offer reference; Annual price (GBP, excluding VAT, whole pounds); Contract length (months, whole number); Support hours (text, as written in the source); Data-hosting region (text, as written in the source); Source (document name and section).
3. **Sort:** by annual price, lowest first; ties broken by vendor name.
4. **Missing values:** write "not stated" in the cell. Never estimate.
5. **Scope:** use only the supplied documents. Do not use general knowledge about these vendors.
6. **Output:** a Markdown table with one header row, followed by one line stating how many offers were found, and nothing else.

A reviewer can now do four things with the answer. Count the offers. Check the sort. Find the source of any value. Confirm that no cell has been invented to fill a gap.

---

## Choosing the Output Format for a Table

A table can be requested in several text formats. The format decides how the table looks in a chat window, and how much work is needed to move it anywhere else.

### Markdown tables

- **A Markdown table** separates cells with vertical bars and separates the header from the body with a row of dashes.
- **Display varies.** Where the interface renders Markdown, the reader sees a grid. Where it does not, the reader sees bars and dashes.
- **Support varies.** Several Markdown dialects add table syntax, so the same syntax may not render in every tool.
- **Cell limits.** A cell cannot hold a line break in most dialects, and a bar character inside a value breaks the row unless it is escaped or avoided.
- **Good for** reading in a chat window or a document that will be rendered.

### Delimited text

- **Delimited text** separates fields with a delimiter, usually a comma, and records with line breaks.
- **RFC 4180** (October 2005, informational) describes the common format and the text/csv MIME type for comma-separated values. Fields may be enclosed in double quotes, which allows commas and line breaks inside a value. An optional header parameter states whether the first line holds field names. Tools vary in how strictly they follow it.
- **Good for** import into spreadsheets, databases and scripts.
- **Risks:** an unquoted comma inside a value shifts every later field in that row. In locales where the comma is the decimal separator, a spreadsheet may split values differently from the author's intention.

| Attribute | Markdown table | Delimited text (CSV) |
|---|---|---|
| Readable as raw text | Acceptable for short tables | Yes, for simple data |
| Displayed as a grid | Only where Markdown is rendered | Only after import into a spreadsheet |
| Value containing a comma | Safe, because the separator is a bar | Must be enclosed in double quotes |
| Value containing a line break | Not supported in most dialects | Possible when enclosed in double quotes |
| Typical destination | Chat answers, documents and reports | Imports, pipelines and analysis |

> **Watch out:** asking for "a table" without naming the format leaves the choice to the model. Name the format. For delimited text, also name the delimiter and say whether a header row is present.

**Figure 3.** The same three vendor rows in two raw text forms (schematic).

![Figure 3. The same three vendor rows in two raw text forms (schematic)](fig-G4-raw-forms.svg)

### Choosing for the destination

- **A person reads it in a rendered interface:** a Markdown table.
- **A program or spreadsheet imports it:** delimited text with a header row.
- **Unknown destination:** ask the requester where the table will go, or ask for the Markdown table and a separate delimited version. Two copies are easier to check than one guess.

---

## Format Restrictions and Reasoning

**Study card — Tam, Wu, Tsai, Lin, Lee and Chen (2024), "Let Me Speak Freely? A Study on the Impact of Format Restrictions on Performance of Large Language Models" (EMNLP 2024 Industry Track; arXiv 2408.02442)**

- **Question:** does restricting the output format change how well a large language model reasons?
- **Finding:** the study reports a significant decline in LLM reasoning abilities under format restrictions. Stricter format constraints generally led to greater performance degradation on reasoning tasks.
- **Evidence:** the findings are qualitative; no effect size is given here.
- **Implication for tables:** a table request that also asks for calculation, comparison or inference may lose accuracy, so every calculated value in the table needs checking.

> **Watch out:** a table can look more reliable than the prose behind it. When a row depends on a calculation, check the calculation, not the table's neatness.

---

## Generating the Table Step by Step

### Supply the source in full

- **Put the source material inside clear delimiters,** such as a tag or a labelled block, so the model can tell where the source starts and ends.
- **Give the whole source** when possible. A table built from a summary of the source cannot be traced back to the source.
- **State the rule:** "use only the supplied material; if a value is not present, write the missing token."
- **Forbid outside knowledge** for factual tables. Models blend recall with the supplied text, and the blend is hard to see in the output.

### Ask for a provenance column

- **A provenance column** records where each value was found: a document name, a section, a page or a line.
- **It turns a checking task into a lookup task.** Each value can be confirmed by going to the named place.
- **It exposes invented values.** A model that cannot name a location for a value has often produced it, which makes the gap visible.

### Ask for a count first

- **Ask for the number of items found** before the table, or in a line beneath it. The count is the first check.
- **Compare the count with the source.** A mismatch is the earliest sign of a missing or invented row.

### Separate extraction from presentation

- **Extract first, then format.** Ask for the rows as a simple record set, then render them into the chosen format in a separate step.
- **Why it helps:** the extraction can be checked in its simplest form, and the formatting step cannot quietly change the values. Splitting steps is also the basis of chaining, which is useful when a table feeds a later stage.

---

## Failure Modes of Generated Tables

Errors in generated tables fall into a few recurring families. Each has a visible symptom and a specific fix.

**Figure 4.** Families of faults in generated tables, with common examples.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','cScale0':'#BCD5EE','cScale1':'#FFFFFF','cScale2':'#E6E6E6','cScaleLabel0':'#000000','cScaleLabel1':'#000000','cScaleLabel2':'#000000','titleColor':'#111111'}}}%%
mindmap
  root((Faults in generated tables))
    Structure
      Blank cells standing in for merged cells
      Rows with the wrong number of cells
      Bars or commas inside unescaped values
    Content
      Invented rows
      Duplicated items under new names
      Invented or altered values
    Units and order
      Unit and scale drift
      Mixed currencies or periods
      Requested sort not applied
```

### Merged and grouped cells

- **Markdown has no merged cells.** A model that wants a grouped heading may leave a cell empty below it. A spreadsheet reads an empty cell as a missing value, and the grouping is lost.
- **Fix:** repeat the group label on every row, so each row stands alone.
- **Fix:** keep grouping in a column, not in layout.

### Misaligned columns

- **A row with too many cells** is often caused by an unescaped bar or comma inside a value. Everything after it shifts one column to the right.
- **A row with too few cells** pushes the last value into the wrong column or drops it altogether.
- **Fix:** count the cells in every row against the header before accepting the output. A parser reports the mismatch at once; a human reader may not notice it.

### Invented rows

- **The model adds a plausible row** that is not in the source, splits one item into two, or merges two items into one.
- **It is more likely** when the source is long, when the request asks for "a complete list", or when the expected count is a round number that the model seems to expect.
- **Fix:** state the expected count if it is known, and ask the model to report how many items it found.

### Invented or altered values

- **A value appears that the source does not contain,** or a source value is changed: a rounded figure, a converted currency, a recalculated date.
- **This is the most dangerous family,** because the invented value looks exactly like the correct ones beside it.
- **Fix:** a provenance column, and a trace of every value in the columns that matter most.

### Unit and scale drift

- **Units change within a column:** thousands and millions, monthly and annual figures, pounds and dollars, a percentage and a fraction.
- **Fix:** put the unit in the header, as in the worked example, and reject any cell that does not match it.

### Ignored sort or filter

- **The requested order is not applied,** or a filter is applied to some rows only.
- **Fix:** check the sort on the whole column, not on the first few rows.

> **Watch out:** a table that is correct in its first rows is not therefore correct. Faults can sit anywhere in a table, so a spot check at the top proves little about the rest.

---

## Checking a Table Against Its Source

A table is correct when every row can be traced to the source, every value matches it, nothing required is missing and nothing has been added. Four tests check these properties, and they are most useful in the order below.

### Count test

- **Count the items in the source** and the rows in the table. The two should match, or the difference should be explained.
- **Count the cells in each row** against the header row. Any mismatch is a fault, even when the row looks plausible.

### Trace test

- **For each value,** find its location in the source and compare the two.
- **For large tables,** sample rows at random and trace them in full. Trace every value in the columns where an error would have the greatest cost.
- **A value that cannot be traced** is not automatically wrong, but it must be treated as unverified until it is.

### Recalculation test

- **Totals, averages, differences and percentages** in the table must be recomputed from the rows, not taken from the model's own summary.
- **Recalculation is cheap** in a spreadsheet, and it catches errors that look reasonable in isolation.

### Sort, unit and format test

- **Confirm the sort key and direction** on the first, last and middle rows.
- **Confirm the units and formats** in each column match the specification.

**Figure 5.** The four tests a generated table should pass before it is accepted.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    A["Generated table received"]
    B{"Row count matches<br/>the source count?"}
    C{"Every value traced<br/>to a source location?"}
    D{"Totals recomputed<br/>and matching?"}
    E{"Sort, units and format<br/>as specified?"}
    R["Return to the model with<br/>the specific fault named"]
    F["Paste test in the target tool,<br/>then accept"]

    A ==> B
    B == "yes" ==> C
    C == "yes" ==> D
    D == "yes" ==> E
    E == "yes" ==> F
    B -- "no" --> R
    C -- "no" --> R
    D -- "no" --> R
    E -- "no" --> R

    class A core
    class B,C,D,E key
    class F good
    class R caution
```

### Paste test

- **Paste the output into the tool where it will be used:** a spreadsheet, a document or a slide. Check the layout there, not only in the chat window where it was generated.
- **The paste test catches** delimiter problems, lost line breaks and columns that split in the wrong place.

### Automated and human checks

- **Automated checks** can confirm column counts, required fields, allowed values, duplicate keys, sort order and whether a delimited file parses. They are fast and repeatable.
- **Human checks** confirm that each value is the correct figure for the correct item, and that the row unit is the one the requester intended. No automated test can confirm that a correctly formatted number is the right number.
- **A table can pass every automated check** and still contain a wrong value. The automated checks establish structure; the trace establishes content.

> **Key point:** a table with a provenance column can be checked by lookup. A table without one requires rereading the whole source.

### Case study (illustrative): vendor comparison for a procurement review

- **Situation:** a procurement team reviewed a shortlist of four vendors for a document-management contract. A junior analyst asked an AI assistant to build a comparison table from the four vendor proposals.
- **Problem:** the first version contained five rows, but the proposals contained four offers. The fifth row repeated one vendor under a shortened name. Two prices had no source in any proposal. A support-hours cell joined weekday and weekend cover with a slash, so the column could not be sorted.
- **Actions:**
  1. The team wrote a row-unit specification, with the key set to vendor name plus offer reference.
  2. They added a provenance column and asked for "not stated" wherever a value was absent.
  3. They counted the offers in each proposal and then traced every value in the price and length columns.
  4. They pasted the corrected output into the team's spreadsheet to confirm the column count and the sort.
- **Result:** the corrected table had four rows. The two untraceable prices were marked "not stated" and were raised with the vendors, who supplied them.
- **Side effects:** the specification took longer to write than the first prompt, and the first table looked less complete because of the "not stated" cells.
- **Lesson:** the table became trustworthy through the specification and the trace, not through its polish. The "not stated" cells were the most useful output of the exercise, because they showed what the proposals did not say.

### Worked example (illustrative): catching an invented row

1. **Source:** an email lists five invoices, numbered 1001 to 1005, each with an amount and a date.
2. **Request:** a table with one row per invoice, keyed on invoice number, with a provenance column.
3. **Count test:** the source holds five invoices. The table has six rows. The count test fails.
4. **Trace test:** row six repeats invoice 1003, with a different amount. Both rows cite the same section of the email.
5. **Value trace:** the source gives 2,450.00 for invoice 1003. The table gives 2,540.00. The digits have been transposed.
6. **Diagnosis:** a duplicated key with an altered value. Nothing in the layout would have shown it.
7. **Action:** regenerate with an explicit instruction to list each invoice once and copy each amount exactly. Then repeat all four tests.
8. **Conclusion:** one count and one trace exposed two faults. A duplicate-key check would have flagged the repeated invoice automatically, before any human read the table.

> **Watch out:** a duplicate row does not always look like a mistake. If the key is not stated, a second row for the same invoice can look like a legitimate second entry, such as a correction. Name the key, and treat any repeated key as a fault until it is explained in the source.

---

## Open Questions

- **How reliably do generated tables keep their row counts in long sources?**
  - Not settled. It depends on the source length, the model and the density of the material. The only dependable answer is to count.
- **How much does a required table format cost in reasoning?**
  - The study by Tam and colleagues reports that format restrictions can reduce reasoning. How much this matters for a given calculation-heavy table is still a practical question, best answered by testing.
- **Should every value carry provenance, or only the high-stakes ones?**
  - Full provenance costs effort and makes tables wider. Partial provenance leaves gaps. The right balance depends on what an error would cost.

---

## Summary

- **A table is right** when the reader must compare several items across shared attributes, and most cells will hold real values.
- **Specify four things:** the row unit, the key, the columns with their value types and order, and the sort rule.
- **Set a missing-value token** and forbid estimation, so that absence, zero and uncertainty stay distinct.
- **Name the format.** Markdown tables display only where Markdown is rendered; delimited text imports cleanly but needs care with commas and line breaks.
- **Expect four families of fault:** structural (merged-looking cells and misaligned rows), content (invented rows and values), unit drift, and ignored sort orders.
- **Check the output** with a count, a trace, a recalculation and a sort-and-format test, then paste it into the tool where it will be used.
- **Keep a provenance column** where the stakes justify it. It turns checking into lookup and exposes values the model could not source.

---

## Self-Check

1. Name the two conditions that make a comparison grid genuinely useful, and say what happens when one of them fails.
2. Define the row unit of a table and explain why "a table of suppliers" is an ambiguous request.
3. What is a key in a generated table, and what goes wrong when no key is stated?
4. Why is "sorted by importance" not a sort specification? Give a better one.
5. A source does not state the support hours for one vendor. Write the rule that tells the model what to do, and explain why a blank cell is a poor choice.
6. Explain the difference between a value that is zero, a value that is absent and a value that is uncertain. Why does the difference matter to a reader?
7. Why does a Markdown table not suit a column containing line breaks, and what option does delimited text offer?
8. A CSV row contains the value "Mon-Fri, 08:00 to 18:00" without quotes. Predict the effect on the row when it is imported.
9. A table has five data rows, but the source contains four items. Which test detects this, and what should happen next?
10. Why might a table that calls for a calculation produce less reliable numbers than the same calculation done in free text?
11. A model answers with a table in which two rows share a key and the second has a different price. Describe how you would decide which value is correct.
12. You must choose between a provenance column for every value and a provenance column only for prices. Which factors should decide the choice?
13. A reviewer says the table is fine because the first three rows match the source. Give two reasons why that conclusion is premature.
14. A team wants a single table to be pasted into a slide and also imported into a database. What would you ask for, and why?

### Answer Key

1. A comparison grid is useful when the items are compared across the same attributes and most cells hold a value. If the items have only one attribute each, a list is clearer. If most cells would be empty, the content is a set of records and the grid only looks thorough.
2. The row unit is the single thing one row describes, such as one vendor offer or one contract. "A table of suppliers" does not say whether a supplier with three contracts gives one row or three, so the count and the content depend on the model's choice.
3. A key is the column or set of columns that uniquely identifies a row. Without one, duplicate rows are hard to detect and counts cannot be trusted, because the same item can appear more than once without any signal.
4. "Importance" has no criterion the model can apply or the reader can reproduce. A better specification names a column, a direction and a tie-breaker, for example "sorted by annual price, lowest first; ties broken by vendor name".
5. The rule should say to write "not stated in source" in that cell and to estimate nothing. A blank cell is a poor choice because a reader or a spreadsheet cannot tell whether the value is absent, zero or simply forgotten.
6. A zero is a measured value. An absent value means the source does not state it. An uncertain value is one the model has some evidence for but cannot confirm. Confusing them leads readers to treat a gap as a fact, or a guess as a measurement.
7. A line break inside a Markdown cell is not supported in most dialects, so the row breaks. Delimited text can hold a line break inside a field, provided the field is enclosed in double quotes.
8. The unquoted comma is read as a field separator, so the row gains an extra field. Every later value shifts one column to the right and the row fails the cell-count check, unless the value is enclosed in double quotes.
9. The count test detects this, because the number of rows differs from the number of source items. The next step is to return the table to the model with the count and the duplicated or extra row named, and to trace the row before accepting any correction.
10. A calculation in a fixed table format leaves less room for step-by-step working. The study by Tam and colleagues found that format restrictions can reduce reasoning, so a calculation produced inside a required format may be less reliable. The remedy is to check the calculated values against the source.
11. Treat the repeated key as a fault until explained. Trace both prices to the source. Use the source that matches the row unit and the period, and report the conflict rather than picking the value that looks more plausible.
12. The factors are the cost of an error in each column, how much checking time is available, and whether the table will be audited later. High-stakes columns justify full provenance; low-stakes columns may not.
13. First, the first rows are only a sample, and faults can appear anywhere in a long table. Second, matching rows say nothing about the count, the sort, the units or the presence of an invented row further down.
14. Ask for a Markdown table for the slide, because it is readable in a rendered document, and a delimited text version with a header row for the database. Two copies are easier to check than one format asked to serve both destinations.

---

## Glossary

| Term | Meaning |
|---|---|
| Count test | A check that the number of rows and of cells per row matches the source and the header |
| Delimited text | Text in which fields are separated by a character such as a comma and records by line breaks |
| Header row | The first row of a table, which names the columns |
| Invented row | A row that the source does not support, such as a fabricated item or a duplicate |
| Key | The column or combination of columns that uniquely identifies a row |
| Markdown table | A table written with vertical bars and a dashed separator row, displayed as a grid only where Markdown is rendered |
| Merged cell | A cell spanning several rows or columns, which Markdown cannot express |
| Missing-value token | A fixed phrase, such as "not stated in source", written where a value is absent |
| Provenance column | A column recording where in the source each value was found |
| Row unit | The single kind of item that one row describes |
| Sort key | The column that determines the order of rows, together with its direction and tie-breaker |
| Unit drift | A change of unit or scale within a column, such as thousands for millions |
| Value type | The kind of value a column holds, such as text, whole number, currency or date |
