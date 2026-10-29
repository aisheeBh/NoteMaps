# E.2. Designing a Two-Step Prompt Chain

A procurement manager asks a model to read a supplier agreement and "flag anything unusual". The answer is a page of prose that mixes correct observations with a few confident misreadings, and nobody can say which sentences rest on the contract and which rest on the model's general knowledge of contracts. Rewritten as two steps, the work becomes checkable: the first step lists the clauses that the agreement actually contains, each with its wording, and the second step compares those recorded clauses with the company's approved positions.

A two-step chain is the smallest useful chain, and the design decisions made for it recur in every longer chain. Choosing where to split the work, deciding what crosses the handoff and testing each step separately are the three decisions that determine whether the chain helps.

> **Definition — Two-step chain:** a prompt chain with exactly two model calls, in which the first produces a structured intermediate result that the second consumes to produce the final output.

**Why it matters**

- Most professional tasks that look like one request are really two jobs: finding what is there, and judging it.
- A two-step design gives the reviewer a place to look. When the judgement is wrong, the record shows whether the first step failed to find the clause or the second step misjudged it.
- Two steps are cheap to build, so a team can test the design before adding anything.

---

## Designing the Chain Step by Step

### 1. Find the natural split

- A good split sits where the output of the first part is **stable and checkable**.
- Three candidate splits for a contract review are shown below.
  - **Split A** — after extraction, so the second step judges a list of clause fields. Chosen.
  - **Split B** — after the whole review, so the second step only tidies prose. Rejected, because the judgement cannot be traced.
  - **Split C** — inside the judgement, dividing one clause assessment across several calls. Rejected, because it adds calls without adding a checkpoint.

**Figure 1.** Candidate split points in a contract review (schematic).

![Figure 1. Candidate split points in a contract review](fig-E2-split-points.svg)

> **Key point:** a split is good when the first output could be checked by a person or by a program without repeating the second step's work.

### 2. Define the interface before writing the prompts

- The interface is the agreed shape of what crosses the handoff.
- For a clause record, it usually includes:
  - the clause name, drawn from a fixed list;
  - the value or wording found;
  - a **verbatim quotation** from the contract;
  - the location, such as a section number;
  - a flag for "not found" and for "ambiguous".
- Writing the interface first means that each prompt can be written and tested against the same contract.

**Figure 2.** The contents of the handoff between the two steps (schematic; field names are illustrative).

![Figure 2. The contents of the handoff between the two steps](fig-E2-handoff-contents.svg)

> **Watch out:** a handoff that is "a summary of what the first step found" is not an interface. It cannot be validated, and the second step may treat an omission as a fact.

### 3. Give each step a single job

- **Step 1 (extract)** — find each named clause, or record that it is absent. It does not judge whether a clause is acceptable.
- **Step 2 (judge)** — compare each recorded clause with the approved position. It reads the record and the playbook, not the full contract.
- The separation matters. When step 1 is also asked to judge, the judgement hides the extraction, and a missed clause looks like a clean result.

### 4. Decide what to pass

- **Pass the record, not the document,** when the second step needs only the extracted fields.
- **Pass the source too,** if the second step must confirm a quotation or handle a clause that spans sections.
- **Pass nothing extra.** Each additional field is an additional way for the second step to be distracted or to misread.

---

## The Two Prompts

### Step 1 — extraction

- **Instruction:** return one record for each clause in the fixed list.
- **Rules:**
  - If a clause is absent, return "not found" rather than inferring it.
  - Quote the contract exactly; do not paraphrase the wording.
  - Return the section number where the quotation appears.
- **Output specification:** a JSON array, one object per clause, with the fields from the interface.

### Step 2 — judgement

- **Instruction:** for each record, state whether it meets the approved position, using only the playbook and the record.
- **Rules:**
  - Answer "meets", "departs" or "cannot judge" for each clause.
  - If the verdict is "cannot judge", give the reason.
  - Do not refer to clauses that are not in the record.
- **Output specification:** one object per clause with the verdict, the reason, and the record it relied on.

> **In practice:** the phrase "using only the playbook and the record" is a constraint, and it must be tested. Give the second step a record with a deliberately missing clause and check that it says so rather than inventing a verdict.

---

## Worked Example (illustrative): Non-Standard Terms in a Supplier Agreement

- **Situation:** a mid-sized retailer, "Lindfield Retail" (illustrative), reviews supplier agreements for six terms: liability cap, termination notice, automatic renewal, payment period, data-processing obligations and governing law.
- **Step 1 output for one agreement:**
  - liability cap — found, quoted from section 14.2;
  - termination notice — found, quoted from section 9.1;
  - automatic renewal — not found;
  - payment period — found, but the quotation refers to "the periods in Schedule 3", which is not supplied, so the flag is "ambiguous".
- **Step 2 output:**
  - liability cap — departs from the playbook; reason given;
  - termination notice — meets;
  - automatic renewal — "cannot judge" because the clause is absent; the reviewer is asked to confirm.
  - payment period — "cannot judge" because Schedule 3 is missing; the reviewer is asked to supply it.
- **Result:** the reviewer could see, for each judgement, the clause and the wording it rested on, and could tell at once which gaps were in the contract and which were in the chain.

> **Watch out:** if the second step had received the full contract instead, it might have read Schedule 3 from a different document or assumed a standard period. The restricted record is what makes the verdict traceable.

---

## Testing Each Step Separately

Each step is tested on its own before the chain is tested as a whole.

**Figure 3.** The order in which a two-step chain is built and tested.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    A["1. Define the interface"]
    B["2. Build a test set with<br/>known clause positions"]
    C["3. Test step 1 alone<br/>against the known positions"]
    D{"Recall and quotation<br/>accurate?"}
    E["4. Test step 2 alone<br/>using hand-made records"]
    F{"Verdicts match<br/>the playbook?"}
    G["5. Test the chain end to end"]
    H["Revise the step that failed,<br/>one change at a time"]
    I["Release with a logged version"]

    A ==> B ==> C ==> D
    D -- "no" --> H
    D -- "yes" --> E ==> F
    F -- "no" --> H
    F -- "yes" --> G ==> I
    H -. "retest the same set" .-> C

    class A,B,C,E,G key
    class D,F accent
    class H caution
    class I good
```

- **Step 1 is tested** against contracts whose clause positions are known, scoring whether each clause was found and whether its quotation is exact.
- **Step 2 is tested** on hand-made records, so that the judgement is judged without any extraction error in the input.
- **The chain is tested** last, to see whether errors from step 1 pass through to step 2 in ways that neither test revealed.

**Figure 4.** The sequence of calls in a two-step chain, with a check between them.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant U as Reviewer
    participant P as Program
    participant M1 as Model step 1
    participant M2 as Model step 2
    U->>P: Submit contract and playbook
    P->>M1: Extraction prompt and contract text
    M1-->>P: Clause records with quotations
    P->>P: Check quotations appear in contract
    alt Quotation not found
        P-->>U: Flag record for manual reading
    else All quotations found
        P->>M2: Judgement prompt, records and playbook
        M2-->>P: Verdicts with reasons
        P-->>U: Review table with sources
    end
```

> **Remember:** a test that uses the output of one step as the input to the other can hide where a fault lies. Test each step alone first.

---

## Choosing Settings for Each Step

- **Step 1** is a literal task. Use the least variable output setting available, and check repeatability across several runs of the same contract.
- **Step 2** involves judgement against a playbook. It still benefits from low variability, because the same clause should receive the same verdict on each run.
- The two steps may use different models or different prompts, provided the interface is unchanged.

> **Watch out:** low variability is not correctness. Repeated runs can agree on the same wrong verdict. Agreement across runs measures stability; only the test set measures accuracy.

**Figure 5.** Locating a fault: which step a wrong result belongs to.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    W["Wrong final verdict"]
    Q1{"Is the clause in the<br/>step 1 record?"}
    Q2{"Is the record's quotation<br/>the right clause?"}
    Q3{"Does the record match the<br/>contract wording?"}
    Q4{"Does step 2 apply the<br/>playbook to the record?"}
    S1["Fault in step 1:<br/>missed or misplaced clause"]
    S1b["Fault in step 1:<br/>altered quotation"]
    S2["Fault in step 2:<br/>misread or misapplied playbook"]
    OK["Fault in the playbook<br/>or the interface"]

    W ==> Q1
    Q1 -- "no" --> S1
    Q1 -- "yes" --> Q2
    Q2 -- "no" --> S1
    Q2 -- "yes" --> Q3
    Q3 -- "no" --> S1b
    Q3 -- "yes" --> Q4
    Q4 -- "no" --> S2
    Q4 -- "yes" --> OK

    class W core
    class Q1,Q2,Q3,Q4 key
    class S1,S1b caution
    class S2 accent
    class OK good
```

---

## Enforcing the Interface

- A written interface is a promise. Enforcement turns it into a test.
- **Prompt-level structure** — the prompt asks for a fixed set of fields. This is cheap, but the model may still omit or rename a field.
- **Constrained output** — some model interfaces accept a JSON Schema and constrain the response to it. OpenAI announced this option on 6 August 2024, contrasting it with its earlier JSON mode, which did not guarantee that the output matched a given schema.
  - A schema guarantees the **shape** of the record: field names, types and required items.
  - It does not guarantee that the **content** is true. A clause can be correctly shaped and still be the wrong clause.
- **Program-level checks** — code confirms that each quotation appears in the source, that each clause name belongs to the fixed list, and that no required field is blank.

> **Watch out:** a schema check passing is evidence that the handoff is well formed, not that its contents are right. Keep the content checks separate and name them as such.

## Common Design Faults

- **Interface drift** — step 1 is edited to rename a field, and step 2 silently stops reading it. Keep the schema in one file used by both prompts, and test the chain after any change to either.
- **Silent omission** — a clause missing from the record is treated as absent when it was never looked for. Require an explicit "not found" value for every clause on the list.
- **Hidden selection** — asking step 1 to return "the important clauses" mixes extraction with judgement, and a clause that step 1 considered unimportant never reaches step 2.
- **Oversized records** — passing whole paragraphs instead of quotations invites step 2 to re-extract the clause and to disagree with the record.
- **Happy-path testing** — a test set of clean, standard contracts shows nothing about amended, cross-referenced or badly formatted documents. Include those on purpose.
- **Unchanged design after a model change** — the same prompts can behave differently on a newer model version, so both steps need re-testing.

> **Remember:** most faults in a two-step chain appear at the handoff. A reviewer who checks only the final verdict will miss them.

---

## Open Questions

- **Does a structured handoff reduce errors, or only make them easier to see?**
  - A visible error is easier to fix, but the total number of errors may be unchanged. The evidence is largely from case observations.
- **How many fields should an interface carry?**
  - More fields give more checks and more chances for mistakes. No general rule has been established.
- **Should step 2 ever see the full source?**
  - Restricting its view protects traceability, but it can also hide context that a clause depends on, such as a defined term.

---

## Summary

- A **two-step chain** separates finding from judging, so each output can be checked.
- Choose the split where the first output is **stable and checkable**; avoid splits that add calls without adding a checkpoint.
- **Define the interface first**: fields, verbatim quotations, locations and explicit "not found" flags.
- Give each step **one job**, and pass the **record rather than the document** where possible.
- Test **each step alone** before the chain, using known positions for extraction and hand-made records for judgement.
- Use a **programmatic check** between the steps, such as confirming that a quotation exists in the source.
- Low variability gives repeatability, not accuracy.

---

## Self-Check

1. Define a two-step chain and state what each step produces.
2. Why is "a summary of what the first step found" an inadequate handoff?
3. Describe the three candidate splits in the contract example and say why one was chosen.
4. What belongs in an interface for clause records, and why is each field included?
5. Why should step 1 not judge whether clauses are acceptable?
6. A missing clause is returned as "cannot judge" by step 2. Explain why that is a better result than an invented verdict.
7. Explain the reason for testing each step alone before testing the chain.
8. A reviewer notices that step 2 always agrees with step 1, even for clauses that were misread. What test would reveal whether step 2 is simply copying the record?
9. Why is a programmatic check that confirms a quotation appears in the source useful, and what does it not prove?
10. Two runs of step 1 return identical records. Does this show the extraction is correct? Explain.
11. When might it be sensible to pass the full source to step 2, and what is lost by doing so?
12. Propose a design for a two-step chain that summarises customer feedback and identifies product issues, with the split and interface stated.

### Answer Key

1. A two-step chain is a chain with exactly two model calls. The first produces a structured intermediate result, such as extracted clause records; the second consumes that result to produce the final judgement or output.
2. It cannot be validated because it has no fixed fields, and the second step may treat an omission as a fact. A structured interface lets each element be checked and missing elements be detected.
3. Split A, after extraction, gives a checkable list and was chosen. Split B, after the whole review, produces prose whose judgements cannot be traced. Split C divides one judgement across calls without adding a point of checking.
4. Clause name from a fixed list, the value or wording, a verbatim quotation, the location, and flags for "not found" and "ambiguous". Each supports a check: the list allows comparison, the quotation allows verification, the location allows a reader to find it, and the flags prevent invention.
5. If step 1 also judges, a missed clause can look like a clean result, and judgement hides the extraction. Separating the jobs makes each failure visible.
6. The honest answer shows a gap in the contract or the chain, and sends it to a person. An invented verdict looks like an answer and is harder to detect.
7. If the chain is tested first, an error from step 1 may look like an error in step 2, or the two may cancel. Testing separately locates each fault.
8. Test step 2 with hand-made records that contain deliberate errors. If it still agrees with the records, it is following the record, not checking it against the playbook.
9. It catches quotations that the model invented or altered, which is a common fault. It does not prove the quotation is the right clause, or that the clause was correctly classified.
10. No. Identical records show the step is stable, not that it is correct. Accuracy requires comparison with known clause positions.
11. Passing the full source is sensible when a clause depends on a defined term or a cross-reference. The cost is that step 2 may read beyond the record, so its claims are less traceable.
12. For example: step 1 extracts, for each feedback item, the product named, the issue described and a verbatim phrase; step 2 groups the recorded issues into product categories and counts mentions. The interface is the record with its phrase. Step 1 judges nothing about severity; step 2 does not re-read the feedback.

---

## Glossary

| Term | Meaning |
|---|---|
| Handoff record | The structured output of one step, read as the input of the next. |
| Interface | The agreed shape of a handoff, including its fields and flags. |
| Split point | The place in a task where one stage ends and the next begins. |
| Two-step chain | A prompt chain with exactly two model calls. |
| Verbatim quotation | Text copied exactly from the source, used so that it can be checked. |
