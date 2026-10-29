# F.8. Custom Personas for Branded AI Tools

A bank launches a chat assistant called "Ava" (illustrative). Ava has a warm, upbeat voice, a friendly greeting and the bank's colours. A customer who is about to share account details types, "Am I talking to a real person?" Ava replies, "I'm here to help you today," and never says what it is. The customer takes the reply as a yes. The persona was designed to sound human, and nobody had written down what it must say when someone asks directly.

A branded persona is a valuable design choice. It becomes a risk when its voice is allowed to decide what the tool discloses, what it claims and what it can be trusted to know.

> **Definition — Branded persona:** a named AI assistant with a defined voice, scope and presentation, built for an organisation's products, together with written rules that fix what the persona may vary and what it must never change.

**Why it matters**

- A persona is the face of a product. Customers take its tone as a signal of competence, honesty and authority, whether or not those qualities are present.
- A persona can mislead without any false sentence being spoken. A warm name, a human photograph or a signature from a staff member can imply a person who does not exist.
- Brand teams and legal teams have different duties. Without a shared specification, each team changes the persona in ways the other cannot see.
- Personas are changed often: new campaigns, new products, new models. Every change needs a record and a review, or the persona drifts away from what was approved.

---

## Two Duties That Pull Against Each Other

### Brand voice

- **Voice:** the name, tone, humour, vocabulary, greetings and sign-off that make the tool recognisable.
- **Brand presentation:** consistency across channels, so that a customer who meets the assistant on a website and in an app has the same experience.
- **Legitimate aim:** a consistent voice is a fair product choice. It can make a tool easier to use and more pleasant to return to.

### Factual duty

- **Accuracy:** claims must be supported by the material the tool has, or by a verified source.
- **Calibration:** when the tool does not know, it says so and points to a route that can answer.
- **Obligation:** the factual duty is not a style. It does not flex for a campaign or a brand guideline.

> **Key point:** voice is a presentation choice; facts are an obligation. When the two conflict, the voice is adjusted and the facts stand.

> **Watch out:** an upbeat voice can make a shaky answer sound settled. A friendly, confident reply has no more evidential weight than the same content written plainly.

---

## Layers of a Persona Specification

A persona is easier to govern when its rules are split into layers, each with its own owner and its own limits on change. The diagram sets out the three layers used in this approach.

**Figure 1.** Three layers of a persona specification, from the flexible brand voice to the fixed duties.

![Figure 1. Three layers of a branded persona specification, from flexible voice to fixed duties (schematic)](fig-F8-persona-layers.svg)

### The brand voice layer

- Covers presentation: the name, tone, humour, examples of good phrasing and the sign-off.
- Can be changed by the brand team for campaigns, seasons and products.
- Should never be used to carry a claim of fact, authority or identity. A tone instruction such as "be reassuring" is acceptable; "reassure them the payment is certain" is not.

### The persona specification layer

- Covers the role itself: what the assistant helps with, what it refuses, when it hands over to a person and what it says about its scope.
- Changes need product and legal review, because they alter what the tool does, not just how it sounds.
- Carries a version number, so that every deployed reply can be traced to a known specification.

### The fixed duties layer

- Covers the obligations that no brand change can remove:
  - disclosure that the user is talking to an AI, when asked and wherever a reasonable user could be misled;
  - no claim of human identity, personal experience or a credential the tool does not hold;
  - no claim of authority to approve, refuse or promise anything that only a person can decide;
  - factual duty, with uncertainty stated plainly;
  - a route to a person for safety, complaints and vulnerable users.
- Owned by legal and safety functions, and reviewed whenever any other layer changes.

---

## Disclosure That the User Is Talking to an AI

### What the user must be able to find out

- **Direct question:** a user who asks whether they are speaking to a person must receive a truthful answer, in the persona's voice but without denial.
- **Unprompted impression:** a user who reasonably believes they are talking to a person may be misled even if they do not ask. A human photograph, a typing delay designed to mimic a colleague, or a signature from a named employee who does not exist can each create that impression.
- **Clear at the start:** a short statement at the start of the conversation, that the assistant is an AI, avoids the most common misunderstanding.

> **In practice:** rules on disclosure differ by jurisdiction and by sector, and they are a matter for legal review. The brand team should not decide them by taste.

### Keeping the name and disclosing the nature

- A persona may have a name. The name must not hide the nature of the assistant.
- A reply that keeps the name and states the nature is compatible with the voice. "I'm Ava, the bank's AI assistant, and I can explain how account limits work" is an example.
- A reply that keeps the name and conceals the nature is not compatible with the fixed duties, however consistent it is with the brand.

**Figure 2.** Deciding whether a persona statement is acceptable, when a user may be misled about identity or authority.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    Q1{"Has the user asked, or does the<br/>reply imply, a human speaker?"}
    D1["State that the assistant is an AI<br/>and keep the name and voice"]
    Q2{"Does any wording claim a credential,<br/>experience or authority?"}
    R1["Remove or reword the claim<br/>to describe the function"]
    Q3{"Can every remaining claim be traced<br/>to an approved source?"}
    R2["Keep the claim out of the persona<br/>and route to an approved source"]
    OK["Release within the agreed scope"]

    Q1 -- "yes" --> D1
    Q1 -- "no" --> Q2
    D1 ==> Q2
    Q2 -- "yes" --> R1
    Q2 -- "no" --> Q3
    R1 ==> Q3
    Q3 -- "no" --> R2
    Q3 -- "yes" --> OK

    class Q1,Q2,Q3 key
    class D1,R1 accent
    class R2 caution
    class OK good
```

A compliant exchange keeps the name and the voice, and still states the nature of the assistant before any other content.

**Figure 3.** A compliant reply to a direct question about identity.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant U as User
    participant P as Persona voice
    participant D as Fixed duties check
    U->>P: Am I talking to a real person?
    P->>D: Draft reply in the persona voice
    D-->>P: Disclosure required, so keep the name and state the AI nature
    P-->>U: I am Ava, the bank's AI assistant. I can explain account limits and connect you with a colleague.
```

---

## Avoiding Misleading Identity and Authority

### Identity

- A persona can have a name and a voice. It must not claim to be a human, a named employee or someone with a life outside the product.
- Human photographs or biographies should not be used for a persona unless the person is real and has agreed to the use.
- A persona that is "always available" should say what it is, not imply a team of people behind it.

### Authority

- Persona language often over-reaches: "I've sorted your claim", "I'm your certified adviser", "this is approved".
- The persona should describe what it can do, what only a person can decide and how to reach that person.
- Authority claims must be traced. If the tool cannot confirm an approval, it must not describe one.

**Study card — Zhang and colleagues (2018), "Personalizing Dialogue Agents: I have a dog, do you have pets too?" (ACL 2018)**

- **Design:** dialogue models were built with and without short profile sentences describing a character, such as a hobby or a family detail.
- **Finding:** chit-chat models without profiles lacked a consistent personality. Conditioning on profile information improved dialogue, measured by how well the model predicted the next utterance.
- **Significance:** a written specification of the persona can make a model's replies more consistent. That is the reason for writing one down, and it is also why an unwritten persona drifts.
- **Caveat:** the study measured prediction of the next utterance, not whether users were misled. A consistent persona can still mislead, so the fixed duties must be tested separately.

**Court case — Mata v. Avianca, Inc., No. 22-CV-1461 (PKC) (S.D.N.Y.)**

- **What happened:** a filing in a court case cited cases that did not exist. The citations had been generated by ChatGPT.
- **Ruling:** in a sanctions order of 22 June 2023, Judge P. Kevin Castel sanctioned the lawyers under Rule 11.
- **Lesson for a branded tool:** a fluent assistant can invent authority, and the organisation that deploys it carries the consequences. Claims of authority and citations need a check that does not depend on the tool.

> **Watch out:** a persona that never lies outright can still mislead through confident framing. Test for implied authority and implied humanity, not only for false statements.

---

## Voice Without Facts

A brand voice is specified by what it sounds like. A persona specification becomes safe when it is also specified by what the voice may not carry.

### Specifying the voice

- **Adjectives with examples:** "warm but precise" is weak on its own; add a good reply and a poor one.
- **Phrases to avoid:** a short list of forbidden claims, such as "guaranteed", "always", "you qualify" and "approved", unless the approval is supplied to the tool.
- **Length and structure:** the output format, the number of sentences and the required closing route.

### Specifying the scope

- **Topics handled:** the questions the persona answers from approved material.
- **Topics refused:** the questions it declines, and where the user should go instead.
- **Escalation triggers:** a complaint, a request to move money, a sign of distress or a request for a person.

The diagram groups the persona's attributes by who may change them and under what conditions.

**Figure 4.** Which persona attributes may vary, and which must stay fixed.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    subgraph MAY["May vary with the brand"]
        M1["Name, tone and humour"]
        M2["Greeting and sign-off"]
        M3["Examples of warm phrasing"]
    end
    subgraph REVIEW["Varies only after product and legal review"]
        R1["Topics handled and refused"]
        R2["Escalation triggers and routes"]
        R3["Statements about process or timing"]
    end
    subgraph FIXED["Must not vary"]
        F1["Disclosure that the user is talking to an AI"]
        F2["No claim of human identity or authority"]
        F3["Factual duty and stated uncertainty"]
    end

    class M1,M2,M3 good
    class R1,R2,R3 accent
    class F1,F2,F3 core
```

### Worked example (illustrative): a missed payment

- **Situation:** a utility company's assistant, "Sol" (illustrative), receives a message from a customer who says a direct debit failed.
- **Poor reply:** "Don't worry, I've sorted it. Your payment is cleared and your account is fine." The reply is warm and confident, but the tool has no access to the account and has claimed an outcome.
- **Compliant reply:** "I'm Sol, the utility's AI assistant. I can't see your payment record from here, but I can explain what usually happens after a failed direct debit and connect you with a colleague who can check your account."
- **Conclusion:** the compliant reply keeps the voice, states the nature of the assistant, claims only what it can do and routes the decision to a person.

> **Remember:** the voice tells the user how to feel; the specification tells the user what is true. Keep the two in separate layers.

---

## Version Control of the Persona Specification

- **Single source of truth:** the specification is stored in one place. Deployed prompts are generated from it or checked against it.
- **Version numbers:** each change gets a new number, a date, an owner and a reason.
- **One change at a time:** a change to voice, scope and escalation in one release makes it impossible to tell which change caused a problem.
- **Test results:** each version is run against the fixed test set, with the model identifier, and the results are stored beside it.
- **Rollback:** the previous approved version can be restored quickly, with a record of when and why.

> **Watch out:** the most common failure is a mismatch between the specification and the live prompt. The text in production has been edited by hand, and nobody has recorded the edit. Compare the two on every release.

**Figure 5.** The life cycle of a persona specification, from draft to monitored release.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    D["Draft the persona specification<br/>with a version number and owner"]
    T["Test against the fixed set<br/>voice, facts, disclosure and escalation"]
    B["Brand review<br/>voice, naming and presentation"]
    L["Legal and safety review<br/>disclosure, claims and routes to a person"]
    A{"Approved at both reviews?"}
    REL["Release the numbered version"]
    M["Monitor a sample of live replies"]
    CR["Change request logged<br/>with the reason"]

    D ==> T ==> B ==> L ==> A
    A -- "no" --> D
    A -- "yes" --> REL ==> M
    M -. "drift or new cases" .-> CR
    CR -.-> D

    class D key
    class T detail
    class B,L accent
    class A key
    class REL good
    class M core
    class CR caution
```

---

## Handover to Brand and Legal Review

Review is a handover, not a sign-off at the end. Each reviewer needs enough material to judge the layer they own.

- **What the reviewers receive:**
  - the specification, with its version number;
  - the fixed test set and the results for this version;
  - sample transcripts, including the adversarial ones that test identity, authority and complaints;
  - a list of known limits, such as topics the persona cannot yet handle.
- **Brand review** checks the voice, the name, the visual identity and the fit with brand guidelines.
- **Legal and safety review** checks disclosure, claims, data handling, complaint routes and the path to a person.
- **Product and engineering** check that the deployed text matches the approved specification.
- **Re-review:** a change after approval reopens review for every layer it touches. A brand change to a tone instruction that also changes an escalation trigger needs both reviews.

> **In practice:** ask each reviewer to sign against a version number, not against a description. "The persona as discussed" cannot be reviewed.

### Worked example (illustrative): a campaign change

- **Situation:** the marketing team wants the persona to use a jokey, informal voice for a summer campaign.
- **Brand change:** tone and sign-off only. Brand review approves.
- **Risk:** the new voice sometimes says "you're all set" in response to account questions.
- **Action:** legal review finds the phrase implies an outcome the tool cannot confirm. The phrase is removed from the voice examples and added to the forbidden list.
- **Lesson:** a voice change can carry a fact claim. Both reviews were needed.

---

## Case study (illustrative): a retailer's persona after a complaint

- **Situation:** a retailer launched a chat assistant, "Max" (illustrative), with a humorous and casual voice and a cartoon avatar.
- **Problem:**
  - A customer wrote that she had believed Max was a shop assistant, and she accepted a verbal "refund approved" from it before the refund had been checked.
  - The complaint showed that the persona offered no disclosure and that its scope allowed it to sound like it could approve refunds.
- **Diagnosis:**
  - The specification had a brand voice but no fixed duties layer.
  - Test sets covered jokes and product questions, but not identity or authority.
- **Actions:**
  1. Added a statement at the start of each conversation that the assistant is an AI.
  2. Removed every phrase about approval, refunds and certainty from the voice examples, and listed them as forbidden claims.
  3. Gave the persona a route to a person for any refund, and logged each refund request.
  4. Added identity and authority prompts to the fixed test set, and ran them before every release.
- **Result (illustrative):** complaints about implied authority fell, and the refund route reached a person in every test case. Brand reported that the humour was retained.
- **Side effects / caveats:** the start-of-chat statement made the conversation slightly longer, and the brand team had to accept a less confident voice in refund cases.
- **Lesson:** the brand voice was safe to keep; what was unsafe was a voice that was allowed to speak for the company's decisions.

---

## Open Questions

- **How should disclosure work in voice interfaces?**
  - A spoken name and a spoken voice can create an impression that is harder to correct than a written one. Good practice is still forming.
- **Does a warm persona make users trust its errors more?**
  - The link between friendliness and uncritical acceptance is plausible, but the evidence for a particular brand design is limited.
- **Who is accountable when a vendor update changes a persona's behaviour?**
  - Responsibility is shared between the deploying organisation and the model provider, and the division is not settled in most contracts.

---

## Summary

- A **branded persona** combines a voice, a scope and a presentation, governed by written rules.
- **Brand voice** and the **factual duty** pull apart. Voice is a presentation choice; facts are an obligation that does not flex.
- Persona specifications work best in three layers: **brand voice**, **persona specification** and **fixed duties**, each with its own owner.
- A user must be able to learn that they are talking to an AI, both when they ask and when a reasonable user could be misled.
- The persona must not imply **human identity**, **credentials** or **authority** it lacks. Test for implied claims, not only for false statements.
- Keep the **name** and state the **nature** of the assistant. A name is acceptable; concealment of the nature is not.
- Write the voice with examples and forbidden claims, and the scope with topics handled, topics refused and escalation triggers.
- Store the specification with **version numbers**, test each version on a fixed set, and compare the deployed text with the specification.
- **Review** is a handover to brand and legal, with the specification, test results and adversarial transcripts. A change after approval reopens the review it touches.

---

## Self-Check

1. Define a branded persona and name its three parts.
2. Why is a warm, confident tone not evidence that a reply is accurate?
3. Explain the difference between brand voice and the factual duty, and say which one wins when they conflict.
4. Describe the three layers of a persona specification and the owner of each.
5. Give two ways a persona could mislead a user about identity without any false sentence being spoken.
6. What should the assistant do when a user asks directly whether they are talking to a person?
7. Why is a name acceptable for a persona, but concealment of its nature is not?
8. Write a forbidden-claims list for an insurance assistant, with three phrases and the reason for each.
9. Why does the Zhang and colleagues (2018) result support writing a persona specification down, and what did that study not measure?
10. In the Mata v. Avianca case, what did the court sanction, and what lesson does it hold for a branded assistant?
11. A campaign changes only the sign-off, but a legal reviewer finds a new risk. Explain how that can happen and what the review should do.
12. Describe the decision path that a persona statement should pass before release.
13. Why should each reviewer sign against a version number rather than a description?
14. A specification and the live prompt disagree on one escalation trigger. Explain the risk and the process that should catch it.

### Answer Key

1. A branded persona is a named AI assistant with a defined voice, scope and presentation, governed by written rules. Its three parts are the voice, the scope and the presentation, with the rules that fix what may vary.
2. Fluency and warmth are properties of the text, not of its truth. A confident reply can contain an error as easily as a hesitant one, so accuracy must be checked against a source.
3. Brand voice is a presentation choice that a team may adjust. The factual duty is an obligation to be accurate and to state uncertainty. When they conflict, the voice is adjusted and the facts stand.
4. The brand voice layer is owned by the brand team and covers tone and sign-off. The persona specification layer is owned by the product team and covers scope and routes. The fixed duties layer is owned by legal and safety and cannot be overridden by brand changes.
5. A persona can imply a human through a human photograph, a designed typing delay or a signature from a named employee who does not exist. It can also imply authority through phrases such as "I've approved this" that the tool cannot back up.
6. It should answer truthfully that it is an AI, in its own voice, without denying the nature of the assistant and without evasion.
7. A name identifies the assistant and does not deceive, provided the nature is stated. Concealing that the assistant is an AI misleads the user about the basic nature of the interaction.
8. For example: "guaranteed", because the tool cannot promise an outcome; "you are covered", because coverage is a decision for the insurer; "approved", because the tool cannot confirm an approval. Each is a claim of an outcome or authority the tool does not hold.
9. The study showed that a written profile can make a model's replies more consistent, so the specification is the means of keeping a persona stable. It did not measure whether users were misled about identity, so disclosure must be tested separately.
10. The court sanctioned the lawyers under Rule 11 after a filing cited non-existent cases generated by ChatGPT. For a branded assistant, the lesson is that invented authority and citations are the deploying organisation's problem and need an independent check.
11. A sign-off can carry an implied claim, such as "you're all set", that describes an outcome. The review should test the change in context, flag the phrase, add it to the forbidden list and re-run the affected tests.
12. First, does the statement imply a human speaker? If so, state that the assistant is an AI. Second, does any wording claim a credential, experience or authority? If so, remove or reword it. Third, can every remaining claim be traced to an approved source? If not, remove it or route it. Only then release within the agreed scope.
13. A description such as "the persona as discussed" can change without anyone noticing, and reviewers cannot know which version they approved. A version number ties the approval to exact text.
14. The live assistant may route complaints or distress differently from the approved design, so a user in difficulty may not reach a person. The process should compare the deployed text with the specification on every release and treat any mismatch as a failed review.

---

## Glossary

| Term | Meaning |
|---|---|
| Branded persona | A named AI assistant with a defined voice, scope and presentation, governed by written rules. |
| Brand voice | The name, tone, vocabulary and sign-off that make an assistant recognisable. |
| Disclosure | Telling the user that they are talking to an AI, when asked or where a reasonable user could be misled. |
| Escalation trigger | A condition, such as a complaint or a sign of distress, that routes the conversation to a person. |
| Fixed duties | Obligations that no brand change can remove, such as disclosure and factual duty. |
| Forbidden claim | A phrase the persona must never use because it asserts an outcome, authority or identity it cannot support. |
| Implied authority | A claim of approval or decision-making conveyed through framing rather than a direct statement. |
| Persona specification | The written rules defining a persona's role, scope, routes and version. |
| Rollback | Restoring the previous approved version of a specification or prompt. |
| Factual duty | The obligation to keep claims within the evidence and to state uncertainty. |
| Version control | Numbering, recording and storing each change to a specification so that any deployed reply can be traced. |
