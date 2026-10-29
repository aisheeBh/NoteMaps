# C.6. The Critique and Improve Pattern

A customer-service manager asks an AI model to draft a reply to a complaint about a late delivery. The draft is polite and well structured, but it promises a delivery date the logistics team has not confirmed, apologises three times and blames a supplier by name.

The manager asks the model to "check it and improve it". The next version is longer, more apologetic and still promises the date. The request to improve had no standard to improve against, so the model changed the surface of the text while leaving its faults in place.

The critique and improve pattern gives the review a standard. The draft is assessed against explicit criteria, the assessment names each fault and where it sits, and the revision changes only what was flagged. The result is then checked against the same criteria.

> **Definition — Critique and improve pattern:** a prompt structure in which a draft is first assessed against explicit, observable criteria, the critique identifies each fault and its location in the text, a revision addresses only the faults identified and leaves the rest unchanged, and the revised text is checked against the same criteria before it is accepted.

**Why it matters**

- Asking a model to "improve" a text has no fixed target, so changes tend to be stylistic. Naming the criteria gives the revision something to satisfy.
- A critique that names the location of each fault can be checked by a person, so the review is itself reviewable.
- Limiting the revision to flagged faults protects what already works and makes each change traceable to a reason.
- The pattern is a practical way to get more reliable drafts without relying on a single attempt.

---

## Where the Idea Comes From

Self-critique and revision have been studied as a way to improve model output without additional training data.

**Study card — Madaan and colleagues (2023), "Self-Refine: Iterative Refinement with Self-Feedback" (NeurIPS 2023)**

- **Design:** a single language model played three roles in a loop. It wrote an initial output, critiqued that output, and revised it using its own feedback. No supervised training data, extra training or reinforcement learning was required.
- **Tasks:** seven tasks ranging from dialogue response generation to mathematical reasoning, tested with several model versions.
- **Finding:** outputs produced with the loop were preferred by people and by automatic metrics over outputs from the same model in a single step.
- **Caveat:** the gains depend on the feedback the model can generate. The method does not supply information the model lacks.

**Study card — Bai and colleagues (2022), "Constitutional AI: Harmlessness from AI Feedback" (arXiv 2022)**

- **Design:** in a supervised stage, a model produced responses, critiqued them against a short written list of principles, and revised them. The revised responses were then used to train the model.
- **Finding:** the authors reported an assistant that was harmless without being evasive: when given harmful requests, it engaged by explaining its objections rather than simply refusing.
- **Significance:** naming the standard that a critique must use is central to making the critique useful. A principle gives the critic something concrete to check.

> **Key point:** both studies show that a critique is useful when it is anchored to an explicit standard and when the revision is designed to answer it. A critique without a standard is a request for a different text.

---

## The Three Stages

### Stage one: assess against criteria

- **Criteria** — each criterion is observable: a reader could decide whether it is met by pointing to text.
  - *e.g.* "states a delivery date only if the logistics confirmation is quoted in the input" is observable; "is professional" is not.
- **Scope** — the criteria cover the content, facts, tone and form that matter for this text.
- **Fault report** — the critique lists each failed criterion, the location of the failure (a quoted phrase or a paragraph), and the reason.
- **No rewriting yet** — the critic is asked to report faults, not to correct them, so that the report can be reviewed first.

### Stage two: revise only what was flagged

- **Targeted instruction** — the revision is asked to change the flagged passages and to leave other passages as they are.
- **Preserved strengths** — the revision is asked to keep the parts that met every criterion.
- **Explanation of change** — each change is listed against the fault it addresses.

### Stage three: check against the same criteria

- **Same criteria, fresh reading** — the revised text is checked against the criteria used in stage one, not against the revision's own claims that it has been fixed.
- **Decision** — the text is accepted, sent for another round of critique, or handed to a person.

> **Watch out:** a revision that reports "I have corrected all issues" has not been checked. Only a check against the criteria, with locations, shows whether the faults are gone.

**Figure 1.** The loop of assessment, targeted revision and checking, with a stopping rule.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    D["Draft"]
    A["Assess against<br/>named criteria"]
    F{"Any fault<br/>with a location?"}
    R["Revise only<br/>the flagged passages"]
    K["Check the revision<br/>against the same criteria"]
    N{"Round limit reached<br/>or no faults left?"}
    OK["Accept the text"]
    H["Hand to a person<br/>with the fault report"]

    D ==> A ==> F
    F -- "no" --> OK
    F -- "yes" --> R ==> K ==> N
    N -- "no" --> A
    N -- "yes, faults left" --> H
    N -- "yes, clean" --> OK

    class D detail
    class A key
    class F accent
    class R key
    class K core
    class N accent
    class OK good
    class H detail
```

---

## Writing Criteria That Work

Criteria are the most important part of the pattern, and most weak critiques trace back to weak criteria.

- **Make each criterion testable.** Each should name a feature a reader can find or not find in the text.
- **Separate facts from style.** A fact that cannot be checked from the input should be flagged as unverified, not judged for tone.
- **Name the forbidden moves.** For instance, a complaint reply might not blame a named supplier, or might not promise a date that is not in the input.
- **Keep the number manageable.** A critique with ten criteria tends to report many small faults and miss the one that matters. Five or six well-defined criteria usually serve better.
- **Order criteria by consequence.** A factual or commitment error should outrank a stylistic one, so that the revision spends its effort where it matters.

### Criteria for a complaint reply (illustrative)

1. Commits to a delivery date only where the input quotes a confirmed date.
2. Apologises once, in one sentence, without repeated apology.
3. Does not name or blame a third party.
4. States the next action and who will take it.
5. Is under 120 words.

---

## Worked Example (illustrative): Revising a Complaint Reply

**Draft (first version).** The draft apologises three times, names the supplier as the cause, and says that the parcel will arrive "by Thursday". The input states that the logistics team has not yet confirmed a date.

**Critique.** The critic reports four faults:

- Criterion 1 fails: "by Thursday" is not in the confirmed input. Location: the second paragraph.
- Criterion 2 fails: three apologies. Locations: the opening, the middle and the closing sentence.
- Criterion 3 fails: "the supplier's error". Location: the middle paragraph.
- Criterion 5 fails: 148 words.

Criterion 4 passes, because the reply says that the logistics team will confirm a date within one working day.

**Targeted revision.** The revision changes only the three flagged passages. It replaces the date with "we will confirm the delivery date by the end of the next working day", keeps one apology, removes the supplier's name, and shortens the text. The opening paragraph, which passed every criterion, is left unchanged.

**Check.** The revised reply passes all five criteria. The check is performed by reading the revised text against the same five criteria, with locations.

> **Watch out:** the revision above was checked against criteria written by a person who knew the confirmed facts. If the criteria had not included the rule about dates, the revision would have passed while still promising something the company had not decided.

---

## Limits of Self-Critique

- **A critic cannot find what it cannot recognise.** A fault that depends on a fact outside the input, such as a supplier's real contract terms, will not be found by a critique.
- **A critic can be too lenient.** A model may approve a draft that a careful reader would reject, especially when the draft sounds confident.
- **A critic can be too severe.** A criterion that is read loosely can produce a long list of trivial faults, and the revision then changes sound passages.
- **A revision can introduce new faults.** Each change must be checked, not assumed correct.
- **Loops do not always converge.** Repeated critique and revision can oscillate between two versions, so a round limit and a stopping rule are needed.

> **Watch out:** a model asked to critique its own work may share the blind spots that produced the work. Where accuracy matters, the critique should use an external source, such as the quoted input or a checked fact, rather than the model's memory.

---

## Separating the Critic from the Writer

Some teams run the critique in a separate request, sometimes with a different role, so that the critic does not defend its own choices. The pattern does not require this, but it can reduce the tendency to approve what has just been written.

- **Same request, two roles** — the writer and critic appear in one request, with the critic asked to assess the draft as a stranger would.
- **Separate request** — the critic receives the draft and the criteria without the writing history.
- **Human critic** — a person applies the same criteria, and the model's critique is treated as a second opinion.

**Figure 2.** A fault map on a draft, showing which passages are flagged and which are preserved in the revision (schematic).

![Figure 2. A fault map on a draft, showing which passages are flagged and which are preserved in the revision](fig-C6-fault-map.svg)

**Figure 3.** The roles in a separated critique, and what each role receives.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','actorBkg':'#FFFFFF','actorBorder':'#222222','actorTextColor':'#111111','signalColor':'#333333','signalTextColor':'#111111','noteBkgColor':'#F2F2F2','noteBorderColor':'#555555','titleColor':'#111111'}}}%%
sequenceDiagram
    participant W as Writer request
    participant C as Critic request
    participant H as Human reviewer
    W->>W: Writes first draft from the input
    W->>C: Draft and criteria only
    C-->>H: Fault report with quoted locations
    H->>W: Confirmed faults and the fixed input facts
    W->>W: Revises flagged passages only
    W->>C: Revised draft and the same criteria
    C-->>H: Second fault report
    H-->>W: Accept, or one more round
```

---

## Deciding When to Stop

A critique loop has a cost in time and a risk of drift. A stopping rule keeps it bounded.

- **Stop when no fault is reported** against the criteria, and the reviewer agrees.
- **Stop at a set round limit**, and hand the remaining faults to a person.
- **Stop when the revision is changing only wording** that passes every criterion. Further rounds then add cost without improving the substance.

**Figure 4.** How the benefit of each revision round is expected to change over time (schematic, not based on measured data).

![Figure 4. How the benefit of each revision round is expected to change over time, drawn schematically rather than from measured data](fig-C6-rounds-curve.svg)

**Figure 5.** The decision at the end of each round, and the record kept for the reviewer.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    RR["Round record<br/>faults, changes, checks"]
    Q{"Are faults on the<br/>commitment criteria?"}
    K1["Hold the text<br/>until a person confirms the fact"]
    Q2{"Are faults only<br/>stylistic?"}
    K2["Accept with one final check"]
    K3["Run another targeted round"]

    RR ==> Q
    Q -- "yes" --> K1
    Q -- "no" --> Q2
    Q2 -- "yes" --> K2
    Q2 -- "no" --> K3

    class RR core
    class Q,Q2 key
    class K1 caution
    class K2 good
    class K3 detail
```

---

## Case Study (illustrative): Quality Letters at a Components Manufacturer

- **Situation:** a components manufacturer sends letters to customers after a quality incident. Letters must state what happened, what is being done, when the customer will hear more, and what the customer should do now. Legal and quality teams review each one.
- **Problem:** drafts were produced quickly, but reviewers repeatedly found commitments that had not been agreed, and reviewers spent long periods on wording.
- **Actions:**
  1. The team wrote a fixed list of six criteria, four of which concerned commitments and facts: only confirmed dates, only confirmed causes, a named owner for each action, and no statements about other customers.
  2. A critic request reported faults with quoted locations, and the writer revised only the flagged passages.
  3. Any fault on a commitment criterion was sent to the quality lead before the letter could be sent, whatever the revision said.
  4. The team limited the process to two rounds, after which the letter went to a person.
- **Result (illustrative):** reviewers found fewer uncommitted dates in the second month of use, and the time spent on wording fell. Commitments were treated as a separate decision, not a drafting matter.
- **Side effects:** some letters went through two rounds and still needed a fact from the quality lead, which slowed release. The team accepted this because the alternative was a commitment made in error.
- **Lesson:** the critique loop worked because its criteria separated commitments, which need human confirmation, from wording, which the model could improve. Its value depended on that separation.

---

## Open Questions

- **How well do self-critiques detect factual errors that the model cannot verify?**
  - The loop improves what the model can judge against the input. Errors that depend on outside facts remain a gap that the pattern does not close.
- **Does a separated critic catch more faults than the writer?**
  - The idea is plausible, but the answer depends on the task and on how the critic is framed.
- **How many rounds are worth their cost?**
  - Gains tend to shrink over rounds in practice, but the point at which they become negligible varies, and it should be measured for each kind of text.

---

## Summary

- The **critique and improve pattern** assesses a draft against explicit criteria, revises only the flagged passages and checks the result against the same criteria.
- **Named, observable criteria** are the most important element. Without them, revisions change style and leave faults in place.
- **Locations** make the critique checkable by a person, and they limit the revision to what was flagged.
- Studies of self-critique showed gains when a model critiqued and revised its own output, and a written set of principles gave the critique its standard.
- A critic cannot find faults it cannot recognise, can be lenient or severe, and can introduce new faults, so a round limit and a human check are needed.
- Commitments and facts should be held for human confirmation, whatever the revision reports.

---

## Self-Check

1. Define the critique and improve pattern and name its three stages.
2. Why does asking a model to "improve" a text often produce stylistic change only?
3. What makes a criterion observable, and why does that matter for the critique?
4. Explain why the critique should report locations as well as faults.
5. Describe the difference between a targeted revision and a full rewrite, and say why the targeted version is preferred.
6. A revision states that all issues have been corrected. What should the reviewer do?
7. Give two reasons why a model's self-critique can fail to find a fault.
8. What did the self-refinement study show, and what limitation of the method does it leave open?
9. Why might a separate critic request be preferred to a critique in the same conversation?
10. Name a situation in which a fault should be held for a human decision rather than corrected by the loop.
11. Explain how a stopping rule protects against drift.
12. In the complaint example, why was the opening paragraph left unchanged, and what risk does that choice reduce?

### Answer Key

1. The stages are assessment against criteria, targeted revision of flagged passages, and a check against the same criteria. Each stage has a defined input and output.
2. Without a named standard, the revision has no fixed target, so it tends to adjust wording and tone, while the faults that matter remain.
3. An observable criterion is one a reader can confirm by pointing to text. It matters because the critique can then be checked, and the revision can be shown to satisfy it.
4. Locations let a reviewer see exactly what was flagged and why, confirm that the fault is real, and check that the revision addressed it.
5. A targeted revision changes only the flagged passages and keeps the rest. A full rewrite can introduce new faults and erase passages that already met the criteria. The targeted version makes each change traceable.
6. The reviewer should not accept the claim. The text must be checked against the criteria, with locations, before it is treated as corrected.
7. The critic may lack the outside fact needed to recognise the fault, or it may share the blind spot that produced the error, or it may be lenient towards confident text.
8. The study found that a single model, through a loop of feedback and revision, produced outputs preferred over one-step outputs across several tasks. The limitation is that the feedback must come from information the model can use, so the method does not supply missing knowledge.
9. A separate critic does not defend choices it did not make, and it sees only the draft and the criteria. This may reduce the tendency to approve its own writing, though the benefit depends on the task.
10. A fault on a commitment, such as a date or a cause that has not been confirmed, should be held for a person, because it depends on a fact the loop cannot establish.
11. A stopping rule ends the loop when faults are gone, when a round limit is reached or when changes are only cosmetic. This prevents oscillation between versions and wasted effort.
12. The opening passed every criterion, so changing it would have risked new faults without any gain. Leaving it unchanged reduces the chance that a correct passage is damaged in revision.

---

## Glossary

| Term | Meaning |
|---|---|
| Criterion | An observable standard against which a draft is assessed |
| Fault report | A list of failed criteria, each with the location and reason for the failure |
| Round limit | A fixed maximum number of critique and revision cycles |
| Self-critique | A review of a model's output by the same model against stated criteria |
| Separated critic | A critique run in a request that receives the draft and criteria but not the writing history |
| Stopping rule | A condition that ends a critique loop |
| Targeted revision | A revision that changes only the passages flagged in the fault report |
