# A.4. Common Prompt Mistakes to Avoid

A marketing assistant asks a model for "a good tagline for our new range" and receives twelve lively options. She chooses one, puts it into a campaign, and only later learns that the chosen phrase is a registered trademark of another company. The request was not wrong in a grammatical sense. It was missing a constraint, it asked for a judgement the model could not make, and nobody checked the output against anything outside the text.

The same pattern recurs in almost every poor prompt: a gap in the request, a gap in the material, and a gap in the checking.

> **Definition — Prompt mistake:** a flaw in the prompt, the material, the examples or the way its output is used, that makes a predictable failure more likely.

**Why it matters**

- Most failures are caused by the person writing the prompt rather than by the tool. They are therefore preventable by a known set of habits.
- Some mistakes produce obviously bad output. The most dangerous produce output that is fluent, specific and wrong.
- Many mistakes are invisible in a single run. They appear only when the same prompt is tested on several inputs or repeated.
- Knowing the common mistakes lets a professional read a poor output as a diagnosis, not as an arbitrary failure.

---

## Mistakes Before the Prompt Is Written

### Mistake 1: no purpose

- **Symptom:** the output is generic, or it answers a question the reader did not have.
- **Cause:** the model chooses its own purpose, which is usually a broad one.
- **Fix:** state the decision, use or reader the output serves. "This summary is for a board member deciding whether to renew the contract" changes the content, not only the length.

### Mistake 2: no finish line

- **Symptom:** the output stops at an arbitrary point, or it is far longer than needed.
- **Cause:** "analyse this" has no defined end.
- **Fix:** define completion: the number of items, the fields that must be filled, or the condition under which the task is finished.

### Mistake 3: no definition of the terms that matter

- **Symptom:** labels such as "high risk", "urgent" or "significant" are applied inconsistently.
- **Cause:** each label has a meaning in the author's head that never reached the page.
- **Fix:** define each category in one line, with a boundary case. "Urgent means the customer reports loss of service; it does not include requests for a refund."

> **Watch out:** a term that feels obvious to the author is often the one the model applies most loosely. Define the words that carry the decision.

---

## Mistakes in the Material and Context

### Mistake 4: the material is missing or incomplete

- **Symptom:** the output confidently answers from general knowledge, or cites details that are not in the source.
- **Cause:** the model fills gaps with what is typical. A model asked about a document it has not been given will still produce a plausible reply.
- **Fix:** paste the material, or the relevant extracts, and instruct the model to rely only on them.

### Mistake 5: the material is overloaded

- **Symptom:** the answer ignores a relevant part or focuses on something peripheral.
- **Cause:** a long, unfocused input dilutes the parts that matter, and the output-generation step has more distractions to weigh.
- **Fix:** include only what the task needs; split very large material into sections and process them separately.

### Mistake 6: the context is assumed rather than stated

- **Symptom:** the answer is accurate in general but wrong for the organisation.
- **Cause:** house rules, legal jurisdiction, product names and approval routes are known to the author and absent from the prompt.
- **Fix:** write down the context a new starter would need, with the reason for each rule.

---

## Mistakes in the Instructions and Constraints

### Mistake 7: contradictory requirements

- **Symptom:** the output satisfies one requirement by quietly breaking another.
- **Cause:** "be brief" and "cover every risk in full" cannot both be met, so the model chooses a resolution the author did not foresee.
- **Fix:** read the prompt as a whole and resolve conflicts by stating the priority.

### Mistake 8: a demand for certainty the model cannot give

- **Symptom:** the output states a confident figure or a precise date without a source.
- **Cause:** the request requires knowledge that is absent, out of date or unavailable within the prompt.
- **Fix:** ask for the source text to be quoted, and instruct the model to write *not stated in the material* when the answer is absent.

### Mistake 9: no permission to be silent

- **Symptom:** every field is filled, including those the material does not support.
- **Cause:** a prompt that expects a value in every field makes an empty field look like a failure.
- **Fix:** allow an explicit "not stated" or "cannot determine" value, and say what the reviewer should do with it.

**Study card — Min and colleagues (2022), "Rethinking the Role of Demonstrations" (EMNLP 2022)**

- **Design:** labelled examples in a prompt were replaced with randomly assigned labels, and performance was compared across tasks and models, including GPT-3.
- **Finding:** replacing correct labels with random ones caused only a small performance drop on classification and multiple-choice tasks.
- **Significance:** the things that matter most in examples are less obvious than their labels; the label space and the distribution of the input text carry much of the effect.
- **Caveat:** the finding describes those task types and models, and it does not mean that labels never matter.

> **Watch out:** an example that looks correct may still teach the wrong thing. Check that every example uses the same categories, format and standard as the instruction.

---

## Mistakes in How the Output Is Used

### Mistake 10: trusting fluency

- **Symptom:** an output is passed on because it reads well, and a later check finds an invented source or number.
- **Cause:** fluent text is produced whether or not it is supported by the material.

> **Definition — Hallucination:** output that is fluent and confident but not supported by the model's inputs or by reliable knowledge.

- A 2023 survey of hallucination in natural language generation, by Ji and colleagues in *ACM Computing Surveys*, describes the phenomenon as a standing problem across tasks.
- **Fix:** require quotations or cited locations in the material, and check a sample against the source before any use.

### Mistake 11: judging a prompt by one run

- **Symptom:** a prompt is declared to work because the first result was good.
- **Cause:** outputs vary between runs, and a single success may be luck.
- **Fix:** run the prompt several times on the same inputs and record the spread, not only the best result. How much outputs vary depends partly on sampling settings, so the spread must be measured rather than assumed.

**Figure 1.** Scores from five runs of one prompt on the same test inputs, showing the spread (illustrative figures).

![Figure 1. Scores from five runs of one prompt on the same test inputs, showing the spread (illustrative figures)](fig-A4-run-spread.svg)

### Mistake 12: no format for the next step

- **Symptom:** a workflow breaks because its next step cannot read the output.
- **Cause:** the output specification was an afterthought.
- **Fix:** name the fields and their order, and test the output in the step that will consume it.

### Mistake 13: asking for reasoning as proof

- **Symptom:** an answer is accepted because its explanation is clear and detailed.
- **Cause:** a reasoning account is text like any other, and it can be fluent without describing what produced the answer.
- **Fix:** treat explanations as claims to check against the material, not as evidence.

### Mistake 14: pasting sensitive material without a decision

- **Symptom:** confidential, personal or restricted material is sent to a tool that is not approved for it.
- **Cause:** the author does not consider where the data goes before the prompt is written.
- **Fix:** decide, before any material is sent, whether the tool and the purpose permit it. If not, remove the identifying detail or use a synthetic example.

**Figure 2.** Where each mistake enters the work, from the prompt to the use of the output.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    W["Before writing<br/>no purpose, no finish line, undefined terms"]
    M["Material and context<br/>missing, overloaded or assumed"]
    I["Instructions and constraints<br/>contradictory, uncertain or without an exit"]
    U["Use of output<br/>fluency trusted, one run judged, format unusable"]
    G["Good practice<br/>specified, tested, checked, recorded"]

    W ==> M ==> I ==> U
    U -. "caught by testing and review" .-> G

    class W,M,I caution
    class U caution
    class G good
```

---

## Diagnosing a Poor Output

When an output is poor, work backward through the same sequence.

1. **Was the purpose stated?** If not, the output's content may be generic.
2. **Was the material present and sufficient?** If not, look for invented detail.
3. **Were the terms defined?** If not, look for inconsistent labels.
4. **Did the constraints conflict?** If yes, look for an unexpected priority.
5. **Was an exit allowed?** If not, look for filled fields that the material does not support.
6. **Was the output tested beyond one run?** If not, the result may not repeat.

**Figure 3.** The places where a poor output can be traced, and the first question to ask in each.

![Figure 3. The places where a poor output can be traced, and the first question to ask in each](fig-A4-stage-map.svg)

> **Key point:** a poor output is evidence about the prompt or the process. Diagnose before rewriting.

---

## Worked Example (Illustrative): A Clean Rewrite

**Situation:** an operations team asks a model to "find the problems in this supplier report".

- **Problems in the request:** no purpose, no definition of "problem", no permission to say nothing was found, no format.
- **Rewritten request:** "This report is for the procurement lead deciding whether to renew the supplier. Using only the report text below, list each delivery failure that the report records, with its date and its stated cause. Define a failure as any delivery more than two days after the agreed date. If the report does not state a cause, write *cause not stated*. If no failures are recorded, write *no failures recorded*. Return a table with the columns date, order, days late and stated cause."

**Figure 4.** Comparing the original request with its rewrite on each element of the diagnosis.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    A["Original: find the problems"]
    B["Vague term: problem<br/>undefined"]
    C["Rewrite defines failure<br/>as more than two days late"]
    D["Original has no exit<br/>for silence"]
    E["Rewrite allows not stated<br/>and no failures recorded"]
    F["Original has no format"]
    G["Rewrite names four columns"]

    A ==> B
    B -.-> C
    A ==> D
    D -.-> E
    A ==> F
    F -.-> G

    class A caution
    class B,D,F caution
    class C,E,G good
```

> **Example:** the rewrite can be tested on a report with known failures, a report with none and a report with missing causes. Each test checks a different mistake.

> **Remember:** the most common mistakes are gaps — in purpose, material, definitions, exits and format — and they can be closed by a short, deliberate addition.

**Case study (illustrative): a tender team's invented facts**

- **Situation:** a bid team used a model to draft the "experience" section of a tender response, from a list of past projects.
- **Problem:** the draft described two projects that were not on the list, and attributed a client to a project that the client had not been part of.
- **Diagnosis:**
  - the material was a bullet list with no dates or client names, so gaps were filled with plausible detail (mistakes 4 and 8);
  - the prompt asked for "a compelling section", which offered no finish line or permission to omit (mistakes 2 and 9);
  - the draft was judged on its tone by one reviewer, not checked against the list (mistake 10).
- **Actions:**
  1. Required that every claim cite a project number from the list.
  2. Allowed the draft to write *not stated* where the list lacked a date or client.
  3. Added a second reviewer who checked each citation against the list.
- **Result (illustrative):** the invented projects did not appear in the next round of drafts, and reviewers spent less time on tone and more on facts.
- **Side effects / caveats:** citations made the draft less fluent, and some sections had many *not stated* entries that the team had to fill from records.
- **Lesson:** a fluent draft is not a checked draft; the prompt must require the evidence, and the review must check it.

**Figure 5.** The repair sequence used by the tender team, from the first draft to the reviewed section.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    D1["First draft<br/>fluent, invented projects"]
    C1{"Does every claim cite<br/>a listed project number?"}
    R1["Return to drafting<br/>with the citation rule"]
    S1["Allow not stated<br/>for missing dates or clients"]
    R2{"Does a second reviewer<br/>match each citation?"}
    OK["Section accepted<br/>with the citation record"]

    D1 ==> C1
    C1 -- "no" --> R1
    R1 -. "redraft" .-> C1
    C1 -- "yes" --> S1
    S1 ==> R2
    R2 -- "no" --> R1
    R2 -- "yes" --> OK

    class D1 caution
    class C1,R2 key
    class R1 accent
    class S1 detail
    class OK good
```

---

## Open Questions

- **Which mistakes are specific to particular tools?**
  - Some failures seem to depend on the model's version and settings. How far the lists of mistakes transfer across tools is not well charted.
- **Can prompt mistakes be detected automatically?**
  - Some signs, such as missing fields and inconsistent labels, are easy to check. Detecting invented content is much harder.
- **Will professionals keep making the same mistakes as tools improve?**
  - Better tools may hide some mistakes more effectively, which could make them harder to see.

---

## Summary

- A **prompt mistake** is a flaw that makes a predictable failure more likely, and most are preventable by known habits.
- Mistakes fall into groups: before the prompt (no purpose, no finish line, undefined terms), in the material (missing, overloaded or assumed context), in the instructions (contradictions, demands for certainty, no exit) and in use (trusting fluency, judging by one run, no format for the next step, asking for reasoning as proof, pasting sensitive material).
- **Hallucination** is the most dangerous mistake, because its output looks finished.
- Examples carry more than their labels suggest; check that every example matches the standard.
- Diagnose a poor output by tracing it back through purpose, material, terms, constraints, exits and testing.
- A short, deliberate addition, such as a purpose, a definition or a permission to write *not stated*, closes most gaps.

---

## Self-Check

1. Define a prompt mistake. Why are most mistakes preventable, and whose responsibility is their prevention?
2. Give two examples of contradictory requirements and explain why the model resolves them unpredictably.
3. Why is "find the problems" an underspecified request? Rewrite it with a definition, an exit and a format.
4. What is the risk of a prompt that expects a value in every field? How would you change it?
5. Explain how a fluent output can be wrong, using the idea of hallucination.
6. What does the Min and colleagues (2022) finding suggest about examples, and why is a correct-looking example not enough?
7. Why should a prompt be judged over several runs rather than one?
8. A reasoning account is clear and detailed. Why is that not evidence that the answer is correct?
9. A colleague pastes a client file into an unapproved tool because it is faster. Which mistake is this, and what should be decided before any material is sent?
10. Describe how you would diagnose a poor output using the six diagnostic questions in the order given above.
11. The tender team case study shows several mistakes at once. Which single change would have closed the most, and why?
12. How would you tell whether a fix for a prompt mistake actually worked?

### Answer Key

1. A prompt mistake is a flaw that makes a predictable failure more likely. Most are preventable because they arise from gaps in purpose, material, terms, constraints or checking that the author can close. Prevention is the responsibility of the person writing and using the prompt.
2. "Be brief" and "cover every risk in full" conflict on length. "Summarise the policy" and "do not use the policy" conflict on the source. The model chooses a resolution that the author did not specify, so the result cannot be predicted from the instruction alone.
3. It has no purpose, no definition of a problem, no exit for silence and no format. A rewrite would state the reader and decision, define a problem with a threshold, allow "no problems recorded" and name the columns of the output.
4. The model fills empty fields with plausible values when the material does not support them. Allow an explicit value such as "not stated", and say what the reviewer does with it.
5. Hallucination is fluent output not supported by the inputs or by reliable knowledge. Fluency is produced whether or not support exists, so text that reads well can carry invented facts.
6. Labels in examples matter less than the label space and the distribution of the input text, at least for the classification and multiple-choice tasks studied. A correct-looking example can therefore still teach the wrong category set or format, so it must match the standard as a whole.
7. Outputs vary between runs, so a single success can be luck. Repeated runs on the same inputs show the spread and whether a result is reliable.
8. An explanation is text, and it can be fluent without describing the process that produced the answer. It is a claim to be checked against the material.
9. It is pasting sensitive material without a decision. Before sending any material, decide whether the tool and purpose permit it; if not, remove identifying detail or use a synthetic example.
10. Ask in order: was the purpose stated; was the material present and sufficient; were the terms defined; did the constraints conflict; was an exit allowed; was the output tested over several runs. Each answer narrows the cause before the prompt is rewritten.
11. Requiring citations to the list closes the most, because it addresses invented projects directly and makes checking possible. The other changes reduce the pressure to invent, but the citation requirement is the one that makes errors visible.
12. Run the original and the fixed prompt on the same test inputs, several times each, including inputs with known failures and inputs where the correct answer is silence. Compare the rate of the target failure, and check that no new failure appears.

---

## Glossary

| Term | Meaning |
|---|---|
| Definition of terms | A short statement of what a category or label means in the prompt, with a boundary case. |
| Finish line | A statement of what counts as a completed task. |
| Hallucination | Fluent, confident output not supported by the inputs or by reliable knowledge. |
| Output format | The fields, order and form the output must take so that the next step can use it. |
| Prompt mistake | A flaw in a prompt, its material, examples or use that makes a predictable failure more likely. |
| Silence option | A permitted answer, such as *not stated*, for when the material does not support a field. |
| Sensitive material | Confidential, personal or restricted information whose handling must be decided before it is sent to a tool. |
