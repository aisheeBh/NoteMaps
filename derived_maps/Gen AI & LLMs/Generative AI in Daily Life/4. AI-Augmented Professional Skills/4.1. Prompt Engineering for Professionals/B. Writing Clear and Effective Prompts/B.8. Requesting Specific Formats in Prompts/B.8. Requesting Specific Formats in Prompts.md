# B.8. Requesting Specific Formats in Prompts

A procurement lead asks an AI model to "compare these three suppliers in a clear format" and receives a long essay, with the prices in the fourth paragraph and the recommendation last. A colleague asks for one table with a row per supplier, then three bullets of recommendation, in under 200 words, and gets a usable answer within a minute. The difference is not the model's ability; it is that the second request states the shape of the answer in words that leave little to guess.

Format is part of what a prompt asks for. Every output has an order of parts, a length, a tone and a set of names for what it contains, and the model must choose all of them if the prompt does not. Choosing well is not the same as obeying a template, and a format that is too strict can cost the answer its quality.

> **Definition — Format requirement:** a plain-language statement, inside a prompt, of the shape the output must take: the order and headings of its parts, how many items it holds, the names of its fields, its tone and length, and, where useful, an example of the intended shape.

**Why it matters**

- A model that is not told the shape of an answer will choose one. The choice may be reasonable for a general reader and wrong for the person who must use the output.
- Format determines whether an output can be checked. A fixed set of parts lets a reviewer find the price, the owner or the deadline in seconds; a free essay hides them.
- Format determines whether an output can be reused. A briefing that always has the same sections can be compared month by month, pasted into a report or read by a colleague who was not present when it was written.
- Format carries a cost. Requirements that are too tight can reduce the quality of the content, so the format must be chosen, not maximised.
- Requesting a format is one of the cheapest improvements to a prompt, and one of the most often left out because it seems obvious.

---

## What a Format Statement Can Specify

A complete format statement covers the parts of the output that a reader would otherwise have to guess. Most of them can be written in one or two plain sentences.

**Figure 1.** The parts a format statement can specify, each closing a different gap that a model would otherwise fill by its own choice.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    F["Format requirement<br/>stated in plain words in the prompt"]
    O["Order of parts<br/>the sequence the reader meets"]
    H["Headings and labels<br/>exact names for each part"]
    N["Counts and limits<br/>items, words, sentences"]
    D["Field names<br/>what each item must contain"]
    T["Tone and register<br/>voice, audience, jargon"]
    X["Example of the shape<br/>one worked instance"]
    M["Missing-content rule<br/>what to write when nothing applies"]

    F ==> O
    F ==> H
    F ==> N
    F ==> D
    F ==> T
    F ==> X
    F ==> M

    class F core
    class O,H,N,D,T key
    class X good
    class M accent
```

### Order and headings

- **Order** is the sequence in which parts appear.
  - *e.g.* "Start with the recommendation, then the reasons, then the risks."
- **Headings** name each part exactly, so that the reader can find it and a checker can confirm it is present.
  - *e.g.* "Use three headings, spelled exactly: Recommendation, Risks, Open questions."
- Order matters most when the reader acts on the first thing they read. A decision-maker who needs the recommendation first should not find it at the bottom of an essay.
- Specify the order even when it seems obvious. Models do not share a house style, and the default order may not be the one the reader expects.

### Counts and limits

- **Counts** fix how many items an output contains.
  - *e.g.* "Give exactly three options," or "No more than two decisions."
- **Limits** fix length, measured in words, sentences or paragraphs.
  - *e.g.* "Under 200 words in total, and no more than 30 words per risk."
- A count is checkable by a person in seconds. A limit stated only as "brief" is not checkable at all.
- Counts also control completeness. A requirement for exactly three options prevents both the one-option answer and the twelve-option list.

### Names of fields

- **Fields** are the named pieces of information each item must carry.
  - *e.g.* for each risk: the risk, its owner, its due date and its likelihood.
- Name the fields in the same words the reader uses. A field called "impact" means little to a reader who thinks in "cost of delay".
- State what a field may contain. "Likelihood: one of low, medium or high" is a field definition; "likelihood" alone invites a paragraph.

### Tone and length

- **Tone** sets the voice, the audience and the treatment of jargon.
  - *e.g.* "Write for a finance director who does not work in logistics. Define any technical term on first use."
- Tone is a request for register, not for accuracy. A model asked for a confident tone will sound confident whether or not its content is correct.
- **Length** should be stated as a number wherever possible, because a number is what the reader can check.

### An example of the shape

- **A worked example** of the intended output, even a short one, shows the shape more precisely than a description.
  - The example should be short and should use placeholder content, so that the model does not copy its facts.
- Give one example, not several. Several examples tend to pull the output toward their common features, sometimes unintentionally.
- Mark the example clearly as the shape to follow, not as content to reuse.

### A rule for missing content

- A format that requires a field will be filled even when the input does not contain the information. This is a common source of invented values.
  - *e.g.* "If no owner is named in the source, write 'owner not stated'."
- A missing-content rule is one of the most valuable lines in a format statement, because it converts a silent guess into a visible gap.

> **Key point:** a format statement works when each part can be found, counted and checked. If a rule cannot be checked, rewrite it until it can.

> **Watch out:** machine-enforced structures, such as schemas and parsing rules, are a separate technical subject. Stating the shape in plain words comes first in every case, because a machine-enforced structure still needs a human-readable definition of what each part means.

---

## Making a Format Unambiguous

A format statement is unambiguous when two competent readers would produce outputs of the same shape. Most ambiguity comes from a small set of words that sound precise but are not.

### Replace vague adjectives with limits

- Words such as "brief", "clear", "professional", "detailed" and "short" describe a feeling, not a shape. Each reader holds a different threshold.
- Replace each adjective with a limit, a name or an example.

**Table 1.** Vague format instructions beside unambiguous versions, and what a reader can check in each.

| Vague instruction | Unambiguous version | What a reader can check |
|---|---|---|
| "Keep it brief" | "Under 150 words in total" | The word count |
| "Use clear headings" | "Three headings, spelled exactly: Summary, Risks, Next steps" | Presence, order and spelling |
| "Give a few options" | "Exactly three options, each with one advantage and one drawback" | Count and the two required fields |
| "Use a professional tone" | "Write in the third person, with no first person, and define any acronym on first use" | Pronouns and definitions |
| "Include the key numbers" | "Include the unit price, the lead time in days and the minimum order quantity" | Presence of each named figure |

- The right-hand column is the test. If a requirement cannot be placed in that column, it is not yet a requirement.

### Define each part once

- Define each named part in one place, with what it contains and what it excludes.
  - *e.g.* "Risks: events that could delay delivery by more than five working days. Do not list general market risks."
- A definition that appears twice in different words invites the reader to treat them as different things.

### Show the shape rather than only describing it

- A small skeleton with the headings, counts and placeholders often clarifies a requirement faster than paragraphs of description.
- The skeleton should use placeholders such as [supplier name] or [date], so that the model fills the structure rather than copying example content.

### Say what to do when content is missing

- Give the rule before the gap appears. "If the source contains no lead time for a supplier, write 'not stated' in that cell" removes the need for the model to decide.
- Say how to handle conflicts in the source. "If two documents disagree, report both and name them" prevents a silent choice between them.

> **Watch out:** an adjective that sounds like a requirement may be a preference. "Concise" tells the model to care about length without telling it how much length is wanted, so the output will vary with the model's own sense of concision.

---

## Strictness and Content Quality

A format requirement can help the reader and still harm the content. The more tightly the layout is fixed, the less room the model has to reason in the way that suits the task. The trade-off is measurable, and it has been studied.

### What the studies report

**Study card — Tam and colleagues (2024), "Let Me Speak Freely? A Study on the Impact of Format Restrictions on Large Language Model Performance" (EMNLP 2024, Industry Track)**

- **Design:** language models were asked to answer a range of tasks, including reasoning tasks and domain-knowledge questions, both in free-form text and under format restrictions of several kinds.
- **Finding:** the authors reported a significant decline in the reasoning ability of the models under format restrictions. Stricter format constraints generally produced larger drops on reasoning tasks.
- **Significance:** asking for a layout is not free. When the task requires working something out, a strict layout can reduce the quality of the working as well as the appearance of the answer.
- **Caveat:** the paper concerns particular models and tasks, and the size of the effect varies. It supports caution, not a universal rule.

> **Watch out:** the Tam and colleagues finding is about reasoning. For a simple lookup, a fixed layout may cost little, and it may improve consistency. The trade-off depends on the task.

**Figure 2.** Strictness of a format requirement against the quality of content on a reasoning-heavy task (schematic).

![Figure 2. Strictness of a format requirement against the quality of content on a reasoning-heavy task (schematic)](fig-B8-strictness-tradeoff.svg)

### Format changes results

**Study card — He and colleagues (2024), "Does Prompt Formatting Have Any Impact on LLM Performance?" (arXiv preprint, 2024)**

- **Design:** the same content was presented to OpenAI's GPT models in plain text, Markdown, JSON and YAML, and performance was compared across several tasks.
- **Finding:** the choice of format changed results. For GPT-3.5-turbo, performance varied by as much as 40 per cent on a code translation task, depending on the template. The larger GPT-4 was described as more robust to these variations.
- **Significance:** the same instruction, presented in a different layout, can produce a different result. A format is part of the prompt and must be tested as one.
- **Caveat:** the results concern the models and tasks studied, and a format that is robust in one model may not be robust in another.

### Practical consequences

- **Loose wording for reasoning, fixed layout for delivery.** A common response to the trade-off is to let the analysis take a natural form and to impose the fixed layout on the final answer, or on a separate record, once the content is settled.
  - This is a practical approach, not a result established by the studies above.
- **Test the layout on the task.** A layout that is harmless for extraction may damage an analytical task. The test is the content, not the look of the output.
- **Stricter is not always safer.** A strict layout that forces a wrong answer into a confident-looking field is worse than a loose answer that says the question cannot be answered from the source.
- **Match strictness to consequence.** Where the output feeds a system or a decision that is hard to reverse, the layout should be strict and tested. Where it is a first draft for a colleague to edit, a loose layout is often enough.

> **Key point:** strictness is a choice with a cost. Fix the parts that the reader needs in order to act and check; leave open the parts the model must reason through.

---

## Choosing How Strict to Be

The choice of strictness can be set out as a sequence of questions about the task and its reader.

**Figure 3.** Choosing how strict a format requirement should be, by who reads the output and what kind of task it is.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    S["Format decision for a task"]
    Q1{"Does the output feed a fixed<br/>layout that someone else reads?"}
    Q2{"Is the task mainly reasoning<br/>or judgement?"}
    L1["Name the parts and their order,<br/>keep the wording free"]
    L2["Let the reasoning take its natural form,<br/>then request the fixed layout"]
    L3["Fix every part, count and limit,<br/>and test the spread"]
    W["Add an example of the shape<br/>and a missing-content rule"]

    S ==> Q1
    Q1 -- "no" --> L1
    Q1 -- "yes" --> Q2
    Q2 -- "yes" --> L2
    Q2 -- "no" --> L3
    L1 ==> W
    L2 ==> W
    L3 ==> W

    class S core
    class Q1,Q2 key
    class L1 detail
    class L2 accent
    class L3 good
    class W good
```

- **Is the output read in a fixed layout by someone else?** If not, name the main parts and their order, and leave the wording to the model.
- **Is the task mainly reasoning or judgement?** If so, let the analysis run in its natural form and request the fixed layout for the final answer.
- **Is the task mainly retrieval or classification?** If so, the layout can be fixed in full, and every part, count and limit tested.
- **In every case,** add an example of the shape and a missing-content rule, because these cost little and prevent the most common silent errors.

---

## Applying a Layout in Practice

### Worked example (illustrative): a monthly project briefing

- **Situation:** a project management office at a construction firm, Calder Build (illustrative), wants a monthly briefing drafted from project status notes, for a board that reads many briefings in one sitting.
- **First request:** "Write a monthly update for the board covering status, risks and decisions. Keep it clear and concise."
- **Result:** the status sometimes appeared three times, the risks were listed with no owner, and the decisions were sometimes requests for information rather than decisions. Length varied from one project to the next by a factor of about four.
- **Revised request:** the layout, stated in words:
  1. **Status:** one line, using one of three words: On track, At risk or Off track.
  2. **Top three risks:** exactly three, each with a name, an owner and a due date. If the notes name no owner, write "owner not stated".
  3. **Decisions needed:** at most two, each as a yes-or-no question for the board.
  4. **Notes:** no more than 80 words, with anything the board does not need to act on.
  5. Write for a board member who has not seen the project before, and define any term that is specific to the project on first use.

**Figure 4.** The layout requested for the monthly briefing, shown as its sections, their order and their limits (illustrative layout).

![Figure 4. The layout requested for the monthly briefing, shown as its sections, their order and their limits (illustrative layout)](fig-B8-briefing-layout.svg)

- **Checked result (illustrative figures):** across a test set of twelve project notes, the revised layout produced the four sections in the same order every time, and every risk had an owner or the phrase "owner not stated". Two notes contained no decision, and the layout gave "none this month" as the decision content.
- **Lesson:** the improvement came from counts, limits and a missing-content rule. The tone instruction changed little, which is typical: specifying what is measurable matters more than adjectives.

> **Watch out:** the figures in this example are illustrative figures, not results from a real firm.

---

## Testing the Format

A format that looks right in one output may fail across many. The test set should include awkward inputs: notes with no owner, notes with two conflicting dates, and notes with no decisions at all.

### Format requirements can be checked without a human judge

**Study card — Zhou and colleagues (2023), "Instruction-Following Evaluation for Large Language Models" (arXiv 2023)**

- **Design:** a benchmark of about 500 prompts, each containing one or more instructions that a program can verify, drawn from 25 types of verifiable instruction. Responses were checked by code rather than by human raters or model judges.
- **Finding:** the benchmark gave a reproducible way to measure whether a model followed explicit instructions about the shape of its output.
- **Significance:** a requirement written so that a program can check it is a requirement that can be tested at scale. This is the professional test for any format statement: could a simple check say yes or no to it?
- **Caveat:** a benchmark measures compliance with the instructions it contains. It does not show that compliance produces good content, which is a separate question from the cost of strictness to reasoning.

### Revise the format one change at a time

**Figure 5.** Revising a format request after testing, until every output meets the stated parts, counts and content rules.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    S["Run the format request<br/>on a fixed set of inputs"]
    Q1{"Does every output contain every<br/>required part in the right order?"}
    Q2{"Do counts and limits hold<br/>across the whole set?"}
    Q3{"Is the content still correct<br/>when the layout is applied?"}
    A1["Name the missing part exactly<br/>and state its position"]
    A2["State each limit as a number<br/>and count it in every test"]
    A3["Loosen the layout for the reasoning<br/>and fix it for the final answer"]
    OK["Adopt the version<br/>and log it with its test results"]

    S ==> Q1
    Q1 -- "no" --> A1
    Q1 -- "yes" --> Q2
    Q2 -- "no" --> A2
    Q2 -- "yes" --> Q3
    Q3 -- "no" --> A3
    Q3 -- "yes" --> OK
    A1 -.-> S
    A2 -.-> S
    A3 -.-> S

    class S core
    class Q1,Q2,Q3 key
    class A1,A2 accent
    class A3 accent
    class OK good
```

- Change one part of the requirement at a time, so that any change in results can be traced to it.
- Keep the test set fixed between versions, so that the outputs can be compared fairly.
- Count the failures in each category: missing parts, wrong counts, exceeded limits and wrong content. A version that fixes one category while damaging another is not an improvement.

---

### Case study (illustrative): a housing association's complaint summaries

- **Situation:** Ashgrove Housing (illustrative) receives tenant complaints by email and needs a standard summary for its repairs team, with a deadline and a category for each.
- **Problem:**
  - The first prompt asked for "a structured summary" and produced layouts that varied from one officer to the next.
  - Deadlines were sometimes missing, and sometimes a date from the email quoted as a deadline when it was only the date of the complaint.
  - When officers asked for a strict nine-field form, the category was often right, but summaries of complaints about damp and mould, which needed a judgement about urgency, were noticeably less accurate.
- **Diagnosis:**
  - The layout had been fixed for the whole task, including the judgement about urgency, which needed room to reason.
  - No missing-content rule existed, so absent deadlines were filled by the nearest date.
  - No test set existed for the awkward cases.
- **Actions:**
  1. Kept the nine fields as a fixed final record, with a field for "deadline not stated".
  2. Let the urgency judgement be written as a short free-text note before the record was completed.
  3. Added a test set of forty past emails, including damp and mould complaints, and scored every version on field presence, deadline accuracy and urgency.
  4. Required a reviewer to check every urgent summary before it reached the repairs team.
- **Result (illustrative figures):** the fixed record was complete in all test cases, deadlines were no longer taken from the complaint date, and the urgency judgements recovered most of their earlier accuracy.
- **Side effects / caveats:** the two-stage process took slightly longer, and the reviewer step was needed for every urgent case, which the team had not budgeted for.
- **Lesson:** a fixed layout is most useful at the point of delivery. Forcing it onto the reasoning that precedes delivery can weaken the content the layout is meant to carry.

---

## Watch Out for These Traps

> **Watch out:** a strict layout can make an answer look complete when a field has been filled with a guess. A missing-content rule is what makes the gap visible.

> **Watch out:** asking for "the same format as before" relies on the model's memory of an earlier reply, which it may not have. Restate the format in every request.

> **Watch out:** examples in a format statement are copied as readily as they are followed. Use placeholder content in examples, and check the output for leaked example facts.

> **Watch out:** a count applied to a judgement can force a poor answer. "Exactly three risks" is right when there are three risks; when there are two, the request should allow "two, and no others were found".

> **Watch out:** tone instructions change the voice, not the accuracy. A confident, formal layout is not evidence that the content is correct.

---

## Open Questions

- **How much does format strictness cost across tasks and models?**
  - The studies cited above show effects on particular tasks and models. How the trade-off varies across professional tasks, and across newer models, is not yet well mapped.
- **Do the findings on format sensitivity hold as models change?**
  - Providers update their models, and a layout that is robust in one version may not be robust in the next. Whether test suites can detect such changes reliably is still being worked out.
- **Which format requirements carry most of the benefit?**
  - Order, counts and missing-content rules seem to help most in practice, but systematic comparisons of the parts are scarce.
- **Should the layout be imposed on the reasoning as well as the output?**
  - Practical evidence points both ways, and the answer appears to depend on the task and the model.
- **Who checks a layout that other systems read?**
  - When people or programs act on a fixed layout, responsibility for the content behind the layout is spread across the author, the reviewer and the tool. Professional standards for this are still forming.

---

## Summary

- A **format requirement** states, in plain words, the order and headings, counts and limits, field names, tone and length of an output, with an example where useful.
- Each part closes a gap that the model would otherwise fill with its own choice; a **missing-content rule** makes absent information visible rather than guessed.
- Replace vague adjectives such as "brief" and "clear" with **limits, names and examples**, and test each requirement by asking whether a reader could check it.
- **Strictness has a cost.** Tam and colleagues (2024) reported that format restrictions significantly reduced reasoning performance, with stricter restrictions causing larger drops on reasoning tasks.
- **Format changes results.** He and colleagues (2024) found that the same content in different layouts could change the performance of GPT-3.5-turbo by as much as 40 per cent on one task, and that GPT-4 was more robust.
- A common practical response is to let reasoning take its natural form and to fix the layout of the final answer or record; this is a practice, not an established result.
- Choose strictness by **who reads the output** and **what kind of task it is**, and always add an example and a missing-content rule.
- Requirements that a program can check, as in the IFEval benchmark of Zhou and colleagues (2023), are the most reliable kind to test.
- Test a layout on awkward inputs, one change at a time, and keep the test set fixed between versions.

---

## Self-Check

1. Name the seven parts a format statement can specify, and give one example of each.
2. Why is "keep it brief" a weak format requirement? Rewrite it so that a reviewer could check it.
3. What does a missing-content rule do that a general instruction to be accurate does not?
4. A field called "urgency" is requested without any definition. What is likely to happen, and how would you fix it?
5. Summarise the Tam and colleagues finding, and state the limit the paper's results place on it.
6. Why does a fixed layout that is right for a lookup task have a different cost for an analytical task?
7. What did He and colleagues report about the effect of template choice on GPT-3.5-turbo and GPT-4, and why does it matter for testing?
8. A team lets an analysis run freely and then requests a fixed layout for the final answer. What is the advantage, and what evidence would show that the approach works for their task?
9. Explain why a requirement that a program can check is easier to test than one that needs a human judge, and give an example of each.
10. A reviewer says a summary is correct because it has all nine fields filled in. Give two reasons this inference is weak.
11. When is a count such as "exactly three risks" a bad requirement, and how would you rewrite it?
12. Design a test set for a monthly briefing format. Which kinds of input must it include?

### Answer Key

1. Order of parts (the sequence the reader meets), headings and labels (exact names), counts and limits (items, words, sentences), field names (what each item must contain), tone and register (voice and audience), an example of the shape (one worked instance with placeholder content), and a missing-content rule (what to write when nothing applies). Examples: "recommendation first"; "Risks"; "exactly three options"; "under 150 words"; "owner, due date and likelihood"; "write for a board member who has not seen the project"; "write 'owner not stated' if none is named".
2. "Brief" describes a feeling and gives no threshold, so two readers would produce outputs of different length. A checkable version is "under 150 words in total", which a reviewer can count.
3. A general instruction to be accurate asks for correct content but gives no rule for the case where the content is absent. A missing-content rule converts a silent guess into a visible gap, such as "owner not stated".
4. Different officers and different runs will interpret urgency differently, so the field will be inconsistent. The fix is a definition with observable criteria, such as "urgent if the tenant reports no heating, electrical danger or active leaking".
5. The authors reported a significant decline in reasoning under format restrictions, and stricter restrictions generally caused larger drops on reasoning tasks. The results concern particular models and tasks, so they support caution rather than a universal rule.
6. A lookup can usually be expressed in a fixed field without losing much, so the layout costs little. An analytical task needs room to weigh evidence, and a strict layout can cut that room, reducing the quality of the reasoning.
7. The same content in plain text, Markdown, JSON and YAML gave different results; for GPT-3.5-turbo the performance varied by up to 40 per cent on a code translation task, while GPT-4 was described as more robust. Testing must therefore use the exact format that will be used in practice, rather than assuming one layout is neutral.
8. The advantage is that the reasoning keeps its natural form while the final output is easy to read and check. Evidence that it works would be a comparison of content accuracy and layout compliance on a test set, against the fixed-layout-throughout version.
9. A program can check a requirement such as "under 150 words" or "three headings in this order" reliably and repeatedly, at scale. A requirement such as "a persuasive recommendation" needs a judgement that people must make and may disagree about. The Zhou and colleagues benchmark used checks of the first kind.
10. First, a field can be filled with a plausible guess, so a full form says nothing about accuracy. Second, a complete layout may hide a wrong deadline or an invented owner, which only a check against the source reveals.
11. A count is bad when the number of items in the source varies and the requirement forces padding or omission. Rewrite it as "up to three risks; if fewer are found, list those found and state that no others were identified".
12. The set should include typical notes with complete information, notes with no owner or date, notes with conflicting dates, notes with no decision, notes with very long status text, and notes with a very short status. Each should be scored on part presence, order, counts, limits and the accuracy of each field.

---

## Glossary

| Term | Meaning |
|---|---|
| Counts and limits | Format requirements that fix how many items an output holds, or how long it is. |
| Field | A named piece of information that each item in an output must contain. |
| Format requirement | A plain-language statement of the shape an output must take. |
| Format restriction | A constraint on layout that a model must follow when it produces its answer. |
| Missing-content rule | An instruction stating what to write when the source does not contain a required part. |
| Order of parts | The sequence in which the sections of an output must appear. |
| Placeholder | A bracketed stand-in, such as [supplier name], used in an example so that the model fills the structure rather than copies content. |
| Reasoning task | A task in which the answer depends on working something out, such as weighing evidence or calculating. |
| Template | A fixed skeleton of headings, fields and placeholders that an output must follow. |
| Verifiable instruction | An instruction that a program can check without a human or model judge. |
