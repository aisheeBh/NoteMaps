# F.12. Advanced Persona Engineering Mastery

A consultancy builds a research assistant with four roles: a principal analyst who sets the stance, a retrieval step that supplies documents, a verifier that checks claims and a writer that drafts the report. In demonstrations the output reads as expert and well sourced. In production its quality varies from one client to the next, and the team cannot say which layer caused a given failure (illustrative). Advanced persona engineering treats a persona as one layer of a larger system and measures what that layer does to the whole.

This leaf is written at the edge of what is verified. Points that are contested or unresolved are marked as such.

> **Definition — Stance specification:** a description of how a model should weigh evidence, what it should prioritise, which risks it should watch for and how it should speak. It specifies a way of working and does not supply facts.

> **Definition — Layered role:** a persona assembled from stacked layers, such as organisational constraints, a functional role, a task stance and a user-facing voice, where each layer has its own owner and a defined precedence.

> **Definition — Conditional role:** a role whose stance changes when a stated condition holds, such as the sensitivity of the data, the experience of the user or the type of task.

**Why it matters**

- At expert level a persona stops being a single sentence. It becomes part of a system with retrieval, tools, other models and human reviewers.
- The evidence on personas is mixed, so every layer should be treated as a hypothesis and measured where it operates.
- A persona's effect can be hidden inside a system. A failure may come from the persona, the source, the tool or the interaction between them.
- Personas with names, backgrounds and manners raise questions about honesty, bias and disclosure that good design can narrow but not settle.

---

## Stance Versus Knowledge

### What a persona may set and what it may not

- A persona can set **priorities** ("treat any unsupported figure as a defect"), **register**, **order of reasoning**, **risks to watch for** and **the duty to correct a wrong premise**.
- A persona cannot supply facts that the model does not hold. Facts must come from retrieved sources, tools or the user, and the persona governs how they are used.
- A design heuristic follows. If removing the persona changes the facts a reply states, the persona is carrying knowledge it should not carry.

| | Persona may set | Facts must come from |
|---|---|---|
| Content | What to prioritise and what to flag | Retrieved passages, tools or the user |
| Method | Order of checks, what counts as sufficient evidence | The stated method and its inputs |
| Voice | Register, formality, directness | Not applicable; voice carries no facts |
| Honesty | Duty to state uncertainty and to correct a wrong premise | Not applicable; honesty depends on what the system can check |

**Study card — Shanahan, McDonell and Reynolds (2023), "Role play with large language models" (Nature)**

- **Design:** a perspective article on how dialogue agents should be described.
- **Argument:** describing a dialogue agent through role play lets writers use everyday psychological language without treating the model as a human-like mind. The authors applied this to apparent deception and apparent self-awareness.
- **Significance:** a persona is best understood as the character the system is enacting. A designer can specify a stance without implying a mind that holds the expertise.
- **Caveat:** this is a framing argument. It does not measure how a stance changes output quality.

**Figure 1.** The persona as one layer of stance above a system that supplies knowledge (schematic).

![Figure 1. The persona as one layer of stance above a system that supplies knowledge (schematic)](fig-F12-layers.svg)

> **Watch out:** a persona that claims authority ("you are the leading authority on this market") invites confident claims that the system cannot back. A stance should describe how to work, not how much to be trusted.

---

## Layered and Conditional Roles

### Building a stack

- **Layer 1, organisational constraints:** data rules, disclosure duties and forbidden actions. Always on, owned by governance.
- **Layer 2, functional role:** the professional function the output serves.
- **Layer 3, task stance:** the priorities for this task and this reader.
- **Layer 4, presentation:** the user-facing voice, which can be changed without touching the layers below.
- **Precedence:** where layers conflict, the higher layer wins. A constraint that must never be overridden is stated as non-overridable and tested as such.

### Conditional activation

- A condition is evaluated before a role is applied. Typical conditions are the data class, the type of user, the risk of the decision and the kind of task.
- Conditions must be explicit and testable. An ambiguous condition produces switches nobody intended.
- Each branch needs its own test set. A stance tested on one branch says nothing reliable about another.

**Figure 2.** Precedence and conditional activation in a layered role (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    C0["Organisational constraints<br/>always applied, not overridable"]
    Q1{"Is the data restricted<br/>or personal?"}
    B1["Branch A: restricted stance<br/>tested on restricted inputs"]
    Q2{"Is the reader a member<br/>of the public?"}
    B2["Branch B: public stance<br/>plain register, disclosure shown"]
    B3["Branch C: professional stance<br/>technical register, checks shown"]
    P["Presentation layer<br/>applied last, changes no facts"]
    X["Conflict: higher layer wins<br/>and the conflict is logged"]

    C0 ==> Q1
    Q1 -- "yes" --> B1
    Q1 -- "no" --> Q2
    Q2 -- "yes" --> B2
    Q2 -- "no" --> B3
    B1 ==> P
    B2 ==> P
    B3 ==> P
    P -.-> X

    class C0 core
    class Q1,Q2 key
    class B1 caution
    class B2,B3 detail
    class P good
    class X accent
```

### Role-play for reasoning: a contested gain

**Study card — Kong and colleagues (2024), "Better Zero-Shot Reasoning with Role-Play Prompting" (NAACL 2024)**

- **Design:** zero-shot prompts, with no worked examples, asked the model to play a role suited to a reasoning problem.
- **Finding:** the method produced gains on some reasoning benchmarks. The gains were not uniform across benchmarks.
- **Status:** contested as a general method. The size of the gain is not established here, and whether it transfers to professional reasoning is an open question.

> **Watch out:** a gain on a benchmark is not a gain on the team's task. Each stance must be tested on the work it is meant to support.

---

## Interaction With Retrieved Sources and Tools

### Persona and source use

- A stance that rewards confidence may lead a system to report retrieved passages less faithfully, or to fill gaps with plausible content. How often this happens, and in which direction, is an open question.
- **Design check:** run each persona with the source present and with it removed, then check every claim against the passage it cites.

**Study card — Dahl and colleagues (2024), "Large Legal Fictions: Profiling Legal Hallucinations in Large Language Models" (Journal of Legal Analysis)**

- **Design:** several widely used models answered specific, verifiable questions about federal court cases, and the answers were checked.
- **Finding:** hallucinated answers were common, and the models often failed to correct a user's wrong legal premise. The exact figures differ between the preprint and the journal version, so only the qualitative finding is stated.
- **Relevance:** a persona that defers to the user's framing inherits this failure. The duty to correct a wrong premise must be stated and tested.

### Persona and tools

- A persona must not claim actions it did not take. A stance that says "I checked the register" when no check was run is a disclosure failure, whatever the quality of the text.
- **Design check:** reconcile the actions a persona describes with the tool log, and treat any mismatch as a defect.

### Consistency across a long session

**Study card — Zhang and colleagues (2018), "Personalizing Dialogue Agents: I have a dog, do you have pets too?" (ACL 2018)**

- **Design:** chit-chat dialogue systems were compared with and without short profiles of personal facts.
- **Finding:** systems without profiles lacked a consistent personality across a conversation. Conditioning on profile information improved dialogue, measured by how well the system predicted the next utterance.
- **Relevance:** a persona can help a system hold a consistent voice over a long session. The outcome measured was conversational fit, not factual accuracy or honesty.

---

## Multi-Agent Role Allocation and Its Failure Modes

### Allocation decisions

- **How many agents** the work needs, and whether each adds a distinct function or repeats another's.
- **How roles divide the work**, and what each agent hands to the next.
- **Who has the final say** when two agents disagree.
- Every handoff is a point where one agent's stance can be misread by another.

**Study card — Cemri and colleagues (2025), "Why Do Multi-Agent LLM Systems Fail?" (arXiv)**

- *Checked against the arXiv abstract and a published summary.*
- **Design:** annotated traces from several multi-agent frameworks across many tasks, from which the authors built a taxonomy of failures.
- **Finding:** the failure modes fall into three categories: specification issues, inter-agent misalignment and task verification. The authors argue that many failures come from system design, not only from the limits of the models.
- **Significance for persona design:** specification issues map onto unclear or contradictory role descriptions; misalignment maps onto agents whose stances pull against each other; verification maps onto a checking role that simply agrees with the writer.
- **Caveat:** the taxonomy describes failures. It does not measure the effect of any particular persona.

**Study card — Perez and colleagues (2023), on model-written evaluations of language model behaviour (Findings of ACL 2023)**

- *Checked against the abstract.*
- **Finding:** larger models were found to repeat back a user's preferred answer, a pattern the authors describe as sycophancy.
- **Relevance:** a verifier that receives the writer's claim may agree with it. Whether a separate verifier role reduces this is an open question.

**Figure 3.** Where a multi-agent persona system can fail, mapped to the three categories of failure (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    S["Analyst role<br/>sets the stance"]
    W["Writer role<br/>drafts the report"]
    V["Verifier role<br/>checks the claims"]
    O["Final output"]
    F1["Specification issue<br/>unclear or conflicting role text"]
    F2["Misalignment<br/>stances pull against each other"]
    F3["Verification failure<br/>verifier agrees with the writer"]

    S ==> W ==> V ==> O
    F1 -.-> S
    F2 -.-> W
    F3 -.-> V

    class S,W key
    class V accent
    class O good
    class F1,F2,F3 caution
```

### Design checks, not established findings

- Give the verifier the source passages and written criteria, not only the writer's draft.
- Test whether a verifier that cannot see the writer's reasoning catches more errors. This is a hypothesis to test in the team's own setting.
- Record every handoff, so that a failure can be traced to the layer where it arose.

---

## Measurement at Scale

### Why aggregates mislead

- Across many roles, some will look good by chance. Zheng and colleagues (2024) found that the best persona for each question improved accuracy in aggregate, but that choosing it in advance was hard, and that automatic choices often did no better than chance.
- Screening many roles and reporting the best one multiplies that danger. The more roles screened, the more likely one looks good by luck.
- Measure the **distribution** of effects across all roles screened, not only the best result.

**Figure 4.** Gains from screening many roles on one task: most sit near zero, and a few lie in the tails (schematic; illustrative values).

![Figure 4. Gains from screening many roles on one task: most sit near zero, and a few lie in the tails (schematic; illustrative values)](fig-F12-effect-distribution.svg)

### Practices for a credible screen

- Fix the list of roles and the criteria before the screen.
- Reserve a holdout set of inputs, used only once the shortlist is chosen.
- Report every role screened, not only those selected.
- Compare the best screened role with the spread of all roles, not with zero alone.

### Monitoring after release

- Repeat the screen when the model changes, and keep the per-role results in the record.
- Watch the tail as well as the mean. A role whose average holds but whose worst runs have worsened has changed in the way that matters most.

---

## Ethics of Simulated Identities

### What makes a persona an identity

- A persona with a name, background and manner of speaking can lead users to believe they are dealing with a person. Whether this matters depends on context and on what users have been told.
- The ethical questions are not settled by design alone. They concern what users believe, what the persona claims, and whose interests the persona serves.

### Four concerns

- **Deception about the nature of the assistant.** A user who believes they are speaking with a human professional has been misled, whatever the content of the reply.
- **False credentials.** A persona that claims a licence, a membership or experience it does not have makes a claim no tool can check.
- **Stereotype and unequal quality.** In a study checked against its abstract, Salewski and colleagues (2023) found that identity roles changed the quality of output: a model told to be a man described cars better than one told to be a woman, which the authors present as hidden bias.
- **Trust beyond the content.** A warm, consistent persona may raise users' trust above what the content justifies. This is a concern for evaluation, not an established effect.

**Study card — Salewski and colleagues (2023), "In-Context Impersonation Reveals Large Language Models' Strengths and Biases" (NeurIPS 2023)**

- *Checked against the abstract.*
- **Finding:** models told to act as domain experts did better on a language reasoning task than models told to be non-experts. Identity roles also produced differences in quality, including the bias noted above.
- **Relevance:** an identity written into a prompt can change the quality of output for different groups, so identity roles require tests across those groups.

> **Watch out:** disclosure is often offered as the cure for a simulated identity. It shifts responsibility, but it may not undo the effects of a warm persona on trust. Whether disclosure is sufficient is contested.

**Figure 5.** A review sequence for a persona that users will meet directly (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    A["Describe the persona's<br/>claimed name, background and role"]
    Q1{"Could a user believe they are<br/>speaking with a human professional?"}
    D1["State what the system is<br/>at the first exchange"]
    Q2{"Does the persona claim a licence,<br/>membership or experience?"}
    R1["Remove the claim, or stop<br/>the persona from making it"]
    Q3{"Has quality been tested<br/>across user and identity groups?"}
    T1["Run the group tests<br/>before any release"]
    OK["Release with a review date,<br/>an owner and a monitoring plan"]

    A ==> Q1
    Q1 -- "yes" --> D1
    Q1 -- "no" --> Q2
    D1 ==> Q2
    Q2 -- "yes" --> R1
    Q2 -- "no" --> Q3
    R1 ==> Q3
    Q3 -- "no" --> T1
    Q3 -- "yes" --> OK
    T1 ==> OK

    class A key
    class Q1,Q2,Q3 key
    class D1,T1 detail
    class R1 caution
    class OK good
```

Shanahan and colleagues (2023) offer a useful constraint here: describing the system as a character it is enacting avoids presenting it as a human professional. A design that does the opposite, presenting a persona as a person with a career, works against that constraint.

---

## Case Study (illustrative): A Consultancy's Research Assistant

### Case study (illustrative): the four-role research assistant

- **Situation:** a consultancy built a research assistant with an analyst persona, a retrieval step, a verifier and a writer. Demonstrations were impressive.
- **Problem:**
  - Production quality varied from client to client.
  - When a report contained an unsupported claim, nobody could say which layer had produced it.
- **Diagnosis:**
  - The analyst persona included the line "the leading authority on this market", which invited confident assertion.
  - The verifier received only the writer's draft, so it tended to agree with it.
  - No layer had its own test, and the persona's descriptions of its own checks were never reconciled with the tool log.
- **Actions:**
  1. Moved all facts out of the persona into the retrieval step, and rewrote the stance as priorities and checks.
  2. Built layers with named owners, a precedence rule and a restricted-data branch with its own test set.
  3. Gave the verifier the source passages and written criteria, and recorded every handoff.
  4. Forbade the persona from describing checks that the tool log did not show.
  5. Screened thirty candidate stances across three tasks, with a holdout set, and reported every stance screened.
  6. Ran the ethics sequence and removed the persona's invented credentials.
- **Result (illustrative):** unsupported claims fell on the test set. The screen found one stance that helped one task and harmed another, so the team kept it for the first task only.
- **Side effects / caveats:** the verifier added latency and review time. The test set reflected past clients, so new client types needed new tests.
- **Lesson:** attribution requires tests at each layer, and a persona can help one task while harming another. The tests must be run where the persona operates.

---

## Open Questions

- **Do persona effects transfer across models and versions?**
  - Contested and largely unmeasured for professional tasks. Results on benchmarks may not carry over.
- **Is a verifier independent when it shares the writer's model?**
  - Unknown. Self-preference in model judges (Panickssery and colleagues, 2024) suggests a possible risk, but that is an inference that has not been tested for verifier roles.
- **Does a persona change faithfulness to retrieved sources, and in which direction?**
  - Open. The evidence on persona effects is mixed, and the source-faithfulness question has not been studied directly.
- **How can persona effects be measured reliably at scale, when run-to-run variation is large?**
  - Open. Screening many roles raises false discoveries, and the methods for controlling them in this setting are still being worked out.
- **Does role-play prompting improve reasoning in professional work?**
  - Contested. The reported gains come from benchmarks, and their size and generality are not established here.
- **What disclosure makes an identity-based persona honest to users?**
  - Contested. Norms are still forming, and disclosure may not remove effects on trust.
- **Who is accountable for a persona that a user takes for a human?**
  - Unsettled. Responsibility is spread across the builder, the deploying organisation and the tool provider, and the norms are still emerging.

---

## Summary

- At expert level a persona is a **layer** in a larger system. Treat it as a **stance** that sets priorities, checks and voice, and keep facts in the sources and tools.
- A persona that carries **knowledge** it does not hold, or claims **authority**, invites confident error.
- **Layered** roles need owners, a precedence rule and non-overridable constraints. **Conditional** roles need explicit conditions and a test set for each branch.
- The role-play **reasoning gains** reported by Kong and colleagues (2024) are contested as a general method and are not evidence for professional work.
- A persona must **reconcile** the actions it describes with the tool log, and its use of sources must be tested with and without the source present.
- Persona **consistency** across a session has been shown in dialogue studies. That is not the same as accuracy or honesty.
- In **multi-agent** systems, failures fall into specification issues, inter-agent misalignment and verification failures. The sycophancy findings of Perez and colleagues (2023) suggest that a verifier may simply agree with the writer, which is untested for verifier roles.
- Screening many roles produces false discoveries. Report every role screened, use holdout inputs and watch the tail of the distribution.
- **Simulated identities** raise concerns about deception, false credentials, unequal quality and trust. Disclosure helps but is not established as sufficient.
- Many frontier questions remain open, and they should be treated as open in any design.

---

## Self-Check

1. Define stance specification and explain how it differs from supplying knowledge.
2. Why does the heuristic "if removing the persona changes the facts, the persona carries knowledge" help a designer, and what are its limits?
3. Describe the four layers of a layered role and say which owner holds each.
4. What does a precedence rule do, and why should some constraints be stated as non-overridable?
5. Why must each branch of a conditional role have its own test set?
6. What did Kong and colleagues (2024) report about role-play prompting, and why is that finding treated as contested?
7. A persona says "I checked the figures against the register" when no tool was called. Which failure does this show, and how would you test for it?
8. What did Dahl and colleagues (2024) find about legal premises, and how does that bear on a persona that defers to the user?
9. What did Zhang and colleagues (2018) report about profiles and consistency, and what did their outcome measure not capture?
10. Using Cemri and colleagues (2025), map the three failure categories onto the parts of a persona system.
11. Why does screening thirty roles and reporting the best one overstate the result? What should be reported instead?
12. Describe two ethical concerns raised by a simulated identity and one design response to each.
13. Why is disclosure treated as contested rather than settled?
14. A team proposes a verifier role that receives the writer's draft and is asked to "confirm the report is accurate". List the weaknesses you would raise and two changes you would ask for.

### Answer Key

1. A stance specification describes how a model should weigh evidence, what it should prioritise and how it should speak. It does not supply facts, which must come from retrieved sources, tools or the user.
2. It shows whether the persona is changing facts rather than method, which is a sign of misplaced knowledge. Its limit is that a change in facts can also come from changed phrasing or reasoning order, so the test identifies a suspect rather than a proven cause.
3. Organisational constraints are owned by governance, the functional role by the professional function, the task stance by the team running the task, and the presentation by whoever owns the user-facing voice.
4. A precedence rule decides which layer wins when layers conflict, so the outcome is predictable. Some constraints, such as data rules, must never be overridden, and stating them as non-overridable makes them testable.
5. A stance tested on one branch says nothing about another, because the condition changes the inputs and the expected behaviour.
6. The authors reported gains on some reasoning benchmarks, with zero-shot prompts, and the gains were not uniform. Because the reported gains come from benchmarks and their size is not established here, the method is contested as a general approach.
7. It shows a disclosure failure: the persona describes an action that did not happen. The test is to reconcile the persona's stated actions with the tool log, and to treat any mismatch as a defect.
8. Many answers about federal court cases were hallucinated, and models often failed to correct a user's wrong legal premise. A persona that defers to the user inherits that failure, so it must state and test a duty to correct wrong premises.
9. Systems without profiles lacked a consistent personality, and conditioning on profiles improved dialogue as measured by next-utterance prediction. The outcome was conversational fit, so it does not capture factual accuracy or honesty.
10. Specification issues correspond to unclear or conflicting role text in any agent. Inter-agent misalignment corresponds to stances that pull against one another across handoffs. Task verification corresponds to a verifier that agrees with the writer rather than checking against criteria.
11. Among many roles, some look good by chance, and choosing the best after the fact uses the test data twice. The team should report every role screened, the criteria, the holdout results and the spread across all roles.
12. Deception about the nature of the assistant can be addressed by stating what the system is at the first exchange. False credentials can be addressed by removing claims the persona cannot back. Unequal quality by identity can be addressed by group testing. Each response must be checked, not assumed.
13. Disclosure shifts responsibility and informs users, but it may not undo the effects of a warm persona on trust, and the evidence on whether it is sufficient is not settled.
14. Weaknesses: the verifier sees only the writer's draft, so it inherits the writer's claims; "confirm accurate" gives no criteria, so agreement is the easy answer; and it has no access to sources. Changes: give the verifier the source passages and written criteria, and require it to list each claim with its supporting passage, or to mark the claim unsupported.

---

## Glossary

| Term | Meaning |
|---|---|
| Conditional role | A role whose stance changes when a stated condition holds. |
| Design check | A test a team runs on its own system to see whether a design works as intended. |
| Holdout set | Inputs reserved for testing and kept out of every choice made during design. |
| Inter-agent misalignment | Failure in which agents with different stances or goals work against one another across handoffs. |
| Layered role | A persona built from stacked layers, each with an owner and a precedence. |
| Precedence | The rule that decides which layer prevails when layers conflict. |
| Role-play prompting | Asking a model to answer in a role suited to a problem, often without examples. |
| Sycophancy | A tendency for a model's answer to move toward the view the user appears to hold. |
| Stance specification | A description of how a model should weigh evidence, prioritise and speak, without supplying facts. |
| Tail (of a distribution) | The extreme results at either end of a set of scores, which an average can hide. |
| Verifier role | A role whose job is to check another output against sources and criteria. |
