# K.7. Constitutional AI Prompting Principles

A compliance officer asks an assistant to draft a reply about whether a fee is refundable. The first draft promises a refund the policy does not allow. Rather than rewriting it by hand, she lists four written principles the reply must satisfy, asks the model to test its draft against each one, and requests a revision. The second draft is longer, more careful and closer to what the policy permits.

This is a small, practical version of a method that researchers at Anthropic developed for training AI systems: give the model an explicit written set of principles, and have it judge and improve its outputs against them.

> **Definition — Constitution (in this sense):** a short list of natural-language principles that state the behaviour wanted, used to guide a model's critiques, judgements and revisions.

> **Definition — Constitutional AI:** a training method, introduced by Bai and colleagues in 2022, in which a model critiques and revises its own responses, and judges pairs of responses, against a written set of principles. Human oversight enters through the principles rather than through labels on every example.

**Why it matters**

- A written principle turns a vague standard such as "be careful" into something a reviewer, or the model itself, can test a draft against.
- Principles can be reused across prompts, so a team applies the same standards consistently instead of each author remembering them differently.
- The method sits behind how some assistants are trained. A professional who understands it can reason about what those assistants will and will not do, and why.
- The technique has firm limits. A model's judgement of its own draft is only as reliable as the principle it is given and the information it can reach.

---

## Where the Method Came From

### Training an assistant from a written set of principles

The original method was designed to reduce harm without relying on people to label every harmful output. Its two phases use the same ingredients: a short list of principles, a model that can apply them, and a training loop that rewards the revised behaviour.

- **Phase one, supervised critique and revision:** the model drafts a response, critiques it against a principle drawn from the list, revises it, and is then fine-tuned on the revised responses.
- **Phase two, AI preference judgements:** the model compares two responses and says which better fits the principles; a preference model is trained on these judgements and used as a reward for reinforcement learning.
- **Key term — reinforcement learning from AI feedback (RLAIF):** the use of a model's judgements, rather than human judgements, as the training signal for reinforcement learning. Its counterpart, reinforcement learning from human feedback (RLHF), uses human judgements.

**Study card — Bai and colleagues (2022), "Constitutional AI: Harmlessness from AI Feedback" (arXiv)**

- **Design:** the two phases described above, applied to a helpful assistant, with a small set of principles steering every critique and every judgement.
- **Finding:** the assistant trained with AI judgements on harmlessness was preferred by crowdworkers over assistants trained on earlier human harmfulness labels, and it was less harmful at a given level of helpfulness.
- **Significance:** the model supplied most of the feedback for harmlessness, so the quality of the written principles became the main lever of control.
- **Caveat:** the principles were written by people, and the results depend on what those principles say.

**Study card — Lee and colleagues (2024), "RLAIF vs. RLHF: Scaling Reinforcement Learning from Human Feedback with AI Feedback" (ICML 2024)**

- **Design:** the same reinforcement learning pipeline was run with human preference labels replaced by labels from a language model, and the two were compared on summarisation, helpful dialogue and harmless dialogue.
- **Finding:** AI feedback gave performance comparable to human feedback across these tasks. Human raters preferred summaries from the two approaches at equal rates, and the AI-labelled approach outperformed the human-labelled one on harmlessness.
- **Significance:** AI judgements can replace human labels for some kinds of judgement, which is what makes principle-based feedback economical.
- **Caveat:** the comparison covered three task types. It does not show that AI labels are as good for every judgement.

**Study card — Sun and colleagues (2023), "Principle-Driven Self-Alignment of Language Models from Scratch with Minimal Human Supervision" (NeurIPS 2023)**

- **Design:** a base model was guided by 16 generic principles and five in-context examples to generate its own training responses, and was then fine-tuned on them. Human input was limited to fewer than 200 seed prompts, the principles and the examples.
- **Finding:** the resulting assistant, built on a 65-billion-parameter base model, outperformed two earlier assistants on the benchmarks the authors reported.
- **Significance:** a short written set of principles can direct a model's own training data.
- **Caveat:** the benchmarks and the comparison set were chosen by the authors.

**Study card — Huang and colleagues (2024), "Collective Constitutional AI: Aligning a Language Model with Public Input" (FAccT 2024)**

- **Design:** principles were gathered from a representative sample of U.S. adults through an online deliberation platform. A model was trained on this public set and compared with a model trained on principles written by the developers.
- **Finding:** the public-principles model showed lower bias across nine social dimensions, while performing about the same on language, mathematics and helpfulness-harmlessness evaluations.
- **Significance:** who writes the principles changes how the model behaves, so the choice of principle-writers is a design decision.
- **Caveat:** the authors had no direct measure of how closely the model adhered to its principles.

**Anthropic's published constitution (2026)**

- Anthropic published a revised constitution for its Claude models on 22 January 2026.
- The company describes the document as the final authority on the values and character it intends the model to have, and says that other training and instructions should match its letter and spirit.
- The model uses the document to generate synthetic training data, including examples of conversations, responses that fit its values and rankings of possible responses.
- The document favours explained reasoning, so that the model can apply broad principles to new situations. A small set of fixed "hard constraints" covers the highest-stakes behaviours.
- Anthropic states that the model's outputs "might not always adhere" to the constitution's ideals.

**Figure 1.** Milestones in the development of principle-based training and prompting methods.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111','cScale0':'#BCD5EE','cScale1':'#F2F2F2','cScale2':'#D3ECD3','cScale3':'#FFE6A8','cScale4':'#FFFFFF','cScale5':'#E6E6E6','cScaleLabel0':'#000000','cScaleLabel1':'#000000','cScaleLabel2':'#000000','cScaleLabel3':'#000000','cScaleLabel4':'#000000','cScaleLabel5':'#000000'}}}%%
timeline
    title Principle-based training and prompting, selected milestones
    2022 : Bai and colleagues publish Constitutional AI
    2023 : Sun and colleagues publish principle-driven self-alignment
    2023 : Madaan and colleagues publish Self-Refine prompting
    2024 : Lee and colleagues compare AI and human feedback
    2024 : Huang and colleagues publish Collective Constitutional AI
    2026 : Anthropic publishes its revised constitution
```

---

## From the Training Method to the Prompt

The training method runs inside a pipeline that a professional does not control. Prompt-level use borrows its central pattern: the principles are written into the prompt, and the model is asked to apply them to its own draft before the draft is accepted. The phrase "constitutional prompting" is used loosely in practice. In this text it names that prompt-time pattern, and it should not be confused with the training method, which changes the model's weights.

### The critique-and-revise loop

A principle-based prompt usually follows four steps, shown in Figure 3.

1. **Draft** the response from the task and the supplied material.
2. **Critique** the draft against each named principle, and identify the passage that fails.
3. **Revise** only the failing passages.
4. **Re-check** every principle, because a fix for one can break another.

**Study card — Madaan and colleagues (2023), "Self-Refine: Iterative Refinement with Self-Feedback" (NeurIPS 2023)**

- **Design:** a single language model generated an output, wrote feedback on it, and revised it using its own feedback, with no additional training or reinforcement learning. Tasks included dialogue response generation and mathematical reasoning, and models included GPT-3.5 and GPT-4.
- **Finding:** across seven tasks, outputs produced by the feedback-and-revise loop were preferred by humans and by automatic metrics over single-step outputs from the same model.
- **Significance:** the critique-and-revise pattern can be applied with prompts alone, without changing the model.
- **Caveat:** the feedback was produced by the same model that made the draft, and the gains depend on the task.

**Figure 2.** The two phases of constitutional training, from sampled responses to a reinforcement learning reward.

![Figure 2. The two phases of constitutional training, from sampled responses to a reinforcement learning reward](fig-K7-training-pipeline.svg)

**Figure 3.** The prompt-time critique-and-revise loop, with a check of every principle after each revision.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    P["Written principles<br/>each with a reason and a test"]
    D["1. Draft the response<br/>from the task and material"]
    C{"2. Critique the draft<br/>against each principle"}
    V["3. Revise only the<br/>passages that fail"]
    R{"4. Re-check every<br/>principle after revision"}
    A["Accept, and log the<br/>principles and version"]
    H["Human check against<br/>the source material"]
    X["Failure that no principle<br/>names is not caught"]

    P -.-> C
    D ==> C
    C -- "a principle fails" --> V
    V ==> R
    R -- "a principle still fails" --> V
    R -- "all principles pass" --> A ==> H
    C -. "critique asks only<br/>whether the draft is good" .-> X

    class P key
    class D detail
    class C,R key
    class V accent
    class A good
    class H core
    class X caution
```

> **Watch out:** a critique that asks only whether a draft is "good" gives the model no criterion to fail against. The criteria must be named, specific and testable, or the loop will reliably return a draft that reads as acceptable.

**Figure 4.** How the share of criteria met may change across revision rounds, for vague and for checkable principles.

![Figure 4. How the share of criteria met may change across revision rounds, for vague and for checkable principles](fig-K7-revision-curve.svg)

> **Key point:** revision helps most when each round has a specific target. Vague criteria give the model less to correct towards, so later rounds add little.

**Table 1.** The methods in this section compared by where their feedback comes from and when they act.

| Method | Source of feedback | Changes the model's weights | Used by a professional at prompt time |
|---|---|---|---|
| Constitutional AI (2022) | The model, guided by written principles | Yes | No |
| RLAIF and RLHF (2024 comparison) | The model (RLAIF) or people (RLHF) | Yes | No |
| SELF-ALIGN (2023) | The model, guided by principles and examples | Yes | No |
| Self-Refine (2023) | The same model, critiquing its own draft | No | Yes |
| Prompt-time critique and revision | The model, guided by the principles in the prompt | No | Yes |

---

## Writing Principles That Can Be Checked

### What makes a principle usable

A usable principle has four parts, each of which can be checked by someone reading the output.

- **An observable test** — something that can be seen in the text.
- **A scope** — the outputs and situations it governs.
- **A reason** — why the principle exists, so that the model can apply it sensibly to a case the author did not foresee.
- **A worked pass and fail** — one example of compliance and one of failure.

**Table 2.** A vague principle compared with a usable one, part by part.

| Part | Vague principle: "Be accurate" | Usable principle |
|---|---|---|
| Observable test | None; a reviewer must guess what accurate means | Every figure must appear in the supplied policy text; if a figure is missing, the reply says so |
| Scope | Unclear: all content, or only numbers | Any statement about refunds, fees or deadlines |
| Reason | Not given, so edge cases are guessed | Customers make financial decisions on these statements, and an unsupported promise creates a complaint |
| Pass and fail | None written | Pass: "Refunds are available only within the stated window." Fail: "You will receive a full refund." |

> **Remember:** a principle that cannot produce a fail verdict on any realistic draft is a slogan, not a principle.

### Ranking principles and resolving conflicts

Principles conflict. A reply can be clear and complete while also being short, or accurate while also being reassuring. A principle set therefore needs a stated order for the cases where two principles disagree.

**Table 3.** Three kinds of commitment in a principle set, and how each one behaves when it conflicts with another.

| Commitment | Can another commitment override it? | Typical use | How it fails |
|---|---|---|---|
| Hard constraint | No | A small number of outcomes that must never occur, such as disclosing restricted data | Over-broad wording blocks legitimate work |
| Ranked principle | Only by a higher-ranked principle | Standards the organisation weights against each other, such as accuracy over brevity | The ranking is ignored in practice unless it is tested |
| Guideline | Yes, with a recorded reason | Preferences about tone, structure or emphasis | Treated as optional when it was meant to be mandatory |

**Figure 5.** The decision path when two principles give different answers.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    Q1{"Do two principles give<br/>different answers?"}
    N["No conflict:<br/>continue the critique"]
    Q2{"Is one of them a<br/>hard constraint?"}
    H["The hard constraint prevails<br/>and the passage is changed"]
    Q3{"Does the ranking in the<br/>prompt settle the conflict?"}
    R["Apply the higher-ranked principle<br/>and record the trade-off"]
    E["Escalate to the named owner<br/>rather than let the model decide"]

    Q1 -- "no" --> N
    Q1 -- "yes" --> Q2
    Q2 -- "yes" --> H
    Q2 -- "no" --> Q3
    Q3 -- "yes" --> R
    Q3 -- "no" --> E

    class Q1,Q2,Q3 key
    class N detail
    class H caution
    class R good
    class E accent
```

> **Watch out:** writing a ranking into the prompt does not guarantee that the model applies it. Test conflicting cases on purpose, and check that the ranking changes the output in the intended direction.

**Figure 6.** The layers of a principle-based prompt, from fixed constraints to the revision cycle.

![Figure 6. The layers of a principle-based prompt, from fixed constraints to the revision cycle](fig-K7-principle-layers.svg)

> **Example:** a principle "Do not promise an outcome the policy does not guarantee" is ranked above "Be warm in tone". When a warm sentence would imply a refund, the warmth is rewritten, not the policy.

---

## Worked Example and Case Study

### Worked example (illustrative): revising a fee-refund reply

1. **Principles supplied:** (a) every claim about refunds must match the policy text; (b) do not promise an outcome the policy does not guarantee; (c) state how the customer can complain; (d) keep the reply under 150 words.
2. **First draft:** "You will receive a full refund within five days." It is friendly and short.
3. **Critique:** principle (a) fails, because the policy text allows a refund only for cancellations made within a stated window; principle (b) fails for the same reason; principle (c) fails, because the complaint route is missing.
4. **Revision:** the draft states the window, says that refunds depend on the policy conditions, and adds the complaint route. The reply now runs to about 120 words.
5. **Re-check:** all four principles pass against the policy text, which the reviewer confirms by reading it.

**Conclusion:** the loop found three failures that the draft had not revealed to its author, and the revision was checked against the source, not against the model's own impression.

> **Watch out:** the model's re-check can report a pass that the source does not support. The re-check tells a reviewer where to look; it does not replace the reading.

### Case study (illustrative): a benefits-communication team

- **Situation:** a benefits team in an organisation of about 4,000 staff uses an assistant to draft answers to employee questions about pension contributions and leave entitlements.
- **Problem:**
  - Answers were fluent, but some stated contribution rates that had changed the previous year.
  - Some answers implied guarantees about future benefits that the scheme did not promise.
  - Reviewers were checking every answer by hand, which took most of the team's time.
- **Diagnosis:**
  - The prompt contained no explicit criteria, so the model had no reason to check its answers against the current policy text.
  - Reviewers had their own unwritten standards, which were not shared.
- **Actions:**
  1. The team wrote seven principles, each with a reason, a test and a pass and fail example.
  2. Two principles were marked as hard constraints: no future-benefit guarantees, and no figure without a citation to the policy text.
  3. The prompt asked for a draft, a critique against each principle, and a revision, with the policy text supplied in full.
  4. A fixed set of forty past questions, including ones with recent policy changes, was used to test each prompt version.
- **Result (illustrative):** the figures below are illustrative figures for the forty-question test set.

**Table 4.** Before and after the principle-based prompt, on the team's test set (illustrative figures).

| Measure | Unstructured prompt | Principle-based prompt |
|---|---|---|
| Drafts with no factual error against the policy text | 22 of 40 | 33 of 40 |
| Drafts stating a figure without a policy citation | 9 | 1 |
| Reviewer minutes per draft | 11 | 6 |

- The team reported that most remaining errors involved questions the policy text did not cover.
- **Side effects / caveats:** the critique step doubled the number of model calls, and a principle written too broadly began to refuse legitimate answers about early retirement until its scope was narrowed.
- **Lesson:** the value came from making the standards explicit and testable. Once written down, they could be tested, argued over and corrected, which the unwritten standards had never allowed.

---

## Limits of Principle-Based Self-Checking

- **A model judges with its own interpretation.** A principle such as "be fair" is read through the model's reading of fairness, which may differ from the organisation's.
- **Polish is not correctness.** Revision can make a wrong statement read better. The re-check must compare with source material that the model cannot alter.
- **Text in the material can contest the principles.** Instructions embedded in supplied documents can try to override written principles, and a principle written in the prompt does not prevent this on its own.
- **Adherence is hard to measure.** The Collective Constitutional AI authors had no direct metric for how closely a model followed its principles. A prompt team faces the same gap and should measure outcomes against test cases instead.
- **Some principles belong in the system design.** A rule that must never be broken is better enforced by a check in the workflow than by a sentence in the prompt.

---

## Open Questions

- **Whose principles should govern a model?**
  - The public-input study showed that the choice changes behaviour, but there is no agreed method for deciding who should choose.
- **Does self-revision find real errors, or only rephrase them?**
  - The evidence is mixed, and it depends on whether the critique has access to information beyond the model's own draft.
- **How closely does a model adhere to a written principle?**
  - Current methods rely on sampled tests, and the gap between stated principles and observed behaviour is not well measured.
- **Can explained principles generalise to cases their authors did not foresee?**
  - The rationale is that understanding the reason allows better judgement, but the evidence for this in professional tasks is limited.
- **Where should a principle be enforced: in the prompt, in the model, or in the workflow?**
  - Each location has different strengths, and no agreed rule yet tells a professional which to choose.

---

## Summary

- A **constitution** is a short set of natural-language principles that guides a model's critiques and judgements.
- **Constitutional AI** trains a model by having it critique, revise and judge its outputs against written principles; Bai and colleagues introduced it in 2022.
- **RLAIF** uses AI judgements in place of human judgements for reinforcement learning, and Lee and colleagues found it comparable to RLHF on the tasks they tested.
- Public input and developer-written principles produce different models, so the choice of principles is a design decision.
- At prompt time, the method becomes a **critique-and-revise loop**: draft, critique against each named principle, revise, and re-check every principle.
- Self-Refine showed that feedback and revision from the same model can improve outputs without further training, but the feedback is only as good as the criteria.
- A usable principle has an observable test, a scope, a reason and a worked pass and fail.
- **Hard constraints**, **ranked principles** and **guidelines** behave differently under conflict, and the ranking must be tested.
- Principles do not guarantee correctness; revised text still needs checking against source material.

---

## Self-Check

1. Define a constitution in the sense used here, and explain why the word is used for a list of principles.
2. Describe the two phases of the 2022 Constitutional AI method and say where human judgement enters.
3. What does RLAIF replace in RLHF, and what did Lee and colleagues find about its performance on the tasks they tested?
4. Explain why the Collective Constitutional AI study matters for a team that writes its own principles.
5. Name the four steps of the prompt-time critique-and-revise loop, and explain why the re-check is needed.
6. Why does a critique that asks only whether a draft is good tend to fail?
7. Rewrite "Be accurate" as a principle with an observable test, a scope and a reason.
8. Distinguish a hard constraint from a ranked principle and a guideline, using a professional example for each.
9. A reviewer sees a draft that passes every principle on re-check but cites a clause that does not exist. Which step failed, and what should the reviewer do next?
10. Why might a principle written too broadly harm the usefulness of an assistant, and how would you detect that before release?
11. Explain why self-revision by the same model is different from checking against an external source.
12. A team proposes to put every safety rule in the prompt and to skip a workflow check. Identify two risks of that choice.
13. In the 2026 description of Anthropic's constitution, what role do fixed rules play, and what role does explained reasoning play?
14. Design a test set and two measures for judging whether a principle-based prompt is better than an unstructured one.

### Answer Key

1. A constitution here is a short set of plain-language principles used to guide critiques, judgements and revisions. The word signals that the principles are foundational and are applied to every output, not only to a single case.
2. In phase one, the model drafts, critiques each response against a principle, revises it, and is fine-tuned on the revisions, so humans write the principles but the model produces the critiques. In phase two, the model judges which of two responses better fits the principles, a preference model is trained on those judgements, and reinforcement learning uses it as the reward.
3. RLAIF replaces the human preference labels with labels from a language model. Lee and colleagues found comparable performance on summarisation and dialogue tasks, with human raters preferring summaries from both approaches at equal rates, and the AI-labelled approach outperforming on harmlessness.
4. The study showed that principles drawn from public input produced a model with lower measured bias across nine social dimensions than a model trained on developer-written principles, so the choice of principle-writers changes behaviour and should be treated as a design decision.
5. Draft, critique against each named principle, revise the failing passages, and re-check every principle. The re-check is needed because a revision that fixes one principle can break another.
6. Without named criteria, the model has nothing specific to fail against, so it tends to confirm that the draft is acceptable. Specific, testable criteria give the critique something to find.
7. For example: "Every figure in a reply must appear in the supplied policy text; if a figure is absent, the reply must say so, because customers make financial decisions on these figures." The test is observable, the scope is figures, and the reason explains the stake.
8. A hard constraint cannot be overridden, such as never disclosing restricted client data. A ranked principle yields only to a higher-ranked principle, such as accuracy over brevity in a benefits reply. A guideline can be overridden with a recorded reason, such as a preferred tone for internal emails.
9. The re-check failed, because the citation was not compared with the source. The reviewer should verify the clause against the policy text, record the failure, and add a test case so the principle catches this error in future.
10. A broad principle can cause the assistant to refuse legitimate questions. Detect this by testing a set of valid edge cases, such as early retirement questions in a benefits setting, before release, and by monitoring refusals in use.
11. A model that checks its draft against its own impression can reproduce the same error. An external source, such as the policy text or a database, gives a check that the model cannot alter.
12. Two risks: the prompt may be overridden by instructions in supplied material, and the model's interpretation of the rules may drift or be unreliable. A workflow check, such as a fixed validation step or a human review, provides a control that does not depend on the model's compliance.
13. The document uses a small set of fixed hard constraints for the highest-stakes behaviours, and it relies on explained reasoning for everything else, so the model can apply broad principles to new situations.
14. Use a fixed set of realistic and edge-case questions, with some drawn from recent policy changes, and compare the two prompts on the same set. Measure the share of drafts that pass reviewer-applied checks, and the rate of unsupported claims found against the source. Repeat runs to see the spread.

---

## Glossary

| Term | Meaning |
|---|---|
| Constitution | A short set of natural-language principles that guides a model's critiques and judgements. |
| Constitutional AI | A training method in which a model critiques, revises and judges its outputs against written principles. |
| Critique-and-revise loop | A cycle of drafting, critiquing against named principles, revising and re-checking. |
| Fine-tuning | Further training of a model on a chosen set of examples. |
| Hard constraint | A fixed commitment that no other principle can override. |
| Preference model | A model trained to predict which of two responses people or principles would prefer. |
| Ranked principle | A principle that yields only to a higher-ranked principle when the two conflict. |
| Reinforcement learning | Training that adjusts a model to maximise a reward signal. |
| RLAIF | Reinforcement learning from AI feedback, using model judgements as the training signal. |
| RLHF | Reinforcement learning from human feedback, using human judgements as the training signal. |
| Self-Refine | A method in which one model generates feedback on its own output and revises it. |
| Synthetic training data | Examples generated by a model for training, rather than collected from people. |
