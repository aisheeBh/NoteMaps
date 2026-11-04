# J.2. Defining Quality Criteria for Outputs

A regional arts council asks a team to "make the grant summaries better". The team rewrites the prompt three times over a fortnight. Each version reads more smoothly than the one before, and nobody can say whether the summaries are any more accurate, complete or useful to the panel that reads them.

The word "better" has no content. It names a feeling, and the feeling differs between the people who hold it. Until the team states what a good summary must contain, must not contain and must be able to do, no evaluation can say whether a prompt has improved.

> **Definition — Quality criterion:** a stated property that an output must have, or must not have, written so precisely that a competent reviewer given only the criterion and the output can reach a verdict that other competent reviewers would also reach in most cases.

**Why it matters**

- **Evaluation measures criteria, not intentions.** Whatever the criteria say is what gets measured. A vague criterion produces a vague measurement, and an incorrect one produces a confident but wrong result.
- **Criteria decide what the prompt is optimised for.** Once a team measures brevity, prompts grow shorter; once it measures citations, prompts add citations. The criteria shape the prompt as well as judging it.
- **Criteria make disagreement visible.** When two stakeholders hold different criteria, the disagreement can be discussed. When they hold the same word with different meanings, the disagreement only appears later as a dispute about individual outputs.
- **Criteria are the basis for every other method.** Human rating, automated checks, model judges and metrics all depend on criteria. A weak criterion weakens each of them.

---

## Quality Is a Set of Characteristics

Quality is not a single property. Software engineering has long treated it as a set of characteristics, each of which can be specified, measured and traded against the others. The international standard ISO/IEC 25010 is a current example. Its 2023 edition defines a product quality model with nine top-level characteristics, each divided into subcharacteristics, and describes the model as a reference for specifying, measuring and evaluating quality. The 2023 edition renamed the characteristic formerly called usability to interaction capability, and the earlier 2011 edition is no longer current.

The standard is written for software and ICT products rather than for prompts, and it should not be applied as a checklist to prompt outputs. Its value here is structural. It shows that a word such as "quality" should be decomposed into named parts, and that each part needs its own definition.

Its functional suitability characteristic, for example, is broken into functional completeness, functional correctness and functional appropriateness. Those three distinctions carry over directly to a summary: one can be complete but wrong, correct but incomplete, or correct and complete but aimed at the wrong reader.

> **Key point:** decompose quality until each part can be checked. A part that cannot be checked is still a feeling, however carefully it is named.

---

## The Dimensions That Usually Matter

Most prompts for professional outputs need some combination of the dimensions below. Each has its own kind of evidence, and not every dimension applies to every task.

**Table 1.** Common dimensions of prompt output quality, the question each answers and the kind of evidence that can check it.

| Dimension | Question it answers | Typical evidence |
|---|---|---|
| Correctness | Do the claims agree with the source material? | Comparison with source text, reference answers or expert verdicts |
| Completeness | Are all required items present? | Checklist of required items drawn from the task specification |
| Relevance | Does the output answer the question that was asked? | Reviewer verdict against the stated question |
| Format compliance | Does the structure match the specification? | Automatic parsing and field checks |
| Audience fit | Is the register, length and level of detail right for the reader? | Reviewer verdict against a stated reader profile |
| Policy compliance | Does it avoid prohibited content and follow the rules that apply? | Rule checks and reviewer verdicts against the policy text |
| Efficiency | Is the output as long, costly and slow as the task needs? | Token count, latency and cost per output |
| Consistency | Do similar inputs get similar treatment? | Repeated runs and comparisons across matched inputs |

- **Correctness** is usually the most important and the hardest. It requires a source, and a source is not always available in the prompt.
- **Completeness** is easier to check when the task states its required items in advance. A summary that must cover four named risks can be checked for all four.
- **Format compliance** is the most mechanical. It is worth checking automatically, but passing it says nothing about content.
- **Audience fit** is often neglected because it is hard to state. It can be stated as a reader with a named role and a stated level of prior knowledge.

> **Watch out:** the easiest dimensions to measure are format and length. A team that measures only those will optimise for them, and the output may become tidy and wrong.

---

## Gates and Graded Criteria

Criteria differ in how they combine. Some are **gates**: an output that fails one is unacceptable, whatever else it does well. Others are **graded**: they contribute to a score, and an output can be better or worse on them.

- **Gate** — "No clause number, date or amount may appear unless it is in the supplied policy text."
  - A single invented figure fails the output, however fluent it is.
- **Graded** — "The summary is organised so that the most important risk appears first."
  - An output can be more or less well organised.

**Figure 1.** How gates and graded criteria combine into a decision.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    O["One output from the test set"]
    G1{"Passes every gate?"}
    G2{"Any gate failed"}
    X["Rejected, whatever its other<br/>qualities, and logged with the reason"]
    S["Graded criteria scored<br/>on the agreed scale"]
    W["Scores combined only after<br/>each criterion is reported"]
    R["Reported with its gate record"]

    O ==> G1
    G1 -- "no" --> X
    G1 -- "yes" --> S
    S ==> W ==> R
    X -. "counted in the failure rate" .-> R
    G2 -.-> X

    class O core
    class G1 key
    class G2 caution
    class X caution
    class S accent
    class W detail
    class R good
```

> **Watch out:** a weighted total can hide a gate failure. An output that scores well on tone, length and structure can still contain an invented figure. Report gate failures separately, and never let a high graded score compensate for one.

---

**Figure 2.** A weighted total that hides a gate failure (illustrative figures).

![Figure 2. A weighted total that hides a gate failure (illustrative figures)](fig-J2-gate-masking.svg)

---

## Writing a Criterion a Reviewer Can Apply

A criterion is usable when it names something observable. Adjectives such as "professional", "helpful", "clear" and "accurate" are not criteria on their own, because each reviewer brings a different meaning to them. They can become criteria once the observable property behind them is named.

A practical test is to give the criterion to two people who did not write it, along with a few outputs, and ask them to apply it. Where they disagree, the criterion is not yet specific enough.

**Worked example (illustrative): from a vague word to a checkable criterion**

1. **Vague:** "The reply should sound professional."
2. **Question:** what would a reviewer look for in the text to decide?
3. **Observable properties:** the reply addresses the customer by surname; it contains no contractions; it does not use exclamation marks; it does not apologise more than once.
4. **Criterion:** "The reply uses the customer's surname in the opening line, contains no contractions or exclamation marks, and apologises at most once."
5. **Test:** two reviewers applying this to twenty replies agree on the verdict for most of them. Where they do not, the wording is revised.

> **Example:** the revised criterion can be checked in seconds for some parts and by reading for others. Both are acceptable; what matters is that the verdict does not depend on who applies it.

> **Watch out:** a criterion that restates an instruction, such as "the reply follows the instructions", is circular. It can only be checked by asking whether the instructions were followed, which is the question the criterion was supposed to answer.

---

## Criteria Are Discovered as Well as Written

Teams often assume that criteria are written first and applied afterwards. Research on how people grade model outputs shows that the process runs in both directions.

**Study card — Shankar and colleagues (2024), "Who Validates the Validators?" (UIST 2024)**

- **Design:** the authors built EvalGen, a tool in which a language model proposed evaluation criteria and candidate checks, and users graded a subset of outputs so that the tool could choose the checks that matched those grades. 
- **Finding:** the authors reported "criteria drift". Participants needed criteria to grade outputs, but grading outputs changed their criteria. Some criteria depended on the outputs the participants had seen rather than being defined in advance, and participants sometimes returned to change earlier grades.
- **Significance:** a criterion is a hypothesis to be tested against outputs. Teams should expect the first version to change and should record each version.
- **Caveat:** the study examined one tool and a small set of participants, so its size in other settings is not established.

> **In practice:** draft criteria first, grade a small sample of outputs against them, note every case where the criteria seemed to fail, and revise. Record each revision with the outputs that prompted it, so that later evaluations can see why the criteria changed.

**Figure 3.** Quality decomposed into dimensions, each of which must become a checkable criterion.

![Figure 3. Quality decomposed into dimensions, each of which must become a checkable criterion](fig-J2-quality-tree.svg)

**Figure 4.** The criteria drafting cycle.

![Figure 4. The criteria drafting cycle](fig-J2-drafting-cycle.svg)

---

## Priorities and Conflicts

Criteria conflict. A reply that is complete may be too long; a summary that is brief may omit a required risk; a classifier that never misses a safety issue may flag many harmless complaints. The team must decide the priority before the results arrive, because deciding afterwards invites choosing the ordering that favours the preferred version.

- **Stakes decide priority.** For a safety flag, missing a real case is usually worse than flagging a harmless one, so recall of the flag matters more than its precision. Recall, the share of real cases a check catches, is the measure that matters most here.
- **Conflicts should be recorded.** A written statement such as "when brevity and completeness conflict, completeness wins for risk items" resolves most disputes before they begin.
- **Some criteria are not negotiable.** Legal, safety and confidentiality requirements are gates, not trade-offs.

**Figure 5.** Setting priorities before results arrive.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    C["Candidate criteria"]
    Q1{"Does the output fail if it<br/>misses a risk or breaks law?"}
    Q2{"Does a trade-off between<br/>two criteria arise?"}
    G["Gate: fixed, not traded"]
    P["Ranked trade-off:<br/>written before results"]
    T["Stylistic or convenience<br/>criterion: graded"]
    V["Priority record<br/>with owner and date"]

    C ==> Q1
    Q1 -- "yes" --> G
    Q1 -- "no" --> Q2
    Q2 -- "yes" --> P
    Q2 -- "no" --> T
    G ==> V
    P ==> V
    T ==> V

    class C core
    class Q1,Q2 key
    class G caution
    class P accent
    class T detail
    class V good
```

> **Key point:** a set of criteria is a decision about what matters most. Writing the priorities down is part of defining the criteria, not a separate task.

---

## Who Writes the Criteria

- **The accountable owner** decides what the output is for and which failures matter.
- **Domain experts** supply the correct standard, such as the policy text, the regulation or the professional convention.
- **The people affected** by the output identify failures that experts may overlook, such as a reply that is technically right but confusing to the reader.
- **The prompt author** writes the first draft of the criteria and tests them, but should not be the only judge of them.

---

## Case Study (illustrative): Criteria for a Grant Summary

- **Situation:** a regional arts council receives about four hundred grant applications a cycle. A staff member uses a prompt to summarise each application for an assessment panel. The summary is meant to let panel members decide which applications to read in full.
- **Problem:** panel members report that some summaries are pleasant to read but omit the budget ceiling, the applicant's previous funding record or the claimed audience numbers. Other summaries are long and repeat the application's own language.
- **Diagnosis:** the team had never written down what a summary must contain. The prompt said only "summarise the key points". The first evaluation used impressions, so the summaries were judged on how they read.
- **Actions:**
  1. The owner and two panel members listed the fields a summary must carry, marking the budget ceiling and the funding record as gates.
  2. The team set a length budget, graded for proportion rather than gated.
  3. They drafted a criterion for each required field, and tested the criteria by having two staff members apply them to thirty applications.
  4. Disagreements showed that "claimed audience" was ambiguous. The criterion was changed to require the stated number and the source of the estimate.
  5. The criteria were recorded as version 2, and the summaries were re-evaluated.
- **Result (illustrative):** on the 30-application set, gate failures fell from frequent to rare, and the two staff members agreed on most verdicts after the wording change. Panel members reported fewer missing budget figures.
- **Side effects / caveats:** the criteria took two weeks to agree, and the panel asked for a field the team had not included. Criteria had to be re-versioned.
- **Lesson:** most of the improvement came from writing criteria, not from rewording the prompt. The disagreement between reviewers was the most useful signal in the process.

---

## Open Questions

- **How can criteria for open-ended tasks be made complete?**
  - No list of dimensions is guaranteed to capture every failure. Methods for discovering unanticipated failure modes are still developing.
- **Can criteria written for one model remain valid when the model changes?**
  - Criteria describe the desired output, which should not change, but the wording needed to satisfy them may. How often criteria need revision is unknown.
- **Who should arbitrate when stakeholders disagree about what quality means?**
  - Organisational authority settles the matter, but the basis for a good decision is not well established.

---

## Summary

- A **quality criterion** is a property an output must have or must not have, specified so that competent reviewers reach the same verdict in most cases.
- Quality is a set of characteristics. ISO/IEC 25010:2023 shows the value of decomposing it into named parts, though it is written for software rather than prompts.
- The common dimensions are **correctness**, **completeness**, **relevance**, **format compliance**, **audience fit**, **policy compliance**, **efficiency** and **consistency**.
- **Gates** make an output unacceptable on failure; **graded** criteria contribute to a score. A weighted total must never compensate for a gate failure.
- Adjectives become criteria only when the observable property behind them is named and tested with reviewers who did not write it.
- Criteria are discovered as well as written. The Shankar and colleagues study reported criteria drift, so each version should be recorded.
- Priorities must be set before results arrive, and risk-related criteria usually outrank stylistic ones.
- The accountable owner, domain experts, affected people and the author each contribute, and the author should not be the only judge.

---

## Self-Check

1. Define a quality criterion, and state the test that shows it is usable.
2. Why is "the output should be better" not a criterion? Rewrite it as one observable criterion for a customer reply.
3. What does ISO/IEC 25010:2023 contribute to thinking about prompt quality, and what should it not be used for?
4. Name three dimensions of output quality, and give an example of evidence that could check each.
5. Distinguish a gate from a graded criterion, with one example of each for a claims summary.
6. Why can a weighted total mislead when a gate has failed?
7. Explain "criteria drift" and what it implies for how a team should record its criteria.
8. A safety flag must catch any reply that mentions injury. Which matters more here, missing a real case or flagging a harmless one, and why?
9. Why is a criterion that says "the reply follows the instructions" circular?
10. A team's criteria are written by the prompt author alone. Name two problems this can cause and two people who should also contribute.
11. A summary tool is judged mainly on length and tidy structure. What failure could go unnoticed, and what criterion would catch it?

### Answer Key

1. A quality criterion is a stated property that an output must or must not have, specified so that a competent reviewer with only the criterion and the output reaches a verdict other reviewers would also reach in most cases. The test is to give it to two people who did not write it, with a few outputs, and check whether they agree.
2. "Better" names no observable property, so different people apply it differently. A criterion might be: "The reply addresses the customer by surname in the first line, contains no exclamation marks and apologises at most once."
3. It offers a structured decomposition of quality into named characteristics and subcharacteristics, each with a definition, so that quality is broken into parts that can be specified and measured. It is written for software and ICT products, so it should not be applied as a checklist to prompt outputs.
4. Correctness: comparison with source text or expert verdicts. Completeness: a checklist of required items from the task specification. Format compliance: automatic parsing and field checks.
5. A gate is a criterion whose failure makes the output unacceptable, such as an invented amount in a claims summary. A graded criterion contributes to a score, such as how clearly the summary orders the risks.
6. A high score on other criteria can offset the gate failure, so the output looks acceptable when it is not. Gate failures should be reported separately and counted in the failure rate.
7. Criteria drift is the change in criteria that occurs while people grade outputs, because grading reveals cases the criteria did not anticipate. A team should record each version of its criteria together with the outputs that prompted the change.
8. Missing a real case is usually worse, because a safety issue passes unflagged. Flagging a harmless complaint costs review time. The criterion should therefore prioritise recall of the flag, and the trade-off should be recorded in advance.
9. The criterion asks whether the instructions were followed, which is the question the criterion was meant to answer. It gives no observable property that a reviewer can check independently.
10. The author may judge outputs against their own expectations, and may miss failures that others would notice, so the criteria may be narrow or biased. The accountable owner, domain experts, and the people who receive the output should also contribute.
11. Failures of content, such as an invented figure or a missing required risk, could go unnoticed because the output is short and well structured. A criterion for completeness of required items and for correctness against the source would catch it.

---

## Glossary

| Term | Meaning |
|---|---|
| Audience fit | Whether the register, length and detail suit the stated reader. |
| Criteria drift | Change in evaluation criteria that occurs while outputs are being graded. |
| Gate | A criterion whose failure makes an output unacceptable regardless of other qualities. |
| Graded criterion | A criterion that contributes to a score on an agreed scale. |
| Interaction capability | The renamed usability characteristic in ISO/IEC 25010:2023. |
| Quality criterion | A stated property an output must or must not have, specified so that reviewers can apply it consistently. |
| Quality characteristic | A top-level category of quality in a quality model, subdivided into subcharacteristics. |
| Policy compliance | Whether an output avoids prohibited content and follows the rules that apply. |
| Format compliance | Whether an output's structure matches its specification. |
