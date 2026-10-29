# E.10. Debugging Broken Prompt Chains

A logistics firm's chain reads shipping manifests and produces a weekly list of containers that need customs inspection. One Monday the list is empty. Nothing has failed: every stage reports success, the output format is correct, and the summary says "no containers flagged this week". The team's first instinct is to rewrite the classification prompt, which had been working for months.

Two hours of rewriting make no difference. A trace of the run then shows that the extraction stage had started returning the container numbers in a new column order, so the classifier was reading the weight field as the container identifier and finding nothing to flag. The fault was in a handoff, and the classifier, which had been blamed, was behaving correctly on the data it was given.

Debugging a chain is harder than debugging a single prompt, for two reasons.

The symptom appears at the end, far from its cause, and the same input may not produce the same output twice. A disciplined way to find the stage at fault, the common kinds of fault, and the habits that make chains debuggable before they break are set out below.

> **Definition — Fault localisation:** the process of identifying the first stage in a run at which the output departed from what was correct, so that the cause can be fixed at its source rather than at the place where the symptom is seen.

**Why it matters**

- The most visible stage is rarely the faulty one. A wrong final output is the end of a chain of decisions, and the error may have entered several stages earlier.
- Changing the wrong stage can make a chain worse while appearing to fix it, especially when the change is tested only on the case that prompted it.
- A chain that cannot be traced cannot be fixed with confidence, and every repair becomes a guess.

---

## Common Traps

- **Fixing the visible stage** — the final stage is edited because it produced the symptom, and the earlier fault remains.
- **Testing on one case** — a change is accepted because it fixes the case that prompted it, and nothing else was re-run.
- **Changing several things at once** — two edits are made together, so the effect of neither can be known.
- **Trusting a stage's own explanation** — a stage asked to say why it failed may give a fluent reason that is not the true cause.
- **Re-running instead of reading** — a failing run is repeated many times in the hope of a different result, rather than read in order.

## The Two Things to Find

Before looking for a cause, separate the two questions a broken run raises.

- **Where did the output first go wrong?** This is the question of fault localisation, answered by examining each stage's output in order.
- **Why did that stage go wrong?** This is the question of root cause, answered by examining that stage's inputs, instructions and settings.

Many debugging sessions go wrong by answering the second question before the first.

---

## A Method for Locating the Fault

**Figure 1.** The sequence of checks that locates a fault in a chain (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    S["Symptom: wrong final output"]
    R["Reproduce with the saved input<br/>and the saved run identifier"]
    REP{"Does the failure repeat<br/>on the same input?"}
    NN["Run the input several times<br/>and measure the spread"]
    T["Read each stage's recorded output<br/>in order from the start"]
    F{"First output that is wrong<br/>found?"}
    SUB["Substitute known-good outputs<br/>for stages, one at a time"]
    RC["Examine that stage's inputs,<br/>instructions and settings"]
    FIX["Fix at the source, add a test<br/>that would have caught it"]
    REG["Re-run the saved inputs,<br/>including the original failure"]

    S ==> R ==> REP
    REP -- "yes" --> T
    REP -- "no" --> NN
    NN -.-> T
    T ==> F
    F -- "yes" --> RC
    F -- "no" --> SUB
    SUB -.-> F
    RC ==> FIX ==> REG

    class S caution
    class R,T key
    class REP,F accent
    class NN,SUB detail
    class RC key
    class FIX good
    class REG core
```

1. **Reproduce.** Use the saved input, the stage versions and the settings recorded for the failing run. A failure that cannot be reproduced cannot be verified as fixed.
2. **Check reproducibility.** If the same input gives different outputs, measure the spread over several runs before trusting any single result.
3. **Read the trace in order.** Start at the first stage and check each recorded output against what it should contain. Stop at the first output that is wrong.
4. **Substitute if needed.** Where a stage's output is hard to judge, replace the stages before it with known-good recorded outputs and run the rest. Change one thing at a time.
5. **Examine the faulty stage.** Only now look at its inputs, instructions and settings.
6. **Fix at the source and add a test.** The test should be the case that failed, so the fault cannot return unnoticed.
7. **Re-run everything that matters.** Re-run the original failure and the saved cases that were passing before, not only the new case.

**Figure 2.** A trace view of one run, with the first failing stage marked (schematic; the run identifier is invented).

![Figure 2. A trace view of one run, with the first failing stage marked](fig-E10-trace.svg)

> **Key point:** the first wrong output is the place to look, even when a later stage is the one that produces the symptom.

---

## Substitution as a Test

Substitution isolates the fault by changing the input to each stage in turn.

**Figure 3.** Substituting known-good outputs to narrow a fault to one part of the chain (schematic).

![Figure 3. Substituting known-good outputs to narrow a fault to one part of the chain](fig-E10-substitution.svg)

- The known-good outputs must come from a run that is trusted, and they must be recorded in full, with their identifiers.
- Each substitution answers one question. A result that is ambiguous means the substitution was too broad.
- Substitution cannot show that a stage is correct on other inputs; it shows only where the wrong output in this run begins.

---

## Common Kinds of Fault

**Table 1.** Common faults in prompt chains, the symptom each produces and the usual first check.

| Fault | Typical symptom | First check |
|---|---|---|
| Schema drift | A later stage reads the wrong field or none at all | Compare the stage's output with the schema the consumer expects |
| Field reordering | Values are read from the wrong position | Check whether the consumer uses position rather than name |
| Silent null | An empty value is treated as a valid answer | Look for "not found" flags and for blanks passed on |
| Truncation | The output ends mid-record, and the last records are missing | Check the output length against the stated limits |
| Stale input | A run uses an earlier version of a source document | Compare the document version recorded in the envelope |
| Wrong settings | A stage runs with a setting left from testing | Check the recorded settings against the approved configuration |
| Variable placement | Text meant for one stage appears in another | Print each stage's full input for the failing run |
| Model change | Behaviour changes with no change to the chain | Re-run the saved test set against the current model |

> **Watch out:** "the model changed" is a real cause, but it is also a convenient explanation. Check the handoffs first, because they changed more often.

---

## Designing for Debuggability

- **Record each stage's full input and output**, with the stage version, the model version and the settings. A trace that stores only final outputs cannot localise a fault.
- **Keep a set of saved runs**, including past failures, so that every fix is tested against the cases that have broken before.
- **Give every run an identifier** that appears in every stage's record and in every error message.
- **Make intermediate outputs readable** by a person. A stage whose output is a single dense string takes longer to debug than one whose output is labelled fields.
- **Version the prompts and schemas together.** When a fault appears, the question "what changed?" should have a short answer.

**Figure 4.** The life of a saved run, from its first recording to its archive (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
stateDiagram-v2
    [*] --> Recorded: run completes with full trace
    Recorded --> Reproduced: failure re-run from saved input
    Recorded --> Archived: run is passing and typical
    Reproduced --> Diagnosed: first wrong stage located
    Reproduced --> Recorded: failure does not repeat, variation measured
    Diagnosed --> Fixed: fault corrected at source
    Fixed --> Regression: saved set re-run
    Regression --> Archived: all cases pass and failure case kept
    Regression --> Diagnosed: a previously passing case fails
    Archived --> [*]
```

---

## Debugging Reproducibility

Where outputs vary between runs, the fault may be real variation rather than a defect. Measure it before chasing a cause.

- Run the same input several times and record the spread of each stage's output, not only the final output.
- A stage whose output varies in a way that changes the decision is a fault in its design, because the decision should not depend on chance.
- Reduce variation where the task is a literal one, and then test whether any remaining variation still changes the result.

**Figure 5.** Deciding how to treat variation found in a stage's output (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    V["Variation seen across<br/>repeated runs"]
    D{"Does the variation change<br/>the decision downstream?"}
    OK["Record the spread and<br/>keep the stage as designed"]
    RD{"Can the variation be reduced<br/>without losing the task?"}
    LO["Lower the variability setting<br/>and re-measure"]
    GT["Add a check that makes the<br/>decision independent of the variation"]
    TS["Test accuracy on known cases,<br/>since stable output can be wrong"]

    V ==> D
    D -- "no" --> OK
    D -- "yes" --> RD
    RD -- "yes" --> LO ==> TS
    RD -- "no" --> GT ==> TS

    class V core
    class D,RD accent
    class OK good
    class LO,GT key
    class TS caution
```

Reducing variation does not remove the need for tests. A stage can be stable and consistently wrong.

---

## Worked Example (illustrative): The Empty Customs List

- **Situation:** a logistics firm, "Tarnfield Freight" (illustrative), runs a weekly chain that produces a list of containers for customs inspection.
- **Symptom:** the list was empty for a week in which the firm's own records showed several flagged shipments.
- **Localisation:**
  1. The run was reproduced with the saved manifests and the same settings. The empty list reproduced.
  2. The stage outputs were read in order. The intake and extraction stages returned sensible records for most containers, but the container identifiers for one supplier's manifests were the weight values.
  3. Substitution confirmed it: replacing the extraction output with the recorded good output made the classifier flag the expected containers.
- **Root cause:** the supplier had changed its manifest template, and the extraction prompt matched fields by position rather than by label.
- **Fix:** the extraction prompt matched fields by label, the output was checked against the list of identifier formats, and the failing manifest became a saved test case.
- **Lesson:** the classifier was blamed because it was the last stage that looked wrong. The first wrong output was two stages earlier.

---

## Open Questions

- **How can a trace be made useful without becoming too large to read?**
  - Full records are essential for debugging but costly to store and review. Summaries that preserve enough detail are not yet standard.
- **How should reproducibility be measured for stages with open-ended output?**
  - Field-level comparison works for structured output; for free text, agreement measures are less settled.
- **When is a fault in the model rather than in the chain?**
  - The boundary is clear for format errors and unclear for judgements, where a model change may be indistinguishable from a changed input.

---

## Summary

- Separate **where the output first went wrong** from **why** it went wrong, and answer the first question before the second.
- **Reproduce** the failure with saved inputs, measure any variation, and **read the trace in order**.
- **Substitute** recorded good outputs stage by stage to narrow the fault; change one thing at a time.
- The symptom is often several stages downstream of the fault, and the faulty stage can be correct on its own inputs.
- Common faults include **schema drift**, **field reordering**, **silent nulls**, **truncation**, **stale inputs**, **wrong settings** and **model change**.
- **Design for debuggability**: record full stage inputs and outputs, keep saved runs including past failures, and give every run an identifier.
- Fix at the source, add a test for the failure, and re-run the saved cases.

---

## Self-Check

1. Distinguish fault localisation from root-cause analysis, and say which should come first.
2. Why is the most visible stage often the wrong place to start?
3. List the seven steps of the method in order.
4. What does reproducibility measurement add before a fault is traced?
5. Describe how substitution narrows a fault, and name the condition a trusted substitute must meet.
6. Why does a result that is ambiguous after a substitution mean the substitution was too broad?
7. A stage's output changes its field order when a template changes. Which common fault is this, and what is its first check?
8. Why is "the model changed" a convenient but risky first explanation?
9. What should a trace record for every stage, and why is a final output alone insufficient?
10. A team rewrote a classifier prompt that was correct, and the fault remained. What went wrong in their method?
11. Why should a fix be tested against the original failing case and against previously passing cases?
12. Design a debugging checklist, expressed as steps for a colleague to follow, for a chain that produced a wrong total in a financial report.

### Answer Key

1. Localisation identifies the first stage whose output was wrong. Root-cause analysis explains why that stage went wrong. Localisation should come first, because the cause of a later stage's apparent fault may lie earlier.
2. The symptom appears at the end of a sequence of decisions, and the error may have entered several stages earlier. The visible stage may be reading correctly from bad input.
3. Reproduce; check reproducibility; read the trace in order; substitute if needed; examine the faulty stage; fix at the source and add a test; re-run everything that matters.
4. It shows whether the failure is a stable defect or chance variation. Chasing a cause for a variation that is inherent to the stage can waste effort, and a stage whose variation changes decisions is itself a fault.
5. Substitution replaces the inputs of stages with recorded good outputs, one at a time, and checks whether the final output becomes correct. The trusted substitute must come from a run known to be correct and must be recorded in full with its identifiers.
6. Substituting too many stages at once changes several things together, so a result cannot be attributed to a single stage. Each substitution must answer one question.
7. Schema drift or field reordering, depending on whether the consumer uses names or positions. The first check is to compare the stage's output with the schema the consumer expects, and to see whether the consumer uses position.
8. It may be true, but it is often used to avoid checking the handoffs, which change more frequently. Checking the model's behaviour first delays the fault that is more likely.
9. Each stage's full input and output, with stage version, model version, settings and the run identifier. A final output shows only the end of the chain and cannot localise where the error began.
10. They changed the stage that was visible and not the stage where the fault began. They did not localise the fault first, so the rewrite could not address it.
11. The original failure shows the fix works for the case that prompted it. Previously passing cases show it has not broken anything else. A fix that passes only the new case is untested against regression.
12. For example: confirm the reported total against the source ledger; re-run the chain on the saved input and confirm the wrong total reproduces; read each stage's recorded output in order and note the first wrong value; substitute recorded good outputs for earlier stages to confirm the fault's location; fix the faulty stage or handoff; add the case to the saved test set; re-run the whole saved set and the original report before release.

---

## Glossary

| Term | Meaning |
|---|---|
| Fault localisation | Identifying the first stage whose output was wrong. |
| Root cause | The underlying reason a stage produced a wrong output. |
| Saved run | A recorded run with its inputs, settings and outputs, kept for testing and debugging. |
| Schema drift | A change in the structure of a stage's output that a consumer no longer expects. |
| Silent null | An empty or missing value passed on as though it were a valid answer. |
| Substitution | Replacing a stage's input or output with a recorded known-good value to test the rest of the chain. |
| Trace | A record of each stage's input, output and status for one run. |
