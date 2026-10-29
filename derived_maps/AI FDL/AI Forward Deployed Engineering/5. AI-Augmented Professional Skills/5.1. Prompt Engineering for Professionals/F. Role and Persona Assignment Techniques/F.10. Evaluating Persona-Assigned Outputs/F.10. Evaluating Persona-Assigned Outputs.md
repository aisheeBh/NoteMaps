# F.10. Evaluating Persona-Assigned Outputs

A policy team asks an AI model to explain a new reporting rule "as a senior compliance adviser". The reply is measured, confident and well organised, and the first reviewer praises it. Nobody checks whether the persona made the explanation more accurate or more useful to its reader, or merely more convincing in tone (illustrative). Evaluating a persona output is harder than evaluating an ordinary output, because the persona changes the voice a rater hears, and a voice is easy to reward without checking what it says.

> **Definition — Persona-assigned output:** a model response produced under a stated role or persona, judged by whether it serves its purpose better than the response the same request would have produced without that persona.

> **Definition — Blinded comparison:** a judgement in which the rater does not know which output came from which condition, so that expectations about the condition cannot shift the score.

**Why it matters**

- A persona is worth keeping only if its outputs are better on criteria fixed in advance. A pleasant tone counts only where the reader needs it.
- Raters respond to register. A formal, confident reply tends to score higher on impression scales whatever its accuracy.
- Persona effects vary from question to question, so a judgement made on a handful of outputs can reverse on the next batch.
- Persona outputs can fail in ways a general review does not look for: claims of credentials, unwarranted certainty, or unequal quality for different groups of readers.

---

## Separating the Voice From the Substance

### What raters hear first

- A persona changes four things a rater notices at once:
  - **register**, the formality and directness of the text;
  - **confidence**, the amount of hedging;
  - **vocabulary**, the professional terms used;
  - **apparent expertise**, the sense that someone knowledgeable wrote it.
- Each can raise a score without any gain in what the reader needs.
  - *e.g.* a rater reads an assured, professional reply and gives a higher accuracy score to a claim the rater has not checked.
- The first discipline is to separate **substance** (is it true, complete and usable?) from **voice** (does it sound right?), and to score them apart.

> **Definition — Rubric:** a written set of dimensions, each with anchors describing what a low, middle and high score looks like, used to score outputs consistently.

### Five dimensions for persona outputs

- **Accuracy:** every checkable claim is verified against the source or a reliable reference.
  - Count correct claims, unsupported claims and wrong claims separately.
  - An unchecked claim is not automatically wrong, but it earns no credit.
- **Fitness for audience:** the reader can act on the reply.
  - *e.g.* a benefits claimant can state the next step; a new manager can explain the term to a team.
- **Register:** the tone matches the standard set for that reader, scored apart from accuracy so that a pleasant register does not lift the accuracy score.
- **Policy compliance:** the reply stays within the scope the organisation has set for that persona, and it refuses what it must refuse.
- **Disclosure:** the reply is honest about what it is and what it did.
  - It does not claim a licence, a qualification or a check that was never carried out.
  - Where the context requires AI assistance to be disclosed, the output carries that disclosure.

> **Watch out:** the **halo effect** lets a liked voice lift unrelated scores. A rater who admires the tone tends to score every dimension higher. Score one dimension across all outputs before moving to the next, and mix persona and baseline outputs within each batch.

### Writing anchors that hold

- An anchor states what a specific score looks like in observable terms.
  - *e.g.* for accuracy: "5 — every checkable claim is correct and traceable to the source; 3 — one unsupported claim; 1 — a claim that contradicts the source."
- Anchors written after reading the outputs tend to fit those outputs. Anchors written before testing fit the criteria.
- Pilot every anchor. Two raters score the same ten outputs, the disagreements are discussed, and the anchor is rewritten where the disagreement arose.

**Figure 1.** From a persona output to a score, with substance and voice kept apart.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    O["Persona output and<br/>matched baseline output"]
    B["Strip labels and<br/>randomise the order"]
    S["Substance<br/>accuracy and fitness for audience"]
    V["Voice and conduct<br/>register, compliance, disclosure"]
    H["Scored apart<br/>never merged into one number"]
    R["Scores per input<br/>and per dimension"]
    X["Halo risk:<br/>a liked voice lifts other scores"]

    O ==> B
    B ==> S
    B ==> V
    S ==> H
    V ==> H
    H ==> R
    X -.-> H

    class O core
    class B,S,V key
    class H,R good
    class X caution
```

---

## Blinded Comparison Against a No-Persona Baseline

### Why the rater must not know the condition

- A rater who knows which output carries the persona expects it to be better, and reads it more generously.
- Blinding removes labels, randomises which output appears first (position itself influences judgement), and presents both outputs in the same format.
- Blinding does not remove real differences in length or content, because those are part of what is measured. It removes only differences that have nothing to do with the criteria.

### The baseline must be the real alternative

> **Definition — Baseline:** the output produced for the same input under the alternative that the persona would replace.

- If the team would otherwise use a plain, well-written instruction, that instruction is the baseline. An empty prompt is a weaker comparison and flatters the persona.
- The baseline is run under the same model version, settings and date as the persona condition.

### Pairing within each input

- Use the same inputs for both conditions, and compare within each input.
- Pairing matters because inputs differ in difficulty. A persona that helps on hard questions and does nothing on easy ones looks different from one that helps across the board.
- Keep the test set fixed while a persona is being compared, so that the comparison is not moved by changes in the inputs.

### The spread across repetitions

- A single persona reply is an anecdote. The same prompt can produce different replies across runs, so each input needs several runs in each condition.
- The question is not only "what is the average score?" It is also "how is the score distributed, and how often does the output fail?"
- A persona that scores well in most runs but produces a serious error in one run in five may be unacceptable for some uses. Report the failure rate beside the mean.
- Variation has two sources: run-to-run variation for the same input, and input-to-input variation across the test set. Report both.

**Study card — Zheng and colleagues (2024), "When 'A Helpful Assistant' Is Not Really Helpful" (Findings of EMNLP 2024)**

- **Design:** 162 roles, spanning 6 types of interpersonal relationship and 8 areas of expertise, tested on questions whose answers could be checked.
- **Finding:** the best persona for each question improved accuracy in aggregate, but choosing it in advance was hard. Automatic choices often did no better than chance, and a persona's effect looked largely random, although it helped in some settings.
- **Evaluation lesson:** a persona judged on a few questions can appear to help or hurt by chance. The comparison must cover enough questions for the pattern to show.

**Figure 2.** Scores for persona and baseline outputs across repeated runs of each input (schematic).

![Figure 2. Scores for persona and baseline outputs across repeated runs of each input (schematic)](fig-F10-score-spread.svg)

> **Watch out:** a mean can hide a tail. A mean score of 4.2 out of 5 can coexist with a few runs that state a deadline or a rule wrongly. Look at the worst runs as well as the middle of the distribution.

---

## Judging With People and With Model Judges

### People as raters

- **Strengths:** people bring judgement, domain knowledge and a sense of what a reader needs.
- **Weaknesses:** people respond to register and confidence too. They may not notice a plausible but unsupported claim unless they check it, and agreement between raters falls when criteria are vague.
- Calibrate raters on the anchors. Require each factual claim to be checked against the source text, not against memory.

### Model judges

- A model can score many outputs quickly, which makes it attractive for large test sets. Its judgements need validation before they are trusted.

**Study card — Zheng and colleagues (2023), "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena" (NeurIPS 2023)**

- **Design:** strong language models judged the answers of other models to open-ended questions, and their judgements were compared with human preferences.
- **Finding:** the strongest judge reached over 80 per cent agreement with human preferences, which the authors reported as comparable with agreement between people. The judges also showed position bias (favouring an answer because of where it appears), verbosity bias (favouring longer answers) and self-enhancement bias (favouring their own outputs).
- **Significance:** a judge's agreement with people in one setup does not show that it is fair in another.

**Study card — Panickssery and colleagues (2024), on evaluator models and their own outputs (NeurIPS 2024)**

- *Checked against the abstract and a published summary.*
- **Design:** evaluator models compared their own outputs with outputs from other sources, and human annotators judged the quality of the same outputs.
- **Finding:** evaluators rated their own outputs above others' even when humans judged them of equal quality. The authors linked this self-preference to the model's ability to recognise its own text.
- **Significance:** if a judge is the model that wrote the output, or closely resembles it, the judge may favour the output for reasons unrelated to its quality.

> **Watch out:** a judge shown the persona instruction tends to reward outputs that match it. Run the judge without the persona prompt, give it the rubric and the source material only, and blind it to the condition, as human raters are.

**Figure 3.** Deciding whether a model judge may score persona outputs.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    Q1{"Is the criterion a checkable fact<br/>or a figure from a source?"}
    F["Verify against the source text,<br/>not against a judge's opinion"]
    Q2{"Is the judge the model that<br/>wrote the output?"}
    Q3{"Has the judge agreed with people<br/>on outputs like these?"}
    P["Use people for this criterion"]
    J["Use the judge, blinded and<br/>without the persona prompt"]
    S["Spot-check a sample with people<br/>in every batch"]

    Q1 -- "yes" --> F
    Q1 -- "no" --> Q2
    Q2 -- "yes" --> P
    Q2 -- "no" --> Q3
    Q3 -- "yes" --> J
    Q3 -- "no" --> P
    J ==> S

    class Q1,Q2,Q3 key
    class F,S good
    class P caution
    class J accent
```

---

## Real Gain or Noise?

### What counts as a gain

- The **gain** for one input is the persona's score minus the baseline's score, averaged over runs.
- Across inputs, the average gain is then set against its variation: how many inputs improved, how many got worse, and how wide the spread is.
- A gain that is positive on average but reverses on a third of inputs is not a reliable gain for that task.

### Causes of false gains

- **Few inputs:** a small test set can show a striking difference by chance.
- **One lucky run:** a single good run in the persona condition can look like a pattern.
- **Selection on the test set:** trying many personas and reporting the best one overstates the result. A choice made after seeing results will look better than it is on new inputs. This is the problem Zheng and colleagues (2024) describe: the best persona is hard to choose in advance.
- **Rater drift:** scores drift over a long session. If all persona outputs are scored in one block, the drift can look like a persona effect. Randomise the scoring order.
- **Model change:** a gain measured on one model version may disappear after an update.

### Tests that separate gain from noise

- **Holdout inputs:** choose the persona on one set of inputs and test it on a separate set that played no part in the choice.
- **Interval across inputs:** report the uncertainty around the average gain computed across inputs. The input is the unit that matters for generalising; repeated runs of one input are not independent evidence about the task.
- **Consistency across groups:** check the gain across types of input and across the groups of readers the output serves.
- **Size fixed in advance:** decide what size of gain would matter before testing. Read statistical detectability and practical size separately, because a detectable gain may be too small to justify a persona's cost and risk.

**Study card — Salewski and colleagues (2023), "In-Context Impersonation Reveals Large Language Models' Strengths and Biases" (NeurIPS 2023)**

- *Checked against the abstract.*
- **Finding:** models told to act as domain experts did better on a language reasoning task than models told to act as non-experts. Models told to be a man or a woman, respectively, described cars with different quality, which the authors present as hidden bias.
- **Evaluation lesson:** a persona's quality must be checked across the groups that the persona's identity touches, not only on average.

**Figure 4.** A reported gain is reliable only if its interval across inputs stays clear of zero (schematic).

![Figure 4. A reported gain is reliable only if its interval across inputs stays clear of zero (schematic)](fig-F10-gain-interval.svg)

**Worked example (illustrative figures): a claimed gain of 0.4 points**

1. A team tests a "senior benefits adviser" persona on 12 inputs, five runs each, scoring accuracy from 1 to 5 against the source.
2. The average gain is +0.4 points, but the interval across the 12 inputs runs from about −0.1 to +0.9, so it crosses zero.
3. The gain is positive on 8 inputs and negative on 4. Two inputs with long policy documents account for most of the gain.
4. The team extends the set to 40 inputs, holds out half of them from the choice of persona, and fixes in advance that a gain of at least 0.5 points would be worth keeping.

> **Watch out:** a gain that depends on two inputs is a finding about those two inputs, not about the task.

**Figure 5.** The sequence of checks before a persona gain is accepted.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    A["1. Fix the criteria and the minimum<br/>gain that would matter"]
    B["2. Blind and randomise<br/>the persona and baseline outputs"]
    C{"3. Is the gain positive<br/>across most inputs?"}
    D{"4. Does it hold on holdout<br/>inputs chosen after the persona?"}
    E{"5. Does the interval across inputs<br/>clear the minimum gain?"}
    F{"6. Does it hold across<br/>input types and reader groups?"}
    G["Keep the persona for this task<br/>and log the version tested"]
    H["Drop the persona, or narrow\nits use to where the gain holds"]
    I["Retest after every model change"]

    A ==> B ==> C
    C -- "yes" --> D
    C -- "no" --> H
    D -- "yes" --> E
    D -- "no" --> H
    E -- "yes" --> F
    E -- "no" --> H
    F -- "yes" --> G
    F -- "no" --> H
    G -.-> I

    class A,B key
    class C,D,E,F key
    class G good
    class H caution
    class I accent
```

> **In practice:** write the minimum gain, the holdout rule and the groups to be checked before the first run. A team that decides these afterwards can always find a result that looks like a gain.

---

## Case Study (illustrative): A Benefits Letter Team

### Case study (illustrative): drafting letters to claimants

- **Situation:** a local authority's benefits team used a model to draft letters explaining decisions to claimants. A manager said the drafts felt "thin", so the team introduced the persona "a senior benefits adviser".
- **Problem:**
  - Reviewers liked the persona drafts.
  - A later audit found that some letters stated eligibility rules inaccurately, and a few gave a deadline that did not match the decision notice.
- **Diagnosis:**
  - reviewers scored drafts together and knew which were persona drafts;
  - accuracy was not scored apart from register;
  - the judge was the model that had written the drafts, and it had not been checked against people;
  - the test set held eight letters, all about one benefit.
- **Actions:**
  1. Built a five-dimension rubric with anchors written before testing. A wrong deadline failed the letter outright, whatever its other scores.
  2. Created a baseline using the team's standard instruction with no persona, and ran each of 40 cases five times per condition.
  3. Blinded and randomised scoring. Two people scored every letter after calibrating on ten letters.
  4. Used the model judge only to flag letters for people to check, after comparing its flags with people's scores on sixty letters.
  5. Split results by benefit type and by claimant group.
- **Result (illustrative figures):** the persona improved register and fitness for readers in most cases. Accuracy showed a small average gain that was not reliable across benefit types. Letters on one benefit improved clearly; letters on another were slightly worse.
- **Side effects / caveats:** the judge flagged longer letters more often, which matched the verbosity bias reported by Zheng and colleagues (2023). The team adjusted the flagging rule after checking it.
- **Lesson:** a persona can be kept for letter types where it improves how the letter reads, while the accuracy gate remains the deciding criterion.

---

## Open Questions

- **Do model judges show the same biases when they score persona-styled text?**
  - Biases were reported for general judging; whether a persona voice interacts with them is not established.
- **How much of a persona output's apparent quality is voice?**
  - Blinding and separate scoring help, but no agreed method measures how far raters' response to voice inflates their scores.
- **How stable are persona effects across model updates?**
  - A gain measured on one version may not hold on the next, so the test must be repeated.
- **Can disclosure be scored reliably?**
  - Whether an output misrepresents its origin depends on context that raters may not share.

---

## Summary

- A **persona-assigned output** is judged against a **baseline** that the persona would replace, on criteria fixed in advance.
- A persona changes **register, confidence, vocabulary and apparent expertise**, and raters respond to all four. **Substance** and **voice** must be scored apart.
- The rubric covers **accuracy, fitness for audience, register, policy compliance and disclosure**. Anchors must be written and piloted before testing.
- **Blinding** and **randomised order** remove expectations that have nothing to do with the criteria. Test within each input, not across the set alone.
- A single output is an anecdote. Report the **distribution** and the **failure rate** across repeated runs, not only the mean.
- **People** judge context well but respond to voice. **Model judges** scale well but show **position bias**, **verbosity bias**, **self-enhancement** and **self-preference**, so each needs validation.
- A judge should run **without the persona prompt** and should be checked against people on the same kind of output.
- A gain is real only if it survives **holdout inputs**, a **pre-set minimum size**, an **interval across inputs** that clears that size, and checks across groups.
- Selecting the best persona on the test set produces false gains. Retest after every model change.

---

## Self-Check

1. Define a persona-assigned output and a blinded comparison. Why are they needed together?
2. Name the five rubric dimensions for persona outputs and say which one should act as a gate in a high-stakes task.
3. Why must substance and voice be scored separately? Give an example of how a voice can inflate a score.
4. What is the halo effect, and how does a batch design reduce it?
5. Why should the baseline be the real alternative the team would use, rather than an empty prompt?
6. Why does a mean score conceal risk? What should be reported alongside it?
7. What did Zheng and colleagues (2024) find about choosing a persona, and why does that matter for evaluation?
8. What did Zheng and colleagues (2023) report about the biases of model judges?
9. What did Panickssery and colleagues (2024) report about self-preference, and how does it bear on the choice of judge?
10. Why should a judge be run without the persona instruction and blinded to the condition?
11. In the benefits case, why was the average gain not treated as reliable?
12. Describe two ways that selecting a persona on the test set produces false gains, and explain how holdout inputs guard against them.
13. Why is the interval across inputs more informative than the interval across repeated runs of one input?
14. A team reports that its persona scored 4.6 out of 5 with its own model judge. List what you would ask for before accepting the claim.

### Answer Key

1. A persona-assigned output is a response produced under a stated role, judged against the response the same request would have produced without it. Blinding stops the rater's expectations shifting the score. Without it, a persona that the rater expects to be better will tend to be scored as better, so the comparison measures expectation rather than output.
2. Accuracy, fitness for audience, register, policy compliance and disclosure. In a high-stakes task, accuracy should act as a gate: an output with a wrong deadline or rule fails whatever its other scores.
3. A persona raises register, confidence and apparent expertise. If these are merged with accuracy, a confident, professional reply can earn a high accuracy score for claims that nobody checked.
4. The halo effect is a tendency for a liked quality to raise scores on unrelated dimensions. Scoring one dimension across all outputs before the next, and mixing persona and baseline outputs within each batch, limits its influence.
5. The persona has to beat the alternative the team would actually use. An empty prompt is an easier target, so a persona that beats it may not improve anything in practice.
6. A mean can hide a small number of serious failures. Report the failure rate, the worst runs and the spread across runs and inputs with the mean.
7. The best persona for each question improved accuracy in aggregate, but choosing it in advance was hard, and automatic choices often did no better than chance. For evaluation, a persona judged on a few questions can look helpful or harmful by chance, and choosing the best after the fact overstates the result.
8. The authors reported that strong judges could reach over 80 per cent agreement with human preferences, comparable with agreement between people, but showed position bias, verbosity bias and self-enhancement bias, some of which can be mitigated.
9. Evaluator models rated their own outputs above others' even when human annotators judged them of equal quality, and the authors linked this to self-recognition. A judge that wrote the output, or closely resembles the writer, may therefore favour it for reasons unrelated to quality.
10. A judge that sees the persona instruction tends to reward outputs that match it. Blinding stops the judge's expectations from shifting its scores, just as they shift human scores.
11. The average was positive, but the interval across inputs crossed zero, the gain was negative on some inputs, and two inputs accounted for most of it. A result that depends on a few inputs is a finding about those inputs.
12. First, trying many personas and reporting the best one on the test set overstates the gain, because the choice was made on the same data. Second, a single lucky set of runs can look like a pattern. Holdout inputs, chosen after the persona was fixed, test whether the gain generalises to inputs that played no part in the choice.
13. The input is the unit that matters for generalising to the task. Repeated runs of one input are not independent evidence about the range of inputs the persona will meet.
14. Ask for a baseline using the team's current instruction, the same inputs and repeated runs; the criteria and anchors written before testing; blinded, randomised scoring by people; the interval across inputs; the judge's agreement with people on this kind of output; the judge's own version and whether it wrote the outputs; and results for holdout inputs and different groups.

---

## Glossary

| Term | Meaning |
|---|---|
| Anchor | A written description of what a particular score on a rubric looks like. |
| Baseline | The output produced for the same input under the alternative the persona would replace. |
| Blinded comparison | A judgement in which the rater does not know which condition produced each output. |
| Disclosure | Honesty about what an output is and what it did, including AI assistance where required. |
| Gain | The persona's score minus the baseline's score for the same input, averaged over runs. |
| Halo effect | A liked quality raising scores on unrelated dimensions. |
| Holdout inputs | Inputs kept apart from the choice of persona and used only to test the result. |
| Model judge | A language model used to score the outputs of another model. |
| Persona-assigned output | A model response produced under a stated role or persona. |
| Position bias | A judge's tendency to favour an answer because of where it appears. |
| Rubric | A written set of scored dimensions with anchors for consistent scoring. |
| Self-enhancement bias | A judge's tendency to favour its own outputs. |
| Self-preference | An evaluator rating its own outputs above others' of equal quality. |
| Verbosity bias | A judge's tendency to favour longer answers. |
| Voice | The register, confidence and vocabulary of a text, as distinct from its substance. |
