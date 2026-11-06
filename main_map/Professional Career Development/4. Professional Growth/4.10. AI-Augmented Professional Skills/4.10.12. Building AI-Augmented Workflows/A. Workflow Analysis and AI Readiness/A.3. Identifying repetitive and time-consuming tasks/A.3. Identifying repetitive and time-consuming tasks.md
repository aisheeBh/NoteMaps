# A.3. Identifying repetitive and time-consuming tasks

Every Monday an HR business partner opens the leave system, copies each request into a planning spreadsheet, checks it against the team calendar and sends a reply to the employee. The task takes twenty minutes and happens forty times a month. It is repetitive and it is time-consuming.

Yet the partner has never counted it, and when asked what takes up her week she describes "employee relations" and "strategic workforce planning". The hours are real, but they are invisible because each occurrence is small and familiar. Finding the tasks that repeat and consume time is the first step toward deciding where AI could help, and it begins with counting.

> **Definition — Repetitive task:** a task performed again and again with the same structure, the same kind of input and the same kind of output.

> **Definition — Time-consuming task:** a task that uses a large share of a person's active or elapsed time, measured across all its occurrences.

**Why this matters**

- Most of the time that professionals experience as "admin" is made of many small repetitions, not of one large task.
- Repetition is easy to notice in a single task and hard to notice across a week, so the total cost is usually underestimated.
- A task can be time-consuming without being repetitive, and repetitive without being time-consuming. The two properties call for different responses.
- Identification is not the same as suitability. A task can be repetitive and still unsuitable for AI, and a task that is not repetitive can still be a good candidate. Judging suitability belongs to a later stage.

---

## Repetition, time and routine

Three ideas are often confused. Keeping them separate makes the identification process cleaner.

- **Repetition** — how often the same pattern recurs.
  - Measured by occurrences per week or month.
- **Time** — how much active or elapsed time each occurrence takes, and how much time the task takes in total.
  - Measured as minutes per occurrence and hours per month.
- **Routine** — the degree to which the task follows explicit, codifiable rules.
  - *e.g.* a leave request that is approved when balances and calendar conflicts are within stated limits.

A task can score high on one dimension and low on another. A quarterly board paper is time-consuming but rare. A password reset is repetitive and quick. A rule-driven reconciliation is repetitive, time-consuming and routine. A negotiation with a difficult supplier is time-consuming and non-routine.

> **Key point:** repetition tells you the task recurs; time tells you it matters in aggregate; routine tells you whether the work is shaped by rules. Only the first two are needed for identification.

### Why routine matters as a lens

**Study card — Autor, Levy and Murnane (2003)**

- **Question:** how did computerisation change the mix of tasks performed by workers in the United States?
- **Approach:** the authors classified occupations by the tasks they involve and examined how changes in computer capital related to changes in the use of labour across task types.
- **Finding:**
  - computer capital was associated with less labour in **routine** tasks, whether manual or cognitive, which follow explicit rules;
  - it was associated with more labour in **non-routine** cognitive tasks such as problem-solving and interpretation.
- **Caveat:** the study is about aggregate labour demand over decades, not about individual tasks or generative AI. It offers a lens, not a prediction for a given job. The paper's own estimates of how much of the wage shift it explains differ between its working-paper and published versions, so they should not be quoted without checking.

> **Key point:** routine tasks are where automation has historically been most easily substituted. Routine is a reason to look more closely, not proof that a task is unimportant.

> **Watch out:** a routine task can carry high stakes. A rule-driven payroll check can be automated and still needs an accountable reviewer. Routine describes how the work is shaped, not how much it matters.

---

## Signals of repetition

Repetition is visible in the work itself if one knows what to look for.

- **Templates** — the same document is opened, filled and sent repeatedly.
  - *e.g.* weekly status emails, offer letters, client summaries.
- **Re-keying** — data is copied from one system into another.
  - *e.g.* a ticket's details typed into a spreadsheet and then into a report.
- **Searching for the same thing** — information is retrieved again and again from the same places.
  - *e.g.* the current price list, the policy clause for refunds.
- **Answering the same question** — a colleague or customer asks a question whose answer is already written down.
- **Chasing** — status is requested and chased on a regular cycle.
  - *e.g.* asking for timesheets, asking for approvals.
- **Formatting and reformatting** — output is restyled to fit a new audience or template.
- **Reconciliation** — two sources are compared and differences are resolved by hand.
- **Summarising the same material** — the same documents are read and condensed for each recipient.

> **Mnemonic — "TRACS":** Templates, Re-keying, Answering, Chasing, Summarising — five common signs of repetition at work.

---

## Signals of time consumption

Time-consumption is less visible. A task can look brief while its total cost is large.

- **Frequency multiplied by duration** — a five-minute task performed forty times a month costs over three hours.
- **Waiting** — elapsed time spent waiting for inputs, approvals or replies. Active time may be small while the process is slow.
- **Context switching** — each interruption costs time to recover from, beyond the time of the interruption itself.
- **Rework** — time spent correcting earlier output.
- **Searching and verifying** — time spent confirming facts that have not changed since the last check.

> **Formula — Monthly hours for a recurring task:** occurrences per month × active minutes per occurrence ÷ 60.
> *Worked example (illustrative):* a leave check of 40 requests a month at 12 active minutes each is 40 × 12 ÷ 60 = **8 hours** of active work, before any waiting or reply time is counted.

---

## A method for identifying candidates

### Step by step

1. **Log for a representative period** — at least two working weeks, so that busy and quiet periods are both captured.
2. **Record each occurrence** — the task name, the start and end time, the number of times it was repeated in the session and any interruption.
3. **Tally the occurrences** — count how often each task type occurs per week and per month.
4. **Calculate monthly hours** — multiply occurrences by average active minutes and divide by sixty.
5. **Classify the task** — ask whether it is repetitive (same pattern recurs), time-consuming (large share of hours) and routine (governed by explicit rules).
6. **Rank by hours** — list the tasks by monthly hours, not by how annoying they feel.
7. **Check against value** — for each high-ranking task, ask whether the time it consumes buys anything the organisation values.
8. **Hand the list on** — the candidate list becomes input to later judgements about suitability and priority.

> **Remember:** a log built from memory is a set of impressions. A log built from timestamps, even rough ones, is evidence.

### Classifying what the log shows

| Attribute | Repetitive task | Time-consuming task | Routine task |
|---|---|---|---|
| Defining question | Does the same pattern recur? | Does it use a large share of hours? | Do explicit rules decide the output? |
| Typical measure | Occurrences per month | Monthly hours, including waiting | Share of decisions governed by rules |
| Example | Leave request acknowledgements | Quarterly board packs | Payroll reconciliation against a rate table |
| Can be both? | Yes, when frequent and long | Yes, when frequent and long | Yes, but only the rules-based part |
| Main risk if ignored | Cumulative cost stays hidden | Large effort spent on low-value work | Errors slip through when repetition is treated as trivial |

**Figure 1.** Placing tasks by how often they recur and how long each occurrence takes (illustrative positions).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111','quadrant1Fill':'#FFFFFF','quadrant2Fill':'#F2F2F2','quadrant3Fill':'#FFFFFF','quadrant4Fill':'#F2F2F2'}}}%%
quadrantChart
    title Recurring tasks by frequency and duration (illustrative positions)
    x-axis Rare --> Frequent
    y-axis Short per occurrence --> Long per occurrence
    quadrant-1 Frequent and long
    quadrant-2 Rare and long
    quadrant-3 Rare and short
    quadrant-4 Frequent and short
    Leave request replies: [0.85, 0.25]
    Quarterly board pack: [0.1, 0.85]
    Invoice matching: [0.7, 0.6]
    Password resets: [0.8, 0.12]
    Supplier negotiation: [0.2, 0.9]
```

> **Key point:** the upper-right quadrant is where hours accumulate fastest. The lower-right quadrant hides the most surprise, because frequent short tasks are individually invisible; the upper-left holds rare, long tasks that seldom repeat often enough to justify attention on repetition grounds.

---

## Estimating active time without a stopwatch

Timing every occurrence is not always practical. Several cheaper methods give usable estimates.

- **Time-boxed sampling** — time a few occurrences of each task in full, across different days, and use the median rather than the best case.
  - Record the spread as well as the middle: a task that takes five minutes most times and forty minutes twice a month has a different cost profile from one that always takes twelve.
- **Touch counting** — count how many times a task is opened, switched to or resumed in a session. A task touched fifteen times in an hour has a hidden cost that a single duration estimate would miss.
- **Output counting** — count the finished units, such as invoices checked or requests answered, and divide the total active time by that count.
- **Anchoring to the calendar** — compare blocks in the calendar with the logged total for the same day. Large differences show where unlogged work is hiding.
- **Asking the recipient** — the person who receives an output can estimate how long it takes to correct or check, which exposes costs the producer does not see.

> **Watch out:** estimates given from memory fall into two traps. Frequent tasks feel shorter than they are, and tasks that cause frustration feel longer. Samples recorded at the time are more reliable than either.

> **Key point:** precision matters less than consistency. A rough, repeatable measure that is applied to every task gives a better ranking than a precise measure applied to a few.

## Hidden repetition

Some of the most time-consuming work is not a named task. It is repetition hidden inside other work.

- **Clarification loops** — the same question is asked and answered by email several times before the work can start.
- **Context rebuilding** — the same background is reconstructed from memory each time a task is restarted after an interruption.
- **Duplicate entry** — the same fact is recorded in two or three systems because they do not share data.
- **Defensive checking** — a person re-checks work they already checked, because the check is not recorded.
- **Message triage** — the same kinds of message are read, sorted and redirected many times a day.

**Figure 2.** How hidden repetition accumulates inside ordinary work.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    W["Task starts"] ==> Q{"Missing input<br/>or unclear instruction?"}
    Q -- "yes" --> C["Clarification email<br/>and wait for reply"]
    C -.-> Q
    Q -- "no" --> E["Re-key data<br/>into a second system"]
    E ==> R{"Previously checked<br/>and unrecorded?"}
    R -- "yes" --> K["Check again<br/>to be safe"]
    K -.-> R
    R -- "no" --> D["Output produced"]

    class W core
    class Q,R key
    class C,K caution
    class E detail
    class D key
```

> **Watch out:** hidden repetition rarely appears in a task list because it is not treated as a task. Logging at the level of the whole working session, with interruptions recorded, is the only reliable way to see it.

---

## Worked example (illustrative): a week of an HR partner's time

**Situation:** the partner logs her week in short entries, with each entry naming the task and the active minutes.

**Tally (illustrative figures):**

| Task | Occurrences in the week | Active minutes each | Weekly hours | Monthly hours (×4.3) |
|---|---|---|---|---|
| Leave request processing | 9 | 12 | 1.8 | 7.7 |
| Chasing timesheet approvals | 6 | 8 | 0.8 | 3.4 |
| Policy questions from managers | 11 | 6 | 1.1 | 4.7 |
| Reconciling absence data | 1 | 150 | 2.5 | 10.8 |
| Strategic workforce planning | 1 | 300 | 5.0 | 21.5 |

- **Reading the table:** the largest single block is planning, which is rare and valuable. The reconciliation is once a week but consumes as much time as a day's leave processing. The policy questions are individually trivial and collectively significant.
- **Identification outcome:** three candidates appear: leave processing (repetitive and rule-governed), chasing approvals (repetitive and waiting-dominated) and policy questions (repetitive and answerable from written policy).
- **Not a candidate on this evidence:** the planning work, which is time-consuming but rare and high in judgement.

> **Watch out:** a week is short. A monthly seasonal peak, such as year-end reviews, can change the ranking. Two weeks of logs is a minimum, and the peak periods should be sampled deliberately.

**Figure 3.** Classifying a logged task into a candidate category.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    T["Logged task"] ==> R{"Recurs with the same structure<br/>at least monthly?"}
    R -- "no" --> X["Not a repetitive candidate<br/>judge on time alone"]
    R -- "yes" --> H{"Monthly hours above<br/>the agreed threshold?"}
    H -- "no" --> L["Low priority<br/>track, do not rank high"]
    H -- "yes" --> U{"Governed by explicit<br/>rules?"}
    U -- "yes" --> CA["Candidate: rules-based<br/>repetitive work"]
    U -- "no" --> CB["Candidate for support<br/>judgement-heavy repetitive work"]

    class T core
    class R,H,U key
    class X,L detail
    class CA good
    class CB caution
```

---

## Judging time against value

Not all time-consuming work should be reduced. The identification step should separate three kinds of time.

- **Value-creating time** — work that changes the output in a way the recipient would notice or pay for.
- **Necessary overhead** — work that is required by rules, audit or safety, even though it creates no direct value.
- **Waste** — work that repeats, duplicates or corrects avoidable errors.

> **Definition — Necessary overhead:** work that does not change the substance of an output but is required by a rule, a control or a safety obligation.

- Value-creating time is rarely a good target for removal; it may be a good target for support.
- Necessary overhead should be redesigned rather than removed, because the control it serves still matters.
- Waste is the usual target for identification and usually the easiest to justify.

> **Key point:** the most useful question for each high-ranking task is not "how long does this take?" but "what would be lost if this stopped?"

**Figure 4.** Separating value-creating time, necessary overhead and waste.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    T["Time-consuming task"] ==> V{"Does it change the output<br/>in a way the recipient values?"}
    V -- "yes" --> VC["Value-creating time<br/>support it, do not cut it"]
    V -- "no" --> O{"Required by a rule,<br/>control or safety duty?"}
    O -- "yes" --> NO["Necessary overhead<br/>redesign, keep the control"]
    O -- "no" --> W["Waste<br/>primary target for removal"]

    class T core
    class V,O key
    class VC good
    class NO key
    class W caution
```

---

## Case study (illustrative): a customer-support team's ticket triage

- **Situation:** a support team of twelve agents handles about two thousand tickets a month. Managers believe that complex problems take most of the time.
- **Problem:** response times are rising, and agents report that they are "always answering the same things".
- **Diagnosis:**
  - a two-week log, using timestamps and short tags, showed that 38 per cent of tickets matched one of six standard questions (illustrative figures);
  - each standard answer took about four minutes to find and write, but with the context-rebuilding after each interruption, the average was closer to nine;
  - complex tickets were fewer than expected and mostly waited for specialists, not for agents;
  - agents spent about forty minutes a day re-entering the same customer details into two systems.
- **Actions:**
  1. The six standard answers were written as reviewed templates.
  2. The duplicate entry was removed by linking the two systems, which the team had previously assumed was impossible.
  3. Complex tickets were routed directly to the specialist queue, with the wait measured.
- **Result:** first-response time fell, and agents reported less fatigue; the specialist queue became the new bottleneck, which the team then addressed separately (illustrative figures).
- **Side effects and caveats:** template answers were occasionally used where the customer's situation differed; a review rule was added to catch this.
- **Lesson:** the team's impression of where time went was wrong in the direction the log predicted. Identification corrected the impression before any tool was chosen.

---

## Common errors in identification

- **Counting only what is visible** — tasks in the calendar are logged, while the constant messaging, rechecking and tab-switching are not.
- **Measuring averages only** — the average hides the distribution; a task that is usually quick and occasionally very slow needs a separate note of the slow cases.
- **Trusting recall** — people overestimate frequent tasks they dislike and underestimate tasks they do quickly and often.
- **Confusing busy with important** — a task can fill the day without affecting the outcomes that matter.
- **Ignoring the people downstream** — a task that takes ten minutes for one person may take an hour in aggregate for the people who receive its output.
- **Identifying a broken process** — a repetitive task may be a symptom of a process problem; fixing the process may remove more time than any tool.

> **Watch out:** a candidate that is removed by fixing the process is not a failure of identification. It is an earlier and cheaper solution, and it should be recorded as one.

---

## Keeping the list honest

- **Date the log** — repetition and time change with seasons, staffing and systems.
- **Recheck the ranking** — after any change, recalculate monthly hours rather than assuming the ranking holds.
- **Involve the people doing the work** — they know which repetitions are hidden.
- **Separate the list from judgements of people** — the list shows tasks, not performance. Logs that name individuals can damage trust and bias the entries.

**Figure 5.** The cycle that keeps an identification list current.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000

    L["Log for two weeks<br/>with timestamps"] ==> T["Tally and rank<br/>by monthly hours"]
    T ==> V["Check each top task<br/>against value"]
    V ==> C["Change the process<br/>or support the task"]
    C -.-> R["Recalculate after<br/>each month"]
    R -.-> L

    class L,T key
    class V core
    class C good
    class R key
```

---

## Open Questions

- **How much logging is enough?**
  - Short logs miss periodic work; long logs burden the people doing them. The minimum reliable period is not well established for knowledge work.
- **Do tasks that repeat for a reason lose value when the reason is removed?**
  - Some repetition is a quality check; removing it can shift risk without anyone noticing.
- **How should waiting time be weighted?**
  - Waiting is real elapsed cost, but it is not labour in the same sense; measures that combine the two are still debated.
- **Are task categories stable over time?**
  - The routine and non-routine line has moved as technology has changed, and it may continue to move.

---

## Summary

- **Repetitive** tasks recur with the same structure; **time-consuming** tasks use a large share of hours across all occurrences; **routine** tasks are governed by explicit rules.
- Identification uses **occurrences, minutes per occurrence and monthly hours**; the monthly formula is occurrences × minutes ÷ 60.
- The signs of repetition include **templates, re-keying, answering, chasing and summarising**.
- Time-consumption includes **waiting, context switching, rework and verification**, not only active work.
- **Hidden repetition** — clarification loops, duplicate entry and unrecorded rechecking — often costs more than the named tasks.
- Autor, Levy and Murnane's work on **routine and non-routine tasks** offers a useful lens, but it describes aggregate change, not individual jobs.
- Separate **value-creating time**, **necessary overhead** and **waste** before choosing a target.
- A candidate list is evidence for later judgement, not a decision about AI.

---

## Self-Check

1. Define repetitive and time-consuming tasks, and give one example of a time-consuming task that is rare, and one of a repetitive task that is quick.
2. What is the difference between repetition and routine? Give a task that is routine but not repetitive.
3. Calculate the monthly hours for a task that occurs 25 times a month and takes 9 active minutes each.
4. List four signs of repetition and explain how each could be found in a week's log.
5. Why does waiting time matter in identification even when active time is small?
6. Describe the Autor, Levy and Murnane finding and state one reason it cannot be applied directly to a single job.
7. Why is a log built from timestamps more reliable than a list written from memory?
8. Explain the difference between necessary overhead and waste, and give an example of each.
9. A task appears in the upper-left quadrant of a frequency and duration chart. What does that tell you, and what might it miss?
10. How might hidden repetition appear in a customer-support team, and why would it be missed by a task list?
11. A manager wants to remove a compliance check because it is repetitive. What questions should be answered first?
12. Why might fixing a process remove more time than automating a task within it?
13. Design a logging protocol for one week that captures both active and waiting time without overburdening staff.

### Answer Key

1. Repetitive: recurs with the same structure and kind of input and output, such as a weekly status email. Time-consuming: uses a large share of hours across occurrences. A quarterly board pack is time-consuming but rare, so it does not accumulate much repetition; a password reset is repetitive and quick.
2. Repetition is about recurrence; routine is about whether explicit rules shape the output. A one-off tax calculation governed by rules is routine without being repetitive, if it is performed once.
3. 25 × 9 ÷ 60 = 3.75 hours of active work per month.
4. Templates (the same document is filled repeatedly), re-keying (the same data typed into a second system), answering (the same question recurs in messages), chasing (status requests appear on a regular cycle). In a log, each shows as repeated entries with the same task label and similar durations.
5. Waiting is elapsed cost to the process and to the people waiting for output. A task with five minutes of active work and two days of waiting may be the slowest step in the process, which an active-time count would miss.
6. Computer capital was associated with less labour in routine tasks and more in non-routine cognitive tasks. It describes aggregate labour demand across industries over time; it does not predict the fate of a given job or the effect of generative AI on a particular task.
7. Timestamps record what happened, while memory reconstructs it, usually favouring memorable events and frequent tasks. Rough timestamps still provide a check that a list from memory cannot.
8. Necessary overhead is required by a rule, control or safety obligation and should be redesigned rather than removed; for example, a second-signature control. Waste repeats, duplicates or corrects avoidable errors; for example, re-keying the same data into two systems.
9. Upper-left means rare and long per occurrence. Each occurrence matters, but because it seldom recurs, its total is modest, and it may be valuable work that should be supported rather than cut. The chart misses peaks in timing, waiting time and any repetition hidden inside the task.
10. Repeated clarification emails, rebuilding context after interruptions and rechecking work with no recorded check all occur inside broader tasks. A task list records "answer customer queries" as one item and so hides the repetition inside it.
11. Why is the check there (what risk or obligation it serves), what happens if it is removed, whether it catches errors that matter, whether its repetition is a symptom of a process problem, and who is accountable for the outcome.
12. A process that creates unnecessary handoffs, duplicated entry or rework will continue to create those costs whatever tool is applied to one step. Removing the cause removes every downstream repetition, while automating a step may only speed up the symptom.
13. A good protocol records each task with start and end times and a waiting marker, for at least two working weeks; uses a short tag set; takes under two minutes per entry; allows a summary at the end of the day; and is kept anonymous in analysis. Answers can vary; the key is that waiting and active time are recorded separately.

---

## Glossary

| Term | Meaning |
|---|---|
| Active time | Time spent working on a task's output, as opposed to waiting. |
| Context switching | The cost of stopping one task and resuming another. |
| Hidden repetition | Recurring work inside other work that is not recorded as a task. |
| Monthly hours | Occurrences per month multiplied by active minutes per occurrence, divided by sixty. |
| Necessary overhead | Work required by a rule, control or safety obligation that does not change an output's substance. |
| Non-routine task | A task whose output is not fully specified by explicit rules. |
| Occurrence | One instance of a recurring task. |
| Repetitive task | A task performed again with the same structure and kind of input and output. |
| Routine task | A task whose output is governed by explicit, codifiable rules. |
| Time-consuming task | A task that uses a large share of hours across all its occurrences. |
| Waste | Work that repeats, duplicates or corrects avoidable errors. |
| Waiting time | Elapsed time in which a task is blocked by a missing input, approval or reply. |
