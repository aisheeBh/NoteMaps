# I.11. Responsible disclosure of AI vulnerabilities

A researcher discovers that a customer-service chatbot, given one carefully worded message, reveals the company's hidden instructions and a list of other customers' order numbers. Three options are open.

The researcher could post the finding publicly that day, which would tell attackers how to repeat it before anyone can fix it. The researcher could stay silent, which would leave customers exposed. Or the researcher could report it privately and agree a timetable with the company. The third option is what responsible disclosure describes, and doing it well is more difficult for AI systems than for ordinary software.

> **Definition — Vulnerability disclosure:** the process by which someone who finds a weakness in a system reports it to the people able to fix it and, after an agreed period or once a fix exists, makes the details public.

> **Definition — Coordinated vulnerability disclosure (CVD):** a form of disclosure in which the finder, the affected vendor and often other parties agree on the timing and content of reports and fixes, so that users are protected before details become widely known.

> **Definition — Vulnerability in an AI system:** a flaw in a model, its surrounding software, its data or its deployment that allows an attacker, or a user acting outside the intended use, to cause harm the system's owner has not agreed to accept.

**Why it matters**

- **Fixes take time.** A flaw made public before a fix exists gives attackers an advantage over the people who must defend against them.
- **Silence protects no one.** An unreported flaw can be found and exploited by others while the affected users know nothing.
- **Researchers need predictable rules.** Without a clear process and legal protection, good-faith researchers may stay silent or decline to test at all.
- **AI widens the set of flaws.** Systems can fail through language, data and tools, not only through code, and it is often unclear who owns a fix.

---

## Where the Practice Comes From

### Software security

- **Early coordination.** The CERT Coordination Center was established in 1988, after the Morris worm, to help coordinate responses to computer security incidents. It has since handled coordinated disclosure for many software vulnerabilities.
- **The disclosure debate.** Through the 1990s and 2000s, security researchers argued about whether vulnerabilities should be published immediately, so that defenders learn of them quickly, or reported privately first. Coordinated disclosure emerged as a compromise between these positions.
- **Common defaults.** A common default in the industry is a period of around ninety days between private report and public disclosure, extended when a fix is in progress and shortened when attacks are already occurring.
- **Standards.** International standards, ISO/IEC 29147 and ISO/IEC 30111, describe how vendors should receive and process vulnerability reports, and how they should publish information about fixes.

> **Key point:** coordinated disclosure is a set of agreements about timing, communication and credit. Its purpose is to get the fix to users before the details reach people who would misuse them.

### Why AI does not fit the old pattern neatly

Traditional software security assumes that a flaw is a defect in code, that the code has an owner, and that the owner can deploy a patch. AI systems weaken each of these assumptions.

- **A fix may not be a patch.** A model may need retraining, its instructions may need changing, or its filters may need adjusting. Each change can alter behaviour elsewhere, and verifying a fix is harder than checking that a line of code has been corrected.
- **The owner is not always obvious.** A deployed product may combine a model from one developer, a hosting platform from another, and instructions written by a third. A flaw can sit in any of them.
- **The line between flaw and behaviour is blurred.** A harmful output may be a security flaw, a safety failure or a misuse that the user chose. Whether it is in scope for a vulnerability report is contested.
- **Testing is immature.** A CERT Coordination Center review of AI and machine learning reports noted that the field is still immature, and that a vendor's documentation has limited value in deciding whether a reported behaviour is a vulnerability.

---

## Kinds of AI Vulnerability

The table compares five common kinds of AI vulnerability. Each needs a different kind of report and a different kind of fix.

**Table 1.** Five kinds of AI vulnerability, compared by example, usual fix and the question a disclosure must answer.

| Kind | Example | Usual fix | What the report must establish |
|---|---|---|---|
| Prompt injection | Instructions hidden in a web page change an assistant's actions | Limit tool permissions; separate untrusted content from instructions | Which actions the attacker can trigger, and for which users |
| Jailbreak | A crafted input makes a model produce content it would normally refuse | Retraining, filters, changed system instructions | How reliably it works, and what harm it enables |
| Data leakage | A model reveals personal or confidential training data | Data removal, filtering, retraining | What data is exposed and how many people are affected |
| Malicious model artefacts | A downloaded model file runs code when loaded | Safer file formats; removal of the artefact | Whether users who loaded it are at risk |
| Harmful behaviour without a security breach | A system gives biased or misleading advice | Evaluation, retraining, product changes | Whether the behaviour breaks a commitment or law |

**Figure 1.** Kinds of AI vulnerability, placed by whether the fix sits in the model or in the product around it, and whether the harm is a security breach.

![Figure 1. Kinds of AI vulnerability, placed by whether the fix sits in the model or in the product around it, and whether the harm is a security breach](fig-I11-categories.svg)

> **Watch out:** the last row is the hardest to place. Treating every harmful output as a security vulnerability floods vendors with reports, while excluding all of them leaves real harms without a route to repair. The usual compromise is to route security flaws through security channels and safety failures through safety or product channels.

---

## The Study That Framed the Problem

### Study card: Longpre, Klyman, Narayanan and colleagues (2025)

- **Design:** a paper that argues how third-party flaw reporting for general-purpose AI should be organised, and proposes a structure for it. It was posted as a preprint in March 2025.
- **Proposals:**
  - standardised AI Flaw Reports, which record a flaw in a consistent form;
  - a Disclosure Coordination Center to route reports to the right developers;
  - broadly scoped flaw disclosure programmes, modelled on bug bounties, run by developers;
  - legal safe harbours that protect good-faith researchers who test systems within defined limits.
- **Argument:** developers' in-house evaluation cannot find every flaw, and independent researchers need a coordinated route for reporting what they find.
- **Status:** a proposal rather than an experiment. Its value lies in the structure it offers, and its recommendations have not been tested at scale.

### Earlier proposals

- **Coordinated flaw disclosure for machine learning.** A 2024 framework by Cattell, Ghosh and Kaffee adapted coordinated disclosure to machine learning and AI. It covered harms beyond security issues, which reflects the wider scope that AI reports require.
- **Outbound disclosure by an AI developer.** In June 2025 OpenAI published an outbound coordinated disclosure policy for vulnerabilities that its own systems find in third-party software. It argued that such policies will become necessary as AI becomes better at finding and fixing security flaws.

---

## The Disclosure Process

A disclosure for an AI flaw follows the same broad path as any other, with extra care in the early steps.

1. **Reproduce and record.** Confirm the flaw and record the exact conditions: model name and version, date, settings, and the inputs used.
2. **Classify the flaw.** Decide whether it is a security flaw, a safety failure, a misuse path or a quality problem, because each has a different route.
3. **Limit access to data.** Stop once the flaw is shown. Do not collect or retain other people's personal data beyond what is needed to demonstrate the problem.
4. **Report privately.** Use the vendor's published security contact, its bug bounty programme or a coordinating body. Say what was found, how to reproduce it and how serious it is.
5. **Agree a timeline.** The vendor acknowledges the report and sets a timetable for assessment and fixing.
6. **Mitigate.** The vendor may restrict a feature, change instructions, retrain, or add monitoring. The researcher checks that the mitigation holds against variants of the attack.
7. **Publish with judgement.** Share enough detail for defenders and users to act, without releasing a ready-made attack on systems still in use.
8. **Credit and inform.** Credit the researcher, and inform affected users or regulators where the law or the severity requires it.

**Figure 2.** A coordinated disclosure timeline for an AI flaw, from private report to public detail.

![Figure 2. A coordinated disclosure timeline for an AI flaw, from private report to public detail](fig-I11-timeline.svg)

### Choosing the channel

Not every finding goes to the same place. A simple routing decision helps to avoid both over-reporting and silence.

- **Security flaw affecting users' data or actions.** Use the security contact or bug bounty, and treat it as urgent.
- **Safety failure without a security breach.** Report to the developer's safety or product team, and keep a record of the failure.
- **Harm that depends on the user's choice.** Report to the developer with the context, and consider whether the harm needs wider public information.
- **Harm that could affect many people across the ecosystem.** Consider a coordinating body, so that several developers can be informed together.

**Figure 3.** A routing decision for an AI finding, from the first question about data or actions to the channel that should receive the report.

![Figure 3. A routing decision for an AI finding, from the first question about data or actions to the channel that should receive the report](fig-I11-routing.svg)

---

## Many Parties, One Flaw

AI products are assembled from several layers, and a flaw in one layer can affect all the layers above it. Disclosure must reach the party that can fix each part of the problem.

- **Model developer.** Controls the model's training, weights and default behaviour.
- **Application builder.** Writes the instructions, connects tools and decides what the product allows.
- **Hosting provider.** Runs the infrastructure and controls access, logging and security settings.
- **Deployer.** The organisation that uses the product with its own data and customers.
- **End users.** The people whose data or decisions may be affected, and who often cannot see the chain.

**Figure 4.** The parties in an AI product, and the layers at which a single flaw can be fixed.

![Figure 4. The parties in an AI product, and the layers at which a single flaw can be fixed](fig-I11-parties.svg)

> **Remember:** a report sent to the wrong party may be closed without action. Identify who controls the layer where the fix belongs, and copy the others who depend on it.

---

## Legal and Ethical Limits for Researchers

- **Terms of service.** Many AI services prohibit certain kinds of testing. Researchers who test within the terms, or under written permission, are in a safer position than those who do not.
- **Computer misuse law.** Unauthorised access to systems can breach criminal law in many countries, even where the aim is to help. Written scope and a safe harbour statement reduce that risk.
- **Personal data.** Finding that a system leaks personal data creates duties to limit exposure and to inform affected people where the law requires it.
- **Harmful content.** Researchers who test for harmful outputs may encounter disturbing material, and need limits and support.
- **Dual use.** A detailed, working attack can help defenders and attackers alike. Publication should be proportionate to the risk.

> **Watch out:** a safe harbour is only as strong as its wording. A clause that promises not to sue is weaker than one that states the scope of permitted testing, the reporting route and the handling of personal data.

---

## Case Study (illustrative): A Chatbot That Reveals Orders

- **Situation:** a retailer runs a customer-service assistant that can look up orders. A researcher testing it finds that a particular phrase makes the assistant list order numbers and delivery addresses belonging to other customers.
- **Problem:** the flaw exposes personal data at scale. The retailer's website has no security contact, and the team that runs the chatbot is not the team that handles security reports.
- **Diagnosis:** the flaw is a security issue, because it exposes personal data and the assistant can read records it should not disclose. The retailer's own assessment depends on whether the assistant's permissions are wrongly set or whether the model is ignoring them.
- **Actions:**
  1. The researcher stops testing, records the exact phrase and the conditions, and avoids collecting more customer data.
  2. The researcher reports privately, using a route found through the retailer's general contact page, and asks for a security contact.
  3. The retailer disables the order lookup for unauthenticated sessions, then fixes the permission check.
  4. The retailer and researcher agree a publication date after the fix is verified, and the retailer informs customers whose data was exposed, as data protection law requires.
**Figure 5.** The four stages of the chatbot case, from the first finding to the public note.

![Figure 5. The four stages of the chatbot case, from the first finding to the public note](fig-I11-chatbot-case.svg)

- **Result:** the fix is verified, the affected customers are informed, and the researcher is credited in a short public note that omits the working phrase.
- **Side effects and caveats:** the retailer's contact route was slow, and the researcher had to find the right person. The fix of the permission check was simpler than retraining the model would have been.
- **Lesson:** the biggest delay in disclosure is often finding the right person to receive the report. Publishing a security contact in advance shortens every later case.

---

## Case Study: An Outbound Disclosure Policy (2025)

- **Situation:** AI systems are becoming able to find security flaws in software that they did not write.
- **Problem:** if an AI system finds a flaw in a third party's product, the developer of the AI has to decide how to report it, to whom and when.
- **Actions:** in June 2025 OpenAI published an outbound coordinated disclosure policy describing how it would report vulnerabilities it finds in third-party software, and it argued that such a policy would become necessary as AI improves at finding and patching flaws.
- **Result:** the policy set out a public commitment to coordinated disclosure for a new source of reports. Its effect on practice across the industry is not yet measured.
- **Lesson:** as AI finds more flaws, the volume and speed of disclosure will increase, so process and capacity matter as much as the principle.

---

## Professional Mastery: Running a Disclosure Programme

### Building the basics

- **Publish a security contact.** Give a single, monitored route for reports, and say what it covers and how quickly it will respond.
- **Define scope.** State which kinds of AI flaw are in scope for security reports, which are safety reports and which are out of scope.
- **Publish safe harbour terms.** Say what testing is permitted, what is not, and how researchers are protected when they act in good faith.
- **Set response times.** Commit to acknowledging reports within a short period and to triaging them within a set time.
- **Agree severity.** Use a shared scale that considers what a flaw allows, how many users it affects and how easily it can be repeated.

### Running a case well

- **Keep records.** Record the report, the reproduction, the decision on severity and each change made.
- **Verify the fix.** Test the mitigation against variants of the original attack, and record what was tested.
- **Communicate with the reporter.** Keep the researcher informed of progress and of any delay, and explain decisions that affect publication.
- **Prepare the public note.** Describe the problem, the affected versions, the fix and the credit, and leave out working detail that would help attackers.

> **In practice:** the most useful measure of a disclosure programme is how long it takes from report to verified fix, and whether the same flaw returns. Both show whether the process works, not only whether reports arrive.

---

## Open Questions

- **How should the scope of an AI vulnerability be defined?**
  - Security and safety overlap, and the boundary is disputed. A clear definition helps researchers and vendors, but no shared one exists yet.
- **Who coordinates a flaw that spans several developers and hosts?**
  - Coordinating bodies have been proposed, but their mandate, funding and authority are not settled.
- **Does publishing attack detail help defenders more than it helps attackers?**
  - The answer depends on how many systems share the flaw and how quickly they can be fixed.
- **Can vendors cope with a rising volume of AI-found flaws?**
  - Maintainers of open-source software are already under strain from reports. AI-assisted discovery may add to that load.
- **Will safe harbours be written in a way that protects good-faith researchers?**
  - Proposals exist, but their legal effect varies between jurisdictions and has not been tested in many cases.

---

## Summary

- **Responsible disclosure** reports a flaw privately to those who can fix it, agrees a timetable and publishes once users are protected.
- **Coordinated vulnerability disclosure** adds the other parties to the agreement, which matters in AI products built from several layers.
- The practice grew from software security, through the CERT Coordination Center in 1988, and standards such as ISO/IEC 29147 and 30111 describe it.
- AI weakens the traditional assumptions: a fix may be retraining rather than a patch, the owner may be unclear, and the line between flaw and behaviour is blurred.
- Vulnerability kinds include prompt injection, jailbreaks, data leakage, malicious model artefacts and harmful behaviour without a breach, each with a different route and fix.
- A 2025 proposal by Longpre, Klyman, Narayanan and colleagues calls for standard flaw reports, a coordinating centre, bug-bounty-style programmes and safe harbours.
- OpenAI's June 2025 outbound policy shows that AI-found flaws will need coordinated handling as well.
- Researchers must respect terms, personal data and legal limits, and publication should be proportionate to the risk.
- A well-run programme has a published contact, clear scope, safe harbour terms, response times, severity rules and verified fixes.

---

## Self-Check

1. Define responsible disclosure and coordinated vulnerability disclosure, and say how they differ.
2. Why was the CERT Coordination Center significant for software security?
3. Explain why an AI system's fix may not be a patch, and what follows for verification.
4. Why is it difficult to decide who owns a flaw in an AI product?
5. Give one example each of prompt injection and a malicious model artefact, and say what fix each needs.
6. Why is a harmful output without a security breach hard to place in a disclosure process?
7. What did the 2025 proposal by Longpre, Klyman, Narayanan and colleagues recommend, and what is its evidence base?
8. What does the 2024 framework by Cattell and colleagues add that traditional software disclosure does not cover?
9. Name the steps of a disclosure process and say which one researchers most often skip.
10. In the chatbot case, why was limiting access to data an early step?
11. What makes a safe harbour weak, and what should a stronger one state?
12. A vendor closes a report saying the behaviour is "by design". What would you check before accepting or disputing that answer?
13. A company asks whether it should publish a detailed working attack on an AI system still in use. Judge the decision.

### Answer Key

1. Responsible disclosure reports a flaw privately, agrees a timetable and publishes once users are protected. Coordinated disclosure adds the vendor and other affected parties to the agreement on timing and content.
2. It helped coordinate responses to security incidents after the Morris worm, and it has since handled coordinated disclosure for many vulnerabilities, establishing the practice in software security.
3. A model may need retraining, changed instructions or new filters, and each change can alter behaviour elsewhere. Verification therefore has to test the behaviour against variants of the original attack, not just check that a specific fault is gone.
4. An AI product may combine a model from one developer, hosting from another and instructions from a third. A flaw can sit in any layer, so the party that can fix it may not be the one the researcher first contacts.
5. Prompt injection: hidden instructions in a web page change an assistant's action; the fix is to limit tool permissions and separate untrusted content from instructions. Malicious model artefact: a downloaded model file runs code when loaded; the fix is a safer format and removal of the artefact.
6. It may be a security flaw, a safety failure or a user's choice, and the boundary is disputed. Treating every such output as a security flaw overloads vendors, while excluding all of them leaves real harms without a route to repair.
7. It recommended standardised AI Flaw Reports, a Disclosure Coordination Center, bug-bounty-style programmes and legal safe harbours. The evidence base is a position analysis, and its recommendations have not been tested at scale.
8. It extends coordinated disclosure to harms beyond security issues, which reflects the wider scope of AI reports.
9. The steps are reproduce and record, classify, limit access to data, report privately, agree a timeline, mitigate, publish with judgement, and credit and inform. Researchers most often skip the careful limiting of data access, or they publish before agreeing a timeline.
10. Once the flaw is demonstrated, collecting more customer data increases the harm and the legal exposure. Limiting access protects the people whose data is exposed and keeps the researcher within the law.
11. A weak safe harbour is a promise not to sue without defining scope. A stronger one states what testing is permitted, the reporting route and how personal data encountered during testing will be handled.
12. Check whether the behaviour breaks a stated security or safety commitment, whether it exposes data or enables actions the user should not have, and whether the vendor's own documentation says the behaviour is intended. Dispute the answer if the behaviour allows harm the product claims to prevent.
13. Publishing a working attack on a system still in use would help attackers before the fix, so the decision should be to delay detail until mitigations are in place and to publish only enough for defenders to act. The case should be judged on the risk to users and on whether the system can be fixed quickly.

---

## Glossary

| Term | Meaning |
|---|---|
| Bug bounty | A programme that rewards researchers for reporting flaws in a system |
| Coordinated vulnerability disclosure | Disclosure in which the finder, vendor and others agree on the timing and content of reports and fixes |
| Disclosure timeline | The agreed sequence from private report to public detail |
| Dual use | A capability or piece of information that can help defenders and attackers alike |
| Malicious model artefact | A model file or component that runs unwanted code when loaded |
| Prompt injection | An attack that hides instructions in content a system reads, to override its intended behaviour |
| Safe harbour | A commitment, usually legal, not to pursue good-faith researchers who act within stated limits |
| Security contact | A published route for receiving vulnerability reports |
| Severity | A judgement of how serious a flaw is, based on what it allows and whom it affects |
| Vulnerability | A flaw that allows harm the system's owner has not agreed to accept |
