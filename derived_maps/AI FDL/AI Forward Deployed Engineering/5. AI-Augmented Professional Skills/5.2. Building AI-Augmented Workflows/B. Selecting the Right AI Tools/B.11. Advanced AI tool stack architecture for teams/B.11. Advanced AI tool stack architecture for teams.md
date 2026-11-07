# B.11. Advanced AI tool stack architecture for teams

A team of sixty analysts has adopted five AI tools over eighteen months, each bought by a different manager. Every tool has its own login, its own copy of the team's documents, its own prompts and its own logs. When one vendor changes the model behind its summariser, a report template that worked on Monday produces different headings on Tuesday.

Nobody can say which tool touched which client file. The team has a collection of subscriptions, not a stack. An architecture is the decision about how those parts relate: what each layer is for, what it depends on, and who is accountable when it fails.

> **Definition — AI tool stack:** the set of components through which a team's AI-assisted work reaches models, data, tools and people, together with the rules and interfaces that connect them.

> **Definition — Architecture (of a stack):** the decisions about layers, interfaces, ownership and data flow that determine how the stack behaves when parts change.

> **Definition — Gateway (model gateway):** a single point through which applications and tools reach one or more models, so that access, routing, logging and policy can be applied in one place.

**Why it matters**

- Stacks fail at their joints. Most incidents happen where one layer hands over data or control to another.
- A team that connects tools directly to models and data multiplies its dependencies and its risks at the same rate.
- Architecture determines switching cost. A stack built around interfaces can change a component; a stack built around one vendor's features cannot.
- Architecture decides where evaluation happens. If nothing sits in the path between request and response, nothing can measure what is delivered.

---

## Architecture as a Set of Layers

A useful way to design a stack is to separate it into layers, each with one purpose and a clear interface to the layer beneath it. The layers below are a schematic, not a product list. Every team's arrangement will differ in detail, but the dependencies are common.

**Figure 1.** Layers of a team AI tool stack, with the evaluation layer spanning all of them.

![Figure 1. Layers of a team AI tool stack, with the evaluation layer spanning all of them](fig-B11-stack-layers.svg)

### Base: identity, data governance and cost controls

- **Identity** — who the user is, what they may access, and which roles may configure tools or add data sources.
- **Data governance** — the classification of data, where it may be processed, how long it is retained, and which uses are forbidden (for example, training on client data).
- **Cost controls** — budgets, quotas and alerts, so that a runaway workflow cannot consume the monthly allowance overnight.
- *Failure if missing:* every other layer inherits an undefined permission model, and a single misconfigured tool can expose the whole team's data.

### Model access through one gateway

- The gateway is the only place where applications call models. Applications never hold provider credentials directly.
- It applies policy, selects a model, logs the request and response metadata, and enforces limits.
- *Failure if missing:* each tool calls its own provider, so the team cannot change a model, audit a call, or answer a question about where data went without asking each vendor separately.

### Context and retrieval with permission checks

- Retrieval supplies the model with the documents relevant to a question. Its index must respect the permissions of the source documents.
- *Failure if missing:* retrieval can return a document to a user who was never allowed to read it, because the index was built with the permissions of its builder rather than of the person asking.

### Tools and integrations through open protocols

- Tools are the actions and data sources a model can use: search a case system, create a ticket, read a calendar.
- Where possible, each tool is exposed through an open, documented interface rather than a bespoke connector for each application.
- *Failure if missing:* every new use case needs new integration code, and every integration is a separate place where permissions can go wrong.

### Workflows and orchestration

- Orchestration defines the steps: what is retrieved, which model is called, what is checked, and when a person must act.
- *Failure if missing:* the steps live in people's heads or in a tool's settings, where they cannot be versioned, reviewed or tested.

### Human review and decision rights

- The layer that states which outputs may be used without review, which require review, and who signs off.
- *Failure if missing:* review happens by habit, and the team discovers its real review practice only after an error.

### Cross-cutting: evaluation, logging and monitoring

- Evaluation runs against a fixed set of test cases before a change is accepted. Monitoring watches the same kinds of measure in production.
- This layer spans all the others because every change, in any layer, can alter the output.

---

## The Gateway Pattern

The gateway is the architectural decision with the largest effect on control. Its purpose is not to add a layer for its own sake, but to place every model call in a position where it can be governed.

**Figure 2.** The path of one request through a team's model gateway.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    R["Request from an application<br/>or a user"]
    I{"Identity and role<br/>permitted?"}
    P{"Data class allowed<br/>for this model?"}
    T["Route to a model<br/>by task and budget"]
    M["Model call"]
    O{"Output checks<br/>passed?"}
    L["Log metadata<br/>and decision"]
    D["Return result<br/>with its provenance"]
    X["Refuse and record<br/>the reason"]

    R ==> I
    I -- "no" --> X
    I -- "yes" --> P
    P -- "no" --> X
    P -- "yes" --> T ==> M ==> O
    O -- "no" --> X
    O -- "yes" --> L ==> D

    class R core
    class I,P,O accent
    class T,M key
    class L detail
    class D good
    class X caution
```

- **Identity and role** are checked before any model is called.
- **Data class** decides whether the request's data may go to the chosen model. Routing that ignores data class is the most common reason a gateway becomes a liability.
- **Routing** selects a model for the task. A simple routing rule may send routine drafting to one model and high-stakes analysis to another, with the rule itself recorded and tested.
- **Output checks** catch obvious failures: missing citations, forbidden content, unsupported formats.
- **Logging** records metadata and decisions. Whether the content itself is logged is a governance decision, because logs are themselves stored data.

> **Watch out:** a gateway is a single point of failure and a single point of data concentration. It needs redundancy, access control of its own, and a retention policy for its logs.

> **In practice:** the gateway is where a team can answer a regulator's or client's question about where data went. If that question cannot be answered from the gateway's logs, the gateway is not yet doing its job.

---

## Retrieval: Pairing Models with Team Knowledge

> **Definition — Retrieval-augmented generation (RAG):** an approach in which a model's answer is generated with reference to passages retrieved from an external index at the time of the request.

**Study card — Lewis and colleagues, "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks" (NeurIPS, 2020)**

- **Design:** the authors paired a pre-trained sequence-to-sequence generator, which they called parametric memory, with a dense index of Wikipedia accessed through a pre-trained neural retriever, which they called non-parametric memory. They evaluated the system on knowledge-intensive tasks, including open-domain question answering.
- **Results:** the authors reported state-of-the-art results on three open-domain question-answering tasks.
- **Conclusion:** separating what a model stores in its weights from what it looks up in an index allows the knowledge to be updated and inspected without retraining.
- **Contested or limited:** the results come from benchmark tasks and a specific index. The authors' setting does not establish how well retrieval performs on a team's own, often messy, document collections. Retrieval quality is a separate engineering problem, and it is where many enterprise systems succeed or fail.

### Permission-aware retrieval

- The index must carry the access rules of its source documents, and each query must be filtered by the requester's permissions.
- Filtering after retrieval is safer than filtering only at indexing time, because permissions change; filtering at query time must itself be tested.
- A document that was public when indexed may have been restricted since. The index must be refreshed on a schedule that matches how quickly permissions change.

### Freshness and provenance

- A retrieved passage is only as current as the last index update. The stack should record when each source was indexed.
- Answers should carry their provenance: which passages were used, from which source, and at what date.

> **Watch out:** retrieved text is data, not instruction. A document in the index may contain an instruction written to manipulate the model. Prompt injection is a recognised risk for applications built on language models, and it applies to every retrieved source the model reads.

---

## Tools and Open Protocols

> **Definition — Model Context Protocol (MCP):** an open protocol, introduced by Anthropic on 25 November 2024, through which AI applications connect to external tools, data and prompt templates in a standard way.

- The protocol's architecture, as set out in the official specification, has three roles: a **host** (the application that coordinates the model), **clients** (created by the host, each connected to one server), and **servers** (which expose resources, tools and prompts).
- Each client maintains a one-to-one connection with a server, and servers receive only the contextual information they need.
- The protocol is built on JSON-RPC, a message format for remote procedure calls.
- The specification has changed across versions. A later draft describes the protocol as stateless, while earlier published versions describe stateful sessions. The version in use should be recorded in the stack's design.

**Figure 3.** One tool call routed through a standard protocol.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant U as User
    participant H as Host application
    participant C as Client in host
    participant S as Tool server
    participant R as Internal system
    U->>H: Asks a question
    H->>C: Model requests a tool
    C->>S: Standard request
    S->>R: Authorised query
    R-->>S: Result
    S-->>C: Tool result
    C-->>H: Context for the model
    H-->>U: Answer with provenance
```

### Why a protocol matters

- Without a common interface, each application needs its own connector to each system. Adding an application multiplies the connectors, and each connector has its own permissions and failure modes.
- A standard interface lets one tool server serve several applications, and lets the team replace an application without rewriting every connection.
- The benefit is strongest when the team has several applications and several data sources. For a single application with one data source, a bespoke connector may be simpler to build and to audit.

### Risks of tool access

- **Scope** — a tool server that can read everything gives every application that uses it access to everything. Scope each server to the minimum data and actions required.
- **Actions** — a tool that writes, sends or deletes needs a human confirmation step or a documented reason for its absence.
- **Injection through results** — the output of a tool is also data the model reads, and it can carry instructions. Treat tool results as untrusted input.
- **Vendor trust** — a server written by a third party runs with the permissions it is given. The team should review what each server can do before connecting it.

---

## Portability by Design

Portability is the ability to change a component without rebuilding the stack around it. It is not an absolute. A team should decide, layer by layer, how much portability is worth what it costs.

**Table 1.** Three broad architectural options, compared.

| Attribute | Point tools per team | Central gateway with several models | One vendor's integrated platform |
|---|---|---|---|
| Control over data and logs | Low; each tool holds its own | High; one place for policy and logs | Depends on the platform's controls |
| Switching cost | Low per tool, high overall | Moderate; the gateway itself becomes a dependency | High; features bind the team to one vendor |
| Integration effort | Repeated for each tool | Concentrated in the gateway | Low at first, rising as needs diverge |
| Risk concentration | Spread across many tools, hard to see | Concentrated in the gateway, easy to see and guard | Concentrated in one supplier |
| Best suited to | Small teams with few uses | Teams with several uses and regulated data | Teams whose needs match the platform closely |

**Figure 4.** Deciding how much of a component to abstract behind an interface.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    S["Component under consideration"]
    Q1{"Is it a differentiator<br/>for the team's work?"}
    Q2{"Would replacing it be<br/>costly or slow?"}
    Q3{"Is it a commodity with<br/>several providers?"}
    A["Abstract behind<br/>an interface now"]
    B["Accept the dependency<br/>and document an exit route"]
    C["Keep it simple<br/>review at each renewal"]

    S ==> Q1
    Q1 -- "yes" --> Q2
    Q1 -- "no" --> Q3
    Q2 -- "yes" --> A
    Q2 -- "no" --> B
    Q3 -- "yes" --> A
    Q3 -- "no" --> C

    class S core
    class Q1,Q2,Q3 accent
    class A good
    class B key
    class C detail
```

### What to abstract

- **Model calls** — always, through the gateway. This is the cheapest and most valuable abstraction.
- **Prompts and templates** — stored as versioned files under the team's control, not only inside a tool's settings.
- **Evaluation sets** — owned by the team and expressed in a form that any model or tool can be run against.
- **Tool interfaces** — exposed through open protocols where available, so that a tool can be replaced behind a stable name.
- **Data** — kept in formats that can be exported and read without the originating tool.

> **Watch out:** abstraction is not free. Every interface hides differences between components, and a team that abstracts too early may lose capabilities that its work needs. Abstract the components that are commodities, and keep the differentiators close, but documented.

---

## Change Control and Evaluation

A stack changes constantly: models are updated, prompts are edited, tools are added, data is re-indexed. Each change can alter the output. Change control is the discipline of making those changes visible and reversible.

**Figure 5.** A change to any layer passes through evaluation before and after release.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    P["Change proposed<br/>model, prompt, tool or index"]
    E["Run the fixed evaluation set<br/>against the baseline"]
    Q{"No regression on<br/>agreed measures?"}
    H["Hold the change<br/>and diagnose the cause"]
    C["Release to a limited group"]
    M["Monitor the same measures<br/>in production"]
    Q2{"Quality holds<br/>over the agreed period?"}
    F["Full release<br/>and record the version"]
    R["Roll back to<br/>the previous version"]

    P ==> E ==> Q
    Q -- "no" --> H
    Q -- "yes" --> C ==> M ==> Q2
    Q2 -- "yes" --> F
    Q2 -- "no" --> R

    class P core
    class E,M key
    class Q,Q2 accent
    class H,R caution
    class C detail
    class F good
```

### What the evaluation set must be

- **Fixed** — the same cases are run each time, so that results can be compared.
- **Representative** — drawn from real work, including the awkward cases that the team knows cause trouble.
- **Owned by the team** — stored in the team's own repository, not in a vendor's interface.
- **Reviewed** — its reference answers or scoring rules are checked by the people who do the work.
- **Refreshed deliberately** — new cases are added when failures are found, and the change is recorded.

> **Watch out:** a model that scores well on the team's evaluation set may still fail on cases the set does not contain. The set is a sample of the work, and its gaps are the team's blind spots.

### Monitoring in production

- Monitoring watches the same measures used in evaluation, on a sample of live work, and compares them with the baseline.
- It also watches operational signals: latency, cost per task, rate of refusals, rate of human overrides.
- Human overrides are a valuable signal. When reviewers consistently change the same kind of output, the stack is telling the team something.

---

## Failure Modes by Layer

**Table 2.** Common failures in each layer, and the control that addresses them.

| Layer | Typical failure | Control |
|---|---|---|
| Identity and governance | Shared accounts; data used outside its permitted purpose | Role-based access; classification enforced at the gateway |
| Gateway | Calls bypass it; logs hold more data than intended | No direct provider credentials in applications; log-content rules |
| Retrieval | Documents returned to users who may not read them | Query-time permission filtering; tested index refresh |
| Tools | Overly broad access; untrusted results treated as instructions | Minimum scope per server; result handling as untrusted data |
| Workflow | Steps undocumented or changed by hand | Workflows versioned and reviewed like code |
| Review | Human review skipped under time pressure | Explicit rules on what may be used unreviewed |
| Evaluation | Silent regression after a model change | Fixed set run before and after every change |

---

## Case Study (illustrative): A Professional Services Firm Rebuilds Its Stack

- **Situation:** a professional services firm of about three hundred staff had adopted five AI tools in separate departments. Client documents were copied into several of them.
- **Problem:** a summarisation tool changed its underlying model without notice to the firm. Summaries of regulatory filings began to omit a caveat that reviewers had come to rely on. The firm could not establish which client files had been processed by which tool, or on what dates.
- **Diagnosis:**
  1. There was no central record of which tools held which data.
  2. Each tool had its own provider relationship, with no common retention or logging rules.
  3. No fixed test set existed, so the change was found only when a reviewer noticed a missing caveat.
- **Actions:**
  1. The firm created a registry of approved tools, with data classes and owners.
  2. It introduced a gateway for all model calls, with identity checks, data-class routing and metadata logging.
  3. It built a fixed evaluation set of forty filings drawn from real work, with reviewed reference summaries.
  4. It moved the summarisation workflow onto a versioned template, and required evaluation before any model change.
  5. It set a rule that client documents could only be indexed for retrieval with their permissions attached.
- **Result:** the firm found, within the first evaluation cycle, that a second tool also dropped the caveat. The firm changed the template and kept the second tool under review.
- **Side effects / caveats:** the gateway added latency and a new operating cost, and two departments initially resisted the move to a shared route.
- **Lesson:** the value of architecture lay in being able to answer three questions quickly: where did this data go, which model produced this output, and would the output still be right after a change.

---

## Worked Example (illustrative): Routing Routine and High-Stakes Drafting

A team wants to route two kinds of request through its gateway: routine drafting (meeting notes, internal summaries) and high-stakes drafting (client-facing advice). It has two candidate models, one cheaper and faster, one more capable and more expensive.

1. **Define the rule** — routine drafting goes to the cheaper model unless the request is tagged as client-facing; high-stakes drafting always goes to the more capable model.
2. **Set the acceptance threshold** — on a fixed set of 120 routine cases, the cheaper model must match the baseline on every agreed measure, with no regression on the accuracy measure.
3. **Test the rule, not just the models** — run the mixed traffic from the last month through the rule, and check that the tagging was applied correctly.
4. **Find the failure** — suppose the tagging fails on 4 per cent of client-facing requests because the tag is applied by hand. Those requests reach the cheaper model.
5. **Repair the design** — apply the tag automatically from the matter type in the case system, and re-test the rule on the same traffic.

- **Conclusion:** the routing decision is only as sound as the metadata it depends on. A cheaper model can be safe for routine work and unsafe for client-facing work, and the difference lies in the rule's inputs.

> **Watch out:** a routing rule that depends on a human tag is a rule that fails silently. Derive the tag from a system of record wherever possible.

---

## Open Questions

- **How stable can tool interfaces become?**
  - Open protocols are young and their specifications change. The durability of standard interfaces across vendors is not yet known.
- **How should evaluation work for multi-step, tool-using workflows?**
  - Single-answer tests do not capture a chain of decisions. Methods for evaluating whole workflows are still developing.
- **Where is the right trade-off between portability and capability?**
  - Abstraction costs something. The evidence on which abstractions pay for themselves in which settings is thin.
- **How much can a gateway really see?**
  - Gateways record what passes through them. Calls made from inside a vendor's own product may not pass through the team's gateway at all.
- **What should logs retain?**
  - Logs support audit and debugging, but they also accumulate sensitive content. The right balance between traceability and retention is contested.

---

## Summary

- A **stack** is a set of layers and interfaces, and its architecture determines how it fails and who is accountable.
- The **base layer** of identity, data governance and cost controls underpins everything above it.
- A **model gateway** places every model call where access, routing, logging and output checks can be applied.
- **Retrieval** must respect the permissions of source documents, and retrieved text is data, not instruction. Lewis and colleagues (2020) showed the value of pairing a generator with an external index, on benchmark tasks.
- **Open protocols** such as the Model Context Protocol reduce the number of bespoke connectors, but they widen the need to scope tool access.
- **Portability** should be decided layer by layer: abstract the commodities and keep the differentiators documented.
- **Change control** runs a fixed evaluation set before and after every change, and monitors the same measures in production.
- **Architecture** is judged by whether the team can answer three questions quickly: where data went, which model produced an output, and whether the output is still right.

---

## Self-Check

1. Define a model gateway and list the four things it can apply in one place.
2. Why does a stack fail most often at its joints, and which joint would you inspect first in a team's current setup?
3. For each of the six layers in Figure 1, name one failure that occurs when the layer is missing.
4. Explain why retrieval must check permissions, and why filtering at indexing time alone is insufficient.
5. What does the Lewis and colleagues (2020) study show, and what are its limits for an enterprise setting?
6. Describe the three roles in the Model Context Protocol and state what a client may connect to.
7. Why does a standard tool interface reduce integration effort only when a team has several applications and data sources?
8. A tool server holds read access to a whole document store. Name two risks and a control for each.
9. Using Figure 4, decide whether a team should abstract its summarisation prompts, and justify the decision.
10. A team changes the model behind one workflow and sees no obvious problem. Describe what the change-control process should have required before release.
11. What makes an evaluation set representative, and why does owning it matter?
12. Routing decisions depend on a human-applied tag. Explain the failure mode and how to remove the dependency.
13. Compare the three architectural options in Table 1 for a regulated team with several use cases.

### Answer Key

1. A model gateway is the single point through which applications reach models. It can apply identity and role checks, data-class routing, output checks and logging of metadata, and it can enforce limits.
2. Stacks fail at their joints because data and control pass between layers that were designed separately. The joint to inspect first is usually the one between identity and retrieval, or between tools and the model, because permissions and data classes must survive the handover.
3. Identity and governance: shared accounts or data used outside its purpose. Gateway: calls that bypass it. Retrieval: documents returned to users not allowed to read them. Tools: overly broad access. Workflow: undocumented steps changed by hand. Review: skipped under time pressure. The evaluation bar, which spans all layers, fails when a regression after a change goes unnoticed.
4. Permissions change after indexing, so an index built with the permissions of its builder may return documents that the requester may not see. Checking permissions at query time, and testing that check, is needed in addition to any indexing-time rule.
5. The study showed that pairing a generator with a retrievable index improved performance on open-domain benchmark tasks. Its limits are that the tasks and index were benchmarks, not a team's own document collections, and that retrieval quality in practice is a separate engineering problem.
6. The host is the application that coordinates the model. Clients are created by the host, each connected to one server. Servers expose resources, tools and prompts. A client connects to one server; a host may run several clients.
7. A standard interface lets one tool server serve several applications, which amortises the cost of building it. With one application and one data source, a bespoke connector is often simpler and just as safe.
8. Risk one: every application using the server can reach all the data. Control: scope the server to the minimum data and actions. Risk two: a result can carry instructions that manipulate the model. Control: treat tool results as untrusted input.
9. The answer depends on the team's judgement. A reasonable conclusion is to abstract the prompts, because they are commodities that must be versioned and portable, and their evaluation depends on being able to run them against a different model. The decision should be recorded with its reasoning.
10. The change should have been proposed, evaluated against the fixed set against the baseline, released to a limited group, monitored on the same measures, and approved for full release only if quality held. A change without a baseline cannot show that nothing changed.
11. A representative set is drawn from real work and includes awkward cases known to cause trouble. Owning it matters because it is the team's measure of its own needs, and a vendor's test cannot reveal the gaps in the team's work.
12. A human-applied tag fails silently when it is forgotten or applied wrongly, and the wrong route is taken without any error. Remove the dependency by deriving the tag from a system of record, such as the matter type, and re-test the rule on the same traffic.
13. For a regulated team with several use cases, a central gateway with several models gives the most control over data and logs and concentrates risk where it can be guarded. Point tools spread risk in ways that are hard to see. A single integrated platform reduces early integration effort but binds the team to one supplier, which is a larger switching cost for a regulated team that may need to change.

---

## Glossary

| Term | Meaning |
|---|---|
| Architecture (of a stack) | The decisions about layers, interfaces, ownership and data flow in a stack. |
| Change control | The discipline of proposing, testing, releasing and reversing changes to a stack. |
| Evaluation set | A fixed set of test cases with reference answers or scoring rules, run against each change. |
| Gateway | A single point through which applications reach models, for access, routing, logging and policy. |
| Host (protocol) | The application in the Model Context Protocol that coordinates the model and creates clients. |
| Model Context Protocol | An open protocol for connecting AI applications to tools, data and prompt templates. |
| Permission-aware retrieval | Retrieval that filters results by the requester's access rights to source documents. |
| Portability | The ability to change a component without rebuilding the stack around it. |
| Prompt injection | Input, including retrieved text, crafted to override or manipulate a model's intended behaviour. |
| Retrieval-augmented generation | Generating an answer with reference to passages retrieved from an external index. |
| Routing | Selecting which model handles a given request, according to a documented rule. |
| Tool server | A component that exposes tools, data or prompts to applications through a standard interface. |
