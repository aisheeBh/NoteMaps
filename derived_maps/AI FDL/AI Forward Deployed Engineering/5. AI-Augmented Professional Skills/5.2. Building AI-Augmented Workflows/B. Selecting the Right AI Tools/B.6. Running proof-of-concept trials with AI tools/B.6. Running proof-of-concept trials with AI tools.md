# B.6. Running proof-of-concept trials with AI tools

A vendor runs a polished demonstration. The drafting assistant produces a neat summary of a client report in forty seconds, and the room agrees it is impressive. Two weeks later the team holds a meeting, everyone says the tool was "helpful", and nobody can say whether work got faster, whether the output was right, or whether anyone would keep using it. 

The demonstration showed what the tool can do on a chosen input. A proof-of-concept trial is meant to answer a different question: does this tool improve *our* work, on *our* tasks, by enough to justify the cost and risk?

> **Definition — Proof-of-concept trial:** a time-limited, deliberately scoped test of an AI tool on real tasks, designed in advance to answer a named decision question with agreed measures and a comparison.

**Why it matters**

- Most of the money and attention in AI adoption goes to tools that were approved on the strength of a demonstration.
- A trial that is not designed in advance tends to find what its sponsors hope to find.
- Good trial design separates the tool's effect from novelty, enthusiasm, the skill of the person using it and the difficulty of the chosen tasks.
- A clear stop rule protects the team from spending months on a tool that has already failed its test.

---

## Demonstration, Proof of Concept, Pilot and Rollout

These four stages answer different questions. Confusing them is the most common planning error.

| | Demonstration | Proof-of-concept trial | Pilot | Rollout |
|---|---|---|---|---|
| Question | What can the tool do? | Can it work for us on a defined task? | Does it work at small scale, with real users and real support? | How do we run it across the organisation? |
| Inputs | Vendor-chosen examples | Our tasks, selected for representativeness | Live work of a defined group | Everything in scope |
| Comparison | None | Against our current method | Against the current method or a control group | Monitored against targets |
| Duration | Minutes to hours | Days to a few weeks | Weeks to a quarter | Ongoing |
| Decision | Whether to look further | Whether to pilot | Whether to scale, adapt or stop | How to sustain |

> **Key point:** a proof-of-concept trial should be the cheapest test that can change a decision. If no decision depends on the result, it is a demonstration with a longer timetable.

---

## Planning Before the First Task

### Write the decision down

Before the tool is opened, the team should record five things.

- **The decision question** — for example, "Should the reconciliation team adopt the tool for supplier invoices?"
- **The hypothesis** — what should change if the tool is useful, stated so it could be false.
- **The measures** — the quantities that will be compared, defined precisely enough that two people would calculate them the same way.
- **The thresholds** — the amount of improvement that would justify adoption, and the amount of harm that would stop it.
- **The stop rules** — conditions under which the trial ends early, such as a data-protection problem, a quality failure or no use after two weeks.

> **Remember:** thresholds set after the results are known are rationalisations. Write them before the first task starts.

### Choose tasks that represent the work

- **Sample real work** — use tasks drawn from the normal queue, not the easiest or the most interesting.
- **Include hard cases** — ambiguous inputs, exceptions and long items, because most of the cost sits there.
- **Fix the task set** — decide the list before the trial, so that results cannot be cherry-picked afterwards.
- **Match the users** — include people with different experience levels, since skill changes the effect of most tools.

> **Watch out:** a trial with three tasks chosen by the vendor, or by the most enthusiastic user, measures the best case. It does not measure the team's typical case.

### Set the comparison

A trial without a comparison can show that work was done, not that the tool caused it to be done faster or better.

- **Baseline** — measure the current method on the same kind of tasks, before or alongside the trial.
- **Allocation** — assign tasks or people to the tool and to the current method in a way that does not depend on which tasks look easy.
  - Random allocation of individual tasks is the strongest option where it is practical.
  - Alternating conditions across people (a crossover design) controls for individual skill, but it needs a washout period so that learning from one condition does not contaminate the other.
- **Sample size** — small trials can show large, striking differences by chance. Report the number of tasks and users, and treat very small samples as signals to investigate rather than as proof.

---

## What to Measure

Measures should cover the whole path from input to outcome, not only the moment the output appears.

- **Activity time** — time to produce the output, measured with a clock, not estimated afterwards.
- **Review and correction time** — time spent checking, fixing and re-doing the output. This is often the largest hidden cost.
- **Quality** — rated by reviewers who do not know which condition produced the work, against a written rubric.
- **Error rate** — factual errors, omissions and rule breaches, counted in the same way for both conditions.
- **Rework rate** — the share of outputs that had to be returned to the author.
- **Adoption** — whether people used the tool when they were free to choose, measured from logs where possible.
- **Cost** — licence, setup, training and support time, compared with the value of the measured change.
- **Perception** — what users believe about speed, usefulness and ease. Record it, but never use it as a substitute for the measures above.

> **Key point:** the most reliable measures are the **cheapest to observe honestly**: clock time, blind quality ratings and error counts. Self-report is useful, but it is a different kind of evidence.

**Figure 1.** The layers of measurement, from what people do to what the work achieves.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222

    P["Perception<br/>what users believe"]
    A["Adoption<br/>what users do when free to choose"]
    T["Activity time<br/>clock time to produce output"]
    W["Review and rework<br/>time to check and correct"]
    Q["Quality and errors<br/>blind ratings against a rubric"]
    O["Outcome<br/>cycle time, cost, customer result"]

    P -.-> A
    A ==> T
    T ==> W
    W ==> Q
    Q ==> O

    class P muted
    class A detail
    class T key
    class W caution
    class Q key
    class O good
```

---

## Evidence From Controlled Studies

Three controlled studies of AI assistance illustrate what good trial design reveals. Each is about software or professional work, and each has limits on how far it generalises.

**Study card — Peng, Kalliamvakou, Cihon and Demirer (2023), GitHub Copilot**

- **Paper:** "The Impact of AI on Developer Productivity: Evidence from GitHub Copilot", posted to arXiv in February 2023.
- **Design:** a treatment group with access to an AI pair programmer was compared with a control group without it, on a programming task.
- **Result:** the treatment group completed the task 55.8% faster, as stated in the paper's abstract.
- **Limits:** the result is for the task studied. Its wider applicability depends on the paper's own design and sample, which should be read directly before any generalisation.

> **Watch out:** controlled studies of experienced developers have reported that people's estimates of their own speed can differ from timed measurements, in either direction. The findings are specific to the populations and tools studied, so they are a warning rather than a forecast.

**Study card — Dell'Acqua and colleagues (2023), consultants and a "jagged frontier"**

- **Design:** a field experiment with consultants, some of whom had access to a generative AI assistant and some of whom did not.
- **Result inside the frontier:** on tasks within the assistant's capability, AI users completed more tasks and finished faster.
- **Result outside the frontier:** on a task designed to fall outside what the assistant could do reliably, AI users were less likely to produce a correct answer.
- **Lesson for trials:** the same tool can help and harm depending on the task. A trial that samples only one kind of task cannot know which side of the boundary the team's work falls on.
- **Limits:** this card gives the qualitative pattern only; figures should be taken from the paper itself.

**Figure 2.** A trial design that separates the tool's effect from task difficulty, using random allocation of tasks.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000

    T["Fixed set of real tasks,<br/>listed before the trial"]
    G["Grade each task by expected difficulty"]
    R["Randomly allocate each task<br/>within its difficulty band"]
    C["Condition A<br/>current method"]
    E["Condition B<br/>with the tool"]
    M["Timed, blind-rated output"]
    D["Compare within bands<br/>and report the spread"]

    T ==> G ==> R
    R ==> C
    R ==> E
    C ==> M
    E ==> M
    M ==> D

    class T core
    class G accent
    class R key
    class C detail
    class E key
    class M detail
    class D good
```

---

## Running the Trial

1. **Brief the participants** on the purpose, the measures and what they should record, without telling them the hypothesis they should confirm.
2. **Confirm the data rules** before any real work enters the tool. The permitted data classes and account types must already be approved.
3. **Log everything automatically** where the tool allows it: sessions, time stamps, prompts (under the data rules), and whether outputs were accepted or edited.
4. **Hold the tasks and thresholds fixed.** Do not change the task list or the thresholds mid-trial because early results look weak or strong.
5. **Check in at intervals** for safety, data and workload problems, but keep the measures unchanged.
6. **Run the blind review** after the trial, with reviewers who do not know which condition produced each output.
7. **Analyse against the plan**, reporting the planned measures first and any additional findings second.
8. **Decide** using the decision gate in Figure 3, and record the reasoning.

**Figure 3.** The decision gate at the end of a trial.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S{"Did a stop rule fire?<br/>data, safety or quality failure"}
    H{"Did the planned measures<br/>reach the threshold?"}
    U{"Is the result stable across<br/>task types and users?"}
    ST["Stop<br/>record the reason"]
    AD["Adapt<br/>change the workflow<br/>and re-test"]
    PI["Pilot<br/>with live work and support"]
    NO["Do not adopt<br/>for this task class"]

    S -- "yes" --> ST
    S -- "no" --> H
    H -- "no" --> NO
    H -- "yes" --> U
    U -- "no" --> AD
    U -- "yes" --> PI

    class S,H,U key
    class ST caution
    class AD accent
    class PI good
    class NO caution
```

---

## Phases, Timing and People

A trial needs enough time for the tool to be learned, for measures to settle and for novelty to be separated from the real effect. A common structure has five phases.

- **Set-up** — accounts, permissions, data rules, instructions and baseline measures. Usually days, not weeks.
- **Familiarisation** — participants use the tool on practice tasks that are not measured. This matters because early use mostly measures learning how the tool works.
- **Measured period** — the fixed task set under the allocation rules, long enough to include a spread of task types and short enough to avoid fatigue and shifting priorities.
- **Washout** — where a crossover is used, a gap before the next condition so that learning from one does not carry into the other. Its length should be set in advance and justified.
- **Review and decision** — blind review, analysis against the plan and the decision gate.

**Figure 4.** The phases of a trial, with the one that is not measured shown separately.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222

    S["Set-up<br/>accounts, rules, baseline"]
    F["Familiarisation<br/>practice, not measured"]
    M["Measured period<br/>fixed task set"]
    W["Washout<br/>only if crossover"]
    R["Blind review<br/>and analysis"]
    D["Decision gate"]

    S ==> F ==> M ==> W ==> R ==> D
    F -.-> M

    class S key
    class F muted
    class M core
    class W accent
    class R detail
    class D good
```

> **Watch out:** a familiarisation period that is too short turns the measured period into a learning period, so early results understate the tool. A period that is too long lets novelty become habit and changes the workload being measured.

### Sample size and analysis

- **Count tasks as well as people.** Ten people doing one task each give less information than the same ten people doing ten tasks, because tasks differ in difficulty and people differ in skill.
- **Use paired comparisons** where the design allows: the same task in both conditions, or the same person in both.
- **Report the spread** of times as well as the median, and an interval around the difference where possible. A single figure hides the variation that decides whether a tool is reliable.
- **Do not read subgroup differences from a small trial as findings.** They generate hypotheses for the next test.

### People in the trial

- **Tell participants** what is measured, how individual data is used and who will see it. Settle this before the trial starts.
- **Do not turn the trial into a performance review.** Aggregate measures by condition; do not rank individuals unless the employment process was designed for that and participants agree.
- **Budget the extra work.** Logging, double-running tasks and attending reviews are real costs for participants.
- **Apply the data rules in full.** Trial work involving real data follows the same permitted account types and classes as production work.

## Reading the Results

### Work through the arithmetic

**Worked example (illustrative figures) — invoice coding with and without an assistant**

| | Current method | With the tool |
|---|---|---|
| Tasks per condition | 12 | 12 |
| Median activity time | 60 minutes | 42 minutes |
| Median review and correction time | 4 minutes | 18 minutes |
| Median total time | 64 minutes | 60 minutes |
| Blind-rated quality, mean score out of 10 | 8.1 | 7.9 |

1. **Compare the right totals.** Activity time fell by 18 minutes, but review and correction time rose by 14 minutes, so the total fell by 4 minutes.
2. **Read the quality column.** A small drop in mean quality may matter more than the time saving if errors are costly.
3. **Check the uncertainty.** With twelve tasks per condition, a four-minute difference could easily be chance. The trial supports "further testing" rather than "adopt".
4. **Test the boundary.** Repeat with the hardest decile of invoices before deciding anything about scale.

> **Watch out:** a headline of "the tool saves 30%" often compares activity time alone and omits review. Always ask which time was measured.

> **Remember:** report the planned measures first. Additional findings can suggest the next trial, but they cannot retrospectively rescue a failed one.

### Contested headline figures

Vendor and consultancy reports often publish large claims about returns on AI pilots. Some widely cited reports claim that most pilots show no measurable return. Such headline figures are contested: their samples are often small, and their methods are often questioned. Treat such figures as hypotheses about a population, not as predictions about the team's own trial.

> **Watch out:** a figure from another organisation's pilot tells the team what to test, not what will happen in its own setting.

---

## Why Apparent Gains Mislead

An apparent gain in a trial has several possible sources, and only some of them are the tool.

- **Novelty** — people work harder or more attentively in the first weeks. Measure later in the trial to see whether the gain persists.
- **Task selection** — tasks that were slow in the baseline tend to look faster on retest even with no change, because unusually slow cases are partly chance. Choose tasks in advance and compare like with like.
- **Extra help** — the condition with the tool may have received coaching, attention or a checklist that the other condition lacked.
- **Excluded time** — review, correction and waiting are left out of the timer.
- **Perception** — participants feel faster because the tool produces text quickly, although the total time is unchanged or longer, as some controlled studies of experienced developers have reported.
- **Observation** — people who know they are measured may change how they work.

**Figure 5.** Questions to ask before accepting an apparent gain as the tool's effect.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    A["Apparent gain<br/>in the trial"]
    Q1{"Were tasks fixed before<br/>the trial began?"}
    Q2{"Was the comparison measured<br/>at the same time?"}
    Q3{"Did review and correction<br/>time count in the total?"}
    Q4{"Does the gain persist<br/>after the novelty fades?"}
    G["Plausible tool effect<br/>to test at larger scale"]
    W["Apparent gain only<br/>do not scale on this evidence"]

    A ==> Q1
    Q1 -- "no" --> W
    Q1 -- "yes" --> Q2
    Q2 -- "no" --> W
    Q2 -- "yes" --> Q3
    Q3 -- "no" --> W
    Q3 -- "yes" --> Q4
    Q4 -- "no" --> W
    Q4 -- "yes" --> G

    class A core
    class Q1,Q2,Q3,Q4 key
    class G good
    class W caution
```

## Case Study (Illustrative): A Finance Team's Reconciliation Pilot

- **Situation:** a shared-services finance team of eight people reconciles supplier statements. A tool promises to draft matching notes and flag discrepancies.
- **Problem:** the sponsor wanted a go or no-go decision within one month. The vendor's demonstration showed a fast result on clean data.
- **Plan:** the team wrote the decision question ("Can the tool cut the time to close a supplier reconciliation by at least 20% without increasing unresolved discrepancies?"), selected 40 real statements including 10 difficult ones, and set a stop rule for any data-handling breach.
- **Trial:** each statement was randomly assigned to the current method or the tool, stratified by difficulty. Two reviewers who did not know the condition rated closure accuracy.
- **Result:** activity time fell by about a quarter on routine statements. On difficult statements the tool's notes were often wrong in ways that took longer to find than to fix, and the net time saving disappeared.
- **Diagnosis:** the team had measured activity time for the first two weeks and only added review time after an early-sample reviewer raised a concern.
- **Decision:** adopt for routine statements only, with a mandatory check of every flagged discrepancy. The hard cases stay on the current method until a second trial shows a net gain.
- **Lesson:** the value of a trial lies in measuring the whole path. A decision on the easy cases should not be generalised to the hard ones.

---

## Common Trial Failures

- **Novelty.** Early enthusiasm inflates results; use a time window long enough for the novelty to fade.
- **Sponsor pressure.** People who want the tool to succeed may give it easier tasks or more help.
- **Unequal support.** One condition receives coaching and the other does not.
- **Shifting measures.** Changing the measure after the result is known.
- **Perception substitution.** Presenting satisfaction as proof of speed or quality.
- **Ignoring the cost of review.** Time saved in drafting is lost in checking.

> **Mnemonic — "FAIR":** Fixed tasks, Allocation at random, Independent review, Real work.

---

## Open Questions

- **How long do benefits take to appear?**
  - Some researchers argue that users need many hours before a tool's full benefit shows; short trials may understate or overstate the eventual effect.
- **Which measures predict long-term value?**
  - Immediate speed and quality are easier to measure than retention, skill development and error costs that appear later.
- **Do trials on one task generalise?**
  - The consultant study suggests they may not, because the same tool helped on some tasks and harmed performance on others.
- **How should trials handle tools that change?**
  - A tool may be updated during the trial, which undermines the assumption that the tested tool is the one that will be adopted.

---

## Summary

- A **demonstration** shows what a tool can do; a **proof-of-concept trial** tests whether it helps on defined tasks; a **pilot** tests it at small scale with live work.
- Write the **decision question**, **hypothesis**, **measures**, **thresholds** and **stop rules** before the first task.
- Choose **representative tasks**, including hard cases, and fix the list in advance.
- Compare against a **baseline**, using random or counterbalanced allocation where practical.
- Measure **activity time, review time, blind-rated quality, errors, rework, adoption and cost**; treat perception as a separate kind of evidence.
- **Peng and colleagues (2023)** report a large speed-up on one programming task; controlled studies of developers have found that perceived and measured speed can diverge, and that results depend on task and population.
- The **jagged frontier** finding shows that the same tool can help on some tasks and harm performance on others.
- Analyse the **whole path** from input to outcome; a saving in drafting can vanish in review.
- Decide with a **gate**: stop, adapt, pilot or reject, with the reasoning recorded.

---

## Self-Check

1. Distinguish a demonstration, a proof-of-concept trial, a pilot and a rollout by the question each answers.
2. Why must thresholds be written before the trial begins?
3. Explain why a trial with three vendor-selected tasks is weak evidence.
4. Compare random allocation of tasks with a crossover design, and state the risk each must manage.
5. Why is review and correction time often the most important hidden cost?
6. In the Peng and colleagues study, what was compared, what was reported, and why should the result not be generalised beyond the task studied?
7. What do controlled studies of developers suggest about the gap between perceived and measured speed, and why does that matter for a trial's design?
8. Explain the "jagged frontier" idea and its implication for choosing trial tasks.
9. Using the invoice example, show how a net time saving can disappear. Which figure would you examine first?
10. Why is a small trial's large difference not proof of a stable effect?
11. A sponsor says, "The users loved it, so we should adopt." Identify three ways to test that claim.
12. Design a stop rule for a trial involving confidential client data.
13. A vendor cites a large figure from another organisation's pilot. How should a team use it?
14. You have one month and a team of six. Design a proof-of-concept trial, specifying the decision question, tasks, comparison, measures, thresholds and decision gate.

### Answer Key

1. A demonstration asks what the tool can do on chosen input; a proof-of-concept trial asks whether it helps on defined tasks in the team's own setting; a pilot asks whether it works at small scale with live work and support; a rollout asks how to run it across the organisation.
2. Thresholds chosen after results are known tend to be fitted to those results. Writing them first makes the decision honest and prevents the team from moving the goalposts.
3. The tasks were chosen by the vendor or the most enthusiastic user, so they measure the best case. Three tasks also give almost no basis for estimating variation.
4. Random allocation of tasks distributes difficulty evenly across conditions, but it needs enough tasks. A crossover design lets each person serve as their own comparison, but learning from the first condition may carry into the second, so a washout period is needed.
5. Checking and correcting output can take as long as producing it, and the time often falls to a different person. A trial that measures only activity time overstates the gain.
6. Peng and colleagues compared a treatment group with access to an AI assistant against a control group on a programming task, and reported that the treatment group finished 55.8% faster. The result applies to the task studied; it does not show what happens on other work.
7. Such studies have reported that people's estimates of their own speed can differ from timed measurements, in either direction. A trial must therefore rely on timed measures, not on participants' estimates.
8. Tool capability is uneven across tasks: it can help inside a boundary and harm outside it. Trial tasks should therefore span the range of the team's real work, including tasks near and beyond the boundary.
9. Activity time fell by 18 minutes, but review time rose by 14 minutes, so the total fell by only 4 minutes. Examine the total time first, then the quality figures, because a small quality drop may matter more than the time saved.
10. Small samples produce large chance differences. The difference may not replicate, and its size is likely to be overestimated. The trial should prompt further testing rather than a firm conclusion.
11. Test whether the usage logs show voluntary repeated use; compare the timed measures with the satisfaction data; ask whether satisfied users also produced accurate work, using blind review.
12. Example: stop immediately if any data leaves the approved environment, if a confidential item is entered into an unapproved account, or if an access log shows a permission failure. Record the event, notify the data owner and do not resume without an approved fix.
13. Treat the figure as a hypothesis to test in the team's own setting. It indicates what to measure and what effect size might be plausible, but not what the team will achieve.
14. Example: decision question on whether to pilot for one team's routine reports; fixed set of 30 real reports including 8 hard ones; random allocation within difficulty bands; measures of time, review time, blind-rated quality and adoption; threshold of a net 15% time saving with no drop in quality; stop rules for data breaches and quality failures; decision gate with stop, adapt, pilot or reject.

---

## Glossary

| Term | Meaning |
|---|---|
| Baseline | The measured performance of the current method, used for comparison. |
| Blind review | Assessment of output by reviewers who do not know which condition produced it. |
| Crossover design | Each participant experiences more than one condition, in sequence. |
| Decision gate | A predefined point at which the trial's results lead to a stop, adapt, pilot or reject decision. |
| Demonstration | A showcase of a tool on examples chosen by its provider. |
| Jagged frontier | The uneven boundary of what an AI tool can do reliably across different tasks. |
| Pilot | A test of a tool at small scale, with live work and real support. |
| Proof-of-concept trial | A scoped, time-limited test designed to answer a named decision question. |
| Random allocation | Assigning tasks or people to conditions by chance. |
| Review time | Time spent checking and correcting an output before it is used. |
| Stop rule | A condition that ends a trial early. |
| Washout period | A pause between conditions that reduces carry-over from one condition to the next. |
