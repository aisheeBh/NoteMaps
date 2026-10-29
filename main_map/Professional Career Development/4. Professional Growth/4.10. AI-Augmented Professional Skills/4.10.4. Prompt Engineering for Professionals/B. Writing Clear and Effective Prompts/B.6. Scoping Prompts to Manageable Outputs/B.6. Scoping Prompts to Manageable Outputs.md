# B.6. Scoping Prompts to Manageable Outputs

A council clerk asks an AI tool to "review all planning applications from last year and give recommendations". The reply is a long, confident essay on a handful of applications, with advice on some the clerk has never seen. The request named no number, period, decision or length, so nothing could check the answer. A request to "list each application decided in March with its decision date and the policy clause cited" could be checked in minutes.

> **Definition — Scope bound:** a limit stated in a prompt on what the output must contain, expressed in a unit that someone can count, such as items, words, paragraphs, a date range or a set of named sources.

**Why it matters**

- An output that is too large to check is, in practice, an output that is not checked. Scoping makes checking possible.
- A bounded request gives the model a finish line. Without one, the model stops where its own generation happens to stop.
- Limits make errors visible. A list of five items with five sources can be compared with its sources; a page of prose cannot be compared in the same way.
- Limits make prompts reusable. A prompt that asks for a fixed set of items over a fixed period can be run again next month and compared with this month's result.

---

## Why Unbounded Requests Fail

### An open request has no finish line

- A request such as "review this" has no stopping point, so the model must decide how much to produce.
- The decision is driven by what the model tends to generate, not by what the reader needs.
- The result is often long, which feels thorough, but its length is not evidence of coverage.

### Errors hide in long output

- A long answer contains many claims. Checking every claim takes longer than the reader is likely to spend.
- Errors are therefore most likely to survive where the output is longest and the request was broadest.
- A bounded output shrinks the set of claims to check and lets a reviewer finish the check.

### Coverage is silent

- A model does not report what it left out. An answer that covers four of forty items reads the same as one that covers all forty, unless the prompt states what coverage is required.
- Coverage must therefore be stated as a bound: which items, which period, which sources.

> **Watch out:** a long, fluent answer to a broad request is not evidence that the request was met. The first question is what the request asked for, and whether the answer can be counted against it.

---

## One Task per Prompt

### What counts as one task

- A task is one decision, one transformation or one artefact.
- A practical test: could a reviewer check the whole output in one pass, against one standard?
- If the answer is no, the prompt probably holds more than one task.

### Signs that a prompt holds several tasks

- The prompt joins several requests with words such as "and", "also" or "then".
- It names several objects, such as several documents, periods or audiences.
- It asks for several kinds of output in one reply, such as a summary, a list of actions and a draft email.

> **Remember:** a prompt that asks for several tasks is hard to score, because a mistake in one part can be hidden by correct work in another.

Where a job has genuine stages, it may need more than one request; that is a separate design choice and is not settled by scoping alone.

---

## Bounding the Output

### Limits on count

- **Items** — "list up to five", "exactly three", "the first ten".
  - Counting items is the simplest check: count the items returned.
  - A minimum is also useful: "at least three" stops a model from returning one weak item.
- **Paragraphs and sentences** — "three paragraphs", "one sentence".
  - These are countable by eye, which makes them good bounds for a reader.
- **Records** — "the twelve applications decided in March".
  - Naming the records in the prompt makes omissions visible.

### Limits on length

- **Words** — "no more than 150 words".
  - Words are countable with any word processor, so the check is cheap.
- **Characters** — "under 280 characters".
  - Useful when the output is destined for a field with a fixed size.
- **Time** — "in the last quarter", "between 1 and 31 March".
  - Time bounds limit the input as well as the output, and must be stated precisely.

**Table 1.** Units for expressing a length limit, what each suits and where each is weak.

| Unit | Suits | Weakness |
|---|---|---|
| Words | Summaries, emails, abstracts | Counts differ between tools for hyphenated words and figures |
| Sentences | Short answers, headlines, definitions | Sentences vary in length, so a limit can allow very long text |
| Paragraphs | Reports, explanations, letters | Paragraph length varies, and a single paragraph can be very long |
| Items | Lists, options, actions, criteria | Says nothing about the length of each item |
| Characters | Fields with fixed capacity, such as titles | Hard for a reader to judge by eye |

### Choosing the unit

- Choose the unit that the reader will check. A list is checked by counting items; a summary is checked by counting words.
- Where a unit could be read in more than one way, say which one applies: "no more than 150 words, excluding headings".
- Where the limit applies to each item rather than the whole output, say so: "each item no more than 25 words".

**Figure 1.** Choosing a bound by asking what the reader will check.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    T["Draft a request<br/>for one task"]
    Q1{"Can one reviewer check<br/>the whole output in one pass?"}
    Q2{"Is the output a set<br/>of separate items?"}
    Q3{"Is the length the main<br/>thing the reader checks?"}
    I["Bound the count of items<br/>and the detail of each"]
    W["Bound the words, sentences<br/>or paragraphs"]
    C["Bound the coverage<br/>and the time range"]
    S["Split the request<br/>into separate tasks"]
    D["Bounded request"]

    T ==> Q1
    Q1 -- "no" --> S
    S -.-> T
    Q1 -- "yes" --> Q2
    Q2 -- "yes" --> I
    Q2 -- "no" --> Q3
    Q3 -- "yes" --> W
    Q3 -- "no" --> C
    I ==> D
    W ==> D
    C ==> D

    class T core
    class Q1,Q2,Q3 key
    class I,W,C detail
    class S caution
    class D good
```

---

## Breadth Against Depth

### A fixed total length is shared out

- A single output has a finite length. If the prompt asks for more items, each item receives less of it.
- The trade-off is simple arithmetic: words per item equal total words divided by the number of items.
- Figure 2 shows the pattern for a fixed total of 400 words. Its values are a calculation, and the minimum is an illustrative threshold chosen for the example.

**Figure 2.** How words per item fall as the number of items in one prompt rises, for a fixed total length.

![Figure 2. How words per item fall as the number of items in one prompt rises, for a fixed total length](fig-B6-breadth-depth.svg)

### Choosing the point on the curve

- **Breadth** — the reader needs to see every item, even if each is brief.
  - *e.g.* a screen of all open supplier risks, each with one line of mitigation.
- **Depth** — the reader needs a full treatment of a few items.
  - *e.g.* a detailed analysis of the two bids that reached final evaluation.
- Decide which the reader needs before writing the prompt. Then state the minimum that makes an item useful.

> **Watch out:** "cover every clause in full legal detail, in one page" is a contradiction. The model will resolve it silently, usually by giving every clause a thin treatment, or by covering only some clauses in detail.

### Splitting a broad request

- A broad request can be made manageable by narrowing the set: a named period, a named category or a named subset of items.
- Narrowing trades coverage for depth. The decision should be made on purpose, and recorded in the prompt.

---

## How Models Follow Length Limits

### Models follow length limits imperfectly

- A length limit is a request that the model may miss in either direction: too long, or too short.
- Checking is therefore part of the prompt's specification, not an optional step after it.
- Three studies show how this has been measured.

**Study card — Zhou and colleagues (2023), "Instruction-Following Evaluation for Large Language Models" (arXiv 2023)**

- **Design:**
  - about 500 prompts, each containing one or more instructions that a program can verify directly;
  - the instructions included word-count thresholds and keyword requirements, from a set of 25 verifiable types.
- **Finding:** the benchmark allowed compliance with such instructions to be checked automatically, without relying on human raters or on another model as the judge.
- **Significance:** a length limit is measurable at scale, and so it can be tested before a prompt is released.
- **Caveat:** a benchmark measures the instructions it includes; a length limit in a real task may differ in unit, wording and tolerance.

**Study card — Yuan and colleagues (2024), "Following Length Constraints in Instructions" (Meta FAIR; arXiv preprint, 2024)**

- **Design:**
  - the authors note that aligned instruction-following models show a length bias, in which training tends to produce longer responses;
  - they added length instructions to existing training data and fine-tuned models to follow them.
- **Finding:** the authors reported that models trained this way performed better on length-instructed evaluations than standard instruction-following models, including GPT-4, Llama 3 and Mixtral.
- **Significance:** length compliance is a trainable property. Its absence in a general-purpose model is therefore a known weakness, not an unusual fault.
- **Caveat:** this is a preprint; its results should be read as the authors' report until confirmed by others.

**Study card — Zhang and colleagues (2025), "LIFEBench: Evaluating Length Instruction Following in Large Language Models" (arXiv 2025; NeurIPS 2025)**

- **Design:**
  - 10,800 instances across four task categories, in English and Chinese;
  - length targets ranging from 16 to 8,192 words; 26 widely used language models were evaluated.
- **Finding:** almost all models failed to reach the maximum output length that their vendors claimed, and the authors confirmed this in extended tests up to 32,000 words.
- **Significance:** a claimed maximum output length is not a guarantee of what the model will produce in practice.
- **Caveat:** the figures describe the models and tasks tested at the time; they should be re-checked for any model in use.

> **Watch out:** a model's advertised output limit is a capacity, not a behaviour. A request for a long report can return a much shorter text, and no error message will say so.

**Figure 3.** Length compliance as a check on the output, after the request has been sent.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant A as Author
    participant M as Model
    participant C as Checker
    A->>M: Prompt with scope and limits
    M-->>A: Output
    A->>C: Count items, words and time range
    alt Within every bound
        C-->>A: Accept the output
    else Outside a bound
        C-->>A: Report the specific failure
        A->>M: Revised prompt naming that failure
    end
```

### Length bias and the pull toward long answers

- Length bias is the tendency of a model to produce longer answers than the reader needs.
- Where a model is trained to satisfy human preferences, longer answers can be rewarded, which strengthens the bias (Yuan and colleagues, 2024).
- Counter the pull explicitly: state the maximum, and say what the reader will do with the output.

> **Watch out:** a maximum-length setting in a tool limits how much text is returned. It does not ask for brevity, and it can cut a reply mid-sentence. A stated limit in the prompt is the instruction; the setting is a backstop.

---

## Scoping the Input

### Bounding what the model sees

- Scope applies to the input as well as the output. A bounded input is a set of material whose boundaries are named.
- Common input bounds are a date range, a named set of records, named parts or pages, and a maximum size of material.
- Bounding the input also limits what the model can wrongly claim to have covered.

**Table 2.** The main bounds on a request, what each limits and how a reviewer checks it.

| Bound | What it limits | How a reviewer checks it |
|---|---|---|
| Count of items | The number of entries in the output | Count the entries returned |
| Length of output | Words, sentences or paragraphs | Count with a tool or by eye |
| Coverage | Which items must be addressed | Compare the output with a named list |
| Time range | Which events or records are included | Check each dated item against the range |
| Size of input | The material the model receives | Confirm what was supplied, by name or page |

### Trimming what the task does not need

- Removing material the task does not need reduces the number of places a fact can be missed.
- Trimming also makes the input easier to check, because the reviewer can see what the model was given.
- Trimming must not remove the material that decides the answer. Keep the decisive facts, and state what was removed.

**Figure 4.** Bounding the input before the prompt is written.

![Figure 4. Bounding the input before the prompt is written](fig-B6-bounding-input.svg)

### Case study (illustrative): a freight company's weekly delay report

- **Situation:** a logistics company (illustrative) asked an AI tool each Monday to "summarise last week's delays and suggest fixes". The report was read by operations managers who acted on it.
- **Problem:**
  - the summaries covered between a handful and most of the week's shipments, depending on the week;
  - some suggested fixes concerned routes that had no delays at all;
  - no manager could tell from the text which shipments had been covered.
- **Diagnosis:**
  - the request had no count, no time range and no coverage requirement;
  - the input was an export of all shipment records, most of them unrelated to delay.
- **Actions:**
  1. Restricted the input to delayed shipments dated from Monday to Sunday, with the shipment identifier and delay reason on each row.
  2. Set the output to one item per shipment, each with its identifier and the delay reason, and a single suggested fix for each delay reason.
  3. Set a maximum of 900 words for the whole report and 25 words per fix.
  4. Added a check: the count of items must equal the count of delayed shipments in the input.
- **Result (illustrative figures):** in the first four weeks, every delayed shipment appeared once in the report, and the count check caught two omissions that a reader would have missed.
- **Side effects / caveats:** the report took longer to set up, and a manager asked for trend analysis across weeks, which the bounded request did not provide and required a separate prompt.
- **Lesson:** bounds on count, time and input did more than shorten the output. They made the output checkable against the source.

---

## Keeping a Prompt Within Its Bounds

### Test the bounds before relying on them

- Run the prompt on a few inputs of different sizes, including one near the upper limit.
- Count the items and words in each output, and compare them with the stated bounds.
- Record the result, so that a later change in model or input can be detected.

**Figure 5.** The loop of drafting, counting and revising a bounded prompt.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
stateDiagram-v2
    [*] --> Drafted
    Drafted --> Counted : count items, words and dates
    Counted --> Accepted : every bound met
    Counted --> Revised : a bound is missed
    Revised --> Drafted : change one bound only
    Accepted --> [*]
```

### Common mistakes

- **Vague bounds** — "a short summary" gives no count to check; "no more than 120 words" does.
- **Bounds that contradict each other** — "list every risk in ten words" leaves the model to choose between completeness and brevity.
- **Unstated exclusions** — "summarise the report" with no statement of what is left out implies full coverage that may not exist.
- **Changing several bounds at once** — when the output is wrong, it is impossible to tell which change helped.

> **Key point:** a bound is useful only if someone can check it. Choose the unit that the reader will count, and state what the bound covers.

---

## Open Questions

- **How reliable are length controls across tasks and languages?**
  - LIFEBench covers English and Chinese, and the performance of other languages and task types is less well charted.
- **Do models count words, tokens or characters, and does the choice vary?**
  - Tokens and words are not the same. The unit a model uses internally is not always the unit a reader checks.
- **What breadth and depth balance serves professional tasks best?**
  - The arithmetic of a fixed budget is clear; the right balance for a given reader is a judgement that few studies have measured.
- **How should coverage be verified for long inputs?**
  - A stated coverage bound is only as good as the reviewer's ability to check it, and checking a long input by hand is slow.

---

## Summary

- A **scope bound** is a limit stated in the prompt in a unit that can be counted: items, words, sentences, paragraphs, records or time.
- Unbounded requests have no finish line, bury errors in long output and hide what was left out.
- Keep one task per prompt; a prompt that joins several tasks cannot be scored as a whole.
- Choose the unit the reader will check, and say what the bound applies to.
- A fixed total length is shared among items, so more items means less depth per item.
- Models follow length limits imperfectly. Length bias, unmet advertised maxima and the difference between a limit and a setting all make checking part of the specification.
- Bound the input as well as the output: name the date range, records or parts, and state what was excluded.
- Test each bound on several inputs, count the result, and change one bound at a time.

---

## Self-Check

1. Why does a long, fluent answer to a broad request not show that the request was met?
2. Name three signs that a prompt holds more than one task, and explain why that matters for checking.
3. Rewrite "Give a short summary of the complaints" so that it has a count, a unit and a time range.
4. Compare words and sentences as units for a length limit. Which would you choose for a headline, and why?
5. A request asks for a full legal analysis of forty clauses in one page. Explain the trade-off and propose a bounded alternative.
6. Describe the three studies on length constraints and state what each contributes.
7. What is length bias, and why does it make a stated limit necessary?
8. Why is a maximum-length setting in a tool not the same as a request for brevity?
9. Explain how bounding the input can make an output easier to check, and give an example of a bound on time.
10. A team sets "no more than 200 words" and receives 340 words. List three possible causes and the check that would distinguish them.
11. Why should a bounded prompt be tested on inputs of different sizes, including one near the upper limit?
12. A manager asks for "coverage of all departments in detail". Explain what is contradictory in the request and how you would resolve it.
13. Explain why a count of items can be a stronger check than a word limit for a list of actions.

### Answer Key

1. A long answer contains many claims, and checking them takes longer than most readers will spend. The answer may read as thorough while covering only part of what was asked, and it does not say what it left out.
2. Joining requests with "and" or "then"; naming several objects such as several documents or periods; asking for several kinds of output in one reply. With several tasks, a mistake in one part can be hidden by correct work in another, so the output cannot be scored as a whole.
3. For example: "List the complaints received in March, one per line, with the date and the category; no more than 20 lines." The count is the number of lines, the unit is the line, and the time range is March.
4. Sentences are countable and suit short text, but sentences vary in length, so a sentence limit can permit very long sentences. Words are countable with ordinary tools and are more precise for a headline; a character count may suit a field with a fixed capacity.
5. Forty clauses in one page allow only a thin treatment of each. A bounded alternative would be a table with one row per clause, each with one line on its risk, and a full analysis of the three clauses the reader most needs.
6. Zhou and colleagues (2023) introduced a benchmark of about 500 prompts with instructions that can be verified by program, including word-count thresholds, so compliance can be measured automatically. Yuan and colleagues (2024) described length bias in aligned models and reported that models trained to follow length instructions did better on length-instructed evaluations. Zhang and colleagues (2025) evaluated 26 models on length targets from 16 to 8,192 words and found that almost all failed to reach their vendors' claimed maximum output lengths.
7. Length bias is the tendency of a model to produce longer answers than needed; training that rewards preferred responses can strengthen it. A stated limit counteracts this pull, and a check confirms whether it has worked.
8. A maximum-length setting caps how much text is returned, possibly mid-sentence, and it does not ask for a concise answer. The stated limit in the prompt is the instruction that asks for brevity.
9. Naming the input bounds, such as a date range or a set of records, lets a reviewer check that the output uses only that material. For example, "shipments dated 1 to 7 March" allows each item to be checked against its date.
10. Possible causes include the model ignoring the limit, the unit being counted differently (words including headings, for example), or the limit applying to a different part of the output. A check would count the words in the exact text returned, excluding anything the instruction excludes, and compare the count with the limit.
11. Models may behave differently as input size changes, and a limit that holds for a short input may not hold for a long one. Testing at the upper limit reveals whether the bound survives the largest realistic case.
12. "Every department" asks for breadth and "in detail" asks for depth; the fixed length cannot provide both. Resolve it by stating the minimum for a useful entry per department and accepting a shorter treatment of each, or by narrowing the set of departments.
13. A list of actions can be checked item by item, so a count of actions shows directly whether the list is complete. A word limit shows the length but not whether the right actions are present.

---

## Glossary

| Term | Meaning |
|---|---|
| Bounded input | Material supplied to a model within named limits such as dates, records or parts. |
| Breadth | Coverage of many items, each treated briefly. |
| Coverage | The share of the required items that an output addresses. |
| Depth | The thoroughness of treatment given to each item. |
| Length bias | The tendency of a model to produce longer answers than the reader needs. |
| Maximum-length setting | A tool parameter that caps the amount of output returned. |
| One task per prompt | The practice of asking for one decision, transformation or artefact in each request. |
| Scope bound | A stated, countable limit on what an output or input must contain. |
| Stated limit | A length, count or coverage requirement written into the prompt itself. |
| Verifiable instruction | An instruction whose compliance a program can check directly. |
| Words per item | The total length of an output divided by the number of items it contains. |
