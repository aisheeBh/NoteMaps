# J.9. Liability for AI-caused harm

In 2024 a British Columbia tribunal considered a passenger who had booked a flight after an airline's website chatbot told him that he could claim a bereavement discount retroactively. The policy the chatbot described did not exist. The airline argued that the chatbot was a separate legal entity responsible for its own answers.

The tribunal rejected that argument and held the airline to what its own system had told the customer. A few years earlier the same question would have seemed hypothetical. Now it is routine: when an AI system gives wrong advice, rejects an applicant, misdiagnoses a patient or causes a crash, someone has to answer for the harm. Liability law asks who that someone is, what they must have done wrong, and how a person harmed by a complex system can prove what went wrong.

> **Definition — Liability:** the legal responsibility of a person or organisation to compensate or otherwise answer for harm that it caused or is treated as having caused.

> **Definition — Causation:** the link between an act or defect and the harm suffered, which a claimant must usually establish before liability arises.

**Why it matters**

- **It decides who pays.** Liability rules determine whether the cost of an AI failure falls on the developer, the deployer, the user or the injured person.
- **It shapes design.** Where a developer is liable for defects, it has an incentive to test, document and monitor its product.
- **It tests the limits of existing law.** Many liability doctrines were written for human conduct and physical products, not for systems that learn and change.
- **It affects trust.** People who cannot obtain redress for harm have little reason to rely on AI decisions that affect them.
- **It interacts with regulation.** A regulatory breach may support a liability claim, and compliance may or may not protect against one.

---

## Four routes to liability

A person harmed by an AI system can usually look to one or more of four legal routes.

- **Negligence (fault).** The claimant must show that the defendant owed a duty of care, breached it by failing to take reasonable care, and caused harm that was reasonably foreseeable.
- **Product liability.** A producer may be liable for damage caused by a defective product, sometimes without proof of fault. The question becomes whether the product was defective when it left the producer's control.
- **Contract.** A customer may recover loss if the supplier breached promises about performance, accuracy or fitness for purpose.
- **Regulatory or statutory liability.** A statute may impose a duty and provide a remedy, or a regulator may impose penalties, though a penalty is not always compensation for the individual harmed.

> **Key point:** Most AI cases will involve more than one route. The claimant chooses the route that gives the best chance of proving the claim, and the defendant contests each element.

**Figure 1.** The four routes to liability for AI-caused harm, with the element each route must establish.

![Figure 1. Four routes to liability for AI-caused harm](fig-J9-routes.svg)

---

## Who could be liable?

An AI system passes through many hands before it harms someone. The developer may have trained the model, a vendor may have packaged it, an organisation may have deployed it in a process, and a professional may have relied on its output.

- **Developer or model provider.** Responsible for design, training data, testing and the warnings it gives.
- **Product vendor or integrator.** Responsible for how the model was configured, what was added to it and how it was presented to users.
- **Deployer.** The organisation that uses the system in a decision, and that chooses how much to rely on it.
- **Professional user.** A doctor, lawyer or engineer who relies on the output and owes a duty of professional care.
- **Data supplier.** Responsible in some circumstances for the accuracy or lawfulness of the data it provided.

> **Watch out:** The "many hands" problem is real, but it does not mean that no one is liable. Courts and legislators try to place responsibility on the party best placed to prevent the harm, such as the party that controls the system or sets its purpose.

**Figure 2.** The chain of parties that can contribute to an AI-caused harm, and the point at which each could be held responsible.

![Figure 2. Chain of parties in AI-caused harm](fig-J9-chain.svg)

---

## The European Union: a changing picture

The EU has moved in two directions in the past few years, and the current position needs careful description.

### The AI Liability Directive was withdrawn

- **The proposal.** In 2022 the European Commission proposed an AI Liability Directive to make it easier for claimants to prove fault in AI cases, through rules on disclosure of evidence and presumptions of causation.
- **The withdrawal.** The Commission listed the proposal for withdrawal in its 2025 work programme, citing a lack of agreement on the text, and confirmed the formal withdrawal in July 2025. The Commission described the decision as part of its simplification agenda.
- **Effect.** There is no separate EU rule on AI fault-based liability. Claimants rely on national fault-based law, which varies between Member States.

### The revised Product Liability Directive

- **Scope.** Directive (EU) 2024/2853 revises the product liability regime. It treats software, including AI systems, as a product, and covers damage caused by defects in AI-enabled products, including defects arising from updates.
- **Strict liability.** Producers are liable for defective products without proof of fault, subject to the defences in the directive.
- **Evidence.** Courts may require disclosure of relevant evidence, and in some circumstances may presume a defect or causation where the claimant faces excessive difficulty in proving them.
- **Timing.** The directive applies to products placed on the market after 9 December 2026, the date by which Member States must transpose it.

> **Key point:** In the EU, the main route for AI-caused physical or property harm is now the revised product liability regime. Fault-based claims for AI-caused harm depend on national law, because the proposed AI-specific directive was withdrawn.

---

## The United States: common law and case by case

The United States has no comprehensive federal AI liability statute. Liability is decided mainly through common law doctrines, state law, and the courts' application of product liability and negligence to new facts.

### The Air Canada case (a Canadian tribunal, 2024)

- **Facts.** A customer asked a chatbot on an airline's website about bereavement fares and received an answer that the airline's policy did not support. He relied on it and booked a flight.
- **Argument.** The airline argued that it could not be held responsible for what the chatbot said, because the chatbot was a separate entity responsible for its own answers.
- **Decision.** The tribunal held the airline liable for the misinformation, treating the chatbot's statements as the airline's own representations on its website.
- **Lesson.** An organisation that publishes an AI system to customers is generally responsible for the statements it makes through that system.

### The Tesla Autopilot case (United States, 2025)

- **Facts.** A federal jury in Miami considered a fatal 2019 crash involving a vehicle operating with Autopilot. The jury found the manufacturer partly responsible, assigning it about a third of the fault.
- **Damages.** The total awarded against the manufacturer was reported at about 243 million dollars, including punitive damages. The post-trial rulings were upheld by the district court, and the manufacturer has said it will appeal.
- **Lesson.** Driver-assistance systems can create liability for the manufacturer where marketing, warnings and design affect how the system is used, even where a human driver is also at fault.

> **Watch out:** Both cases are decisions of particular courts on particular facts. They illustrate how liability can arise, but they do not set a general rule for all AI systems. The appeal in the Tesla case in particular remains open.

**Study card — Air Canada chatbot (2024)**

- **Setting:** a customer-facing chatbot on an airline website.
- **What happened:** the chatbot gave an incorrect description of a bereavement discount policy, which the customer relied on.
- **Result:** the airline was held liable for the statement and ordered to pay compensation.
- **Lesson:** a company cannot disclaim responsibility for representations made by its own AI system to customers.

---

## Proving causation with complex systems

The hardest question in many AI cases is causation. A claimant must usually show that the defendant's act or the system's defect caused the harm, rather than some other factor.

- **Opacity.** The internal reasoning of a model may be difficult to explain, so the claimant may not know why a decision was made.
- **Multiple causes.** A harm may arise from the data, the design, the deployment and the human decision that acted on the output.
- **Counterfactuals.** The claimant must often show what would have happened without the defect, which is difficult for a system that would otherwise not have been used.
- **Access to evidence.** Logs, test results and design documents are usually held by the defendant.

These difficulties explain why some legislators have proposed or adopted disclosure duties and presumptions. They also explain why logging and record-keeping are central to the AI Act's obligations and to good practice in every sector.

**Figure 3.** The main points at which causation can break down in an AI-caused harm, and the evidence that would help the claimant.

![Figure 3. Points where causation breaks down in AI-caused harm](fig-J9-causation.svg)

---

## Fault-based and strict liability compared

Two broad philosophies compete in AI liability, and most systems combine them.

| Attribute | Fault-based liability | Strict product liability |
|---|---|---|
| What the claimant must prove | Breach of a duty of care, plus harm and causation | A defect, the damage, and causation |
| Role of the defendant's conduct | Central: was reasonable care taken | Limited: whether the product was defective matters |
| Burden on the claimant | Usually high, especially for opaque systems | Lower where defect and causation can be presumed |
| Typical fit | Professional advice, deployment decisions, negligent supervision | Defective products, software updates, embedded systems |
| Main risk | Claimants cannot prove the standard was breached | Producers may be liable for defects they could not foresee |

> **In practice:** Professional users of AI, such as doctors and lawyers, are usually judged by fault-based standards, so they must show that their reliance on the system was reasonable. Producers of AI products face more exposure under strict regimes.

---

## Case study (illustrative): an AI triage error in a clinic

- **Situation:** a private clinic uses an AI tool that reads symptom questionnaires and ranks patients for urgent review. The tool wrongly ranks a patient with chest pain as low urgency, and the patient suffers a serious cardiac event after a delay.
- **Problem:** the patient wants compensation from the clinic, the tool's developer and the clinician who accepted the ranking.
- **Diagnosis:**
  1. The clinic deployed the tool, chose how it fits into the triage process, and is responsible for the care it provides.
  2. The developer may be liable if the tool was defective, for example if it was designed without testing for chest pain presentations.
  3. The clinician may be liable if they relied on the ranking without the checks a competent clinician would make.
  4. Causation is contested: the patient argues that an earlier review would have prevented harm; the clinic argues that the event would have occurred anyway.
- **Actions:**
  1. The clinic reviews its logs to show what the tool recorded and what the clinician did.
  2. It obtains the developer's testing evidence for the presentation.
  3. It discloses the triage process to the patient and offers a route for complaint.
  4. It tightens its procedure so that high-risk symptoms always receive clinician review, regardless of ranking.
- **Result:** the claim is settled after the logs and testing evidence are reviewed. The clinic and the developer share the cost according to their contribution.
- **Lesson:** liability in AI cases is decided by evidence, and the parties who keep the best records are often the ones best able to defend or prove a claim.

---

## Contracts and insurance as liability tools

Parties often allocate AI risk before harm occurs, through contracts and insurance.

- **Warranties and disclaimers.** Suppliers may warrant performance, or disclaim it, and courts examine whether disclaimers are fair and clear.
- **Indemnities.** A supplier may agree to cover losses arising from its product, subject to conditions and caps.
- **Service levels.** Contracts may define acceptable error rates, monitoring duties and remedies.
- **Insurance.** Insurers are developing products for AI-related risks, but the availability and terms depend on the quality of the insured's governance and evidence.

> **Watch out:** A contract cannot always limit liability to a person who was not party to it, and some liabilities cannot be excluded by contract, such as certain personal injury claims.

---

## Open Questions

- **Should AI systems have a distinct legal status?**
  - Some argue for limited legal personhood; most scholars and courts reject this, because liability must rest with people and organisations.
- **Who should bear the cost of errors in learning systems?**
  - Systems that change after release raise questions about whether the producer or the deployer should carry the risk of later changes.
- **Will disclosure duties and presumptions be adopted widely?**
  - They help claimants, but they raise concerns about trade secrets and confidentiality.
- **How will insurance markets price AI risk?**
  - Pricing depends on reliable data about failures, which is still limited.
- **How should liability apply to general-purpose models?**
  - A model used in many products may cause harm in ways its developer did not foresee.

---

## Summary

- **Liability asks who must answer for AI-caused harm**, and what they must have done wrong.
- **Four routes** are available: negligence, product liability, contract and statutory liability.
- **Many parties contribute** to an AI system's behaviour, and courts look for the party best placed to prevent harm.
- **The EU withdrew its AI Liability Directive** in 2025, but the revised Product Liability Directive treats software and AI as products, with strict liability from 9 December 2026 for products placed on the market after that date.
- **US liability is decided case by case**, as the 2024 Air Canada chatbot decision and the 2025 Tesla verdict show.
- **Causation is the hardest element** because AI reasoning can be opaque and harm often has several contributing causes.
- **Contracts and insurance** allocate risk before harm occurs, but they cannot remove every liability.

---

## Self-Check

1. Define liability and causation, and explain how they differ.
2. Name the four routes to liability for AI-caused harm.
3. What must a claimant establish in a negligence claim?
4. What does strict product liability require, and why is it attractive to claimants?
5. Why did the EU withdraw its proposed AI Liability Directive, and what is the current position?
6. When does the revised Product Liability Directive apply to a product, and what does it treat as a product?
7. What did the 2024 Air Canada decision hold, and what general lesson does it offer?
8. What did the 2025 Tesla case decide, and why is it not a general rule for AI?
9. Why does opacity make causation harder to prove?
10. Give three reasons why logging and record-keeping matter for liability.
11. Compare fault-based liability and strict product liability on at least three attributes.
12. In the clinic case, identify the potential defendants and the main contested issue.
13. Explain the argument for and against giving AI systems a distinct legal status.

### Answer Key

1. Liability is legal responsibility to compensate or answer for harm. Causation is the link between the defendant's act or the system's defect and the harm, which a claimant usually must prove before liability arises. Liability is the outcome; causation is one of the elements that leads to it.
2. Negligence, product liability, contract, and regulatory or statutory liability.
3. The claimant must show a duty of care owed by the defendant, a breach of that duty by failing to take reasonable care, and harm caused by the breach that was reasonably foreseeable.
4. Strict product liability requires a defect in the product, damage, and causation, without proof of fault. It is attractive to claimants because it avoids the need to show what the producer should have done.
5. The Commission withdrew it in its 2025 work programme, citing a lack of agreement on the text, and confirmed the formal withdrawal in July 2025. Claimants now rely on national fault-based law for AI-specific fault claims, while the revised Product Liability Directive covers AI as a product.
6. The directive applies to products placed on the market after 9 December 2026. It treats software, including AI systems and AI-enabled goods, as products.
7. The tribunal held the airline liable for misinformation given by its chatbot about a bereavement fare policy, rejecting the argument that the chatbot was responsible for its own statements. The lesson is that an organisation is generally responsible for representations made by its own AI system.
8. A federal jury in Miami found the manufacturer partly responsible for a fatal crash involving Autopilot and awarded substantial damages, with the total reported at about 243 million dollars. It is not a general rule because it is a particular verdict on particular facts, and it is subject to appeal.
9. The reasoning of a model may be difficult to explain, so a claimant may not know why a decision was made and cannot easily show that a particular defect caused the harm.
10. Logs show what the system recorded and what humans did, which helps establish causation and whether reasonable care was taken. Logs also let the parties test the system's behaviour after the event. Defendants who keep good records are better placed to defend claims.
11. Fault-based liability requires proof of breach and centres on conduct, with a high burden on opaque systems. Strict liability requires proof of a defect, damage and causation, and focuses on the product, with a lower burden where defect and causation can be presumed. Fault suits professional and deployment decisions; strict liability suits defective products and updates.
12. Potential defendants are the clinic (as deployer responsible for care), the developer (if the tool was defective), and the clinician (if they relied on the ranking without the checks a competent clinician would make). The main contested issue is causation: whether an earlier review would have prevented the harm.
13. Those in favour argue that a distinct status could allocate responsibility to the system for its own actions and simplify some disputes. Most scholars and courts reject this, because liability must rest with people and organisations that can be held to account, and a legal status for systems could shield their controllers.

---

## Glossary

| Term | Meaning |
|---|---|
| Causation | The link between a defendant's act or a defect and the harm suffered. |
| Duty of care | A legal obligation to take reasonable care to avoid foreseeable harm to others. |
| Negligence | A fault-based claim requiring breach of a duty of care that causes foreseeable harm. |
| Product liability | Liability of a producer for damage caused by a defective product, which may be strict. |
| Strict liability | Liability that does not depend on proof of fault, usually for defective products. |
| Presumption of causation | A legal assumption that causation is established, unless the defendant rebuts it, in specified circumstances. |
