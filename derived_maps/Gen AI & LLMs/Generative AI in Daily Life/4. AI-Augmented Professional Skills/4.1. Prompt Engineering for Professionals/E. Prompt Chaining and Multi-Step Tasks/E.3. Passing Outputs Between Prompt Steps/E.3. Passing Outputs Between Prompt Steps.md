# E.3. Passing Outputs Between Prompt Steps

A grants team uses a chain to read funding applications. One step extracts the applicant's budget, and a second checks it against the funder's rules.

The extraction returns the budget as "about £48k, roughly 12 months, two staff". The checker reads "12 months" as the project length and "two staff" as a headcount, then approves a budget that the applicant had described as covering eighteen months. Neither step made an obvious mistake. The fault lay in the handoff, where a value with an unstated unit and an approximate sign was passed on as if it were exact.

Most chain failures that are not caused by a single bad output arise at handoffs. What crosses a handoff, how it should be shaped, what should be carried forward and what should be left behind determine most of a chain's reliability.

> **Definition — Handoff payload:** the data one stage passes to the next, together with whatever metadata the next stage needs to use it safely.

**Why it matters**

- The next stage has no access to the reasoning that produced the previous output. It sees only what was handed over.
- Ambiguity that a person would resolve by asking a question is resolved silently by a model, and the resolution is then hidden in the next output.
- Handoffs are where chains become hard to maintain: a change in one stage's wording can change the meaning of what it passes on.

---

## What a Handoff Carries

### The payload

- **Values** — the facts the next stage must use, with units, currencies and dates made explicit.
- **Status** — whether the stage completed, completed partially, or failed.
- **Sources** — the location or verbatim quotation for each value, so that it can be checked later.
- **Confidence markers** — where a value is marked as approximate, uncertain or inferred.

### The envelope

- The payload is usually wrapped in a small **envelope**, which records:
  - a run identifier, so that the handoff can be traced to one execution;
  - the name of the stage that produced it;
  - the version of the schema and of the prompt;
  - the model version used.
- The envelope costs little and makes debugging possible months later.

**Figure 1.** The anatomy of a handoff envelope (schematic; field names are illustrative).

![Figure 1. The anatomy of a handoff envelope](fig-E3-handoff-envelope.svg)

> **Key point:** a handoff without status and provenance is a claim the next stage cannot check. It will treat whatever it receives as true.

---

## Normalising Values at the Handoff

Values produced by a model arrive in whatever form the model chose. Normalising them before they cross the handoff removes an entire class of error.

- **Units and currencies** — "£48k" becomes an amount in pounds with the currency stated.
- **Durations** — "roughly 12 months" becomes a number of months with a flag for approximation.
- **Dates** — dates are written in one format, and a date given only as a month is marked as partial.
- **Counts** — "two staff" becomes a number, with the noun it counts recorded.
- **Enumerations** — categories are mapped to a fixed list; anything outside it is flagged rather than mapped by guesswork.

**Figure 2.** Normalising a value before it crosses the handoff.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    R["Raw model value<br/>about £48k, roughly 12 months"]
    P["Parse into typed fields<br/>amount, currency, duration"]
    Q{"Every field parsed<br/>and in range?"}
    A["Approximation flag set<br/>where the source says roughly"]
    F["Failed field recorded<br/>with the raw text kept"]
    OUT["Normalised record<br/>passed to the next stage"]
    REV["Routed to a person<br/>or repair step"]

    R ==> P ==> Q
    Q -- "yes" --> A ==> OUT
    Q -- "no" --> F ==> REV

    class R,P key
    class Q accent
    class A,OUT good
    class F caution
    class REV detail
```

> **Watch out:** normalisation must not invent precision. "Roughly 12 months" should become twelve months flagged as approximate, not "12 months exactly".

---

## What to Carry Forward and What to Leave Behind

### The test for each item

- **Needed by the next stage to make its decision** — carry it.
- **Needed only for the final output or for an audit** — keep it in the record, but do not send it to the next model call.
- **Not needed by any later stage** — drop it.

Passing the whole previous output "in case it is useful" is the most common error in this area. Each extra item adds a distraction, a chance of misreading and a cost.

**Figure 3.** A decision path for each item in a handoff.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    I["Item produced by a stage"]
    Q1{"Does the next stage need it<br/>to make its decision?"}
    Q2{"Is it needed for the final<br/>output or for an audit?"}
    C["Carry it in the payload"]
    K["Keep in the record,<br/>do not send onward"]
    D["Drop it"]

    I ==> Q1
    Q1 -- "yes" --> C
    Q1 -- "no" --> Q2
    Q2 -- "yes" --> K
    Q2 -- "no" --> D

    class I core
    class Q1,Q2 key
    class C good
    class K detail
    class D caution
```

### Position matters inside the payload

- The next stage reads the whole payload as one sequence, so the position of a decisive item is a design variable.
- Liu and colleagues (2024), in a study of long inputs, found that models were more accurate when the relevant passage sat at the start or end of the input than when it sat in the middle.
- The study did not test payloads built by chains, so its finding is a reason to check, not a guarantee.

**Figure 4.** Position of a decisive item in a long carried context (schematic; not plotted from the study's data).

![Figure 4. Position of a decisive item in a long carried context](fig-E3-position-schematic.svg)

> **In practice:** put the decisive fields first in the payload, separate them from narrative text with clear labels, and keep the payload short enough that nothing needed is buried in it.

---

## Quoting and Provenance

- A value copied without its source cannot be checked later.
- A **verbatim quotation** travels with the value when the later stage will rely on the wording, such as a contractual term or a regulatory clause.
- A **location reference**, such as a page or section, is enough when the quotation would be too long to carry.
- Provenance should survive every stage. A chain whose final output cannot be traced to a source passage has lost its main protection.

> **Watch out:** a quotation that a model generates is not automatically a quotation from the source. Later stages should check quotations against the original text rather than trust them, and a plain string comparison is often enough to catch an altered one.

---

## Stable Identifiers

- Where a later stage must match records across documents, give each record a **stable identifier** that the producing stage assigns from the source, such as an invoice number or a supplier's registration number.
- Identifiers the model invents are not stable. Two runs of the same stage may name the same record differently.
- Where no identifier exists, the producing stage should copy the name exactly as written in the source, and a separate, deterministic step should group names that differ only in punctuation or suffix.
- Matching by position in a list is the weakest option, because any change in ordering breaks it without any visible error.

## Versioning the Interface

- The schema of each handoff is a contract between two prompts. When it changes, the consumer must change too.
- Record a **schema version** in the envelope. A consumer that receives an unknown version should stop, not guess.
- Keep a short changelog for each handoff: what was added, renamed or removed, and why.
- Test a new version against the old consumer and the new consumer together before release.

**Figure 5.** What a consumer does with an envelope whose schema version it does not recognise.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    E["Envelope received"]
    V{"Schema version<br/>recognised?"}
    R["Read payload using<br/>the matching schema"]
    S["Stop, log the run,<br/>route to maintainers"]
    ST{"Status is ok?"}
    P["Process the payload"]
    H["Hold for repair<br/>or human review"]

    E ==> V
    V -- "yes" --> R ==> ST
    V -- "no" --> S
    ST -- "yes" --> P
    ST -- "partial or failed" --> H

    class E,R,P key
    class V,ST accent
    class S,H caution
```

---

## Worked Example (illustrative): The Grants Budget Handoff

- **Original design:** step 1 returned free text; step 2 read it and extracted numbers.
- **Failure:** "about £48k, roughly 12 months, two staff" was read by step 2 as a project length of twelve months and a headcount of two, and the budget was judged against the wrong duration.
- **Redesigned handoff:**
  1. Step 1 returns `amount`, `currency`, `duration_months`, `duration_approximate` and `staff_count`, each with a quotation and a location.
  2. A normalisation check converts units and sets approximation flags.
  3. The envelope carries the schema version and a status.
  4. Step 2 refuses to judge any record whose status is partial, and returns a request for the missing figure.
- **Result (illustrative):** the duration error did not recur in the test set, and records with approximate values were visible to the reviewer rather than being silently interpreted.
- **Lesson:** the handoff, not the reasoning of either step, was the weak point.

---

## Common Handoff Failures

- **Unit loss** — a figure arrives without its unit and is read at the wrong scale, as with the budget example.
- **Silent completion** — a partial result is passed on looking complete, and the next stage fills the gap with a plausible guess.
- **Ordering drift** — a list is returned in a different order on each run, so a later stage that matches items by position pairs the wrong records.
- **Label drift** — the same entity is named "Northgate Ltd", "Northgate" and "Northgate Limited" across records, and later counts treat them as three organisations.
- **Field bloat** — each stage appends its own commentary to the payload, until the final stage reads more narrative than data.
- **Stale context** — a payload is reused from an earlier run after the source document has changed, and no envelope field shows the difference.

> **Remember:** the cheapest fix for most of these is a typed field with a fixed vocabulary, plus a status value that a later stage must read before using the record.

---

## Open Questions

- **How much structure should a handoff have?**
  - More structure makes checks easier but can force a model to invent fields where the source is silent. The right balance is not established.
- **Does position within a payload matter as much as in a single prompt?**
  - The evidence on long inputs comes from question-answering and retrieval tasks. Published work on its effect inside structured handoffs is limited.
- **How long should provenance be kept?**
  - Retention needs depend on the sector and on the purpose of the chain, and general rules are still emerging.

---

## Summary

- A **handoff payload** carries the values a later stage needs, with **status**, **sources** and **confidence markers**.
- Wrap payloads in an **envelope** that records the run, the stage, the schema version and the model version.
- **Normalise** units, durations, dates, counts and categories before handoff, and never add precision that the source lacks.
- Carry only what the next decision needs; keep the rest in the record.
- Put decisive fields **first** and label them clearly, since position in long inputs affects use.
- Keep **verbatim quotations** or location references so that values can be checked.
- Treat the schema as a **versioned contract** and stop when a version is unknown.

---

## Self-Check

1. Define a handoff payload and name four things it should contain beyond the values themselves.
2. Why did the grants checker misjudge the budget, even though neither step made an obvious error?
3. What is the purpose of the envelope, and which of its fields would you need when debugging a run from last month?
4. Give three examples of normalisation and explain why each removes a class of error.
5. "Roughly 12 months" is normalised to 12 with an approximation flag. Why is the flag necessary?
6. Describe the decision path for deciding whether an item should be carried forward.
7. What did Liu and colleagues report about the position of relevant information, and what does their finding not tell us about chains?
8. A colleague proposes passing the full previous output to every later stage "in case it helps". Give two reasons against this.
9. Why should a quotation generated by a model be checked against the source before a later stage relies on it?
10. A consumer stage receives a payload with an unknown schema version. What should it do, and why?
11. Design a payload for a stage that extracts supplier names, invoice totals and payment terms from invoices.
12. A handoff passes a value as "likely 2024" with no flag. Which later stage is most at risk, and what change prevents the problem?

### Answer Key

1. A payload contains the values, a status, sources or quotations, and confidence markers. The status and sources let the next stage decide whether it can rely on the values.
2. The extraction returned approximate values with unstated units, and the checker interpreted them without any flag. The handoff passed ambiguity as if it were precision.
3. The envelope records the run, the stage, the schema and model versions, so a past result can be traced to the exact configuration that produced it. Debugging last month's run needs the schema version and model version most of all.
4. Units and currencies remove mistaken scale; durations and dates in one format remove misreadings of periods; counts tied to their noun remove mistaken attributes. Each replaces ambiguous text with a typed value.
5. The source said "roughly". Without the flag, the number looks exact and a later stage will treat it as exact. The flag lets a reviewer or a later stage apply appropriate tolerance.
6. Ask whether the next stage needs the item to make its decision; if so, carry it. If not, ask whether it is needed for the final output or an audit; if so, keep it in the record but do not send it onward. Otherwise drop it.
7. Liu and colleagues reported higher accuracy when relevant passages were at the start or end of long inputs, lower in the middle. Their experiments were question-answering tasks, not chained payloads, so the finding is a reason to check rather than a proof for handoffs.
8. The full output adds distractions and cost, and it can contain material that the next stage misreads or treats as instructions. It also makes the next stage's inputs harder to audit.
9. Models can produce text that resembles a quotation without matching the source. A later stage that relies on wording will then reason from text that does not appear in the document.
10. It should stop and report, rather than guess the layout. Guessing can produce a plausible but wrong interpretation that is passed onward silently.
11. A record per invoice with supplier name, invoice total with currency, payment terms in days or as a verbatim phrase, each with a location reference and a status. Missing items are marked "not found", never blank.
12. The stage that uses the date for a decision, such as a deadline check, is most at risk. The change is to require a precision flag and a quotation, and to route partial dates to a person.

---

## Glossary

| Term | Meaning |
|---|---|
| Envelope | Metadata wrapped around a payload: run, stage, schema version and model version. |
| Handoff payload | The data one stage passes to the next, with any metadata needed to use it safely. |
| Normalisation | Converting a model's output into typed, consistent values before handoff. |
| Provenance | The record of where a value came from, such as a quotation or location. |
| Schema version | An identifier of the structure of a handoff, used to detect incompatible changes. |
| Status | A field showing whether a stage completed, completed partially or failed. |
