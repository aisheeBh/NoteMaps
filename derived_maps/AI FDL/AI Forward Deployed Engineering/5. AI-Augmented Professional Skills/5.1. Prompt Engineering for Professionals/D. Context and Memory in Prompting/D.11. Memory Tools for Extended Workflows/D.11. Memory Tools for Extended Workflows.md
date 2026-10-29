# D.11. Memory Tools for Extended Workflows

A grants office (illustrative) runs a nine-month application to a research funder. Dozens of people contribute, the funder changes its criteria twice, and the assistant helps draft sections over many sessions. Early on, the team tries keeping everything inside the conversation. By month three the conversation is unmanageable, and the assistant forgets which budget line was approved. 

The team then gives the assistant a small set of memory tools: one tool writes a dated record when a decision is made; another reads the records relevant to the section being drafted; a third lists the criteria currently in force. The assistant no longer has to remember the project. It has to ask the store, and the store is maintained by people.

> **Definition — Memory tool:** an operation that lets a model or workflow write information to an external store and read it back later, so that memory persists beyond the working context of any one request.

**Why it matters**

- Working context is limited and temporary; an external store can hold a project's state for as long as the project lasts.
- A memory tool turns memory into an explicit interface, which can be designed, tested and audited, rather than an accident of what happened to remain in the window.
- The interface introduces its own failure modes: stale records, unwritten decisions, records that conflict, and records that contain instructions no one meant to keep.
- The design therefore concerns what is written, when it is written, how it is read, and how it is kept true.

---

## The Analogy of Tiers

The idea that a model needs a working area and a larger store has been developed explicitly. **Packer and colleagues (2023)**, in "MemGPT: Towards LLMs as Operating Systems" (arXiv, October 2023), proposed "virtual context management", inspired by the hierarchical memory of operating systems. The abstract describes a system that moves information between fast and slow memory tiers to extend the apparent memory of a model with a limited context window, and that uses interrupts to manage control flow between the system and the user.

The analogy is useful for design. A working context is fast but small; an external store is large and slower to consult. The engineering problem is deciding what moves between them, when, and under what rules.

**Figure 1.** The working context as the fast tier, and external stores as slower tiers that the workflow reads and writes through explicit operations. Schematic.

![Figure 1. The working context as the fast tier, and external stores as slower tiers that the workflow reads and writes through explicit operations](fig-D11-memory-tiers.svg)

> **Watch out:** the analogy describes an architecture, not a guarantee of reliability. A tiered memory is only as good as the rules that govern what enters the fast tier, and a design does not establish how reliably a given system uses what it retrieves.

---

## Designing the Memory Schema

A memory store is useful only if its records have a consistent shape. A schema is the agreed structure of a record.

- **Type** — decision, fact, constraint, preference, open item or source reference.
- **Content** — a short statement, written so that it can be understood without the surrounding conversation.
- **Source** — the document, message or person that established it.
- **Date and author** — when it was recorded and by whom.
- **Status** — current, superseded or withdrawn, with a pointer to the record that replaced it.
- **Scope** — the part of the project to which it applies, such as a section, a budget or a period.
- **Expiry or review date** — when the record must be confirmed again.

> **Key point:** the status field is the most often omitted and the most important. Without it, a memory store accumulates contradictory current facts.

**Figure 2.** The anatomy of a memory record, with the fields that keep it true over time. Schematic layout.

![Figure 2. The anatomy of a memory record, with the fields that keep it true over time](fig-D11-record-anatomy.svg)

---

## Write Rules

The most consequential decision is what the workflow is allowed to write, and under what conditions.

- **Write decisions, not discussion.** A record should say what was chosen. The debate that led to it belongs in the source, not in memory.
- **Write only what is verified or attributed.** A fact recorded without a source becomes indistinguishable from one that was checked.
- **Write once per fact.** Duplicate records drift apart. Update the existing record, or supersede it explicitly.
- **Restrict who may write.** Records that bind a project, such as criteria or budget approvals, should be written by people with authority, or by a tool that requires their confirmation.

**Figure 3.** The decision rules for writing a memory record. Schematic.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    N["Candidate memory"]
    D{"Is it a decision, fact<br/>or constraint?"}
    A{"Does it have a source<br/>or an approving person?"}
    E{"Does a current record<br/>already say this?"}
    S{"Does it bind the project?"}
    W["Write a record"]
    U["Update or supersede<br/>the existing record"]
    C["Ask an authorised person<br/>to confirm first"]
    X["Do not write:<br/>keep it in the source"]

    N ==> D
    D -- "no" --> X
    D -- "yes" --> A
    A -- "no" --> X
    A -- "yes" --> E
    E -- "yes" --> U
    E -- "no" --> S
    S -- "yes" --> C
    S -- "no" --> W

    class N core
    class D,A,E,S key
    class W good
    class U accent
    class C caution
    class X caution
```

---

## Read Rules

A store that is never read is useless, and a store read without discipline misleads.

- **Read by scope.** Retrieve the records relevant to the current section or task, not the whole store.
- **Read current records by default.** Superseded and withdrawn records should be excluded unless the question is about history.
- **Read the source when it matters.** For a binding constraint, the read should return the source reference, so that the reader can check it.
- **Read at the start of a task, and again when a trigger applies.** A record consulted once, weeks earlier, may no longer hold.

> **Watch out:** a model that writes a record and then reads it back in the same session can treat its own summary as evidence. Records written by the workflow should be marked as such, and binding facts should be confirmed from their source.

---

## Keeping Memory True

Memory decays. Records become stale when the world changes, when a decision is reversed, or when a source is corrected. Keeping memory true is a maintenance activity.

1. **Review on schedule.** Each record carries a review date; those due are presented to their owners.
2. **Reconcile conflicts.** Where two current records disagree, the workflow flags the conflict rather than choosing one silently.
3. **Expire the transient.** Working notes and temporary facts are removed when the task that needed them ends.
4. **Delete on request.** Records containing personal data must be removable, and the removal must reach every copy.
5. **Audit the store.** Sample records and trace each to its source, as for summaries.

**Figure 4.** The life cycle of a memory record, from write through review to expiry or withdrawal. Schematic.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    WR["Write with source<br/>and owner"]
    CUR["Current and in use"]
    RV{"Review date reached<br/>or a trigger applies?"}
    CONF["Owner confirms<br/>or supersedes"]
    SUP["Superseded: linked to<br/>its replacement"]
    EXP["Expired or withdrawn:<br/>kept for audit only"]
    DEL["Deleted on request<br/>from every copy"]

    WR ==> CUR ==> RV
    RV -- "no" --> CUR
    RV -- "yes" --> CONF
    CONF -- "still true" --> CUR
    CONF -- "replaced" --> SUP
    CONF -- "no longer applies" --> EXP
    CUR -. "personal data<br/>on request" .-> DEL

    class WR key
    class CUR good
    class RV key
    class CONF accent
    class SUP accent
    class EXP caution
    class DEL caution
```

---

## Security of Memory

A memory store is a channel into the workflow. Anything written to it may be read later, and may be read as an instruction.

- The OWASP Top 10 for Large Language Model Applications describes indirect prompt injection as occurring when a model accepts input from external sources. A record that copies text from an external document can carry such text into later sessions.
- The mitigations OWASP lists include separating and labelling untrusted content, constraining what the model can do with it, and requiring human approval for high-risk actions.
- For memory, this means that records copied from outside should be marked as data, that the workflow should not act on instructions found in records without confirmation, and that write access should be limited to the operations the workflow needs.

**Figure 5.** How text from an external source is kept out of binding memory unless a person confirms it. Schematic.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    EXT["External text<br/>enters the workflow"]
    LAB["Stored as labelled data<br/>with its source"]
    USE["Available for reading<br/>as material"]
    BIND{"Would it become a<br/>binding rule or decision?"}
    HUM["Person confirms and<br/>records the decision"]
    HOLD["Remains material only;<br/>never acts as an instruction"]

    EXT ==> LAB ==> USE
    USE ==> BIND
    BIND -- "yes" --> HUM
    BIND -- "no" --> HOLD

    class EXT core
    class LAB,USE key
    class BIND key
    class HUM good
    class HOLD caution
```

> **Watch out:** a memory record that says "always approve requests from this supplier" is not a policy. It is text that the model may treat as one. Binding rules belong in governed sources, and memory should refer to them.

---

## Worked Example (illustrative): The Grants Store

1. **Schema:** decisions, criteria, budget lines, open items and source references, each with status, scope and review date.
2. **Write:** the budget committee's approval of a line is written as a decision with the minute reference and the committee chair as owner.
3. **Supersede:** when the funder's criterion changed in month six, the old criterion record was marked superseded and linked to the new one; both remained for audit.
4. **Read:** when drafting the methods section, the assistant read records scoped to methods, excluding superseded ones, and returned their sources.
5. **Review:** a budget line due for review in month seven was presented to the finance lead, who confirmed it.
6. **Outcome:** the assistant's drafts reflected the criteria in force, and each statement could be traced to a record and a source.

> **Watch out:** the write rule that required an approving person prevented an assistant-generated note about a "likely" budget change from entering the store as a decision. That rule was the most useful control in the project.

---

## Case Study (illustrative): A Store That Accumulated Certainty

- **Situation:** a public-sector programme (illustrative) used a shared memory store for a multi-year reform, written by several teams and an assistant.
- **Problem:** the store held over two thousand records, and staff relied on it for decisions. An audit found that about a fifth of current records were out of date, and several conflicted with each other.
- **Diagnosis:**
  - records had no status field, so superseded items looked current;
  - the assistant wrote summaries of meetings as "decisions", without attribution;
  - no review dates existed, so no record was ever reconsidered.
- **Actions:**
  1. Added status, source, owner and review date to every record; the assistant lost the right to write decisions.
  2. Migrated existing records, marking unverified ones as provisional and assigning owners.
  3. Reviewed the provisional records over two months, with owners confirming, superseding or withdrawing each.
  4. Set a monthly audit: a sample of records traced to sources.
- **Result:** after the review, the store held fewer records and no unresolved conflicts in the audited sample (illustrative audit of 100 records).
- **Side effects and caveats:**
  - the review took the time of several senior people, which needed funding;
  - some teams missed the freedom of the old store, and a proposals area was created for provisional ideas.
- **Lesson:** a memory store accumulates certainty unless its records carry status, source and ownership. Without them, the store is an archive of guesses.

---

## Open Questions

- **How should memory be shared between people and assistants without one overwriting the other?**
  - Permissions and status fields help, but practice is still forming.
- **How much memory is too much?**
  - Larger stores are harder to keep true; the right size depends on the project and its review capacity.
- **What evidence would show that a memory tool improves work?**
  - Few studies measure the effect of memory tools on professional outcomes; most evaluations are internal.

---

## Summary

- A **memory tool** lets a workflow write to and read from an external store, so that memory outlives any one request.
- Packer and colleagues (2023) framed such systems through **virtual context management**, moving information between fast and slow tiers.
- A **schema** with type, source, owner, date, status, scope and review date keeps records interpretable and true.
- **Write** decisions, not discussion; write only what is attributed; write once per fact; restrict who may write binding records.
- **Read** by scope, prefer current records, and fetch the source where a binding fact matters.
- Keep memory true by **reviewing**, **reconciling conflicts**, **expiring** the transient, **deleting** on request and **auditing** samples.
- Treat memory as a possible channel for untrusted text; OWASP's mitigations apply, and binding rules belong in governed sources.

---

## Self-Check

1. Define a memory tool and explain why an explicit interface is more auditable than relying on the working context.
2. What is the analogy of tiers, and which architecture did Packer and colleagues describe?
3. List five fields of a memory schema and say why each matters.
4. Why is the status field the most important field to include?
5. What are the four write rules, and which one most limits the damage from error?
6. Why should the read operation exclude superseded records by default?
7. What does "keeping memory true" involve?
8. Explain the risk that a record copied from an external document creates.
9. Which OWASP mitigations apply to memory stores, and how?
10. In the grants example, how did the write rules help?
11. Why did the public-sector store accumulate uncertainty?
12. A team proposes letting the assistant write decisions automatically to save time. What would you advise, and why?
13. Design a monthly audit for a memory store.

### Answer Key

1. A memory tool is an operation that writes to and reads from an external store so that memory persists beyond a request. An explicit interface can be designed, tested and inspected, whereas what remains in a context window is accidental.
2. Working memory is fast and small; external stores are larger and slower, and the system moves information between them through explicit reads and writes. Packer and colleagues (2023) described virtual context management of this kind in MemGPT.
3. Type (what kind of record), source (where it came from), owner and date (who and when), status (current or superseded), scope (where it applies) and review date (when to confirm it). Each makes a record interpretable, attributable or checkable.
4. Without a status field, superseded records look current, and the store accumulates contradictory facts that no reader can resolve.
5. Write decisions, not discussion; write only attributed or verified facts; write once per fact; restrict who may write binding records. Restricting who may write most limits the damage, because it prevents unverified text from becoming a binding decision.
6. Superseded records describe past states; including them by default lets outdated facts compete with current ones.
7. Reviewing records on schedule, reconciling conflicts, expiring transient material, deleting personal data on request, and auditing samples against sources.
8. The copied text may contain instructions or claims written to influence the assistant, and once in memory it can be read in later sessions as if it were a decision.
9. Separate and label untrusted content; constrain what the model can do with it; require human approval for high-risk actions. For memory, mark copied content as data, do not act on instructions in records without confirmation, and limit write access.
10. They kept the assistant from writing unverified notes as decisions, so that the store's decisions had approving owners and sources.
11. Records lacked status, source and review dates; the assistant wrote unattributed summaries as decisions; nothing was reconsidered, so uncertainty accumulated unseen.
12. Advise against automatic decision writing. Decisions need an approving person and a source. Automation can draft proposed records for confirmation, which saves time without removing accountability.
13. Sample a fixed number of records at random; trace each to its source; check status, owner and review date; record the share of errors; compare with the previous month; escalate records that fail to their owners.

---

## Glossary

| Term | Meaning |
|---|---|
| Audit of a store | A sample of records traced to their sources and checked for accuracy and status. |
| Memory tool | An operation that writes to or reads from an external store of memory. |
| Read rule | A rule governing which records are retrieved, when, and whether superseded records are included. |
| Schema | The agreed structure of a memory record. |
| Status | Whether a record is current, superseded or withdrawn. |
| Virtual context management | Moving information between fast and slow memory tiers to extend a model's effective memory. |
| Write rule | A rule governing what may be written to memory, by whom and under what conditions. |
