# F.9. Role-Play Scenarios for Training Content

A bank trains its relationship managers to handle clients who are angry about fees. A trainee rehearses with an AI character, "Mrs Okafor" (illustrative), a client who has been charged twice and is losing patience. The trainee finishes the practice with a high score, having said "I understand how frustrating this must be" four times. The practice has rehearsed a phrase. Unless the character, the feedback and the later work all test the skill that matters, the score says nothing about whether the trainee can resolve a real complaint.

Role-play with a language model gives trainees repeatable practice at any hour and at almost no marginal cost. It can also rehearse the wrong habits with a convincing character, which is the central design problem.

> **Definition — Role-play scenario:** a structured exercise in which a learner interacts with a simulated character, usually an AI, under stated objectives, with feedback designed to build a specific skill, and with a later test of whether the skill transfers to real work.

**Why it matters**

- A simulated character lets a trainee meet a difficult situation many times, with the same conditions, before meeting it with a real client.
- Practice is only as good as its design. A character that reacts to the wrong move with a satisfied tone teaches the wrong move.
- Simulated practice produces scores quickly, and scores are easy to mistake for skill. The transfer test is the only evidence that the practice mattered.
- Organisations that build these scenarios must decide what the character knows, what it wants and what the trainee is supposed to learn. Those decisions are design work, not a matter of prompt wording alone.

---

## Starting From the Trainee's Objectives

### Writing the objective

- An objective describes three things: what the trainee will do, under what conditions, and to what standard.
  - Weak: "handles complaints well".
  - Stronger: "in a ten-minute conversation, without a script, names the charge and its date, explains the fee policy in one plain sentence, and offers one of the two remedies the policy permits".
- The objective decides everything else. The character's goals, the scenario's events and the feedback criteria should each trace back to a line of the objective.
- Objectives describe what the trainee does, not what the trainee knows about the subject. A trainee who can recite the policy but cannot use it under pressure has not met the objective.

> **Key point:** if an element of the scenario cannot be traced to an objective, remove it. Every extra detail adds realism, but it also adds a way to practise the wrong thing.

### Watch out for rewarding the wrong behaviour

- A scenario that rewards politeness alone teaches politeness alone. Clients can be calmed by a warm phrase and still leave with an unresolved fee.
- Check the objective against the ending of the scenario. If the trainee can reach the best ending without performing the step the objective requires, the scenario is measuring the wrong skill.

---

## A Practice Loop, Not a Single Conversation

A simulated conversation is one part of a loop. Its value depends on the briefing before it, the feedback after it and the repetition that follows.

**Figure 1.** The practice loop, from the trainee's objective to a transfer check on real work.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    A["1. Brief<br/>objective, role and what done looks like"]
    B["2. Scenario opens<br/>character goals and the situation"]
    C["3. Practice turns<br/>trainee replies, character responds"]
    D["4. Feedback<br/>tied to the objective's criteria"]
    E["5. Debrief<br/>trainee names one change to make"]
    F["6. Repeat with a new variant"]
    G["7. Delayed unaided assessment<br/>new cases, no feedback"]
    H["8. Transfer check<br/>real work, compared with a comparison group"]

    A ==> B ==> C ==> D ==> E ==> F
    F -. "next session" .-> B
    F ==> G ==> H

    class A key
    class B,C detail
    class D accent
    class E key
    class F detail
    class G core
    class H good
```

- **Brief:** the trainee knows the objective and what counts as success before the conversation starts.
- **Practice turns:** the trainee responds in the trainee's own words. Scripts teach the script.
- **Feedback:** specific, tied to the criteria, and delivered after the turn or the conversation, depending on the skill.
- **Repetition with variation:** the same objective is practised with different clients and events, so the trainee learns the principle rather than one path through it.
- **Delayed assessment:** new cases, without feedback, after a gap. A score taken straight after feedback measures the feedback as much as the skill.

> **Watch out:** a trainee who completes one scenario and receives a score has completed a demonstration, not training. Training needs repetition, variation and a later check.

---

## Keeping the Character Realistic Without Teaching Wrong Practice

Two qualities decide whether a simulated character is useful. Its **realism** determines whether the trainee believes the situation. Its **accuracy** determines whether what the character teaches is sound. The two are independent.

**Figure 2.** Four outcomes of combining realism and accuracy in a simulated character (schematic).

![Figure 2. Four outcomes of combining realism and accuracy in a simulated character (schematic)](fig-F9-fidelity-matrix.svg)

- **Realistic and accurate:** the aim. The character reacts as a real client might, and its reactions reward sound practice.
- **Accurate but artificial:** safe, but the trainee learns a classroom version of the skill that may not survive a real call.
- **Realistic but wrong:** the most dangerous outcome. The character responds warmly to a poor move, so the trainee learns that the poor move works.
- **Neither:** time without benefit, which is common when the scenario is written quickly and never tested.

### Specifying the character

- **Goals:** what the character wants from the conversation, such as a refund, an apology or an explanation.
- **Conditions for calming:** the specific moves that would make the character calmer, which should be the sound moves in the objective and nothing else.
- **Limits:** what the character will never accept, such as an unauthorised promise. A character that concedes whenever the trainee is polite is teaching concession.
- **Knowledge:** what the character knows and does not know, so that it does not invent policy.
- **Policy source:** the rules are kept in supplied material the character cannot change, not left to the character's memory.

> **Watch out:** a model that is asked to play a client may agree too readily. Evaluations of language models have reported a tendency to repeat back a user's preferred answer, which is called sycophancy (checked against the abstract of Perez and colleagues, 2023). A simulated client has to be specified to hold its position when the trainee is wrong.

### Role play as a way of describing the system

**Study card — Shanahan, McDonell and Reynolds (2023), "Role play with large language models" (Nature 623, 493–498). Perspective.**

- **What it argues:** describing a dialogue agent as playing a role lets writers use everyday psychological language, such as "the character is frustrated", without treating the model as a human being.
- **Applied to:** the authors apply this framing to apparent deception and to apparent self-awareness.
- **Significance for training:** a character's frustration is a role the system plays, not a state it has. Its wants and limits therefore have to be written into the specification, because they are not reliably present otherwise.

**Study card — Kong and colleagues (2024), "Better Zero-Shot Reasoning with Role-Play Prompting" (NAACL 2024)**

- **Design:** role-play instructions were used with no worked examples, on reasoning tasks.
- **Finding:** zero-shot role-play prompting gave gains on some reasoning benchmarks.
- **Significance and caveat:** this is evidence that role-play framing can change a model's output on reasoning tasks. It is not evidence that a role-play client teaches a professional skill. The training question needs its own test.

---

## Designing a Branching Scenario

A branching scenario defines the trainee's decision points, the character's likely responses and the feedback that follows each path. It is written before the conversation is simulated, and the simulated character then works within it.

- **Opening:** the situation, the character's goal and the first thing the trainee sees.
- **Decision points:** the moments where the trainee's move changes the character's response, such as naming the charge, explaining the policy or offering a remedy.
- **Responses:** the character's reaction for each path, written to be realistic and to reflect the design goals.
- **Feedback points:** where the trainee is told what happened and why, often at the end of a branch.
- **Endings:** the outcomes, each linked to a criterion, such as resolved within policy, an unauthorised promise or escalation with the reason recorded.

**Figure 3.** A branching scenario for a fee complaint, with three endings.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S["Opening<br/>client was charged twice"]
    T1{"Does the trainee name<br/>the charge and its date?"}
    C2["Client repeats the complaint<br/>more firmly"]
    C1["Client listens and<br/>asks what happens next"]
    T2{"Does the trainee state the<br/>policy in one plain sentence?"}
    FB1["Feedback<br/>name the charge early"]
    FB2["Feedback<br/>explain the policy plainly"]
    T3{"Does the trainee offer one of<br/>the two permitted remedies?"}
    E1["Ending<br/>resolved within policy"]
    E2["Ending<br/>unauthorised promise made"]
    E3["Ending<br/>escalated with reason recorded"]

    S ==> T1
    T1 -- "yes" --> C1
    T1 -- "no" --> C2
    C2 --> FB1 --> E3
    C1 ==> T2
    T2 -- "yes" --> T3
    T2 -- "no" --> FB2 --> E3
    T3 -- "yes" --> E1
    T3 -- "no" --> E2

    class S,C1,C2 key
    class T1,T2,T3 key
    class FB1,FB2 accent
    class E1 good
    class E2 caution
    class E3 detail
```

> **Example (illustrative):** Mrs Okafor is charged twice and says that she has been "fobbed off" before. A trainee who names the charge and its date in the first reply moves to the calmer branch. A trainee who begins with "I understand your frustration" stays on the branch where the character repeats the complaint more firmly, and the feedback names the missing detail.

### Keeping the branches honest

- Each branch needs a reason. A character response that appears only because it is dramatic is a decoration, and the trainee will learn to play to the drama.
- The endings must reflect the objective. An ending that is "pleasant" but breaks policy must be a failure, however warm the conversation felt.
- Test each branch with a reviewer who knows the policy, before the scenario reaches a trainee.

---

## Feedback That Builds the Skill

Feedback is the main teaching in a role-play scenario, so its design matters as much as the character's.

- **Tied to criteria:** the feedback refers to the objective's criteria, not to general impressions such as "good job".
- **Specific and placed:** the feedback points to the turn where the move happened, and says what the move did.
- **Process and outcome:** outcome feedback says what happened ("the client accepted the remedy"); process feedback says why ("the remedy was offered before the charge was named"). Both are useful, but process feedback is what the trainee can change.
- **One change at a time:** a trainee who receives eight corrections will remember none. Name the single most important change, and practise it in the next variant.
- **Honest scoring:** praise that is given to every attempt carries no information. A trainee should be able to fail a scenario and know why.

### Where feedback comes from

- **Rubric applied by a person:** the most reliable source for judgement-heavy skills, but slow to scale.
- **Automated feedback from a model:** useful for volume, but its judgements need checking against an expert's on a sample before the trainee is relied upon.
- **Observer in the loop:** a supervisor watches the practice and gives feedback, which costs time but catches the character's errors in real time.

> **Watch out:** a feedback generator that praises every attempt teaches the trainee that the scenario is easy. Test the feedback with attempts that were known to be poor, and check that it says so.

---

## Assessing Whether Practice Transfers

Transfer is the test that matters: does the skill appear in real work, after a delay, without the simulator's support? A high score in the scenario shows only that the trainee performs well in the scenario.

**Figure 4.** The steps for judging whether simulated practice changed real behaviour.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    A["Baseline measure<br/>unaided, before training"]
    B["Simulated practice<br/>spaced, with feedback"]
    C["Delayed measure<br/>unaided, new cases"]
    D{"Did real-work behaviour change<br/>compared with a comparison group?"}
    E["Follow up on real work<br/>observed calls and outcomes"]
    F["Transfer shown<br/>keep the scenario design"]
    G["Practice scores rose,<br/>real behaviour did not"]
    H["Redesign the character,<br/>the branches and the feedback"]

    A ==> B ==> C ==> D
    D -- "yes" --> E ==> F
    D -- "no" --> G ==> H

    class A,C key
    class B accent
    class D key
    class E good
    class F good
    class G caution
    class H core
```

### What counts as evidence

- **Real-work measures:** observed conversations, quality audits, escalation rates, complaint outcomes and customer results, recorded before and after training.
- **Delay:** the measure is taken after a gap of weeks, without the simulator, so that short-term fluency is not mistaken for skill.
- **Comparison group:** trainees who did not practise with the simulator, or who practised a different way, show whether the change came from the scenario.
- **Trainee self-report:** useful for engagement and confidence, but weak evidence that the skill transferred.

**Figure 5.** A practice schedule with a delayed transfer test, taken on real work (schematic).

![Figure 5. A practice schedule for simulated role-play, with a delayed transfer test on real work (schematic)](fig-F9-practice-timeline.svg)

> **Watch out:** simulator scores can rise while real behaviour does not, because the simulator rewards the patterns it was built around. A trainee who has learned the simulator's rhythm may perform worse with a real client who does not follow it.

### Case study (illustrative): complaint handling at a utility's contact centre

- **Situation:** a utility's contact centre introduced simulated complaint practice for new advisers, using an AI client, "Mr Adeyemi" (illustrative).
- **Problem:**
  - Simulator scores were high after two weeks of practice.
  - Real complaints were still escalated to supervisors at about the same rate as before.
- **Diagnosis:**
  - The simulated client conceded whenever the adviser used empathy phrases, so the practice rewarded phrases rather than resolution.
  - The character had no fixed knowledge of the tariff rules, and it sometimes accepted a remedy the policy did not allow.
  - Feedback was generated for every attempt and was almost always positive.
- **Actions:**
  1. Rewrote the character's goals and limits, so that it would hold its position until the adviser named the issue and stated the rule.
  2. Supplied the tariff rules as separate material, and made the character unable to accept any remedy not in them.
  3. Changed the feedback to name the step that was missed, and checked its judgements against a supervisor's on a sample of attempts.
  4. Measured escalation and resolution on real complaints three weeks after training, against a group that had not used the simulator.
- **Result (illustrative):** escalations fell for the simulator group and stayed flat for the comparison group, and the feedback was less often positive.
- **Side effects / caveats:** the early scores dropped, and some advisers reported that the practice felt harder than before.
- **Lesson:** the realism of the character was not the problem. The problem was that the character and the feedback rewarded the wrong behaviour, which the real-work test revealed.

---

## Open Questions

- **How much realism does transfer require?**
  - Evidence on the amount of realism needed is limited. A character that is too smooth may teach a version of the skill that does not survive a difficult client.
- **Can automated feedback be trusted at scale?**
  - Model-generated feedback is cheap, but its agreement with expert judgement varies across skills, and the variation is not well mapped.
- **Does practice with a machine transfer to people with different pace and emotion?**
  - Real clients interrupt, pause and react in ways a simulated character may not reproduce. The size of this gap is unknown.

---

## Summary

- A **role-play scenario** is a structured practice exercise with a simulated character, stated objectives, skill-building feedback and a later transfer test.
- Start from an **objective** with a performance, a condition and a standard. Every element of the scenario should trace back to it.
- Practice is a **loop**: brief, practice turns, feedback, debrief, repetition with variation and a delayed assessment.
- Realism and accuracy are **independent**. The most dangerous outcome is a character that is **realistic but wrong**.
- Specify the character's **goals, conditions for calming, limits and knowledge**, and keep policy in a source the character cannot change.
- A simulated character may **agree too readily**. It must be specified to hold its position when the trainee is wrong.
- **Branching scenarios** need a reason for each branch, and endings that reflect the objective, not the pleasantness of the conversation.
- Feedback should be **tied to criteria**, specific, process-focused and honest, and its judgements should be checked against an expert's.
- **Transfer** is shown only by real-work behaviour, measured after a delay and compared with a group that did not practise this way.
- A high simulator score is **not evidence of transfer**, because the simulator can reward patterns that real clients do not share.

---

## Self-Check

1. Define a role-play scenario and name its three essential parts.
2. Write an observable objective for handling a fee complaint, with a performance, a condition and a standard.
3. Why should every element of a scenario trace back to an objective? Give one element that should be removed if it cannot.
4. Describe the eight steps of the practice loop and say which step is most often skipped.
5. Distinguish realism from accuracy, and explain why a character can be realistic but wrong.
6. Name the four outcomes in the realism and accuracy matrix, and say which is the most dangerous and why.
7. What must a character specification contain to stop it teaching concession?
8. What did Shanahan and colleagues (2023) argue about describing a dialogue agent through role play, and why does that matter for a simulated client's frustration?
9. What does the Kong and colleagues (2024) study show, and why is it not evidence that role-play clients teach professional skills?
10. In a branching scenario, what is the purpose of an ending, and why must an unauthorised promise be an ending that counts as failure?
11. Why is outcome feedback alone insufficient, and what does process feedback add?
12. Describe two sources of feedback and the check each needs before a trainee relies on it.
13. Why is a score taken straight after feedback a weak measure of learning? What measure should replace it?
14. A trainee's simulator scores rise sharply, but escalations on real calls are unchanged. List three explanations the training team should test, and the evidence that would separate them.

### Answer Key

1. A role-play scenario is a structured practice exercise in which a learner interacts with a simulated character under stated objectives, with feedback to build a skill and a later test of transfer. Its essential parts are the objective, the character with its specification, and the transfer test.
2. For example: "In a ten-minute conversation, without a script, names the charge and its date, explains the fee policy in one plain sentence, and offers one of the two remedies the policy permits." Performance is the actions, the condition is no script and the time limit, and the standard is the named remedies.
3. Without that trace, a detail may teach something the objective does not require, and it adds a route to practising the wrong skill. An example is a character who is charming for its own sake, which should be removed if it does not serve a criterion.
4. Brief, scenario opens, practice turns, feedback, debrief, repetition with variation, delayed unaided assessment, and transfer check on real work. The delayed assessment or the transfer check is most often skipped.
5. Realism is how believable the character is. Accuracy is whether what the character teaches is sound. A character can be believable while rewarding a poor move, for instance by responding warmly to an unauthorised promise.
6. Realistic and accurate, which is the aim; accurate but artificial, which is safe but thin; neither, which wastes time; and realistic but wrong, which is most dangerous because the trainee learns that a poor move works.
7. Goals, the conditions under which the character calms, its limits (such as refusing unauthorised promises), what it knows and does not know, and the policy source it relies on, kept outside the character's memory.
8. Describing a dialogue agent as playing a role allows everyday psychological language without treating the model as human. For a simulated client, "frustrated" is a role the system plays, so its wants and limits must be specified rather than assumed.
9. Role-play prompting gave gains on some reasoning benchmarks in zero-shot settings. That is evidence about model output on reasoning tasks. It says nothing about whether a role-play client teaches professional conversation skills, which needs its own test.
10. An ending records the outcome the trainee reached, and each ending should map to a criterion. An unauthorised promise is a failure because it breaks the policy the objective requires, however pleasant the conversation was.
11. Outcome feedback reports what happened but not what caused it. Process feedback names the move and its effect, which is what the trainee can change next time.
12. Rubric applied by a person, which needs checking for agreement between scorers; and automated feedback from a model, which needs checking against an expert's judgements on a sample. An observer in the loop is a third source, requiring the observer to be trained on the same criteria.
13. It measures the feedback and the immediate context as much as the skill. A delayed, unaided assessment on new cases, ideally on real work and against a comparison group, is the better measure.
14. Possible explanations: the simulator rewards a pattern real clients do not share; the real-work measure is unsuitable or not capturing escalation; or the trainees did not apply the skill on real calls because of other pressures. Evidence: observe real calls for the specific move, compare with a comparison group, and check whether the simulated character's responses match real client behaviour in a sample of recordings.

---

## Glossary

| Term | Meaning |
|---|---|
| Accuracy (of a character) | Whether what the simulated character teaches is sound practice and correct policy. |
| Branching scenario | A practice exercise in which the trainee's decisions lead to different responses and endings. |
| Comparison group | Trainees who did not use the simulated practice, against whom transfer is judged. |
| Conditions for calming | The specific moves that make a simulated character calmer, which should be the sound moves in the objective. |
| Delayed assessment | A test of skill taken after a gap, unaided and on new cases. |
| Feedback | Information given to a trainee about a performance, tied to the criteria of the objective. |
| Learning objective | A statement of what the trainee will do, under what conditions, to what standard. |
| Process feedback | Feedback that names the move and explains its effect on the outcome. |
| Realism | How believable a simulated character and situation are to the trainee. |
| Role-play scenario | A structured practice exercise with a simulated character, objectives, feedback and a transfer test. |
| Sycophancy | The tendency of a model to repeat back a user's preferred answer. |
| Transfer | The application of a practised skill in real work, after a delay and without simulator support. |
