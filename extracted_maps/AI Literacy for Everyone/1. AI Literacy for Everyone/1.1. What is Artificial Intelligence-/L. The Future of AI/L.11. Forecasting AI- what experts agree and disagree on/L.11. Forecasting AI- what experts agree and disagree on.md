# L.11. Forecasting AI: what experts agree and disagree on

A forecast about artificial intelligence reaches a reader as a number, a date or a headline, and the reader must decide how much to trust it. Two forecasts can state the same outcome with very different confidence, and two experts can agree on a trend while disagreeing sharply about its consequences.

Forecasting is therefore a discipline in its own right: it asks what evidence supports a claim, how uncertain the claim is, what would change it and how well the forecaster has performed in the past. This chapter applies that discipline to AI, and separates what experts broadly agree on from what they dispute.

> **Definition — Forecast:** a statement about an uncertain future event, expressed as a probability or range, made with a stated method and a stated time horizon.

> **Definition — Calibration:** the match between stated probabilities and actual frequencies. A forecaster is well calibrated if events given a 70 per cent chance occur about seven times in ten.

**Why it matters**

- Investment, regulation and personal planning all depend on expectations about AI, and those expectations are often built on forecasts of uneven quality.
- Disagreement among experts is information, but only when it is described accurately: a spread of views is different from a consensus.
- A practice of explicit, checkable forecasting can improve decisions even when the forecasts are imperfect.

---

## Types of Forecast

### Quantitative trends

- **Method:** extrapolate a measured quantity, such as compute, cost, benchmark scores or adoption rates.
- **Strength:** the numbers are checkable and updated easily.
- **Weakness:** trends change when bottlenecks bind or when a new method changes the slope.

### Expert elicitation

- **Method:** ask knowledgeable people for probabilities or dates, often through surveys or structured workshops.
- **Strength:** draws on judgement about mechanisms and context that data does not capture.
- **Weakness:** experts can be overconfident, influenced by recent events or by the framing of the question.

### Aggregated and structured forecasts

- **Method:** combine many forecasts, weighting them by track record, and require forecasters to state their reasoning and update when evidence arrives.
- **Strength:** averaging reduces individual error, and structured updating corrects drift.
- **Weakness:** aggregation can hide a minority that is right, and a track record is only informative if the questions were similar to those now asked.

### Scenarios

- **Method:** describe internally consistent futures and their consequences, without assigning probabilities.
- **Strength:** useful for planning across several outcomes.
- **Weakness:** a scenario can be mistaken for a forecast, or can make a dramatic outcome seem more likely than the evidence supports.

> **Remember:** a forecast carries a probability; a scenario carries a story; a trend carries a measurement. Keeping these apart prevents much confusion in public debate.

---

## What Good Forecasting Looks Like

### Properties of a checkable forecast

- **Specific event:** the outcome is defined so that it can be observed as having occurred or not.
- **Stated probability and date:** the forecast names both.
- **Stated method:** the reasons and data behind the forecast are given.
- **Known drivers:** the forecast identifies the factors that would change it.
- **Update rule:** the forecaster says what evidence would lead to revision.

### Research on forecasting skill

- **Tetlock's work:** Philip Tetlock's long-running tournaments, reported in the book *Superforecasting* (2015), found that some forecasters were consistently more accurate than others across many questions. Their habits included breaking questions into parts, using base rates, updating in small steps and being willing to revise.
- **Limits:** forecasting skill is measured on questions that resolve within a year or two; long-range forecasts of AI are much harder to check and to learn from.

> **Watch out:** a forecaster's accuracy on near-term questions does not guarantee accuracy on questions about the 2040s. The track record must be relevant to the question asked.

---

## Study Card: The Existential Risk Persuasion Tournament (2022)

**Study card — Forecasting Research Institute, existential risk tournament**

- **Design:** in 2022 a structured tournament asked two groups, professional forecasters (mostly "superforecasters") and domain experts, to forecast a range of catastrophic risks, including AI-caused extinction, by 2100. Participants were encouraged to share arguments and to update through discussion.
- **Finding:** the median superforecaster estimate of AI-caused extinction by 2100 was 0.38 per cent. Domain experts gave substantially higher figures, reported at a few per cent; the sources reviewed give different values for the expert median, so the exact figure should be checked against the original report.
- **Follow-up:** a later adversarial collaboration, with about 22 participants, paired "concerned" experts with "skeptical" forecasters. The concerned group put the chance of an AI-caused catastrophe by 2100 at about 20 per cent, and the skeptical group about 0.12 per cent. Their disagreement persisted after discussion.
- **Caveats:** the tournament's sample and incentives were limited; the follow-up is small; the questions are very long-range and the terms need careful definition. The result is an honest measure of disagreement, not an answer.

**Figure 1.** Reported estimates of AI-caused extinction or catastrophe by 2100 from the tournament and its follow-up, on a logarithmic scale. The spread is wide, and the figures should be read as reported positions, not as a consensus.

![Figure 1. Reported estimates of AI-caused extinction or catastrophe by 2100 on a logarithmic scale](fig-L11-risk-estimates.svg)

---

## Where Experts Broadly Agree

The points below recur across the surveys and reviews discussed in this chapter. They are summaries of those sources, not a formal statement of consensus.

- **Rapid capability growth:** most experts agree that capabilities have grown quickly over the past decade, and that training compute has grown rapidly.
- **Uneven capability:** most agree that current systems are strong at some tasks and weak at others, and that reliability is a central problem.
- **Need for evaluation:** most agree that systems should be tested before deployment, and that evaluation methods need to improve.
- **Labour effects:** most agree that AI will change the content of many jobs, although estimates of net employment effects differ widely.
- **Need for governance:** most agree that some rules for high-risk uses and for transparency are needed, though the form of those rules is disputed.

> **Key point:** agreement is most common about the direction of trends and about the need for testing, and least common about dates and about the magnitude of long-run effects.

---

## Where Experts Disagree

- **Timelines:** the median estimates for high-level machine intelligence range from a few years to decades, and the 2024 survey by Grace and colleagues reported a median around 2047.
- **Long-run risk:** the tournament figures show a wide gap between groups, with large disagreement about catastrophic outcomes.
- **Speed of diffusion:** some expect rapid adoption across the economy; others expect a slow process limited by organisations, regulation and infrastructure.
- **Definitions:** the meaning of terms such as general intelligence, reasoning and understanding is contested, so experts may agree on facts and disagree on labels.
- **Value of current safety work:** some regard present evaluations as the main safeguard; others regard them as necessary but insufficient.

> **Watch out:** disagreement is sometimes reported as if experts were split down the middle. The distribution of views matters: a small group with extreme positions can dominate headlines without representing the field.

---

## Evaluating a Forecast in Practice

### Questions to ask

1. What exactly is the outcome, and could it be observed?
2. What probability or range is attached, and for what time?
3. What method produced it, and what data does it use?
4. Who made it, and what is their track record on similar questions?
5. What would change the forecast?
6. Has it been updated as evidence arrived?
7. Are alternative forecasts reported, and how do they differ?

### Common errors

- **Anchoring:** adopting a number from a headline and treating it as the centre of the evidence.
- **Availability:** giving more weight to vivid events, such as a dramatic demonstration, than to base rates.
- **Overconfidence:** reporting narrow ranges for uncertain outcomes.
- **Conflation:** treating a scenario as a forecast, or a forecast as a prediction that will certainly happen.
- **Selective reporting:** citing forecasts that support a view while omitting those that do not.

---

## Case study (illustrative): a bank's AI investment decision

- **Situation:** a bank must decide whether to commit to a large AI programme over three years. Its executives have read conflicting forecasts about adoption and about the cost of compute.
- **Problem:** the decision depends on several uncertain quantities, and the executives cannot agree on the central case.
- **Diagnosis:**
  - The analysts convert each forecast into a stated range and a time horizon, and list the assumptions behind each.
  - They identify three quantities that matter most: the cost per useful output, the regulatory timeline for the bank's use cases and the rate of error reduction in its own data.
  - They find that their own pilots give better evidence than any external forecast for the second and third quantities.
- **Actions:**
  1. The bank runs staged pilots with agreed success measures.
  2. It sets trigger points for expansion, such as a cost per correct output below a stated threshold.
  3. It reviews the external forecasts each quarter, recording which ones have been right and why.
- **Result (illustrative):** the programme expands after two pilots meet their triggers and pauses one line of work whose costs rose faster than expected.
- **Lesson:** a forecast is most useful when it is turned into measurable triggers that the organisation can check against its own experience.

---

## Professional Use

- **Analysts** should report ranges, time horizons, methods and disagreement, and should avoid presenting a single expert view as the field's view.
- **Decision-makers** should ask which quantities drive the decision and whether they can be measured locally.
- **Journalists and commentators** should distinguish forecasts, scenarios and trends, and should report the spread of expert views.
- **Individuals** can improve their own forecasts by writing them down with dates and probabilities, and checking them later.

> **In practice:** the most valuable forecasting habit is keeping a record. A forecast that is written down, dated and later checked teaches far more than one that is only remembered.

---

## Open Questions

- **Can long-range AI forecasts be validated at all?**
  - Few questions resolve soon enough to learn from, so calibration on long horizons is hard to establish.
- **Why do informed experts disagree so widely?**
  - Differences in definitions, in weighting of evidence and in views of institutions all contribute; the mix is unclear.
- **Do forecasts influence the outcomes they predict?**
  - Forecasts shape investment and policy, which can make them self-fulfilling or self-defeating.
- **How should disagreement be communicated?**
  - Public discussion tends to favour single numbers and dramatic headlines over distributions.

---

## Summary

- A **forecast** is a checkable statement with a probability, a time horizon and a method; a **scenario** is a story; a **trend** is a measurement. Keep them apart.
- **Calibration** and a **track record** are the tests of forecasting skill, though they are hard to establish for long-range AI questions.
- Experts broadly agree on **rapid capability growth**, **uneven performance**, the **need for evaluation** and the **likelihood of labour change**.
- They disagree sharply on **timelines**, on **long-run catastrophic risk**, on **diffusion speed** and on the **adequacy of current safeguards**.
- The 2022 tournament reported a median **0.38 per cent** for AI-caused extinction by 2100 among superforecasters and a substantially higher figure among experts; a later small collaboration reported about **20 per cent** and **0.12 per cent** for opposing groups.
- Good practice turns forecasts into **measurable triggers** and keeps a dated **record** of how they perform.

---

## Self-Check

1. Define a forecast and calibration, and explain why both matter.
2. Distinguish a trend, a forecast and a scenario with an AI example for each.
3. Name the properties of a checkable forecast.
4. What did Tetlock's research suggest distinguishes more accurate forecasters?
5. Why is a track record on near-term questions an incomplete guide to long-range AI forecasts?
6. What did the 2022 tournament find about the median superforecaster estimate for AI-caused extinction?
7. Why should the follow-up adversarial collaboration be read cautiously?
8. Name two things experts broadly agree on about AI and two things they dispute.
9. What is the danger of reporting a single expert median as the field's view?
10. A headline says "experts predict AI will replace half of all jobs by 2030". What would you check?
11. Design a personal practice for recording and checking forecasts about AI.
12. How should an organisation convert a disputed forecast into a decision?

### Answer Key

1. A forecast is a statement about an uncertain event with a stated probability and horizon. Calibration is the match between stated probabilities and actual frequencies; without it, confidence values are not meaningful.
2. A trend: training compute has grown rapidly (measured). A forecast: a specific probability that a named capability will be reached by a date. A scenario: a consistent account of how adoption could unfold with stated assumptions, without probabilities.
3. A specific observable event, a stated probability and date, a stated method, known drivers and an explicit rule for updating.
4. Breaking questions into parts, using base rates, updating in small steps and revising when evidence changes.
5. Long-range questions cannot be checked quickly, and the conditions that drive AI change may differ from those in past questions, so near-term accuracy may not transfer.
6. The median superforecaster estimate for AI-caused extinction by 2100 was 0.38 per cent, well below the domain experts' figures.
7. It involved about 22 participants and a very long-range question; it shows how far positions can diverge, but it is too small to establish a stable distribution.
8. Agreement: rapid capability growth, uneven performance, the need for evaluation, labour change. Disputes: timelines, long-run catastrophic risk, diffusion speed, adequacy of safeguards.
9. It hides the distribution of views, which may be wide; a single median can make a contested question look settled.
10. Who the experts are, what the forecast's outcome and definition of replacement are, the method and data, the probability and range, whether it is a trend, forecast or scenario, and whether alternative estimates exist.
11. Write each forecast with the outcome, probability, date and reasons; record it in a dated log; review the log at fixed intervals; compare outcomes with the stated probabilities and adjust the method.
12. Identify the quantities that drive the decision, convert the forecast into ranges with explicit assumptions, test those quantities in pilots, set triggers in advance and review the forecast against results.

---

## Glossary

| Term | Meaning |
|---|---|
| Base rate | The historical frequency of an event in a reference class, used as a starting estimate. |
| Calibration | The match between stated probabilities and how often the events occur. |
| Elicitation | Structured collection of expert judgements, such as probabilities or dates. |
| Forecast | A checkable statement about an uncertain event, with a probability, time horizon and method. |
| Scenario | A consistent account of a possible future, used for planning without probabilities. |
| Superforecaster | A forecaster with a strong, documented record of accuracy across many questions. |
| Track record | A documented history of forecasts and their outcomes, used to assess skill. |
