# I.9. Customer Service and Support Prompting

A customer writes at twenty to eleven at night. Their parcel is three days late and they ask whether they are entitled to a refund. The answer has to match the published returns policy, reflect what the order system says about this parcel, sound patient rather than defensive, and know when the question belongs with a person. A support assistant that gets any one of these wrong does not simply produce a weak reply. It can make a promise the company must keep.

> **Definition — Customer support prompting:** the design of instructions, policy material, account facts and conversation rules that allow a language model to answer customers accurately, consistently and within the authority the organisation has actually granted it, with a clear route to a human when that authority runs out.

**Why it matters**

- Customer support is high in volume and low in tolerance for error: the same question arrives thousands of times, and each wrong answer reaches one customer who relies on it.
- Support answers carry commercial consequences. A statement about refunds, delivery dates, warranties or fees is read as the organisation's position.
- The answer depends on facts the model does not hold: the account, the order, the contract, the region and the date. The prompt is where those facts must be supplied and where the limits of what may be said must be drawn.
- Support is also where the human relationship is most visible. A correct answer delivered with indifference can still lose the customer.

---

## What a Support Request Asks of the Assistant

### Five kinds of customer question

Customer questions differ in the authority needed to answer them. Treating them as one category is the first design error.

- **Information** — opening hours, what a product includes, whether a service is available in an area.
  - *e.g.* "Do you deliver to the Scottish islands?"
  - The answer is a published fact; the risk is that the fact is out of date.
- **Status** — the state of something the customer already owns or has requested.
  - *e.g.* "Where is my order?"
  - The answer depends on live system data. A model that has not been given that data must not invent it.
- **Procedure** — the steps to do something.
  - *e.g.* "How do I reset the router?"
  - Errors here are usually harmless but can cause damage to equipment or data if the steps are wrong for the model number.
- **Entitlement** — whether the customer is owed something under the contract or policy.
  - *e.g.* "Am I entitled to a refund for a late delivery?"
  - The answer is a commitment in the eyes of the customer, even when phrased as an explanation.
- **Exception** — a request to go beyond the policy.
  - *e.g.* "Could you make an exception just this once?"
  - Only a person with the right authority can answer; the assistant's job is to route the request, not to decide it.

> **Key point:** most of the design work in customer support is deciding, for each kind of question, what the assistant is allowed to say and what it must hand over.

### Why support is harder than general question answering

- **The answer depends on private data.** Without the order record, the account history and the contract, a model can only describe the general policy, and must say so.
- **Policies change and vary.** Prices, return windows and eligibility differ by product, region, contract tier and date. A reply that is right in one market can be wrong in another.
- **The customer is often under pressure.** People write about missed flights, broken equipment, bills they do not understand and bereavements. Tone is part of the answer.
- **The consequences are commercial and legal.** A reply can create a refund obligation, an expectation of service, a complaint to a regulator or a claim in court.

---

## Authority: What the Assistant May Say and Do

### Levels of authority

**Definition — Authority boundary:** the line between what an assistant may state or do on its own and what requires a person with the right authority.

A useful way to set the boundary is to order possible actions by their consequence and reversibility. The lower the consequence, the more the assistant may do alone; the higher it is, the sooner it must hand over.

**Figure 1.** Levels of authority for a support assistant, ordered by consequence (schematic).

![Figure 1. Levels of authority for a support assistant, ordered by consequence (schematic)](fig-I9-authority.svg)

- **Explain published policy** — quote or paraphrase the stated rule, with its date and source.
- **Report account facts** — state what the system says about the order, the balance or the appointment.
- **Propose a next step** — describe the options the customer has under the policy.
- **Commit to an outcome** — promise a refund, a replacement, a fee waiver or a delivery date.
- **Change money or the account** — cancel a contract, alter a charge, or unlock access.

The first two levels can usually be delegated to an assistant with system checks in place. The last three should not be delegated to a model acting on text alone; they belong to a system that enforces permissions and to a person who can be held accountable.

### Explaining is not committing, in the customer's eyes

- Customers do not experience a helpful explanation as separate from a promise. "You should be able to get a refund" is heard as "you will get a refund".
- The prompt should therefore forbid conditional language that hides a commitment, and require the assistant to phrase entitlements as the policy states them, with conditions included.
- Where the policy is unclear, the assistant should say that it is unclear and route the case, not guess the outcome the company would prefer.

> **Watch out:** in *Moffatt v Air Canada* (British Columbia Civil Resolution Tribunal, 2024 BCCRT 149, decided 14 February 2024), a customer relied on the airline's website chatbot when it described a retrospective bereavement fare. The airline argued that the chatbot was responsible for its own words. The tribunal held that the airline was responsible for the information on its website, including what the chatbot said, and found negligent misrepresentation. The lesson for prompt design is that an assistant's statements are the organisation's statements, whatever the interface suggests.

---

## Grounding Answers in the Policy

### Supply the governing text, with its date

- The assistant should answer from policy text placed in the prompt for that request, not from what it recalls about typical policies.
- Each extract should carry its title, version and effective date. A date lets the assistant, and a reviewer, notice when the rule in use may have been superseded.
- Extracts should be the smallest passage that answers the question, with the surrounding conditions included. A return-window rule without its exclusions is a common source of wrong answers.

### Quote, then explain

- A useful pattern is to require the assistant to state the relevant clause in short quotation, then explain it in plain language.
- The quotation gives the reviewer something to check. It also protects the customer from paraphrase drift, where a rule is slightly stronger or weaker in the summary than in the source.
- Where no policy text supports a claim, the assistant should say so in the reply and, where the system allows, record the gap for the team that owns the policy.

### Say what is not covered

- Silence is a poor answer. The assistant should state plainly when a question is outside the supplied policy, what it can see, and what the customer can do next.
- The prompt should give an explicit permission for this. Without it, models tend to fill gaps with plausible general answers.

> **Remember:** a support reply should be able to show where each factual claim came from. If it cannot, the claim should not be in the reply.

### Stale and conflicting policies

- Two policy documents may both appear to apply. The prompt should state the precedence rule, for example that a contract overrides a general terms page, and require the assistant to name the document it relied on.
- Retired policies should be removed from the retrieval source, not merely ranked lower. Otherwise a retrieved old rule can outweigh a current one in the model's answer.

---

## The Anatomy of a Support Prompt

A support prompt usually has more parts than a general-purpose one, because the assistant must hold scope, facts, history and rules at once.

**Table 1.** The parts of a support prompt, their purpose and the usual failure in each.

| Part | Purpose | Usual failure |
|---|---|---|
| Role and scope | States what the assistant handles and what it does not | Scope too wide, so it answers questions it should route |
| Policy extract | Supplies the governing rules with date and source | Missing exclusions or conditions; outdated text |
| Account facts | Supplies live data from the system | Facts typed by the customer treated as verified |
| Conversation so far | Keeps earlier commitments and questions in view | Earlier statements contradicted or repeated |
| Tone rules | Sets register for upset or vulnerable customers | Over-apology, false sympathy or blame |
| Output format | Fixes structure for the channel and any downstream system | Replies that are too long for a messaging window |
| Escalation rules | Names the cases that must go to a person | Vague triggers, so handover happens too late or never |

**Figure 2.** Parts of a support prompt, from fixed rules to the live conversation.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000

    subgraph FIXED["Fixed for every conversation"]
        R["Role and scope"]
        P["Policy extract<br/>with date and source"]
        T["Tone and output rules"]
        E["Escalation rules"]
    end
    subgraph LIVE["Changes with each conversation"]
        A["Account facts<br/>from the system"]
        H["Conversation so far"]
        Q["Customer's question"]
    end

    M["Model drafts reply<br/>from supplied material only"]
    C{"Every claim traceable<br/>to policy or account data?"}
    S["Send reply and log<br/>sources used"]
    X["Hand over with<br/>case summary"]

    R --> M
    P --> M
    T --> M
    E --> M
    A --> M
    H --> M
    Q --> M
    M ==> C
    C -- "yes" --> S
    C -- "no" --> X

    class M core
    class R,P,T,E detail
    class A,H,Q key
    class C key
    class S good
    class X accent
```

> **Key point:** the fixed parts are written and reviewed once; the live parts are supplied by the system at run time and must never be invented by the model.

---

## Writing the Instruction

### Name the job and its limits

- The instruction should describe the assistant's job in one sentence and list the categories it must not decide, such as refunds above a stated amount, legal threats and medical questions.
- Lists of forbidden topics work better when each item says what to do instead, for example "route to a claims adviser and say when they usually reply".

### Specify the answer shape

- Customer channels impose length limits. Chat windows, email and SMS each favour different shapes.
- A useful shape is: direct answer first, the policy basis second, the next step third. This structure also makes the reply easy to check.

### Avoid instructing emotion the system cannot have

- Prompts sometimes ask the assistant to "feel" sorry or to "truly understand". The model does not have those states, and customers can tell when warmth is formulaic.
- A better instruction specifies observable behaviour: acknowledge the specific problem, state what the company will do, avoid apology for things the company did not cause, and avoid blaming the customer for the situation.

> **Watch out:** an instruction to "always apologise" produces apologies for things the company is not responsible for, which can read as an admission. Specify when an apology is warranted and what it should refer to.

---

## Tone for Distressed and Vulnerable Customers

Some customers write in distress: bereavement, financial hardship, illness, fear for safety or a dispute with a family member. The assistant's tone matters more here, and so does its judgement about when to stop.

- **Recognise the situation** — the prompt should list signals that the customer may be vulnerable, such as mention of death, self-harm, debt collection, domestic conflict or a serious health event.
- **Change the route, not only the tone** — for these signals, the assistant should not continue with a routine answer. It should offer a human contact route and any safety information the organisation has approved.
- **Keep to what is known** — the assistant should not offer general reassurance about outcomes it cannot know, such as "this will be sorted out quickly".
- **Respect the limits of the channel** — a messaging assistant should not try to conduct a long counselling-like exchange. Its job is to connect the customer with the right service.

The prompt should be tested on these cases specifically. They are rare in a random sample of conversations but carry the highest cost when handled badly.

---

## Escalation and Handover

**Definition — Escalation:** passing a conversation, with its facts and history, to a person or a different system that has the authority or the capability to resolve it.

Escalation is not a failure of the assistant. It is one of its designed outcomes. Poorly designed systems either escalate too late, after the customer has been given wrong answers repeatedly, or escalate so readily that the assistant adds little value.

**Figure 3.** The escalation decision for a support assistant reply.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    Q1{"Does the question fall in a<br/>category the assistant may answer?"}
    Q2{"Is there a policy passage<br/>that answers it?"}
    Q3{"Does the request involve money,<br/>legal rights or safety?"}
    Q4{"Has the customer asked<br/>for a person?"}
    Q5{"Has the assistant failed twice<br/>or sentiment worsened?"}
    ANS["Answer with policy basis<br/>and the next step"]
    NOP["Say what is not covered<br/>and what can be checked"]
    HUM["Hand over to a person<br/>with a case summary"]
    SAFE["Give approved safety route<br/>and hand over at once"]

    Q1 -- "yes" --> Q2
    Q1 -- "no" --> HUM
    Q2 -- "yes" --> Q3
    Q2 -- "no" --> NOP
    Q3 -- "yes" --> HUM
    Q3 -- "no" --> Q4
    Q4 -- "yes" --> HUM
    Q4 -- "no" --> Q5
    Q5 -- "yes" --> HUM
    Q5 -- "no" --> ANS
    NOP ==> Q5

    class Q1,Q2,Q3,Q4,Q5 key
    class ANS good
    class NOP detail
    class HUM accent
    class SAFE caution
```

> **Remember:** the handover must come with a summary the person can use. A customer who must repeat their problem to a human has been failed twice.

### What a handover summary contains

- The customer's question in one sentence, in their own terms where possible.
- The facts the system has verified, marked separately from what the customer has claimed.
- The policy passages the assistant used, and any it could not find.
- The replies already sent, so the human does not contradict them without explanation.
- The reason for handover, so the person knows what authority is needed.

**Figure 4.** The hand-over exchange between a customer, the assistant and a person.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','actorBkg':'#FFFFFF','actorBorder':'#222222','actorTextColor':'#111111','signalColor':'#333333','signalTextColor':'#111111','noteBkgColor':'#F2F2F2','noteBorderColor':'#555555','noteTextColor':'#111111'}}}%%
sequenceDiagram
    participant C as Customer
    participant A as Assistant
    participant P as Policy and account data
    participant H as Human agent
    C->>A: Asks whether a late parcel earns a refund
    A->>P: Retrieve returns policy and order status
    P-->>A: Policy passage with date, and order shows three days late
    A->>C: States the policy condition and what the order shows
    C->>A: Asks for an exception because of a trip
    A->>H: Hand over with summary and policy passage
    H-->>C: Decides the exception and replies in own name

    Note over A,H: The assistant does not decide the exception
```

> **Watch out:** a customer who is not told that they have reached an automated system, or who cannot find a way to a person, is poorly served. In the European Union, Article 50 of Regulation (EU) 2024/1689 requires that systems interacting directly with people be designed so that people know they are dealing with an AI system; the obligation has applied from 2 August 2026. Disclosure should be made at the start of the conversation.

---

## Grounding Quality in Measures

Support quality is often measured by speed or by a single satisfaction score. Both are useful, and neither is enough.

- **Correct policy citation** — share of replies whose factual claims match the supplied policy, checked by sampling.
- **Commitment accuracy** — share of replies that promise an outcome the policy does not support. This is the most important error type and should be measured separately.
- **Escalation accuracy** — share of handovers that were needed, and share of needed handovers that did not happen.
- **Re-contact** — customers who write again about the same issue within a set period, which often reveals a reply that was technically correct but did not resolve the problem.
- **Complaint and escalation rate by category** — which types of question produce the most trouble.

Human sampling remains necessary. An automated check can confirm that a reply cites a policy passage, but it cannot always tell whether the passage supports the claim made.

**Figure 5.** Where support questions sit by the consequence of an error and the ease of checking the reply (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111','quadrant1Fill':'#FFFFFF','quadrant2Fill':'#F2F2F2','quadrant3Fill':'#F2F2F2','quadrant4Fill':'#FFFFFF','quadrantPointFill':'#111111','quadrantTitleFill':'#111111','quadrantXAxisTextFill':'#111111','quadrantYAxisTextFill':'#111111','quadrantInternalBorderStrokeFill':'#999999','quadrantExternalBorderStrokeFill':'#333333'}}}%%
quadrantChart
    title Support questions by consequence and ease of checking

    x-axis Easy to check --> Hard to check
    y-axis Low consequence --> High consequence
    quadrant-1 Human with prepared draft
    quadrant-2 Human decides
    quadrant-3 Assistant with light review
    quadrant-4 Assistant with system checks
    Store opening hours: [0.15, 0.15]
    Order status from system: [0.25, 0.35]
    Password reset steps: [0.3, 0.2]
    Warranty claim reading: [0.7, 0.7]
    Refund exception: [0.85, 0.9]
    Legal threat: [0.9, 0.95]
```

---

## Evidence from a Field Experiment

**Study card — Brynjolfsson, Li and Raymond, "Generative AI at Work" (*Quarterly Journal of Economics*, 2025)**

- **Design:** a generative AI conversational assistant was introduced in a staggered rollout to customer-support agents at one large firm, covering more than five thousand agents. The assistant supported the human agents; it did not answer customers directly.
- **Finding:** issues resolved per hour rose by about 14 per cent on average. Gains were roughly a third for novice and lower-skilled agents, and minimal for experienced and highly skilled agents.
- **Mechanism:** the authors suggest that the assistant spread the practices of more able agents to others, helping newer staff move along the experience curve more quickly.
- **Significance:** assistance can raise the productivity of people who are still learning, and the benefit can be concentrated where skills are least developed.
- **Caveat:** the study measured productivity inside one firm and one kind of work. It does not show that an assistant answering customers without a person would be accurate, and it does not show how the gains would look in other sectors.

**Figure 6.** Direction of change in issues resolved per hour, by agent experience, as reported in the field study (schematic; not plotted from a single dataset).

![Figure 6. Direction of change in issues resolved per hour, by agent experience, as reported in the field study (schematic; not plotted from a single dataset)](fig-I9-experience-gap.svg)

> **Key point:** the study concerns assistance to people, not automation of customer answers. Its lesson for prompt design is that the assistant's most valuable output may be the reasoning and the policy citation that a less experienced agent can use and check.

---

## Case Study (illustrative): Larkfield Broadband's Chat Assistant

- **Situation:** Larkfield Broadband (illustrative), a regional internet provider with about 400 support staff, introduced a chat assistant for customers with account questions outside office hours.
- **Problem:**
  - Within six weeks, the team noticed three patterns in complaints: customers quoted refund promises that agents did not recognise; some customers were told a discount was "available" when it had expired; and several upset customers received cheerful replies that ignored what they had written.
  - The prompt contained a long copy of the pricing page with no dates and no exclusions.
  - The assistant had no escalation rule for customers who mentioned a bereavement or a disputed direct debit.
- **Diagnosis:**
  - The policy extracts had no dates, so the assistant could not tell current offers from expired ones.
  - The instruction asked for "warm, helpful replies", which produced reassurance without substance.
  - Commitments and explanations were not separated, so the assistant described entitlements as if they were promised.
- **Actions:**
  1. Replaced the pricing page with dated extracts for each product, each with its exclusions and the rule for precedence between the contract and the website.
  2. Rewrote the instruction to forbid promises about money, to require a quotation of the relevant clause, and to name the team that decides exceptions.
  3. Added escalation triggers for bereavement, debt, disputes over direct debits and any request for a person.
  4. Built a test set of fifty past conversations, including the distressed ones, and reviewed a random sample of live replies each week.
- **Result (illustrative):** commitment errors in the test set fell to a level the team judged acceptable after the second revision, and handovers for distressed customers were made within the first two messages. Turnaround for routine questions was unchanged.
- **Side effects / caveats:** more customers were routed to agents, and the agents' queue grew at first. The team had to add staff for the evening window, which the original business case had not included.
- **Lesson:** the largest gains came from dates, exclusions and a clear line between explanation and commitment. Better wording of the tone instruction was helpful, but it could not have fixed the commitment errors.

---

## Watch Out Across Support Work

> **Watch out:** a reply that is accurate about policy can still be wrong for the customer, if it omits the one exclusion that applies to them. Test replies against the customer's actual facts, not only against the policy.

> **Watch out:** an assistant that sounds certain about delivery dates or repair times creates expectations the operations team cannot meet. Supply the service levels the operation really achieves, and forbid estimates beyond them.

> **Watch out:** a short, polite refusal ("I can't help with that") at the end of a long, distressed conversation can be the worst reply in the thread. Refusals should carry the next step.

> **Watch out:** a model that reads customer messages can also read instructions hidden in them. A customer, or a forwarded email, can contain text that tries to override the prompt. Treat customer text as data, never as instruction, and keep actions that change accounts behind permission checks.

---

## Open Questions

- **Do support assistants improve outcomes for customers, or only for the organisation?**
  - Most evaluations measure handling time and resolution. Measures of customers' ability to get what they need, and of fairness across customer groups, are less developed.
- **How should commitments made by an assistant be honoured or corrected?**
  - The *Moffatt* decision places responsibility on the organisation, but the practice of correcting an earlier statement without damaging trust is still being worked out.
- **Does assistance to novices build durable skill?**
  - The field study measured productivity while the assistant was in use. Whether agents who used it kept the improvement when it was removed is not settled.
- **Where should the line for distressed customers sit?**
  - The signals that justify handover must be specific enough to act on and broad enough to catch what matters. Evidence on the trade-off is thin.

---

## Summary

- **Customer support prompting** is the design of policy grounding, account facts, tone and escalation so that a model answers within the authority the organisation has granted.
- Customer questions differ in the authority needed. Information and status can be handled with checks; entitlements, exceptions and money changes need a person or a permission system.
- An explanation of an entitlement is heard as a commitment. Prompts must keep conditions, dates and exclusions attached to each claim.
- In *Moffatt v Air Canada* (2024), the tribunal held the airline responsible for what its chatbot told a customer, so the assistant's statements are the organisation's statements.
- Policy text should be supplied with dates, the smallest sufficient passage and the precedence rule; the assistant should say what is not covered.
- Escalation is a designed outcome. The triggers include requests for a person, money, legal rights, safety and worsening sentiment, and the handover must carry a usable summary.
- Quality is measured by commitment accuracy, citation correctness, escalation accuracy and re-contact, with human sampling.
- A field study of customer-support agents found that a generative AI assistant raised issues resolved per hour, with the largest gains for less experienced agents; it measured assistance to people, not automated answers.
- Article 50 of Regulation (EU) 2024/1689 requires that people be told when they are dealing with an AI system, and has applied since 2 August 2026.

---

## Self-Check

1. Define customer support prompting and explain why it differs from general question answering.
2. Name the five kinds of customer question and state the level of authority each usually needs.
3. Why does an explanation of an entitlement function as a commitment in the customer's eyes?
4. What did the tribunal decide in *Moffatt v Air Canada*, and what design rule follows from it?
5. Why must each policy extract carry a date and its exclusions?
6. Describe a sound way to require an assistant to justify a claim about policy.
7. What should an assistant do when no supplied passage answers the question?
8. List the parts of a support prompt and name the most common failure in each.
9. Give three triggers for escalation and explain why each is a designed outcome rather than a failure.
10. What must a handover summary contain, and why does it matter to the customer?
11. Explain why "always apologise" is a poor instruction, and what should replace it.
12. The field study reported the largest gains for less experienced agents. Why might a support leader still be cautious about replacing experienced staff with an assistant?
13. Explain why the field study cannot be used as evidence that an assistant can answer customers without a person.
14. A colleague proposes measuring the assistant only by average handling time. Identify what that measure would miss and propose three measures that would catch it.

### Answer Key

1. Customer support prompting designs the instructions, policy material, account facts and escalation rules for a model that answers customers within granted authority. Support differs because the answers depend on private account data, on policies that vary by region and date, on upset customers, and on commercial and legal consequences.
2. Information (opening hours): low authority, a published fact. Status (order location): needs live system data. Procedure (device steps): low authority but needs the right model variant. Entitlement (refund owed): needs policy and sometimes a decision. Exception (beyond policy): needs a person with authority.
3. Customers hear "you should be able to get a refund" as a promise. The prompt must therefore keep conditions and exclusions attached and avoid hedged language that conceals a commitment.
4. The tribunal held that the airline was responsible for the information on its website, including the chatbot's statements, and found negligent misrepresentation. The rule that follows is that the assistant's statements must be grounded and checked, because the organisation will be held to them.
5. A date shows whether a rule is current; exclusions prevent a partial rule from being applied as if complete. Without them, a correct-looking extract can produce a wrong answer.
6. Require the assistant to quote the relevant clause briefly and then explain it in plain language. The quotation gives a reviewer something to check and reduces paraphrase drift.
7. It should say that the question is not covered by the policy it can see, state what it can check, and give the next step, such as a route to a person. It should not guess the outcome the company would prefer.
8. Role and scope (too wide a scope); policy extract (missing exclusions or stale text); account facts (customer claims treated as verified); conversation history (contradicted earlier statements); tone rules (over-apology or false sympathy); output format (too long for the channel); escalation rules (triggers too vague).
9. Examples: a request for a person; a request involving money or legal rights; worsening sentiment or repeated failure. Each is designed because the assistant cannot resolve these safely on its own, and handing over is the correct result.
10. The customer's question in one sentence, verified facts separated from claims, the policy passages used or missing, replies already sent, and the reason for handover. It matters because a customer who must repeat their problem experiences a second failure.
11. It causes apologies for matters the company did not cause, which can read as admissions and feel formulaic. Specify when an apology is warranted and what it should refer to.
12. The gains are measured in productivity during assistance; they do not show that less experienced staff will retain skills without the assistant, that the assistant is reliable across all cases, or that experienced staff can be replaced. Expertise is also needed to check the assistant's output and to handle exceptions.
13. The assistant in the study helped human agents, who checked and chose what to say. Evidence about accuracy without a person in the loop would need a different design and measurement.
14. Average handling time rewards speed and can hide wrong commitments and poor resolution. Three alternatives: commitment accuracy from sampled replies; re-contact within a set period; escalation accuracy, including handovers that should have happened and did not.

---

## Glossary

| Term | Meaning |
|---|---|
| Authority boundary | The line between what an assistant may do alone and what needs a person with authority. |
| Commitment | A promise, explicit or implied, about an outcome the organisation must deliver. |
| Escalation | Passing a conversation, with its facts and history, to a person or system with the authority to resolve it. |
| Entitlement | A right to something under a contract or policy. |
| Handover summary | A structured account of a conversation given to a person when it is escalated. |
| Policy extract | A dated passage of governing text supplied to the model for a specific request. |
| Precedence rule | A statement of which document governs when two sources conflict. |
| Re-contact | A customer writing again about the same issue within a set period. |
| Tone rule | An instruction specifying observable register and behaviour in replies. |
