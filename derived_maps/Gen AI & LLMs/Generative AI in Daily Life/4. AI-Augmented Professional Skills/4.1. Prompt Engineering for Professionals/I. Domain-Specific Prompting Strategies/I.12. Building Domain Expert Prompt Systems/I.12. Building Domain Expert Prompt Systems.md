# I.12. Building Domain Expert Prompt Systems

A structural engineering firm wants a tool that turns a planning-condition letter into a checklist of evidence the design team must provide before construction. One prompt can produce a plausible checklist. It cannot know which conditions the local authority treats as trivial, which phrases signal a hard requirement, or when a checklist should go to a senior engineer. Those judgements belong to domain experts. A domain expert prompt system writes them down, tests them and keeps them working as the domain changes.

> **Definition — Domain expert prompt system:** a set of prompts, source material, tool connections, checks and evaluation criteria, built around the decision rules of one professional domain, that produces domain outputs in a stated form, is tested against cases that experts have judged, and is versioned and owned so that changes are deliberate.

**Why it matters**

- A single well-written prompt is fragile. It depends on the author's knowledge of the domain, and it fails silently when the domain's rules, sources or practices change.
- Domain expertise is largely tacit. Experts apply rules they could not list unprompted, so a system built from a quick description will miss the cases that matter most.
- Repeated use across a team turns a prompt into an operational asset. An asset of this kind needs design, testing and change control, not only good wording.
- The most consequential errors in professional domains are often rare and specific. A system that is accurate on typical cases can still fail on the awkward ones, which is where experts earn their fees.

---

## What a System Is, and What a Prompt Is Not

### Components of a domain system

A domain system is more than an instruction. It typically contains the following parts, each of which can be tested on its own.

- **Decision rules** — the expert's logic for classifying, prioritising or judging a case, written as conditions and actions.
- **Source corpus** — the governing documents for the domain, held in a version-controlled store with dates and owners.
- **Task modules** — separate prompts for separate jobs, such as extraction, classification, drafting and checking, each with its own input and output form.
- **Retrieval and tools** — mechanisms that bring the right passage or data to the model, and that carry out calculations or lookups the model should not perform from memory.
- **Checks** — tests applied to the output, some automatic and some requiring a person, which decide whether the output may be used.
- **Evaluation set** — cases judged by experts, kept fixed so that versions can be compared.
- **Ownership and change record** — who decides on changes, why each was made and what it did to the evaluation results.

> **Key point:** the prompt is the smallest part of the system. Most of the professional value lies in the rules, the sources, the checks and the evaluation set, all of which an expert must help create.

### The spectrum of approaches

Domain systems can be built at different levels of commitment. The choice is a design decision, not a question of sophistication.

**Figure 1.** Options for putting domain expertise into a model-based system, from least to most committed (schematic).

![Figure 1. Options for putting domain expertise into a model-based system, from least to most committed (schematic)](fig-I12-options-spectrum.svg)

- **A general model with a plain prompt** — quick to try, and dependent on the model's general knowledge of the domain.
- **A prompt with a domain brief** — adds the decision rules and vocabulary of the domain, written by experts.
- **Retrieval over an expert corpus** — the model answers from governing documents supplied for each request.
- **A programmatic pipeline** — the steps are specified as modules whose instructions can be tuned against a metric. This is discussed below.
- **Domain-specific model training** — a model is trained on domain material from the start or further trained on it. This is a large undertaking with its own evaluation burden, and it does not remove the need for decision rules and checks.

Stopping at the lower levels is often sensible. Moving up should be justified by a tested gap in performance that the lower level cannot close.

---

## Eliciting Expertise

### Why experts cannot simply describe their work

- Experts recognise patterns faster than they can state the rules behind them. Asked how they decide, they produce a tidy summary that omits the exceptions they handle without thinking.
- Elicitation therefore works best from cases. The expert is shown real examples, asked what they would do, and asked why, with alternatives considered.
- Disagreements between experts are informative. They mark the places where the domain's rules are contested, and a system should record which position it takes and why.

### Structured elicitation

- **Start from decisions** — list the decisions the system will support, such as "does this condition need a survey before work starts?"
- **Collect cases** — gather a set of past cases with their outcomes and the reasoning that led to each.
- **Surface the exceptions** — ask what would make the usual answer wrong, and what signals the expert watches for.
- **Write the rules as tests** — turn each rule into a condition that can be checked against a case. A rule that cannot be tested cannot be evaluated.
- **Have a second expert review** — a rule that only one person would accept is a preference, not a rule of the domain.

> **Definition — Tacit knowledge in a domain:** professional knowledge that practitioners apply reliably but cannot fully state, acquired through experience of cases.

### Turning rules into prompt parts

- A decision rule can appear in the instruction, in a worked example, or in a check. Rules that are often applied should appear in the instruction. Rules that are rarely needed are better kept in an example or in a check that flags their application.
- Vocabulary matters. Experts use terms with precise meanings, and the system should define each term in the sense the domain uses it, not in the general sense.

---

## Building the Source Layer

### A corpus with versions and owners

- The governing documents for the domain should be stored with their version, effective date, issuing body and owner. Retrieval should draw only from current versions, and retired versions should be removed from the source rather than merely ranked lower.
- Where documents conflict, the system needs a precedence rule written by the domain's experts, not one inferred by the model.

### Mapping the corpus to decisions

- For each decision the system supports, record which documents govern it, which passages are decisive, and which passages are context. This mapping is itself an expert artefact, and it allows the evaluation to ask whether the right passage was used.
- A system that retrieves text well but cites the wrong passage has failed in a way that is hard to see. The mapping makes that failure testable.

> **Watch out:** a corpus assembled from whatever documents are easy to collect will carry the institutional habits of its sources, including out-of-date guidance. Expert review of the corpus is a design step, not a clean-up task.

---

## Modules, Retrieval and Tools

### Separate jobs, separate prompts

- A system that asks one prompt to extract the facts, judge them and write the report is hard to test. Each failure is entangled with the others.
- Separate modules for extraction, classification, judgement support and drafting allow each to be evaluated against its own expected output. They also allow a human check to be placed where it matters most.

### Use tools for what the model should not do from memory

- Calculations, date arithmetic, lookups of current rates or registers, and conversions belong in tools. The model can choose which tool to call and explain the result, but the result should come from the tool.
- The system should record the tool call and its result alongside the model's output, so that a reviewer can see what was relied on.

### Retrieval as a design decision

- Retrieval brings passages into the context for each request. Its design includes what counts as a relevant passage, how many are supplied, and whether the model is told which passages are authoritative.
- The retrieval step should be evaluated on its own: were the decisive passages retrieved? An answer built on the wrong passage will not be rescued by better wording.

---

## Programmatic Optimisation of Prompts

Some prompts in a domain system can be tuned automatically against a metric, rather than edited by hand. This is worth understanding, because it changes who must make the key judgements.

**Study card — Khattab and colleagues, "DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines" (arXiv, 2023)**

- **Design:** the authors proposed a programming model in which a language model pipeline is written as modules whose inputs and outputs are declared, rather than as hand-written prompt strings. A compiler then tunes the instructions and demonstrations of the modules against a metric, using a small training set.
- **Finding:** the authors reported that, on the tasks they tested, compiled pipelines outperformed standard few-shot prompting.
- **Significance:** prompt design can be treated as an optimisation problem with a measurable target. Its usefulness depends on the metric and the training examples.
- **Caveat:** a compiler optimises what it is told to optimise. If the metric does not capture what the experts care about, the system will improve on the wrong thing, and its gains will not transfer when the metric is wrong.

> **Key point:** automatic optimisation moves the expert's work from writing the prompt to writing the metric and the examples. The metric is the domain's judgement of quality, and it must be written with the same care as the rules.

### When to optimise and when to write by hand

**Figure 2.** A decision path for choosing between hand-written and optimised prompt modules.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    Q1{"Is there a metric that experts<br/>accept as measuring quality?"}
    Q2{"Are there labelled cases<br/>judged by experts?"}
    Q3{"Is the task stable enough<br/>to tune without constant change?"}
    OPT["Optimise the module<br/>against the expert metric"]
    HAND["Write the module by hand<br/>and test it on the cases"]
    FIX["Expert writes the metric<br/>and collects cases first"]
    CHK["Check the optimised module<br/>on cases held back from tuning"]
    REL["Release with version<br/>and evaluation record"]

    Q1 -- "yes" --> Q2
    Q1 -- "no" --> FIX
    FIX ==> Q2
    Q2 -- "yes" --> Q3
    Q2 -- "no" --> HAND
    Q3 -- "yes" --> OPT
    Q3 -- "no" --> HAND
    OPT ==> CHK ==> REL
    HAND ==> REL

    class Q1,Q2,Q3 key
    class OPT accent
    class HAND detail
    class FIX caution
    class CHK key
    class REL good
```

> **Watch out:** tuning and testing on the same cases hides overfitting. Keep a set of expert-judged cases untouched during tuning, and report results only on those.

---

## Architecture of a System

A working domain system has layers, each with its own owner and its own tests. The layers allow a failure to be traced to the place where it arose.

**Figure 3.** Layers of a domain expert prompt system, each with an owner and a test (schematic).

![Figure 3. Layers of a domain expert prompt system, each with an owner and a test (schematic)](fig-I12-system-layers.svg)

- **Rules layer** — owned by senior domain experts; tested against expert-judged cases.
- **Source layer** — owned by the document's issuing function; tested for currency and completeness.
- **Retrieval layer** — owned by the builder; tested for whether decisive passages are found.
- **Module layer** — owned by the builder with an expert; tested module by module.
- **Tool layer** — owned by whoever maintains the calculation or data source; tested against known results.
- **Check layer** — owned by the expert reviewers; tested for whether it catches the failures it is meant to catch.

### Review in the flow of work

**Figure 4.** One request through a domain system, showing the checks and the route to an expert (illustrative exchange).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','actorBkg':'#FFFFFF','actorBorder':'#222222','actorTextColor':'#111111','signalColor':'#333333','signalTextColor':'#111111','noteBkgColor':'#F2F2F2','noteBorderColor':'#555555','noteTextColor':'#111111'}}}%%
sequenceDiagram
    participant U as Domain user
    participant S as System
    participant R as Retrieval and tools
    participant C as Automatic checks
    participant X as Expert reviewer
    U->>S: Submits a letter and the site details
    S->>R: Retrieves governing passages and calls calculation tool
    R-->>S: Passages with versions and computed values
    S->>S: Drafts checklist from the decision rules
    S->>C: Tests that each item cites a current passage
    C-->>S: One item cites a superseded version
    S->>X: Routes the case with the failed item and the passages
    X-->>U: Corrects the item and approves the checklist


    Note over S,C: Failed automatic checks never reach the user unreviewed
```

---

## Evaluation of a Domain System

### Expert-judged cases

- The evaluation set is the domain's judgement made explicit. Each case has a description, the expert's decision and the reasoning, and it includes common cases, rare cases and cases where experts disagree.
- The set must be kept stable across versions so that changes can be compared. New cases should be added on a schedule, and each addition should be reviewed.

### What to measure

- **Decision accuracy** — the proportion of cases where the system's decision matches the expert's, reported by category.
- **Citation correctness** — whether each claim cites a current, decisive passage.
- **Miss rate on rare cases** — the failure that most matters and is most often hidden by averages.
- **Escalation accuracy** — whether cases that should go to an expert were routed, and whether routine cases were not overloaded with review.
- **Stability across runs** — how much the output varies on the same case when the system is run repeatedly.

### Disagreement among experts

- Where two experts disagree, the system should not average their views. It should record the disagreement, follow the position the domain's governance chooses, and flag such cases for review.
- Disagreement rates are a measure of how well the domain's rules are written, and they should be tracked over time.

> **Remember:** a system that matches the average expert but fails on the cases experts argue about is not yet a domain system. It is a summary of the easy cases.

---

## Maintaining the System Over Time

Domains change: rules are amended, standards are reissued and practices shift. A system that is not maintained becomes a confident source of out-of-date advice.

- **Trigger reviews from the source** — when a governing document changes, the affected rules, passages and cases are reviewed.
- **Monitor drift in use** — sample live outputs, and watch the escalation rate and the disagreement rate for changes.
- **Version everything** — the rules, sources, modules and evaluation set are versioned together, so that a result can be tied to the exact configuration that produced it.
- **Retest on model change** — a change to the underlying model can alter outputs even when the prompt is unchanged. The evaluation set is run again before release.

> **Watch out:** a system that is well tested at launch and never reviewed will degrade. The degradation is slow and does not announce itself, because the outputs remain fluent.

---

## Case Study (illustrative): A Planning-Conditions Tool at Thornbury Surveying

- **Situation:** Thornbury Surveying Partnership (illustrative), a practice of about sixty engineers and surveyors, wanted a tool to turn planning-condition letters into checklists of evidence the design team must provide before work starts. Its senior engineer for planning, Gareth Mould (illustrative), owned the rules.
- **Problem:**
  - The first prompt produced checklists that looked complete but missed conditions phrased indirectly, such as a requirement to "agree the materials with the authority before the works begin", which the local authority treated as binding.
  - Two items cited a superseded version of the practice's own standards.
  - Junior staff trusted the checklists and did not escalate, so questionable conditions reached site unreviewed.
- **Diagnosis:**
  - The rules existed only in Gareth's experience; the prompt contained a short paraphrase of them.
  - The corpus mixed current and superseded standards with no version record.
  - There were no checks on citations and no expert-judged evaluation set.
- **Actions:**
  1. Ran structured elicitation with Gareth and two colleagues on forty past letters, recording the decision and the signal phrases behind each.
  2. Wrote the rules as testable conditions, including the indirect phrasings, and had a second senior engineer review each one.
  3. Built a versioned corpus with owners for each standard, and removed superseded versions from retrieval.
  4. Split the work into extraction, classification and drafting modules, with a calculation tool for the spacing and access distances the practice used.
  5. Added an automatic check that each checklist item cites a current passage, and routed any item with a failed check to a senior engineer.
  6. Created an evaluation set of sixty cases, held back from all tuning, and reviewed the set every quarter.
- **Result (illustrative):** on the held-back set, the system's decisions matched the senior engineers' on most cases, and the rare-case miss rate was reported separately and reduced in the second version. No superseded citations reached users after the check was introduced.
- **Side effects / caveats:** senior engineers spent substantial time on elicitation and review, which had not been planned. Junior staff initially found the escalations frustrating, and the practice had to explain that escalation was part of the design.
- **Lesson:** the value came from the expert-written rules, the version record and the held-back cases. Better drafting of the prompt contributed far less.

---

## Watch Out

**Figure 5.** Domain systems placed by how fast their governing rules change and how costly an error would be (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111','quadrant1Fill':'#FFFFFF','quadrant2Fill':'#F2F2F2','quadrant3Fill':'#F2F2F2','quadrant4Fill':'#FFFFFF','quadrantPointFill':'#111111','quadrantTitleFill':'#111111','quadrantXAxisTextFill':'#111111','quadrantYAxisTextFill':'#111111','quadrantInternalBorderStrokeFill':'#999999','quadrantExternalBorderStrokeFill':'#333333'}}}%%
quadrantChart
    title Domain systems by rule change rate and cost of error

    x-axis Slow rule change --> Fast rule change
    y-axis Low cost of error --> High cost of error
    quadrant-1 Expert review each release
    quadrant-2 Scheduled review with triggers
    quadrant-3 Light review and sampling
    quadrant-4 Frequent review and monitoring
    Fixed unit conversions: [0.1, 0.2]
    Document formatting rules: [0.3, 0.3]
    Building regulation clauses: [0.5, 0.8]
    Tax rate thresholds: [0.8, 0.7]
    Clinical dosing guidance: [0.7, 0.95]
    Planning condition interpretation: [0.6, 0.6]
```

> **Watch out:** a domain system can look expert because its language is expert. Test it on cases where the correct answer is to decline, escalate or say the question is unsettled.

> **Watch out:** a system that cites real documents can still misapply them. Check the reasoning from passage to decision, not only the existence of the citation.

> **Watch out:** the expert whose judgement is encoded becomes the system's owner in practice. Plan for that person's absence, and for the rules to be reviewed by more than one expert.

> **Watch out:** a tuned module can be better on the metric and worse on a case the metric does not measure. Read the failures, not only the scores.

---

## Open Questions

- **How much expert judgement can be encoded in rules and metrics before the important part is lost?**
  - Practitioners often describe their skill as contextual. The point at which encoding stops capturing it is not well measured.
- **Who is accountable for a domain system's outputs?**
  - The professional who relies on the output is responsible, but the authors of rules, sources and tools share responsibility in ways that are still being worked out.
- **Will automatic prompt optimisation reduce the need for expert elicitation?**
  - Optimisation needs a metric and examples, which themselves require expert judgement. Whether the balance shifts as tools improve is not yet known.
- **When should a domain move from prompting to training a model?**
  - The evidence on when domain training outperforms well-built retrieval and rules is limited and varies by task.

---

## Summary

- A **domain expert prompt system** is a prompt together with source material, tools, checks and an expert-judged evaluation set, versioned and owned.
- Most of the professional value lies in decision rules, governing sources and checks, which must be elicited from experts through cases, and written as testable conditions.
- Options range from a plain prompt to retrieval over an expert corpus, to programmatic pipelines and to domain-specific training; each higher level must be justified by a tested gap.
- Khattab and colleagues (2023) proposed treating pipelines as declared modules tuned against a metric; the approach moves expert effort to writing the metric and the examples.
- Separate modules for extraction, classification, judgement support and drafting make failures traceable, and tools should carry calculations rather than the model's memory.
- Layers with their own owners and tests allow a failure to be traced to its source; a check that every citation is current catches a common and quiet error.
- Evaluation rests on held-back expert cases, with attention to rare cases, citation correctness, escalation and expert disagreement.
- Domains change, so systems need triggered review, drift monitoring, versioning and retesting when the underlying model changes.

---

## Self-Check

1. Define a domain expert prompt system and list its main components.
2. Why is a single well-written prompt a fragile basis for a domain system?
3. Describe the spectrum of approaches from a plain prompt to domain-specific training, and say what justifies moving up it.
4. Why do experts find it hard to state their rules, and how does case-based elicitation address the problem?
5. Explain why decision rules should be written as testable conditions.
6. What must a source corpus record for each document, and why does superseded text need removing rather than ranking lower?
7. Why should calculations be carried out by tools rather than from the model's memory?
8. Describe what Khattab and colleagues proposed, and identify the judgement that automatic tuning depends on.
9. Why must cases held back from tuning be kept untouched?
10. Name the layers of a domain system and say who should own each.
11. What should an automatic check on citations test, and what happens when it fails?
12. List three measures for a domain system beyond overall accuracy, and explain why each matters.
13. Two experts disagree on a rule. What should the system do, and what should be measured over time?
14. A planning-condition tool has passed its launch tests and is now a year old. Describe the review it needs and why its outputs may be degrading without visible signs.

### Answer Key

1. A domain expert prompt system is a set of prompts, source material, tool connections, checks and an expert-judged evaluation set, built around one domain's decision rules and kept versioned and owned. Its main components are decision rules, the source corpus, task modules, retrieval and tools, checks, the evaluation set and the change record.
2. Its quality depends on its author's domain knowledge and it fails silently when rules, sources or practices change. It also tends to miss rare cases that experts handle without stating.
3. From a plain prompt, to a prompt with a domain brief, to retrieval over an expert corpus, to a programmatic pipeline, to domain-specific model training. Each higher level should be justified by a tested gap that the lower level cannot close.
4. Experts recognise patterns faster than they can state rules, and omit exceptions they handle automatically. Case-based elicitation asks them to decide on real examples and explain why, which surfaces the rules and exceptions.
5. A rule that cannot be checked against a case cannot be evaluated, and a rule accepted by only one person is a preference rather than a shared rule of the domain.
6. The version, effective date, issuing body and owner. Superseded text should be removed because a retrieval system can surface an old rule even when a newer one ranks lower, and the answer then cites out-of-date guidance.
7. Calculations, date arithmetic and lookups are where a model's memory is least reliable and easiest to check with a tool. Tool results also leave a record a reviewer can inspect.
8. Khattab and colleagues proposed writing pipelines as declared modules whose instructions and demonstrations are tuned against a metric with a small training set. The judgement it depends on is the metric and the examples, which must represent the experts' idea of quality.
9. If tuning and testing use the same cases, the results overstate performance, because the tuning has adapted to them. Held-back cases provide an honest estimate.
10. Rules (senior domain experts), source (issuing function), retrieval (builder), modules (builder with expert), tools (maintainer of the tool or data source), checks (expert reviewers).
11. It should test that each item cites a current, decisive passage. On failure, the item is routed to a human reviewer and does not reach the user unreviewed.
12. Miss rate on rare cases, because averages hide the failures that matter most; escalation accuracy, because routing errors are costly in both directions; stability across runs, because variable outputs for the same case undermine trust. Citation correctness and expert disagreement rates are also useful.
13. The system should not average the experts' views. It should follow the position governance chooses, record the disagreement and flag the case for review; the disagreement rate should be tracked as a measure of how well the rules are written.
14. It needs triggered review when governing documents change, drift monitoring of live outputs, retesting of the evaluation set on the current model, and expert review of the rules. Degradation is slow and not visible because the outputs stay fluent and confident.

---

## Glossary

| Term | Meaning |
|---|---|
| Decision rule | A condition-and-action statement that an expert applies to classify or judge a case. |
| Domain expert prompt system | A set of prompts, sources, tools, checks and evaluation criteria built around a professional domain's rules. |
| Held-back cases | Expert-judged cases kept out of tuning and used only for evaluation. |
| Module | A separately specified prompt for one task within a larger system. |
| Programmatic pipeline | A system whose model steps are declared as modules and can be tuned against a metric. |
| Source corpus | The governing documents a domain system draws on, held with versions and owners. |
| Tacit knowledge | Professional knowledge applied reliably but hard to state. |
| Version record | A log linking the rules, sources, modules and evaluation set to the output they produced. |
