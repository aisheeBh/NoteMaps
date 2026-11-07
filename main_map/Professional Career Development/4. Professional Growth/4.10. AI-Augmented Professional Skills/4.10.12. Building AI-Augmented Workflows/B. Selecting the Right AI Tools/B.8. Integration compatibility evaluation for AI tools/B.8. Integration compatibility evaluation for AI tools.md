# B.8. Integration compatibility evaluation for AI tools

A team demonstrates an AI assistant that reads a support ticket and drafts a reply. It works beautifully in the demonstration, which uses a copy of the ticket system with tidy data.

In production, three things go wrong within a week. The assistant cannot sign in through the company's identity provider, so it runs under a shared account with broad rights. It writes dates in a format the ticket system misreads, so reports show the wrong month. And its drafts are saved straight into the customer-facing reply field, bypassing the approval step that the team relies on. 

The tool did what it was built to do. What failed was its fit with the systems around it.

> **Definition — Integration compatibility:** the degree to which an AI tool can exchange data, identity and events with the systems it must work with, reliably, securely, observably and at an acceptable operational cost.

**Why it matters**

- A tool's value depends on the workflow it sits in. Work that must be copied between systems by hand gains little from an assistant.
- Integrations are where the most significant technical risks appear: access beyond the user's rights, corrupted records and untraceable changes.
- The integration, not the tool, is usually the largest source of maintenance work and ongoing cost.
- Compatibility problems found late cost far more than those found by testing against the real systems early.

---

## The Layers of Compatibility

Integration can be assessed as a stack. A failure at any layer can stop the workflow, so each layer needs its own test.

- **Identity** — how the tool recognises each user.
  - Single sign-on through the organisation's identity provider, typically using OAuth 2.0 (published as RFC 6749 in October 2012) or SAML.
  - Automatic creation and removal of accounts, commonly through the SCIM protocol (RFC 7644, September 2015).
- **Authorisation** — what the tool may do, on whose behalf.
  - **Delegated access** acts with the user's own rights; **service access** acts with a single account's rights.
  - Delegated access is usually the safer default because it keeps the existing permission boundary.
- **Data exchange** — how information moves.
  - Interfaces (APIs, file exports, database connections) and their formats.
  - Schema agreement: field names, types, required values and allowed codes.
  - Conventions for dates, time zones, currencies, units and character encodings.
  - Shared identifiers, so that a customer or a case in one system is recognised as the same one in another.
- **Events and triggers** — how the tool learns that something has happened.
  - Webhooks (the source system pushes an event) versus polling (the tool asks at intervals).
  - Consequences for latency, duplicate events and missed events.
- **Write-back** — how results are stored in another system.
  - Which fields may be written, whether writes overwrite or append, and whether a human must approve them.
  - Whether a write can be reversed and whether the change records who or what made it.
- **Reliability** — how the integration behaves under stress.
  - Rate limits, timeouts, retries, error messages and what happens when a service is down.
  - Idempotency: whether repeating a request creates a duplicate.
- **Observability** — whether anyone can tell what happened.
  - Logs that record the user, the source and target records, the time and the outcome.
- **Change and exit** — how the integration survives updates and departures.
  - Versioning, notice of breaking changes, a test environment that mirrors production, and the ability to export data and remove the connection.

> **Key point:** most integration failures are **schema, permission or write-back** failures, not failures of the model's language ability. The model may be excellent and the integration still unsafe.

**Figure 1.** The layers that an integration must pass through, from identity to exit.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000

    I["Identity<br/>who is the user"]
    A["Authorisation<br/>whose rights apply"]
    D["Data exchange<br/>schema, formats, identifiers"]
    E["Events and triggers<br/>push or poll"]
    W["Write-back<br/>overwrite, append, approve"]
    R["Reliability<br/>limits, retries, duplicates"]
    O["Observability<br/>logs of every action"]
    X["Change and exit<br/>versions, export, removal"]

    I ==> A ==> D ==> E ==> W ==> R ==> O ==> X

    class I,A key
    class D,E detail
    class W caution
    class R,O detail
    class X good
```

---

## Authorisation and the Permission Boundary

The most consequential design choice is whose rights the tool uses.

- **The user's rights** — the assistant reads only what the person could read. Access follows the existing permissions and needs no separate policy.
- **A service account** — the assistant reads what the account can read. If the account is broad, every user of the tool inherits that breadth.
- **Shared credentials** — the worst option. Changes cannot be attributed to a person, and removing one leaver's access may break the integration.

> **Remember:** an integration should never allow a user to see or change something they could not reach directly. If the design needs a service account, restrict it to the minimum records and actions required, and log every use.

> **Watch out:** a connector that is "read-only" may still expose sensitive content through a summary. Check what the tool returns to the user, not only what it is permitted to fetch.

---

## Choosing an Integration Pattern

Integration patterns differ in control, speed and maintenance burden. The choice should follow the workflow, not the convenience of the demonstration.

| Pattern | How it works | Control over data and rights | Speed to set up | Ongoing maintenance |
|---|---|---|---|---|
| Native connector | The vendor provides a ready-made link to a named system | Depends on the connector's scopes; check read and write separately | Fast | Vendor-dependent; upgrades arrive on the vendor's schedule |
| API integration through middleware | The organisation builds or configures a layer that calls both systems | High; the layer can enforce rules, approvals and logging | Slow | High; the organisation owns the code |
| File exchange | Exports and imports on a schedule or by hand | Limited to what the file contains; easy to audit | Fast | Low technically, high in manual effort |
| Browser or desktop extension | The tool runs beside the user's application | Depends on what the extension can read on the page or screen | Fast | Fragile; breaks when the application's interface changes |
| Standard tool protocol | The tool connects to systems through an open protocol | Depends on the server implementing the protocol and its permissions | Moderate | Shared between protocol server and client |

> **Key point:** a fast pattern that bypasses approvals is not a faster workflow. It is an unmanaged one.

### The Model Context Protocol

The **Model Context Protocol (MCP)** was introduced by Anthropic on 25 November 2024 as an open standard for connecting AI assistants to data systems and tools. Its purpose is to replace many one-off connectors with a common interface.

- **For evaluation:** ask whether the tool supports the protocol at all, which version it implements, and which connectors and permission models it provides.
- **Limits:** a protocol standardises how a connection is made; it does not decide what the connection is allowed to do. Permissions, logging and write controls must still be assessed.
- **Currency:** governance and adoption of standards change; check the current position from the protocol's own documentation before relying on it.

---

## Reliability Under Real Conditions

### Non-determinism

A language model may give different outputs for the same input. A downstream system that expects a fixed format can therefore fail intermittently.

- **Validate every output** against a schema before it is written. Reject or route for review anything that does not conform.
- **Test with repetition.** Run the same input many times and record variation in format, length and content.
- **Separate generation from action.** The model can propose a change; a deterministic rule or a person decides whether it is written.

### Limits, errors and duplicates

- **Rate limits** — the number of requests allowed in a period. A burst of activity can exhaust the quota and block other users.
- **Timeouts and retries** — a retry after a timeout may repeat a write that already succeeded. Idempotency keys or duplicate checks prevent this.
- **Partial failure** — a workflow may fail after step three of five. The evaluation must check that the system can recover without corrupting records.
- **Degraded mode** — what users see when the tool is unavailable. If the workflow then silently continues without the check, the integration has failed safely only on paper.

> **Watch out:** a successful test on ten records says little about behaviour on ten thousand. Test volume, concurrency and unusual values such as very long text, empty fields and special characters.

---

## Case Study (Illustrative): A Ticket Summariser That Overwrote Records

- **Situation:** a customer-support team of twenty adopted an assistant to summarise long tickets and to fill the resolution field.
- **Problem:** after four days, managers noticed that resolution text had replaced existing entries in some tickets, and that several reports showed dates one month off.
- **Diagnosis:**
  1. The integration used a shared service account with write access to all ticket fields.
  2. The field that received summaries had been designed for final resolutions, but the tool wrote to it on every save, overwriting earlier text.
  3. The tool's date output followed one convention; the ticket system expected another, and the mismatch was silent for dates on the 1st to the 12th.
  4. No log recorded which automated action had changed which record.
- **Actions:**
  1. The shared account was replaced with delegated access, so each change carried the user's rights.
  2. Summaries were redirected to a new, append-only note field.
  3. A schema check rejected dates that did not match the system's convention, and routed them for review.
  4. Every write was logged with the user, the source, the record and the time, and the team could reverse a write.
  5. A staging copy was used for every future change.
- **Result:** no further overwrites were recorded, date errors stopped, and the team could audit every automated change.
- **Side effects:** the workflow took longer, because each summary now needed a human to move it into the resolution field.
- **Lesson:** the integration needed design, not just a connection. The safest path was also the slowest, and the team accepted that trade-off deliberately.

---

## Worked Example (Illustrative): Weighted Scoring With Gates

Scoring every criterion with a weight can hide a fatal weakness, so compatibility assessments usually combine **gates** (requirements that must be met) with **weights** (for comparing acceptable options).

| Criterion | Weight | Tool A (score 1–5) | Tool B (score 1–5) |
|---|---|---|---|
| Identity integration | 25% | 4 | 3 |
| Permission inheritance | 25% | 2 | 4 |
| Write-back controls | 20% | 3 | 4 |
| Schema fit | 15% | 4 | 3 |
| Observability | 15% | 2 | 4 |
| **Weighted total** | 100% | **3.0** | **3.6** |

*Illustrative figures.*

1. **Apply the gates first.** Set a rule that permission inheritance and write-back controls must each score at least 3. Tool A scores 2 on permission inheritance and fails, however good its total.
2. **Compute the weighted totals for options that pass.** Tool B's total is 3.6 (for example, 3 × 0.25 + 4 × 0.25 + 4 × 0.20 + 3 × 0.15 + 4 × 0.15 = 3.6).
3. **Ask what the scores mean.** Score 2 on permission inheritance means the tool cannot respect the boundary without a workaround. That is a design decision for the security review, not a number to be averaged.
4. **Record the rationale.** Each score should cite the test that produced it.

> **Watch out:** a weighted total invites false precision. Use it to order options that pass the gates, not to justify approving a tool with a failed gate.

---

## Evaluation Method

1. **Inventory the systems.** List every system the tool must read from and write to, and the people who own each one.
2. **Map the data flows.** For each flow, record the direction, the fields, the frequency and the volume.
3. **Write testable requirements.** For example: "a user without access to a case cannot retrieve its summary through the tool."
4. **Build a test matrix.** Cover normal use, malformed input, duplicate events, permission boundaries, timeouts, rate limits, large inputs and concurrent use.
5. **Test in a copy of production** with synthetic data that mirrors the field types and edge cases.
6. **Verify write-back.** Confirm what changed, who or what changed it, whether it can be reversed and whether an approval step was respected.
7. **Assess operations.** Estimate set-up effort, monitoring, support load, cost per use at expected volume, and the vendor's process for breaking changes.
8. **Decide with owners.** Name the person who will own the connection, the review schedule and the exit plan.

**Figure 2.** The integration evaluation as a sequence of gated steps.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000

    S1["1. Inventory systems<br/>and owners"]
    S2["2. Map data flows<br/>read and write"]
    S3["3. Write testable<br/>requirements"]
    S4["4. Test matrix in<br/>a production copy"]
    G{"Gates passed?"}
    S5["5. Operational<br/>assessment"]
    S6["6. Decision with<br/>named owners"]
    RE["Redesign and re-test"]

    S1 ==> S2 ==> S3 ==> S4 ==> G
    G -- "yes" --> S5 ==> S6
    G -- "no" --> RE
    RE -.-> S4

    class S1,S2,S3 key
    class S4 detail
    class G accent
    class S5 detail
    class S6 good
    class RE accent
```

**Figure 3.** A governed write-back, in which the tool proposes a change and a person approves it.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant U as User
    participant T as AI tool
    participant V as Validation rule
    participant H as Approver
    participant S as Source system
    participant L as Audit log
    U->>T: Request summary for case
    T->>S: Read case with user rights
    S-->>T: Case fields
    T->>V: Proposed summary and fields
    V-->>T: Schema check passed or failed
    T->>H: Proposed write for review
    H->>S: Approve write
    S->>L: Record user, tool, record and time
    S-->>U: Updated case visible
```

**Figure 4.** Where a request can fail, and what the design should do at each point.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    R["Request from user"]
    A{"Authenticated and<br/>authorised?"}
    F{"Output matches<br/>schema?"}
    T{"Timeout or<br/>rate limit?"}
    W{"Write already<br/>applied?"}
    OK["Write once,<br/>log, reversible"]
    D1["Deny and log attempt"]
    D2["Hold and route<br/>for review"]
    D3["Retry with backoff<br/>and idempotency key"]
    D4["Skip duplicate<br/>and log"]

    R ==> A
    A -- "no" --> D1
    A -- "yes" --> F
    F -- "no" --> D2
    F -- "yes" --> T
    T -- "yes" --> D3
    T -- "no" --> W
    D3 -.-> W
    W -- "yes" --> D4
    W -- "no" --> OK

    class R core
    class A,F,T,W key
    class D1,D2 caution
    class D3 accent
    class D4 detail
    class OK good
```

---

## Mapping Data Between Systems

Many integration failures occur in the mapping between two systems that describe the same thing differently. A mapping defines, for each field, where a value comes from, how it is transformed, how it is checked and what happens when the check fails.

- **Source and target definitions** — the exact field, its type, length, allowed values and whether it is mandatory.
- **Identifiers** — how a record in one system is matched to the same record in another. Matching on names is fragile: two customers may share a name, and one may be spelled three ways. Use stable identifiers where they exist, and review matches that depend on fuzzy rules.
- **Transformations** — conversions such as date formats, time zones, currency units and category codes. Each should be written down and tested at the edges, such as dates near a month boundary or a change of clocks.
- **Validation** — checks before writing: required fields, ranges and allowed codes.
- **Failure handling** — what happens to a record that fails: rejected, held for review, or written with a flag. A silent default is the most dangerous choice.
- **Versioned mappings** — when a source changes a field, the mapping is updated, tested and kept in its earlier version so that past writes can be reconstructed.

> **Key point:** a mapping that the owners of both systems have never reviewed together is an assumption, not a specification.

**Figure 5.** Each mapped value passes through transformation and validation, and every outcome is logged.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    SF["Source field<br/>type and allowed values"]
    TR["Transform<br/>dates, zones, codes"]
    V{"Passes validation<br/>and identifier match?"}
    TF["Target field<br/>written once"]
    H["Held for review<br/>or rejected"]
    LG["Log every mapped value<br/>and outcome"]

    SF ==> TR ==> V
    V -- "yes" --> TF
    V -- "no" --> H
    TF ==> LG
    H ==> LG

    class SF key
    class TR accent
    class V accent
    class TF good
    class H caution
    class LG core
```

## Common Compatibility Failures

- **Demonstration data.** The test system has clean dates, one language and no duplicates; production does not.
- **Read-only confusion.** The vendor says the tool "works with" a system; the connector reads but cannot write, or writes without approval.
- **Schema drift.** A field is renamed or repurposed and the integration continues to run, writing into the wrong place.
- **Silent conversion.** Dates, currencies or codes are changed without an error.
- **Lock-in.** Data and workflows can be exported only in a proprietary form, which makes exit expensive.
- **Unlogged change.** Records change and nobody can say why.
- **Vendor update.** A release changes behaviour and breaks a dependent workflow with no notice.

> **Mnemonic — "SCHEMA":** Schema, Credentials, Hand-offs between systems, Errors, Monitoring, Access rights.

---

## Open Questions

- **How should integrations be tested when outputs vary?**
  - Standard test suites assume fixed outputs; statistical test designs for language-model integrations are still developing.
- **Who is accountable when an assistant writes across several systems?**
  - Responsibility can fall between the tool provider, the integration builder and the business owner, and the boundaries are not yet settled in most organisations.
- **Will standard protocols reduce integration cost in practice?**
  - Protocols reduce the number of bespoke connectors, but permissions and write controls still need to be designed for each use.
- **How should long-term maintenance be budgeted?**
  - Integrations change as systems and tools change; the cost of keeping them correct is often underestimated at the time of approval.

---

## Summary

- **Integration compatibility** = whether a tool can exchange data, identity and events with the systems it must work with, reliably, securely, observably and affordably.
- Assess the **layers**: identity, authorisation, data exchange, events, write-back, reliability, observability, and change and exit.
- Prefer **delegated access** over shared service accounts, so the existing permission boundary holds.
- Choose an **integration pattern** by control, speed and maintenance; a fast pattern that bypasses approval is an unmanaged one.
- Validate every model output against a **schema** before it is written, and test with repetition, because outputs vary.
- Test **limits, duplicates and partial failure**; a small test does not predict behaviour at volume.
- Use **gates** for requirements that must be met, and **weights** only to compare options that pass.
- Verify **write-back**: what changed, who or what changed it, whether it can be reversed and whether approval was respected.
- The **Model Context Protocol** (introduced 25 November 2024) standardises connections, but not permissions or write controls.
- Plan **ownership, versioning and exit** before approval, not after the first failure.

---

## Self-Check

1. Define integration compatibility and explain why a successful demonstration does not establish it.
2. Name the layers of compatibility and give one failure that each could produce.
3. Compare delegated access with a shared service account, and state which is safer and why.
4. Why is a "read-only" connector not automatically safe?
5. Choose between a native connector and a middleware integration for a workflow that writes to a customer record. State the trade-offs.
6. What does the Model Context Protocol standardise, and what does it leave to the implementer?
7. Explain why model non-determinism matters for a downstream system, and describe two responses.
8. Why must write operations be idempotent when retries are possible?
9. In the ticket case, identify the design failures that allowed overwrites and silent date errors.
10. Explain the difference between a gate and a weight in a compatibility score, and apply it to a tool that fails one must-have requirement.
11. Describe the steps of a test matrix for a write-back integration.
12. Why is an unlogged change a compatibility problem and not only a security problem?
13. A vendor says its connector supports a system. List four questions you would ask before accepting that claim.
14. Design an integration evaluation for an assistant that reads contracts from a document system and writes summaries to a case-management system, specifying the layers tested, the gates, the test matrix and the ownership arrangements.

### Answer Key

1. Integration compatibility is how well a tool exchanges data, identity and events with the systems it must work with, reliably, securely, observably and affordably. Demonstrations use clean, separate data and rarely test identity, permissions, write-back or volume.
2. Identity: the tool cannot recognise users, so it falls back to a shared account. Authorisation: it reads records the user should not see. Data exchange: a field mismatch corrupts a record. Events: duplicate or missed triggers. Write-back: unapproved overwrites. Reliability: a timeout repeats a write. Observability: no record of who changed what. Change and exit: a vendor update breaks the workflow with no notice.
3. Delegated access acts with the user's rights and keeps the existing permission boundary. A shared account acts with its own rights, so every user inherits them, and changes cannot be attributed. Delegated access is generally safer, though it needs the identity layer to work.
4. A read-only connector can still expose sensitive content through summaries or outputs, and read access can be combined with other tools to cause a write elsewhere. The output path must be assessed too.
5. A native connector is faster to set up but depends on the vendor's scopes and upgrade schedule. Middleware takes longer and needs ownership, but it can enforce approvals, validation and logging. For a write to a customer record, the controls usually favour middleware or a configured approval step.
6. It standardises how a connection between an assistant and a data system or tool is made. It does not decide the permissions, logging, validation or write controls, which the implementer must design and test.
7. The same input can produce different outputs, so a fixed-format receiver can fail intermittently. Responses: validate every output against a schema before writing, route failures to review; test with repeated runs to measure variation; separate generation from the decision to write.
8. A retry after a timeout may repeat a write that already succeeded. Idempotency, such as a unique request key or a duplicate check, ensures that repeating the request does not create a second change.
9. The tool wrote summaries to a field intended for final resolutions, on every save, so it overwrote earlier text. The shared account allowed broad writes. The date format convention differed and no validation caught it. No log recorded the automated changes.
10. A gate is a must-have requirement that must be met regardless of total score; a weight expresses relative importance among options that pass. A tool that fails a gate should be rejected even if its weighted total is high.
11. Normal use; malformed input; duplicate events; permission boundary tests with users who lack access; timeouts and rate-limit responses; large and unusual values; concurrent writes; recovery after partial failure. For each case, record the expected and observed result.
12. An unlogged change cannot be audited, reversed or explained, so errors spread unnoticed and the organisation cannot demonstrate control. That is an integrity and operational failure as well as a security one.
13. Which objects can be read and which written? Does writing pass through an approval step? What permissions does the connector use, and are they delegated? How are schema changes and breaking updates communicated? Can the data and configuration be exported on exit?
14. Layers tested: identity, delegated authorisation, read of contracts, schema of summaries, write-back with approval, reliability and logs, change and exit. Gates: delegated permissions must hold, and every write must be approved and logged. Test matrix: contracts with unusual formats, scanned and malformed files, access by unauthorised users, duplicate triggers, timeouts, and concurrent summaries for one case. Ownership: a named integration owner, a business owner for the case-management data, a security reviewer for access, and a scheduled review after each vendor release.

---

## Glossary

| Term | Meaning |
|---|---|
| Delegated access | An integration that acts with the rights of the user who invoked it. |
| Gate | A requirement that must be met before an option is considered, regardless of its total score. |
| Idempotency | The property that repeating a request produces the same result as making it once. |
| Integration compatibility | The degree to which a tool exchanges data, identity and events reliably, securely and affordably with other systems. |
| Middleware | A layer that sits between systems and can enforce rules, validation and logging. |
| Model Context Protocol | An open standard for connecting AI assistants to data systems and tools. |
| Native connector | A ready-made link between an AI tool and a named system, provided by the vendor. |
| Non-determinism | Variation in a model's output for the same input. |
| Rate limit | A cap on the number of requests a system accepts in a period. |
| Schema | The agreed structure of fields, types and allowed values in a data exchange. |
| Service account | A non-human account used by an integration, with its own rights. |
| SCIM | A standard protocol for provisioning and removing user accounts across systems. |
| Webhook | A mechanism by which a source system sends an event to another system when something happens. |
| Write-back | Storing an AI tool's results in another system. |
