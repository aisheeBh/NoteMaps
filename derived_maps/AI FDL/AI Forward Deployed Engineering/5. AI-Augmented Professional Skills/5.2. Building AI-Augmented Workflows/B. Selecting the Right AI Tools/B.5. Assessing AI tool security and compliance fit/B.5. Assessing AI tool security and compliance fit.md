# B.5. Assessing AI tool security and compliance fit

A marketing analyst pastes a client's unreleased sales forecast into a free chat assistant to get a quicker summary. A project manager connects a meeting-transcription tool to a shared drive that holds personnel files. An engineer asks a coding assistant to debug a function that contains a live database password.

None of these people intended harm. Each one moved sensitive information into a system whose data handling, access rules and legal obligations nobody had checked. Security and compliance assessment exists to answer one question before the data moves: does this tool fit the sensitivity of the information it will touch and the rules the organisation must follow?

> **Definition — Security and compliance fit:** the degree to which an AI tool's handling of data, its access controls, its contractual commitments and its vendor assurance match the sensitivity of the information it will process and the legal and professional obligations that apply to it.

**Why it matters**

- A tool can be useful, cheap and easy to use and still be unacceptable for the data it will receive.
- Most exposure comes from ordinary use by well-meaning staff, not from attackers.
- Obligations attach to the organisation that owns the data, even when a third party runs the tool.
- Fixing a data leak after it happens is far more costly than checking the tool beforehand.
- Assessment decides the conditions of use: which data may enter, which accounts may be used and what must be logged.

---

## Where the Risk Actually Sits

### The three questions

Every security and compliance review reduces to three questions.

- **What data goes in?** The prompts, uploaded files, pasted text, connected sources and any metadata.
- **Where does it go and who can see it?** Storage location, processing location, staff at the vendor, subcontractors, logs and backups.
- **What is the vendor obliged to do, and how do you know?** Contract terms, certifications, audit reports and the scope of each.

> **Key point:** a tool is never "secure" or "insecure" in the abstract. It is secure or insecure **for a given class of data, in a given configuration, under given contract terms**.

### Data flows, not features

- **Input** — what users type, paste, upload or connect.
- **Processing** — the model call, any retrieval from connected sources, any tools the assistant can invoke.
- **Retention** — how long prompts, outputs, files and logs are kept, and whether deletion is possible.
- **Secondary use** — whether the vendor uses the data to improve its services, and whether that use can be switched off by contract or by configuration.
- **Output** — generated text that may reproduce confidential material, or be shared outside the organisation without review.
- **Telemetry** — usage metadata, which can still reveal projects, clients and people.

**Figure 1.** Where data enters, moves and can leak in a typical AI tool.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000

    U["User prompts, files and<br/>connected sources"]
    P["Model processing and<br/>any tool calls it makes"]
    R["Retention of prompts,<br/>outputs and logs"]
    V["Vendor staff and<br/>subcontractors (sub-processors)"]
    S["Secondary use<br/>e.g. service improvement"]
    O["Generated output<br/>shared beyond the team"]
    X1["Leak: confidential text<br/>pasted into a public account"]
    X2["Leak: connector grants<br/>access beyond the user's rights"]

    U ==> P ==> R
    P --> O
    R --> V
    R -.-> S
    U -- "no control over" --> X1
    P -- "over-broad access" --> X2

    class U core
    class P,R,V key
    class S detail
    class O key
    class X1,X2 caution
```

---

## Classifying the Data First

Security fit depends on the data before it depends on the tool. A useful classification has few levels, and each level has a rule about which tools may receive it.

- **Public** — already published; little harm from exposure.
  - *e.g.* a published product brochure.
- **Internal** — ordinary business material; exposure is embarrassing or costly but not reportable.
  - *e.g.* meeting agendas, internal process documents.
- **Confidential** — commercially sensitive or client-owned material under contract.
  - *e.g.* unreleased financial results, client designs, source code.
- **Regulated or restricted** — personal, health, financial-account or security-critical data subject to specific law or to strict professional duties.
  - *e.g.* identifiable employee records, patient notes, credentials.

> **Remember:** classify the **most sensitive item** a tool could receive, not the typical one. A tool approved for internal documents is not automatically approved for a file that happens to contain a single customer's bank details.

> **Watch out:** a tool that stores nothing may still transmit everything. "Does not retain data" and "may not receive the data" are different questions.

---

## Legal and Contractual Obligations

### Processor terms

When an organisation gives personal data to a service provider that processes it on the organisation's behalf, data protection law generally requires a written contract. Under the EU General Data Protection Regulation (GDPR), the contract must bind the processor to defined duties. Several features matter for AI tools.

- **Instructions** — the processor processes personal data only on documented instructions.
- **Sub-processors** — the processor may not add subcontractors without authorisation, and must pass the same obligations down to them.
- **Assistance** — the processor must help the controller meet its security, breach-notification and impact-assessment duties.
- **Deletion or return** — personal data must be returned or deleted at the end of the service, as the contract specifies.

> **Watch out:** the terms that govern a free personal account and an enterprise account are often different. Confirm which terms apply to the account staff will actually use.

**Data protection impact assessment**

- Under the GDPR, the duty to carry out a data protection impact assessment (DPIA) sits with the **controller** — the organisation that decides the purpose of the processing.
- The vendor's role is to support that assessment, not to replace it.
- A tool that profiles people, monitors them or processes sensitive categories of data may require one before use.

**Study card — the Italian data protection authority and a public chatbot (2023)**

- **Event:** on 31 March 2023 the Italian data protection authority (the Garante) imposed an immediate temporary limitation on the processing of Italian users' data by the provider of a public chatbot, and opened an inquiry. It cited a data breach reported on 20 March, in which user conversations and subscriber payment information were affected.
- **Stated concerns:** users were not given an information notice; there appeared to be no legal basis for the large-scale collection and processing of personal data used to train the algorithms; the chatbot's information did not always match facts; and children were not protected from inappropriate responses.
- **Lesson:** a regulator can restrict an AI service quickly. The reasons it gives form a checklist for a careful buyer: notice to users, a legal basis for training data, accuracy, and protection for young users.

### Regulation that is changing

**EU Artificial Intelligence Act**

- The Act applies in stages after it entered into force, and different kinds of obligation fall on different dates.
- The dates are not stated here. Confirm the staged timetable in the Official Journal text before relying on any of them.

> **Watch out:** a tool's vendor may describe a feature as "AI Act ready". That describes intent. The question is whether the buyer's own use falls into a regulated category and whether the vendor's documentation supports that use.

---

## Frameworks and Assurance Evidence

Assessment rests on evidence, not promises. Three kinds of evidence are common.

- **Management-system standards** describe how a provider governs AI risk over time.
- **Independent audit reports** test whether controls exist and work.
- **Self-attested questionnaires** record what the provider says, and are only as reliable as the verification behind them.

### Risk frameworks

**NIST AI Risk Management Framework** — the voluntary US framework is organised around four functions: **Govern**, **Map**, **Measure** and **Manage**.

- **Govern** — policies, accountability and culture for AI risk.
- **Map** — understanding the context, purposes and impacts of a system.
- **Measure** — testing and monitoring for identified risks.
- **Manage** — prioritising, treating and reviewing risks.

**NIST AI 600-1, the Generative AI Profile** — a companion to the framework for risks of generative AI.

- It identifies risks that are unique to, or made worse by, generative AI.
- It maps suggested actions for each risk to the four functions.
- It is voluntary guidance and does not replace the framework.
- It is a useful checklist of **questions to ask a vendor**, even where a buyer is not legally bound by it.

### Management-system standard

**ISO/IEC 42001** — a published standard. It specifies requirements for an AI management system and is certifiable by accredited third parties.

> **Key point:** a certificate covers a **scope**. Check which products, sites and processes it covers. A certified organisation may still offer a product outside that scope.

### Audit reports

**SOC 2** — an independent attestation report on a service provider's controls, assessed against published trust criteria.

- **Criteria:** the report covers the criteria chosen for the service. Read which ones are in scope.
- **Design-only reports:** test whether controls are designed appropriately at a single point in time.
- **Operating reports:** test whether controls operated effectively over a period.

> **Remember:** a design-only report is weaker evidence than an operating report for the same scope, because it shows the design of controls at one point, not their operation over time.

> **Watch out:** a report describes the controls the vendor chose to examine. Read the scope, the period, the exceptions and any **complementary user entity controls** — the controls the buyer must run itself.

### Security threats specific to language-model tools

Generative tools add risks that conventional software reviews may not cover.

- **Prompt injection** — instructions hidden in a document, web page or email that the assistant reads, causing it to act against the user's wishes.
  - Published risk lists for language-model applications include prompt injection. Check the current list from its publisher before quoting it.
  - Direct injection comes from the user's own input; indirect injection comes from content the assistant retrieves.
- **Excessive agency** — an assistant given tools that can send messages, change records or spend money, beyond what the task needs.
- **Sensitive information disclosure** — output that reproduces training data, another user's content or confidential context.
- **Insecure output handling** — generated text passed into another system without checks.

> **Watch out:** the defences against prompt injection are contested. Some practitioners rely on input filtering and limited permissions; others argue that the problem cannot be fully solved in current models. The practical response is to **limit what a compromised assistant can reach**, not to trust any single filter.

---

## Identity and Access

Most avoidable exposure is an access problem: the wrong people, or former employees, retain access.

- **Single sign-on (SSO)** — users authenticate through the organisation's identity provider rather than a separate password.
  - Standard protocols include OAuth 2.0, published as RFC 6749 in October 2012, and SAML.
- **Provisioning and deprovisioning** — automatic creation and removal of accounts.
  - The SCIM protocol (RFC 7644, September 2015) is a common standard for this.
- **Role-based access** — users see only the workspaces, connectors and data their role allows.
- **Connector permissions** — an assistant connected to a shared drive should inherit the **user's** permissions, not a broader service account.

> **Example (illustrative):** an assistant connected through a single service account can summarise any file in the drive for any user. Removing that account's broad rights restores the boundary the organisation already had.

---

## A Method for Assessment

### Step-by-step

1. **Define the use case.** Name the task, the users and the data classes it will touch.
2. **Classify the data.** Determine the most sensitive class the tool will receive.
3. **Map the data flows.** Use Figure 1 as a template: input, processing, retention, secondary use, output and telemetry.
4. **Set the requirement for each class.** Decide which classes are permitted, under which account type and configuration.
5. **Collect evidence.** Contract and data processing terms, sub-processor list, audit report with scope and period, security documentation, and answers to specific questions.
6. **Test the controls.** Verify SSO, logging, retention settings, deletion and connector permissions in a trial account, using dummy data.
7. **Decide and record.** Approve, approve with conditions, or reject. Record the reasoning, the evidence and a review date.

### Worked example (illustrative): a meeting-transcription tool

- **Use case:** summarising internal team meetings.
- **Data:** some meetings discuss client contracts, so the most sensitive class is **confidential**.
- **Requirements for confidential data:**
  - enterprise contract with processor terms;
  - no secondary use of content by default;
  - retention set to a defined period;
  - SSO with deprovisioning;
  - audit logs available to administrators.
- **Evidence collected:** processor terms (present), sub-processor list (present), audit report covering the product (present but for a period that ends eight months ago), SSO documentation (present).
- **Decision:** approve for internal meetings only. Exclude client-meeting recordings until a current audit report or a contractual commitment on retention is obtained.

> **Watch out:** the most common error is to approve a tool on the strength of its brand or its certificate, and then discover that the data class in use was never covered by it.

---

### Case study (illustrative): staff and a public chatbot

- **Situation:** a technology firm's staff had begun using a public generative AI chatbot for routine work.
- **Problem:** an engineer pasted confidential source code into the service to find a fault, and a colleague converted internal meeting notes into presentation material.
- **Diagnosis:** the tool was not technically broken. Staff had no clear rule about which data could enter an external service, and the account terms they used did not match the company's confidentiality duties.
- **Actions:** the firm restricted use of generative AI tools for confidential work and told staff not to enter company or personal information into them.
- **Result:** the episode shows a leak that required no attack at all.
- **Caveats:** this case is invented to show the mechanism; it does not describe a documented event.
- **Lesson:** the control that mattered most was a clear data rule and an approved route for sensitive work, not a technical block alone.

---

## Case Study (Illustrative): A Professional Services Firm Choosing a Writing Assistant

- **Situation:** a firm of about 120 consultants wants a writing assistant for proposals, reports and client correspondence.
- **Problem:** proposals contain client names, pricing and sometimes personal data about client staff. Two candidate tools look similar in a demonstration.
- **Diagnosis and actions:**
  1. The security lead classified proposals as **confidential** and client correspondence as **regulated** where it contains personal data.
  2. The team asked both vendors for processor terms, sub-processor lists and audit reports with scope and period.
  3. One vendor could show an operating report covering the product; the other offered a design-only report and a self-attested questionnaire.
  4. A trial was run with dummy client data, checking retention settings, deletion and whether administrators could see prompt logs.
  5. The team found that the second vendor's administrator logs did not record which user had submitted a prompt.
- **Result:** the first tool was approved for proposals with conditions: enterprise accounts only, SSO enforced, no client personal data in prompts.
- **Side effects:** consultants resented the restriction on personal data and started copying client details into a draft outside the tool; the firm responded with a template that replaces names with placeholders.
- **Lesson:** a control that users circumvent is not a control. Design the workflow so the safe path is also the easy path.

---

## Common Errors in Assessment

- **Trusting a badge.** A logo or certificate does not show which product, data class or period is covered.
- **Confusing training with retention.** A vendor may promise not to train on content but still keep it for thirty days or more.
- **Ignoring the connector.** Read access to a file store can be more consequential than the chat window itself.
- **Assessing the vendor and not the configuration.** The same product can be safe in an enterprise tenant and unsafe in a personal account.
- **Approving once and forgetting.** Terms, sub-processors and features change. Review them on a schedule and when the use case changes.

> **Mnemonic — "DIRECT":** Data class, In and out flows, Retention, Evidence, Controls, Terms.

---

## From Data Class to Decision

The decision follows the classification. Figure 2 shows the logic in the order it is usually applied.

**Figure 2.** Deciding which AI tool may receive which data.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    D["Classify the most sensitive data"]
    Q1{"Public or internal only?"}
    Q2{"Processor terms and<br/>enterprise account in place?"}
    Q3{"Current audit report covers<br/>this product and period?"}
    Q4{"SSO, deprovisioning and<br/>logs verified in a trial?"}
    A["Approve for the<br/>classes stated"]
    C["Approve with conditions<br/>and a review date"]
    R["Reject for this data class"]

    D ==> Q1
    Q1 -- "yes" --> Q2
    Q1 -- "no" --> R
    Q2 -- "yes" --> Q3
    Q2 -- "no" --> R
    Q3 -- "yes" --> Q4
    Q3 -- "no" --> C
    Q4 -- "yes" --> A
    Q4 -- "no" --> C

    class D core
    class Q1,Q2,Q3,Q4 key
    class A good
    class C accent
    class R caution
```

**Figure 3.** The governance functions that organise AI risk work.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000

    G["Govern<br/>policies, roles and accountability"]
    M["Map<br/>context, purpose and impacts"]
    E["Measure<br/>testing and monitoring"]
    N["Manage<br/>prioritise, treat and review"]
    D1["Applies to every tool,<br/>at approval and afterwards"]

    G ==> M ==> E ==> N
    N -.-> M
    G -.-> D1

    class G core
    class M,E,N key
    class D1 detail
```

**Figure 4.** Identity lifecycle for an AI tool account.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    J["Joiner<br/>account created by SSO"]
    R["Role assigned<br/>workspaces and connectors"]
    C["Change of role<br/>rights reviewed"]
    L["Leaver<br/>account removed promptly"]
    X["Orphaned account<br/>retains access"]

    J ==> R ==> C ==> L
    L -. "if removal fails" .-> X

    class J,R,C key
    class L good
    class X caution
```

**Figure 5.** Where the evidence of an AI vendor's controls comes from.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222

    S["Vendor claim"]
    Q["Self-attested questionnaire<br/>what the vendor says"]
    T["Design-only report<br/>design at one point in time"]
    Y["Operating report<br/>operation over a period"]
    M["Management-system certificate<br/>within its stated scope"]
    V["Verified in a trial<br/>with dummy data"]

    S ==> Q
    Q -.-> T
    T --> Y
    Y --> V
    M --> V

    class S muted
    class Q detail
    class T,M key
    class Y good
    class V core
```

---

## Open Questions

- **Can a vendor's "no training on your data" commitment be verified from outside?**
  - Contracts can promise it, but a buyer usually sees only documentation, not the system's internal data handling.
- **How should prompt injection be assessed?**
  - Defences are improving but are not settled; no buyer can yet test a tool against every indirect route an attacker might use.
- **Will AI-specific assurance standards become the norm for buyers?**
  - Management-system standards and audit reports exist, but their coverage of model-specific risks is still developing.
- **How will AI regulation apply to ordinary productivity tools?**
  - The answer depends on each use case, and classifications are still being clarified by regulators and courts.

---

## Summary

- **Security and compliance fit** = whether a tool's data handling, access controls, contract terms and vendor assurance match the sensitivity of the data and the obligations that apply.
- Start with the **data class**, using the most sensitive item a tool could receive; then map input, processing, retention, secondary use, output and telemetry.
- Processor terms under the GDPR require a written contract, controlled sub-processors and help with the controller's duties; the **controller** carries the impact-assessment obligation.
- The **EU AI Act** applies in stages; confirm current dates in the Official Journal text.
- The **NIST AI 600-1** profile addresses generative AI risks and can inform vendor questions; **ISO/IEC 42001** is a certifiable management-system standard.
- **SOC 2** reports cover criteria chosen for the service; an **operating** report is stronger than a **design-only** report for the same scope.
- Check the **scope and period** of every certificate and report, and the **complementary controls** the buyer must run.
- **Prompt injection** and excessive agency mean a compromised assistant must be limited in what it can reach.
- Verify SSO, deprovisioning, connector permissions and logs in a trial, using dummy data.
- Record each decision with its evidence, its conditions and a review date.

---

## Self-Check

1. Define security and compliance fit in one sentence, and explain why it depends on the data as well as the tool.
2. Why is a tool that "does not retain data" not necessarily safe for confidential material?
3. Name the three questions every security review answers and give one example of each.
4. Explain why the most sensitive item a tool could receive should set the classification.
5. What does the GDPR's processor contract need to cover, and why does sub-processing matter for AI tools?
6. Who carries the duty to carry out a data protection impact assessment, and what is the vendor's role?
7. Distinguish a design-only assurance report from an operating report, and state which gives stronger evidence for the same scope.
8. Why is a management-system certificate not enough on its own?
9. Describe prompt injection, distinguishing direct from indirect injection.
10. Explain why an assistant connected through a broad service account creates a risk even when the chat window looks safe.
11. In the worked example, why was the meeting tool approved only for internal meetings?
12. What lessons does the chatbot case offer about rules versus technical blocks?
13. A vendor says its product is "AI Act ready". List three questions you would ask before accepting that claim.
14. Design a review for a tool that will read client files. Specify the data class, the required evidence, the trial tests and the conditions you would impose.

### Answer Key

1. Security and compliance fit is how well a tool's handling of data, access controls, contract terms and vendor assurance match the sensitivity of the information and the duties that apply. It depends on the data because the same tool can be acceptable for public material and unacceptable for personal or client material.
2. Not retaining data limits one exposure, but the question is whether the data may be transmitted, who can see it in transit or in processing, and whether it is used for other purposes. A tool may receive everything and keep nothing, and that still counts as disclosure to a third party.
3. What data goes in (prompts, files, connected sources); where it goes and who sees it (storage, processing, staff, subcontractors, logs); what the vendor must do and how you know (contract, certification, audit report). Examples: pasted client text; a cloud region and a subcontracted host; an enterprise processor agreement and an operating report.
4. Controls are needed for the worst case. A tool approved for internal documents may still be unacceptable if a user can attach a file containing personal data, so the review must cover the most sensitive realistic input.
5. Written contract; processing only on instructions; no sub-processors without authorisation and flow-down of obligations; help with security, breach notification and impact assessment; deletion or return at the end. Sub-processing matters because an AI tool often calls other providers, and each one extends the chain of exposure.
6. The controller, meaning the organisation deciding the purpose of processing. The vendor supports the assessment by providing information and flagging where the processing may be high risk.
7. A design-only report tests the design of controls at one point in time; an operating report tests their operation over a period. For the same scope, the operating report is stronger because it shows controls working over time.
8. A certificate shows that an organisation's management system met a standard within a stated scope on the audit date. It may not cover the product, the data class or the processes the buyer will use, and it does not prove every control operates continuously.
9. Prompt injection is malicious instruction placed in input so the model acts against the user's intent. Direct injection comes from the user's own input; indirect injection arrives through content the assistant retrieves, such as a web page or an email. Indirect injection is harder because the user may never see the instruction.
10. The assistant then inherits the service account's reach, so a user's request, or an injected instruction, can read files that the user is not allowed to see. The fix is to pass the user's own permissions through.
11. Client-meeting recordings are confidential, and the vendor's audit report did not cover a current period, and retention had not been committed by contract. Approving only internal meetings limits the data to a class where the evidence is adequate.
12. Staff used an external service for confidential work because they had no clear rule and no approved route. Technical blocks alone do not tell staff what is allowed; rules with an approved alternative are needed alongside them.
13. Possible questions: which product, configuration and data classes does the claim cover? Is there an independent assessment, and what is its scope and period? What does the vendor commit to in the contract about data use, retention and sub-processors, and how is the buyer's own use classified under the regulation?
14. Data class: confidential or regulated, depending on content. Evidence: processor terms, sub-processor list, operating report covering the product and a recent period, SSO and logging documentation. Trial tests: dummy client files with SSO users, check that permissions match the user's rights, confirm logs record each access, confirm deletion. Conditions: enterprise account only; restricted connector scope; no regulated personal data unless a DPIA is complete; scheduled review.

---

## Glossary

| Term | Meaning |
|---|---|
| Complementary controls | Controls the buyer must operate itself for a vendor's report to hold. |
| Connector | An integration that lets an AI tool read from or write to another system. |
| Controller | The organisation that decides the purpose and means of processing personal data. |
| Data classification | Grouping data by sensitivity so that each group has a handling rule. |
| Data protection impact assessment | A structured assessment of risks to individuals from high-risk processing, owned by the controller. |
| Deprovisioning | Removing a user's account and access when they leave or change role. |
| Excessive agency | An AI system given more tools or permissions than a task needs. |
| Indirect prompt injection | Malicious instructions carried in content that the assistant retrieves. |
| ISO/IEC 42001 | A certifiable standard for an AI management system. |
| NIST AI 600-1 | The generative AI profile companion to the NIST AI risk management framework. |
| Processor | An organisation that processes personal data on behalf of a controller. |
| Prompt injection | Input crafted to make a model follow instructions that the user did not intend. |
| Secondary use | Use of data by a provider for purposes beyond delivering the service to the customer. |
| SOC 2 | An independent attestation report on a provider's controls against published trust criteria. |
| Sub-processor | A subcontractor engaged by a processor to process personal data. |
| Design-only report | An assurance report on the design of controls at one point in time. |
| Operating report | An assurance report on the design and operation of controls over a period. |
