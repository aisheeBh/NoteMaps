# H.11. Collaborative Prompt Refinement with Teams

Consider an illustrative policy team of six people who share one prompt that turns regulatory updates into short briefings. On one afternoon two of them edit it separately: one tightens the length limit, and the other adds a rule that every claim must cite its source. The next morning's briefings satisfy neither person, and nobody can say which edit caused the drop in quality, because both changes went in together.

Collaboration can make a shared prompt better than any single author could make it, but only if the team agrees who decides, how changes are checked and how disagreements are settled.

> **Definition — Collaborative prompt refinement:** the practice of several people improving one shared prompt, with a named owner who is accountable for its coherence, a second person who checks each proposed change, shared testing of the same inputs, and a recorded method for settling disagreements on evidence.

**Why it matters**

- A prompt written by one person carries that person's assumptions about the task, the audience and the typical input. Those assumptions are invisible to the author.
- A team brings more kinds of input into testing, more kinds of judgement about what a good output looks like, and more people who can notice a failure in their own work.
- The same team can also make the prompt incoherent, slow to change and impossible to explain. Collaboration multiplies both the benefits and the costs.
- Most teams that struggle with shared prompts do not lack skill. They lack agreed rules about who may change the text, what counts as evidence and when a decision is final.

> **Key point:** collaboration is a method for reducing error, not a method for reaching consensus. The aim is a prompt that passes the agreed tests and is understood by everyone who depends on it, and that aim can be reached without everyone agreeing on every word.

---

## Three Ways a Team Can Own a Prompt

A team's first decision is who has authority over the text. Three models are common, and each fails in a characteristic way.

**Table 1.** Three ownership models for a shared prompt, what each rewards and where each usually fails.

| Model | Who drafts changes | Who decides | Typical failure |
|---|---|---|---|
| Single author | One person | That person | Unexamined assumptions; no one else understands the text |
| Named owner with contributors | Anyone may propose; the owner's review and test records govern | The owner, on evidence | Owner becomes a bottleneck, or decides without the evidence |
| Committee | Any member edits | Majority or consensus | Design by committee; contradictory rules; no one accountable for coherence |

**Figure 1.** Three ownership models for a shared prompt, placed by how much authority is concentrated in one person.

![Figure 1. Three ownership models for a shared prompt, placed by how much authority is concentrated in one person](fig-H11-ownership-spectrum.svg)

The middle model is the one on which the rest of this treatment turns. It keeps accountability in one place while spreading the work of checking and testing.

> **Definition — Named owner:** the person accountable for a prompt's wording, version history, failure log and release decisions. The owner is not necessarily the only author, and is not necessarily the most senior person in the team.

**What the owner does**

- Keeps the specification of the task coherent, so that each change serves a stated part of it.
- Accepts or returns each proposed change with reasons, and records those reasons.
- Makes the final decision when the evidence is inconclusive, and records why.
- Ensures that the prompt's history can be read by someone who was not present for it.

**What the owner does not do**

- Write every change. An owner who is the only author recreates the single-author model under a different title.
- Overrule clear test results because the owner prefers the other wording. Preference may decide a genuine tie, and it cannot decide a clear result.

> **Watch out:** a named owner who never reviews anything else's changes, and whose own changes are never reviewed, has no check at all. The owner is also subject to review.

---

## Peer Review of Every Proposed Change

Each proposed change is read by a second person before it is tested. The reviewer's job is to challenge the change, not to rewrite it.

**What a reviewer checks**

- **The diagnosis.** Does the stated cause fit the reproduced failure? Could a simpler explanation account for it?
- **The scope of the edit.** Does the change touch only the component it names? An edit to the instruction that quietly alters the output format is a common finding.
- **Unexpected effects.** Which other behaviours could move? Is there a regression case that exercises them?
- **Consistency.** Does the wording conflict with another component, an example or a constraint?
- **The expected effect.** Is it stated, specific and testable?

**How prompt review differs from code review**

- A word in a prompt can carry different meanings for different readers, so a reviewer must read the change as the model will receive it, and ideally run it.
- A prompt has no compiler. Most errors surface only in outputs, so review without test results is weak evidence.
- Reviewers can test their own reading by predicting the output before running the prompt. A prediction that proves wrong points to ambiguity in the text.

**Study card — Bacchelli and Bird (2013), "Expectations, Outcomes, and Challenges of Modern Code Review" (ICSE 2013)**

- **Design:** an empirical study of modern code review at Microsoft, drawing on observation, interviews, surveys and a manual classification of review comments.
- **Finding:** finding defects remained the most common stated reason for review, but reviews also delivered knowledge transfer and team awareness, and understanding the code and the change was central to the activity.
- **Significance:** the study supports treating review as more than error detection. A reviewer of a prompt change also learns the prompt, and the team's understanding of it spreads.
- **Caveat:** the study concerns code in a software company. It is an analogy for prompt review, not evidence about prompts.

**Figure 2.** A proposed change moving through authorship, review, testing and a decision.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    PR["Proposed change<br/>with stated diagnosis and expected effect"]
    RV{"Second person checks<br/>diagnosis, scope and conflicts"}
    RJ["Returned with<br/>written reasons"]
    TS["Tested on the agreed<br/>set, including held-out cases"]
    RS{"Result clear on<br/>the agreed criteria?"}
    OD["Owner decides<br/>and records the reason"]
    AD["Accepted and<br/>version logged"]
    RE["Rejected or revised<br/>with the result recorded"]

    PR ==> RV
    RV -- "challenged" --> RJ
    RJ -. "author revises" .-> PR
    RV -- "accepted for testing" --> TS
    TS ==> RS
    RS -- "yes" --> AD
    RS -- "no" --> OD
    OD -- "adopt" --> AD
    OD -- "reject" --> RE

    class PR key
    class RV,RS detail
    class RJ accent
    class TS key
    class OD core
    class AD good
    class RE caution
```

> **In practice:** a change request that the reviewer cannot understand in about fifteen minutes is usually too large or too vague. Ask the author to split it or to state the expected effect more precisely.

---

## Refinement Sessions: Testing Together

A refinement session is a scheduled meeting in which people run the same fixed inputs against one prompt version and compare their judgements. It turns individual impressions into a shared, recorded view.

**How a session runs**

1. **Set the inputs in advance.** Choose a small set, perhaps ten to twenty, drawn from the test set, including the reproduced failures and at least one awkward case.
2. **Blind first pass.** Each participant scores each output privately against the written criteria before any discussion. Scores are written down before anyone speaks.
3. **Compare scores.** The scribe lists every input where scores differ by more than one point on the criteria scale. Agreement is not required on the spot.
4. **Discuss only the differences.** Each participant explains a score by pointing to the text of the output and the criteria, not to general impressions.
5. **Record the outcome.** Each difference becomes a failure-log entry, a disagreement record or a settled judgement, with the scores.

**Figure 3.** The order of one refinement session, from the agreed inputs to the recorded outcome.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    A["1. Agreed inputs<br/>test set and pass rule"]
    B["2. Blind first pass<br/>independent scores"]
    C["3. Score spread shown<br/>to all testers"]
    D["4. Discuss only<br/>the differences"]
    E["5. Record outcome<br/>log, disagreement or judgement"]

    A ==> B ==> C ==> D ==> E
    C -. "wide spread" .-> D

    class A key
    class B core
    class C detail
    class D key
    class E good
```

**Roles**

- **Facilitator** — keeps the agenda, enforces the blind first pass and stops discussion from drifting into rewriting the prompt.
- **Scribe** — records scores, quotations from outputs and the decisions reached, and reads the differences aloud at the end so that everyone hears the same record.
- **Testers** — two to four people, including at least one who did not write the version under test.

> **Watch out:** a refinement session that begins with the author explaining the new version has already lost its independence. The blind pass exists to stop the first confident voice from setting every score.

**Why scores before discussion matter**

- In open discussion, the first strong opinion anchors the others. Blind scores show the real spread of judgement.
- A spread of scores is information. If three people score an output highly and two score it low, the criteria are probably ambiguous, and the ambiguity is itself a finding.

**Worked example (illustrative): a session on twelve inputs**

- **Setup:** four testers, twelve inputs, two prompt versions shown without their labels in a random order, scored on a three-point scale for accuracy and a three-point scale for format.
- **Result (illustrative):** the four testers agreed on nine inputs. On three inputs, the disagreement concerned whether a missing date should be called an omission or a minor issue.
- **Decision:** the team wrote a rule that a missing date is an omission when the date determines a deadline, and the criteria were revised before the next session.
- **Lesson:** most disagreements were about the criteria, not about the outputs. Settling the criteria first saves many arguments about individual cases.

> **Remember:** a session's most valuable output is often a clearer criterion, not a better prompt.

---

## Recording and Settling Disagreements

Disagreement is normal and useful. A team that never disagrees is probably not testing hard enough, or is letting one person decide. The question is how disagreements end.

**Settling by evidence, not by seniority**

- **Agree the test set and the pass rule before the argument starts.** Otherwise each side will choose the inputs that favour its position.
- **Test both positions on the agreed set,** with the same settings and the same number of runs.
- **Compare results on the criteria that were agreed,** including the failure cases that prompted the change.
- **Apply the tie rule that was agreed in advance.** For example: if neither version is better on the agreed set, keep the shorter prompt. A tie rule prevents endless debate over close results.
- **If the test cannot decide,** the owner decides, states the reason and sets a date to revisit the question.

**Figure 4.** The route a disagreement takes from the agreed test set to a recorded decision.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    D["Disagreement raised<br/>question stated in one sentence"]
    A{"Agreed test set and<br/>pass rule already fixed?"}
    F["Freeze the set and agree<br/>the pass rule and tie rule"]
    T["Run each position on the<br/>agreed set, same settings"]
    R{"Clear result on<br/>agreed criteria?"}
    AD["Adopt the better version"]
    TI{"Tie under the<br/>agreed tie rule?"}
    TR["Apply the tie rule"]
    OW["Owner decides and<br/>records the reason"]
    REC["Disagreement record<br/>with a reopen condition"]

    D ==> A
    A -- "no" --> F ==> T
    A -- "yes" --> T
    T ==> R
    R -- "yes" --> AD ==> REC
    R -- "no" --> TI
    TI -- "yes" --> TR ==> REC
    TI -- "no" --> OW ==> REC

    class D detail
    class A,R,TI key
    class F,T accent
    class AD good
    class TR detail
    class OW core
    class REC caution
```

**The disagreement record**

Every contested point is recorded with the following fields:

- the question in one sentence;
- each position, with the person who holds it;
- the evidence offered for each;
- the test that was run, and its result;
- the decision, the approver and the date;
- the conditions under which the decision should be reopened.

> **Watch out:** the choice of test inputs is itself a decision. A team that adds its favourite cases to the test set while the dispute is live has changed the evidence. Freeze the set for the dispute, and add new cases only after the decision.

**Table 2.** Four ways a team can settle a disagreement about a prompt, and what each leaves unresolved.

| Method | Basis of the decision | What it rewards | What it leaves unresolved |
|---|---|---|---|
| Seniority | The most senior person's view | Hierarchy and confidence | Whether the view is right; juniors' evidence is ignored |
| Vote | Majority of those present | Numbers and attendance | Whether the majority is right; quiet minorities |
| Debate | Persuasiveness in discussion | Fluency and rhetoric | Whether the argument matches the outputs |
| Evidence on the agreed test set | Measured results against agreed criteria | Accuracy and clear criteria | Cases outside the test set; criteria that were badly chosen |

Evidence on an agreed test set is not perfect. It is the only method in the table whose result can be checked by someone who was not in the room.

---

## Avoiding Single-Author Bias

A team's main advantage over a single author is that different people see different inputs. That advantage is lost if everyone drafts from the same mental picture.

- **Single-author bias** arises when one person chooses the examples, the tone, the criteria and the typical input. Each of these choices shapes what the prompt does, and none is visible to the others once the text is final.
- **Diversify the inputs before diversifying the authors.** Ask each team member to contribute the input they think is hardest, the one most likely to break the prompt, and add it to the test set.
- **Bring in people who use the output differently.** A domain expert, someone who receives the output without context, and someone who must act on it will each notice different things.
- **Rotate drafting.** Different authors for different changes reduce the chance that one person's habits dominate the whole history.
- **Check for cosmetic contributions.** A team in which every change rewrites a sentence without testing it is busy, not diverse.

> **Watch out:** a prompt that has been reviewed by many people is not necessarily better tested. Review without test inputs can agree on wording that nobody has run.

---

## Design by Committee

Design by committee is the failure in which a prompt is shaped by many contributions, none of which is accountable for the coherence of the whole. The result tends to look thorough and perform poorly.

**Typical symptoms**

- every change adds a clause, and nothing is removed;
- two rules contradict each other, and both were added by reasonable people;
- the prompt uses three different styles of instruction;
- the wording settles on the safest common phrasing, which avoids conflict and fails to state any hard requirement;
- nobody can say what the prompt is not meant to do.

**Countermeasures**

- **Anchor every change to the specification.** A change must name the part of the task specification it serves, such as a success criterion or a failure case. A clause that serves no named criterion is returned.
- **Require a failing case for every addition.** No new rule enters the prompt without a reproduced failure or a documented need.
- **Let the owner remove.** The owner's review should ask which existing clause can be deleted before a new one is accepted.
- **Measure length and conflict.** A prompt that grows steadily across versions needs a reason. Count its components and check the test results for each addition.

> **Key point:** committees do not make prompts worse by having many people. They make prompts worse when changes are accepted by consensus rather than by evidence and a named decision-maker.

---

## When Review Slows Delivery, and When the Cost Is Worth Paying

Review costs time. A second reader, a shared session and a disagreement record all lengthen the path from a proposed change to a release. Whether that cost is justified depends on what a wrong prompt would do.

**Costs**

- waiting time for a reviewer, and for a session to be scheduled;
- time spent on disagreements that could have been settled by a test;
- fewer experiments, since each change carries a review obligation;
- friction that can encourage people to make changes without recording them.

**Benefits**

- fewer untested changes reaching users;
- earlier discovery of conflicts and unexpected effects;
- a shared understanding of the prompt, so that its failures are recognised by more people;
- a record of who decided what, and on what evidence.

**Worked example (illustrative): the arithmetic of review**

- **Assumption:** a review and test run takes forty-five minutes of a second person's time. The team makes two changes a week, so the review cost is about ninety minutes a week, or roughly twenty-five hours over four months.
- **Assumption:** a customer-facing error in a briefing costs, in correction and reputational effort, about one working day of a senior person's time, and the review process would catch about one such error in four months.
- **Comparison:** on these figures, one caught error (about eight hours) does not pay for twenty-five hours of review. The team should narrow review to the changes that touch customer-facing wording.

These figures are illustrative. The method matters more than the numbers: estimate the cost of review, estimate the cost of the errors it prevents, and set the depth of review by consequence.

**Figure 5.** How the time spent on review and the expected cost of uncaught errors change as more changes receive full review (schematic).

![Figure 5. How the time spent on review and the expected cost of uncaught errors change as more changes receive full review (schematic)](fig-H11-review-cost-curve.svg)

> **Watch out:** the arithmetic depends on how often errors occur and how well review catches them. Both are uncertain, so the estimate should be revisited when the failure log shows real figures.

**Setting the depth of review**

The depth of review should follow the consequence of a wrong prompt, not a single rule applied to every change. Figure 6 sets out one routing that follows this principle.

**Figure 6.** Routing a proposed change to a depth of review, by how the prompt is used and what the change touches.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    C["Proposed change"]
    Q1{"Does the prompt reach<br/>customers or decisions?"}
    Q2{"Does the change alter<br/>a stated criterion?"}
    Q3{"Is the change a<br/>cosmetic edit only?"}
    L1["Owner review with<br/>a spot check of outputs"]
    L2["Second reviewer and<br/>test on the agreed set"]
    L3["Second reviewer, held-out<br/>cases and a blind session"]

    C ==> Q1
    Q1 -- "yes" --> Q2
    Q1 -- "no" --> Q3
    Q2 -- "yes" --> L3
    Q2 -- "no" --> L2
    Q3 -- "yes" --> L1
    Q3 -- "no" --> L2

    class C core
    class Q1,Q2,Q3 key
    class L1 detail
    class L2 accent
    class L3 good
```

---

## Ownership of Disagreements Over Time

Disagreements recur. A criterion settled in one session may be questioned after a new input type appears. The disagreement record makes that recurrence manageable.

- **Link the record to the criterion** it concerns, so that a later change to the criterion shows its history.
- **Mark a settled point** with its decision and the test that settled it, so that a new contributor does not reopen it from memory.
- **Reopen by condition,** not by mood. A decision is reopened when a stated condition is met, such as a new input type that fails under the current rule.

> **In practice:** teams that keep a short, dated list of settled points find that new members understand the prompt quickly, and that old arguments do not return.

---

## Putting Shared Refinement to Work

### Case study (illustrative): Six authors, one briefing prompt

- **Situation:** a policy team of six used one prompt to turn regulatory updates into one-page briefings for internal readers. Each member edited the prompt when they noticed a problem, and the text had grown to about 900 words.
- **Problem:**
  - Briefings varied in length and structure from day to day.
  - Two members had added opposing rules on citations: one required a citation for every sentence, the other forbade inline citations altogether.
  - Nobody could say which version produced a given briefing.
- **Diagnosis:**
  - No owner had been named, so every edit was final.
  - The test inputs were the most recent updates, which were not representative of the team's needs.
  - The conflicting rules had been added separately and were never compared.
- **Actions:**
  1. Named one owner, a senior analyst with no special claim to the prompt's wording, accountable for the version history and the decisions.
  2. Required a second person to review each change, and recorded the diagnosis and the expected effect on the change request.
  3. Built a test set of twenty updates, including three that the team had found hard, and froze it for the dispute over citations.
  4. Ran a blind refinement session on the two citation rules, with four testers scoring each briefing for accuracy and traceability.
  5. Settled the dispute on the test results: the version requiring citations for claims of fact, and not for background, met the criteria on more inputs and was adopted.
  6. Cut the prompt to about 450 words by deleting clauses that no failing case required.
- **Result (illustrative):** briefings became more consistent in length and structure, and the citation dispute did not return. The team reported fewer clarification requests from readers.
- **Side effects / caveats:**
  - Reviewing each change lengthened the time from proposal to release, and some urgent updates were briefed by hand during that period.
  - The twenty-item test set was small, so the team kept a list of cases to add when new kinds of update appeared.
  - Members who had written the rules felt their work was discarded; the owner's written reasons were needed to explain the decision.
- **Lesson:** the disagreement was resolved by testing the two rules on agreed inputs, not by counting who had written which rule. The removal of unneeded clauses, which no single member had proposed, did more for consistency than any one addition.

---

## Open Questions

- **How many reviewers does a prompt change need?**
  - A second reader catches many problems, but there is little evidence on how the benefit changes with a third reader or with a reviewer who knows the domain less well.
- **Can blind scoring be done reliably by a small team?**
  - Blind passes work best with several testers. A team of two has no independent view, and a team of ten may find sessions too slow.
- **Does collaboration improve prompts over the long run, or only at first?**
  - Teams may settle their early disputes and then drift. The long-term effect of shared ownership on prompt quality is not well measured.
- **Where is the line between healthy disagreement and wasteful debate?**
  - Tie rules and test sets help, but how long a team should debate before it applies a tie rule is a matter of judgement.

---

## Summary

- **Collaborative prompt refinement** uses a **named owner**, a **second reviewer** for each change, shared **refinement sessions** and recorded **disagreements**.
- Three ownership models exist: single author, named owner with contributors, and committee. The middle model keeps accountability while spreading the work.
- The owner is accountable for coherence and decisions, but must not be the only author, and is also subject to review.
- Reviewers check the **diagnosis**, the **scope** of the edit, **unexpected effects** and **consistency**, and they read the change as the model will receive it.
- A study of code review at Microsoft found that reviews deliver **knowledge transfer** as well as defect detection, which supports the analogy for prompt review.
- In a **blind first pass**, testers score outputs before discussing them, so that the first confident voice does not set every score.
- Disagreements are settled by **evidence on an agreed test set**, with the pass rule and tie rule fixed in advance, not by **seniority**.
- **Single-author bias** is reduced by diversifying the inputs, bringing in people who use the output differently and rotating drafting.
- **Design by committee** is recognised by steady growth, contradictory rules and vague wording, and is countered by anchoring every change to a named criterion.
- Review costs time. Its worth depends on the consequence of a wrong prompt, and its depth should be set by that consequence.

---

## Self-Check

1. Define collaborative prompt refinement and name the four elements that distinguish it from a single author working alone.
2. Compare the single-author, named-owner and committee models. Which failure is most characteristic of each?
3. What must a named owner do, and what must the owner not do?
4. List the things a second reviewer should check before a change is tested.
5. How does reviewing a prompt change differ from reviewing a code change? Give two differences.
6. What does the Bacchelli and Bird study suggest about the value of review beyond catching defects, and what caveat applies when the finding is used for prompts?
7. Describe the blind first pass in a refinement session and explain why scores are written before discussion.
8. Why should the test set be agreed before a disagreement is argued?
9. Explain why settling a dispute by seniority differs from settling it by evidence, even when the senior person is right.
10. What is single-author bias, and what practical step reduces it?
11. List three symptoms of design by committee and one countermeasure for each.
12. A team of eight proposes adding a second reviewer to every change. Set out the costs and benefits and say how you would decide.
13. A dispute about citation rules cannot be settled because each side uses different test inputs. What should the team do, and in what order?
14. How would you decide that a prompt change is too small to need review, and what risk does that decision carry?

### Answer Key

1. It is several people improving one shared prompt. The four elements are a named owner accountable for coherence, a second person who reviews each change, shared testing of the same inputs and a recorded method for settling disagreements on evidence.
2. The single author is characteristically exposed to unexamined assumptions. The named owner is exposed to a bottleneck or to decisions made without evidence. The committee is characteristically exposed to design by committee: contradictory rules and no one accountable for the whole.
3. The owner keeps the task specification coherent, accepts or returns changes with reasons, decides when evidence is inconclusive and records why. The owner should not write every change, overrule clear test results on preference, or be exempt from review.
4. The diagnosis and whether it fits the reproduced failure; whether the edit touches only the component named; unexpected effects on other behaviours and whether a regression case covers them; conflicts with other components; and whether the expected effect is stated and testable.
5. A word in a prompt can carry different meanings for different readers, so the reviewer should read the text as the model receives it. A prompt has no compiler, so most errors appear only in outputs, and review without test results is weak evidence. Either of these two differences is acceptable.
6. The study found that reviews deliver knowledge transfer and team awareness as well as finding defects, and that understanding the change was central. For prompts, the analogy suggests reviewers also learn the prompt and spread understanding of it. The study concerned code in one company, so it does not show how prompt review performs.
7. Each tester scores each output privately against written criteria before anyone speaks. This stops the first strong opinion from anchoring the others and shows the real spread of judgement, which is itself information.
8. Without an agreed set, each side may choose the inputs that favour its view, and the result then reflects selection rather than quality. Agreeing the set first makes the evidence neutral to the dispute.
9. Seniority may be right, but the decision does not show why. Others cannot check it, the team learns nothing reusable, and the next dispute is settled the same way. Evidence can be checked by anyone and reused.
10. Single-author bias is the tendency for a prompt to reflect one person's assumptions about the task, audience and typical input, which others cannot see. A practical step is to ask each team member to contribute the hardest input they can think of and add it to the test set.
11. Steady growth with no removals: remedy by asking which clause can be deleted. Contradictory rules: remedy by comparing the rules on the test set and resolving the conflict. Vague, lowest-common-denominator wording: remedy by requiring each hard requirement to be stated and tested.
12. Costs: reviewer time for each change, slower releases and some friction. Benefits: fewer untested changes, earlier conflict detection, shared understanding and a clear record. The decision should compare the review cost with the expected cost of the errors it prevents, using the team's own failure log, and set the depth of review by consequence rather than applying one rule to every change.
13. Stop the argument, freeze an agreed test set that includes both sides' cases, agree the pass rule and the tie rule, run both versions on the set with the same settings and runs, and then apply the rules. The owner decides only if the test cannot decide, and records the reason.
14. A change is too small when its expected effect is known to touch no criterion and no other component, which is hard to establish for prompts. The risk is that small wording changes alter outputs in unexpected ways. A reasonable rule is to exempt only changes with no effect on any criterion, and to run a quick test even for those.

---

## Glossary

| Term | Meaning |
|---|---|
| Blind first pass | Scoring of outputs by each tester privately, before any discussion. |
| Collaborative prompt refinement | Several people improving one shared prompt with ownership, review, shared testing and recorded decisions. |
| Committee design | Failure in which many contributors shape a prompt and no one is accountable for its coherence. |
| Disagreement record | Entry stating a contested point, positions, evidence, test result, decision and reopen conditions. |
| Named owner | The person accountable for a prompt's wording, history, failure log and release decisions. |
| Refinement session | A scheduled meeting in which people test the same inputs against a prompt version and record their judgements. |
| Second reviewer | A person who checks a proposed change before it is tested. |
| Single-author bias | The effect of one person's assumptions on a prompt that others cannot see. |
| Tie rule | A decision rule agreed in advance for results that do not clearly favour either version. |
| Test set | Fixed inputs used to compare prompt versions. |
