# D.6. Summarizing Past Context for Continuity

A hospital's clinical-governance team (illustrative) runs a month-long review of an incident.

Over three weeks, the working session accumulates interviews, timelines, draft findings and two rounds of corrections. 

Sending the whole record each time is no longer practical, so the team asks the assistant to summarise the record every week and continue from the summary. The summaries read well.

Six weeks later the final report describes a handover delay as "resolved in week two", although the record shows that the delay was resolved for one ward only and reopened in week four. The summary had compressed a qualified fact into a clean one, and every later step inherited the error. The continuity was real, and it was also the mechanism by which the error spread.

> **Definition — Summary of past context:** a shorter text that stands in for earlier material in a long interaction, so that the work can continue without resending the full record.

**Why it matters**

- Long tasks outlast any single request. A summary is how the important content of earlier work is carried forward.
- A summary is compression, and compression discards things. What is discarded is decided by the summariser, whether a person or a model, usually without a record of the decision.
- Errors in a summary are not local. Each later step reads the summary as the established state of the work.
- Summarising well is therefore a discipline of choosing what must survive, and checking that it did.

---

## What a Summary Must Carry

### Four things that rarely survive by accident

- **Decisions** — what was chosen, by whom, and under what conditions.
  - *e.g.* "Ward 4 handover protocol adopted for a six-week pilot, subject to review."
- **Open questions** — what remains unresolved and what would settle it.
  - *e.g.* "Whether night staffing affected the delay is not established."
- **Qualifications** — the conditions under which a fact holds.
  - *e.g.* "Resolved on Ward 2 only, as of week two."
- **Provenance** — where a fact came from and how firmly it was established.
  - *e.g.* "Timeline confirmed from the electronic record; interview accounts differ on timing."

> **Key point:** summaries usually fail at qualifications and provenance. A summary that keeps only conclusions turns a conditional fact into an unconditional one.

### What can be dropped

- Exploratory digressions that were abandoned, unless the reason for abandoning them matters.
- Repetitions of the same point in different words.
- Wording of drafts that have been superseded, once the decision they led to is recorded.
- Pleasantries and procedural exchanges.

---

## Summary Styles

### Prose, bullets and structured records

- **Prose** reads naturally but hides qualifications inside sentences, where they are easily lost.
- **Bullets** make each fact separable and easier to check, at some cost in narrative connection.
- **Structured records** — fields for goal, decisions, open questions, constraints, sources and dates — make absent items visible. An empty field is a prompt to check, not a silence.

> **Remember:** a structured summary is easier to keep current, because a changed fact replaces a field rather than rewriting a paragraph.

### Rolling summaries

- A **rolling summary** is updated at intervals. The previous summary and the new material are combined into a revised summary, and the new material is then retired from the working window.
- The process is repeated for as long as the work continues.
- Its strength is simplicity. Its weakness is accumulated drift: each revision can lose a little, and the losses compound.

**Figure 1.** A rolling summary across work sessions, with the facts that must survive each revision. Schematic.

![Figure 1. A rolling summary across work sessions, with the facts that must survive each revision](fig-D6-rolling-summary.svg)

---

## Recursive Summarisation

### The method

- For material too large to summarise in one pass, the material is split into sections, each section is summarised, and the summaries are then summarised again until a single summary remains.
- The method is a form of task decomposition. Each step is smaller and easier to check than the whole.

**Study card — Wu, Ouyang, Ziegler, Stiennon, Lowe, Leike and Christiano (2021), OpenAI**

- **Title:** "Recursively Summarizing Books with Human Feedback" (arXiv, September 2021).
- **Design:** the authors summarised whole fiction books by summarising short sections, then summarising those summaries, and so on, using models trained with human feedback on the smaller parts of the task to help people judge the larger summaries.
- **Reported finding:** the labellers could supervise and evaluate the summaries without reading every whole book, and the authors reported results on summarisation and question-answering benchmarks.
- **Relevance here:** the method makes long material tractable, but each level of recursion is another place for information to be lost.

**Figure 2.** The recursive pattern: sections are summarised, the summaries are summarised, and each level keeps less detail. Schematic; not measured.

![Figure 2. The recursive pattern: sections are summarised, the summaries are summarised, and each level keeps less detail](fig-D6-recursive-tree.svg)

> **Watch out:** a recursive summary tends to keep what is prominent at each level, and prominence is not the same as importance. A decisive qualification that appears once in a long section may be the first thing lost.

---

## Checking a Summary

A summary is a claim about the original. It must be tested as one.

1. **Sample the facts.** Pick a set of statements in the summary and trace each to the source.
2. **Check the qualifications.** For each conditional statement, confirm that its condition appears in the summary.
3. **Check the omissions.** Ask a reviewer who knows the original which important facts are absent.
4. **Check the direction.** Make sure the summary has not reversed a finding, such as turning "not resolved" into "resolved".
5. **Check the currency.** Confirm the summary reflects the latest corrections, not the version that was current when it was written.

**Figure 3.** The checks applied to a summary before it is used to continue the work. Schematic.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S["Draft summary"]
    F{"Do sampled facts<br/>trace to the source?"}
    Q{"Do conditions survive<br/>with their facts?"}
    O{"Are important omissions<br/>absent in review?"}
    D{"Is any finding reversed<br/>or overstated?"}
    C{"Does it reflect the<br/>latest corrections?"}
    OK["Use as the working state"]
    FIX["Revise the summary<br/>and re-check the failed item"]

    S ==> F
    F -- "no" --> FIX
    F -- "yes" --> Q
    Q -- "no" --> FIX
    Q -- "yes" --> O
    O -- "yes" --> FIX
    O -- "no" --> D
    D -- "yes" --> FIX
    D -- "no" --> C
    C -- "no" --> FIX
    C -- "yes" --> OK
    FIX -.-> S

    class S core
    class F,Q,O,D,C key
    class OK good
    class FIX caution
```

---

## Compaction and Continuity in Agentic Work

Long autonomous tasks, such as multi-step research or code changes, face the same problem at larger scale. In a 2025 engineering article, Anthropic described **compaction** as taking a conversation nearing the limit of its context window, summarising it, and starting a new window with that summary. It also described **structured note-taking**, in which the agent writes notes to a store outside the window and reads them back when needed, so that essential state persists even when the working window is replaced.

- Compaction keeps continuity without unbounded growth, but it inherits every risk of a summary.
- Structured notes preserve detail outside the window, and make the state inspectable; their weakness is that they can become stale, or can be written poorly in the first place.
- Both approaches work best when the summary or note records decisions, qualifications and open questions explicitly.

**Figure 4.** The compaction cycle used in long autonomous work, with the state that must survive each cycle. Schematic.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant W as Working window
    participant S as Summary
    participant N as Notes store
    W->>W: Work accumulates
    W->>S: Near the limit, summarise decisions, qualifications, open questions
    S->>N: Write the summary as a structured note
    N-->>W: Start a new window with the summary and essential notes
    W->>W: Continue the task from the stated state
    Note over W,N: Each cycle must keep provenance and open questions
```

> **Watch out:** a compaction cycle repeated many times is a rolling summary by another name. Its drift must be measured, not assumed to be negligible.

---

## Worked Example (illustrative): A Summary That Kept Its Qualifications

- **Situation:** the incident review from the opening, with three weeks of material.
- **Original summary (abridged):** "Handover delay resolved in week two."
- **Revised structured record:**
  - **Decision:** Ward 4 handover protocol adopted for a six-week pilot (source: steering minutes, week two).
  - **Qualification:** the delay was resolved on Ward 2 only, as of week two (source: ward audit).
  - **Open question:** whether night staffing contributed is not established; the staffing rota for weeks three and four has not been reviewed.
  - **Provenance:** the timeline comes from the electronic record; two interviews differ on the date the protocol was first used.
  - **Correction:** the delay reopened on Ward 4 in week four (source: incident log, week four).
- **Conclusion:** the structured record carried the same work forward while keeping the qualification visible. The later report could not have made the error without contradicting the record.

> **Watch out:** the structured record is only as good as its fields. A field left blank because nobody thought to ask is the same as a missing qualification.

---

## Case Study (illustrative): Summaries in a Long Procurement Negotiation

- **Situation:** a manufacturer (illustrative) negotiated a supply agreement over four months, with more than forty meetings and frequent changes to terms.
- **Problem:** the rolling summary drifted. By month three, a price concession that had been withdrawn was still listed as agreed, and a delivery penalty had lost its exception for force majeure.
- **Diagnosis:**
  - each weekly summary was written from the previous summary and the new notes, so errors from earlier revisions were carried forward;
  - the summary had no separate section for withdrawn terms, so withdrawals were silently dropped;
  - nobody checked the summary against the signed correspondence until the final review.
- **Actions:**
  1. Changed the summary to a structured record with separate fields for agreed, proposed, withdrawn and open terms.
  2. Required each change to cite the message that made it.
  3. Rebuilt the summary from the source correspondence every month, rather than revising the previous one.
  4. Added a monthly sample check of five terms traced to the signed record.
**Figure 5.** The structured record used for the negotiation, with one field for each kind of term status.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    M["Source message<br/>or signed record"]
    A["Agreed terms"]
    P["Proposed terms"]
    W["Withdrawn terms<br/>kept with the reason"]
    O["Open terms"]
    C["Each entry cites<br/>its source message"]
    R["Rebuilt monthly<br/>from source"]

    M ==> A
    M ==> P
    M ==> W
    M ==> O
    A ==> C
    P ==> C
    W ==> C
    O ==> C
    C ==> R

    class M core
    class A,P,O key
    class W caution
    class C accent
    class R good
```

- **Result:** in the next quarter's sample, all sampled terms matched the record, and the withdrawn-term field caught two withdrawals that had previously gone missing (illustrative sample of 40 terms).
- **Side effects and caveats:**
  - rebuilding from source took more time each month;
  - the structured fields needed an owner, and the owner's judgement determined what counted as withdrawn.
- **Lesson:** a rolling summary inherits its own errors unless it is periodically rebuilt from the source and checked.

---

## Open Questions

- **How much drift is acceptable in a rolling summary, and how often should it be rebuilt?**
  - Practice varies widely; there is little systematic measurement of drift in professional work.
- **Can models reliably preserve qualifications when summarising?**
  - Qualifications are the most commonly lost element, but the rate of loss depends on the material and the instructions.
- **Who is accountable for a summary that becomes the working record?**
  - Organisations treat the summary as a record without always assigning ownership or review.

---

## Summary

- A **summary of past context** stands in for earlier material so that a long task can continue.
- Summaries lose what the summariser does not choose to keep; **qualifications and provenance** are the most fragile.
- Keep **decisions, open questions, qualifications and provenance**; drop digressions, repetitions and superseded drafts.
- **Structured records** make absences visible and changes easy to apply.
- **Rolling summaries** drift over time; **recursive summarisation** splits large material but compounds loss at each level.
- Check summaries by tracing facts, testing conditions, reviewing omissions, watching for reversals and confirming currency.
- In long autonomous work, **compaction** and **structured notes** keep continuity, and inherit the same risks.
- Rebuilding a summary from the source periodically is the strongest control against drift.

---

## Self-Check

1. Define a summary of past context and explain why summarising is a form of compression.
2. Which four things should a summary carry, and which is most often lost?
3. Why does a qualification matter more than a conclusion in a summary?
4. Compare prose, bullets and structured records as summary styles.
5. What is a rolling summary, and what is its main weakness?
6. Describe the recursive method and the Wu and colleagues study.
7. Why is prominence a poor guide to importance in a recursive summary?
8. Name three checks applied to a summary before it is used.
9. What is compaction, according to the 2025 Anthropic article on context engineering?
10. In the incident example, what did the structured record add to the original summary?
11. Why was rebuilding from source more reliable than revising the previous summary in the procurement case?
12. A summary contains only conclusions and no sources. What risks does this create, and how would you change it?
13. Design a test to measure drift in a rolling summary.

### Answer Key

1. A summary of past context is a shorter text that replaces earlier material so work can continue. Summarising discards detail; the discarded detail is chosen by the summariser.
2. Decisions, open questions, qualifications and provenance. Qualifications are most often lost, because they sit inside sentences that are shortened.
3. A conclusion without its condition can become false when the condition fails. The qualification records when the fact holds.
4. Prose reads well but hides qualifications; bullets make facts separable; structured records have fields that make missing items visible and updates easy.
5. A summary updated at intervals by combining the previous summary with new material. Its weakness is drift: small losses compound across revisions.
6. Sections are summarised, the summaries are summarised again, until one summary remains. Wu and colleagues (2021) used this with human-feedback training to summarise whole books, and reported results on summarisation and question answering.
7. A recursive summary keeps what is prominent at each level, which may not be the most important. A decisive qualification mentioned once can be lost.
8. Trace sampled facts to the source; check that conditions survive; review for important omissions; check for reversals; confirm currency.
9. Compaction is summarising a conversation that is nearing the limit of its context window, then starting a new window with that summary.
10. It recorded the decision with its source, the qualification that the delay was resolved on one ward only, the open question about staffing, the provenance of the timeline, and the later correction.
11. Revising the previous summary carries forward its errors. Rebuilding from source resets the errors and checks the summary against the record.
12. Without sources, no one can check a claim or trace a correction. Add provenance fields citing the document, date and version for each fact.
13. Insert a set of known facts, with conditions and corrections, into the source; run the rolling summary over several cycles; after each cycle, measure the share of known facts and conditions still present and correct; plot the loss over cycles.

---

## Glossary

| Term | Meaning |
|---|---|
| Compaction | Summarising a conversation nearing its context limit and continuing in a new window with the summary. |
| Drift | The gradual loss or distortion of facts across repeated summarisation. |
| Provenance | Where a fact came from and how firmly it was established. |
| Qualification | A condition under which a fact holds. |
| Recursive summarisation | Summarising sections, then summarising the summaries, until one summary remains. |
| Rolling summary | A summary updated at intervals by combining the previous summary with new material. |
| Structured record | A summary held in labelled fields, such as decisions, open questions and sources. |
