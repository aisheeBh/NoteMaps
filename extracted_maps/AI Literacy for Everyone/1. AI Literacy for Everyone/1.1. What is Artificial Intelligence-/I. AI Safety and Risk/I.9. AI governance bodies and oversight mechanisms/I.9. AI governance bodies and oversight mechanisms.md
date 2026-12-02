# I.9. AI governance bodies and oversight mechanisms

An airline cannot fly a new aircraft without an aviation authority checking its design, and a drug cannot be sold without evidence reviewed by a regulator. Many AI systems that influence hiring, lending, health information or public services have no comparable check before they reach people. Governance is the set of institutions and practices that fills that gap: the bodies that set rules, test systems, judge whether they are acceptable and hold their makers to account.

> **Definition — AI governance:** the institutions, rules, standards and internal practices through which AI systems are directed, overseen and held accountable, at national, international and organisational levels.

> **Definition — Oversight mechanism:** a specific check that allows someone outside the team that builds or runs a system to review, approve, challenge, correct or stop it.

**Why it matters**

- **Capability moves faster than rules.** Laws and standards take years to write, and systems change within months, so governance has to be designed for change.
- **Information is unequal.** The developer knows far more about a system than the people who use it, regulate it or are affected by it. Oversight is a way of closing that gap.
- **Harms fall on others.** A system's errors often fall on customers, patients, applicants or the public, while the benefits accrue to the developer and buyer.
- **Power is concentrated.** As discussed under concentration of AI power, a few developers control much of the frontier, so their internal decisions have public consequences.

---

## Layers of Governance

### Governance operates at several levels at once

AI governance is not a single institution. It is a stack of layers, each with different powers and different limits.

- **International.** Declarations, scientific reports and principles agreed between governments. They rarely bind anyone directly, but they shape national policy.
- **National.** Laws, regulators, testing bodies and funding decisions set by a national government.
- **Sector.** Regulators for health, finance, employment, transport and other fields apply existing rules to AI used in their area.
- **Organisation.** Boards, risk committees, ethics reviews and safety teams inside the companies and public bodies that build or buy AI.
- **System.** The technical and procedural controls around one deployed system, such as logging, human review and the ability to switch it off.

**Figure 1.** The layers of AI governance, from international agreements to the controls around one system.

![Figure 1. The layers of AI governance, from international agreements to the controls around one system](fig-I9-layers.svg)

> **Key point:** a governance gap is usually a gap between layers. Strong national law can be undermined by weak internal controls, and strong internal controls can be ignored when no regulator asks about them.

### Binding and voluntary instruments

Governance instruments differ in whether they can be enforced.

- **Binding law** creates obligations that a state can enforce through penalties, orders or licensing.
- **Voluntary frameworks** offer structure that organisations choose to follow. They can be detailed and useful, but nothing requires their use.
- **Non-binding principles and declarations** set shared goals. They influence policy and practice but have no direct enforcement.
- **Professional and contractual duties** bind individuals and firms through their roles, licences and contracts.

**Table 1.** Four kinds of governance instrument, compared.

| Instrument | Binding? | Example | Main strength | Main weakness |
|---|---|---|---|---|
| Binding law | Yes | EU AI Act | Enforceable obligations | Slow to write and amend; uneven across borders |
| Voluntary framework | No | NIST AI Risk Management Framework, 1.0 (2023) | Practical method, widely adaptable | Depends on adoption and good faith |
| International principles | No | OECD AI Principles (2019, updated 2024) | Shared language across many countries | No enforcement; wording is general |
| Declaration and summit outcome | No | Bletchley Declaration (2023) | Builds political commitment quickly | Commitments are often vague and not monitored |

---

## International Bodies and Agreements

**Figure 2.** Main international milestones in AI governance, from 2019 to 2026, spaced evenly rather than to scale.

![Figure 2. Main international milestones in AI governance, from 2019 to 2026, spaced evenly rather than to scale](fig-I9-timeline.svg)

### The OECD principles

- **What they are:** the OECD's AI Principles, adopted in 2019 and updated in 2024, set values such as human-centred and fair use, transparency, robustness and accountability for AI.
- **Why they matter:** they became a common reference point for national policy, and they are widely used to compare national approaches.
- **Limit:** they are non-binding and general, so they say what good AI should do without stating how to check it.

### The Bletchley Declaration

- **What it is:** a declaration agreed at the AI Safety Summit held at Bletchley Park in the United Kingdom on 1 November 2023. It was signed by 28 countries and the European Union. Some reports count the signatories differently.
- **What it commits to:** it recognises risks from frontier AI, places a particular responsibility on developers of the most capable systems, and supports an internationally inclusive network of scientific research on frontier AI safety.
- **Limit:** the declaration sets no testing standards and creates no enforcement, so its effect depends on what signatories do afterwards.

### The International AI Safety Report

- **Design:** the Bletchley summit asked for a shared scientific understanding of frontier AI risks. A report was prepared by a team of about one hundred experts and chaired by Yoshua Bengio. The first edition was published in January 2025 before the Paris AI Action Summit.
- **Findings:** the report reviewed the evidence on the capabilities and risks of general-purpose AI and on the techniques used to manage them. It identified areas where the evidence is thin, and it made clear where experts disagree.
- **Conclusion:** the report deliberately makes no policy recommendations. Its role is to provide a common evidence base that governments and institutions can use.
- **Status:** an assessment by scientists rather than a regulator. Its usefulness depends on whether policymakers use it, and it does not itself show that any system is safe or unsafe.

### The United Nations panel

- **What it is:** an Independent International Scientific Panel on AI, made up of forty experts, and a Global Dialogue on AI Governance, established to bring governments and experts together.
- **Status:** the panel published a preliminary report on 1 July 2026. Its findings were presented at the first Global Dialogue on AI Governance, held in Geneva in early July 2026. The panel's role is scientific rather than regulatory, and its report calls for stronger independent evaluation, international cooperation and common standards.
- **Significance:** it offers a route for global scientific assessment that is not tied to one government, though it does not have regulatory powers.

---

## National Bodies: Testing and Standards

### AI safety and security institutes

Several governments created bodies to test advanced AI systems and advise on their risks. Their names have changed as their priorities have shifted.

- **United Kingdom.** The AI Safety Institute was set up in 2023. In February 2025 it was renamed the AI Security Institute, with a sharper focus on risks such as misuse for cyberattacks and for the development of chemical or biological weapons, and on national security.
- **United States.** The US AI Safety Institute, housed in the National Institute of Standards and Technology, was renamed in June 2025 as the Center for AI Standards and Innovation. It remains within NIST and became the government's main point of contact with industry for testing and collaborative research.
- **Other countries.** Several other governments have set up similar bodies. Their mandates and powers differ, and most rely on voluntary access to systems from developers.

> **Watch out:** the rename of a body changes its emphasis but not necessarily its work. Governance analysis should read the mandate, budget and access rights, not the name.

### Standards and risk frameworks

- **NIST AI Risk Management Framework, version 1.0.** Published in January 2023 as a voluntary structure for identifying, measuring and managing AI risks across the life of a system. It organises practice into functions such as governing, mapping, measuring and managing.
- **NIST AI 600-1.** A companion profile for generative AI, published in July 2024, which identifies twelve risks that are unique to or made more serious by generative systems.
- **ISO/IEC 42001.** An international standard for an AI management system, published in 2023. It sets out requirements that an organisation can be audited against, which makes it a route to certification rather than only guidance.

> **Remember:** a framework tells an organisation what to consider. A standard with an audit tells the organisation what it can be checked against. Both are useful, but only the second can produce evidence for an outside reviewer.

---

## Binding Law

### The EU AI Act

- **Structure:** the European Union's AI Act classifies systems by the risk of their use. It bans some practices, imposes duties on high-risk systems and sets transparency rules for some others.
- **Timing:** it entered into force on 1 August 2024. Prohibitions and literacy duties began to apply on 2 February 2025, and obligations for providers of general-purpose AI models began on 2 August 2025. Later amendments have changed some timings, so the current official text should be checked.
- **General-purpose models:** the Act treats the most capable general-purpose models as a special case. It presumes that models trained with more than 10 to the power of 25 floating-point operations present systemic risk, and it imposes additional evaluation, risk-management and incident-reporting duties on their providers.
- **Oversight body:** an AI Office within the European Commission supervises general-purpose AI models and coordinates enforcement with national authorities.

The Act's approach is easiest to see as a set of risk tiers, each with different duties.

**Figure 3.** The four risk tiers of the EU AI Act, from banned practices to minimal-risk uses.

![Figure 3. The four risk tiers of the EU AI Act, from banned practices to minimal-risk uses](fig-I9-eu-tiers.svg)

### China and other national approaches

- **China.** Its interim measures for generative AI services, in force from August 2023, required providers to register services and to meet content and security obligations. The measures apply to services offered to the public in China.
- **United States.** Federal governance has relied largely on voluntary frameworks, agency guidance and sector rules, and the balance has shifted between administrations. Several states have passed their own AI laws.
- **Other countries.** Approaches range from comprehensive law to sector-specific rules and voluntary codes. Comparing them requires attention to what each one actually requires.

---

## Oversight Mechanisms

Oversight is a set of practical checks. Each one addresses a different point in the life of a system.

### Before deployment

- **Documentation.** Model cards and system cards describe what a system is for, what data it was trained on, how it was tested and where it is known to fail.
- **Impact assessment.** A structured analysis of who could be affected, how, and what safeguards are in place. Some laws require it for high-risk uses.
- **Independent evaluation.** Testing by a party outside the developer, using access that the developer grants or the law requires. Its value depends on the access and expertise it is given.
- **Approval and licensing.** A regulator or accredited body must approve certain systems before use. This is common for medicines and aircraft and is debated for AI.

### During deployment

- **Monitoring.** Tracking performance, errors and drift against the conditions in which the system was approved.
- **Human review.** A person with real authority to change the result checks the output in defined cases.
- **Incident reporting.** A duty to report serious failures to a regulator or designated body within a set time.
- **Logging.** Records of inputs, outputs and decisions that let an investigator reconstruct what happened.

### After deployment

- **Audit.** An internal or independent review of whether the system and its controls work as described.
- **Whistleblower protection.** Legal protection for staff who raise concerns about a system or its developer.
- **Correction and withdrawal.** The power to require changes, restrict use or switch a system off.

> **Definition — Frontier safety framework:** a published set of commitments by an AI developer describing the capability thresholds at which it will test a model more closely, the safeguards it will apply and the conditions under which it will pause or withhold deployment. Several developers have published such frameworks since 2023, and they are voluntary unless a law requires them.

**Figure 4.** Oversight mechanisms across the life of a system, from before deployment to after it.

![Figure 4. Oversight mechanisms across the life of a system, from before deployment to after it](fig-I9-oversight-cycle.svg)

---

## How Oversight Works in Practice

### Escalation and the power to stop

A governance structure is only as useful as its ability to act. The key question is who can halt a system when a concern is raised.

- **Raising a concern.** Staff, users or outside researchers must have a clear route to raise it, with protection from retaliation.
- **Internal review.** A named committee or officer assesses the concern against defined criteria.
- **Decision.** The organisation decides to continue, modify or halt the system, and records the reasons.
- **External notification.** Where a law or contract requires it, the regulator or authority is informed.

**Figure 5.** An escalation path for a concern about an AI system, showing the points where the system can be halted or modified.

![Figure 5. An escalation path for a concern about an AI system, showing the points where the system can be halted or modified](fig-I9-escalation.svg)

### Case study: a board dispute at a leading AI developer (2023)

- **Situation:** in November 2023 the board of OpenAI, a company whose governance included a non-profit board with a mission to ensure that AI benefits humanity, removed its chief executive, Sam Altman, from the role.
- **Problem:** many employees objected, and several threatened to leave. The company's governance structure, which had been designed to put safety and mission ahead of commercial pressure, was now the subject of a public dispute about who could decide.
- **Actions:** within about five days the chief executive was reinstated, and the board was reconstituted with different members.
- **Result:** the episode showed that formal governance structures depend on how people use their authority, on the information the board has, and on support from staff and investors.
- **Side effects and caveats:** the dispute was about leadership and trust, and the public accounts differ on the reasons for the board's decision. It does not show that a particular governance design failed or succeeded.
- **Lesson:** a governance structure is only as sound as its ability to act independently when it is most needed. Written mandates matter, but so do the people, information and procedures that make them work.

> **Watch out:** oversight that exists on paper can be empty in practice. The test is whether an overseer has the information, access and authority to change an outcome, and has used them.

---

## Professional Mastery: Designing and Judging Oversight

### Questions for any AI system

- **Who can stop it?** Name the person or body with authority to halt the system, and say how quickly they can act.
- **What evidence supports approval?** Ask what testing was done, by whom, and with what access.
- **Which rules apply?** Identify the law, sector regulator and contract terms, and the dates that apply to each.
- **Who is affected and how?** Identify the people who bear the consequences of errors and check how they can challenge a result.
- **How are incidents found and reported?** Ask what counts as an incident, who records it and who is told.
- **What happens after change?** Check whether approval covers updates to the model, the data or the use, or only the original version.

### Worked example (illustrative): a hiring-screen tool

A company buys an AI tool that ranks job applicants for interview.

1. **Classify the use.** Ranking people for employment is a sensitive use that is treated with extra care under several frameworks and laws, so the company should check whether its jurisdiction treats it as high-risk.
2. **Map the duties.** The company identifies duties on the deployer, such as informing candidates, keeping logs, providing human review and monitoring outcomes.
3. **Ask the vendor for evidence.** It requests the documentation, the testing results and the rights to audit the tool.
4. **Design the escalation.** A named recruiter can override a ranking, and a named manager can suspend the tool if outcomes are found to be unequal.
5. **Monitor and report.** The company tracks outcomes by group, records overrides and reports incidents as the law requires.

> **In practice:** the most common governance failure is not a missing rule but a missing decision-maker. Ask who would say "stop" and what would make them do it.

---

## Open Questions

- **Can government testing bodies keep pace with frontier development?**
  - Institutes need technical expertise and access that are hard to sustain. Whether they can evaluate systems as fast as they are released is not yet clear.
- **How much access should independent evaluators have?**
  - Deeper access gives better assurance but raises questions of security, confidentiality and the developer's rights.
- **Will international bodies produce enforceable commitments?**
  - Current instruments are largely voluntary, and it is not established that they will become binding or be monitored.
- **Can governance avoid capture by the firms it regulates?**
  - Regulators depend on the technical knowledge of the firms they oversee, which creates pressure to defer to them. The remedies are contested.
- **Do binding rules change behaviour, or mainly change documentation?**
  - Early evidence is limited. Whether compliance produces safer systems or only better paperwork is an open question.

---

## Summary

- **AI governance** is the set of institutions, rules, standards and internal practices that direct and hold AI accountable, operating at international, national, sector, organisational and system levels.
- **Oversight mechanisms** are specific checks, including documentation, impact assessment, independent evaluation, monitoring, human review, incident reporting, audit and the power to halt a system.
- Instruments differ in whether they bind: law is enforceable, frameworks and standards are voluntary, and declarations set shared goals without enforcement.
- The OECD principles, the Bletchley Declaration and the International AI Safety Report form the main international reference points, and the UN panel adds a global scientific assessment.
- National safety and security institutes test systems and advise governments; their mandates have shifted, as the UK and US renamings show.
- The EU AI Act is the most comprehensive binding law, with timelines that have been amended and should be checked against the current text.
- The 2023 board dispute at a leading AI developer shows that governance depends on people's authority, information and support as much as on written mandates.
- Effective oversight needs someone with authority and information to stop or change a system, and an escalation path that works under pressure.

---

## Self-Check

1. Define AI governance and oversight mechanism, and explain how they differ.
2. Why does governance need to operate at several layers at once?
3. Distinguish binding law, voluntary frameworks and non-binding principles, with one example of each.
4. What does the Bletchley Declaration commit its signatories to, and what does it not do?
5. What is the International AI Safety Report, and why does it make no policy recommendations?
6. Why was the UK AI Safety Institute renamed, and what does the renaming tell you about its emphasis?
7. What does the NIST AI Risk Management Framework offer, and how does ISO/IEC 42001 differ from it?
8. Describe the EU AI Act's risk-based approach and one duty that applies to general-purpose AI models.
9. List three oversight mechanisms that apply before deployment and explain what each contributes.
10. Why is the power to halt a system a central part of oversight?
11. What did the 2023 board dispute at a leading AI developer show about the limits of written governance?
12. A regulator asks a company whether its oversight is real. What evidence would you request, and what would convince you?
13. Judge a company's claim that it has "a human in the loop" for a hiring tool. What must be true for the claim to be meaningful?

### Answer Key

1. AI governance is the set of institutions and practices that direct and hold AI accountable. An oversight mechanism is one specific check that lets someone outside the builder or operator review, approve, challenge or stop a system.
2. Because harms, rules, information and power sit at different levels. A law without internal controls can be ignored in practice, and internal controls without outside checks can go unnoticed.
3. Binding law: the EU AI Act. Voluntary framework: the NIST AI Risk Management Framework. Non-binding principles: the OECD AI Principles.
4. It recognises frontier AI risks, places particular responsibility on developers of the most capable systems, and supports an internationally inclusive scientific research network. It sets no testing standards and creates no enforcement.
5. It is a scientific assessment of frontier AI risks and of risk-management techniques, prepared by a large team of experts and chaired by Yoshua Bengio. It makes no recommendations so that it can serve as a common evidence base without taking policy positions.
6. The renaming moved the focus from safety towards security, particularly misuse such as cyberattacks and weapons development, and national security. The emphasis changed even though the body continued its work.
7. The framework offers a voluntary structure for identifying and managing risk across a system's life. ISO/IEC 42001 is a management-system standard against which an organisation can be audited, so it can produce evidence for outside reviewers.
8. The Act classifies systems by the risk of their use, bans some practices and imposes duties on high-risk uses. For general-purpose models with systemic risk, providers face additional evaluation, risk-management and incident-reporting duties.
9. Documentation explains what the system is for and where it fails. Impact assessment analyses who could be affected. Independent evaluation tests the system with access beyond the developer's own.
10. Without the power to halt or change a system, monitoring and review can record problems but cannot prevent harm. The power must sit with a named person or body that can act quickly.
11. Written mandates do not guarantee independent action. The outcome depended on information, staff and investor support, and on how people used their authority under pressure.
12. Request the documented approval process, the names and authority of the people who can stop the system, the testing evidence and access granted to testers, the incident log and records of past overrides or suspensions. Real oversight shows in records of decisions, not only in policies.
13. A human must have the information, time and authority to change the outcome, must actually review the case, and must be measured on whether their review changes results. A person who confirms every ranking without inspection provides a formality rather than oversight.

---

## Glossary

| Term | Meaning |
|---|---|
| AI governance | The institutions, rules, standards and internal practices that direct and hold AI accountable |
| AI Office | An EU body within the European Commission that supervises general-purpose AI models under the AI Act |
| Binding law | Rules that a state can enforce through penalties, orders or licensing |
| Frontier safety framework | A developer's published commitments on testing, safeguards and pausing for its most capable systems |
| Impact assessment | A structured analysis of who could be affected by a system and what safeguards apply |
| Model card | A document describing a model's intended use, training data, testing and known limits |
| Oversight mechanism | A specific check that lets someone outside the builder or operator review, approve, challenge or stop a system |
| Regulatory capture | A situation in which a regulator comes to serve the interests of the industry it oversees |
| Standard | A specification, often auditable, that sets requirements for a product, process or management system |
| Voluntary framework | A structure of guidance that organisations choose to adopt without legal compulsion |
