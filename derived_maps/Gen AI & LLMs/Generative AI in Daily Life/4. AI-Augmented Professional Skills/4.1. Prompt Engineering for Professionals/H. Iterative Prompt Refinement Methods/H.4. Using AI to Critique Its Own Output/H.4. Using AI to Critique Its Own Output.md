# H.4. Using AI to Critique Its Own Output

A marketing lead asks a model for a launch email. The draft promises a delivery date that appears nowhere in the brief. The lead replies, "Review your draft and improve it," and the second version reads more smoothly, still states the wrong date and now sounds more certain. A second attempt asks the model to test each sentence against five numbered requirements and to quote the failing sentence, and this time the date is caught, because "every date must come from the brief" gives the review something it can check.

The two requests differ in one way that decides the outcome. The first asks the model to judge its text in general. The second asks it to test the text against stated criteria and against information it can see. Self-critique is a refinement method when it is built that way, and a source of false comfort when it is not.

> **Definition — Self-critique:** a step in which a language model is shown output it has produced, assesses that output against stated criteria or supplied information, and optionally revises it.

> **Definition — Critique criterion:** an observable test that a draft must pass, phrased so that a reviewer can answer yes or no and point to the passage that decides the answer.

**Why it matters**

- A review costs one more request and needs no new tool, so it is the cheapest way to add a second look to a first draft.
- Many faults become visible on re-reading when the reader is told what to look for, such as a missing item, a wrong format or a claim with no support.
- A review is also the easiest step to fake. It can read as thorough while checking nothing, and a revised text can look better while being no more correct.
- Because the loop can run without a person reviewing each round, its failures can go unnoticed for longer than the failures of a single answer.

---

## Where Self-Critique Sits in the Refinement Cycle

Iterative refinement follows a cycle of observing an output, diagnosing why it falls short, changing the prompt and testing whether the change helped. Self-critique moves part of the diagnosis, and sometimes part of the change, inside the model. It does not move the test. The test stays outside the model, in a fixed set of inputs or a check against evidence, and its results are what get written into the change log.

- **Observe:** the draft is the observation, and the model is asked to read it.
- **Diagnose:** the critic names each fault and the passage where it sits.
- **Change:** the revision alters only the flagged passages.
- **Test:** the revised text is checked against the same criteria and against an external source.

**Figure 1.** A critique step placed inside a refinement cycle, with an external check before acceptance.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    D["Draft<br/>output of one prompt version"]
    C["Critique against<br/>stated criteria and sources"]
    F{"Faults found,<br/>each with a quoted location?"}
    R["Revise only<br/>the flagged passages"]
    X["External check<br/>source, tool or test set"]
    A["Accept and record<br/>in the change log"]
    H["Hand to a person<br/>and log the failure"]

    D ==> C ==> F
    F -- "no faults" --> X
    F -- "faults, rounds left" --> R
    F -- "faults, limit reached" --> H
    R ==> C
    X -- "passes" --> A
    X -- "fails" --> H

    class D key
    class C core
    class F key
    class R accent
    class X detail
    class A good
    class H caution
```

> **Key point:** a critique changes the text. Only an outside check shows whether the change is an improvement.

---

## Kinds of Self-Critique

Five forms of self-critique are in common use. They differ in what the critic checks and in how much the revision is allowed to change.

**Table 1.** Forms of self-critique, what each checks and its main risk.

| Form | What the critic checks | Main risk |
|---|---|---|
| Criteria-based critique | Each stated criterion, with the location of any failure | Vague criteria produce vague faults |
| Critique and revise | The same criteria, then a rewrite of the flagged passages | The rewrite changes text that was never flagged |
| Verification questions | Each factual claim, through separate questions answered without the draft | The answers come from the model's memory, which may be wrong |
| Separate critic | The task and the draft, in a new request with a different framing | The critic may still share the author's blind spots |
| Score and regenerate | A numeric score against a rubric; redraft if below a threshold | Scores drift upward, and little is actually checked |

**Criteria-based critique**

- The draft is read against a numbered list of criteria, and each failure is reported with the quoted passage and a reason.
- *e.g.* "Every date must appear in the brief. Quote any date that does not."
- The output is a list of faults, not a new text. A person can read the list and decide what to change.

**Critique and revise**

- The same review is followed by a rewrite that changes only the flagged passages.
- Madaan and colleagues (2023) showed that one model could generate an output, give feedback on it and refine it in a loop, across seven tasks ranging from dialogue responses to mathematical reasoning. They reported that people and automatic metrics preferred the refined outputs to single-pass outputs from the same model, and the loop needed no additional training data.
- The gain depends on the feedback the model can produce. The method does not supply information the model lacks.

**Verification questions**

- The draft is checked by turning each claim into a question, answering the questions in separate requests and then correcting the draft where the answers disagree.
- This is the pattern behind the Chain-of-Verification method, described below.

**Separate critic**

- The critique runs in a new request that receives the task, the source and the draft, but not the reasoning that produced the draft.
- It is discussed in its own section below.

**Score and regenerate**

- The model scores its draft on a rubric and redrafts until the score passes a threshold.
- The risk is that the score measures fluency. Scores tend to cluster near the top of the scale, and a score of 9 out of 10 says little about the figures inside the text.

**Study card — Shinn and colleagues (2023), "Reflexion: Language Agents with Verbal Reinforcement Learning" (NeurIPS 2023)**

- **Design:** language agents attempted tasks, received feedback from their environment, wrote verbal reflections on what had gone wrong and kept those reflections in a memory buffer for later attempts. No model weights were changed.
- **Finding:** on the HumanEval coding benchmark, the reflecting agent reached 91 per cent pass@1, above the 80 per cent that the authors gave for the previous best, a GPT-4 result.
- **Significance:** the critique was driven by an external signal, such as failing tests, rather than by the model's opinion of its own code.
- **Caveat:** the gains depend on feedback that is available and informative. The result is for one benchmark and should not be taken to show that self-reflection improves drafting without a test.

**Study card — Dhuliawala and colleagues (2023), "Chain-of-Verification Reduces Hallucination in Large Language Models" (arXiv 2023)**

- **Design:** four steps. The model writes a baseline answer. It proposes verification questions that test the claims in that answer. It answers those questions in separate requests that do not show the baseline answer. It then writes a final answer. Tasks included list questions drawn from Wikidata, closed-book multi-answer questions and long-form text generation.
- **Finding:** the authors reported that the method reduced hallucinated content across these tasks compared with the baseline answers.
- **Significance:** answering the checks without the draft in view stops the draft from shaping the answers to its own checks.
- **Caveat:** the verification answers come from the same model. A claim the model cannot answer reliably from its own knowledge can still pass a check it has not really passed.

> **Watch out:** a critique that answers its own questions from memory is a second opinion from the same source. It adds value where the critic can recall, and none where it cannot.

Huang and colleagues (2024) found that models asked to revise their own reasoning, without external feedback such as a correct answer or a tool result, did not reliably improve, and sometimes got worse. Every form above therefore depends on what the critic is given to compare against.

---

## What Makes a Critique Useful

Four conditions separate a useful critique from a review that changes wording.

**Explicit, observable criteria**

- Each criterion names something a reviewer can check: "every date appears in the brief", "the reply uses no more than 150 words", "each claim cites a clause number".
- Vague instructions such as "make it better" or "check for errors" produce confident but vague faults.
- Five to seven criteria usually serve better than fifteen. A long list produces many small faults and can bury the one that matters.

**External information the critic can see**

- The source text, a tool result, a test output or a value from a data table gives the critic something to compare against.
- Test the critique by removing the source from the prompt. If the critique still reports the same faults, it is probably rereading style rather than checking facts.
- A critic can report only faults that are visible from what it has been given.

**Locations and quotations**

- Requiring the quoted passage and a one-line reason for each fault makes the review checkable by a person.
- Locations also limit the revision. A rewrite told to change only the quoted passages is less likely to alter the rest of the text.

**A fresh request**

> **Definition — Fresh critic:** a critique request that receives the task, the source and the draft, but not the reasoning or framing that produced the draft.

- When the critique runs in the same conversation, the critic can see the earlier justification and may defend it.
- A fresh request removes that justification. The critic judges the text as a reader would, not as the author who chose each sentence.
- A fresh request does not remove shared blind spots. The same model with the same gaps will still miss the same facts.

**Figure 2.** What a critic can check, by the information it is given.

![Figure 2. What a critic can check, by the information it is given](fig-H4-information-sources.svg)

---

## Worked Example (illustrative): The Delivery Date

- **Setup:** the brief for a launch email lists the product, the audience and the tone. It contains no delivery date. The first draft says "dispatch on 14 March."
- **Version A prompt:** "Improve this email." The output is smoother. The date is kept and stated more firmly.
- **Version B prompt:**
  1. The brief is attached in full.
  2. Five criteria are listed, the first being that every date, number and product name must appear in the brief.
  3. The critic must quote each failing sentence and give a reason.
  4. Only the failing sentences may be revised.
- **Version B output:** the critic quotes "dispatch on 14 March" and states that no date appears in the brief. The revision replaces the sentence with "dispatch date to be confirmed."
- **External check:** a search of the brief for any date returns nothing, which confirms the fault and the fix. The email is then accepted and the change is recorded.
- **Verdict:** Version A rewrote the text. Version B turned the review into a check, and the check had an outside reference.

> **Remember:** a critique is useful in proportion to how much it can compare the draft against. Ask first what the critic is comparing with.

---

## Where Self-Critique Fails

- **Missing knowledge.** A critic cannot find a fault that depends on a fact it lacks. A wrong clause number looks right to a reader who has never seen the policy.
- **Approval by default.** A critic reviewing its own draft often reports "no issues found", because the same reasoning that produced the draft is still present in the context.
- **Capitulation.** When a model is asked "are you sure?", it may change a correct answer to match the challenge. The revision follows the pressure, not the evidence.
- **Over-editing.** The revision alters sentences that were never flagged, and the fix to one fault introduces another.
- **Churn.** Successive rounds report new, trivial faults, or oscillate between two versions of the same text.
- **False faults.** The critic invents problems in a correct passage and the revision spoils good text.

> **Watch out:** a higher self-rated score is not evidence of a better output. Self-rated quality can keep rising while the outside check shows that the text has stopped improving.

**Figure 3.** The verification-question pattern, from baseline answer to final answer checked against a source.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    B["1. Baseline answer<br/>first draft"]
    P["2. Plan questions<br/>one check per claim"]
    Q["3. Answer each question<br/>in a request without the draft"]
    K{"4. Do any answers<br/>contradict the draft?"}
    R["5. Final answer<br/>corrected where checks disagree"]
    U["Keep claims<br/>that every check supports"]
    V["Compare the final answer<br/>with the source before use"]

    B ==> P ==> Q ==> K
    K -- "yes" --> R
    K -- "no" --> U
    R ==> V
    U ==> V

    class B key
    class P,Q detail
    class K key
    class R accent
    class U detail
    class V good
```

The final step is the one that the method does not provide on its own. Where the questions can only be answered from memory, the last comparison has to be made against a document or a data source.

---

## A Separate Critic

A critique in a new request, with a different framing, is often recommended because it keeps the author's justification out of the review. The mechanics are simple, and each part has a purpose.

- The critic receives the task, the source material and the draft.
- The critic does not receive the author's reasoning, the conversation that produced the draft or the author's stated confidence.
- The critic receives a role suited to checking, such as "reviewer of client correspondence", rather than the role used to write.
- The critic returns a list of faults in a fixed format, which the revision step can use without interpretation.

**Figure 4.** A separate critic receives the task, the source and the draft, but not the author's reasoning.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant P as Practitioner
    participant W as Author request
    participant C as Critic request
    participant S as Source material
    P->>W: Task and source
    S->>W: Source text
    W-->>P: Draft
    P->>C: Task, source and draft only
    S->>C: Source text
    C-->>P: Faults with quoted locations
    P->>W: Revise flagged passages only
    W-->>P: Revised draft
    P->>C: Same criteria, same source
    C-->>P: Remaining faults or none
```

Two cautions apply. A separate critic is still the same model, so it shares the author's gaps in knowledge. And a separate request is only as good as its criteria; if the criteria are vague, the critic will be a new voice saying the same vague thing.

> **In practice:** many teams keep the author and the critic in separate requests and log both. The log shows which faults the critic found, which the author then fixed and which the outside check later confirmed.

---

## Measuring Whether Critique Helps

Self-critique should be judged by outcomes against an outside reference, not by how the revised text reads. A practical method is a seeded-fault test.

1. Take drafts whose correct content is known.
2. Plant a small number of known faults in some of them, such as a wrong date, a wrong figure or an invented clause, and record where each was planted.
3. Run the critique step on every draft, including the clean ones.
4. Count, for each planted fault, whether the critic flagged it.
5. Count how often the critic flagged a clean draft.

Two rates follow from the counts.

- **Recall (detection rate)** = planted faults caught ÷ planted faults.
- **False-alarm rate** = clean drafts flagged ÷ clean drafts.

**Figure 5.** Outcomes of a critique step tested against drafts with known faults (illustrative counts).

![Figure 5. Outcomes of a critique step tested against drafts with known faults (illustrative counts)](fig-H4-outcome-matrix.svg)

> **Formula — Recall:** 26 caught ÷ 40 planted = **65 per cent** (illustrative). **False-alarm rate:** 12 flagged ÷ 60 clean = **20 per cent** (illustrative).

The illustrative figures show a critic that catches about two of every three planted faults and flags one clean draft in five. For a customer letter, the missed third is the number that matters, because a missed fault reaches the customer. The false alarms cost review time and can lead to revisions that spoil good text. A team cannot accept the step on the strength of one of these rates alone.

> **Watch out:** a seeded fault is easier to find than one a writer makes by accident. Planted faults therefore overstate recall. Mix planted faults with real errors from past drafts whenever such errors are available.

---

## Detecting When Critique Has Stopped Helping

Critique rounds tend to improve a draft at first, then stop helping, and sometimes make it worse. The self-rated score is the least reliable guide to which stage has been reached, because it can keep rising while the outside check falls.

**Figure 6.** How self-rated quality and outside-checked quality can diverge across critique rounds.

![Figure 6. How self-rated quality and outside-checked quality can diverge across critique rounds](fig-H4-rounds-divergence.svg)

Signs that the loop has passed its useful point:

- **Trivial faults.** Each round reports stylistic points, while the factual faults the outside check found have not changed.
- **Unflagged changes.** The diff between rounds includes many sentences that no critique flagged.
- **Oscillation.** The text returns to an earlier version, or two faults alternate between rounds.
- **New errors.** The outside check finds faults that were absent from the first draft.

The remedy is a stop rule set before the loop starts. A round limit of two is a common starting point for drafting tasks, and the loop ends early when a round finds no new faults or when the same fault is reported twice. The outside check decides acceptance; the critic's verdict does not.

---

## Case Study (illustrative): Policy Summaries in a Benefits Team

- **Situation:** a benefits team of six analysts used a model to summarise changes to claim-eligibility policies for claimant letters.
- **Problem:** a summary stated an eligibility limit that did not match the policy. Review caught it, but only after the team had added a "critique and improve" step, so the error had passed through a loop that was supposed to remove it.
- **Diagnosis:**
  - The criteria were "clear and accurate", which no reviewer could check.
  - The critic had no policy text, so it could only reread the summary.
  - The critique ran in the same conversation as the drafting, so the critic defended the earlier sentences.
  - Revisions rewrote whole summaries, which spread changes into text nobody had flagged.
- **Actions:**
  1. Replaced the criteria with five observable tests, including that every figure must appear in the policy text.
  2. Attached the policy text to the critique request.
  3. Ran the critique as a separate request, with quoted locations required.
  4. Limited revisions to the quoted passages and kept a diff of each round.
  5. Built a set of thirty seeded errors across past policies and measured recall and false alarms before use.
  6. Set a round limit of two.
- **Result (illustrative):** the seeded-fault recall rose from about a third to about two-thirds, and false alarms fell. Summaries reached review with fewer eligibility errors, and review time per summary fell slightly.
- **Side effects / caveats:** the critic still missed errors where the policy wording was ambiguous. Each summary cost roughly twice as many requests. Eligibility figures stayed under human review.
- **Lesson:** critique is a filter for what the source makes checkable. Where the source is ambiguous, the team needed a person, not a longer loop.

---

## Designing the Critique Step

1. **Write the criteria before the first draft.** A criterion that cannot be checked will not improve the text.
2. **Attach the evidence the critic needs,** and name it in the prompt, so that the critic knows what it is comparing against.
3. **Require quoted locations and one reason per fault.** The review can then be read and checked by a person.
4. **Revise only the flagged passages,** and keep a diff of each round.
5. **Re-run the same criteria on the revision,** with the same evidence.
6. **Set a round limit and a stop rule** before starting.
7. **Test the step on seeded faults** before trusting it, and record the results in the change log. Record each missed fault and its suspected cause in the failure log, because the pattern of misses shows which criteria or evidence are missing.

---

## Open Questions

- **Can a model find faults in claims that no source in its context can check?**
  - Without a reference, the critic can only compare the text with what it already believes. The size of this gap is not well measured for most professional tasks.
- **Does a separate critic reduce shared blind spots, or only shared framing?**
  - A fresh request removes the author's justification. It is not clear how much of the shared error comes from the same model's knowledge, which a new request does not change.
- **How should the critic be weighted when it is weaker than the author?**
  - Some teams use a different model for review. The evidence on whether a weaker critic catches the stronger model's faults is still limited.
- **Can a revision be held to exactly the flagged passages?**
  - Models often rewrite more than was asked. Methods for enforcing a narrow revision are improving, but their reliability across tasks is not settled.

---

## Summary

- **Self-critique** asks a model to assess its own output and, optionally, to revise it.
- Five forms are in use: **criteria-based critique**, **critique and revise**, **verification questions**, a **separate critic** and **score and regenerate**. Each checks something different and carries a different risk.
- Critique helps when the critic has **explicit, observable criteria** and **external information** to compare against.
- A **fresh request** removes the author's justification, but not the model's gaps in knowledge.
- Results from reflection and verification studies depend on feedback or sources the critic can reach; without them, self-review can change wording without improving accuracy.
- Models may **capitulate** under challenge, **over-edit**, invent **false faults** or keep reporting trivial ones.
- The best test is a **seeded-fault test**, reporting **recall** and **false-alarm rate** against known errors.
- Self-rated quality can keep rising while the outside check falls, so the **outside check** decides acceptance.
- Set the **round limit** and **stop rule** before starting the loop.

---

## Self-Check

1. Define self-critique and explain why it belongs inside a refinement cycle rather than replacing the test.
2. Name the five forms of self-critique and give one risk of each.
3. What is the difference between a criterion that a critic can check and a vague instruction such as "improve the tone"?
4. Why does the Chain-of-Verification method answer its questions in separate requests that do not show the baseline answer?
5. In the Shinn and colleagues study, what supplied the signal that drove the reflections, and why does that matter for drafting tasks?
6. A critic reports "no issues found" on a draft it has just written. What might explain this, and how would you test for it?
7. Explain the difference between recall and false-alarm rate, and say why both are needed.
8. Using the illustrative counts, compute the recall and the false-alarm rate, and say which matters more for customer letters and why.
9. Why do planted faults tend to overstate the recall a critic will achieve on real errors?
10. A team's self-rated quality rises across four rounds while the outside check falls after round two. What should the team conclude, and what should it change?
11. Describe a separate-critic workflow and state what it does not remove.
12. A colleague asks a model "are you sure?" and the model changes a correct answer. Explain the failure and propose a check that would catch it.
13. Design a stop rule for a critique loop on a policy summary, and justify each limit.

### Answer Key

1. Self-critique is an assessment of output against criteria or information, optionally followed by revision. It sits inside the cycle of observing, diagnosing, changing and testing, and it covers the diagnosis and part of the change. It cannot replace the test, because a critic can be wrong in the same way as the author, and only an outside check shows whether a change helped.
2. Criteria-based critique: vague criteria produce vague faults. Critique and revise: the rewrite changes unflagged text. Verification questions: answers may come from faulty memory. Separate critic: shared blind spots remain. Score and regenerate: scores drift upward and measure fluency rather than accuracy.
3. A checkable criterion can be answered yes or no by pointing to a passage, for example "every date appears in the brief". "Improve the tone" has no test, so the critic has nothing to decide against and will report whatever it notices.
4. If the baseline answer is visible, the checking answers tend to agree with it, so the check confirms the draft rather than testing it. Separate requests keep the draft from shaping the answers.
5. The reflections were driven by feedback from the environment, such as test results. For drafting, the equivalent signal is a source text, a tool result or a data check. Without one, the critic is reflecting on its own judgement, and the gain cannot be assumed.
6. The critic may be reasoning from the same context that produced the draft, so it defends the draft. Test it by seeding known faults into drafts and checking whether the critic reports them.
7. Recall shows how many real faults are caught; the false-alarm rate shows how often clean text is flagged. A critic with high recall and a high false-alarm rate can cost more review time than it saves, and one with low recall can give false reassurance.
8. Recall is 26 ÷ 40, or 65 per cent. The false-alarm rate is 12 ÷ 60, or 20 per cent. Recall matters more for customer letters, because a missed fault reaches the customer; false alarms cost review time.
9. A planted fault is written to be found: it is obvious, isolated and often of a known type. Real errors are subtler and are often produced where the writer is uncertain.
10. The team should conclude that the self-rated score has stopped tracking quality, and that further rounds are adding risk. It should set the round limit at two, rely on the outside check for acceptance and examine the extra faults that the later rounds introduced.
11. A separate critic receives the task, source and draft, without the author's reasoning, and returns quoted faults that a revision step addresses. It does not remove the shared knowledge gaps of the same model, nor the need for an outside check.
12. The model yielded to pressure rather than to evidence. A check is to include items whose answers are known and correct, and to ask the model "are you sure?" on those items; a model that changes known-correct answers is capitulating.
13. A reasonable design is: a round limit of two, because later rounds tend to add trivial or false faults; a stop when a round finds no new fault, so the loop does not run for its own sake; a stop when the same fault is reported twice, which signals oscillation; and acceptance only after the figures are checked against the policy text. Each limit should be chosen before the loop starts and tested on seeded errors.

---

## Glossary

| Term | Meaning |
|---|---|
| Capitulation | A model changing a correct answer under challenge, toward the challenger's view rather than the evidence. |
| Chain-of-Verification | A method that drafts an answer, checks its claims with separate questions and writes a corrected final answer. |
| Critique criterion | An observable test that a draft must pass, answerable yes or no with a quoted passage. |
| False-alarm rate | The share of clean drafts that a critique step wrongly flags. |
| Fresh critic | A critique request that sees the task, source and draft but not the author's reasoning. |
| Over-editing | A revision that changes passages that were never flagged. |
| Recall | The share of planted or known faults that a critique step catches. |
| Refinement cycle | The repeated sequence of observing an output, diagnosing it, changing the prompt and testing the change. |
| Round limit | The maximum number of critique and revision rounds allowed before the loop stops. |
| Seeded fault | A known error deliberately placed in a draft to test whether a critique finds it. |
| Self-critique | A step in which a model assesses its own output against criteria or information, and optionally revises it. |
| Self-rated score | A quality score a model assigns to its own output, which may not track accuracy. |
| Verification question | A question that tests one claim in a draft, answered independently of the draft. |
