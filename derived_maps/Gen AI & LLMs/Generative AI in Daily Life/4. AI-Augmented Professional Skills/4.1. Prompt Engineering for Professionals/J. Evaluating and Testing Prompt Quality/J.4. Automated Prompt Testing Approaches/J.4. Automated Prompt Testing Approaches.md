# J.4. Automated Prompt Testing Approaches

A logistics company sends about two thousand shipment-status emails a day, and the drafts come from a prompt. Every time someone edits the prompt, a script runs the prompt over three hundred recorded shipment records and reports the result in under ten minutes. The script finds that a wording change has dropped the estimated delivery date from one email in twenty.

That failure would have been invisible to anyone reading five emails by hand, and it is caught before the change reaches customers. Automated testing does not replace judgement about what a good email is. It repeats the checks that judgement has defined, on every input, every time the prompt changes.

> **Definition — Automated prompt testing:** the running of a prompt over a fixed set of recorded inputs, with programmatic checks applied to every output, so that each version of the prompt receives a repeatable, recorded result that can be compared with others.

**Why it matters**

- **Speed and coverage.** A program can check hundreds of outputs in minutes, which makes it practical to test every change.
- **Repeatability.** The same checks, applied the same way, give the same verdict on the same output, which manual reading cannot offer.
- **Early warning.** Format, field and rule failures are caught before a change is released, when they are cheapest to fix.
- **A limit that must be kept in view.** A check can only test what it was written to test. An automated pass says the output met the checks, not that it is good.

---

## Layers of Automated Checks

Automated checks differ in how much meaning they can reach and how cheaply they run. In practice a test suite uses several layers, and each layer catches a different kind of failure.

- **Structural checks** confirm that the output has the required shape: valid JSON, the expected fields in the expected order, a length within bounds, no empty fields.
  - *e.g.* a classifier must return exactly one of five category names.
- **Lexical checks** look for required or forbidden terms, patterns and phrases.
  - *e.g.* a reply must not contain a promise of a refund date, identified by a pattern for dates near the word "refund".
- **Reference checks** compare the output with a reference answer or a reference text, using exact match, normalised match or a similarity measure.
- **Grounding checks** test whether the facts in an output appear in the supplied source. Simple versions extract numbers, dates or names from the output and look for each in the source.
- **Execution checks** apply where the output is code or a structured command: the code is run, or the command is validated against the system it will control.
- **Model-based checks** use a second model to judge the output. They reach further into meaning but carry their own risks, and they need validation in their own right.

**Figure 1.** The layers of automated checks, from cheapest and narrowest at the base to most flexible and least transparent at the top (schematic).

![Figure 1. The layers of automated checks, from cheapest and narrowest at the base to most flexible and least transparent at the top (schematic)](fig-J4-check-layers.svg)

> **Key point:** a structural check is almost free and catches a great deal of production failure. A grounding check is harder to write and catches the errors that most damage trust. Both are worth having, and neither says that the output is good.

---

## Overlap Metrics and Their Limits

Many people first meet automated evaluation through overlap metrics, which score an output by how many of its words or word sequences appear in a reference text. Two are long established.

- **BLEU** was proposed by Papineni and colleagues in 2002 for evaluating machine translation. It measures the precision of word sequences in the candidate against a reference, with a penalty for output that is too short. Its paper appeared at the Annual Meeting of the Association for Computational Linguistics in Philadelphia, pages 311 to 318.
- **ROUGE** was presented by Chin-Yew Lin in 2004 as a package for evaluating summaries. It is oriented towards recall: how much of the reference's content the summary contains.

These metrics are cheap, repeatable and useful for tracking gross change in a large set of outputs. Their limits are severe for prompts, because they measure surface overlap rather than meaning.

- A correct reply that paraphrases the reference can score low.
- A wrong reply that copies the reference's words but reverses a key condition can score high.
- A reply that is shorter or longer than the reference is scored differently regardless of its quality.

> **Watch out:** a rising overlap score is evidence that the output resembles the reference, not that it is right. A team that optimises for overlap will usually produce text that looks like the reference and may be wrong in exactly the place the reference is precise.

**Figure 2.** Why surface overlap can mislead: a correct paraphrase and a wrong answer with shared wording (schematic).

![Figure 2. Why surface overlap can mislead: a correct paraphrase and a wrong answer with shared wording (schematic)](fig-J4-overlap-misleads.svg)

---

## Designing a Test Harness

A test harness is the set of components that runs a prompt, collects outputs and applies checks. A well-built harness is simple to read and hard to fool.

- **The test set** is a file of recorded inputs, each with an identifier, the category it belongs to, and any reference or source it needs. Its contents do not change between runs of the same comparison.
- **The runner** sends each input to the model with the prompt version under test, using recorded settings. It handles retries, rate limits and parallel requests so that the results are complete.
- **The output store** keeps every output with the prompt version, model identifier, settings and date. Without this record, a later difference cannot be explained.
- **The check library** holds the individual checks, each with a name, a description and a version, so that a check's history is visible.
- **The report** shows results by check and by category of input, with the outputs that failed, so a person can read the failures.

> **Watch out:** a failed call to the model service is not a failed prompt. Harnesses must separate infrastructure errors, such as timeouts and rejected requests, from quality failures, because mixing them makes a service outage look like a regression in the prompt.

**Figure 3.** One test run, showing the path of each input and the separation between infrastructure errors and quality failures.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant Set as Test set
    participant Run as Runner
    participant Model as Model service
    participant Store as Output store
    participant Checks as Check library
    participant Rep as Report
    Set->>Run: Next input with its identifier
    Run->>Model: Prompt version and settings
    alt Service error
        Model-->>Run: Timeout or rejection
        Run->>Store: Record infrastructure error
    else Output returned
        Model-->>Run: Output text
        Run->>Store: Save output with version and model
        Run->>Checks: Apply each check
        Checks-->>Rep: Pass or fail with the reason
    end
    Rep-->>Set: Summary by check and by category
```

---

## Calibrating the Checks

An automated check is itself a measuring instrument, and it can be wrong in two directions. It can flag an output that is acceptable, which is a false alarm. It can pass an output that is unacceptable, which is a miss. Before a check is trusted, its behaviour must be compared with careful human verdicts on the same outputs.

- **Build a calibration set** of outputs that people have judged, including clear passes, clear failures and borderline cases.
- **Run the check** on the same outputs and tabulate the results against the human verdicts.
- **Read the errors.** Each false alarm and each miss shows where the check's definition differs from the criterion.
- **Revise and recalibrate.** A check that cannot be made to agree with people is measuring something else and should be renamed or removed.

**Figure 4.** A calibration table for one check, against human verdicts on the same outputs (illustrative counts).

![Figure 4. A calibration table for one check against human verdicts on the same outputs (illustrative counts)](fig-J4-check-calibration.svg)

> **Example (illustrative):** the table above shows 40 correct flags, 12 false alarms, 5 misses and 143 correct passes from 200 outputs. The check is sensitive, catching most real failures, but its false alarms would send a team to review 12 acceptable outputs for every 40 real ones. Whether that is acceptable depends on the cost of each kind of error.

---

## Continuous Use

Automated tests are most valuable when they run on every change, before release. A release gate sets the conditions under which a new prompt version may replace the current one, such as no gate failures and no drop in any category beyond a set limit.

- **Set thresholds in advance.** A threshold chosen after the results are known will tend to be set where the new version happens to pass.
- **Distinguish a regression from noise.** Outputs vary between runs, so a single run can flip a borderline check. The practical response is to repeat borderline checks and to set limits that allow for the variation the team has measured.
**Figure 5.** The release decision for a new prompt version.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    NV["New prompt version run<br/>on the fixed test set"]
    G1{"Every gate check<br/>passes?"}
    G2{"Any category worse than<br/>the agreed limit?"}
    B["Borderline results:<br/>repeat the run"]
    G3{"Repeat within the<br/>agreed variation?"}
    RJ["Blocked, with the<br/>failing outputs attached"]
    RL["Released with the record<br/>of version, model and results"]

    NV ==> G1
    G1 -- "no" --> RJ
    G1 -- "yes" --> G2
    G2 -- "yes" --> B
    G2 -- "no" --> RL
    B ==> G3
    G3 -- "yes" --> RL
    G3 -- "no" --> RJ

    class NV core
    class G1,G2,G3 key
    class B accent
    class RJ caution
    class RL good
```

- **Keep the suite current.** Each new failure found in use should become a check or a test input, so that the suite grows with the failures it has met.

---

## Case Study (illustrative): Checking Shipment-Status Emails

- **Situation:** a logistics firm, Harborline Freight (illustrative), generates shipment-status emails from a prompt that receives a shipment record and writes a short message to the customer.
- **Problem:** the emails were reviewed by hand, but each prompt change needed days of review, so changes were rare and slow. Customers complained about wrong delivery windows that reviewers had not noticed.
- **First attempt:** the team added an overlap metric, comparing each email with a human-written reference. The score rose after a wording change that also introduced an error: the email gained the reference's phrasing but gave the wrong delivery window.
- **Diagnosis:** the metric measured how much the email resembled the reference. It did not check the one fact customers cared about.
- **Actions:**
  1. The team dropped the overlap score as a release gate and kept it only as a trend indicator.
  2. A structural check verified that the email contained a single delivery window and a tracking identifier.
  3. A grounding check extracted every date and time in the email and confirmed that each appeared in the shipment record.
  4. The team calibrated the grounding check on two hundred emails judged by staff, and used the false alarms to refine how time zones were handled.
  5. A test set of three hundred records, including records with late, split and rescheduled deliveries, was run on every change.
- **Result (illustrative):** the grounding check caught the category of error that the overlap metric had missed, and release time fell from days to hours because the checks ran automatically. The team still read a sample of emails each week.
- **Side effects / caveats:** the grounding check flagged valid emails where the record used a different time zone, and the test set did not initially cover multi-leg shipments.
- **Lesson:** the check that mattered was the one that tested the fact customers relied on. A metric that resembles the output is not a check on its correctness.

---

## Open Questions

- **Which automated checks track human judgement across tasks?**
  - Structural and grounding checks are reliable for the properties they test. Whether model-based checks track human judgement across many tasks is still under study.
- **How should a team decide when a suite is complete?**
  - Each new failure suggests a new check, but no general test of completeness is available.
- **How should thresholds be set when the variation between runs is unknown?**
  - Teams measure variation for their own prompts, but published guidance for setting thresholds is limited.

---

## Summary

- **Automated prompt testing** runs a prompt over a fixed set of recorded inputs with programmatic checks, producing repeatable, recorded results.
- The main **layers** are structural, lexical, reference, grounding, execution and model-based checks; each catches different failures.
- **Overlap metrics** such as BLEU (2002) and ROUGE (2004) measure surface similarity, and a high score does not mean a correct output.
- A **harness** comprises the test set, runner, output store, check library and report, and it must separate infrastructure errors from quality failures.
- Every check must be **calibrated** against human verdicts, because it can produce false alarms and misses.
- **Release gates** work best with thresholds set in advance, with repeated runs for borderline checks.
- Each failure found in use should become a new check or test input, so the suite grows with experience.
- An automated pass records that the checks were met. It is not evidence that the output is good.

---

## Self-Check

1. Define automated prompt testing and name the three things a repeatable result requires.
2. List the six layers of automated checks, and give an example of a failure each would catch.
3. Why is a grounding check more valuable than a length check for a customer-facing summary, and why are both useful?
4. What does BLEU measure, and why is a high BLEU score not evidence that an output is correct?
5. Explain how ROUGE's orientation differs from BLEU's.
6. Describe the four components of a test harness and the purpose of the output store.
7. Why must infrastructure errors be recorded separately from quality failures?
8. A check flags 30 outputs, of which 24 are real failures. Compute its precision on this set and explain what a false alarm costs.
9. What is calibration, and what should a team do with a check that cannot agree with human verdicts?
10. Why should release thresholds be set before the results of a new version are known?
11. A team adds a check that rejects any email containing the word "delay". What is the likely effect, and how would you test whether the check is worth keeping?
12. Explain why a model-based check needs validation even though it can judge meaning.

### Answer Key

1. Automated prompt testing runs a prompt over a fixed set of recorded inputs with programmatic checks applied to every output. A repeatable result requires a fixed test set, recorded settings and version, and checks applied the same way each time.
2. Structural: an output with invalid JSON. Lexical: a reply containing a forbidden promise. Reference: an output that does not match a reference answer. Grounding: a date that does not appear in the source. Execution: code that fails to run. Model-based: a reply judged unhelpful by a second model.
3. A grounding check catches invented or wrong facts, which damage trust most. A length check catches only size. Both are useful because the length check is cheap and can catch gross failures, while grounding is harder but addresses the most serious errors.
4. BLEU measures the precision of word sequences in a candidate against a reference, with a brevity penalty. A high score means the output shares words and sequences with the reference, which can happen even when a key condition is reversed.
5. BLEU is oriented towards precision, asking how much of the candidate appears in the reference. ROUGE is oriented towards recall, asking how much of the reference content the candidate contains.
6. The test set holds recorded inputs with identifiers and categories; the runner sends them to the model with the prompt version and settings; the output store keeps every output with its version, model, settings and date; the check library holds named, versioned checks; and the report summarises results. The output store makes later differences explainable.
7. A service outage would otherwise look like a regression in the prompt, leading to wrong conclusions and wasted work on the prompt.
8. Precision is 24 ÷ 30 = 0.8, or 80 per cent. Each false alarm, here 6 of the 30 flagged outputs, sends a reviewer to check an acceptable output, so the cost is review time and possible delay.
9. Calibration is comparing a check's results with careful human verdicts on the same outputs, to measure false alarms and misses. A check that cannot agree with people should be revised to match the criterion, renamed to say what it measures, or removed.
10. A threshold chosen after seeing the results will tend to be set where the new version passes, which makes the gate meaningless. Thresholds set in advance keep the decision honest.
11. The likely effect is many false alarms on acceptable emails that use the word "delay" in other contexts, and possibly a prompt that avoids the word and becomes less accurate. The check could be tested by calibrating it on a set of judged emails and measuring its false alarm and miss rates.
12. A model judge reflects its own training and biases and can be inconsistent, so its verdicts need comparison with human judgement before they are trusted at scale.

---

## Glossary

| Term | Meaning |
|---|---|
| Automated prompt testing | Running a prompt over a fixed set of inputs with programmatic checks and recording the results. |
| BLEU | An overlap metric, proposed in 2002, based on precision of word sequences against a reference. |
| Calibration | Comparing a check's results with careful human verdicts to measure its errors. |
| Check library | The named, versioned set of checks applied to outputs. |
| Grounding check | A check that tests whether facts in an output appear in the supplied source. |
| Harness | The set of components that runs a prompt, stores outputs and applies checks. |
| Infrastructure error | A failure of the model service or network, distinct from a quality failure of the output. |
| Overlap metric | A score based on shared words or word sequences between an output and a reference. |
| ROUGE | An overlap metric, presented in 2004, oriented towards recall of reference content. |
| Release gate | A set of conditions a new prompt version must meet before it replaces the current one. |
