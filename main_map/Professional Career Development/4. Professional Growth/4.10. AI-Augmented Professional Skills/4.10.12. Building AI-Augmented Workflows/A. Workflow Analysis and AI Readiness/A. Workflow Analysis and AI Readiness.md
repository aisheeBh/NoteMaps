# A. Workflow Analysis and AI Readiness

A team that wants AI to help with its work usually begins with a tool. Someone opens a chat window, tries a few prompts on a good day, and judges the result by whether it feels useful. That order reverses the sensible sequence.

Before a tool is chosen, someone has to know what the work is, where its time goes, which steps depend on which, who checks the output, and whether the people around the work can absorb a change. Workflow analysis answers those questions. AI readiness is the judgement that follows: whether a specific workflow is ready for AI, in what form, and what evidence would show that the change helped.

> **Definition — Workflow analysis:** the disciplined description of how work is carried out, from the trigger that starts it to the output that ends it, including the decisions, handoffs, checks, waiting time and rework that happen along the way.

> **Definition — AI readiness:** the condition of a particular workflow, and of the people and organisation around it, that makes a change involving AI likely to be safe, worthwhile and measurable, judged on evidence rather than enthusiasm.

**Why it matters**

- Most disappointing AI experiments fail for reasons that were visible before the tool was switched on: unclear inputs, no owner for the output, unchecked errors, or a step that was never the bottleneck.
- A change to one step changes the steps around it. Without a map of those links, gains in one place reappear as delays or errors somewhere else.
- A baseline of how the work is done now is the only honest way to tell later whether AI made anything better.
- The skill is transferable. Whatever tools arrive next year, the questions about the work remain.

---

## Why analysis comes before the tool

### The tool-first trap

- A tool demonstration shows a task under favourable conditions: a clean input, a known example, an attentive user, and no deadline.
- Real work arrives messy. The input is incomplete, the context lives in someone's head, and the output must pass through two other people before it matters.
- When the tool is chosen first, the team selects the task that is easiest to demonstrate, not the one that carries the most value or the least risk.
- The result is often a pilot that looks impressive in a meeting and changes nothing measurable in the workflow it was meant to improve.

> **Watch out:** a step that becomes faster can make the whole workflow slower. If the output now arrives faster but needs more checking, the time saved at the step is spent further down the chain.

### What the analysis is for

The purpose of analysis is not to produce a document. It is to make three judgements that a tool cannot make for the team:

- **Value:** where does the work consume effort that is out of proportion to the value it creates?
- **Fit:** which parts of the work have inputs and outputs that a language model or similar system can plausibly handle, and which parts depend on judgement, relationships or context that the system cannot see?
- **Consequence:** if a part of the work is changed and it goes wrong, who notices, how soon, and at what cost?

Each judgement needs evidence from the work itself. Opinion about the work is a starting point for enquiry, not a finding. This is why analysis is treated here as a precondition for choosing a tool, and not as a bureaucratic step that follows the choice.

---

## The vocabulary of a workflow

A workflow is a chain of linked steps that turns an input into an output for a purpose. Several terms are used throughout this subject, and they need to be used consistently or the analysis becomes impossible to compare across people and time.

> **Definition — Trigger:** the event or request that starts a run of the workflow, such as an email arriving, a form being submitted or a monthly deadline approaching.

> **Definition — Transformation:** a step that changes material from one form to another, such as drafting a reply, sorting records, calculating a figure or summarising a document.

> **Definition — Decision point:** a place where the work branches, and where someone or something chooses which path to follow.

> **Definition — Handoff:** the moment work passes from one person, team or system to another. Handoffs are where information is most often lost and where waiting is most often hidden.

> **Definition — Check:** a step that tests whether an output meets a standard before it moves on. A check is only a real check if someone can tell whether it failed.

These terms appear in the diagram below, which shows the parts of a single run of a workflow. The same anatomy applies whether the workflow is a single person's weekly reporting or a multi-team claims process.

**Figure 1.** The parts of one run of a workflow, from trigger to output, with the feedback that returns errors to an earlier step.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222
    T["Trigger (request, event or deadline)"] ==> IN["Inputs (documents, data, context)"]
    IN ==> ST["Transformation (draft, sort, calculate)"]
    ST ==> DP("Decision point (who decides and on what criteria)")
    DP ==> HO["Handoff (to the next person or system)"]
    HO ==> QC("Check (who tests the output and against what)")
    QC ==> OUT["Output (product, record or decision)"]
    QC -.-> FB["Errors returned to an earlier step"]
    FB -.-> ST
    class T,IN key
    class ST core
    class DP,QC accent
    class HO detail
    class OUT good
    class FB muted
```

A common mistake is to describe a workflow only by its transformations, the parts that appear on a productivity slide. The decisions, handoffs and checks are where most of the risk sits and where most of the waiting is hidden. An analysis that omits them will recommend changes to the most visible step, which is rarely the most valuable one.

> **Key point:** a workflow is defined by its links as much as by its steps. The links carry the information, the authority and the delay.

---

## Central frameworks

Five ideas do most of the work in this subject. They are not competing theories of the same thing. Each answers a different question, and a competent analyst uses all of them.

### Automation, augmentation and assistance

The first question for any step is who performs it and who remains accountable for it. Three modes are commonly distinguished, and they differ in who decides and who checks.

| Attribute | Automation | Augmentation | Assistance |
|---|---|---|---|
| Who performs the step | The system, end to end | The person, with the system producing material or options | The person, with the system answering questions or giving feedback |
| Who decides | The system, within rules set in advance | The person, after reviewing system output | The person, on their own judgement |
| Who checks the result | A monitoring process, sampling or exception handling | The person, before the output is used | The person, as part of the work |
| Typical risk | Errors that spread unnoticed across many cases | Over-reliance on output that looks fluent | Slow erosion of the person's own skill and judgement |
| Illustrative example | Routing standard enquiries to the correct queue | Drafting a report that a manager then edits and approves | Explaining an unfamiliar regulation during the analysis of a case |

The table shows that the modes are not ranked by ambition. A modest assistance use can be safer and more valuable than an ambitious automation, depending on the consequences of error. The right mode is chosen for each step, not for the workflow as a whole.

> **In practice:** many professional workflows mix all three modes. Mixing them is normal; what matters is that for every step someone can say which mode applies and who would notice a failure.

### The jagged frontier of capability

The second framework concerns the reliability of the tool across tasks. The capability of current language-based systems is uneven: strong on some tasks, unreliable on others, and not always predictable from how difficult the task looks to a human.

> **Definition — Jagged frontier:** the boundary between tasks that an AI system performs reliably and tasks it does not, which runs through sets of tasks that look similar in difficulty to a human observer.

**Study card — Dell'Acqua and colleagues (working paper, 2023)**

- **Design:** a field experiment with consultants at Boston Consulting Group. Participants were given a set of tasks, some inside the capability of the AI tool and one deliberately outside it, and performed them with or without AI assistance.
  - Inside the frontier, the consultants with AI completed the work faster and at a higher standard than those without.
  - On the task designed to fall outside the frontier, the consultants with AI did worse than the group without it.
- **Results:** assistance improved performance where the tool was reliable and reduced accuracy where it was not. Lower-performing participants tended to gain most on the tasks inside the frontier.
- **Conclusion:** a task that looks equally demanding to a person may lie on opposite sides of the frontier. The study reflects a specific tool at one point in time, so the location of the frontier is a question to test in each workflow, not a fixed fact.

The diagram below turns this finding into a decision flow for a single task. The key move is to ask whether the task is inside the tool's reliable range before asking whether the tool is helpful.

**Figure 2.** A decision flow for a single task, showing why the frontier must be located before assistance is assumed to help.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222
    A["A task that looks ordinary to a person"] ==> B("Is the task inside what the tool reliably does?")
    B ==> C["Inside: assistance can improve speed and quality, if checked"]
    B -.-> D["Outside: assistance can lower accuracy while sounding fluent"]
    C ==> E("Can someone able to judge the output check it?")
    D ==> F["Keep the task with a person, or use another method"]
    E ==> G["Use, with a recorded check"]
    E -.-> F
    class A key
    class B,E accent
    class C detail
    class D caution
    class F muted
    class G good
```

> **Watch out:** the frontier is not visible in the output. A fluent wrong answer looks the same as a fluent right one. This is why the check, not the appearance of the output, determines whether a task is safe to hand over.

### Complexity and near-decomposability

The third framework explains why a workflow can be changed in parts and why some changes travel far. Herbert Simon's 1962 essay on the architecture of complex systems argued that many complex systems are organised so that interactions within their parts are stronger than interactions between them. Such systems can be understood and changed piece by piece, at least in the short run, because each part behaves largely independently of the others.

> **Definition — Near-decomposability:** a property of a system in which the parts interact strongly within themselves and weakly with one another, so that short-run behaviour of each part is approximately independent of the rest.

For workflow analysis the idea has two consequences. First, where a workflow is near-decomposable, a change to one part can be tested with limited risk to the others, which makes it a good candidate for early pilots. Second, where the links are dense, a change anywhere can cascade: a shared output, a common queue, or a single approver can carry the effect into several other steps at once.

Simon's own argument is about systems in general, and its application to organisations involving people is less direct. Commentators have questioned how far the decomposition holds when the parts are social, because informal influence and shared attention do not respect the boundaries drawn on a diagram.

> **Remember:** complexity is a property of links, not of the number of steps. A long workflow with independent parts can be safer to change than a short one with a single shared bottleneck.

### Readiness as layers

The fourth framework treats readiness as more than enthusiasm. A workflow can be ready in one respect and not in another. Four layers recur in the practice literature, and they are used here as a way of seeing the problem rather than as a fixed model.

- **Capability:** whether the people involved have the skill to perform the work, to direct the tool and to judge the output.
- **Willingness:** whether they want the change, and whether their trust in the tool is matched to how reliable it actually is in this workflow.
- **Conditions:** whether the data, access, tools, policy and time needed for the change exist.
- **Change capacity:** whether the team or organisation can absorb a disruption without the service it provides falling apart.

The layers are not compensatory. A workflow with excellent capability and willing people but no owner for its output is not ready, because no one can accept responsibility for the change. The diagram shows the layers in order, with gates that stop progress whatever the other layers say.

> **Definition — Gate:** a condition that must be met before a workflow can proceed, which is not weighted against other conditions and cannot be offset by strength elsewhere. Typical gates are an unowned output and a non-negotiable regulatory or safety risk.

**Figure 3.** The readiness layers for one workflow, and the gates that stop progress regardless of the other scores.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222
    CAP["Capability (skill to do and to judge the work)"] ==> WIL["Willingness (desire to change and matched trust)"]
    WIL ==> CON["Conditions (data, access, tools, policy, time)"]
    CON ==> CHC["Change capacity (ability to absorb disruption)"]
    G1("Gate: an owner accepts the output") ==> CHC
    G2("Gate: no unmanaged regulatory or safety risk") ==> CHC
    CHC ==> OUTR["Readiness judgement for one named workflow"]
    G1 -.-> STOP["Stop: close the gate first"]
    G2 -.-> STOP
    class CAP key
    class WIL,CON detail
    class CHC accent
    class G1,G2 caution
    class OUTR good
    class STOP muted
```

### Evidence grades and measurement

The fifth framework concerns how strongly a claim about the work has been established. Statements about workflows usually arrive as assertions: someone says the process takes two days, that the checks are rarely missed, or that the tool saves an hour. Each claim can be strengthened by moving it up a ladder of evidence, and the strength of a readiness judgement is limited by the weakest grade among the claims it depends on.

> **Definition — Evidence grade:** a rating of how a claim about a workflow was established, from an unsupported assertion, through a written record, an observation, a measurement against a baseline, to an independent check that the measurement can be repeated.

**Figure 4.** The evidence grades for a claim about a workflow, from assertion to independent verification.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222
    AS["Asserted (someone says it is so)"] ==> DO["Documented (written down with a date)"]
    DO ==> OB["Observed (seen in the work as it happens)"]
    OB ==> ME["Measured (counted against a baseline)"]
    ME ==> VE("Verified (checked independently and repeatable)")
    class AS muted
    class DO detail
    class OB key
    class ME accent
    class VE good
```

Measurement itself has a history of misuse. When a number becomes the thing people are judged by, their behaviour tends to bend towards the number and away from the purpose it was meant to serve. The point applies directly to workflow metrics.

Once people are judged on hours saved or tickets closed, they can shift their effort to what is counted, sometimes at the expense of what was meant. Measurement for readiness is therefore most useful when it is paired with a measure of quality and a measure of how people experienced the change, so that gaming shows up.

> **Watch out:** a metric that improves after a change is not proof that the change caused the improvement. Without a baseline recorded before the change, and a comparison group or a stable trend, the improvement may reflect a new quarter, a different team mix or a changed definition.

---

## How the parts interact

The five frameworks are not used in a straight line. They form a loop in which each answer changes the question that follows. Observation reveals what is actually done, which may differ from what is documented. A baseline fixes that picture so later change can be compared against it. Dependencies show where a change will travel, and complexity shows how far and how badly. Readiness shows whether the people and conditions can carry it.

Only then is it sensible to choose a candidate and test it, judged against the baseline recorded at the start. Each completed test revises the picture of the work, and the loop begins again.

**Figure 5.** The analytical loop by which an observation of the work becomes a tested change and a revised picture of the work.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222
    O["Observe the work as it is done"] ==> B["Record a dated baseline"]
    B ==> D["Trace dependencies and loops"]
    D ==> C["Judge complexity and cascade risk"]
    C ==> R["Assess readiness, gate by gate"]
    R ==> P("Choose and test one candidate change")
    P ==> M["Measure against the baseline"]
    M -.-> O
    M ==> V["Revise the picture of the work"]
    V -.-> B
    class O key
    class B core
    class D,C detail
    class R accent
    class P accent
    class M good
    class V muted
```

Several interactions deserve particular attention because they are where analyses most often go wrong.

- **Dependencies decide where value goes.** A step that is accelerated only hands its work to the next step, which may be the new constraint. The benefit is real only where the constraint moves with it.
- **Complexity decides how safe the first change is.** Dense, shared, feedback-rich workflows are poor places to start, because a fault in one part propagates through all the others before anyone sees it.
- **Readiness decides the sequence.** A workflow with strong capability but no owner should be fixed before it is automated, because automation without an owner multiplies the cost of every unnoticed error.
- **Measurement decides what the team can learn.** A change that is not measured against a baseline produces an anecdote. An anecdote can still be useful, but it cannot be used to justify the next change at scale.
- **Governance decides who may act.** Responsibilities for the decision, the check and the record need to be settled before the change, because they cannot be settled easily afterwards.

> **Key point:** the interactions matter more than any single framework. An analysis that gets each part right but ignores the links between them will recommend changes that look sound in isolation and fail in the workflow.

---

## The main debates

Several questions in this subject remain under active dispute. A professional should know where the disagreements lie, what each side relies on, and what would settle the matter, rather than adopting a single position as settled.

### Do AI tools help experts or novices most?

- **Evidence for larger gains among less experienced workers:**

**Study card — Brynjolfsson, Li and Raymond (generative AI at work, working paper and later journal publication)**

- **Design:** a staggered rollout of a generative AI conversational assistant to customer-support agents at a single firm, comparing productivity measured as issues resolved per hour before and after access.
- **Results:** the average gain was positive, and it was concentrated among less experienced and lower-skilled agents, whose speed and quality improved. The most experienced agents saw small gains in speed and, in the published analysis, small declines in quality.
- **Conclusion:** where the tool captures the practice of more productive colleagues, it can narrow differences between workers. The finding is for one kind of work and one deployment, and the authors interpret it as one possibility rather than a general law.

- **Evidence that experienced workers can be slowed:**

**Study card — METR randomised trial (2025) (contested)**

- **Design:** experienced open-source developers worked on real tasks in mature codebases, with AI tools allowed on some tasks and prohibited on others, assigned at random.
- **Results:** on average, the tasks took longer when AI was allowed. Participants had expected AI to speed them up, and afterwards still believed it had helped, which is at odds with the measured times.
- **Conclusion:** contested. The authors describe the result as a snapshot of early-2025 tools in one setting, and warn that it does not show that future tools will not help in the same setting. Critics note that which tasks were submitted may have been shaped by the participants' own judgements about what AI could do, which is a possible selection effect.

> **Watch out:** the two studies do not contradict each other as cleanly as headlines suggest. They concern different work, different tools and different measures of quality. Each is evidence about a particular workflow, not a verdict on AI in general.

### Is task exposure a useful predictor?

- Several research groups have estimated how much of the content of different jobs could in principle be affected by language models, by matching tasks to what such models can do.
- Such measures identify where change could happen. They do not establish whether that change would be beneficial, because a task that a model can perform may still produce output that costs more to check than it saves.
- The contested point is whether exposure at the level of occupations is a useful guide for an individual workflow. Analysts who work at the workflow level generally find that the variation inside a job matters more than the average across it.

> **Remember:** exposure answers "could this change?" Readiness answers "should it change, here, now, and how would we know?"

### Do measured gains hold beyond the pilot?

- Pilots are usually run under conditions that are kinder than those of a full rollout: a motivated team, close supervision, a clean dataset, and attention from people who want the result to succeed.
- Integration, ownership, maintenance and the costs of checking tend to appear later, when the pilot's conditions have gone. Their effects are rarely measured in the pilot itself.
- Headline claims that most AI pilots fail to deliver value are widely quoted, but their methods have been questioned. The fair position is that the rate of failure is contested and that the conditions for scaling are a real, under-measured risk.

### Does automation erode the skills that people need when things go wrong?

- The concern is old. Lisanne Bainbridge's 1983 paper on the ironies of automation argued that automating a process tends to leave the human operator with the rare, hard interventions, while removing the routine practice that would keep those skills sharp.

**Study card — Bainbridge (1983) (the argument, not an experiment)**

- **Design:** an analytical paper drawing on experience of industrial process control, describing how automation changes the operator's task.
- **Results:** the paper argued that the more advanced the automation, the more critical the operator's contribution during abnormal conditions, and that the operator has little ongoing practice in those conditions.
- **Conclusion:** the irony is that automation can make the human role more demanding while making practice less frequent. Later commentary has argued that the problem remains open, but the degree to which it affects any particular workflow is an empirical question that must be answered in that workflow.

> **Watch out:** the irony is a reason to design deliberate practice and periodic manual work into an automated workflow. It is not a reason to refuse automation, because the alternative is often worse.

### Should readiness be scored at all?

- Scores are convenient for comparing workflows, and a number can make a decision feel objective.
- A score can also create false precision. Weights and thresholds are chosen by people, and a score that looks precise can hide arbitrary choices.
- The defensible position is that scores are useful when their criteria are explicit, tested against outcomes, and paired with the gates and the evidence grades described above. A bare score is a hypothesis, not a readiness judgement.

---

## Professional practice

### Who does this analysis, and with what authority

- The analysis is performed by people who sit close to the work: process owners, operations analysts, team leads, and practitioners who run the workflow themselves. Specialist change or technology staff often support the analysis but should not replace the people who know the work.
- Authority matters. An analyst who can observe the work, request records and speak to people across the boundaries of a team will see the links that a local manager cannot. An analysis that only the local team can access will miss the handoffs that matter most.
- Owners should not be the only people who judge their own workflow. Independent review, or a second person who did not design the change, protects against optimism and against the quiet exclusion of inconvenient evidence.

### Sequencing the work

Experienced practitioners tend to follow a few principles, whatever the tool.

1. **Describe the work before naming a remedy.** A description written before a tool was chosen is less likely to be bent to fit the tool.
2. **Record the baseline before the change.** A baseline recorded after the change is a reconstruction, and reconstructions flatter the change.
3. **Start where the consequences of error are small and the checks are quick.** Early learning is cheap in such places, and the team builds the habit of checking before the stakes are high.
4. **Set success and stopping criteria in advance.** Deciding what would count as failure before the test is the most effective protection against rationalising a poor result afterwards.

> **In practice:** a workflow analysis that ends with a clear decision not to change a particular step, with reasons, is a successful analysis. Declining a change is a judgement the work often needs.

### Observing people and their work

- Observation of work involves people who may feel judged. Their consent, the purpose of the observation, and the minimum data needed should be settled first.
- Records of individual activity are sensitive. Analysis should aggregate them where possible and should not be used for performance decisions unless the people involved know that and agree to it.
- Self-reported estimates of time are useful for finding where time might go but are not reliable measures on their own. Logs, observation and system traces are better cross-checks.

### Governance and regulation

- The **NIST AI Risk Management Framework 1.0**, released on 26 January 2023, organises AI risk work into four functions. GOVERN is cross-cutting and sets the policies, roles and accountability that the others depend on. MAP establishes the context and the risks of a specific system. MEASURE analyses and tracks the identified risks. MANAGE allocates resources to them.

**Figure 6.** The four functions of the NIST AI Risk Management Framework, with GOVERN applying across the other three. The functions are not a strict sequence of stages.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222
    GOV["GOVERN (policies, roles and accountability across all functions)"] -.-> MAP
    GOV -.-> MEA["MEASURE (analyse and track the identified risks)"]
    GOV -.-> MAN["MANAGE (allocate resources to mapped and measured risks)"]
    MAP["MAP (context and risks of one specific AI system)"] ==> MEA
    MEA ==> MAN
    MAN -.-> MAP
    class GOV core
    class MAP key
    class MEA,MAN detail
```

- The framework is voluntary. It is a structure for thinking about risk and does not certify that any workflow is ready.
- **EU AI Act, Article 4**, on AI literacy has applied since 2 February 2025. It requires providers and deployers of AI systems to take measures to ensure a sufficient level of AI literacy among their staff and others operating systems on their behalf. It does not guarantee any specific level for any individual, and what counts as sufficient depends on role and exposure.
- International management-system standards for AI, such as ISO/IEC 42001, describe how an organisation can govern AI use. They do not produce a readiness score, and certification under such a standard is not a finding that a particular workflow is ready.

> **Watch out:** a governance framework tells an organisation what to ask and who must answer. It does not tell the analyst whether the answer is true. The evidence still has to be gathered from the work.

---

## Case study (illustrative): choosing the first AI step in a claims team

- **Situation:** a claims team of twelve people in a mid-sized insurance firm handles motor and property claims. Leaders wanted an AI pilot within a quarter and had shortlisted three tasks: summarising incoming claim documents, drafting first replies to policyholders, and reviewing complex claims that had been escalated.
- **Problem:** the first proposal was to start with the escalated claims, because they consumed the most senior time and were the most visible. The team lead was uneasy. Escalated claims were rare and involved legal judgement, and no one could say how often a senior reviewer had overturned a decision made at the first stage.
- **Diagnosis:** a short analysis recorded the work as it was done, not as it was documented.
  1. The team lead and an analyst observed a week of work and logged each claim's path, including the waits and the rework.
  2. They found that most rework came from incomplete documents received at intake, not from the drafting or review steps. That finding was unexpected and had not been raised in earlier meetings.
  3. They traced dependencies. Document summaries fed the decision to escalate, so an error at intake would travel quietly into the escalation queue.
  4. They judged checkability. Drafted replies were short, checked by a team member before sending, and the check was an existing habit. Escalated reviews had no fixed standard of comparison.
- **Actions:** the team decided to pilot drafting of first replies, with a recorded baseline of turnaround and rework, a named owner for each reply, and a stopping rule set in advance. The intake document problem was addressed separately, through a checklist agreed with the brokers who sent the documents. Escalated reviews were deferred until a baseline of senior decisions existed.
- **Result (illustrative):** after eight weeks, first-reply turnaround fell and rework stayed level. The intake fix reduced incomplete documents, which affected the drafting pilot more than the drafting tool itself.
- **Side effects / caveats:** two reviewers reported that drafted replies sounded more confident than their underlying evidence warranted, and the team added a rule that every reply must cite the document it relied on. Fewer than eight weeks would not have shown the seasonal pattern in claims.
- **Lesson:** the most visible task was not the right first step. Analysis moved the team from the step it wanted to change to the step that was limiting everything else, and it set the terms on which the pilot could be judged.

---

## Worked example (illustrative figures): triaging three candidate workflows

**Situation:** a unit has three candidate workflows for an AI pilot. The figures below are illustrative, not measured, and are used only to show the reasoning.

**Steps**

1. Compute the monthly hours spent on each workflow, using the formula below.
2. Adjust for rework and waiting, which are often invisible in the headline figure.
3. Trace what depends on each workflow's output.
4. Judge how easily each output can be checked by someone able to judge it.
5. Compare the candidates and choose a first test that is valuable, safe to check and informative.

> **Formula:** monthly hours = occurrences per month × minutes per occurrence ÷ 60.

| Workflow (illustrative) | Monthly hours | Rework share (illustrative) | Downstream dependence | Ease of checking |
|---|---|---|---|---|
| Summarising policy documents for internal staff | 50 (120 × 25 ÷ 60) | 20% | High: summaries inform decisions on the advice given to clients | Moderate: the summary can be compared against the source document |
| Drafting routine status letters | 40 (400 × 6 ÷ 60) | 5% | Low: each letter is read by one person before sending | High: the letter is short and the reader can see errors at once |
| Handling complex exceptions | 45 (30 × 90 ÷ 60) | 35% | High: exceptions change the outcome for the client and feed later steps | Low: correct handling depends on judgement with no fixed standard |

**Conclusion:** the policy-summary workflow has the largest headline volume, but its outputs feed decisions, so an error travels into work the team does not see. The exception workflow carries the most rework and the least checkability, and it is a poor place to start a first test. The status-letter workflow is the most modest in volume, but its outputs are easy to check, its errors are visible, and its dependence is low. It is the sensible first test, and a success there gives a baseline and a habit of checking that can then be carried into the summary work.

> **Watch out:** the largest number is not the best first candidate. Volume must be weighed against the cost of error, the ease of checking and the links to other work. A high-volume workflow with hidden downstream effects can be a worse first choice than a smaller one whose consequences are contained.

---

## Open Questions

- **Where does the jagged frontier lie for a given workflow, and can it be located without trial?**
  - Current evidence is largely from specific tools and specific tasks. Whether a frontier can be mapped in advance, or only found by testing, is unresolved.
- **Do gains measured in pilots persist once the conditions of the pilot are removed?**
  - Measurements of sustained effects are scarce, and the costs of integration and checking are seldom recorded in the pilot itself.
- **Does working alongside a capable tool build or erode the skill needed to judge its output?**
  - Early studies point in different directions and depend on the design. Bainbridge's argument suggests erosion where practice disappears, but the size of the effect in ordinary work is not settled.
- **Can readiness be assessed reliably by people who have a stake in the outcome?**
  - Owners are best placed to know the work and are also the people most likely to be optimistic about it. How to combine insider knowledge with independent challenge is a practical question without a settled answer.
- **How should a team measure quality for work whose correct answer is contested?**
  - Many professional outputs have no single right answer, so the standard for checking is itself a judgement, and different reviewers may disagree about the same output.

---

## Summary

- **Workflow analysis** describes how work is actually carried out, through its trigger, steps, decisions, handoffs, checks and outputs, before any tool is chosen.
- **AI readiness** is a judgement about a specific workflow and the people and conditions around it, made on evidence rather than enthusiasm.
- **Automation, augmentation and assistance** differ in who decides and who checks; the right mode is chosen for each step.
- The **jagged frontier** means that tasks which look similar to a person may fall on opposite sides of an AI tool's reliable performance, so the frontier must be located before assistance is assumed to help.
- **Near-decomposability** explains why some workflows can be changed in parts while others carry a change far; the density of links, not the number of steps, drives the risk.
- Readiness has **layers** (capability, willingness, conditions and change capacity), and **gates** stop progress whatever the other layers show.
- **Evidence grades** limit how far a claim can be trusted; a measure is only useful against a baseline recorded before the change.
- **The measure-target effect:** once a measure becomes the target people are judged on, it stops being a good guide to the purpose it served, so measures must be paired with quality and experience.
- The **main debates** concern who benefits most from AI tools, whether task exposure predicts value, whether pilot gains persist, whether automation erodes skill, and whether readiness should be scored; several of these findings are contested.
- **Governance** frameworks, including the NIST AI Risk Management Framework and the AI literacy requirement in Article 4 of the EU AI Act, set out what an organisation must answer; they do not establish that a workflow is ready.

---

## Self-Check

1. In your own words, what is the difference between a tool-first approach and an analysis-first approach to AI in a workflow?
2. Name the parts of one run of a workflow, and say which of them most often hides risk.
3. Define automation, augmentation and assistance in terms of who decides and who checks.
4. Why is a fluent output not evidence that a task lies inside the jagged frontier?
5. Explain near-decomposability and say why it matters for choosing the first change.
6. Why are readiness layers not compensatory, and what does a gate do that a weighted score cannot?
7. Rank these claims by evidence grade: "the team says the checks are rarely missed"; "the checks were logged for two weeks against a baseline"; "a second analyst re-observed the same checks and recorded the same result."
8. What is the measure-target effect, and what should be paired with a workflow metric to guard against it?
9. Summarise the two studies on experience and productivity and explain why they do not simply contradict each other.
10. Bainbridge argued that automation can make the human role more demanding while reducing practice. What follows for workflow design?
11. A workflow has high monthly volume, heavy rework and no fixed standard for checking. Why might it be a poor first pilot even though its headline hours are large?
12. Why is a readiness score that has no stated criteria a hypothesis rather than a judgement?
13. What does the NIST AI Risk Management Framework's GOVERN function do for the other functions, and why does that matter for a pilot?
14. A manager proposes that a pilot be judged by the number of tasks completed per week, with no quality measure. Using the ideas in this subject, explain the risk and propose what to add.
15. Evaluate this claim: "Because the tool performed well in our demonstration, the workflow is ready for AI." Identify what evidence is missing.

### Answer Key

1. A tool-first approach picks a tool and looks for a task to use it on, usually the most demonstrable one. An analysis-first approach describes the work, its value, dependencies and consequences of error, and then decides whether and where a tool helps.
2. The trigger, inputs, transformations, decision points, handoffs, checks and outputs, with any feedback that returns errors to an earlier step. Decision points, handoffs and checks most often hide risk and waiting, because they are where authority is unclear and where information passes between people.
3. Automation: the system performs and decides within rules set in advance, and a monitoring process or exception handling checks it. Augmentation: the person decides after reviewing system output, and checks it before use. Assistance: the person performs and decides, using the system for help, and checks their own work.
4. The fluency of an output reflects the tool's style, not its accuracy. The frontier is visible only through checking, and a wrong answer may look as convincing as a right one. The check, not the appearance, determines whether the task is safe to hand over.
5. Near-decomposability describes systems whose parts interact strongly within themselves and weakly between them, so that each part behaves largely independently in the short run. It matters because a change to a near-decomposable part can be tested with limited risk to the others, which makes such a part a good first candidate; a dense, shared workflow carries a change through many links and is a poor place to start.
6. A workflow can be strong in one layer and weak in another, and an unowned output or unmanaged risk means no one can accept the change, however capable the team. A gate stops progress regardless of other scores; a weighted score lets strength in one place offset weakness in another, which is exactly what should not happen for a non-negotiable condition.
7. The team's statement is an assertion, the two-week logged baseline is measured against a baseline, and the independent re-observation with the same result is verified. The order from weakest to strongest is assertion, then measurement against a baseline, then verification by an independent check that can be repeated.
8. The measure-target effect is that once a measure becomes the target people are judged on, they adjust their behaviour to what is counted, and the number stops reflecting the purpose it was meant to serve. A workflow metric should be paired with a quality guardrail and a measure of how people experience the change, so that gaming becomes visible.
9. One study found the largest gains among less experienced customer-support agents. The other found that experienced developers took longer on average with AI allowed, in one setting. They concern different work, tools and measures, so the disagreement is about scope as much as direction.
10. The human role may need deliberate practice and periodic manual work built into the design, because the rare hard interventions require skills that routine work would otherwise keep sharp. This is a reason to design for practice, not a reason to reject automation.
11. High volume multiplies any error, and rework of that size means the process is already costly. A workflow without a fixed standard for checking gives no reliable way to see whether the tool made things better. A first pilot should be valuable, safe to check and informative, and this workflow fails on the second and third counts.
12. A score without stated criteria, weights and thresholds cannot be inspected, challenged or tested against outcomes, so its apparent precision can hide arbitrary choices. It becomes a judgement only when the criteria are explicit, the evidence is graded, the gates are applied, and the score has been checked against what actually happened.
13. GOVERN sets the policies, roles and accountability that the other functions rely on, and it is treated as cross-cutting. For a pilot, it settles who owns the output, who may approve a change and what risks are unacceptable, before the work begins; without it, the other functions have no authority to act on what they find.
14. Counting tasks completed rewards speed and volume, and a team can raise the count by skipping checks or by taking easier tasks. Add a quality measure that is checked independently, a rework measure, and a measure of how people experience the change, and record each against a baseline taken before the pilot.
15. A demonstration shows the tool on a favourable task under favourable conditions. Missing evidence includes a recorded baseline of the real workflow, the frequency and cost of errors, the checks and who performs them, the dependencies on other steps, the owner of the output, and a measured result over real work.

---

## Glossary

| Term | Meaning |
|---|---|
| AI readiness | The condition of a specific workflow, and its people and organisation, that makes an AI-related change safe, worthwhile and measurable. |
| Assistance | A mode in which the person performs and decides, and the system answers questions or gives feedback. |
| Augmentation | A mode in which the person decides after reviewing system output, which they check before use. |
| Automation | A mode in which the system performs and decides within preset rules, with monitoring or exception handling. |
| Baseline | A dated, evidenced record of how the work is carried out before a change, against which the change is measured. |
| Check | A step that tests whether an output meets a standard before it moves on. |
| Decision point | A place where the work branches and someone or something chooses the path. |
| Evidence grade | A rating of how a claim about a workflow was established, from assertion to independent verification. |
| Gate | A condition that must be met before progress, not weighted against other conditions. |
| Handoff | The moment work passes from one person, team or system to another. |
| Jagged frontier | The boundary between tasks an AI system performs reliably and those it does not, which cuts through tasks that look similar to people. |
| Measure-target effect | The tendency of a measure to stop reflecting its purpose once people are judged on it. |
| Near-decomposability | A property of systems whose parts interact strongly within themselves and weakly between them. |
| Trigger | The event or request that starts a run of a workflow. |
| Workflow analysis | The disciplined description of how work is carried out, from trigger to output, including decisions, handoffs, checks, waiting and rework. |
