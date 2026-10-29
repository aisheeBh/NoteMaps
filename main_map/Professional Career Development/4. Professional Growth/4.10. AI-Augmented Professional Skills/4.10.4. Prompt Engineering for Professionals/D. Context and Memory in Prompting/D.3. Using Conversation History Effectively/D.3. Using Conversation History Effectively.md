# D.3. Using Conversation History Effectively

A job seeker spends forty minutes with an AI coaching assistant. In the second message she explains that she is moving from marketing into data analysis and that she has no formal statistics training. Much later, after reviewing several drafts, she asks for a cover letter. The letter that comes back presents her as an experienced marketer applying for a marketing role, with no mention of analysis. The assistant did not forget the conversation in any everyday sense.

The earliest and most important fact had been pushed out of the part of the history that the application sent, or had been overwhelmed by later material. The fault lies in how the history was managed, not in the question.

> **Definition — Conversation history:** the sequence of earlier messages, from the user, the model and any tools, that an application includes in a later request so that the model can continue the interaction coherently.

**Why it matters**

- Most useful interactions take several turns. Later requests depend on what was said earlier: goals, constraints, corrections and decisions.
- Because history is resent, every earlier message costs space in every later request. Carelessly growing history makes requests longer, slower and more expensive, and it dilutes the material that matters.
- Because history carries the model's own earlier answers, errors can persist and be repeated. History is therefore both a source of continuity and a channel for mistakes.
- Managing history is a design decision that the user rarely sees and the builder always owns.

---

## How History Reaches the Model

### The mechanics in plain terms

- In many systems the application stores the conversation and assembles a new request each turn. The request typically contains the standing instructions, the earlier messages (or a selection of them), and the new user message.
- The model does not hold the conversation between turns. Whatever continuity appears is the result of what the application chose to send.
- Some hosted services can store conversation state on the provider's side and manage what is included, so that the application does not resend everything. Even then, the same principle holds: what is included in the request is what the model can use.

> **Key point:** the history a user sees and the history a model receives are different objects. The user sees the whole transcript; the model sees a selection, shaped by a design choice.

### What grows, and when

- Each turn adds the user's message and the model's reply.
- Tool outputs, such as search results or pasted documents, can add far more than the conversational text around them.
- If the application sends everything every time, the request grows with every turn, and so does the cost of reading it.

**Figure 1.** How the request grows when every earlier turn is resent, compared with a selected history. Schematic; not measured.

![Figure 1. How the request grows when every earlier turn is resent, compared with a selected history](fig-D3-history-growth.svg)

> **Watch out:** a long history does not guarantee that the model attends to all of it equally. The position effect reported for long inputs applies to history as much as to documents.

**Figure 2.** The order of events in a conversation whose history is resent each turn.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant U as User
    participant A as Application
    participant M as Model
    U->>A: Turn 1: states a goal and a constraint
    A->>M: Instructions plus turn 1
    M-->>A: Reply 1
    A-->>U: Reply 1 shown
    U->>A: Turn 2: corrects the constraint
    A->>M: Instructions, pinned facts, turns 1 and 2
    M-->>A: Reply 2 uses the corrected constraint
    A-->>U: Reply 2 shown
    Note over A,M: Each request carries what the application chose to keep
```

---

## Choosing What to Keep

There is no single correct policy. Each option trades completeness against cost, clarity and the risk of losing what matters.

### Four policies

- **Keep everything** — send the full transcript each turn.
  - *Strength:* nothing is lost; simple to build.
  - *Weakness:* cost and length grow without limit; early facts compete with a growing pile of later material.
- **Keep a recent window** — send only the last few turns.
  - *Strength:* bounded cost; recent detail is sharp.
  - *Weakness:* early goals and constraints silently disappear, as in the job-seeker example.
- **Pin the essentials** — maintain a short, explicit list of facts that must persist (goal, constraints, decisions, preferences) and send it with every request, alongside a recent window.
  - *Strength:* the most important facts are always present, in a compact form.
  - *Weakness:* someone must decide what counts as essential, and keep the list current.
- **Summarise older turns** — replace older history with a compact summary of what was established.
  - *Strength:* keeps the substance of long interactions.
  - *Weakness:* summaries can lose nuance and can introduce errors of their own.

### Comparing the policies

| | Keep everything | Recent window | Pinned essentials | Summarised older turns |
|---|---|---|---|---|
| Cost per request | Grows with every turn | Bounded | Bounded, plus a short list | Bounded, plus a summary |
| Early goals and constraints | Present, but weakly weighted at length | Lost unless pinned | Kept explicitly | Kept if the summary is faithful |
| Main risk | Dilution and drift | Silent loss | Stale or incomplete list | Errors introduced by the summary |
| Effort to build | Low | Low | Moderate: someone maintains the list | Moderate to high |

**Figure 3.** Which parts of an earlier conversation to keep in a later request, for a long interaction.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    H["Earlier turns of a long interaction"]
    P{"Does this turn state a goal,<br/>constraint or decision?"}
    S{"Has a later turn<br/>superseded it?"}
    R{"Is it needed for<br/>the next request?"}
    PIN["Pin it as an essential fact"]
    REP["Replace it with the<br/>later statement"]
    SUM["Fold into a summary<br/>when it is older"]
    DROP["Leave it out of<br/>the request"]
    REC["Keep the last turns<br/>as recent detail"]

    H ==> P
    P -- "yes" --> S
    P -- "no" --> R
    S -- "yes" --> REP
    S -- "no" --> PIN
    R -- "yes" --> REC
    R -- "no" --> DROP
    PIN -.-> SUM

    class H core
    class P,S,R key
    class PIN,REC good
    class REP accent
    class SUM accent
    class DROP caution
```

---

## What Deserves to Persist

### Four kinds of content

- **Goals** — what the user is trying to achieve.
  - *e.g.* "I want a role in data analysis within six months."
- **Constraints** — limits that must hold.
  - *e.g.* "No formal statistics training; cannot relocate."
- **Decisions** — choices already made that later answers should respect.
  - *e.g.* "We agreed to drop the marketing portfolio from the application."
- **Preferences** — stated tastes in tone, format or approach.
  - *e.g.* "Keep answers under two hundred words."

Other content — pleasantries, exploratory digressions, abandoned drafts — usually does not need to persist, although it may be useful for a short period.

### Corrections and supersession

- Users change their minds. A later statement should replace an earlier one, but a model may weigh the earlier text heavily, especially if it appears earlier and at length.
- The safest pattern is to make supersession explicit: record the new value and mark the old one as replaced, so that the request does not contain two competing answers to the same question.
- The same applies to the model's own earlier outputs. A draft that the user rejected should be marked as rejected, not left looking like a current position.

> **Remember:** when history contains a contradiction, the model is not obliged to resolve it in the way the user intended. Make the current state explicit.

**Figure 4.** How a new statement that conflicts with an earlier one is recorded before the next request.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    N["New statement in turn"]
    C{"Does it contradict<br/>a recorded fact?"}
    ADD["Record as a new<br/>current fact"]
    OLD["Mark the earlier fact<br/>as superseded"]
    CHK["Ask the user to confirm<br/>when the change is material"]
    REQ["Next request shows only<br/>current facts as current"]

    N ==> C
    C -- "no" --> ADD
    C -- "yes" --> OLD
    OLD --> CHK
    ADD --> REQ
    CHK --> REQ

    class N core
    class C key
    class ADD,REQ good
    class OLD accent
    class CHK caution
```

### The model's own words

- A model's earlier reply becomes input for its later reply. If the earlier reply contained an error, a later answer may build on it.
- This is a particular risk when a user accepts a wrong claim without checking, because the claim then looks confirmed by the conversation.
- Practical responses include asking the model to restate the facts it relies on, and checking key claims against source material before they enter the history as established facts.

> **Watch out:** a long conversation can gradually drift from the user's original goal, because each reply responds to the previous one. A periodic restatement of the goal and the constraints is a simple guard against drift.

---

## Worked Example (illustrative): Coaching Across Forty Turns

- **Situation:** a career-coaching assistant (illustrative) holds long sessions. Requests include the full transcript.
- **Problem:** in the forty-turn session above, the cover letter ignored the career change.
- **Diagnosis:**
  1. The application kept only the last twelve turns, so the early statement about the career change was dropped.
  2. A pinned-facts list existed, but it was filled by hand at the end of each session and did not include the career change.
  3. The model's early draft, which presented the user as a marketer, remained in the window and was copied into later drafts.
- **Repair:**
  1. Add a pinned-facts block with goal, constraints, decisions and preferences, updated after each turn that changes one of them.
  2. Mark rejected drafts as rejected, with the reason.
  3. Restate the goal and constraints at the start of any document-writing request.
- **Result:** the cover letter presented the transition clearly and included the user's analysis projects.
- **Conclusion:** the content of the earliest and most important turns did not need to be kept in full; it needed to be kept as explicit, current facts.

**Figure 5.** How a pinned fact survives a long session that drops its original turn from the recent window.

![Figure 5. How a pinned fact survives a long session that drops its original turn from the recent window](fig-D3-pinned-timeline.svg)

> **Watch out:** the repair works only if the pinned facts are updated. A stale list is more dangerous than no list, because it looks authoritative.

---

## Tool Output and Stored Material

- **Tool results enter the history too.** A search result, a database row or a calculation becomes part of later requests if the application keeps it.
  - Large tool outputs can dominate the history, pushing conversational facts out of view.
  - Keep the result of a tool call as a short structured record (what was asked, what came back, when) rather than the raw output, unless the raw output is needed.
- **Pasted documents need a lifecycle.** A document pasted in turn four is still present in turn forty unless it is removed or replaced.
  - Record which document version is current, and retire older copies from the window.
- **Errors from tools persist.** A failed lookup recorded as an empty result can lead the model to assert that no information exists. Record failures as failures.

> **Watch out:** a conversation can look full of agreed facts when much of it consists of unverified tool output. Distinguish what the user confirmed, what the model asserted and what a tool returned.

---

## Privacy and Retention

- **History is personal data when it contains personal data.** Long conversations accumulate names, addresses, health details and financial information, often without the user noticing.
- **Minimise what is kept.** Pin only what the task needs; discard the rest once it is no longer useful.
- **Decide retention in advance.** Define how long history is stored, who can read it, and when it is deleted.
- **Separate what is sent from what is stored.** An application may keep a full transcript for audit while sending only a selection to the model. Each purpose needs its own rules.

> **Key point:** the policy that makes a conversation coherent and the policy that limits exposure of personal data are the same design decision viewed from two sides. Choosing what to keep is also choosing what to protect.

---

## Case Study (illustrative): A Refund Reversed Twice

- **Situation:** a retailer (illustrative) used a chat assistant to resolve customer complaints. Long conversations were common.
- **Problem:** in one conversation the assistant confirmed a refund in turn three. In turn nine the customer disputed the refund amount and the agent corrected it. The assistant later quoted the original amount in its summary to the customer.
- **Diagnosis:**
  - the application kept the full transcript, so both amounts were present;
  - the original confirmation was more detailed and more prominent than the correction;
  - there was no rule that the latest decision supersedes earlier ones.
- **Actions:**
  1. Introduced a decision register: each confirmed amount is stored as a structured fact with a timestamp, and a new decision marks the old one superseded.
  2. Added a standing instruction to quote only the current decision, and to say when a figure has changed.
  3. Limited the transcript to the last eight turns plus the decision register.
**Figure 6.** The decision register used to keep quoted amounts current.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    T3["Turn 3: refund of a stated amount<br/>status current"]
    T9["Turn 9: corrected amount<br/>timestamped"]
    REG["Decision register"]
    OLD["Turn 3 amount<br/>status superseded"]
    NEW["Turn 9 amount<br/>status current"]
    Q["Next reply quotes<br/>current amount only"]

    T3 ==> REG
    T9 ==> REG
    REG --> OLD
    REG ==> NEW
    NEW ==> Q
    OLD -. "kept for audit,<br/>not quoted" .-> Q

    class REG core
    class T3,T9,NEW key
    class OLD caution
    class Q good
```

- **Result:** in the audit sample, quoted amounts matched the current decision in all cases checked (illustrative audit of 200 conversations).
- **Side effects and caveats:**
  - customers sometimes saw the change of amount as a second error; the wording of the correction was revised;
  - the register needed a clear owner, because agents also edited it.
- **Lesson:** history is not a record to be replayed. It is evidence that must be interpreted, and decisions must be explicit.

---

## Open Questions

- **How should a model weigh an early statement against a later correction?**
  - Behaviour varies with wording, position and length; reliable rules for supersession are not established.
- **What is the right size of a recent window?**
  - The answer depends on the task and on how much early information is pinned; there is no general figure.
- **Can models reliably flag when history contradicts itself?**
  - Some contradictions are noticed; others pass unremarked, and the rate is unclear.

---

## Summary

- **Conversation history** is the set of earlier messages an application includes in a later request; the model sees only what is sent.
- History grows with each turn and can grow faster when tool output is included, so its cost and its dilution both increase.
- Four policies — keep everything, keep a recent window, pin essentials, summarise — trade completeness against cost and clarity.
- Persistent content should be **goals, constraints, decisions and preferences**; corrections must make **supersession** explicit.
- The model's own earlier outputs enter history and can carry errors forward; check key claims before they become established facts.
- Periodic restatement of goals and constraints guards against drift in long interactions.

---

## Self-Check

1. Define conversation history and explain what the model actually sees in a later request.
2. Why does a conversation grow more costly as it lengthens, even when the new message is short?
3. Compare keeping everything with keeping a recent window. Which failure does each risk?
4. What does "pin the essentials" mean, and what must be done to keep the pinned facts reliable?
5. Name four kinds of content that deserve to persist, with an example of each.
6. Why is a later correction not always enough to override an earlier statement?
7. Explain how a model's own earlier error can carry forward through history.
8. In the refund case, what was the role of the decision register?
9. What is drift in a long conversation, and what simple practice reduces it?
10. A user accepts a wrong figure from the assistant without checking. Why is this a history problem and not only a factual one?
11. Describe what the figure's decision flow would do with a superseded statement.
12. Give one advantage and one risk of summarising older turns.
13. How would you test whether a history policy works?

### Answer Key

1. It is the set of earlier messages, from the user, the model and tools, that the application includes. The model sees the request as assembled, which may be a selection of the transcript, not the whole.
2. Each earlier message is resent in every later request, so the request length, and the work needed to read it, grows with each turn while the new message stays short.
3. Keeping everything risks growing cost and dilution of early facts behind later material. A recent window risks losing early goals and constraints entirely.
4. It means maintaining a short, explicit list of essential facts sent with every request. Reliability requires someone to update the list whenever a fact changes, and a check that it is complete.
5. Goals (what the user wants), constraints (limits), decisions (choices made), preferences (tone or format). Examples: target role, no relocation, an agreed approach, a word limit.
6. An earlier statement may be given heavy weight because of its position, length or prominence. Without explicit supersession, the request contains two competing answers and the model may favour the wrong one.
7. The model's earlier answer becomes part of the history. If it contained an error and the user accepted it, later answers may build on the error as though it were established.
8. It stored each confirmed amount as a structured fact with a timestamp, so that a new decision marks the old one superseded and only the current figure is quoted.
9. Drift is the gradual movement of a conversation away from the user's original goal or constraints, because each reply responds to the previous one. Periodically restating the goal and constraints reduces it.
10. The figure was accepted and then carried forward in the history as an established fact, so each later reply treats it as confirmed. The problem arises in how the conversation records and reuses claims.
11. It would mark the statement as superseded if a later statement replaces it, replace it with the new statement, or fold it into a summary if it is older, and leave out anything not needed.
12. Advantage: keeps the substance of a very long interaction at bounded cost. Risk: summaries can omit nuance or introduce their own errors, which then persist.
13. Build a set of test conversations that include early constraints, later corrections and rejected drafts; run them with each policy; check whether each later answer respects the current state of the conversation, and track the cost per turn.

---

## Glossary

| Term | Meaning |
|---|---|
| Conversation history | Earlier messages in an interaction that an application includes in a later request. |
| Decision register | A structured record of confirmed decisions, each with a timestamp and a current or superseded status. |
| Drift | The gradual movement of a long conversation away from the user's original goal or constraints. |
| Pinned fact | An essential fact kept in a compact list and sent with every request. |
| Recent window | The most recent turns of a conversation, sent in full. |
| Superseded statement | An earlier statement replaced by a later one and marked as no longer current. |
