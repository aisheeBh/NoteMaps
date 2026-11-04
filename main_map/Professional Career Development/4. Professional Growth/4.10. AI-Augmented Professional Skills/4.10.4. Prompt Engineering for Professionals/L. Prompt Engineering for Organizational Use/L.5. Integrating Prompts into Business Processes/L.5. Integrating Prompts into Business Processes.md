# L.5. Integrating Prompts into Business Processes

Consider a benefits administrator (illustrative) who uses a prompt to draft a letter from a claim record. The prompt is tested carefully, and the letters read well. Then the records system changes its date format, the prompt quietly reads a day and a month the wrong way round, and a letter is sent quoting a payment date that was never agreed. No one noticed because the letter looked professional, and the test set had never contained the new format.

> **Definition — Prompt step:** a prompt used as a defined stage in a business process, with declared inputs, declared outputs, checks on both, and a stated response when it fails.

**Why it matters**

- Once a prompt feeds another system or a person's decision, it becomes a dependency. Others rely on its output without knowing how it was made.
- A prompt that works in isolation can still fail inside a process, where the inputs are messy, the outputs must be exact and the timing matters.
- Failures inside processes are often silent. A fluent wrong answer passes through a process more easily than an obvious error.
- Organisations remain responsible for what their processes send out, whatever produced it. A tribunal found an airline liable for wrong information its website chatbot gave a customer (*Moffatt v. Air Canada*, 2024 BCCRT 149), and the same principle applies to a prompt step in any process.

> **Key point:** a prompt inside a process is judged by what the process does with its output, not by how good the output looks on its own.

---

## Defining the Contract on Both Sides

### The input contract

- **Fields:** which data the prompt receives, by name, meaning and source system.
- **Formats:** dates, codes, currencies and identifiers, with the exact format expected.
- **Allowed values:** the categories or ranges that are valid.
- **Missing data:** what the step does when a required field is empty, unclear or contradictory. The default should be to stop and report, not to fill the gap.
- **Data class:** whether the input is public, internal, personal or restricted, which decides where the step may run.

### The output contract

- **Fields:** the fields that must always appear, and their types.
- **Meaning:** what each field asserts, and what the downstream step will do with it.
- **Permitted content:** what the output may and may not include, such as a recommendation the process does not allow the step to make.
- **Ownership:** who owns the output and who must be told before it changes.

> **Definition — Input contract and output contract:** written statements of what a process step will accept and what it promises to return, shared by the teams that build and use it.

**Figure 1.** A prompt step sits between a process's upstream and downstream records.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    UP["Upstream record<br/>input contract checked"]
    IC{"Required fields<br/>present and valid?"}
    PS["Prompt step<br/>versioned and tested"]
    OC{"Output contract<br/>satisfied?"}
    HR["Human review point<br/>sees output and source"]
    DS["Downstream use<br/>only after the gates"]
    ST["Stop and report<br/>no output generated"]
    FB["Response to failure<br/>defined in advance"]

    UP ==> IC
    IC -- "yes" --> PS
    IC -- "no" --> ST
    PS ==> OC
    OC -- "yes" --> HR
    OC -- "no" --> FB
    HR ==> DS
    ST -.-> FB

    class UP detail
    class IC,OC key
    class PS core
    class HR accent
    class DS good
    class ST,FB caution
```

**Figure 2.** A prompt step with an input contract and an output contract, each owned by a named team.

![Figure 2. A prompt step with an input contract and an output contract, each owned by a named team](fig-L5-step-contract.svg)

---

## Validation Gates

### What a gate checks

- A **gate** is a check that output must pass before the process may use it.
- Structural checks are the most reliable and the cheapest: the output parses, the required fields are present, the values are in the allowed set and the length limit is respected.
- Source checks ask whether each asserted fact or clause can be found in the input record. These can be automated for simple cases, such as checking that a clause number cited exists in the policy text supplied.
- Content checks, such as whether an explanation is correct or a recommendation is appropriate, are harder to automate and usually need a person.

> **Watch out:** a validator that checks the form of an output is not a check of its truth. A letter can pass every structural test and still state a wrong date.

### The limits of a human gate

- A human review point is only as strong as its reviewer's ability to see the source. A reviewer who sees only the generated text can check its tone but not its facts.
- Reviewers who approve most outputs without reading the source are a common failure. Review becomes a formality, and the gate passes almost everything.
- In a widely reported case, lawyers filed a brief containing case citations that an AI tool had invented, and the court in *Mata v. Avianca, Inc.* (S.D.N.Y., 22 June 2023) found subjective bad faith under Rule 11 and imposed sanctions. The filing had passed through a human step that did not check the citations against their sources.

> **Key point:** design the review so that the reviewer sees the source material beside the output and records what was checked.

### Where to place gates

- Place a gate wherever a wrong output would cause a cost that is hard to reverse: a letter that leaves the company, a value written to a record, a decision that affects a person.
- Place automated gates at every step, because they are cheap, and human gates only where the stakes and the difficulty of checking justify the reviewer's time.

**Figure 3.** The messages exchanged when a prompt step runs inside a claims process.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant U as Claims record system
    participant V as Input and output checks
    participant P as Prompt step
    participant M as Model service
    participant R as Human reviewer
    participant D as Letter dispatch
    U->>V: Send claim record
    V->>V: Check required fields and formats
    V->>P: Pass valid record
    P->>M: Send versioned prompt with record
    M->>P: Return draft output
    P->>V: Submit draft for output checks
    V->>R: Show draft beside source clauses
    R->>V: Approve, edit or reject with reason
    V->>D: Release approved letter only
```

---

## Failure and Fallback

### Kinds of failure

- **Malformed output:** the response does not match the required structure.
- **Missing or invalid input:** a required field is empty or in the wrong format.
- **Unsupported content:** the output asserts something the source does not contain.
- **Service failure:** the model does not respond in time, or returns an error.
- **Out-of-scope request:** the input is a kind of case the step was not designed to handle.

**Table 1.** Each kind of failure needs its own response, decided before release.

| Failure | Response that is usually safe | Response that is usually unsafe |
|---|---|---|
| Malformed output | Retry once, then stop and queue for a person | Repair the structure silently and pass it on |
| Missing input | Return the record to its source for correction | Fill the gap with a plausible value |
| Unsupported content | Route to mandatory review with the source attached | Release because the output reads well |
| Service failure | Fall back to the manual process and log the event | Hold the work open with no owner |
| Out-of-scope request | Route to a person with the reason recorded | Force the step to answer |

### Choosing responses

- The response should be the cheapest safe action. Halting is usually safer than guessing, but halting too often makes the step useless and encourages people to bypass it.
- Each response needs an owner, a time limit and a record. A failure that is logged but never read is still a failure.
- Fallback processes must actually work. A manual route that has been unused for a year may not be ready when the step fails.

**Figure 4.** Each failure type paired with a response, with the logging that goes with it.

![Figure 4. Each failure type paired with a response, with the logging that goes with it](fig-L5-failure-responses.svg)

> **Watch out:** a process that always produces an output will always appear to work. A step that can stop is more trustworthy, provided the stop is handled properly.

---

## Coupling Prompt Changes to Downstream Systems

### Why a prompt change is a system change

- A prompt that changes its output format can break a parser, a report or a letter template that depends on it.
- A small change in wording can change which clauses are cited, which changes what the downstream reviewer sees.
- A new model version can change output even when the prompt text is unchanged. The process must treat that as a change to be tested.

### Managing the coupling

- Keep an inventory of every consumer of a prompt's output, with its owner and contact.
- Version the output contract separately from the prompt text, and mark a change as breaking or non-breaking before release.
- Test a candidate change against a fixed set of records that includes the consumers' edge cases, not only the prompt team's examples.
- Notify consumers before a breaking change, and keep the previous version available for a stated period.

**Figure 5.** The path a change must follow before it reaches a live process.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    CR["Change request<br/>prompt text or model version"]
    CL{"Does the output<br/>contract change?"}
    BK["Breaking change<br/>consumers notified in advance"]
    NB["Non-breaking change<br/>recorded in the version log"]
    TS["Test on fixed set<br/>including consumer edge cases"]
    CC{"Consumers confirm<br/>compatibility?"}
    RL["Release new version<br/>old version kept for a period"]
    MN["Monitor live outputs<br/>and failure rates"]
    RB["Roll back or hold<br/>with a recorded reason"]

    CR ==> CL
    CL -- "yes" --> BK
    CL -- "no" --> NB
    BK ==> TS
    NB ==> TS
    TS ==> CC
    CC -- "yes" --> RL
    CC -- "no" --> RB
    RL ==> MN
    MN -.-> CR

    class CR detail
    class CL,CC key
    class BK,NB accent
    class TS key
    class RL good
    class MN core
    class RB caution
```

---

## Monitoring After Release

### What to watch

- **Validation failures:** the rate at which output fails the structural or source checks.
- **Review overrides:** how often reviewers change or reject output, and why.
- **Input drift:** new formats, new categories or new kinds of case in the records the step receives.
- **Downstream reports:** complaints, corrections and reversals traced back to the step.
- **Version events:** every change in prompt text, model version or upstream system.

### Making monitoring work

- Set an alert threshold for each measure, and decide in advance who responds and how quickly.
- Sample released outputs as well as counting failures, because the failures that matter are the ones the gates did not catch.
- Compare the monitored measures with the events log. A rise that starts on the same day as an upstream change points to the upstream change first.

**Figure 6.** A monitored failure measure with an alert threshold, marked against two events on the timeline.

![Figure 6. A monitored failure measure with an alert threshold, marked against two events on the timeline](fig-L5-monitoring.svg)

> **Remember:** a monitoring plan without an owner and a response time records problems without solving them.

---

## Case Study (illustrative): Ledgerline Benefits Services

- **Situation:** Ledgerline Benefits Services (illustrative), a pension and benefits administrator, introduced a prompt step that drafts an explanatory letter from each claim record. A reviewer approves each letter before dispatch.
- **Problem:**
  - Letters were sent with a payment date that the records system had not confirmed.
  - The reviewers approved letters quickly and rarely opened the source record, which was in a separate system.
  - Nobody had defined what the step should do when a field was empty.
- **Diagnosis:**
  - The input contract did not exist. The step accepted any record, so a date in an unexpected format was read without complaint.
  - The output contract was a loose paragraph, so no check could confirm that the payment date appeared in the source.
  - The review point showed the letter but not the source, so the reviewer could not verify the date.
- **Actions:**
  1. Wrote an input contract for each field the step used, with the date format and the response to a missing field.
  2. Added a structural gate that required the payment date to match a field in the source record exactly, and stopped any letter that did not match.
  3. Changed the review screen to show the source record beside the draft, and asked reviewers to record the field they had checked.
  4. Defined the failure responses in a table, with an owner and a time limit for each.
  5. Added the records system's date format to the fixed test set, and required a test run whenever either side changed.
- **Result (illustrative figures):** no letter was dispatched with an unconfirmed payment date in the following quarter. About one letter in fifteen was held by the new gate for a person to check, most of them because of a missing field rather than a wrong one.
- **Side effects / caveats:** the held letters added work for the team, and the source-to-draft match could not catch an error in the source record itself.
- **Lesson:** most of the protection came from the contract and the failure responses, not from better wording.

---

## Open Questions

- **Can a validator judge content, or only form and source matching?**
  - Source matching works where the facts are explicit, such as dates and clause numbers. Judging whether an explanation is correct remains hard to automate.
- **How much human review is enough?**
  - Reviewers who approve most output without reading the source defeat the gate. The workload that keeps review real is not well understood.
- **Who is accountable when every gate passes and the output is still wrong?**
  - The organisation remains responsible for what it sends, but how responsibility is shared between the process owner, the prompt owner and the system supplier is still unsettled.
- **How should a prompt step be tested against changes in the systems around it?**
  - Fixed test sets capture known formats. Changes that no one anticipated are found only in monitoring, and how to test for them in advance is an open problem.

---

## Summary

- A **prompt step** is a stage in a process with declared inputs, outputs and failure behaviour.
- The **input contract** names fields, formats, allowed values and the response to missing data; the **output contract** names what the step always returns.
- **Validation gates** check form and source before use; a passed check of form is not a check of truth.
- **Human review** is only meaningful when the reviewer sees the source beside the output and records what was checked.
- Every kind of failure needs a **response** chosen in advance, with an owner, a time limit and a log.
- A change to a prompt or model version is a change to the process, so it must be tested against consumers' edge cases before release.
- **Monitoring** after release tracks validation failures, reviewer overrides, input drift and downstream reports, with alert thresholds and owners.
- Organisations remain responsible for what their processes send out, and *Moffatt v. Air Canada* (2024) illustrates the principle for automated information.

---

## Self-Check

1. Define a prompt step and explain why a prompt inside a process should be judged by the process's use of its output.
2. What should an input contract say about a missing required field, and why should the default be to stop?
3. Distinguish a structural check from a source check, and give an example of each.
4. Why is a validator that checks form not a check of truth? Give an example of an output that would pass the form check and still be wrong.
5. A reviewer approves 99 letters in a row without opening the source record. What has gone wrong, and how should the review point be redesigned?
6. In *Mata v. Avianca, Inc.*, what failure in the process allowed invented citations to reach the court, and what kind of check would have caught them?
7. Why might halting be a safer response to a failure than producing an output, and what can go wrong if halting is used too often?
8. Choose one failure type from Table 1 and write an owner, a time limit and a log entry for it.
9. A model version changes while the prompt text stays the same. Why does this count as a change, and what should happen before release?
10. Explain the difference between a breaking and a non-breaking change to an output contract, with one example of each.
11. Which three measures would you monitor first for a prompt step in a claims process, and why?
12. An alert threshold is crossed on the same week as an upstream system update. What should the team check first, and why?
13. In the Ledgerline case, what did the input contract add that better wording could not supply?

### Answer Key

1. A prompt step is a defined stage in a process with declared inputs, outputs, checks and failure behaviour. The process, not the prompt, decides what happens to a wrong output, so its risk must be judged by what the process does with it.
2. It should name the required fields and state that a missing or invalid field stops the step and returns the record for correction. Filling a gap with a plausible value creates an output that looks complete and is not supported by the record.
3. A structural check tests form, for example that the output parses and a required field is present. A source check tests whether an asserted fact, such as a clause number or a date, appears in the input record.
4. An output can have the right fields, valid dates and a correct length while stating a payment date that does not appear in the source. The form check passes; the content is wrong.
5. The review has become a formality, so the gate passes almost everything. The point should show the source beside the draft, require the reviewer to record the field checked, and sample reviewed letters for audit.
6. Lawyers filed the brief after using an AI tool to generate citations, and no step checked the citations against their sources before filing. A source check, confirming each cited case exists and says what the brief claims, would have caught them.
7. A halted step does not send a wrong output, which is the cheapest safe action. But if it halts too often, the step becomes unusable and people route work around it, so halts must be reviewed and their causes addressed.
8. An example: a missing input leads to return to source, owned by the records team, with a two-day limit and a log entry naming the record and field. The answer should include an owner, a time limit and a log.
9. The model's behaviour can change without any change to the prompt text, so the output contract and the monitored outputs can change too. The new version should be tested on the fixed set, including consumers' edge cases, and consumers should confirm compatibility before release.
10. A breaking change alters what consumers rely on, such as removing a field or changing its type; a non-breaking change, such as adding an optional field, does not. Breaking changes need advance notice and a period when the old version remains available.
11. Validation failures, because they show structural and source problems; reviewer overrides, because they show where the output is unreliable; and input drift, because new formats often cause the first failures. Downstream reports are also important, but they arrive later.
12. Check the upstream change first, because a change in the input format can raise failures without any change to the prompt. The events log is the way to make that connection quickly.
13. The contract defined what the step accepted, what it did with missing data and what it promised to return. Better wording cannot tell the step what to do when a date is absent or in an unexpected format, and cannot stop it from releasing an unconfirmed value.

---

## Glossary

| Term | Meaning |
|---|---|
| Alert threshold | A value of a monitored measure at which a named owner must respond. |
| Breaking change | A change to an output contract that alters what consumers rely on. |
| Downstream consumer | A system or person that uses the output of a prompt step. |
| Input contract | A written statement of the fields, formats and handling of missing data that a step accepts. |
| Output contract | A written statement of the fields and content a step always returns. |
| Prompt step | A prompt used as a defined stage in a business process, with declared inputs, outputs and failure behaviour. |
| Review point | A human checkpoint at which output is examined before it is used. |
| Source check | A test of whether an asserted fact in an output can be found in its input record. |
| Structural check | A test of form, such as parsing, required fields and allowed values. |
| Validation gate | A check that output must pass before a process may use it. |
