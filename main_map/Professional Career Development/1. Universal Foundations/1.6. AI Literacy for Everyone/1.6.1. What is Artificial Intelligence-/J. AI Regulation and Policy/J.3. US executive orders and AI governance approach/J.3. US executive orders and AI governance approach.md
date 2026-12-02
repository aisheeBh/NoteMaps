# J.3. US executive orders and AI governance approach

In October 2023 the President of the United States signed an executive order that required developers of the most powerful AI models to share safety test results with the federal government before public release, and asked federal agencies to set standards for testing, watermarking and the protection of critical infrastructure.

Fifteen months later the order had been revoked. The reversal shows the central feature of American AI governance: policy is set largely through executive action, agency guidance, voluntary frameworks and state laws, and it can change direction with each administration. There is still no single comprehensive federal AI statute comparable to the European Union's AI Act, so understanding the US approach means following several layers at once.

> **Definition — Executive order:** a directive issued by the President to federal agencies. It has legal force only within the powers the Constitution and existing statutes give the executive, and it can be revoked by a later President.

> **Definition — Voluntary framework:** a set of practices that organisations adopt without legal compulsion, often developed by a standards body and used as a reference in contracts, procurement and litigation.

**Why it matters**

- **It shows how fast policy can change.** Commitments made in one administration can be withdrawn in another, which affects long-term planning for developers and deployers.
- **It concentrates much of the work in agencies.** Existing regulators, such as those for consumer protection, financial services and medical devices, apply their own powers to AI.
- **It leaves gaps that states fill.** Where federal law is silent, state legislatures have passed their own rules on automated decisions, deepfakes and frontier model transparency.
- **It shapes global standards.** Frameworks written in the United States, such as the NIST risk management framework, are widely used by organisations in other countries.

---

## The layers of American AI governance

The US approach can be understood as five overlapping layers. No single layer controls the whole field, and each layer can act independently of the others.

- **Presidential directives** — executive orders and national strategy documents that set priorities for federal agencies.
- **Federal agency guidance and standards** — technical frameworks and procurement rules, such as those issued by the National Institute of Standards and Technology (NIST) and the Office of Management and Budget (OMB).
- **Existing sector and consumer law** — the authority of regulators such as the Federal Trade Commission (FTC), the Food and Drug Administration (FDA), and the Equal Employment Opportunity Commission (EEOC) over unfair practices, medical products and employment discrimination.
- **State law** — statutes passed by individual states on specific uses such as automated decisions, deepfakes and frontier model disclosure.
- **Courts** — litigation under contract, tort, intellectual property and civil rights law, which often determines liability in practice.

**Figure 1.** The five layers of US AI governance, from presidential directives to courts, and the principal actors in each.

![Figure 1. The five layers of US AI governance](fig-J3-layers.svg)

> **Key point:** In the United States, much of AI governance happens through the application of existing law and through agency enforcement, not through a single AI statute. A company can face liability for a discriminatory hiring tool under civil rights law even when no AI-specific rule applies.

---

## The executive order sequence

The sequence of presidential actions between 2023 and 2025 shows the policy swing that defines the current approach.

### The 2023 order on safe, secure and trustworthy AI

- **Issued:** Executive Order 14110, signed in October 2023.
- **Content:** it required developers of models above a defined compute threshold to notify the federal government and share safety test results; it directed NIST to develop testing standards and guidance; it asked agencies to address AI risks in critical infrastructure, cybersecurity, biological threats, civil rights and government use.
- **Legal character:** it set expectations for federal agencies and encouraged voluntary cooperation from companies; it did not itself create a general licensing regime.

### Revocation in January 2025

- **Revocation:** an order signed on the first day of the new administration, Executive Order 14148, rescinded a large number of earlier actions, including the 2023 AI order.
- **Replacement:** Executive Order 14179, signed on 23 January 2025 and titled *Removing Barriers to American Leadership in Artificial Intelligence*, directed agencies to review actions taken under the revoked order and to remove barriers to AI innovation.

> **Watch out:** Commentary sometimes says that the 2025 order itself revoked the 2023 order. The better-supported account is that revocation came from a separate January 2025 order, and that the later order directed a review of the actions the earlier order had prompted.

### The national strategy of July 2025

- **Title:** *America's AI Action Plan*, released on 23 July 2025.
- **Structure:** three pillars, namely accelerating AI innovation, building American AI infrastructure, and leading in international AI diplomacy and security.
- **Content:** the plan recommended regulatory reform to speed AI adoption, support for open-source and open-weight models, expansion of data centres and energy supply, export controls for advanced computing, and a federal position against regulatory burdens that slow deployment.
- **Scope:** it proposed a large set of federal actions, and it recommended that federal funding be withheld from states with regulation the plan considered onerous.

### The December 2025 order on state laws

- **Title:** *Ensuring a National Policy Framework for Artificial Intelligence*, signed on 11 December 2025.
- **Mechanisms:** the order directed the Attorney General to establish a task force to challenge state AI laws, including on the ground that they unconstitutionally burden interstate commerce; directed the Commerce Department to evaluate state laws and to consider withholding certain broadband funds from states with conflicting laws; and asked for a legislative recommendation for a uniform federal framework that would preempt conflicting state laws.
- **Limits:** the recommendation was to exempt certain categories, including child safety protections.
- **Status of litigation:** the order set in motion a contest between federal and state authority. Its legal effect depends on court decisions and on whether Congress enacts preemption.

> **Remember:** Four presidential actions mark the arc: an order that set expectations (2023), its revocation (January 2025), a strategy that favoured acceleration (July 2025), and an order aimed at state laws (December 2025).

**Figure 2.** Sequence of presidential AI actions between October 2023 and December 2025.

![Figure 2. Sequence of presidential AI actions, 2023 to 2025](fig-J3-sequence.svg)

---

## NIST and voluntary standards

The most influential American AI governance document is not a law. It is a voluntary framework.

### The AI Risk Management Framework

- **Origin:** developed by NIST through a public process and published as AI RMF 1.0 in 2023.
- **Structure:** a core of four functions. *Govern* sets the culture, policies, accountability and oversight; *Map* establishes the context and identifies risks; *Measure* analyses and tracks risks using quantitative or qualitative methods; *Manage* allocates resources to treat and monitor risks.
- **Character:** voluntary, sector-neutral and designed to be applied to any AI system, from a credit model to a generative assistant.
- **Influence:** many organisations use it as a reference for internal governance, supplier assessment and procurement clauses.

> **Key point:** *Govern* is cross-cutting. It is meant to be built into the other three functions, not performed as a separate step.

**Figure 3.** The four core functions of the framework, with Govern informing the other three.

![Figure 3. Four core functions of the NIST AI Risk Management Framework](fig-J3-rmf-functions.svg)

### The Generative AI Profile

- **Purpose:** in July 2024 NIST published a companion profile, NIST AI 600-1, that addresses risks specific to or made worse by generative AI.
- **Content:** the profile identifies twelve such risks, including confabulation (the production of plausible but false content), information integrity, harmful content, and data privacy, and it suggests actions that organisations can take to manage each one.
- **Mapping:** actions are tagged to the framework's functions, so that an organisation can align the profile with its existing risk processes.

> **Watch out:** A framework is not a certification. Following NIST guidance can support a claim of reasonable care, but it does not by itself establish that a system is lawful or safe.

---

## Federal agencies and existing law

Federal agencies apply their existing powers to AI. The approach is often described as technology-neutral: the same duty applies whether a decision is made by a person or a model.

- **Federal Trade Commission.** The FTC has treated deceptive claims about AI capability as unfair or deceptive practices. In 2024 it brought actions against companies that made false claims about AI products, a programme it described as targeting AI-related deception.
- **Equal Employment Opportunity Commission.** In 2023 the EEOC issued technical guidance stating that employers remain responsible under federal employment discrimination law when they use automated tools in hiring, including tools supplied by third parties.
- **Food and Drug Administration.** The FDA regulates AI-enabled medical devices through its existing premarket review processes, and it has published guidance on the marketing and change management of such devices.
- **Consumer Financial Protection Bureau.** In 2022 the CFPB stated that lenders must give specific reasons for adverse credit decisions, including when the decision is made by a complex model.

> **Watch out:** Federal guidance has shifted with administrations. Some guidance documents issued in 2023 and 2024 were withdrawn or revised in 2025, so the position described above should be checked against the current version before it is relied on.

### The TAKE IT DOWN Act

- **Scope:** a federal statute signed in May 2025 that criminalises the publication of non-consensual intimate images, including AI-generated images that depict identifiable people.
- **Platform duty:** it requires covered online platforms to set up a process to remove such material on notice from the affected person within a fixed period.
- **Significance:** it is one of the few AI-related federal statutes, and it addresses a specific harm rather than AI as a whole.

---

## State law: a patchwork with a leading edge

State legislatures have moved faster than Congress. Their laws differ in scope, which creates a patchwork that organisations must navigate.

### The Colorado AI Act

- **Enacted:** in 2024, as a law regulating high-risk AI systems used in consequential decisions such as employment, housing, healthcare, education, insurance and financial services.
- **Duties:** developers and deployers of high-risk systems must take reasonable care against algorithmic discrimination, provide notice and information to affected people, and carry out impact assessments.
- **Timing:** in August 2025 the governor signed a bill that postponed the effective date from 1 February 2026 to 30 June 2026, with further amendments expected.
- **Status:** the later status of the law and any further changes after mid-2026 should be checked against the current statute.

### California's frontier AI transparency law

- **Enacted:** Senate Bill 53, signed on 29 September 2025 and effective on 1 January 2026.
- **Scope:** it applies to developers of frontier models trained with more than 10 to the power of 26 computational operations, with extra duties for large developers whose annual revenue exceeds a set threshold.
- **Duties:** developers must publish a frontier AI framework describing how they assess and mitigate catastrophic risks, publish transparency reports when they release a new or substantially modified model, and report critical safety incidents to the state within a fixed period.
- **Whistleblower protection:** employees who report specific and substantial dangers from catastrophic risk are protected from retaliation.
- **Enforcement:** by the state Attorney General, with civil penalties per violation.

> **Key point:** California's law regulates the process of safety management and disclosure for the most powerful models. It does not set a standard of performance that a model must meet.

### The wider pattern

- **Deepfakes and elections.** Many states have passed laws on synthetic media in political advertising and on non-consensual intimate deepfakes.
- **Government use.** Several states have required agencies to inventory and assess their AI systems.
- **Employment and consumer uses.** Some states have adopted rules on notice and appeal when automated tools inform decisions.

### The fight over preemption

- **The moratorium proposal.** In mid-2025 a proposal to impose a ten-year moratorium on state AI laws was removed from a federal budget bill by the Senate, by a vote of 99 to 1.
- **The December order.** The executive order of December 2025 pursued the same goal by administrative means, which critics argued could not override state law without Congress.
- **Why it matters.** The outcome determines whether companies face one national standard or a set of state-by-state obligations.

---

## Comparing the US and EU approaches

The United States and the European Union both address AI, but their structures differ in ways that matter for organisations operating across both markets.

| Attribute | United States | European Union |
|---|---|---|
| Main legal instrument | Executive orders, agency guidance and state statutes; no comprehensive federal AI statute | A single horizontal regulation, the AI Act, applying across sectors |
| Core organising idea | Use existing law, voluntary frameworks, and sector-specific enforcement | Risk-based classification with prohibitions and detailed duties |
| Treatment of frontier models | Voluntary commitments at federal level; disclosure duties in some states | Binding obligations for general-purpose models, with extra duties for systemic risk |
| Enforcement | Agencies such as the FTC, state attorneys general, and private litigation | National authorities, an EU AI Office, and fines set by the Act |
| Stability | Changes with each administration and through litigation | Changes by legislation, with dated application stages |

> **In practice:** A multinational provider often builds one internal governance programme that meets the strictest requirement in each market, then adapts documentation and disclosures for each jurisdiction.

---

## Case study (illustrative): a hiring tool across state lines

- **Situation:** a software company sells an automated résumé-ranking tool to employers across several states, including one that has passed a high-risk AI law.
- **Problem:** the tool was trained on past hiring decisions, and the company has no evidence about how it performs for different groups of applicants.
- **Diagnosis:**
  1. Existing federal anti-discrimination law applies to the employer's use of the tool, regardless of any AI-specific rule.
  2. The state law requires an impact assessment and notice to applicants, which the company has not provided.
  3. The company's marketing describes the tool as "bias free", which the FTC could treat as a deceptive claim unless it is supported by evidence.
- **Actions:**
  1. The company tests outcomes across groups and documents the results.
  2. It removes the unsupported marketing claim and replaces it with a description of the tests performed.
  3. It provides applicants with notice and a route to request human review.
  4. It maps its governance to NIST's functions so that it can show a structured approach.
- **Result:** the company can show evidence to customers and regulators, and it can adapt the process as the law changes.
- **Lesson:** in the United States, obligations come from several directions at once, and an unsupported claim can create liability even where no AI law applies.

---

## Open Questions

- **Will Congress enact a comprehensive federal framework?**
  - Preemption of state laws is contested, and the balance between uniform national rules and state protection is unresolved.
- **How durable are executive actions?**
  - Each change in administration can reverse previous commitments, which makes long-term compliance planning difficult.
- **Can voluntary frameworks deliver accountability?**
  - Supporters argue that NIST-style frameworks are flexible; critics argue that they lack enforcement.
- **How will courts treat AI-generated decisions under existing law?**
  - Many questions about causation, explanation and fault are still being decided case by case.
- **Will state laws converge or diverge?**
  - Divergence increases compliance cost; convergence on model laws could reduce it.

---

## Summary

- **The US approach relies on layers**: presidential directives, agency guidance, existing sector law, state statutes and courts.
- **Policy has swung with each administration**: the 2023 order was revoked in January 2025, the July 2025 action plan favoured acceleration, and the December 2025 order targeted state laws.
- **NIST's AI Risk Management Framework** is the central voluntary reference, with four functions and a generative AI profile published in 2024.
- **Federal agencies apply existing law** to AI, including the FTC, EEOC, FDA and CFPB.
- **State laws lead on specific uses**, including Colorado's high-risk decision law and California's frontier model transparency law.
- **Preemption is the central contest**, shaping whether organisations face one national standard or many.
- **Organisations face obligations from several directions at once**, and unsupported claims can create liability.

---

## Self-Check

1. Describe the five layers of US AI governance and name one actor in each.
2. Explain why the United States does not have a single comprehensive AI statute, and what it has instead.
3. What did the 2023 executive order ask developers to do, and why did it not create a general licensing regime?
4. Explain the difference between the revocation of the 2023 order and the order of January 2025 that followed it.
5. What are the three pillars of the July 2025 national AI strategy?
6. Describe the mechanisms of the December 2025 order on state laws and identify the main legal question it raises.
7. Name the four functions of NIST's AI Risk Management Framework and explain why Govern is described as cross-cutting.
8. What risks does the Generative AI Profile address, and why is it not a certification?
9. How does the FTC use its existing powers in relation to AI claims?
10. Explain how the Colorado and California laws differ in what they regulate.
11. Why does the moratorium vote matter for the preemption debate?
12. Compare the US and EU approaches on at least three attributes, and identify which is more stable and why.
13. A company's marketing says its hiring tool is bias free, but it has no test results. Explain the legal exposure and the steps it should take.

### Answer Key

1. Presidential directives (for example, executive orders set priorities); federal agency guidance (NIST, OMB); existing sector and consumer law (FTC, FDA, EEOC); state law (state statutes on automated decisions, deepfakes, frontier models); courts (litigation under contract, tort, civil rights and intellectual property law).
2. The United States has relied on executive action, agency powers, voluntary frameworks, state statutes and litigation. Congress has passed targeted statutes, such as the TAKE IT DOWN Act, but has not enacted a comprehensive AI framework comparable to the EU AI Act.
3. The order asked developers of models above a compute threshold to share safety test results with the federal government, directed NIST to develop standards, and asked agencies to address AI risks in several areas. It did not create a general licensing regime because it set expectations for agencies and encouraged voluntary cooperation, relying on the executive's existing powers rather than a statute.
4. The 2023 order was revoked by a separate order signed on the first day of the new administration, which rescinded many earlier actions. The order of 23 January 2025 then directed agencies to review actions taken under the revoked order and to remove barriers to AI innovation.
5. Accelerating AI innovation, building American AI infrastructure, and leading in international AI diplomacy and security.
6. The order directed the Attorney General to set up a task force to challenge state AI laws, directed Commerce to evaluate state laws and consider withholding certain broadband funds, and asked for a legislative recommendation for a uniform federal framework that would preempt conflicting state laws. The central question is whether an executive order can displace state law without congressional action, and how courts will treat federal preemption claims.
7. Govern, Map, Measure and Manage. Govern is cross-cutting because it sets the culture, policies and accountability that inform the other three functions, rather than being a separate sequential step.
8. Twelve risks made worse by or specific to generative AI, including confabulation, information integrity, harmful content and data privacy, with suggested actions. It is not a certification because it is a voluntary guidance document, and following it does not establish that a system is lawful or safe.
9. The FTC treats deceptive or unsupported claims about AI capability as unfair or deceptive practices under its existing authority, and it has brought actions against companies whose AI claims were false.
10. Colorado's law regulates high-risk AI systems used in consequential decisions such as employment, housing and credit, with duties of care, notice and impact assessment. California's law regulates developers of frontier models above a compute threshold, with duties on safety frameworks, transparency reports and incident reporting.
11. Because a national moratorium would have pre-empted state AI laws for a period, its removal left states free to continue legislating and kept the preemption question open. The later executive order pursued the same goal by administrative means, so the dispute continues.
12. The US relies on several layers, voluntary frameworks, existing law and state statutes; the EU uses a single horizontal regulation with risk tiers and dated obligations. The EU is more stable in structure because it changes by legislation with fixed application dates, while the US changes with each administration and through litigation.
13. The company faces exposure under the FTC's rules on deceptive claims, because the claim is unsupported, and possibly under anti-discrimination law if the tool disadvantages protected groups. It should test outcomes across groups, remove the unsupported claim, replace it with an accurate description of the tests, provide applicant notice where required, and maintain documentation.

---

## Glossary

| Term | Meaning |
|---|---|
| Executive order | A directive issued by the US President to federal agencies, subject to the President's constitutional and statutory powers. |
| Generative AI Profile | NIST AI 600-1, a 2024 companion to the AI Risk Management Framework addressing generative AI risks. |
| Preemption | The principle that federal law displaces conflicting state law. |
| Risk Management Framework | NIST's voluntary framework with four functions: Govern, Map, Measure and Manage. |
| Revocation | The withdrawal of an earlier executive action by a later one. |
| State AI law | A statute passed by an individual US state regulating AI in specific uses. |
