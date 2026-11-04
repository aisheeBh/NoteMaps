# L.1. Scaling Prompts from Individual to Team

A prompt that gives an account manager excellent meeting summaries is shared with a colleague in the team's workspace. The colleague gets weak results. The original author had been silently adding a date range, a house style and the names of three internal systems each time, and none of this was in the text that was shared. Scaling a prompt is not copying text. It means moving the knowledge that made the prompt work, along with the text, to people who did not write it.

> **Definition — Scaling a prompt:** moving a prompt from one person's use to shared use by several people, so that results stay consistent, the knowledge behind the prompt survives, and the people using it need not have written it.

**Why it matters**

- A prompt that works for one person is an observation about that person's inputs, checks and habits as much as about the prompt itself.
- Teams multiply both the benefit and the variation. Each new user brings different material, different expectations and different ways of judging a good output.
- When a prompt fails for a colleague, the failure is often invisible to the author, who never knew which of their habits was doing the work.
- Shared prompts become shared responsibility. Someone must be accountable for them when other people rely on their outputs.

---

## What a Personal Prompt Quietly Depends On

Most personal prompts rest on more than their visible text. Before a prompt can be shared, its hidden dependencies must be found.

- **Tacit context** — what the author knows about the data, the audience and what a good answer looks like.
  - *e.g.* the author knows that a client's "Q3" means the client's fiscal quarter, which ends in August.
- **Unwritten corrections** — changes made after earlier failures, kept in memory rather than in the prompt.
  - *e.g.* the author always adds "do not state a figure unless it appears in the minutes" because the first version once invented one.
- **Personal settings** — the tool, model version, sampling options and any background pasted in each time.
  - *e.g.* a summary that is only reliable when the author pastes the last three meetings' notes first.
- **Habits of phrasing** — wording the author stopped noticing because it became routine.
  - *e.g.* always placing the decision required at the end of the request.

> **Key point:** before scaling, ask what the prompt needs that is not written in it. The answers are the knowledge that must be transferred.

> **Watch out:** "it works for me" describes one person's inputs, judgement and settings. It is not evidence that the prompt will work for anyone else.

**Worked example (illustrative): a meeting-summary prompt moves from one account manager to six**

1. **Collect the author's own versions** — the last twenty prompts actually used, including the pasted material and the edits made after each output.
2. **Mark the hidden parts** — highlight every addition the author made that is not in the shared text, such as the fiscal calendar, the house style and the rule about figures.
3. **Write each hidden part down with its reason** — "Fiscal Q3 ends in August because the client's year starts in September."
4. **Test the bare prompt** — run the shared text, unchanged, on five meetings the author has already summarised well.
5. **Compare and close the gap** — each difference is either a missing part of the prompt, a missing input, or a judgement the team must make explicitly.
- **Conclusion:** the prompt that was shared at the start missed three of the eleven hidden parts. The team's version was longer, but it did not depend on one person's memory.

---

## Where Variation Between Authors Comes From

When several people use one prompt, outputs differ for reasons that have little to do with the wording. Four sources recur.

- **Different inputs** — people select different material, cut it differently or paste in different versions of a document.
- **Different checking** — some users read every output closely and others accept summaries as written.
- **Different interpretation** — a vague term such as "material risk" means something different to a lawyer, a finance analyst and a project manager.
- **Different tools and settings** — the same prompt run in two tools, or on two model versions, can yield different output.

**Figure 1.** Four sources of variation between users of one shared prompt, and the point at which each one changes the output.

![Figure 1. Four sources of variation between users of one shared prompt, and the point at which each one changes the output](fig-L1-variation-sources.svg)

Field evidence suggests that these differences matter in practice. In a pre-registered field experiment with 758 consultants, the Boston Consulting Group and Harvard Business School team found that the effect of AI depended on the task.

**Study card — Dell'Acqua, Mollick and colleagues (2023), "Navigating the Jagged Technological Frontier" (Harvard Business School working paper)**

- **Design:** 758 consultants were randomly assigned to three conditions: no AI, GPT-4, or GPT-4 with a prompt-engineering overview. The tasks included some inside and some outside the range where the tool was reliable.
- **Results inside the frontier:** consultants using AI completed 12.2% more tasks, 25.1% faster, with higher quality.
- **Results outside the frontier:** on a task the tool could not handle reliably, consultants using AI were 19% less likely to produce correct solutions than those without AI.
- **Lower-skilled consultants** gained more from AI inside the frontier than higher-skilled consultants did.
- **Significance for teams:** the same prompt can help one group and mislead another, depending on what the task requires and how closely users check the result.
- **Caveat:** the study examined one firm's consultants and a fixed set of tasks; its results do not establish the size of effects in other organisations.

> **Key point:** a shared prompt does not standardise the task. Each user still decides which tasks suit it, and the team must define those boundaries.

---

## Tacit Knowledge and How to Make It Explicit

Tacit knowledge is what people know and cannot easily say. In a shared prompt it is the most dangerous gap, because it is invisible to everyone except its holder.

- **Interview the author** — ask what would make the output unusable, what the author checks first, and which earlier results disappointed them.
- **Keep a failure log** — record each output that was wrong or unhelpful, what was wrong with it, and what change fixed it.
  - *e.g.* "Summary attributed a commitment to the wrong party; fixed by asking for speaker names to be kept with each action."
- **Annotate the examples** — every example in a prompt should carry a short reason for its inclusion, so that later editors do not remove the feature that the example was there to show.
- **Record the boundaries** — write down what the prompt cannot do, which inputs it should not receive, and which decisions it must not inform.

> **Remember:** a failure log is the cheapest way to transfer tacit knowledge, because each entry is a correction that a future user would otherwise discover the hard way.

**Watch out:** the author may not be able to describe their own practice accurately. Observe the author at work as well as interviewing them, and test their claims against the outputs they produce.

---

## Handover Between People

A prompt changes hands when its author moves, changes role or leaves. The handover is where most tacit knowledge is lost.

- **Name the new owner before the handover** — a prompt without a named owner decays, because nobody is accountable for its results.
- **Walk through the failure log together** — the new owner should understand not only what the prompt does but why each part is there.
- **Run a live test together** — the outgoing and incoming owners run the prompt on a set of inputs and compare the outputs, so that the difference in judgement becomes visible.
- **Shadow for a period** — the previous author stays available for questions while the new owner uses the prompt on real work.
- **Record the date of handover** — outputs produced before and after may need different treatment during any later audit.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant OA as Outgoing author
    participant IO as Incoming owner
    participant FL as Failure log
    participant TS as Shared test set
    OA->>IO: Hands over prompt and hidden context
    OA->>FL: Shares corrections and their reasons
    IO->>TS: Runs the prompt on agreed inputs
    OA->>IO: Compares outputs on the same inputs
    IO->>FL: Adds disagreements as new entries
    IO-->>OA: Confirms ownership with a dated note
```

**Figure 2.** Handover of a shared prompt, with the failure log and test set carrying the knowledge that the outgoing author holds.

---

## Shared Test Sets

A team prompt needs a test set that belongs to the team, not to any individual. The test set is what allows a change made by one person to be judged by another.

- **Contents** — typical cases, awkward cases and known failures, drawn from the failure log.
- **Contribution** — each member adds cases from their own work, with the reason the case matters.
- **Versioning** — the test set changes deliberately, with a record of additions and removals, so that results from different versions can be compared.
- **Ownership** — one named person keeps the set consistent and resolves disputes about what a correct answer is.
- **Confidentiality** — test cases built from real work may contain personal or restricted data, and must be held under the rules that govern the source material.

> **In practice:** teams that share a test set discover disagreements about the right answer quickly. Those disagreements are usually the most valuable output of scaling, because they expose the criteria that nobody had written down.

---

## Roles Around a Team Prompt

Four roles recur in teams that share prompts. One person may hold more than one role in a small team, but the roles should stay distinct.

- **Author** — writes the first version and the first test cases.
- **Reviewer** — checks changes against the agreed criteria, not against personal style.
- **Owner** — is accountable for the prompt, its version history and its results in use.
- **Users** — run the prompt, report failures through a defined route and follow the agreed review rules.

**Figure 3.** Roles in a team prompt and the flow of changes between them.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    O["Owner<br/>accountable for version and results"]
    A["Author<br/>drafts changes"]
    R["Reviewer<br/>checks against agreed criteria"]
    U["Users<br/>run the prompt and report failures"]
    F["Failure report<br/>defined route"]
    M["Released version<br/>logged with owner name"]

    A ==> R
    R -- "approved" --> M
    R -- "not approved" --> A
    U --> F
    F ==> O
    O -- "decides on change" --> A
    M ==> U

    class O core
    class A,R key
    class U detail
    class M good
    class F caution
```

> **Watch out:** when one person is author, reviewer and owner of the same prompt, nobody checks their changes. Small teams can combine roles, but the review step must still happen and be recorded.

---

## How Good Practice Spreads

Scaling is also a way of spreading practice from strong users to others. Evidence from a field study of customer support work shows how large the effect can be, and where it falls.

**Study card — Brynjolfsson, Li and Raymond (2023; Quarterly Journal of Economics 2025), "Generative AI at Work"**

- **Design:** a generative AI conversational assistant was rolled out in a staggered way across 5,179 customer support agents, so that performance could be compared between agents who had and had not yet received access.
- **Results:** issues resolved per hour rose by about 14% on average. Novice and low-skilled workers gained about 34%. Experienced and highly skilled workers saw minimal gains.
- **Mechanism suggested by the authors:** the assistant appears to spread the practices of stronger workers, so newer staff move faster along the learning curve.
- **Caveat:** the measure was issues resolved per hour. A team should not assume that a speed gain carries the same gain in every dimension of quality.

> **Key point:** the most valuable thing to spread may be the practice of the best users, captured explicitly as prompts, test cases and failure logs, rather than left to informal imitation.

**Figure 4.** Average gain in issues resolved per hour in the customer support study, by worker group (schematic; values as reported for the study, not plotted from raw data).

![Figure 4. Average gain in issues resolved per hour in the customer support study, by worker group (schematic; values as reported for the study, not plotted from raw data)](fig-L1-practice-spread.svg)

> **Watch out:** spreading a prompt also spreads its faults. If the best user has a blind spot, a shared prompt copies that blind spot to everyone who uses it. Shared prompts need the same review as shared code.

---

## Scaling Stages

A shared prompt passes through recognisable stages. Skipping a stage usually shows up later as a failure that is hard to diagnose.

- **Personal use** — the author finds a version that works for their own material.
- **Capture** — the hidden context, failure log and first test cases are written down.
- **Shared test** — the prompt is run by someone else, on a set that includes awkward cases.
- **Team release** — a named owner releases a version with its test results and boundaries.
- **Maintenance** — changes, model updates and new failures are handled through the same route.

**Figure 5.** The stages a prompt passes through when it moves from one author to a team.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    P["Personal use<br/>one author, one set of inputs"]
    C["Capture<br/>hidden context and failure log"]
    T["Shared test<br/>another person runs the prompt"]
    Q{"Do outputs agree<br/>on the agreed cases?"}
    R["Team release<br/>named owner and version"]
    M["Maintenance<br/>changes and new failures"]

    P ==> C ==> T ==> Q
    Q -- "yes" --> R ==> M
    Q -- "no" --> C
    M -. "new failures return to capture" .-> C

    class P detail
    class C key
    class T accent
    class Q key
    class R good
    class M core
```

---

## Deciding Whether a Prompt Is Ready to Share

Readiness is a judgement made against stated criteria, not a feeling that the prompt has become good.

- **The prompt runs unchanged** — a colleague with no access to the author's context reaches usable outputs on the agreed cases.
- **Hidden context is written down** — every addition the author made is in the shared text or in a documented input.
- **Boundaries are stated** — the prompt says which inputs and decisions it is not for.
- **An owner is named** — a person accepts responsibility for changes and for results in use.

**Figure 6.** Deciding whether a prompt is ready for team use.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S["Candidate prompt<br/>from one author"]
    Q1{"Does it run unchanged<br/>for a colleague?"}
    Q2{"Is all hidden context<br/>written down?"}
    Q3{"Are boundaries and<br/>exclusions stated?"}
    Q4{"Is a named owner<br/>willing to accept it?"}
    G["Ready for team use<br/>logged with version"]
    H["Not ready<br/>return to capture"]

    S ==> Q1
    Q1 -- "yes" --> Q2
    Q2 -- "yes" --> Q3
    Q3 -- "yes" --> Q4
    Q4 -- "yes" --> G
    Q1 -- "no" --> H
    Q2 -- "no" --> H
    Q3 -- "no" --> H
    Q4 -- "no" --> H

    class S,Q1,Q2,Q3,Q4 key
    class G good
    class H caution
```

---

## Case Study (illustrative): Scaling a Claims Note Summary at Harbour Lane Insurance

- **Situation:** Harbour Lane Insurance (illustrative) is a regional motor insurer with about 300 claims handlers. One senior handler built a prompt that turned call notes into a structured claim summary, and it was highly regarded within her own team.
- **Problem:**
  - Other teams used the prompt and produced summaries with missing fields.
  - Two summaries were sent to customers with the wrong policy excess.
  - The original author was moved to a new product line within a month.
- **Diagnosis:**
  - The author had been adding the current excess table, a rule about the order of fields, and a reminder to flag any mention of injury. None of this was in the shared text.
  - No failure log existed, so the original reasons for each part of the prompt were unknown.
  - Nobody was named as owner after the author moved.
- **Actions:**
  1. The team interviewed the author and recorded her hidden context, with a reason for each item.
  2. A failure log was built from six months of corrected summaries.
  3. A shared test set of forty calls was assembled, including calls with injury mentions and recent excess changes.
  4. A named owner in the claims standards group was appointed, with a reviewer in each team.
  5. The excess table was removed from the prompt and supplied as a dated input, so that changes to it no longer required a prompt change.
- **Result (illustrative):** within two review cycles, summaries from the three teams agreed on the forty-call test set, and the injury flag was caught in every test case where it applied.
- **Side effects / caveats:** the shared test set took three weeks to build, and the review step added time to each change. The test set also needed updating when the claims system changed its fields.
- **Lesson:** the value of scaling came from making the author's hidden knowledge explicit and giving the prompt an owner, rather than from rewording the text.

---

## Open Questions

- **How much hidden context can be made explicit?**
  - Some of an expert's judgement resists description. Teams do not yet know how reliably tacit knowledge can be captured through interviews and failure logs.
- **Does a shared prompt keep its quality when the people using it change?**
  - Evidence on team turnover and prompt performance is limited, and it is not clear how often shared prompts need re-capture.
- **Should the strongest users' practice be copied, or should teams design for the average user?**
  - The field evidence suggests that strong practice spreads, but the conditions under which spreading helps rather than homogenises are not established.

---

## Summary

- **Scaling** moves a prompt and the knowledge behind it from one author to a team; text alone is not enough.
- **Hidden dependencies** include tacit context, unwritten corrections, personal settings and habits of phrasing.
- **Variation between users** comes from different inputs, checking, interpretation and tools, and the Dell'Acqua study showed that the effect of AI depends on the task.
- **Failure logs, annotated examples and recorded boundaries** make tacit knowledge explicit.
- **Handover** needs a named owner, a live test and a dated record.
- **Shared test sets** belong to the team and are versioned; their disagreements reveal unwritten criteria.
- **Roles** of author, reviewer, owner and users should remain distinct even in small teams.
- **Good practice spreads:** in the customer support study, gains were largest for novices, and the authors suggest the tool spread the practices of stronger workers.
- **Readiness** is a judgement against stated criteria: the prompt runs unchanged, its context is written down, its boundaries are stated and an owner accepts it.

---

## Self-Check

1. Define scaling a prompt and explain why copying the text is not enough.
2. Name four kinds of hidden dependency a personal prompt may have, with an example of each.
3. What did the Dell'Acqua and colleagues study find about results inside and outside the tool's reliable range, and why does that matter for a shared prompt?
4. Why is a failure log an efficient way of transferring tacit knowledge?
5. An author says, "It works for me, so it is ready." Give three reasons this is insufficient.
6. Describe the steps of a handover that keeps the knowledge held by the outgoing author.
7. Why should a shared test set be owned by the team rather than by one person, and what should happen when two reviewers disagree about the right answer?
8. A team has one person who is author, reviewer and owner of a prompt. What risk does this create, and what minimal change would reduce it?
9. In the customer support study, which group gained most, and what did the authors suggest as the mechanism?
10. What caveat applies to describing the customer support result as a gain in overall quality?
11. A prompt passes a test on the author's own cases but fails on a colleague's. Which stage of the scaling process should the team return to, and why?
12. Explain why the excess table in the insurance case was moved from the prompt into a dated input.

### Answer Key

1. Scaling means moving the prompt and its hidden knowledge to people who did not write it. Copying the text leaves behind the context, corrections and settings that made it work, so other users obtain different results.
2. Tacit context (for example, a client's fiscal calendar); unwritten corrections (a rule added after an invented figure); personal settings (pasted background or a specific tool version); habits of phrasing (where the decision is placed in the request).
3. Inside the frontier, consultants using AI completed 12.2% more tasks, 25.1% faster, with higher quality. Outside it, they were 19% less likely to produce correct solutions. A shared prompt can therefore help on some tasks and mislead on others, so the team must define which tasks it is for.
4. Each entry records a correction and its reason, which a future user would otherwise have to rediscover through a failed output. It is cheap to keep and directly reusable.
5. The author may have hidden context that others lack; the author's judgement about outputs may differ from the team's criteria; and no independent test has been run. Readiness needs an unchanged run by someone else on agreed cases.
6. Name the new owner first; walk through the failure log together; run a live comparison on the same inputs; let the previous author shadow for a period; record the date of handover.
7. Ownership by one person makes the test set depend on that person's view and leaves it fragile when they move. When reviewers disagree, the disagreement should be recorded, the criterion clarified and the test case updated or annotated, rather than resolved by the strongest voice.
8. Changes are not checked by anyone other than their author, so errors pass unnoticed. A minimal change is to require a second person to review each release, even if that person holds another role in the team.
9. Novice and low-skilled workers gained most, at about 34% in issues resolved per hour, against about 14% on average. The authors suggested that the tool spread the practices of stronger workers.
10. The measure was issues resolved per hour. Speed does not prove that every dimension of quality improved, so the result should not be described as an overall quality gain.
11. The team should return to capture, because the failure shows that hidden context or an unstated criterion is missing. The prompt has not yet met the readiness test of running unchanged for a colleague.
12. It separates a changing fact from the stable instruction. When the excess table changes, the team updates a dated input rather than editing a prompt that many people rely on, and outputs can be traced to the version of the table in use.

---

## Glossary

| Term | Meaning |
|---|---|
| Failure log | A dated record of outputs that were wrong, why they were wrong and what fixed them. |
| Handover | The transfer of a prompt's ownership and knowledge from one person to another. |
| Hidden context | Knowledge the author uses when running a prompt that is not written in it. |
| Owner | The named person accountable for a shared prompt, its versions and its results in use. |
| Reviewer | A person who checks a proposed change against agreed criteria. |
| Scaling a prompt | Moving a prompt from one person's use to shared use by a team, with its knowledge. |
| Shared test set | A team-owned collection of cases used to judge each version of a prompt. |
| Tacit knowledge | Knowledge a person uses but cannot readily state. |
