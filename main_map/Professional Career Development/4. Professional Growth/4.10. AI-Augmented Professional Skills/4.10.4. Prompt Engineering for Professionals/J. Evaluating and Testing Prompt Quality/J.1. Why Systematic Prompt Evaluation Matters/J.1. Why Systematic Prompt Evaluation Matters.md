# J.1. Why Systematic Prompt Evaluation Matters

In 2023 two lawyers in New York filed a court brief that cited several judicial decisions to support their client. The brief was fluent and correctly formatted, and the case names looked like real case names. The decisions did not exist. A language model had generated them, and nobody had checked the references against the courts' records before filing.

The judge described the cited decisions as bogus and imposed sanctions. In a separate dispute decided in 2024, a Canadian tribunal held an airline responsible for a chatbot on its website that had told a customer something the airline's own policy contradicted. In both cases the output had looked reliable to the people who received it, and nobody had measured it against the standard it had to meet.

> **Definition — Evaluation of prompt quality:** the systematic measurement of how well a prompt, run with a stated model and stated settings, produces outputs that meet written criteria across a defined set of inputs, with the result recorded so that it can be compared with later versions.

**Why it matters**

- **Outputs are unlabelled.** A model does not mark its wrong answers. A correct summary and an invented summary can look identical on the screen, so quality has to be established by a process outside the text.
- **Impressions are unreliable samples.** People form views from the first few outputs they read. Those outputs are often the ones the author tried while writing the prompt, which makes them the least representative cases available.
- **Failures are silent.** Many failures do not raise an error. The output is delivered, read and acted upon. Without measurement, the first sign of failure is usually a complaint.
- **Ground moves under a fixed prompt.** Models are updated, input mixes change and policies are revised. A prompt that was right last quarter may be wrong now, with no edit to the prompt itself.
- **Evaluation decides what to keep.** When two prompt versions are available, only a measured comparison can say which is better, and by how much, and whether the difference is worth the cost of the change.

---

## Fluency Is Not Quality

A language model is trained to produce text that is likely in context. Text that is likely and text that is correct overlap a great deal, but they are not the same property. A plausible statute number, a plausible customer policy or a plausible statistic can be produced with the same ease as a true one. The reader's sense that an answer is good is therefore evidence of fluency. It is weak evidence of accuracy, completeness or fitness for a purpose.

This is the central reason evaluation exists. The question a professional must answer is not "does this read well?" but "does this meet the criteria the use requires, for the inputs it will actually receive?" Answering that question needs criteria that can be stated before the output is read, and a way of checking the output against them.

### Case study: invented case law in a federal court filing

- **Situation:** a personal injury claim was being pursued in the Southern District of New York. One of the lawyers on the case used a general-purpose chat assistant to research precedents for the opposing brief.
- **Problem:** the brief cited judicial decisions that the assistant had generated. The citations had plausible names, courts and quotations. None of the decisions existed.
- **Diagnosis:**
  - the output was never checked against a legal database before filing;
  - when opposing counsel questioned the citations, the brief was not withdrawn promptly.
- **Actions taken by the court:** the presiding judge, P. Kevin Castel, issued a sanctions order in June 2023. He described the cited material as bogus, with bogus quotations and internal citations, and found that the lawyers had acted in bad faith.
- **Result:** the matter became a widely cited example of unverified generative output reaching a court. The responsible lawyer accepted responsibility and said he had not intended to deceive the court.
- **Lesson:** a reference that looks right is not evidence that the source exists. Any output whose errors would be costly needs a check that does not rely on the output's own appearance.

---

## Silent Failures and Drift

### Three kinds of silent failure

- **Wrong content** — a claim, figure, clause or recommendation that is false or unsupported.
  - *e.g.* a summary of a contract that states a notice period the contract does not contain.
- **Wrong form** — output that reads well but breaks the next step.
  - *e.g.* a classification returned with an extra sentence, so a parser rejects the whole batch.
- **Inconsistent behaviour** — the same kind of input receives different treatment.
  - *e.g.* two customer complaints with identical facts, one escalated and one not.

> **Watch out:** a prompt that is correct on most inputs can still be unacceptable if its errors fall on a particular group of inputs. Overall averages can hide systematic failure.

### Drift

Prompts operate in a changing environment. Four changes matter most:

- **Model change.** A provider may update a model under the same name, or retire a version. The same prompt can then produce different outputs with no edit at all.
- **Input change.** New product lines, new customer segments or new document templates bring inputs the prompt was never written for.
- **Policy change.** A rule that the prompt encodes, such as a refund limit or a data-handling restriction, is revised and the prompt is not updated.
- **Usage change.** People begin to use a prompt for a task it was not designed for, often because it worked once.

> **Key point:** the only reliable way to notice drift is to re-run a fixed set of inputs at intervals and compare the results with the last recorded run.

---

## What a Measurement Has to Establish

Measurement theory, developed for psychological and educational tests, gives four questions that any evaluation of a prompt should be able to answer.

- **Validity** — does the measure capture what matters?
  - A check that output contains the word "refund" tests presence of a word, not correctness of a refund decision.
  - *e.g.* a test for length is easy to automate; whether the summary is accurate is harder, and it is usually what matters.
- **Reliability** — would the same evaluation give the same result on a second run?
  - A rating that changes when a reviewer reads the same output the next morning is not reliable.
  - *e.g.* a sampled model output re-scored by the same rater a week later.
- **Coverage** — do the test inputs represent the inputs the prompt will meet?
  - A test set drawn only from the author's memory covers the author's assumptions.
- **Sensitivity** — can the evaluation detect a real change in quality?
  - A test set so easy that every version passes cannot tell a good prompt from a poor one.

> **Definition — Validity of an evaluation:** the degree to which an evaluation measures the quality that the prompt is supposed to deliver, rather than a proxy that is easier to observe.

> **Definition — Coverage:** the extent to which the evaluation's test inputs represent the range, difficulty and mixture of inputs met in actual use.

**Figure 1.** The four questions an evaluation must answer, and what each one protects against.

![Figure 1. The four questions an evaluation must answer, and what each one protects against](fig-J1-four-properties.svg)

**Table 1.** Judging a prompt by impression compared with judging it by systematic evaluation.

| Attribute | Impression from a few outputs | Systematic evaluation |
|---|---|---|
| Question answered | Does this look useful to me today? | Does this meet the written criteria on a defined set of inputs? |
| Basis | The reader's recollection of a handful of outputs | Recorded ratings or checks on fixed inputs |
| Repeatable by someone else | Rarely | Yes, if the inputs, criteria and version are recorded |
| Detects a regression after a model change | Usually not | Yes, if the set is re-run |
| Cost to begin | Near zero | Time to design inputs and criteria |
| Main risk | Confirmation of the author's expectations | Measuring the wrong thing precisely |

### Worked example (illustrative): choosing between two versions

- **Situation:** a team has two prompt versions for drafting replies to insurance claim queries. Version A is shorter; version B includes an explicit instruction to quote the policy clause that supports each statement.
- **Impression:** the first five outputs of each version are read by the author. Both look good; the author prefers B, which reads more carefully.
- **Measurement:** the team takes a fixed set of 200 past queries, covering the common cases and the difficult ones, and checks each reply against the policy text.
  - Version A: 62 per cent of replies pass the policy check.
  - Version B: 81 per cent pass.
  - Figures are illustrative.
- **Second measurement:** three weeks later the model is updated. Re-running the same 200 queries shows version B falling to 74 per cent, which the team investigates before release.
- **Conclusion:** the impression favoured B for a reason that was not the decisive one. The measurement showed the size of the gain and then detected a change nobody had looked for.

**Figure 2.** Deciding how much evaluation a prompt needs.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S["A prompt is proposed"]
    Q1{"Would an error be costly<br/>or hard to reverse?"}
    Q2{"Will it be reused or<br/>run without a person reading each output?"}
    Q3{"Can outputs be checked<br/>against a source or rule?"}
    L1["Light evaluation:<br/>a few checked outputs<br/>and a written note"]
    L2["Standard evaluation:<br/>fixed test set and criteria<br/>re-run after each change"]
    L3["Full evaluation:<br/>stratified test set, reviewers,<br/>monitoring and a recorded version"]
    R["Release with a named owner"]

    S ==> Q1
    Q1 -- "no" --> Q2
    Q1 -- "yes" --> Q3
    Q2 -- "no" --> L1
    Q2 -- "yes" --> L2
    Q3 -- "yes" --> L2
    Q3 -- "no" --> L3
    L1 ==> R
    L2 ==> R
    L3 ==> R

    class S core
    class Q1,Q2,Q3 key
    class L1 detail
    class L2 accent
    class L3 good
    class R caution
```

---

## The Economics of Evaluation

Evaluation has a cost: time to design inputs and criteria, time to rate or check outputs, tooling and the work of keeping the evaluation current. Its benefit is the failure it prevents. Neither can be judged without the other.

> **Formula — Expected cost of undetected errors:** expected monthly cost = number of outputs per month × error rate × cost per error.

> **Example (illustrative):** a prompt produces 5,000 outputs a month. Sampling suggests an error rate of 2 per cent, so 100 outputs are wrong. If each wrong output takes 30 minutes to find and correct, the monthly cost is 50 hours of rework. Halving the error rate through a better prompt and a checked test set saves 25 hours a month, which may justify a week of evaluation work in the first month.

The formula is a way of making the decision explicit. Its inputs are estimates, and they should be revised as evidence arrives.

**Figure 3.** Pass rates of three prompt versions on one fixed test set (illustrative figures), shown beside the reviewer's impression of the same versions.

![Figure 2. Pass rates of three prompt versions on one fixed test set, with reviewer impressions (illustrative figures)](fig-J1-impression-vs-measurement.svg)

> **Watch out:** evaluation can grow until it costs more than the failures it prevents. A proportionate evaluation is one whose cost is justified by the cost of being wrong.

**Figure 4.** The cost of evaluation against the cost of errors (schematic; not plotted from a single dataset).

![Figure 3. The cost of evaluation against the cost of errors (schematic; not plotted from a single dataset)](fig-J1-cost-tradeoff.svg)

---

## When Evaluation Becomes Necessary

- **Personal use** — a prompt used by one person for drafts that they will read and revise. A few checked outputs and a short written note are often enough.
- **Shared use** — a prompt used by several people, or sent to people who did not write it. Here a shared test set, agreed criteria and a recorded version become necessary, because each user otherwise tests a different thing.
- **Production use** — a prompt that feeds an automated process, a customer channel or a decision about a person. Evaluation becomes continuous: the test set is re-run after every change, and sampled real outputs are checked.
- **Triggers that require re-evaluation** — a model update, a new input source, a changed policy or a complaint pattern, whatever the use.

**Figure 5.** The path from a prompt to an error reaching a customer, with and without evaluation.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant Author as Prompt author
    participant Set as Fixed test set
    participant Model as Language model
    participant Team as Team and customers
    Author->>Model: Run prompt on three examples
    Model-->>Author: Outputs look good
    Author->>Team: Release prompt without a test set
    Team->>Model: Routine use for weeks
    Note over Model: Model is updated
    Model-->>Team: Replies drift from policy
    Team->>Set: Re-run fixed set only after complaints
    Set-->>Team: Failures found in weeks, not hours
```

---

## Evidence That Single Impressions Mislead

**Case study (real): a website chatbot's wrong fare advice**

- **Situation:** a traveller whose grandmother had died used the website chatbot of a major Canadian airline to ask about bereavement fares.
- **Problem:** the chatbot suggested that the fare could be requested retrospectively after travel. A bereavement policy page on the same website said that the policy did not apply to requests made after travel was completed. The airline's employee later told the traveller the discount was not available.
- **Diagnosis:** the airline argued that the chatbot was a separate entity responsible for its own answers. The Civil Resolution Tribunal of British Columbia rejected that argument, treating the chatbot as part of the airline's website.
- **Finding:** the tribunal held that the airline had not taken reasonable care to ensure that its chatbot was accurate, and found the airline liable for negligent misrepresentation. The award was small, but the principle was not.
- **Lesson:** an organisation is answerable for what its deployed prompts tell customers. A check of the chatbot's answers against the policy text, before deployment and after each change, is the evaluation that would have caught the error.

> **Watch out:** a test on the examples used while writing a prompt measures how well the prompt fits its author's expectations. It says little about inputs the author did not imagine.

> **Key point:** the evaluation that matters is the one that could have failed. A test set that every version passes is not evidence of quality.

---

## Open Questions

- **How much evaluation is enough for low-stakes prompts?**
  - The formula above depends on estimates that most teams do not have. Practical rules of thumb are still being developed.
- **Can cheap automated checks stand in for expensive human judgement?**
  - Automated checks are reliable for format and presence of required items. Whether they track correctness across tasks is not settled.
- **How should evaluation be kept current when models change under a fixed name?**
  - Re-running a fixed set detects change, but it does not say whether the change is acceptable, and that judgement needs criteria that may not yet exist.

---

## Summary

- **Evaluation of prompt quality** measures outputs against written criteria, on defined inputs, with a recorded version.
- **Fluency is not quality.** Plausible, confident output can be wrong, and the cases with invented authority show how costly that can be.
- **Silent failures** take three forms: wrong content, wrong form and inconsistent behaviour.
- **Drift** comes from model updates, changing inputs, changed policies and new uses, and only re-running a fixed set reveals it.
- A measurement should establish **validity**, **reliability**, **coverage** and **sensitivity**.
- **Impression** samples are small and biased toward the author's expectations; systematic evaluation is repeatable and can detect regression.
- Evaluation is a decision about cost: the expected cost of undetected errors is weighed against the cost of testing.
- The amount of evaluation should follow the use: personal, shared or production.
- Organisations are answerable for what their prompts tell customers, as the airline case shows.

---

## Self-Check

1. Define evaluation of prompt quality, and state the three elements that make it systematic.
2. Why is a confident, well-formatted output weak evidence of accuracy? Give an example from a professional setting.
3. Describe the three kinds of silent failure and one example of each.
4. A prompt worked well last month and produces wrong answers this month, with no change to the prompt. List four possible causes.
5. Explain validity in an evaluation, using a test that checks for the word "refund" in a reply.
6. Why does a test set drawn from the author's memory fail the test of coverage?
7. Explain sensitivity, and describe a test set that has none.
8. An author tries a prompt on five inputs and is satisfied. Name two reasons this impression may mislead.
9. A prompt produces 3,000 outputs a month with a 4 per cent error rate, and each error takes 20 minutes to correct. Compute the monthly cost of rework, and explain what the calculation does and does not show.
10. In the chatbot case, what did the airline argue, what did the tribunal conclude, and what evaluation would have caught the error?
11. A team wants to release a prompt to customers next week with no test set, arguing that the prompt is only a small change. Give a proportionate response.

### Answer Key

1. Evaluation of prompt quality is the measurement of outputs against written criteria, across a defined set of inputs, with the result recorded. The three elements that make it systematic are written criteria, a defined and fixed input set, and a recorded version with results.
2. Language models produce text that is likely in context, and likely text is not always true. A fluent statement of a policy clause can be invented. For example, a claims summary may state a limit that the policy does not contain, and the tidy formatting makes the error harder to spot.
3. Wrong content: a claim that is false, such as a notice period the contract does not contain. Wrong form: output that breaks a downstream parser, such as an extra sentence in a classification. Inconsistent behaviour: two cases with the same facts treated differently.
4. The provider may have updated the model under the same name; the input mix may have changed; a policy the prompt encodes may have been revised; or the prompt may now be used for a task it was not written for.
5. Validity asks whether the measure captures the quality the prompt is supposed to deliver. Checking for the word "refund" tests presence of a word. A reply can contain the word and still misstate a refund decision, so the test is valid only for a proxy, not for correctness.
6. The author's memory reflects the author's assumptions and recent cases, so it leaves out rare, difficult and unexpected inputs that the prompt will meet in use.
7. Sensitivity is the ability to detect a real difference in quality. A test set so easy that every version passes, such as one containing only clear and typical cases, has none.
8. Five outputs are a small sample, and the author chose the inputs and knows what was expected, which biases the reading. The author may also have tested the cases the prompt was written around.
9. 3,000 × 0.04 = 120 errors; 120 × 20 minutes = 2,400 minutes, or 40 hours of rework a month. The calculation shows the scale of the cost under the stated estimates; it does not show how much an evaluation would save, which depends on how far it would reduce the error rate and what it costs.
10. The airline argued that the chatbot was a separate legal entity responsible for its own actions. The tribunal rejected this, held that the airline had not taken reasonable care to ensure accuracy, and found it liable for negligent misrepresentation. A check of the chatbot's answers about bereavement fares against the policy text, before deployment and after each change, would have caught the error.
11. A proportionate response distinguishes the change from the risk. Even a small change to a customer-facing prompt can alter behaviour, so a fixed set of representative and difficult past queries should be checked against the policy before release, with a named owner. The evaluation can be small, but it should exist and be recorded.

---

## Glossary

| Term | Meaning |
|---|---|
| Coverage | The extent to which test inputs represent the range of real inputs. |
| Drift | Change in a prompt's outputs over time without an edit to the prompt, caused by model, input, policy or usage change. |
| Evaluation of prompt quality | Systematic measurement of outputs against written criteria on defined inputs, with a recorded version. |
| Expected cost of errors | Number of outputs multiplied by error rate and by the cost of each error. |
| Fluency | The ease with which text reads, which is not evidence of accuracy. |
| Reliability | The degree to which an evaluation gives the same result when repeated. |
| Sensitivity | The ability of an evaluation to detect a real difference in quality. |
| Silent failure | An output that is wrong or unsuitable but raises no error signal. |
| Validity | The degree to which an evaluation measures the quality the prompt is meant to deliver. |
