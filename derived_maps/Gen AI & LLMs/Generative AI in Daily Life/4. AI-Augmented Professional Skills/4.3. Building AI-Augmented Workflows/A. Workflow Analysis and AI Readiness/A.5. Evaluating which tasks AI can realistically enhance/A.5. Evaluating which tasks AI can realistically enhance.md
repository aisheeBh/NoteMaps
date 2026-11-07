# A.5. Evaluating which tasks AI can realistically enhance

A marketing analyst asks an AI assistant to draft a campaign summary. The result is fluent, well structured and persuasive, but two of its figures are wrong and one conclusion does not follow from the data.

The same week, the same tool turns a messy set of meeting minutes into a clean action list in under a minute, and the analyst accepts it after a quick check. Both events involve AI, but only the second is a genuine gain. The difference lies in the task, not in the technology, and learning to see that difference is the skill this part of the guide develops.

> **Definition — Task:** a discrete unit of work with a recognisable input, a transformation and an output, such as "summarise this interview" or "reconcile these two ledgers".

> **Definition — Task-level assessment:** judging whether AI can enhance each task in a job separately, rather than judging a whole job or a whole profession at once.

**Why the definition matters**

- Jobs are bundles of tasks, and AI rarely affects a bundle uniformly.
- Enthusiasm or fear aimed at "the job" misses the tasks that actually change.
- Most disappointing AI projects trace back to choosing a task for its visibility rather than its fit.

---

## Why Whole-Job Judgements Mislead

### The bundle problem

- A job such as "financial analyst" contains dozens of tasks.
  - Some are repetitive data preparation; some are judgement under ambiguity; some are persuasion of colleagues.
- Each task has a different exposure to AI capability, a different cost of error and a different relationship to the people involved.
- A whole-job verdict averages these together and hides the few tasks where enhancement is strong and the few where it is dangerous.

### Two questions that are easy to confuse

- **Can AI perform this task at all?**
  - A capability question, answered by experiment or by evidence from comparable work.
- **Would AI improve this task for the person doing it, in their setting?**
  - A value question, answered by measuring quality, speed, error and the effort of checking.
- A task can pass the first test and fail the second: the output is produced quickly, but checking it takes as long as doing the work by hand.

> **Key point:** "AI can do it" is the start of an assessment, not the conclusion. The conclusion is that AI improves the outcome of the task after the cost of checking and the consequences of error are counted.

**Figure 1.** Deciding whether a task is a realistic candidate for AI enhancement.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222

    T["A single task, named precisely"]
    Q1{"Are inputs and outputs<br/>clearly defined?"}
    Q2{"Can the output be checked<br/>quickly and reliably?"}
    Q3{"Is the cost of an error<br/>low or controllable?"}
    Q4{"Does the right answer depend<br/>on tacit or local context?"}
    G["Strong candidate:<br/>test on real cases"]
    R["Candidate with a<br/>mandatory review step"]
    H["Augment only:<br/>person keeps the judgement"]
    X["Keep with the person;<br/>AI may gather background"]

    T ==> Q1
    Q1 == "yes" ==> Q2
    Q1 -- "no" --> H
    Q2 == "yes" ==> Q3
    Q2 -- "no" --> R
    Q3 == "yes" ==> Q4
    Q3 -- "no" --> H
    Q4 -- "no" --> G
    Q4 -- "yes" --> X

    class T core
    class Q1,Q2,Q3,Q4 key
    class G good
    class R muted
    class H,X caution
```

---

## The Criteria for Realistic Enhancement

Each criterion below changes how far AI can be trusted with a task. They are not independent, and they should be judged for the specific task, not for the category of work.

### Input and output clarity

- **Well-defined inputs and outputs** — the task starts from known material and ends in a recognisable product.
  - *e.g.* converting a structured survey into a summary table.
- **Ambiguous inputs or open-ended outputs** — the right answer depends on goals that are not written down.
  - *e.g.* deciding what a client "really needs" from a vague brief.
- Clear tasks are easier to specify, to test and to check, which makes them better early candidates.

### Verifiability

- **Verifiability** — how quickly and reliably a person can tell whether the output is correct.
  - *e.g.* a unit-tested function is cheap to verify; a strategic recommendation is expensive to verify.
- High verifiability allows errors to be caught cheaply, so the enhancement is more likely to be real.
- Low verifiability requires expertise in the output, which the person using AI may not have yet.

> **Remember:** the cost of checking is part of the cost of the task. If checking takes as long as doing, the gain is zero.

### Error tolerance and consequence

- **Error tolerance** — how much a wrong output costs.
  - A wrong first draft of an internal brainstorm costs little.
  - A wrong dosage calculation, a wrong legal clause or a wrong regulatory filing can cost a great deal.
- Consequence should be judged by who is harmed, how quickly the harm is noticed and whether it can be reversed.
- High-consequence tasks are not excluded, but they demand stronger checks, narrower roles for the AI and clear ownership of the result.

### Data, context and tacit knowledge

- **Data availability** — whether relevant examples and records exist in a usable form.
- **Context dependence** — whether the right answer depends on unwritten history, relationships or the particular organisation.
  - *e.g.* knowing that a regional manager will reject any proposal that mentions headcount.
- **Tacit knowledge** — skills that practitioners perform but cannot fully articulate; these are hard to specify for an assistant and hard to check from outside.

### Interpersonal and judgement demands

- Tasks that depend on trust, negotiation, empathy or accountability carry obligations that a model cannot discharge on the person's behalf.
  - *e.g.* a sensitive performance conversation, or a decision that must be defended to a regulator.
- AI can still enhance the preparation for such tasks: gathering background, rehearsing arguments or organising evidence.

### Reasoning chains and error compounding

- Long chains of dependent steps amplify small errors.
  - An error in step two of a ten-step financial model propagates through everything that follows.
- Short, self-contained tasks with obvious checkpoints are more reliable candidates than long chains with no intermediate checks.

> **Mnemonic — "CLEVER":** Clear inputs and outputs, Layered checking possible, Error cost low or controllable, Verifiable quickly, Enough data and context, Reasoning short enough to check.

---

## Where Research Says the Boundary Lies

### Task content of work

**Autor, Levy and Murnane (2003)**

- **Question:** how did computers change the mix of skills that employers demand?
- **Method:** the authors classified tasks in US occupations by the extent to which they are routine, meaning they can be carried out by explicit rules, and analysed how demand shifted with computerisation.
- **Finding:** computers substituted for routine tasks and complemented non-routine problem-solving and interactive tasks.
- **Conclusion:** the effect of technology depends on the task content of a job, not on the job's label.
- **Caveat:** the paper was published in the *Quarterly Journal of Economics*; the authors' estimates of how much of the shift their model explains are reported differently in different versions, so the figure should not be quoted from memory.

> **Definition — Routine task:** a task that can be specified as a fixed set of rules and repeated with little judgement.

> **Key point:** Autor and colleagues showed that technology's effect follows the content of tasks. The same logic is now applied to generative AI, whose strengths sit in different places from earlier software.

### Suitability for machine learning

**Brynjolfsson, Mitchell and Rock (2018)**

- **Design:** the authors built a rubric of criteria for whether a task suits machine learning, and applied it to tasks drawn from the O*NET occupational database.
- **Finding:** most occupations contain at least some tasks that are suitable for machine learning, but few occupations are made up entirely of such tasks.
- **Conclusion:** the rubric helps managers ask which tasks are worth applying machine learning to; the authors' framing points towards reorganising jobs rather than eliminating them.
- **Caveat:** the rubric was designed for machine learning systems of the period; it is a useful checklist of criteria, not a test of generative AI.

> **Watch out:** a rubric built for one generation of technology does not automatically apply to the next. Use its questions, not its verdicts.

### Exposure is not enhancement

**Eloundou, Manning, Mishkin and Rock (2023)**

- **Design:** the authors rated tasks in US occupations for their potential exposure to large language models, using both human annotators and a language model as raters.
- **Finding:** the authors estimated that around 80 per cent of US workers could have at least a tenth of their tasks affected, and that a smaller share could see half their tasks affected.
- **Conclusion:** large language models have some of the traits of general-purpose technologies.
- **Caveat:** the paper is an arXiv working paper. "Exposure" means that a task could be affected, not that it would be improved. A task can be highly exposed and still be enhanced poorly if checking costs are high.

> **Definition — Exposure:** the share of a task's content that a technology could perform or accelerate.

> **Watch out:** a high exposure score is a prompt to investigate, not evidence that a task should be given to AI.

**Figure 2.** Exposure is the start of the assessment; enhancement depends on what happens after the work is produced.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222

    E["EXPOSURE<br/>the task could be<br/>performed or accelerated"]
    O["Output produced<br/>quickly"]
    C["CHECKING<br/>accuracy confirmed<br/>by a competent person"]
    R["Rework<br/>errors corrected"]
    N["ENHANCEMENT<br/>better outcome after<br/>checking and rework"]
    W["Hidden cost:<br/>error passes unnoticed"]

    E ==> O ==> C ==> N
    C -- "errors found" --> R
    R -.-> C
    C -. "weak checks" .-> W

    class E core
    class O,C key
    class N good
    class R muted
    class W caution
```

### Evidence from controlled work

**Study card — Dell'Acqua and colleagues (2023), the "jagged technological frontier"**

- **Design:** a field experiment with consultants at a large consulting firm, who were assigned at random to work without AI, with GPT-4, or with GPT-4 plus a short training overview. The tasks included realistic knowledge work, some inside the capability of the tool and some outside it.
- **Inside the frontier:** consultants using GPT-4 completed more tasks, faster and at higher quality.
- **Outside the frontier:** consultants using GPT-4 were more likely to be wrong than those working without it, and the arguments they produced were often persuasive despite the error.
- **Conclusion:** AI capability is uneven across tasks that look similar on the surface, so the frontier of reliable performance has to be mapped task by task.
- **Caveat:** the study covers one firm, one set of tasks and one model generation. Describe it as a 2023 study.

> **Definition — Jagged technological frontier:** the boundary of what AI does reliably, which is irregular: tasks of similar apparent difficulty can fall on opposite sides of it.

**Study card — Noy and Zhang (2023)**

- **Design:** a preregistered online experiment in which college-educated professionals completed occupation-specific writing tasks, with half randomly given ChatGPT.
- **Results:** completion time fell by roughly 40 per cent and graded output quality rose by roughly 18 per cent for the group with access.
- **Conclusion:** for short, self-contained professional writing, AI produced a large gain in speed and measured quality.
- **Caveats:** the researchers did not fact-check the writing, so accuracy was not established; the tasks were short, so the result may not carry over to larger projects. The published sample is reported as 453 participants.

> **Watch out:** a speed-and-quality gain on short tasks is not evidence that AI enhances long projects, and quality ratings do not establish accuracy.

**Figure 3.** The jagged technological frontier: similar-looking tasks can fall on opposite sides of reliable performance.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    subgraph IN["Inside the frontier: reliable with AI"]
        I1["Drafting a summary of<br/>provided material"]
        I2["Structuring a known<br/>analytical method"]
        I3["Outcome: more output,<br/>faster, higher quality"]
    end
    subgraph OUT["Outside the frontier: unreliable with AI"]
        O1["Recommendation that needs<br/>a fact the model lacks"]
        O2["Judgement that looks<br/>similar but is harder"]
        O3["Outcome: faster but less<br/>accurate, plausible errors"]
    end

    I1 --> I2 --> I3
    O1 --> O2 --> O3
    I2 -. "same surface task type" .-> O2

    class I1,I2 key
    class I3 good
    class O1,O2 detail
    class O3 caution
```

---

## Augmentation and Automation

- **Automation** — the AI performs the task and the person's role is minimal or supervisory.
  - *e.g.* automatically tagging incoming support emails by topic.
- **Augmentation** — the person keeps control of the task and the AI extends what they can do.
  - *e.g.* drafting a proposal, then rewriting the parts that depend on client knowledge.
- Both forms can enhance a task; they carry different risks.
  - Automation risks errors that go unnoticed because no one is looking.
  - Augmentation risks overreliance and a gradual loss of the skill the person is supposed to keep.

> **In practice:** decide the mode per task, not per person. The same analyst may automate a data-cleaning step on Monday and use AI only for brainstorming on Tuesday.

**Figure 4.** Choosing between automation and augmentation for a single task.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222

    T["Task with a<br/>verified output test"]
    A["AUTOMATION<br/>AI performs; person<br/>audits a sample"]
    G["AUGMENTATION<br/>person decides; AI<br/>extends their work"]
    RA["Risk: undetected<br/>error at scale"]
    RG["Risk: overreliance<br/>and skill erosion"]
    OK["Enhancement<br/>measured against<br/>unaided work"]

    T ==> A
    T ==> G
    A -.-> RA
    G -.-> RG
    A ==> OK
    G ==> OK

    class T core
    class A,G key
    class OK good
    class RA,RG caution
```

### Comparison of two modes

| | Automation | Augmentation |
|---|---|---|
| Who makes the final judgement | Often no one, unless checks are built in | The person, with AI as input |
| Typical risk | Undetected error at scale | Overreliance; eroding own skill |
| Suitable when | Output is cheap to verify and errors are low cost | Judgement is needed and the person has expertise to check |
| Evidence to demand | Error rate measured on a sample | Quality and accuracy compared with unaided work |

---

## Worked Example: Scoring Five Tasks

A small team of finance staff wants to decide which of five tasks to test with AI first.

**Situation:** the team's weekly work includes the following tasks, each scored from low to high on the criteria above.

| Task | Clear inputs and outputs | Verifiability | Error cost | Context dependence | Overall judgement |
|---|---|---|---|---|---|
| Convert bank statements into a standard format | High | High | Moderate | Low | Strong candidate |
| Draft the commentary for a monthly variance report | Moderate | Moderate | Moderate | Moderate | Candidate with a review step |
| Explain a forecast change to the board | Low | Low | High | High | Augment only; a person presents |
| Decide whether to write off a disputed receivable | Low | Low | High | High | Keep with the person |
| Classify expense claims against policy | High | High | Low | Low | Strong candidate |

*Illustrative figures.* The scores are judgements for discussion, not measurements.

1. **Start with the two strong candidates.** Both have clear inputs, quick checks and low harm if they fail.
2. **Test the commentary draft with a review step.** The output is useful, but the team must verify every figure against the ledger.
3. **Keep the board explanation and the write-off decision with the people responsible.** AI can assemble background material for them; it should not make or present the judgement.

> **Watch out:** the team's first instinct was to start with the board explanation because it looked the most impressive. The scoring shows why impressiveness is the wrong criterion.

**Figure 5.** Placing the five tasks by value and ease of verification (schematic placement; illustrative).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
quadrantChart
    title Candidate tasks for a first AI trial
    x-axis Hard to verify --> Easy to verify
    y-axis Low value --> High value
    quadrant-1 Test first
    quadrant-2 Augment with review
    quadrant-3 Leave with people
    quadrant-4 Low priority
    Bank statement conversion: [0.88, 0.62]
    Expense claim classification: [0.82, 0.58]
    Variance commentary draft: [0.48, 0.72]
    Board forecast explanation: [0.18, 0.86]
    Receivable write-off decision: [0.12, 0.30]
```

---

## Case study (illustrative): a logistics firm's first AI tasks

- **Situation:** a regional logistics firm wanted "AI in operations" and asked each department for its best use case.
- **Problem:** the proposals were chosen for visibility. One proposed AI-written customer apologies for delayed shipments; another proposed AI decisions on route changes.
- **Diagnosis:**
  - The apology task had clear inputs but high reputational cost and needed exact facts about each delay, which were often missing from the system.
  - The route-change task had low verifiability in the moment and high cost if wrong, and depended on drivers' local knowledge.
  - A less visible task, matching carrier invoices to delivery records, had clear inputs, quick verification and modest consequences.
- **Actions:**
  1. The team scored every candidate task on the criteria in this part.
  2. The invoice-matching task was chosen for a first trial, with a sample checked by an accountant each week.
  3. The apology drafts were used only as a starting point, with a dispatcher adding the facts.
  4. Route changes stayed with dispatchers, who were given a tool to pull the relevant records quickly.
- **Result (illustrative):** the invoice trial reduced manual matching time, and the team recorded the error rate on each weekly sample before widening the work.
- **Side effects / caveats:** dispatchers reported that the apology drafts were sometimes too generic, so the team added a required field for the specific cause of delay.
- **Lesson:** a credible first task is one where a wrong output is caught cheaply, not one that looks best in a presentation.

---

## Recognising Overconfidence in Assessments

- **Demonstration bias** — a convincing demonstration on a favourable example is taken as evidence for the whole task.
  - Remedy: test on a random sample of real cases, including awkward ones.
- **Surface similarity** — two tasks look alike, so one result is assumed to transfer.
  - The jagged frontier means they may sit on opposite sides of it.
- **Fluency mistaken for accuracy** — polished output seems correct.
  - Remedy: measure accuracy against a verified answer key.
- **Checking cost hidden** — the time spent reviewing outputs is not recorded.
  - Remedy: time the full cycle, from request to accepted result.
- **Novelty effects** — early results reflect the excitement of trying something new and fade later.
  - Remedy: repeat the assessment after several weeks of normal use.

> **Key point:** an enhancement claim is credible only when the error rate, the checking time and the time to a usable result have all been measured on realistic work.

---

## Who Makes the Assessment

- **The person who does the task** knows its real steps, exceptions and hidden checks.
  - Their account of where errors occur is often more accurate than a job description.
- **A person who will check the output** should judge verifiability, because they are the one who must find the errors.
- **Someone accountable for the consequences** should judge error tolerance, since they carry the cost of a mistake.
- **Those affected by the output** — clients, colleagues or the public — reveal consequences that internal staff may underrate.

> **Key point:** a task assessment written by people who never do the work, check the output or bear the consequences is likely to overrate the enhancement and underrate the risk.

---

## Open Questions

- **How well do task-level judgements made today hold as models change?**
  - Capability boundaries have moved quickly, and the frontier may move unevenly across tasks.
- **Which tasks need human expertise to check, and how is that expertise built if AI does the routine work?**
  - Early evidence suggests that the people best placed to check outputs are those with prior experience.
- **Can exposure measures be made to predict enhancement rather than possibility?**
  - Current measures describe what could change; they do not yet reliably show what will improve.
- **How should the cost of checking be counted in productivity claims?**
  - Few studies measure the full cycle, including review and rework.

---

## Summary

- A **task** is the unit to assess; jobs and professions average out the differences that matter.
- Separate the question **"can AI do it?"** from **"does AI improve the outcome after checking and error costs?"**
- Score tasks on clarity of inputs and outputs, **verifiability**, **error tolerance**, data and context, interpersonal demands and the length of reasoning chains.
- Earlier computing reduced demand for **routine** tasks (Autor, Levy and Murnane, 2003); the rubric approach (Brynjolfsson, Mitchell and Rock, 2018) asks task-level questions rather than job-level ones.
- **Exposure** (Eloundou and colleagues, 2023) identifies where change could happen, not where it will be beneficial.
- The **jagged technological frontier** (Dell'Acqua and colleagues, 2023) means similar-looking tasks can fall on opposite sides of reliable performance.
- Controlled studies of writing show large gains on short tasks (Noy and Zhang, 2023), but do not establish accuracy or performance on long projects.
- **Automation** and **augmentation** carry different risks; choose the mode per task.
- Start with tasks that have clear inputs, quick checks and low cost of error; avoid choosing tasks for their visibility.

---

## Self-Check

1. Why is a task a better unit of assessment than a job?
2. Distinguish the capability question from the value question for a given AI tool.
3. Explain verifiability and why the cost of checking belongs in the assessment.
4. A task has high error cost and low verifiability. What does that imply for how AI may be used?
5. Describe Autor, Levy and Murnane's central argument and what it implies for assessing AI.
6. What did the Brynjolfsson, Mitchell and Rock rubric ask, and what is the main caution in applying it to generative AI?
7. Why is a high exposure score not the same as a recommendation to automate?
8. Summarise the "jagged technological frontier" and explain why it makes task-by-task testing necessary.
9. Why should results from short writing tasks be treated cautiously for long projects?
10. Give an example of a task suited to automation and one suited to augmentation, and state the main risk of each.
11. A team reports that AI "saved 40 per cent of the time" on a report. What three measurements would you ask for before accepting the claim?
12. Explain how context dependence and tacit knowledge reduce the reliability of AI on a task.
13. Why might a visible, impressive task be a poor first candidate?
14. Design a simple sampling plan to check the accuracy of an AI-assisted classification task before it is widened.

### Answer Key

1. A job bundles many tasks with different exposure, error costs and human demands. Assessing the bundle averages out the tasks where enhancement is strong and those where it is dangerous.
2. The capability question asks whether the tool can produce the output at all. The value question asks whether, for this person in this setting, the outcome improves after checking, errors and effort are counted.
3. Verifiability is how quickly and reliably a person can judge the output as correct. If checking takes as long as doing the task, the net gain is zero, so checking time is part of the cost.
4. The task calls for a narrow role for AI, strong checks by someone competent to judge the output, and clear ownership of the result. It may be unsuitable for automation.
5. Computers substitute for routine tasks that can be specified by rules and complement non-routine problem-solving and interactive tasks. The implication is that the effect of a technology follows task content; AI should be assessed the same way.
6. The rubric asked whether a task has features that suit machine learning, such as well-defined inputs and outputs and available data. The caution is that it was built for earlier systems, so its criteria must be re-examined, not applied as verdicts.
7. Exposure means a task could be affected. It does not show that the result will be better, nor that the checking cost is acceptable.
8. Reliable AI performance is uneven across tasks: similar-looking tasks can fall on opposite sides of the boundary. Testing must therefore happen task by task on realistic cases.
9. Short tasks with self-contained outputs are easier to evaluate and do not test error propagation or long-run accuracy. The study outcomes may not hold when work is longer or more interdependent.
10. Automation example: tagging support emails by topic, with spot checks. Risk: errors go unnoticed. Augmentation example: drafting a proposal that the author then rewrites. Risk: overreliance and loss of skill.
11. Ask for the baseline time for the same report done unaided, the time for the full AI cycle including review and rework, and the accuracy of the final report against verified facts.
12. If the right answer depends on unwritten history or relationships, the model lacks the information and cannot know it is missing. If the expertise is tacit, the person cannot easily specify what to check, so errors pass unnoticed.
13. Visible tasks attract high stakes, high expectations and often high error cost. Early failure damages trust in the whole programme, and the task may depend on context that is hard to supply.
14. Draw a random sample of real cases, large enough to estimate the error rate with useful precision, have an expert classify them blind to the AI output, compare, and set a threshold for widening the work. The sample should include awkward and edge cases, not only typical ones.

---

## Glossary

| Term | Meaning |
|---|---|
| Augmentation | The person keeps control of a task while AI extends what they can do. |
| Automation | AI performs the task with minimal or supervisory human involvement. |
| Context dependence | The degree to which a correct answer relies on unwritten, situational knowledge. |
| Error tolerance | How much a wrong output can cost before it becomes unacceptable. |
| Exposure | The share of a task's content that a technology could perform or accelerate. |
| Jagged technological frontier | The irregular boundary of reliable AI performance across similar-looking tasks. |
| Routine task | A task that can be specified as fixed rules and repeated with little judgement. |
| Tacit knowledge | Practical knowledge that practitioners use but cannot fully articulate. |
| Task | A discrete unit of work with a recognisable input, transformation and output. |
| Task-level assessment | Judging whether AI can enhance each task separately. |
| Verifiability | How quickly and reliably a person can judge an output as correct. |
