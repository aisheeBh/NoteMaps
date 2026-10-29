# D.10. Context Refresh Strategies in Long Tasks

A consultancy (illustrative) runs a six-week analysis of a client's supplier base. The working conversation with its assistant starts well: the brief is clear, the data definitions are agreed, and the first findings are sound. By week four the assistant is producing elegant summaries that quietly disagree with the definitions agreed in week one. It counts a supplier twice when the subsidiary and parent appear in the same list, and it describes a currency conversion that the team had rejected. Nobody changed the instructions.

The conversation had simply grown to hold every intermediate draft, every rejected idea and every correction, and the early decisions had become one voice among many. The team's remedy was not a better prompt. It was a planned refresh: a fresh working session, started from a short, verified statement of the agreed state.

> **Definition — Context refresh:** a deliberate reset of the working context in a long task, in which the model receives a current, verified statement of the goal, decisions and open items, and continues without the accumulated history of the earlier work.

**Why it matters**

- Long tasks accumulate material faster than they resolve it. Drafts, rejected options and corrections stay in the window and compete with the decisions that should govern.
- Quality tends to decline gradually rather than abruptly. Errors look like the model's ordinary output, so the decline is hard to notice without a deliberate check.
- A refresh is a design choice with a cost: the new window must be given everything it needs, and anything left out is lost.
- The question is therefore not whether to refresh, but when, and what the refresh must carry.

---

## Why Long Tasks Drift

Drift is the gradual movement of a task away from its agreed state. Several mechanisms contribute.

- **Dilution** — the agreed decisions occupy a shrinking share of a growing window, as the discussion above them grows.
- **Competing voices** — rejected options and superseded drafts remain present, and a later reply may draw on them as though they were live.
- **Compounding** — each reply builds on the previous one. A small error or a loose phrasing in one step becomes the premise of the next.
- **Position** — the agreed definitions may sit near the start of a very long window, where they are less likely to be used reliably, as studies of long inputs suggest.

> **Key point:** drift is a property of accumulated context, not of any single message. A message that was correct when written can become misleading when it is read alongside a long history it no longer matches.

**Figure 1.** Schematic accuracy against the agreed state across a long task, with refresh points that reset the drift. Schematic; not measured.

![Figure 1. Schematic accuracy against the agreed state across a long task, with refresh points that reset the drift](fig-D10-drift-and-refresh.svg)

---

## When to Refresh

Refresh is triggered by evidence, not by a fixed schedule alone. A schedule is a useful default, but the signs below show that a task has drifted.

- **Contradiction** — a reply conflicts with a decision recorded earlier.
- **Re-litigation** — the model reopens a question the team has closed.
- **Vocabulary drift** — terms are used in a way that differs from the agreed definitions.
- **Length of history** — the working window holds a large share of superseded material.
- **Scope creep** — the replies move away from the original goal, or cover questions nobody asked.
- **Passage of time** — the task has spanned a change in data, policy or the client's situation.

**Figure 2.** A decision flow for whether a long task needs a refresh, and what happens when it does. Schematic.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    T["Checkpoint in the task"]
    C{"Any contradiction, reopened<br/>question or vocabulary drift?"}
    S{"Is the working history<br/>mostly superseded material?"}
    G{"Has the underlying data<br/>or policy changed?"}
    K["Continue, and recheck<br/>at the next checkpoint"]
    R["Plan a refresh:<br/>write the handoff statement"]
    V["Verify the statement<br/>with the decision owner"]
    N["Start a new session<br/>from the verified statement"]

    T ==> C
    C -- "no" --> S
    C -- "yes" --> R
    S -- "no" --> G
    S -- "yes" --> R
    G -- "yes" --> R
    G -- "no" --> K
    R ==> V ==> N

    class T core
    class C,S,G key
    class K good
    class R accent
    class V key
    class N good
```

> **Watch out:** a refresh that starts from the model's own summary of the conversation carries the drift with it. The handoff statement must be checked against decisions and sources, by a person who owns them.

---

## The Handoff Statement

A refresh is only as good as the statement that starts the new session. A good handoff is short, verified and complete enough to continue without the old window.

**Figure 3.** The parts of a handoff statement, with the source of each element. Schematic layout.

![Figure 3. The parts of a handoff statement, with the source of each element](fig-D10-handoff-anatomy.svg)

### What the statement must include

- **Goal** — the question the task answers and what a finished result looks like.
- **Agreed definitions** — terms, units and rules that everyone applies, with their source.
- **Decisions** — what was chosen, when, by whom, and under what condition.
- **Rejected options** — what was considered and dropped, with the reason, so that it is not reopened by accident.
- **Current state** — the data, drafts or results that now stand, with their versions.
- **Open items** — the questions still unresolved, and who owns each.
- **Sources** — the documents, datasets and records that the statement relies on.

> **Remember:** the statement is written for a reader who has none of the earlier conversation. Anything it omits is, for the new session, something that never happened.

### Writing it

1. Draft the statement from the decision log, the source documents and the latest approved outputs, not from the conversation.
2. Remove everything that is a draft, a suggestion or a passing remark.
3. Have the owner of each decision confirm it.
4. Place the statement at the start of the new session, and label it as the authoritative state.

---

## The Refresh Procedure

**Figure 4.** The sequence of a refresh between two working sessions, with the verification step before the new session begins. Schematic.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant O as Decision owner
    participant T as Team
    participant OLD as Old session
    participant NEW as New session
    T->>OLD: Reach a checkpoint and note drift
    T->>T: Draft handoff from the decision log and sources
    T->>O: Ask for confirmation of decisions and open items
    O-->>T: Corrections or approval
    T->>NEW: Start with the verified handoff, labelled authoritative
    NEW-->>T: Restate goal and definitions before working
    T->>NEW: Continue the task
    Note over OLD,NEW: The old session is archived, not reused
```

Three details make the procedure work.

- **Archive, do not reuse.** The old session is kept for audit and reference but not continued, so that its drift does not return.
- **Restate first.** The new session begins by restating the goal and definitions in its own words. Disagreement is caught at the start, when it is cheapest to fix.
- **Check the first outputs.** The first few replies after a refresh are reviewed against the handoff, because a fault in the statement shows up there first.

> **In practice:** a refresh costs time, and teams are tempted to skip it. The cost is usually smaller than the cost of a finished deliverable that quietly contradicts its own definitions.

---

## Checkpoints Within a Task

Refresh works best when a task has regular checkpoints, at which the state is recorded while it is still fresh.

- **Checkpoint content** — the decisions taken since the last checkpoint, the open items, and any change to the sources.
- **Checkpoint frequency** — set by the pace of the task and the cost of error. A task that changes daily needs more frequent checkpoints than one that changes monthly.
- **Checkpoint owner** — one named person, so that the record does not depend on everyone remembering.

**Figure 5.** A checkpoint loop, in which each checkpoint updates the decision record that a future refresh will draw on. Schematic.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    W["Work since the last<br/>checkpoint"]
    CP["Checkpoint: record decisions,<br/>open items and source changes"]
    LOG[("Decision record")]
    CHK{"Does the record still<br/>match the sources?"}
    NEXT["Next stretch of work"]
    REF["Refresh when the<br/>triggers apply"]

    W ==> CP ==> LOG
    LOG ==> CHK
    CHK -- "yes" --> NEXT
    CHK -- "no" --> REF
    NEXT -.-> W
    REF -.-> W

    class W key
    class CP core
    class LOG accent
    class CHK key
    class NEXT good
    class REF good
```

---

## Refresh in Autonomous and Tool-Using Work

When a system works on a task through many tool calls, the working context fills with tool outputs, intermediate results and logs. Refresh is then more frequent, and it needs a clear distinction between what is state and what is evidence.

- **State** — decisions, definitions and the current result; it belongs in the handoff.
- **Evidence** — tool outputs and logs; it should be stored and referenced, not replayed in full.
- **Failures** — failed steps, with their causes, so that the new session does not repeat them.

> **Watch out:** a new session that receives only the final result, with no record of failed steps, will often repeat the failures. Include the failures in the handoff, briefly.

---

## Worked Example (illustrative): The Supplier Analysis

1. **Situation:** the six-week analysis described at the start (illustrative).
2. **Trigger:** in week four, the assistant counted a supplier twice and reopened a rejected currency conversion.
3. **Check:** the team confirmed the contradiction against the decision log.
4. **Handoff:**
   - Goal: a consolidated supplier count at parent level, for the agreed period.
   - Definitions: a supplier is a legal entity grouped under its parent; amounts in the reporting currency.
   - Decisions: parent grouping confirmed in week one; currency conversion rejected in week three because of the timing rule.
   - Rejected options: conversion at the spot rate, with reason.
   - Current state: the grouped table, version 4, owned by the analyst.
   - Open items: treatment of two suppliers acquired mid-period, owned by the client's finance lead.
   - Sources: the supplier master extract, its date, and the decision log.
5. **Verification:** the finance lead and the analyst confirmed the statement before the new session began.
6. **Result:** the first replies in the new session matched the definitions, and the two open items were resolved within the session.

> **Watch out:** the handoff listed the rejected currency option, with the reason. Without it, a new session could have proposed the same conversion again, as a fresh suggestion.

---

## Case Study (illustrative): A Standing Refresh Policy

- **Situation:** an engineering organisation (illustrative) used a long-running assistant to draft design documents for a platform migration, over five months.
- **Problem:** design documents drifted from the agreed architecture decisions; reviewers found contradictory terms in three sections of one document.
- **Diagnosis:**
  - no checkpoint recorded decisions as they were made;
  - drafts accumulated in the same working session, and the assistant reused an early, rejected naming scheme;
  - no one owned the decision record.
- **Actions:**
  1. Named a decision owner for the architecture record, and required each decision to be logged with a date.
  2. Introduced a weekly checkpoint and a refresh at each major milestone.
  3. Standardised the handoff template: goal, terms, decisions, rejected options, current state, open items, sources.
  4. Archived working sessions at each refresh, and reviewed the first outputs of each new session against the record.
- **Result:** reviewers found no contradictory terms in the next two documents (illustrative review of two documents); the rejected naming scheme did not reappear.
- **Side effects and caveats:**
  - weekly checkpoints took time from engineers, who questioned their value until the first contradiction was avoided;
  - the decision record needed pruning, so that it stayed usable.
- **Lesson:** long tasks need a record that outlives the conversation. The refresh is only as good as the record it draws on.

---

## Open Questions

- **How often should a long task be refreshed, and can the right frequency be predicted?**
  - Triggers are plausible, but there is little systematic measurement of drift in professional work.
- **Can a model detect its own drift reliably?**
  - Models can be asked to check consistency, but their checks share the blind spots of the answers they are checking.
- **What should be kept when a handoff must be short?**
  - Teams make trade-offs between completeness and brevity; no general rule has been established.

---

## Summary

- **Context refresh** resets the working context of a long task, starting a new session from a verified statement of the state.
- Long tasks **drift** through dilution, competing voices, compounding errors and position effects.
- Refresh should be triggered by evidence, such as **contradiction, re-litigation, vocabulary drift, superseded history or changed sources**, as well as by schedule.
- A good **handoff statement** states the goal, agreed definitions, decisions, rejected options, current state, open items and sources, and is verified by its owners.
- The refresh procedure **archives** the old session, **restates** the goal in the new one, and **checks** the first outputs.
- **Checkpoints** with a named owner keep the record current, so that a refresh has something reliable to draw on.
- In tool-using work, keep **state** and **evidence** separate, and include brief records of failures.

---

## Self-Check

1. Define context refresh and explain why it is a design choice rather than a routine.
2. Name four mechanisms of drift in a long task.
3. Why can drift appear gradually and be hard to notice?
4. List four triggers that indicate a refresh is needed.
5. Why should a handoff be drafted from the decision log and sources, rather than from the model's summary of the conversation?
6. What should a rejected option look like in a handoff, and why?
7. Describe the three details that make the refresh procedure work.
8. What is the purpose of a checkpoint, and who should own it?
9. In the supplier example, what did the handoff prevent?
10. Distinguish state from evidence in a tool-using workflow.
11. Why should failed steps be included in a handoff?
12. A team refreshes every week regardless of need. What is the risk, and how would you improve the policy?
13. Design a short verification step for a handoff statement.

### Answer Key

1. A refresh resets the working context by starting a new session from a verified statement. It has a cost and risks losing what is left out, so it must be planned and its contents chosen with care.
2. Dilution of agreed decisions by growing history; competing voices from rejected or superseded material; compounding of small errors across replies; position effects on early definitions in long windows.
3. Each reply looks ordinary, and the decline is gradual, so it is only visible when outputs are checked against the agreed state.
4. A contradiction with a recorded decision; reopening a closed question; vocabulary that departs from agreed definitions; a large share of superseded history; scope creep; or a change in the data or policy.
5. A summary written by the model can carry its own drift. The decision log and sources are the authoritative record.
6. It should state what was considered, what was dropped and why, so that the new session does not propose it again as new.
7. Archive the old session rather than reuse it; restate the goal and definitions at the start of the new session; check the first outputs against the handoff.
8. A checkpoint records decisions and open items while they are fresh, so that the record is current when a refresh is needed. One named owner keeps the record from depending on everyone's memory.
9. It prevented the new session from repeating the duplicate counting, and from re-proposing the rejected currency conversion as a new idea.
10. State is the decisions, definitions and current results that belong in the handoff. Evidence is the tool outputs and logs, which should be stored and referenced rather than replayed.
11. Without them, a new session can repeat the same failed steps, which wastes time and can reintroduce errors.
12. Refreshing without need wastes effort and can discard useful context, while a fixed schedule may miss drift between refreshes. Replace the schedule with triggers, with a scheduled check as a default.
13. Ask each decision owner to confirm the decisions and definitions in writing; check that every source cited exists and is the current version; ask the new session to restate the goal and definitions, and compare the restatement with the handoff.

---

## Glossary

| Term | Meaning |
|---|---|
| Archive | Keep a session for audit and reference without continuing it. |
| Checkpoint | A point in a long task at which decisions and open items are recorded. |
| Decision record | A dated log of decisions, with their owners and conditions. |
| Drift | The gradual movement of a task away from its agreed state. |
| Handoff statement | A short, verified statement of the state that starts a new session. |
| Re-litigation | The reopening of a question that the team has already closed. |
| Refresh | A deliberate reset of working context from a verified statement. |
| Rejected option | A considered alternative that was dropped, recorded with its reason. |
