# E.12. Building Production-Grade Prompt Pipelines

A regional energy supplier builds a chain that drafts replies to customers who dispute their bills.

In its first month the chain is judged a success in the team's own review: replies are quick, polite and mostly correct. Then three things happen within six weeks. The model provider updates the model version behind the service, and the tone of the replies shifts in a way that a sample review notices only after two hundred replies have gone out.

A developer changes an output field from "amount" to "amount_gbp" to tidy the schema, and the reply template silently stops inserting the figure.

A complaints manager asks who approved the wording of the chain's most sensitive reply, and nobody can say.

A prototype works for its author. A production pipeline works for people who did not build it, on inputs nobody planned for, over a period in which the model, the data and the rules all change. What separates the two is ownership, versioning, testing against a standing set, monitoring, controlled change, incident response and the handling of data throughout the lifecycle.

> **Definition — Production-grade pipeline:** a prompt chain that is owned, versioned, tested against a standing set, monitored in use, changed through controlled release and able to be stopped, rolled back and audited.

**Why it matters**

- A pipeline that is used by others becomes a process that they rely on, and its failures are their failures.
- Changes arrive from several directions at once: prompts, schemas, models, data sources, and the rules a business applies to outputs.
- The cost of an unmanaged failure grows with time, because it is discovered later, after more outputs have been produced.

---

## Ownership and Accountability

- Every pipeline has a **named owner** who is accountable for its outputs, its tests and its changes.
- Each stage has a **named maintainer** who understands its prompt, schema and failure cases.
- The owner decides who may approve a change, and that person is recorded in the release record.
- The people who use the outputs have a route to raise a concern, and a stated time within which the owner responds.

> **Key point:** if no one can say who approved a sensitive wording, the pipeline has no owner. Ownership is a control, not a formality.

---

## Versioning Everything That Changes Behaviour

A production pipeline is more than its prompts. Its behaviour depends on several items that must each carry a version.

- **Prompts** for each stage, with their wording and any examples.
- **Schemas** for each handoff, with a version recorded in each envelope.
- **Model identifiers** for each stage, since a model's behaviour can change behind a stable name.
- **Settings**, such as variability controls and output limits.
- **Rules and reference data**, such as the gate rules and the tables of approved values.
- **Test sets**, so that every result can be compared with the test set it was produced against.

**Figure 1.** The control points in a production pipeline, each with an owner (schematic; stage names are illustrative).

![Figure 1. The control points in a production pipeline, each with an owner](fig-E12-control-points.svg)

> **Remember:** a release is identified by the combination of all its versions. A change to any one of them is a change to the release.

---

## A Standing Test Set

- The test set is kept stable so that versions can be compared. It includes typical, edge and previously failed cases.
- New failures are added to the set, so that a fixed fault cannot return unnoticed.
- The set is stratified by category, source and difficulty, so that a result for the whole set cannot hide a failure in one part.
- The set itself is versioned, and changes to it are reviewed, because an edited test set can make a failing version look acceptable.

---

## Change Control

Changes to a production pipeline follow a fixed path, whether the change is to a prompt, a schema, a rule or a model.

**Figure 2.** The path for a prompt or model change, with rollback and a stop rule (schematic).

![Figure 2. The path for a prompt or model change, with rollback and a stop rule](fig-E12-change-control.svg)

- **Propose** the change with its reason and the expected effect.
- **Re-run** the standing set against the changed version.
- **Compare per stratum**, not only overall, and apply the stop rule if any stratum falls below its agreed limit.
- **Approve** by the named owner, and record the approval.
- **Release** with the previous version kept available for rollback.

**Figure 3.** Reviewing a model provider's update before it reaches production (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant P as Provider
    participant O as Pipeline owner
    participant T as Standing test set
    participant M as Monitoring
    participant R as Release record
    P->>O: Model version changed behind a stable name
    O->>T: Run full test set on the new version
    T-->>O: Results per stratum against the previous version
    alt All strata within limits
        O->>R: Approve and record the version
        O->>M: Enable sampling at the same rate as before
    else Any stratum outside limits
        O->>R: Keep the previous version pinned
        O->>P: Report the failing strata
    end
```

> **Watch out:** a model that carries the same name can behave differently, so a stable name does not make a stable release. Pin the version where the service allows it, and test again when it changes.

---

## Monitoring in Use

Tests before release show what a pipeline did on known inputs. Monitoring shows what it does on live inputs, which drift over time.

- **Sampling** — a fixed share of live outputs is reviewed against the source, with the sampling rule recorded.
- **Counts** — the rates of blocks, flags, retries, fallbacks and escalations are tracked per stage and per category.
- **Drift** — the distribution of inputs and outputs is compared with the baseline, so that a change in the mix of incoming work is visible.
- **Complaints and corrections** — each complaint or correction is traced back to the run and the stage that produced the error.

**Table 1.** Monitoring signals, what each detects and the response it should trigger.

| Signal | What it detects | Usual response |
|---|---|---|
| Sample error rate rising | Quality falling in live use | Review the stratum, then the stage, then consider rollback |
| Block rate rising | A gate catching more failures, often from input change | Check the inputs and the source; do not loosen the gate |
| Retry or fallback rate rising | A stage failing more often | Treat as a fault in that stage |
| Input mix shifting | New kinds of work the test set does not cover | Add cases to the standing set before judging quality |
| Complaint traced to a stage | A failure reaching a customer | Open an incident and check the stage's tests |

---

## Incident Response

An incident is a failure that reaches people outside the team, or that puts a commitment at risk. A pipeline needs a written response before it is needed.

1. **Stop** the affected stage, or switch to a fallback that is labelled as such, so that no more outputs of the same kind are produced.
2. **Contain** by identifying every output produced by the faulty version and any downstream use of it.
3. **Diagnose** using the trace, the saved inputs and the version record.
4. **Correct** the affected outputs, with the people who received them informed in an agreed way.
5. **Learn** by adding the failure to the standing test set and recording the change in the release history.

> **Remember:** an incident is not closed by fixing the prompt. It is closed when the affected outputs are corrected and the standing set would now catch the failure.

**Figure 4.** The incident path from first report to closure (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    REP["Report received:<br/>complaint, flag or sample finding"]
    TRI{"Does it reach people outside<br/>the team or a commitment?"}
    NOI["Log as a defect<br/>for the next release"]
    STOP["Stop or fall back,<br/>labelled, for the stage"]
    CON["Contain: list every output and<br/>downstream use of the version"]
    DIA["Diagnose from trace,<br/>saved inputs and version record"]
    COR["Correct outputs and inform<br/>affected people as agreed"]
    LRN["Add failure to standing set<br/>and record the release"]
    CLS{"Would the standing set now<br/>catch this failure?"}
    CLO["Incident closed"]

    REP ==> TRI
    TRI -- "no" --> NOI
    TRI -- "yes" --> STOP ==> CON ==> DIA ==> COR ==> LRN ==> CLS
    CLS -- "no" --> DIA
    CLS -- "yes" --> CLO

    class REP core
    class TRI,CLS accent
    class NOI detail
    class STOP caution
    class CON,DIA,COR,LRN key
    class CLO good
```

---

## Data Across the Lifecycle

- **Intake** — the data class of each input is checked before any stage runs, and a restricted class is not sent to a tool that is not approved for it.
- **Retention** — the inputs, outputs and traces are kept for a stated period that matches the purpose, and deleted afterwards.
- **Access** — the people who can read traces, which may contain personal data, are limited and recorded.
- **Testing** — the standing set uses data that is permitted for testing, and where real records are used, they are minimised or masked.

> **Watch out:** traces are often the most sensitive data in a pipeline, because they contain every input and every intermediate output. Their retention and access need the same care as the data they record.

**Figure 5.** How data class decides the route a record may take through a pipeline (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    IN["Incoming record"]
    DC{"Data class?"}
    PUB["Public or internal:<br/>approved tools, standard retention"]
    PER["Personal or confidential:<br/>masked where possible, approved tool only"]
    RES["Restricted:<br/>no model stage without approval"]
    TR["Trace stored with the<br/>same class as its input"]
    DEL["Deleted at the end<br/>of the retention period"]

    IN ==> DC
    DC -- "public" --> PUB
    DC -- "personal" --> PER
    DC -- "restricted" --> RES
    PUB ==> TR
    PER ==> TR
    RES -.-> TR
    TR ==> DEL

    class IN core
    class DC accent
    class PUB good
    class PER key
    class RES caution
    class TR detail
    class DEL key
```

---

## Worked Example (illustrative): The Billing Replies

- **Situation:** the energy supplier "Quayside Power" (illustrative) runs the billing-dispute chain for about 4,000 replies a month.
- **Problems that were found:**
  - the model version changed without a release record, and tone shifted in replies;
  - a schema rename removed the amount from the template, and the template did not check for a missing field;
  - the wording of the most sensitive reply had no named approver.
- **Changes:**
  1. Every stage was given a version, and the release record held the versions of prompts, schemas, model, rules and test set together.
  2. The standing set was extended with the failed cases and stratified by complaint type.
  3. A template check refused to send any reply with a missing amount, and the schema rename was made only through a change request.
  4. The sensitive reply required approval by a named complaints lead, and the approval was logged.
  5. Monitoring sampled 2 per cent of live replies each week and tracked blocks, fallbacks and complaints by stage.
- **Result (illustrative):** the next model update was pinned until the standing set had been re-run, and the failing tone was found in the test before any customer saw it.
- **Lesson:** most of the protection came from versions, ownership and a standing test set, not from a better prompt.

---

## Open Questions

- **How should a standing test set be kept current without losing its stability?**
  - New cases are needed as inputs change, but each addition changes what the test measures. Practical rules for balancing the two are not well established.
- **How far can a provider's model updates be pinned or tested?**
  - Pinning is not available everywhere, and the frequency and content of updates are often not disclosed in detail.
- **What is the right monitoring sample for rare, serious failures?**
  - A small sample will rarely catch them. Stratified sampling and incident reporting complement each other, but their balance is a judgement.

---

## Summary

- A **production pipeline** is owned, versioned, tested against a standing set, monitored in use, changed through controlled release and able to be stopped and rolled back.
- Version **every** item that changes behaviour: prompts, schemas, model identifiers, settings, rules and test sets.
- Keep a **standing test set** stratified by category, source and difficulty, and add every failure to it.
- Change through a fixed path: **propose, re-run, compare per stratum, approve, release**, with a stop rule and a rollback version.
- A **stable model name** does not guarantee stable behaviour; re-test when the provider changes the model.
- Monitor **sampled live outputs**, **counts** of blocks, retries and fallbacks, **drift** in inputs, and **complaints traced to stages**.
- An incident is closed when the affected outputs are corrected and the standing set would now catch the failure.
- Traces hold the most sensitive data in a pipeline and need the same care as the data they record.

---

## Self-Check

1. Define a production-grade pipeline and name three properties that distinguish it from a prototype.
2. Why is a named owner a control rather than a formality?
3. List the items that must carry a version, and explain why a model identifier is on the list.
4. What makes a standing test set useful, and what risk does editing it create?
5. Describe the five steps of the change path and the purpose of the stop rule.
6. Why should a change be compared per stratum rather than only overall?
7. A provider updates a model behind an unchanged name. What should the owner do, and why is the name insufficient?
8. Name four monitoring signals and the response each should trigger.
9. What are the five steps of an incident response, and when is an incident closed?
10. Why is a trace among the most sensitive data in a pipeline?
11. A developer renames a field in a schema without a change request. What controls should have caught this, and at which points?
12. Propose a release record for a pipeline, listing the fields it should contain and the approvals it needs.

### Answer Key

1. A production-grade pipeline is owned, versioned, tested against a standing set, monitored in use, changed through controlled release and able to be stopped, rolled back and audited. A prototype usually lacks named ownership, version records, a standing test set and monitoring.
2. It establishes who answers for the outputs and who may approve changes. Without a named owner, sensitive changes have no accountable approver, as in the billing example.
3. Prompts, schemas, model identifiers, settings, rules and reference data, and test sets. The model identifier matters because a model's behaviour can change behind a name that stays the same.
4. It includes typical, edge and previously failed cases, stratified so that a failure in one part is visible. Editing it can make a failing version pass, so changes to it should be reviewed.
5. Propose, re-run the standing set, compare per stratum, approve by the owner, release with a rollback version. The stop rule returns the change to its proposer if any stratum falls below its limit.
6. An overall average can hide a serious failure in one category, which may matter more than the average gain elsewhere.
7. The owner should re-run the standing set on the new version, compare per stratum and pin the previous version if any stratum is outside limits. The name is insufficient because the same name can denote different behaviour.
8. Sample error rate rising: review the stratum and stage, consider rollback. Block rate rising: check inputs and the source, without loosening the gate. Retry or fallback rate rising: treat as a fault in that stage. Input mix shifting: add cases to the standing set before judging quality.
9. Stop the affected stage or switch to a labelled fallback; contain by identifying every affected output and downstream use; diagnose from the trace and version record; correct the outputs and inform the affected people; learn by adding the failure to the standing set. It is closed when the outputs are corrected and the standing set would catch the failure.
10. It contains every input and every intermediate output, which may include personal or confidential data, so its retention and access need the same care as the source data.
11. The change control and the schema version check should have caught it: a schema change should require a change request and a release, and the consumer should check the field's presence before filling the template.
12. Release identifier; owner; the versions of prompts, schemas, model identifiers, settings, rules and test set; the test results per stratum; the date; the approver for the release and for any sensitive content; the rollback version; and any open issues with their owners.

---

## Glossary

| Term | Meaning |
|---|---|
| Control point | A place in a pipeline where a check, approval or record is required. |
| Drift | A change over time in the inputs or outputs of a pipeline compared with its baseline. |
| Release record | The record of every version, test result and approval that makes up one release. |
| Rollback | Returning to the previous version of a pipeline when a change fails. |
| Standing test set | A stable, versioned set of cases used to compare every version of a pipeline. |
| Stop rule | A rule that halts a change when any stratum falls below its agreed limit. |
| Stratum | A category, source or difficulty group within a test set or sample. |
