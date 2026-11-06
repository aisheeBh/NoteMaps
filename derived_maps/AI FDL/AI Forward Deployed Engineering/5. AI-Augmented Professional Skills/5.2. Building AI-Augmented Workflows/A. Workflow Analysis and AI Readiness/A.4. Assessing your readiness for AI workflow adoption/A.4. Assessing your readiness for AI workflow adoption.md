# A.4. Assessing your readiness for AI workflow adoption

Two analysts are given the same AI assistant on the same Monday. One uses it for every draft within a week and then stops checking its figures. The other tries it twice, finds that the approved tool cannot access the team's data, and quietly goes back to the old method. The difference between them is rarely intelligence or enthusiasm alone.

It lies in what each person can do, what they are willing to do, and what the surrounding conditions allow. Assessing readiness means looking at all three before a change to a workflow is attempted.

> **Definition — Readiness for AI workflow adoption:** the degree to which a person or small team is able and willing to change how a specific piece of work is done with AI, and whether the conditions around them make that change possible, safe and sustainable.

**Why this matters**

- Adoption that outruns readiness produces either misuse, such as over-reliance or unchecked data exposure, or abandonment, such as a pilot that quietly stops.
- Readiness is specific. A person may be ready to use AI for drafting and not ready to use it for analysis of confidential data.
- Enthusiasm is not readiness. Keen users can lack the checking skills the workflow depends on, and cautious users can have the skills and be blocked only by conditions.
- A self-assessment is cheap and early. It shows which gap to close first, which is usually cheaper than discovering the gap after a failed rollout.

The focus here is an individual or a small team and the conditions immediately around them. Those conditions are set partly by organisations, which is why the assessment must include questions that a person cannot answer alone.

---

## Four layers of readiness

Readiness can be broken into four layers. Each layer can be strong or weak independently.

| Layer | Core question | Typical signals |
|---|---|---|
| Capability | Can I do the steps this workflow requires, including the checks? | Can frame a clear instruction; can verify output; knows the tool's known limits |
| Willingness | Do I want to change, and do I trust the result enough to rely on it? | Sees a concrete benefit; neither dismisses nor over-trusts the tool; tolerates the early learning dip |
| Conditions | Is the environment set up for this work? | Approved tool; permitted data; time allocated to learn; a clear policy; access to support |
| Change capacity | Can I absorb the change alongside my current load? | Workload headroom; manager backing; a named owner for the workflow; a way to report problems |

> **Key point:** a high score in one layer rarely compensates for a low score in another. A skilled user with no permitted data source cannot run the workflow, however keen they are.

**Figure 1.** The four layers that together determine readiness.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    R["Readiness for one<br/>AI workflow"]
    subgraph L1["Layer 1: capability"]
        C1["Frame instructions"] --- C2["Verify output"]
    end
    subgraph L2["Layer 2: willingness"]
        W1["Sees a concrete benefit"] --- W2["Calibrated trust"]
    end
    subgraph L3["Layer 3: conditions"]
        D1["Approved tool and permitted data"] --- D2["Time to learn"]
    end
    subgraph L4["Layer 4: change capacity"]
        K1["Workload headroom"] --- K2["Named owner and support"]
    end

    L1 ==> R
    L2 ==> R
    L3 ==> R
    L4 ==> R

    class R core
    class L1,L2,L3,L4 detail
    class C1,C2,W1,W2,D1,D2,K1,K2 key
```

---

## Attitudes and the expectation of benefit

Most research on technology adoption starts from the expectation that a person will benefit, and from the ease of getting there.

> **Definition — Perceived usefulness:** the degree to which a person believes that using a system will improve their job performance.

> **Definition — Perceived ease of use:** the degree to which a person believes that using a system will be free of effort.

### Study card — Davis (1989), the technology acceptance model

- **Design:** Fred Davis developed and validated multi-item scales for perceived usefulness and perceived ease of use, and related them to self-reported and measured use of information technology.
- **Findings:**
  - both constructs were reliably measured and related to acceptance and use;
  - perceived usefulness correlated more strongly with actual use than perceived ease of use did;
  - the analysis hinted that ease of use may influence usefulness, as well as acting directly on use.
- **Conclusion:** people tend to adopt a tool when they believe it helps them, and ease matters most through its effect on that belief.
- **Caveats:** the model was developed for information systems in the late 1980s. Its later extensions and the question of whether it transfers to generative AI, which produces variable output, are open. Self-report measures of attitude also carry bias.

> **Key point:** for readiness, ask first whether the person can name a specific task that will be better, not whether they like AI in general.

> **Watch out:** a person who finds the tool easy may still judge it useless for their work. Ease is necessary for adoption but does not create it.

---

## Expectations, social pressure and support

A later synthesis combined the main models of technology acceptance into one framework.

### Study card — Venkatesh, Morris, Davis and Davis (2003), the unified model

- **Design:** the authors reviewed eight established models of technology acceptance and tested a combined model with data from workers in several organisations.
- **Core constructs:**
  - **Performance expectancy** — the belief that the system will help with job performance;
  - **Effort expectancy** — the belief that the system is easy to use;
  - **Social influence** — the perception that important others think the person should use it;
  - **Facilitating conditions** — the belief that organisational and technical support exists.
- **Moderators:** age, gender, experience and whether use is voluntary change how strongly these constructs predict use.
- **Findings:** the combined model explained substantially more variance in intention and use than the individual models. The authors reported that its results held in the new organisations used to test it.
- **Caveats:** the study concerned workplace technology in the early 2000s; the moderator effects and their direction for generative AI have not been firmly established.

> **Definition — Facilitating conditions:** a person's belief that the organisational and technical infrastructure needed for use exists.

> **Definition — Social influence:** the degree to which a person perceives that important others believe they should use the system.

**In practice:** the unified model turns readiness into questions. Does the person expect a benefit? Do they expect the effort to be manageable? Do colleagues they respect use it? Does the infrastructure exist? The facilitating-conditions question is often the one a person cannot answer alone, and it is where most readiness gaps show.

**Figure 2.** How the unified model's constructs relate to the decision to use.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000

    PE["Performance expectancy<br/>it will help my work"] ==> BI["Intention to use"]
    EE["Effort expectancy<br/>it is manageable"] ==> BI
    SI["Social influence<br/>people I respect expect it"] ==> BI
    FC["Facilitating conditions<br/>support and infrastructure exist"] ==> U["Actual use"]
    BI ==> U
    FC -.-> BI

    MOD["Moderators: age, gender,<br/>experience, voluntariness"] -.-> PE
    MOD -.-> SI

    class PE,EE,SI key
    class FC accent
    class BI core
    class U good
    class MOD detail
```

---

## Individual change: where does the block sit?

Adoption is also a change in a person's way of working. A practitioner framework widely used in change management is the ADKAR model, published by Prosci, a change-management firm founded by Jeff Hiatt.

> **Definition — ADKAR:** a practitioner model of individual change with five building blocks: **Awareness** of the need for change, **Desire** to take part, **Knowledge** of how to change, **Ability** to put skills into practice, and **Reinforcement** that sustains the change.

- **Awareness** — the person understands why the workflow is changing.
- **Desire** — the person is willing to participate, even when it is inconvenient.
- **Knowledge** — the person knows what the new workflow involves, including its checks.
- **Ability** — the person can perform the new steps under real conditions.
- **Reinforcement** — the change is supported over time so that it does not revert.

The framework is best used diagnostically: a block at one building block points to a specific remedy. A person who is aware and willing but has no knowledge needs training; a person who has knowledge but no ability needs practice on real work; a person who lacks desire needs a reason tied to their own goals.

> **Watch out:** Prosci's own material says that movement between the building blocks is not automatic, and that people usually reach barrier points. Many secondary sources present ADKAR as a strict sequence. That reading goes beyond the framework, and the evidence that it predicts adoption is limited.

**Figure 3.** The five building blocks of individual change, with the loops that occur in practice.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000

    A["Awareness<br/>why it is changing"] ==> D["Desire<br/>willing to take part"]
    D ==> K["Knowledge<br/>what the new steps are"]
    K ==> AB["Ability<br/>can do it on real work"]
    AB ==> R["Reinforcement<br/>sustained over time"]
    AB -.-> K
    K -.-> D
    R -.-> AB

    class A,D key
    class K key
    class AB core
    class R good
```

---

## Skill readiness: the checking skills

Capability for an AI-augmented workflow is not only the ability to use a tool. It includes the skills that make use safe.

- **Framing** — stating the goal, audience, constraints and format clearly enough that the output can be judged.
- **Verification** — checking claims, numbers and references against sources the person trusts.
- **Calibrated trust** — relying on the tool where it has proved reliable and checking more closely where it has not.
- **Data handling** — knowing what may and may not be entered into a given tool, and why.
- **Recording** — noting what was checked and by whom, so that the work can be audited.
- **Recognising limits** — knowing the situations where the tool is likely to be wrong, and stopping there.

> **Definition — Calibrated trust:** reliance on a system that matches its actual reliability on the task at hand, neither higher nor lower.

> **Key point:** over-trust and under-trust are both readiness gaps. The first produces errors that reach others; the second wastes the tool's value and can exhaust the people who check everything by hand.

### The regulatory signal on AI literacy

The EU AI Act, in its Article 4, places an AI-literacy obligation on providers and deployers of AI systems. As adopted, it requires them to take measures to ensure a sufficient level of AI literacy among their staff.

The point for readiness is that the expectation of AI literacy is now written into law in at least one jurisdiction, and a person who can show it is better placed than one who cannot.

---

## Data readiness

Data is the condition most often decisive for AI workflows, because the workflow's inputs determine what may be sent to a tool and what the output may contain.

- **Classification** — does the organisation label data by sensitivity, and does the person know the label of the data they hold?
- **Personal data** — does the workflow include information about identifiable people? If so, is there a lawful basis and a stated purpose for processing it in that tool?
- **Client and contractual data** — do agreements with clients or suppliers restrict where their data may be processed?
- **Retention** — are prompts, outputs and logs kept by the tool, and for how long?
- **Minimisation** — can the workflow use a redacted or summarised version of the data rather than the original?
- **Provenance** — can the person say where each input came from and when it was last updated?

> **Key point:** a person ready to use AI in one workflow may be unready for the same tool with different data. Readiness must be assessed against the data in the workflow, not against the tool in general.

> **Watch out:** data readiness is often assumed because the person has access. Access is a permission to see data, not a decision that the data may be processed by a given tool.

## Condition readiness: the environment

Conditions are the most frequent blocker and the least visible to the individual. Check each of the following.

- **Approved tools** — is there a sanctioned tool for this work, and does the person have access?
- **Permitted data** — is the data this workflow needs allowed in that tool? Is its classification clear?
- **Policy** — are the rules on use, disclosure and review written and understood?
- **Time** — is time allocated for learning and checking, or does the workflow simply add to a full schedule?
- **Support** — is there someone to ask when the tool behaves unexpectedly?
- **Ownership** — is a named person accountable for the workflow's outputs?
- **Feedback channel** — is there a way to report errors that will change the workflow?

> **Watch out:** unapproved use of consumer tools is often a sign of unmet conditions, not simply of misconduct. A readiness assessment that finds it should ask what need the person was meeting and which approved route can meet it.

---

## Scoring a readiness profile

A simple self-assessment can organise the evidence. It is not a validated instrument; it is a structured way to ask the right questions.

1. **Name one workflow** — a specific chain of steps, not "using AI".
2. **Score each layer from 1 to 5** — where 1 is absent, 3 is partial and 5 is established, judged by evidence rather than intention.
3. **Write the evidence** — for each score, one sentence describing what the person has actually done, such as "checked three outputs against the source last week".
4. **Mark the gates** — some items are gates: a person cannot run the workflow without them. Typically these are permitted data, approved tool, verification ability and a named owner.
5. **Identify the lowest gate** — the workflow cannot start until each gate is passed, however high the other scores.
6. **Plan the smallest step** — close the lowest gate first, then re-score.

> **Remember:** a readiness score is a judgement at one moment. It should be redone after any change in tool, data, role or workload.

> **Formula — Gate rule:** adoption can proceed only when every gate is passed; the average of the other scores does not override a failed gate.

**Worked example (illustrative): an accountant preparing working papers**

| Layer | Score (1–5) | Evidence | Gate status |
|---|---|---|---|
| Capability | 4 | Frames instructions well; has checked outputs against source on two past tasks | Passed |
| Willingness | 3 | Sees a benefit for summaries; unsure about trusting figures | Passed, with a note to watch |
| Conditions | 2 | No approved tool covers client data; no time allocated | **Failed** (permitted data and approved tool) |
| Change capacity | 3 | Workload high in busy season; manager supportive | Partial |

- **Reading the profile:** capability and willingness are good; the failed gate is conditions. Training would not solve the problem.
- **Next step:** secure an approved tool for client data, then re-score. Only after that is it sensible to schedule the learning time that the workflow needs.

**Figure 4.** The gate logic for deciding whether adoption can proceed.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S["Choose one workflow"] ==> G1{"Permitted data and<br/>approved tool available?"}
    G1 -- "no" --> F1["Close this gate first<br/>then re-score"]
    G1 -- "yes" --> G2{"Verification skill<br/>demonstrated?"}
    G2 -- "no" --> F2["Practise checking<br/>on real, low-risk work"]
    G2 -- "yes" --> G3{"Named owner and<br/>time allocated?"}
    G3 -- "no" --> F3["Agree ownership<br/>and protected time"]
    G3 -- "yes" --> GO["Proceed with a pilot<br/>and a review date"]

    class S core
    class G1,G2,G3 key
    class F1,F2,F3 caution
    class GO good
```

---

## Readiness across a team

- **Mixed profiles are normal** — a team is rarely uniformly ready. The aim is to match roles to strengths: a skilled verifier may be the right person to own a check.
- **Pilot with the ready, but learn from the rest** — the people who are not yet ready reveal which conditions are missing.
- **Watch the reliance pattern** — a team in which one person checks everything for others has a readiness gap that the scores will not show.

**Figure 5.** A team placed by willingness and capability, with conditions still to be scored (illustrative positions).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111','quadrant1Fill':'#FFFFFF','quadrant2Fill':'#F2F2F2','quadrant3Fill':'#FFFFFF','quadrant4Fill':'#F2F2F2'}}}%%
quadrantChart
    title Team members by willingness and capability (illustrative positions)
    x-axis Cautious --> Willing
    y-axis Developing --> Capable
    quadrant-1 Ready to lead a pilot
    quadrant-2 Capable but cautious
    quadrant-3 Still building skill
    quadrant-4 Keen but needs checking support
    Member A: [0.85, 0.8]
    Member B: [0.75, 0.35]
    Member C: [0.2, 0.7]
    Member D: [0.3, 0.2]
```

---

## Case study (illustrative): an audit team's first working-paper pilot

- **Situation:** a mid-sized accountancy's audit team wanted to test an AI assistant for drafting working-paper summaries. Three of the eight staff were enthusiastic.
- **Problem:** after six weeks, the pilot had produced few summaries and no clear measure of benefit. Two summaries had gone to a manager with figures that did not match the client's records, caught by chance.
- **Self-assessment:**
  - capability was reasonable among the enthusiasts, but none had a documented checking routine;
  - willingness was high among three staff and cautious among five, with several saying they did not trust figures;
  - conditions were the main gap: the approved tool could not take client data, and the data classification for the working papers was unclear;
  - change capacity was low, because the team was in the middle of two audits.
- **Actions:**
  1. The firm's data owner classified the working papers and approved a tool with a suitable data agreement.
  2. The team wrote a short checking routine: every figure in a summary is matched to the source document, and the match is recorded.
  3. The pilot was moved to a quieter period and given a named owner.
  4. The enthusiasts paired with the cautious staff to check summaries together for two weeks.
- **Result:** the second pilot produced summaries that passed the team's check at a high rate, and the cautious staff reported greater trust, though the sample was small and the firm did not publish outcome measures (illustrative figures).
- **Side effects and caveats:** the checking routine took time that the team had not planned; it was accepted once managers counted it in the workload.
- **Lesson:** the first pilot failed because of conditions, not willingness. A readiness assessment that had started with conditions would have saved the effort spent on training and persuasion.

---

## Common errors in self-assessment

- **Scoring intention rather than evidence** — "I would use it if I had time" is a willingness statement, not a conditions score.
- **Confusing comfort with competence** — a person who is comfortable using a tool may still be unable to spot its errors.
- **Averaging away gates** — a high average can hide a failed gate that stops the workflow.
- **Assessing once** — readiness changes with the tool, the data, the role and the workload.
- **Ignoring the people who depend on the output** — the reader of a summary is also exposed to the workflow's risks.

> **Watch out:** a self-assessment that is never checked by someone else tends to flatter. A short review by a peer or manager, with the evidence in hand, is a cheap safeguard.

---

## Open Questions

- **Which readiness measures predict sustained adoption?**
  - Most evidence comes from earlier technologies; the transfer to generative AI is still being tested.
- **How should trust be measured?**
  - Self-reported trust and observed reliance often diverge, and the link between them is not well mapped.
- **Does readiness change as people gain experience with AI?**
  - Experience appears to moderate the effect of effort expectancy, but how far this extends to checking skill is unclear.
- **What is the right balance between individual and organisational readiness?**
  - Individuals can rarely fix conditions; the boundary of personal responsibility is still debated.

---

## Summary

- **Readiness** is the ability and willingness to change a specific workflow, together with the conditions that make the change possible.
- It has **four layers**: capability, willingness, conditions and change capacity. A strong layer does not compensate for a failed one.
- The **technology acceptance model** links perceived usefulness and perceived ease of use to adoption; usefulness has the stronger link to use.
- The **unified model** adds social influence and facilitating conditions, moderated by age, gender, experience and voluntariness.
- The **ADKAR** framework (Awareness, Desire, Knowledge, Ability, Reinforcement) is a practitioner model best used to locate a specific block, not as a strict sequence.
- **Calibrated trust** — matching reliance to actual reliability — is a central readiness skill; both over-trust and under-trust are gaps.
- Many organisations now face an **AI-literacy** expectation, which the EU AI Act includes; its current wording should be checked.
- Score each layer from **evidence**, identify the **gates** and close the **lowest gate** first.

---

## Self-Check

1. Define readiness for AI workflow adoption and explain why it is specific to a workflow.
2. Name the four layers of readiness and give one signal for each.
3. Why does a high score in one layer not compensate for a failed gate?
4. Distinguish perceived usefulness from perceived ease of use. Which one did Davis find more closely related to use, and what does that imply for an interview question?
5. List the four core constructs of the unified model and give a question that tests each.
6. What do the moderators of the unified model change about how the constructs predict use?
7. Describe the five ADKAR building blocks and match a remedy to a block where the person is stuck.
8. Why should ADKAR not be read as a strict sequence?
9. Define calibrated trust and explain why under-trust is also a readiness gap.
10. A colleague says, "I'm ready, I use AI every day." What evidence would you ask for before accepting that?
11. In the accountant example, why was the training not the first step?
12. Score a workflow you know on the four layers, mark its gates and name the lowest gate.
13. What is the risk of assessing readiness once and never again?

### Answer Key

1. Readiness is the degree to which a person or small team can and will change how a specific piece of work is done with AI, and the conditions allow it to be done safely. It is specific because a person can be ready for drafting but not for analysis of confidential data.
2. Capability: can frame instructions and verify output (evidence: a past check). Willingness: sees a concrete benefit and trusts appropriately (evidence: a stated, specific benefit). Conditions: approved tool and permitted data (evidence: access granted). Change capacity: workload headroom and a named owner (evidence: time in the calendar).
3. The workflow cannot run without its gates. A gate such as permitted data or verification ability is a precondition, so an average that is high on other layers does not make the workflow safe or possible.
4. Perceived usefulness is the belief that the system improves performance; perceived ease of use is the belief that it is free of effort. Davis found usefulness more closely related to use. An interview should therefore ask for a specific task the person expects to improve, before asking how easy the tool feels.
5. Performance expectancy: "Will it help my work?" Effort expectancy: "Will it be manageable?" Social influence: "Do people I respect expect me to use it?" Facilitating conditions: "Does the support and infrastructure exist?"
6. They change how strongly each construct predicts intention or use. For example, the influence of effort expectancy may differ between people with more and less experience, and social influence may matter more when use is mandatory.
7. Awareness (why change), Desire (willingness), Knowledge (what the new steps are), Ability (performing on real work), Reinforcement (sustaining it). A person who is aware and willing but lacks knowledge needs training; a person who knows the steps but cannot perform them under real conditions needs supervised practice.
8. Prosci's own material says movement between blocks is not automatic and people reach barrier points. Treating it as strict would send a person back to training when the actual block may be ability or reinforcement.
9. Calibrated trust is reliance that matches a system's actual reliability on the task. Under-trust is a gap because the person checks everything by hand, wasting the tool's value and exhausting checkers; it also prevents learning where the tool is genuinely reliable.
10. Ask what the person does with the output: how often they check it, against what source, what errors they have caught, whether they can explain where the tool fails, and whether the use involves permitted data. Frequency of use alone is not evidence of readiness.
11. The profile showed the failed gate was conditions: no approved tool for client data and unclear classification. Training would not have made the tool usable, so the first step was to secure the conditions.
12. Answers will vary. A good answer scores each layer with evidence, names a specific gate such as permitted data or verification, and identifies the lowest gate as the first thing to close.
13. Readiness changes with the tool, data, role and workload. A single assessment can become outdated quickly, and a team may believe itself ready on the basis of a past score.

---

## Glossary

| Term | Meaning |
|---|---|
| ADKAR | A practitioner model of individual change: Awareness, Desire, Knowledge, Ability, Reinforcement. |
| Calibrated trust | Reliance on a system that matches its actual reliability on a task. |
| Capability layer | The skills a person needs to perform and check a workflow. |
| Conditions layer | The tools, data, policy, time and support that make a workflow possible. |
| Effort expectancy | The belief that a system is manageable to use. |
| Facilitating conditions | The belief that organisational and technical support for use exists. |
| Gate | An item that must be passed before a workflow can start, however high other scores are. |
| Moderator | A factor that changes how strongly one construct predicts another. |
| Perceived ease of use | The belief that using a system will be free of effort. |
| Perceived usefulness | The belief that using a system will improve job performance. |
| Performance expectancy | The belief that a system will help with job performance. |
| Readiness | The ability and willingness to adopt a specific workflow change, with supportive conditions. |
| Social influence | The perception that important others expect a person to use a system. |
| Unified model | A combined model of technology acceptance with four core constructs. |
| Willingness layer | A person's desire to change and their calibrated trust in the result. |
