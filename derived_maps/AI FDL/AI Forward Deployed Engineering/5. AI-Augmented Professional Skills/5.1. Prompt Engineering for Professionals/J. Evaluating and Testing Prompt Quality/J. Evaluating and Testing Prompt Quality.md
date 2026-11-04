# J. Evaluating and Testing Prompt Quality

A prompt that produced excellent results during its author's testing can fail quietly once a team depends on it. The failure may be a fabricated reference, a dropped condition, a format that breaks the next step, or a change in behaviour after a model update that nobody measured. Each failure has the same root: the prompt was judged by impression, on a few cases, by the person who wrote it.

Evaluation and testing replace that impression with evidence. They ask what the prompt must do, how that can be checked, on which inputs, how reliably, and what should happen when the answer is no. The discipline is as old as any measurement of human or machine performance, but its application to language-model prompts is recent, and many of its methods are still being worked out.

> **Definition — Prompt quality evaluation:** the systematic, recorded measurement of whether the outputs of a prompt meet stated criteria, on a defined set of inputs, with known reliability, and with the results used to decide whether the prompt may be trusted, changed or withdrawn.

**Why it matters**

- **Fluent output is not evidence.** Language models produce text that reads well whether or not it is correct, so reading an output tells a reviewer little about its accuracy, completeness or fitness for use.
- **Single examples mislead.** The cases an author tries are the cases the author expected, and they are rarely the cases that cause harm.
- **Prompts change under the user.** Model providers update systems, input mixes shift and policies are revised, so a prompt that passed last quarter may fail now without anyone editing it.
- **Evaluation makes decisions defensible.** An organisation that can show what it tested, how, and what it found can explain its decisions to clients, regulators and its own staff.

---

## What Evaluation Is For

Evaluation answers questions that differ in kind, and a team should know which it is asking.

- **Is this prompt good enough to use?** This is a release decision, which requires criteria, an agreed standard and evidence on a representative set.
- **Is this version better than the last?** This is a comparison, which requires a fixed test set, paired results and a measure of uncertainty.
- **Is this prompt still working?** This is a monitoring question, which requires repeated measurement against a baseline and a route to act on change.
- **Why did it fail?** This is a diagnostic question, which requires examples, categories and the records needed to trace a failure to its cause.

Each question needs different methods, and a method suited to one may mislead when applied to another. A release decision based on monitoring data, or a comparison based on a single run, is a common and avoidable error.

> **Key point:** evaluation is a set of measurements with a purpose. Before choosing a method, state the decision it must support.

---

## Measurement Foundations

Evaluation borrows its basic logic from the measurement of human performance in psychology and education, and from testing in software engineering. Four properties recur across these traditions, and they apply to prompt evaluation without modification.

- **Validity** — whether the evaluation measures the quality that matters. A check that counts words measures length, not accuracy, and an evaluation can be precise and still invalid.
- **Reliability** — whether repeated measurement gives the same result. Outputs vary between runs, and a judgement may vary between reviewers, so reliability must be measured rather than assumed.
- **Coverage** — whether the inputs in the test set represent the inputs the prompt will meet. A test set drawn from the author's memory covers the author's assumptions.
- **Sensitivity** — whether the evaluation can detect a real difference. A test set that every version passes cannot tell a good prompt from a poor one.

The software tradition contributes the idea of a regression set: a fixed collection of cases that must continue to pass after every change. The quality-improvement tradition contributes the discipline of recording what was changed and what happened. Both appear throughout prompt evaluation.

> **Watch out:** the four properties often conflict in practice. A large, representative set may be too expensive to rate by hand, and a cheap automated check may be valid for format but not for content. Trade-offs should be made deliberately and recorded.

---

## Origins in Brief

Several threads from earlier fields converge in prompt evaluation.

- **Statistical comparison.** Methods for comparing results on paired data, such as the McNemar test published in 1947, remain the basis for asking whether two prompt versions differ on the same inputs.
- **Ranking from comparisons.** Models for ranking items from pairwise contests, such as the Bradley-Terry model described in 1952, underlie human-preference rankings of language models.
- **Overlap metrics.** Machine translation and summarisation introduced automatic scores based on word overlap: BLEU, presented in 2002 for translation, and ROUGE, presented in 2004 for summaries. Both were useful for tracking change and both measure resemblance to a reference rather than correctness.
- **Multi-metric benchmarks.** The HELM project, described in a 2022 arXiv preprint, evaluated language models across many scenarios and several metrics at once, making trade-offs between them visible.
- **Governance and documentation.** Model cards, proposed in 2019, documented a model's evaluation and intended uses for people who did not build it.

**Figure 1.** Dated milestones in the evaluation of AI outputs in professional and research settings (selected, from verified sources).

![Figure 1. Dated milestones in the evaluation of AI outputs in professional and research settings (selected, from verified sources)](fig-J-milestones.svg)

---

## The Parts of an Evaluation

An evaluation is a chain of decisions. Each link affects what the final result can mean, and the chain should be designed as a whole.

- **Criteria.** The properties an output must have or must not have, written so that a reviewer can apply them. Criteria define what the evaluation measures, and every other part depends on them.
- **Inputs.** The test set, its design and its coverage of typical, difficult and rare cases. The inputs decide which failures can be seen at all.
- **Checks.** Programmatic tests for structure, required terms, grounding in a source and other observable properties. They are cheap and repeatable but can measure only what they were written to measure.
- **Human judgement.** Careful reading of outputs against the criteria, on a designed sample, with verdicts and reasons recorded. It finds failures no check anticipated and it is the reference for other methods.
- **Judging models.** A language model used to score outputs at scale. It extends coverage but carries biases of its own, and it must be validated against people before its scores are relied on.
- **Metrics and comparison.** Precision and recall of content, consistency across runs, and rankings of variants with their uncertainty. Each metric summarises some property and hides others.
- **Adversarial and red-team testing.** Deliberate attempts to make a prompt fail or behave harmfully, by people or by automated search, to find weaknesses that routine testing misses.
- **Records and governance.** The versions, settings, results, decisions and owners that make an evaluation reproducible, auditable and actionable.

**Figure 2.** The parts of an evaluation, the questions each answers and the kind of evidence each provides (schematic).

![Figure 2. The parts of an evaluation, the questions each answers and the kind of evidence each provides (schematic)](fig-J-evaluation-parts.svg)

> **Key point:** no single part is sufficient. Checks are fast but narrow, human reading is deep but slow, and judging models are broad but need validation. The design lies in combining them so that each covers the others' blind spots.

---

## How the Parts Interact

The parts depend on one another in a fixed order. Criteria come first, because without them nothing can be judged. Inputs come next, because the test set decides which failures are visible. Checks and human judgement then produce verdicts, which must be validated against each other. Metrics summarise the verdicts, and decisions follow from the metrics and the uncertainty around them.

**Figure 3.** The evaluation cycle, from criteria to a decision and back to monitoring.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    C["Criteria: what the output<br/>must and must not do"]
    I["Inputs: a designed test set<br/>with known coverage"]
    V["Verdicts: checks, human reading<br/>and validated judges"]
    M["Metrics: rates, consistency<br/>and ranked variants"]
    U{"Are differences larger than<br/>the measured uncertainty?"}
    D["Decision: release, revise<br/>or withdraw"]
    W["Monitor: re-run the set<br/>and sample real use"]
    X["Failures feed new criteria<br/>and new inputs"]

    C ==> I ==> V ==> M ==> U
    U -- "yes" --> D
    U -- "no" --> I
    D ==> W
    W -.-> X
    X -.-> C

    class C core
    class I key
    class V detail
    class M accent
    class U key
    class D good
    class W key
    class X caution
```

Three interactions deserve attention.

- **Criteria and judgement.** Criteria written before reading outputs shape what a reader sees. Criteria written after reading outputs can be fitted to what the prompt happens to do. Writing them first, and revising them openly when outputs reveal a gap, keeps the evaluation honest.
- **Checks and judgement.** Automated checks are only as good as their agreement with careful human verdicts, and that agreement must be measured. An unchecked automated check can look like rigour while measuring the wrong thing.
- **Metrics and uncertainty.** A difference between two prompt versions is evidence only if it exceeds the variation that repeated measurement shows. Ranking without uncertainty produces decisions that the data do not support.

> **Watch out:** a team that optimises a metric directly is likely to improve the metric more than the quality it stands for. The observation that a measure becomes unreliable once it is a target was first made about monetary policy by Charles Goodhart in 1975, and Marilyn Strathern generalised it to performance measures in 1997.

---

## Landmark Debates

Several disputes shape how the field evaluates prompts. None is settled, and each has direct consequences for practice.

### Can benchmarks establish that a prompt is ready?

Published benchmarks give comparable numbers across models, but a benchmark measures performance on its own tasks and inputs. The HELM project emphasised evaluating models across many scenarios and metrics precisely because a single score hides trade-offs. Its lesson for prompt evaluation is that readiness is a property of a prompt on the inputs of its use, and a published result does not establish it.

### Can people and models judge quality?

Human evaluation is hard to reproduce and its quality varies, which is why alternatives are attractive. Chiang and Lee (2023) reported that model-based evaluation agreed with expert judgements on which of two texts was better, and that the result was stable across different instruction formats. The debate is over how far such agreement extends.

Judging models have been reported to favour longer answers and the first answer in a pair, and Zheng and colleagues (2023) described position and verbosity biases in strong judges. Panickssery and colleagues (2024) reported that models can recognise their own outputs and tend to favour them. The practical conclusion is that a model judge needs validation on the task at hand.

**Study card — Shankar and colleagues (2024), "Who Validates the Validators?" (UIST 2024)**

- **Design:** a mixed-initiative tool in which a language model proposed evaluation criteria and checks, and users graded outputs so the tool could select checks that matched their grades.
- **Finding:** the authors reported criteria drift: as participants graded outputs, their criteria changed, some criteria depended on the outputs observed, and participants returned to change earlier grades.
- **Significance:** criteria are not fixed inputs to evaluation. They are discovered in the course of it, and their versions must be recorded.
- **Caveat:** the study examined one tool and a small set of participants.

### How much testing is enough?

No accepted measure of completeness exists for prompt evaluation. A test set can be large and still miss the failure that matters, and red-teaming can find failures that a test set would never contain.

Ganguli and colleagues (2022) reported, in their red-teaming study of language models, that a trained model became harder to attack as it grew, while other model types showed a roughly flat pattern with scale. The lesson is that the difficulty of finding failures depends on the system, and that absence of found failures is weaker evidence than it appears.

### Is a fact-checked output a correct one?

Long outputs contain many claims, and checking them is expensive. The FActScore method, reported by Min and colleagues at EMNLP 2023, breaks a text into atomic facts and reports the share a knowledge source supports. Its authors reported that one commercial chatbot's biographies were supported at a low rate, and they noted that the measure concerns precision and not recall. Whether atomic-fact measures generalise to other domains, and how they should be combined with coverage, remains open.

### Do benchmarks and metrics distort practice?

Goodhart's observation applies directly. A team that tunes prompts to a score may improve the score without improving the output. Protections include held-out sets, fresh samples reviewed by people and measures that cannot be gamed as easily as a single number.

---

## Choosing a Method

No method is best in every case. Each has characteristic strengths and costs, and the choice should follow from the decision to be supported.

**Figure 4.** Evaluation methods placed by cost and by the depth of what they can establish (schematic).

![Figure 4. Evaluation methods placed by cost and by the depth of what they can establish (schematic)](fig-J-method-map.svg)

- **Automated checks** are cheap and repeatable and are the basis of regression testing, but they reach only structure and what they were written to find.
- **Human reading** is slow and expensive and finds unanticipated failures, but it is inconsistent unless protocols and records are used.
- **Judging models** scale to large volumes and reach meaning better than checks, but they need validation and they carry systematic biases.
- **Red-teaming** finds deliberately induced and unexpected failures, but it is costly, depends on the skill of the testers and is hard to make complete.

**Figure 5.** The lifecycle of a prompt, with evaluation at each stage.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
stateDiagram-v2
    [*] --> Drafted
    Drafted --> Evaluated: criteria written and inputs designed
    Evaluated --> Released: gates passed and risk tier satisfied
    Evaluated --> Drafted: gate failures diagnosed
    Released --> Monitored: sampled use and dashboard
    Monitored --> Evaluated: drift, incident or model change
    Monitored --> Retired: no longer informs a decision
    Retired --> [*]
```

---

## Evidence Strength and Stakes

How much evaluation a prompt needs depends on what a failure would cost and how easily it would be noticed. A prompt used for internal drafts that a person reads before use needs little. A prompt whose output is sent to customers, or used to make a decision about a person, needs gates, sampled review in use and a named owner. The strength of evidence should match the stakes.

**Figure 6.** Evidence strength against the cost of failure, showing how far a prompt should be trusted without evaluation of each kind (schematic).

![Figure 6. Evidence strength against the cost of failure, showing how far a prompt should be trusted without evaluation of each kind (schematic)](fig-J-evidence-stakes.svg)

> **Remember:** the evaluation a prompt needs is the one that could have shown it failing, at the cost its failures would impose.

---

## Professional Practice

Professional evaluation follows a recognisable pattern, whatever the organisation's size.

- **Write the decision first.** The evaluation begins with the decision it must support and the consequences of error in each direction.
- **Define criteria as observable properties.** Adjectives are replaced with the checks a reviewer could apply, and disagreements between reviewers are treated as signals of ambiguity.
- **Design the inputs.** The test set covers typical, difficult and rare cases, is kept apart from any tuning set, and is drawn from real use where possible.
- **Combine checks and judgement.** Automated checks cover structure and required content, people read a sample for meaning, and any model judge is validated on the same sample.
- **Report with uncertainty.** Rates are reported with counts, differences with intervals or paired tests, and rankings with a stated basis.
- **Record everything needed to repeat the work.** Versions, settings, test-set identifiers, verdicts, reasons and decisions are kept in a form that others can use.
- **Monitor after release.** Evaluation is a continuing activity: sampled use, a dashboard with owners, and re-evaluation whenever the prompt, the model or the use changes.

---

## Case Study (illustrative): Evaluating a Benefits Advice Prompt

- **Situation:** Harbour Community Trust (illustrative), a charity that advises tenants on benefits, plans to use a prompt to draft first-line advice letters, which advisers review before sending.
- **Problem:** a pilot produced letters that read well, and advisers approved most of them. A later review found that some letters stated eligibility conditions that were out of date, and some omitted a condition that applied to households with children.
- **Diagnosis:**
  - the pilot had been judged by advisers reading the first letters each produced, which were mostly simple cases;
  - no criteria listed the conditions a letter must state, so omissions were invisible;
  - no test set included the rule changes that had occurred during the pilot.
- **Actions:**
  1. The trust wrote criteria as observable requirements: each letter states the eligibility conditions for the benefit, the household circumstances the letter depends on, and the date of the rule it cites.
  2. A governed test set of 150 past cases was built, including households with children, recent rule changes and ambiguous circumstances.
  3. Automated checks verified the presence of required sections and the date of each rule cited. A sample of 40 letters was read by two advisers with a written protocol, and agreement was measured.
  4. A model judge was tested on the same sample for its agreement with advisers on the omission criterion, and it was not used for that criterion until agreement was adequate.
  5. The prompt was released to advisers only, as a Tier B use, with a monthly sample review and a re-run of the test set whenever the rules changed.
- **Result (illustrative):** the omission failures fell to a level the advisers accepted, and the stale-rule failures were caught by the date check before any letter was sent. A rule change six months later was detected by the re-run, and the prompt was updated before the next cycle.
- **Side effects / caveats:** the evaluation took several weeks and the advisers' time, and the trust decided not to extend the prompt to clients directly until its sample review had run for a year.
- **Lesson:** the pilot had judged the prompt by its best cases. The evaluation that mattered tested the conditions a letter must state, on the cases where they applied.

---

## Open Questions

- **How should evaluation be designed when models change without notice?**
  - Re-running fixed test sets detects change, but the frequency needed and the response to a change are not settled.
- **Can model judges be trusted for a criterion without repeated validation?**
  - Agreement with people on one task does not guarantee agreement on another, and the conditions under which judges track people across tasks are not well mapped.
- **What is the relationship between precision-like and recall-like measures for open-ended outputs?**
  - Combined measures exist, but no consensus has formed on how to weight them for different professional uses.
- **How complete can red-teaming ever be?**
  - Finding failures is easier than establishing their absence, and the field has no general measure of coverage for adversarial testing.
- **How should evaluation evidence be shared across organisations?**
  - Sharing would help, but it raises questions about confidentiality, comparability and the misuse of attack methods.

---

## Summary

- **Prompt quality evaluation** is the recorded measurement of outputs against stated criteria, on defined inputs, with known reliability, to support a decision.
- Evaluation answers different questions: release, comparison, monitoring and diagnosis, each requiring different methods.
- Four measurement properties apply throughout: **validity**, **reliability**, **coverage** and **sensitivity**.
- The parts of an evaluation are **criteria**, **inputs**, **checks**, **human judgement**, **judging models**, **metrics**, **adversarial testing** and **records**.
- The parts depend on one another: criteria come first, inputs decide what is visible, checks and judgement must be validated against each other, and metrics need uncertainty.
- Landmark debates concern whether benchmarks establish readiness, whether people and models can judge quality, how much testing is enough, what fact-checking measures, and how measures distort practice.
- Methods differ in cost and depth; combining them covers their blind spots.
- Evidence should match the stakes, and evaluation continues after release, with re-evaluation when the prompt, model or use changes.

---

## Self-Check

1. Define prompt quality evaluation and name the four decisions it commonly supports.
2. Explain validity and reliability in the context of an automated check for the word "refund".
3. Why is a single run of a prompt weak evidence of its reliability?
4. Name the parts of an evaluation and state which one is the reference for the others.
5. Why must criteria be written before outputs are read, and what should happen when outputs reveal a gap?
6. What did Chiang and Lee (2023) report about model-based evaluation, and what does their work imply for human judgement?
7. Describe two biases reported for model judges and a test for each.
8. What did Shankar and colleagues (2024) call criteria drift, and what should a team do about it?
9. Why does a clean red-teaming result not establish that a prompt is safe?
10. What does the FActScore method measure, and what must be added to it to assess completeness?
11. Explain Goodhart's observation and one protection against it.
12. A pilot reports high approval rates from reviewers who read the first letters each prompt produced. Identify two weaknesses of this evidence and propose a better design.
13. A prompt is used to draft internal memos that a person reads before use. Propose a proportionate evaluation, and say what would change if the same prompt were sent to customers.
14. A vendor reports that its model scores highly on a public benchmark. What questions should a buyer ask before relying on that claim for a specific use?

### Answer Key

1. Prompt quality evaluation is the systematic, recorded measurement of whether outputs meet stated criteria, on defined inputs, with known reliability, used to decide whether a prompt may be trusted, changed or withdrawn. The decisions it commonly supports are release, comparison of versions, monitoring and diagnosis of failures.
2. Validity asks whether the check measures the quality the prompt should deliver. A check for the word "refund" measures presence of a word, which may not indicate a correct refund decision, so it is not valid for correctness. Reliability asks whether the check gives the same result on repetition; a deterministic string check is reliable, but its reliability does not make it valid.
3. Outputs vary between runs, so one run is a single sample. It shows what happened once and cannot show how often the prompt would produce the same verdict on the same input.
4. Criteria, inputs, checks, human judgement, judging models, metrics, adversarial testing and records. Criteria are the reference for the others, because every check and judgement is applied against them.
5. Criteria written after reading outputs can be fitted to what the prompt does, which removes the standard the evaluation was meant to apply. When outputs reveal a gap, the criteria should be revised openly, with the version and the reason recorded.
6. They reported that model-based evaluation agreed with expert judgements on relative quality of texts and was stable across instruction formats. Their work implies that human judgement must still be obtained and recorded first, since it is the reference against which model-based evaluation is compared.
7. Position bias: a tendency to prefer the first answer in a pair; test by swapping the order and measuring verdict changes. Length bias: a tendency to prefer longer answers; test with padded answers that add no content.
8. Criteria drift is the change in criteria that occurs while people grade outputs. A team should treat criteria as hypotheses, grade a sample, record each version and the outputs that prompted each change.
9. Red-teaming finds failures that particular attempts induce. The absence of found failures is weaker evidence than it appears, because the attempts may not have covered the harms that matter, and no general measure of coverage exists.
10. FActScore measures factual precision: the share of atomic facts in a text that a knowledge source supports. To assess completeness, it must be combined with a measure of coverage of required items, since the metric alone can reward a text that says little.
11. Goodhart's observation is that a statistical regularity tends to collapse once it is used as a target for control. Protections include held-out sets, fresh samples reviewed by people, and measures that are harder to game.
12. Reviewers reading the first letters see mostly simple cases, and they approve what reads well; the evidence is biased toward easy inputs and toward fluency. A better design uses a governed test set covering difficult cases, written criteria for omissions and errors, and blinded or structured reviews with agreement measured.
13. A proportionate evaluation would include a registry entry, checked outputs and a note, with a re-check after any change to the prompt or model. If sent to customers, the evaluation would need gates, sampled review in use, documentation and formal sign-off, because a failure would be more costly and less visible.
14. The buyer should ask what the benchmark measures and whether that matches the use, how the benchmark was run, whether the prompts and inputs resemble theirs, what the variation in results is, and whether the claim has been tested on their own inputs with their own criteria.

---

## Glossary

| Term | Meaning |
|---|---|
| Atomic fact | A single checkable statement extracted from a longer text. |
| Coverage | The extent to which test inputs represent the range of real inputs. |
| Criterion | A stated property an output must or must not have, specified so that reviewers can apply it. |
| Goodhart's observation | The observation that a measure optimised as a target loses its value as a measure. |
| Judging model | A language model used to assign a verdict or score to another model's output. |
| Metric | A summary of one property of outputs, such as a rate, a score or an overlap. |
| Overlap metric | A score based on shared words or sequences between an output and a reference, such as BLEU or ROUGE. |
| Red-teaming | An organised, goal-directed effort to find harmful or unexpected behaviour. |
| Regression set | A fixed collection of cases re-run after every change to detect returning failures. |
| Reliability | The degree to which repeated measurement gives the same result. |
| Sensitivity | The ability of an evaluation to detect a real difference in quality. |
| Validity | The degree to which an evaluation measures the quality it is meant to measure. |
