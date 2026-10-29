# E.6. Looping Structures in AI Prompt Chains

A law firm's knowledge team asks a model to extract the governing-law clause from each of 900 supplier contracts. The first run takes a day, and a sample check shows that about one in twelve extractions is wrong (illustrative figures).

The team adds a loop: any extraction that fails a check is run again, up to five times, until it passes. The next run takes three days, and the error rate in the sample falls. Only later does someone notice that the loop has been accepting a clause the check could not really verify, because the check was another model call asked whether the answer "looked right". The loop was running, and it was doing the wrong thing with great reliability.

Loops are the third basic control structure in a prompt chain, after sequence and branching. They take two common forms, repetition over a list of items and repetition until a condition is met, and each needs termination rules that are set in advance, checked by code and tested. Both forms, their failure modes and the design choices that keep them safe and affordable are covered below.

> **Definition — Loop in a prompt chain:** a control structure in which a stage, or a group of stages, is repeated either once for each item in a collection or until a stated condition holds, bounded by a limit set in advance.

**Why it matters**

- Loops let a fixed design handle inputs of any length, from one record to ten thousand.
- A loop with no termination rule can run indefinitely at a cost that is only discovered on the invoice.
- A loop that repeats a flawed check reproduces the flaw with more confidence, not less.

---

## Two Kinds of Loop

### Repetition over a collection

- The same stage runs once for each item in a list: each contract, each invoice, each customer message.
- Items are independent, so the loop is a **for-each** over data rather than a repeated attempt at one problem.
- Results are checked item by item and then aggregated by ordinary code.
- Failures are recorded per item, so that one bad record does not stop the batch.

**Figure 1.** One stage repeated over a list of records, with per-record checks and code-based aggregation (illustrative count).

![Figure 1. One stage repeated over a list of records, with per-record checks and code-based aggregation](fig-E6-map-fanout.svg)

> **Key point:** repetition over a collection is usually the safest kind of loop, because each iteration is independent and can be checked, retried or excluded on its own.

### Repetition until a condition is met

- The same stage runs on the same item again and again, usually because its output has not met a criterion.
- Each pass can use the previous output, the check's feedback or a new piece of input.
- This form is the one that gives loops their reputation for both power and danger, because its stopping point depends on the quality of the check.

---

## Termination Rules

Every loop needs an exit that does not depend on the model's own opinion of its work.

**Figure 2.** Three exits from a refinement loop, each with a different next step (schematic).

![Figure 2. Three exits from a refinement loop, each with a different next step](fig-E6-exit-conditions.svg)

- **Criteria met** — the check passes, and the check must be code, a source comparison or a rule. A model asked whether its own answer is good is not an acceptable criterion on its own.
- **Budget spent** — a maximum number of iterations, a maximum time or a maximum cost. The budget is a safety limit, and reaching it is a result that must be recorded.
- **No measurable progress** — the output has not changed, or the check's score has not improved over the last attempts. This exit protects against a loop that is only repeating itself.

> **Watch out:** a loop whose only exit is "criteria met" will run until the check passes, and a check that never passes will run forever or until the budget is hit by accident. Always define a budget and an exit for each budget.

**Table 1.** Termination rules compared by what they protect against and what they cost.

| Rule | Protects against | Cost or limitation |
|---|---|---|
| Fixed maximum iterations | Unbounded cost and runaway loops | May stop before a valid result is reached |
| Check by code or source | Acceptance of a wrong output the model believes is right | Only as good as the rule; cannot judge meaning |
| Model judge of its own output | Nothing reliable on its own | Inherits the biases of the model being checked |
| No-progress detection | Repeating the same flawed output | Needs a defined measure of change |
| Escalation at budget | Silent acceptance of a weak result | Requires a person to be available |

### Why self-judgement is not enough

**Study card — Huang and colleagues (2024), "Large Language Models Cannot Self-Correct Reasoning Yet" (ICLR 2024)**

- **Design:** models were asked to revise their own reasoning without external feedback, such as a correct answer or a tool result.
- **Finding:** intrinsic self-correction did not reliably improve reasoning on the tasks studied, and performance sometimes declined after revision.
- **Significance for loops:** a loop whose only feedback is the model's own second opinion may not improve. The study does not show that every loop with a model judge fails, but it does show that unsupported repetition should not be assumed to improve results.

---

## A Loop Is Only as Safe as Its Order of Checks

Checks inside a loop should run from cheapest and most objective to most expensive and least objective, and the loop should stop at the first decisive failure.

**Figure 3.** The order in which checks inside a loop iteration are applied.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    S["Iteration n produces output"]
    C1{"Schema and ranges<br/>valid? by code"}
    C2{"Quotations found in<br/>source? by code"}
    C3{"Reference value matches<br/>a held-out answer?"}
    C4{"Model judge scores<br/>above threshold?"}
    NX{"Budget left and<br/>progress made?"}
    ACC["Accept, record<br/>attempt count"]
    RET["Run another iteration<br/>with the failure message"]
    ESC["Stop, keep best labelled<br/>attempt, escalate"]

    S ==> C1
    C1 -- "no" --> NX
    C1 -- "yes" --> C2
    C2 -- "no" --> NX
    C2 -- "yes" --> C3
    C3 -- "no" --> NX
    C3 -- "yes" --> C4
    C4 -- "yes" --> ACC
    C4 -- "no" --> NX
    NX -- "yes" --> RET
    NX -- "no" --> ESC
    RET -.-> S

    class S key
    class C1,C2,C3 detail
    class C4 accent
    class ACC good
    class RET key
    class NX accent
    class ESC caution
```

- **Code checks come first.** They are cheap, repeatable and cannot be persuaded by fluent text.
- **Source checks come next.** A quotation either appears in the source or does not.
- **Model judgement comes last,** and only where no objective check exists. Its scores need calibration against people before they are trusted.

> **Remember:** a loop that reaches a model judgement before an objective check has skipped the cheapest evidence.

---

## Continuation Loops for Long Outputs

A third form is common in practice: the output is too long for one response, so the stage is called again to continue where the last call stopped.

**Figure 4.** States of a continuation loop that generates a long record in parts (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
stateDiagram-v2
    [*] --> Generating
    Generating --> Complete: end marker found and checks pass
    Generating --> Continue: output cut off, marker absent
    Continue --> Generating: call again with the last complete section
    Generating --> Failed: section fails checks
    Continue --> Failed: budget spent
    Failed --> Escalated: record partial output for review
    Complete --> [*]
    Escalated --> [*]
```

- The continuation must be given the last **complete** section, not the cut-off text, so that the model does not continue a broken sentence.
- The end of the output should be signalled by a marker that the program looks for, not by the model stating that it is finished.
- A continuation loop must count its calls, because a model that never emits the marker will otherwise continue indefinitely.

---

## Choosing the Loop Type

**Figure 5.** Choosing between a collection loop, a refinement loop and a continuation loop.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    Q1{"Is there a list of items<br/>that are independent?"}
    Q2{"Is one item's output too long<br/>for a single response?"}
    Q3{"Is there an objective check<br/>for the item's output?"}
    CO["Collection loop:<br/>for-each with per-item checks"]
    CN["Continuation loop:<br/>resume from last complete section"]
    RF["Refinement loop:<br/>only with an objective check"]
    NO["Single pass with a review<br/>by a person"]

    Q1 -- "yes" --> CO
    Q1 -- "no" --> Q2
    Q2 -- "yes" --> CN
    Q2 -- "no" --> Q3
    Q3 -- "yes" --> RF
    Q3 -- "no" --> NO

    class Q1,Q2,Q3 accent
    class CO,RF good
    class CN key
    class NO caution
```

> **Watch out:** when the loop type is chosen by convenience rather than by the structure of the task, a collection loop is often replaced by a refinement loop that re-runs the whole batch until the last item passes. That multiplies cost and hides the failing items.

---

## Worked Example (illustrative): The Governing-Law Extraction

- **Situation:** the knowledge team's 900 contracts are processed as a collection loop, one contract per iteration.
- **Original design:** a refinement loop wrapped the extraction, with a model judge asking whether the extracted clause "looked right" and up to five retries per contract.
- **Failure:** the judge accepted paraphrased clauses that did not match the wording of the contract, and the retries rarely changed the result. The three-day run was largely repeated work.
- **Redesigned loop:**
  1. A single pass per contract, with no retry on the model judgement.
  2. A code check that the quoted clause appears in the contract text.
  3. A code check that the governing-law name is on the agreed list of jurisdictions.
  4. Failing contracts are listed for a paralegal, with the quotation and the failed check.
  5. A held-out sample of 50 contracts, checked by a lawyer each month, measures the actual error rate.
- **Result (illustrative):** the run time fell to a fraction of the original, the failures were visible and the monthly sample gave an honest error measure rather than a model's opinion of itself.
- **Lesson:** the loop had no objective exit, so it could not know whether it was succeeding.

---

## Budgeting a Loop Before It Runs

- Work out the **worst-case number of calls** before the loop is released. For a collection loop with a retry limit, the worst case is items multiplied by the number of attempts allowed.
  - Formula: calls at worst = items × maximum attempts per item (+ any judge calls per attempt).
  - Example (illustrative): 900 items with up to five attempts each means up to 4,500 extraction calls, against 900 for a single pass, so the worst case is five times the baseline.
- Multiply that by the cost and time of one call, measured on a pilot run rather than assumed.
- Decide in advance who may approve a run that will exceed the planned worst case.
- Set a **batch-level** limit as well as a per-item limit. A per-item limit alone does not stop a batch in which every item misbehaves.

> **In practice:** a pilot on fifty items shows how often the retry path is taken. If almost every item needs a retry, the first design is wrong, and a larger budget will only make the error more expensive.

## Open Questions

- **How many attempts are worth making?**
  - Repeated attempts help some tasks and not others. The evidence on where the returns stop is thin and task-specific.
- **Can a model judge be made reliable enough to close a loop?**
  - Judges show systematic biases, and their agreement with people varies by task. Whether a particular judge can close a loop safely must be measured for that task.
- **How should partial loop results be reported?**
  - A labelled best attempt is useful only if readers understand what the label means.

---

## Summary

- A loop repeats a stage either **over a collection** of independent items or **until a condition** is met.
- Collection loops are usually the safest: each item is checked, retried or excluded on its own.
- Every loop needs **termination rules** set in advance: criteria, a budget and a no-progress exit.
- Criteria must be **objective** where possible; a model's opinion of its own output is weak evidence.
- Order the checks from **code**, to **source**, to **model judgement**, and stop at the first decisive failure.
- Continuation loops need a **program-detected end marker** and a call counter.
- A loop that repeats a flawed check multiplies the flaw; measure the real error rate with a held-out sample.

---

## Self-Check

1. Define a loop in a prompt chain and name its two common forms.
2. Why is a collection loop usually safer than a refinement loop?
3. Name the three exits a refinement loop should have, and the next step for each.
4. Why is "the model checks its own answer" weak as a termination criterion?
5. What did Huang and colleagues study, and what does it imply for loops with model judges?
6. Explain why checks should be ordered from code to source to model judgement.
7. A refinement loop runs for hours without reaching its criterion. What should have prevented this?
8. In the law-firm example, what was the difference between the original and the redesigned loop?
9. A continuation loop cuts a sentence in half. What design error caused this, and how is it fixed?
10. Why should a continuation loop not rely on the model saying it has finished?
11. A team converts a collection loop into a refinement loop that re-runs the whole batch until all items pass. What are the likely consequences?
12. Propose a monitoring measure for a loop that runs every night over a batch of records.

### Answer Key

1. A loop is a control structure that repeats a stage for each item in a collection, or repeats it until a condition holds, bounded by a limit set in advance. The two common forms are repetition over a collection and repetition until a condition is met; a third, continuation, is used for long outputs.
2. Each item is independent, so a failure affects only that item. Items can be checked, retried or excluded separately, and the batch does not repeat work that already succeeded.
3. Criteria met: accept and record the attempt count. Budget spent: stop, keep the best attempt labelled as such, and escalate. No measurable progress: stop, because further attempts are repeating themselves.
4. The model's assessment of its own answer is produced by the same process that produced the answer. It may repeat the same error with the same confidence, so it does not provide independent evidence.
5. They found that intrinsic self-correction without external feedback did not reliably improve reasoning and sometimes made it worse. For loops, a model judge's second opinion should not be assumed to improve results; its value must be measured.
6. Cheap objective checks are more reliable and cannot be persuaded by fluent text. Ordering them first means the expensive and less reliable judgement is used only where objective evidence is unavailable.
7. There was no budget, or the budget was not enforced, and no no-progress exit. A termination rule set in advance and checked by code would have stopped the loop.
8. The original looped until a model judge accepted the output, with retries that rarely changed results. The redesign ran once per contract, checked quotations and jurisdictions by code, listed failures for a person and measured the error with a held-out sample.
9. The continuation was given the cut-off text rather than the last complete section, or the cut was not detected. The fix is to resume from the last complete section and to detect the end by a marker the program looks for.
10. A model may stop early, continue indefinitely or claim completion when parts are missing. A program-detected marker and a call counter provide objective evidence.
11. Likely consequences: the whole batch is re-processed for each failing item, so cost and time multiply, and the failing items are hidden under repeated successful runs. Per-item failures become harder to see.
12. For example: the proportion of items passing each check, the number of items reaching the budget limit, the number escalated per night, and the trend of each over weeks, with a held-out sample reviewed by a person each month.

---

## Glossary

| Term | Meaning |
|---|---|
| Budget | A limit on iterations, time or cost that ends a loop. |
| Collection loop | A loop that runs one stage for each item in a list. |
| Continuation loop | A loop that resumes a long output from its last complete section. |
| End marker | A token the program looks for to detect that an output is complete. |
| For-each | A loop that visits each item of a collection once. |
| Refinement loop | A loop that repeats a stage on the same item until a criterion is met. |
| Termination rule | A condition, set in advance, that ends a loop. |
