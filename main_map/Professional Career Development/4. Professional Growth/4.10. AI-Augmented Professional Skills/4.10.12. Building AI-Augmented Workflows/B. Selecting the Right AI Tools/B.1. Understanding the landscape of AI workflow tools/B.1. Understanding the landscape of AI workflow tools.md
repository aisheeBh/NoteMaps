# B.1. Understanding the landscape of AI workflow tools

A proposal writer opens a shared drive and finds a chat assistant bookmarked in the browser, a "summarise" button in the word processor, a transcription add-on for video calls, an automation service that routes incoming web forms, and a coding assistant that an engineer installed last month. All five are called AI tools, yet they differ in what they act on, where the data travels, who pays for them and who answers when something goes wrong. Choosing well starts with seeing that variety clearly.

> **Definition — AI workflow tool:** software that uses an AI model to perform, assist with or route one or more steps of a recurring piece of work, such as drafting, summarising, searching, coding, classifying or triggering an action.

**Why the landscape matters**

- A tool is usually bought for one headline capability but ends up doing several things.
- Tools in different categories fail in different ways, so each category needs different checks.
- Categories change more slowly than products. Vendors add, rename and bundle features quickly, so this subject is described through categories and the criteria for placing a tool in one, not through brand names or feature lists.
- An organisation that cannot describe what its tools do cannot govern them, budget for them or measure their value.

> **Key point:** before comparing tools, place each one in a category. Most poor purchasing decisions come from comparing a tool with the wrong kind of alternative.

---

## The building blocks behind every tool

Almost every AI workflow tool is assembled from the same few parts. Knowing the parts makes it easier to see what a tool can and cannot do.

### Foundation models

> **Definition — Foundation model:** a large AI model trained on very broad data, which can then be used, with or without further adaptation, for many different tasks.

- **What it provides:** the language, image or code ability that the rest of the tool relies on.
- **How it is reached:**
  - through a chat window, where a person types and reads replies;
  - through an application programming interface (API), where software sends requests and receives output automatically.
- **Why it matters:** the choice of model affects output quality, speed, the amount of material it can consider at once, the price structure and the location where processing takes place.
- **Watch out:** two tools that look identical on the surface can run on different models, and the vendor may change the model without much notice.

### General-purpose assistants

- **What they are:** applications whose main purpose is an open-ended conversation with a model.
- **Typical uses:** drafting, rewriting, explaining, brainstorming, reviewing a document, answering questions about pasted material.
- **Typical strength:** very flexible; no set-up of workflow required.
- **Typical weakness:** the person must supply the context, check the result and move it into other systems by hand.

### Embedded assistants

- **What they are:** AI features built into software the organisation already uses, such as word processors, spreadsheets, email clients, customer relationship systems, helpdesks and development environments.
- **Typical uses:** summarising a thread, suggesting a formula, drafting a reply inside a ticket, generating a meeting summary from a recording.
- **Typical strength:** the data is already where the work happens, so little copying is needed.
- **Typical weakness:** the features are limited to what the host product allows, and changes are controlled by the host vendor.

### Workflow automation and orchestration

- **What they are:** services that connect applications, move data between them, and trigger steps when a condition is met. An AI model can be one step in such a chain.
- **Example chain:** an incoming form arrives; a model classifies the request; a rule routes it to the right queue; a record is created; a reply is drafted for approval.
- **Typical strength:** repeatable, auditable and easy to monitor when every step is logged.
- **Typical weakness:** each connection is a point of failure, and a wrong classification early in the chain is carried forward silently.

### Agentic tools

> **Definition — Agent (AI agent):** a system that, given a goal, plans a sequence of steps, calls tools such as search, file access or software actions, observes the results and decides what to do next, usually over several turns.

- **What distinguishes them:** the actions have side effects. A drafted email is only text until someone sends it; an agent may send it.
- **Why the label is contested:** forecasters have predicted that a substantial share of agentic AI projects will be cancelled within a few years, citing cost, unclear value and weak risk controls. The term "agent washing" describes relabelling conventional automation as agentic AI. These are forecasts rather than measured outcomes, so they are a warning about claims, not a settled finding.

### Vertical tools

- **What they are:** tools designed for one profession or industry, such as contract drafting for lawyers, clinical documentation for clinicians, reconciliation for finance teams or test generation for software teams.
- **Typical strength:** vocabulary, templates and rules fit the profession, and the vendor may hold domain-specific evaluation data.
- **Typical weakness:** the tool may cover only one task in a professional's week, and its regulatory status can differ from that of general tools.

**Figure 1.** Six categories of AI workflow tool, from the underlying model to profession-specific products.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    M["Foundation models<br/>trained on broad data"]
    A["General-purpose assistants<br/>open-ended conversation"]
    E["Embedded assistants<br/>inside existing software"]
    W["Workflow automation<br/>connects apps and triggers steps"]
    G["Agentic tools<br/>plan and act over several steps"]
    V["Vertical tools<br/>built for one profession"]
    M ==> A
    M ==> E
    M ==> W
    M ==> G
    W -- "can call" --> G
    E -.-> V
    A -.-> V
    class M core
    class A,E,W key
    class G caution
    class V accent
```

### A comparison of categories

The table compares the categories on the four questions that matter most at the start of an evaluation.

| Category | Typical work it touches | Main data question | Main failure to watch |
|---|---|---|---|
| General-purpose assistant | Free text, pasted documents | What is pasted, and is it retained? | Plausible but unchecked text leaves the desk |
| Embedded assistant | Records and documents already in the host product | Which data is sent to the model, and where? | Features behave differently across product tiers |
| Workflow automation | Forms, tickets, messages, records | Which systems receive each piece of data? | Early misclassification passes silently downstream |
| Agentic tool | Multi-step actions in several systems | What can it change without approval? | Errors compound across steps |
| Vertical tool | Profession-specific documents and decisions | Which regulations apply to the output? | Narrow scope mistaken for complete coverage |

---

## Placing a tool in the landscape

Placement is a short procedure. It can be done in an hour for a single tool and is a useful first step before any trial.

1. **Name the work.** Write one sentence describing the job the tool is meant to help with, not the feature it advertises.
2. **Identify the input.** Free text, code, files, customer records or live system data.
3. **Identify the output and who sees it.** Text for a person to read, a change in a record, a message sent to someone outside the organisation.
4. **Decide whether a person approves each action.** If yes, the tool is an assistant. If the tool acts without approval, it is closer to an agentic or automated category.
5. **Check which systems it connects to.** Each connection widens the set of things that can go wrong and the set of permissions that must be reviewed.
6. **Record the model and hosting arrangement.** Ask which model is used, whether it can change, and where processing happens. The answers are often in the vendor's documentation, and they should be dated when recorded.
7. **Assign a category and a risk level.** Use the table above to choose the category, and then decide how much review the output needs.

**Figure 2.** A placement procedure that sorts a tool by what it touches and whether a person approves its actions.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S["Name the work in one sentence"]
    Q1{"Does the output only<br/>go to a person to read?"}
    Q2{"Does a person approve<br/>each action?"}
    Q3{"Does it write to other<br/>systems or send messages?"}
    A1["Assistant category<br/>review the text before use"]
    A2["Assisted automation<br/>log every action"]
    A3["Autonomous category<br/>restrict permissions and monitor"]
    R["Record the model, hosting<br/>and data path with a date"]
    S --> Q1
    Q1 -- "yes" --> A1
    Q1 -- "no" --> Q2
    Q2 -- "yes" --> A2
    Q2 -- "no" --> Q3
    Q3 -- "yes" --> A3
    A1 --> R
    A2 --> R
    A3 --> R
    class S key
    class A1 good
    class A2 key
    class A3 caution
    class R core
```

---

## The adoption context

Tools are not chosen in a vacuum. A landscape is shaped by how many people already use AI in their work and by how they use it.

**Study card — repeated national surveys of workplace AI use (2023 to 2026)**

- **Design:** recurring surveys of employees who report how often they use AI in their work. Each reading is a snapshot of different people, not a tracking of the same individuals.
- **Results:** the share of workers reporting any use has risen steadily since 2023, and a smaller share report daily use.
- **Conclusion:** the rise is strongest in roles that write, research and organise information, so the general-purpose and embedded categories matter most for knowledge work.
- **Caveats:** these surveys measure self-reported use, not productivity, and the exact figures should be taken from the publishing organisation's own report before they are quoted.

> **Watch out:** a survey share of users says nothing about which tools they use or whether the use is sanctioned. Two organisations with the same headline adoption can have very different tool landscapes.

### Unsanctioned tools

> **Definition — Shadow AI:** the use of AI tools by employees without the knowledge or approval of the organisation responsible for their data and systems.

- **Why it happens:** approved tools are slow to arrive, the approved tool is weaker than a free one, or the person does not think of their use as a policy question.
- **What it changes in the landscape:** the official inventory is incomplete, so categories must be checked against actual use, not only against purchasing records.
- **Scale:** recent workplace surveys report that some employees knowingly break their organisation's AI rules, most often by using tools still under review.
- **Cost signal:** breach-cost analyses have linked high levels of shadow AI to higher costs when a breach occurs. The size of the difference depends on the baseline used, so it should be checked against the primary report before any figure is quoted.

---

## Case study (illustrative): Auditing a firm's tool stack

- **Situation:** Northfield Advisory (illustrative), a 300-person professional services firm, decided to reduce spending on software after a year of informal experiments.
- **Problem:** nobody knew how many AI tools were in use. The IT inventory listed four; a short staff survey revealed seventeen (illustrative figures).
- **Diagnosis and actions:**
  1. The team listed each tool and placed it in a category using the procedure above.
  2. They found six tools doing the same job: meeting summaries, drafting and document search were each covered by two or three products.
  3. Four tools handled client documents without a data agreement in place.
  4. One automation tool had been connected to the client relationship system with write permissions that the IT team had not approved.
  5. The firm kept two general assistants, switched to the embedded features of its existing office software for summaries, suspended the unapproved automation, and paused an agent pilot pending a review of its permissions.
- **Result:** the number of tools fell from seventeen to six, and the firm had a dated record of each tool's category, data path and approver (illustrative figures).
- **Side effects and caveats:** staff who had relied on one of the removed tools lost time during the transition. The firm had to explain its reasons, or people returned to their old habits.
- **Lesson:** a landscape audit is cheaper than a breach, but it works only when it is based on what people actually use, not on what was purchased.

**Figure 3.** The audit sequence in the illustrative case, from the official inventory to a shorter approved list.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    I["Official inventory<br/>four tools listed"]
    S["Staff survey<br/>seventeen tools found"]
    M["Classify each tool<br/>placement questions"]
    D["Remove duplicates<br/>six tools doing one job"]
    P["Suspend unapproved<br/>connections and permissions"]
    A["Approved list<br/>six tools with dated records"]
    I ==> S
    S ==> M
    M ==> D
    D ==> P
    P ==> A
    class I detail
    class S key
    class M key
    class D key
    class P caution
    class A good
```

---

## Worked example: classifying one tool

A team wants to add a meeting-summary service to its calls.

1. **Name the work:** "produce a written summary of each internal call that the team can correct and file."
2. **Identify the input:** a recording and a transcript of colleagues' speech.
3. **Identify the output and who sees it:** text read by the attendees, then stored in a shared folder.
4. **Approval:** a person reads and edits the summary before it is filed. No action leaves the team's systems.
5. **Connections:** the service connects to the calendar and the shared folder. Write permission is limited to the folder.
6. **Model and hosting:** the vendor names the model family in its documentation, but says the model may change; the data processing location is recorded in the contract.
7. **Category:** an embedded or general assistant with a human approval step, so the review is about accuracy and confidentiality rather than permissions.

> **Example:** the same service, if configured to email the summary to external clients automatically, would move into the autonomous category, because its output would leave the organisation without approval.

> **Watch out:** the wording "can summarise" in a product description says nothing about permissions or approval. The placement depends on the configuration in use.

---

## Mastery: what experienced practitioners look for

Experienced evaluators treat a category as a set of design decisions rather than a set of features.

- **Separate capability from exposure.** A tool may be very capable but expose the organisation to data or permission risks that the category implies.
- **Track the cost of the review.** An assistant that writes quickly but produces text that needs close checking may save less time than it appears to.
- **Watch the boundaries of automation.** Each connection to another system is a decision about trust. Experienced teams keep the number of connections small and each one visible.
- **Expect change.** Model providers, host products and automation services update their features often. A placement recorded with a date is more useful than an assumption carried forward after the product has changed.
- **Be wary of labels.** When a category name is used as a marketing claim, the placement should be checked against the observable behaviour of the tool in a test.

> **In practice:** teams that run a short placement exercise every quarter tend to find duplicated tools and unexpected permissions sooner than teams that review only at purchase.

**Figure 4.** A landscape audit as a repeating loop, comparing what was bought with what people actually use.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    P["Purchasing records<br/>what was bought"]
    O["Observed use<br/>what people actually open"]
    C["Categorise each tool<br/>using the placement questions"]
    G["Assign an owner<br/>and a data path"]
    D{"Is there a gap between<br/>records and use?"}
    X["Bring unsanctioned use<br/>into review"]
    K["Keep a dated record<br/>and repeat each quarter"]
    P --> O
    O --> C
    C --> G
    G --> D
    D -- "yes" --> X
    D -- "no" --> K
    X --> K
    class P,O key
    class C detail
    class G core
    class D accent
    class X caution
    class K good
```

---

## Buy, configure or build

Once a category is chosen, an organisation still decides how the capability reaches its people. There are three broad routes, and most organisations use a mixture.

- **Buy a finished tool**
  - The vendor maintains the model, the interface and most of the security arrangements.
  - The organisation accepts the vendor's roadmap, its data terms and its pace of change.
  - This is the fastest route, and the risk lies mainly in what the contract allows the vendor to do with data.
- **Configure an existing assistant or embedded feature**
  - The organisation sets instructions, templates, connectors and permissions inside a product it already has.
  - It is cheap to start, and most of the decisions concern configuration rather than purchase.
  - The risk is that configuration changes made by one team quietly alter what the tool does for everyone.
- **Build on a model interface**
  - The organisation writes its own application that calls a model through an application programming interface and controls the prompts, logging and data path.
  - This gives full control, but the organisation then carries the engineering, evaluation and maintenance work, including updating prompts when the underlying model changes.

**Figure 5.** Choosing a route for a capability: buy, configure or build, depending on data path and control.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    S["A capability is needed"]
    Q1{"Does the work touch data<br/>that must stay on a controlled path?"}
    Q2{"Does a standard product<br/>cover the step?"}
    Q3{"Can settings and permissions<br/>meet the requirement?"}
    B1["Buy a finished tool<br/>review the data terms"]
    C1["Configure an existing product<br/>log every change"]
    BD["Build on a model interface<br/>own the evaluation and upkeep"]
    R["Record the decision, the data path<br/>and the named review owner"]
    S --> Q1
    Q1 -- "no" --> Q2
    Q1 -- "yes" --> Q3
    Q2 -- "yes" --> B1
    Q2 -- "no" --> Q3
    Q3 -- "yes" --> C1
    Q3 -- "no" --> BD
    B1 --> R
    C1 --> R
    BD --> R
    class S core
    class Q1,Q2,Q3 key
    class B1 good
    class C1 detail
    class BD accent
    class R core
```

> **Watch out:** building is not automatically cheaper than buying. The cost of evaluating and maintaining a bespoke workflow over time is frequently underestimated, because the model and its surrounding services keep changing.

> **In practice:** a common arrangement is to buy a general-purpose assistant for everyday drafting, configure the embedded features of existing software, and build a thin, logged integration only for the one workflow where the organisation needs control over every step.

---

## Open Questions

- **Will embedded assistants absorb most standalone tools?**
  - Host products are adding AI features quickly, which could make separate tools redundant. It is unclear whether bundled features will match specialised tools on quality.
- **How reliable will multi-step agents become across organisational boundaries?**
  - Forecasts of cancellation and of growth both exist. Reliable evidence on failure rates in real deployments is still limited.
- **Can self-reported adoption be trusted?**
  - Surveys depend on respondents knowing and reporting their own tool use. Shadow use is hard to measure without logs.

---

## Summary

- An **AI workflow tool** uses a model to perform, assist with or route a step of recurring work.
- Tools are built from **foundation models** and are delivered as **general-purpose assistants**, **embedded assistants**, **workflow automation**, **agentic tools** or **vertical tools**.
- Categories are more durable than products, so placement uses **questions about input, output, approval and connections**.
- **Adoption** is high and rising, but usage is often outside approved channels, so the **inventory** must be checked against actual use.
- Forecasts of **agent cancellations** and reports of **shadow AI costs** are useful warnings about claims and governance, not settled measurements.

---

## Self-Check

1. In one sentence, define an AI workflow tool and name the work it does.
2. What are the four parts that almost every tool combines, and which part determines the underlying output quality?
3. How does an embedded assistant differ from a general-purpose assistant in where the data already is?
4. Why does an automation chain make an early error more dangerous than a single assistant's error?
5. What distinguishes an agentic tool from an assistant that drafts text?
6. Why is "agent washing" a concern when buying a tool?
7. Walk through the placement procedure for a tool that drafts replies to customer emails and sends them automatically after a delay.
8. A tool produces accurate summaries, but its output is shared with external partners without review. Which category applies, and what would you change first?
9. Why can a survey of adoption rates be misleading for a purchasing decision?
10. An organisation has a list of purchased tools but no record of what staff use. What is the first audit step, and why?
11. A vendor says its product is "fully autonomous". What evidence would you ask for before placing it in a category?
12. Two teams buy the same general-purpose assistant. One restricts its use to internal drafting and the other connects it to client records. Explain why they should not share a single risk assessment.

### Answer Key

1. An AI workflow tool is software that uses an AI model to perform, assist with or route a step of recurring work, such as drafting a reply, classifying a request or summarising a call. The answer should name the work, not the feature.
2. The four parts are the foundation model, the application that exposes it, the connections to data and systems, and the approval or review arrangement. The underlying model largely determines output quality, although the other parts can improve or damage the result.
3. An embedded assistant runs inside software where the work already sits, so it needs less copying of data. A general-purpose assistant usually requires the person to paste material in, which creates an extra step where data can be exposed or mis-handled.
4. In a chain, each step passes its output to the next without a human checking it, so a misclassification at the start can shape every later step. A single assistant's error is usually seen by the person who asked for the output.
5. An agentic tool plans steps and takes actions with side effects, such as sending a message or changing a record. An assistant that drafts text produces something that a person must still choose to use.
6. Agent washing means relabelling conventional automation as agentic AI. A buyer who relies on the label may pay for autonomy the product does not have, and may under-test the permissions that real autonomy would need.
7. The output goes to customers without a person approving each reply, and it leaves the organisation. The procedure places it in the autonomous category, so permissions should be restricted and each send logged, and a person should be able to stop the delay.
8. The output's content is accurate, but it leaves the organisation without review, so it is governed by the external-sharing risk rather than accuracy. The first change is to add an approval step before sharing, which moves it to an assisted category.
9. An adoption rate reports how many people use AI, not which tools, for what, under whose approval or with what result. Two organisations with the same rate can have very different risks and benefits.
10. The first step is to list the tools actually used, by asking staff and checking logs and browser or device records where permitted. Purchase records miss free tools and personal accounts, so the audit must begin from observed use.
11. Ask for the actions the tool can take without approval, the permissions it needs, the logs it produces, the failure cases the vendor has tested, and how a person can stop it. Autonomy claims should be tested in a controlled trial, not accepted from the description.
12. The two uses carry different data, permissions and consequences, so the risk assessment must cover each configuration. Sharing one assessment would either over-restrict the internal use or under-protect the client data.

---

## Glossary

| Term | Meaning |
|---|---|
| Agent | A system that plans steps, calls tools and acts over several turns toward a goal |
| Agent washing | Relabelling conventional automation as agentic AI |
| AI workflow tool | Software that uses an AI model to perform, assist with or route a step of recurring work |
| Application programming interface (API) | A way for software to send requests to a service and receive its output automatically |
| Embedded assistant | An AI feature built into software already used for the work |
| Foundation model | A large AI model trained on broad data and usable for many tasks |
| General-purpose assistant | An application for open-ended conversation with a model |
| Shadow AI | Use of AI tools without the approval of the organisation responsible for the data |
| Vertical tool | An AI tool designed for one profession or industry |
| Workflow automation | A service that connects applications and triggers steps, sometimes with an AI model as one step |
