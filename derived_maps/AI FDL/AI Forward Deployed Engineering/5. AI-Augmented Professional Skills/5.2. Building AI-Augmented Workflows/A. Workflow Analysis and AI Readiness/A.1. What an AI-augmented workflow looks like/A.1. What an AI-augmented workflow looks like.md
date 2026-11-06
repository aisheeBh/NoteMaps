# A.1. What an AI-augmented workflow looks like

A consultant drafts a client summary by copying figures from three spreadsheets, rewriting the same paragraphs for the fourth time and checking the numbers twice. A customer-support agent reads a long complaint, searches the knowledge base, and types a reply from memory. A finance analyst reconciles two ledgers line by line every month.

Each of these is a **workflow**: a chain of linked steps that turns inputs into a finished output. In each case, an AI system can now take over some steps, help with others, and change what the person must still do. The question is how the chain should be rebuilt around it.

> **Definition — AI-augmented workflow:** a sequence of linked steps that produces a piece of work, in which an AI system performs or assists some steps while a person keeps responsibility for the goal, the judgement and the outcome.

**Why this matters**

- Most professional value is produced by chains of steps, not by isolated tasks, so AI changes results only when the whole chain is considered.
- Adding a tool to one step often moves work, delay or risk to another step, sometimes invisibly.
- Organisations that adopt AI without redesigning the chain tend to see faster drafts but unchanged cycle times, because checking, handing over and approving still take as long as before.
- The person's role changes from doing every step to deciding, checking and owning the result. That change is a skill in itself.

---

## What a workflow is made of

Before an AI can be placed inside a workflow, the workflow needs to be described in parts. Most professional workflows share the same components.

- **Trigger** — the event that starts the work.
  - *e.g.* a client request, the end of a month, a new support ticket.
- **Inputs** — the material the work needs.
  - *e.g.* data exports, past emails, policy documents, a brief.
- **Transformations** — the steps that change the material.
  - *e.g.* cleaning data, summarising, rewriting for an audience, translating, calculating.
- **Decision points** — moments where someone chooses what happens next.
  - *e.g.* which finding leads the summary, whether a ticket needs escalation.
- **Handoffs** — points where work passes between people or systems.
  - *e.g.* from analyst to manager, from agent to specialist team.
- **Quality checks** — tests that the output is right before it leaves.
  - *e.g.* totals reconcile, claims match the source, tone fits the audience.
- **Outputs and records** — what is delivered and what evidence of the work is kept.

> **Key point:** a workflow is a chain. A weakness in any link, such as a check that nobody performs or a handoff with no owner, limits the value of every other link.

**Worked example (illustrative): a monthly client report**

1. **Trigger:** the first working day of the month.
2. **Inputs:** a data export, the account manager's notes and the previous report.
3. **Transformations:** clean the export, compute five metrics, draft commentary.
4. **Decision:** choose which two changes the client should hear about.
5. **Handoff:** to the account manager for review.
6. **Quality check:** each metric recalculated from source.
7. **Output:** the report sent, with a record of who checked what.

An AI system could usefully draft the commentary (step 3), suggest candidate headlines (step 4) and highlight anomalies in the data (step 2). It cannot own the decision about what matters to this client, and it cannot be the only check on the numbers.

---

## Automation, augmentation and assistance

These three words are often used interchangeably. They describe different relationships between a person and a step.

- **Automation** — the system completes the step on each occurrence, without a person deciding each time.
  - *e.g.* a rule that files every invoice of a given type into a ledger.
- **Augmentation** — the person stays in the loop and the system extends what the person can do in that step.
  - *e.g.* an analyst asks for alternative explanations of a trend and selects the one the data supports.
- **Assistance** — the system offers suggestions that the person may accept, edit or ignore.
  - *e.g.* a spelling or phrasing suggestion while drafting an email.

These are better understood as a spectrum than as three boxes. The useful question for any step is: *who decides, who checks and who is accountable if the output is wrong?*

> **Definition — Human in the loop:** a design in which a person reviews or approves the output of a system before it takes effect.

> **Watch out:** vendors and commentators use "augmentation" loosely, often to mean any use of AI. A workflow that removes the person's check while keeping the word "augmented" is automation with a more comforting label.

### The collaboration spectrum

- **Assist** — the AI proposes; the person decides and does the work.
- **Co-produce** — the person and the AI build the output together, passing it back and forth.
- **Delegate with review** — the AI produces the whole draft or analysis; the person checks and edits it.
- **Automate** — the AI runs the step without a person reviewing each run; people monitor the system in aggregate.

> **Key point:** the further along the spectrum a step moves, the more its quality depends on checks that happen somewhere else. Moving right is not inherently better; it is only sound where the checks are designed and kept.

**Figure 1.** A workflow before and after AI is placed within it.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    subgraph BEFORE["Before: person-only chain"]
        B1["Gather data by hand"] --> B2["Draft summary from scratch"] --> B3["Check and format"] --> B4["Send to manager"]
    end
    subgraph AFTER["After: augmented chain"]
        A1["Gather and profile data"] ==> A2["AI drafts commentary<br/>and flags anomalies"] ==> A3["Person verifies each claim<br/>against the source"] ==> A4["Person decides, edits<br/>and owns the output"]
    end

    class B1,B2,B3,B4 detail
    class A1 key
    class A2 key
    class A3 good
    class A4 core
```

---

## Three shapes of human-AI collaboration

Research on how professionals actually use AI shows recurring working patterns. The most influential study is a field experiment on consultants.

### Study card — Dell'Acqua, McFowland, Mollick and colleagues (2023)

- **Design:** a preregistered randomised field experiment with 758 consultants at Boston Consulting Group.
  - Group 1 — no AI.
  - Group 2 — GPT-4 alone.
  - Group 3 — GPT-4 with a short training overview on how to prompt it.
  - Tasks were drawn from realistic consulting work, some designed to lie inside what the model could do well and some designed to lie outside it.
- **Results:**
  - Inside the frontier, consultants with AI completed more of the work, faster, and with higher measured quality.
  - Outside the frontier, consultants with AI were markedly less likely to reach a correct answer than those without it.
- **Working patterns:** the authors' qualitative analysis identified two patterns among effective users.
  - **Centaur** — the person divides the work and hands specific subtasks to the AI, taking the rest back.
  - **Cyborg** — the person and the AI interleave their contributions within the task itself.
- **Conclusion:** AI capability is uneven, and people need to judge where a task sits relative to it.
- **Caveats:** the tasks were short and timed; the models have since changed; the findings describe one kind of knowledge work and one period. Generalising the exact size of the gains to other roles is uncertain.

> **Definition — Jagged technological frontier (Dell'Acqua et al.):** the boundary of tasks that an AI system can do reliably, which is irregular: it includes some hard tasks and excludes some apparently simple ones.

> **Watch out:** the study's most important lesson is about the outside-frontier tasks. A workflow that trusts AI output equally across all tasks will fail silently where the frontier is absent.

### Study card — Brynjolfsson, Li and Raymond (2023/2025)

- **Design:** a study of about five thousand customer-support agents at a large software company, comparing agents who gained access to a generative AI assistant with those who did not.
- **Results:**
  - Access raised productivity, measured as issues resolved per hour, by an average of roughly 14 to 15 per cent. The figure differs slightly between the working-paper versions.
  - The gains were concentrated among less experienced and lower-skilled agents. Quality also improved; the authors read the assistant as passing on the accumulated practice of stronger agents to weaker ones.
- **Conclusion:** in this setting, AI acted partly as a source of expertise that lower performers could draw on.
- **Caveats:** this is one firm and one type of work, measured over a defined period. The published version was not checked in full for every figure, so the exact percentage should be quoted only from the version being cited.

> **Watch out:** "AI raises productivity" is not the same as "AI raises everyone equally". Where experts gain less, the workflow must decide how expertise is still kept and used.

### Centaur and cyborg patterns side by side

**Figure 2.** Two working patterns among people who collaborate well with AI.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000

    subgraph CEN["Centaur: divide the work"]
        C1["Person chooses a subtask<br/>suited to the AI"] ==> C2["AI completes that subtask"] ==> C3["Person takes back<br/>the next subtask"]
    end
    subgraph CYB["Cyborg: interleave the work"]
        Y1["Person writes a fragment"] --> Y2["AI extends or rewrites it"] --> Y3["Person reshapes<br/>and continues"] -.-> Y1
    end

    class C1,C3 key
    class C2 accent
    class Y1,Y3 key
    class Y2 accent
```

- **Centaur** works best when the subtasks separate cleanly, such as "generate ten options" and "choose three and justify them".
- **Cyborg** works best when the thinking is continuous, such as drafting a proposal where each paragraph shapes the next.
- Both patterns keep a person in control of direction. Neither works when the person stops judging the output.

---

## The human role in augmented work

When a machine performs a task that a person used to do, the person does not disappear from the workflow. Their role moves toward the points where the machine is weakest.

- **Goal setting** — stating what counts as a good outcome before generation starts.
- **Context provision** — supplying the facts, constraints and audience the system does not have.
- **Verification** — checking claims against sources the person trusts.
- **Judgement** — deciding what matters, what to omit and what risk is acceptable.
- **Accountability** — owning the result when it reaches a client, a colleague or a regulator.

### Bainbridge's warning

**Study card — Lisanne Bainbridge (1983), "Ironies of Automation"**

- **Type:** a conceptual analysis of industrial process control, not an experiment.
- **Argument:**
  - Automation removes the routine work that keeps operators practised.
  - The operator is left with rare, abnormal situations that the automation could not handle.
  - Those are the moments that call for the most skill, and the skill has been eroding through lack of practice.
  - The more reliable the automation, the less often the operator practises the intervention they will need.
- **Relevance:** the argument has been applied to knowledge work because the same structure appears when AI handles routine drafting and the person is left with rare, complex cases.
- **Status:** widely cited as a pioneering statement of the problem. Its application to office and AI settings is an extension, and the size of the effect there is contested.

> **Key point:** the workflow must keep the person able to do the hard part. A chain that removes all practice of the basic work may leave no one capable of checking the output.

---

## Anatomy of an AI-augmented step

Every augmented step, however simple, has the same internal structure. The structure is what makes it reliable.

1. **Inputs** — the source material, with its origin known.
2. **Context pack** — the background the system needs: audience, purpose, constraints, definitions.
3. **Instruction** — the specific request, stating the goal and the required format.
4. **Generation** — the system's draft, analysis or classification.
5. **Checkpoint** — a test of the output against the source, a rule or an expert judgement.
6. **Decision** — a person accepts, edits or rejects the output.
7. **Record** — the workflow notes who checked what, and what changed.

**Figure 3.** The internal structure of one augmented step.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    I["Inputs<br/>source material with known origin"] ==> P["Context pack and instruction<br/>goal, audience, format"]
    P ==> G["AI generation<br/>draft, analysis or label"]
    G ==> C{"Checkpoint<br/>matches the source?"}
    C -- "no" --> R["Correct by hand<br/>or re-instruct"]
    R -.-> G
    C -- "yes" --> D["Person decides<br/>accept, edit or reject"]
    D ==> O["Output and record<br/>who checked what"]

    class I,P key
    class G key
    class C caution
    class R caution
    class D core
    class O good
```

**Worked example (illustrative): a policy summary for a regional team**

- **Inputs:** the current policy document and the list of changes from the policy owner.
- **Context pack:** the audience is team leaders who need only the operational changes; the summary must be under 300 words.
- **Instruction:** "List each operational change, the date it takes effect and the action each leader must take. Quote the clause for each."
- **Generation:** a draft of six changes with clause references.
- **Checkpoint:** each clause quotation is found in the source; two dates are wrong and one clause is paraphrased rather than quoted.
- **Decision:** the leader corrects the dates by hand, removes one change that is not operational, and sends the summary.
- **Record:** the file notes that the clauses were checked against the policy version dated 1 April.
- **Conclusion:** the AI saved the drafting time, but the checkpoint caught errors that would have reached every leader.

**Figure 4.** The same augmented step as a conversation between the person, the assistant and the source.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant P as Person
    participant A as AI assistant
    participant S as Source material
    P->>A: Brief with goal, audience and constraints
    A->>P: Draft with claims and references
    P->>S: Check each claim against the source
    S-->>P: Confirmed or contradicted
    P->>A: Ask for correction of contradicted claims
    A->>P: Revised draft
    P->>P: Accept, edit or reject, and record the check
```

> **Watch out:** a checkpoint that is never performed is not a checkpoint. Build it into the workflow as a named step with a named owner.

---

## Designing the checkpoint

A checkpoint is the part of an augmented workflow most likely to be skipped and least likely to be missed once it is gone. Different checkpoints catch different errors, so the choice should follow the risk.

- **Rule checks** — automated or mechanical tests such as totals that must reconcile, dates that must fall in range, or required fields that must be present.
  - Catch: structural and arithmetic errors. Miss: errors of meaning.
- **Source matching** — each claim is compared with the document or data it cites.
  - Catch: invented or misquoted facts. Miss: correct facts used for a misleading purpose.
- **Expert review** — a person with the relevant judgement reads the output for fitness, tone and consequence.
  - Catch: errors of judgement and omission. Miss: what the reviewer does not know to look for; costly to apply to everything.
- **Sampling** — a fixed proportion of outputs is checked in depth, chosen at random or by risk.
  - Catch: systematic drift over time. Miss: individual errors outside the sample.
- **Outcome monitoring** — results are tracked after release, such as complaints, corrections or rework.
  - Catch: failures that reach the world. Miss: anything before release; it is a late signal.

> **Remember:** the cheapest effective checkpoint is usually a combination of a rule check and sampling. Expert review is best reserved for the outputs whose errors are expensive.

> **Watch out:** a checkpoint that is designed by the same person who relies on the output shares that person's blind spots. Where the stakes are high, the check should be performed or sampled by someone else.

---

## Case study (illustrative): interview scheduling and feedback at a recruitment firm

- **Situation:** a recruitment coordinator manages about forty interviews a week for six hiring managers. Each interview requires availability checks, invitations, a feedback form and a summary for the hiring manager.
- **Problem:** the coordinator spends most of each day on scheduling emails, and feedback summaries arrive late, so decisions stall.
- **Diagnosis:**
  - the scheduling step is high in volume and low in judgement;
  - the feedback step is rich in judgement but dominated by rewriting interviewer notes into a standard format;
  - no one owns the check that a candidate's summary matches the interviewer's own words.
- **Actions:**
  1. The coordinator asks an AI assistant to draft invitations from a fixed template, with the calendar data supplied by the team's calendar tool.
  2. Interviewers record feedback in their own words; the AI drafts the standard summary.
  3. Every summary is checked by the coordinator against the raw notes before it reaches the hiring manager. The check is a named step on the team's tracker.
  4. Summaries that paraphrase a strong negative judgement are returned to the interviewer.
- **Result:** scheduling time fell sharply; summaries reached hiring managers on the same day; hiring managers reported that the summaries were easier to act on.
- **Side effects and caveats:**
  - during the first month, two summaries softened a candidate's concerns in a way the interviewer did not intend, caught only by the checkpoint;
  - the coordinator's own skill at writing candidate feedback weakened, and was rebuilt by occasionally writing summaries from scratch.
- **Lesson:** speed came from delegating the drafting, but reliability came from the checkpoint and from keeping the person practised in the judgement the drafting depended on.

---

## Failure modes of augmented workflows

- **Over-trust** — accepting fluent output because it reads well.
  - The output is most dangerous where the reader lacks the knowledge to spot errors.
- **Silent handoffs** — a step moves from a person to a system without anyone recording that the change happened.
- **Deskilling** — the person stops practising the basic work that gives them the judgement to check the output.
- **Unowned outputs** — no one is named as accountable for the final version.
- **Scope drift** — a workflow designed for one task quietly expands to tasks outside the frontier.
- **Data exposure** — sensitive inputs placed in a tool that the organisation has not approved for that data.

**Figure 5.** How a missing checkpoint can reinforce itself over time.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF

    R["Outputs read fluently<br/>and mostly look right"] ==> T["Team trusts the output<br/>and checks less"]
    T ==> E["Fewer people practise<br/>the underlying work"]
    E -.-> J["Judgement to spot errors<br/>weakens over time"]
    J -.-> T
    T ==> X["Errors pass unseen<br/>to clients or decisions"]

    class R key
    class T,E key
    class J caution
    class X core
```

> **Watch out:** the most common failure is not a dramatic error but a slow loss of checking, as the team gradually accepts outputs it no longer reads.

> **In practice:** professionals who redesign workflows well usually begin by naming the owner of each output, the checkpoint for each claim and the step where a person still does the work by hand.

---

## Open Questions

- **Where does the frontier of each job sit?**
  - Capability changes with each model release, and few organisations measure it task by task.
- **Does augmentation build or erode expertise over years?**
  - Short studies show gains; the long-run effect on judgement is not yet established.
- **How should accountability be divided when several steps are automated?**
  - Legal and professional norms are still developing.
- **Do the findings on consultants and support agents transfer to other work?**
  - Creative, clinical and safety-critical work may behave differently; the evidence is thin.

---

## Summary

- An **AI-augmented workflow** is a chain of linked steps in which AI performs or assists some steps while a person keeps the goal, the judgement and the accountability.
- A workflow has a **trigger, inputs, transformations, decision points, handoffs, quality checks and outputs**; a weak link limits the rest.
- **Automation, augmentation and assistance** differ in who decides and who checks; the collaboration **spectrum** runs from assist to automate.
- Effective users show **centaur** (divide the work) and **cyborg** (interleave the work) patterns.
- AI capability is **jagged**: strong inside some tasks and unreliable outside them, so checks must be matched to the task.
- Productivity studies show gains that are often largest for less experienced workers, which makes the expert's role in checking more important, not less.
- **Bainbridge's irony**: automating routine work removes the practice needed for rare, hard interventions.
- Each augmented step has **inputs, context, instruction, generation, checkpoint, decision and record**.
- The most common failure is a checkpoint that quietly stops happening.

---

## Self-Check

1. Define an AI-augmented workflow and explain why the person keeps responsibility for it.
2. Name the seven components of a workflow and identify one that is most often neglected.
3. Distinguish automation, augmentation and assistance using the question "who decides and who checks?"
4. Why is the collaboration spectrum not a ladder in which further right is always better?
5. Describe the centaur and cyborg patterns and give one professional task that suits each.
6. What does "jagged technological frontier" mean, and why does it matter for checking?
7. Summarise the design and the main finding of the consultant field experiment, including the caveat about its tasks.
8. In the customer-support study, why might the gains be larger for less experienced agents, and what follow-up question does that raise for the workflow designer?
9. Explain Bainbridge's argument and apply it to a team that delegates all first drafts to AI.
10. List the seven parts of an augmented step and identify which one carries the most risk when it is skipped.
11. A manager says the workflow is "augmented" because the AI writes the reports. What questions would you ask before accepting that label?
12. Why is "the output reads well" an unreliable signal of correctness?
13. Design a checkpoint for an AI-drafted client email that is proportionate to its risk.

### Answer Key

1. An AI-augmented workflow is a chain of linked steps producing work, in which AI performs or assists some steps. The person keeps the goal, judgement and accountability because the system cannot own consequences, lacks context the organisation holds and cannot be held answerable to clients or regulators.
2. Trigger, inputs, transformations, decision points, handoffs, quality checks, outputs and records. Quality checks and records are often neglected because they add no visible output, so teams drop them first.
3. Automation: the system runs the step without a person deciding each time. Augmentation: the person stays in the loop and the system extends their capability. Assistance: the system suggests and the person chooses. In each case the question is who decides and who checks the result.
4. Moving right transfers reliance to checks that happen elsewhere. A step moved to delegation with review is sound only if the review is designed and performed; moving to full automation without monitoring can be unsafe, especially for uncertain or high-stakes work.
5. Centaur suits work that splits into separable subtasks, such as generating and then selecting options in a research brief. Cyborg suits continuous thinking, such as drafting an argument where each paragraph shapes the next.
6. The frontier is the irregular boundary of tasks an AI can do reliably; it includes some hard tasks and excludes some easy-looking ones. It matters because checking effort should follow the task's position relative to the frontier, not the apparent difficulty.
7. Consultants were randomly assigned to no AI, GPT-4, or GPT-4 with prompt training across realistic tasks. Inside the frontier, AI users did more, faster and better work; outside it, they were less likely to be correct. The tasks were short and timed, and the models have since changed, so the exact magnitude should be treated with caution.
8. The gains were concentrated among less experienced agents, who could draw on the assistant's accumulated patterns. The designer must then ask how experienced staff keep their expertise current and how the workflow uses their judgement, because their own productivity gain was smaller.
9. Automating routine work removes the practice that keeps operators skilled; when rare, abnormal cases arrive, the person must handle the hardest part with reduced skill. A team that delegates all drafting may lose the ability to judge drafts, so its checks become weaker exactly when they are most needed.
10. The checkpoint carries the most risk, because it is the only point at which errors are caught. Skipping the context pack or record also causes harm, but the checkpoint's absence allows errors to pass unseen.
11. Ask who decides what the report says, who checks figures against source, who is accountable if an error reaches a client, whether the reports are checked on a sample or in full, and whether the team can still do the analysis itself. If the answers are unclear, the label describes automation, not augmentation.
12. Fluent prose is produced whether or not the content is correct. Models generate plausible text in both cases, so readability tells the reader about style, not accuracy. Correctness has to be checked against a source or an expert judgement.
13. Proportionate means matching the check to the risk. For a routine email with no figures, the checkpoint can be a brief read for tone, recipient and promises made. For an email containing commitments, prices or legal wording, the checkpoint should verify each claim against the source and record the check, with a named sender responsible for the final text.

---

## Glossary

| Term | Meaning |
|---|---|
| Assistance | AI offers suggestions that a person may accept, edit or ignore. |
| Augmentation | A person stays in the loop while AI extends what they can do in a step. |
| Automation | A system completes a step on each occurrence without a person deciding each time. |
| Bainbridge's irony | Automation removes the practice needed for the rare, hard interventions that remain. |
| Centaur pattern | A person divides work and hands specific subtasks to AI. |
| Checkpoint | A named test of an output against a source, rule or judgement before it is used. |
| Cyborg pattern | A person and AI interleave their contributions within a single task. |
| Decision point | A moment in a workflow where someone chooses what happens next. |
| Handoff | A point at which work passes between people or systems. |
| Human in the loop | A design in which a person reviews or approves system output before it takes effect. |
| Jagged technological frontier | The irregular boundary of tasks an AI system can do reliably. |
| Trigger | The event that starts a workflow. |
| Workflow | A chain of linked steps that turns inputs into a finished output. |
