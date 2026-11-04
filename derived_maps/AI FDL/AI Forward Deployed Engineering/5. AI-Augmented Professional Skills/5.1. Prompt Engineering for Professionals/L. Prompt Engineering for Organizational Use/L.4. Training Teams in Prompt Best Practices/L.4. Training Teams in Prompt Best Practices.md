# L.4. Training Teams in Prompt Best Practices

Consider a team of twelve claims handlers (illustrative) who attend a half-day session on prompting in March. The trainer is good, the exercises work and the feedback is warm. Six weeks later most of the team is back to typing one-line requests into the assistant, and only two people still check a draft against the policy wording. The session changed what people could do in the room, not what they did at their desks.

> **Definition — Transfer of training:** the extent to which skills learned in training are applied to the real work, and kept in use after the training has ended.

**Why it matters**

- Most of the value of prompt training lies in what people do on ordinary days, not in the session itself.
- A team that is trained badly does not merely waste the time spent. It can develop confident habits that are hard to unlearn, such as accepting fluent output without checking it.
- Organisations often buy training for a tool and then wonder why nothing changes. The gap is usually between the classroom and the job, and it is a design problem.
- Teams differ. A workable programme must suit people who arrive with very different levels of experience and very different tasks.

---

## What Training Has to Achieve

### Learning in the room is not the goal

- A session can succeed on its own terms: people follow the exercises, rate the content highly and produce good outputs on the day.
- None of these signals shows that the team will use the skill on a busy Tuesday, under time pressure, with a live client and an unfamiliar document.
- The aim is **transfer**: the skill appears on the real task and persists after the trainer has left.

### Three sources of influence

Research on training transfer has long grouped the influences on transfer into a few families. Baldwin and Ford's review of the transfer literature organised them into three groups: the design of the training, the characteristics of the trainee and the environment in which the work is done.

> **Study card — Baldwin and Ford (1988), "Transfer of Training: A Review and Directions for Future Research" (Personnel Psychology)**
>
> - **Design:** a review and critique of empirical research on how training design, trainee and work-environment factors affect transfer, with an organising framework for those factors.
> - **Finding:** the review examined how each group of factors affects whether training transfers, and it critiqued the research on each.
> - **Significance:** a session can be well designed and still fail to transfer if the work environment gives no reason or opportunity to use the skill.

**Table 1.** Where transfer typically fails, and what to check.

| Source | Typical failure | What to check |
|---|---|---|
| Training design | Content taught as features of a tool rather than as tasks the team performs | Whether exercises use the team's own work |
| Trainee | Little motivation, or a belief that the skill is already known | Prior use, perceived usefulness and confidence |
| Work environment | No time, no manager interest, approved tools blocked or unclear | Whether the skill can be used in the next working week |

> **Key point:** transfer is a property of the whole system around the training, not of the training session alone.

**Figure 1.** Transfer depends on the training design, the trainee and the work environment together.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    D["Training design<br/>real tasks, feedback, practice"]
    T["Trainee factors<br/>motivation, prior use"]
    W["Work environment<br/>time, tools, manager support"]
    L["Learning in the session<br/>skill shown in the room"]
    G["Transfer to the job<br/>used on real tasks"]
    M["Maintenance<br/>still used months later"]
    X["Failure to transfer<br/>practice reverts to old habits"]

    D ==> L
    T --> L
    L ==> G
    W -.-> G
    G ==> M
    G -- "not supported" --> X

    class D,T,W detail
    class L key
    class G accent
    class M good
    class X caution
```

---

## Designing Practice Around Real Work

### Use the team's own tasks

- Training built on invented examples teaches people to solve invented problems.
- Real tasks reveal the constraints that matter: the policy wording, the format the next person needs, the level of detail a client expects.
- Anonymised past cases are a practical source. Personal or confidential data should be removed before use, under the team's data rules.

### Show the errors, not only the successes

- A demonstration that works every time shows what a good result looks like, but not how a result goes wrong.
- Include cases where the output reads well and is wrong, and ask the learner to find the error before the trainer does.
- This builds the habit of checking, which is the part most likely to be dropped at work.

### Spread the practice over time

- A single long workshop gives one burst of practice. Several shorter sessions, each followed by real use, give the skill a chance to settle.
- The schedule is a practical choice. The team needs enough gap between sessions to try the skill at work and bring back the problems it raised.

**Worked example (illustrative): redesigning the claims session**

1. **Start from a real task.** The trainer collects three recent claim summaries, with identifying details removed, that the team has found hard to write.
2. **Set the success criteria.** A summary must cite the policy clause it relies on, flag any missing document and state a reason for any exclusion.
3. **Practise on the task.** Each participant drafts a summary with an assistant, then compares it against the criteria.
4. **Include a flawed example.** One sample summary cites a clause that does not exist in the policy. Participants must find it.
5. **Return one week later.** Each person brings one prompt they used at work and one case where the output needed correction.
6. **Conclude with a team agreement.** The team agrees when a summary must be checked against the policy and who checks it.

> **Watch out:** a session that teaches a long list of prompt tricks without a real task gives people something to remember but nothing to apply.

---

## Teaching Where the Tool Helps and Where It Misleads

### The jagged frontier

Assistance does not improve work uniformly. Some tasks fall inside what the tool does well, and others, which look similar, fall outside it. A trainee who cannot tell the difference will use the tool with the same confidence in both cases.

> **Definition — Jagged frontier:** the boundary of the tasks an AI tool performs reliably, which does not follow the boundary that a human would expect from the look of the task.

> **Study card — Dell'Acqua and colleagues (2023), "Navigating the Jagged Technological Frontier" (Harvard Business School working paper, with Boston Consulting Group)**
>
> - **Design:** 758 consultants were randomly assigned to work without AI, with GPT-4, or with GPT-4 after a short prompt-engineering overview. They completed a set of tasks, some inside the frontier of the tool's ability and one outside it.
> - **Finding (inside the frontier):** consultants using AI completed 12.2% more tasks, completed them 25.1% more quickly, and produced higher-quality work.
> - **Finding (outside the frontier):** consultants using AI were 19% less likely to produce correct solutions than those working without it.
> - **Further finding:** lower-skilled consultants gained more from AI inside the frontier.
> - **Significance:** the same tool that lifts performance on one task can reduce accuracy on a similar-looking task. Training must teach where to trust and where to verify, not only how to ask.

**Figure 2.** Two kinds of task in the same study, one inside and one outside the tool's frontier, and what each result looked like.

![Figure 2. Two kinds of task in the same study, one inside and one outside the tool's frontier, and what each result looked like](fig-L4-task-fit.svg)

### Teaching the boundary

- Trainees need a short, memorable way to test a task before relying on the tool. A useful test asks whether the answer can be checked quickly against a source the trainee trusts.
- Tasks that are repetitive and well defined, with a source to check against, suit assistance well. Tasks that depend on judgement the tool cannot see, or on facts that are absent from the material, need a stronger check.
- Teach the team to record outcomes, so that the boundary is learned from the team's own experience rather than from the trainer's examples alone.

> **Watch out:** confidence after training is not evidence of judgement. A team that feels expert may still accept confident errors, so measure the checks they perform as well as their self-report.

**Table 2.** Two kinds of task and the training emphasis each needs.

| | Tasks inside the boundary | Tasks near or beyond the boundary |
|---|---|---|
| Typical example | Reformatting notes into a standard template from a clear source | Interpreting an ambiguous clause or an unusual client request |
| Risk | Slow or inconsistent work if the method is poor | Confident error that looks like success |
| Training emphasis | Repeatable method, speed and format control | Verification, escalation and recognising uncertainty |

---

## Practice With Feedback

### The feedback loop

- Practice without feedback repeats the same mistake with more confidence.
- Feedback should concern three things: the outcome (is the result correct), the process (was the check made) and the prompt (did the request say what was needed).
- Feedback should arrive while the practice is fresh, which usually means within the same session or the same week.

### Structured peer review

- Pair participants and give each pair the same written criteria.
- Each partner reviews the other's prompt and output against those criteria, and records one change the prompt needs and one check the output needs.
- Rotate pairs so that the team shares what works and not only what one person knows.

### Calibration

- Two reviewers who judge the same output may disagree. Calibration sessions, in which a small set of outputs is scored separately and then compared, reduce the disagreement.
- A team that has calibrated its judgement is better able to tell its colleagues when a result is acceptable.

**Figure 3.** A typical sequence of practice, feedback and review in a team session.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant P as Participant
    participant R as Peer reviewer
    participant T as Trainer
    participant M as Manager
    P->>P: Draft prompt on a real task
    P->>R: Share prompt and output
    R->>R: Check output against written criteria
    R->>P: Name one prompt change and one check
    P->>T: Bring unresolved cases to the session
    T->>P: Model the verification step on a hard case
    P->>M: Agree how the check will be done at work
    M->>P: Confirm time and the approved tool
```

---

## Reinforcing Practice at Work

### What the manager does

- Managers set the expectation that checking is part of the job, not an extra.
- In one-to-one meetings, ask to see a recent prompt and the check that accompanied it. Asking for the check signals what counts.
- Allocate time for the new method. A practice that competes with a deadline is usually dropped.
- Recognise careful checking that catches an error, as well as fast output.

### What the team agrees

- **When to use the assistant:** the task types the team has tested.
- **When to verify:** the conditions that require a second person to check.
- **What to record:** the prompt, the source checked and any correction made.
- **What to escalate:** outputs that touch decisions about people, money or regulatory status.

### What blocks transfer

- Approved tools that are hard to reach, or that do not handle the team's data class, push people back to unapproved use.
- Templates or policies that contradict the training make the training look optional.
- A manager who asks only for speed signals that checking is a cost to be minimised.

> **Remember:** transfer is most likely when the manager asks for the same evidence the trainer asked for.

---

## Evaluating Training With the Four Levels

Donald Kirkpatrick first published his four levels of training evaluation in a series of articles in 1959, and later set them out in the 1994 book *Evaluating Training Programs*. The levels are reaction, learning, behaviour and results. Trainers often measure the first two and stop, although the last two are where the evidence of change lies.

**Table 3.** The four levels applied to team prompt training.

| Level | Question | Example evidence for prompt training |
|---|---|---|
| Reaction | Did participants find the session useful and relevant? | Short survey on relevance to the next week's tasks |
| Learning | Can participants complete a task correctly without help? | Unaided task scored against written criteria, with new cases |
| Behaviour | Do they perform the checks on real work? | Sample of real outputs showing the source checked and any correction |
| Results | Has the team's work changed? | Error rates, rework and cycle time on the tasks trained |

**Figure 4.** The four levels of evaluation, from reaction to results.

![Figure 4. The four levels of evaluation, from reaction to results](fig-L4-evaluation-levels.svg)

> **Watch out:** a high reaction score and a good quiz result do not show that anyone will use the skill. They are the weakest evidence of transfer.

> **Key point:** choose evaluation measures before the training begins, so that the results cannot be shaped by what happens to be easy to collect.

---

## Delayed Assessment

### Why timing matters

- Immediately after a session, people remember the steps they were just shown, and the trainer is still prompting them.
- A skill that is still present weeks later, on a task the trainer did not choose, is much better evidence of transfer.
- Assessment at more than one point shows whether the skill is fading, stable or spreading.

### Designing the assessment

- Take a baseline before training, using the same kind of task that will be used later.
- Assess unaided, on a task with new material, so that the test does not reward recognition of the training examples.
- Where possible, compare with a group of similar staff who were not trained. Without a comparison, a general improvement in the team's work may be credited to the training.

**Figure 5.** Assessment points after a training session and the evidence each can give.

![Figure 5. Assessment points after a training session and the evidence each can give](fig-L4-assessment-timing.svg)

**Figure 6.** The cycle from design to delayed assessment.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222

    B["Baseline on a real task"]
    D["Design practice from team tasks"]
    S["Session with practice and flawed examples"]
    F["Feedback and peer review"]
    A["Apply at work with checks recorded"]
    R["Manager reinforcement"]
    E["Delayed unaided assessment with new cases"]
    C["Compare with a group not trained"]
    N["Revise the programme"]

    B ==> D ==> S ==> F ==> A ==> R ==> E ==> C
    C -.-> N
    N -. "next cohort" .-> D

    class B muted
    class D,S,F key
    class A,R accent
    class E core
    class C good
    class N detail
```

---

## Case Study (illustrative): Oakfield Mutual's Claims Team

- **Situation:** Oakfield Mutual (illustrative), a regional insurer, gave its sixty-person claims team an assistant to draft claim summaries. A vendor-led session covered the tool's features, and the team was asked to use it from the following Monday.
- **Problem:**
  - Summaries varied widely in length and detail between handlers.
  - Two summaries cited policy clauses that did not exist in the policy document.
  - The head of claims asked for a review after a complaint letter quoted a clause that the insurer's policy did not contain.
- **Diagnosis:**
  - The session had been judged on reaction. The post-session survey was positive, but no one had measured whether summaries were correct.
  - The exercises used the vendor's example files, not the team's claims.
  - Managers had asked for faster summaries, with no mention of checking.
- **Actions:**
  1. Took a baseline by scoring twenty recent summaries against written criteria that required each cited clause to be found in the policy.
  2. Rebuilt the training around six anonymised past claims, including one flawed summary for participants to find.
  3. Scheduled three short sessions, each followed by a week of real use and a peer review of one prompt and one check.
  4. Agreed with managers that one-to-one meetings would include a review of a recent summary and its check.
  5. Measured again eight weeks later on a new set of claims, unaided, with a comparison group of handlers from a branch not yet trained.
- **Result (illustrative figures):** the share of summaries with a clause that could not be found in the policy fell from about one in six in the baseline to about one in twenty-five at the second measurement. The comparison branch showed no comparable change. Handling time for summaries rose slightly in the first month and then returned to the baseline.
- **Side effects / caveats:** the sample was small, the comparison branch differed in its claim mix, and the measure counted only one kind of error. The reviewers were the team's own senior handlers, who needed time away from claims to do it.
- **Lesson:** the reaction survey had measured the session. Only the unaided, delayed, real-task measure showed whether the team had changed its practice.

---

## Open Questions

- **How much of the transfer gap is caused by training design, and how much by the work environment?**
  - Few studies separate the two in the same organisation, so the relative weight is uncertain.
- **Do the Kirkpatrick levels describe prompt training well?**
  - The levels were developed for training in general. Whether their sequence and emphasis fit a skill that depends on judgement about machine output has not been established.
- **How long should reinforcement last?**
  - Teams need support until the checks are habitual, but the time that takes is not known for prompt practice.
- **Can teams learn the boundary of a tool faster than the tool changes?**
  - Tools and their versions change, so a boundary learned today may move. How often the training should be refreshed is an open practical question.

---

## Summary

- **Transfer of training** is the use of trained skills on real work, sustained over time; it is the real test of a programme.
- Baldwin and Ford's review grouped transfer influences into **training design**, **trainee** and **work environment** factors, which must work together.
- Practice should use the team's **own tasks**, include **flawed examples**, and be spread across several sessions with real use between them.
- The **jagged frontier** means a tool can improve one task and reduce accuracy on a similar one. Dell'Acqua and colleagues (2023) found both effects in the same study.
- **Feedback** should address the outcome, the process and the prompt, and peer review with written criteria builds shared judgement.
- **Managers** make transfer likely by asking for evidence of checking, allocating time and removing blockers.
- The **four Kirkpatrick levels** (reaction, learning, behaviour, results) give a sequence of evidence; stopping at reaction or learning overstates success.
- **Delayed, unaided assessment** on new tasks, compared with a group not trained, is the strongest practical test of transfer.

---

## Self-Check

1. Define transfer of training and explain why a well-run session can still fail to transfer.
2. Name the three families of influence in Baldwin and Ford's review and give one prompt-training example of each.
3. Why is a training exercise built from the team's own tasks more useful than one built from generic examples?
4. What is the purpose of including a flawed example in a training session, and what skill does it build?
5. Explain the jagged frontier using the Dell'Acqua and colleagues findings, including what happened inside and outside the frontier.
6. Why might confidence after training be a misleading measure of judgement?
7. Describe a feedback routine for a peer review session that addresses outcome, process and prompt.
8. A manager says, "I only ask people for speed." Explain how this affects transfer and suggest a different question to ask.
9. Describe the four Kirkpatrick levels and give one measure for each in a prompt training programme.
10. Why does trainers' common practice of stopping at reaction and learning overstate the success of a programme?
11. Why should assessment be unaided, delayed and performed on new material?
12. A team scores highly on an end-of-session quiz six weeks after training, but its summaries still contain unsupported clauses. What does this suggest, and what would you measure next?
13. Why is a comparison group useful in evaluating training, and what can go wrong without one?

### Answer Key

1. Transfer is the application of training to real work and its persistence afterwards. A session can succeed in the room if its exercises are followed and the output is good, yet fail at work if the work environment offers no time, no reinforcement and no reason to use the skill.
2. Training design: content taught as tool features rather than tasks. Trainee factors: motivation and prior use, for example a trainee who believes the skill is already known. Work environment: approved tools that are hard to reach or unclear, or no manager interest.
3. Real tasks reveal the constraints that matter, such as policy wording and the level of detail the next person needs, and they transfer directly to the work. Generic examples teach solutions to problems the team does not have.
4. A flawed example trains people to find errors that look plausible. It builds the checking habit, which is the part most likely to be dropped at work.
5. Inside the frontier, consultants using AI completed 12.2% more tasks, 25.1% more quickly, with higher quality. Outside it, on a task designed to lie beyond the tool's capability, consultants using AI were 19% less likely to produce correct solutions. The lesson is that similar-looking tasks can differ in whether assistance helps.
6. Confidence reflects how the session felt and how fluent the output looks. A team can feel expert while accepting confident errors, so the checks they actually perform are a better measure.
7. After a practice task, the peer reviewer checks the output against written criteria, names one change to the prompt and one check the output needs, and the participant records both. The trainer then reviews unresolved cases.
8. A request for speed alone signals that checking is a cost. People respond by doing less checking. A better question is what check was made on the last output and what it found.
9. Reaction: the usefulness of the session, measured by a short survey. Learning: an unaided task scored against criteria. Behaviour: checks performed on real outputs. Results: error rates, rework and cycle time on the trained tasks.
10. Reaction and learning are the easiest to measure and the most immediate. They show what people felt and what they could do in the session, not whether they use the skill later or whether the team's work improved.
11. Assessment without help avoids crediting the tool or the trainer. Delay tests whether the skill persists. New material prevents the test from rewarding recognition of training examples.
12. The quiz measured learning in the session, and the summaries show that transfer has not happened or that checking has not been reinforced. The next measure should be real outputs sampled for unsupported clauses, the checks recorded, and the manager's reinforcement.
13. A comparison group separates the effect of training from general change, such as a new policy or a seasonal change in claims. Without it, improvement may be credited to training that did not cause it.

---

## Glossary

| Term | Meaning |
|---|---|
| Behaviour evaluation | Assessment of whether trained skills are used on real work. |
| Calibration | Comparing reviewers' judgements on the same outputs to reduce disagreement. |
| Jagged frontier | The boundary of tasks a tool performs reliably, which does not follow human intuitions about similar tasks. |
| Kirkpatrick levels | Four levels of training evaluation: reaction, learning, behaviour and results. |
| Learning evaluation | Assessment of whether a person can perform a task correctly without help. |
| Peer review | Structured review of one participant's prompt or output by another, against written criteria. |
| Reaction evaluation | Assessment of how useful and relevant participants found a session. |
| Results evaluation | Assessment of changes in the team's outcomes, such as errors, rework or cycle time. |
| Transfer of training | The application of trained skills to real work and their persistence over time. |
| Work environment factors | Conditions at work, such as time, tools and manager support, that influence transfer. |
