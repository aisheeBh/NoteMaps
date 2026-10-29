# C.5. The Comparative Analysis Prompt Pattern

A procurement team has two proposals for a cloud backup service. One is cheaper but offers a shorter recovery time; the other is dearer, with a longer contract and a more detailed security annex. The team asks an AI model, "Which proposal is better?" The reply favours the second, with a fluent paragraph on security maturity.

A colleague then pastes the same two proposals in the opposite order and asks the same question. This time the first proposal is preferred. Neither answer is wrong in every respect, but the team cannot tell whether the verdict reflects the proposals or the order in which they were read.

The comparative analysis pattern makes a comparison fair by fixing the criteria, presenting every option with the same evidence and neutral labels, and testing the verdict against changes that should not matter.

> **Definition — Comparative analysis pattern:** a prompt structure in which two or more options are assessed against a shared, named set of criteria, each option is presented with the same kind of evidence under a neutral label, the judgement states how each criterion was weighed, and the result is tested by changing the presentation order to check that the verdict does not depend on it.

**Why it matters**

- A comparison is only as fair as its presentation. An option that appears first, or is described with more words, can gain an advantage that has nothing to do with its merits.
- Decisions that depend on comparisons are common in professional work: vendors, candidates, designs, policies, investments, drafts and strategies.
- A fixed pattern turns a vague preference into a set of recorded judgements that others can challenge criterion by criterion.

---

## What Goes Wrong Without a Pattern

### Position effects

- The order in which options are presented can shift the judgement. The first option may be read as the default, or the second may be remembered more vividly.
- When an option's position is changed and the verdict changes with it, the comparison has measured the presentation.

**Study card — Zheng and colleagues (2023), "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena" (arXiv 2023)**

- **Design:** strong language models were used to judge the quality of answers in pairwise comparisons, and their judgements were compared with human preferences.
- **Finding:** the judges agreed with human preferences at a level the authors described as comparable with agreement between people. The same paper documented several systematic biases, including position bias, in which the order of the answers affects the verdict.
- **Other biases documented:** the authors also reported verbosity bias, in which longer answers are favoured, and self-enhancement bias, in which a model favours answers resembling its own.
- **Significance:** a model used as a judge carries biases that must be controlled by design. A comparison prompt that does not control for order and length will inherit them.

### Length and fluency

- A longer or more polished option tends to read as more thorough, even when the extra length adds no evidence.
- A fluent description of a weak option can outscore a terse description of a strong one.

### Unequal evidence

- When one option is described in detail and the other briefly, the comparison measures the detail.
- When one option's weak points are not mentioned, the verdict depends on what the output chose to say.

> **Watch out:** a prompt that asks for "balanced" comparison does not produce balance. Balance comes from the structure of the prompt, the equal treatment of evidence and the swap test.

---

## The Structure of the Pattern

### Neutral labels and a fixed order

- Name the options neutrally, such as Option A and Option B, rather than "the incumbent" and "the challenger", which carry a built-in judgement.
- Choose the order deliberately, record it, and run the comparison again with the order reversed.

### Named criteria with definitions

- Each criterion has a short definition, so that "recovery time" means the same thing to every reader.
- Weights are stated, either as a relative importance or as a rule, such as "recovery time is decisive if it exceeds the agreed maximum".
- Criteria that are not relevant to the decision are removed, because an irrelevant criterion dilutes the others.

### The same evidence for each option

- Each option is presented in the same structure, with the same fields filled in: for example, price, recovery time, contract length, security controls and exit terms.
- A field that is not stated in an option's documents is written as NOT STATED, not inferred from the other option.

### A judgement that shows its working

- The output scores or describes each option against each criterion, using the evidence.
- It then states the verdict and names the criterion or criteria that decided it.
- It names what new evidence would change the verdict.

**Figure 1.** The comparison pipeline, from neutral labels and fixed criteria to a judgement that must survive a swap test.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    L["Neutral labels<br/>Option A and Option B"]
    C["Named criteria<br/>with definitions and weights"]
    E["Same evidence fields<br/>NOT STATED where absent"]
    J["Judgement per criterion<br/>and a stated deciding factor"]
    S["Swap test<br/>same options, reversed order"]
    Q{"Same verdict<br/>in both orders?"}
    A["Verdict recorded<br/>with its evidence"]
    X["Verdict unstable<br/>review the evidence"]

    L ==> C ==> E ==> J ==> S ==> Q
    Q -- "yes" --> A
    Q -- "no" --> X

    class L,C,E key
    class J core
    class S accent
    class Q key
    class A good
    class X detail
```

---

## Worked Example (illustrative): Choosing a Backup Provider

- **Situation:** a team must choose between two backup providers for a set of customer records. The decision turns on recovery time, cost over three years, security controls, data location and the terms for leaving the contract.
- **Criteria.** Five criteria are named and defined. Recovery time is decisive if it exceeds the agreed four-hour maximum for restoring a single record set. The other four are weighted equally.
- **Evidence fields.** Each proposal is summarised using the same fields: quoted price, stated recovery time, data location, certification held, exit terms. Missing fields are NOT STATED.
- **Run one.** Option A is presented first. The output reports that Option A meets the recovery requirement, is cheaper over three years and states data location as within the country. It prefers Option A.
- **Run two.** The same two summaries are presented with Option B first. The output reports that Option A meets the recovery requirement, is cheaper over three years and states data location within the country. It now prefers Option A, with the reasoning unchanged.
- **Check.** The verdict is stable. The team also notices that Option B's exit terms are NOT STATED, which becomes a question to the vendor rather than an assumed weakness.

> **Key point:** the swap test does not tell the team which provider is better. It tells them whether the output's verdict depends on presentation, which is a precondition for trusting it.

---

## Scoring Options Fairly

Scores are useful when they are transparent. A score that cannot be traced to evidence is an opinion with a number attached.

- **Score against a defined scale.** Each criterion has a scale with anchors, such as meets, partly meets and does not meet, defined before the comparison.
- **Score from evidence only.** A score must cite the field it relies on, and NOT STATED scores as not met unless the rule says otherwise.
- **Do not add scores blindly.** Where one criterion is decisive, a total can hide the decision. The judgement should state the decisive criterion beside the total.

**Figure 2.** A scorecard with neutral labels, shared criteria and an explicit NOT STATED cell.

![Figure 2. A scorecard with neutral labels, shared criteria and an explicit NOT STATED cell](fig-C5-scorecard.svg)

---

## The Swap Test and Its Variants

The swap test is the simplest control on a comparison. It is not a complete check, but it is cheap and it catches the most common distortion.

- **Order swap.** Present the options in reverse order and compare the verdicts and the reasoning.
- **Relabelling.** Rename the options, so that a label such as "Option A" cannot be associated with an earlier run.
- **Length balance.** Check whether the verdict changes when the shorter option is padded with equally relevant (not decorative) evidence.
- **Source swap.** Where one option was written by a sales team and another by a regulator, check whether the verdict depends on the document type rather than its content.

**Figure 3.** The order effect as a schematic: a preference that follows the position of an option rather than its content.

![Figure 3. The order effect as a schematic: a preference that follows the position of an option rather than its content](fig-C5-order-effect.svg)

**Figure 4.** The decision flow when a verdict changes under the swap test.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    V["Verdict changed<br/>after the swap"]
    Q1{"Which criterion<br/>changed the verdict?"}
    K1["Criterion is ambiguous<br/>sharpen its definition"]
    K2["Evidence is missing<br/>request it from the source"]
    K3["Output favours length or style<br/>restate the criterion"]
    R["Re-run both orders<br/>with the revision"]
    D["Decision made by a person<br/>with the evidence in view"]

    V ==> Q1
    Q1 -- "definition unclear" --> K1
    Q1 -- "field NOT STATED" --> K2
    Q1 -- "wording or length" --> K3
    K1 ==> R
    K2 ==> R
    K3 ==> R
    R ==> D

    class V caution
    class Q1 key
    class K1,K2,K3 detail
    class R key
    class D good
```

---

## Case Study (illustrative): Comparing Two Design Agencies

- **Situation:** a regional council compares two design agencies for a public information campaign. Both submitted portfolios and proposals. Staff had been using an AI model to summarise the proposals, and the summaries were judged to favour the agency named first in the document pack.
- **Problem:** the summaries were fluent and detailed, but the first agency's proposal was longer and used more design vocabulary, so the summaries read as if it were stronger.
- **Actions:**
  1. The team defined five criteria: relevant experience, approach to accessibility, timeline, cost and evidence of audience testing.
  2. Each proposal was summarised in the same five-field form, with NOT STATED wherever a field was missing from the submission.
  3. The two summaries were generated twice, once in each order, and any difference in verdict was reviewed.
  4. A council officer confirmed each claim against the proposal before the summary was used.
- **Result (illustrative):** the order swap changed the verdict on one criterion, the timeline, because one proposal had given a range and the other a single date. The team asked both agencies to state their timelines in the same form. The decision then rested on the criteria the council had set.
**Figure 5.** The review route the council used before a comparison summary was accepted.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    S1["Five criteria agreed<br/>before any summary"]
    S2["Two summaries generated<br/>in opposite orders"]
    S3["Verdicts compared<br/>field by field"]
    S4["Officer checks each claim<br/>against the proposal"]
    S5["NOT STATED fields<br/>sent to the agency"]
    S6["Decision recorded<br/>with its evidence"]

    S1 ==> S2 ==> S3 ==> S4
    S4 -- "claim unsupported" --> S5
    S4 -- "claim confirmed" --> S6
    S5 -. "answer received" .-> S4

    class S1 key
    class S2 accent
    class S3 core
    class S4 detail
    class S5 accent
    class S6 good
```

- **Side effects:** the process took longer, and the officers found that the required fields were tedious to fill in. The council accepted the cost because the earlier summaries had been challenged twice.
- **Lesson:** the value of the pattern lay in exposing a difference in the evidence, not in producing a better verdict. The comparison became defensible because each verdict could be traced to a field.

---

## Open Questions

- **How well do model comparisons agree with those of experienced reviewers?**
  - The judge study found good agreement in its setting, but agreement varies with domain, criteria and the difficulty of the options.
- **How should weights be set when criteria trade off?**
  - Weights are a value judgement. The pattern records them, but it cannot decide whether they are right for the organisation.
- **Can a swap test catch biases that are not positional?**
  - Length, style and source type can distort a comparison without changing order, and a fuller set of controls is needed for them.

---

## Summary

- The **comparative analysis pattern** makes a comparison fair by fixing criteria, neutral labels, equal evidence and a recorded judgement.
- Unmanaged comparisons are distorted by **position effects**, **length and fluency** and **unequal evidence**.
- A model used as a judge has documented **position**, **verbosity** and **self-enhancement** biases, so these must be controlled by design.
- Criteria should be **named, defined and weighted**, and a missing field should be written as NOT STATED rather than inferred.
- The **swap test** reverses the order of options and checks whether the verdict survives. It is a precondition for trusting the output.
- A verdict that changes under the swap should be traced to the criterion that changed it, and the evidence must be fixed before the comparison is run again.

---

## Self-Check

1. Define the comparative analysis pattern and name its four main elements.
2. Explain what a position effect is, and describe how a swap test detects one.
3. Why does a neutral label such as "Option A" matter more than it first appears?
4. A comparison gives the longer option a higher score on every criterion. List two possible causes and one control for each.
5. What does the judge study suggest about the reliability of using a model to compare answers?
6. Explain why a missing field should be written as NOT STATED rather than filled from the other option.
7. A total score favours one option, but a single criterion is decisive. How should the judgement be presented?
8. Describe a swap test that goes beyond the order of presentation.
9. A verdict changes when the criteria are re-worded. What does this show, and what would you do next?
10. Why does the pattern require the judgement to name what new evidence would change the verdict?
11. How does this pattern differ from a pattern for critiquing a single draft?
12. A team uses the pattern and always gets the same verdict in both orders. Is the comparison now fair? Explain your answer.

### Answer Key

1. The four elements are neutral labels, named criteria with definitions and weights, the same evidence fields for each option, and a judgement that shows how each criterion was weighed. The swap test is a control applied after these.
2. A position effect is a change in the verdict caused by the order in which options are presented. A swap test presents the options in reverse and checks whether the verdict and reasoning remain the same.
3. Labels such as "incumbent" or "challenger" carry a judgement before any evidence is read. Neutral labels remove that cue and make the comparison about the evidence.
4. Possible causes are verbosity bias, where longer answers are favoured, and unequal evidence, where the longer option has more detail. Controls include a length-balanced presentation and an evidence field that requires a stated source for each score.
5. The study found that judges could agree with human preferences at a level comparable with agreement between people, but also documented biases. It suggests that model judgements can be useful, but they must be checked for bias.
6. Filling a gap from the other option imports a claim that the first option's documents never made. Writing NOT STATED keeps the gap visible, and the comparison can then ask the vendor.
7. Present the total alongside the decisive criterion, stating that the verdict rests on it. A total can otherwise hide the reason for the decision.
8. For example, relabel the options, pad the shorter option with equally relevant evidence, or present one option's source document in a different form to see whether the verdict depends on the type of document rather than its content.
9. It shows that the verdict depends on how criteria are worded. The next step is to fix the definitions, agree them with the decision-makers, and re-run both orders.
10. The requirement makes the judgement falsifiable. It shows which evidence the decision depends on, so that a reviewer knows what to check or what to ask a supplier.
11. A comparison sets options against each other on shared criteria. A critique assesses a single draft against criteria, often revising it. The comparison needs a swap control; the critique needs a check that the revision did not drift from the source.
12. Not necessarily. Consistent verdicts show that order is not driving the result, but both orders could share a bias such as length, or the criteria could be poorly chosen. Other controls and a human review of the evidence are still needed.

---

## Glossary

| Term | Meaning |
|---|---|
| Comparative analysis | An assessment of two or more options against shared criteria |
| Length bias | A tendency to favour longer answers regardless of the evidence they contain |
| NOT STATED | The marker used where a required field is absent from an option's evidence |
| Position bias | A tendency to favour an option because of where it appears in the presentation |
| Self-enhancement bias | A tendency of a model judge to favour answers resembling its own |
| Swap test | A check that reverses the order of options and tests whether the verdict holds |
| Weight | The relative importance assigned to a criterion in a judgement |
