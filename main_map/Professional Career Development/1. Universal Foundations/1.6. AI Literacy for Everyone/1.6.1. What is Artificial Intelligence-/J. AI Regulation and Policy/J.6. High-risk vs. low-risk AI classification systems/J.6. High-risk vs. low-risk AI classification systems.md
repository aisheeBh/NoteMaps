# J.6. High-risk vs. low-risk AI classification systems

A résumé-screening tool that shortlists candidates for a graduate scheme and a spam filter that sorts an inbox both use a trained model, yet most observers would treat them very differently.

A law that must govern both has to decide, in advance and in general terms, which uses deserve strict control and which can be left largely alone. That decision is the classification problem.

Every major AI regulation depends on some version of it, because the cost of compliance and the depth of scrutiny must be matched to the potential for harm. Classification is therefore not a technical label. It is a judgement about what a system is for, who it affects, how much it can damage, and how easily that damage can be undone.

> **Definition — Risk classification:** the process of assigning an AI system or use to a category, such as high or low risk, that determines the obligations, evidence and oversight it must meet.

> **Definition — High-risk system:** a system whose use could significantly affect a person's health, safety, rights, livelihood or access to essential services, and which therefore attracts stricter controls.

**Why it matters**

- **It allocates scrutiny.** Regulators have limited capacity, so they focus on the uses where harm is most likely and most serious.
- **It sets the cost of compliance.** A firm needs to know whether its product must undergo external assessment or only meet basic transparency duties.
- **It shapes what gets built.** Developers respond to classification rules by changing purpose, scope and design, sometimes to avoid the high-risk category.
- **It determines accountability.** Classification decides who must document, test, monitor and answer for a system.
- **It is contestable.** Because the decision is a judgement, people affected by a system have an interest in whether it was classified correctly.

---

## What the question is really asking

Risk classification asks two things at once: how bad could an outcome be, and how likely is it that the system produces that outcome in practice. Both questions depend on context. The same model can be low risk when it suggests music playlists and high risk when it ranks patients for treatment.

- **Severity** — the seriousness of the harm if it occurs: physical injury, loss of liberty, financial ruin, discrimination, or a minor inconvenience.
- **Likelihood** — how often the system is wrong or misused in a way that causes harm, which depends on accuracy, data quality and the environment of use.
- **Reach** — how many people are affected and how widely the system is deployed.
- **Reversibility** — whether the harm can be corrected, such as by an appeal, a refund or a retraction, or whether it is permanent.
- **Autonomy** — whether a person reviews the output before it takes effect, or whether the system acts on its own.
- **Vulnerability** — whether the people affected are children, patients, job applicants, welfare recipients or others with limited ability to contest a decision.

> **Key point:** Risk is a property of a use in context. A capable model is not dangerous in itself; a particular use, with a particular population and a particular level of human oversight, may be.

**Figure 1.** Six factors that determine how serious an AI use is, each framed as a question a classifier must answer.

![Figure 1. Six factors for classifying AI risk](fig-J6-factors.svg)

---

## Two traditional approaches

Regulators have used two broad methods to classify AI, and most real frameworks combine them.

### Classification by use

- **Method.** The rule names the uses that count as high risk, such as recruitment, credit, education and policing.
- **Strength.** It is predictable: an organisation can tell whether it is covered by reading the list.
- **Weakness.** It can miss new uses, and it can capture harmless variants of listed uses. A tool that only formats interview schedules may fall within a recruitment category even though it makes no decisions about candidates.

### Classification by impact

- **Method.** The rule asks whether a system could significantly affect health, safety or fundamental rights, and classifies it on that basis.
- **Strength.** It adapts to new uses and focuses on consequences.
- **Weakness.** It leaves more discretion to the organisation and the regulator, which can lead to inconsistent results.

> **Remember:** A list-based rule is predictable but brittle. An impact-based rule is flexible but needs judgement. Good frameworks use a list to set the presumption and an impact test to refine it.

---

## The OECD framework for classifying AI systems

The Organisation for Economic Co-operation and Development (OECD) published a framework in 2022 to help policymakers classify AI systems consistently. It does not impose obligations; it provides a common vocabulary that regulators can use when they compare systems or write rules.

The framework organises a system's characteristics into five dimensions.

- **People and planet** — the users and affected stakeholders, whether people can opt out, what redress is available, and the potential effects on human rights and the environment.
- **Economic context** — the sector, the scale of deployment, the market concentration of the provider, and the economic stakes.
- **Data and input** — the type, source and quality of the data the system uses, including whether it is personal or sensitive.
- **AI model** — the type of model, how it was built, whether it learns after deployment, and how transparent it is.
- **Task and output** — what the system does, such as classification, prediction, content generation or recommendation, and how its outputs are used.

**Figure 2.** The five dimensions of the OECD framework for classifying AI systems, with the questions each dimension raises.

![Figure 2. The five dimensions of the OECD classification framework](fig-J6-oecd-dimensions.svg)

> **Watch out:** A framework that lists dimensions does not by itself say which combination is high risk. Classification still requires a judgement about how the dimensions interact in a specific deployment.

---

## How national rules draw the line

The thresholds differ, but a few patterns recur across the rules that have been adopted or proposed.

- **European Union.** Uses a list of high-risk use areas, plus product-safety routes, with a narrow exemption for listed systems that do not pose a significant risk. The Act's annexes list the use areas, and its product route covers safety components of regulated products.
- **Colorado.** Targets high-risk AI systems used in consequential decisions, including employment, housing, health care, education, insurance and financial and lending services. The definition focuses on whether a system makes or substantially influences a decision with a legal or similarly significant effect.
- **South Korea.** Its AI Basic Act, passed in December 2024 and effective from January 2026, applies specific obligations to high-impact AI systems, defined as systems that may significantly affect human life, physical safety and similar interests. Commentators have said that the definition remains unclear, and that implementing rules are needed.
- **Brazil.** A bill (PL 2338/2023) approved by the Senate in December 2024 adopts a risk-based approach. As of the latest reports, it remained under consideration in the Chamber of Deputies and had not become law.
- **Canada.** A federal proposal, the Artificial Intelligence and Data Act, lapsed when Parliament was prorogued in January 2025 and was not enacted.
- **United Kingdom.** Relies on existing sector regulators to apply principles of safety, transparency, fairness and accountability within their own domains, rather than a single list of high-risk uses.

> **Key point:** The United Kingdom and the United States rely more on sector regulators and existing law to decide what counts as risky. The EU and Korea set explicit categories in statute. Brazil's bill, if enacted, would adopt a risk-based structure of its own.

---

## Thresholds and the problem of drift

A classification made at launch may stop being right later. Three things change over time: the population the system reaches, the use to which it is put, and the performance of the model.

- **Purpose drift.** A tool built to summarise meeting notes is later used to rate employees. Its risk category changes even though the code has not changed.
- **Population drift.** A medical triage model validated on adults is used on children, so its evidence no longer covers its users.
- **Performance drift.** A credit model trained before an economic downturn may misjudge applicants afterwards.

> **Watch out:** An organisation that classifies its product once and never reviews the classification may be out of compliance without knowing it. Classification should be repeated when purpose, population or performance changes materially.

**Figure 3.** How a system's classification can change as its use, population or performance changes over time.

![Figure 3. Classification drift over the life of a system](fig-J6-drift.svg)

---

## Two kinds of error

Classification can go wrong in two directions, and each has costs.

- **False negative (under-classification).** A system that should be high risk is treated as low risk. Harm may reach people who were given less protection than they needed.
- **False positive (over-classification).** A harmless system is treated as high risk. Developers face cost and delay, and useful tools may be withdrawn or never built.

Regulators tend to accept some over-classification in exchange for fewer false negatives in the most serious areas, but a poorly drawn rule can impose heavy costs on low-risk innovation. The balance is a policy choice, and it should be stated openly.

### Case study (illustrative): a hospital's scheduling assistant

- **Situation:** a hospital introduces an AI assistant that schedules outpatient appointments and sends reminders to patients.
- **Problem:** the vendor classifies the product as low risk because it makes no clinical decisions. However, the assistant also flags patients who have missed several appointments as likely to deteriorate, and staff use these flags to prioritise follow-up calls.
- **Diagnosis:**
  1. The primary purpose is administrative, which points to low risk.
  2. The secondary flag influences clinical attention, which is closer to a decision with health consequences.
  3. The patient population includes people with serious conditions, which increases the potential severity.
  4. Staff have no record of the flag's accuracy.
- **Actions:**
  1. The hospital reclassifies the flag as a clinical support feature and asks the vendor for validation evidence.
  2. It requires a clinician to review flagged patients before any clinical action.
  3. It documents the accuracy of the flag, monitors false alerts and missed cases, and reviews the classification every year.
- **Result:** the scheduling function stays simple and low risk, while the flag is governed as a clinical tool.
- **Lesson:** classification must be applied to each function and each use, not only to the product as marketed.

---

## Professional practice: classifying your own system

Organisations that build or buy AI can use a short process to reach a defensible classification.

1. **Describe the intended purpose** in one sentence, including who will use the output and what decision it informs.
2. **Map the affected people** and note whether any are vulnerable.
3. **Score severity and reversibility** of the worst credible harm, not the typical outcome.
4. **Check the list rules** for the jurisdictions where the product will be used.
5. **Test the impact** by asking whether the system could significantly affect a person's rights, health, safety or access to services.
6. **Record the decision**, the evidence behind it, and the review date.

> **In practice:** A documented classification that explains its reasoning is easier to defend than a bare label. Regulators and auditors look first at the reasoning.

---

## Open Questions

- **Can the high-risk concept be defined precisely enough?**
  - Impact-based definitions are flexible, but they can be read too broadly or too narrowly.
- **Who decides when a classification is disputed?**
  - Some regimes leave the decision to the provider, while others allow regulators or courts to reclassify.
- **How should general-purpose systems be classified?**
  - A model that can be used for many purposes may not fit a use-based list at all.
- **Will low-risk categories be allowed to grow?**
  - Pressure to reduce compliance costs may widen the low-risk category over time.
- **How should classification account for the cumulative effect of many low-risk tools?**
  - A person may be affected by many systems at once, each individually low risk.

---

## Summary

- **Classification assigns a system to a category** that determines the obligations and oversight it must meet.
- **Risk depends on context**, combining severity, likelihood, reach, reversibility, autonomy and vulnerability.
- **Two traditional methods exist**: classification by use, which is predictable but brittle, and classification by impact, which is flexible but needs judgement.
- **The OECD framework** organises characteristics into five dimensions to support consistent policy.
- **National rules differ**: the EU and Korea set explicit categories, Colorado targets consequential decisions, and the United Kingdom relies on sector regulators.
- **Classification drifts** as purpose, population and performance change, so it must be reviewed.
- **Errors run in both directions**, and the balance between them is a policy choice.

---

## Self-Check

1. Explain the difference between severity and likelihood, and why both matter in classification.
2. What does reversibility add to a risk assessment that severity alone does not capture?
3. Describe classification by use and classification by impact, and give one advantage and one weakness of each.
4. Name the five dimensions of the OECD classification framework.
5. How does the Colorado approach frame high-risk systems?
6. What is the status of Brazil's AI bill, and what does its risk-based design suggest?
7. Why did Canada's proposed AI law not take effect?
8. Explain purpose drift, population drift and performance drift with one example each.
9. Distinguish a false negative from a false positive in classification and state the cost of each.
10. Why should classification be assessed for each function of a product, not only for the product as marketed?
11. A recruitment chatbot answers candidates' questions and records their availability. Classify it and justify the classification.
12. A regulator proposes a list-based approach, and a developer proposes an impact-based test. Evaluate both and suggest a hybrid.
13. Why might a system that is low risk on its own become high risk when many such systems affect one person?

### Answer Key

1. Severity is how serious a harm would be if it occurred; likelihood is how often the system produces or contributes to that harm in practice. A severe harm that is very unlikely may warrant different treatment from a minor harm that is frequent, so both must be assessed together.
2. Reversibility captures whether a harm can be corrected through appeal, refund or retraction. A permanent harm, such as wrongful imprisonment or irreversible health damage, justifies stronger controls than a harm that can be undone.
3. Classification by use names the high-risk domains, which is predictable but may miss new uses or capture harmless variants. Classification by impact asks whether significant effects are likely, which adapts to new uses but needs judgement and can be applied inconsistently.
4. People and planet; economic context; data and input; AI model; and task and output.
5. Colorado targets high-risk AI systems used in consequential decisions, such as those affecting employment, housing, health care, education, insurance and financial or lending services, where the system makes or substantially influences decisions with a legal or similarly significant effect.
6. The bill was approved by the Senate in December 2024 and was still under consideration in the Chamber of Deputies in the latest reports reviewed, so it had not become law. Its risk-based design would follow the common pattern of scaling duties to the level of risk.
7. The proposal lapsed when Parliament was prorogued in January 2025 and was not enacted before the session ended.
8. Purpose drift: a meeting-notes tool later used to rate employees. Population drift: a triage model validated on adults later used on children. Performance drift: a credit model trained before an economic downturn that misjudges applicants afterwards.
9. A false negative treats a high-risk system as low risk, leaving people with less protection than they need. A false positive treats a harmless system as high risk, imposing cost and delay and possibly stopping useful tools.
10. Different functions of one product can carry different risks. The scheduling function may be low risk, while an added clinical flag may be high risk, so classification must follow the actual use of each function.
11. It is likely low risk on its primary purpose, since it provides information and records availability. However, if it screens or ranks candidates, or influences decisions about them, it moves toward a higher category. The developer should document what it does and does not decide.
12. A list-based approach is predictable but may miss new uses and capture harmless variants. An impact-based test adapts to new uses but depends on judgement. A hybrid uses a list to set a presumption of risk for named uses and allows a documented impact test to refine it in both directions.
13. A person may be affected by several low-risk systems in the same area, such as credit, housing and insurance, which together shape their options. The combined effect can be significant even when each system alone is minor, so cumulative impact may justify a higher classification.

---

## Glossary

| Term | Meaning |
|---|---|
| Classification by impact | Assigning risk based on whether a system could significantly affect health, safety or rights. |
| Classification by use | Assigning risk by naming the domains or uses that count as high risk. |
| False negative | A high-risk system classified as low risk. |
| False positive | A low-risk system classified as high risk. |
| High-impact AI | Systems that may significantly affect human life, physical safety or similar interests, as defined in Korea's 2024 Act. |
| Purpose drift | A change in risk category caused by using a system for a different purpose from the one it was built for. |
| Reversibility | The extent to which a harm can be corrected after it occurs. |
