# E.5. Conditional Branching in Prompt Flows

A hospital's patient-access team receives messages from patients about appointments, test results, billing and medication questions. A single prompt that handles all four well is hard to write, because each kind of message needs different facts, different limits on what may be said, and different escalation. The team split the work so that a first step labels each message and a second step, chosen by that label, answers it with the instructions for that kind of message.

A medication question now goes to a prompt that is forbidden from advising on doses and must route to a nurse, while a billing question goes to a prompt with access to the account summary.

The pattern is a **branch**: the flow chooses one of several paths according to a result produced earlier in the chain.

The design question is not only how to classify messages, but what happens when the classification is wrong. How branches are designed, where they go wrong and how they are tested are covered below.

> **Definition — Conditional branching:** a control structure in a prompt flow in which the output of one stage selects which of several subsequent stages runs.

**Why it matters**

- Distinct categories of input often need different instructions, sources and limits, and one prompt that tries to cover them all tends to serve none of them well.
- A branch lets each path be specialised, tested and changed without disturbing the others.
- A poorly designed branch sends work to the wrong specialist, and the error is then carried through a path that is internally consistent but wrong for the case.

---

## Anatomy of a Branch

- **Router** — the stage that examines the input and returns one label from a fixed set.
- **Branch** — a path of one or more stages specialised for a label.
- **Default or unclear route** — the path for inputs the router cannot place with confidence.
- **Join** — the point, if any, where branches reconverge into a common stage.
- **Guard** — a rule that prevents a branch from running when its preconditions are not met, such as a missing account identifier.

Anthropic's post "Building Effective Agents", published on 19 December 2024, describes routing as classifying an input and directing it to a follow-up task for that class. The post says the pattern works well for complex tasks where there are distinct categories that are better handled separately.

**Figure 1.** A router with specialist branches and an explicit unclear route (schematic; category names are illustrative).

![Figure 1. A router with specialist branches and an explicit unclear route](fig-E5-router-unclear.svg)

> **Key point:** the router is a classifier, and every classifier has errors. A branch design is only as good as its handling of those errors.

---

## Deciding What the Router Uses

Not every decision needs a model. The choice between a rule and a model-based router depends on how the categories are defined.

**Figure 2.** Choosing between rule-based and model-based routing.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    Q1{"Can the category be<br/>defined by fields or keywords?"}
    Q2{"Does the category depend on<br/>meaning or tone?"}
    Q3{"Are errors in this decision<br/>costly and hard to reverse?"}
    RULE["Use a deterministic rule<br/>with a tested fallback"]
    MODEL["Use a model router<br/>with a fixed label list"]
    BOTH["Use a rule first,<br/>then a model for the rest"]
    HUM["Add a human check for<br/>every branch that is costly"]

    Q1 -- "yes" --> RULE
    Q1 -- "no" --> Q2
    Q2 -- "yes" --> MODEL
    Q2 -- "no" --> Q3
    Q3 -- "yes" --> HUM
    Q3 -- "no" --> BOTH
    MODEL ==> Q3

    class Q1,Q2,Q3 key
    class RULE good
    class MODEL detail
    class BOTH accent
    class HUM caution
```

- **Rules** are predictable and cheap, but they break on paraphrase. A keyword "refund" misses "I'd like my money back".
- **Model routers** handle meaning, but their labels can drift between versions and their errors are harder to predict.
- **Hybrid designs** use a rule for the obvious cases and send the rest to a model. Their weakness is the boundary between the two, which must itself be tested.

> **Watch out:** a rule for a high-cost category must not be used alone if it can miss paraphrases. A missed urgent message is more serious than a misfiled routine one.

---

## The Cost of a Wrong Branch

Routing errors are not equal. The direction of the error matters as much as its frequency.

**Figure 3.** The cost of a misroute depends on whether the item was urgent and which path received it (schematic).

![Figure 3. The cost of a misroute depends on whether the item was urgent and which path received it](fig-E5-misroute-cost.svg)

- Sending a routine item to the urgent path wastes effort.
- Sending an urgent item to the routine path can cause harm, and it may not be discovered until the item has waited.
- Designs therefore protect the urgent direction, with stricter thresholds, extra checks, or a default that escalates rather than files.

**Table 1.** Two router designs compared on the attributes that matter for a professional team.

| Attribute | Single broad router | Router with narrow categories and an unclear route |
|---|---|---|
| Handling of ambiguous items | Forced into the nearest category | Routed to review, with the reason recorded |
| Testing | One large test set, hard to attribute | Each branch tested on its own examples |
| Change control | A change in one label affects every path | A change affects only the branch concerned |
| Typical failure | Quiet misfiling of hard cases | Growing review queue when categories are too narrow |

---

## Confidence and Thresholds

- A router may return a confidence value, a probability or a self-reported certainty. Such values are useful only if they have been calibrated against known outcomes.
- An uncalibrated confidence score is a second opinion from the same model, and it can be as wrong as the label.
- A practical alternative is to require agreement: two independent prompts, or one prompt and a rule, must agree before an item leaves the unclear route.
- Where a threshold is used, its value should be chosen from test data and reviewed when the input changes.

> **Watch out:** a threshold tuned on last year's items will drift as the mix of incoming items changes. Re-test the router when the input population changes, not only when the prompt changes.

---

## Worked Example (illustrative): Routing Patient Messages

- **Situation:** a regional hospital receives patient messages through a portal. Four categories are agreed: appointments, billing, test results and medication.
- **Design:**
  1. A rule checks for words associated with urgent symptoms, such as chest pain or breathing difficulty. Any match goes straight to a clinician, before any model step runs.
  2. A model router labels the remaining messages with one of the four categories or "unclear".
  3. Each category has its own prompt. The medication prompt is restricted to information approved by the pharmacy and must route dosage questions to a nurse.
  4. "Unclear" messages go to a human queue with the model's label recorded for information.
- **Testing:** each branch was tested on its own examples, including paraphrased and misspelt messages. The urgent rule was tested on phrases chosen to evade it.
- **Result (illustrative):** the urgent rule was never bypassed in the test set, because it ran before the model. Some medication messages were labelled "unclear" and went to a nurse, which the team accepted as the safer error.
- **Lesson:** the branch design allocated the most serious errors to the safest path. The router's accuracy mattered less than its direction of failure.

---

## Branches Must Be Tested Separately and Together

- **Each branch** is tested on examples that belong to its category, measuring whether its output meets its own criteria.
- **The router** is tested on examples across all categories, including ambiguous and out-of-scope items, with each misroute recorded in both directions.
- **The whole flow** is tested end to end, to check that every path, including the default path, is reachable and that each join receives the output it expects.
- **Unreachable paths** are a common defect. A branch that no test reaches may be broken in ways nobody has seen.

**Figure 4.** The sequence of one message through a router with a rule and an unclear route (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant M as Incoming message
    participant R as Urgent rule
    participant C as Model router
    participant S as Specialist prompt
    participant H as Human queue
    M->>R: Check for urgent phrases
    alt Urgent phrase found
        R-->>H: Send to clinician immediately
    else No urgent phrase
        R->>C: Label with fixed list or unclear
        alt Label is a known category
            C->>S: Run specialist for that label
            S-->>H: Draft reply for staff approval
        else Label is unclear
            C-->>H: Queue with label recorded
        end
    end
```

**Figure 5.** Sensitivity of routing to the wording of a message (schematic of the method, not of results).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    A["Labelled test items"]
    P["Paraphrase each item<br/>several ways, same meaning"]
    R["Route every variant"]
    D{"Same label for all<br/>variants of an item?"}
    OK["Item is stable"]
    FX["Item is fragile:<br/>review the wording and the label list"]

    A ==> P ==> R ==> D
    D -- "yes" --> OK
    D -- "no" --> FX

    class A,P,R key
    class D accent
    class OK good
    class FX detail
```

> **In practice:** a set of paraphrases for each test item is a cheap way to find fragile labels before users do.

---

## Ownership and Change Control

- Each branch should have a named owner who answers for its instructions, its test set and its failures.
- A change to one branch's prompt should be released with the router's test results, because a branch change can alter which items reach it only indirectly, through shared labels or shared examples.
- Keep the label list in one place. When a label is renamed, every prompt, example and test that mentions it must change together, or the router and its branches will disagree silently.
- Record the date and reason for each change to a branch, so that a sudden rise in review-queue items can be traced to a change rather than to the input.
- When a new category is proposed, first ask whether an existing branch can serve it with a small change to instructions. A new branch is justified only when the instructions, sources or limits differ in a way that an existing branch cannot cover.

## Common Faults

- **Overlapping categories** — two labels cover the same kind of message, so the router alternates between them.
- **Missing default** — an item that matches no label has no path and is dropped.
- **Hidden branching** — a prompt inside a branch quietly decides whether to proceed, bypassing the router's record.
- **Branch explosion** — every new category adds a prompt, a test set and a maintenance task. Merge categories that are handled the same way.
- **Stale labels** — the label list is changed in one place but not in the router's examples.

---

## Open Questions

- **How should a branch be evaluated when the categories themselves are uncertain?**
  - Labels that experts disagree on make accuracy hard to define. Agreement studies for categories in professional text are limited.
- **Do model routers stay stable across model updates?**
  - Labels and their boundaries may move when a model changes. The evidence is largely anecdotal.
- **What is the right number of branches?**
  - Fewer branches are easier to test but each must serve more needs. No general rule has been established.

---

## Summary

- A **branch** selects one path according to a result produced earlier; a **router** produces the label.
- Use **specialist prompts** where categories differ in instructions, sources or limits.
- Choose between **rules**, **model routers** and **hybrids** according to how the categories are defined and how costly errors are.
- Always provide an **unclear route** and a **default** so that no item is dropped.
- Protect the **direction** of error that is most costly, using precedence, stricter thresholds and human review.
- Confidence values are useful only if calibrated; **agreement** between methods is often a sturdier signal.
- Test **each branch**, the **router** with paraphrases, and the **whole flow**, including every path that could be reached.

---

## Self-Check

1. Define conditional branching and name the four parts of a branch design.
2. What does Anthropic's 2024 guidance say routing is for, and when does it work well?
3. Why is a keyword rule risky for a high-cost category?
4. Explain why a misroute in one direction can be more serious than a misroute in the other.
5. A router returns a confidence of 0.9 for a wrong label. What does this show about self-reported confidence?
6. Describe the advantage of an explicit unclear route over a forced choice.
7. When would you choose a hybrid design, and what is its main weakness?
8. Why should the urgent rule run before any model step in the hospital example?
9. A team adds three new categories and a separate prompt for each. What faults should they check for?
10. Design a paraphrase test for one category of customer complaint.
11. An unreachable path is found in the final test. Why is this a serious finding, even if no user has yet reached it?
12. Propose how a team would decide whether a model router's labels have drifted after a model update.

### Answer Key

1. Conditional branching is a control structure in which one stage's output selects which later stage runs. The four parts are the router, the branches, the default or unclear route and, where used, the join and the guards.
2. It classifies an input and directs it to a specialised follow-up task. It works well for complex tasks where distinct categories are better handled separately.
3. A keyword may miss paraphrases, so a high-cost case phrased differently will go to the wrong path without any visible error.
4. A routine item sent to the urgent path wastes effort. An urgent item sent to the routine path can cause harm and may not be discovered until it has waited.
5. A high self-reported confidence can accompany a wrong label. Confidence must be calibrated against known outcomes before it can guide decisions.
6. An explicit unclear route keeps ambiguous items visible and sends them to a person, rather than forcing a guess that will be treated as reliable.
7. A hybrid suits cases where a rule covers the obvious items and a model handles the rest. Its weakness is the boundary between the two, which can route the same item differently depending on which side it falls.
8. The urgent rule protects the highest-cost direction of error. Running it first means no model output can bypass it.
9. Overlapping categories, a missing default, hidden branching inside prompts, the growing cost of testing and maintaining many prompts, and stale labels in examples.
10. Choose a representative complaint. Write several paraphrases with the same meaning, including informal, misspelt and indirect versions. Route all of them and check that they receive the same label; items that do not are fragile.
11. The path cannot be used, so its prompt has never been exercised, and it may fail when a real item finally reaches it. Unreachable paths are defects that are easy to miss in production.
12. Keep a fixed reference set of labelled items, re-run the router after the update, and compare labels with the earlier results. Investigate any change in labels on items whose category has not changed.

---

## Glossary

| Term | Meaning |
|---|---|
| Branch | A path of stages specialised for one label. |
| Conditional branching | A control structure in which an earlier output selects the next stage. |
| Default route | The path taken when no other route applies. |
| Guard | A rule that prevents a branch from running when its preconditions are unmet. |
| Model router | A model stage that returns one label from a fixed list. |
| Router | The stage that examines an input and selects a branch. |
| Unclear route | A path for items the router cannot place with confidence, usually to a person. |
