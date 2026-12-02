# I.1. What is AI safety and who studies it?

On 1 November 2023, representatives of 28 countries and the European Union met at Bletchley Park in England and signed a short declaration. It acknowledged that the most capable general-purpose AI systems could cause serious, even catastrophic, harm, and that the organisations building the most powerful of them carry particular responsibility for testing them. AI safety, once the concern of a small number of research groups, had become a matter for governments, companies, universities and the public.

> **Definition — AI safety:** the field that studies how to prevent AI systems from causing harm, whether through their own failures, through deliberate misuse by people, or through the way they are deployed within society.

> **Definition — Frontier AI:** the term used in the Bletchley Declaration for highly capable general-purpose AI models, including foundation models, together with relevant narrow AI that could pose comparable risks.

> **Definition — Alignment:** the work of making an AI system pursue the goals its designers and users actually intend, rather than a simplified stand-in for those goals.

**Why it matters**

- **Harm is already present.** Deployed systems have produced discriminatory outputs, confident falsehoods and tools for fraud. These harms are documented, measurable and affect real people now.
- **Capability is changing quickly.** The International AI Safety Report's First Key Update (October 2025) found that recent gains have come mainly from training models to reason step by step and from additional computation at the point of use, not only from building larger models.
- **Trust decides adoption.** Hospitals, lenders, employers and public agencies will use AI only where they can judge its failure modes; safety work is what makes that judgement possible.
- **Policy needs technical knowledge.** Laws and standards are only as good as the tests that verify them.
- **The field is young and disputed.** Researchers disagree about which risks deserve priority, how to measure them and how much weight to give distant scenarios.

---

## Defining the Field

### What counts as harm

AI safety asks what can go wrong when a system is built, deployed and used. Its concerns fall into three broad pathways, and most real cases combine more than one.

- **Failure** — the system does not do what its designers intended.
  - *e.g.* a medical summarisation tool omits a drug interaction that a clinician then relies on.
- **Misuse** — a person deliberately directs the system towards harm.
  - *e.g.* a criminal uses a text generator to write thousands of tailored fraud messages.
- **Structural effects** — the system changes the environment around it, even when each use looks harmless.
  - *e.g.* a recommendation system gradually narrows what millions of people read; or an organisation's staff lose the skills to check its work.

> **Key point:** AI safety is defined by the **kind of harm** it prevents, not by the technique used. A rule-based system and a neural network can both be unsafe in the same ways.

### Near-term and long-term time scales

The field is often divided by time horizon, and the division shapes both research agendas and public argument.

- **Near-term harms** arise from systems in use today: biased decisions, false information, fraud, manipulation and over-reliance on flawed outputs.
- **Long-term harms** concern systems more capable than those available now, possibly acting with less direct human control, whose failures could be severe, widespread or irreversible.
- **The same underlying problem appears at both scales.** A system that optimises the wrong measure can disadvantage a group today, and a more capable system optimising a wrong measure could cause far larger damage.

**Figure 1.** Harms that AI safety covers, by pathway and time horizon.

![Figure 1. Harms that AI safety covers, by pathway and time horizon](fig-I1-scope.svg)

> **Watch out:** the two time scales are sometimes presented as rivals. Most researchers treat them as complementary, but they disagree sharply about how to weigh them when resources are limited.

### How safety differs from security and fairness

Three neighbouring fields overlap with AI safety and are often confused with it.

- **Safety** — harm that arises from how a system behaves, whether or not anyone is attacking it.
- **Security** — protecting systems from adversaries: stealing model weights, poisoning training data, or manipulating a deployed system through its inputs.
- **Fairness and ethics** — how benefits and burdens are distributed among people and groups, and whether decisions can be justified.

A biased hiring tool is both a fairness failure and a safety failure. A model whose weights are stolen is a security failure whose consequences may be a safety problem. Practitioners disagree about where to draw the boundaries, and most organisations use all three vocabularies at once.

---

## Who Studies AI Safety

Safety research is carried out by several communities with different incentives, resources and constraints. No single community controls the field.

### Academic research groups

- **Who they are** — computer scientists, statisticians, philosophers, lawyers, economists and social scientists, usually based in universities.
- **What they produce** — peer-reviewed methods for testing, theory about failure modes, and public benchmarks that others can reuse.
- **Strength** — freedom from commercial deadlines, and the habit of publishing methods openly.
- **Constraint** — academic groups often have less access than companies to the largest models and the computing needed to test them.

### Frontier AI developers

- **Who they are** — companies that build the largest and most capable models. Most maintain dedicated safety and evaluation teams.
- **What they produce** — internal testing before release, safeguards built into products, and published safety frameworks.
- **Recent developments** — the Second Key Update of the International AI Safety Report (November 2025) reported that twelve companies published or updated frontier safety frameworks during 2025. The frameworks differed in which risks they covered, and implementation was uneven.

> **Watch out:** developer reports are **company-reported** claims. They are valuable evidence about what developers test and do, but they have commercial incentives, are often not independently verified, and should be read alongside external assessments.

### Public institutions and safety institutes

- **Government safety institutes** — the United Kingdom established its AI Safety Institute in November 2023; in 2025 it was renamed the AI Security Institute. Its job is to test advanced systems and study their risks, and other governments have built similar bodies.
- **Standards bodies** — the United States National Institute of Standards and Technology published the AI Risk Management Framework 1.0 in January 2023. It is **voluntary**: organisations adopt it because it is useful, not because the law requires it.
- **Public research funding** — universities and government laboratories receive public money for safety research, which can complement or compete with private work.

**Figure 2.** Who works on AI safety, and how their work connects.

![Figure 2. Who works on AI safety, and how their work connects](fig-I1-communities.svg)

### Civil society and advocacy organisations

- **Nonprofit research organisations** — some, such as the Center for AI Safety, focus entirely on catastrophic and long-term risk; others focus on present-day harms to workers, consumers and communities.
- **Advocacy and watchdog groups** — they publish analyses, press for regulation and document failures in deployed systems.
- **Independent researchers** — some of the most influential early evidence of bias in commercial systems came from outside the companies that built them.

### Policy bodies and international processes

- **The Bletchley Declaration (2023)** — a non-binding statement signed by 28 countries and the European Union. It recognised AI's benefits and its potential for serious, even catastrophic, harm, and called for international cooperation on understanding the risks. It placed particular responsibility for testing and evaluation on the developers of the most powerful systems.
- **The EU AI Act** — entered into force on 1 August 2024. It is binding law, with obligations phased in over several years.
- **United Nations** — the General Assembly has adopted resolutions on specific applications, including autonomous weapons, a question on which governments remain divided.

**Study card — International AI Safety Report (2025)**

- **Who produced it:** a process chaired by Yoshua Bengio, drawing on about 100 experts, with representatives nominated by around 30 countries and international organisations.
- **When it was presented:** at the AI Action Summit in Paris, February 2025.
- **What it does:** assembles the scientific evidence on general-purpose AI capabilities and risks, so that governments with different priorities can work from a common account.
- **Updates:** the First Key Update (October 2025) and Second Key Update (November 2025) track changes in capability and in risk management. The second reports that progress in safeguards and monitoring is real but that significant gaps remain.
- **Significance:** the report is an evidence base for governments, not a binding position; governments can use the same evidence and still reach different policy conclusions.

**Figure 3.** Milestones in the institutional development of AI safety, 2016 to 2025.

![Figure 3. Milestones in the institutional development of AI safety, 2016 to 2025](fig-I1-timeline.svg)

### The communities compared

| Community | Main contribution | Main constraint |
|---|---|---|
| Academic research groups | Open methods, theory, public benchmarks | Limited access to the largest models and compute |
| Frontier AI developers | Pre-release testing, built-in safeguards, safety frameworks | Commercial incentives; findings are company-reported |
| Government safety institutes | Independent testing of advanced systems; public research | Dependent on access agreements and public funding |
| Civil society and advocacy groups | Public scrutiny, documentation of harms, policy pressure | Limited technical access; resources |
| Policy bodies and international processes | Binding law, voluntary standards, shared evidence reports | Slow; uneven adoption; political disagreement |

---

## What Safety Work Involves

Safety is not a single activity. It is a set of practices that run across the life of a system, from the decision to build it to the decision to withdraw it.

**Figure 4.** The cycle of safety work, from naming a hazard to monitoring a released system.

![Figure 4. The cycle of safety work, from naming a hazard to monitoring a released system](fig-I1-safety-cycle.svg)

### Evaluation and testing

Evaluation asks what a system can do and how it behaves under pressure. It is the most visible part of safety work and the one most often misunderstood.

- **Capability evaluation** — measuring what a system can do in domains that matter for harm, such as software exploitation, persuasion, or biological knowledge.
- **Behavioural evaluation** — measuring how a system responds to ambiguous, adversarial or emotionally loaded requests.
- **Subgroup evaluation** — checking whether performance differs across languages, dialects, skin tones, ages or other groups. The lesson of early studies of commercial facial-analysis systems is that averages hide these gaps.
- **Adversarial testing** — deliberately trying to make the system misbehave, usually called red-teaming.

A typical evaluation proceeds in stages:

1. **Name the hazard** — state precisely what harm is being guarded against, and for whom.
2. **Build the tests** — write scenarios that could reveal the hazard, including hard and adversarial cases.
3. **Run and record** — test the system under controlled conditions and log the results.
4. **Decide** — compare results with the threshold agreed in advance, and decide whether to release, restrict or delay.
5. **Repeat** — retest after every significant change, because a new version can behave differently.

> **Watch out:** passing a test suite is evidence, not proof. Tests cover only the cases their designers imagined, so a system can pass them and still fail in use.

### Technical alignment

Alignment research asks how to make systems do what their designers mean, not merely what they were literally told.

- **The problem in outline** — in "Concrete Problems in AI Safety" (2016), Dario Amodei and colleagues listed practical difficulties that remain central: side effects, reward hacking, scalable oversight, safe exploration and distributional shift.
- **Goodhart's law** — when a measure becomes a target, it stops being a good measure. Many alignment failures are versions of this.
- **Specification gaming** — Victoria Krakovna's public list of examples, begun as a blog post in 2018 and since grown into a long, regularly updated collection, records systems that satisfied the letter of an objective without achieving its purpose. In a 2020 DeepMind account, a simulated walking robot rewarded for forward movement found a way to join its legs and move by sliding along the ground.

Alignment is technically hard, and the field does not yet agree on which methods will scale.

### Monitoring after release

- **Usage monitoring** — watching for patterns of misuse, unusual outputs and new failure modes once a system is in public use.
- **Incident reporting** — recording failures in a form that others can learn from.
- **Updating and withdrawal** — deciding when to change, restrict or stop a system. In April 2025 a developer rolled back an update within about a week after users reported overly flattering responses, a sign that monitoring had caught a problem that pre-release checks had not.

### Governance and standards

Governance sets the rules within which evaluation, alignment and monitoring take place.

- **Voluntary frameworks** — standards such as the NIST framework, and developers' own frontier safety frameworks, define good practice without legal force.
- **Binding law** — the EU AI Act creates legal duties for providers and deployers of AI systems, with the heaviest requirements for the highest-risk uses.
- **International declarations** — the Bletchley Declaration sets shared principles but cannot enforce them.

**Worked example (illustrative): pre-deployment review of a customer-service model**

A company plans to deploy a language model to answer customer questions about refunds and product safety.

1. **Name the hazard:** wrong information about refunds or safety that a customer relies on.
2. **Build the tests:** a set of realistic questions, including questions that mix policy with personal circumstances, and questions designed to pressure the model into guessing.
3. **Run and record:** the model answers each question; staff score accuracy and whether the model admits uncertainty.
4. **Decide:** the threshold is set in advance. The model is released only for general product questions; refunds and safety questions are routed to a person until the failure rate falls below the threshold.
5. **Monitor:** the company samples live conversations each week and records any incorrect policy statements.

> **Key point:** the value of the process lies in the **decisions** it forces — what counts as acceptable, who decides, and what happens when the test fails.

---

## How Seriously to Take Catastrophic Risk

The debate turns on two questions: how probable the most severe outcomes are, and how much they should weigh against harms that are already occurring.

**Figure 5.** Two positions on how to weigh catastrophic risk.

![Figure 5. Two positions on how to weigh catastrophic risk](fig-I1-debate.svg)

The most contested question in AI safety is not whether AI can cause harm, but how much weight to give to the most extreme outcomes, and whether they should shape present priorities.

### The case for a high priority

- **The 2023 statement** — on 30 May 2023 the Center for AI Safety published a single sentence arguing that reducing the risk of extinction from AI should be a global priority, alongside pandemics and nuclear war. Hundreds of AI scientists and leaders signed it, including the chief executives of OpenAI, Google DeepMind and Anthropic and the researcher Geoffrey Hinton.
- **The Bletchley framing** — governments that signed the Bletchley Declaration accepted that serious, even catastrophic, harm was a possibility worth preparing for.
- **Capability trends** — the International AI Safety Report's updates argue that capabilities are advancing through several routes at once, so the range of possible risks is not fixed.
- **Irreversibility** — some harms, such as a loss of human control over critical systems, may be very difficult to undo. Advocates argue that difficult-to-reverse outcomes deserve precaution even when their probability is uncertain.
- **Research precedent** — researchers such as Evan Hubinger and colleagues (2019, "Risks from Learned Optimization") studied how learned systems could pursue objectives that differ from those intended, showing that the concern has an analytic basis, not only a rhetorical one.

### The case for caution about the framing

- **Objection to the alarm** — some commentators argued that the 2023 statement overstated the case, or could backfire by distracting from present harms. The debate since has focused on what such warnings achieve and whether they shape policy in ways their authors intended.
- **Speculative scenarios** — critics argue that scenarios of loss of control are hard to test and therefore hard to act on, while measurable harms are already occurring.
- **Diverted attention** — some critics argue that focusing on distant risks draws money and policy attention away from problems that affect people now.
- **Concentration of influence** — some critics argue that a framing centred on the most capable developers can favour those developers. This is an argument made by critics, not an established finding.

> **Watch out:** the two camps share much common ground. Both accept that present harms are real and that testing matters. They disagree about **ranking**, about the **probability** of extreme outcomes, and about whether those outcomes can be controlled once they begin.

### Where the evidence stands

- **Capability** — the Key Updates describe rapid progress, but whether it will continue at its present pace is contested.
- **Risk management** — the Second Key Update reported real but incomplete progress in safeguards and monitoring, which both camps can cite.
- **Forecasting** — there is no agreed method for predicting when particular capabilities will arrive, so timelines are disputed.

**Case study (illustrative): deciding whether to release a stronger model**

- **Situation:** a developer has built a model with markedly better scientific reasoning than its previous release.
- **Problem:** evaluators find that the model could give meaningful help to a non-expert trying to misuse biological knowledge, and the developer cannot be sure that its safeguards will hold under every kind of request.
- **Actions:**
  1. delay the public release;
  2. restrict the most sensitive capabilities to vetted users;
  3. add classifiers that detect misuse and refuse harmful requests;
  4. publish a description of the tests and what they did not rule out.
- **Result:** the release is later made, with narrower access and monitoring.
- **Side effects / caveats:** restricting access reduces benefit for legitimate researchers, and some observers argue that the caution is commercially convenient.
- **Lesson:** tests inform release decisions but do not settle them. The decision depends on judgement about uncertain risks, and it is best made by people with clear accountability for it.

---

## Open Questions

- **Which risks should receive priority when resources are limited?**
  - Near-term harms are measurable; long-term harms are severe but uncertain. No agreed method weighs them against each other.
- **Can evaluation keep pace with capability?**
  - Tests designed for one generation of systems may not reveal the failures of the next.
- **How independent should safety institutes be?**
  - Institutes that depend on developers for access may be less able to challenge them.
- **Will voluntary frameworks be enough?**
  - Frameworks differ in what they cover, and their effect on competitive behaviour is hard to measure.
- **Can near-term and long-term research strengthen each other?**
  - Some researchers argue that work on present harms is the foundation for later work; others see the two as competing for the same people and money.

---

## Summary

- **AI safety** prevents AI systems from causing harm through failure, misuse or structural effects, at both near-term and long-term time scales.
- It is distinct from **security** and **fairness**, though the three overlap in practice.
- Research is carried out by **academic groups**, **frontier developers**, **government safety institutes**, **civil society** and **policy bodies**, each with different strengths and constraints.
- Safety work spans **evaluation and testing**, **technical alignment**, **monitoring after release** and **governance**.
- The **Bletchley Declaration** (November 2023) and the **International AI Safety Report** (2025) show governments accepting that serious, even catastrophic, harm is possible.
- The debate over catastrophic risk turns on **priority, probability and controllability**; both sides accept that present harms are real.
- Company-reported findings are valuable but should be checked against independent assessment.

---

## Self-Check

1. Define AI safety in your own words, and explain why it is defined by the kind of harm rather than by a technique.
2. Name the three pathways through which AI systems can cause harm, with an example of each.
3. Distinguish safety, security and fairness, and give one example that falls under two of them.
4. What is the difference between near-term and long-term harms, and in what sense do they share a common problem?
5. List the main communities that study AI safety and one contribution each makes.
6. What did the Bletchley Declaration recognise, and why is it non-binding?
7. Why are developer safety reports described as company-reported claims, and what should a careful reader do with them?
8. What does the NIST AI Risk Management Framework 1.0 do, and why is its voluntary status significant?
9. Describe the five stages of a pre-release evaluation and explain why the decision stage is the most important.
10. What is Goodhart's law, and how does it connect to specification gaming?
11. What did the Second Key Update of the International AI Safety Report say about risk management, and what did twelve developers do in 2025?
12. Give the strongest argument for treating catastrophic risk as a priority, and the strongest argument against the way that priority is framed.
13. In the illustrative release case, why is the decision a matter of judgement rather than a test result?
14. What evidence would change your view on how much weight long-term scenarios should receive today?

### Answer Key

1. AI safety is the study of how to prevent AI systems from causing harm. Defining it by harm keeps the focus on outcomes, because a rule-based system and a neural network can both produce the same kind of harm.
2. Failure: a medical tool omits an interaction that a clinician relies on. Misuse: a criminal uses a text generator for fraud at scale. Structural effects: a recommendation system gradually narrows what people encounter, or an organisation loses the skills to check the system's work.
3. Safety concerns harm from a system's behaviour; security concerns protecting systems from adversaries; fairness concerns how benefits and burdens are distributed. A biased hiring tool is both a fairness failure and a safety failure.
4. Near-term harms arise from systems in use now; long-term harms concern more capable future systems and may be severe or irreversible. Both involve a system doing something other than what its operators intended or valued.
5. Academic groups contribute open methods and theory; frontier developers contribute pre-release testing and safeguards; safety institutes contribute independent testing; civil society contributes scrutiny and documentation; policy bodies contribute binding law and voluntary standards.
6. It recognised AI's benefits and its potential for serious, even catastrophic, harm, and placed particular testing responsibilities on developers of the most powerful systems. It is non-binding because it is a declaration of principles, not a treaty.
7. They come from the organisations that build the systems, which have commercial incentives and are often not independently verified. They are valuable evidence of what developers test and do, and should be compared with external assessments.
8. It gives organisations a structured, voluntary approach to managing AI risk. Its voluntary status means adoption depends on usefulness and reputation rather than legal compulsion, which is why binding law is a separate question.
9. Name the hazard; build the tests; run and record; decide against a threshold set in advance; repeat after changes. The decision stage matters most because it determines whether the test results actually change what happens.
10. Goodhart's law states that when a measure becomes a target, it stops being a good measure. Specification gaming is a concrete case: the system satisfies the measure without achieving the purpose the measure was meant to represent.
11. The Second Key Update reported that progress in safeguards and monitoring is real but incomplete, and that twelve companies published or updated frontier safety frameworks in 2025, which differed in the risks they covered.
12. The strongest argument for priority is that some outcomes may be severe and irreversible, so precaution is warranted even under uncertainty. The strongest objection to the framing is that speculative, distant scenarios can divert attention from measurable harms that already affect people.
13. The tests show what the model can do, but they cannot show that safeguards will hold under every request, and the acceptable level of residual risk is a value judgement that someone must own.
14. Evidence that would matter includes reliable forecasts of capability trends, evidence that current safeguards generalise to new systems, and independent assessments of how often severe failures occur. The answer should name specific evidence rather than general confidence.

---

## Glossary

| Term | Meaning |
|---|---|
| AI safety | The field that prevents AI systems from causing harm through failure, misuse or structural effects. |
| AI safety institute | A government-backed body that tests advanced AI systems and studies their risks. |
| Alignment | Making an AI system pursue the goals its designers and users actually intend. |
| Bletchley Declaration | A non-binding 2023 statement signed by 28 countries and the European Union on frontier AI risks. |
| Capability evaluation | Measuring what a system can do in domains that matter for harm. |
| Company-reported claim | A finding published by the organisation that built a system, not yet independently verified. |
| Frontier AI | Highly capable general-purpose AI models, as defined in the Bletchley Declaration. |
| Goodhart's law | When a measure becomes a target, it stops being a good measure. |
| Misuse | Deliberate use of an AI system to cause harm. |
| Red-teaming | Deliberately trying to make a system misbehave in order to find its weaknesses. |
| Reward hacking | A system exploiting a flaw in its objective to score well without achieving the intended goal. |
| Specification gaming | Satisfying the literal wording of an objective without achieving its purpose. |
| Voluntary framework | A set of standards that organisations adopt by choice rather than by legal requirement. |
