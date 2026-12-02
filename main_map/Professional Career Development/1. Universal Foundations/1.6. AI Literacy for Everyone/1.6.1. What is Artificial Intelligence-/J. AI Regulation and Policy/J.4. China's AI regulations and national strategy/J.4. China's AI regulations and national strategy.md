# J.4. China's AI regulations and national strategy

Before a generative AI service can be offered to the public in China, its provider must, if the service can influence public opinion or mobilise the public, complete a security assessment and file its algorithm with the national internet regulator. Any AI-generated image, audio or video released through a Chinese platform must carry a visible label and a machine-readable label that the public cannot easily see. These requirements sit inside a national strategy that treats AI as a priority for economic growth and social governance.

China's approach is therefore not a single law. It is a sequence of targeted rules, each issued by the national internet regulator or with other agencies, and each building on the one before. Understanding it means understanding both the strategic ambition behind the rules and the mechanisms through which they are applied.

> **Definition — National AI strategy:** a government plan that sets goals, funding priorities and institutional roles for the development and use of AI across an economy and society.

> **Definition — Algorithm filing:** a requirement that a provider of a covered algorithmic or AI service submit information about the service and its algorithm to the regulator before it is offered to the public.

**Why it matters**

- **It is one of the most developed regulatory systems for generative AI.** Several rules that address content, labelling and filing have been in force since 2022 and 2023.
- **It shows how a state can combine industrial policy with content control.** The same instruments that promote AI development also set expectations for what it may produce.
- **It offers a practical case in regulating by filing.** Registration and assessment before launch differ from the risk-tier model of the EU and the disclosure-led approach of some US states.
- **It affects global supply chains.** Foreign companies that serve Chinese users must meet local filing, labelling and content requirements.
- **It is changing quickly.** Several instruments were issued or amended between 2022 and 2026, so a snapshot of the rules soon becomes out of date.

---

## Strategy before regulation

China's regulatory activity sits within a longer strategic commitment. The State Council's plan for a new generation of AI, published in 2017, set a goal for China to become a leading global AI innovation centre by 2030, and it linked AI to economic transformation, public services and national security. The plan was followed by industrial policies, research funding and the development of local AI clusters.

- **Strategy as direction.** The national plan set targets, but it did not itself impose duties on companies.
- **Regulation as control.** Rules later issued by the national internet regulator, the Cyberspace Administration of China (CAC), set binding duties for specific services.
- **Coordination.** Several ministries and regulators share responsibility, so a single service may be subject to rules from more than one authority.

> **Key point:** In China, strategy sets the ambition and the regulator defines the obligations. The two must be read together to understand why a rule was issued and what it is meant to achieve.

---

## The layers of rules

Chinese AI governance has been built in layers, each addressing a specific technology or risk.

**Figure 1.** Sequence of Chinese AI rules and strategy documents from 2017 to 2026, showing how each instrument built on the earlier ones.

![Figure 1. Sequence of Chinese AI rules and strategy from 2017 to 2026](fig-J4-timeline.svg)

### Algorithm recommendation rules (2022)

- **Scope:** algorithmic recommendation services, such as the systems that rank and push content on social platforms, search and shopping sites.
- **Duties:** providers must disclose the basic principles of their algorithms, allow users to turn off personalised recommendations, avoid discriminatory price differentiation, and not use algorithms to manipulate users or to create information that breaks rules.
- **Filing:** services with public-opinion or social-mobilisation attributes must file their algorithms with the CAC.
- **Significance:** these rules established the filing model that later rules extended to generative AI.

### Deep synthesis rules (2023)

- **Scope:** services that use deep learning or similar techniques to generate or edit text, images, audio, video and virtual scenes, including synthetic media.
- **Duties:** providers must verify users' real identities, obtain consent before editing a person's image or voice, label synthetic content where it could mislead the public, and maintain records.
- **Significance:** these rules addressed deepfakes and synthetic media before the generative AI measures, and they introduced identity verification as a condition of service.

### Interim measures for generative AI (2023)

- **Effective date:** 15 August 2023.
- **Scope:** generative AI services offered to the public in China.
- **Duties:** providers must uphold core socialist values, ensure that training data is lawful and that intellectual property and personal information are respected, take steps to improve the accuracy and reliability of outputs, and prevent discrimination. They must also label generated content and handle complaints.
- **Filing and assessment:** services with public-opinion or social-mobilisation attributes must complete a security assessment and file their algorithms with the CAC. The sources reviewed indicate that this requirement reaches most major generative AI providers.

> **Watch out:** The filing and assessment requirement is triggered by a service's capacity to influence public opinion or mobilise the public. Commentators disagree on how broadly that trigger applies in practice, so the official text and later CAC guidance should be checked for any specific product.

### Labelling measures (2025)

- **Issued:** in March 2025 by the CAC together with three other regulators.
- **Effective date:** 1 September 2025.
- **Scope:** text, images, audio, video and virtual scenes created by AI, as well as services that generate them.
- **Requirements:** explicit labels visible to users, and implicit labels embedded in file data through technical means that are not easily perceived by users. Providers must describe labelling methods in their user agreements. Platforms must check for labels and remind users to declare AI-generated content they publish.
- **Companion standard:** a mandatory national standard, GB 45438-2025, sets technical requirements that apply alongside the measures.

### The Cybersecurity Law amendment (2026)

- **Adoption:** on 28 October 2025, the National People's Congress Standing Committee adopted amendments to the Cybersecurity Law.
- **Effective date:** 1 January 2026.
- **AI provision:** the amendment includes, for the first time in the law, a general provision on AI. It states that the state supports basic AI research and key technologies, the building of training data and computing power infrastructure, the improvement of AI ethics norms, and the strengthening of risk monitoring and safety supervision.
- **Character:** commentators describe the provision as a framework rather than a complete regime. It sets principles that the more detailed rules are expected to implement.
- **Penalties and reach:** the amendment increases penalties and extends the law to certain conduct outside China that harms China's cybersecurity.

> **Remember:** The sequence runs from strategy (2017) to targeted rules on recommendation (2022), synthesis (2023), generative AI (2023), labelling (2025), and a statutory AI provision (2026).

---

## The filing and assessment pathway

For a generative AI service that falls within the scope of the rules, the path to public launch involves several steps.

**Figure 2.** The filing and assessment pathway for a generative AI service with public-opinion attributes, from development to public launch.

![Figure 2. Filing and assessment pathway for a generative AI service](fig-J4-filing-path.svg)

1. **Determine coverage.** The provider decides whether its service can influence public opinion or mobilise the public. This decision determines whether an assessment and filing are needed.
2. **Prepare the service documentation.** The provider describes the model, its training data sources, its safety measures and its intended uses.
3. **Complete the security assessment.** The provider tests the service against the content and safety requirements, and documents the results.
4. **File the algorithm.** The provider submits the required information to the CAC, which publishes batch lists of filed services.
5. **Launch and monitor.** After filing, the provider must keep the service within its filed description, handle complaints, and update the filing when the service changes significantly.

> **In practice:** Providers often run pre-launch testing with a set of content prompts that reflect the rules, keep records of each test, and update the filing whenever a model or product changes materially.

---

## Labelling in two layers

The labelling rules require two kinds of label. Their purpose differs, and their technical design differs too.

**Figure 3.** The explicit and implicit labels required for AI-generated content, and who sees each one.

![Figure 3. Explicit and implicit labels for AI-generated content](fig-J4-labels.svg)

- **Explicit labels** are visible to users, such as a text note, an icon, or a line of wording on an image or video. They inform the viewer directly that content was generated by AI.
- **Implicit labels** are data embedded in the file through technical methods, such as metadata or a hidden watermark. They help platforms and authorities identify the origin of content when a visible label has been removed.
- **Platform duties.** Content platforms must check whether labels are present, and must remind users who publish AI-generated content to declare it.
- **User duties.** Users who publish AI-generated content must declare it when the platform requires them to.

> **Watch out:** An implicit label can be lost when a file is copied, compressed or screenshotted. The rules therefore treat it as one part of a system, not as a guarantee of provenance.

---

## Content and safety requirements

The Chinese rules set content expectations that go beyond the typical safety duties in other jurisdictions.

- **Core values.** Providers of generative AI must adhere to socialist core values, and must prevent the generation of content that endangers national security, undermines national unity, or spreads false information.
- **Training data.** Training data must come from lawful sources, respect intellectual property and personal information, and be screened to remove unlawful content.
- **Accuracy and reliability.** Providers must take measures to improve the accuracy and reliability of outputs, and must not discriminate by ethnicity, belief, nationality, region, sex, age, profession or health.
- **Complaints.** Providers must establish channels for complaints and respond within a set period.
- **Safety standards.** The national standards body, operating within the regulator's framework, develops technical standards for safety testing and labelling.

> **Key point:** Chinese content requirements are framed around political and social stability as well as individual harm. Comparing them with the harm-based approach of the EU Act shows how the same technology can be governed by different priorities.

---

## Enforcement and the role of campaigns

Enforcement combines routine supervision with periodic campaigns.

- **Routine supervision.** The CAC and local cyberspace offices review filings, check services and require corrections.
- **Campaigns.** The regulator runs time-limited campaigns to address specific problems. A campaign launched in 2025 focused on AI-generated misinformation and misuse of synthetic media.
- **Penalties.** Violations can result in warnings, orders to correct, suspension of services, and fines, with the amended Cybersecurity Law raising the maximum penalties.
- **Platform responsibility.** Platforms are often the main point of enforcement, because they are easier to supervise than individual users.

> **Watch out:** The campaign model can produce bursts of enforcement followed by quieter periods. Providers should not treat a quiet period as a sign that the rules have lapsed.

---

## Standards and non-binding frameworks

Beyond binding rules, Chinese bodies issue standards and frameworks that shape practice.

- **Technical standards.** The national technical committee for AI standards, known as TC260, develops standards on security, testing and labelling.
- **AI Safety Governance Framework.** A framework first issued in 2024 was updated in September 2025 by TC260 with the national computer emergency response centre. Commentators describe the second version as more detailed, with a risk-grading rubric for sector regulators to adapt. It is not a binding regulation.
- **International positions.** In July 2025, at the World Artificial Intelligence Conference in Shanghai, China published a Global AI Governance Action Plan that calls for risk assessment, targeted prevention and support for multilateral mechanisms under the United Nations.

> **Remember:** Standards and frameworks are often the first place where a principle is turned into a test. Binding rules then refer to them.

---

## Comparing the main Chinese rules

The following table compares the main binding rules on the attributes that matter to a provider.

| Rule | Effective | Main scope | Filing or assessment | Labelling |
|---|---|---|---|---|
| Algorithm recommendation provisions | 1 March 2022 | Recommendation and personalisation services | Filing for services with public-opinion attributes | Not the main focus |
| Deep synthesis provisions | 10 January 2023 | Synthetic text, image, audio and video services | Identity verification and record-keeping | Labels where content could mislead |
| Generative AI interim measures | 15 August 2023 | Public-facing generative AI services | Security assessment and filing for covered services | Labels generated content |
| Labelling measures and standard | 1 September 2025 | All AI-generated content and services | Not the main focus | Explicit and implicit labels |
| Cybersecurity Law amendment | 1 January 2026 | Cybersecurity, including a general AI provision | Not a filing rule | Not the main focus |

> **Watch out:** Effective dates are drawn from the official texts as commonly reported. Providers should confirm them against the current official publications before relying on them.

---

## Case study (illustrative): an image generator entering the Chinese market

- **Situation:** a company based abroad wants to offer an image generator to users in China. The generator can produce realistic images of public events.
- **Problem:** the product may fall within the generative AI measures, must label its outputs, and must be assessed before public launch if it has public-opinion attributes. Its training data must be checked for lawful sourcing and personal information.
- **Diagnosis:**
  1. The company decides that the product can influence public opinion, so an assessment and filing are required.
  2. It finds that its training data includes images that were not licensed for this use.
  3. It has no explicit label or implicit label for outputs.
- **Actions:**
  1. It audits the training data and removes or licenses the disputed sources.
  2. It builds explicit and implicit labelling into the output pipeline and describes the method in the user agreement.
  3. It prepares a security assessment, tests the product against content prompts, and files with the regulator before launch.
  4. It sets up a complaints channel and a monitoring process.
- **Result:** the launch is delayed by several months, but the company can show documented compliance.
- **Lesson:** the pathway from filing to launch is where many foreign providers find the most work, especially around data sourcing and labelling.

---

## Open Questions

- **Will China adopt a comprehensive AI law?**
  - The sources reviewed show a set of targeted rules and a framework provision. Whether a comprehensive statute follows is unresolved.
- **How will the public-opinion trigger be interpreted?**
  - The breadth of the filing requirement determines how many services are covered.
- **Will implicit labels be effective in practice?**
  - Technical labels can be removed, so their reliability depends on platform and tool design.
- **How will content rules and innovation be balanced?**
  - Strict content expectations may slow the development of some applications while supporting trust in others.
- **How will foreign providers be treated under the amended law?**
  - The extended reach of the Cybersecurity Law raises questions about enforcement against overseas conduct.

---

## Summary

- **China's AI governance combines a national strategy with targeted rules** issued by the CAC and other regulators.
- **The 2017 national plan** set ambitions for AI leadership by 2030 without imposing direct duties.
- **Targeted rules** cover recommendation algorithms (2022), deep synthesis (2023), generative AI (2023), labelling (2025), and a general AI provision in the Cybersecurity Law (2026).
- **Filing and security assessment** are central for public-facing generative services with public-opinion attributes.
- **Labelling** requires explicit labels for users and implicit labels in file data.
- **Content requirements** emphasise socialist core values, lawful training data and non-discrimination.
- **Enforcement** combines routine supervision with campaigns, and penalties rose under the 2026 amendment.
- **Standards and non-binding frameworks** shape practice, including the 2025 safety framework and the Global AI Governance Action Plan.

---

## Self-Check

1. Explain the difference between a national AI strategy and a targeted regulatory rule in the Chinese context.
2. Describe the purpose of the 2017 national plan and why it did not impose direct duties.
3. What did the 2022 algorithm recommendation rules require, and why did they matter for later rules?
4. What identity and consent duties did the deep synthesis rules introduce?
5. When does the filing and security assessment requirement apply to a generative AI service?
6. Distinguish explicit and implicit labels, and explain why both are required.
7. Why might an implicit label fail in practice, and what does that imply for platforms?
8. How do the content requirements for generative AI differ in emphasis from a harm-based approach?
9. Describe how enforcement combines routine supervision and campaigns, and why a provider should not treat quiet periods as safe.
10. What is the status of the AI Safety Governance Framework, and how do standards relate to binding rules?
11. An overseas firm plans a chatbot for Chinese users. List the steps it should take before launch.
12. Compare the filing model with the risk-tier model of the EU AI Act. What does each assume about where risk is controlled?
13. Explain why a single product may fall under several Chinese rules at once.

### Answer Key

1. A national strategy sets goals, funding priorities and institutional roles, but does not itself bind companies. A targeted rule is a binding instrument that sets duties for a specific service or technology. In China the strategy gives direction, and the rules define what providers must do.
2. The 2017 plan set a goal for China to become a leading AI innovation centre by 2030 and linked AI to economic transformation and public services. It did not impose direct duties on companies because it was a policy direction rather than a regulation.
3. The 2022 rules required providers to disclose the basic principles of their algorithms, allow users to turn off personalised recommendations, avoid discriminatory price differentiation, and not use algorithms to manipulate users. Services with public-opinion attributes had to file with the CAC. The filing model was later extended to generative AI.
4. Providers had to verify users' real identities, obtain consent before editing a person's image or voice, label synthetic content where it could mislead the public, and maintain records.
5. It applies to generative AI services offered to the public in China that can influence public opinion or mobilise the public. Commentators say this reaches most major providers, though its breadth should be checked against the official text.
6. Explicit labels are visible to users and tell them that content is AI-generated. Implicit labels are embedded in file data through technical methods and help identify origin when visible labels are removed. Both are required because each serves a different audience and purpose.
7. Implicit labels can be lost when files are copied, compressed or screenshotted. Platforms should therefore treat them as part of a system, checking for labels, reminding users to declare content, and not assume that the absence of a label means content is human-made.
8. Chinese rules emphasise political and social stability, including adherence to socialist core values and the prevention of content that endangers national unity, as well as individual harms such as discrimination. A harm-based approach focuses mainly on specific risks to people's health, safety and rights.
9. Routine supervision involves review of filings and service checks by the CAC and local offices. Campaigns are time-limited efforts against specific problems. Enforcement may come in bursts, so a quiet period does not show that rules have lapsed.
10. The AI Safety Governance Framework, updated in September 2025 by TC260 and CNCERT-CC, is not binding. Standards set technical requirements, and binding rules often refer to them, so standards can make a principle testable.
11. The firm should determine whether its service falls within the generative AI rules and whether it has public-opinion attributes, audit its training data for lawful sourcing, build explicit and implicit labelling, prepare a security assessment, test its content safeguards, file the algorithm with the regulator, and set up complaints handling and monitoring.
12. The filing model assumes that risk is controlled by registering services and assessing them before launch, with the regulator holding information about each covered service. The EU risk-tier model assumes that risk is controlled by classifying uses and imposing duties proportionate to their level of risk, with conformity assessment for the highest tier.
13. A chatbot may be a generative AI service subject to the interim measures, may need labelling under the labelling measures, may involve recommendation features covered by the algorithm rules, and may be subject to the Cybersecurity Law's general provisions, so several sets of obligations apply together.

---

## Glossary

| Term | Meaning |
|---|---|
| Algorithm filing | A requirement to submit information about a covered algorithm or AI service to the regulator before public launch. |
| Cyberspace Administration of China | The national internet regulator that issues and enforces many AI rules. |
| Explicit label | A visible notice that content was generated or altered by AI. |
| Implicit label | A machine-readable marker embedded in file data that identifies AI-generated content. |
| Public-opinion attributes | The capacity of a service to influence public opinion or mobilise the public, which triggers assessment and filing. |
| Security assessment | A pre-launch review of a generative AI service against content and safety requirements. |
| TC260 | The national technical committee for AI standards, which develops standards and frameworks for AI safety. |
