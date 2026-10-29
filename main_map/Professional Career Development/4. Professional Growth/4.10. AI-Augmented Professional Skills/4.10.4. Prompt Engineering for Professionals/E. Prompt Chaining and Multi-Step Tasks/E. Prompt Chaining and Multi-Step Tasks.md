# E. Prompt Chaining and Multi-Step Tasks

A management consultancy asks a language model to turn a client's twelve-page supplier survey into a board-ready risk summary. A single request returns a tidy summary, but the board later discovers that two of the risks it names are not in the survey, and that one supplier's rating has been reversed. The consultancy rebuilds the task as a sequence of requests.

One reads the survey and lists each rating with its source sentence, one compares the ratings with the firm's scoring rules, and one drafts the summary from the scored list. Each request has one job and a checkable output, so when the summary is wrong, the team can see which step went wrong and why.

Work that is too large, too varied or too consequential for one request is increasingly done as a chain of requests, in which the output of each becomes the input to the next. The discipline lies in designing the links between the requests: what each step returns, what is checked before the next step runs, and what happens when a check fails.

> **Definition — Prompt chaining:** a method of organising work with language models in which a task is decomposed into stages, each stage is a separate model call with its own instruction and output format, and outputs are passed between stages under explicit rules, with checks and control logic that determine what runs next.

**Why it matters**

- A model given a large, mixed task has no visible structure to check, so errors hide inside fluent text.
- Stages with narrow jobs can be specified, tested, repaired and replaced one at a time.
- Chains connect models to ordinary software, to people and to data sources, which is where most professional value and most professional risk now sit.

---

## Origins and Early Evidence

Chaining grew from two observations. Models produced better results on complicated tasks when reasoning was broken into steps, and interactive users wanted to see and control those steps.

- **Wu, Terry and Cai (2022)** studied interactive systems for building chains of model calls. In a user study with twenty participants, the authors framed chaining as a way to make AI-assisted work more transparent and controllable.
- **Wu and colleagues (2022)** described a visual tool for composing such chains. Participants met three main difficulties: transforming data between steps, debugging chains, and cascading errors.
- **Khot and colleagues (2023)**, in *Decomposed Prompting* (ICLR 2023), split complex tasks into sub-tasks, each handled by a prompted model drawn from a shared library. A sub-task could be decomposed further or replaced by a trained model or a symbolic function, which made the design modular.
- **Yao and colleagues (2023)**, in *ReAct* (ICLR 2023), interleaved reasoning with actions such as lookups. On HotpotQA and FEVER, pairing reasoning with lookups against a Wikipedia interface reduced the hallucination and error propagation seen in reasoning alone.
- **Industry guidance** caught up with the practice. Anthropic's post "Building Effective Agents" (19 December 2024) describes prompt chaining as decomposing a task "into a sequence of steps, where each LLM call processes the output of the previous one," and it recommends programmatic checks between steps.

> **Watch out:** most of this evidence comes from research prototypes, small user studies and benchmark tasks. It supports the design pattern, not a guarantee of results in any particular organisation.

---

## The Anatomy of a Chain

A chain has a small number of parts, and each part is a place where it can succeed or fail.

- **Stages** — model calls, each with its own instruction, inputs and output format.
- **Handoffs** — the outputs that cross between stages, which should be typed, complete and carry their status.
- **Checks** — tests applied at handoffs or after stages, which decide whether the chain continues.
- **Control flow** — the rules that choose the next stage: a fixed sequence, a branch, a loop or a parallel join.
- **Tools and state** — data sources, actions and a record of what happened, which the orchestrator manages.

**Figure 1.** The parts of a chain and the places where a run is checked and recorded (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    IN["Source material<br/>classified by data class"]
    O["Orchestrator<br/>decides the next step"]
    S1["Stage 1<br/>extract typed record"]
    H1{"Handoff check<br/>schema and status"}
    S2["Stage 2<br/>judge against rules"]
    H2{"Source check<br/>values traceable"}
    S3["Stage 3<br/>draft output"]
    HR["Human approval<br/>for consequential output"]
    ST[("State store<br/>every record and status")]
    OUT["Released output<br/>with version record"]
    X["Stop, repair or<br/>escalate with record"]

    IN ==> O
    O ==> S1 ==> H1
    H1 -- "pass" --> S2 ==> H2
    H1 -- "fail" --> X
    H2 -- "pass" --> S3 ==> HR ==> OUT
    H2 -- "fail" --> X
    O -.-> ST
    H1 -.-> ST
    H2 -.-> ST

    class IN key
    class O core
    class S1,S2,S3 key
    class H1,H2 accent
    class HR good
    class ST detail
    class OUT good
    class X caution
```

---

## Central Control Patterns

Most chains are built from five control patterns, which can be combined. Each has a clear purpose and a characteristic risk.

**Table 1.** The five control patterns, when each fits and the risk that most often undermines it.

| Pattern | When it fits | Characteristic risk |
|---|---|---|
| Sequence | Stages depend on earlier outputs and run in a fixed order | Errors compound along the chain, and a late stage can hide an early fault |
| Branch | Distinct categories need different instructions or sources | A misrouted item goes down a path that is consistent but wrong for it |
| Loop | Lists of independent items, or outputs that must meet a criterion | Unbounded repetition, and checks that the model itself cannot be trusted to pass |
| Parallel join | Independent checks or sections can run at the same time | The join must define what happens when one branch fails |
| Tool use | The answer depends on data or actions outside the model | A tool call may be made wrongly, or an instruction in content may be followed |

**Figure 2.** The five control patterns, each drawn as a small schematic (labels are generic).

![Figure 2. The five control patterns, each drawn as a small schematic](fig-E-patterns.svg)

> **Key point:** the patterns are shapes of control, not kinds of model. The same stages can sit inside a sequence, a branch or a loop, and the choice between them is a design decision with its own tests.

---

## How the Parts Interact

Chains fail through their interactions more than through any single part.

- **Reliability compounds.** If independent stages each succeed with a fixed probability, the chance that all succeed falls as stages are added. Real stages are rarely independent, which can make the picture worse as well as better.
- **Handoffs lose information.** A value may lose its unit, its status or its source as it crosses a boundary, and the next stage reasons from what it received.
- **Checks have to be placed.** A fault that passes a stage without a check will be used by every later stage, and the final output will look consistent because each stage agreed with the one before.
- **Visibility and cost pull apart.** More stages, more checks and more records make a chain easier to inspect and more expensive to run, so the design balances them against the cost of an undetected error.

**Figure 3.** Where a fault can enter a chain and where it is caught, depending on the checks placed (schematic).

![Figure 3. Where a fault can enter a chain and where it is caught](fig-E-fault-points.svg)

- A chain with a source check at its end catches invented values, but not a value that was misread at the start and then reasoned from consistently.
- A chain with a handoff check catches malformed records early, but not a correct-looking value that is attached to the wrong entity.
- Placing checks at every handoff is expensive; placing them only at the end is cheap and often late. Professional practice places them where a fault would be costly to pass on.

---

## Landmark Debates

Several questions shape how chains are designed, and each has a live answer that depends on the task.

- **Chain or better single prompt?** A single well-specified prompt is cheaper and easier to run. A chain is justified where stages are distinct, intermediate results matter, or different stages need different settings.
- **Can a model check its own work?** Self-correction without outside information is not reliable. **Study card — Huang and colleagues (2024), "Large Language Models Cannot Self-Correct Reasoning Yet" (ICLR 2024)**
  - **Design:** models revised their own reasoning without external feedback, such as a correct answer or a tool result.
  - **Finding:** intrinsic self-correction did not reliably improve reasoning, and performance sometimes declined after revision.
  - **Significance:** checks that help use information the model cannot itself produce, such as a source, a tool result or a rule.
- **Can a model judge replace people?** Model judges scale well but show biases. **Study card — Zheng and colleagues (2023), "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena" (NeurIPS 2023)**
  - **Design:** strong models judged answers and were compared with human preferences.
  - **Finding:** a strong judge reached agreement with human preferences above 80 per cent, and the authors identified position, verbosity and self-enhancement biases.
  - **Significance:** a judge is a measuring instrument that must be calibrated on the task before it gates anything.
- **Chains or autonomous agents?** A chain follows a designed route. An agent chooses its own next action. The boundary between the two is contested, and the more a system chooses its own actions, the more the controls on those actions matter.

> **Watch out:** a result that appears in a demonstration with a few cases is not evidence that a chain is reliable across the inputs it will meet. Test on the whole range of inputs that the chain will see in use.

---

## Building and Running a Chain Professionally

Chains move from idea to production through a sequence of decisions, and each stage of the lifecycle needs its own discipline.

**Figure 4.** The lifecycle of a professional chain, from specification to change control (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    SP["Specify the task,<br/>inputs and success criteria"]
    DE["Design the stages,<br/>handoffs and checks"]
    BU["Build with typed interfaces<br/>and a state record"]
    TE["Test each stage, then<br/>the whole chain"]
    RL["Release a versioned<br/>record with an owner"]
    MO["Monitor sampled live<br/>outputs and counts"]
    CH{"Change needed?"}
    CC["Re-run the standing set,<br/>compare by stratum, approve"]

    SP ==> DE ==> BU ==> TE ==> RL ==> MO ==> CH
    CH -- "yes" --> CC ==> RL
    CH -- "no" --> MO

    class SP,DE key
    class BU detail
    class TE accent
    class RL good
    class MO key
    class CH accent
    class CC good
```

Professional practice rests on a few commitments that recur across every stage of this lifecycle.

- **Specify before prompting.** The success criteria, data class and owner are written down first, because they define what the chain must do.
- **Make every link visible.** Outputs are typed, handoffs carry their status and sources, and each run leaves a record.
- **Check what cannot be trusted.** Checks rely on sources, rules and calculations where they exist, and on calibrated judges and sampled human review where they do not.
- **Control the surroundings.** Tools, permissions, costs, retention and approvals are governed as carefully as the prompts.
- **Expect change.** Prompts, schemas, models and data all change, so every release is re-tested against a standing set.

---

## Worked Example (illustrative): A Survey-to-Board Summary

- **Situation:** the consultancy "Hartfield Leigh" (illustrative) produces risk summaries for boards from supplier surveys that run to twelve pages.
- **Original design:** one request, returning a summary. The board found two risks not in the survey and one reversed rating.
- **Chained design:**
  1. **Extraction** returns each supplier rating with its source sentence and page, in a fixed schema.
  2. **Handoff check** confirms that every rating has a source sentence that appears in the survey, and that the schema is complete.
  3. **Scoring** applies the firm's rules in code where the rule is arithmetic, and uses a model only to label the category of a free-text comment.
  4. **Drafting** writes the summary from the scored list, and cannot introduce a risk that is not in the list.
  5. **Approval** by the engagement partner, with the scored list attached to the draft.
- **Result (illustrative):** the reviewing partner could trace every statement in the summary to a rating and a sentence, and the test set of past surveys caught the reversed rating before any board saw it.
- **Lesson:** the chain did not make the model more accurate. It made the points of inaccuracy visible and placed checks where they mattered.

---

## Open Questions

- **Where should the boundary between a chain and an autonomous agent be drawn?**
  - The vocabulary is unsettled, and the controls that suit a designed route differ from those that suit chosen actions.
- **How much checking is enough, and who decides?**
  - Each check costs time and money. The evidence on which checks prevent the most consequential errors, for which tasks, is still thin.
- **Will chains remain necessary as models improve?**
  - Stronger single requests may absorb some stages, but visibility, testability and control of tools are unlikely to become unnecessary for consequential work.
- **Can model judges be trusted at scale?**
  - Calibration against people is essential, and it must be repeated when models and tasks change. The conditions under which judges track people reliably are not yet well mapped.
- **How should responsibility be shared when a chain acts on a model's output?**
  - Accountability is spread across the designer, the operator, the tool provider and the person who approves. Professional and legal standards are still emerging.

---

## Summary

- **Prompt chaining** divides a task into stages connected by typed handoffs, with checks and control logic that decide what runs next.
- The early research studied **transparency and control**, reported difficulties in **transforming data**, **debugging** and **cascading errors**, and found that pairing reasoning with **lookups** reduced some faults.
- A chain has **stages**, **handoffs**, **checks**, **control flow** and **tools with state**; each is a place for success or failure.
- The five central patterns are **sequence**, **branch**, **loop**, **parallel join** and **tool use**, each with its characteristic risk.
- Reliability **compounds** across stages, handoffs **lose information**, and a fault passes every stage that has no check.
- **Self-correction without outside information** is not reliable, and **model judges** need calibration against people.
- Professional practice specifies first, makes every link visible, checks what cannot be trusted, governs the surroundings and expects change.

---

**Figure 5.** Milestones in the development and guidance on prompt chaining (selected).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
timeline
    title Selected milestones in prompt chaining and related guidance
    2022 : AI Chains, a user study with twenty participants (CHI)
         : PromptChainer, challenges of building chains (CHI Extended Abstracts)
         : ReAct preprint on interleaving reasoning and actions
    2023 : ReAct and Decomposed Prompting presented at ICLR
         : Model judges compared with human preferences (NeurIPS)
    2024 : Self-correction without feedback found unreliable (ICLR)
         : Schema-constrained outputs announced by OpenAI (August)
         : Anthropic guidance on prompt chaining and checks (December)
```

---

## Self-Check

1. Define prompt chaining and identify what distinguishes it from a long single request.
2. Name the five parts of a chain and give one professional example of each.
3. What did the 2022 AI Chains study frame chaining as, and with how many participants was it evaluated?
4. Describe the three difficulties reported by the PromptChainer authors.
5. What does Khot and colleagues' decomposed approach allow a sub-task to be, besides a prompted model?
6. Explain what ReAct interleaves and what the authors reported about hallucination and error propagation on two benchmarks.
7. Compare sequence, branch and loop in terms of when each fits and its characteristic risk.
8. Why does a parallel join need to define behaviour when one branch fails?
9. Why does reliability compound across stages, and why are real stages not fully independent?
10. Where should a check be placed so that a fault is caught before it is used by later stages, and what does a check at the end of a chain miss?
11. What did Huang and colleagues study, and what kind of check does their finding suggest is useful?
12. A team proposes a model judge to gate a stage with no calibration. What would you require first?
13. Distinguish a chain from an autonomous agent, and explain why the controls for each differ.
14. A chain's output is accepted by a reviewer who did not trace any statement to its source. What design change would make review meaningful, and why?

### Answer Key

1. Prompt chaining divides a task into stages with their own instructions, passes typed outputs between them under explicit rules, and applies checks. A long single request has none of these visible structures, so its errors are hard to locate.
2. Stages (one model call each, e.g. extracting ratings), handoffs (passing the ratings with sources), checks (confirming that sources exist), control flow (deciding whether to continue or stop), and tools with state (a lookup and a record of the run).
3. It was framed as a way to make AI-assisted work more transparent and controllable. The user study involved twenty participants.
4. Transforming data between steps, debugging chains, and cascading errors, in which an early mistake spoils every later step.
5. A sub-task may be decomposed further, or replaced by a trained model or a symbolic function.
6. ReAct interleaves reasoning traces with actions such as lookups. On HotpotQA and FEVER, pairing reasoning with lookups against a Wikipedia interface reduced hallucination and error propagation compared with reasoning alone.
7. Sequence fits fixed dependencies, with the risk that errors compound. Branch fits distinct categories, with the risk of misrouting. Loop fits independent lists or criteria-driven refinement, with the risk of unbounded repetition and unreliable exit checks.
8. Without a defined behaviour, a failed branch can leave the join with incomplete data that is combined silently, or can delay the record indefinitely.
9. If each of several stages succeeds with a probability, the chance that all succeed falls as the number of stages rises. Real stages share inputs and failure causes, so their errors correlate, which can make the overall picture worse or, occasionally, different.
10. A check belongs at the handoff where a fault would be costly to pass on, so that the next stage receives only checked records. A check only at the end catches a fault after every intermediate stage has reasoned from it, and it may not detect a value that is consistent with the rest of the output.
11. They studied models revising their own reasoning without external feedback, and found the revisions did not reliably improve results. The finding suggests that checks should use information the model cannot produce itself, such as a source, a tool result or a rule.
12. Calibration against human labels on the task, testing for position and length biases, and use as a flag rather than a gate until the judge tracks people.
13. A chain follows a designed route. An agent chooses its own next action. The controls differ because chosen actions need bounds, permissions and monitoring that a fixed route does not require in the same way.
14. Require that every statement in the output carry a reference to the record and its source, and that the reviewer check the sources rather than the prose. Without traceability, review measures fluency rather than accuracy.

---

---

## Glossary

| Term | Meaning |
|---|---|
| Agent | A system that chooses its own next actions, as opposed to following a designed route. |
| Chain | A set of linked model calls whose outputs feed each other under defined rules. |
| Check | A test applied to a stage's output before the chain continues. |
| Control flow | The rules deciding which stage runs next: sequence, branch, loop or parallel join. |
| Handoff | The point where one stage's output becomes the next stage's input. |
| Model judge | A language model used to score an output against criteria. |
| Orchestrator | The component that decides the next step, invokes tools and records state. |
| Prompt chaining | Dividing a task into linked model calls with explicit handoffs and checks. |
| Self-correction | A model revising its own output, which is reliable only when supported by outside information. |
| Standing test set | A stable, versioned set of cases used to compare every version of a chain. |
