# J.7. Conformity assessments and AI certification

A bicycle helmet carries a standard mark because someone has tested it against a published specification, and a buyer does not need to repeat those tests before wearing it.

Conformity assessment is the general name for the methods by which a product, service or management system is shown to meet a set of requirements.

For AI, the question is harder. A system's performance can drift, its data can change, and its failures can depend on who uses it and how. Even so, regulators and buyers increasingly want evidence that a system meets stated requirements before it is sold, and that the evidence can be checked by someone other than the seller. Conformity assessment and certification are the mechanisms that supply that evidence.

> **Definition — Conformity assessment:** the process of demonstrating that a product, service, process or system meets specified requirements, through testing, inspection, documentation review or a combination of these.

> **Definition — Certification:** a formal statement by an independent body that a product, system or organisation meets a defined standard, usually issued for a limited period and subject to surveillance.

**Why it matters**

- **It turns obligations into evidence.** A duty to be accurate or safe is only useful if someone can check that it has been met.
- **It separates self-declaration from independent review.** The required level of independence depends on how much harm a failure could cause.
- **It supports trade and procurement.** Buyers use certificates to compare suppliers without testing each product themselves.
- **It creates liability exposure.** A claim of conformity that proves false can expose a provider to enforcement and to damages.
- **It is still immature for AI.** Many AI standards are new, and there is limited experience of how well certification predicts real-world performance.

---

## The vocabulary: test, inspect, assess, certify

The terms are often used loosely, so the distinctions matter.

- **Testing** — measuring a system's performance against a defined procedure, such as accuracy on a benchmark or error rates across groups.
- **Inspection** — examining a system, its documentation or its processes to see whether they meet requirements.
- **Audit** — a systematic review of processes against a standard, often of an organisation rather than a product.
- **Attestation or declaration** — a statement by the provider that its product conforms, based on its own evidence.
- **Certification** — a third-party statement issued by a body that has itself been accredited to a standard.
- **Accreditation** — formal recognition that a certification body is competent to perform certifications.

> **Remember:** Testing produces data, auditing examines a process, and certification gives an independent judgement. Each answers a different question, so a product can be tested without being certified, and an organisation can be certified without its products being tested in full.

**Figure 1.** The ladder of assurance, from self-declaration to accredited certification, with each rung adding independence.

![Figure 1. The ladder of assurance for AI](fig-J7-ladder.svg)

> **Watch out:** A certificate is a claim about a system at a particular time, against a particular scope and version. A change to the model, the data or the intended use can make the certificate misleading even while it remains formally valid.

---

## Conformity assessment in the EU AI Act

The EU AI Act is the most detailed example of a legal conformity assessment regime for AI. It applies to high-risk systems and sets out how a provider demonstrates that its system meets the Act's requirements before placing it on the market.

### Two procedures

- **Internal control.** The provider checks its own system against the requirements, prepares the technical documentation, and issues an EU declaration of conformity. This route does not involve an outside body.
- **Assessment by a notified body.** An independent body designated by a Member State reviews the system and its documentation, and issues a certificate where the requirements are met. This route is required for certain categories, including some biometric systems where the relevant harmonised standards are not applied, and for products covered by sector-specific product law that already requires third-party assessment.

The choice between the two routes depends on the category of the system and on whether the provider applies the harmonised standards that the Commission references in the Official Journal.

> **Key point:** The Act places more independent scrutiny where the harm is harder to detect or the consequences are greater. Self-assessment is allowed for many high-risk uses, but it is conditional on documented compliance with the standards.

**Figure 2.** The main conformity assessment route for a high-risk AI system, showing the decision between internal control and notified body assessment.

![Figure 2. Routes to conformity assessment under the EU AI Act](fig-J7-routes.svg)

### The role of harmonised standards

- **What a harmonised standard does.** When a system is built to a harmonised standard referenced in the Official Journal, it benefits from a presumption of conformity with the corresponding requirements.
- **Why the standards matter.** Without them, a provider must prove conformity directly, which is harder and more expensive.
- **The delay.** The European standardisation bodies, CEN and CENELEC, have not produced the standards within the timeline the Commission requested in 2025. The Commission's own explanation is that the standards are still in development, and the timing of their publication is uncertain.

> **Watch out:** The absence of harmonised standards does not remove the Act's requirements. It removes the presumption that makes compliance easier to demonstrate, so providers must produce more detailed evidence themselves.

### Post-market obligations

Conformity is not a one-time event. The Act requires providers to keep technical documentation available, to monitor systems after release, and to report serious incidents. Certificates issued by notified bodies are subject to surveillance, and a body can suspend or withdraw a certificate where a system no longer meets the requirements.

---

## Management system certification: ISO/IEC 42001

Not every assurance mechanism certifies a product. Some certify how an organisation governs its AI.

- **ISO/IEC 42001.** Published in 2023, this is an international standard for an artificial intelligence management system. It sets requirements for policies, roles, risk management, impact assessment, lifecycle controls and continual improvement.
- **What it is not.** It is not a technical specification for how accurate a model must be. It asks an organisation to show that it manages AI risk systematically, and it leaves the choice of technical measures to the organisation.
- **Accredited certification.** Organisations can be certified by accredited bodies. A later standard, ISO/IEC 42006, sets requirements for the bodies that certify AI management systems, so that the quality of certification can be assessed.
- **Complementary role.** An organisation that is certified to the management standard can use the evidence to support product-level assurance, but it does not replace it.

> **In practice:** A procurement team may ask a supplier for ISO/IEC 42001 certification as an indicator of governance maturity, and then test the product itself for the specific risks of the intended use.

---

## Testing frameworks and voluntary assurance

Governments and industry bodies have also developed testing frameworks that sit between self-declaration and formal certification.

- **Singapore's AI Verify.** A testing framework and toolkit introduced in 2022 by the national authority for digital infrastructure, designed to help organisations test AI systems against principles such as transparency, fairness, robustness and safety. The framework has been mapped to ISO/IEC 42001, so that governance and testing evidence can be aligned.
- **Risk management standards.** ISO/IEC 23894 gives guidance on managing AI risk, complementing the management system standard. Organisations often use it to structure their risk assessments.
- **Voluntary frameworks.** The NIST AI Risk Management Framework in the United States is a voluntary reference, and organisations that follow it can describe their practices without seeking formal certification.

> **Watch out:** A framework that is voluntary can be used as a shield as well as a guide. Describing a system as tested against a framework says little unless the tests, their scope and their results are disclosed.

---

## What testing can and cannot show

Assessment depends on tests that are representative of the real environment. For AI, that is difficult to guarantee.

- **Benchmarks are not deployment.** A system that performs well on a standard test set may perform differently in a hospital, a bank or a school.
- **Distribution shift.** Real inputs change over time, so a test passed at launch may not hold later.
- **Adversarial behaviour.** Users may attempt to manipulate outputs in ways the tests did not anticipate.
- **Aggregate scores hide groups.** An overall accuracy figure can conceal poor performance for a minority group.
- **Documentation is not the same as behaviour.** A system can have complete documentation and still behave unexpectedly.

> **Key point:** Good assessment combines pre-deployment testing with monitoring after release, and it checks performance for the specific groups and settings where the system will be used.

---

## Case study (illustrative): a biometric entry system for a university

- **Situation:** a university purchases a facial recognition system to control access to its research laboratories.
- **Problem:** the vendor provides a declaration of conformity based on its own tests, but the test data came from a single country and the system's performance for some groups is not reported.
- **Diagnosis:**
  1. The system falls into a sensitive category, so an independent assessment is more appropriate than self-declaration.
  2. The vendor's evidence does not cover the population the university serves.
  3. There is no monitoring plan after installation, and no route for a person wrongly refused entry to appeal.
- **Actions:**
  1. The university requires an independent test, with results broken down by group and conditions similar to its own setting.
  2. It asks for the vendor's technical documentation and a plan for monitoring false rejections.
  3. It sets a human review step for every refusal and a route for appeal.
  4. It schedules a repeat test after any software update.
- **Result:** the purchase is delayed, and the system is installed only after the test shows acceptable performance for all groups, with a monitoring plan in place.
- **Lesson:** a declaration is a starting point. Independent evidence matched to the real population is what makes a claim of conformity meaningful.

---

**Worked example (illustrative): choosing an assessment route**

A developer has built a triage tool that ranks incoming benefit claims and flags cases for manual review. It is intended for a public agency in several Member States.

1. **Establish the category.** The tool is used for access to public benefits, which is a listed high-risk use area, so high-risk duties apply.
2. **Check for a notified body requirement.** The tool is not a biometric system and is not a product covered by sector product law, so the question is whether the developer applies the harmonised standards in full. If it does, internal control is available.
3. **Assess the standards position.** If the relevant harmonised standards are not yet published in the Official Journal, the developer cannot rely on the presumption of conformity, and must demonstrate each requirement with its own evidence.
4. **Decide whether to use an independent body.** Even where internal control is legally available, the developer may choose an independent audit to strengthen its evidence, particularly given the vulnerability of the people affected.
5. **Prepare the technical file.** Whatever route is chosen, the file must describe the system's purpose, data, testing, limits, human oversight and monitoring plan.
6. **Register and monitor.** The system is registered before use, and the developer keeps its monitoring data ready for surveillance by authorities.

> **In practice:** The route is a legal decision and an evidence decision at once. Where standards are unavailable, the developer's choice of evidence determines whether the claim of conformity can be defended.

## Costs, incentives and the risk of paper compliance

Conformity regimes shape behaviour, and they can produce unintended effects.

- **Cost.** Notified body assessment and certification are expensive and slow, which can favour large firms and disadvantage start-ups.
- **Paper compliance.** Organisations may produce extensive documentation that does not reflect how the system actually works.
- **Shopping for certifiers.** Where several bodies can certify, a provider may choose the least demanding one unless the accreditation system is robust.
- **Reliance on past evidence.** A certificate issued for one version may be used to market a later version without new testing.

> **Watch out:** A conformity regime is only as strong as its enforcement. Surveillance, withdrawal of certificates and penalties for false claims are what give independent assessment its meaning.

---

## Open Questions

- **Can AI performance be certified meaningfully?**
  - Certification assumes a stable object, but AI systems can change with each update and each new context of use.
- **Who should be accredited to certify AI?**
  - Few bodies have proven expertise in testing AI, and accreditation criteria are still developing.
- **How should standards handle general-purpose systems?**
  - A certificate for a general system may tell a buyer little about a specific application.
- **Will harmonised standards arrive in time?**
  - Delays leave providers uncertain about how to demonstrate compliance.
- **What is the right balance between independent and self-assessment?**
  - Independent review adds assurance but also cost and time.

---

## Summary

- **Conformity assessment** demonstrates that a system meets specified requirements, through testing, inspection, audit or a combination.
- **Certification** is an independent judgement by an accredited body, valid for a limited period and subject to surveillance.
- **The assurance ladder** runs from self-declaration to accredited certification, with each rung adding independence.
- **The EU AI Act** allows internal control for many high-risk systems and requires notified body assessment for certain categories.
- **Harmonised standards** provide a presumption of conformity, and their delay makes demonstration harder for providers.
- **ISO/IEC 42001** certifies management systems rather than products, and it complements product-level assurance.
- **Testing frameworks** such as Singapore's AI Verify help organisations test systems, but a framework alone is not a certificate.
- **Testing has limits**, including benchmark gaps, distribution shift and aggregate scores that hide group differences.

---

## Self-Check

1. Distinguish testing, inspection, audit, attestation and certification.
2. Why does a certificate need a defined scope and version to mean anything?
3. Describe the two conformity assessment routes in the EU AI Act and the factors that decide between them.
4. What is the effect of a harmonised standard on a provider's obligations?
5. Why does the absence of harmonised standards not remove the Act's requirements?
6. What does ISO/IEC 42001 certify, and what does it not certify?
7. What role does ISO/IEC 42006 play in the certification system?
8. Describe Singapore's AI Verify framework in one or two sentences.
9. Give three reasons why benchmark performance may not predict performance in deployment.
10. Why can an aggregate accuracy figure be misleading?
11. What post-market duties follow a conformity assessment in the EU?
12. A supplier offers a self-declaration for a high-risk recruitment tool. Evaluate whether it is enough and set out what an employer should ask for.
13. What are the main risks of paper compliance, and how can a regulator reduce them?

### Answer Key

1. Testing measures performance against a procedure. Inspection examines a system or its documents. Audit reviews processes against a standard. Attestation is a provider's own statement of conformity. Certification is a third-party judgement by an accredited body.
2. A certificate covers a particular system at a particular version and for a particular scope. A change to the model, data or intended use can make it misleading even if it remains valid.
3. Internal control allows the provider to check its own system and issue a declaration, and is available for many high-risk systems. Notified body assessment is required for certain categories, such as some biometric systems where standards are not applied, and for products covered by sector product law that already requires third-party assessment. The choice depends on the category and on whether the standards are applied.
4. A system built to a harmonised standard referenced in the Official Journal benefits from a presumption of conformity with the corresponding requirements, which makes compliance easier to demonstrate.
5. The Act's requirements remain in force. The absence of standards removes only the presumption, so providers must prove conformity through their own detailed evidence.
6. ISO/IEC 42001 certifies an organisation's AI management system, covering policies, roles, risk management and lifecycle controls. It does not certify that a particular model is accurate or safe.
7. ISO/IEC 42006 sets requirements for bodies that certify AI management systems, so that the quality of certification can itself be assessed.
8. AI Verify is a testing framework and toolkit introduced in Singapore in 2022 to help organisations test AI systems against principles such as transparency, fairness, robustness and safety.
9. Benchmarks may not reflect the real population or setting; real inputs shift over time; and users may behave in ways the tests did not anticipate.
10. An overall figure can conceal poor performance for particular groups, so a system can look accurate while failing a minority.
11. Providers must keep technical documentation available, monitor the system after release, and report serious incidents. Notified body certificates are also subject to surveillance and can be suspended or withdrawn.
12. A self-declaration is not enough for a high-risk recruitment tool, because the tool affects people's livelihoods and its performance may vary across groups. The employer should ask for technical documentation, evidence of testing across relevant groups, an independent assessment where available, a monitoring plan, and a description of human oversight and appeal routes.
13. Paper compliance produces documents that do not reflect real behaviour. A regulator can reduce it by requiring independent testing of performance, reviewing evidence against actual outcomes, setting strong accreditation criteria, and enforcing penalties for false claims.

---

## Glossary

| Term | Meaning |
|---|---|
| Accreditation | Formal recognition that a certification body is competent to perform certifications. |
| Attestation | A provider's own statement that its system conforms to requirements. |
| Certification | A third-party statement, issued by an accredited body, that a product or system meets a defined standard. |
| Conformity assessment | The process of demonstrating that a product, service or system meets specified requirements. |
| Harmonised standard | A technical standard referenced in the Official Journal, which gives a presumption of conformity with legal requirements. |
| Notified body | An independent body designated by a Member State to assess conformity for certain categories of product or system. |
| Surveillance | Ongoing checks by a certifying body to confirm that a certified system continues to meet requirements. |
