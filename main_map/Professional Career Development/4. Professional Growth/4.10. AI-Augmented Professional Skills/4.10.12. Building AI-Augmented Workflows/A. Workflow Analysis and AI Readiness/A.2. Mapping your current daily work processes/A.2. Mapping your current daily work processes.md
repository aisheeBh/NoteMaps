# A.2. Mapping your current daily work processes

Ask a manager how her day is spent and she will describe strategy meetings, coaching and planning. Ask her to log every activity in five-minute blocks for a week and a different picture usually appears: triage of messages, chasing approvals, rebuilding the same slide deck for different audiences and waiting for other people's inputs.

Both pictures are real, but only the second one can be used to decide where an AI system could help. Mapping the current process means drawing what actually happens, step by step, with the people, handoffs and delays included, before anyone decides what to change.

> **Definition — Process map:** a structured picture of the steps, actors, decisions, handoffs, documents and waiting time in a process as it is actually carried out.

**Why this matters**

- AI can only be placed sensibly in a process that is understood. A tool dropped into an unmapped process usually lands on the wrong step.
- Personal impressions of work are biased toward memorable events, and toward the parts of the day that feel important. A map corrects for both.
- Most elapsed time in professional work is spent waiting, not working. A map is the simplest way to make waiting visible.
- Later decisions about which tasks to change, how to start pilots and how to measure results all depend on this baseline being accurate.

---

## Choosing what to map

A "daily work process" can be described at several levels. Choosing the right level is the first decision.

- **Day** — everything one person does in a working day.
  - Useful for seeing the mix of activities; too coarse to show how any one activity runs.
- **Activity** — a block of related work.
  - *e.g.* "prepare the weekly client update".
- **Process** — a repeatable sequence with a start and an end, usually producing an output.
  - *e.g.* from a client's data request to the file being sent.
- **Step** — a single action by one person or system.
  - *e.g.* open the export, filter by region, copy totals into the template.

The most useful level for mapping is usually the **process**. It is repeatable, so its timing can be sampled, and it has handoffs, so its waiting time can be seen. Daily activities are mapped as a collection of processes plus the work that does not fit into any.

> **Key point:** map the process that repeats, not the day that is different each time. A single unusual day shows little about the routine.

**Choosing boundaries**

- Start at the **trigger** that begins the process and stop at the **output** that ends it.
- Include the work that happens before the trigger if it is needed to start, such as collecting inputs.
- Stop at the output, not at the feedback that follows it, unless the feedback creates rework that belongs to the process.

**Figure 1.** Four levels at which daily work can be described.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000

    D["Day<br/>everything one person does"] ==> AC["Activity<br/>a block of related work"]
    AC ==> PR["Process<br/>repeatable, with trigger and output"]
    PR ==> ST["Step<br/>one action by one actor"]

    class D core
    class AC key
    class PR good
    class ST detail
```

---

## Three sources of evidence

No single source describes a process accurately. Each source has characteristic blind spots, so good maps combine at least two.

| Source | What it captures well | Typical blind spots |
|---|---|---|
| Self-report (interview or recall) | Intentions, reasons, unofficial workarounds, rare exceptions | Recall bias; tendency to describe the ideal sequence; underestimates small interruptions |
| Observation (shadowing or recording work) | Actual order of steps, interruptions, workarounds, waiting | The observer changes behaviour; costly; only covers the observed period |
| System traces (calendars, tickets, document history, message timestamps) | Timestamps, volumes, handoffs, elapsed time | Misses offline conversations, phone calls and thinking time; needs cleaning |

> **Watch out:** a process map built only from the process owner's account describes work as it is supposed to happen. Compare it with observation or traces before trusting it.

**Figure 2.** Three sources of evidence combined into one validated map.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000

    SR["Self-report<br/>intentions and workarounds"] ==> V["Draft map"]
    OB["Observation<br/>actual order and waits"] ==> V
    ST["System traces<br/>timestamps and volumes"] ==> V
    V ==> VAL["Validated map<br/>checked with the people involved"]

    class SR,OB,ST detail
    class V key
    class VAL good
```

### Study card — time-use diaries versus survey estimates (Walthery and Gershuny, 2019)

- **Question:** how well do survey estimates of working time match time diaries, which record activities as they happen?
- **Design:** the authors compared stylised survey estimates of paid working time with diary data from UK time-use research.
- **Findings:**
  - survey estimates differ from diary records in systematic ways;
  - the authors treat diaries as the more reliable benchmark and propose statistical adjustment of survey figures.
- **Related finding:** analyses of American and Belgian time-use data reported that employed people tend to overstate their working hours compared with their diaries, and that the overstatement grows as reported hours rise.
- **Caveat:** the size of the bias is disputed; some analysts find little average error. Diaries also carry their own measurement issues, such as the effort of recording.

> **Key point:** memory of the working week is a reconstruction. A few days of recorded activity usually reveal more about the process than a long interview.

---

## Methods for mapping

### A practical sequence

1. **Define the process** — write its trigger, output and the people involved in one sentence each.
2. **Choose a representative window** — at least five working days, including a typical busy day, so that normal variation is captured.
3. **Record activity** — log each step with a start time and an end time, and note who is involved.
4. **Mark handoffs and waits** — record every point where work leaves one person or system and when it returns.
5. **Draft the map** — place steps in order, using one lane per actor.
6. **Add traces** — check the timing and volume of key steps against system data.
7. **Validate with the people involved** — ask them to correct the map, especially where it omits informal channels.
8. **Date and version the map** — the baseline has to be kept so that later change can be measured against it.

> **Remember:** a map is a hypothesis about the process until it has been checked against observation and traces.

### Notation

- **Swimlane map** — a flowchart with one horizontal band or lane per actor, so that handoffs are visible as lines crossing lanes.
- **Activity, decision and delay symbols** — activities are steps; decisions are branch points; delays are waits, often shown as a clock or a labelled gap.
- **BPMN** — Business Process Model and Notation, a formal standard first released in 2004 by the Business Process Management Initiative and now maintained by the Object Management Group, used when maps must be shared with systems teams or auditors.
- **Value stream mapping** — a lean method that tracks each step's active time against the total elapsed time. Mike Rother and John Shook described the method in *Learning to See* (first published in the late 1990s) as a codification of practices from Toyota.

> **In practice:** a swimlane map is usually enough for a personal or team process. A formal notation adds value only when the map will feed a system design or a compliance review.

### Measures from the map

- **Steps and handoffs** — the number of times work changes hands is a strong predictor of delay.
- **Elapsed time** — from trigger to output, including waits.
- **Active time** — the time someone is actually working on the output.
- **Rework loops** — the number of times work returns to an earlier step.
- **Process cycle efficiency** — active time divided by elapsed time, a standard lean measure.

> **Formula — Process cycle efficiency:** active time ÷ elapsed time.
> *Example (illustrative):* a data request takes four hours of active work spread across five days of elapsed time, which is 4 ÷ 40 hours = **10%**. Ninety per cent of the time is spent waiting, reviewing or moving between people.

**Figure 3.** Elapsed time separated into active work and waiting, in the illustrative calculation.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    E["Elapsed time<br/>40 hours"] ==> AT["Active work<br/>4 hours, about 10 per cent"]
    E -.-> W["Waiting, queuing and handoffs<br/>36 hours, about 90 per cent"]

    class E core
    class AT good
    class W caution
```

---

## Worked example (illustrative): mapping a client data request

**Situation:** an analyst at a professional services firm receives requests from clients for custom data extracts. The manager believes each request takes about half a day.

**Method:** the analyst logs every activity for five working days, the team's ticket system is exported, and the analyst and manager review the draft together.

**Observed process:**

1. **Trigger:** a client email arrives in the shared inbox.
2. **Triage:** the coordinator reads it and assigns it to an analyst, usually the next day.
3. **Clarification:** the analyst emails the client for missing filter details; the client replies after one to three days.
4. **Build:** the analyst writes the query and runs it; about one hour of active work.
5. **Check:** a second analyst reviews the output; the review waits until the reviewer has time.
6. **Rework:** a third of requests return to step 4 because the filter was misunderstood.
7. **Output:** the extract is sent to the client.

**Comparison of the recalled and observed picture**

| Attribute | As recalled by manager | As observed in the map |
|---|---|---|
| Elapsed time | "About a day" | Median of about six working days (illustrative figures) |
| Active work | Half a day | About one and a half hours across all steps (illustrative figures) |
| Handoffs | Two | Four, plus the client loop |
| Rework | Rare | Roughly one in three requests (illustrative figures) |

- **Verdict:** the bottleneck is clarification and review, not the query-writing that the manager had assumed would dominate.
- **Implication for later steps:** any AI support placed at the query-writing step would save little time, because that step is a small part of the elapsed time.

> **Watch out:** the map shows where time is spent, not where it should be spent. A long wait may be valuable, as when a reviewer catches an error. Judge each delay by its purpose before removing it.

**Figure 4.** The client data request as a swimlane map, with handoffs and waits.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    subgraph CL["Client"]
        C1["Sends request"] --> C2["Replies with<br/>filter details"]
    end
    subgraph CO["Coordinator"]
        O1["Triages and assigns"]
    end
    subgraph AN["Analyst"]
        A1["Clarifies with client"] --> A2["Writes and runs query"] --> A3["Sends extract"]
    end
    subgraph RV["Reviewer"]
        R1["Checks output"] --> R2{"Correct?"}
    end

    C1 ==> O1 ==> A1
    A1 -.-> C2
    C2 -.-> A2
    A2 ==> R1
    R2 -- "no, filter misread" --> A2
    R2 -- "yes" --> A3
    A3 ==> Z["Extract received"]

    class C1,C2,O1,A1,R1 detail
    class A2,A3 key
    class R2 caution
    class Z good
```

---

## Reading the map for what matters

Once the map exists, its features can be read in a consistent order.

- **Trace the critical path** — the longest chain of dependent steps from trigger to output.
- **Count the handoffs** — each one adds a queue, a context switch and a risk of misunderstanding.
- **Locate the loops** — rework loops show where instructions or inputs are unclear.
- **Separate value from overhead** — steps that change the output differ from steps that only move it or record it.
- **Note the fragile points** — steps that depend on one person's availability or one person's memory.

> **Key point:** the most useful output of mapping is a short list of the steps where time, errors or risk concentrate. The full map is the evidence behind that list.

---

## Turning the map into decisions

A map does not decide anything by itself. It supplies the evidence for a short series of judgements, and those judgements are best made in a fixed order.

1. **Rank the costs** — list the steps and waits by their contribution to elapsed time, then by their contribution to errors and rework.
2. **Test each high-cost item against its purpose** — ask what the step or wait is for, and what would happen if it stopped.
3. **Classify the item** — remove it (no purpose), reduce it (purpose served at lower cost), support it (purpose valuable, effort high), or keep it (purpose essential and the cost is fair).
4. **Look for the single cause** — many waits trace back to one unclear instruction, one missing input or one person who is always the bottleneck.
5. **Choose the first change** — prefer changes that remove a handoff or a wait over changes that speed up a step that is not on the critical path.
6. **Set the measure before the change** — agree which elapsed time, rework count or error rate will show whether the change worked.
7. **Re-map after the change** — compare with the baseline, and look for the new bottleneck the change may have created.

> **Key point:** speeding up a step that is not on the critical path does not shorten the process. Only changes on the critical path change elapsed time.

> **Watch out:** a map can make a change look more certain than it is. The baseline is a sample of a few weeks; the first measurement after a change may be affected by the attention the change itself attracts.

---

## Case study (illustrative): a policy team's grant approval

- **Situation:** a policy team of nine handles about sixty grant applications a quarter. Each application passes through a checklist, a budget review and a sign-off.
- **Problem:** the team leader felt that the team was overloaded and suspected the budget review was the cause.
- **Diagnosis:**
  - a two-week map of the process showed the budget review took about forty minutes of active time per application;
  - applications spent a median of eleven days waiting for a checklist to be returned by the applicant, and the team had no reminder process;
  - sign-offs were batched weekly, which added up to five days of waiting per application;
  - three applications in ten returned to the checklist stage because the applicant had submitted the wrong template.
- **Actions:**
  1. The team introduced a template check at submission, so wrong templates were rejected immediately.
  2. A reminder was set at two working days of no response from the applicant.
  3. Sign-offs moved from weekly batches to twice-daily review.
  4. The budget review was left as it was, because it caught real errors.
- **Result:** the team tracked elapsed time against the original map. Median elapsed time fell substantially over the following quarter (illustrative figures); the budget review continued to catch errors.
- **Side effects and caveats:** the template check was unpopular with applicants at first; some applicants submitted at the last minute to avoid rejection.
- **Lesson:** the problem the leader suspected was not the one that consumed the time. The map changed the decision about where to act.

---

## Observing without distorting the work

Observation is the most revealing source of evidence and the easiest to spoil. A few practices keep it honest.

- **Say what is being mapped, and why** — people who understand that the aim is the process, not their performance, tend to show what they actually do.
- **Observe complete cycles** — watch one process from trigger to output, even if it takes days; a partial observation gives a partial map.
- **Ask about the last occurrence, not the typical one** — "walk me through the last request you handled" elicits concrete steps; "what do you usually do?" elicits the ideal.
- **Ask about interruptions** — a question such as "what did you stop doing to do this?" surfaces the hidden costs of switching.
- **Record the waiting explicitly** — when someone is waiting for a reply, note who, for what, and for how long.
- **Keep observation short per session** — long sessions tire the observer and the observed; several short sessions on different days show variation better.
- **Check the record with the person** — read back the sequence and ask what is missing.

**Mapping informal work**

Much of the real route through a process runs through channels that no system records.

- **Side conversations** — a quick message or a corridor question that unblocks a step.
- **Personal shortcuts** — a saved template, a private spreadsheet or a remembered workaround.
- **Expertise lookups** — the step where one person is always asked because only they know the answer.
- **Escalation by habit** — cases routed upward because nobody has been authorised to decide them.

These are often the most informative parts of a map. They show where knowledge is concentrated, where authority is unclear and where a workflow depends on a single person.

> **Key point:** an informal channel is evidence of an unmet need. Before it is removed or automated, the need behind it should be named.

## Common mapping errors

- **Mapping the ideal, not the real** — drawing the process from the policy document.
  - A procedure describes the steps its authors intended; adjustments made under pressure stay invisible until someone observes them, and the same gap appears in offices.
- **Ignoring informal channels** — the real route runs through a direct message or a hallway conversation.
- **Leaving out waits** — maps of active steps alone make the process look faster than it is.
- **Too granular** — a map of every click obscures the decisions and handoffs.
- **Too coarse** — a single box labelled "review" hides the reasons for delay.
- **Mapping a single exception** — a map built from one unusual case describes an exception, not the routine.

> **Watch out:** the act of observing can change the process. People who know they are being timed often tidy the sequence. Long observation periods and recorded traces reduce this effect.

---

## Keeping the map accurate

- **Version it** — record the date and the people who validated it.
- **Re-map after change** — a process changed without re-mapping cannot show whether the change worked.
- **Keep the owner in the loop** — the person who does the work notices drift first.
- **Protect the record** — personal activity logs may contain sensitive detail about colleagues and clients. Limit who sees them and keep only what the analysis needs.

**Figure 5.** The cycle that keeps a process map accurate over time.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    P["Define the process<br/>trigger, output, people"] ==> O["Observe and log<br/>over a representative window"]
    O ==> D["Draw the swimlane map"]
    D ==> V["Validate with the<br/>people who do the work"]
    V ==> M["Measure elapsed and active time"]
    M ==> F["Version and date the baseline"]
    F ==> C{"Has the process<br/>changed?"}
    C -- "yes" --> P
    C -. "no, keep monitoring" .-> F
    V -.-> D

    class P,O key
    class D,V core
    class M key
    class F good
    class C caution
```

---

## Open Questions

- **How much mapping effort is proportionate?**
  - Few studies compare the cost of mapping with the value of the changes it enables.
- **Can traces replace observation for knowledge work?**
  - Digital traces capture timing but not thinking; how much of the thinking matters to the map is unclear.
- **How stable are individual maps?**
  - A process can vary a great deal from week to week; the number of days needed for a reliable baseline is not well established.

---

## Summary

- A **process map** shows steps, actors, decisions, handoffs, documents and waiting time as the process is actually carried out.
- Map the **process**, the repeatable unit between a trigger and an output, rather than an unusual day.
- Combine **self-report, observation and system traces**; each has characteristic blind spots.
- Survey and recall estimates of working time tend to overstate hours compared with diaries; the size of this bias is disputed.
- Use a **swimlane** map for most personal and team processes; use **BPMN** or **value stream mapping** when the context demands it.
- Read the map for the **critical path**, **handoffs**, **rework loops**, **value versus overhead** and **fragile points**.
- **Process cycle efficiency** (active time ÷ elapsed time) shows how much of a process is spent working rather than waiting.
- The map is a hypothesis until it is checked, versioned and re-drawn after change.

---

## Self-Check

1. What is the difference between a day, an activity, a process and a step, and which is the most useful unit for mapping?
2. Why is a map built from the policy document likely to mislead?
3. Compare self-report, observation and system traces on one strength and one blind spot each.
4. Why might a manager's estimate of how long a process takes differ from a logged estimate?
5. Choose the start and end points of a process you know, and justify each boundary.
6. What does a swimlane map show that a plain flowchart does not?
7. A process has three hours of active work and fifteen hours of elapsed time. Calculate its process cycle efficiency and explain what it implies.
8. Why is a long wait not always waste?
9. Describe the minimum evidence you would want before concluding that a review step is the bottleneck.
10. A team member objects that mapping is "surveillance". How would you answer, and what safeguards would you adopt?
11. Why is it useful to re-map a process after a change?
12. In the grant example, why was the budget review left unchanged even though it took time?

### Answer Key

1. A day is everything one person does; an activity is a block of related work; a process is a repeatable sequence from a trigger to an output; a step is one action. The process is the most useful unit because it repeats, can be timed and has handoffs.
2. The policy describes the intended process. Real work includes workarounds, informal requests, rework and waiting that the document does not record, so the map would describe the intended process rather than the one people actually run.
3. Self-report captures intentions and reasons but suffers recall bias. Observation shows the real order and interruptions but changes behaviour and covers a short period. System traces give accurate timestamps and volumes but miss offline conversations and thinking time.
4. Estimates are reconstructions shaped by memorable events and by what the person thinks should happen. A log records the actual sequence and durations, including small interruptions that are easily forgotten.
5. Answers will vary. A good answer names a trigger the person can observe, such as a request arriving, and an output that can be checked, such as a file being sent, and explains why earlier or later work belongs or does not belong to the process.
6. A swimlane map assigns each step to an actor in a lane, so handoffs appear as lines crossing between lanes. A plain flowchart shows the sequence but not who does each step or where work changes hands.
7. Process cycle efficiency is 3 ÷ 15 = 20 per cent. Eighty per cent of the elapsed time is waiting, queuing or moving between people, so the process is dominated by delay rather than effort.
8. A wait can be a deliberate quality check, a period in which information is gathered, or a time for reflection. Its value depends on what it prevents or enables; the map shows the wait, but the purpose has to be judged separately.
9. Evidence should include timed observation or logs of the review step, data on how often the review changes the output, the queue length before review, and a comparison with the time spent on other steps. Without this, the review may be slow for reasons outside it.
10. Mapping describes the process, not the person; the aim is to change work, not to rate individuals. Safeguards include agreeing the purpose with the team, limiting access to raw logs, aggregating results, keeping only the detail the analysis needs and involving the team in validating the map.
11. Without a re-map, there is no evidence that the change altered elapsed time, handoffs or rework. Re-mapping also reveals new bottlenecks that the change may have moved.
12. The budget review took about forty minutes per application and caught real errors. Removing it would have saved little time and risked quality, so the actual sources of delay, the checklist return and batched sign-offs, were the right targets.

---

## Glossary

| Term | Meaning |
|---|---|
| Activity | A block of related work within a day. |
| Active time | The time someone is actually working on a process output. |
| BPMN | Business Process Model and Notation, a standard for formal process diagrams. |
| Elapsed time | The total time from a process trigger to its output, including waits. |
| Handoff | A point at which work passes between people or systems. |
| Process | A repeatable sequence of steps from a trigger to an output. |
| Process cycle efficiency | Active time divided by elapsed time. |
| Process map | A structured picture of how a process is actually carried out. |
| Rework loop | A path on which work returns to an earlier step. |
| Step | A single action by one person or system. |
| Swimlane | A lane in a process map that groups the steps of one actor. |
| Trace | A digital record of activity, such as a timestamp or ticket history. |
| Value stream mapping | A lean method that compares active and elapsed time along a flow of work. |
