# A.9. Testing Your First Structured Prompts

A recruitment coordinator writes a structured prompt that reads applicant summaries and returns a fixed set of fields: name, role applied for, years of relevant experience and a yes or no for each required qualification. The first run looks excellent. Before she uses the prompt on real applications, she runs it on ten past summaries whose correct fields she already knows.

Three outputs have the wrong number of fields, and one reads "years of experience" from a date range that was not experience at all. The prompt was not wrong in its wording.

It had never been tested on anything except the first example she happened to try.

> **Definition — Test set:** a fixed collection of inputs, each with a known or agreed correct output, used to judge a prompt in the same way every time.

> **Definition — Structured prompt:** a prompt whose output is required to follow a defined set of fields, order and format, so that the result can be read by a person or processed by another step.

**Why it matters**

- A single good result shows that a prompt can work once. A test set shows how often it works and where it fails.
- A structured output is useful only if it is complete and correctly formatted. Those properties can be checked mechanically and should be.
- Testing turns a matter of impression into a record. The record makes it possible to compare versions and to explain a change to a colleague.
- Testing a first prompt is also the best way to learn which parts of a prompt do the work.

---

## Building a Small Test Set

A beginner does not need hundreds of inputs. A set of ten to twenty, chosen with care, is enough to reveal most of the problems a first prompt will meet.

1. **Typical cases.** Include most of the inputs the prompt will see in normal use, so that common behaviour is tested.
2. **Edge cases.** Include inputs at the limits of the rules, such as a candidate with exactly the minimum experience or a summary that omits a field.
3. **Awkward cases.** Include inputs that are unusual in form: missing information, unusual wording, a date range that is not experience, or two conflicting statements.
4. **Known answers.** For each input, write the correct output in advance, or record the agreed answer with the reason.
5. **Keep it fixed.** Do not add, remove or change test items while comparing versions of the prompt, or the comparison is meaningless.

> **Watch out:** a test set built only from easy cases will show a prompt working well and will say nothing about the cases that matter. Deliberately include the inputs most likely to break the prompt.

**Figure 1.** The composition of a first test set, by kind of case.

![Figure 1. The composition of a first test set, by kind of case](fig-A9-test-set-composition.svg)

---

## Writing Criteria a Reader Can Apply

Each test needs criteria that two people would apply in the same way. Criteria written as impressions, such as "good" or "clear", cannot be checked reliably.

- **Structure criteria** are checked mechanically. Does the output contain exactly the required fields, in the required order, with the required format?
- **Content criteria** are checked against the source. Is each value supported by the input? Is each value in the required form?
- **Behaviour criteria** check the rules for missing or unclear information. Does the output write *not stated* where the input is silent, rather than inventing a value?

**Table 1.** Three kinds of criteria for a structured prompt, with how each is checked.

| Kind of criterion | Example | How it is checked |
|---|---|---|
| Structure | Exactly five fields, in the stated order | Automated check or a simple count |
| Content | Each value appears in the source text | Reviewer compares each value with the input |
| Behaviour | Missing values are written as *not stated* | Reviewer checks the edge and awkward cases |

> **Key point:** write the criteria before running the prompt. Criteria written after seeing the outputs tend to excuse the outputs.

---

## Running the Test and Recording the Result

A first test can be recorded in a simple grid: one row per test item, one column per criterion, and a pass or a fail in each cell with a note on any failure.

**Figure 2.** The structure of a first results record, with a pass or fail for each criterion on each test item (illustrative).

![Figure 2. The structure of a first results record, with a pass or fail for each criterion on each test item (illustrative)](fig-A9-results-grid.svg)

The procedure is as follows.

1. Record the prompt version, the model, the date and the settings used.
2. Run each test item once, in the same order each time.
3. Score each output against each criterion, using the criteria already written.
4. Record each failure with the item, the criterion and a short description of what went wrong.
5. Count the items that pass every criterion, and the items that pass each criterion.

> **Remember:** record the failures in words as well as in counts. The words show what to change.

---

## Changing One Thing at a Time

When a test shows failures, the temptation is to rewrite the whole prompt. A beginner should resist it, because a rewrite that improves the result cannot show which change helped.

**Figure 3.** The cycle for revising a first structured prompt: one change, one retest, one record.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    V1["Version 1 tested on fixed set"]
    F["Record failures in words"]
    P{"Is there a failure pattern<br/>with a likely cause?"}
    C["Make one change<br/>to one part of the prompt"]
    T["Retest the same fixed set"]
    CMP{"Did the target failures<br/>fall without new failures?"}
    K["Keep the change<br/>as the next version"]
    B["Undo the change<br/>and try another cause"]

    V1 ==> F ==> P
    P -- "no clear cause" --> G["Add test items that<br/>isolate the failing case"]
    G -. "run the set again" .-> F
    P -- "yes" --> C
    C ==> T ==> CMP
    CMP -- "yes" --> K
    CMP -- "no" --> B
    B -. "try another change" .-> C

    class V1 core
    class F detail
    class P key
    class C accent
    class T key
    class CMP key
    class K good
    class B caution
```

- **Single change:** one part of the prompt is edited, such as the field list or the rule for missing values.
- **Same set:** the retest uses the same items, so any difference is due to the change.
- **Check new failures:** a fix that removes one failure and creates another is not a gain without a note of the trade-off.

---

## Worked Example (Illustrative): The Recruitment Prompt

**Situation:** the first version of the applicant-summary prompt was tested on twelve items: seven typical, three edge cases and two awkward cases.

- **First results:** nine items passed the structure criteria; seven passed the content criteria; five passed the behaviour criteria.
- **Failure pattern:** the three structure failures all came from summaries with a missing qualification line, where the model added a line that was not present.
- **Change 1:** the prompt now states that each required qualification must appear as one field, with *not stated* where the summary is silent.
- **Retest:** the structure failures fell from three to none; a new failure appeared on one awkward item, where the summary used the word "experience" for a volunteering role.
- **Change 2:** the prompt defines what counts as relevant experience, with an example of a role that does not count.
- **Result after two changes:** the set passes every structure criterion and all but one content criterion; the remaining failure is recorded as an open item.

> **Example:** the team could say exactly which change removed which failure, because only one part changed at each step.

> **Watch out:** the team's first set was small, so its results are indicative only. Each new kind of applicant summary is a reason to add test items.

**Case study (illustrative): a first structured prompt in a finance team**

- **Situation:** a finance team began using a prompt to extract invoice fields into a spreadsheet import format.
- **Problem:** the import failed on about one invoice in eight. The team had tested the prompt on three invoices, all from one supplier.
- **Diagnosis:**
  - the test set did not represent the range of invoice layouts;
  - the required format was described in prose, not as field names in a fixed order;
  - no one recorded which invoices failed or why.
- **Actions:**
  1. Built a test set of twenty invoices from six suppliers, including two with unusual layouts.
  2. Wrote the field list with names, order and allowed values, and tested it mechanically on the import format.
  3. Recorded each failure with its cause, and made one change at a time.
- **Result (illustrative):** the import failures fell to about one in fifty on the test set; the two unusual layouts still needed manual checking.
- **Side effects / caveats:** the test set took two days to assemble, and new suppliers required new tests.
- **Lesson:** a first prompt is tested on the range of inputs it will meet, and its format is checked by the system that will use it.

**Figure 4.** How the finance team's import check was added to the testing cycle.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    P["Prompt writes field list"]
    M["Mechanical check against<br/>the import format"]
    F["Failure recorded with<br/>supplier and layout"]
    R["Field names, order and allowed<br/>values written as specification"]
    OK["Import succeeds on the<br/>twenty-invoice set"]

    P ==> M
    M -- "fails" --> F ==> R ==> P
    M -- "passes" --> OK

    class P core
    class M key
    class F caution
    class R accent
    class OK good
```

**Figure 5.** Building the test set for the finance team, by supplier and layout.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    S0["Three invoices from one supplier"]
    S1["Six suppliers in the set"]
    L["Two unusual layouts included"]
    N["Twenty invoices fixed<br/>with known field values"]
    U["Used unchanged for every version"]

    S0 -. "too narrow" .-> S1
    S1 ==> L ==> N ==> U

    class S0 detail
    class S1 key
    class L accent
    class N core
    class U good
```

---

## Deciding How Much Testing Is Enough

- **Ten to twenty items reveal obvious failures** but cannot show that a failure is rare. With ten items, one failure is a tenth of the set; the honest statement is "failed once in ten", not "reliable".
- **A single failure may be a fluke or a pattern.** A second and third occurrence of the same cause turns a fluke into a pattern worth fixing.
- **Repeated runs address variation; more items address coverage.** A first test benefits from both: a handful of items, each run several times.
- **Two reviewers scoring the same outputs** reveal whether the criteria are clear. Where they disagree, the criterion needs rewriting before the results are used.

> **Key point:** the size of a test set is judged by the cost of the failures it might miss, not by a fixed number.

### Common test-set errors

- **Leaking the answer.** The expected answer appears in the prompt, so the test measures copying of the example rather than the task.
- **Testing on the examples.** Items used as examples in the prompt are then used to score it, which proves nothing.
- **Changing items after results.** Items removed or added after seeing results bend the set toward the prompt.
- **Writing criteria after reading outputs.** Criteria shaped by the outputs they are meant to judge will excuse them.

### Keeping the record of the test

- Record the date, the prompt version, the settings and the model for every run, so that the same test can be repeated later.
- Store the test set with the prompt, and state which items have been retired and why.
- Record disagreements between reviewers and how they were resolved, because they show where the criteria need work.

## Open Questions

- **How small can a first test set be and still be useful?**
  - A set of ten to twenty items reveals obvious failures, but the rate of rarer failures can be underestimated. The right size depends on the cost of an error.
- **How should content criteria be checked at scale?**
  - Human checking against the source is reliable but slow, and automated checks cannot yet judge many content criteria.
- **Does a prompt that passes its test set keep passing?**
  - Inputs change over time and models change without notice, so a passing result is a snapshot, not a guarantee.

---

## Summary

- A **test set** is a fixed collection of inputs with known or agreed correct outputs, used to judge a prompt the same way each time.
- Build the set from typical, edge and awkward cases; keep it fixed while comparing versions.
- Write **structure**, **content** and **behaviour** criteria before running the prompt, and make them checkable by two people in the same way.
- Record each run with the prompt version, the model, the date and the settings, and record failures in words as well as counts.
- Revise one thing at a time, retest on the same set and check for new failures.
- A first test set is indicative only; each new kind of input is a reason to extend it.
- Structured outputs should be checked mechanically wherever the consuming system can check them.

---

## Self-Check

1. Define a test set and a structured prompt. What does a test set show that a single good result cannot?
2. Describe the three kinds of case that a first test set should include, with an example of each for a task of your choice.
3. Why should criteria be written before the prompt is run?
4. Distinguish structure, content and behaviour criteria, and say how each is checked.
5. What should be recorded for every test run, and why are failures recorded in words?
6. Why is a rewrite of the whole prompt a poor response to failures on a test set?
7. In the recruitment case, which change removed the structure failures, and what new failure did it reveal?
8. What is the risk of a test set built only from easy cases?
9. A test set passes on ten items but the team is uncertain about the rare cases. What would you do?
10. In the finance case, why was the format described as field names in a fixed order a better specification than prose?
11. How would you tell whether a fix removed a failure without causing an equally serious new one?
12. Name two reasons that a passing test today may fail next month.

### Answer Key

1. A test set is a fixed collection of inputs with known or agreed correct outputs, used to judge a prompt consistently. A single good result shows only that the prompt worked once; a test set shows how often it works and where it fails.
2. Typical cases reflect normal use; edge cases sit at the limits of the rules; awkward cases are unusual in form. For a customer-letter task, typical is a standard refund request, edge is a request exactly at the policy limit, and awkward is a letter in two languages.
3. Criteria written after seeing the outputs tend to excuse the outputs. Writing them in advance makes the judgement consistent and open to challenge.
4. Structure criteria check the form, such as field count and order, and are checked mechanically. Content criteria check that values are supported by the source, and a reviewer compares each value. Behaviour criteria check how the prompt handles missing or unclear information, and a reviewer checks the edge and awkward cases.
5. Prompt version, model, date and settings, and the results for each item and criterion. Failures are recorded in words because the description shows what to change, which counts alone do not.
6. A rewrite changes several things at once, so the cause of any improvement cannot be identified, and new failures may be hidden by the improvements.
7. Stating that each qualification must appear as one field, with *not stated* for silence, removed the structure failures. The change revealed a new failure on an awkward item, where a volunteering role was read as experience.
8. Such a set shows a prompt working well on the cases it can already handle and says nothing about the cases that matter. Awkward and edge cases must be included deliberately.
9. Extend the set with more cases of the rare kind, weighted to the cost of an error, and keep reporting the result as indicative until it is tested further.
10. Field names in a fixed order can be checked mechanically and read by the consuming system. Prose leaves the form to interpretation, so failures are harder to detect and explain.
11. Retest the same fixed set after the change and compare failures before and after. A fix is a gain only if the target failures fall and no new failure appears that is at least as serious.
12. Inputs change over time, and models or their settings can change without notice, so the same prompt can produce different results. The test set may also no longer represent the inputs in use.

---

## Glossary

| Term | Meaning |
|---|---|
| Awkward case | A test input that is unusual in form, such as missing information or conflicting statements. |
| Behaviour criterion | A check on how a prompt handles missing or unclear information. |
| Content criterion | A check that each value is supported by the source and in the required form. |
| Edge case | A test input at the limit of a rule. |
| Fixed test set | A collection of test items that is not changed while versions are compared. |
| Structure criterion | A check on fields, order and format, which can often be applied mechanically. |
| Structured prompt | A prompt whose output must follow a defined set of fields, order and format. |
| Test set | A fixed collection of inputs with known or agreed correct outputs. |
