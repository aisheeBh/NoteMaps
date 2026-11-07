# B.10. Building an AI tool selection decision matrix

A product manager has to choose one of three AI tools for her team's analysis work. Each vendor gives a polished demonstration, and each demonstration makes its own product look best. She lists the features on a spreadsheet, colours the cells green where the vendor claims a feature, and picks the tool with the most green. Three weeks later the team discovers that the winning tool cannot export its data, and that the criterion she weighted most heavily was the one the team cared about least.

> **Definition — Decision matrix:** a structured table in which options are listed against criteria, each option is scored on each criterion, and the scores are combined using explicit weights to rank the options.

> **Definition — Criterion:** a dimension on which the options are judged, such as fit to the work, ease of use, integration or cost.

> **Definition — Weight:** the relative importance given to a criterion, usually expressed so that the weights sum to one or to 100 per cent.

**Why it matters**

- A matrix makes the reasoning visible, so others can challenge it.
- It separates the question "is this option good enough?" from "which option is better?".
- It forces the buyer to state, before looking at demonstrations, what the tool must do.
- A poorly built matrix produces a confident-looking ranking that reflects the demonstrations rather than the need.

---

## Start With the Job, Not the Options

- A matrix ranks options against a **job to be done**. The job must be stated in terms of the work: the tasks, the users, the volumes, the data and the consequences of error.
- Criteria are then derived from the job. A criterion that does not follow from the job should be removed, however attractive it looks in a demonstration.
- Write the job before opening the first vendor document. Once a demonstration has been seen, the buyer tends to describe the job in the demonstrated tool's terms.

> **Watch out:** a criteria list copied from a vendor's comparison chart measures the vendor's priorities. Build the list from the work.

### Designing criteria that can be scored

A good criterion has four properties, and each property can be checked by asking a question.

- **Observable** — can a scorer see evidence of it? "Produces summaries a reviewer accepts with light edits" is observable; "is intelligent" is not.
- **Distinct** — does it overlap with another criterion? If two criteria both reward speed, speed is counted twice and the weights are distorted. Check each pair for double counting.
- **Complete for the job** — if every criterion were scored at the top level, would the job be done? Missing criteria are as dangerous as redundant ones, and they are the ones a demonstration rarely reveals.
- **Bounded in number** — a long list is hard to score consistently and easy to dominate with one favourite. Keep the number small enough that each scorer can apply every anchor the same way; the right number follows from the job rather than from a target.

> **Definition — Double counting:** giving the same underlying quality weight in more than one criterion, so that it influences the total more than the team intended.

> **Watch out:** a criterion such as "innovation" or "future-proofing" is rarely observable on the day of the decision. If it matters, convert it into an observable test, such as the vendor's documented release pattern, or leave it out of the weights and treat it as a risk to be managed.

---

## Gates Before Scores

Not every requirement is a trade-off. Some requirements are pass-or-fail: a legal constraint on where data may be processed, a requirement that the team can export its data, or a requirement for a particular integration that the team cannot do without.

> **Definition — Gate (knockout criterion):** a requirement that an option must meet in full before it is scored at all.

- Apply gates first, as a checklist of yes or no answers.
- An option that fails a gate is excluded, not scored low. Scoring a gate failure as "2 out of 5" allows a strong performance elsewhere to compensate for a requirement the business cannot waive.
- Keep the gate list short. Every gate removes options, and a long list of gates can quietly become a preference for the incumbent.

**Figure 1.** From the job to a recorded decision.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    J["Define the job<br/>tasks, users, data, consequences"]
    C["Derive criteria<br/>from the job"]
    G{"Pass every gate?"}
    X["Excluded<br/>recorded with the reason"]
    S["Score each remaining option<br/>on an anchored scale"]
    W["Weight the criteria<br/>and compute totals"]
    T{"Does the ranking survive<br/>plausible weight changes?"}
    R["Record the decision<br/>and its assumptions"]
    F["Test the weights again<br/>and find the disputed criterion"]

    J ==> C ==> G
    G -- "no" --> X
    G -- "yes" --> S ==> W ==> T
    T -- "yes" --> R
    T -- "no" --> F
    F -.-> W

    class J core
    class C,S,W key
    class G,T accent
    class X caution
    class R good
    class F detail
```

---

## Anchored Scales

A score is only as good as the meaning attached to it. A scale from 1 to 5 with no definitions records the scorer's mood.

- **Anchor each level** with an observable description, such as "completes the team's three reference tasks without manual correction" for the top level.
- **Score against the job, not against the field.** A tool that is the best on the market may still fail the team's tasks.
- **Score from evidence, not from claims.** Evidence is a test run on the team's material, a reference customer's account, or a documented behaviour. A vendor's statement is recorded as a claim and scored at the level of its support.
- **Score in a blind or staged way where possible.** The person who scores the demonstration should not also be the person who set the price.

> **Watch out:** the scores of an option that was demonstrated first, or most impressively, tend to anchor the scores of the options that follow. Staged scoring — all options scored on one criterion before the next — reduces this risk.

---

## Setting Weights

The weights express the buyer's judgement of importance. They are the most contested part of any matrix and the part most often set without discussion. Three approaches are common.

- **Direct allocation** — the team distributes 100 points across the criteria. It is quick and transparent, and it is easy to explain.
- **Equal weights** — each criterion receives the same weight. It needs no debate about relative importance, and it is more robust than it looks (the Dawes study card gives the evidence).
- **Pairwise comparison** — each pair of criteria is compared and the comparisons are converted into weights, as in the analytic hierarchy process described in the next part.

**Table 1.** Three ways of setting weights, compared.

| Attribute | Direct allocation | Equal weights | Pairwise comparison (AHP) |
|---|---|---|---|
| Effort to set | Low to moderate | Very low | Moderate to high; grows with the number of criteria |
| Internal consistency checked | Not by the method | Not needed | Yes, with a consistency ratio |
| Main risk | Scores drift to the criteria the buyer already understands | Ignores genuine differences in importance | Judgements may be inconsistent, and the scale is debated |
| Best used when | The team can agree on importance quickly | Criteria seem comparably important, or the team disagrees | Importance is contested and several criteria are close |

---

## Pairwise Comparison and the Analytic Hierarchy Process

> **Definition — Analytic hierarchy process (AHP):** a method that decomposes a decision into a goal, criteria and options, compares the elements in pairs, and derives priority weights from those comparisons.

**Study card — Saaty, analytic hierarchy process**

- **Source:** Thomas L. Saaty developed the method and set it out in a book on the subject.
- **Design:** the decision-maker compares each pair of elements on a numerical scale of relative importance.
- **Result:** the pairwise judgements are converted into a set of priority weights.
- **Consistency:** the method includes a check on whether the judgements agree with each other. The cut-off used for that check, and the scale itself, are debated.
- **Contested:** the scale and the cut-off have been questioned, and alternative scales proposed. The method is widely used, but neither choice is settled.

> **Watch out:** the consistency check shows that the judgements agree with each other. It does not show that they are correct. A consistent set of wrong judgements passes the test.

**Figure 2.** The steps of a pairwise weighting exercise.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    A["Structure the decision<br/>goal, criteria, options"]
    B["Compare criteria in pairs<br/>on a numerical scale"]
    C["Derive priority weights<br/>from the comparisons"]
    Q{"Consistency check<br/>passed?"}
    R["Revise the judgements<br/>that conflict"]
    D["Use the weights<br/>in the weighted total"]

    A ==> B ==> C ==> Q
    Q -- "no" --> R
    R -.-> B
    Q -- "yes" --> D

    class A core
    class B,C key
    class Q caution
    class D good
```

---

## Scoring and Totals

The total for each option is the weighted sum of its scores:

> **Formula — Weighted total:** total = Σ (weight × score), where the weights sum to 1 and the scores are on the same scale for every criterion.

**Worked example (illustrative): three tools, five criteria**

Three tools have passed the gates. Scores run from 1 (fails the job) to 5 (meets the job fully). The weights are 30, 20, 20, 15 and 15 per cent.

1. **Tool P** — 4 × 0.30 + 4 × 0.20 + 3 × 0.20 + 3 × 0.15 + 4 × 0.15 = 1.20 + 0.80 + 0.60 + 0.45 + 0.60 = **3.65**.
2. **Tool Q** — 5 × 0.30 + 3 × 0.20 + 4 × 0.20 + 4 × 0.15 + 2 × 0.15 = 1.50 + 0.60 + 0.80 + 0.60 + 0.30 = **3.80**.
3. **Tool R** — 3 × 0.30 + 5 × 0.20 + 5 × 0.20 + 2 × 0.15 + 3 × 0.15 = 0.90 + 1.00 + 1.00 + 0.30 + 0.45 = **3.65**.

**Table 2.** Illustrative scores and totals for the worked example.

| Criterion (weight) | Tool P | Tool Q | Tool R |
|---|---|---|---|
| Fit to the job (30%) | 4 | 5 | 3 |
| Ease of use (20%) | 4 | 3 | 5 |
| Integration (20%) | 3 | 4 | 5 |
| Cost (15%) | 3 | 4 | 2 |
| Vendor support (15%) | 4 | 2 | 3 |
| **Total** | **3.65** | **3.80** | **3.65** |

*Illustrative figures; the tools are invented.*

- On these weights Tool Q leads, and Tools P and R tie.
- The tie should prompt a closer look, not a coin toss: the matrix has shown where the decision is sensitive.

> **Watch out:** on a 1–5 ordinal scale, a difference of 0.15 is not a measured difference. The scores are ranks of quality; the arithmetic is a convenient summary, not a precise instrument.

---

## Sensitivity: Does the Winner Survive a Change of Mind?

A ranking is only as stable as the weights behind it. The test is to vary the weights within a plausible range and see whether the order changes.

- Suppose the team decides that vendor support deserves more weight, and task fit a little less: support 25 per cent, task fit 20 per cent, with the other weights unchanged.
- Tool P then totals 3.65, Tool R totals 3.65, and Tool Q falls to 3.50.
- The leader has changed. The decision depends on a judgement that the team has not yet agreed.

**Figure 3.** How the order of options changes as one criterion's weight changes.

![Figure 3. How the order of options changes as one criterion's weight changes](fig-B10-weight-sensitivity.svg)

**Figure 4.** A comparison against a reference option, as in the Pugh method.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    D["Choose a reference option<br/>the datum, often the current tool"]
    E["Compare each other option<br/>with the datum on each criterion"]
    M["Rate each criterion as<br/>better, same or worse"]
    N["Count the better and<br/>worse ratings per option"]
    H["Use the counts to guide a<br/>hybrid or a further test"]
    W["Weighted adaptations are<br/>possible, but counts are not summed"]

    D ==> E ==> M ==> N ==> H
    N -.-> W

    class D core
    class E,M key
    class N detail
    class H good
    class W caution
```

---

## Study Card — Dawes on Improper Linear Models

**Study card — Robyn M. Dawes, "The Robust Beauty of Improper Linear Models in Decision Making" (1979)**

- **Design:** Dawes compared predictions made by people with predictions from linear models in which the weights were set by a non-optimal method. The improper weights included equal weights, weights taken from a judge's intuition, and random weights. The comparison concerned predicting a numerical criterion from numerical predictors.
- **Results:**
  - Improper linear models were superior to clinical judgement on this task.
  - Equal, or unit, weighting was robust across the applications considered.
  - Models built from a judge's own predictions still did better than that judge.
- **Conclusion:** in a prediction task with numerical inputs, the choice of predictors matters more than the precise weights, and simple weighting is often good enough.
- **Contested:** the result is established for its own kind of task. Extending it to a choice among AI tools, where the criteria are partly judgements rather than measured predictors, is an extrapolation. Dawes also considered the resistance to linear models in social decisions, which remains a live question.

> **Watch out:** equal weights are robust *in the sense of not being badly wrong*. They do not identify the correct weights; they simply avoid claiming precision the team does not have.

---

## Origins of the Reference-Option Method

- The Pugh matrix is attributed to Stuart Pugh, a British engineer who worked on engineering design.
- The method compares each option with a reference option on each criterion, marking each as better, the same or worse.
- The traditional form does not sum the marks. It shows counts, and uses them to guide the choice of a stronger concept or a hybrid.
- Weighted variants exist; they are later adaptations rather than the original form.

> **Key point:** the reference-option method is useful for developing options, not only for ranking them. It asks the team which parts of a candidate are better than the current tool and which are worse.

---

## Controlling Bias in the Scoring Process

- **Demonstration bias** — an impressive live demonstration raises every score for that vendor. Score each criterion against the team's own test material, not the vendor's script.
- **Anchoring on price** — when cost is visible early, it pulls the other scores towards the price that was seen. Score capability before cost is revealed, and record the order.
- **Single-criterion dominance** — one criterion with a very high weight decides the outcome. Check the share of the total each criterion contributes.
- **Scorer disagreement** — if two scorers differ by two or more points on the same criterion, discuss the evidence before averaging. An average hides the disagreement.
- **Post-hoc weighting** — changing the weights after the scores are known to favour a preferred option. Lock the weights in writing before the scores are entered.

**Figure 5.** A staged scoring sequence that limits anchoring and demonstration bias.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    W["Lock the criteria and weights<br/>in writing"]
    T["Run every option on the<br/>team's own test material"]
    S["Scorers score separately<br/>one criterion at a time"]
    P["Reveal price only after<br/>capability scores are recorded"]
    D{"Do two scorers differ<br/>by two or more points?"}
    E["Discuss the evidence<br/>and rescore"]
    R["Record final scores<br/>with the evidence"]

    W ==> T ==> S ==> P ==> D
    D -- "yes" --> E
    E -.-> S
    D -- "no" --> R

    class W core
    class T,S,P key
    class D accent
    class E caution
    class R good
```

> **In practice:** the matrix is a record of reasoning, not a machine that ends argument. Its value lies in the discussion it forces about the job, the weights and the evidence.

---

## Case Study (illustrative): A Matrix That Chose the Wrong Tool

- **Situation:** an analytics team of forty people had to replace a tool used for drafting analysis summaries. Three candidates were shortlisted.
- **Problem:** the team's matrix was built from the vendors' feature comparison. Fourteen criteria were weighted equally. The winning tool had the most features but could not export its summaries to the team's publishing system.
- **Diagnosis:**
  1. The criteria were drawn from the vendors' materials, not from the work.
  2. Export and publishing integration were criteria, not gates. A tool that could not export was given a score of 2 and carried on.
  3. Equal weights across fourteen criteria let breadth of features outweigh depth of fit to the job.
- **Actions:**
  1. The team rewrote the job as six tasks drawn from a month of real work.
  2. It made export and publishing integration gates.
  3. It reduced the criteria to five and set the weights by direct allocation, with the reasons written down.
  4. It scored each candidate on the team's own tasks, with scorers working separately.
  5. It ran the sensitivity test and found that the second-ranked tool won when integration was weighted more heavily.
- **Result:** the team chose the second-ranked tool, which passed its gates and scored well on the tasks.
- **Side effects / caveats:** the process took longer, and two scorers were initially unwilling to change their scores after the rewritten criteria were introduced.
- **Lesson:** the matrix is only as good as its criteria and gates. Most of the value came from rewriting the job, not from the arithmetic.

---

## Open Questions

- **Which weighting method is most reliable for AI tool selection?**
  - Evidence comparing methods in this setting is limited; most of the evidence comes from other domains.
- **Are the scale and consistency cut-off used in pairwise methods appropriate?**
  - The choice of scale and cut-off is debated in the methodological literature; the debate is unresolved.
- **How should matrices handle criteria that change quickly?**
  - Model capabilities and prices can shift between evaluation and contract. A matrix records a point in time, and it is not yet clear how often it should be rebuilt.
- **Can a matrix capture uncertainty?**
  - Most matrices produce a single total. Probabilistic or range-based scores are possible but rarely used in practice.

---

## Summary

- A **decision matrix** ranks options against criteria, using explicit scores and weights.
- **Start from the job.** Criteria derived from vendor materials measure the vendor's priorities.
- **Gates** are pass-or-fail requirements; an option that fails one is excluded, not scored low.
- **Anchored scales** define what each score means and are scored from evidence rather than claims.
- Weights can be set by **direct allocation**, **equal weights** or **pairwise comparison**. Each has a different cost and risk.
- The **analytic hierarchy process** derives weights from pairwise comparisons, with a consistency check; the choice of scale and cut-off is debated.
- **Dawes (1979)** found that simple, equal or unit weights performed robustly on numerical prediction tasks; the extension to tool selection is an extrapolation.
- The **weighted total** is an ordinal summary; small differences are not precise measurements.
- **Sensitivity analysis** shows whether the winner survives plausible changes in weights.
- Control **demonstration bias**, **anchoring**, **single-criterion dominance** and **post-hoc weighting** by process, not by good intentions.

---

## Self-Check

1. Why should the criteria of a matrix be derived from the job rather than from vendor comparison charts?
2. What is the difference between a gate and a criterion, and why does scoring a gate failure as a low score mislead the decision?
3. Write three anchored descriptions for the top, middle and bottom levels of a five-point scale for one criterion of your choice.
4. Compare direct allocation, equal weights and pairwise comparison on effort, consistency checking and main risk.
5. Explain what the consistency ratio measures and what it cannot tell you.
6. Describe what Dawes's 1979 comparison found, and state the limit that applies when extending it to AI tool choice.
7. Using the worked example, which tool leads on the original weights, and why does the ranking change when support weighs 25 per cent?
8. Why is a difference of 0.15 on a 1–5 scale not a precise measurement?
9. Explain how the reference-option method differs from a weighted total.
10. Name two bias controls, and describe a process change for each.
11. A team's preferred option ranks first only when one criterion carries 40 per cent of the weight. What should the team do, and what should it record?
12. In the case study, why did making export a gate change the outcome more than rebalancing the weights would have?
13. A scorer gives an option 5 on a criterion and another scorer gives 2. Describe a sound process for resolving the difference.

### Answer Key

1. Criteria from vendor charts reflect what the vendor chooses to advertise. Criteria derived from the job measure what the team needs, so the matrix tests fit to the work rather than breadth of features.
2. A gate is pass-or-fail and excludes an option; a criterion is a trade-off. A low score on a gate lets strength elsewhere compensate for a requirement the business cannot waive, which makes an unacceptable option look acceptable.
3. Example for "data export": top level — the full dataset exports in a documented, machine-readable format and re-imports into a second tool with no manual correction; middle — the core dataset exports but some fields need manual rebuilding; bottom — export is possible only as a document or with loss of structure.
4. Direct allocation is quick and transparent, with no built-in consistency check, and its main risk is that the buyer distributes points towards familiar criteria. Equal weights need no debate and avoid false precision, but ignore real differences in importance. Pairwise comparison captures relative importance and checks consistency, but takes more effort and depends on a contested scale.
5. The consistency ratio indicates whether the pairwise judgements agree with each other. It cannot show that the judgements are correct, that the criteria are right, or that the scale is the best one for the decision.
6. Improper linear models, including equal weights, outperformed clinical judgement when predicting a numerical criterion from numerical predictors, and unit weights were robust. The limit is scope: the result concerns numerical prediction, and applying it to tool selection with partly judgemental criteria is an extrapolation.
7. Tool Q leads on the original weights with 3.80. When support rises to 25 per cent and task fit falls to 20 per cent, Tool Q drops to 3.50, while Tools P and R both total 3.65, so the leader changes.
8. The scores are ordinal ranks of quality on a scale with no guaranteed equal intervals. The arithmetic gives a summary, and a small difference may reflect scorer variation rather than real superiority.
9. A weighted total combines scores into a single number per option. The reference-option method compares each option with a datum on each criterion, shows counts of better and worse ratings, and does not sum them in its traditional form; it is used to develop and combine options.
10. Demonstration bias can be controlled by scoring against the team's own test material. Anchoring on price can be controlled by scoring capability before cost is revealed and recording the order. Other controls include staged scoring, locking the weights before scoring, and requiring evidence for any score of four or five.
11. The team should check the dependence on that single criterion, test whether the weight is justified by the job, and record the sensitivity finding. If the weight is genuinely right, the team should say so and accept the dependence; if not, it should rebalance and rescore.
12. A gate removes an option regardless of its other strengths, whereas rebalancing weights only changes how much the failure counts. The case required an absolute requirement, so only a gate expressed that requirement correctly.
13. Discuss the evidence each scorer used, check whether the anchored description was read in the same way, and rescore after agreement. Averaging the two scores without discussion would hide a disagreement about what the criterion means.

---

## Glossary

| Term | Meaning |
|---|---|
| Analytic hierarchy process | A method that derives weights from pairwise comparisons of goals, criteria and options. |
| Anchored scale | A scoring scale with an observable description for each level. |
| Consistency ratio | A measure of whether pairwise judgements agree with each other. |
| Criterion | A dimension on which options are judged. |
| Datum (reference option) | The option against which each other option is compared in the reference-option method. |
| Decision matrix | A table of options against criteria, with scores and weights. |
| Direct allocation | Setting weights by distributing a fixed total of points across criteria. |
| Equal weights | Giving every criterion the same weight. |
| Gate | A pass-or-fail requirement that an option must meet before it is scored. |
| Sensitivity analysis | Testing how the ranking changes when weights or scores change. |
| Weight | The relative importance given to a criterion. |
| Weighted total | The sum of each score multiplied by its weight. |
