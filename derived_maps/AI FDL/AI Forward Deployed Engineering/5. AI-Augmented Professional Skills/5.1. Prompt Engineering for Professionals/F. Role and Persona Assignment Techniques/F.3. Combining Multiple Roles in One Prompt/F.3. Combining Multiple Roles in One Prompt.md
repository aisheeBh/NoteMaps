# F.3. Combining Multiple Roles in One Prompt

A council's benefits team drafts a notice on a change to eligibility rules. The draft is accurate but reads like a legal memorandum, so the team asks the model, in one pass, to play a benefits officer who is also a plain-language editor. The reply is clear and short, but the two caveats the team needed have disappeared. Run as a sequence, with a reviewer before an editor and a check at the end, the same roles keep both the caveats and the plain English (illustrative).

> **Definition — Role set:** two or more roles stated in one prompt, each with a defined job, applied together in a single pass.

> **Definition — Role sequence:** roles applied one after another, where each step works on the output of the step before and has its own prompt and its own check.

**Why it matters**

- Professional work often needs several perspectives at once: a drafter who writes, a reviewer who tests, an editor who clarifies, and someone who asks what the reader needs.
- Roles can conflict. A single pass settles the conflict silently, and the result is often decided by whichever instruction carries most weight, not by the author's choice.
- Each added role is another variable. The published evidence on personas concerns single roles, and it shows that their effects are hard to predict (Zheng and colleagues, 2024). Combinations should therefore be treated as untested until they have been measured.
- An extra role can look as if it has done work when its contribution cannot be seen in the output. Visibility has to be checked, not assumed.

---

## Three Ways to Combine Roles

### One role with several lenses

- One role is asked to weigh more than one perspective, such as "a benefits officer who weighs both the applicant's position and the council's".
- It is cheap and quick, because it needs one pass and one prompt.
- The lenses often blur. One perspective tends to dominate, and the others become decoration.

### Parallel roles in one prompt

- Each role writes a labelled part of the same reply.
- Each role's contribution is visible, because it has a part of its own.
- The parts can repeat or contradict one another, and the final synthesis is rarely checked.

### Sequential roles

- Each role works on the output of the one before, in its own step.
- Each step has one job, and its output can be inspected before the next step begins.
- The cost is more calls and more review time. Errors can pass forward, and a later step can overwrite earlier work.

**Table 1.** Three ways of combining roles, with the strength and the main risk of each.

| Pattern | Strength | Main risk |
|---|---|---|
| One role with several lenses | One pass, quick and cheap | One perspective dominates; the others are lost |
| Parallel roles in one prompt | Each contribution is labelled and visible | Parts repeat or contradict, and the join is unchecked |
| Sequential roles | Each step has one job and can be checked | More calls, and later steps can overwrite earlier work |

**Figure 1.** Three patterns for combining roles: one role with lenses, parallel parts and a sequence (schematic).

![Figure 1. Three patterns for combining roles: one role with lenses, parallel parts and a sequence (schematic)](fig-F3-combination-patterns.svg)

---

## Ordering Roles in a Sequence

The order of roles matters, because each step changes what the next one receives. A workable default is draft, review, edit, then check.

1. **Draft first.** The drafter produces a complete text from the brief, without the constraints of the other roles.
2. **Review second.** The reviewer lists unsupported claims and missing caveats, referring to the draft.
3. **Edit third.** The editor rewrites for clarity and must keep every item the reviewer raised.
4. **Check last.** A separate checking step confirms that each reviewer item is still present in the final text.

- **Why this order:** the editor should change content that has already been reviewed. If the editor comes first, the review then examines text that has already been reshaped, and the reviewer's findings may not survive the editing.
- **Why the check is separate:** the editor's job is to reduce and simplify, so it is the step most likely to remove what the reviewer added. The check should not be left to the step that causes the risk.

**Figure 2.** A sequence of roles with a check that returns the text when a reviewer item is missing.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    D["1. Drafter<br/>complete draft from the brief"]
    R["2. Reviewer<br/>lists unsupported claims and missing caveats"]
    E["3. Editor<br/>clarifies and shortens, keeping every item"]
    K{"4. Are all reviewer items<br/>still present?"}
    F["Final text<br/>checked against the brief"]
    B["Return to the editor<br/>with the missing items named"]

    D ==> R ==> E ==> K
    K -- "all present" --> F
    K -- "missing" --> B
    B -.-> E

    class D key
    class R accent
    class E key
    class K caution
    class F good
    class B detail
```

### Worked example (illustrative): an eligibility notice

- **One pass:** the prompt combined a benefits officer with a plain-language editor.
  - Reply: clear and short, and the change was explained well.
  - Missing: the two caveats the team needed, on backdated claims and on the transition period.
- **Sequence:**
  1. The drafter produced the notice from the policy summary.
  2. The reviewer added the two caveats and flagged one date as unsupported by the policy text.
  3. The editor shortened the sentences and kept both caveats, in plainer words.
  4. The check found that one caveat had been dropped in editing, and that the flagged date had been removed rather than sourced. Both were restored.
- **Conclusion:** the sequence kept the editor's clarity without losing the reviewer's content, and the check caught a loss that the editor had not noticed.

> **Watch out:** the last role's output is what the reader sees. An earlier role is visible only if its items survive into the final text.

---

## Conflicts Between Roles

Roles conflict when they ask for opposite things. The common cases are:

- caveats versus brevity;
- caution versus speed;
- legal precision versus plain English;
- the organisation's position versus the reader's interest.

In a single pass, the model settles these conflicts in ways the author did not choose. A professional makes the decision instead, and writes it into the prompt.

- **Name the conflict** in the prompt, so that both roles know it exists.
- **State a precedence rule** that says which requirement wins, and when.
- **Name a minimum** that no role may drop, such as a legal requirement or a safety warning.

**Figure 3.** Deciding how to handle a conflict between two roles.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    X{"Do two roles ask for<br/>opposite things?"}
    K["Keep each role's job bounded<br/>and check the joins"]
    Y["Name the conflict in the prompt<br/>and state a precedence rule"]
    Z{"Is one requirement a legal<br/>or safety minimum?"}
    M["That minimum takes precedence<br/>and the other role adapts"]
    N["Ask for both in separate labelled parts<br/>and keep each intact"]

    X -- "no" --> K
    X -- "yes" --> Y ==> Z
    Z -- "yes" --> M
    Z -- "no" --> N

    class X,Z key
    class K good
    class Y accent
    class M caution
    class N detail
```

> **Key point:** a precedence rule is a decision made by a person. The model cannot make it on the organisation's behalf, and it will not reliably infer one.

---

## Bounding Each Role

Combining roles works only when each role is kept small enough to be checked.

- **One job per role,** defined as an output. "Lists the unsupported claims in the draft" is a job; "reviews the text" is not.
- **Two or three roles per pass.** Beyond that, few roles are likely to remain visible in the output, and the output grows.
- **A stated scope.** For each role, say what it may change and what it must leave alone.
- **Labelled output.** Each role's contribution appears in a named part of the reply, so that it can be checked.
- **Precedence and minimums,** as set out above.

**Figure 4.** Which role's contribution is expected to show in which part of the reply (illustrative).

![Figure 4. Which role's contribution is expected to show in which part of the reply (illustrative)](fig-F3-contribution-matrix.svg)

---

## Checking That Each Role Shows Up

A role's contribution is visible when removing the role changes the part of the reply that it owns, and when the change matches the role's job. The test is simple to run.

- Take the same inputs and run them with all roles.
- Remove one role at a time and run again.
- Compare the part of the reply that the removed role owned.
- Check the difference against the written criteria.

If removing a role changes nothing that it owns, the role is decorative. Either remove it or rewrite its job so that its output can be seen.

**Figure 5.** The visibility test for each role in a combined prompt.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    A["1. Remove one role<br/>keep the others unchanged"]
    B["2. Run the same inputs<br/>with and without that role"]
    C{"3. Does the part the role<br/>owns change?"}
    D["Contribution visible<br/>keep the role"]
    E["Contribution absent<br/>rewrite the job or remove the role"]
    F{"4. Does the change meet<br/>the written criteria?"}
    G["Keep the role and record<br/>its job and where it shows"]
    H["Rewrite the job<br/>and test again"]

    A ==> B ==> C
    C -- "yes" --> D
    C -- "no" --> E
    D ==> F
    F -- "yes" --> G
    F -- "no" --> H
    H -.-> B

    class A,B key
    class C,F key
    class D,G good
    class E caution
    class H accent
```

> **Watch out:** a reviewer that finds nothing may be deferring rather than checking. Require it to list the items it examined and the evidence for each, including "no issue found". Perez and colleagues (2023) reported that larger models repeat back a user's preferred answer, which they call sycophancy; a review role can be pulled the same way.

> **Watch out:** every added role adds length, cost and review time. A reply that carries three roles can serve none of them well.

---

### Case study (illustrative): course descriptions at a training provider

- **Situation:** a training provider generated descriptions for twenty courses. Each description was read by prospective learners and then approved by an accreditation officer.
- **Problem:**
  - Single-pass drafts were engaging but overstated the outcomes.
  - Required accreditation statements were often missing.
- **Actions:**
  1. Set up a sequence of three roles:
     - a course designer writing for prospective learners;
     - an accreditation reviewer, listing every outcome claim that needs evidence and every required statement;
     - an editor writing in plain English within 150 words, keeping every required statement.
  2. Added a check against the list of required statements before release.
  3. Tested the sequence on five past courses, scoring each description for overstatement, required statements and length.
- **Result (illustrative):** every test description contained the required statements after the check. Overstated outcomes became rarer, although two descriptions were too short and needed a second pass.
- **Side effects:** the sequence needed more calls and more review time than a single pass, and the accreditation reviewer had to be briefed on what counted as evidence.
- **Lesson:** give each role one job and check the join. The check is the step that keeps the combination visible.

---

## Open Questions

- **How many roles can one pass carry before none is visible?**
  - The answer probably depends on the task and the model. No general threshold has been established.
- **Does a sequence always beat a single pass?**
  - A sequence costs more calls. Whether the gain justifies the cost depends on how costly an error would be.
- **How should conflicts between roles be decided when no rule is obvious?**
  - Organisations are still developing precedence rules for AI-assisted writing.
- **Can a model report reliably which role shaped which part of its reply?**
  - A self-report is a claim to test, in the same way as other accounts of how a model reached an answer.

---

## Summary

- A **role set** states several roles in one prompt; a **role sequence** applies them in order, each with its own check.
- Three patterns exist: **one role with several lenses**, **parallel roles** and **sequential roles**. Each trades cost against visibility and control.
- A sensible default order is **draft, review, edit, then check**, so that the editor changes content that has already been reviewed.
- Roles conflict over caveats versus brevity, caution versus speed and similar pairs. A professional should state a **precedence rule** and a **minimum** that no role may drop.
- Limit each role to **one job defined as an output**, with a stated scope, labelled output and no more than two or three roles per pass.
- A role's contribution is **visible** only when removing it changes the part it owns in a way that meets the criteria.
- The **last role's output** is what the reader sees. Earlier contributions survive only if the check confirms them.
- A reviewer role can be too agreeable. Require it to list the items it examined.
- The evidence on personas concerns single roles, so **combinations should be treated as untested** until they have been measured.

---

## Self-Check

1. Define a role set and a role sequence, and state the main difference between them.
2. Describe the three patterns for combining roles, and give one strength and one risk of each.
3. Why does a single pass tend to lose the caveats a reviewer has asked for?
4. Give the default order for a sequence of roles, and explain why the reviewer comes before the editor.
5. Why should the check at the end be separate from the editor's step?
6. In the eligibility example, what did the check find, and what did it show about the editor's step?
7. List four common conflicts between roles, and state what a precedence rule must specify.
8. What is a legal or safety minimum, and why should it sit outside the roles' negotiation?
9. Write a job for a reviewer role that is defined as an output, rather than as a general review of the text.
10. Describe the visibility test, step by step, for a combined prompt with three roles.
11. A reviewer role returns "no issues found" for every draft. What would you check, and what would you require from the reviewer?
12. Why does the evidence on single personas matter for a prompt that combines them?
13. In the course-description case, which role was responsible for the required statements, and how was that responsibility protected?
14. A colleague argues that adding a fourth role will improve any reply. What would you ask for before agreeing?

### Answer Key

1. A role set puts several roles into one prompt and applies them in a single pass. A role sequence applies them one after another, with each step working on the previous output and having its own check.
2. One role with several lenses: quick and cheap, but one perspective often dominates. Parallel roles: each contribution is labelled and visible, but parts can repeat or contradict and the join is rarely checked. Sequential roles: each step has one job and can be inspected, but there are more calls and later steps can overwrite earlier work.
3. The editing role tends to reduce and simplify, so caveats that seem to add length are removed when the same pass also asks for brevity. The model resolves the conflict in a way the author did not choose.
4. Draft, review, edit, then check. The reviewer comes before the editor so that the editor changes content that has already been reviewed, rather than reshaping text that the reviewer then examines.
5. The editor's job is to reduce, so it is the step most likely to remove what the reviewer added. A separate check ensures the reviewer's items are confirmed after editing, instead of relying on the step that creates the risk.
6. The check found that one caveat had been dropped during editing, and that a flagged date had been removed rather than sourced. It showed that the editor's step can silently remove reviewed content, even when the text reads well.
7. Caveats versus brevity; caution versus speed; legal precision versus plain English; the organisation's position versus the reader's interest. A precedence rule must say which requirement wins, and in which circumstances.
8. A legal or safety minimum is a requirement that must appear in the reply whatever the roles prefer, such as a mandatory warning. It sits outside negotiation so that no role can trade it away for style or brevity.
9. For example: "Lists each factual claim in the draft that is not supported by the supplied policy text, with the paragraph where it appears." This defines an output that can be checked.
10. Remove one role, keeping the others unchanged. Run the same inputs with and without it. Check whether the part the role owns changes. If it does, check whether the change meets the written criteria. If not, rewrite the role's job and test again.
11. Check whether the reviewer lists the items it examined and the evidence for each, and whether the drafts contain any issues that a human reviewer would find. Require the reviewer to show its checks, including why no issue was found. The reviewer may be deferring to the draft, which is the agreeable pattern that sycophancy describes.
12. The studies on single personas show that their effects are hard to predict. Combining roles adds more variables, so the combination should be measured as a whole, not assumed to be the sum of its parts.
13. The accreditation reviewer was responsible for listing the required statements. The responsibility was protected by the separate check against the list before release, which the editor could not override.
14. Ask for evidence that the fourth role changes a part of the reply that it owns, with criteria and a comparison against the existing sequence. Also ask whether the extra length and cost are justified, since each role adds a variable and reduces the visibility of the others.

## Glossary

| Term | Meaning |
|---|---|
| Bounded role | A role with one job defined as an output and a stated scope. |
| Contribution visibility | The degree to which a role's effect can be seen in the part of the reply it owns. |
| Minimum | A requirement that no role may drop, such as a legal or safety statement. |
| Precedence rule | A stated decision on which requirement wins when two roles conflict. |
| Role lens | One perspective that a single role is asked to weigh. |
| Role sequence | Roles applied one after another, each working on the previous output. |
| Role set | Several roles stated together in one prompt and applied in one pass. |
| Sycophancy | A tendency for a model's answer to move toward the view the user appears to hold. |
| Visibility test | Removing one role and comparing the part it owns to see whether its contribution is real. |
