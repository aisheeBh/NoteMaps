# A.7. Gathering stakeholder input on workflow pain points

A claims-handling team tells its managers that "the system is too slow". The managers prepare a business case for a faster platform.

Before the purchase, an analyst spends a morning sitting beside a claims handler and watches.

The slowness comes from a missing postcode field in the intake form. Each claim must be re-keyed into a second system because the first cannot search without it, and the handler spends about a fifth of each claim on that task.

The complaint was real, but its cause was invisible from the management office, and the faster platform would not have removed it. Gathering stakeholder input is the discipline of hearing the complaint and then finding out what is actually causing the pain.

> **Definition — Pain point:** a recurring difficulty, delay, error or frustration in a workflow that the people who experience it would want removed.

> **Definition — Stakeholder:** any person or group who affects a workflow's outcomes or is affected by them, whether or not they hold formal authority over it.

**Why the definition matters**

- Pain points are found by people who do the work, but decisions are often made by people who do not.
- A stakeholder list that includes only managers and sponsors produces a partial picture of the pain.
- Before AI is inserted, pain points help decide where it can help, what it must not disturb and which concerns must be answered first.

---

## Symptoms, Causes and Wishes

Stakeholders describe their experience in three different ways, and only one of them is directly useful for workflow design.

- **Symptoms** — what people notice.
  - *e.g.* "the approvals take forever", "I keep getting the wrong version".
- **Causes** — what produces the symptom, which may be far from where it is felt.
  - *e.g.* approvals wait for a monthly committee; the wrong version comes from a shared folder with no naming rule.
- **Wishes** — what people would like to have, often shaped by a solution they have already imagined.
  - *e.g.* "we need an AI that approves the easy ones".

> **Key point:** symptoms tell you where to look, causes tell you what to change, and wishes are hypotheses to test. A wish is not a pain point until its cause is understood.

### Following a complaint to its cause

- Ask what happens next each time the complaint is described: what the person does, waits for, rechecks or avoids.
- Repeat the question until the answer names a rule, a system, a skill gap, an incentive or a missing piece of information.
- Stop when the answer is one the team could change, and check it against observed work rather than memory alone.

> **Watch out:** people describe their pain from memory and with the worst cases in mind. Observation of several typical cases is needed before a cause is accepted.

**Figure 1.** Following a complaint from the symptom that is felt to the cause that can be changed.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    SY["Symptom<br/>approvals take forever"]
    W1["What does the person<br/>do or wait for next?"]
    W2["What is that waiting for?"]
    CA["Cause<br/>a rule, system, skill<br/>or missing information"]
    OB["Observed in several<br/>typical cases"]
    PP["Pain point<br/>confirmed and rated"]
    WI["Wish<br/>a tool to approve faster"]

    SY ==> W1 ==> W2 ==> CA ==> OB ==> PP
    WI -.-> W2
    WI -. "test before adopting" .-> OB

    class SY detail
    class W1,W2 key
    class CA core
    class OB accent
    class PP good
    class WI caution
```

---

## Who Counts as a Stakeholder

**Study card — Freeman (1984), *Strategic Management: A Stakeholder Approach***

- **Definition offered:** a stakeholder is any group or individual who can affect, or is affected by, the achievement of an organisation's objectives.
- **Influence:** the broad definition has been widely adopted in management and has also been debated, because critics argue it is too wide to act on.
- **Use here:** the definition is a checklist of who to ask, not a ranking of whose view matters most.

> **Definition — Silent stakeholder:** a person affected by a workflow who has little voice in its design, such as a client, a junior employee or a team in another location.

For a workflow, stakeholders usually fall into several overlapping groups.

- **Doers** — people who carry out the steps every day.
  - They hold the most detailed knowledge of pain and the least influence over the design.
- **Checkers and approvers** — people who review or sign off work.
  - Their pains often concern rework, unclear criteria and waiting.
- **Receivers** — people or systems that consume the output.
  - Downstream teams often experience the pain of upstream shortcuts.
- **Managers and sponsors** — people who set targets and fund change.
  - They see outcomes and trends but seldom the daily friction behind them.
- **Specialists** — information security, legal, data protection, quality and IT.
  - They raise constraints that become requirements; their concerns are inputs, not obstacles.
- **External parties** — clients, suppliers and regulators.
  - Their pains are visible only through complaints, returned work and audit findings.

**Figure 2.** The groups who should be considered when a workflow's pain points are gathered.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    W["The workflow<br/>and its outcomes"]
    D["Doers<br/>carry out the steps"]
    C["Checkers and approvers<br/>review and sign off"]
    R["Receivers<br/>use the output"]
    M["Managers and sponsors<br/>set targets and fund change"]
    S["Specialists<br/>security, legal, quality, IT"]
    E["External parties<br/>clients, suppliers, regulators"]
    SI["Silent stakeholders<br/>little voice in design"]

    D ==> W
    W ==> R
    C -.-> W
    M -.-> W
    S -.-> W
    E -.-> W
    SI -.-> W

    class W core
    class D,C,R key
    class M,S detail
    class E accent
    class SI caution
```

### Who is easiest to forget

- People outside the team who receive the output are the most often forgotten.
  - A workflow that becomes faster for its doers may be slower for those who must reconcile its output.
- Silent stakeholders are the ones whose pain is least likely to be voiced, and are often the most affected.
- People who left the role recently may hold knowledge about the workaround that no current member knows.

---

## Questions That Surface Real Pain

Questions that describe the past are more reliable than questions that ask for opinions about the future.

- "Tell me about the last time this went wrong. What happened first?"
- "What did you do next, and who did you have to wait for?"
- "What do you check again before you send this on, and why?"
- "Which part of this would you do differently if nobody checked it afterwards?"
- "What is the workaround you use that is not in the procedure?"
- "Who complains about your output, and what do they usually need that it lacks?"
- "If this step disappeared tomorrow, what would break first?"

> **Watch out:** "What would you like AI to do?" invites the solution before the problem is understood. Ask about the problem first, and return to tools only after the pain is clear.

## Methods for Gathering Input

No single method gives a complete picture. Each one trades breadth against depth, and each has characteristic blind spots.

- **Structured interviews** — the same questions asked of each person.
  - Strength: comparable answers across many people.
  - Weakness: answers reflect what people think to say, rather than what they do.
- **Semi-structured interviews** — a guide with room to follow up on what people say.
  - Strength: uncovers unexpected pains.
  - Weakness: depends heavily on the interviewer's skill and on what they choose to follow.
- **Contextual inquiry** — observation and questioning while people do their real work.
  - Strength: reveals workarounds, interruptions and the sequence of actions as they occur.
  - Weakness: time-consuming, and the presence of an observer can change behaviour.
- **Shadowing over a day or a week** — following one person through their work.
  - Strength: captures variety and the hand-offs that surround the task.
  - Weakness: limited to one or a few people.
- **Log and diary studies** — people record what they do and what delays them over a period.
  - Strength: captures events that are missed in interviews, such as small daily interruptions.
  - Weakness: recording burdens people and can decay in quality over time.
- **Surveys** — short questions sent to many people.
  - Strength: breadth and an estimate of how widely a pain is felt.
  - Weakness: can confirm what the designers already believe, and cannot explain causes.
- **Workshops** — groups discuss pains together.
  - Strength: fast, and useful for building shared understanding.
  - Weakness: louder or more senior voices dominate, and dissent can be suppressed.
- **Process data** — timestamps, error logs, returned items and queue records.
  - Strength: objective and often large in scale.
  - Weakness: records show what the system captured, not the reasons for delay.

**Study card — Holtzblatt and Beyer, *Contextual Design* (1997)**

- **Approach:** a field-based method for designing systems, built on contextual inquiry at the place of work followed by team interpretation.
- **Interpretation session:** after an interview at work, a team retells what it observed, records individual insights and builds shared models of the work.
- **Use here:** the approach shows that the most useful input comes from watching work in progress, then testing the team's reading of it with other people who know the work.
- **Caveat:** its advantages are described mainly by its authors and practitioners, so present it as a well-developed practice rather than as a proven one.

> **In practice:** combine methods. Use interviews to find the people and the candidate pains, observation to confirm the causes, and process data to measure how often and how long.

**Figure 3.** Choosing methods by the breadth of people reached and the depth of insight they give (schematic placement).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
quadrantChart
    title Gathering methods by breadth and depth
    x-axis Shallow insight --> Deep insight
    y-axis Few people --> Many people
    quadrant-1 Broad and deep
    quadrant-2 Broad but shallow
    quadrant-3 Narrow and shallow
    quadrant-4 Narrow but deep
    Surveys: [0.22, 0.88]
    Process data: [0.40, 0.78]
    Workshops: [0.52, 0.62]
    Structured interviews: [0.45, 0.42]
    Semi-structured interviews: [0.66, 0.35]
    Contextual inquiry: [0.86, 0.30]
    Shadowing: [0.80, 0.14]
    Log and diary studies: [0.62, 0.52]
```

---

## Biases That Distort the Input

- **Social desirability** — people soften criticism of a manager, a colleague or a process they helped design.
  - Remedy: ask about specific recent events, and interview people without their managers present.
- **Power and fear** — employees may hide pains that suggest they are unable to do their job, or that describe a manager's error.
  - Remedy: promise confidentiality where it is possible, and report themes rather than individuals.
- **Job security anxiety** — with AI in the conversation, people may worry that describing a step as painful will lead to its automation and their redundancy.
  - Remedy: be explicit about what the input is for, and do not use it to set headcount targets without saying so.
- **Leading questions** — "Wouldn't it help if the AI wrote this?" supplies the answer.
  - Remedy: ask what happens, what it costs and what has been tried.
- **Selection of enthusiasts** — the first volunteers are often the most keen on change.
  - Remedy: sample deliberately, including sceptics and people who have worked in the role for years.
- **Recency and salience** — the latest incident dominates memory.
  - Remedy: ask about the last several cases, and check the frequency in process data.
- **Tool-first framing** — people answer with the solution they have heard of.
  - Remedy: ask about the problem first, and only later about possible tools.

> **Watch out:** AI interest can produce a flood of wishes such as "automate my reports" that say little about the pain behind them. Record the wishes separately, then trace each one to its cause before deciding anything.

---

## From Raw Input to Pain Points

Raw input is a pile of quotes, observations and numbers. It becomes useful when it is organised into pains that can be compared.

1. **Capture.** Record each observation with its source, role, date and context, keeping the person's own words where possible.
2. **Cluster.** Group observations that describe the same underlying difficulty. Affinity grouping, in which each observation is written on a separate card and then clustered by the team, is a common way to do this.
3. **Name.** Write each cluster as a pain-point statement that describes what happens, to whom, with what effect.
4. **Rate.** Score each pain on frequency, severity, the number of people affected and the cost in time, money, errors or risk.
5. **Test.** Check each high-rated pain against process data and a second, independent observation.
6. **Retain the minority.** Keep severe but rare pains, such as a compliance failure that happens twice a year, because their rating under a frequency-only scheme understates them.

> **Definition — Affinity grouping:** a team method in which individual observations are written separately and then clustered by similarity, so that the groups emerge from the data rather than from a prior framework.

### A pain-point statement

A useful statement has five parts. Each one can be checked.

- **Who** — the role that experiences the pain.
- **When** — the step or circumstance in which it occurs.
- **What** — the difficulty, delay, error or frustration.
- **Effect** — the time, cost, error or risk that results.
- **Evidence** — the observations, data and number of people that support it.

> **Example:** claims handlers re-enter postcodes into a second system for each new claim, adding around ten minutes per claim; observed in five sessions; the timestamps confirm the step is consistent across the team.

> **Watch out:** a pain-point statement that names a solution ("needs AI") is a wish. Rewrite it as a difficulty before rating it.

**Figure 4.** From raw observations to rated pain points.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000

    C1["1. Capture<br/>observations with source"]
    C2["2. Cluster<br/>similar observations"]
    C3["3. Name<br/>who, when, what, effect"]
    C4["4. Rate<br/>frequency, severity, reach, cost"]
    C5["5. Test<br/>against data and a second observer"]
    C6["6. Retain<br/>rare but severe pains"]

    C1 ==> C2 ==> C3 ==> C4 ==> C5 ==> C6

    class C1,C2 detail
    class C3,C4 key
    class C5 accent
    class C6 good
```

---

## Worked Example (illustrative): Turning a Complaint into a Pain Point

**Situation:** a regional procurement team says that "supplier onboarding takes too long".

1. **Capture the complaint and its context.** The complaint came from two managers, based on a quarterly backlog report.
2. **Observe the process.** Three onboarding cases are shadowed from request to approval. The timestamps show that each case spends about four days waiting for a document from the supplier, and about two days waiting for a compliance check.
3. **Ask about the waiting.** The procurement officers explain that suppliers often submit incomplete forms, and that the compliance team only checks complete packs, so incomplete forms are returned.
4. **Trace the return.** Of the returned forms, most lack a single field: the registration number in a particular format.
5. **Name the pain.** "Procurement officers receive incomplete supplier forms because the form does not validate the registration number; the returned packs add about six days per onboarding; observed in three cases and confirmed in the quarterly returns."
6. **Test the pain.** A second sample of cases confirms the pattern. The complaint about slowness is traced to the form's design, not to the compliance team's speed.

> **Remember:** the first statement of a complaint is a symptom. The pain point is what has been confirmed by observation and data.

**Figure 5.** The cycle of contextual inquiry: observe, interpret with a team, confirm with others, then revise.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222

    O["OBSERVE<br/>watch real work in progress<br/>and ask about what happens"]
    I["INTERPRET<br/>team retells the observation<br/>and records individual insights"]
    CF["CONFIRM<br/>check the reading with other<br/>people and with process data"]
    RV["REVISE<br/>change the working model<br/>and the pain-point statement"]
    G["Shared understanding<br/>of the work"]

    O ==> I ==> CF ==> RV
    RV -.-> O
    RV ==> G

    class O,I key
    class CF muted
    class RV core
    class G good
```

---

## Case study (illustrative): the claims intake workaround

- **Situation:** a general insurer's claims team reported that its system was "too slow" and asked for a replacement.
- **Problem:** handling times were long, and staff described frustration, but the managers had no evidence of where the time went.
- **Diagnosis:**
  - an analyst observed three handlers over two days;
  - the intake form omitted a field the second system needed;
  - handlers copied the missing data from paper records, a step that took about a fifth of their time per claim;
  - a handler who had joined two years earlier said the workaround had been introduced by a colleague who had since left the firm.
- **Actions:**
  1. The team recorded each observed step and timed a sample of claims.
  2. The pain was restated as a missing-field problem, with its frequency and cost.
  3. Specialists from data protection and IT confirmed which fields could be added safely.
  4. The form was changed, and the workaround was retired after a short overlap period.
- **Result (illustrative):** handling time on the affected step fell, and the team reported less re-keying; the replacement platform was not purchased.
- **Side effects / caveats:** a few staff initially distrusted the new form, because the workaround had given them a sense of control; the team held a session to explain the change.
- **Lesson:** the complaint named the system, but the pain lay in a single missing field that observation revealed.

---

## Recording and Returning Input

- **Consent before observation** — people should know who will observe, what will be recorded and how the record will be used.
  - Observation without consent damages trust for every later round of input.
- **Minimise what is recorded** — capture the workflow's events and timings, not personal details that are irrelevant to the pain.
- **Separate the record from the report** — keep raw notes restricted to the project team and report themes, counts and examples that cannot be traced to individuals.
- **Close the loop** — tell participants what was heard and what has changed.
  - People who see their input acted on are more likely to report accurately next time.
  - People who see nothing change often conclude that the exercise was for appearance.
- **Keep the stakeholder list current** — roles change, and the person who knows the workaround may have moved on. Review the list at each stage of the work.

> **Remember:** the quality of future input depends on how the present input was treated.

## Gathering Concerns About AI

Stakeholders raise concerns about AI that are not pains in the usual sense, but they are real constraints.

- **Accuracy** — "how will we know if it is wrong?"
  - Treat as a requirement for checking and sampling, not as resistance.
- **Accountability** — "who is responsible for an error?"
  - Treat as a requirement for a named owner of each output.
- **Data protection** — "what information will the tool see, and where is it stored?"
  - Treat as a requirement set by specialists before any trial.
- **Change in role** — "what will my job become?"
  - Treat as a question to answer honestly, including what the organisation has decided and what it has not.
- **Skill erosion** — "will we lose the ability to do this ourselves?"
  - Treat as a design issue for augmentation and for the training of new staff.

> **Key point:** record these concerns as constraints on the design. Concerns voiced early and taken seriously make pilots more accurate and more widely accepted.

---

## Open Questions

- **How much weight should a stakeholder's view carry when it conflicts with process data?**
  - Experience and measurement disagree in many workflows, and there is no agreed rule for resolving the disagreement.
- **How can silent stakeholders be given a real voice without tokenism?**
  - Consultation methods are common, but their effect on design decisions is seldom measured.
- **Does the framing of an AI conversation change the pains that people report?**
  - The likely effect is clear in principle; its size is not well established.
- **How should pains be weighed when they affect different groups in opposite ways?**
  - Speeding one group's work can burden another, and the trade-off is a value judgement as much as an analytical one.

---

## Summary

- A **pain point** is a recurring difficulty that the people experiencing it would want removed; it must be confirmed by observation, not accepted from a complaint.
- Separate **symptoms**, **causes** and **wishes**; follow each complaint until it reaches something that can be changed.
- A **stakeholder** is anyone who affects or is affected by the workflow, including **silent stakeholders** who are rarely asked.
- Freeman (1984) gives a broad definition of stakeholder that works as a checklist of who to consult.
- **Contextual inquiry** and the interpretation session (Holtzblatt and Beyer, 1997) show the value of observing work in progress and testing interpretations with others.
- Each method trades breadth for depth; combine them, and check the results against process data.
- Watch for **social desirability**, **power**, **leading questions**, **selection of enthusiasts** and **tool-first framing**.
- Turn raw input into pains through capture, clustering, naming, rating and testing; keep rare but severe pains.
- Record AI-related concerns as constraints on design.

---

## Self-Check

1. Distinguish a symptom, a cause and a wish, with a workplace example of each.
2. Why is a wish not yet a pain point?
3. Explain Freeman's broad definition of a stakeholder and how it can be used as a checklist.
4. Who are silent stakeholders, and why are they easy to overlook?
5. Compare structured interviews with contextual inquiry on breadth, depth and their characteristic weaknesses.
6. What is the interpretation session in contextual design, and what does it add to interviews?
7. Name four biases that distort stakeholder input and a remedy for each.
8. Why might a survey confirm what designers already believe?
9. Describe the six steps for turning raw input into rated pain points.
10. Why should a rare but severe pain be kept in the list even when frequency scores are low?
11. Write a pain-point statement with all five parts for a workflow of your choice, without naming a solution.
12. A manager says, "Stakeholders want AI, so we should start now." How would you test this claim?
13. Explain how a complaint about a system can be traced to a single missing field.
14. A worker worries that describing a step as tedious will lead to its automation. How should the team respond, and why does the response matter for the quality of the input?

### Answer Key

1. Symptom: "approvals take forever". Cause: approvals wait for a monthly committee. Wish: "we need an AI that approves the easy ones". The symptom says where to look; the cause says what to change; the wish is a hypothesis to test.
2. A wish names a solution. It becomes a pain point only when its cause is understood and stated as a difficulty, with its effect and evidence.
3. A stakeholder is any group or individual who can affect, or is affected by, the achievement of an organisation's objectives. For a workflow, it becomes a checklist of who to ask: doers, checkers, receivers, managers, specialists and external parties.
4. They are people affected by a workflow with little voice in its design, such as clients, junior staff or distant teams. They are overlooked because they are not in the meetings where the workflow is discussed.
5. Structured interviews give comparable answers across many people but reflect what is said. Contextual inquiry reveals actual practice and workarounds but takes more time and can be affected by the observer's presence.
6. After an interview at work, the team retells what it observed and records insights, building shared models of the work. It adds collective interpretation that tests a single observer's reading.
7. Social desirability: ask about specific events and interview without managers present. Power and fear: promise confidentiality and report themes. Leading questions: ask what happens and what it costs. Selection of enthusiasts: sample deliberately, including sceptics.
8. Surveys ask predetermined questions and can only measure what the designers thought to include; they reveal breadth of feeling but seldom its causes.
9. Capture each observation with its source; cluster similar observations; name each cluster as a pain-point statement; rate it on frequency, severity, people affected and cost; test against data and an independent observation; retain rare but severe pains.
10. Frequency-only rating understates events whose consequences are serious, such as compliance failures. Their severity justifies attention even if they occur rarely.
11. A correct statement names the role, the step or circumstance, the difficulty, its effect and the evidence, and describes the difficulty without proposing a tool. The answer should be checked against those five parts.
12. Test it by asking stakeholders about specific pains and their causes, sampling sceptics as well as enthusiasts, and comparing the pains raised with process data. If AI does not appear among the causes, the claim of demand is weak.
13. Observation reveals the workflow in action; following each step to its cause may show that a form lacks one field, forcing staff to re-enter data elsewhere, which accounts for much of the time spent.
14. The team should state clearly what the input is for, avoid using it for headcount decisions without saying so, and answer the question of role honestly. Without this trust, people withhold or soften their accounts, and the input becomes less accurate.

---

## Glossary

| Term | Meaning |
|---|---|
| Affinity grouping | Clustering individual observations by similarity to reveal underlying themes. |
| Cause | The underlying reason a symptom occurs, often distant from where it is felt. |
| Contextual inquiry | Observing and questioning people while they do their real work. |
| Log study | A method in which people record their activities or delays over a period. |
| Pain point | A recurring difficulty that the people experiencing it would want removed. |
| Shadowing | Following one person through their work over a period. |
| Silent stakeholder | A person affected by a workflow who has little voice in its design. |
| Stakeholder | Any person or group who affects, or is affected by, a workflow's outcomes. |
| Symptom | A visible sign of a problem, as noticed by the people who feel it. |
| Wish | A desired solution, often shaped by an imagined tool, that must be tested against its cause. |
