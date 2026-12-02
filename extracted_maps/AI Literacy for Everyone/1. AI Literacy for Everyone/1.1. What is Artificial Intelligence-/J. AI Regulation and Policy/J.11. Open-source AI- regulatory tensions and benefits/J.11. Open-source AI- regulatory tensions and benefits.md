# J.11. Open-source AI: regulatory tensions and benefits

When a research group publishes a language model's trained weights on the open internet, anyone with sufficient computing power can download it, run it, change it and build products on it.

The same release can help a hospital adapt a diagnostic tool for local languages, let a university audit a model for bias, and, in the wrong hands, give a criminal the means to generate convincing scam messages without any safeguards.

Open-source and open-weight AI therefore sits at the centre of one of the hardest questions in AI policy: whether the public benefits of openness justify the loss of control that comes with it. Regulators who want to hold developers responsible for risk must decide how to treat a model that no single developer can recall, restrict or update once it has been released.

> **Definition — Open-source AI:** an AI system whose components, including code, parameters and documentation, are made available under licences that allow others to use, study, modify and share it. Definitions differ on which components must be released.

> **Definition — Open-weight model:** a model whose trained parameters are publicly downloadable, even where the training data, code or full documentation is not released.

**Why it matters**

- **It drives innovation and competition.** Open releases let smaller firms, researchers and public bodies build on advanced models without the cost of training their own.
- **It supports scrutiny.** Independent researchers can test, audit and reproduce results when the system is open.
- **It creates control problems.** Once released, a model cannot be recalled, and safeguards built into it can be removed.
- **It complicates regulation.** Rules that place duties on a single provider may fit poorly where many parties modify and redistribute a model.
- **It is central to policy choices.** Decisions about open release are now part of debates on national security, competition and public interest research.

Regulators who want to hold developers responsible for risk must decide how to treat a model that no single developer can recall, restrict or update once it has been released.

---

## What "open" means in practice

The word "open" covers a range of practices. Policy debates often go wrong because the parties use the term differently.

- **Fully open.** The code, the trained weights, the training data and the documentation are all released under permissive licences.
- **Open weights.** The trained parameters are released, but the training data or full code may not be.
- **Restricted open.** The model is downloadable, but the licence limits certain uses, such as commercial deployment above a size threshold or use in specified sectors.
- **Closed.** The model is available only through a service or interface, and the developer controls access to its parameters.

> **Watch out:** A model described as "open" may be open-weight only. Its training data may be undisclosed and its licence may restrict use, so a regulatory exemption for open-source systems may not cover it in the same way.

**Figure 1.** A spectrum from closed to fully open AI systems, with the principal regulatory questions raised at each point.

![Figure 1. Spectrum from closed to fully open AI systems](fig-J11-spectrum.svg)

---

## The benefits of openness

Open-source and open-weight releases bring several public benefits.

- **Access.** Organisations with limited resources, including universities, public bodies and small firms, can build on capable models.
- **Scrutiny.** Researchers can inspect models for bias, security flaws and failure modes, and publish their findings without seeking permission.
- **Customisation.** Users can adapt models to their languages, sectors and local needs, which closed services may not support.
- **Resilience.** A community of users can continue to maintain a model if a commercial provider withdraws support.
- **Competition.** Openness can reduce the market power of a few large providers, by letting others offer competing services.
- **Reproducibility.** Scientific claims about model performance can be tested independently when the model is available.

> **Key point:** Openness often delivers public value through the people who can examine and adapt the system, not only through the people who use the finished product.

---

## The risks that openness creates

The same features that bring benefits also create risks that regulators must consider.

- **Irreversibility.** A released model cannot be recalled from every copy, so a flaw discovered later cannot be fixed at source.
- **Removal of safeguards.** Protective filters and refusal behaviour built into a model can sometimes be removed by fine-tuning.
- **Misuse at scale.** Capabilities that would be controlled through a service can be used freely by actors who wish to cause harm, such as producing fraudulent content.
- **Diffuse responsibility.** Many parties may modify and redistribute a model, so it is unclear who should answer for a harmful variant.
- **Security.** Openness may help malicious actors find vulnerabilities more quickly, although the effect of disclosure on security is disputed.

> **Watch out:** The risk of openness is not uniform. A small model with limited capability poses different risks from a frontier model with broad abilities. Policy that treats all open releases alike will misjudge both.

### The national security debate

- **The argument for restriction.** Some officials and researchers argue that the most capable models could be used to lower barriers to dangerous activity, and that controls on release may be justified for the most powerful systems.
- **The argument against restriction.** Others argue that open access supports defence, research and resilience, and that restricting release would concentrate power in a few firms and make it harder to detect risk in the wild.
- **The current position.** The question is contested, and the balance depends on the capability of the model and the evidence about its risks.

---

## How rules treat open releases

Regulators have approached open-source AI in different ways, and the rules are still evolving.

### The European Union

- **General-purpose exemption.** The AI Act provides that providers of general-purpose models released under a free and open-source licence are exempt from some transparency obligations, in particular the technical documentation duties, provided that the model does not present systemic risk.
- **Systemic risk exception.** Open-source models that present systemic risk are not exempt from the full set of general-purpose obligations, including evaluation, risk mitigation and incident reporting.
- **Copyright duties.** Providers of open models may still have to respect copyright and publish a summary of training content, depending on the exemption that applies and on how the duties are read.
- **Code of practice.** The Commission published a voluntary code of practice for general-purpose AI in July 2025, which set out how providers can demonstrate compliance. The code's safety and security chapter applies only to providers of systemic-risk models.

> **Watch out:** The exemptions are narrower than the term "open source" suggests. An open model that crosses the systemic-risk threshold does not escape the most demanding duties, and copyright duties may still apply.

### The United States

- **Policy shift.** Under the 2023 executive order, developers of dual-use foundation models were asked to report on their model weights, which affected open releases. That order was revoked in January 2025.
- **Current policy.** The July 2025 national AI action plan supports open-source and open-weight model development, arguing that openness can strengthen American AI leadership.
- **State law.** California's frontier AI transparency law, effective from January 2026, places duties on developers of very large models, but it does not, in the sources reviewed, exempt or single out open releases in the way the EU does. The application to open-weight models should be checked against the statute.
- **Earlier proposals.** In 2024 a Californian bill that would have imposed safety testing duties on very large models was vetoed by the governor, after debate in which open-source developers opposed it.

### A comparison of approaches

| Attribute | European Union | United States |
|---|---|---|
| Legal basis for openness | Explicit exemption for free and open-source general-purpose models, with a systemic-risk exception | No general federal exemption; policy favours open development through the action plan |
| Treatment of systemic-risk open models | Full general-purpose duties apply | Depends on the applicable statute; state transparency law applies to large developers |
| Copyright and training disclosure | Duties may still apply to open providers | Governed by case law and litigation |
| Main instrument | AI Act and its voluntary code of practice | Executive policy, state statutes and agency guidance |

---

## Who is responsible for an open model?

Open release changes the chain of responsibility. The original developer releases the model, but others may fine-tune it, package it into products, deploy it in sensitive settings or remove its safeguards.

- **Original developer.** Responsible for what it releases, for its documentation and for any warnings or licence terms it sets.
- **Downstream modifier.** Responsible for changes it makes, including changes that remove safeguards, and for the uses it chooses.
- **Deployer.** Responsible for the decisions it makes with the system, whether or not it built the model.
- **User.** Responsible for misuse, subject to the law that governs the act.

> **Key point:** Responsibility for an open model is shared and layered. Rules that assign all duties to a single party may be unworkable, while rules that assign no duties may leave serious gaps.

**Figure 2.** The layers of responsibility for an open model, from the original release to the final use.

![Figure 2. Layers of responsibility for an open model](fig-J11-layers.svg)

---

## Case study (illustrative): a university releases an open model for clinical language

- **Situation:** a university releases an open-weight language model fine-tuned on clinical notes from several hospitals. The model is intended for research on medical documentation.
- **Problem:** a company downloads the model, removes its safety filters, and offers it as a tool that generates clinical letters without review. The university learns of the product only after it is in use.
- **Diagnosis:**
  1. The university is the original releaser and must answer for its documentation and licence terms.
  2. The company is responsible for the modification and the product it offers.
  3. Clinical data protection duties may apply to the training material, regardless of openness.
- **Actions:**
  1. The university reviews its licence, which it changes to prohibit clinical use without validation, and it documents the training data's governance.
  2. It asks the company to withdraw the product and reports the matter to the relevant regulator.
  3. It publishes a note on appropriate use and evaluation results, so that legitimate users can apply the model with proper validation.
- **Result:** the product is withdrawn, and legitimate research use continues under clearer terms.
- **Lesson:** openness works best when licence terms, documentation and evaluation are designed together, and when the releaser keeps lines of communication with users.

---

**Study card — NTIA report on open model weights (United States, 2024)**

- **Setting:** the National Telecommunications and Information Administration was asked to examine the risks and benefits of widely available model weights.
- **Design:** the agency reviewed comments from industry, researchers and civil society and assessed the evidence on marginal risk, that is, how much a released model adds to what is already accessible.
- **Conclusion:** the agency found that the evidence did not then justify restricting openly available weights, and it recommended that the government monitor the evidence and be ready to act if risks changed.
- **Lesson:** a policy can be built around the marginal risk of openness rather than around openness itself, and it can be revisited as evidence accumulates.

**Study card — The 2024 Californian safety bill (vetoed)**

- **Setting:** a bill proposed in California in 2024 would have imposed safety testing and shutdown duties on developers of very large models.
- **What happened:** the bill drew objections from open-source developers and others who argued that its duties would fall on releases they could not control, and it was vetoed by the governor in September 2024.
- **Lesson:** duties tied to the developer's ability to control a model can be hard to apply to models that others can run and modify, and this difficulty shapes later drafting.

**Worked example (illustrative): deciding whether to release model weights**

A research group has trained a model with strong coding capability and wishes to publish its weights.

1. **Assess the marginal capability.** Compare the model with systems already available openly. If the release adds little, the marginal risk is small.
2. **Evaluate specific misuse.** Test the model for the uses of greatest concern, such as generating malicious code or fraudulent content, and record the results.
3. **Test the safeguards.** Check whether refusal behaviour survives fine-tuning on small datasets. If it does not, the release cannot rely on safeguards to limit misuse.
4. **Choose the licence.** Decide which uses the licence should restrict, recognising that enforcement against downstream actors is limited.
5. **Plan for monitoring and withdrawal.** Set out how the group will receive reports of misuse, publish updates, and respond if evidence of serious harm emerges.
6. **Decide and record.** If the release proceeds, publish the evaluation results and the reasons. If it does not, record why and what would change the decision.

> **In practice:** A release decision made this way leaves a record that regulators, users and the group itself can examine later, which matters because openness cannot be reversed once copies exist.

## The economics of open AI

Open models change the economics of the sector in several ways.

- **Lower entry costs.** A capable open model reduces the need for each firm to fund large training runs.
- **Pricing pressure.** Open alternatives can push down the price of closed services.
- **Infrastructure costs.** Running large open models still requires substantial computing resources, so openness does not remove all barriers.
- **Business models.** Companies may earn revenue from hosting, support, customisation or proprietary extensions rather than from the model weights.

---

## Open Questions

- **Where should the threshold for restricting open release lie?**
  - Capability thresholds are imprecise, and the right point depends on evidence that is still developing.
- **Can safeguards survive release?**
  - Research on tamper-resistant safeguards is ongoing, and no method is yet reliable across models.
- **Who should assess open models for risk?**
  - Evaluation may be done by the releaser, by independent researchers, or by public bodies, each with different incentives and access.
- **How should licences be designed?**
  - Licences can restrict uses, but they may not be enforceable against every downstream actor.
- **Will open models keep pace with closed frontier systems?**
  - The gap between the two may widen or narrow, changing the policy balance.

---

## Summary

- **Open-source AI** makes models available for use, study, modification and redistribution, while open-weight releases make parameters downloadable.
- **Openness brings benefits** in access, scrutiny, customisation, resilience, competition and reproducibility.
- **Openness brings risks** in irreversibility, removal of safeguards, misuse at scale, diffuse responsibility and security.
- **The EU exempts many open general-purpose models** from some duties, but not those that present systemic risk, and copyright duties may still apply.
- **The United States favours open development** in its 2025 action plan, and its state transparency law applies to large developers without an open-source carve-out in the sources reviewed.
- **Responsibility is layered**, running from the original releaser to modifiers, deployers and users.
- **The policy debate is unresolved**, and depends on capability, evidence and the design of licences and safeguards.

---

## Self-Check

1. Distinguish open-source AI from open-weight models.
2. Name three benefits of openness for public policy.
3. Why is an open release difficult to correct once it has been made?
4. How can safeguards built into a model be removed after release?
5. What is the national security argument for restricting open release of very capable models?
6. What is the argument against restriction?
7. Describe the EU exemption for open-source general-purpose models and its systemic-risk limit.
8. Why might copyright duties still apply to an open provider in the EU?
9. What is the status of the 2023 US executive order's reporting provision for open weights, and what does the 2025 action plan say about open models?
10. Explain how responsibility is layered across an open model's lifecycle.
11. In the clinical case, identify the release, modification and use decisions and who is responsible for each.
12. Evaluate whether one licence can address both research use and commercial misuse.
13. Why does the economic case for open models depend on the capability and cost of running them?

### Answer Key

1. Open-source AI makes code, parameters and documentation available under licences that permit use, study, modification and sharing, though definitions vary. Open-weight models make only the trained parameters downloadable, while training data or code may remain undisclosed.
2. Openness supports access for under-resourced actors, independent scrutiny and audit, customisation for local needs, resilience if a provider withdraws, competition, and reproducible research.
3. Once a model has been copied, the original releaser cannot recall or change every copy, so flaws discovered later cannot be fixed at source.
4. Protective filters and refusal behaviour can sometimes be removed by fine-tuning the released weights, so safeguards may not survive release.
5. The argument is that the most capable models could lower barriers to dangerous activities, so release of the most powerful systems may need to be controlled.
6. Open access supports defence, research and resilience, and restricting release would concentrate power in a few firms and make risks harder to detect in the wild.
7. The AI Act exempts providers of general-purpose models released under a free and open-source licence from some transparency duties, such as certain technical documentation obligations, unless the model presents systemic risk.
8. The exemption is partial; the copyright policy and training content summary duties may still apply to open providers, depending on how the duties are read and which exemption applies.
9. The reporting provision was part of the 2023 order, which was revoked in January 2025. The July 2025 action plan supports open-source and open-weight model development, arguing that openness can strengthen US leadership.
10. The original releaser is responsible for what it releases and its documentation and licence. A downstream modifier is responsible for its changes and uses. A deployer is responsible for decisions made with the system, and a user for misuse.
11. The university made the release and is responsible for its documentation and licence terms. The company made the modification and the product, and is responsible for removing safeguards and offering the tool. The clinical data protection duties may apply to the training material, and the regulator or hospitals may be responsible for their own use decisions.
12. A single licence can restrict harmful commercial uses and permit research, but enforceability against downstream actors is limited, and licence terms may not stop determined misuse. A licence is therefore one part of a wider approach that includes documentation, evaluation and reporting.
13. Open models lower the cost of building AI, but running large models still requires substantial computing resources, and the value of open weights depends on whether users can run and adapt them affordably. If capability and running costs are high, the advantage of openness is concentrated among well-resourced actors.

---

## Glossary

| Term | Meaning |
|---|---|
| Closed model | A model available only through a service or interface, with the developer controlling access to its parameters. |
| Free and open-source licence | A licence that permits use, study, modification and redistribution of a model or software. |
| Open-weight model | A model whose trained parameters are publicly downloadable. |
| Open-source AI | An AI system whose components are released under licences that allow others to use, study, modify and share it. |
| Systemic risk | A risk of significant impact arising from the high-impact capabilities of a general-purpose model. |
| Tamper-resistant safeguard | A protective feature intended to survive modification of a released model, which research has not yet reliably achieved. |
