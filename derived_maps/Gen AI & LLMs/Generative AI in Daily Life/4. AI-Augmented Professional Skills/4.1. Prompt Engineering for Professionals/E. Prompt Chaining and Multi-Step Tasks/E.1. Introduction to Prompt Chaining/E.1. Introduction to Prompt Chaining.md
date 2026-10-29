# E.1. Introduction to Prompt Chaining

A recruiter asks a language model to read a candidate's CV, compare it with a job specification, score it and draft an email to the candidate, all in one request. The reply reads well, but the score cannot be traced to the CV and the email promises an interview that was never agreed. The same work split into four requests, each with one job and a checkable output, would have exposed both problems before anything reached a candidate.

A finance analyst who wants a monthly variance commentary faces the same choice. One large request can produce a commentary in seconds, but no one can tell which figure came from which line of the ledger. Splitting the work into extraction, reconciliation and drafting makes each stage visible and testable.

Splitting a job across several linked requests, where each output becomes the input to the next, is **prompt chaining**.

> **Definition — Prompt chaining:** a workflow in which a task is divided into a sequence of model calls, the output of each call is used as an input to the next, and checks may be applied between them.

**Why it matters**

- A single request asks the model to do everything at once. When it fails, the failure is buried in a long answer and is hard to locate.
- Each link in a chain has a narrower job, so its output can be specified, tested and repaired on its own.
- Different stages often need different treatment: an extraction step may need a strict output format, while a drafting step may need a natural tone.
- Intermediate results can be stored, inspected and passed to ordinary software, which makes the work auditable.
- Chaining underlies most AI-assisted workflows that run without a person typing each request, so it is the first structure a professional must understand before automating anything.

---

## What a Chain Is

### The parts of a chain

- **Stage** — one model call with its own instruction, inputs and output format.
- **Handoff** — the point where one stage's output becomes the next stage's input.
- **Interface** — the agreed shape of a handoff, such as the fields a stage must return.
- **Check** — a test applied to a stage's output before the chain continues.
- **Control flow** — the rule that decides which stage runs next: a fixed sequence, a choice between branches, or a repetition.

> **Key point:** a chain is a set of ordinary requests joined by explicit handoffs. Its strength lies in the handoffs, not in the cleverness of any single request.

**Figure 1.** A three-stage chain with a check after each handoff.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S1["Stage 1<br/>extract the facts"]
    C1{"Check<br/>every fact has a source"}
    S2["Stage 2<br/>compare with the criteria"]
    C2{"Check<br/>scores within the scale"}
    S3["Stage 3<br/>draft the message"]
    H["Human review<br/>before release"]
    X["Stop and report<br/>the failed stage"]

    S1 ==> C1
    C1 -- "pass" --> S2
    C1 -- "fail" --> X
    S2 ==> C2
    C2 -- "pass" --> S3
    C2 -- "fail" --> X
    S3 ==> H

    class S1,S2,S3 key
    class C1,C2 detail
    class H good
    class X caution
```

### A minimal example

- **Single request:** "Read this CV, score it against the specification and write an email to the candidate."
- **Chain:**
  1. Extract the candidate's dated roles, qualifications and skills as a list, each with the line of the CV it came from.
  2. Compare that list with the specification's required criteria, returning yes, no or unclear for each criterion, with the extracted item it relied on.
  3. Draft an email only for a candidate whose required criteria are all marked yes or unclear, and only with facts established in step 2.
- **Difference:** step 2 can be checked against step 1, and step 3 cannot promise anything that step 2 did not establish.

---

## Why One Long Prompt Is Often Not Enough

### Three reasons to split

- **Visibility** — a single answer hides how it was built. A chain shows which facts were used and where a conclusion first went wrong.
- **Testability** — a stage with one job and a fixed output can be scored against a small set of examples. A combined task can only be judged as a whole, which makes failures hard to attribute.
- **Specialisation** — extraction calls for literal, repeatable output; drafting calls for fluent prose. The same settings and format rarely suit both.

**Figure 2.** Where an error shows up in a single prompt and in a chain (schematic).

![Figure 2. Where an error shows up in a single prompt and in a chain](fig-E1-error-visibility.svg)

### Costs of splitting

- More calls mean more time, more cost and more points of failure.
- Each handoff can lose information, change a term or reformat a value.
- Whoever maintains the chain must keep the interfaces consistent whenever a stage changes.

> **Remember:** a chain is justified when its stages are distinct, its intermediate results matter, and a simpler approach has been tried and found inadequate.

### What research and industry guidance show

**Study card — Wu, Terry and Cai (2022), "AI Chains: Transparent and Controllable Human-AI Interaction by Chaining Large Language Model Prompts" (CHI 2022)**

- **Design:** an interactive system for building chains of language-model steps, evaluated in a user study with twenty participants.
- **Finding:** the authors presented chaining as a way to make AI-assisted work more transparent and controllable than a single opaque output.
- **Significance:** chaining was framed as a question of human control over AI, not only as an engineering technique.

**Study card — Wu and colleagues (2022), "PromptChainer: Chaining Large Language Model Prompts through Visual Programming" (CHI 2022 Extended Abstracts)**

- **Design:** a visual tool in which people composed chains of model steps, with case studies involving four participants.
- **Finding:** the authors reported that participants met three main difficulties: transforming data between steps, debugging a chain, and cascading errors, in which an early mistake spoils every later step.
- **Significance:** the difficulties identified in this early work are the same ones that professionals still meet when they build chains.

**Industry guidance — Anthropic, "Building Effective Agents" (published 19 December 2024)**

- The post describes prompt chaining as decomposing a task "into a sequence of steps, where each LLM call processes the output of the previous one."
- It notes that programmatic checks can be added on intermediate steps to keep the process on track.
- It describes the pattern as ideal "where the task can be easily and cleanly decomposed into fixed subtasks."

> **Watch out:** the difficulties above were reported from small studies with a handful of participants. They show what can go wrong, not how often it goes wrong in a given organisation.

---

## Choosing Between One Prompt and a Chain

**Table 1.** A single prompt compared with a chain, across the attributes that matter in professional work.

| Attribute | Single prompt | Chain |
|---|---|---|
| Where an error appears | In the final text, often without a trace | At the stage that produced it |
| Ability to test parts | Low: the whole output is judged | High: each stage has its own criteria |
| Cost and latency | One call | Several calls, usually in sequence |
| Fit with automation | Weak: outputs are hard to parse and check | Strong: handoffs can be typed and validated |
| Typical use | A single well-defined transformation | Several distinct stages with checkable results |

### A decision path

**Figure 3.** Deciding whether a task needs a chain.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    Q1{"Does the task have several<br/>distinct stages?"}
    Q2{"Do intermediate results<br/>need to be inspected?"}
    Q3{"Does a single prompt<br/>already meet the criteria?"}
    Q4{"Do stages need different<br/>settings or formats?"}
    ONE["Use one well-specified prompt<br/>and test it"]
    CH["Build a chain with<br/>checks at each handoff"]
    RE["Simplify the task<br/>before adding stages"]

    Q1 -- "no" --> ONE
    Q1 -- "yes" --> Q2
    Q2 -- "no" --> Q4
    Q2 -- "yes" --> CH
    Q4 -- "yes" --> CH
    Q4 -- "no" --> Q3
    Q3 -- "yes" --> ONE
    Q3 -- "no" --> RE

    class Q1,Q2,Q3,Q4 key
    class ONE detail
    class CH good
    class RE caution
```

> **Key point:** when in doubt, start with one prompt, test it on a fixed set of cases, and add a stage only where a specific failure shows that a stage is needed.

---

## Worked Example (illustrative): A Monthly Commentary

- **Situation:** a retailer's finance team wants a short commentary explaining why gross margin moved from the previous month.
- **Single-prompt attempt:** "Explain this month's margin movement using the attached ledger." The commentary sounds plausible but attributes part of the change to a supplier that appears nowhere in the ledger.
- **Chained version:**
  1. **Extract** the revenue and cost lines for both months as a table, with account codes.
  2. **Compute** the change for each line in code rather than in the model, and keep only lines that moved by more than an agreed threshold.
  3. **Explain** each retained line using only the notes supplied for that account, returning "no note" where none exists.
  4. **Draft** the commentary from the explanations, with each sentence tied to one account code.
- **Checks:** after step 1, totals must reconcile to the ledger; after step 3, any line marked "no note" goes to the analyst.
- **Conclusion:** the model handles language and reads the notes; arithmetic and reconciliation are done by deterministic code.

**Figure 4.** Checks between the stages of the monthly commentary chain (schematic).

![Figure 4. Checks between the stages of the monthly commentary chain](fig-E1-commentary-checks.svg)

> **Watch out:** asking a model to perform arithmetic inside a chain repeats the original weakness at each stage. Where a calculation can be done in code, do it in code.

---

## Case Study (illustrative): Claims Triage at a Regional Insurer

- **Situation:** a regional motor insurer, "Harbour Mutual" (illustrative), receives about 1,200 claim emails a week. Handlers were pasting each email into a model and asking for a category and a reply. (Illustrative figures.)
- **Problem:**
  - Categories varied between handlers.
  - Some replies quoted policy limits that did not match the policy.
  - Claims that mentioned injury were sometimes routed as routine.
- **Diagnosis:**
  - The single request combined reading, classification, policy lookup and drafting.
  - No stage could be checked, so errors surfaced only when customers complained.
- **Actions:**
  1. Split the work into four stages: extract facts, classify against a fixed list, check the policy summary supplied by the system, and draft a reply.
  2. Required each stage to return a fixed structure with a source quotation for every fact.
  3. Added a rule that any claim with an injury keyword stopped the chain and went to a human handler before drafting.
  4. Logged each stage's output for a sample of claims each week.
**Figure 5.** The triage path for an incoming claim, with the stop rule applied before any drafting (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    IN["Claim email arrives"]
    K{"Injury keyword<br/>present?"}
    HU["Stop the chain:<br/>human handler takes the claim"]
    E1["Extract facts<br/>with source quotations"]
    C1["Classify against<br/>the fixed list"]
    P1{"Policy limits match<br/>the system summary?"}
    D1["Draft reply from<br/>checked facts only"]
    H2["Handler approves<br/>before sending"]

    IN ==> K
    K -- "yes" --> HU
    K -- "no" --> E1
    E1 ==> C1 ==> P1
    P1 -- "no" --> HU
    P1 -- "yes" --> D1 ==> H2

    class IN,E1,C1,D1 key
    class K,P1 accent
    class HU caution
    class H2 good
```

- **Result (illustrative):** category agreement between handlers rose in the test sample, and every injury claim reached a human. Handling time increased for the simplest cases.
- **Side effects / caveats:** the extra review slowed simple claims, and the category list needed revision twice in the first quarter.
- **Lesson:** the chain's value came from visible handoffs and a stop rule, not from more elaborate wording of the original request.

---

## Open Questions

- **Where is the boundary between a chain and an agent?**
  - Both chain model calls together, but an agent chooses its own next action. Where practitioners should draw the line is not settled, and vocabulary varies between vendors and researchers.
- **How much checking is enough?**
  - Every check costs time. Good evidence on which checks catch the most damaging errors, for which tasks, is still limited.
- **Will chains survive as models improve?**
  - Stronger single prompts may absorb some stages. Whether the benefits of visibility and testability persist is an open professional question.

---

## Summary

- **Prompt chaining** divides a task into stages; each stage's output is the next stage's input.
- A chain is built from **stages**, **handoffs**, **interfaces**, **checks** and **control flow**.
- Chains improve **visibility**, **testability** and **specialisation**, at the cost of more calls and more handoffs.
- Early research and industry guidance treat chains as a way to keep AI-assisted work transparent and controllable.
- Reported difficulties include **transforming data between steps**, **debugging** and **cascading errors**.
- Use a chain only where stages are distinct and intermediate results matter; start with one well-tested prompt.
- Put arithmetic and reconciliation in code where possible.

---

## Self-Check

1. Define prompt chaining in your own words and identify its essential feature.
2. Name the five parts of a chain and give one example of each in a claims or invoicing task.
3. Explain why a single long prompt makes an error hard to attribute.
4. Give two reasons a stage might need different settings or output formats from the stage before it.
5. Describe the three difficulties that the PromptChainer authors reported, and explain why cascading errors are the hardest to see.
6. What does the 2024 industry guidance say about checks between steps?
7. A team proposes a chain of six stages for a one-line classification. Using the decision path, what would you advise?
8. In the commentary example, why is arithmetic moved into code?
9. Explain the difference between a check and a stop rule, using the insurer case.
10. A chain produces a polished final output that a reviewer accepts, but a middle stage returned a wrong figure. What does this reveal about the chain design?
11. Why might a chain be slower and more expensive than a single prompt, and when is the extra cost justified?
12. Propose one open question about chains that a research team could investigate with a controlled comparison.

### Answer Key

1. Prompt chaining divides a task into a sequence of model calls where each output becomes the next input. Its essential feature is the explicit handoff between stages.
2. Stage: one call with its own instruction, e.g. extracting invoice lines. Handoff: passing those lines onward. Interface: the fields each line must include. Check: confirming totals reconcile. Control flow: the rule that runs the next step only after a successful check.
3. The final text blends all the work, so a wrong figure looks like any other sentence. Without intermediate outputs it cannot be traced to the stage where it began.
4. Extraction may need literal, repeatable output at low variability, while drafting needs natural prose. A downstream program may also need a strict structure that the drafting stage does not produce.
5. Data transformation between steps, debugging and cascading errors. Cascading errors are hardest to see because a wrong early output can look reasonable, and each later stage builds on it without flagging the problem.
6. It recommends programmatic checks on intermediate steps to keep the process on track, and describes the pattern as suited to tasks that decompose cleanly into fixed subtasks.
7. The decision path points to a single well-specified prompt tested on a fixed set. Six stages add cost and failure points without a stated need.
8. Arithmetic in a language model is unreliable and cannot be fully verified from the text; code gives repeatable results that can be checked against the ledger.
9. A check tests an output and decides whether the chain continues. A stop rule is a condition that halts the chain and routes the case to a person whatever the outputs, such as any injury keyword in the insurer case.
10. The chain has no check on the middle stage, or its checks test form rather than content. Final polish hides the error, so figures should be verified against source data at the stage where they are produced.
11. Each stage adds a call, a delay and a point of failure. The extra cost is justified when the stages are distinct, errors must be traced or stages need separate settings, and a simpler approach has failed a test.
12. For example: does chaining improve error detection by reviewers, compared with a single prompt, on the same tasks and time budget? Any such study should measure errors that reach the final output, not only the quality of the final text.

---

## Glossary

| Term | Meaning |
|---|---|
| Check | A test applied to a stage's output before the chain continues. |
| Control flow | The rule deciding which stage runs next: sequence, branch or repetition. |
| Handoff | The point where one stage's output becomes the next stage's input. |
| Interface | The agreed structure of a handoff, such as required fields. |
| Prompt chaining | Dividing a task into linked model calls whose outputs feed each other. |
| Stage | One model call with its own instruction, inputs and output format. |
| Stop rule | A condition that halts a chain and routes the case to a person. |
