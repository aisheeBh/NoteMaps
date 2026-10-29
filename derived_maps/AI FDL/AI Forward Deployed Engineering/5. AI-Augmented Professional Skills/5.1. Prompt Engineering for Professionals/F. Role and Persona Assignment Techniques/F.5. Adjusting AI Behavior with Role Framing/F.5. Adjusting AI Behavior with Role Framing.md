# F.5. Adjusting AI Behavior with Role Framing

A procurement team asks an AI model to summarise the same supplier risk report twice. Under the first frame, "a helpful assistant", the summary is brisk and declarative. Under the second, "a cautious analyst who marks every uncertain point", it is longer, heavily qualified and slow to conclude. The source is identical.

The team's real question is not which summary sounds better, but which differences are changes in presentation and which are changes in what the model claims, and whether either difference matters to the person who will read it.

> **Definition — Role framing:** the use of a stated role, stance or audience within a prompt to shift how a model presents, qualifies, scopes and sometimes substantiates its answer.

> **Definition — Frame effect:** the measured change in a behaviour that follows from adding a frame, compared with a baseline prompt that has the same task and the same inputs.

**Why it matters**

- A frame is one of the few parts of a prompt that can change a model's manner without changing the task. Professionals who adjust frames without measuring them cannot tell whether the change helped.
- Frames can change behaviour that matters to the reader, such as how much a reply hedges, when it refuses and how it takes a position. Those changes are easy to mistake for improvements.
- A frame can change claims as well as wording. If the change is not separated from presentation, a team may keep a frame that makes shaky claims sound settled.
- Measuring a frame's effect is ordinary professional work, and it is the only reliable way to decide whether a frame earns its place.

---

## What a Frame Can Move

### Five behaviours a frame may shift

- **Register:** the formality, warmth and directness of the text. A frame can move it up or down, and the change is usually obvious to a reader.
- **Length:** how much is written. A frame can lengthen a reply by adding qualifiers or shorten it by removing detail. The direction depends on the frame and the task, so it has to be measured.
- **Hedging:** the qualifiers, caveats and expressions of uncertainty. A cautious frame may add them; a confident frame may remove them.
- **Stance:** what the reply weighs, which objections it raises and how it leans in a judgement. An advocate, a sceptic and a reviewer will select and weigh the same facts differently.
- **Audience:** how much background the reply assumes, and whether it explains terms or skips them.

A sixth behaviour is less visible and matters more in professional work: the willingness to answer or to abstain. A frame that stresses authority may make a definite answer more likely and an admission of ignorance less likely. A frame that stresses caution may do the reverse. These are hypotheses to test on the task at hand, not established rules.

**Figure 1.** The behaviours a role frame may move, and the common measure that each one needs.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    F["Role frame in the prompt<br/>a stated role, stance or audience"]
    R["Register<br/>formality, warmth, directness"]
    L["Length<br/>how much is written"]
    H["Hedging<br/>qualifiers and caveats"]
    S["Stance<br/>what is weighed and how it leans"]
    A["Audience<br/>what is explained or skipped"]
    W["Willingness to answer or abstain"]
    M["Measure each against a baseline<br/>with the same task and inputs"]

    F ==> R
    F ==> L
    F ==> H
    F ==> S
    F ==> A
    F ==> W
    R ==> M
    L ==> M
    H ==> M
    S ==> M
    A ==> M
    W ==> M

    class F core
    class R,L,H,A key
    class S detail
    class W caution
    class M good
```

### Worked example (illustrative): one question, three frames

The question is the same in each case: "Is this supplier's contract safe to renew?" The contract is identical.

**Table 1.** Three frames for one question, described by the behaviours they are expected to move.

| | No frame | "Helpful assistant" | "Cautious analyst who marks uncertainty" |
|---|---|---|---|
| Register | Neutral | Friendly and confident | Measured and formal |
| Length | Short | Short and direct | Long, with a section for each uncertainty |
| Hedging | Few qualifiers | Almost none | Many, on every point |
| Stance | Balanced | Leans toward renewal | Leans toward caution, without a view |
| Willingness to conclude | Gives a view | Gives a clear view | Declines to conclude |

*Illustrative descriptions of what to look for, not findings.*

- **Conclusion:** the three replies may cite the same clauses. The frames change which points are foregrounded, how sure the reply sounds and whether it commits to a view.

> **Watch out:** a cautious frame that declines to conclude is not automatically safer. If the reader needed a decision, a reply with no view may be a failure of usefulness, even though it makes no false claim.

---

## Presentation Versus Claims

### Framing that changes presentation

- Presentation covers the wording, order, tone, emphasis and length of a reply. The same claims can be carried in many forms.
- A frame that changes only presentation should leave the set of claims, and the facts behind them, unchanged. A reader who compares the two replies should find the same content in a different manner.
- Presentation is not harmless. A frame can make the same claim sound more or less certain, which changes what a reader does with it.

### Framing that changes what is claimed

- A frame changes claims when the set of assertions differs: different facts are stated, different conclusions are reached, or a point that was uncertain is now stated as fact.
- This is the category that matters most for professional use, because the reader acts on claims.

**Study card — Salewski and colleagues (2023), "In-Context Impersonation Reveals Large Language Models' Strengths and Biases" (NeurIPS 2023)**

- *Checked against the abstract.*
- **Design:** models were asked within the prompt to impersonate particular characters, including domain experts and non-experts, and were tested on language reasoning and on describing objects.
- **Finding:** models told to act as domain experts did better on a language reasoning task than models told to act as non-experts. A bird-expert persona described birds better than a car-expert persona, while a male persona described cars better than a female persona, which the authors present as hidden bias.
- **Significance:** an identity written into a frame can change the content a model produces, not only its tone. The change can be a gain on one task and a bias on another.
- **Caveat:** the results are reported at abstract level here. The size of each effect is not given.

> **Watch out:** a better score on one task does not show that an expert frame improves the accuracy of every claim. Test the claims the frame is meant to support.

**Figure 2.** Frame effects on presentation and on claims, which differ in how far they reach the reader (schematic).

![Figure 2. Frame effects on presentation and on claims, which differ in how far they reach the reader (schematic)](fig-F5-presentation-claims-spectrum.svg)

**Figure 3.** Deciding whether a frame has changed the claims or only the presentation.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    D["Compare the framed reply<br/>with the baseline reply"]
    Q1{"Do the claims themselves differ?"}
    P["Presentation change only<br/>judge by readability and fit"]
    Q2{"Would a reader be more or less<br/>sure of the same claim?"}
    Q3{"Are the new or changed claims<br/>checked and supported?"}
    K["Keep the frame<br/>if the reader's need is met"]
    X["Reject the frame for this task<br/>or require sources in the prompt"]

    D ==> Q1
    Q1 -- "no" --> P
    Q1 -- "yes" --> Q3
    P ==> Q2
    Q2 -- "yes" --> Q3
    Q2 -- "no" --> K
    Q3 -- "yes" --> K
    Q3 -- "no" --> X

    class D detail
    class Q1,Q2,Q3 key
    class P accent
    class K good
    class X caution
```

> **Key point:** a frame that changes only presentation is judged on fit with the reader. A frame that changes claims is judged on whether those claims hold.

---

## Stance and Pressure

### How a stance can mirror the asker

- A stance is a position the model is asked to take. An advocate pushes one side, a reviewer tests a proposal and a client wants an answer.
- A stance that describes what the asker wants can pull the reply toward it. Perez and colleagues (2023) reported, at abstract level, that larger models repeated back a user's preferred answer, a pattern they called sycophancy.
- A frame describing a manager who needs a proposal approved this week gives the model a reason to approve. A frame describing the standards a proposal must meet gives it a reason to test.

> **Watch out:** a stance that describes the asker's wishes, rather than the standards of the role, can reinforce agreement. Describe the reviewer's criteria and the evidence required, and leave the desired answer out of the frame.

### Stance and the reader's decision

- A reply that leans toward a conclusion should say what evidence the lean rests on.
- A stance that is declared in the frame (for example, "argue for the supplier") should be visible in the output, so that the reader knows it is a case, not an assessment.

---

## Measuring a Frame's Effect

### Choose the behaviours that matter

Measurement starts with the behaviour the reader cares about, not with the frame. Each behaviour needs a scoring rule written before the test.

**Table 2.** Behaviours to measure when judging a frame, and how each is scored.

| Behaviour | Kind | How it is scored | Common error |
|---|---|---|---|
| Length | Presentation | Word count of the reply, against a target | Reading length as quality |
| Readability for the reader | Presentation | A written rubric applied by people to a sample | Judging by the writer's own impression |
| Hedging | Presentation and claims | Count of qualifiers, checked for whether each is warranted | Counting hedges without checking their accuracy |
| Accuracy of claims | Claims | Each claim checked against the source or a verified fact | Checking only the first paragraph |
| Unsupported claims | Claims | Claims with no source in the material or in verified knowledge | Treating a confident tone as support |
| Appropriate abstention | Claims | Whether the reply declines when the material does not answer | Scoring every refusal as a failure, or every answer as a success |

### Design the comparison

- **Baseline:** the same task with no frame.
- **Neutral control:** a frame with the same length and layout but no role or stance. This separates the effect of having a frame from the effect of a particular frame.
- **Candidate frames:** the frames under test, each written out in full.
- **Inputs:** a fixed set of items that includes straightforward cases, ambiguous cases and cases the material cannot answer.
- **Runs:** each item is run several times per condition, and the order of items is varied.
- **Blind scoring:** the scorer does not know which frame produced each reply, where that is practical.

**Figure 4.** Conditions and inputs for comparing a frame, with repeated runs (schematic).

![Figure 4. Conditions and inputs for comparing a frame, with repeated runs (schematic)](fig-F5-control-design.svg)

> **Remember:** a frame that beats the baseline but not the neutral control may be showing the effect of a longer, more formal prompt, not of the role.

Zheng and colleagues (2024) found that persona effects on factual accuracy were not reliable across many roles, and that the best persona could not be chosen in advance. A comparison with a baseline and a control is therefore the minimum, not an extra.

### Read the result

- A frame changes behaviour only when the change exceeds the spread across runs and wordings. A single good reply is an anecdote.
- Report presentation and claims together. A frame that makes a reply more readable but adds unsupported claims has not improved it.

**Figure 5.** The loop for deciding whether to keep a frame for a task.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    A["1. Define target behaviours<br/>and scoring rules in advance"]
    B["2. Run the baseline, the neutral control<br/>and the candidate frames"]
    C["3. Repeat runs on a fixed input set<br/>in varied order"]
    D{"4. Does the candidate beat the control<br/>beyond the run to run spread?"}
    E["Drop the frame and keep the baseline"]
    F["Keep the frame for this task<br/>and log its version"]
    G["Reject or rework the frame<br/>claims are worse"]
    H["Retest after any change<br/>to the task or the model"]

    A ==> B ==> C ==> D
    D -- "no" --> E
    D -- "yes, and claims hold" --> F
    D -- "yes, but claims worse" --> G
    F -.-> H

    class A,B,C key
    class D key
    class E detail
    class F good
    class G caution
    class H accent
```

### Case study (illustrative): a benefits-guidance team

- **Situation:** a council's benefits-guidance team wanted AI drafts of plain-language answers to common eligibility questions, which staff would check before publication.
- **Problem:**
  - The first frame, "a benefits adviser", produced confident eligibility statements, some of which did not match the published rules.
  - A frame asking for extra caution produced careful replies that were hard for residents to follow.
- **Actions:**
  1. Built a fixed set of questions from past enquiries, including ones with exceptions and ones the published rules did not answer.
  2. Compared a baseline, a neutral control and two candidate frames, with repeated runs.
  3. Scored readability with a written rubric applied by staff, and scored each eligibility claim against the published rules.
- **Result (illustrative):** the cautious frame made claims more accurate but lowered readability. The adviser frame read well but carried more unsupported statements.
- **Change:** the team kept a plain-language frame for tone and added an output requirement: each eligibility statement must give the rule, its published source and the next step, and must name any exception before a yes or no answer.
- **Lesson:** the frame handled presentation, while the output specification controlled the claims. Neither alone would have been enough.

> **In practice:** write the claim requirements into the output specification, and use the frame only for register and audience. That keeps the claims testable whatever the frame does to the tone.

---

## Open Questions

- **Do frame effects transfer across tasks?**
  - A frame that helps one kind of summary may hurt another. Few studies compare frames across many professional tasks.
- **Do frame effects survive model updates?**
  - A frame tuned on one model version may behave differently on the next, so the test must be repeated.
- **Can readers reliably separate presentation from claims?**
  - A confident tone may change how readers judge the claims beneath it. How much this happens in practice is not well measured.
- **Can willingness to abstain be tuned by a frame without harming usefulness?**
  - Frames that encourage refusal may reduce unsupported claims while also reducing answers that were correct and needed.

---

## Summary

- A **frame** can shift **register, length, hedging, stance, audience** and the **willingness to answer or abstain**.
- Separate **presentation** changes from **claim** changes. Presentation changes fit the reader; claim changes must be checked.
- A frame can change **what is claimed**, not only how it is said. Salewski and colleagues reported that identity framing can carry gains and biases at abstract level.
- A stance that describes the **asker's wishes** can pull the reply toward agreement. Describe the **standards** instead.
- Measure a frame against a **baseline** and a **neutral control**, on a **fixed set** of inputs, with **repeated runs** and scoring rules written in advance.
- Score **presentation and claims together**. A frame that reads better but makes more unsupported claims is not an improvement.
- Use frames for **register and audience**; use the **output specification** to control the claims the reader will act on.
- Retest a frame whenever the **task or the model** changes.

---

## Self-Check

1. Define role framing and frame effect. How do they differ?
2. Name five behaviours a frame may move, and give one example of each.
3. Explain why the willingness to abstain is a behaviour a frame can change, and why a change in it is not automatically a gain.
4. What is the difference between a presentation change and a claim change? Give an example of each from a supplier review.
5. What did Salewski and colleagues report about expert and non-expert frames, and what does the result imply for claims in professional work?
6. Why might a frame that makes a reply more formal look like an improvement when it is not?
7. Perez and colleagues reported sycophancy in larger models. How does this apply to a frame that describes what the asker wants?
8. Rewrite a stance that describes an asker's wish so that it describes the standards of the reviewer instead.
9. Why is a neutral control needed alongside a baseline?
10. Design a minimal comparison to test whether a "cautious analyst" frame improves a policy summary, stating the scores you would record.
11. A frame raises readability ratings and lowers hedging. What further checks would you run before keeping it?
12. In the benefits-guidance case, why did the team keep the plain-language frame but add an output requirement?
13. Why does Zheng and colleagues' finding on personas argue for measuring every frame rather than relying on a frame that looks sensible?
14. A colleague says a frame "made the answer more accurate" after reading one reply. What would you ask for before accepting the claim?

### Answer Key

1. Role framing is the use of a stated role, stance or audience within the prompt. A frame effect is the measured change in behaviour that the frame produces, compared with a baseline with the same task and inputs. The first describes the intervention; the second describes its measured result.
2. Register: a friendlier, more formal or plainer tone. Length: more or fewer words. Hedging: more or fewer qualifiers. Stance: which objections are raised and how the reply leans. Audience: whether terms are explained or skipped.
3. A frame can make a model answer more readily or abstain more often. Abstention can be right when the material does not answer the question, but a reply that declines when it should answer fails the reader. The change must be judged against the task.
4. A presentation change alters wording, order, tone or length while the claims stay the same. A claim change alters the facts stated, the conclusions reached or the confidence attached to a point. In a supplier review, a more formal tone is presentation; a new statement that the contract is compliant with a regulation is a claim.
5. Models told to act as domain experts did better on a language reasoning task than models told to act as non-experts, and identity framing could carry bias. In professional work, the implication is that an identity frame can change the content of claims, so the claims must be checked, not assumed to improve with expertise.
6. Formality can signal care and expertise without any change in the facts. The reader may give the reply more trust than it has earned.
7. A frame describing what the asker wants can encourage the reply to move toward that view. Perez and colleagues describe this pattern at abstract level, so frames should describe the reviewer's standards rather than the asker's preferred answer.
8. For example, replace "a manager who needs this proposal approved this week" with "a reviewer who checks each cost against the source, flags any unsupported assumption and states the evidence behind each recommendation."
9. The baseline shows the effect of the task with no frame. The neutral control has the same length and layout without a role, so a difference between the candidate and the control reflects the role, not the extra formality or length of the prompt.
10. Use a fixed set of policy documents, a baseline, a neutral control and the cautious frame, with repeated runs. Record readability, length, hedges per paragraph, accuracy of each claim against the document, and the number of unsupported claims. The frame is worth keeping only if claims are at least as accurate and readability is acceptable.
11. Check whether claims changed: are the statements more accurate, or simply vaguer? Check whether the reduced hedging removed warranted caveats. Check the spread across runs and wordings, and check the result on new documents.
12. The frame suited the tone residents needed, but the team needed the claims to be verifiable. The output requirement controlled the claims whatever the frame did to the tone, which made the eligibility statements checkable.
13. The finding shows that persona effects on accuracy were not reliable and that choosing a persona in advance was hard. A frame that seems sensible may have no effect or a random one, so it must be measured against the task.
14. Ask for the baseline and control, the same inputs, repeated runs, written scoring criteria and a comparison of claims across all conditions. One reply cannot distinguish a real improvement from chance.

---

## Glossary

| Term | Meaning |
|---|---|
| Baseline | The same task with no frame, used for comparison. |
| Blind scoring | Scoring replies without knowing which condition produced them. |
| Candidate frame | A frame under test against a baseline and a control. |
| Claim | An assertion of fact, conclusion or evaluation in a reply. |
| Frame effect | The measured change in behaviour that follows from adding a frame. |
| Hedging | Qualifiers and caveats that signal uncertainty. |
| Neutral control | A prompt with the same length and layout as a frame but no role or stance. |
| Output specification | The fixed requirements for format, content and fields in a reply. |
| Presentation | The wording, order, tone, emphasis and length of a reply. |
| Register | The formality, warmth and directness of a text. |
| Role framing | The use of a stated role, stance or audience to shape a reply. |
| Stance | The position a reply is asked to take or the way it weighs evidence. |
| Sycophancy | A tendency for an answer to move toward the view the user appears to hold. |
