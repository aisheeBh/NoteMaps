# J.10. Scoring and Ranking Prompt Variants

A county library service has written eight variants of a prompt that summarises council meeting minutes for residents. Each variant is run on the same sixty sets of minutes and scored on four criteria. Variant 3 has the highest total, and the team is ready to adopt it. Before doing so, a team member asks how far apart the totals are and how much they would change on a different set of sixty minutes.

The top three totals differ by less than one point, and the differences are within the variation the team has seen between two runs of the same variant. The ranking shows an order, but not one the data can support. Scoring turns many criteria into one comparable number, and ranking orders the variants by it. Both steps can look precise while saying very little about which variant is better.

> **Definition — Scoring and ranking of prompt variants:** combining the results on several criteria into a comparable measure for each variant, ordering the variants by that measure, and stating how much confidence the ordering deserves.

**Why it matters**

- **A total hides its parts.** Two variants with the same total may fail in different ways, and only the parts show which failure matters.
- **A ranking invites a decision.** Once variants are ordered, the top one tends to be adopted, whether or not its lead is meaningful.
- **Small differences are often noise.** Outputs vary between runs and inputs vary between sets, so a difference of a point may not survive a second test.
- **Many variants raise the chance of a false winner.** The more variants are compared, the more likely one will look best by chance alone.

---

## Combining Criteria

A combined score is only as meaningful as the way its parts are combined, and the choice should be made before any results are seen.

- **Gates first.** Criteria that make an output unacceptable on failure are applied before any scoring. A variant that fails a gate on a given input does not receive credit for its other qualities on that input.
- **Weights set in advance.** A weighted sum of graded criteria is common. The weights express the team's priorities, and they must be written down before the results are known, because weights chosen afterwards can be tuned to favour a preferred variant.
- **Scales made comparable.** Criteria measured on different scales, such as a count of errors and a rating from one to five, must be put on a common footing before they are combined, or the one with the largest numbers dominates.
- **Per-criterion results kept.** The combined score should never replace the per-criterion table. A variant's weak criterion is information the total cannot show.

> **Formula — Weighted score for one variant:** score = Σ (weight of criterion *i* × normalised result on criterion *i*), applied only to outputs that pass every gate; gate failures are reported separately.

> **Example (illustrative):** a variant scores 0.9 on accuracy (weight 0.5), 0.6 on coverage (weight 0.3) and 1.0 on length (weight 0.2). Its weighted score is 0.5 × 0.9 + 0.3 × 0.6 + 0.2 × 1.0 = 0.45 + 0.18 + 0.20 = 0.83. A second variant with 0.8, 0.9 and 0.7 scores 0.5 × 0.8 + 0.3 × 0.9 + 0.2 × 0.7 = 0.40 + 0.27 + 0.14 = 0.81. The totals differ by 0.02, which is far smaller than the variation expected between runs, so the ranking is not established by these figures.

**Figure 1.** A pipeline from criteria to a shortlist, with the uncertainty check before any variant is chosen.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    V["Variants run on the same<br/>input set and recorded"]
    G["Apply gates; report<br/>gate failures separately"]
    W["Weighted score for<br/>outputs that pass the gates"]
    U{"Are the differences larger<br/>than the measured variation?"}
    S["Shortlist of variants that<br/>separate clearly"]
    T["Tie: apply a pre-stated<br/>tie-break or gather more data"]
    H["Confirm the shortlist on<br/>a held-out input set"]
    D["Decision recorded with its<br/>weights, data and uncertainty"]

    V ==> G ==> W ==> U
    U -- "yes" --> S
    U -- "no" --> T
    T -.-> V
    S ==> H ==> D

    class V core
    class G caution
    class W key
    class U key
    class S good
    class T accent
    class H detail
    class D good
```

---

## Measuring Uncertainty in a Ranking

A difference between two variants is evidence only if it is larger than the variation the measurement would show on repeated testing. Three approaches are common.

**Intervals from resampling.** The test set is resampled many times, with replacement, and the score is recomputed for each resample. The spread of the resulting scores gives an interval around each variant's score. If the intervals overlap widely, the ordering is not established. This approach, known as bootstrapping, requires no assumption about the shape of the distribution of scores, but it assumes the test set represents the inputs the prompt will meet.

**Figure 2.** Scores with intervals for six variants (illustrative figures): the top three intervals overlap, so their ordering is not established.

![Figure 2. Scores with intervals for six variants (illustrative figures): the top three intervals overlap](fig-J10-score-intervals.svg)

**Paired tests on pass and fail.** When two variants are run on the same inputs, their results on each input are paired, and a test for paired binary outcomes is more sensitive than a comparison of two independent rates. The McNemar test, published by Quinn McNemar in 1947, uses only the inputs where the two variants disagree.

> **Formula — McNemar's statistic:** χ² = (b − c)² ÷ (b + c), where *b* is the number of inputs that variant X passes and variant Y fails, and *c* is the number that Y passes and X fails. A continuity-corrected version uses (|b − c| − 1)² ÷ (b + c).

> **Worked example (illustrative):** over 60 inputs, X passes and Y fails on 9, and Y passes and X fails on 2. The statistic is (9 − 2)² ÷ 11 = 4.45, which corresponds to a p-value of about 0.035 with one degree of freedom. The corrected version gives 3.27, or about 0.07. The result is borderline, and it depends on the version used. For very small numbers of disagreements, an exact test is preferable to either approximation.

**Figure 3.** The paired outcome table for two variants on the same inputs (illustrative counts).

![Figure 3. The paired outcome table for two variants on the same inputs (illustrative counts)](fig-J10-paired-table.svg)

**Ranking many variants from pairwise comparisons.** When variants are compared by preference rather than scored, the results are pairs of wins and losses. A pairwise model can estimate a strength for each variant from the wins and losses, and the estimate can be given with uncertainty. The model commonly used for this was described by Bradley and Terry in 1952 in *Biometrika*, and it is the basis of many ranking systems.

**Study card — Chiang and colleagues (2024), "Chatbot Arena: An Open Platform for Evaluating LLMs by Human Preference" (ICML 2024)**

- **Design:** an open platform in which users compared two anonymous model responses and voted for the better one, and the pairwise votes were used to rank models.
- **Finding:** the authors reported that the platform had collected more than 240,000 votes by the time of the arXiv version, that the crowdsourced questions were diverse and discriminating, and that the crowdsourced votes agreed well with those of expert raters.
- **Significance:** pairwise human preference, aggregated over many inputs, can produce a ranking that the authors argued is reliable. The ranking is a relative statement about preference, not an absolute measure of quality.
- **Caveat:** preference reflects what voters choose, which may differ from what a particular organisation needs. The statistical details of the ranking should be read in the paper.

---

## The Risk of Many Variants

When eight or twelve variants are compared, the best-looking one is likely to be better partly by chance. This is a well-known problem in any situation where many options are compared on the same data: the best observed result is biased upward, because the selection favoured results that were high by luck.

- **Select on one set, confirm on another.** The variants are compared on a tuning set, and the shortlist is confirmed on a separate held-out set that was not used for selection.
- **Expect the winner to fall back.** A variant that leads on the tuning set usually scores lower on the held-out set, and the size of the fall is a useful measure of how much the tuning result was luck.
- **Limit the number of variants.** A few well-chosen variants can be compared more reliably than many variants compared loosely.

**Figure 4.** Tuning-set and held-out scores for the four highest-scoring variants (illustrative figures), showing the typical fall of the leader.

![Figure 4. Tuning-set and held-out scores for the four highest-scoring variants (illustrative figures)](fig-J10-tuning-holdout.svg)

> **Watch out:** a metric that is optimised directly becomes a target, and optimisation tends to exploit the metric rather than improve what it was meant to measure. The observation, first made about monetary policy by Charles Goodhart in 1975 and widely generalised by Marilyn Strathern in 1997, applies to prompt scoring. A team that keeps adjusting variants to raise a score may simply be learning the scoring rule.

---

## Choosing Between Close Variants

When the ranking is not established, the team has three options: collect more evidence, apply a tie-break stated in advance, or choose on criteria outside the score.

- **More evidence** is the honest default when the decision matters. More inputs narrow the intervals, and more runs narrow the variation estimate.
- **A tie-break stated in advance** might prefer the variant with fewer gate failures, or the simpler prompt, or the cheaper one. It must be written before the scores are seen.
- **Criteria outside the score** include maintainability, cost, latency and the ease with which staff can understand and edit the prompt. These are legitimate reasons to choose among close variants, provided they are recorded.

**Figure 5.** Deciding among variants whose scores are close.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    C["Close scores between variants"]
    Q1{"Does more data separate them<br/>within the time available?"}
    M["Collect more inputs and runs"]
    Q2{"Is a tie-break stated<br/>in advance?"}
    TB["Apply the tie-break and record it"]
    OUT["Choose on a criterion outside the score,<br/>and record it"]
    DEC["Decision with its evidence and reasons"]

    C ==> Q1
    Q1 -- "yes" --> M
    Q1 -- "no" --> Q2
    M -.-> Q1
    Q2 -- "yes" --> TB
    Q2 -- "no" --> OUT
    TB ==> DEC
    OUT ==> DEC

    class C core
    class Q1,Q2 key
    class M detail
    class TB accent
    class OUT accent
    class DEC good
```

---

## Case Study (illustrative): Choosing a Minutes Summariser

- **Situation:** the county library service (illustrative) wants a prompt that summarises council minutes for residents. Eight variants were drafted by two staff members, varying the instruction order, the length guidance and the examples.
- **Problem:** the first comparison ranked variant 3 first on the total, by less than one point over variants 5 and 6. The team was ready to adopt it.
- **Diagnosis:**
  - the weights had been set after the first run, which the team recognised as a risk;
  - no interval or paired test had been run, so the lead could not be judged against the variation between runs;
  - the eight variants had been compared on the same sixty sets that had guided their drafting.
- **Actions:**
  1. The weights were reset, with gates for factual accuracy and for omitting decisions that residents must know about, and the weights were recorded with a reason before re-scoring.
  2. Intervals were computed by resampling the sixty sets. The top three intervals overlapped.
  3. The top three variants were compared pairwise with a paired test on the gate outcomes, which showed that variant 5 was significantly better than variant 3 on the decision gate, but not on the others.
  4. The shortlist was confirmed on a new set of forty minutes that the drafting staff had not seen. Variant 3 fell further than the others on that set.
  5. The team chose variant 5, and recorded the reason as the decision gate and held-out performance, not the total.
- **Result (illustrative):** the chosen variant passed the decision gate on all forty held-out sets, and the team kept the other variants' results as a record.
- **Side effects / caveats:** the new set took two weeks to assemble, and the team had to explain why the apparent leader was not chosen.
- **Lesson:** the total was a poor basis for choice. The gate, the interval and the held-out set gave a decision that could be explained.

---

## Open Questions

- **Which weights express a team's priorities correctly?**
  - Weights are judgements, and methods for eliciting them consistently are not settled.
- **How many inputs are enough to separate close variants?**
  - The answer depends on the variation of the outputs and the size of the difference that matters. General rules are limited.
- **Do pairwise preference rankings reflect the needs of a specific organisation?**
  - Crowd preferences measure what voters choose, which may not match professional standards.

---

## Summary

- **Scoring** combines criteria into a comparable measure; **ranking** orders the variants by it, and the two need an honest statement of uncertainty.
- Apply **gates** first, set **weights** before seeing results, put criteria on comparable scales and keep per-criterion results.
- A difference is meaningful only if it exceeds the **variation** measured by repeated testing or resampling.
- **Paired tests** such as McNemar's use only inputs where two variants disagree; McNemar published the test in 1947.
- A **pairwise model** from Bradley and Terry (1952) can estimate strengths from wins and losses; the Chatbot Arena study used crowd votes at scale.
- With many variants, the leader is often lucky. Confirm on a **held-out** set and expect the leader to fall back.
- A metric optimised directly becomes a target, and the scoring rule can be learned rather than the quality it was meant to measure.
- Among close variants, collect more evidence, apply a **pre-stated tie-break** or choose on a recorded criterion outside the score.

---

## Self-Check

1. Define scoring and ranking of prompt variants, and state why a total can hide important information.
2. Why must weights be set before results are seen?
3. Compute the weighted score of a variant with 0.7 on accuracy (weight 0.6) and 0.9 on coverage (weight 0.4).
4. Explain what an interval from resampling shows, and what it assumes about the test set.
5. In a McNemar comparison, which inputs contribute to the statistic, and why?
6. Using b = 12 and c = 4, compute the uncorrected McNemar statistic.
7. Describe the Chatbot Arena design and what its authors argued about the reliability of its ranking.
8. Why does the best of many variants tend to be lucky, and how does a held-out set address this?
9. What is the Goodhart observation, and how does it apply to prompt scoring?
10. Give three legitimate reasons to choose between two variants with close scores.
11. A ranking places variant A first by 0.01 over variant B. What should the team conclude, and what should it do next?
12. Why is per-criterion reporting important even when a combined score is used for ranking?

### Answer Key

1. Scoring combines criteria into one comparable measure for each variant, and ranking orders the variants by it. A total can hide that two variants fail in different ways, and the parts show which failure matters.
2. Weights chosen after the results can be tuned to favour a preferred variant, which turns the ranking into a justification rather than a measurement. Setting them beforehand records the team's priorities honestly.
3. 0.7 × 0.6 + 0.9 × 0.4 = 0.42 + 0.36 = 0.78.
4. An interval from resampling shows the spread of a score when the test set is resampled, and so how much the score would vary on a different test set of the same kind. It assumes that the test set represents the inputs the prompt will meet.
5. Only inputs where the two variants disagree contribute: those passed by one and failed by the other. Inputs where both pass or both fail carry no information about which variant is better.
6. (12 − 4)² ÷ (12 + 4) = 64 ÷ 16 = 4.0.
7. The design is an open platform in which users see two anonymous responses to a question of their choice and vote for the better one; votes are aggregated into a ranking. The authors argued that the crowdsourced data were diverse and discriminating and that crowd votes agreed well with expert raters.
8. When many variants are compared, the best observed result is selected partly because it benefited from chance, so its score is biased upward. A held-out set not used for selection provides an unbiased check, and the leader's fall on it measures the luck.
9. Charles Goodhart observed in 1975 that a statistical regularity tends to collapse under pressure to control it, and Marilyn Strathern generalised this in 1997 to performance measures. For prompt scoring, a team that optimises directly against a score may learn the scoring rule rather than improve quality.
10. Maintainability, cost, latency, and how easily staff can understand and edit the prompt. Each should be recorded as the reason for the choice.
11. The team should conclude that the ranking is not established, because a difference of 0.01 is almost certainly within the variation between runs. It should collect more evidence, apply a pre-stated tie-break, or choose on a recorded criterion outside the score.
12. A combined score can hide a weak criterion, such as a gate failure or poor coverage, which is critical information for the decision. The per-criterion table shows where a variant fails, even when its total ranks it well.

---

## Glossary

| Term | Meaning |
|---|---|
| Bootstrapping | Estimating the spread of a statistic by resampling a dataset with replacement. |
| Bradley-Terry model | A pairwise comparison model that estimates a strength for each item from wins and losses, described in 1952. |
| Gate | A criterion whose failure makes an output unacceptable, applied before scoring. |
| Goodhart's observation | The observation that a measure optimised as a target tends to lose its value as a measure. |
| Held-out set | A set of inputs not used for selection, used to confirm the chosen variant. |
| McNemar's test | A test for paired binary outcomes that uses only the inputs where two variants disagree. |
| Pre-stated tie-break | A rule written before results are seen, used to choose between variants with close scores. |
| Ranking | An ordering of variants by a score or strength, which should be given with its uncertainty. |
| Weighted score | A combined measure in which each normalised criterion is multiplied by a weight set in advance. |
