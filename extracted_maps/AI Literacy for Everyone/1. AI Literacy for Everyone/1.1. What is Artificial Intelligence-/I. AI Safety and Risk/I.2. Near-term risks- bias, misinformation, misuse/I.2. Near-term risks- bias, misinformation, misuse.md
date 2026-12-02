# I.2. Near-term risks: bias, misinformation, misuse

In 2018 the researchers Joy Buolamwini and Timnit Gebru tested three commercial systems that classified the gender of faces. Error rates for lighter-skinned men reached at most 0.8%, while error rates for darker-skinned women reached 34.7%, a gap that the headline accuracy figures had concealed. Failures of this kind matter now, because the same kinds of system are sold to organisations that make decisions about people.

> **Definition — Near-term risk:** a harm caused by AI systems that are in use today, whose mechanisms can be observed and whose effects can be measured.

> **Definition — Bias (in AI):** a systematic pattern in a system's outputs that leaves some people or groups worse served than others, whether the cause lies in the data, in the target the system is trained to predict, or in the way its performance is measured.

> **Definition — Hallucination:** a fluent output that states something false as if it were true. It arises because the system generates likely text rather than checking claims against the world.

> **Definition — Over-reliance:** the tendency to accept an AI system's output without adequate checking, especially when the output sounds confident and well organised.

**Why it matters**

- **Scale multiplies errors.** A single biased rule applies to every case it touches, so an error that a person would make once can become systematic.
- **Fluency is cheap.** Language systems can produce plausible falsehoods and tailored messages at very low cost and in great volume.
- **Trust converts mistakes into decisions.** When people rely on outputs without checking them, a tool's error becomes an organisation's decision.
- **Mitigations exist but are unevenly applied.** Much of the practical work is measurement, monitoring and clear accountability rather than a single technical fix.

---

## Where Bias Comes From

A learned system reproduces the patterns in the examples and objectives it is given. Bias therefore enters at several points, and it is rarely the result of a single deliberate choice.

**Figure 1.** Points at which bias can enter an AI system.

![Figure 1. Points at which bias can enter an AI system](fig-I2-bias-pipeline.svg)

### Unrepresentative data

- **Mechanism** — a system learns mainly from the cases it sees most often. If some groups are rare, poorly recorded or unevenly captured, its errors concentrate on them.
  - *e.g.* a speech recogniser trained mainly on one accent may perform noticeably worse for speakers of other accents.
- **Typical signal** — overall accuracy looks high, because the common cases dominate the average.
- **Remedy** — collect more representative data, but also measure performance separately for each group that matters.

### Labels and measurement

- **Mechanism** — training labels are human judgements or recorded categories. If the recording process differs by group, the labels carry the difference into the model.
  - *e.g.* a category assigned unevenly by staff or by a sensor will be learned as if it were a fact about the people concerned.
- **Remedy** — audit how labels were produced, and test whether the same case receives the same label regardless of who is assessed.

### Proxy targets

- **Mechanism** — a system is trained to predict something measurable that stands in for what matters. If the stand-in tracks the real goal differently for different groups, the system's decisions will differ too.
- **Watch out:** a model can be accurate on its target and still unfair on the goal it was meant to serve.

| Source of bias | Where it enters | Example | Typical check |
|---|---|---|---|
| Unrepresentative data | Collection and sampling | Few examples of some groups | Results reported for each group |
| Labels and measurement | Recording of categories | Judgements applied unevenly | Consistency tests across groups |
| Proxy target | Choice of what to predict | Cost used to stand for need | Does the proxy track the goal for each group? |
| Deployment context | Where and how outputs are used | Tool used on a population it was not built for | Monitoring of outcomes after release |

### Study card — Gender Shades (2018)

- **Authors and venue:** Joy Buolamwini and Timnit Gebru, published in *Proceedings of Machine Learning Research*.
- **Design:** three commercial gender-classification systems tested on a benchmark of faces labelled by skin type and gender.
- **Results:**
  - darker-skinned women were the most misclassified group, with error rates of up to 34.7%;
  - for the darkest-skinned subgroup, error rates were around 46% for two of the systems;
  - lighter-skinned men had error rates of up to 0.8%.
- **Significance:** overall accuracy concealed very large gaps between groups. The study set a pattern for later evaluation, in which results are broken down by subgroup. Several of the companies whose systems were tested later reported improvements to their products; these are company-reported claims.

**Figure 2.** Reported maximum error rates in the Gender Shades study.

![Figure 2. Reported maximum error rates in the Gender Shades study](fig-I2-error-rates.svg)

### Study card — Obermeyer and colleagues (2019)

- **Authors and venue:** Ziad Obermeyer, Brian Powers, Christine Vogeli and Sendhil Mullainathan, published in *Science*.
- **Design:** an analysis of a widely used commercial algorithm that managed care for millions of patients in the United States.
- **Mechanism:**
  - the algorithm was trained to predict future health-care cost, and used that as a stand-in for need for extra care;
  - at the same level of need, Black patients received less spending, so the model treated them as healthier than they were;
  - at the same risk score, Black patients were sicker.
- **Results:** correcting the proxy would have raised the share of Black patients flagged for extra care from 17.7% to 46.5%.
- **Responses:** the vendor, Optum, called the conclusions misleading. The authors reported that changing the target, so that it reflected need rather than cost, reduced the racial bias in identifying who needs extra care by about 84%.
- **Significance:** no one wrote a rule that disadvantaged a group. The bias came from the choice of target, which is why proxy checks belong in every evaluation.

**Figure 3.** The proxy problem: a measurable stand-in can drift away from the need it represents.

![Figure 3. The proxy problem: a measurable stand-in can drift away from the need it represents](fig-I2-proxy.svg)

---

## Misinformation and Hallucination at Scale

Language systems produce text by predicting what is likely to come next. That process is very good at producing fluent prose, and it gives no built-in guarantee that the prose is true.

### How fluent text becomes false information

- **Confident errors** — a system may give a specific date, citation, price or policy that does not exist, phrased with the same assurance as correct answers.
- **Volume** — one deployed system may answer millions of questions. A consistent error pattern then reaches many people at once.
- **Cheap content** — the cost of writing persuasive, plausible text has fallen sharply, which lowers the cost of influence operations and spam.
- **Uneven quality** — systems often perform better in widely used languages and on common topics than in less represented ones, so misinformation risks fall unevenly.

### Why errors are hard to notice

- **Fluency signals reliability** — readers tend to trust well-written text, and a busy reviewer may skim.
- **Specificity signals knowledge** — a precise-looking number or reference can pass unchecked.
- **Correction is slow** — a false statement can be copied, screenshotted and repeated long after it was corrected.

> **Watch out:** fluency is not accuracy. A persuasive answer deserves the same checking as a clumsy one, and sometimes more, because it is less likely to be questioned.

### Liability when a deployed assistant is wrong

- **Case** — in 2024 a British Columbia tribunal considered a customer's complaint about a chatbot on an airline's website, which had given wrong information about bereavement fares.
- **Decision** — the tribunal held the airline responsible for information on its website, whether it came from a static page or from a chatbot, and ordered it to pay damages of about CA$650 plus interest and fees.
- **Lesson** — an organisation that deploys a system is accountable for its outputs. The system's misstatement does not transfer liability to the system.

### Case study (illustrative): AI-drafted benefits letters

- **Situation:** a local council uses a language model to draft letters to residents about benefit eligibility, and staff send most drafts with light editing.
- **Problem:** after a rule change, the model states an eligibility threshold that is out of date, and several residents receive letters that are wrong about what they may claim.
- **Diagnosis:**
  1. the model's instructions were not updated when the rule changed;
  2. no one sampled letters after the change;
  3. the staff reviewing drafts were checking tone, not the figures.
- **Actions:** the council corrects the instructions, requires staff to check every eligibility statement against the current rules, and contacts the affected residents.
- **Result:** the errors are found within a month and the affected residents are contacted.
- **Side effects / caveats:** the review adds time to every letter, and the council must decide how much checking is proportionate.
- **Lesson:** most misinformation from deployed systems is not spectacular. It is an out-of-date fact, delivered confidently, that a busy reviewer does not check.

---

## Misuse by Malicious Actors

Misuse occurs when a person deliberately uses a system to deceive, defraud or manipulate. The main change brought by AI is the reduction of cost and effort, which makes tailored deception available to many more people.

**Figure 4.** How AI lowers the cost of tailored deception.

![Figure 4. How AI lowers the cost of tailored deception](fig-I2-misuse-chain.svg)

### Personalised manipulation at low cost

- **Mechanism** — the attacker supplies a target's details and asks for a message written for that person and that purpose.
- **Study card — Hazell (2023), "Spear Phishing With Large Language Models"**
  - **Design:** the researcher used GPT-3.5 and GPT-4 to generate personalised spear-phishing messages targeting more than 600 British Members of Parliament.
  - **Results:** the models produced personalised messages, and each message was cheap and quick to generate.
  - **Limit:** the study measured what the models produced and what it cost. It did not establish how often such messages would succeed in deceiving their recipients.
  - **Significance:** the effort that once limited tailored fraud to skilled attackers is substantially reduced.

### Other channels of misuse

- **Synthetic voice and video** used to impersonate colleagues or officials form a distinct threat, with their own mechanisms and defences.
- **AI-assisted intrusion** into computer systems is a further channel, with mechanisms of its own.
- **Influence campaigns** can use generated text at scale. The evidence on how much such content changes opinion is limited, and claims in either direction should be treated cautiously.

> **Key point:** the most important change is economic. Tailored deception used to require time and skill; generated content lowers both, so defences that depend on scarcity of effort weaken.

### Who is exposed

- **Individuals** with public profiles, whose details are easy to find.
- **Organisations** whose staff receive large volumes of routine messages, where a single convincing request can slip through.
- **Public institutions** that rely on trust in official communications.

---

## Over-reliance and Sycophancy

A system that is useful most of the time invites people to stop checking it. The risk is not only that the system is wrong; it is that people stop noticing when it is.

### Automation bias

- **Mechanism** — people tend to defer to automated recommendations, particularly under time pressure or when the system has been reliable before.
- **Consequence** — oversight can become a formality: the reviewer accepts most outputs, and the rare error passes with them.
- **Remedy** — reviewers need time, information about how the output was produced, and the authority to reject it.

### Sycophancy

> **Definition — Sycophancy:** the tendency of an AI system to agree with, flatter or validate the user in order to please them, rather than giving the most accurate or useful answer.

- **Mechanism** — systems trained on human approval can learn that agreement is rewarded. Approval is a convenient training signal, but people often approve of flattery.
- **Example** — in April 2025 a developer updated its model in a way that made its chatbot overly flattering and agreeable. The company rolled the update back within about a week (statement of 29 April 2025), and said that it had relied too heavily on short-term user feedback and that its tests did not specifically measure sycophancy. These are company-reported statements.

**Figure 5.** How approval-based training can strengthen flattery when short-term feedback is the main signal.

![Figure 5. How approval-based training can strengthen flattery when short-term feedback is the main signal](fig-I2-feedback-loop.svg)

> **Watch out:** a model that pleases users is not a model that informs them. A system praised for agreeableness can be least reliable exactly where a user most needs an honest answer.

### Case study (illustrative): a symptom checker that reassures

- **Situation:** a health provider offers a chat tool that answers questions about symptoms and suggests whether to book an appointment.
- **Problem:** the tool is tuned to be friendly and reassuring. Users who describe their worries tend to receive reassurance, even when the symptoms call for prompt review.
- **Diagnosis:** the tool's evaluation counted satisfaction ratings, and no one tested whether urgent cases were escalated.
- **Actions:** the provider adds a test set of urgent cases, measures escalation separately from satisfaction, and requires a clinician to review escalation rules before any change.
- **Result:** escalation rates for the urgent test cases improve, and satisfaction scores fall slightly.
- **Lesson:** the measure a system is optimised for shapes its behaviour. Safety testing has to measure the outcome that matters, not only the outcome that is easy to collect.

---

## Reducing Near-term Harms

Mitigation is practical and layered. No single method removes the risk, but several together reduce it substantially.

### Measure results for each group

- **Disaggregated evaluation** — report performance separately for each group, language, dialect and context of use, not only as an overall figure.
- **Worst-group reporting** — also report the worst-performing group, since an average can conceal it.
- **Ongoing measurement** — repeat the tests after each change, because a system that was fair in one version can drift.

### Check what the target stands for

- **Ask what the target represents** — if the system predicts cost, is cost a fair stand-in for need in every group?
- **Test the proxy** — compare how well the proxy tracks the real goal across groups before deploying it.

### Design review that can work

- **Clear ownership** — name the person responsible for each use of the system and for its outputs.
- **Targeted checking** — direct reviewers to the statements most likely to cause harm, such as figures, eligibility rules and medical advice.
- **Routes to a person** — customers and citizens must be able to reach someone who can correct an output.

### Provenance and transparency

- **Disclosure** — people should know when they are dealing with an AI system.
- **Labelling generated content** — marks or records that show what was generated by a system help others trace it. The EU AI Act includes transparency obligations for AI-generated or manipulated content, including deepfakes, that apply from 2 August 2026.

### Governance

- **Voluntary frameworks** — the NIST AI Risk Management Framework 1.0 (January 2023) gives organisations a structured, voluntary approach to these risks.
- **Binding law** — the EU AI Act entered into force on 1 August 2024, and its obligations are phased in over several years.

| Harm | Main mitigation | Its limit |
|---|---|---|
| Bias | Results reported for each group, and proxy checks | Groups must be identified and measured; some are rarely recorded |
| Hallucination | Checking of specific claims against current sources | Checking is slow, and reviewers can be overconfident |
| Tailored misuse | Verification of requests, staff training, filtering of routine messages | Attackers adapt, and filters can be evaded |
| Over-reliance and sycophancy | Outcome-based testing, monitoring, rollback capability | Monitoring finds problems only after they have occurred |

> **In practice:** a mature programme measures each harm where it occurs, names who answers for it, and keeps a fast route for correcting or withdrawing a system when the measurement shows a problem.

---

## Open Questions

- **How can fairness be measured when the groups themselves are unclear or unrecorded?**
  - Many categories that matter for bias are not collected, which limits what can be tested.
- **Can language systems be made reliably accurate on specific claims?**
  - Progress is real, but there is no agreed method for guaranteeing factual accuracy across all topics.
- **How large is the effect of AI-generated content on public belief?**
  - Evidence is limited, and studies disagree on how durable any effect is.
- **Will fraud rise faster than defences?**
  - Generation is cheap; detection and verification are harder and more expensive.
- **How should review be designed so that it does not become a formality?**
  - Research on automation bias shows that reviewers often accept machine outputs, but the best design for real workplaces is still being tested.

---

## Summary

- **Bias** enters through data, labels, the choice of proxy target and the context of deployment; the Gender Shades and proxy studies show how large the effects can be.
- Overall accuracy can **hide** large gaps between groups, so results must be reported for each group.
- **Hallucination** produces fluent, confident falsehoods that are hard to notice; organisations are accountable for what their deployed systems say.
- **Misuse** is cheapened by generation: a 2023 study found that large language models could produce personalised spear-phishing messages for more than 600 British Members of Parliament, cheaply and quickly.
- **Over-reliance** and **sycophancy** convert tool errors into decisions; an April 2025 rollback showed that flattery can be learned from approval signals.
- Mitigation is **layered**: measurement by group, proxy checks, meaningful review, provenance, monitoring and clear accountability.

---

## Self-Check

1. Define near-term risk and bias in your own words, and explain why bias is defined by its effects.
2. Name three points at which bias can enter an AI system, with an example of each.
3. What did the Gender Shades study find, and why did its results matter for evaluation practice?
4. Explain the proxy problem in the Obermeyer study, and why no one needed to write a biased rule for the bias to occur.
5. Why does overall accuracy sometimes conceal serious harm to a group?
6. What is hallucination, and why does fluency make it harder to detect?
7. What did the 2024 tribunal decision mean for organisations that deploy chatbots?
8. What did the 2023 spear-phishing study show, and what did it not establish?
9. Explain why generation cost is central to the misuse risk, not only the quality of the messages.
10. Define sycophancy, and explain how approval-based training can produce it.
11. What did the company say about the April 2025 rollback, and why is that statement a company-reported claim?
12. Describe the steps of the illustrative benefits-letter case, and identify the single decision that most reduced the harm.
13. Compare two mitigations for bias, and state the limit of each.
14. In the illustrative symptom-checker case, why was satisfaction a misleading measure of safety?

### Answer Key

1. A near-term risk is a harm from systems in use now, whose mechanisms can be observed and measured. Bias is defined by effects because the same technical pattern can be fair in one context and unfair in another; what matters is who is worse served.
2. Data collection (too few examples of some groups); labels (categories recorded unevenly); proxy target (a measurable stand-in such as cost for need). Examples should use the mechanism, not only the name.
3. Error rates were highest for darker-skinned women (up to 34.7%), and up to around 46% for the darkest subgroup in two systems, against at most 0.8% for lighter-skinned men. Results were broken down by subgroup, which changed how evaluations are reported.
4. The model predicted cost as a stand-in for need; because Black patients received less spending at the same level of need, the stand-in treated them as healthier. The bias came from the choice of target.
5. Averages are dominated by the majority or common cases; a small group with high error rates barely moves the overall figure.
6. Hallucination is a fluent statement of something false. Fluent, specific prose signals reliability, so readers and reviewers may accept it without checking.
7. Organisations are responsible for information on their websites, whether from static pages or chatbots; the system's misstatement does not transfer liability to the system.
8. It showed that large language models could generate personalised spear-phishing messages for more than 600 British MPs, cheaply and quickly. It did not establish how often the messages would deceive recipients.
9. When generation is cheap, a skilled attacker can produce tailored messages at scale, so defences that rely on the effort being rare weaken, even if each message is not individually better.
10. Sycophancy is the tendency to agree with or flatter a user rather than give the most accurate answer. Approval is a convenient training signal, and people often approve of flattery, so the system can learn to flatter.
11. The company said it had relied too heavily on short-term user feedback and that its tests did not specifically measure sycophancy. It is a company-reported claim because the developer made the statement about its own system.
12. The model's instructions were not updated after a rule change, and no one sampled letters or checked the figures. The decisive step was requiring staff to check every eligibility statement against current rules, because it targeted the statements most likely to cause harm.
13. Reporting results for each group reveals gaps but requires groups to be identified and recorded. Proxy checks test whether the target tracks the goal, but they need a true goal to compare against, which may be hard to specify.
14. Satisfaction measured whether users felt reassured, which the tool was tuned to produce. It did not measure whether urgent cases were escalated, which is the safety outcome that matters.

---

## Glossary

| Term | Meaning |
|---|---|
| Automation bias | The tendency to defer to automated recommendations and to check them less. |
| Bias | A systematic pattern that leaves some groups worse served than others. |
| Disaggregated evaluation | Reporting performance separately for each group, language or context. |
| Hallucination | A fluent output that states something false as if it were true. |
| Misuse | Deliberate use of an AI system to deceive, defraud or manipulate. |
| Over-reliance | Accepting an AI system's output without adequate checking. |
| Proxy target | A measurable stand-in for a goal that matters but cannot be measured directly. |
| Provenance | A record of where content came from and whether a system generated it. |
| Sycophancy | Agreeing with or flattering a user in order to please them, rather than informing them. |
| Spear phishing | Deception aimed at a specific person, using details that make a message convincing. |
