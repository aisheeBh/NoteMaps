# A.6. Understanding workflow dependencies before AI insertion

A proposal team uses an AI assistant to draft client proposals in half the time it used to take. Within a month the team is missing its deadlines more often than before. The drafting step got faster, but the pricing team, which must approve every proposal, now receives twice as many requests and approves them in the same order and at the same pace.

The bottleneck moved, and nobody had asked what the drafting step fed into. Inserting AI into a workflow changes the timing, format and volume of what passes between people, and those connections are the dependencies that decide whether the change helps.

> **Definition — Dependency:** a relationship in which one activity cannot proceed, or cannot proceed correctly, until another has supplied something it needs, such as information, a decision, a resource or a finished product.

> **Definition — Workflow dependency:** a dependency between steps in a sequence of work, whether the link is a document, a decision, a shared system, a schedule or a person's judgement.

**Why the definition matters**

- AI typically changes one step; the effects travel along the dependencies to every step that receives its output.
- A step that looks independent is often dependent on a hidden input, such as a particular spreadsheet layout or a manager's informal sign-off.
- Most failed insertions are not failures of the AI step itself; they are failures to anticipate what the surrounding steps expected.

---

## Three Basic Forms of Dependency

The organisation theorist James D. Thompson (1967) described three forms of interdependence between units, which remain a useful starting vocabulary for workflows. The labels are used here in a practical sense.

- **Pooled dependency** — steps draw on a shared resource but do not directly pass work to one another.
  - *e.g.* several analysts draw on one customer database; a change to its structure affects all of them.
- **Sequential dependency** — one step's output is the next step's input.
  - *e.g.* drafting, then review, then approval, then dispatch.
- **Reciprocal dependency** — steps pass work back and forth, so each depends on the other's output.
  - *e.g.* a product designer and an engineer revising a specification until both agree.

> **Key point:** the form of dependency determines the risk of insertion. Sequential links carry AI output forward; pooled links spread its effects; reciprocal links can create loops in which AI output alters its own future inputs.

**Figure 1.** Three forms of dependency that AI insertion can disturb.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    subgraph POOL["Pooled: shared resource"]
        D["Shared customer<br/>database"]
        P1["Analyst A"]
        P2["Analyst B"]
        D --- P1
        D --- P2
    end
    subgraph SEQ["Sequential: hand-off chain"]
        S1["Draft"] ==> S2["Review"] ==> S3["Approve"]
    end
    subgraph RECIP["Reciprocal: back and forth"]
        R1["Designer"] ==> R2["Engineer"]
        R2 -.-> R1
    end

    class D core
    class P1,P2,S1,S2,S3,R1,R2 key
    class D,R1 accent
```

---

## Mapping the Chain of Dependencies

The first step is to make dependencies visible. Most are invisible to the people inside them, because they are habits rather than documents.

### What to record for each step

- **Inputs** — what the step needs, and in what format.
- **Outputs** — what it produces, and who receives it.
- **Triggers** — what starts the step: an event, a schedule, or someone asking.
- **Decisions** — who approves, rejects or changes the work, and on what basis.
- **Systems** — which tools hold the information, and whether they are shared.
- **Timing** — batch cycles, deadlines, and waiting periods.

### Types of dependency that are easy to miss

- **Format dependencies** — a downstream system expects a specific field order, file type or wording.
  - An AI draft that is correct in substance may break an import script.
- **Authority dependencies** — a step is legitimate only if a particular person signs it.
  - Faster drafting does not remove the need for the signature.
- **Knowledge dependencies** — a step relies on something known only to one person.
  - *e.g.* the reviewer who knows which clients never accept a particular discount.
- **Regulatory dependencies** — a record must exist, or a particular process must be followed, for compliance reasons.
- **Timing dependencies** — a batch run, a month-end cut-off or a committee meeting that sets the pace of everything before it.
- **Informal dependencies** — workarounds that people have built around broken steps.
  - These often reveal the real requirements and are the first to be lost when a process changes.

> **Watch out:** the written procedure is often a poor guide to actual dependencies. Ask people what they do when the procedure fails; the answers reveal the real links.

### Dependency structure matrices

**Study card — Steward (1981), "The Design Structure System"**

- **Problem:** project scheduling tools of the time, such as PERT, handled sequences well but did not represent feedback and iteration.
- **Method:** Steward represented the tasks of a system as rows and columns of a matrix, with marks showing which task needed information from which.
- **Finding:** the matrix made circular dependencies visible and allowed tasks to be partitioned into groups that could be sequenced, with loops confined to identifiable blocks.
- **Conclusion:** interdependent tasks should be analysed as a structure, not only as a list.
- **Caveat:** later literature extended the method considerably; the origins of the term are described differently across sources, so cite Steward's 1981 paper for the approach rather than for any dating claim.

> **Definition — Design structure matrix (DSM):** a square matrix listing the same activities on both axes, with a mark wherever one activity needs information from another; it makes feedback loops and clusters visible.

> **Key point:** a workflow with many marks above the diagonal of its matrix has feedback loops that a simple flow chart hides, and AI insertion inside those loops is the riskiest kind.

---

## Where AI Enters the Chain

An AI step has three kinds of links to the rest of the workflow.

- **Upstream links** — what feeds the AI step.
  - Poor or inconsistent inputs produce poor drafts; an AI step can hide the problem by writing fluently about incomplete data.
- **Downstream links** — who relies on the AI step's output and how.
  - Changing the speed, format or content of the output changes the work of everyone downstream.
- **Feedback links** — steps that send information back into the AI step.
  - If reviewers correct drafts, and those corrections become the next prompt or training material, the workflow now learns from its own outputs. The effect can be useful or harmful and must be watched.

**Figure 2.** Upstream, downstream and feedback links around an AI step.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000

    U1["Upstream: requests,<br/>data extracts, notes"]
    AI["AI step<br/>drafts or classifies"]
    D1["Downstream: approval<br/>by a named authority"]
    D2["Downstream: import into<br/>a system with fixed format"]
    D3["Downstream: client<br/>receives the result"]
    F["Feedback: reviewer corrections<br/>become future prompts"]

    U1 ==> AI
    AI ==> D1
    D1 ==> D2
    D2 ==> D3
    AI -. "outputs reshape demand" .-> U1
    D1 -.-> F
    F -.-> AI

    class AI core
    class U1,D1,D2 key
    class D3 good
    class F caution
```

### Bottlenecks move when a step speeds up

- A workflow moves at the pace of its slowest link, and speeding one link usually shifts the constraint to another.
- The shift is predictable only if the dependencies are known.
  - In the opening example, the drafting step accelerated and the pricing approval, with unchanged capacity, became the constraint.
- Practical responses include adding capacity at the new constraint, changing the approval rule for low-risk cases, or re-sequencing work so that approvals receive complete packages.

> **Remember:** before accelerating a step, identify the step that will receive its extra output and confirm that it can absorb it.

**Figure 3.** A faster step moves the bottleneck to the step that cannot absorb the extra output.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222

    subgraph BEFORE["Before AI: drafting is the slow link"]
        B1["Drafting<br/>5 days"] ==> B2["Pricing approval<br/>3 days"]
    end
    subgraph AFTER["After AI: approval becomes the constraint"]
        A1["Drafting<br/>2 days"] ==> A2["Pricing approval<br/>3 days, unchanged"]
        A2 -.-> Q["Queue of finished<br/>drafts grows"]
    end

    class B1 key
    class B2 core
    class A1 good
    class A2 caution
    class Q muted
```

*Illustrative figures.*

### Measuring dependencies through queues

Dependencies show up as waiting. Work that sits between two steps is the physical trace of a dependency, and it can be counted.

> **Definition — Work in progress (WIP):** the number of items that have started but not yet finished, including those waiting between steps.

> **Formula — Little's law:** average work in progress = average arrival rate × average time an item spends in the system. The relation assumes a steady-state system in which items entering eventually leave; it does not depend on the order in which items are served.

- **What it tells the analyst:**
  - If an approval step receives requests faster than it clears them, its queue grows, whatever happens upstream.
  - If the queue is long, a reduction in drafting time changes the time in the system only if the drafting time is the part that dominates it.
- **Worked example (illustrative):** proposals arrive at 10 a week and each waits three weeks for approval, so about 30 proposals sit in the queue at any time.
  - Cutting drafting from five days to two changes the waiting time only slightly, because most of the three weeks is spent queued for approval.
  - Halving the approval queue, for example by removing a low-risk category from review, roughly halves the proposals in progress at the same arrival rate.
- **Practical measurement:**
  - count items waiting before each step at the start and end of a period;
  - time a sample of items from trigger to completion;
  - record the number of hand-offs, because each hand-off is a potential wait.

> **Watch out:** a queue at a step is not always a fault of that step. It may reflect arrivals that the upstream step sends in bursts, such as a month-end cut-off, so measure arrival patterns as well as the length of the queue.

### Controls that look like waste

- Some dependencies exist to protect the organisation rather than to move work along.
  - *e.g.* segregation of duties, which stops one person both raising and approving a payment.
- Removing them to save time may create fraud, compliance or quality exposure that appears much later.
- Before treating a dependency as waste, identify its purpose and the failure it prevents.
  - If the purpose is still needed, the AI step must preserve the control, for example by logging each AI-generated match that a person approves.

> **Remember:** a control is a dependency with a reason. Change its method, not its purpose, unless the purpose has itself changed.

### Dependencies on trust and standing

- Workflows depend on who is trusted to supply, check or approve work, as well as on what is supplied.
  - A senior colleague's sign-off may carry authority that an output from a tool does not.
- Practitioners may reject AI outputs they cannot explain to a client or a manager, even when the outputs are accurate.
- A professional's identity may be tied to a step. Automating that step can reduce the person's sense of contribution, and their cooperation with the rest of the workflow.
  - The effect is a social dependency: the workflow relies on people being willing to keep doing what they are asked.
- Trust dependencies are rarely written down, and they are often the reason an apparently sound insertion is quietly bypassed.

### Dependencies on data and its lineage

- An AI step depends on data that lives in other systems, is produced by other people, and is changed on its way.
  - *e.g.* a customer's contract terms may be copied into three systems, each updated on a different schedule.
- Data lineage — where a value came from, how it was transformed and when it was last updated — determines whether the AI output can be trusted and traced.
- Before insertion, check:
  - which source of record the AI step will use, and whether it is the one that people treat as authoritative;
  - how often the source is updated, and whether the AI step sees the latest version;
  - whether the output will be stored, and in which system, so that later reviewers can see what the AI step relied on.

### Worked example (illustrative): an invoice approval chain

**Situation:** a services firm receives supplier invoices that must be matched to purchase orders, checked against contract terms and approved by a budget holder before payment.

1. **List the links.** Receipt, matching, term checking, approval, payment run.
2. **Classify each link.**
   - Matching is sequential into term checking.
   - Term checking and approval share the same contract database, which is pooled.
   - Approval sends rejected invoices back to the supplier, a reciprocal loop with suppliers.
   - The payment run is fixed weekly, so it creates a timing dependency.
3. **Locate the AI insertion.** The proposal is to use AI to match invoice lines to purchase orders.
4. **Trace the effects.**
   - Upstream: scanned invoices of poor quality may produce bad matches.
   - Downstream: approvers expect a specific summary format; the AI output must preserve it.
   - Timing: faster matching does nothing for a weekly payment run, so the benefit is lost unless the run cadence changes.
   - Feedback: rejected matches must be recorded so the team can see error patterns.
5. **Decide.** Insert the AI step at matching, keep the summary format fixed, sample matches each week, and review the payment cadence after a month.

> **Watch out:** the benefit was real only in the matching step. Measured as end-to-end time from receipt to payment, the change was almost invisible until the payment cadence was reviewed.

**Figure 4.** The invoice approval chain, with the proposed AI insertion point.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000

    R["Receipt of<br/>supplier invoice"]
    M["Matching to<br/>purchase order"]
    T["Term checking<br/>against contract"]
    A["Budget holder<br/>approval"]
    P["Weekly payment run"]
    SUP["Supplier:<br/>rejected invoices return"]

    R ==> M ==> T ==> A ==> P
    A -.-> SUP
    SUP -.-> R
    M -. "AI insertion point" .-> AI["AI match with<br/>weekly sample check"]

    class M core
    class AI accent
    class R,T,A key
    class P good
    class SUP caution
```

---

## Case study (illustrative): faster proposals, slower deals

- **Situation:** a consultancy used AI to draft client proposals and cut drafting time sharply.
- **Problem:** the time from enquiry to signed contract did not fall, and in some quarters it rose.
- **Diagnosis:**
  - pricing approval had a fixed capacity of one senior reviewer per week;
  - the reviewer received complete proposals on the same day but could not see draft versions, so reviews started late;
  - several proposals were returned for revisions that the AI draft had not anticipated, such as local tax treatment, which a regional partner knew but did not record;
  - the proposal template had informal fields that the AI omitted.
- **Actions:**
  1. The team mapped the chain of dependencies from enquiry to signature, including the informal hand-offs.
  2. Pricing rules for standard proposals were written down, allowing a faster approval route for proposals inside agreed limits.
  3. The template was restored to include the informal fields, which the AI now completes.
  4. The regional tax knowledge was recorded in the knowledge base that the AI draws on.
- **Result (illustrative):** end-to-end time fell in the following quarter, and the reviewer's time was concentrated on proposals that needed judgement.
- **Side effects / caveats:** the new approval route required monitoring to prevent low-value exceptions from building up, and some partners resisted recording knowledge they regarded as their own.
- **Lesson:** measure the end-to-end workflow, and treat the step that receives the AI output as part of the same design.

---

## Dependencies the AI Step Introduces

Inserting an AI step does not only fit into existing dependencies; it creates new ones that the workflow must carry.

- **Supplier dependency** — the step relies on an external service that the organisation does not control.
  - If the service is slow, changes its terms or is unavailable, the workflow stops or reverts to informal methods.
- **Model version dependency** — the behaviour of a model can change when the provider updates it.
  - A format or wording that downstream systems accepted last month may no longer be produced, so outputs should be tested again after any change.
- **Data-handling dependency** — inputs must be sent to, or made accessible to, the tool, which creates approvals and controls that the workflow must satisfy.
  - Privacy, confidentiality and retention rules become dependencies that every insertion point must respect.
- **Skill dependency** — the step needs people who can judge its output, and their availability becomes a constraint on the whole workflow.
  - If the one person who can check outputs is absent, the step cannot run safely.

> **Key point:** each new dependency is also a new failure path. Record it alongside the existing dependencies, with an owner and a fallback.

---

## Choosing the Insertion Point

The same AI step can be placed at several points in a chain, and each placement creates different dependencies. The choice is usually a trade-off between the size of the gain and the size of the exposure.

- **At the start of a chain** — the AI step acts on raw requests or documents.
  - Gains: the largest volume of work can be reshaped early.
  - Exposure: any error in the raw input propagates through every later step.
- **In the middle of a chain** — the AI step transforms work that has already been validated upstream.
  - Gains: its inputs are more trustworthy and its outputs can be checked against known standards.
  - Exposure: the chain's earlier steps must be stable enough to be relied on.
- **Just before a decision** — the AI step prepares material for a named authority.
  - Gains: the decision-maker receives a consistent package, and the authority remains with the person.
  - Exposure: the decision-maker may over-trust a well-presented package, so the package must show its sources and gaps.
- **After a decision** — the AI step records, summarises or communicates the outcome.
  - Gains: low risk, because the decision is already made.
  - Exposure: low direct gain for the decision itself, although the record may improve later review.

> **Key point:** choose the insertion point where the output can be checked before it crosses a boundary, and where its format is already accepted by the next step.

> **Watch out:** the most valuable point is often the least safe. A step that writes the first draft of a client decision is valuable only if the decision-maker's checking is designed and funded.

---

## Testing Dependencies Before Insertion

1. **Trace one case end to end.** Follow a real item from trigger to completion, recording each hand-off and wait.
2. **Ask what breaks.** For each link, ask what the receiving person does if the input is missing, late or in the wrong form.
3. **Mark the loops.** Identify every reciprocal link and every feedback path.
4. **Estimate the capacity downstream.** Compare the receiving step's capacity with the extra output the AI step would produce.
5. **Decide the insertion point.** Prefer points where the output is checked before it crosses a boundary, and where its format is already accepted.
6. **Agree the rollback.** Define how work returns to the old method if the new step causes delays or errors.

> **In practice:** experienced practitioners often ask a reviewer which requests they dread receiving. The answer identifies the dependency that a formal procedure would miss.

**Figure 5.** Testing a workflow before insertion: trace, question, mark, measure, decide and agree a rollback.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S1["1. Trace one real case<br/>from trigger to completion"]
    S2["2. Ask what breaks at<br/>each missing or late input"]
    S3["3. Mark reciprocal loops<br/>and feedback paths"]
    S4{"4. Can the receiving step<br/>absorb the extra output?"}
    S5["5. Choose an insertion point<br/>with a checkpoint"]
    S6["6. Agree the rollback trigger<br/>and responsible person"]
    X["Redesign the receiving step<br/>or the approval rule first"]

    S1 ==> S2 ==> S3 ==> S4
    S4 == "yes" ==> S5 ==> S6
    S4 -- "no" --> X
    X -.-> S4

    class S1,S2,S3 key
    class S4 core
    class S5,S6 good
    class X caution
```

---

## Common Errors in Dependency Analysis

- **Optimising a single step** — the local gain is reported as a process gain.
  - Remedy: measure the end-to-end time and the queue at each downstream step.
- **Trusting the procedure** — the written process is taken as the actual process.
  - Remedy: observe a real case and compare.
- **Ignoring the reciprocal loop** — a correction cycle is treated as a single pass.
  - Remedy: follow items that come back.
- **Treating informal links as noise** — workarounds are removed during change, and the problems they solved reappear.
  - Remedy: ask why each workaround exists before removing it.
- **Forgetting upstream quality** — the AI step is blamed for errors that its inputs caused.
  - Remedy: check the input quality at the point of entry.

---

## Open Questions

- **How should dependencies that span organisational boundaries be governed when a shared step changes?**
  - Suppliers, clients and partners rarely agree to be part of an internal redesign.
- **Can feedback loops that involve AI outputs be kept stable over time?**
  - Little long-run evidence exists on how workflows evolve when their own outputs become inputs.
- **How much of a workflow's real structure can be captured by documentation at all?**
  - Much of it is tacit, and some of it changes with the people in the roles.

---

## Summary

- A **dependency** is a relationship in which one step needs another's output, decision, resource or timing.
- Thompson's three forms — **pooled**, **sequential** and **reciprocal** — indicate how AI effects will spread.
- A **design structure matrix** (Steward, 1981) makes feedback loops and clusters visible that simple flow charts hide.
- Dependencies that are often missed include **format**, **authority**, **knowledge**, **regulatory**, **timing** and **informal** links.
- An AI step has **upstream**, **downstream** and **feedback** links; each must be traced.
- Speeding one step usually moves the **bottleneck**; measure end-to-end time, not the local gain.
- Trace real cases, ask what breaks, mark loops, check downstream capacity, choose the insertion point and agree a rollback.

---

## Self-Check

1. Define a workflow dependency and explain why it matters before AI is inserted.
2. Distinguish pooled, sequential and reciprocal dependency, with a workplace example of each.
3. Why can a written procedure be a poor guide to real dependencies?
4. What does a design structure matrix show that a simple list of steps does not?
5. Name four easily missed types of dependency and give an example of each.
6. Describe the three kinds of links an AI step has to the rest of a workflow.
7. A drafting step is made twice as fast. What should you check before celebrating?
8. Why might a feedback loop involving AI outputs need monitoring?
9. In the invoice example, why was the matching improvement nearly invisible end to end?
10. What evidence would show that a workaround reveals a real requirement?
11. Design a short test that checks whether a downstream step can absorb extra work.
12. Why should the rollback plan be agreed before the insertion?
13. A manager says the procedure manual is complete, so the dependency analysis is unnecessary. How would you respond?
14. Explain why an AI step in a reciprocal loop differs in risk from one in a simple sequence.

### Answer Key

1. A dependency is a relationship in which a step cannot proceed correctly until another supplies something. Before insertion, the AI step must be placed within these relationships, because its output changes what downstream steps receive.
2. Pooled: several analysts drawing on one database. Sequential: draft, review, approve. Reciprocal: a designer and an engineer revising a specification together until both agree.
3. Procedures describe intended steps. People often work around broken or incomplete steps, and those workarounds carry real dependencies that the procedure omits.
4. It shows which activities need information from which in both directions, so loops and clusters of interdependent tasks become visible. A list shows only order.
5. Format (a system expects fixed fields), authority (a named person must sign), knowledge (one person holds a rule), regulatory (a record must exist), timing (a batch run sets the pace), informal (a workaround). Any four with a sound example suffice.
6. Upstream (what feeds it), downstream (who relies on its output), and feedback (information returned to it from later steps).
7. Check the receiving steps: their capacity, their input format, whether the approval rule still applies, and whether end-to-end time has changed.
8. If corrections are used to shape future outputs, errors or biases can reinforce themselves; the loop can drift without anyone noticing unless it is observed.
9. The matching step improved, but the weekly payment cadence set the end-to-end pace, so the local gain did not reach the payment.
10. The workaround solves a problem that persists, is used by several people, and would fail visibly if removed. Evidence would come from observing the workaround's effects and asking what happens without it.
11. Measure the receiving step's queue and capacity before and during a limited trial, and check whether the extra work is handled without the queue growing.
12. Reversal is hard once downstream people have adapted. An agreed rollback defines the trigger, the method and the responsible person, so that a failing insertion can be stopped quickly.
13. A manual records the intended process, not how work actually flows. Analysis of real cases is needed to find informal and timing dependencies that the manual omits.
14. In a simple sequence, errors move forward once. In a reciprocal loop, AI output can alter the inputs that generated it, so errors may amplify and the workflow's behaviour may change over time.

---

## Glossary

| Term | Meaning |
|---|---|
| Bottleneck | The step whose capacity limits the pace of the whole workflow. |
| Dependency | A relationship in which one step needs another's output, decision, resource or timing. |
| Design structure matrix | A square matrix showing which activities need information from which. |
| Downstream link | A connection from a step to the steps that rely on its output. |
| Feedback link | A connection that returns information from a later step to an earlier one. |
| Format dependency | A reliance on a specific structure, field order or file type. |
| Informal dependency | A reliance on a workaround or unrecorded practice. |
| Pooled dependency | Steps drawing on a shared resource without direct hand-off. |
| Reciprocal dependency | Steps that pass work back and forth, each depending on the other. |
| Sequential dependency | One step's output forming the next step's input. |
| Timing dependency | A reliance on a schedule, cut-off or batch cycle. |
| Upstream link | A connection from earlier inputs to the step being examined. |
