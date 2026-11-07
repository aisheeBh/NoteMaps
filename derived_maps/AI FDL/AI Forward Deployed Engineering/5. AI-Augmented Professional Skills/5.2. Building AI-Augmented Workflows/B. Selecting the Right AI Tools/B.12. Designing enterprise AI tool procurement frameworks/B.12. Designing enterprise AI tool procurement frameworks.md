# B.12. Designing enterprise AI tool procurement frameworks

A business unit of a large bank wants an AI meeting summariser for its client calls. The unit's manager buys a team licence on a corporate card, following a trial that worked well on internal meetings.

Six months later the bank's risk function finds client voice recordings in the vendor's list of sub-processors, in a location the bank had never approved. Nobody in procurement, privacy or security had seen the tool. The purchase was reasonable for one team; the framework that should have caught it did not exist.

> **Definition — Procurement framework:** the set of rules, roles, risk categories, evidence requirements and approval gates that govern how an organisation identifies, assesses, buys, deploys, monitors and ends its use of external products and services.

> **Definition — Due diligence:** the investigation a buyer carries out before committing, to establish whether a supplier can meet the buyer's requirements and obligations.

> **Definition — Risk tier:** a category of use, assigned by a set of questions about data, impact and oversight, that determines how much evidence and approval a purchase requires.

**Why it matters**

- AI tools are easy to buy and hard to see. A framework makes purchases visible before they become dependencies.
- Risks in AI purchases often sit outside the traditional scope of procurement: data use, model behaviour, changes made by the supplier, and the supplier's own suppliers.
- A framework that scales to many purchases must be proportionate. A tool that drafts internal agendas should not face the same process as a tool that influences decisions about clients.
- The aim is not to stop purchases. It is to make them deliberate, evidenced and reversible.

---

## What a Framework Governs

A framework is broader than a method for choosing a tool. A selection method asks which option is best for a job. A framework asks who may buy, what they must show, who must agree, and what happens after the contract is signed. It applies to every external AI product and feature, including those added to existing software, free trials and features switched on by a supplier.

- **Scope** — which purchases count: standalone tools, features inside existing contracts, pilots, free accounts used for work, and products bought by individuals.
- **Roles** — the business owner, the procurement team, and the functions that must approve, such as privacy, security, legal and risk.
- **Tiers** — the categories of use that determine how much evidence and approval are needed.
- **Gates** — the points at which a purchase may proceed, and what evidence each gate requires.
- **Records** — where each tool, its owner, its data, its risk tier and its contract are held.

> **Key point:** the most expensive AI purchase is often not the largest contract. It is the one nobody recorded, which later turns into a dependency that cannot be removed without disruption.

---

## The Purchase Lifecycle

A framework works best as a sequence of gates. Each gate asks a bounded question, and a purchase cannot pass until the answer is recorded.

**Figure 1.** The gates a purchase passes through, from intake to exit.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    I["Intake<br/>business need and owner"]
    T{"Gate 1: risk tier<br/>assigned?"}
    D["Gate 2: due diligence<br/>evidence reviewed"]
    C{"Gate 3: contract terms<br/>agreed?"}
    P["Gate 4: bounded pilot<br/>on real data"]
    G{"Gate 5: production<br/>approved?"}
    M["Monitor use, incidents<br/>and output quality"]
    R{"Gate 6: renewal<br/>or exit decided?"}
    X["Exit with data return<br/>and recorded closure"]
    S["Stop: recorded reason"]

    I ==> T
    T ==> D ==> C
    C -- "no" --> S
    C -- "yes" --> P ==> G
    G -- "no" --> S
    G -- "yes" --> M ==> R
    R -- "renew" --> M
    R -- "exit" --> X

    class I core
    class T,C,G,R accent
    class D,P key
    class M detail
    class X good
    class S caution
```

- **Gate 1, risk tier** — the owner answers the tiering questions in Figure 2. The tier determines the evidence required.
- **Gate 2, due diligence** — the supplier's documents, certifications and answers are reviewed against the tier.
- **Gate 3, contract** — the terms that matter for AI are agreed before signature, not after.
- **Gate 4, pilot** — a bounded trial runs on real, permitted data, with its success criteria written down in advance.
- **Gate 5, production** — the pilot results are reviewed, and the approvers who were named for the tier sign.
- **Gate 6, renewal or exit** — the framework revisits the tool at a set interval and when triggers occur.

> **Watch out:** a pilot that runs on synthetic or non-sensitive data proves very little about the tool's behaviour on the data it will eventually handle. Gate 4 must specify the data.

---

## Risk Tiering

Tiering keeps the framework proportionate. The questions below are a schematic; each organisation sets its own thresholds, and the thresholds should be written down and reviewed by the functions that own the risks.

**Figure 2.** Questions that place a use in a risk tier.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    S["Proposed AI use"]
    Q2{"Does its output influence a decision<br/>about a person or client?"}
    Q3{"Can its output reach a customer<br/>or regulator without review?"}
    Q4{"Does it process personal or confidential<br/>data, or act in other systems?"}
    L["Tier 1: low<br/>standard evidence"]
    M["Tier 2: moderate<br/>added privacy and security review"]
    H["Tier 3: high<br/>full assessment and named approvers"]

    S ==> Q2
    Q2 -- "yes" --> H
    Q2 -- "no" --> Q3
    Q3 -- "yes" --> H
    Q3 -- "no" --> Q4
    Q4 -- "yes" --> M
    Q4 -- "no" --> L

    class S core
    class Q2,Q3,Q4 accent
    class L good
    class M key
    class H caution
```

- The ordering matters. Influence on a decision about a person or client, or reach to a customer or regulator without review, raises a use to the highest tier however little data it touches.
- Personal or confidential data, and actions in other systems, place a use at least in the moderate tier. The tier must reflect the consequence of error, not only the data involved.
- Re-tier when the use changes. A pilot approved for internal drafting becomes high-tier the moment its output is sent to a client.

**Table 1.** What each tier requires, as a comparison.

| Requirement | Tier 1: low | Tier 2: moderate | Tier 3: high |
|---|---|---|---|
| Owner and registry entry | Required | Required | Required |
| Supplier documentation | Standard questionnaire | Questionnaire plus model and data documentation | Full assessment, including evaluation evidence on comparable work |
| Privacy and security review | Summary check | Full review of data flows and sub-processors | Full review, with independent assurance evidence where available |
| Contract terms | Standard terms with data-use clause | Data-use, location and sub-processor terms | All Tier 2 terms, plus audit rights, change notice and exit assistance |
| Approval | Business owner and procurement | Adds privacy and security | Adds risk function and named senior approver |
| Review interval | On renewal | Annual | Annual and on every material change |

---

## Standards and Evidence

A framework needs a vocabulary for the evidence it asks for. Several published standards provide one. They structure the questions; they do not certify that any particular tool is safe.

- **NIST AI Risk Management Framework 1.0** — released on 26 January 2023 and described by NIST as intended for voluntary use. It organises AI risk activity into four functions: GOVERN, MAP, MEASURE and MANAGE. The framework also addresses third-party AI components, such as pre-trained models and external data, and how an organisation's risk tolerance applies to third-party systems, within these functions.
- **NIST companion profile for generative AI** — a companion resource to the framework, addressing risks specific to generative AI.
- **ISO/IEC 42001:2023** — an AI management system standard, published on 18 December 2023. It describes how an organisation establishes, implements, maintains and improves an AI management system. Organisations can seek certification of their management system. Certification applies to a stated scope, and a buyer should check whether the scope covers the product and team in question.
- **Data protection law** — in the European Union, Article 28 of the General Data Protection Regulation requires a processor to be chosen for "sufficient guarantees" and to process personal data "only on documented instructions from the controller". A procurement framework turns these into contract and evidence requirements.

**Figure 3.** Kinds of evidence a buyer can collect, from supplier statements to observed behaviour.

![Figure 3. Kinds of evidence a buyer can collect, from supplier statements to observed behaviour](fig-B12-evidence-depth.svg)

> **Watch out:** a standard in a supplier's questionnaire answer is a claim until the buyer knows its scope, its date and the evidence behind it. Ask for the scope statement and the date, not only the logo.

### Documentation the supplier should provide

- **Intended use and limits** — what the model or product is designed for, and what it is not designed for.
- **Evaluation** — how it was tested, on what kinds of data, and under what conditions, with the limits of those tests stated.
- **Data handling** — what data is used for training, retained for how long, held where, and shared with which sub-processors.
- **Change history** — what has changed in recent releases, and how the supplier notifies customers of material changes.

**Study card — Mitchell and colleagues, "Model Cards for Model Reporting" (FAT*, 2019)**

- **Design:** a proposal rather than an experiment. The authors proposed model cards, short documents that accompany a trained model and report its evaluation results across different conditions, and illustrated the idea with two example cards, one for a smiling-detection model and one for a toxicity-detection model.
- **Result:** the paper offers no measured outcome; its contribution is a standard form of documentation.
- **Conclusion:** documentation that travels with a model makes its intended use, limits and performance across conditions visible to people who did not build it.
- **Contested or limited:** whether suppliers' documentation actually meets the proposal's aims is an empirical question, and the answer varies. A buyer should treat any card as a starting point for questions, not as a guarantee.

---

## Public-Sector Procurement as a Reference Point

Public bodies buy under rules that make their reasoning visible, so their guidance is a useful reference for private buyers. United States federal guidance on the use and acquisition of AI, issued recently by the Office of Management and Budget, requires minimum risk practices for AI whose output is a main basis for decisions with significant effects, and extends those practices to contracts that buy such AI.

- The source of this summary is secondary: law firm commentaries, not the guidance text. The exact definitions and dates should be checked against the official text before reliance.
- The transferable idea is the link between the consequence of a use and the evidence required before it is bought.

---

## The Approval Path

Approval should be a defined sequence. Each approver knows what they are approving, and the business owner knows who must sign.

**Figure 4.** Approvals for a Tier 3 purchase, in order.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant O as Business owner
    participant P as Procurement
    participant V as Privacy
    participant S as Security
    participant K as Risk function
    participant A as Named senior approver
    O->>P: Submit use case and tier
    P->>V: Data flows and sub-processors
    V-->>P: Approved or conditions
    P->>S: Architecture and access model
    S-->>P: Approved or conditions
    P->>K: Pilot results and residual risk
    K-->>A: Recommendation
    A-->>O: Decision recorded
```

- Conditions are recorded as conditions, not waived silently. A condition such as "no client data until the sub-processor list is confirmed" must be tracked to closure.
- The approver decides on residual risk. The functions advise; they do not own the decision on behalf of the business.

---

## Contract Terms That Matter for AI

The contract is where the framework's requirements become enforceable. The terms below concern AI specifically; general commercial terms are assumed.

**Figure 5.** Families of contract terms for AI purchases.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000

    AI["AI purchase terms"]
    subgraph DATA["Data"]
        D1["Use of buyer data for training"]
        D2["Location and retention"]
        D3["Sub-processors and notice"]
    end
    subgraph MODEL["Model and service"]
        M1["Notice of material model change"]
        M2["Documentation and evaluation evidence"]
        M3["Service levels and remedies"]
    end
    subgraph ASSURE["Assurance"]
        A1["Audit or evidence rights"]
        A2["Incident notice within agreed time"]
    end
    subgraph EXIT["Exit"]
        E1["Data return in usable format"]
        E2["Exit assistance period"]
    end

    AI ==> DATA
    AI ==> MODEL
    AI ==> ASSURE
    AI ==> EXIT
    D1 -.-> M1

    class AI core
    class D1,D2,D3,M1,M2,M3,A1,A2,E1,E2 detail
```

- **Use of buyer data for training** — stated explicitly, with the default set to no use unless the buyer agrees in writing.
- **Location and retention** — where data is processed and stored, and how long it is kept, including logs.
- **Sub-processors** — the list, the notice of changes, and the buyer's right to object.
- **Notice of model change** — a commitment to notify material changes, with a period long enough for testing. The lifecycle questions of model retirement are treated in the contract as well as in the supplier's policy.
- **Evidence and audit** — the right to receive assurance evidence and, for Tier 3 uses, to audit or to rely on an independent audit with a defined scope.
- **Incident notice** — a time limit for notifying the buyer of security or privacy incidents.
- **Exit** — data return in a usable format, deletion certification, and a period of assistance.

> **Watch out:** a contract that promises documentation without a remedy for missing it is a statement of intent. Attach a consequence, such as a right to suspend use or terminate, to each material obligation.

---

## Roles and Decision Rights

- **Business owner** — states the need, the use, the expected benefit and the owner's accountability for outcomes after purchase.
- **Procurement** — runs the process, keeps the register, and ensures the gates are followed.
- **Privacy** — reviews data flows, legal basis, retention and sub-processors.
- **Security** — reviews access, integration and the security of data in transit and at rest.
- **Legal** — negotiates terms and reviews liability, indemnity and jurisdiction.
- **Risk function** — assesses residual risk for higher tiers and reports it to the approver.
- **Named senior approver** — accepts residual risk for Tier 3 uses, in writing.

> **In practice:** a framework fails when the business owner can buy without the others knowing. The register and the expense controls are as important as the approval forms.

---

## Covering Embedded and Free AI

- **Features inside existing contracts** — a supplier may add AI features to a product the organisation already uses. Those features must be entered in the register and tiered like a new purchase when they change data use.
- **Trials and free accounts** — individuals may sign up for tools for work. The framework should define what work may be done in unapproved tools and what must go through the register.
- **Corporate cards** — expense controls can detect software subscriptions and route them to procurement.
- **Monitoring** — periodic reviews of network, identity and expense records can reveal tools that were never registered.

> **Watch out:** prohibiting all unapproved tools often drives their use underground. A workable framework provides a fast, approved route for low-tier tools, so that the proportionate path is also the easy path.

---

## Measuring the Framework

- **Coverage** — the share of known AI uses that are in the register. Unknown uses are the largest gap.
- **Time to decision** — the time taken at each gate. Long delays at low tiers signal that tiering is too strict.
- **Conditions open** — the number and age of approved-with-conditions decisions. Conditions that stay open for months are unmanaged risk.
- **Incidents and overrides** — incidents involving AI tools, and the rate at which human reviewers change outputs.
- **Exit readiness** — whether each Tier 3 use has a tested exit route.

**Table 2.** Purchasing without and with a framework.

| Attribute | Without a framework | With a framework |
|---|---|---|
| Visibility of AI uses | Known only to the team that bought them | Recorded in one register with an owner |
| Data-use terms | Accepted as standard, often without review | Agreed before signature, scaled to tier |
| Evidence for claims | Vendor statements and demonstrations | Scoped certificates, documentation and tested pilots |
| Speed for low-risk uses | Fast, but unmanaged | Fast, through a defined low-tier route |
| Exit | Discovered when needed | Planned at contract, tested before renewal |

---

## Case Study (illustrative): A Bank Brings Its AI Purchases Into One Register

- **Situation:** a bank of several thousand staff had over forty AI tools in use, bought by different units. A client-call summariser was among them, bought on a corporate card after a successful internal trial.
- **Problem:** the vendor's sub-processor list included a location the bank had not approved for client data. The contract's data-use terms allowed the vendor to use uploaded content to improve its service, which the bank's privacy function had not authorised.
- **Diagnosis:**
  1. No register existed, so no one had assessed the tool.
  2. Standard terms had been accepted by the business owner, who had no authority to change them.
  3. The trial used internal meetings, so it did not test client data or its sub-processors.
- **Actions:**
  1. The bank suspended the use of client data in the tool while it reviewed the sub-processor list.
  2. It created a register, with tiers, owners and contract references, and required entries for all AI uses.
  3. It introduced the six gates, starting with the high-tier path for the summariser.
  4. It renegotiated the data-use and sub-processor terms, and required notice of changes.
  5. It set up a fast route for low-tier tools, with pre-approved contract terms.
- **Result:** the summariser was retained for internal meetings and withdrawn from client calls until the terms were agreed. Within a year the register captured most known AI uses, and the fast route was used more often than the high-tier path.
- **Side effects / caveats:** the review delayed a client-facing pilot by several months, and the owner of the pilot felt the framework slowed innovation.
- **Lesson:** the decisive gap was not the tool's quality but the absence of a place where its data use could be seen and approved before it touched client data.

---

## Worked Example (illustrative): Tiering a Meeting Summariser

A team wants a tool that transcribes internal project meetings and produces action lists, which are sent to participants without review.

1. **Influences a decision about a person or client?** The action lists assign tasks to named people. The team judges that this is an operational matter, not a performance or client decision, so the answer is "no"; the owner records that reasoning in the register.
2. **Reaches a customer or regulator without review?** The lists go to internal participants only, so the answer is "no".
3. **Processes personal or confidential data, or acts in other systems?** Yes on both counts. Meeting content includes names, commitments and sometimes client information, and the tool would create tasks in the team's tracker.
4. **Result:** Tier 2, with privacy and security review, sub-processor confirmation and an annual review interval.

- **Conclusion:** the tool's modest purpose does not lower its tier. Its data footprint and its writes to other systems each place it at least at moderate, and the first two questions confirm that it is not high-tier while the use stays internal.

> **Watch out:** the tier must be recalculated when the use grows. If the summaries later go to a client, the same tool becomes a Tier 3 use.

---

## Open Questions

- **How should tiers be set for AI use that is hard to classify?**
  - Impact depends on the context of use, and the same tool can be low-risk in one team and high-risk in another. Consistent tiering across an organisation is not yet well established.
- **How much evidence can a buyer reasonably demand?**
  - Suppliers can supply documentation and certificates, but independent evaluation on the buyer's data is costly. The right balance is unclear and varies by supplier size.
- **Do certifications transfer across products?**
  - A certificate applies to a stated scope. Whether a certified management system gives assurance about a specific product remains a question for each buyer to test.
- **How should frameworks treat supplier-side model changes?**
  - Contracts can require notice, but the effect of a model change on output quality is hard to foresee. Evaluation and monitoring are the practical answer, and their coverage is limited.
- **Can proportionate frameworks keep pace with fast-moving tools?**
  - Registers and tiers can lag behind the tools they describe. The governance cost of keeping them current is not well understood.

---

## Summary

- A **procurement framework** governs who may buy, what evidence is needed, who approves, and what happens after signature. It covers features inside existing contracts and free accounts used for work.
- The purchase lifecycle is a sequence of **gates**: risk tier, due diligence, contract, pilot on permitted data, production approval, and renewal or exit.
- **Risk tiers** are set by questions about personal data, influence on decisions, reach to customers and actions in other systems; the highest answer sets the tier.
- Tiers determine evidence, approvers and review intervals, and must be recalculated when a use changes.
- **NIST AI RMF 1.0** (January 2023) and its companion profile for generative AI provide voluntary structure; **ISO/IEC 42001:2023** (December 2023) provides a certifiable management system standard whose scope must be checked.
- **Model cards** (Mitchell and colleagues, 2019) are a proposal for documentation that travels with a model; their practical effect varies.
- **Contract terms** must cover training use of buyer data, location, sub-processors, model change notice, evidence and audit, incidents and exit.
- The framework must **cover embedded and free AI** and offer a fast, approved route for low-tier uses, so that the compliant path is also the practical one.
- Measure coverage, time to decision, open conditions, incidents and exit readiness.

---

## Self-Check

1. Distinguish a procurement framework from a method for selecting a tool. Why does the difference matter for AI purchases?
2. Why does Gate 4 require the pilot to run on permitted, real data?
3. Walk through the two questions in Figure 2 that can raise a use straight to the highest tier, and explain why they come before the data question.
4. A tool handles no personal data but writes directly into customer systems. Which tier would you assign and why?
5. Compare the evidence required for Tier 1 and Tier 3 in Table 1, and identify the largest difference.
6. What does NIST AI RMF 1.0 provide, and what does it not provide?
7. A supplier says it is "ISO/IEC 42001 certified". Which three questions should the buyer ask before relying on the statement?
8. What did Mitchell and colleagues propose, and why is it a proposal rather than a finding?
9. Why should a contract that requires documentation attach a remedy to that requirement?
10. A free AI tool is used by staff to draft client emails. Describe how a framework should respond, without simply banning the tool.
11. Name two metrics that show whether the framework is working and explain what each reveals.
12. In the bank case, why did the internal trial fail to reveal the risk, and what evidence would have revealed it?
13. Explain why a pilot approved for internal drafting should be re-tiered when its outputs begin to reach clients.

### Answer Key

1. A selection method asks which option is best for a job. A framework governs who may buy, what evidence is required, who approves, and what happens after signature. For AI, the framework must also reach features added to existing software and free accounts, which a selection method rarely covers.
2. A pilot on synthetic or non-sensitive data reveals little about how the tool behaves on the data it will eventually handle, and it may hide problems with sub-processors or data handling that only appear with real content.
3. Influence on a decision about a person or client, and reach to a customer or regulator without review. Either "yes" raises the use to the high tier, even if its data footprint is small, because the consequence of error is what matters. Asking these first prevents a small data footprint from hiding a high-consequence use; the data and action question then places a use at least at moderate.
4. Tier 2 at least, and possibly Tier 3 if the actions affect customers. The tiering question on actions in other systems raises the use above the low tier even without personal data, because errors propagate into systems people rely on.
5. Tier 1 requires a standard questionnaire, a summary privacy and security check, standard terms and owner approval. Tier 3 requires a full assessment with evaluation evidence on comparable work, full review with independent assurance where available, audit rights and exit assistance, and a named senior approver. The largest difference is the depth of evidence and the approval level.
6. It provides a voluntary structure of four functions (GOVERN, MAP, MEASURE, MANAGE) and suggested activities for managing AI risk. It does not certify any product, and it does not set thresholds that an organisation must adopt.
7. What is the exact scope of the certificate, including which products and teams it covers? What is its date and who issued it? What is the evidence that the product's behaviour, data handling and changes are covered by the certified management system? These three questions test whether the claim applies to the buyer's use.
8. They proposed model cards: short documents accompanying a model that report its intended use and evaluation across conditions, with two illustrative examples. It is a proposal because the paper offers a documentation form and examples, not a measured outcome showing that cards improve decisions.
9. Without a remedy, a missing document has no consequence, and the requirement becomes a statement of intent. A remedy such as suspension or termination gives the requirement practical force.
10. The framework should identify the use, assess its tier, and offer a fast, approved route with pre-agreed terms for low-tier uses, while routing any client-facing use through a higher tier. The aim is to bring the use into the register rather than to pretend it does not occur.
11. Coverage, the share of known AI uses in the register, reveals the size of the unknown. Time to decision reveals whether the process is proportionate; long delays for low tiers suggest that the thresholds are too strict. Other valid choices include open conditions and exit readiness.
12. The trial used internal meetings, so it did not test client data or the sub-processors that would handle it. Evidence that would have revealed the risk includes the vendor's sub-processor list, its data-use terms, and a review of the data flows for the intended client use before the trial.
13. Re-tiering is required because the consequence of error has changed. Outputs reaching clients raise the impact and reach questions to the high tier, so the evidence and approvals must match the new use.

---

## Glossary

| Term | Meaning |
|---|---|
| Approval gate | A point in the purchase lifecycle that a purchase may pass only when specified evidence is recorded. |
| Due diligence | The investigation a buyer carries out before committing to a supplier. |
| Embedded AI feature | An AI capability added by a supplier to a product already in use. |
| ISO/IEC 42001 | A standard describing an AI management system, certifiable against a stated scope. |
| Model card | A document accompanying a trained model, reporting its intended use and evaluation across conditions. |
| NIST AI RMF | The National Institute of Standards and Technology's voluntary AI Risk Management Framework, released in 2023. |
| Procurement framework | The rules, roles, tiers, gates and records that govern external AI purchases. |
| Register | The organisation's record of AI uses, their owners, tiers and contracts. |
| Residual risk | The risk that remains after controls have been applied, accepted by a named approver. |
| Risk tier | A category of use, set by questions about data, impact and oversight, that determines the evidence and approval required. |
| Sub-processor | A third party engaged by a processor that handles personal data on the processor's behalf. |
| Tiering | The process of assigning a use to a risk tier. |
