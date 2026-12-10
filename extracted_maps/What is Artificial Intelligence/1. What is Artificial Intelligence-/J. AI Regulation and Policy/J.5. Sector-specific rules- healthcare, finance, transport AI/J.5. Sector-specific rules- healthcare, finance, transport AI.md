# J.5. Sector-specific rules: healthcare, finance, transport AI

A sepsis alert that fires on a hospital ward, a score that decides whether a family can borrow money, and a shuttle that drives itself along a public road are all AI systems, but each is governed by a different body of rules. Medicines and medical devices are regulated by health authorities, lending by financial regulators and consumer law, and road vehicles by transport and motor vehicle law. General AI rules, such as the EU AI Act's horizontal duties, set common principles.

In practice, however, most of the binding duties that an AI product meets come from the sector it operates in. Sector-specific rules show how established professional and safety disciplines, such as clinical trials, prudential supervision and vehicle type approval, are being extended to systems that learn and change.

> **Definition — Sector-specific regulation:** rules that apply to AI because of the industry it serves, enforced by the regulator responsible for that industry, rather than because of AI as a technology.

> **Definition — Horizontal rules:** rules that apply across all sectors, such as a general AI law or data protection law, which operate alongside sector rules rather than replacing them.

**Why it matters**

- **It decides who must approve a product.** A diagnostic tool may need clearance from a medical device regulator, while a credit model may need supervisory review of its model risk management.
- **It determines the evidence required.** Clinical evidence, statistical validation and road-test records are different kinds of proof, and each sector has its own standards for them.
- **It shapes how change is controlled.** AI systems are updated frequently, so sector rules increasingly address how changes are approved and monitored after release.
- **It identifies the accountable party.** A sector rule often names the person or organisation responsible when something goes wrong.

---

## Why sector rules dominate in practice

Sector regulators have three advantages over a general AI law. They already know their industry, they already have enforcement tools, and they already have procedures for approving products. A medical device regulator knows how to assess a trial, and a banking supervisor knows how to examine a model.

- **Existing competence.** Regulators can apply professional knowledge that a general law cannot supply.
- **Existing procedures.** Products are already approved, inspected and recalled through established channels.
- **Existing liability.** Clinical negligence, professional duty and consumer protection law already attach to decisions made in these sectors.

> **Key point:** An AI product in a regulated sector is rarely governed by AI rules alone. Its developers must satisfy the sector regulator's requirements, and the horizontal AI rules are added on top.

**Figure 1.** The relationship between horizontal AI rules and the sector regulators that govern AI in healthcare, finance and transport.

![Figure 1. Horizontal AI rules and sector regulators](fig-J5-sector-map.svg)

---

## Healthcare: medical devices and clinical evidence

Healthcare is the sector with the most mature regime for AI, because software that informs diagnosis or treatment is often regulated as a medical device.

### The regulatory basis

- **European Union.** Medical devices, including software that is a medical device, are regulated by the Medical Device Regulation (Regulation (EU) 2017/745). Under the AI Act, AI systems that are safety components of such devices fall into the product route for high-risk systems.
- **United States.** The Food and Drug Administration (FDA) reviews AI-enabled medical devices through its established pathways for device clearance and approval. The FDA's public list of AI-enabled devices contained about 1,430 authorisations through December 2025, with roughly three-quarters in radiology according to an analysis of that registry.
- **Clinical evidence.** Developers must show that a device works for its intended population, and that its benefits outweigh its risks. The kind of evidence required depends on the risk of the device.

### The problem of systems that change

Traditional device approval assumes a fixed product. An AI system may be retrained or updated, which could alter its behaviour after approval. The FDA addressed this in a final guidance issued on 4 December 2024 on predetermined change control plans for AI-enabled device software functions.

- **What a plan contains.** The developer describes, in advance, the kinds of modifications it expects to make, the methods it will use to develop and validate them, and the impact assessment it will apply.
- **What the plan allows.** If the manufacturer follows the plan, certain modifications can be made without a new marketing submission for each change.
- **What remains.** Changes outside the plan, or changes that fail the assessment, still require regulatory review.

**Figure 2.** A predetermined change control plan, showing the pre-approved path from the initial authorisation through monitored modifications.

![Figure 2. Predetermined change control plan for an AI-enabled device](fig-J5-pccp.svg)

> **Key point:** A predetermined change control plan turns the regulator's attention from every update to the rules that govern updates. It makes continuous learning compatible with formal approval, but only within the limits the plan sets.

### Study card — Epic Sepsis Model external validation (2021)

- **Setting:** a proprietary model that predicts sepsis in hospitalised patients, used widely in US hospitals.
- **Design:** an independent team tested the model's predictions against the records of patients at a different health system.
- **Findings:** the authors reported that the model performed well below the developer's own figures in their setting, and that it generated many alerts in patients who did not develop sepsis.
- **Conclusion:** a model validated in one place cannot be assumed to work in another, and external validation is essential before reliance.
- **Lesson for regulation:** clinical claims need evidence from the environments where the system will be used.

> **Watch out:** A high accuracy figure from a development dataset is not evidence of clinical benefit. Regulators and hospitals look for external validation, prospective evidence and monitoring after deployment.

---

## Finance: credit, insurance and model risk

Financial regulators have long required firms to manage the risks of statistical models, and many AI systems fall under those rules. In addition, lending and insurance decisions are subject to consumer protection and anti-discrimination law.

### Model risk management

- **Definition.** Model risk is the potential for adverse consequences from decisions based on incorrect or misused model outputs. It arises from errors in design, data or implementation, and from using a model outside its intended purpose.
- **The US guidance.** The Federal Reserve's guidance on model risk management, known as SR 11-7 and issued in 2011 with a parallel OCC bulletin, set expectations for model development, independent validation and governance.
- **Current status.** In April 2026 the federal banking agencies issued updated guidance, SR 26-2 and OCC 2026-13, which supersedes SR 11-7. The update does not set enforceable standards or prescriptive requirements, and it is due to take effect in 2027.

**Figure 3.** The lifecycle of model risk management: development, independent validation, governance and ongoing monitoring.

![Figure 3. Model risk management lifecycle](fig-J5-model-risk.svg)

> **Remember:** The guidance rests on three ideas: sound development, effective independent validation, and strong governance with clear accountability. These apply to AI models as much as to older statistical models.

### Credit decisions in the European Union

- **Consumer credit rules.** Directive (EU) 2023/2225 replaces the earlier consumer credit directive and applies from 20 November 2026. Where a creditworthiness assessment relies on automated processing, the consumer may ask for human involvement.
- **Safeguards.** Consumers can obtain a clear and comprehensible explanation, express their point of view, and request a review of an automated rejection.
- **Transposition.** Member States must transpose the directive into national law, so the detail of the safeguards depends on national implementation.
- **AI Act overlap.** Creditworthiness evaluation and credit scoring of natural persons are high-risk uses under the AI Act's list of use cases, so both sets of rules apply.

### Insurance and pricing

- **Insurance risk assessment.** The AI Act treats AI used for risk assessment and pricing in life and health insurance as high-risk, as set out in its list of use cases.
- **Fairness concerns.** Pricing models may use proxies that correlate with protected characteristics, which raises concerns under anti-discrimination law even where a protected characteristic is not used directly.

> **Watch out:** An AI model may be compliant with model risk guidance, yet still produce unfair credit decisions. Model risk management addresses reliability; fair lending and consumer law address effects on people.

### Case study (illustrative): a lender's automated credit decision

- **Situation:** a consumer lender uses a machine-learning model to decide whether to approve small personal loans.
- **Problem:** rejected applicants complain that they cannot understand the reasons, and an internal audit finds that the model relies on postcodes that correlate strongly with ethnicity.
- **Diagnosis:**
  1. The model is a high-risk credit system and a model subject to model risk governance.
  2. The lender has no independent validation of its fairness.
  3. Consumers have not been told that they may request human review.
- **Actions:**
  1. The lender removes the proxy variables and tests the revised model for disparate outcomes.
  2. It creates a validation team independent of the model developers.
  3. It produces reason codes for each rejection and offers a route to request human review.
  4. It documents governance decisions and sets up monitoring for drift.
- **Result:** approval rates change, and the lender can show its model was validated and reviewed.
- **Lesson:** reliability, transparency and fairness must be tested together, because a model can pass one test and fail another.

---

## Transport: road vehicles and automated driving

Automated driving brings AI into a sector with long-established vehicle safety regimes. The key questions are who is authorised to operate the vehicle, what counts as safe enough, and who answers for failures.

### The United Kingdom

- **Automated Vehicles Act 2024.** The Act provides a framework for deploying self-driving vehicles in Great Britain, implementing recommendations from a joint review by the Law Commissions of England and Wales and Scotland.
- **Authorisation.** An automated vehicle must be authorised before it operates on public roads. Authorisation requires that the vehicle pass a self-driving test, obtain type approval, and meet any other requirements set in secondary legislation.
- **Responsible entity.** Each authorised vehicle has a designated authorised self-driving entity that is responsible for its operation at all times.
- **Scope.** The Act covers Level 3 and Level 4 automated systems, which correspond to conditional and high automation; it does not cover full Level 5 automation.

**Figure 4.** The authorisation path for an automated vehicle in Great Britain, from the self-driving test to operation under a designated entity.

![Figure 4. Authorisation path for an automated vehicle in Great Britain](fig-J5-av-path.svg)

### Germany

- **Phased approach.** Germany amended its road traffic law in 2017 to cover Level 3 systems, in which the driver must take over when requested, and in 2021 to permit Level 4 vehicles to operate in defined areas without a driver.
- **Operating areas.** Level 4 operation is limited to defined operating areas, with detailed rules set by a later regulation.

> **Key point:** Automated vehicle law tends to specify the operating conditions as well as the technology. A system may be authorised for a particular road type, weather range or speed, and that limit is part of the authorisation.

> **Watch out:** Levels of automation are a classification of driver responsibility, not a measure of how intelligent a system is. A higher level does not always mean that the system performs better in every condition.

---

## Comparing the three sectors

The three sectors share some concerns, but they use different tools and different forms of evidence.

| Attribute | Healthcare | Finance | Transport |
|---|---|---|---|
| Primary regulator | Medicines and device regulators | Banking, insurance and consumer regulators | Vehicle and transport authorities |
| Main gate before use | Device clearance or approval, with clinical evidence | Model governance and consumer disclosure | Authorisation and type approval |
| Typical evidence | Clinical validation and trial data | Statistical validation and fairness testing | Road testing and safety cases |
| Change control | Predetermined change control plans | Ongoing model monitoring and revalidation | Operating conditions and updates under authorisation |
| Accountable party | Manufacturer and clinical user | Lender or insurer | Authorised self-driving entity or driver, depending on level |

> **In practice:** A firm building a product for several sectors must map each requirement to the regulator responsible, because the same system may need different evidence for each market.

---

## Gaps and overlaps

Sector rules do not cover every AI use, and sometimes they overlap.

- **Gaps.** A tool used by a hospital for scheduling or for administrative triage may fall outside medical device rules, yet still affect patients.
- **Overlaps.** An AI system in a regulated medical device may be governed by device law and by the AI Act simultaneously.
- **Cross-sector systems.** A platform that provides credit, insurance and health information may face several regulators at once, with no single authority responsible for the whole service.
- **Coordination.** Regulators have begun to cooperate, but the division of responsibility is not always clear to the developer.

> **Watch out:** An AI product labelled as a general administrative tool may be a medical device in practice if its intended purpose includes diagnosis or treatment. The manufacturer's stated purpose matters for classification.

---

## Open Questions

- **Can sector regulators keep pace with frequent updates?**
  - Approval systems were designed for products that change slowly, and AI systems may change every few weeks.
- **Who is responsible in cross-sector services?**
  - Where a single AI product serves several sectors, accountability may be unclear.
- **Will fairness rules keep up with proxy discrimination?**
  - Pricing and credit models can use indirect signals that are hard to police.
- **How should automated vehicles be evaluated for safety?**
  - Road testing cannot cover every situation, so regulators must decide what evidence is enough.
- **Will model risk guidance change the standard for AI?**
  - The 2026 update reduces prescription, which may increase reliance on firms' own judgement.

---

## Summary

- **Sector-specific rules** govern most AI products because regulators already control the relevant industry and its approval procedures.
- **Healthcare** relies on device regulation and clinical evidence, with predetermined change control plans addressing updates.
- **Finance** relies on model risk management and consumer protection, including the EU consumer credit directive that applies from November 2026.
- **Transport** relies on authorisation and operating conditions, with the UK Automated Vehicles Act 2024 and Germany's Level 4 law as examples.
- **The three sectors differ** in their gates, evidence and change control, so products must map requirements to the relevant regulator.
- **Gaps and overlaps** arise where systems cross sectors or where the manufacturer's stated purpose changes the classification.
- **Horizontal AI rules** operate alongside these sector regimes rather than replacing them.

---

## Self-Check

1. Explain why sector regulators often hold more practical power over AI products than a general AI law does.
2. What are the main elements of a predetermined change control plan, and what does it allow a manufacturer to do?
3. Describe the study of the Epic Sepsis Model and state its lesson for regulation.
4. Define model risk and list the three pillars of model risk management.
5. What did the 2026 federal banking guidance change, and what does its status imply for firms?
6. Explain the right to human involvement in the EU consumer credit directive and its safeguards.
7. Why is insurance pricing a concern under anti-discrimination law even without direct use of a protected characteristic?
8. What must a system satisfy before it can be authorised for self-driving operation in Great Britain?
9. Explain the responsibilities of the authorised self-driving entity.
10. Why is the level of automation not a measure of intelligence?
11. A hospital tool triages emergency patients and recommends a treatment priority. Identify the likely sector rules and the evidence the developer should produce.
12. A lender argues that its model passed internal validation and so is compliant. Evaluate that argument.
13. A company offers a product that schedules hospital appointments but also flags patients at risk of deterioration. Discuss how the classification might change.

### Answer Key

1. Sector regulators understand their industries, already have enforcement tools, and already approve products through established procedures. A general AI law sets principles but lacks that day-to-day institutional competence.
2. A plan describes the expected modifications, the methods for developing and validating them, and the impact assessment. Within the plan, certain changes can be made without a new marketing submission for each one. Changes outside the plan still need review.
3. An independent team tested the model on a different health system's records and reported that it performed well below the developer's figures and generated many alerts in patients who did not develop sepsis. The lesson is that a model validated in one setting cannot be assumed to work in another, and external validation is essential.
4. Model risk is the potential for adverse consequences from decisions based on incorrect or misused model outputs. The three pillars are sound development, effective independent validation, and strong governance with clear accountability.
5. It superseded SR 11-7 with SR 26-2 and OCC 2026-13, issued in April 2026, and it does not set enforceable or prescriptive standards. Firms must therefore rely more on their own judgement, supported by documented governance, and should check the 2027 effective date and any state or sector requirements.
6. Where a creditworthiness assessment relies on automated processing, the consumer can ask for human involvement. The safeguards include a clear and comprehensible explanation, the right to express one's point of view, and the right to request a review of an automated rejection.
7. Pricing models can use proxies that correlate with protected characteristics, so an outcome can be discriminatory even when the characteristic is not used. Anti-discrimination law looks at effects as well as inputs.
8. The vehicle must pass the self-driving test, obtain type approval, and meet any other authorisation requirements set in secondary legislation.
9. The designated entity is responsible for the authorised vehicle's operation at all times, so accountability is placed on a named body rather than on an individual driver in the no-user-in-charge mode.
10. The level describes how responsibility for driving is divided between the system and the human, not how capable the system is. A higher level can still perform poorly in conditions outside its design.
11. The tool is likely to be a medical device subject to device rules and, under the AI Act, a high-risk product-route system. The developer should produce clinical validation, external validation at the sites of use, evidence of safety and performance, a plan for monitoring after deployment, and a description of intended purpose.
12. Internal validation is necessary but not sufficient. Model risk guidance addresses reliability and governance, but the lender must also meet fair lending and consumer protection duties, including explanation and review rights. The argument fails if the model produces discriminatory outcomes or lacks reason codes.
13. If the product only schedules appointments, it may fall outside medical device rules. If it flags patients at risk of deterioration, the stated purpose may move it into the device category, with clinical evidence and regulatory clearance required. The manufacturer's intended purpose drives the classification, so the product may need to be separated or governed as a device.

---

## Glossary

| Term | Meaning |
|---|---|
| Authorised self-driving entity | The designated body responsible for an automated vehicle's operation in Great Britain. |
| Model risk | The potential for adverse consequences from decisions based on incorrect or misused model outputs. |
| Predetermined change control plan | A plan approved in advance that describes permitted modifications to an AI-enabled medical device. |
| Sector-specific regulation | Rules that apply to AI because of the industry it serves, enforced by the sector's regulator. |
| Type approval | The approval of a vehicle design as meeting prescribed technical standards before it is sold or used. |
| Horizontal rules | Rules that apply across all sectors, such as a general AI law or data protection law. |
