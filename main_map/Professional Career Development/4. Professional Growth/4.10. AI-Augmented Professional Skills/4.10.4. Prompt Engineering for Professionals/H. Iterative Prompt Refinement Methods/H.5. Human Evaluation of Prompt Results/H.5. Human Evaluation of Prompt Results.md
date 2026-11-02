# H.5. Human Evaluation of Prompt Results

A reply to a customer complaint can read beautifully and still skip the one question the customer asked. A reviewer who skims it will pass it; a reviewer who checks each question against the message will fail it. Human evaluation during refinement is the discipline that makes the second kind of reading consistent across people, outputs and days, so that a judgement about one prompt version means the same thing whoever made it.

> **Definition — Human evaluation of a prompt result:** a judgement made by a person, against written criteria, about whether an output produced by a prompt version meets a stated need.

**Why it matters**

- Refinement decisions are only as good as the judgements behind them. A change that looks like an improvement may be an improvement in tone while the facts got worse.
- Automated checks can confirm format, length and required fields. They cannot tell whether a reply answers the question that was asked, and that is the judgement a person must make.
- Without a shared method, two people reading the same outputs will disagree, and the team will argue about taste rather than about the prompt.
- A recorded human judgement, with its criteria and its agreement statistics, can be checked later by someone who was not in the room.

---

## Why Human Judgement Stays in the Loop

The judgement in question is the one a person makes while deciding whether a new prompt version is better than the last. Automatic checks and model-based scoring are different methods, and they are not treated here.

> **Definition — Test set:** a fixed set of inputs used to compare prompt versions, kept stable so that results can be compared across versions and over time.

Each version of a prompt is run on the same test set, and the outputs are judged against the same criteria.

- **Human judgement is the reference.** Any other method of scoring has to be compared with human judgement on the same outputs before its scores can be trusted.
- **Context is in the reader.** A rater knows the customer, the policy and the purpose of the reply. A prompt does not carry that knowledge into its own output, so the rater is the only one who can see a missing fact that does not appear in the text.
- **Bias is easier to remove than to notice.** A rater who knows which version produced an output, or who is tired, can score differently without any change in the output. The method below is built to expose such effects.

> **Study card — Chiang and Lee (2023), "Can Large Language Models Be an Alternative to Human Evaluations?" (Proceedings of ACL 2023)**
>
> - **Design:** language models were given the same instructions, sample texts and questions that human evaluators had received, for open-ended story generation and for adversarial attack tasks.
> - **Finding:** the model ratings followed the expert human ratings in ordering: texts that experts scored higher were also scored higher by the models. The authors reported that results stayed stable across different instruction formats and sampling methods.
> - **Significance:** a model's ratings are only worth using once they have been compared with careful human judgement on the same items. The human ratings are the yardstick.
> - **Caveat:** the study covered two task types. It does not show that model ratings can replace calibrated human judgement across all tasks, and agreement in ordering is not the same as agreement in absolute scores.

**Figure 1.** The steps by which a team moves from written criteria to a recorded human judgement, with calibration repeated until agreement is adequate.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    A["1. Fix the criteria<br/>before any output is read"]
    B["2. Write anchored rubric<br/>one row per criterion"]
    C["3. Calibrate on a practice set<br/>raters score alone, then compare"]
    D{"Agreement adequate<br/>on the practice set?"}
    E["Revise anchors and add<br/>examples at the boundaries"]
    F["4. Rate the test set<br/>blinded and in random order"]
    G["5. Check agreement<br/>on a shared overlap"]
    H["Record every disagreement<br/>with its suspected cause"]
    I["Decide and log the result<br/>against the prompt version"]

    A ==> B ==> C ==> D
    D -- "no" --> E ==> C
    D -- "yes" --> F ==> G ==> H ==> I

    class A,B,C,F,G key
    class D key
    class E accent
    class H detail
    class I good
```

> **Key point:** human judgement is valuable when it is repeatable. Repeatability comes from written criteria, anchored scales, blinding and recorded agreement, not from the skill of any one reader.

---

## Start From Criteria, Not Impressions

An impression is a verdict without a reason. "This reply is good" tells the next reader nothing about what was checked, and two people can hold the same impression for different reasons.

- **A criterion is an observable test.** "Every question in the message is answered" can be checked by pointing to a sentence. "Helpful" cannot.
- **One criterion, one judgement.** A criterion such as "accurate and polite" combines two things that may move in opposite directions, and a rater will average them without saying so.
- **Substance is separate from presentation.** Tone, layout and length are real properties of a reply, but a confident tone is not evidence of a correct fact. Score the facts and the usefulness apart from the voice.
- **Critical criteria are gates.** Some failures end the discussion whatever else the output does well: a wrong deadline in a legal letter, a missing safety instruction, or an invented policy clause. These are scored pass or fail.

> **Watch out:** words such as "professional", "clear" and "good" are not criteria. They are the names of criteria that have not yet been written.

### Choosing the number of levels

- **Two levels (pass or fail)** suit gates and criteria with a clear threshold.
- **Three to five levels** suit criteria where the degree of failure matters, such as completeness or accuracy of a summary.
- **Many fine-grained levels** ask raters to separate outputs that the anchors cannot distinguish. More levels rarely produce more information unless each one is described sharply.

---

## Writing an Anchored Rubric

> **Definition — Rubric:** a set of criteria, each with a scale whose levels are described well enough that two people applying it reach the same level for the same output.

> **Definition — Anchor:** the written description of what an output looks like at one level of a rubric scale.

Without anchors, a scale of one to five is a set of numbers that each rater interprets privately.

**Figure 2.** One criterion from a rubric for complaint replies, with an anchor for each of four levels (illustrative rubric row).

![Figure 2. One criterion from a rubric for complaint replies, with an anchor for each of four levels (illustrative rubric row)](fig-H5-rubric-anchors.svg)

### Rules for writing anchors

- **Describe what can be seen.** "Answers two of the three questions" can be checked against the message. "Mostly complete" depends on what the rater expects.
- **Make each level differ from the next by a named feature.** Moving from level 2 to level 3 should change one thing, such as whether the answer to the last question is present.
- **State what does not count.** If length is not part of the criterion, say so. Otherwise raters will reward a long reply for its length.
- **Write the anchors from real outputs.** The best anchors are drawn from outputs the team has actually seen, including the awkward ones, because abstract descriptions drift.
- **Keep the wording stable.** Anchors are a version too. A change to an anchor changes what the scores mean, so it should be logged with the reason.

### The anchor test

- Give a second person only the criterion, the anchor text and one output, and ask for a level.
- If the level differs from the one the writer intended, the anchor is ambiguous. The anchor should be rewritten, not the rater corrected.
- Repeat the test on outputs that sit between two levels, because those are where anchors most often fail.

> **In practice:** teams that keep a short "example bank" of outputs for each anchor find that new raters reach the intended level faster than with written text alone.

---

## Absolute Scores Compared With Comparisons

There are three common ways to record a human judgement, and each answers a different question.

**Table 1.** Three ways to record a human judgement of prompt outputs, with what each answers and where it is weakest.

| Method | What the rater produces | Strength | Weakness | Best use |
|---|---|---|---|---|
| Absolute score on a rubric | A level on each criterion for one output | Gives a profile across criteria and a level that can be compared over time | Scales drift across sessions and raters use the middle of a scale differently | Tracking criteria over a series of prompt versions |
| Pass or fail against criteria | A binary verdict for one output | Simple to agree on and easy to count | Hides how close a failure was | Gates such as a missing fact or a forbidden claim |
| Pairwise preference | Which of two outputs for the same input is better, or a tie | Small differences are easier to see side by side | Gives an order, not a level; needs more judgements as versions multiply | Choosing between two candidate versions |

- **Absolute scores** are the usual starting point. They drift, though: a rater who has read thirty weak outputs may score the thirty-first generously, and a rater who has read thirty strong ones may score it harshly. Anchors reduce this drift but do not remove it.
- **Pass or fail** is the most reliable verdict when the threshold is clear. It throws away detail, so it is best paired with a short note of what failed.
- **Pairwise preference** is attractive when two versions are close, because a rater can see the difference directly. It cannot say whether either version is acceptable on its own, so a team that relies on it alone can choose the lesser of two poor outputs.

> **Watch out:** a pairwise winner is not a passing output. Put an absolute gate on every output before a preference is recorded.

**In practice:** a common arrangement is a pass or fail gate for critical criteria, an absolute profile on the remaining criteria, and pairwise preference only when two versions must be chosen between. Each judgement is recorded with the criterion it was made against.

---

## Blinding and Presentation Order

> **Definition — Blinded rating:** a rating made without the rater knowing which prompt version produced the output.

A rater who knows which version produced an output is not judging the output alone. Expectation changes the reading: a rater who believes a new version should be better will look for its strengths and pass over its faults.

**Figure 3.** The path of one pair of outputs from the two prompt versions to a blinded preference and a later unblinding.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    V1["Output from version A<br/>for input 17"]
    V2["Output from version B<br/>for input 17"]
    R{"Random draw for<br/>this item only"}
    M["Remove version labels<br/>and file names"]
    P["Rater reads Output X<br/>and then Output Y"]
    J["Rater records preference,<br/>tie or a fail on either"]
    U["Unblind after all<br/>ratings are recorded"]

    V1 --> R
    V2 --> R
    R ==> M ==> P ==> J ==> U

    class V1,V2 detail
    class R accent
    class M,P key
    class J key
    class U good
```

### Practical blinding

- **Strip the labels.** Version numbers, file names, headers and any sign of the author are removed before the rater sees an output.
- **Randomise the order per item.** Each pair is shown in a random order chosen for that item, not a fixed order for the whole session. A fixed order lets a rater learn which side is which.
- **Do not hide real differences.** Removing a cue that the prompt was designed to change, such as the requested format, would blind the rater to the very thing being tested. Strip cues that are incidental; keep the outputs as they are otherwise.
- **Ask for a guess.** At the end of a session, ask each rater which version they think produced each output. If the guesses are right more often than chance would give, blinding has leaked, and the rater's scores should be treated with caution.

> **Watch out:** a rater may recognise the style of a version even with labels removed. The guess check is the only way to see whether this has happened.

---

## Calibration Sessions

> **Definition — Calibration session:** a session in which raters score the same practice outputs separately, compare their scores, discuss the differences and revise the anchors until their judgements converge.

Calibration is the work of making several raters apply the same criteria in the same way. It is done before any test set is rated, and it is repeated when the rubric changes.

- **Choose practice outputs that are not in the test set.** Once raters have seen an output and discussed it, it can no longer test them fairly.
- **Score alone first.** Each rater scores the practice set independently, with no discussion.
- **Compare on the spot.** The scores are placed side by side, and only the differences are discussed.
- **Explain each difference by its cause.** The discussion asks what the rater saw and which anchor it was judged against, not who was right.
- **Revise the anchor, then score a fresh practice set.** If the anchor was the problem, rewrite it. The fresh set checks that the revision worked.
- **Stop when agreement is steady,** not after a set number of meetings. A team that stops early tests on an anchor it has not yet fixed.

> **In practice:** after a calibration session, the changed anchors and the example outputs that motivated each change should be written into the rubric's change log, so that later raters can see why the anchor reads as it does.

---

## Measuring Inter-Rater Agreement

> **Definition — Inter-rater agreement:** the degree to which two or more raters give the same judgement on the same outputs, measured on a scale that allows for agreement by chance.

Agreement between raters is a fact about the scale and the raters, not about the prompt. It is measured on the same outputs, before and during testing, so that a disputed result can be placed on a known footing.

### Why percentage agreement is not enough

- Two raters who both pass most outputs will agree most of the time, even if neither is judging the criterion well.
- The raw percentage of matching calls therefore overstates agreement when one category dominates.
- A statistic that corrects for the agreement expected by chance is needed to tell real consistency from a skewed pass rate.

> **Study card — Cohen (1960), "A Coefficient of Agreement for Nominal Scales" (Educational and Psychological Measurement)**
>
> - **Design:** two raters each placed the same items into mutually exclusive categories, and their agreement was compared with the agreement expected from their individual category rates.
> - **Finding:** the paper introduced a coefficient, now called kappa, that gives the proportion of agreement left after chance agreement is removed. It runs from minus one to plus one, and zero indicates agreement no better than chance.
> - **Significance:** kappa became a standard starting point for two-rater agreement on categories, including the pass or fail verdicts used in prompt testing.
> - **Caveat:** kappa describes consistency between raters, not whether either rater is right. It depends on how the chance agreement is estimated from the rates, so a skewed set of outputs can yield a low value even when raters agree on most items.

### The calculation

> **Formula:** kappa = (p_o − p_e) / (1 − p_e), where p_o is the observed proportion of items on which the raters agreed, and p_e is the proportion of agreement expected by chance from each rater's own pass and fail rates.

- **p_e** is found by multiplying the two raters' pass rates together, multiplying their fail rates together, and adding the two products.
- **Kappa** then compares the agreement actually observed with the agreement expected by chance, scaled so that perfect agreement is one.

**Figure 4.** The agreement table for two raters on one hundred outputs, with the observed agreement, the chance agreement and the resulting kappa worked through (illustrative counts).

![Figure 4. The agreement table for two raters on one hundred outputs, with the observed agreement, the chance agreement and the resulting kappa worked through (illustrative counts)](fig-H5-kappa-matrix.svg)

### Worked example (illustrative): two raters, one hundred outputs

- **Situation:** two raters each pass or fail one hundred replies on the criterion that every question is answered.
- **Counts:** both pass on 60 replies; both fail on 20; rater A passes and rater B fails on 10; rater A fails and rater B passes on 10.
- **Step 1, observed agreement:** the raters agree on 60 + 20 = 80 of 100, so p_o = 0.80.
- **Step 2, chance agreement:** rater A passes 70 of 100 and rater B passes 70 of 100, so the pass rates are 0.70 each and the fail rates are 0.30 each. p_e = (0.70 × 0.70) + (0.30 × 0.30) = 0.49 + 0.09 = 0.58.
- **Step 3, kappa:** (0.80 − 0.58) / (1 − 0.58) = 0.22 / 0.42 ≈ 0.52.
- **Reading the result:** the raters agree clearly more often than chance would produce, but a value of about one half still leaves many items on which the criterion is applied differently. Whether that is acceptable depends on the consequence of an error on the criterion, and no single threshold settles it.

> **Watch out:** a high kappa on a test set with very few failures can hide a weak criterion. Report the counts and the pass rate beside every agreement value, so that a reader can see what the statistic is based on.

### Sample size for agreement

- An agreement statistic from a dozen outputs is an impression, not an estimate. Its uncertainty is large until there are enough items to show a stable value.
- The number of outputs should be chosen before rating begins, and it should be large enough that a disagreement on a few items cannot change the decision.
- The overlap set, on which two or more raters score the same outputs, should be drawn at random from the full test set so that it is representative.

---

## Sample Size, Repetition and Reviewer Fatigue

How many outputs a person should rate is a design question with two competing pressures. Too few outputs and the verdict rests on a handful of cases. Too many and the ratings degrade.

### Deciding how many to rate

- **Decide the smallest difference that would change a decision.** If a difference of a few replies out of a hundred would not change which version is released, a sample designed to detect that difference is wasted.
- **Rate every output in the overlap set** with at least two raters, and sample the rest of the test set for a single rating.
- **Rate several outputs per input** when outputs vary between runs. A single output for each input says little about the spread of a version, so the test set should record more than one run for some inputs.

### Managing fatigue

- **Limit each session.** A rating session has a practical length after which judgement slips. Teams that schedule short blocks with breaks keep the verdicts more even across the set.
- **Rotate the order of items** across raters, so that no rater always meets the hardest items at the end of a session.
- **Repeat a few early items at the end** of a long session. If the scores change for identical outputs, standards have drifted and the session's later judgements should be checked.
- **Watch for speed.** A rater who completes a long set much faster than others, or who gives the same level to nearly every output, is a sign of fatigue or of a misunderstood criterion.

> **Remember:** fatigue is not a character flaw. It is a predictable property of sustained judgement, and the method should assume it.

---

## Recording Disagreements

Disagreement between raters is normal, and it carries information. A cluster of disagreements on one criterion usually points to a problem in the anchors; a scattered set may point to the raters, to the outputs, or to a real difference in what the criterion should demand.

**Table 2.** The usual causes of a disagreement between two raters on one output, what each looks like in the log, and the response that fits it.

| Suspected cause | Sign in the log | Response |
|---|---|---|
| Ambiguous anchor | Both raters give a defensible reading of the same words | Rewrite the anchor, add examples, and retest the item |
| Missed fact | One rater's note cites a passage the other did not mention | Correct the score and record that the miss occurred |
| Different valuation | Both readings are accurate but the raters weigh a criterion differently | Refer the question to the criterion owner and record the decision |
| Unexplained | No cause can be found after discussion | Record it as unexplained and sample more items on the same criterion |

**Figure 5.** How one disagreement between two raters is routed to a cause, a response and a logged decision.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    X["Two raters disagree<br/>on one output"]
    Q1{"Does the criterion<br/>allow two readings?"}
    Q2{"Did one rater miss<br/>a passage in the output?"}
    Q3{"Do the raters weigh<br/>the criterion differently?"}
    F1["Rewrite the anchor<br/>and retest the item"]
    F2["Correct the score<br/>and note the miss"]
    F3["Refer to the<br/>criterion owner"]
    U["Record as unexplained<br/>and sample more items"]
    L["Log item, both scores,<br/>cause and decision"]

    X ==> Q1
    Q1 -- "yes" --> F1
    Q1 -- "no" --> Q2
    Q2 -- "yes" --> F2
    Q2 -- "no" --> Q3
    Q3 -- "yes" --> F3
    Q3 -- "no" --> U
    F1 ==> L
    F2 ==> L
    F3 ==> L
    U ==> L

    class X core
    class Q1,Q2,Q3 key
    class F1,F2 detail
    class F3 accent
    class U caution
    class L good
```

### What the record must hold

- **The item and its version,** so the output can be found again.
- **Both scores and the criterion,** so that the disagreement is about a specific judgement.
- **The suspected cause and the reason for it,** written in a sentence a later reader can check.
- **The decision and the anchor change, if any,** with the date and the names of the raters involved.

> **Key point:** a log of disagreements is a diagnostic instrument. Read it by criterion, not by rater, and treat a repeated cause as a defect in the method.

### Keeping judgements apart from people

- Record disagreements as properties of an output and a criterion. A log that names the rater who was wrong discourages honest scoring and hides the anchor problems that caused the disagreement.
- Recording the reason is what makes the next calibration session productive. Without it, the same argument recurs with the same outputs.

---

## Calibration in a Working Team

### Case study (illustrative): Calibrating a complaint-reply prompt

- **Situation:** a customer service team of six staff drafts replies to complaints with a model. The team's first prompt version was refined twice, and two staff members were asked to rate each new version before release.
- **Problem:**
  - The two raters agreed on the overall "good or poor" verdict but often disagreed on whether a reply had answered every question.
  - Their scores on the criterion did not move with the prompt changes the team believed had helped.
  - Nobody had written down what a partial answer looked like.
- **Diagnosis / Actions:**
  1. The team wrote anchors for the completeness criterion, with one example output at each level, drawn from real complaints.
  2. Both raters scored a practice set of twenty outputs alone, and then compared the scores on each output they disagreed about.
  3. Most disagreements came from one anchor, which described a partial answer as one that "misses something important". The raters read "something important" differently.
  4. The anchor was rewritten to name the missing element: a question left without an answer, or an answer that contradicted the message. A fresh practice set was scored and the agreement was checked again.
  5. A log recorded each disagreement on the test set with its cause, so that the team could see which anchor produced the most.
- **Result (illustrative):** on the second practice set, agreement on the completeness criterion rose noticeably, and the kappa value for the two raters moved into a range the team judged acceptable for release decisions. The team also found that one earlier "improvement" had been an improvement in tone only; the completeness scores were unchanged.
- **Side effects / caveats:** calibration took three sessions and about two hours of rater time. The team had to set aside outputs for calibration that they would otherwise have used for testing.
- **Lesson:** most of the disagreement came from a single ambiguous anchor, and a change in tone had been mistaken for a change in substance. The log was what made both findings visible.

---

## Open Questions

- **How many outputs does a stable agreement estimate need for a given criterion?**
  - The answer depends on how often the criterion fails, and that rate is usually unknown when a rubric is first written.
- **Which disagreements reflect a real difference in what readers need, and which reflect a mistake?**
  - Post-hoc discussion can explain a disagreement, but it does not show which explanation would survive an independent check.
- **How long does calibration last?**
  - Raters can drift apart again after weeks without use, and the interval between recalibrations is not well established for most tasks.
- **Can a single agreement statistic summarise a multi-criterion rubric?**
  - A rubric with many criteria produces many statistics, and it is unclear how they should be combined into a single judgement of readiness.

---

## Summary

- **Human evaluation** is the judgement a person makes, against written criteria, about whether a prompt output meets its stated need.
- **Criteria are observable tests**, with critical failures held as pass or fail gates.
- **Anchored rubrics** describe what each level looks like, so that two raters can apply the same scale.
- **Absolute scores** drift across sessions; **pass or fail** hides degree; **pairwise preference** shows small differences but says nothing about acceptability on its own.
- **Blinding and randomised order** remove expectation effects, and a guess check shows whether blinding has leaked.
- **Calibration sessions** use practice outputs kept apart from the test set, and they repeat until agreement is steady.
- **Kappa** corrects raw agreement for chance, and it must be reported with the pass rate and counts.
- **Fatigue and drift** are predictable in long sessions; repeated early items and rotated order expose them.
- **Disagreements** are logged by criterion and cause, because repeated causes point to defects in anchors or method.

---

## Self-Check

1. Define human evaluation of a prompt result, and state what it covers that an automated format check does not.
2. Why is an impression not an acceptable basis for a refinement decision?
3. What makes a criterion observable, and why does "helpful" fail that test?
4. Give two reasons a rubric needs anchors rather than only numbers from one to five.
5. Describe the anchor test, and say what a failed anchor test should lead to.
6. Compare absolute scores, pass or fail, and pairwise preference on one dimension of your choice.
7. A rater has a high score on every output from the new prompt version. What would you check before accepting the result?
8. Describe the steps of a calibration session, and say why practice outputs must be kept apart from the test set.
9. Two raters agree on 90 of 100 outputs, but nearly every output passes. Why might the raw agreement overstate their consistency?
10. Using the counts in the worked example, compute the chance agreement and kappa, and explain what the value does and does not show.
11. What is the purpose of randomising the order of outputs for each item, rather than for the whole session?
12. A log shows that most disagreements on one criterion have the same cause. What should the team change, and what should it not conclude?

### Answer Key

1. Human evaluation is a judgement made by a person against written criteria about whether an output meets a need. An automated format check can confirm structure and required fields, but it cannot tell whether a reply answers the question that was asked.
2. An impression records a verdict without the reason for it, so two people can hold the same impression for different reasons and nobody can check the basis later. A criterion makes the reason visible.
3. A criterion is observable when a reader can point to the passage or feature that decides it. "Helpful" names an overall impression, and two readers will apply it to different features.
4. Anchors state what each level looks like, so that two raters apply the scale to the same features. Numbers alone let each rater interpret the middle of the scale privately, and they drift across sessions.
5. The anchor test gives a second person only the criterion, the anchor and one output, and asks for a level. If that level differs from the writer's intent, the anchor is ambiguous and should be rewritten; the rater should not simply be corrected.
6. Absolute scores give a profile and a level, but they drift. Pass or fail is reliable when the threshold is clear, but it hides degree. Pairwise preference shows small differences side by side, but it gives an order rather than a level and does not show whether either output is acceptable.
7. Check whether the raters were blinded and whether the order was randomised per item, whether the guess check shows leakage, and whether the criterion is being scored by people who could see the version label. A uniform high score may also indicate a lenient or fatigued rater, so repeated early items should be compared.
8. Raters score the practice set alone, then compare scores on the spot, discuss only the differences, explain each by its cause, revise anchors where needed and score a fresh set. Practice outputs must be kept out of the test set because once discussed they can no longer test the raters fairly.
9. If most outputs pass, two raters who both pass most items will agree often by chance alone. The raw figure does not show whether they agree on the criterion; kappa and the pass rate are needed to show this.
10. The chance agreement is (0.70 × 0.70) + (0.30 × 0.30) = 0.58, and kappa is (0.80 − 0.58) / (1 − 0.58) ≈ 0.52. The value shows agreement clearly above chance, but it still leaves many items on which the raters differ, and it depends on the counts used.
11. Randomising per item stops a rater from learning which position a version occupies across the session, so position effects are spread across both versions rather than falling on one. A fixed order for the whole session lets a rater form a pattern that is unrelated to the outputs.
12. The team should revise the anchor or the criterion that produces the cause, then retest the affected items. It should not conclude that a particular rater is at fault, because a repeated cause points to the method rather than to a person.

---

## Glossary

| Term | Meaning |
|---|---|
| Absolute score | A level assigned to one output on a rubric scale, without direct comparison to another output. |
| Anchor | The written description of what an output looks like at one level of a rubric scale. |
| Blinded rating | A rating made without knowing which prompt version produced the output. |
| Calibration session | A session in which raters score the same practice outputs, compare, discuss differences and revise anchors. |
| Chance agreement | The agreement two raters would reach by chance, given their individual pass and fail rates. |
| Criterion | An observable test that an output must pass, stated so that a rater can answer it and point to the evidence. |
| Inter-rater agreement | The degree to which two or more raters give the same judgement on the same outputs. |
| Kappa | A statistic that corrects observed agreement between raters for the agreement expected by chance. |
| Overlap set | A subset of outputs scored by two or more raters, used to measure agreement. |
| Pairwise preference | A judgement of which of two outputs for the same input is better, or a tie. |
| Pass or fail gate | A binary verdict on a critical criterion that must be met before other scores are considered. |
| Rubric | A set of criteria, each with a scale whose levels are described well enough for different raters to apply them alike. |
| Test set | A fixed set of inputs used to compare prompt versions, kept stable so that results can be compared. |
