# J.2. The EU AI Act: structure and key provisions

An organisation that places an AI system on the European Union market may fall under EU law wherever it is based, because the AI Act applies to providers that market systems in the Union and to outputs of such systems used there. The Act is the first comprehensive attempt by a major economy to regulate AI across sectors.

It does not ban a technology. It classifies uses by risk, forbids a short list of practices, sets detailed duties for high-risk systems and transparency duties for many others, and creates a separate regime for general-purpose models. Understanding the Act means understanding how it sorts AI into categories and what each category obliges an organisation to do.

> **Definition — EU AI Act:** Regulation (EU) 2024/1689, a horizontal law that sets harmonised rules for placing AI systems on the EU market, putting them into service and using them, based on the level of risk each use presents.

> **Definition — Risk-based approach:** a regulatory design in which the strictness of obligations depends on the potential harm of a use, so that low-risk uses face few requirements and high-risk uses face many.

**Why it matters**

- **It is binding and extraterritorial.** Providers outside the EU must comply when their systems are offered in the Union, so the Act shapes products worldwide.
- **It defines a vocabulary.** Terms such as provider, deployer, high-risk system and general-purpose AI model now appear in contracts, procurement and audit frameworks well beyond Europe.
- **It sets dated obligations.** Duties came into force in stages, so organisations must know which obligations apply now and which are coming.
- **It creates a template.** Several other jurisdictions have drawn on its risk-tier logic, even where they chose different instruments.

---

## Architecture: how the Act is organised

The Act is a long regulation with more than a hundred articles and thirteen annexes. Its organisation follows a logic that is easier to remember than the individual numbers.

- **General provisions** — the subject matter, the scope, and the definitions of key terms such as AI system, provider, deployer and importer.
- **Prohibited practices** — a list of uses that are banned outright, whatever the safeguards.
- **High-risk systems** — the classification rules, the requirements that high-risk systems must meet, and the obligations on the organisations that build and use them.
- **Transparency obligations** — duties to tell people when they are interacting with an AI system, and to label certain synthetic content.
- **General-purpose AI models** — obligations for providers of models that can perform a wide range of tasks, with additional duties for models that pose systemic risk.
- **Support for innovation** — provisions for regulatory sandboxes and measures aimed at smaller firms.
- **Governance and enforcement** — national competent authorities, an EU-level AI Office, penalties, and procedures for market surveillance.

> **Key point:** The Act is organised around the risk of a use, not the technique used to build it. A simple rule-based system used for credit decisions can be high-risk, while a sophisticated model used to suggest film titles may not be regulated at all beyond general law.

### The four risk tiers

- **Unacceptable risk** — practices that the Act prohibits.
- **High risk** — systems that may be placed on the market only if they meet detailed requirements and undergo conformity assessment.
- **Limited risk** — systems subject mainly to transparency duties, such as chatbots and synthetic media.
- **Minimal risk** — the large majority of AI uses, which face no specific obligations beyond existing law.

> **Remember:** Four tiers, one question: how much harm can this use cause to health, safety or fundamental rights? Prohibited practices are removed from the market; high-risk systems are controlled; limited-risk systems are disclosed; minimal-risk systems are left largely free.

**Figure 1.** The four risk tiers of the EU AI Act, from prohibited uses at the top to minimal-risk uses at the base.

![Figure 1. The four risk tiers of the EU AI Act](fig-J2-risk-tiers.svg)

---

## Dates: when the obligations arrive

The Act did not take effect all at once. Its obligations arrive in stages, and the timetable was changed by later legislation.

- **1 August 2024** — the Act enters into force.
- **2 February 2025** — the prohibitions apply, and the duty on organisations to ensure a sufficient level of AI literacy among staff takes effect.
- **2 August 2025** — obligations for general-purpose AI model providers apply, and the governance and penalty framework comes into effect.
- **2 August 2026** — the date the original text set for most remaining obligations, including the bulk of the high-risk rules.
- **July 2026** — a simplification package, the Digital Omnibus on AI, is adopted and published in the Official Journal. It postpones the high-risk obligations to 2 December 2027 for stand-alone systems listed in Annex III and to 2 August 2028 for systems embedded in regulated products listed in Annex I.

> **Watch out:** Dates in commentary written before 2026 may be out of date. Any compliance plan should be checked against the consolidated text and the amending act in force at the time.

**Figure 2.** Application dates of the EU AI Act, including the deferral of high-risk obligations.

![Figure 2. Application dates of the EU AI Act](fig-J2-timeline.svg)

---

## Prohibited practices

The prohibitions are the most restrictive part of the Act. They apply to a use regardless of how carefully it is implemented, because the legislature judged the harm to be unacceptable in principle.

- **Manipulation and deception.** AI systems that use subliminal, purposefully manipulative or deceptive techniques to materially distort behaviour and cause significant harm.
  - *e.g.* a system that exploits a person's age or disability to push a financially harmful decision.
- **Exploitation of vulnerabilities.** Systems that exploit vulnerabilities linked to age, disability or socio-economic circumstances.
- **Social scoring.** Systems that evaluate or classify people over time based on social behaviour or personal traits, where the result leads to unjustified or disproportionate treatment.
- **Predicting criminal offences from profiling alone.** Systems that assess the risk of a person committing a criminal offence based solely on profiling or personality traits.
- **Untargeted scraping for facial recognition.** Building or expanding facial recognition databases by scraping images from the internet or CCTV without targeting.
- **Emotion recognition at work and in education.** Inferring emotions of people in workplaces and educational institutions, except for medical or safety reasons.
- **Biometric categorisation of sensitive attributes.** Systems that infer race, political opinions, trade union membership, religion or sexual orientation from biometric data, with limited exceptions.
- **Real-time remote biometric identification in public spaces for law enforcement.** Restricted to narrow exceptions, such as searches for specific victims, prevention of imminent threats and investigation of serious crimes, subject to authorisation.

> **Mnemonic — FIVE TESTS:** Ask five questions of any system. Does it manipulate or exploit? Does it score people socially? Does it predict crime from profiles? Does it scrape faces or read emotions at work? Does it infer sensitive traits from biometrics? A yes to any of these sends the system to the prohibited tier.

> **Watch out:** The prohibitions are narrowly drafted. A system that merely assists with a decision is not automatically prohibited; the question is whether the specific practice falls within one of the listed categories.

---

## High-risk systems: classification

A system is high-risk in two main situations.

- **Product route (Annex I).** The AI system is a safety component of a product, or is itself a product, covered by existing EU product safety legislation that requires third-party conformity assessment. Medical devices and machinery are examples.
- **Use-case route (Annex III).** The system is used in one of eight areas listed in Annex III:
  1. biometrics, where identification, categorisation or emotion recognition is permitted;
  2. critical infrastructure, such as the management of road traffic, water, gas or electricity supply;
  3. education and vocational training, such as admissions, assessment and monitoring of students;
  4. employment, workers management and access to self-employment, such as recruitment and promotion decisions;
  5. access to essential private and public services and benefits, such as credit scoring and eligibility for public assistance;
  6. law enforcement, such as risk assessment of individuals and evidence evaluation;
  7. migration, asylum and border control;
  8. administration of justice and democratic processes.

**Figure 3.** Decision path for classifying an AI system under the EU AI Act.

![Figure 3. Decision path for classifying an AI system under the EU AI Act](fig-J2-classification.svg)

> **Key point:** The Annex III list is not fixed. The Act requires the Commission to review it, so the list of high-risk uses may change over time.

### The exemption for systems that do not pose significant risk

- **Narrow derogation.** A system listed in Annex III may be treated as not high-risk if it does not pose a significant risk of harm to health, safety or fundamental rights.
- **Profiling is excluded from the exemption.** A system that performs profiling of natural persons is always high-risk.
- **Documentation duty.** A provider that relies on the exemption must document its assessment and register the system.

> **Watch out:** Human involvement in a decision does not, by itself, remove a system from the high-risk category. The Act looks at the function of the system and the decision it informs, not only whether a person clicks "accept".

---

## Obligations for high-risk systems

The obligations for high-risk systems form the longest part of the Act. They are best understood as a lifecycle, from design to post-market monitoring.

**Figure 4.** The main obligations on a provider of a high-risk AI system, arranged as a lifecycle from risk management to post-market monitoring.

![Figure 4. Obligations for providers of high-risk systems](fig-J2-lifecycle.svg)

- **Risk management system.** A continuous process to identify, estimate and mitigate risks throughout the system's life, including foreseeable misuse.
- **Data and data governance.** Training, validation and testing datasets must be relevant, sufficiently representative and, as far as possible, free of errors, with attention to bias.
- **Technical documentation.** A file that allows authorities to assess compliance, describing the system's purpose, design, data, performance and limitations.
- **Record-keeping.** Automatic logging of events, so that the system's operation can be traced.
- **Transparency to deployers.** Instructions for use that explain capabilities, limitations and the level of accuracy to expect.
- **Human oversight.** Design features that allow people to understand, monitor, override or stop the system.
- **Accuracy, robustness and cybersecurity.** Performance levels appropriate to the purpose, with resistance to errors, faults and attacks.
- **Conformity assessment.** A procedure, either internal or by a notified body depending on the category, before the system is placed on the market.
- **Registration.** High-risk systems are entered in an EU database before they are used.
- **Post-market monitoring.** Systematic collection and analysis of performance data after release, with duties to report serious incidents.

> **Remember:** Providers build and document; deployers use and oversee. Most duties sit with the provider, but a deployer who uses a system for a purpose the provider did not intend may take on provider duties.

### Roles across the value chain

The Act distinguishes the actors who make a system, sell it, import it and use it.

| Role | Who it is | Main duties |
|---|---|---|
| Provider | Develops a system or has it developed and places it on the market under its name | Conformity assessment, technical documentation, registration, post-market monitoring |
| Deployer | Uses an AI system under its own authority | Use according to instructions, human oversight, monitoring, informing affected people in some cases |
| Importer | Places on the EU market a system from a third-country provider | Verify conformity, keep documentation, cooperate with authorities |
| Distributor | Makes a system available on the market without being the provider or importer | Verify CE marking and documentation before making available |

> **Watch out:** An organisation that substantially modifies a high-risk system, or puts its own name on a system built by someone else, may become a provider and inherit provider duties.

---

## Transparency obligations

Transparency duties apply to systems that do not necessarily carry high risk, but where people could be misled about what they are interacting with.

- **Interaction disclosure.** Systems designed to interact directly with people must inform them that they are interacting with AI, unless this is obvious from the circumstances.
- **Synthetic content marking.** Providers of systems that generate synthetic audio, image, video or text must mark their outputs in a machine-readable way, so that they can be identified as artificially generated.
- **Deepfake disclosure.** Deployers of systems that generate or manipulate images, audio or video constituting a deepfake must disclose that the content has been artificially generated or manipulated.
- **Emotion recognition and biometric categorisation.** Deployers must inform people exposed to these systems.

> **Example:** A customer-service chatbot must tell the customer that it is a machine. A marketing agency that publishes a generated video of a real person speaking must disclose that the video is artificially generated.

> **Watch out:** Transparency does not make a harmful use acceptable. A disclosed manipulative system can still be prohibited, and a labelled deepfake can still be unlawful under other laws, such as defamation or fraud.

---

## General-purpose AI models

The Act treats general-purpose AI models separately from applications built on them. A general-purpose model can power many uses, so responsibility is placed on its developers as well as on the organisations that build products.

- **Baseline duties for all general-purpose model providers.** Technical documentation for authorities and downstream providers, a policy to respect copyright and the text and data mining opt-outs, and a public summary of the content used for training.
- **Systemic risk models.** Models with high-impact capabilities are presumed to exist when the cumulative compute used in training exceeds 10 to the power of 25 floating-point operations. The Commission may designate models on other criteria, such as evaluations, number of users or scale.
- **Additional duties for systemic-risk models.** Model evaluations, adversarial testing, assessment and mitigation of systemic risks, serious-incident reporting, and cybersecurity protection.
- **Open-source exceptions.** Certain obligations are relaxed for models released under free and open-source licences, but not for models that present systemic risk.

> **Key point:** The compute threshold is a presumption, not a complete test. The Commission has said the threshold is under review, and designation can rely on other criteria.

> **Watch out:** Developers sometimes argue that the threshold is arbitrary. Its purpose is to provide a clear starting point for classification, not a claim about which model is dangerous.

---

## Penalties and enforcement

The Act sets fines in tiers according to the seriousness of the breach.

- **Prohibited practices.** Fines of up to 35 million euros or 7 per cent of total worldwide annual turnover, whichever is higher.
- **Other obligations, including high-risk duties.** Fines of up to 15 million euros or 3 per cent of worldwide annual turnover, whichever is higher.
- **Incorrect or misleading information to authorities.** A lower tier applies.
- **Proportionality.** Smaller enterprises face lower caps, and the Act directs authorities to take into account the size and interests of the operator.

> **Remember:** The enforcement structure has three layers: national market surveillance authorities for most systems, the EU AI Office for general-purpose models, and notified bodies for conformity assessment of certain high-risk products.

### Case study (illustrative): a recruitment platform's compliance review

- **Situation:** a software company sells an automated screening tool that ranks job applicants for employers across several EU member states.
- **Problem:** the tool falls under Annex III because it is used for recruitment, and it profiles applicants, so the exemption for low-risk systems does not apply.
- **Diagnosis:**
  1. The product is high-risk under the employment area of Annex III.
  2. The provider must build a risk management system, document its training data, and show that the ranking does not disadvantage protected groups.
  3. Deployers who are employers must keep human oversight and inform applicants.
- **Actions:**
  1. The company reviews its training data for representativeness and tests ranking outcomes by group.
  2. It adds a human review step before any rejection and designs an explanation of the main factors in each ranking.
  3. It prepares technical documentation, carries out conformity assessment, and registers the system before offering it in the EU.
  4. It sets up post-market monitoring to detect performance drift.
- **Result:** the product is delivered later than planned, but the company can show evidence of testing and oversight to customers and authorities.
- **Lesson:** the Act turns general principles such as fairness into a documented lifecycle that a provider must be able to demonstrate.

---

## Relationship with other law

The AI Act does not replace existing law. It sits alongside it, and organisations must comply with several regimes at once.

- **Product safety law.** Medical devices, machinery and toys have their own safety frameworks, which the Act integrates for high-risk AI safety components.
- **Data protection law.** The General Data Protection Regulation continues to apply to personal data used in AI, and the Act does not relax its requirements.
- **Non-discrimination and consumer law.** Existing rules on discrimination, unfair terms and consumer protection continue to apply to AI-driven decisions.
- **Liability law.** The Act does not itself create a right to compensation; national and EU liability rules determine that question.

> **Watch out:** An AI system can be compliant with the AI Act and still breach data protection or discrimination law. Compliance with one regime is not evidence of compliance with the others.

---

## Open Questions

- **Will the simplification changes reduce protection?**
  - Critics argue that deferrals and exemptions weaken the regime; supporters argue that clearer and later obligations reduce uncertainty and cost.
- **Can the classification rules keep pace with new uses?**
  - Annex III must be reviewed, but the speed of new applications may exceed the speed of formal amendment.
- **How will harmonised standards be written?**
  - Much of the detailed compliance burden depends on technical standards, which are still being drafted by standards bodies.
- **Will the systemic-risk threshold remain meaningful?**
  - Compute may become a weak proxy for capability as training methods change.
- **How effective will enforcement be across 27 member states?**
  - Uneven national capacity may lead to differences in how the Act is applied in practice.

---

## Summary

- **The EU AI Act is a risk-based, horizontal regulation** that applies to providers and deployers in and outside the EU whose systems reach the EU market or its users.
- **Four tiers** separate unacceptable, high-risk, limited-risk and minimal-risk uses.
- **Prohibited practices** include manipulative systems, social scoring, untargeted facial scraping and certain uses of biometric identification.
- **High-risk systems** are classified by product route (Annex I) or use-case route (Annex III, eight areas), with an exemption that does not apply to profiling.
- **High-risk duties** form a lifecycle from risk management to post-market monitoring, with the heaviest obligations on providers.
- **Transparency duties** require disclosure of AI interaction and labelling of synthetic content.
- **General-purpose models** face baseline duties, with extra obligations for systemic-risk models presumed by a training-compute threshold.
- **Dates have moved**: the high-risk obligations are deferred to December 2027 and August 2028 under the 2026 amendment.

---

## Self-Check

1. Describe the purpose of the risk-based approach and explain why it suits a horizontal law.
2. Name the four risk tiers and give one example of a use in each.
3. Which uses are prohibited outright, and what do the prohibitions have in common?
4. Explain the two routes by which a system can be classified as high-risk.
5. List the eight areas of Annex III and choose two that would most affect ordinary people's daily lives.
6. Why does the profiling exception matter for the exemption from high-risk status?
7. Set out the main obligations on a provider of a high-risk system as a lifecycle.
8. Distinguish a provider from a deployer, and explain when a deployer may take on provider duties.
9. What transparency duties apply to a customer-service chatbot and to a generator of synthetic video?
10. Explain the systemic-risk presumption for general-purpose models and why it is described as a presumption.
11. A start-up trains a general-purpose model and places it on the EU market. What obligations apply to it?
12. An employer uses an AI tool to shortlist candidates. Identify the classification, the obligations on the provider and on the employer, and the remaining risks.
13. Why are compliance with the AI Act and compliance with data protection law separate questions?

### Answer Key

1. A risk-based approach makes the strictness of duties depend on potential harm, so low-risk uses are not over-burdened and high-risk uses face detailed controls. It suits a horizontal law because one statute can cover many sectors without a separate design for each.
2. Unacceptable: social scoring by public bodies. High-risk: an AI system used to assess eligibility for credit. Limited risk: a chatbot that talks to customers. Minimal risk: a spam filter for a personal email account.
3. The prohibited practices include manipulative techniques causing significant harm, exploitation of vulnerabilities, social scoring, predicting crime from profiling alone, untargeted facial scraping, emotion recognition in workplaces and schools (with exceptions), biometric inference of sensitive traits, and restricted real-time biometric identification by law enforcement. They share the feature that the harm is judged unacceptable in principle, so safeguards do not make them lawful.
4. A system is high-risk through the product route if it is a safety component of, or is, a product covered by listed EU product legislation that requires third-party conformity assessment. It is high-risk through the use-case route if it is used in one of the Annex III areas for a listed purpose.
5. Biometrics, critical infrastructure, education and vocational training, employment and workers management, essential private and public services, law enforcement, migration and border control, and administration of justice and democratic processes. Access to credit and public benefits, and recruitment, are the most directly felt in daily life.
6. The exemption for low-risk Annex III systems is unavailable where the system profiles natural persons. Profiling is treated as inherently high-risk because it draws inferences about individuals at scale.
7. Risk management, data governance, technical documentation, record-keeping, transparency to deployers, human oversight, accuracy and cybersecurity, conformity assessment, registration in the EU database, and post-market monitoring with incident reporting.
8. A provider develops a system or has it developed and places it on the market under its name. A deployer uses it under its own authority. A deployer may take on provider duties if it substantially modifies the system, changes its intended purpose so it becomes high-risk, or places its own name on it.
9. The chatbot must disclose that it is an AI system unless this is obvious. The provider of a synthetic video generator must mark outputs in a machine-readable way, and a deployer who publishes a deepfake must disclose that it is artificially generated or manipulated.
10. A model with high-impact capabilities is presumed where cumulative training compute exceeds 10 to the power of 25 floating-point operations. It is a presumption because the Commission may designate models on other criteria, and because meeting the threshold does not by itself settle the definition of systemic risk.
11. It must maintain technical documentation for authorities and downstream providers, respect copyright and opt-out rules, and publish a summary of the training content. If the model crosses the systemic-risk threshold or is designated, it must also carry out evaluations, adversarial testing, risk mitigation, incident reporting and cybersecurity protection.
12. The tool is high-risk under the employment area of Annex III, and it profiles applicants, so the exemption is unavailable. The provider must run a risk management system, test training data and outcomes for group disparities, prepare documentation, carry out conformity assessment and register the system. The employer must use it as instructed, keep human oversight and inform applicants. Remaining risks include disparate impact not captured by testing, unexplained rankings and overreliance by reviewers.
13. The AI Act sets conditions for placing AI systems on the market and for their oversight. Data protection law governs personal data processing, with its own lawful bases, rights and safeguards. A system can comply with one and breach the other, so organisations must satisfy both.

---

## Glossary

| Term | Meaning |
|---|---|
| Annex I | The part of the Act covering AI systems that are safety components of products under existing EU product legislation. |
| Annex III | The list of eight use-case areas that are high-risk unless the exemption applies. |
| Conformity assessment | The procedure that checks a high-risk system meets the Act's requirements before it is placed on the market. |
| Deployer | An organisation that uses an AI system under its own authority. |
| General-purpose AI model | A model capable of performing a wide range of tasks and integrated into many downstream systems. |
| High-risk system | An AI system subject to detailed requirements because of its use or its product function. |
| Provider | An organisation that develops an AI system or general-purpose model and places it on the market under its name. |
| Systemic risk | A risk of significant impact arising from high-impact capabilities in a general-purpose model. |
