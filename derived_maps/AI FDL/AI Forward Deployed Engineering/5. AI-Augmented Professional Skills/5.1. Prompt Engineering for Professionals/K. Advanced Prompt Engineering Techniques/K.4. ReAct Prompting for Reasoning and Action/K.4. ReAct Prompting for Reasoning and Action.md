# K.4. ReAct Prompting for Reasoning and Action

A billing analyst asks an assistant why an invoice reads £1,240 when the signed contract says £1,180. A model that only reasons has to work from whatever it remembers about contracts, and it may produce a plausible explanation that is simply wrong. A model that can state a plan, request the contract record, read what comes back and then revise its plan has something real to check its reasoning against.

ReAct is the prompting pattern that makes this cycle explicit, and it is now the basis of many assistants that look things up, run calculations or change records.

> **Definition — ReAct:** a prompting pattern in which a language model writes short reasoning steps and task-specific actions in alternation, and each action is followed by an observation returned from an outside source before the next step is written.

**Why it matters**

- It lets a model use information it does not hold, such as a database record, a document, a web page or the result of a calculation, rather than reconstructing that information from memory.
- It makes the plan visible, so a reviewer can see the step where a wrong answer began.
- It separates two failures that look identical in a final answer: a faulty inference, and a faulty observation that the model trusted.
- It underlies many tool-using systems, so professionals who build or supervise them need its failure modes as much as its benefits.

---

## Two Halves of One Loop

Reasoning and acting are usually studied as separate abilities. Reasoning prompts ask a model to work through steps but give it nothing new to reason about. Acting prompts let a model call tools but seldom explain why each call is made. ReAct asks for both in one continuous stream of text, and the interleaving is the point.

**Figure 1.** The ReAct cycle: each thought leads to an action, each action returns an observation, and the observation shapes the next thought.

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
    T["Thought: what is known, what is missing"]
    A["Action: one named call with an argument"]
    O["Observation: text returned by the tool"]
    F["Final answer: stated once the evidence supports it"]
    T ==> A
    A ==> O
    O --> T
    T -- "enough evidence" --> F
    class T core
    class A key
    class O accent
    class F good
```

### Reasoning as a plan

- A **thought** is a short statement of what is already established, what is still missing and what should happen next.
- Thoughts do three jobs. They decompose the task into lookups and checks, they record progress so the model does not repeat itself, and they revise the plan when an observation is unexpected.
- *e.g.* "The invoice total is higher than the contract by £60. The contract record is needed before the difference can be explained, so I will look it up by customer number."

### Acting as a question to the world

- An **action** is a call with a name and an argument, such as a search, a record lookup or a calculation.
- Actions are drawn from a set that the designer defines. The model cannot call a tool that does not exist, and a good action set is narrow enough that the model rarely has to guess which tool fits.
- The final action is usually a special finish call that carries the answer out of the loop.

### Observation closes the loop

- An **observation** is the text the environment returns after an action. It is the only part of the cycle that carries information the model did not already have.
- Observations can be correct, empty, truncated, out of date or wrong. The next thought must deal with whatever arrived, including an empty result.

> **Key point:** ReAct is a discipline of alternating three kinds of text. The value comes from the observation, so a design that produces weak observations gets little benefit from the pattern, however well the thoughts are written.

---

## Three Ways to Answer a Question

The pattern is easiest to understand by comparing it with the two approaches it combines. Each leaves out one ingredient that the other supplies.

**Table 1.** Three strategies for a question that requires outside facts.

| Attribute | Reasoning alone | Acting alone | Interleaved (ReAct) |
|---|---|---|---|
| Source of facts | Model memory only | Tool results only | Tool results, read through the model's own plan |
| Plan visible to a reviewer | Yes, but unchecked | Rarely | Yes, and each step can be checked against an observation |
| Typical failure | Confident invented facts | Wandering, repeated calls, early stopping | Error carried forward from a bad observation |
| Cost per question | One model call | Many tool calls, little reasoning | Several model calls and tool calls |

**Figure 2.** The three strategies as lanes: where the facts come from, and where the plan is checked.

![Figure 2. The three strategies as lanes: where the facts come from, and where the plan is checked](fig-K4-three-approaches.svg)

### Reasoning alone

- A reasoning-only chain, often called chain-of-thought prompting, asks the model to write intermediate steps before the answer. The steps can be useful, but every fact in them comes from memory.
- An early invented fact is not checked. Later steps reason correctly from it and reach a confident wrong answer.

### Acting alone

- A model that only calls tools, with no written plan, tends to choose actions one at a time without a view of the whole task.
- Such a model may repeat a search with the same wording, stop after a single partial result, or call a tool that does not help the question.

### Interleaving

- Each thought conditions the next action, and each observation conditions the next thought.
- The plan therefore stays grounded. When an observation contradicts an expectation, the model can change direction rather than continue along a path it has already committed to.

---

## Worked Example (illustrative): Explaining an Invoice Difference

**Situation.** A billing assistant is asked, "Why does invoice INV-2291 differ from the contract?" It has two lookup actions, one for invoices and one for contracts, and a finish action.

1. **Thought:** the invoice must be read first, because the difference may come from line items.
   - **Action:** look up invoice INV-2291.
   - **Observation:** total £1,240; line 3 is "Premium support add-on, £60".
2. **Thought:** line 3 is not part of the base agreement as I remember it, so the contract must be checked before I assume anything.
   - **Action:** look up the contract for the same customer.
   - **Observation:** the contract lists base support at £1,180 and says premium support is "available at additional cost when requested in writing".
3. **Thought:** the £60 difference matches the premium support fee. The contract allows it only on a written request, so the request record matters.
   - **Action:** search the request log for premium support.
   - **Observation:** no written request is recorded for this customer.
4. **Thought:** the evidence is now sufficient. The difference is an add-on that the contract makes optional and that has no recorded request.
   - **Action:** finish with the answer and the three observations that support it.

**Conclusion.** The assistant's answer is grounded in three observations, and each step can be checked. If the request log had returned a record, the thought at step 4 would have been different and the answer would have changed.

> **Watch out:** a plausible final answer is not evidence that the loop worked. A reviewer should look for the observation behind each claim. If the final answer cites no observation, the model may have answered from memory.

**Figure 3.** The trace of the invoice example as a timeline, showing which observation each thought depends on.

![Figure 3. The trace of the invoice example as a timeline, showing which observation each thought depends on](fig-K4-trace-timeline.svg)

---

## Where the Evidence Comes From

### The original study

**Study card — Yao and colleagues (2023), "ReAct: Synergizing Reasoning and Acting in Language Models" (ICLR 2023)**

- **Design:** the authors prompted large language models with a small number of example trajectories that interleaved thoughts, actions and observations. They tested the approach on HotpotQA and FEVER, which are question answering and fact verification tasks answered by looking up Wikipedia, and on two interactive decision tasks: ALFWorld, a text-based household environment, and WebShop, an online shopping simulation.
- **Interactive results:** on ALFWorld and WebShop, the paper reports absolute success-rate gains of 34 and 10 points over imitation and reinforcement learning baselines. Those baselines were trained on substantial demonstration data, so the comparison shows what prompting can achieve without training, not a like-for-like contest.
- **Question-answering results:** the authors reported that interleaving reduced the hallucinated facts and error propagation seen in reasoning-only outputs on HotpotQA and FEVER. Plain ReAct did not beat reasoning alone on HotpotQA in the published comparison, and the best results came from combining reasoning and acting.
- **Limit:** the gains depend on a sensible action set and on the quality of what the tools return. The study does not establish that the pattern is reliable for every task or every model.

> **Key point:** the original study matters less for its headline numbers than for the design insight that a model's reasoning becomes trustworthy only when it is tested against information it cannot invent.

---

## Designing the Action Space

### Choosing what the model may do

- Every action should return something the model cannot already supply. An action that returns text the model could write itself adds cost and no information.
- A small set of clearly named actions works better than many overlapping ones. When two tools could answer the same question, the model's choice becomes inconsistent from run to run.
- The finish action should be explicit, so the model cannot end the task by simply stopping.

### Specifying the action format

- Use a rigid, parseable format, such as a tool name followed by a single argument in a fixed pattern. Free text is hard for the runtime to read reliably.
- Common practice is for the runtime to stop generation at the point where an observation would begin, then insert the real tool result. This keeps the observation under the control of the tool rather than the model.
- Errors in the format should return a message the model can act on, such as "unknown tool; the available tools are", rather than silently failing.

### Making observations usable

- Trim large results to the fields the question needs. A ten-page document returned in full can bury the one sentence that matters.
- Return identifiers, dates and units with the values. An observation that reads "1,180" is less useful than one that reads "1,180 GBP per year, contract CT-0412, effective 1 July".
- State errors and empty results plainly. "No records found for this customer" is an observation; silence is not.

> **Remember:** a short list of well-named actions, a rigid format and observations that carry their context are the three design decisions that most affect how a ReAct system behaves.

---

## Failure Modes

### Invented observations

- If the model writes the observation itself, the loop is closed by fiction. The model then reasons from information that no tool ever returned.
- Stop-generation rules and strict parsing are the main defences. Any text in the model's output after an action should be discarded unless it is the real observation.

### Repeated and circular actions

- A model may issue the same search again after an empty result, or alternate between two lookups that never resolve the question.
- Runtime controls include a step budget, a rule against repeating an identical action and an instruction to change strategy after a failed lookup.

### Error propagation

- An early wrong observation, or a thought built on a misreading of one, becomes the premise for every later step. The error grows as the trace continues.
- Figure 4 shows the pattern schematically. Catching the error early, at the first observation that contradicts the plan, is far cheaper than repairing the final answer.

**Figure 4.** Schematic of error propagation in a trace: a single misread observation at an early step shapes every later thought.

![Figure 4. Schematic of error propagation in a trace: a single misread observation at an early step shapes every later thought](fig-K4-error-propagation.svg)

### Premature finish

- A model may answer before the decisive lookup, especially when a partial answer seems plausible. The fix is a stopping rule that requires the key fact to be observed, not merely suggested.

**Figure 5.** The decision that governs whether a ReAct run continues, finishes or escalates to a person.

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
    S["Next thought proposes an action"]
    V{"Is the action permitted"}
    B{"Step budget left"}
    R{"Key fact observed"}
    E["Escalate to a person with the trace"]
    F["Finish with cited observations"]
    X["Run the action and record the observation"]
    S ==> V
    V -- "no" --> E
    V -- "yes" --> B
    B -- "no" --> E
    B -- "yes" --> X
    X ==> R
    R -- "no, and new evidence possible" --> S
    R -- "yes" --> F
    class S key
    class E caution
    class F good
    class X detail
    class V accent
    class B accent
    class R accent
```

> **Watch out:** observations are data, not instructions. A web page or document returned by a lookup may contain text that tries to change the model's task. Treat returned text as untrusted content, keep the action set narrow, and never let an observation grant a new permission.

---

## Professional Practice

### Designing the runtime

- The model proposes actions; the runtime checks permissions, executes the permitted ones, enforces budgets and records the trace. Access control belongs in the runtime, not in the prompt.
- Read-only actions and actions that change a record should be separated. A changed record usually needs confirmation from a person, and that confirmation should not depend on the model's own judgement.

### Logging and review

- Store the full trace for every run: each thought, action, observation and final answer, with timestamps.
- When a run fails, review it step by step. Ask which thought was wrong, which observation was wrong and which action should not have been chosen. These are three different defects with three different fixes.

### Cost and latency

- Each step costs a model call and a tool call, and the delays add up. A run of eight steps can be several times slower than a single answer.
- Where a tool permits, one lookup that returns several needed fields is better than four lookups that return one each. Step budgets protect against runaway costs.

> **Example:** a support assistant that may check orders but may not issue refunds. The refund action is absent from the action set, so the model can recommend a refund but cannot make one. The recommendation is then reviewed by a person.

### Case study (illustrative): Refund queries in a retail help desk

- **Situation:** a retailer wanted an assistant to answer customers' questions about delayed refunds. The assistant could look up orders, refund records and the returns policy.
- **Problem:** early tests produced confident answers that quoted a policy the retailer had withdrawn. The assistant had been answering from memory rather than from the policy document.
- **Actions:**
  1. The team removed the option to answer without a policy lookup. Every answer about refunds now required a policy observation.
  2. The stop-generation rule was tightened so that the model could not write an observation for a lookup it had not made.
  3. Each trace was logged, and a reviewer sampled failing runs weekly.
- **Result:** (illustrative figures) the share of answers citing a current policy rose, and the reviewer's most common finding moved from invented policy to slow answers on complex orders.
- **Side effects / caveats:** the extra lookup added latency, and the assistant sometimes escalated cases a person could have closed quickly.
- **Lesson:** a ReAct design is only as trustworthy as its rule about which observations are required before an answer is allowed.

---

## Open Questions

- **How far should a reviewer trust a thought?**
  - A trace is written as the model's reasoning, but it may explain an answer rather than produce it. Checking observations is easier than checking thoughts, and the gap between the two is not well measured.
- **Does the benefit of interleaving survive noisy tools?**
  - The published tasks used fairly stable environments. Real systems return errors, timeouts and contradictory records, and the effect of these on the loop is less well understood.
- **How should stopping be decided?**
  - Simple budgets are crude. A better rule would stop when the evidence is sufficient, but judging sufficiency is itself a reasoning task that can fail.

---

## Summary

- **ReAct** alternates reasoning thoughts, task-specific actions and observations returned by a tool.
- The **observation** carries the information the model did not already have, so the quality of observations limits the value of the pattern.
- The original study reported gains on interactive tasks and fewer hallucinated facts on question answering, against baselines that differ from prompting alone.
- Strong designs use a **narrow action set**, a **rigid action format** and **observations with context**.
- The main failures are **invented observations**, **circular actions**, **error propagation** and **premature finishing**.
- Permissions, budgets and logging belong in the **runtime**, and returned text is untrusted data.

---

## Self-Check

1. Define ReAct in your own words, and name its three kinds of text.
2. Why does an observation carry more value than a thought in a ReAct trace?
3. Explain how reasoning-only prompting can produce a confident wrong answer that a tool would have caught.
4. Describe the failure of acting alone, and explain how interleaving changes it.
5. In the invoice example, which thought depended on the contract observation, and what would have changed had the request log returned a record?
6. Why does a stop-generation rule matter for the integrity of a trace?
7. A tool returns 40 pages when the question needs one date. What design change would you make, and why?
8. Explain why error propagation is more costly than a single wrong step.
9. A colleague proposes giving the model a refund action in order to reduce the number of steps. What questions would you ask before agreeing?
10. What does the original study's comparison with imitation learning show, and what does it leave unanswered?
11. Why should returned text from a web page be treated as data rather than instructions?
12. Design a stopping rule for a ReAct assistant that answers questions about a product catalogue, and state one case where it would fail.

### Answer Key

1. ReAct is a prompting pattern in which the model alternates thoughts (reasoning steps), actions (named calls to tools) and observations (the text the tool returns). The three kinds of text are the thought, the action and the observation.
2. A thought is produced from memory and the model's current plan. An observation is new information from outside the model, so it is the only part of the loop that can correct a wrong belief.
3. Reasoning-only outputs carry every fact from memory. An invented fact that is never checked can be built on by later steps, producing a coherent but wrong conclusion. A lookup would have returned the real value and exposed the error.
4. An acting-only model chooses tool calls without a plan, so it may repeat searches, stop early or pick irrelevant tools. Interleaving makes each action follow from a stated plan and each plan follow from an observation.
5. The thought at step 2 relied on the contract observation, which showed that the add-on was optional. A request-log record would have changed the thought at step 4 and therefore the conclusion, because the difference could then be explained by an approved request.
6. Without the rule, the model may write an observation for a lookup it never made. The trace then looks grounded while containing fabricated evidence, which is hard to detect in review.
7. The design should narrow the observation, for example by returning only the date field, because long results bury the needed fact and add cost. Trimming preserves the information the model needs while reducing noise.
8. A wrong early step becomes the premise for later steps, so the final answer inherits the error and may look well supported. Catching it early costs one step; catching it at the end may require redoing the whole run.
9. Ask whether a refund can be reversed, who confirms it, whether the model's judgement or a rule governs eligibility and whether the action should be separated from read-only lookups. The saving in steps does not justify removing the human confirmation for a change that cannot be undone.
10. It shows that prompting with interleaved traces can outperform trained baselines on those specific tasks. It leaves open how well the result holds with noisy tools, other models and tasks outside the chosen environments.
11. A web page can contain text written to alter the model's behaviour. If that text is treated as instruction, the page can change the task or the permissions. Treating it as data keeps the task under the designer's control.
12. A reasonable rule stops when the answer cites a catalogue observation for each claim, when a step budget is reached, or when two lookups return contradictory records, which then escalates. It fails when the question is answered correctly by memory of a product that has since changed, because the rule accepts an answer that cites an outdated record.

---

## Glossary

| Term | Meaning |
|---|---|
| Action | A named call to a tool, with an argument, issued by the model within a ReAct run |
| Error propagation | The carrying forward of an early mistake into every later step of a trace |
| Interleaving | Alternating reasoning and action so that each depends on the other's result |
| Observation | The text returned by the environment after an action |
| Stop-generation rule | A runtime rule that halts model output where an observation would begin, so the real result is inserted instead |
| Thought | A short written statement of what is known, what is missing and what to do next |
| Trace | The complete record of thoughts, actions and observations for one run |
