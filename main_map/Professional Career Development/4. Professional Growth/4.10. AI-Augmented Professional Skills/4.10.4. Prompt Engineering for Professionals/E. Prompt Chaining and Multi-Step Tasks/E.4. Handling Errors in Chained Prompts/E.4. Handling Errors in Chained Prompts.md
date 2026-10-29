# E.4. Handling Errors in Chained Prompts

An operations team runs a nightly chain that reads supplier emails, extracts delivery dates and updates a planning sheet. For three weeks the chain ran without incident. Then a supplier began sending dates as "w/c 14th, subject to dock slots", and the extraction stage returned a date that was not a date. The next stage treated the value as a null and wrote a delivery date of "unknown" into the sheet. Nobody noticed for four days, because the chain reported success on every run.

The model had not failed in any obvious way. The chain had no defined response to a stage that returned something unexpected, so it passed the problem on quietly.

Errors in a chain are not exceptional. Every stage can produce output that is malformed, empty, incomplete, refused or plausible but wrong, and the design determines whether each of these is caught, repaired, routed to a person or allowed through. The kinds of failure, and the responses a chain should have prepared before it runs, are set out below.

> **Definition — Error handling in a chain:** the rules that determine, for each detectable failure of a stage, what the chain does next: continue, repair, retry, fall back or stop.

**Why it matters**

- A chain has more places to fail than a single request, and a failure early in the chain can make every later stage look wrong or produce confident output on bad input.
- A chain that never fails visibly is not necessarily a reliable chain. It may be silently passing damage downstream.
- Errors that are caught early are cheap. Errors that reach a customer, a ledger or a published report are expensive.

---

## Kinds of Failure

The first task is to name the failures. Each kind calls for a different first response.

**Table 1.** Common kinds of stage failure, how each appears and the first response that suits it.

| Failure | How it appears | First response |
|---|---|---|
| Malformed output | Invalid JSON, a missing field or an extra commentary line | Validate and repair with the validator message |
| Empty or null result | A field is blank where the source has content | Check whether the source genuinely lacks the item; retry once if not |
| Out-of-range value | A date in the future, a negative quantity, a score outside the scale | Reject and route to review; do not coerce silently |
| Truncated output | The response stops mid-record | Retry with a smaller input; never accept a partial record as complete |
| Refusal or unhelpful reply | The model declines, or answers a different question | Log, retry once with the same input, then escalate |
| Tool or service error | A timeout, an unavailable service or a rate limit | Retry with a bounded backoff, then fall back or stop |
| Plausible but wrong content | A quotation not in the source, or a figure that does not reconcile | Check against the source or a deterministic rule; escalate if no check exists |

> **Key point:** the last row is the most dangerous, because it passes every format check. It can be caught only by a check that uses information the model did not produce.

---

## Why Errors Compound

- When stages are independent and each succeeds with the same probability, the chance that all succeed falls as the number of stages rises.
- The calculation is simple: if each stage succeeds with probability *p*, a chain of *n* stages succeeds with probability *p* to the power *n*.
- **Formula — Chain success:** P(all stages succeed) = p^n. Example: at p = 0.95 and n = 5, the value is about 0.77.

**Figure 1.** The probability that every stage succeeds, for independent stages each succeeding 95 per cent of the time (computed; illustrative).

![Figure 1. The probability that every stage succeeds, for independent stages each succeeding 95 per cent of the time](fig-E4-compounding.svg)

Three qualifications make the calculation more useful than alarming.

- **Stages are rarely independent.** A bad input can damage several stages at once, which can make failures more frequent than the simple product suggests.
- **Checks change the arithmetic.** A failed stage that is detected and repaired no longer counts against the final result in the same way.
- **The success rate is an assumption.** It must be measured on representative inputs, not guessed.

> **Watch out:** a chain of stages each rated as "very reliable" can still fail often in combination. The product of many reasonable rates is usually lower than any one of them.

---

## A Ladder of Responses

Responses should be ordered from cheapest and most reversible to most costly. A failed stage moves down the ladder only when the rung above it has not resolved the problem.

**Figure 2.** Five responses to a failed stage, in order of increasing cost (schematic).

![Figure 2. Five responses to a failed stage, in order of increasing cost](fig-E4-response-ladder.svg)

1. **Validate** — a deterministic check detects the failure. Validation is the foundation: nothing can be repaired or retried if the failure is not detected.
2. **Repair** — the stage's output and the validator's message are sent back once, asking for a corrected output. The message must be specific, such as "the date field must be an ISO date; the value 'w/c 14th' is not one."
3. **Retry** — the same input is run again, a bounded number of times. Retrying helps with intermittent faults; it does not help with a consistent misreading of the source.
4. **Fall back** — a simpler route is used, such as a rule-based extraction, a stored default or a previous valid value. The fallback must be labelled in the output, so that no one mistakes it for a fresh result.
5. **Escalate** — the chain stops, and a person receives the record, the stage, the input and the failure.

**Figure 3.** The decision path after a stage returns output.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    O["Stage returns output"]
    V{"Passes deterministic<br/>checks?"}
    P["Pass to next stage<br/>with status ok"]
    R{"Repair attempts<br/>used up?"}
    RP["Repair once with<br/>validator message"]
    RV{"Repaired output<br/>passes checks?"}
    RT{"Retries used up?"}
    RY["Retry same input<br/>within limit"]
    FB{"Safe fallback<br/>defined?"}
    FP["Use fallback and<br/>label it in output"]
    ES["Stop, escalate<br/>record and failure"]

    O ==> V
    V -- "yes" --> P
    V -- "no" --> R
    R -- "no" --> RP ==> RV
    RV -- "yes" --> P
    RV -- "no" --> RT
    R -- "yes" --> RT
    RT -- "no" --> RY -.-> O
    RT -- "yes" --> FB
    FB -- "yes" --> FP
    FB -- "no" --> ES

    class O key
    class V,R,RV,RT,FB accent
    class RP,RY detail
    class P good
    class FP caution
    class ES core
```

> **Remember:** a fallback is a decision about what the output means. A default value that looks like a real result is a silent error.

---

## Repair Without a Fresh Opinion

- A repair request that only says "try again" invites the model to reproduce the same error with different words.
- A repair request that gives the exact failure gives the model new information to act on.

**Study card — Huang and colleagues (2024), "Large Language Models Cannot Self-Correct Reasoning Yet" (ICLR 2024)**

- **Design:** models were asked to revise their own reasoning without external feedback, such as a correct answer or a tool result.
- **Finding:** intrinsic self-correction did not reliably improve reasoning on the tasks studied, and performance sometimes declined after revision.
- **Significance for chains:** the study examined revision without outside information. A repair step that receives a concrete validator message is a different situation, and the study does not test it. It is therefore a reason to supply an external signal when repairing, not evidence that repair always works.

**Figure 4.** A repair attempt with an external validator message (schematic sequence).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant C as Chain controller
    participant M as Model stage
    participant V as Validator
    C->>M: Extraction prompt and source text
    M-->>C: Output with invalid date field
    C->>V: Check output against schema
    V-->>C: Fail: date not ISO format, value w/c 14th
    C->>M: Repair request with original output and validator message
    M-->>C: Corrected output
    C->>V: Check again
    V-->>C: Pass
    C->>C: Record repair in log with both versions
```

> **Watch out:** a repair that passes the check may still be wrong. The validator confirms form. The content may need a source check as well.

---

## Stop Rules and Partial Results

- A **stop rule** is a condition under which the chain halts whatever the outputs are. It is set in advance, not decided at run time.
- A **partial result** is a record in which some fields are valid and others failed. Partial results must not be passed on as complete.
- The chain should record the state of every run, so that a stopped run can be resumed without repeating earlier, successful stages.

**Figure 5.** States of one stage during a run, from first attempt to release or escalation.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
stateDiagram-v2
    [*] --> Running
    Running --> Passed: checks pass
    Running --> Failed: checks fail
    Failed --> Repairing: repair allowed
    Repairing --> Passed: repaired output passes
    Repairing --> Failed: repaired output fails
    Failed --> Partial: some fields valid
    Failed --> Escalated: no safe route
    Partial --> Escalated: required field missing
    Partial --> Passed: optional fields only
    Passed --> [*]
    Escalated --> [*]
```

---

## Worked Example (illustrative): The Delivery-Date Chain

- **Situation:** the planning chain from the opening example extracts delivery dates from supplier emails.
- **What went wrong:** the extraction returned "w/c 14th, subject to dock slots", and the date stage coerced the value to null. The write stage then recorded "unknown" as the delivery date. The run was marked successful.
- **Redesigned responses:**
  1. **Validation:** the date field must match a date format or a flagged "partial" value; anything else fails.
  2. **Repair:** once, with the validator message, asking the model to return a partial date with its wording quoted.
  3. **Partial status:** "week commencing 14th" is stored as a partial date with the quotation, not as a full date.
  4. **Escalation:** any run containing a partial date that affects a dock booking is routed to a planner.
  5. **Reporting:** a run with any fallback or partial value is reported as "completed with flags", not "success".
- **Result (illustrative):** the planning sheet no longer contained unknown dates without a flag, and planners saw the supplier wording where a date was uncertain.
- **Lesson:** the chain's error handling was the defect. The model's output was a symptom the design should have anticipated.

---

## Recording Failures

- **Log every failure with its context:** the stage, the input identifier, the output as returned, the check that failed and the message it produced.
- **Log every response taken:** a repair, a retry, a fallback or an escalation, with the outcome of each.
- **Keep the raw output.** A normalised value often hides the original wording that explains the failure.
- **Count failures by kind and by stage over time.** A rising count for one stage is usually the first sign that its inputs have changed, such as a supplier altering its email format.
- **Review the log on a schedule,** not only after an incident. Silent repair can hide a degrading stage for months if nobody looks at the counts.

> **In practice:** a dashboard that shows only successful runs is a dashboard that cannot reveal a failing chain.

---

## Open Questions

- **Which errors can be detected reliably by deterministic checks?**
  - Format and range errors are easy to catch. Plausible but wrong content is much harder, and checks for it are often expensive or incomplete.
- **How many repair attempts are worthwhile?**
  - A single repair often helps, but evidence on the value of later attempts across tasks is thin.
- **How should partial results be reported to users of the output?**
  - Flags are only useful if readers understand them. The best wording and layout for uncertain results is not well studied.

---

## Summary

- A chain has many failure points. Name each kind of failure before designing a response.
- The most dangerous failures are **plausible but wrong** outputs, which pass format checks.
- Independent stages compound: at a per-stage success rate of 95 per cent, five stages succeed together about 77 per cent of the time (illustrative).
- Respond in a **ladder**: validate, repair once with the validator message, retry within limits, fall back with a label, then escalate.
- A **repair** needs an external signal; revision without one does not reliably help.
- Use **stop rules** set in advance, and never pass a **partial result** on as complete.
- Record each run's state so that a stopped chain can be resumed.

---

## Self-Check

1. List four kinds of stage failure and give a first response to each.
2. Why is a plausible but wrong quotation the most dangerous failure in a chain?
3. Using the formula, what is the chance that four independent stages each succeeding 90 per cent of the time all succeed?
4. Why is the compounding calculation only an approximation for real chains?
5. Explain why retries help with some failures but not with a consistent misreading.
6. What makes a fallback safe, and what makes it dangerous?
7. What did Huang and colleagues study, and why does it not fully answer whether a repair step works?
8. Give an example of a repair message that is specific enough to help, and one that is too vague.
9. What is the difference between a stop rule and an escalation?
10. A run returns five valid fields and one invalid field. Which states in the state diagram does it pass through, and what should happen next?
11. Why should a run containing a fallback be reported differently from a clean run?
12. Design the error responses for a chain that classifies incoming customer messages into five categories and sends urgent ones to a person.

### Answer Key

1. Malformed output: validate and repair with the message. Empty value: check the source and retry once. Out-of-range value: reject and route to review. Truncated output: retry with a smaller input and never accept it as complete. Tool error: retry with bounded backoff, then fall back or stop.
2. It passes every format check and looks like a legitimate result, so nothing flags it unless a check uses the source or an independent rule.
3. 0.9 to the power 4 is about 0.66, or roughly two chances in three that all four succeed, under the independence assumption.
4. Stages are often correlated, since one bad input can disrupt several. Success rates are also assumptions that must be measured. Checks and repairs change the arithmetic.
5. Retries help when the fault is intermittent, such as a timeout or an unusual sampling outcome. A consistent misreading of the source tends to recur on each retry because the same input produces the same reading.
6. A fallback is safe when its output is labelled, when its scope is known, and when a person can see that it was used. It is dangerous when it looks like a real result, such as a default date that appears as a confirmed date.
7. It studied revising reasoning without external feedback and found that this did not reliably improve results. It does not test a repair step that receives a concrete validator message, so it cannot show whether such repairs work.
8. Specific: "The date must be an ISO date; the value 'w/c 14th' is not one; return a partial date with the quoted wording." Vague: "Please fix the output."
9. A stop rule is a condition set in advance that halts the chain whatever the outputs. Escalation is the act of passing a halted or unresolved case to a person.
10. The run passes through Running, then Failed, then Partial, because some fields are valid. If the invalid field is required, it moves to Escalated; if optional, it may be Passed. Which applies depends on the design, and the run must not be reported as a clean pass.
11. A run with a fallback or partial value contains information that a reader must know about. Reporting it as a clean success hides the uncertainty.
12. Validation: each output must match one of the five categories or an explicit "unclear" value. Repair once if the category is invalid. Route "unclear" and any message flagged as urgent by a rule or a keyword check to a person. Fallback: a default queue that a person reviews. Escalation: messages that fail repeatedly go to a person with the original text and the failure recorded.

---

## Glossary

| Term | Meaning |
|---|---|
| Escalation | Passing a halted or unresolved case, with its record, to a person. |
| Fallback | A simpler or stored alternative used when a stage cannot produce a valid output, labelled as such. |
| Partial result | A record in which some required or optional fields are valid and others failed. |
| Repair | A single corrective request that sends a failed output back with the specific validator message. |
| Retry | Running the same input again within a fixed limit. |
| Stop rule | A condition, set in advance, under which a chain halts. |
| Validator message | The specific description of why an output failed a check, used in repair. |
