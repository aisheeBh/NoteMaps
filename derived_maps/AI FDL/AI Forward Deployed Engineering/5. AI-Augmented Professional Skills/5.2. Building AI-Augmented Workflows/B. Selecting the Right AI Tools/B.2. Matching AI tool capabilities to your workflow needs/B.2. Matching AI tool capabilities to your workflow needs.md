# B.2. Matching AI tool capabilities to your workflow needs

A team manager announces that the group needs "AI for reporting". Within a week, three vendors have promised to deliver it. The reporting job, however, is really five jobs: gathering figures from several systems, cleaning inconsistent labels, calculating totals, writing a narrative about what changed, and checking that every number in the narrative matches the table. A tool that writes fluent prose may be excellent at the fourth job and unreliable at the second and third.

Matching a tool to a workflow means matching each step of the work to the capability the step actually needs.

> **Definition — Capability fit:** the degree to which the proven abilities of a tool match the specific tasks, inputs, output requirements and error tolerance of a step in a workflow.

**Why it matters**

- Tools are demonstrated on tasks chosen to show their strengths, so a demonstration rarely reveals how a tool behaves on the messy cases a team meets each week.
- A mismatch is expensive in two directions: a tool that is too weak creates rework, and a tool that is strong in the wrong place produces confident errors that someone must catch.
- Capability fit is the bridge between the landscape of tool categories and a real decision about what to use, where and with what checks.

---

## Breaking a workflow into capabilities

The first task is to describe the work before describing the tool.

1. **List the steps.** Write each step of the workflow in the order it happens, including the steps no one talks about, such as copying a value from one screen to another.
2. **Describe each step's inputs and outputs.** State the form of each: free text, a table, a file, a record in a system, a message to a person.
3. **Record the frequency and volume.** A step done fifty times a day has different economics from one done twice a quarter.
4. **Record the consequence of an error.** What happens if this step is wrong and nobody notices?
5. **Name the capability type each step needs.** Use the list below.

### Capability types

> **Definition — Generation:** producing new text, code or images from a prompt and any supplied material.

> **Definition — Transformation:** converting material from one form to another without adding new claims, such as reformatting a table, translating a paragraph or extracting dates from an email.

> **Definition — Grounding:** tying an answer to specific supplied sources, so that the answer can be traced back to passages a person can read.

> **Definition — Hallucination:** output that is fluent and plausible but unsupported by the input or by reliable knowledge.

- **Generation** — drafts, summaries of long material, first versions of documents. Errors are often in emphasis and omission, and they can be hard to see.
- **Transformation** — reformatting, translation, extraction of fields. Errors are often mechanical and can be checked against the source.
- **Classification** — assigning labels such as priority, category or sentiment. Accuracy must be measured against labels a human has agreed.
- **Grounded question answering** — answers drawn from a document set. Quality depends on what the retrieval step finds as well as on the model.
- **Calculation over structured data** — totals, ratios, comparisons. Language models can make arithmetic and table errors, so the calculation should usually be done by software and the model should explain it.
- **Code generation** — drafts of scripts or functions, which need testing before use.
- **Reading images and scans** — extracting text or fields from pictures of documents, with errors that depend on image quality.
- **Taking actions** — changing records, sending messages or calling other systems. This is the category where errors have side effects.

> **Remember:** a tool's capability is the set of task types it performs reliably on your inputs. It is not the list of features on the product page.

---

## The jagged frontier

Experiments on AI in knowledge work have shown that capability does not rise evenly across tasks. The metaphor of a "jagged frontier" describes this: a tool can be superhuman on some tasks and unreliable on others that look similar to a user.

**Study card — Dell'Acqua and colleagues: consultants using GPT-4 (2023)**

- **Design:** a preregistered field experiment with 758 consultants at the Boston Consulting Group. Consultants were assigned at random to work with no AI, with GPT-4, or with GPT-4 plus a short training overview on prompting. The work included a set of realistic consulting tasks inside the model's competence, and one task outside it, which required careful interpretation of misleading data.
- **Results:**
  - Inside the frontier, consultants using GPT-4 completed more of the work, worked faster and produced output rated as higher quality.
  - Outside the frontier, consultants using GPT-4 were less likely than the control group to reach the correct answer, while their written arguments were often more fluent and persuasive, even when they were wrong.
- **Conclusion:** the same tool can improve work on one task and lower the quality of work on a neighbouring task, and the user may not be able to tell which situation they are in.
- **Caveats:** the study used a model from 2023 in one firm and a limited set of tasks. Publication details and some quantitative summaries differ between secondary sources, so the primary paper should be checked for exact figures before they are quoted. The result is widely cited but is a snapshot of one model generation.

> **Watch out:** a tool that performs well on five sample tasks does not establish that it performs well on the sixth task, which may sit just beyond the frontier. The boundary is not visible from the output alone.

**Figure 1.** Schematic of the jagged frontier: the same tool may help strongly on one class of task and mislead on a neighbouring class. Schematic; not plotted from a single dataset.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    T["A task with the tool"]
    Q{"Does the task sit inside<br/>the tool's reliable range?"}
    IN["Inside the frontier<br/>speed and quality tend to rise"]
    OUT["Outside the frontier<br/>fluent output may hide errors"]
    B["Boundary region<br/>test before relying on it"]
    V["Human verification<br/>against the source"]
    T --> Q
    Q -- "clearly inside" --> IN
    Q -- "clearly outside" --> OUT
    Q -- "unclear" --> B
    IN --> V
    OUT --> V
    B --> V
    class T core
    class IN good
    class OUT caution
    class B accent
    class V key
```

---

## Matching: five questions

Once the steps and capability types are known, five questions connect them to a tool. The mnemonic is **MATCH**.

> **Mnemonic — MATCH:** **M**easure the step (volume, frequency, steps involved); **A**ccess to inputs (which data, where it is stored, who may see it); **T**olerance for error (what happens if it is wrong); **C**onnections needed (which systems must be read or written); **H**uman review design (who checks, what they check, how the check is recorded).

- **Measure:** a step with high volume and low error cost is a good candidate for automation with sampling checks. A low-volume step with high error cost needs a person in the loop from the start.
- **Access:** if the tool needs data it cannot be given under the organisation's rules, no quality of output will make it fit.
- **Tolerance:** the accuracy requirement is a number the team agrees in advance. Without it, the team cannot tell whether a tool is good enough.
- **Connections:** read-only access is a different risk from write access. Each write permission should be justified by a named step.
- **Human review:** the review must be designed to catch the errors that the tool is likely to make. A reviewer who sees only the polished output will miss errors of omission.

**Figure 2.** Placing a workflow step by its error tolerance and by how variable its inputs are. Schematic placement; not measured.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
quadrantChart
    title Workflow steps by error tolerance and input variability
    x-axis Low input variability to High input variability
    y-axis Low error tolerance to High error tolerance
    quadrant-1 Human-led with strict review
    quadrant-2 Assisted with sampling checks
    quadrant-3 Automate with logging
    quadrant-4 Assisted drafting with editing
    Summarise routine tickets: [0.25, 0.25]
    Reformat a fixed table: [0.15, 0.7]
    Classify free-text complaints: [0.75, 0.3]
    Draft a regulated disclosure: [0.8, 0.85]
    Calculate a financial total: [0.4, 0.9]
```

---

## Grounding and retrieval

Many workflows require answers from the organisation's own documents, such as policies, contracts or past tickets. The common technique is called retrieval-augmented generation.

> **Definition — Retrieval-augmented generation (RAG):** a design in which the system first retrieves passages from a document store that are relevant to a question, then supplies those passages to a model so that its answer is based on them.

- **What it can do:** point to the passages used, so that a person can check them; keep answers current when the document store is updated; reduce the need for the model to recall facts from its training.
- **What it cannot guarantee:** that the retrieved passages are the right ones, that the model reads them correctly, or that the answer does not go beyond them. Retrieval can fail silently, and a citation can be attached to a claim the passage does not support.
- **Contested ground:** how much grounding reduces hallucination in practice is an empirical question, and the answer depends heavily on the document set and the questions asked. Evaluate on your own documents rather than accepting a general claim.

> **Watch out:** a citation is evidence of where an answer came from, not proof that the answer is right. The reviewer must read the cited passage.

**Figure 3.** A grounded answering pipeline, in which the answer depends on retrieved passages and a person checks the cited text.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    Q["Question from a user"]
    D["Document store<br/>policies, contracts, tickets"]
    R["Retrieve<br/>find relevant passages"]
    G["Generate<br/>answer from supplied passages"]
    C["Cite<br/>passage identifiers attached"]
    H["Human check<br/>read the cited passage"]
    Q ==> R
    D -.-> R
    R -- "may pass a wrong or missing passage" --> G
    G ==> C
    C ==> H
    class Q core
    class D detail
    class R key
    class G key
    class C detail
    class H good
```

---

## Table of capability requirements

The table links common workflow needs to the capability they require and to the evidence a buyer should ask for before accepting a claim.

| Workflow need | Capability required | Evidence to request | Red flag |
|---|---|---|---|
| Summarising routine tickets | Generation with transformation | Trial on a sample of real tickets, with reviewers scoring omissions | Only demonstrated on clean sample text |
| Routing incoming requests | Classification | Agreement between the tool's labels and a human's labels on a held-out set | Accuracy quoted without the label set |
| Answering from policy documents | Grounded question answering | Test questions with known answers, checked against the cited passages | Citations shown, but never checked |
| Totals in a monthly pack | Calculation over structured data | Output compared with a software calculation on the same data | Arithmetic left to the model without a check |
| Updating a customer record | Taking actions | Permission scope, change log and a rollback test | Write access granted for the whole system |

---

## Designing the review loop

A review loop is the sequence in which a tool proposes, a person checks and the system records the decision. The loop is part of the capability, because a weak loop can turn a good tool into a poor workflow.

**Figure 4.** A review loop in which a person can reject an output, and every decision is logged.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant R as Requester
    participant T as AI tool
    participant C as Checker
    participant L as Log
    R->>T: Submit input with the agreed task
    T->>C: Return proposed output and cited sources
    C->>C: Check against source and tolerance
    alt Output accepted
        C->>L: Record acceptance and reviewer
        C->>R: Release output for use
    else Output rejected
        C->>L: Record rejection and reason
        C->>T: Return to requester for revision
    end
```

Three design rules follow from the loop.

- **The checker sees the source, not only the output.** Checking a polished summary without the original ticket misses omissions, which are the most common error in summarising.
- **Rejections are recorded with reasons.** A log of reasons shows which tasks sit beyond the frontier and which checks are needed.
- **The checker's workload is measured.** If the checker rejects almost nothing, either the tool is excellent or the checking has become a formality. The team should sample and test which.

> **Watch out:** when a tool is usually right, reviewers tend to accept its output without close reading. The jagged frontier study reported that outside the frontier, AI-supported answers were often more persuasive even when wrong, so an easy-to-read output is not evidence that the output is correct.

---

## Worked example: matching a reporting workflow

A finance team's monthly pack has five steps. The team scores each step on the MATCH questions.

1. **Gather figures from three systems.** Volume: once a month. Access: finance systems, read-only. Error tolerance: very low. Connections: three read connections. Review: reconciliation against system totals. Best fit: software integration, not a language model.
2. **Clean inconsistent department labels.** Volume: a few hundred labels. Access: internal reference list. Error tolerance: moderate, with a mapping table as the check. Best fit: classification with a human-approved mapping.
3. **Calculate totals and variances.** Volume: high. Error tolerance: very low. Best fit: spreadsheet or code, not generated arithmetic.
4. **Draft the narrative on what changed.** Volume: once a month. Error tolerance: moderate, with a senior reviewer. Best fit: generation with grounding to the calculated figures.
5. **Check every number in the narrative against the table.** Volume: high at review time. Error tolerance: very low. Best fit: a script that compares numbers, with a person reviewing the flagged differences.

> **Example:** the narrative in step 4 is the only step where the language capability is central. The other four steps are better served by software that is deterministic, which means the team's AI spending goes where the fit is strongest.

> **Watch out:** a common error is to ask a language model to carry out all five steps in one prompt. The output may look complete while the calculations and the cross-checks have been done by pattern rather than by arithmetic.

---

## Case study (illustrative): Tickets, refunds and a field-matching tool

- **Situation:** Harbour Support (illustrative), a customer support team of 40 people, wanted to reduce the time spent on incoming tickets.
- **Problem:** volumes were high, but errors varied greatly in cost. A wrong category cost a few minutes. A wrong refund cost money and customer trust.
- **Diagnosis and actions:**
  1. The team split the work into four steps: summarising, categorising, drafting replies and deciding refunds.
  2. Summarising and categorising were trialled on a sample of 500 past tickets, with reviewers scoring omissions and mislabels (illustrative figures).
  3. Reply drafting was accepted with a required review by the agent who sent it.
  4. Refund decisions were kept with a human, with the tool limited to retrieving the policy clause that applied.
  5. A tool that matched customer names to account records was piloted and abandoned after it matched two different customers with similar names in a live test.
- **Result:** handling time for summaries and categories fell, and no refund decision was taken by the tool. Reviewers reported that the summaries were easy to check against the ticket (illustrative figures).
- **Side effects and caveats:** the sample of 500 tickets was too small to cover rare categories. The team extended the trial to cover them before expanding use.
- **Lesson:** the capabilities that were strong on routine text were not the capabilities needed for identity matching, and the trial was the only way to find out where the boundary lay.

**Figure 5.** How the steps of the illustrative support workflow were assigned to a tool, a person or both.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    T["Incoming ticket"]
    S["Summarise<br/>tool with sampled review"]
    K["Categorise<br/>tool with sampled checks"]
    D["Draft reply<br/>tool, agent sends after review"]
    F["Decide refund<br/>person, using the policy clause"]
    N["Match customer names<br/>pilot abandoned"]
    T --> S
    T --> K
    T --> D
    T --> F
    T -.-> N
    class T core
    class S good
    class K good
    class D key
    class F accent
    class N caution
```

---

## Watch out: demonstrations and benchmarks

- **Demonstrations** are selected to succeed. They tell a buyer what a tool can do at its best, not how often it fails on the team's own cases.
- **Published benchmark scores** measure particular tasks under particular conditions. They can be useful for shortlisting, but a high score does not establish reliability on a specific workflow with specific documents.
- **The remedy** is a task bank of real cases, with correct answers agreed by people in advance, including the messy and unusual cases that the team meets regularly.

---

## Mastery: how experienced practitioners match tools

- **Build the task bank first.** Collect real inputs, decide the correct outputs with the people who own the work, and keep a share of cases for the final test that nobody has tuned against.
- **Score by step, not by overall impression.** Separate the score for each capability type, because a tool may be strong at one and weak at another.
- **Measure the cost of correction.** The time spent fixing an output can exceed the time saved in writing it. The measure that matters is time to an accepted output, including review.
- **Test the frontier deliberately.** Include cases near the edge of what the tool handles, because that is where the jagged frontier does most of its damage.
- **Re-test after every change.** A change in model, prompt, document set or connected system can move the frontier. A result from last quarter is a hypothesis for this quarter.
- **Separate capability from permission.** A tool that is good at a task may still be the wrong tool for it, if the permissions it needs exceed what the workflow should allow.

> **In practice:** teams that treat a tool's output as a draft to be checked against a stated tolerance make fewer costly errors than teams that accept output because it reads well.

---

## Open Questions

- **Where will the frontier move for complex multi-step work?**
  - Capabilities change with each model generation, so boundaries mapped today may not hold. It is unclear how quickly the frontier moves for tasks that involve many dependent steps.
- **Will reviewers keep catching errors as tools improve?**
  - Reviewers who are rarely wrong may check less closely, which raises the risk of the rare error. Research on this is still developing.
- **How should benchmarks be used in shortlisting?**
  - Benchmarks are informative but contested, and the field does not yet agree on which ones predict performance on a given workflow.

---

## Summary

- **Capability fit** matches the proven abilities of a tool to the steps of a workflow, not to its feature list.
- Workflows should be broken into steps and each step matched to a **capability type**: generation, transformation, classification, grounded answering, calculation, code, reading images or taking actions.
- The **jagged frontier** means a tool can help strongly on one task and mislead on a neighbouring one, and the boundary is not always visible.
- The **MATCH** questions connect each step to measurable needs: volume, access, error tolerance, connections and human review.
- **Grounding** supports checking but does not remove errors; citations must be read.
- Demonstrations and benchmarks are starting points; a **task bank** of real cases is the basis for a decision.

---

## Self-Check

1. Define capability fit in one sentence and explain why a demonstration is not enough to establish it.
2. List three capability types and give a workflow example for each.
3. What is the difference between transformation and generation, and why does the difference matter for checking?
4. Describe the jagged frontier in your own words, with one example of a task that might sit inside it and one that might sit outside.
5. In the Dell'Acqua and colleagues study, what happened to work inside the frontier, and what happened outside it?
6. Why might a fluent, persuasive output be more dangerous than a clumsy one?
7. Apply the MATCH questions to a step that classifies incoming complaints by product line.
8. A tool cites the passage it used to answer a policy question. What must a reviewer still do?
9. Why should arithmetic in a monthly report usually be done by software rather than generated by a language model?
10. A team's review rejects almost nothing for three months. What two explanations should the team test?
11. A vendor shows a high score on a published benchmark. What further evidence would you require before using the tool for a specific workflow?
12. Design a small task bank for a workflow that drafts customer replies. What cases would you include, and why?
13. Explain why a write permission should be justified by a named step, and what happens when it is not.

### Answer Key

1. Capability fit is the degree to which a tool's proven abilities match the tasks, inputs, output requirements and error tolerance of a workflow step. A demonstration is chosen to succeed and rarely includes the messy cases the team meets, so it shows the best case rather than the typical one.
2. Examples: generation, such as a draft summary of a long report; transformation, such as extracting dates from emails; classification, such as assigning a priority label to a request. Each should be linked to a real step in the team's workflow.
3. Generation produces new text that may add claims or emphasis not in the input. Transformation converts existing material and should introduce nothing new. Checking a transformation can be done against the source for mechanical errors, while checking a generation requires judgement about omissions and emphasis.
4. The frontier is uneven, so a tool can be strong on one class of task and unreliable on a neighbouring class. A task inside might be reformatting a fixed table; one outside might be interpreting a dataset with misleading labels. The example should show the boundary is not obvious from the surface of the task.
5. Inside the frontier, consultants using GPT-4 completed more work, worked faster and produced higher-quality output. Outside it, they were less likely to reach the correct answer, and their arguments were often more persuasive even when wrong.
6. A clumsy output signals its own weakness, so a reviewer looks harder. A fluent, persuasive output can lower the reviewer's guard even when the content is wrong, which is the pattern reported outside the frontier.
7. Measure: high volume, moderate frequency of error. Access: complaint text may contain customer details, so data rules apply. Tolerance: a misclassified complaint may be routed late, so a tolerance should be agreed. Connections: read the complaint, write a label. Review: sample the labels against a human-agreed set.
8. The reviewer must read the cited passage and confirm that it supports the claim in the answer. A citation shows where the answer came from, not that the answer is correct.
9. Generated arithmetic can be wrong without visible signs, and a total that looks plausible may be incorrect. Software calculation is deterministic and can be checked against the source data, so the language model should explain the figures rather than produce them.
10. Either the tool is genuinely excellent on these cases, or the review has become a formality and errors are passing unnoticed. The team should test by sampling cases with known answers, including hard ones, and by checking whether reviewers catch planted errors.
11. Evidence on the team's own representative tasks: a held-out task bank with agreed correct answers, the error types that matter, the time to accepted output, and a test near the frontier. The benchmark shows a general result, not the result for this workflow.
12. Include typical requests, complaints, unusual requests, requests with missing information, requests involving policy exceptions and requests containing personal data that must not be repeated. Each case needs an agreed correct reply or a rule for judging replies, because the purpose is to measure the tool on the team's real work.
13. A write permission allows the tool to change records, so each one should trace to a named step that needs it. Without this, the tool may gain the power to change records in ways no one intended, and an error becomes a change in the system of record.

---

## Glossary

| Term | Meaning |
|---|---|
| Capability fit | The match between a tool's proven abilities and a workflow step's tasks, inputs, outputs and error tolerance |
| Classification | Assigning a label to an item, such as a priority or a category |
| Generation | Producing new text, code or images from a prompt and supplied material |
| Grounding | Tying an answer to supplied sources so that a person can trace it |
| Hallucination | Fluent output that is unsupported by the input or by reliable knowledge |
| Jagged frontier | The uneven boundary of a tool's reliable range across neighbouring tasks |
| MATCH | A five-question procedure for connecting workflow steps to tool requirements |
| Retrieval-augmented generation | A design that retrieves relevant passages and supplies them to a model before it answers |
| Transformation | Converting existing material into another form without adding new claims |
| Task bank | A collection of real cases with agreed correct outputs, used to test a tool |
