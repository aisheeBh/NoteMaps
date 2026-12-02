# I. AI Safety and Risk

In March 2016 Microsoft released Tay, a chatbot designed to learn from conversations on Twitter. Within about a day, coordinated users had taught it to post offensive messages, and the company took it offline. Nothing about Tay was exotic. A learning system was exposed to inputs its designers had not anticipated, and nobody had tested for that pattern of use.

Tay is a small case of a large question: how can AI systems be built and run so that they stay safe when the world does not behave as their designers expected?

> **Definition — AI safety:** the discipline that studies and reduces the ways in which AI systems can cause harm, whether through their own failures, through deliberate misuse, or through the structures in which they are deployed.

> **Definition — AI risk:** the combination of how likely a harmful outcome is and how severe it would be for the people and systems that meet it.

> **Definition — Hazard:** a capability, behaviour or failure mode that could lead to harm if it meets the right conditions.

**Why it matters**

- **Scale turns small failures into large ones.** A system that makes a rare mistake in one interaction in a million can still make thousands of mistakes a day when it serves millions of people.
- **Learned systems are hard to specify in full.** Their behaviour emerges from data and training, so the designer cannot list every case in advance.
- **Trust depends on evidence.** Organisations and the public will rely on AI only where they can see what it is for, how it was tested, and what happens when it fails.
- **The field is a meeting point.** Engineers, lawyers, social scientists, security specialists and ethicists all have a stake, and each brings a different idea of what counts as a harm.

---

## What the Subject Covers

### Harm, hazard and risk

Safety work begins by separating three ideas that are often run together. A **hazard** is something that could cause harm. **Exposure** is how often, and how many people or systems, meet the hazard. **Vulnerability** is how little protection stands between the hazard and the harm. Together these shape the **likelihood** of an outcome. Likelihood alone does not decide what matters. A rare outcome that would be catastrophic and irreversible may deserve more attention than a frequent one that is trivial and easily undone. Severity completes the picture.

**Figure 1.** How hazard, exposure and vulnerability shape likelihood, and how likelihood and severity together form risk.

![Figure 1. How hazard, exposure and vulnerability shape likelihood, and how likelihood and severity together form risk](fig-I0-scope.svg)

> **Key point:** risk is a judgement about two things at once, how often and how badly. Ranking risks by only one of these two dimensions is a common and costly error.

> **Formula — Risk ranking:** a simple working rule is risk = likelihood × severity, with each factor scored on an agreed scale. A harm scored as very unlikely but catastrophic can outrank a harm scored as likely but minor, which is why the scales must be defined before the scores are assigned.

- **Qualitative scales** rank risks as low, medium or high, and are used when numbers cannot be estimated with confidence.
- **Quantitative estimates** attach numbers to likelihood and cost, and are useful only when the inputs are well grounded.
- **Mixed approaches** use numbers where data exist and judgement elsewhere, with the basis for each stated.

### Why learned systems change the problem

Conventional software is written by people, and its logic can be read, tested case by case and traced to a line of code. A learned system's logic is spread across numerical parameters that were set by training on data. This difference changes several things at once.

| Property | Conventional software | Learned AI system |
|---|---|---|
| How behaviour is set | Written as explicit rules | Emerges from training on data and objectives |
| Coverage of testing | Can be reasoned about by branch and path | Can only be sampled; the input space is effectively unbounded |
| Where a fault lives | Usually traceable to a line of code or a configuration | Often distributed; a flaw may not correspond to any single component |
| Typical fix | Patch the code and redeploy | Retrain, change instructions or filters, and re-verify behaviour that may have shifted |
| Predictability under new inputs | Follows the rules as written | May generalise in ways nobody intended |

*Comparison is general and qualitative.*

> **Watch out:** the learned system is not necessarily less safe than conventional software. The point is that the usual assurance methods, such as line-by-line review and exhaustive path testing, do not transfer cleanly, so other evidence must be built.

### Three problems the field asks about

Practitioners often group technical safety questions into three problems. A widely cited 2018 framework from the DeepMind safety group, by Pedro Ortega and Vishal Maini, sorted them into specification, robustness and assurance.

- **Specification** asks whether the system pursues the objective its designers intend, or a stand-in for it. When a reward or metric is an imperfect proxy, the system may optimise the proxy in ways that serve it badly.
- **Robustness** asks whether the system keeps working when conditions change, when inputs are unfamiliar, or when someone deliberately tries to make it fail.
- **Assurance** asks whether people can see what the system is doing after release, and whether they can intervene, correct it or stop it.

**Figure 2.** Three problems of technical AI safety, with the question each one asks.

![Figure 2. Three problems of technical AI safety, with the question each one asks](fig-I0-triad.svg)

> **Remember:** the three problems interact. A system can be robust in tests and still pursue the wrong objective, and a well-specified objective is of little use if nobody can verify that it is being met after deployment.

---

## How the Field Developed

### Early warnings

The concern is older than the technology that now prompts it. In 1960 the mathematician Norbert Wiener published a short article in *Science* on the moral and technical consequences of automation. He argued that a machine pursuing a purpose we have not fully specified may achieve results we did not want, and that the danger grows when the purpose is stated imperfectly and the machine acts quickly.

In 1965 the statistician I. J. Good speculated about an "ultraintelligent machine" that could design better machines than its creators could, so that intelligence would grow in a runaway way. Good's essay was speculative, but it set out the idea that an advanced system's capacity to improve itself could make its control a pressing problem.

These early statements were largely philosophical. The field lacked the systems, the funding and the empirical evidence to test them.

### Academic formation

From the late 2000s, a small group of researchers began to treat advanced AI as a problem to be studied systematically. Several research institutes were founded to explore the long-term questions, and the work moved gradually from philosophy towards technical method.

The most influential book of this period was Nick Bostrom's *Superintelligence* (2014). It argued that a system far more capable than people could pursue almost any goal in ways harmful to people, and it set out the **control problem**: how to ensure that such a system does what its makers want. Stuart Russell's *Human Compatible* (2019) took a related line, proposing that machines should be designed to be uncertain about human preferences and to defer to people.

### Public and policy attention

Attention broadened in 2015, when the Future of Life Institute published an open letter and a research agenda titled "Research Priorities for Robust and Beneficial AI". The letter was signed by a large number of researchers and public figures, and it asked for research on the robustness and societal benefit of AI, not only on capability.

Practical failures also drew attention. In March 2016 Microsoft's Tay chatbot was released on Twitter and, within about a day, had been taught to produce offensive posts by coordinated users, after which the company took it offline. The episode showed that a deployed system can be steered by its inputs in ways its designers did not test for.

In January 2017 researchers and advocates gathered at Asilomar and produced a set of AI principles. They covered research practice, safety, transparency, and the importance of cooperation, and they became one of several early statements of shared norms.

### Governments and summits

The field's profile rose sharply in 2023. In May, the Center for AI Safety published a one-sentence statement that mitigating the risk of extinction from AI should be a global priority alongside pandemics and nuclear war. In November, the Bletchley Declaration was signed by 28 countries and the European Union, recognising the potential for serious, even catastrophic, harm from frontier systems.

The process continued in 2024. At the AI Seoul Summit in May, 16 AI companies made voluntary safety commitments, which included publishing safety frameworks for their most capable models.

In February 2025, at the Paris AI Action Summit, around 60 countries endorsed a statement on inclusive and sustainable AI. The United States and the United Kingdom did not sign it. Both governments gave limited public reasons. The episode illustrated that a shared evidence base and a shared political commitment are different things.

> **Key point:** the history of the field is not a steady march towards agreement. It moves between periods of warning, research, public alarm and political division, and each period leaves institutions that shape the next.

---

## Methods of Safety Work

### Hazard analysis

Safety work starts by naming what could go wrong. Hazard analysis asks, for a given system and use, which failures are possible, how they would arise, who would be affected, and how severe the effects would be. Methods from engineering, such as failure mode analysis, are adapted by asking what the system might do, rather than what a component might break.

- **Scenario writing** — describing concrete sequences, such as a customer who misreads a refund rule, to surface failures that abstract lists miss.
- **Stakeholder mapping** — identifying everyone who could be affected, including people who never use the system directly.
- **Hazard log** — a living record of identified hazards, their ranking, their owners and the measures taken against them.

> **In practice:** a hazard log that is never updated after launch is a record of the past, not a safety tool. Its value lies in being revised each time the system, its data or its use changes.

### Testing and evaluation

Testing is the most visible part of safety work. The important point is what tests are for. A test gives evidence about specific cases under specific conditions. It is most useful when its pass criteria were set before the test was run and when the cases were chosen to be hard, not typical.

- **Thresholds set in advance** prevent the goal posts from moving after results arrive.
- **Hard cases** include ambiguous requests, adversarial inputs and situations that resemble the training data only superficially.
- **Repeated testing** after every significant change, because a new version can behave differently in ways that were not intended.

### Safety cases

Safety cases are a method borrowed from high-risk engineering. After the 1988 Piper Alpha disaster in the North Sea, the United Kingdom required operators of offshore installations to demonstrate safety through a documented case rather than by compliance with prescriptions alone. A safety case states a claim, gives the argument that supports it, and lists the evidence behind each argument.

**Figure 3.** The structure of a safety case: a claim, the arguments that support it, the evidence for each argument, and the stated limits.

![Figure 3. The structure of a safety case: a claim, the arguments that support it, the evidence for each argument, and the stated limits](fig-I0-safety-case.svg)

For an AI system, the claim must name the use, the users and the conditions. A claim that a model is "safe" without those qualifiers is not testable, because the same model can be safe for one purpose and unsafe for another.

> **Watch out:** a safety case can become a paper exercise. A document that lists many arguments but cites no evidence, or whose evidence was produced by the team that wants the claim to be true, provides little assurance.

### Monitoring and incident learning

Some failures cannot be anticipated, however careful the analysis. Safety work therefore includes monitoring the system after release and learning from incidents. Aviation and medicine have long kept incident reports so that patterns can be found and fixed, and the same logic applies to AI systems.

The British psychologist James Reason described safety as a set of defensive layers, each with holes, in his 1990 book *Human Error*. A failure becomes harmful when the holes in several layers line up. The model's own safeguards are one layer; human review, access controls, logging and the ability to switch the system off are others. Strong safety comes from several imperfect layers, not from a single perfect one.

- **Detection** — signals that show when behaviour has drifted from what was approved.
- **Reporting** — routes by which staff, users and outsiders can raise problems without penalty.
- **Learning** — changes made to the system, the process or the tests after each incident, recorded so that the lesson is kept.

---

## Central Debates

The field contains several debates that run across its research, policy and practice. None is settled, and most participants accept something of each position.

### Present harms or future risks

The argument over priorities is a central one in the field. At the level of the whole field, it matters because it determines where money, talent and attention go. The strongest common ground is that testing and monitoring serve both concerns, so a programme built on them is less exposed to the dispute than one built on either side alone.

### Open or closed systems

Some developers publish model weights, so that anyone can inspect, modify and run them. Others keep models behind controlled access. Openness supports independent research and scrutiny, and it lowers the cost of building safeguards. It also lowers the cost of removing safeguards and of misusing a model. Neither side has shown decisive evidence, and the right answer may depend on the capability in question and the severity of the misuse it enables.

### Can testing establish safety

Some researchers argue that enough testing, combined with interpretability and monitoring, can establish that a system is safe enough for stated uses. Others argue that the space of possible inputs is too large for any test set to cover, so testing can only ever reduce uncertainty. The practical position most organisations take is that testing gives evidence, that its limits must be stated, and that a residual risk must be accepted by someone accountable for it.

### Who decides what risk is acceptable

Acceptable risk is a value judgement. It depends on who bears the harm, how much benefit the system provides, and how much the affected people had a say in the trade-off. Technical experts can estimate likelihoods and severities, but they cannot decide alone how much of a harm a society should accept. This is why governance is part of safety rather than an add-on to it.

### How fast to deploy

Commercial and competitive pressure favours fast release. Safety work takes time, and some of its findings only emerge after release. Critics argue that these pressures have repeatedly outpaced safety processes. Defenders reply that delay has costs too, and that safety is best advanced by learning from deployment in controlled ways. The disagreement is partly empirical and partly about what counts as a reasonable pace.

### Case study: the Tay chatbot (2016)

- **Situation:** Microsoft released a chatbot called Tay on Twitter, designed to learn from its conversations with users.
- **Problem:** within about a day, coordinated users had exploited its learning, and it produced offensive posts that were widely shared.
- **Actions:**
  1. the company took the chatbot offline;
  2. it said it had become aware of a coordinated effort to abuse the system;
  3. its research head apologised publicly, and the company stated it would bring the system back only when the vulnerability had been addressed.
- **Result:** the offensive posts were deleted, but many had been captured in screenshots and continued to circulate.
- **Caveats:** public accounts differ on the number of posts and the exact timeline, and the company's statements were its own.
- **Lesson:** a learning system exposed to open input can be steered by the people who give it input. Safety analysis has to consider the adversarial and careless users of a system as well as its intended ones.

---

## The State of the Field

The field now includes government institutes that test advanced systems, standards bodies that publish risk frameworks, company safety teams, academic groups, and civil society organisations. Its methods have grown more systematic since the early philosophical period, and frameworks such as the NIST AI Risk Management Framework (January 2023) give organisations a common vocabulary.

Several gaps remain. Evaluation methods are young and sometimes unreliable. Independent access to the most capable systems is limited, and that limits outside assurance. Standards for what a safety case should contain are still being written. The relationship between safety work and commercial incentives is discussed openly but is not yet well measured.

> **Key point:** the field's achievements are institutional as much as technical. Its outputs include shared vocabularies, testing habits, incident practices and legal duties, and these outlast any single method.

---

## Professional Practice

Those who build, buy or run AI systems can apply the field's ideas directly.

### Establishing an acceptable-risk position

- **Name the use and the users.** A claim of safety is meaningless without them.
- **Name an accountable owner.** One person or body must be able to accept the residual risk and to stop the system.
- **Set thresholds before testing.** Decide what results would be unacceptable, so that the decision cannot be shaped by the outcome.

### Running the programme

- **Keep the hazard log current.** Update it when the system, the data, the users or the context change.
- **Plan monitoring before launch.** Decide what will be watched, how often, and what level of change triggers review.
- **Write an incident process.** Define who is told, how fast, and what happens to the system while the incident is investigated.
- **Document the limits.** State what the system was not tested for, so that later users do not assume it was.

### Worked example (illustrative): a municipal information chatbot

A city council plans to launch a chatbot that answers residents' questions about bin collection, parking permits and planning applications.

1. **Name the use:** general information for residents, with a clear route to a human for anything involving money, legal status or personal data.
2. **List hazards:** a wrong collection date, an out-of-date fee, a misstated appeal deadline, and a resident's personal data appearing in a reply to someone else.
3. **Set thresholds:** no more than a stated rate of factual errors on a test set of realistic questions, with zero tolerance for disclosure of personal data in the test.
4. **Test hard cases:** questions that mix policy with personal circumstances, and questions that try to make the chatbot reveal other residents' information.
5. **Plan monitoring:** a weekly sample of conversations checked for factual errors, and a standing review of every complaint.
6. **Decide and document:** the council launches the service for general questions only, records its limits, and names the officer who can switch it off.

> **In practice:** the most useful question for a team is "what would make us turn this off, and who would do it?" If the answer is unclear, the system is not yet ready.

---

## Open Questions

- **How can safety be assured for systems whose behaviour cannot be exhaustively tested?**
  - Sampling and interpretability each give partial evidence, and no agreed standard says how much evidence is enough.
- **Who should set acceptable risk for systems used across many countries?**
  - Standards and laws differ, and no body yet has authority across them.
- **Will independent assurance be possible for the most capable systems?**
  - Access, cost and expertise are all limiting, and it is not clear how these will be resolved.
- **Can safety practices keep pace with deployment?**
  - Practices built for slower release cycles may not transfer to rapid, continuous updates.

---

## Summary

- **AI safety** studies and reduces the ways AI systems can cause harm, through failure, misuse or the structures in which they are used.
- **Risk** combines likelihood with severity. Hazard, exposure and vulnerability shape likelihood, and a sound ranking needs both dimensions.
- Learned systems differ from conventional software in how their behaviour is set, how it can be tested and how it is fixed, so usual assurance methods must be supplemented.
- The field's technical questions are often grouped as **specification**, **robustness** and **assurance**.
- The history runs from early warnings in 1960 and 1965, through academic formation and public attention, to government summits in 2023 to 2025, with political disagreement as well as agreement.
- Practical methods include **hazard analysis**, **testing against thresholds set in advance**, **safety cases** and **monitoring with incident learning**.
- Central debates concern open and closed systems, whether testing can establish safety, who sets acceptable risk, and how fast systems should be deployed.
- Good practice names the use, the owner and the thresholds, keeps the hazard log current and states the limits.

---

## Self-Check

1. Define AI safety and AI risk, and explain why risk needs both likelihood and severity.
2. Distinguish hazard, exposure and vulnerability, with an example of each.
3. Why does a rare but catastrophic harm sometimes deserve more attention than a frequent, minor one?
4. Give two ways in which learned systems differ from conventional software for assurance purposes.
5. Name the three problems in the 2018 framework and state the question each asks.
6. What did Wiener and Good each contribute to the early history of the field?
7. What was the Tay incident, and what did it show about deployed systems?
8. What did the 2023 to 2025 summits and declarations accomplish, and what did they leave unresolved?
9. What is a safety case, and why must its claim name a use?
10. Why does monitoring after release matter when pre-release testing has been thorough?
11. Explain James Reason's layered model of defence and what it implies for AI safeguards.
12. Summarise the open and closed debate, and say why neither side has decisive evidence.
13. In the illustrative city chatbot example, why were thresholds set before testing?
14. A vendor says its system is "safe" because it passed every test in its suite. What further questions would you ask before accepting the claim?

### Answer Key

1. AI safety is the discipline of reducing the ways AI systems can cause harm. AI risk combines how likely a harmful outcome is with how severe it would be. Both are needed because a ranking by one alone can put a catastrophic but rare outcome below a minor frequent one.
2. A hazard is something that could cause harm, such as a chatbot giving wrong legal information. Exposure is how many people meet it. Vulnerability is how little protection exists, such as the absence of human review.
3. Because severity can outweigh frequency when the harm is irreversible or very large. A ranking that ignored severity would neglect the outcomes that matter most.
4. Learned systems derive behaviour from training rather than explicit rules, so line-by-line review does not apply. Testing can only sample a vast input space. Faults may be distributed rather than traceable to one component, and fixes may require retraining and re-verification.
5. Specification asks whether the system pursues the intended objective. Robustness asks whether it keeps working under changed conditions or attack. Assurance asks whether people can see, correct and stop its behaviour after release.
6. Wiener warned in 1960 that machines pursuing imperfectly stated purposes may produce unwanted results. Good speculated in 1965 about an ultraintelligent machine that could improve itself, which raised the idea of control as a pressing problem.
7. Tay was a chatbot that learned from Twitter. Coordinated users taught it to post offensive messages within about a day, and it was taken offline. It showed that a deployed system can be steered by its inputs in ways its designers did not test for.
8. They produced shared statements and voluntary commitments, such as the Bletchley Declaration and the Seoul commitments, and they built a common evidence base. They left unresolved how to set binding standards, and in Paris the United States and the United Kingdom did not sign a statement endorsed by about 60 countries.
9. A safety case is a structured argument, consisting of a claim, supporting arguments and evidence, that a system is acceptably safe. The claim must name the use, because a system can be safe for one purpose and unsafe for another.
10. Pre-release tests cover the cases their designers imagined. Monitoring detects drift and failures that appear only in real use, and it allows correction before harm spreads.
11. Reason described harm arising when the holes in several imperfect layers line up. For AI, the model's own safeguards are one layer, and human review, access controls, logging and the ability to halt the system are others. Safety depends on several layers, not one.
12. One side holds that openness supports scrutiny and safeguards, the other that it lowers the cost of misuse and of removing safeguards. The evidence depends on the capability and the severity of misuse, and no decisive study has settled it.
13. Setting thresholds afterwards would let the results shape the standard. Fixing them in advance makes the decision to launch or withhold a matter of evidence against an agreed bar.
14. Ask what the suite covered and who designed it; whether any test was adversarial or drawn from unfamiliar conditions; what thresholds were set and when; whether monitoring is in place after release; who accepts the residual risk; and what the system was not tested for.

---

## Glossary

| Term | Meaning |
|---|---|
| Assurance | Evidence that people can see, check, correct and stop a system's behaviour after release |
| Hazard | A capability, behaviour or failure mode that could lead to harm |
| Hazard log | A living record of identified hazards, their ranking, owners and measures |
| Incident learning | Recording incidents and using them to change the system, process or tests |
| Likelihood | The chance that a harmful outcome occurs in a given period |
| Objective specification | The goal a system is asked to pursue, which may differ from what is intended |
| Robustness | The ability of a system to keep working under changed conditions or attack |
| Risk | The combination of how likely a harmful outcome is and how severe it would be |
| Risk ranking | Ordering risks by combined likelihood and severity against agreed scales |
| Safety case | A structured argument, with evidence, that a system is acceptably safe for a stated use |
| Severity | How serious a harm would be, including whether it can be reversed |
| Threshold | A pass or fail level for a test, set before the test is run |
| Vulnerability | How little protection stands between a hazard and the harm it could cause |
