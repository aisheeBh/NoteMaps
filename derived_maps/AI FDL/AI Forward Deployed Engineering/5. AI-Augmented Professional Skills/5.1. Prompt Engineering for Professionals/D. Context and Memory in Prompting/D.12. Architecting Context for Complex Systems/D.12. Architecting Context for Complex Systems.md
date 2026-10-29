# D.12. Architecting Context for Complex Systems

A hospital group (illustrative) builds an assistant that helps clinicians prepare referral letters. The first prototype is a single prompt: it includes the patient's record, a template and an instruction. It works on simple cases and fails on complex ones. 

The second version adds the referral guidelines, the pharmacy list, the previous letters and the local service directory, each pulled in by a different script. Now the failures are harder to explain. A letter omits a medicine change, and nobody can say whether the pharmacy list was included, whether it was current, whether it was cut to fit, or whether the instruction about medicine changes was overridden by a template that came later in the request.

The problem is no longer a prompt. It is a system that assembles context from several sources, and that system has no architecture.

> **Definition — Context architecture:** the design of how a system selects, prepares, orders, budgets, records and refreshes everything that enters the model's request, including the interfaces between the components that supply it.

**Why it matters**

- In a complex system, the context is assembled by many parts, each written by a different team, at a different time, with different assumptions about size, freshness and priority.
- Failures appear in the output, but their causes sit in assembly: a missing source, a stale value, a truncated section or a misplaced rule.
- Without an architecture, a system can work in tests and fail in production, because the production context differs from the test context in ways nobody recorded.
- Architecting context is therefore the discipline that makes selection, memory, retrieval and refresh work together as one system.

---

## The Components of a Context Pipeline

A context pipeline is a sequence of components, each with one responsibility. The following is a typical arrangement.

- **Sources** — the systems and documents that hold the material: records, policies, histories, catalogues and user input.
- **Selectors** — components that decide which material is relevant to the request, by rule, by search or by the user's choice.
- **Preparers** — components that clean, label, chunk, summarise or convert material into the form the request needs.
- **Assembler** — the component that places the prepared material into the request in a defined order, within a defined budget.
- **Model call** — the request is sent, and its output returned.
- **Recorder** — the component that stores the exact request, the sources and versions used, and the output.
- **Evaluator** — checks the output against expectations, and feeds results back to the designers.

**Figure 1.** The components of a context pipeline, from sources to recorded outputs. Schematic.

![Figure 1. The components of a context pipeline, from sources to recorded outputs](fig-D12-pipeline.svg)

> **Key point:** the assembler is the single point where all the other components meet. Most architectural failures can be traced to what reaches it, in what form, and whether anyone recorded it.

---

## Contracts Between Components

Each component should have a contract that states what it accepts, what it guarantees and what it does when it cannot comply.

- **Source contract** — the source provides records with identifiers, dates, versions and an availability guarantee, or states that it may be stale.
- **Selector contract** — the selector returns a bounded set of items, each with the reason it was selected.
- **Preparer contract** — the preparer returns material in the agreed form, and marks anything it could not convert.
- **Assembler contract** — the assembler places each item in a defined slot, applies the budget, and reports what was omitted and why.
- **Recorder contract** — the recorder keeps the exact request, not only the sources, so that the request can be reproduced.

> **Watch out:** a contract that says "returns relevant content" is not a contract. It names no bound, no reason and no failure behaviour, so each team will assume something different.

**Figure 2.** A context contract as a table of obligations, with the failure behaviour each component must declare. Schematic.

![Figure 2. A context contract as a table of obligations, with the failure behaviour each component must declare](fig-D12-contracts.svg)

---

## Budgeting Across Components

The window is shared among all components, so the architecture must allocate it.

- **Fixed slots** — each kind of material has a maximum size, so that one large source cannot crowd out the others.
- **Priority order** — when space is short, the assembler drops or shortens lower-priority material first, and records what it dropped.
- **Reserved space** — the output and the governing instructions are placed before any variable material is considered.
- **Margin** — a safety margin is kept below the limit, so that a larger-than-usual input does not cause failure.

> **In practice:** the most common budgeting error is to let the largest source fill the window. A system that sometimes truncates its policy section because the patient history was long has an architecture that places history above policy, whether or not anyone intended it.

**Figure 3.** How a fixed budget divides the window among components, with the lowest-priority material shortened first when space is short. Schematic proportions; not measured.

![Figure 3. How a fixed budget divides the window among components, with the lowest-priority material shortened first when space is short](fig-D12-budget-slots.svg)

---

## Routing and Hybrid Designs

Not every request needs the same pipeline.

- Some requests need the whole of a small, stable document; others need a few passages from a large one.
- Research has compared retrieval with long-context models. Li and colleagues (2024) found that long-context models scored higher on average when sufficiently resourced, that retrieval remained much cheaper, and proposed routing queries between the two using the model's self-reflection, which they reported as reducing computation while keeping performance comparable to the long-context approach.
- A routing component is therefore part of the architecture, and its rules must be tested as carefully as the components they select between.

> **Watch out:** a router that sends hard questions to the cheaper path will look efficient in cost reports and fail quietly in quality. Route using measured performance by question type, not on cost alone.

---

## Observability

A system that cannot show what it sent cannot be debugged.

- **Log the exact request** — the final text placed in the model's window, with its sources and their versions.
- **Log the decisions** — what each selector chose, and why; what each assembler dropped, and why.
- **Log the output** — with a link to the request that produced it.
- **Keep the logs governed** — requests may contain personal or confidential data, so retention and access must be set deliberately.

**Figure 4.** The observability loop, in which logged requests feed diagnosis, repair and regression testing. Schematic.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    RUN["Live request"]
    LOG["Logged request, sources,<br/>decisions and output"]
    DX["Diagnose: which component<br/>caused the failure?"]
    FIX["Repair the contract or<br/>the component"]
    REG["Add the case to the<br/>regression set"]
    OK["Release after the<br/>regression set passes"]

    RUN ==> LOG ==> DX ==> FIX ==> REG ==> OK
    OK -.-> RUN

    class RUN key
    class LOG core
    class DX key
    class FIX accent
    class REG accent
    class OK good
```

---

## Failure Isolation

A failure in one source should not silently corrupt the whole request.

- **Declare the behaviour when a source is unavailable.** The assembler may omit the source and say so, use a last known version and mark it as stale, or stop and report.
- **Prefer visible omission to silent omission.** A request that states "pharmacy list unavailable" is safer than one that proceeds as if the list were empty.
- **Isolate components.** A failure in a summariser should not stop a selector from returning its items, and a slow source should not block the whole request beyond a set time.

**Figure 5.** The sequence of a request when one source is unavailable, showing a visible omission rather than a silent one. Schematic.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant A as Assembler
    participant P as Pharmacy list source
    participant R as Records source
    participant M as Model
    A->>P: Request current list
    P--xA: Timeout
    A->>R: Request patient record
    R-->>A: Record with version
    A->>A: Mark pharmacy list unavailable in the request
    A->>M: Request with visible omission and record
    M-->>A: Letter that flags the missing list
    Note over A: Omission is recorded and the letter is reviewed
```

---

## Ownership and Governance

- Each component should have a named owner, responsible for its contract and its changes.
- Changes to a source or a selector can alter every request that depends on it, so they need review that considers the whole pipeline.
- Access to sources should follow the least privilege the pipeline needs; a selector that can read everything is a risk whether or not it uses everything.

Governance concerns grow with the number of sources. Untrusted content, retention and access to logs must be designed into the pipeline from the start, because each added source adds a way for material to enter the request without review.

---

## Worked Example (illustrative): Repairing the Referral Assistant

1. **Symptom:** referral letters omitted recent medicine changes in about one in ten complex cases (illustrative).
2. **Diagnosis from the logs:** in the omitted cases, the pharmacy list had timed out, and the assembler had placed the list after a long history, so the history filled the budget and the list was silently dropped.
3. **Repairs:**
   - the pharmacy source contract now requires a version and a time, and the assembler declares it unavailable when stale;
   - the assembler places governing rules and the medicine list in reserved slots before the history;
   - the history is shortened first when space is short, and the shortening is logged;
   - the letter template asks the model to list medicine changes explicitly, or to state that none were found.
4. **Regression:** the eleven cases that had failed were added to the regression set, with the logged requests.
5. **Result:** in the regression set, all eleven passed; the clinical review found no omitted changes in the next sample (illustrative sample of forty letters).

> **Watch out:** the symptom looked like a model failure. The log showed an assembly failure. Without the recorded request, the team would have changed the prompt and not the cause.

---

## Case Study (illustrative): A Context Architecture for a Claims Platform

- **Situation:** an insurer (illustrative) built a claims platform in which four teams supplied context to one assistant: policy, claims history, fraud indicators and customer communications.
- **Problem:** the assistant's decisions varied with the order of components, and fraud indicators sometimes overrode policy terms. No team could see the whole request.
- **Diagnosis:**
  - each team had its own assembly code, and the platform had no single assembler;
  - precedence between policy and indicators was implicit, depending on the order of code paths;
  - the request was not logged in full, so the teams argued from partial evidence.
- **Actions:**
  1. Introduced a single assembler with fixed slots: governing policy, then claim facts, then indicators, then history.
  2. Wrote contracts for each source, with versions, timestamps and declared failure behaviour.
  3. Recorded every final request, with sources and versions, for seven days (illustrative retention).
  4. Set a rule that indicators inform but never override policy terms, and tested it in a regression set.
- **Result:** decisions became consistent across the order of components in tests; disputes were resolved from the recorded requests.
- **Side effects and caveats:**
  - the assembler became a bottleneck for changes, and an owner group was formed;
  - the recorded requests contained personal data, and their access had to be restricted.
- **Lesson:** a complex system's context is an architecture. Where it is assembled in several places, its precedence and its failures are both hidden.

---

## Open Questions

- **How should precedence among sources be designed when they legitimately conflict?**
  - Slots and rules make precedence explicit, but the right precedence is a judgement that may differ by case.
- **How should context architectures be tested as systems rather than as parts?**
  - Regression sets help; their coverage of combinations of sources is rarely complete.
- **How will architectures change when models accept much larger inputs?**
  - Larger windows relax some budgets but not the need for contracts, precedence and records; the balance is still being explored.

---

## Summary

- **Context architecture** is the design of how a system selects, prepares, orders, budgets, records and refreshes everything in a request.
- A pipeline has **sources, selectors, preparers, an assembler, the model call, a recorder and an evaluator**; the assembler is where failures converge.
- **Contracts** state what each component accepts, guarantees and does when it cannot comply.
- **Budgets** use fixed slots, priority order, reserved space and a margin, so that no source silently crowds out the others.
- **Routing** between retrieval and long context should be tested by question type, not by cost alone; Li and colleagues (2024) report on that trade-off.
- **Observability** means logging the exact request, the decisions and the output, under deliberate governance.
- **Failure isolation** declares what happens when a source is unavailable, and prefers a visible omission to a silent one.

---

## Self-Check

1. Define context architecture and explain why it matters more as the number of sources grows.
2. Name the seven components of a context pipeline and say which one is the convergence point.
3. What makes a contract useful, and why is "returns relevant content" not a contract?
4. Describe the four budgeting mechanisms and the common error they prevent.
5. What did Li and colleagues (2024) find about retrieval and long-context models, and what does it imply for routing?
6. Why is a router that optimises only cost risky?
7. Why must the logged request, not only the sources, be recorded?
8. Describe the behaviour a system should declare when a source is unavailable.
9. Why is visible omission safer than silent omission?
10. In the referral example, what did the logs reveal that the prompt did not?
11. Why did the claims platform's decisions vary with component order?
12. A team wants a faster system and proposes removing the recorder. What would you advise?
13. Design a regression test for a pipeline with four sources.

### Answer Key

1. Context architecture is the design of selection, preparation, ordering, budgeting, recording and refresh across the request. More sources multiply the points at which assumptions about size, freshness and priority can diverge.
2. Sources, selectors, preparers, assembler, model call, recorder and evaluator. The assembler is the convergence point, where all components meet.
3. A useful contract states what is accepted, what is guaranteed, the bound on size, the reason for selection and the failure behaviour. "Returns relevant content" names none of these, so teams will assume different things.
4. Fixed slots, priority order, reserved space and a margin. They prevent a large source from crowding out others, and prevent the output and governing rules from being squeezed out by variable material.
5. With sufficient resources, long-context models scored higher on average, while retrieval was much cheaper; the authors proposed routing queries between them. This implies routing should be designed and tested against quality, not only cost.
6. Cost-only routing can send hard questions to the cheaper path, lowering quality without any visible alarm in cost reports.
7. Sources alone do not show what was placed in the window, in what order, or what was dropped. Reproducing a failure requires the exact request.
8. The system should declare whether it omits the source with a statement, uses a last known version marked as stale, or stops and reports.
9. A visible omission informs the model and the reviewer that information is missing. A silent omission produces an answer that looks complete while lacking a source.
10. The logs showed that the pharmacy list had timed out and was dropped after the history filled the budget. The prompt had not changed, so the cause was assembly, not wording.
11. Each team assembled its own context, and precedence depended implicitly on the order of code paths. Without a single assembler with fixed slots, the order changed outcomes.
12. Advise keeping the recorder, because without it failures cannot be reproduced or audited. If speed is the concern, reduce the cost of recording, for example by storing references to versioned sources rather than full copies, while keeping the exact request.
13. Build a set of test cases covering each source's presence, absence and stale states; combinations where two sources conflict; a case where the largest source would overflow the budget; and expected outputs or assertions about the request, such as the presence of the governing rule in its slot.

---

## Glossary

| Term | Meaning |
|---|---|
| Assembler | The component that places prepared material into a request in a defined order within a budget. |
| Context architecture | The design of how a system selects, prepares, orders, budgets, records and refreshes context. |
| Context contract | The obligations a component accepts, guarantees and declares for its failure behaviour. |
| Fixed slot | A reserved place in a request, with a maximum size, for one kind of material. |
| Observability | The ability to see what a system sent, decided and produced. |
| Recorder | The component that stores the exact request, its sources and the output. |
| Regression set | A collection of logged or constructed cases used to check that a change has not broken known behaviour. |
| Visible omission | A statement in the request that a source is missing, rather than silent absence. |
