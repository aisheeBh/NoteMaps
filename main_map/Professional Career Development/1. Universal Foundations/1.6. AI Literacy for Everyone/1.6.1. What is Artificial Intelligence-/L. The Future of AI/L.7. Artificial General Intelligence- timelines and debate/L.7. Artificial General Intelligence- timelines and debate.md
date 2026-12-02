# L.7. Artificial General Intelligence: timelines and debate

Ask ten researchers when artificial general intelligence will arrive and you will receive answers ranging from "within a few years" to "never", and often a further argument about what the question means. Some expect a system that can do almost any cognitive job a person can do. Others say the term has no agreed meaning, so no date can be given. Both camps are serious, and both are working from the same evidence: rapid gains in what systems can do, and deep uncertainty about how far those gains extend.

This chapter sets out what the term means, how forecasts are made and why the timelines disagree.

> **Definition — Artificial general intelligence (AGI):** a system able to perform a wide range of cognitive tasks at or above the level of a skilled human, including tasks it was not specifically built for, and to learn new ones with comparable efficiency. Definitions differ, and the choice of definition largely determines the forecast.

> **Definition — High-level machine intelligence (HLMI):** a term used in large expert surveys for a system that can accomplish every task better and more cheaply than human workers. It is close to AGI in spirit, but it is a specific, measurable threshold.

**Why it matters**

- Decisions about research funding, regulation, safety testing and workforce planning are sensitive to when, and whether, systems of this kind arrive.
- Different timelines imply different priorities: a short timeline favours urgent safety work and governance now; a long one favours building institutions gradually.
- The debate is a test case for how to reason under deep uncertainty, which professionals face in many other fields.

---

## What "General" Means

### Three ways of defining AGI

- **Capability definitions:** AGI is reached when a system can do the economically valuable cognitive work that people do, across most domains. This is the sense used in many company statements and in expert surveys.
- **Process definitions:** AGI is reached when a system can learn new skills from few examples, transfer knowledge between domains and adapt to unfamiliar situations, in the way humans do.
- **Benchmark definitions:** AGI is reached when a system passes a defined set of tests, such as a broad exam across many subjects. Benchmarks are measurable but can be gamed or overtaken without the underlying ability.

> **Watch out:** a system that passes many benchmarks may still fail at tasks that are easy for people, such as keeping track of a physical object across a long task. Passing a test is not the same as general competence.

### Gradations of capability

Some researchers have proposed levels rather than a single threshold. In a 2023 paper titled *Levels of AGI* (Meredith Ringel Morris and colleagues, Google DeepMind), the authors suggested a scale that describes both the performance level and the degree of autonomy a system has, so that a system could be described as, for example, a skilled assistant at one level of performance and a skilled autonomous agent at another.

- **Why levels help:** they separate "how good" from "how independent", which the single term AGI runs together.
- **Why levels also disagree:** the boundary between levels is still a matter of judgement, and performance on one set of tasks does not settle performance across all.

---

## How Timelines Are Estimated

### Expert surveys

- **Method:** researchers who have published in leading AI venues are asked to forecast the year by which a threshold such as HLMI has a stated probability of being reached.
- **The 2024 survey:** a large survey by Katja Grace and colleagues, fielded in autumn 2023 with 2,778 researchers who had published in six top AI venues, reported a median estimate of about 2047 for a 50 per cent chance of HLMI.
- **Shift:** the paper reports that this was about thirteen years earlier than the median reached in a similar survey conducted only a year before, which AI Impacts published as a median of 2059 for its 2022 survey.
- **Spread:** responses ranged from a few years to centuries, and the authors stressed that a single median understates the uncertainty.

> **Study card — Grace and colleagues, "Thousands of AI Authors on the Future of AI" (2024)**

- **Design:** an online survey of researchers, asking for probability estimates of milestones including high-level machine intelligence and specific tasks.
- **Finding:** a median 50 per cent probability by about 2047, with earlier estimates for some tasks and later ones for others; a substantial minority expected the threshold much sooner, and a substantial minority much later.
- **Caveats:** the sample reflects researchers who publish, not all who work in the field; survey answers depend on wording; and experts have been wrong in both directions before.

**Figure 1.** Median expert estimates for high-level machine intelligence from the two most recent large AI Impacts surveys. The earlier date is the 2022 survey median of 2059, as reported by AI Impacts.

![Figure 1. Median expert estimates for high-level machine intelligence from successive surveys](fig-L7-survey-timeline.svg)

### Trend extrapolation

- **Method:** fit a curve to a measurable quantity, such as training compute, benchmark scores or task length, and extend it.
- **Example:** research by the organisation METR, reported in 2025, measured the length of software tasks models could complete at a 50 per cent success rate, and found that the length had been doubling roughly every seven months over the period studied. Extending such a trend yields a date by which systems could complete tasks that take a skilled person a month of work.
- **Limits:** trends can break when a bottleneck binds, such as power or data supply, or when a new method changes the slope. Extrapolation over several years also assumes that the measure captures what matters.

### Structured judgement and scenarios

- **Structured forecasting** combines expert estimates with explicit reasoning about inputs, and tracks how forecasts change as evidence arrives.
- **Scenarios** describe a plausible sequence of events and their consequences. Some scenarios published in 2025 described rapid progress toward systems that accelerate their own research; these are useful for testing plans, but they are not predictions with known probabilities.

> **Remember:** a forecast with a date is a claim with a probability; a scenario is a story to test against. Mixing them up is a common error in public debate.

---

## The Case for Near-Term AGI

- **Rapid scaling:** compute for frontier training has grown by a large factor each year, and efficiency gains have compounded.
- **Reasoning methods:** newer training approaches have produced large gains on hard tasks, and the October 2025 key update to the International AI Safety Report identified them as a major source of recent capability gains.
- **Agents:** systems that plan and act over longer horizons have improved, and their task lengths have grown quickly on the measures available.
- **Economic pressure:** very large investment makes further progress more likely, though not certain.
- **Historical surprise:** many experts underestimated the pace of progress in language and vision in the 2010s and early 2020s, which argues for humility in both directions.

---

## The Case for Longer Timelines

- **Missing ingredients:** reliable long-term planning, robust learning from very few examples, grounded understanding of the physical world and dependable common sense remain incomplete.
- **Bottlenecks:** power, chip supply, high-quality data and the cost of training may slow growth.
- **Definitional instability:** if AGI means a set of abilities across all domains, progress is hard to measure, and claims of arrival are open to dispute.
- **Diminishing returns:** some benchmarks show gains that slow as systems approach their limits, and a steep curve may flatten.
- **Track record:** predictions of general AI have repeatedly been too optimistic, and that history is a reason for caution, even if the present differs in some respects.

---

## Why the Disagreement Persists

### Different questions

- **Capability versus autonomy:** a system may be highly capable but need supervision, which some people call AGI and others do not.
- **Economic versus cognitive:** a system that can do most jobs may still lack the physical skills or the social trust needed to be deployed.
- **Narrow versus broad:** a system that is superhuman in many domains may still fail at a few; whether that counts as general depends on the definition.

### Different evidence

- **Benchmarks** measure what was chosen to measure.
- **Expert surveys** measure what experts believe, which can shift with recent events.
- **Trend extrapolation** assumes the future resembles the period fitted.

> **Key point:** most of the disagreement is not about a single fact. It is about which evidence should be weighted more heavily and what the question means.

---

## Case study (illustrative): planning a research programme around uncertain timelines

- **Situation:** a university research group must decide how to allocate its next five years of work. Its members disagree sharply about when general systems will arrive.
- **Problem:** a plan built on one timeline will be wrong if the other is right, and the group cannot wait to find out.
- **Diagnosis:**
  - The group agrees that some work is useful under any timeline, such as evaluation methods and interpretability.
  - Other work pays off only under short timelines, such as projects that depend on a specific model generation.
  - Its members can write down what evidence would change their minds: a sustained slowdown in task horizons, or a new class of systems that meets an agreed capability test.
- **Actions:**
  1. Fund robust work that is valuable under all timelines.
  2. Commit a smaller share to projects that depend on near-term capability, with milestones.
  3. Review the portfolio every year against the agreed evidence and adjust the balance.
- **Result (illustrative):** the group avoids both a plan that collapses under a short timeline and a plan that ignores near-term risks.
- **Lesson:** a robust plan under uncertainty is one that pays off across the plausible range and states in advance what would shift it.

---

## Professional Implications

- **Strategy teams** should plan for a range of timelines and stress-test investments against each.
- **Regulators and policy staff** need forecasts that carry probabilities and that identify the indicators they are monitoring.
- **Risk managers** should ask which systems are being deployed and what they can do, rather than waiting for a single "AGI" event.
- **Workers and educators** face a reality in which capability rises gradually, and skills should be built for adaptability rather than for a single predicted date.

> **In practice:** the most useful question is not "when will AGI arrive?" but "which capabilities would change our work, how would we know, and what would we do in each case?"

---

## Open Questions

- **What is the right definition of AGI?**
  - No definition has agreed support, and the choice shapes the forecast.
- **Are current trends a reliable guide?**
  - Trends have held for years, but their continuation depends on bottlenecks and on methods not yet discovered.
- **Would AGI be a discrete event or a gradual change?**
  - A gradual path would make "arrival" a matter of convention.
- **How should uncertainty be communicated?**
  - Public debate often treats probabilistic forecasts as predictions, and scenarios as forecasts.

---

## Summary

- **AGI** is a broad, cognitively general capability, but definitions differ, and the choice of definition largely determines any forecast.
- **HLMI** is a specific threshold used in expert surveys: every task done better and more cheaply than humans.
- The 2024 survey by Grace and colleagues of **2,778 researchers** reported a median of about **2047** for HLMI, about thirteen years earlier than the previous year's survey, with wide spread.
- Timelines come from **expert surveys**, **trend extrapolation** and **structured judgement**; each has characteristic weaknesses.
- The case for near-term arrival rests on **scaling**, **reasoning methods** and **agents**; the case for longer timelines rests on **missing capabilities**, **bottlenecks** and **definitional instability**.
- Robust planning covers a **range** of timelines and names the evidence that would change the plan.

---

## Self-Check

1. Define AGI and HLMI, and explain how they differ.
2. Name the three ways of defining AGI and one weakness of each.
3. What did the 2024 expert survey find about the median date for HLMI?
4. Why does the spread of responses matter as much as the median?
5. What is the difference between a forecast with a date and a scenario?
6. How could a trend such as task length be used to estimate a timeline, and what could break the trend?
7. Give two reasons why the case for near-term AGI is stronger than it was a decade ago, and two reasons for caution.
8. What is the purpose of distinguishing capability from autonomy?
9. Why might a system pass many benchmarks and still lack general competence?
10. A speaker says "AGI will arrive in 2030". What questions would you ask?
11. Design a set of indicators that would tell a policy team the timeline is shortening.
12. How should a research group plan when experts disagree?

### Answer Key

1. AGI is a broad, cognitively general capability; HLMI is a measurable threshold used in surveys: a system able to accomplish every task better and more cheaply than human workers. HLMI is narrower and more concrete than AGI.
2. Capability definitions risk ignoring deployment and autonomy; process definitions are hard to measure; benchmark definitions can be gamed or can miss abilities the tests do not cover.
3. A median of about 2047 for a 50 per cent chance of HLMI, roughly thirteen years earlier than the median in a similar survey from the year before (2059 in that 2022 survey), with a very wide spread.
4. A single median hides large disagreement, with some experts expecting the milestone soon and others much later; the spread shows how uncertain the field is.
5. A forecast gives probabilities for a stated event by a date; a scenario describes a plausible sequence of developments and their consequences, without assigning probabilities.
6. Fit the trend to the measure, extend it to the length of task that matters, and convert to a date. It could break if a bottleneck such as power or data binds, or if the measure stops capturing the important abilities.
7. Near-term strengths include scaling trends and reasoning methods that produced large gains, and growing task horizons. Cautions include missing long-horizon planning and reliable common sense, and bottlenecks in power and data.
8. Capability and autonomy are separate: a system can be very capable yet need supervision, so "AGI" means different things depending on which is meant.
9. Benchmarks measure what they were designed to measure; a system can excel at those and still fail at tasks outside them that are easy for people.
10. What definition of AGI is meant, which evidence supports the date, what probability is attached, whether the claim is a forecast or a scenario, and what would change the estimate.
11. Indicators could include sustained growth in measured task horizons on independent benchmarks, progress on tasks that require long-horizon planning, reliable performance in real deployments, and changes in the energy and data constraints.
12. Plan for a range of timelines; fund work that pays off under all of them; commit proportionate resources to near-term bets with milestones; state in advance the evidence that would change the balance; and review regularly.

---

## Glossary

| Term | Meaning |
|---|---|
| AGI | Artificial general intelligence: a broadly capable system able to perform a wide range of cognitive tasks at a skilled human level. |
| Benchmark | A fixed set of tasks or questions used to compare systems. |
| Expert survey | A structured questionnaire asking researchers for probability estimates of future milestones. |
| HLMI | High-level machine intelligence: a system able to accomplish every task better and more cheaply than human workers. |
| Scenario | A described sequence of plausible developments, used for planning rather than as a probabilistic forecast. |
| Task horizon | The length of task, in human time, that a system can complete with a given success rate. |
| Trend extrapolation | Fitting a curve to a measured quantity and extending it to estimate future values. |
