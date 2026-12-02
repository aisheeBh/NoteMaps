# L. The Future of AI

In 1960 the economist and computer scientist Herbert Simon wrote, in a book on management decisions, that machines would within twenty years be capable of doing any work a man could do; the passage was reprinted in 1965. That confident forecast was made in a field that had existed for only a decade, and it was wrong on its timetable, yet the broad direction it pointed to has been borne out in ways its author would not have predicted. Today a language model drafts legal arguments, a vision system reads medical scans, and a robotic laboratory runs experiments overnight. The question of what comes next is therefore not idle speculation. It is a practical question for anyone whose work, health, savings or civic life depends on how AI develops.

> **Definition — The future of AI:** the study of how artificial intelligence is likely to develop over time, through the interaction of technical progress, economic incentives, institutional choices and human values, and of how people can plan for the range of outcomes that result.

> **Definition — Trajectory:** the path a technology follows over time, described by the rates at which its inputs grow, its capabilities improve and its adoption spreads.

**Why it matters**

- Choices made now about research priorities, regulation, education and workforce planning shape the range of futures that remain possible.
- Plans built on a single prediction tend to fail when the prediction is wrong, so the subject must be approached through scenarios, measurement and review.
- The future of AI is not only about machines. It concerns people's work, their trust in information, the concentration of economic and political power and the values that systems are built to serve.

---

## What the Subject Covers

### Three questions

- **What can AI systems do, and how fast is that changing?** This question is answered by measurement, benchmarks and the study of inputs such as computing power, data and methods.
- **How will those capabilities be used?** This depends on economics, product design, competition and the willingness of people and organisations to adopt new tools.
- **What should be done about it?** This involves governance, values, safety and the choices of institutions that shape both capability and use.

> **Key point:** the subject sits where technical trends meet social choices. A purely technical forecast ignores the decisions that determine how technology is used, and a purely social analysis ignores the constraints that technology imposes.

### Scope and boundaries

- **Near term:** capabilities and uses that are already visible, measured over years.
- **Medium term:** changes in work, institutions and infrastructure that follow from present trends.
- **Long term:** outcomes that depend on capabilities not yet demonstrated, which are treated as scenarios rather than predictions.

---

## Origins: A Field That Has Forecast Itself Before

### The founding ambition

- **The 1956 Dartmouth workshop** brought together researchers who proposed that every aspect of learning and intelligence could in principle be described precisely enough for a machine to simulate it. The term "artificial intelligence" came from that proposal.
- **Early optimism** was widespread. Simon's prediction was one of many, and researchers expected rapid progress on language, reasoning and vision.

### Winters and springs

- **Repeated disappointment:** progress in the 1970s and late 1980s fell short of expectations, and funding and interest contracted in periods now called AI winters.
- **Reasons:** the limits of hand-written rules, the scarcity of data and computing power, and brittle systems that worked only in narrow domains.
- **Lesson:** forecasts made on the basis of demonstrations in small domains have repeatedly overestimated how far those demonstrations would generalise.

### The modern turn

- **Data and computing:** in 2012 a deep neural network trained on a large image collection won a major recognition competition by a wide margin, and that result began the current period of rapid progress.
- **Architecture:** in 2017 a new architecture, the transformer, made it practical to train very large language models on text, which later became the basis of general-purpose assistants.
- **Public attention:** the release of ChatGPT in November 2022 brought these capabilities to a mass audience and turned the future of AI into a mainstream subject.

**Figure 1.** Selected milestones in the development of artificial intelligence, from the founding proposal to the period of large-scale deployment.

![Figure 1. Selected milestones in the development of artificial intelligence](fig-L-milestones-timeline.svg)

> **Watch out:** history offers a warning and a caution. Confident forecasts have been wrong in both directions: too optimistic about some periods, and too pessimistic about others, when new methods appeared unexpectedly.

---

## The Core Model: Inputs, Capability, Use and Feedback

### Four links

The future of AI can be understood as a chain of linked processes, each of which shapes the next.

1. **Inputs:** computing power, data and algorithms, which grow through investment, research and infrastructure.
2. **Capability:** what systems can do on measurable tasks, which depends on inputs and on how well they are combined.
3. **Use:** how capabilities are deployed in products, workflows and institutions, which depends on cost, reliability, trust and rules.
4. **Consequences:** effects on work, information, power and wellbeing, which feed back into investment, regulation and public attitudes.

**Figure 2.** The feedback structure of AI development: inputs drive capability, capability drives use, and use produces consequences that return to influence investment and rules.

![Figure 2. Feedback structure linking inputs, capability, use and consequences](fig-L-feedback-loop.svg)

> **Key point:** the feedback is the source of both acceleration and instability. Strong results attract investment, which produces stronger results; but visible harms can provoke rules that slow deployment or redirect it.

### Where the links are weak

- **Capability does not imply use:** a system that can perform a task may not be adopted if it is expensive, unreliable or legally restricted.
- **Use does not imply benefit:** adoption can concentrate gains or produce costs that fall on other people.
- **Consequences do not always return cleanly:** a harm may appear years after deployment, when the institutions that could have responded have changed.

---

## Trends in the Inputs

The rapid growth of frontier training computation is the most measured of the trends. Estimates by the research group Epoch AI put its growth at around five times a year for frontier language models since 2020, and they report that algorithmic efficiency has been cutting the compute needed for a given performance by a similar order of magnitude each year. These growth rates cannot continue indefinitely, because power, chip supply and the cost of training all become binding constraints, and the duration of training runs cannot grow without limit. Each of these constraints is a point at which the trajectory could bend, and each is uncertain.

Data is a second constraint. The stock of high-quality public text is finite, and synthetic data can supplement it only if its quality is controlled. Legal rules about training data and the value of different sources are being decided in many countries, so the supply of usable data depends partly on institutional choices.

---

## Capabilities at the Frontier

### Systems that handle many kinds of content

Systems that take and produce text, images, sound and video together have advanced quickly, and the structure of the most capable designs now favours learning across modalities rather than joining specialised components afterwards. This makes interaction more natural, but it also multiplies the ways a system can be misled or misused.

### Systems that act

The shift from answering questions to pursuing goals through tools is the most consequential change in use. Agents plan, act and observe over many steps, and the length of task they can complete has been growing rapidly on the measures available. The gap between performance on benchmark tasks and dependable performance in real, messy settings is the main source of current caution.

### Systems that interact with the body and the brain

Brain-computer interfaces show how AI can turn faint biological signals into intended action, which is transformative for people with severe disabilities and raises questions of privacy and identity that go well beyond medicine. Neuromorphic hardware, which computes with sparse spikes in a way loosely inspired by neural circuits, offers a route to much lower energy use for some tasks, though it has not yet matched mainstream hardware on large dense models.

### Systems that discover

Models that predict protein structure have changed how biologists work, and the 2024 Nobel Prize in Chemistry recognised that achievement and the related work on protein design. Similar approaches are being applied to materials, weather and mathematics, with each field facing its own problem of validation: a proposed result must still be tested before it counts as knowledge.

### Hardware that changes the frontier

Quantum computing could alter the economics of some computations, including simulations of molecules that matter to AI-driven discovery. Its advantage for most machine learning tasks is unproven, and its most immediate effect on the field is through cryptography, where new standards for resistant encryption were published in 2024.

---

## The Central Debates

### Timelines

Expert opinion on when systems of general capability might arrive is spread widely. The 2024 survey by Grace and colleagues reported a median of about 2047 for a 50 per cent chance of high-level machine intelligence, but the spread of responses is so wide that the median understates the uncertainty. The debate is partly about evidence, such as the measured growth of task lengths, and partly about what the term general intelligence should mean.

### Risk and alignment

Whether capable systems will pursue the goals their designers intend is a central concern. Specification gaming, reward hacking and the possibility of instrumental sub-goals are documented in narrow settings, and the question of how to keep oversight effective as systems grow more capable has no settled answer. Many researchers regard alignment as one of the most important technical problems of the period.

### Forecasting itself

Disagreement about risk is itself a finding. Tournaments that asked professional forecasters and domain experts about AI-caused catastrophe in 2022 found a large gap between the groups, and a later small follow-up found the gap persisted after discussion. The lesson is not that one group is right, but that the field lacks a reliable method for resolving long-range disagreement, and that forecasts must be treated with caution.

### Work and distribution

Most economists and labour researchers expect AI to change the content of many jobs, but estimates of net employment effects differ widely. Gains from productivity may be broadly shared or highly concentrated, depending on competition, ownership and policy. Historical transitions suggest that new roles appear, but also that the people displaced by a technology do not always benefit from the new ones.

---

## Scenarios as the Method of Choice

### Why scenarios

- **Deep uncertainty:** the speed of progress, the reliability of systems and the institutional response are all uncertain, and their combinations produce different futures.
- **Robust planning:** a strategy that performs acceptably across several plausible futures is more useful than one that is optimal for a single forecast.
- **Early warning:** scenarios specify the indicators that would show which future is unfolding, which allows adjustment before a crisis.

### Constructing a scenario

1. Choose the dimensions of uncertainty that matter most, such as the speed of capability growth and the quality of institutional preparation.
2. Describe a coherent future for each combination, with stated assumptions.
3. Identify the indicators that would show a scenario is emerging.
4. Test plans against each scenario and look for actions that perform well across most of them.
5. Review the scenarios as evidence arrives.

> **Remember:** a scenario is a tool for thinking, not a bet on one outcome. Its value lies in making the assumptions explicit and the signals visible.

---

## How the Parts Interact

### Technical and economic feedback

Capability attracts investment, investment funds compute and research, and research improves capability. The loop is strong while returns are high, and weak when costs rise faster than benefits.

### Technical and institutional feedback

Public concern about a capability can lead to standards, testing and reporting requirements, which change how the capability is built and deployed. Conversely, regulation written for one generation of systems can become obsolete quickly.

### Economic and political feedback

Concentration of compute and data in a few organisations can give those organisations influence over policy, which in turn shapes the markets in which they operate. Competition policy, public investment and open research are among the responses that different societies are weighing.

### Human and technical feedback

People adapt their work, habits and trust in response to tools, and their adaptation changes what the tools are used for. Overreliance can erode skills; deliberate practice can build complementary ones.

---

## Professional Mastery: Using the Subject

### For organisations

- **Monitor the inputs and capabilities** that matter to your sector, using measurable indicators rather than headlines.
- **Plan across scenarios** and set triggers for changes in investment and workforce.
- **Build validation capacity**, because the value of an AI system depends on how well its outputs are checked.
- **Engage with governance** early, to shape standards that affect your operations.

### For individuals

- **Start from tasks**, and consider how each is likely to change under different futures.
- **Build capabilities** that retain value, such as judgement, domain knowledge and trust.
- **Test tools on real work** and keep records of their outcomes, including the effort of verification.
- **Review plans** regularly against the signals you have chosen.

### For policymakers

- **Invest in measurement:** official statistics on tasks, employment and adoption are needed to see change early.
- **Build technical capacity** in regulators and courts.
- **Coordinate internationally** on testing, incident reporting and the limits of certain uses.
- **Prepare transition support** that can be scaled quickly, because the timing of change is uncertain.

---

## Case study (illustrative): a regional government's AI strategy

- **Situation:** a regional government with a large public health service and a growing technology sector must decide how to prepare for AI over the next five years.
- **Problem:** its planners disagree sharply about how fast change will come, and budgets must be set now.
- **Diagnosis:**
  - The planners divide the drivers into those the region can influence, such as skills, data governance and public procurement, and those it cannot, such as global chip supply.
  - They construct three scenarios with different speeds of capability growth and different levels of institutional readiness.
  - They identify indicators for each scenario, including the share of public services using AI tools, the employment trends in the region's largest sectors and the reliability reports of deployed systems.
- **Actions:**
  1. The government funds skills programmes that are useful across all scenarios, such as digital and analytical literacy.
  2. It builds a small team to evaluate AI tools used in public services, with the authority to pause deployments.
  3. It sets aside a reserve for transition support, to be released if indicators show structural change in specific sectors.
  4. It reviews the indicators twice a year and publishes the results.
- **Result (illustrative):** the strategy avoids large commitments to a single prediction, and the review process allows the government to shift resources when a sector shows early signs of change.
- **Side effects:** publication of the indicators attracts criticism from parties who disagree with the scenarios, which the government treats as part of the public deliberation.
- **Lesson:** planning for the future of AI is most effective when it links measurement, scenarios and reversible decisions.

---

## Open Questions

- **Will the growth of inputs continue?**
  - Power, chips, data and money each may constrain the trajectory, and no one knows which will bind first.
- **Will capability and reliability converge?**
  - Systems can perform well in demonstrations and still fail in ordinary use; the gap is one of the most important unknowns.
- **Can oversight keep pace with capability?**
  - Techniques for evaluation and supervision are improving, but their effectiveness at higher capability levels is untested.
- **Who will share the gains?**
  - The answer depends on competition, ownership and policy choices that are still being made.
- **How should disagreement among experts be handled in decisions?**
  - Practical methods for acting under deep disagreement are still being developed.

---

## Summary

- The **future of AI** is the study of how technical progress, economic incentives, institutional choices and human values together shape the development and use of AI.
- The field has a history of **confident forecasts that proved wrong** in both directions, which argues for caution and for explicit uncertainty.
- The core model links **inputs** (compute, data, algorithms), **capability**, **use** and **consequences**, with feedback between them that can accelerate or destabilise development.
- Measured trends in **compute** and **algorithmic efficiency** are strong, but their continuation depends on **power, chips, data and money**.
- The frontier includes **systems that combine modalities**, **systems that act** in the world, **interfaces with the brain**, **discovery tools**, and **hardware** that may change the economics of some computations.
- The central debates concern **timelines**, **risk and alignment**, **the reliability of forecasts** and **the distribution of gains**.
- **Scenarios**, **measurement** and **reversible decisions** are the most robust tools for planning under deep uncertainty.

---

## Self-Check

1. Define the future of AI and explain why it is both technical and social.
2. What is a trajectory, and what are its main inputs?
3. Why did Simon's forecast fail on its timetable, and what does that teach about forecasting?
4. Describe the AI winters and their causes.
5. Explain the four links in the core model and identify one weak link.
6. Why might a rising compute trend bend, and what are the candidate constraints?
7. What makes an action-taking system different from a question-answering one, and why does that matter for risk?
8. Summarise the main disagreement about timelines and what the 2024 survey reported.
9. Why are forecasts of long-range AI risk difficult to resolve?
10. Construct a scenario for the next five years in your sector, with indicators.
11. What should an organisation build to be able to act on signals early?
12. A policymaker asks for "the" forecast of AI's effect on employment. How would you answer?

### Answer Key

1. The future of AI studies how technical progress, economics, institutions and values interact to shape development and use. It is technical because capability depends on measurable inputs; it is social because use and consequences depend on choices.
2. A trajectory is the path of a technology over time, described by its input growth, capability improvement and adoption. Main inputs are compute, data and algorithms.
3. Simon expected general capability within twenty years, but progress came more slowly and in different forms. The lesson is that demonstrations in narrow domains tend to overstate how far a method will generalise, and that forecasts should carry explicit uncertainty.
4. Periods in the 1970s and late 1980s when progress fell short of expectations, leading to reduced funding and interest. Causes included the limits of hand-written rules, scarce data and compute, and brittle narrow systems.
5. Inputs produce capability, capability produces use, and use produces consequences that feed back. A weak link is that capability does not automatically lead to use, because cost, reliability and rules intervene.
6. Power, chip supply, the cost of training and the length of training runs may each become binding. Candidate constraints are the ones named above, and which binds first is uncertain.
7. An action-taking system changes the state of other systems through tools, so its errors can have consequences beyond a wrong answer. This raises the importance of permissions, logging and oversight.
8. The 2024 survey reported a median of about 2047 for a 50 per cent chance of high-level machine intelligence, with a wide spread. The disagreement concerns evidence and the meaning of general intelligence.
9. Long-range questions cannot be checked quickly, the groups disagree about definitions and evidence, and the stakes make views emotionally charged. Few past results resolve the question.
10. Answers vary. A good answer names two uncertain dimensions, describes a coherent scenario for each combination, states assumptions and gives observable indicators for the sector.
11. Measurement of relevant indicators, a review calendar, decision rules that link signals to actions, reserves of time and money for response, and governance that can act quickly.
12. Explain that there is no single forecast; present the range of estimates with their methods, what they assume, and their track record; identify the quantities that matter for policy, such as the tasks affected and the transition support needed; and recommend measuring local outcomes.

---

## Glossary

| Term | Meaning |
|---|---|
| AI winter | A period of reduced funding and interest after progress fell short of expectations. |
| Capability | What a system can do on measurable tasks. |
| Feedback loop | A process in which the outputs of one stage influence the inputs of an earlier stage. |
| Inputs | The resources that drive AI development: compute, data and algorithms. |
| Scenario | A coherent account of a possible future, built from stated assumptions and used for planning. |
| Trajectory | The path of a technology over time, described by its growth rates and adoption. |
| Transformer | A neural network architecture, introduced in 2017, that processes sequences in parallel using attention. |
