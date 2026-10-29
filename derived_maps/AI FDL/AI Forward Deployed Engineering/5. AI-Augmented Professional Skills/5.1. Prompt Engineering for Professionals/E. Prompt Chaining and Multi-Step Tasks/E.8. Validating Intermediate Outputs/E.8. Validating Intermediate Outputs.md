# E.8. Validating Intermediate Outputs

A debt-collection firm uses a chain to read customer account notes and draft a short summary of the arrangement agreed on each call. The summaries look excellent in review. Six weeks later an audit finds that a number of summaries record a payment plan of "three instalments" where the notes say "two", and a few name a payment date that no note mentions.

Every summary was fluent and in the right format. The format check had been passing them. What was missing was any check that the numbers and dates in the summary were the numbers and dates in the notes.

Validation is the set of checks that decide whether an intermediate output may pass to the next stage. A good validator does not ask whether the output sounds right. It asks whether the output has the properties the next stage depends on, and it says what happens when it does not. The kinds of check, how to choose among them, how to design gates that stop bad values from travelling, and how to keep the checks themselves honest are set out below.

> **Definition — Validation gate:** a point between two stages at which an output is tested against stated rules and passes, passes with a flag, or is blocked, with each outcome defined in advance.

**Why it matters**

- A stage that receives a wrong value will reason correctly from it and produce a confident, wrong result. Validation is the only defence that does not depend on the next stage being careful.
- Many errors in a chain are invisible in the text. They are visible only when the output is compared with an independent source of truth.
- A validator that is not tested can give false reassurance, which is worse than no validator at all.

---

## Choosing the Kind of Check

Different claims need different checks. The question to ask first is what the next stage will rely on, and what can verify that.

**Figure 1.** Matching the kind of check to the claim it must support (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    C["Claim the next stage relies on"]
    Q1{"Is it a format, range or<br/>type property?"}
    Q2{"Is it a value that appears<br/>in a source document?"}
    Q3{"Is it a value that can be<br/>recomputed from other fields?"}
    Q4{"Is it a judgement with<br/>no objective test?"}
    S1["Schema and rule check<br/>by code"]
    S2["Source match by code,<br/>after normalisation"]
    S3["Recalculation by code<br/>and reconciliation"]
    S4["Model judge, calibrated<br/>against people"]
    P["Person review of a<br/>sampled and flagged set"]

    C ==> Q1
    Q1 -- "yes" --> S1
    Q1 -- "no" --> Q2
    Q2 -- "yes" --> S2
    Q2 -- "no" --> Q3
    Q3 -- "yes" --> S3
    Q3 -- "no" --> Q4
    Q4 -- "yes" --> S4
    Q4 -- "no" --> P
    S4 -.-> P

    class C core
    class Q1,Q2,Q3,Q4 key
    class S1,S2,S3 good
    class S4 accent
    class P caution
```

- **Schema and rule checks** are cheap and objective. They detect missing fields, wrong types and out-of-range values, but they cannot tell whether a value is true.
- **Source matches** confirm that a quoted or copied value appears in the input. They detect invention and alteration of wording.
- **Recalculation** confirms that a total, a count or a date difference agrees with the values it is derived from.
- **Model judgements** are the weakest of the four, and they are used only where no objective test exists.

> **Key point:** in the collection-agency example, the instalment count and the payment date were both checkable against the notes. Only fluency could not be checked, and fluency was the only thing the chain tested.

---

## Gates and Their Outcomes

A gate should have three outcomes, not two.

**Figure 2.** A gate with pass, pass-with-flag and block outcomes (schematic).

![Figure 2. A gate with pass, pass-with-flag and block outcomes](fig-E8-gate-outcomes.svg)

- **Pass** — every rule is satisfied, and the record moves on unchanged.
- **Pass with flag** — the record moves on, but a flag travels with the affected value, so that the next stage and the final reader can see the uncertainty.
- **Block** — the record stops, a reason is logged, and a person or a repair step decides what happens.

Two design rules follow.

- **A gate never silently repairs a value it was not asked to repair.** Correcting a date to make it valid, or rounding a figure to make it reconcile, hides the problem the check was designed to find.
- **Each rule has an owner and a stated purpose.** A rule nobody can explain is likely to be removed in the next tidy-up.

---

## Matching Quotations to Sources

Quotations are the most common invention in chains, because a model that is asked for "the exact wording" may return something close to it. Checking quotations against the source is cheap and effective.

- Normalise both texts before comparison: collapse whitespace, unify quotation marks, and ignore case where the rule allows.
- Search for the normalised quotation in the normalised source.
- Where the quotation is not found, block the record and show the nearest match, so that a reviewer can see what changed.

**Figure 3.** Checking a quotation against its source, with the value still checked separately (schematic; the wording is invented for illustration).

![Figure 3. Checking a quotation against its source](fig-E8-quotation-check.svg)

> **Watch out:** a quotation that matches the source confirms the wording, not the meaning. The value extracted from the quotation must be checked separately, and a correct quotation can still be given the wrong field.

---

## Judging with a Model, Carefully

Where no objective check exists, a model may be used as a judge. Its use needs the same care as any other measuring instrument.

**Study card — Zheng and colleagues (2023), "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena" (NeurIPS 2023)**

- **Design:** strong language models were used to judge answers, and their judgements were compared with human preferences.
- **Finding:** the authors reported that a strong model judge could reach agreement with human preferences above 80 per cent, comparable with agreement between people, and they identified position, verbosity and self-enhancement biases.
- **Significance:** a judge's agreement with people must be measured on the task at hand, and the judge's known biases must be controlled for.

**Figure 4.** Calibrating a model judge against human labels before it is allowed to gate a stage (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}%%
sequenceDiagram
    participant H as Human labellers
    participant S as Labelled sample
    participant J as Model judge
    participant G as Gate
    H->>S: Label outputs with agreed criteria
    H->>S: Second labeller on a subset
    S->>J: Judge the same outputs blind to labels
    J-->>G: Scores for each output
    G->>G: Compare judge with human labels
    alt Agreement and bias tests pass
        G-->>G: Judge may gate this stage
    else Agreement or bias fails
        G-->>H: Judge is used only as a flag, not a gate
    end
```

- **Swap order** — judge the same pair of outputs in both orders, to detect position bias.
- **Control length** — check whether longer outputs score higher for reasons unrelated to the criteria.
- **Use the judge as a flag** until it has been shown to track people on the task.

---

## Sampling for Assurance

Some properties cannot be fully checked by code or by a judge. For those, a person reviews a sample, and the design of the sample matters.

**Figure 5.** How a sample of outputs is drawn for human review, with flagged records always included (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    ALL["All outputs of the day"]
    FL["Every flagged or blocked output<br/>reviewed"]
    RS["Random sample from the<br/>unflagged remainder"]
    ST["Stratified sample: each category,<br/>each new template, each new source"]
    RV["Reviewer marks errors against<br/>the source, not against fluency"]
    RT["Error rate by stratum recorded<br/>and compared with the last period"]

    ALL ==> FL
    ALL ==> RS
    ALL ==> ST
    FL ==> RV
    RS ==> RV
    ST ==> RV
    RV ==> RT

    class ALL core
    class FL,RS,ST key
    class RV detail
    class RT good
```

- A **random sample** estimates the overall error rate; it may miss rare but serious errors.
- A **stratified sample** over categories, templates and sources finds errors that are concentrated in one part of the input.
- **Flagged outputs** are always reviewed, because the gate has already said that something is uncertain.

> **Remember:** a review that asks "does this read well?" measures fluency. A review that asks "is each value in the source?" measures accuracy.

---

## Designing the Failure Record

- Every blocked or flagged record should carry the rule that fired, the value it tested, the source location it was compared with, and the time of the check.
- A reviewer who sees only "validation failed" must re-do the whole check. A reviewer who sees the rule and both values can decide in seconds.
- Failure records are themselves data. Their counts by rule, by category and by template show where a chain is drifting, long before an audit does.
- Keep blocked records for a defined period, so that a later complaint can be traced to the check that did or did not run.

## Validating the Validators

- Each rule should be tested with examples it must catch and examples it must pass.
- Rules should be tested against the failures seen in production, so that a fixed failure cannot quietly return.
- A rule that never fires may be broken or irrelevant. Count how often each rule fires, and investigate both zero and very high counts.
- Changes to a rule should be versioned with the prompt and schema it checks, because a rule written for one version of a schema will misjudge another.

---

## Worked Example (illustrative): Payment Arrangements

- **Situation:** a collection agency, "Ridgeway Recovery" (illustrative), drafts a summary of each arrangement agreed on a call from the agent's notes.
- **Failure:** the instalment count and payment dates were wrong in a small share of summaries, and the format check passed them.
- **Redesigned validation:**
  1. **Schema** — required fields and types, including a date field and an integer field for instalments.
  2. **Source match** — each date and each quoted phrase must appear in the notes, after normalisation.
  3. **Recalculation** — the total of the instalments, multiplied by the stated amount, must equal the stated plan total.
  4. **Gate** — any failure blocks the summary; any mismatch between instalments in the notes and in the summary is blocked, not corrected.
  5. **Sample** — a stratified weekly sample of unflagged summaries is checked by a team leader against the notes.
- **Result (illustrative):** the blocked summaries were reviewed before reaching customers, and the weekly sample showed errors falling to a level the team had agreed as acceptable.
- **Lesson:** the format check had tested the wrong thing. Value checks against the source were the protection that was missing.

---

## Open Questions

- **How should a validator be validated?**
  - Testing rules against known failures helps, but a rule can be right on the tests and wrong on the inputs nobody has yet seen.
- **Can a judge's agreement with people hold across tasks and model versions?**
  - Agreement studies are task-specific. Re-calibration after a model change is expensive, and its frequency is not well established.
- **How large must a review sample be to find rare, serious errors?**
  - Sampling theory gives answers for known error rates, but chain outputs often have unknown and uneven error rates.

---

## Summary

- Validate the **properties the next stage depends on**, not whether the output reads well.
- Choose the check by the claim: **schema and rules** for form, **source matching** for quotations and values, **recalculation** for derived figures, **judges** only where nothing objective exists.
- Gates have three outcomes: **pass**, **pass with flag** and **block**; a gate never silently repairs.
- Match quotations to the source **after normalisation**, and check the values separately.
- Calibrate a model judge against **human labels**, control for position and length, and use it as a flag until it tracks people.
- Review samples **stratified** by category, template and source, and always review flagged outputs.
- Test each rule with cases it must catch and cases it must pass, and count how often each fires.

---

## Self-Check

1. Define a validation gate and list its three outcomes.
2. Why does a fluent, correctly formatted summary give no assurance about its values?
3. Match four kinds of claim to the check that suits each.
4. Why should a gate never silently correct a value it was not asked to correct?
5. Describe the normalisation applied before a quotation is matched to its source, and say what a match does and does not confirm.
6. The collection-agency summaries passed a format check. Name two checks that would have caught the instalment error.
7. What did Zheng and colleagues report about model judges, and how should that shape their use as gates?
8. Explain why swapping the order of two outputs when judging them is a useful test.
9. Why does a random sample alone miss some serious errors?
10. What is the difference between a review that asks "does this read well?" and one that asks "is each value in the source?"
11. A rule has not fired for six months. What should you investigate?
12. Design a validation plan for a chain that drafts customer letters from a claims record, stating the checks, the gate outcomes and the sampling.

### Answer Key

1. A validation gate is a point between two stages where an output is tested against stated rules. Its outcomes are pass (the record moves on unchanged), pass with flag (it moves on with an uncertainty marker) and block (it stops, with a reason logged and a decision made by a person or a repair step).
2. Format and fluency say nothing about whether the values are the values in the source. A summary can be well formed and wrong.
3. Form, ranges and types: schema and rule checks by code. Values found in a document: source matching after normalisation. Derived figures: recalculation and reconciliation by code. Judgements with no objective test: a model judge, calibrated, or person review.
4. A silent correction hides the very problem the check exists to find, and it makes the error invisible to the reviewer. The record then looks valid when it was not.
5. Whitespace is collapsed, quotation marks are unified and case may be ignored where the rule allows. A match confirms that the wording appears in the source. It does not confirm that the value extracted from it is correct, or that the field assignment is right.
6. A recalculation check on instalments against the stated total, and a source check on the instalment count or payment date against the notes.
7. They reported that a strong model judge could reach agreement with human preferences above 80 per cent, and identified position, verbosity and self-enhancement biases. A judge should therefore be calibrated and bias-tested before it gates anything, and used as a flag until then.
8. If the judge's preference changes with the order in which outputs are shown, it reflects position rather than quality. Swapping order reveals this position bias.
9. A random sample estimates the overall rate but may include too few cases from a small, serious category, so rare errors can be missed entirely.
10. The first measures fluency, which language models produce easily. The second measures accuracy against the source, which is what the next stage depends on.
11. Check whether the rule can fire at all, whether the input distribution has changed so that the rule no longer applies, or whether the rule is broken. A rule that never fires can hide a failure just as a missing rule does.
12. For example: schema checks on every field; source matching for every quotation and date; recalculation for every amount; gate outcomes of block for any source mismatch, pass with flag for missing optional details, and pass for complete records; a weekly stratified sample across letter types, with all flagged and blocked letters reviewed by a claims handler against the record before anything is sent.

---

## Glossary

| Term | Meaning |
|---|---|
| Block | A gate outcome that stops a record and routes it for a decision. |
| Calibration | Measuring how well a judge's scores agree with human labels on the task. |
| Gate | A validation point between stages with defined outcomes. |
| Model judge | A language model used to score an output against criteria. |
| Normalisation | Standardising text, such as whitespace and quotation marks, before comparison. |
| Pass with flag | A gate outcome that lets a record move on with an uncertainty marker attached. |
| Recalculation | Recomputing a derived value from its inputs to confirm it. |
| Stratified sample | A sample drawn separately from each category or source so that each is represented. |
