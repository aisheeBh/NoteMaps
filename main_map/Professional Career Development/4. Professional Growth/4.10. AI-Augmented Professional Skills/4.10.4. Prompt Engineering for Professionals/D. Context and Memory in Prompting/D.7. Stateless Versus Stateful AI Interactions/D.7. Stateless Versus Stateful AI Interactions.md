# D.7. Stateless Versus Stateful AI Interactions

Two teams build assistants for the same bank on the same model. The first team's assistant replays the full conversation from its own database on every request, so each request is a complete, self-contained document that can be stored, audited and re-run.

The second team's assistant relies on the provider to keep the session, so the application sends only the new message and a session reference. Both assistants appear to remember the customer. When the first team investigates a complaint, it can reproduce exactly what the model saw. The second team must ask the provider what was retained, for how long, and whether the same session can be recreated. The difference is not in the model's intelligence.

It is in where the memory lives, and who is responsible for it.

> **Definition — Stateless interaction:** an interaction in which each request carries everything the model needs, and the model retains nothing between requests.

> **Definition — Stateful interaction:** an interaction in which some memory of earlier requests is kept by a system other than the model's single request, such as the application, the provider's session store or a separate memory service, and is used to build later requests or to answer them.

**Why it matters**

- Where memory lives determines what can be audited, what is private, what can be deleted, what survives a failure, and what a later reader can reproduce.
- The choice affects cost, because the amount of material sent in each request depends on how much state the design resends or refers to.
- Many people hold a single, unexamined picture of "the AI remembers me". Professional design begins by replacing that picture with a precise account of where each piece of state is stored.

---

## Where the State Lives

Memory in an AI interaction can sit in several places. A single application may use more than one.

- **In the application** — the builder's own database holds the transcript, and the application assembles each request from it.
- **In the provider's session** — the provider stores the conversation state, and the application refers to it instead of resending the history.
- **In a separate memory service** — a store of facts or summaries, queried and inserted into requests as needed.
- **In the user's hands** — the person pastes the earlier material, or a document they keep, into the request.
- **In the model's weights** — knowledge learned in training. This is not memory of the conversation, and it cannot be changed by the conversation. A model trained earlier does not "learn" a user's preferences in this sense.

**Figure 1.** Where the state of a conversation can be kept, and what the request carries in each case. Schematic.

![Figure 1. Where the state of a conversation can be kept, and what the request carries in each case](fig-D7-state-locations.svg)

> **Key point:** whichever place holds the state is the place that must be governed. A design that is stateless from the model's view can still be stateful in the application, and the application is usually where the risk sits.

---

## What the Provider Documentation Says

OpenAI's guide on conversation state states that "each text generation request is independent and stateless", so multi-turn conversations must be built by providing the additional messages in each request. The same guide says that OpenAI's APIs "make it easier to manage conversation state automatically", so that the application does not have to pass every input manually on every turn. The two statements describe the same mechanism from two sides: the model itself keeps nothing, and the surrounding system decides whether to resend or to refer.

The guide's automated options carry state through the provider's own objects, so the organisation still needs to know what those objects keep.

This pattern is general, not specific to one provider. A design choice is always a choice about the system around the model.

---

## Comparing the Two Designs

| Attribute | Stateless (application holds and resends) | Stateful (system keeps and refers) |
|---|---|---|
| Reproducibility | High: each request can be stored and re-run | Lower: depends on what the holding system retains |
| Audit | Direct: the application holds the exact input | Requires the provider or service to supply records |
| Privacy and deletion | Governed by the application's own retention rules | Governed by the holding system's rules, which must be checked |
| Request size | Grows with resent history unless managed | Smaller requests, because history is not resent |
| Failure recovery | Re-send from the stored transcript | Depends on the session surviving the failure |
| Consistency across versions | Easy to freeze a version and replay it | Changes to the holding system can alter later answers |
| Build effort | Must build history management | Less to build, more to specify and verify |

**Figure 2.** A two-by-two view of when each design suits the work. Schematic.

![Figure 2. A two-by-two view of when each design suits the work](fig-D7-choice-matrix.svg)

---

## Stateless Design in Practice

### The request as a document

- Each request is assembled from stored parts: standing instructions, selected history, attached material and the new message.
- Because the assembly is deterministic, the same stored inputs produce the same request, which is why such designs are easy to test and audit.
- The application can version the assembly rules, so that a change to how history is selected is itself traceable.

**Figure 3.** The request flow of a stateless design, with the application holding every element. Schematic.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant U as User
    participant A as Application store
    participant M as Model
    U->>A: New message
    A->>A: Select stored history and instructions
    A->>M: Complete request, all state included
    M-->>A: Reply
    A->>A: Store reply and the exact request
    A-->>U: Reply shown
    Note over A: The stored request can be replayed for audit
```

### Costs and limits

- Resending history increases the request size as the conversation grows, so the stateless design carries a cost that rises with use.
- Application-held state must be secured, backed up and deleted on schedule. The model provider does not make the application's records safe.
- The application must manage its own failure handling, such as retrying a request that timed out.

---

## Stateful Design in Practice

### Referring instead of resending

- The application stores a reference to a session held elsewhere and sends only the new message with that reference.
- The provider or service assembles the history from its own store.
- The design is simpler for the application, and it can reduce the size of each request.

**Figure 4.** The request flow of a stateful design, in which the session holds the history. Schematic.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant U as User
    participant A as Application
    participant S as Session store
    participant M as Model
    U->>A: New message
    A->>S: Reference to the session plus the new message
    S->>M: Assembled history plus the new message
    M-->>S: Reply recorded in the session
    S-->>A: Reply and session reference
    A-->>U: Reply shown
    Note over S: Retention and deletion are set by the session store
```

### What must be verified

- **Retention** — how long the session persists, and whether it can be deleted on request.
- **Visibility** — what records can be obtained for audit, and in what form.
- **Recovery** — what happens if a session is lost or expires mid-task.
- **Change control** — whether the holding system can change in ways that alter later answers, and whether the change is notified.

> **Watch out:** stateful convenience can hide a governance gap. When the provider holds the history, the organisation may not know what was kept, which means it cannot answer a complaint, a subject-access request or an audit question without asking the provider.

---

## Mixed Designs

Most production designs combine the two.

- **Application-held pinned facts** — a short list of essential facts kept by the application and sent in each request, so that the most important state is always under the application's control.
- **Provider-held session** — the bulk of the conversation, with the application holding references and a record of decisions.
- **Separate memory store** — facts or summaries retrieved and inserted into requests where needed.

The mixed design is harder to explain, but it can separate what must be governed tightly from what can be convenient. The discipline is to know, for each kind of state, where it lives and who answers for it.

**Figure 5.** A decision flow for choosing where each kind of state should be held.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S["A kind of state"]
    A{"Is it personal, regulated<br/>or needed for audit?"}
    B{"Must it survive<br/>a session expiry?"}
    C{"Is it bulky and<br/>only sometimes needed?"}
    APP["Hold in the application<br/>under its own retention rules"]
    SES["Hold in the session<br/>with verified retention"]
    MEM["Hold in a memory store<br/>and retrieve when needed"]
    CHK["Record where it lives<br/>and who answers for it"]

    S ==> A
    A -- "yes" --> APP
    A -- "no" --> B
    B -- "yes" --> APP
    B -- "no" --> C
    C -- "yes" --> MEM
    C -- "no" --> SES
    APP --> CHK
    SES --> CHK
    MEM --> CHK

    class S core
    class A,B,C key
    class APP good
    class SES accent
    class MEM accent
    class CHK caution
```

---

## Worked Example (illustrative): Choosing a Design for a Complaint Assistant

1. **Situation:** a building society (illustrative) wants an assistant that helps staff handle complaints over several days.
2. **Kinds of state:** complaint facts (regulated, must be auditable); the customer's stated preferences (personal, needs deletion rules); general product knowledge (not personal, no state needed); the draft response (working material).
3. **Decisions:**
   - complaint facts are held in the application's case system, and each request carries the relevant fields;
   - preferences are held by the application, with the retention schedule of the case system;
   - product knowledge is supplied as retrieved material, not as state;
   - drafts are held as versioned records in the case system.
4. **Result:** each request can be replayed from the case system; a subject-access request is answered from one store.
5. **Trade-off:** the request is larger than a stateful design would send, and the team pays for more storage and more code.

> **Watch out:** the design is only as good as its inventory. A kind of state that nobody listed, such as a note typed into a free-text field, can end up in an unexamined store.

---

## Case Study (illustrative): A Provider Session That Outlived Its Purpose

- **Situation:** an insurance firm (illustrative) used a provider-held session for a claims-triage assistant, with sessions retained for a long period by default.
- **Problem:** during a review, the firm could not say how many sessions contained customers' health information, nor confirm that deletion requests had reached the sessions.
- **Diagnosis:**
  - the application stored only session references, so the firm had no inventory of what was kept;
  - deletion requests were applied to the application's database but not to the session store;
  - the retention period was not documented in the firm's own records of processing.
- **Actions:**
  1. Created an inventory of every kind of state, with its location and retention rule.
  2. Shortened session retention to the period the claims process required (illustrative).
  3. Moved health-related fields into the case system, and sent only the fields a request needed.
  4. Added deletion to the workflow for both the case system and every session reference.
- **Result:** the inventory answered the review's questions; deletion requests were confirmed in a test of fifty cases (illustrative).
- **Side effects and caveats:**
  - some claims staff lost the convenience of resuming long sessions, and the case system needed a summary view;
  - the team had to recheck the provider's documentation each time its retention behaviour changed.
- **Lesson:** a stateful design moves memory out of sight. Visibility has to be designed back in through an inventory and clear ownership.

---

## Open Questions

- **How should organisations audit state held by a provider they do not control?**
  - Contractual and technical means exist, but their reliability for complex sessions is not well established.
- **Will provider-held state become the norm, and what will that do to portability?**
  - Moving a stateful interaction between providers may be hard, and the consequences are not yet well understood.
- **How should the rights to delete and to access conversational records be applied to memory that is partly in the weights?**
  - The model's training is not a store that can be edited per user, which makes such rights hard to honour in full.

---

## Summary

- A **stateless** interaction sends everything in each request; a **stateful** one keeps some state in a system other than the single request.
- State can live in the application, the provider's session, a memory service, the user's own material, or the model's training; the model's training is not a memory of conversations.
- OpenAI's guide on conversation state says that each text generation request is independent and stateless, and that its APIs make it easier to manage conversation state automatically.
- Stateless designs are easier to replay and audit; stateful designs are simpler to build but move governance into systems that must be verified.
- Most production designs mix the two, holding essential and regulated state under the application's control.
- Build an **inventory** of every kind of state, with its location, retention rule and owner.

---

## Self-Check

1. Define stateless and stateful interactions and state one difference that matters for audit.
2. List five places where the state of a conversation can be held.
3. Why is model training not a memory of a particular conversation?
4. What does the OpenAI guide on conversation state say about each request?
5. Compare reproducibility in stateless and stateful designs.
6. Why can a stateless design still have governance risks?
7. What must be verified about a provider-held session before relying on it?
8. In the complaint example, why was product knowledge treated as retrieved material rather than state?
9. What went wrong in the insurance case, and which single practice would have prevented most of it?
10. Give one advantage and one disadvantage of storing only session references in the application.
11. Describe the decision steps in the figure for choosing where a kind of state lives.
12. Why does an inventory of state matter more in stateful designs?
13. A team argues that a stateful design needs no governance because the provider handles it. Respond.

### Answer Key

1. A stateless interaction carries everything each request needs and the model retains nothing; a stateful one keeps memory in another system. For audit, a stateless design can store and replay exact inputs, while a stateful design needs records from the holding system.
2. The application's database, the provider's session store, a separate memory service, the user's own pasted material, and (as a non-conversational store) the model's training.
3. Training shapes general capability; it does not record the content of a particular conversation, and conversations do not change the trained model in that way.
4. Each text generation request is independent and stateless, so multi-turn conversations must be built by providing the additional messages in the request; the APIs also make it easier to manage conversation state automatically.
5. Stateless designs can store and re-run the exact request. Stateful designs depend on what the holding system retains and can supply, which may not reproduce every detail.
6. The application holds the state and must secure, retain and delete it; the model provider does not make it safe. Governance is always needed where state lives.
7. Retention period, deletion capability, records available for audit, recovery if the session expires, and change control of the holding system.
8. Product knowledge is not personal and is not a record of the interaction; supplying it as retrieved material keeps it current and avoids treating shared facts as the customer's state.
9. Deletion and retention were applied to the application but not to the session store, and there was no inventory. An inventory of state with owners and retention rules would have revealed and prevented most of the gap.
10. Advantage: smaller requests and less to build. Disadvantage: the application cannot see or audit the history itself, and depends on the session store for every answer.
11. Check whether the state is personal, regulated or needed for audit; if so, hold it in the application. If not, check whether it must survive session expiry; if so, hold it in the application. Otherwise, if bulky and sometimes needed, use a memory store; if not, a session with verified retention. Record the location and the owner in every case.
12. Because the holding system's contents are not visible to the organisation without an inventory, questions about what is kept cannot be answered reliably.
13. Governance cannot be delegated away. The organisation remains accountable for personal data and records, so it must know what is held, for how long and how it can be deleted or audited, whether or not the provider handles the storage.

---

## Glossary

| Term | Meaning |
|---|---|
| Inventory of state | A record of every kind of conversational state, with its location, retention rule and owner. |
| Memory store | A separate system holding facts or summaries that are retrieved into requests when needed. |
| Replay | Re-running a stored request to reproduce what the model was given. |
| Session reference | An identifier that lets an application refer to a conversation held elsewhere. |
| Stateful interaction | An interaction in which some memory of earlier requests is kept outside the single request. |
| Stateless interaction | An interaction in which each request carries all the state the model needs. |
