# A.11. Advanced workflow complexity analysis for AI readiness

A finance team's invoice approval process (illustrative) looks simple on a whiteboard: receive, check, approve, pay. Four steps, one manager. Its real structure is different.

Each invoice touches three systems, two reconciliations run overnight, one vendor's formatting quirk triggers a manual correction, and a fraction of invoices loops back twice before anyone signs them off.

When a vendor deploys an AI tool to extract invoice data (step two), the extraction works well in testing. Within a fortnight, the overnight reconciliation starts failing on invoices that the tool has formatted slightly differently, and nobody connects the failures to the change because the reconciliation belongs to another team.

The step count was four and the failure was in the connections. Complexity lies largely in the interactions between parts, and a readiness assessment that counts steps will miss the risk that matters.

> **Definition — Workflow complexity:** the number, variety and interaction of the steps, actors, decisions, information flows, dependencies, feedback loops and exceptions that determine how hard a workflow is to understand, predict, change and control.

> **Definition — AI readiness (complexity dimension):** the degree to which a workflow's structure, information and decision demands are compatible with the reliable introduction of an AI capability, including the capacity to detect and recover from its errors.

**Why it matters**

- Complexity determines whether an AI tool's local success will survive contact with the rest of the workflow.
- Different kinds of complexity call for different AI roles: automation, assistance, drafting, or no AI at all.
- Complexity that is invisible in documentation, such as tacit rules and informal loops, is the most frequent source of unexpected failure.
- A structured complexity profile lets an organisation compare workflows on the same terms and explain its choices.

---

## Complexity Is More Than Size

Herbert Simon's essay "The Architecture of Complexity" (1962) argued that many complex systems are hierarchies of subsystems whose internal interactions are stronger than their interactions with one another. The property he called near-decomposability explains why such systems can be understood and changed in parts, and why a part can fail in ways that its own tests do not reveal when its neighbours change.

Simon's point translates directly to workflows. Two workflows with the same number of steps can differ enormously in complexity.

- **Serial workflow** — each step hands cleanly to the next; a change in one step affects the next only through its output.
- **Dense workflow** — many steps share information, depend on each other's timing, and feed back into earlier steps; a change ripples in several directions.

> **Key point:** complexity lives in the **connections** as much as in the **components**. A readiness assessment that counts only components will systematically under-rate dense workflows.

### Kinds of complexity

Five kinds of complexity are worth distinguishing, because each implies a different AI response.

- **Structural complexity** — the number of steps, branches, actors, systems and handoffs.
- **Informational complexity** — the number of information sources, copies and re-keyings, and the quality and consistency of the data.
- **Decisional complexity** — the number of decisions, the degree of discretion involved, and whether the criteria are written down or held in people's heads.
- **Temporal complexity** — deadlines, batch schedules, delayed feedback and sequences that must happen in a particular order.
- **Environmental complexity** — variation in inputs from customers, suppliers or regulators, and the frequency with which rules change.

**Table 1.** Complexity dimensions, typical measures and implications for AI

| Dimension | Example measure | Typical AI implication if high |
|---|---|---|
| Structural | Handoffs per step; number of systems touched | Errors propagate across handoffs; integration effort rises |
| Informational | Re-keying events per case; share of fields with inconsistent values | Model inputs are unreliable; output quality depends on upstream data |
| Decisional | Share of decisions with unwritten criteria | Automation is unsafe; assistance with human sign-off is safer |
| Temporal | Share of steps tied to batch windows or deadlines | Timing failures appear late, often outside the pilot's view |
| Environmental | Rate of rule or input change per quarter | Models go stale; monitoring and re-validation become recurring costs |

---

## Measuring Structure

Structural measures can be computed from the evidence used to document a workflow. They are simple, and they become informative when combined.

- **Handoff density** — handoffs ÷ steps. A value near zero indicates a workflow carried by one person; a high value indicates many transfers, each a possible point of loss.
- **Loop share** — cases that return to an earlier step at least once ÷ all cases. Loops are where rework accumulates and where feedback can be unstable.
- **Branch count** — the number of distinct decision outcomes that lead to different paths.
- **System count per case** — the number of systems a typical case touches. Each system boundary is a place where data can be transformed incorrectly.
- **Variant variety** — the diversity of paths actually taken, measured with an entropy index (below).

> **Formula — Handoff density:** handoffs ÷ steps in the performed workflow.

> **Formula — Variant entropy:** H = −Σ pᵢ log₂ pᵢ, where pᵢ is the share of cases following path *i*. H is zero when every case takes the same path and grows as the variety of paths grows, measured in bits.

**Worked example (illustrative): computing a structural profile**

1. **Steps:** 14 in the performed workflow, not the 6 in the procedure.
2. **Actors:** 5 roles.
3. **Handoffs:** 9 transfers between roles in a typical case.
4. **Handoff density:** 9 ÷ 14 ≈ 0.64.
5. **Loops:** 18 of 120 sampled cases returned to an earlier step, a loop share of 15 per cent.
6. **Variant entropy:** four paths with shares of 0.50, 0.25, 0.125 and 0.125.
   - H = 0.50 × 1 + 0.25 × 2 + 0.125 × 3 + 0.125 × 3 = 1.75 bits.
7. **Reading:** the workflow has a high handoff density and a noticeable loop share, with moderate variety. The loops are the first place to examine for AI-induced instability.

> **Watch out:** entropy is a measure of variety, not of difficulty. A workflow with many equally common paths is not necessarily harder to automate than one with a few rare ones; the content of the paths matters.

### Dependency structure

A **design structure matrix** (DSM) is a square table in which each task is listed on both axes and a mark shows where one task depends on another. Donald Steward published the approach in 1981, in *IEEE Transactions on Engineering Management*, for managing the design of complex systems.

Reading a DSM reveals clusters of tightly interdependent tasks, feedback loops (marks both above and below the diagonal), and tasks on which many others depend. These are the high-leverage points where an AI change can cascade. Its strength for complexity analysis is that it makes the number and direction of feedback loops visible in one view.

**Figure 1.** A reinforcing feedback loop in a workflow, of the kind a dependency matrix can reveal.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    E["Extraction of<br/>invoice fields"]
    R["Overnight<br/>reconciliation"]
    C["Manual correction<br/>of mismatches"]
    Q["Vendor formatting<br/>quirks"]

    E ==> R
    R ==> C
    C ==> E
    Q -. "shapes the input" .-> E
    R -.-> Q

    class E key
    class R caution
    class C accent
    class Q detail
```

---

## Measuring Information and Decisions

Structure is only part of the picture. Two further dimensions decide what an AI tool can safely do.

### Information quality and fragmentation

- **Re-keying events** — the number of times a person or system transcribes data from one place to another. Each transcription is an error opportunity, and an AI tool that reads the source will see different values from those used downstream.
- **Field consistency** — the share of records where the same concept appears in different forms, such as dates in several formats or customers under several names.
- **Source authority** — whether there is a single record that everyone trusts. Where several sources disagree and the choice is made by habit, a model trained on one of them will inherit that habit invisibly.

**Worked example (illustrative): information measures for one claim record**

1. **Re-keying:** a claim's policy number is typed at intake, again at underwriting and again at payment, giving 3 re-keying events per case.
2. **Consistency:** 7 of every 100 records show a policy number that differs between the intake and payment systems (illustrative figures).
3. **Field consistency:** 100% − 7% = 93%.
4. **Reading:** an AI tool that reads the intake document would be trained or evaluated on values that match the intake system, while the payment system holds the other 7 per cent. Its errors would look like payment failures, not extraction failures.

### Decisional complexity

Decisions differ in kind, and the kind matters for AI.

- **Rule-based decisions** — criteria are explicit and fixed. AI can automate these with monitoring, provided the rules are written down.
- **Probabilistic decisions** — criteria are explicit but outcomes are uncertain. AI can score or rank, and humans check the threshold.
- **Judgement decisions** — criteria are contextual, partly tacit and open to debate. AI can draft or surface information, but the decision should remain with a person who can explain it.

**Study card — Snowden and Boone (2007), decision framework**

- **Design:** a conceptual framework for leadership decision-making, presented in an article for practitioners rather than as an experiment.
- **Framework:** five domains, ordered by the relationship between cause and effect.
  - **Simple** and **complicated** domains are ordered: cause and effect are known or can be discovered by analysis.
  - **Complex** domains are unordered: patterns are visible only in hindsight, and small experiments reveal them.
  - **Chaotic** domains have no discernible relationship between cause and effect.
  - A fifth, central state of **disorder** is the state of not knowing which domain applies.
- **Recommended responses:** sense, categorise and respond in ordered domains; probe with safe-to-fail experiments in complex domains; act first to stabilise in chaotic ones.
- **Caveat:** the framework's creator has since revised some of its terms and descriptions, and others have contested the precise boundaries. It is widely used as a heuristic rather than as a measurement tool.

> **Definition — Tacit rule:** a criterion that governs decisions in practice but is not written in any procedure, policy or system.

> **In practice:** count the share of decisions whose criteria are written down. A low share is a warning that automation will either fail silently or quietly encode whichever rule the training data happen to reflect.

**Figure 2.** Classifying a decision before deciding what AI may do with it.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    D1{"Are the criteria written down<br/>and the inputs stable?"}
    D2{"Is the outcome fixed by a rule<br/>with no discretion?"}
    R["Rule-based decision<br/>automate with monitoring"]
    P["Probabilistic decision<br/>score, with a human threshold"]
    J["Judgement or tacit decision<br/>assist; a person decides"]

    D1 == "yes" ==> D2
    D1 -- "no" --> J
    D2 == "yes" ==> R
    D2 -- "no" --> P

    class D1,D2 key
    class R good
    class P accent
    class J caution
```

---

## Relating Complexity to AI Readiness

Complexity profiles become useful when they point to a decision about AI. The mapping is not mechanical, but four patterns recur.

1. **Low structural and decisional complexity, stable inputs.** Rule-based automation of the simplest steps is the natural candidate, with monitoring and a clear fallback.
2. **High decisional complexity, moderate structure.** AI is best used for assistance: retrieving precedents, drafting options or flagging exceptions, with a person accountable for the decision.
3. **High structural density or feedback loops.** Introduce AI at the edges of the loop only after mapping its effects; a change in one step can affect the same step several cycles later.
4. **High environmental volatility or chaotic conditions.** Stabilise the workflow first. Experiments can be run, but they must be safe to fail and easy to reverse.

A profile should be read as a whole rather than one dimension at a time. A workflow with high decisional ambiguity and low structural complexity is a different proposition from one with the reverse, even when both have the same overall score. Where two dimensions are high together, the combination usually matters more than either alone.

The domain vocabulary from Snowden and Boone offers a way to name these patterns. Its application to AI is an interpretation rather than a validated method.

**Figure 3.** Matching a workflow's complexity profile to the form of AI response to consider.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    Q1{"Are rules written down<br/>and inputs stable?"}
    Q2{"Are there feedback loops<br/>or dense handoffs?"}
    Q3{"Is the decision mainly<br/>judgement?"}
    A1["Automate simplest steps<br/>with monitoring and fallback"]
    A2["Use AI for assistance;<br/>a person decides"]
    A3["Map effects around the loop;<br/>pilot at the edges"]
    A4["Stabilise first;<br/>run safe-to-fail probes"]

    Q1 == "yes" ==> Q2
    Q1 -- "no" --> Q3
    Q2 -- "no" --> A1
    Q2 == "yes" ==> A3
    Q3 == "yes" ==> A2
    Q3 -- "no" --> A4

    class Q1,Q2,Q3 key
    class A1 good
    class A2 accent
    class A3 detail
    class A4 caution
```

---

## Interaction Effects and Cascade Risk

The most important property of a complex workflow is what happens when one part changes. Engineers and safety researchers have long studied tightly coupled systems, in which a failure in one part spreads quickly and in unexpected directions, and loosely coupled systems, in which parts can be changed and buffered independently. Charles Perrow's book *Normal Accidents* (1984) analyses accidents in tightly coupled, interactive systems and is a well-known example of this line of work.

The workflow concept is the same: coupling is determined by the number of direct dependencies, the presence of feedback, and the absence of buffers such as queues, reserves or manual checks.

Four questions help assess cascade risk before an AI tool is introduced.

- **Which outputs of this step are inputs to more than one downstream step?** Shared outputs carry errors to several places at once.
- **Are there buffers?** Queues, reserves and independent checks absorb small changes; their absence means changes propagate.
- **Does any output return as an input?** Feedback loops amplify change, sometimes slowly enough to escape the pilot's evaluation period.
- **Who owns the downstream step?** A failure that surfaces in another team's process is often not detected by the team that introduced the change.

**Figure 4.** A cascade check to complete before a changed step is piloted.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S["Changed step"]
    Q1{"Do other steps use<br/>its outputs?"}
    Q2{"Is there a buffer or<br/>independent check?"}
    Q3{"Does any output return<br/>as an input?"}
    A["Map downstream owners<br/>and include them in guardrails"]
    B["Add a check at the<br/>boundary between steps"]
    L["Monitor beyond the<br/>pilot period"]
    G["Pilot scope and guardrails set"]

    S ==> Q1
    Q1 -- "yes" --> A
    Q1 -- "no" --> Q2
    A ==> Q2
    Q2 -- "no" --> B
    Q2 == "yes" ==> Q3
    B ==> Q3
    Q3 -- "yes" --> L
    Q3 -- "no" --> G
    L ==> G

    class S core
    class Q1,Q2,Q3 key
    class A detail
    class B,L accent
    class G good
```

> **Watch out:** a pilot measured only within the step it changes will report its own success accurately and the workflow's failure not at all. Evaluate the downstream steps that depend on the changed one.

**Figure 5.** Workflows placed by structural complexity and decisional ambiguity. Schematic positions for illustration only, not measured from real workflows.

![Figure 3. Workflows placed by structural complexity and decisional ambiguity](fig-A11-complexity-map.svg)

---

## Scoring and Its Limits

A complexity profile can be turned into a score, and a score can be used to rank workflows for AI readiness. This is useful and dangerous in equal measure.

- **Weights are judgements.** Deciding that decisional ambiguity counts twice as much as handoff density is a choice that should be stated and tested. Sensitivity analysis shows whether the ranking changes when the weights change.
- **Thresholds are conventions.** A cut-off of "high" is a policy decision, not a discovery. Report the thresholds and why they were chosen.
- **Scores invite targets.** A readiness score used as a target can be improved by changing the measurement rather than the workflow. The distortion described for performance metrics applies here too.
- **Simplifying before automating has costs.** Standardising a workflow to make it easier for AI can remove the flexibility that makes it resilient, and can remove the judgement that customers rely on. The complexity that looks like waste may be buffering.

> **Key point:** a complexity score is a structured argument for a decision, not a verdict. Its value lies in the components it makes visible.

---

## Case Study (Illustrative): Invoice Approval and a Cascade Failure

- **Situation:** a mid-sized services firm wanted to introduce AI extraction of invoice fields to speed approval. The workflow appeared to have four steps and one approver.
- **Problem:** the first pilot reduced extraction time sharply and was declared a success. Two weeks later, the overnight reconciliation began to fail for a growing share of invoices.
- **Diagnosis:**
  1. A structural profile (illustrative figures) showed 11 steps in practice, 6 handoffs per case and a loop share of about 12 per cent.
  2. A dependency matrix showed that the reconciliation step depended on the extraction output, and that its manual corrections fed back into the extraction step's inputs through a shared vendor file.
  3. The tool had been trained on invoices in one format. A vendor that had changed its templates produced output that was accurate but formatted differently, and the reconciliation matched it inconsistently.
  4. The pilot had measured extraction accuracy and time, not reconciliation failures, because reconciliation belonged to another team.
- **Actions:**
  1. Map the downstream steps and their owners before any further pilot.
  2. Add a shared format check at the boundary between extraction and reconciliation.
  3. Run the next pilot on a single vendor, with reconciliation failures as a guardrail.
  4. Give the reconciliation team a log of tool outputs that they can inspect.
- **Result:** the second pilot was smaller and slower to start, and it caught format drift within a day in testing. Reconciliation failures stayed within their earlier range.
- **Side effects and caveats:** the firm's first success was reported to its board before the cascade was understood, and the correction required a difficult conversation. The complexity profile itself was based on a small sample of 80 invoices (illustrative figures).
- **Lesson:** the readiness question was not how complex the four steps were, but how many other parts depended on the output of the one being automated.

---

## Common Errors in Complexity Analysis

- **Counting the procedure, not the performance.** The documented step count can be half the real one.
- **Ignoring the people in the loop.** Informal checks by experienced staff are often the workflow's buffer, and they vanish when automation makes them seem unnecessary.
- **False precision.** A score to two decimal places does not mean the workflow is measured to that accuracy.
- **Neglecting time.** A workflow whose failures appear after a fortnight will not show them in a same-week pilot.
- **Treating complexity as fixed.** Complexity grows as systems accumulate exceptions, and a profile must be repeated.

---

## Open Questions

- **Which complexity measures predict AI success?**
  - Plausible candidates exist, but there is little systematic evidence linking complexity profiles to outcomes across industries.
- **How should tacit rules be measured?**
  - Audits, interviews and decision logs each capture part of them, and no standard method is established.
- **Does a dense workflow always need a different AI role?**
  - Some dense workflows may tolerate careful automation at their edges; where the boundary lies is unresolved.
- **How should cascade risk be tested before deployment?**
  - Simulation, staged rollout and shadow running are all used, but comparative evidence on their effectiveness is limited.

---

## Summary

- **Workflow complexity** lies in the number, variety and interaction of steps, actors, decisions, information flows, dependencies, feedback loops and exceptions; step count alone is a weak measure.
- Simon's **near-decomposability** explains why components can be changed in parts and why connections determine cascade risk.
- Five kinds of complexity matter: **structural, informational, decisional, temporal and environmental**.
- **Handoff density**, **loop share**, **system count** and **variant entropy** give a structural profile; the entropy index is measured in bits.
- A **design structure matrix** shows dependencies and feedback loops in one view.
- **Tacit rules** are the most common hidden complexity; count the share of decisions whose criteria are written.
- Match each profile to an AI role: **automation** for rule-based steps, **assistance** for judgement, **edge-of-loop pilots** for dense workflows, and **stabilisation** before experiments in volatile ones.
- Assess **cascade risk** by examining shared outputs, buffers, feedback loops and the owners of downstream steps.
- A complexity score is a **structured argument**: its weights, thresholds and targets must be stated and tested.

---

## Self-Check

1. Define workflow complexity and explain why two workflows with the same number of steps can differ greatly in complexity.
2. Explain Simon's idea of near-decomposability and what it implies for changing a workflow in parts.
3. Distinguish structural, informational, decisional, temporal and environmental complexity, with one measure for each.
4. Compute handoff density for a workflow with 12 steps and 7 handoffs, and explain what a high value suggests.
5. Four paths have shares of 0.4, 0.3, 0.2 and 0.1. Compute the variant entropy in bits, showing your working.
6. Why is entropy a measure of variety rather than of difficulty?
7. What does a design structure matrix show that a flowchart does not?
8. Distinguish rule-based, probabilistic and judgement decisions, and state the implication of each for AI use.
9. Explain Snowden and Boone's distinction between ordered and unordered domains, and what each implies for action.
10. Describe the four cascade-risk questions and explain why each matters.
11. A pilot reports a 40 per cent reduction in step time. What downstream evidence would you require before calling it successful?
12. Why might standardising a workflow before automating it reduce its resilience?
13. Explain why the weights in a complexity score are judgements, and how sensitivity analysis helps.
14. A workflow shows a high loop share and high decisional ambiguity. Recommend an AI role and justify it.

### Answer Key

1. Workflow complexity is the number, variety and interaction of steps, actors, decisions, information flows, dependencies, feedback loops and exceptions. Two workflows with ten steps each may differ if one is a serial chain and the other has shared outputs, feedback loops and many handoffs.
2. Many complex systems are hierarchies in which interactions within subsystems are stronger than interactions between them. This means subsystems can be changed and understood in parts, but changes at the boundaries can still propagate unexpectedly.
3. Structural: number of handoffs or steps. Informational: re-keying events per case. Decisional: share of decisions with unwritten criteria. Temporal: share of steps tied to batch windows. Environmental: rate of rule or input change per quarter.
4. 7 ÷ 12 ≈ 0.58. A high value suggests many transfers between roles, each a point at which information may be lost or delayed.
5. H = 0.4 × log₂(1/0.4) + 0.3 × log₂(1/0.3) + 0.2 × log₂(1/0.2) + 0.1 × log₂(1/0.1). Values: 0.4 × 1.322 = 0.529; 0.3 × 1.737 = 0.521; 0.2 × 2.322 = 0.464; 0.1 × 3.322 = 0.332. Sum ≈ 1.85 bits.
6. Entropy rises when paths are more numerous and more evenly used. A workflow with high variety may still be simple to automate if its paths are straightforward, and one with low variety may contain a difficult judgement.
7. It shows dependencies in both directions for every pair of tasks, reveals clusters of tightly interdependent tasks, and makes feedback loops visible as marks on both sides of the diagonal.
8. Rule-based decisions have explicit fixed criteria and suit automation with monitoring. Probabilistic decisions have explicit criteria with uncertain outcomes and suit scoring with human threshold checks. Judgement decisions have contextual, partly tacit criteria and suit assistance, with a person accountable.
9. Ordered domains (simple and complicated) have cause and effect that are known or discoverable, so the response is sense, categorise and respond. Unordered domains (complex and chaotic) lack that relationship; complex domains call for probing with safe-to-fail experiments, and chaotic ones call for immediate stabilisation.
10. Shared outputs carry errors to several places. Buffers absorb change, so their absence allows propagation. Feedback loops amplify change over time, sometimes beyond the pilot's period. Downstream ownership matters because a failure in another team's step may go unnoticed by the team that made the change.
11. Evidence of the downstream steps' error rates, timing and volume over a period long enough for delayed effects, a check that the rest of the workflow was not changed at the same time, and the reconciliation or other outcomes that depend on the step.
12. Standardisation can remove the flexibility that handles exceptions and the informal checks that buffer errors. Complexity that appears to be waste may be the mechanism that absorbs variation.
13. Choosing that one factor counts twice as much as another is a value judgement about what matters. Sensitivity analysis varies the weights and shows whether the ranking of workflows changes; a stable ranking gives more confidence than a precise number.
14. The loop share suggests feedback and possible instability, and the ambiguity suggests judgement. An appropriate role is assistance with a person deciding, combined with careful monitoring at the edges of the loop, because automation of an ambiguous decision inside a loop is hard to verify.

---

## Glossary

| Term | Meaning |
|---|---|
| Cascade risk | The likelihood that a change in one step causes failures in connected steps. |
| Coupling | The strength of direct dependencies between parts of a system. |
| Decisional complexity | The number and ambiguity of decisions in a workflow. |
| Design structure matrix | A square matrix showing dependencies between tasks. |
| Feedback loop | A path by which an output returns as an input to an earlier step. |
| Handoff density | Handoffs divided by steps in a workflow. |
| Informational complexity | Fragmentation and inconsistency of the data a workflow uses. |
| Loop share | The proportion of cases that return to an earlier step. |
| Near-decomposability | A property of systems whose internal interactions are stronger than their external ones. |
| Safe-to-fail experiment | A small trial designed so that its failure is contained and reversible. |
| Structural complexity | The number of steps, branches, actors, systems and handoffs. |
| Tacit rule | A criterion that governs decisions but is not written down. |
| Temporal complexity | The degree to which timing, deadlines and sequence constrain a workflow. |
| Variant entropy | A measure, in bits, of the variety of paths taken through a workflow. |
| Workflow complexity | The number, variety and interaction of the elements that determine how hard a workflow is to manage. |
