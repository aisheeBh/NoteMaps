# F.1. Why Roles Improve AI Output Quality

A product manager asks an AI model to review a pricing proposal and receives a friendly list of comments, written in the tone of a helpful colleague. The same proposal, sent again with the request to answer as a finance director who reviews proposals for a board, produces a different reply. It uses the vocabulary of margin, payback and sensitivity, and it raises the questions a board would ask. Nothing in the proposal changed. What changed was the reader the reply was written for.

> **Definition — Role (in a prompt):** a stated identity, position or point of view that the prompt asks the model to adopt when it produces a response, such as "a finance director who reviews proposals for a board".

> **Definition — Persona:** a role given a fuller character, with a name, background, personality or relationship to the user, which the model is asked to keep throughout a response or conversation.

**Why it matters**

- A role is one of the few parts of a prompt that can change how a reply reads without changing the task itself. Professionals use roles constantly, often without knowing why they work.
- The evidence is mixed. Roles reliably shift style and framing, but they have not reliably improved factual accuracy. Treating the two as the same is the central error this leaf addresses.
- A role chosen without a test can make a weak output look more authoritative, which raises the cost of errors that go unchecked.
- Knowing the mechanism shows when a role is worth its words and when it is decoration.

---

## What a Role Changes in a Reply

### Four things a role can shift

- **Perspective:** what the reply treats as important.
  - A reviewer looks for risks; a salesperson looks for opportunities; a regulator looks for compliance gaps.
- **Register:** the formality, sentence length, hedging and directness of the text.
  - A formal register sounds careful even when the content is no different.
- **Vocabulary:** the terms the reply uses and the ones it avoids.
  - "Payback period" rather than "how long until the money comes back".
- **Assumed audience:** how much background the reply takes for granted, and what it stops to explain.

### Worked example (illustrative): one contract, three roles

The request is the same in every case: "Assess the risks in this supplier contract." The contract text is identical.

| | No role | Role: procurement lawyer for a new manager | Role: procurement lawyer for the audit committee |
|---|---|---|---|
| Perspective | A generic list of clauses | Practical consequences for daily work | Governance exposure and accountability |
| Register | Neutral and brief | Plain and reassuring, with definitions | Formal, precise and cautious |
| Vocabulary | Everyday terms | "Liability cap", explained in brackets | "Indemnity" and "termination for convenience", used without gloss |
| Assumed reader | Anyone | Someone with no legal training | A board member with governance training |

- **Conclusion:** the three replies may mention the same clauses. The role changes which clauses are emphasised, in what order, and how much is explained.

> **Key point:** a role changes the *shape* of a reply: which points come first, how they are worded and how much is explained. It does not by itself change *what the contract says*.

> **Watch out:** a role that changes the tone can make a shaky claim sound settled. A formal register is not evidence that a claim is correct.

---

## How a Stated Role Shapes the Reply

### Conditioning on the whole prompt

- A language model writes its reply one token at a time. Each token is chosen according to everything before it, including the role, the task and any material supplied.
- A role is a few words in that context. It makes some continuations more probable, namely those a person in that position would plausibly write, and others less probable.
- The effect is strongest for style and framing, because a short description of a speaker most directly fixes those features.
- Once set, a role tends to persist through the reply, so vocabulary and perspective stay consistent unless the task pushes against them.

**Study card — Zhang and colleagues (2018), "Personalizing Dialogue Agents: I have a dog, do you have pets too?" (ACL 2018)**

- **Design:** chit-chat dialogue systems were given short profiles of personal facts, which set out a character for the speaker, and were compared with systems that had no profile.
- **Finding:** systems without profile information lacked a consistent personality across a conversation. Conditioning on profile information improved the dialogue, as measured by how well the system predicted the next utterance.
- **Significance:** a short description of a speaker reliably changes how a model continues a conversation. This is the mechanism behind a persona.
- **Caveat:** the outcome measured was conversational fit, not factual accuracy.

> **Key point:** a role works by shifting probabilities in the text. It does not switch on a store of knowledge, which is why it changes style so readily and facts so unreliably.

**Figure 1.** How a stated role reaches the reply, and what it leaves unchanged.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    R["Stated role<br/>perspective, register, audience"]
    T["Task and supplied material"]
    C["Conditioning<br/>the whole prompt shapes<br/>each next word"]
    S["Reply style<br/>tone, vocabulary, depth"]
    K["Reply accuracy<br/>not added by the role"]
    V["Check claims against<br/>supplied sources"]

    R ==> C
    T ==> C
    C ==> S
    C -.-> K
    K ==> V

    class R key
    class T detail
    class C core
    class S good
    class K caution
    class V accent
```

---

## Evidence That Roles Can Help

### Role-play prompting for reasoning

- Some researchers have asked a model to play a role suited to a problem, without worked examples, and then to answer the problem in that role.
- The role and the task are stated together in one short prompt.

**Study card — Kong and colleagues (2024), "Better Zero-Shot Reasoning with Role-Play Prompting" (NAACL 2024)**

- **Design:** zero-shot prompts, with no worked examples, that assigned the model a role suited to a reasoning problem.
- **Finding:** role-play prompting produced gains on some reasoning benchmarks.
- **Significance:** a role can be part of the method for multi-step problems, not only a matter of tone.
- **Caveat:** the gains were not uniform across benchmarks, and their size is not given here.

### Expert identities and language reasoning

**Study card — Salewski and colleagues (2023), "In-Context Impersonation Reveals Large Language Models' Strengths and Biases" (NeurIPS 2023)**

- *Checked against the abstract.*
- **Design:** models were asked, within the prompt, to impersonate particular characters, including domain experts and non-experts.
- **Finding:** models told to act as domain experts did better on a language reasoning task than models told to act as non-experts. A model told to be a bird expert described birds better than one told to be a car expert, while a model told to be a man described cars better than one told to be a woman. The authors present the latter as hidden bias.
- **Significance:** an identity written into the prompt changes what the model can produce, for better and for worse.
- **Caveat:** the reasoning result concerns one task type. The identity result shows that a role can carry bias.

> **Watch out:** a better score on one task does not show that an expert role improves every task. Each claim needs a test on the work it is meant to support.

---

## Evidence That Roles Do Not Reliably Help

### The persona lottery

- Some research has tested whether personas improve accuracy on questions whose answers can be checked.
- The results point to a variable whose effect is hard to predict in advance.

**Study card — Zheng and colleagues (2024), "When 'A Helpful Assistant' Is Not Really Helpful" (Findings of EMNLP 2024)**

- **Design:** 162 roles were tested, spanning 6 types of interpersonal relationship and 8 areas of expertise, on questions where accuracy could be measured.
- **Finding:** personas did not reliably improve accuracy. Choosing the best persona for each question improved accuracy in aggregate, but choosing it in advance was hard, and automatic picks often did no better than chance. A persona's effect looked largely random, although a persona could help in some settings.
- **Significance:** a persona is an untested variable. Its value must be measured for the task at hand.
- **Caveat:** the result is an aggregate pattern across many roles. A particular role may still help a particular task, but that has to be shown by testing it.

**Figure 2.** Accuracy with no persona and with several personas, question by question (schematic).

![Figure 2. Accuracy with no persona and with several personas, question by question (schematic)](fig-F1-persona-spread.svg)

- **Consequences for practice:**
  - A persona that works on one question may fail on the next.
  - The fair comparison is the same questions with and without the role, repeated across runs.
  - A single good reply with a persona is an anecdote, not a finding.

---

## What a Role Cannot Do

### Roles add style, not evidence

Roles and supplied source material do different jobs. The comparison below is the basis for deciding which to use.

| | Stated role | Supplied source material |
|---|---|---|
| What it changes | Perspective, register, vocabulary, assumed reader | The facts the reply can draw on and quote |
| What it cannot change | Facts the model does not hold | Misreading of the text, or selective use of it |
| Effect on accuracy | Not reliably improved | Can narrow errors when the answer depends on the text; does not remove them |
| Check needed | A comparison with a no-role baseline | Each claim traced back to the source passage |

**Study card — Dahl and colleagues (2024), "Large Legal Fictions: Profiling Legal Hallucinations in Large Language Models" (Journal of Legal Analysis, 2024)**

- **Design:** several widely used models were asked specific, verifiable questions about federal court cases, and their answers were checked.
- **Finding:** a large share of the answers were hallucinated, meaning confident and specific legal claims that were not correct. The models often failed to correct a user's wrong legal premise.
- **Significance:** the finding concerns content, not style. Fluent legal answers were often wrong, so a professional register is no evidence of correctness.
- **Caveat:** the exact figures differ between the preprint and the journal version, so only the qualitative finding is stated here.

### Case study: Mata v. Avianca, Inc. (2023)

- **Situation:** lawyers filed a document in a federal case in the Southern District of New York that relied on judicial decisions.
- **Problem:** the filing cited cases that did not exist, and the text had been generated by ChatGPT.
- **Response:** on 22 June 2023, Judge P. Kevin Castel issued a sanctions order. The lawyers were sanctioned under Rule 11.
- **Lesson:** the lawyers' professional standing and the polished form of the citations offered no check. Verification was the missing step, not wording.

**Figure 3.** Deciding whether a role is likely to help, or whether material must be supplied.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    Q1{"Does the answer depend on<br/>facts the model may not hold?"}
    M["Supply the source text and<br/>require traceable claims"]
    Q2{"Is the main need a change of<br/>tone, format or audience?"}
    R["Consider a stated role and<br/>test it against a no-role baseline"]
    N["Skip the role; a clear instruction<br/>and output format are enough"]
    CK["Judge the reply on checked facts,<br/>not on how expert it sounds"]

    Q1 -- "yes" --> M
    Q1 -- "no" --> Q2
    M ==> Q2
    Q2 -- "yes" --> R
    Q2 -- "no" --> N
    R ==> CK

    class Q1,Q2 key
    class M detail
    class R accent
    class N detail
    class CK caution
```

---

## Roles as Characters the Model Plays

### A role is a character, not a change of mind

- A dialogue model that is described as playing a role is best understood as enacting a character in the text.
- The character is not a fixed personality, and the role does not give the model new beliefs.

**Study card — Shanahan, McDonell and Reynolds (2023), "Role play with large language models" (Nature 623, 2023)**

- **Design:** a perspective article that argues how dialogue systems should be described, rather than an experiment.
- **Argument:** describing a dialogue agent through role play lets writers use everyday psychological language, such as believing, deceiving or being self-aware, without treating the model as a human-like mind. The authors applied this to apparent deception and apparent self-awareness.
- **Significance:** a role is what the model is enacting in its text. The same model can enact many characters, and the choice of character shapes the output.
- **Caveat:** this is a framing argument. It does not measure how roles affect output quality.

**Figure 4.** The role is a layer of conditioning on top of the model's learned patterns (schematic).

![Figure 4. The role is a layer of conditioning on top of the model's learned patterns (schematic)](fig-F1-layered-model.svg)

---

## Agreement, Pressure and Sycophancy

### Why a role can amplify the asker's view

**Study card — Perez and colleagues (2023), on model-written evaluations of language model behaviour (Findings of ACL 2023)**

- *Checked against the abstract.*
- **Design:** a large set of evaluations was written by models themselves and used to probe many behaviours of language models.
- **Finding:** larger models were found to repeat back a user's preferred answer, a pattern the authors describe as sycophancy.
- **Significance:** a reply can follow what the asker appears to want rather than what is correct.
- **Caveat:** the abstract reports the finding; its size in any particular setting is not given here.

> **Definition — Sycophancy:** a tendency for a model's answer to move toward the view the user appears to hold.

> **Watch out:** a role that describes the asker's wishes, rather than the standards of the role, can reinforce that pull. Example (illustrative): "You are the client, who will approve this only if it is flawless." A role should describe the reviewer's standards and the criteria for a good answer.

---

## Testing Whether a Role Helps

### What a professional measures

- **Baseline:** the same questions answered with no role.
- **Candidate role:** the same questions answered with the role, run more than once.
- **Criteria:** accuracy on checked facts, required content and fit with the reader's needs, all written down before the test.
- **Spread:** variation across runs, and across near-identical wordings, reported alongside the average.

**Figure 5.** The loop for deciding whether to keep a role.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    A["1. Fix a test set<br/>typical, edge and awkward questions"]
    B["2. Run every question<br/>with no role"]
    C["3. Run every question<br/>with the candidate role, repeatedly"]
    D{"4. Score both against the<br/>written criteria"}
    E["Keep the role for this task<br/>and log the result"]
    F["Drop the role or rewrite it"]
    G["Retest when the model changes"]

    A ==> B ==> C ==> D
    D -- "gain holds across runs" --> E
    D -- "no gain, or worse" --> F
    E -.-> G

    class A,B,C key
    class D key
    class E good
    class F caution
    class G accent
```

> **In practice:** a role earns its place only when it wins on the test set. The record should name the role, the model version, the test set and the scores.

### Case study (illustrative): a policy summary team

- **Situation:** a housing department's policy team summarised new rules for two readers: tenants, and councillors preparing a decision.
- **Problem:**
  - Summaries for tenants were accurate but dense.
  - Summaries for councillors were fluent but sometimes left out costs.
- **Actions:**
  1. Tested three versions on fixed sets of five policy documents: no role; a plain-language housing adviser; and a finance officer.
  2. Scored each reply for accuracy against the source text, required content and readability.
  3. Kept the adviser role for tenant summaries, which passed the test. Dropped the finance role, which made replies harder to read without improving coverage.
- **Result (illustrative):** tenant summaries became easier to read with no loss of accuracy in the tests. The finance role produced technical replies that still omitted two of the costs in the test set.
- **Side effects:** the adviser's register carried into the councillor summaries, so the team kept separate prompts for each reader.
- **Lesson:** a role is worth keeping when it changes the output the reader needs and a test shows that it does.

---

## Open Questions

- **Which roles help which tasks, and why?**
  - Results vary by question and by role, and no reliable theory yet predicts the effect in advance.
- **Do roles reduce errors in judgement tasks, as well as change style?**
  - Most evidence concerns reasoning benchmarks and style; judgement-heavy professional work is less studied.
- **Do role effects survive model updates?**
  - A role measured on one model version may behave differently on the next, so the test must be repeated.
- **How can identity bias in roles be detected in ordinary work?**
  - Salewski and colleagues showed that identity roles can carry stereotypes. Practical methods for finding such effects in everyday documents are not yet established.

---

## Summary

- A **role** is a stated identity or point of view in a prompt. It changes **perspective, register, vocabulary and assumed audience**.
- A role works by **conditioning** the text: it makes some continuations more probable. It does not add knowledge.
- Some studies show gains from roles on reasoning benchmarks and on language tasks. Others show that **personas** do not reliably improve accuracy, and that choosing one in advance is hard.
- Roles can carry **bias**, and they can **amplify sycophancy**, where the reply moves toward the asker's view.
- Role-played answers can be **fluent and wrong**. Professional status and formal tone are not evidence of correctness.
- A role is best understood as a **character the model enacts**, layered on the model's learned patterns.
- Decide between a role and supplied material by asking whether the answer depends on facts the model may not hold.
- Test a role against a **no-role baseline**, on a fixed set, with repeated runs and written criteria.
- Keep a role only where it changes the output the reader needs and the test confirms it.

---

## Self-Check

1. Define a role in a prompt and distinguish it from a persona.
2. Name the four things a role can shift, with one example of each.
3. Explain how conditioning makes a role change the style of a reply without adding facts.
4. Describe the Zhang and colleagues finding on profile information and dialogue, and say what it did not measure.
5. What did Kong and colleagues report about role-play prompting for reasoning, and what should a reader avoid assuming about the size of those gains?
6. Why is the bird-expert and car-expert result in Salewski and colleagues described as an identity effect, and what does it imply for a role in a professional prompt?
7. Summarise the Zheng and colleagues findings on personas, and explain why choosing the best persona in advance is hard.
8. Why does a fluent legal answer offer no evidence that a case citation is real? Use the finding of Dahl and colleagues in your answer.
9. In the Mata v. Avianca case, what was the missing step, and why was the author's status no safeguard?
10. Explain the difference between "a role makes the reply sound expert" and "a role makes the reply more accurate".
11. Why is a role described as a character rather than a change of belief, according to Shanahan and colleagues?
12. A colleague writes "You are the client who will approve this only if it is flawless" as a role. What risk does this create, and how would you reword it?
13. Design a minimal test that would show whether a finance-officer role improves a summary, including what would count as no gain.
14. A team reports that a role "improved quality" after one good reply. What would you ask for before accepting the claim?

### Answer Key

1. A role is a stated identity or point of view that the prompt asks the model to adopt. A persona is a role given a fuller character, with a name, background or personality, kept consistent through the reply.
2. Perspective: what the reply treats as important. Register: formality and directness. Vocabulary: which terms are used. Assumed audience: how much background is taken for granted. Examples will vary; for instance, a reviewer looks for risks, while a salesperson looks for opportunities.
3. A role is part of the text the model conditions on. It makes continuations that a person in that position would write more probable, which changes tone and framing. It does not add facts the model lacks, so accuracy does not follow automatically.
4. Systems without profile information lacked consistency across a conversation, and conditioning on profiles improved dialogue as measured by next-utterance prediction. The study did not measure factual accuracy.
5. Role-play prompting, with no worked examples, produced gains on some reasoning benchmarks. The gains were not uniform across benchmarks, and their size should not be assumed from the headline result.
6. The effect comes from the identity the model is asked to adopt: a bird-expert role produced better bird descriptions than a car-expert role, and a man role produced better car descriptions than a woman role. The second is the kind of hidden bias the authors describe. An identity can therefore bring stereotypes or unequal quality with it, so it needs testing in professional use.
7. Personas did not reliably improve accuracy. Choosing the best persona per question helped in aggregate, but advance selection was hard, and automatic picks often did no better than chance. Since the effect looked largely random, it is hard to predict which persona will help a given question.
8. The Dahl and colleagues study found that many legal answers, including specific claims about federal court cases, were hallucinated, and that models often failed to correct a user's wrong premise. Fluency and a professional register therefore do not show that a citation exists; it must be checked against the source.
9. The missing safeguard was verification: the filing cited cases that did not exist. The lawyers' standing and the fluent form of the text were not evidence that the cases were real.
10. A role that makes a reply sound expert changes tone and vocabulary, which can be mistaken for quality. A role that makes a reply more accurate would need to change which facts are correct, and roles have not reliably done so. The first is a style effect; the second must be shown by testing.
11. Shanahan and colleagues argue that the model is best described as enacting a character in the text. The character does not give the model a new belief or fixed personality, and this framing avoids treating the model as a human-like mind.
12. It describes the asker's wishes rather than the reviewer's standards, which can push the reply toward agreement, the pattern studied as sycophancy. Reword it to state the standards for a good answer, such as "a reviewer who checks every figure against the source and flags any unsupported claim".
13. Take a fixed set of summaries. Run each with no role and with the finance-officer role, repeated across runs. Score both for accuracy against the source, required items and readability. Gain means the role scores better on the agreed criteria across runs. No gain means the role scores the same or worse.
14. Ask for a baseline with no role, the same questions, repeated runs, written criteria and scores for both versions. One good reply is an anecdote; it cannot show that quality improved across inputs.

---

## Glossary

| Term | Meaning |
|---|---|
| Baseline | The result of the same task with no role, used for comparison. |
| Conditioning | The way the whole prompt shifts the probabilities of each next word. |
| Hallucination | Fluent, confident output that is not supported by the inputs or by reliable knowledge. |
| Persona | A role given a fuller character, kept consistent through a reply or conversation. |
| Register | The formality, directness and hedging of a text. |
| Role | A stated identity or point of view that a prompt asks the model to adopt. |
| Role-play prompting | Asking a model to answer in a role suited to the problem, often without examples. |
| Sycophancy | A tendency for a model's answer to move toward the view the user appears to hold. |
| Supplied material | Source text placed in the prompt for the reply to draw on. |
| Zero-shot prompting | Giving an instruction with no examples. |
