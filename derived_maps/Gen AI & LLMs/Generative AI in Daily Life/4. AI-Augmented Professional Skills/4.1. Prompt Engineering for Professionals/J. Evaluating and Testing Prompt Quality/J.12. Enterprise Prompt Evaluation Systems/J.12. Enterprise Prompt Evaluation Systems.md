# J.12. Enterprise Prompt Evaluation Systems

A regional local-government body discovers, during an internal audit, that it has three hundred and twelve prompts in use across its departments. Nobody can say how many are in production, which model each one calls, who owns it, or when it was last tested. A provider then announces the retirement of the model version that about forty of the prompts depend on.

Some departments learn of it from the provider's notice, and others learn of it from a change in their outputs. Each team had tested its own prompts in its own way, with its own records, and none of those records could be found by the audit. The problem was not that any single prompt was badly evaluated. It was that the organisation had no system in which evaluation could be found, compared, repeated or governed.

> **Definition — Enterprise prompt evaluation system:** the arrangement of inventory, standards, shared test infrastructure, records, change control and accountability that lets an organisation evaluate its prompts consistently, prove what it has evaluated and act when evaluation shows a problem.

**Why it matters**

- **Scale turns private practice into shared risk.** A prompt written for one team's use can be copied into another team's workflow, where its errors have different costs.
- **Accountability needs records.** When an output causes harm, the organisation must show which prompt, model and version produced it and what testing preceded its use.
- **Changes arrive from outside.** Model providers update and retire models, and the organisation may learn of a change only from its effects.
- **Consistency is a governance property.** Without shared standards, equally risky prompts are evaluated to very different levels.

---

## Components of the System

A workable system has seven components. They can be built in stages, but each is needed for the system to answer the questions that accountability requires.

- **Inventory (registry).** A list of every prompt in use or under development, with its owner, purpose, model and version, data class, risk tier and status.
- **Risk tiers and standards.** A small number of tiers, each with a stated minimum evaluation. Tiers allow proportionate effort; standards make the minimum visible.
- **Shared test infrastructure.** A common place to hold test sets, run prompts against them, store outputs and apply checks, so that results from different teams can be compared.
- **Test-set governance.** Rules for what data may enter a test set, who may access it, how long it is kept and how personal data is removed or replaced.
- **Records and audit trail.** Every evaluation and every production output can be traced to a prompt version, model, settings and date.
- **Change control.** A defined process for changes to prompts, to models and to the settings and tools around them.
- **Feedback and incident route.** A way for users and reviewers to report failures, which are then routed to the owner, recorded and fed back into the test set.

> **Key point:** the registry is the foundation. An organisation cannot evaluate prompts it does not know it has, and an audit cannot follow an output back to a version that was never recorded.

**Figure 1.** The components of an enterprise evaluation system and how they connect.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    REG["Inventory: every prompt,<br/>owner, model and version"]
    TIER["Risk tier assigned"]
    STD["Minimum evaluation<br/>for the tier"]
    TEST["Shared test infrastructure<br/>and governed test sets"]
    REC["Records: evaluations and<br/>production outputs traced"]
    CHG["Change control for prompts,<br/>models and settings"]
    FB["Feedback and incident route"]
    GOV["Accountable owners<br/>and governance forum"]

    REG ==> TIER ==> STD ==> TEST
    TEST ==> REC
    CHG ==> TEST
    REC ==> GOV
    FB ==> GOV
    GOV -.-> REG
    FB -.-> TEST

    class REG core
    class TIER key
    class STD accent
    class TEST key
    class REC detail
    class CHG caution
    class FB detail
    class GOV good
```

---

## Risk Tiers

Proportionality is the practical principle. Not every prompt needs the same evaluation, and a single high standard applied to everything becomes too costly to follow. A tier is assigned from the consequences of a failure and the ease with which failures would be detected.

**Figure 2.** Three risk tiers, with the kind of use they cover and the minimum evaluation each requires (illustrative tiers).

![Figure 2. Three risk tiers, with the kind of use they cover and the minimum evaluation each requires (illustrative tiers)](fig-J12-risk-tiers.svg)

- **Tier A** covers internal drafting that a person reads before use, where a failure is inexpensive and visible. The minimum is a registry entry, a few checked outputs and a note.
- **Tier B** covers internal decision support, where outputs shape a decision but a person decides. The minimum is a maintained test set, criteria, repeated runs and a named reviewer.
- **Tier C** covers customer-facing outputs and decisions about people. The minimum adds gates, sampled review in use, red-teaming for the relevant harms, documentation and formal sign-off.

> **Watch out:** tiering by the team that owns a prompt, rather than by its use, lets a prompt slip into a low tier as it spreads. Tier by use, and re-tier when the use changes.

---

## Standards and Frameworks

Organisations need a common vocabulary and a reference against which to judge their systems. Three published documents are commonly used, and they serve different purposes.

- **NIST AI Risk Management Framework 1.0** was released in January 2023. It is organised around four functions: Govern, Map, Measure and Manage. It is a voluntary framework for managing AI risk across its lifecycle.
- **NIST AI 600-1, the Generative AI Profile,** published in July 2024, is a companion to the framework. It identifies risks specific to or made worse by generative AI and suggests actions for managing them, and it recommends red-teaming among those actions.
- **ISO/IEC 42001:2023**, published on 18 December 2023, specifies requirements for an AI management system: setting it up, running it, maintaining it and improving it. It is voluntary, and organisations may seek certification of their system.

**Study card — Mitchell and colleagues (2019), "Model Cards for Model Reporting" (FAT* 2019)**

- **Design:** the authors proposed short documents that accompany a trained model, reporting its benchmarked performance across relevant groups, its intended uses and its evaluation procedures, and gave example cards.
- **Finding:** the authors argued that such documents make a model's evaluation and limits visible to people who did not build it.
- **Significance:** a model card is a template for the documentation an enterprise evaluation system should hold for each model and, by extension, for each prompt in production.
- **Caveat:** the paper concerned model documentation for machine-learning systems of the time. Its template must be adapted to prompts and to the services that wrap a model.

**Figure 3.** How the four functions of the NIST framework map onto the components of an evaluation system (illustrative mapping).

![Figure 3. How the four functions of the NIST framework map onto the components of an evaluation system (illustrative mapping)](fig-J12-framework-mapping.svg)

> **Key point:** frameworks describe what an organisation must be able to show. They do not prescribe the tools or the test sets, which must be built to fit the organisation's uses.

---

## Model and Provider Change

Changes outside the organisation's control are among the most damaging events for a prompt estate. A provider may update a model, change the settings it applies by default or retire a version, and the prompts that depend on it may behave differently with no edit at all.

- **Know your dependencies.** The registry must record the model and version each prompt uses, so that a retirement notice can be matched to the prompts it affects.
- **Use the same test set.** When a change arrives, the governed test set is re-run on the affected prompts, and the results are compared with the recorded baseline.
- **Stage the change.** Affected prompts move to the new model in stages, starting with lower tiers, with monitoring at each stage.
- **Keep a way back.** Where the previous version remains available, the organisation keeps the ability to roll back until the new version is confirmed. Where it is not, the team must know this in advance.

**Figure 4.** A change process for an affected prompt after a provider notice.

![Figure 4. A change process for an affected prompt after a provider notice](fig-J12-change-process.svg)

> **Watch out:** a provider's notice does not state the effect on a given prompt. Only the organisation's own test results can show whether a prompt still meets its criteria.

---

## Records and Audit

An audit asks a few simple questions. Which prompt produced this output? Which model and settings were used? What testing had been done before it was released? Who approved it? What happened when it failed? An evaluation system answers these questions from records that were made when the work was done, not reconstructed afterwards.

**Figure 5.** The records created when a prompt produces an output used in production (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant User as Staff member or system
    participant Reg as Registry
    participant Svc as Prompt service
    participant Log as Output log
    participant Rev as Sampled review
    User->>Svc: Request
    Svc->>Reg: Look up prompt version, owner and tier
    Reg-->>Svc: Version, model and settings
    Svc->>Log: Record request, version, model, settings and time
    Svc-->>User: Output
    Svc->>Log: Record output and any user feedback
    Log->>Rev: Sample by tier and category
    Rev-->>Log: Verdict, reviewer and date
```

- **Traceability.** Every output carries the identifier of the prompt version and model that produced it.
- **Retention.** Records are kept for the period the organisation's obligations require, with data protection rules applied to any personal content in the logs.
- **Sign-off.** Each release of a Tier B or Tier C prompt records who approved it and on what evidence.

> **Watch out:** logs that contain personal data are themselves personal data. Retention, access and minimisation rules for logs should be set as deliberately as those for the prompts.

---

## Operating Model

Someone must own the system. Organisations commonly choose between a central team that runs the shared infrastructure and standards, with prompt owners in each department who are accountable for their prompts, and a federated model in which each department runs its own evaluation to a common standard. Both can work. The first gives consistency at the cost of central capacity; the second gives speed at the cost of drift in practice.

- **Central responsibilities** include the standards, the shared infrastructure, the registry and the governance forum.
- **Departmental responsibilities** include the registry entries for their prompts, their test sets, their evaluations and their responses to incidents.
- **Governance** brings the owners together to decide on tiers, on exceptions and on retirements, and records each decision.

> **In practice:** a governance forum that reviews a short dashboard of tier changes, open incidents and overdue evaluations each month keeps the system alive. A forum that never sees the evidence becomes a formality.

---

## Tools and Build Decisions

The organisation must decide what to build and what to buy. Open-source and commercial tools already exist for parts of the system. The promptfoo project describes itself as a command-line tool and library for evaluating and red-teaming language model applications, and Microsoft's PyRIT is an open-source framework for finding risks in generative AI systems. Neither replaces the registry, the governance or the standards, which are organisational decisions.

- **Choose tools for the workflow they serve,** not for their breadth of features.
- **Keep test sets and records in formats the organisation controls,** so that a change of tool does not lose the evidence.
- **Plan for exit.** A tool that cannot export its results is a risk to the audit trail.

---

## Case Study (illustrative): A Council Builds an Evaluation System

- **Situation:** Eastmarsh Council (illustrative), a local-government body, discovers during an internal audit that it has 312 prompts across its departments, many created by staff for personal productivity and later shared.
- **Problem:** the audit could not establish which prompts were in production, which model each one used, or whether any had been tested. A provider's notice about a retired model version affected about forty of them.
- **Actions:**
  1. A registry was built from a survey of departments, with a required entry for each prompt. Within two months, 212 prompts were in use in some form; the rest were retired or merged.
  2. Three tiers were defined by use. Tier C covered services that residents used directly and any prompt that informed a decision about a person. Tier C prompts numbered 19.
  3. A governed shared test set was built for each Tier C prompt, with personal data removed and access restricted to named staff.
  4. The affected prompts moved to the replacement model in stages, beginning with Tier A, with the Tier C prompts re-tested before their move.
  5. A monthly governance forum reviewed the registry, the open incidents and the evaluations due.
- **Result (illustrative):** the registry allowed the council to answer the audit's questions within a day for any prompt in use. The model change was completed without a service failure, and two Tier C prompts were held back until their regression runs were complete.
- **Side effects / caveats:** building the registry took staff time across departments, and some staff resisted being registered. The governance forum needed a clear remit to prevent it becoming a reporting exercise.
- **Lesson:** the value of the system lay in being able to find, test and trace prompts. The model change was a test of that capability, not of any particular tool.

---

## Open Questions

- **How should organisations price evaluation effort against risk across a large estate?**
  - Tiering helps, but the cost of evaluation and the cost of failure are hard to estimate for many uses.
- **How can an organisation evaluate prompts when provider models change without notice?**
  - Regular re-running of test sets detects change, but the frequency needed for each tier is not settled.
- **How will certification schemes for AI management systems shape practice?**
  - Standards such as ISO/IEC 42001 are new, and their effect on prompt evaluation in practice is not yet established.

---

## Summary

- An **enterprise prompt evaluation system** combines an inventory, risk tiers and standards, shared test infrastructure, governed test sets, records, change control and a feedback route.
- The **registry** is the foundation: an organisation cannot evaluate or trace prompts it does not know it has.
- **Risk tiers** assign proportionate evaluation by use, and they must be revisited when use changes.
- The **NIST AI Risk Management Framework** (January 2023) and its **Generative AI Profile** (July 2024) describe what an organisation must be able to show; **ISO/IEC 42001:2023** specifies an AI management system.
- Model cards, proposed by Mitchell and colleagues in 2019, are a template for documenting evaluation of a model and its uses.
- Provider changes need dependency records, re-runs of governed test sets, staged release and a route back.
- **Records and audit trails** trace each output to its prompt version, model and settings, and they must be governed as personal data where they contain it.
- A **governance forum** that reviews real evidence each cycle keeps the system working; one that receives only summaries becomes a formality.

---

## Self-Check

1. Define an enterprise prompt evaluation system and name its seven components.
2. Why is the registry described as the foundation of the system?
3. Explain why tiering should be by use, not by the owning team.
4. Describe what each of the three risk tiers requires, in general terms.
5. What are the four functions of the NIST AI Risk Management Framework?
6. What is the NIST Generative AI Profile, and how does it relate to the framework?
7. What does ISO/IEC 42001:2023 specify, and is certification required?
8. How would a model card be adapted for a prompt in production?
9. A provider announces the retirement of a model version. Describe the steps the organisation should take, in order.
10. Name four questions an audit asks, and the records that answer each.
11. Compare the central and federated operating models, and state the main risk of each.
12. Why do logs of prompt outputs require governance as personal data, where they contain it?

### Answer Key

1. It is an arrangement of inventory, standards, shared test infrastructure, records, change control and accountability that lets an organisation evaluate prompts consistently, prove its evaluation and act on problems. The seven components are the inventory, risk tiers and standards, shared test infrastructure, test-set governance, records and audit trail, change control, and the feedback and incident route.
2. The organisation cannot evaluate, govern or trace prompts it does not know it has. Every other component depends on the registry holding each prompt's owner, model, version and tier.
3. The consequences of a failure depend on how a prompt is used, not on who wrote it. A prompt built for internal drafting can be copied into a customer-facing service, and tiering by owner would leave it in a low tier.
4. Tier A requires a registry entry, a few checked outputs and a note. Tier B requires a maintained test set, criteria, repeated runs and a named reviewer. Tier C requires gates, sampled review in use, red-teaming for relevant harms, documentation and formal sign-off.
5. Govern, Map, Measure and Manage.
6. It is a companion to the NIST AI Risk Management Framework, published in July 2024, that identifies risks specific to or made worse by generative AI and suggests actions for managing them, including red-teaming.
7. It specifies requirements for an AI management system: establishing, implementing, maintaining and improving it. Certification is optional; the standard is voluntary, and organisations may seek certification.
8. The card would record the prompt's purpose, the model and version it uses, its evaluation on the governed test set, its known limits and failure categories, its owner and the date of last review.
9. First, use the registry to identify affected prompts and their tiers. Second, re-run the governed test sets on the replacement model. Third, compare the results with the recorded baseline. Fourth, move affected prompts in stages, starting with lower tiers, while monitoring. Fifth, keep a route back until the new version is confirmed.
10. Which prompt produced an output: the registry and the output log. Which model and settings: the output log. What testing preceded release: the evaluation records. Who approved it: the sign-off record. What happened when it failed: the incident record.
11. A central model gives consistency and clear standards but needs central capacity and can become a bottleneck. A federated model gives speed and local ownership but may drift in how standards are applied. The risk of the first is slow response; the risk of the second is inconsistency.
12. Logs containing personal data are personal data, so the organisation must apply retention, access and minimisation rules to them as it does to other personal records.

---

## Glossary

| Term | Meaning |
|---|---|
| Audit trail | Records that trace each output to the prompt version, model, settings and date that produced it. |
| Change control | A defined process for changes to prompts, models, settings and surrounding tools. |
| Enterprise prompt evaluation system | The organisational arrangement that lets prompts be evaluated, recorded, governed and traced. |
| Federated operating model | An arrangement in which departments evaluate their prompts to a common standard. |
| Governed test set | A test set with rules for its contents, access, retention and handling of personal data. |
| Inventory (registry) | A list of every prompt in use or development, with owner, model, version, data class and tier. |
| ISO/IEC 42001 | A standard, published in 2023, specifying requirements for an AI management system. |
| Model card | A short document reporting a model's evaluation, intended uses and limits. |
| NIST AI RMF | The NIST AI Risk Management Framework, released in January 2023, organised around Govern, Map, Measure and Manage. |
| Risk tier | A category of use that sets the minimum evaluation a prompt must receive. |
