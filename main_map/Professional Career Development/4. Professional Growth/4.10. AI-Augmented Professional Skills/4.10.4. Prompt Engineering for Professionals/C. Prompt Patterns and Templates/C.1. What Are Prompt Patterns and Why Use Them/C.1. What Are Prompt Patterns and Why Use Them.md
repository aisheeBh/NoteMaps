# C.1. What Are Prompt Patterns and Why Use Them

A procurement analyst writes a careful prompt that compares two supplier quotes. It works: the answer lists price, delivery time, warranty and exclusions side by side. Next month a colleague needs the same comparison for a different supplier, starts from a blank box, and forgets the annual cost line. The output cannot be set against the earlier one, and neither person realises that the comparison they both need already has a known shape that could have been reused.

Two prompts for the same job can differ by a single sentence, and one of them quietly fails. A prompt that is written once, tested once and then forgotten is a private effort. A prompt that is named, described, tested and shared becomes an asset that others can rely on, adapt and improve.

> **Definition — Prompt pattern:** a named, reusable structure for a prompt that solves a recurring problem in a stated context, described in enough detail that another person can apply it to a new task and judge whether it fits.

**Why it matters**

- Most professional requests are not unique. Comparisons, summaries, reviews, classifications, explanations and drafts recur across every function of an organisation.
- A pattern carries the lessons of earlier attempts. It records which parts of a prompt were needed, which were harmful and which were easy to forget.
- A pattern makes outputs comparable. When two people use the same structure, their results can be checked against the same criteria.
- A pattern makes failure visible. A known structure has known weak points, so a missing element is a diagnosis rather than a mystery.

---

## Where the Idea Comes From

### Patterns as solutions to recurring problems

The idea of a pattern entered computing from architecture. It is useful to know the origin, because the same discipline carries over to prompts.

**Study card — Alexander, Ishikawa and Silverstein (1977), *A Pattern Language***

- **Subject:** the design of towns, buildings and construction, written as a language of connected patterns.
- **Method:** each pattern was stated as a problem that recurs in the built environment, followed by a documented solution and the forces that must be balanced when applying it.
- **Scale:** the book contains 253 patterns, from regional scale to the arrangement of a window seat.
- **Significance:** the authors argued that a shared vocabulary of tested solutions lets non-specialists and specialists design better together. The format of problem, context, forces and solution has been widely copied.

**Study card — Gamma, Helm, Johnson and Vlissides (1994), *Design Patterns***

- **Subject:** object-oriented software design.
- **Method:** the authors catalogued 23 recurring design solutions, each described with its intent, the problem it addresses, its structure, its consequences and known uses.
- **Significance:** the book made the pattern format standard in software engineering, so that developers could name a solution and expect others to understand it.

> **Key point:** a pattern is valuable not because it is clever but because it is **named, bounded and tested against experience**. Its name lets people talk about a solution without rebuilding it each time.

### Prompt patterns for language models

**Study card — White and colleagues (2023), prompt pattern catalogue for conversational models (arXiv)**

- **Design:** researchers at Vanderbilt University documented a catalogue of prompt patterns for conversational language models, applying the software-pattern analogy directly.
- **Content:** each pattern was described in a documentation framework, with its purpose, the problem it addresses and an example. The paper also explained how several patterns can be combined into one prompt.
- **Example pattern:** a flipped interaction, in which the model asks the user questions until it has enough information to carry out the task, rather than waiting for a complete request.
- **Caveat:** the catalogue presents patterns as applied solutions to common problems. It does not show that any pattern works for every model, task or user.

**Study card — Zamfirescu-Pereira, Wong, Hartmann and Yang (2023), "Why Johnny Can't Prompt" (CHI 2023)**

- **Design:** people without AI expertise were asked to design prompts for a task, using a prototype tool that supported systematic testing of prompting strategies.
- **Finding:** participants tried prompts in an ad hoc way rather than systematically. Two obstacles stood out: assumptions carried over from how they would instruct people, and overgeneralising from a few results.
- **Significance:** without a shared structure to start from, people rediscover the same mistakes. A pattern gives them a starting shape and a way to test it.

> **Watch out:** the analogy to software design is useful but imperfect. Software patterns are often checked by compilers and tests. A prompt pattern is checked by reading the output, so its evidence is weaker and must be made explicit by testing.

---

## What a Prompt Pattern Contains

A good pattern is more than a sentence of advice. Professional libraries usually record the same set of fields, adapted from the software and architecture traditions.

- **Name** — a short label that people can use in conversation, such as "critique before revision".
  - The name should describe the move, not the outcome.
- **Intent** — the one thing the pattern is for.
  - *e.g.* "obtain a fair side-by-side comparison of two options against agreed criteria".
- **Problem** — the recurring difficulty that the pattern addresses, stated without reference to any particular tool.
  - *e.g.* the model favours whichever option is described first, or lists features without judging them.
- **Context** — the conditions under which the problem arises and the pattern applies.
  - *e.g.* a decision with defined criteria, source material available, and a reviewer who will read the result.
- **Forces** — the competing considerations that the solution must balance.
  - *e.g.* thoroughness against length; speed against verification.
- **Solution** — the structure itself, usually written as a template with placeholders.
- **Consequences** — the benefits, costs and side effects of applying the pattern.
  - *e.g.* more predictable output, but a longer prompt that costs more to run.
- **Example** — one worked use, with the input and the output that resulted.

> **Remember:** the fields **problem, context, forces, solution, consequences** are the core. A pattern without its context and consequences is only a recipe, and recipes fail silently when the context changes.

### Pattern, technique, template and prompt

These four words are used loosely. Separating them prevents confusion when a library is being built.

- **Prompt** — the full text sent for one request, including the material to work on.
- **Technique** — a general method for shaping a prompt or the model's work, such as asking for step-by-step reasoning.
- **Pattern** — a named, contextualised solution to a recurring problem, which may use one or several techniques.
- **Template** — a prompt with fixed text and named placeholders, ready to be filled for each use.

**Figure 1.** How a single request becomes a reusable asset, from one prompt to a template in a shared library.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000

    P["One prompt for one request<br/>written from a blank page"]
    T["Technique<br/>a general method, such as<br/>asking for stepwise work"]
    N["Pattern<br/>a named solution to a recurring problem<br/>with context and consequences"]
    M["Template<br/>fixed text with named<br/>placeholders"]
    L["Shared library entry<br/>owner, version, tests, known failures"]

    P ==> T
    T -- "combined into" --> N
    N ==> M
    M ==> L

    class P detail
    class T key
    class N core
    class M key
    class L good
```

---

## Why Patterns Beat Ad Hoc Prompting

### The cost of starting from a blank page

- **Rediscovery** — each person rebuilds the same structure and learns the same lessons again.
- **Inconsistency** — two outputs for the same decision use different criteria, so they cannot be compared.
- **Hidden omission** — the constraint that everyone knows and nobody writes down is the one most often lost.
- **Unrecorded failure** — when a prompt fails, the knowledge of why stays with its author.

### What a pattern changes

- **Speed of starting** — a suitable pattern provides a tested skeleton, so the author fills in the task rather than inventing the form.
- **Predictable shape** — the output follows a known structure, which makes it easier to check and to pass to the next step.
- **Shared diagnosis** — when an output is wrong, the reviewer can ask which element of the pattern was missing or weak.
- **Shared improvement** — a better version of a pattern benefits everyone who uses it, rather than remaining in one person's notes.

**Figure 2.** Schematic comparison of total effort for a run of similar tasks, with and without a reusable structure.

![Figure 2. Schematic comparison of total effort for a run of similar tasks, with and without a reusable structure](fig-C1-reuse-curve.svg)

**Study card — Reynolds and McDonell (2021), "Prompt Programming for Large Language Models" (CHI Extended Abstracts 2021)**

- **Design:** the authors described methods for programming a large model through its prompt, including a meta-prompt that asked the model to write prompts for a task.
- **Finding:** in their demonstrations, carefully built zero-shot prompts could outperform few-shot prompts, which suggested that examples often help the model identify a task it already knows rather than teaching it something new.
- **Significance:** the prompt can be treated as a designed artefact with structure, not as a loose request. The idea underlies much of the later pattern work.

**Worked example (illustrative): the same comparison, with and without a pattern**

| | Ad hoc prompt | Pattern-based prompt |
|---|---|---|
| Opening request | "Which supplier is better?" | Names the two suppliers and the decision the comparison supports |
| Criteria | Implied; the model chooses | Five criteria listed, each with a definition and a weight |
| Output shape | Free prose | The same table for every comparison, with a verdict and a stated reason |
| Missing information | Guessed silently | Required to be listed under "not stated in the quotes" |
| Reusability | Lost after the conversation | Reused for the next supplier with new inputs only |

1. The ad hoc prompt leaves the criteria to the model, so the verdict depends on the wording the model happens to prefer.
2. The pattern fixes the criteria and the output shape, so the two supplier comparisons can be set against each other.
3. The requirement to list missing information turns a silent guess into a visible gap that a person can close.

> **Watch out:** a pattern does not make an answer correct. It makes the answer **structured and checkable**. The criteria in the pattern still need to be the right criteria for the decision.

---

## Choosing a Pattern

Choosing a pattern is a diagnosis. The professional first describes the recurring problem, then looks for a pattern whose context matches it.

- **Describe the task in one sentence** — what decision, transformation or artefact is needed.
- **Name the failure you keep seeing** — too long, unbalanced, unverified, in the wrong format, or missing a fact.
- **Match the context** — whether there is source material, defined criteria, a deadline, a reviewer and a consequence if the output is wrong.
- **Check the forces** — which trade-off matters most in this case.
- **Test the fit on a small sample** — apply the pattern to three or four real inputs before adopting it.

**Figure 3.** Anatomy of a prompt pattern card, showing the fields a shared library records.

![Figure 3. Anatomy of a prompt pattern card, showing the fields a shared library records](fig-C1-pattern-card.svg)

**Figure 4.** Choosing a pattern from a recurring problem.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    R["Recurring problem<br/>described in one sentence"]
    F{"What failure<br/>keeps happening?"}
    A["Output is unbalanced<br/>or order-dependent"]
    B["Output is unverified<br/>or unsourced"]
    C["Task has distinct stages<br/>and a complex answer"]
    D["Output must be checked<br/>by a second reader"]
    PA["Use a comparative pattern"]
    PB["Use a supplied-material pattern"]
    PC["Use a decomposition pattern"]
    PD["Use a critique pattern"]
    X["No pattern fits:<br/>write a new one and test it"]

    R ==> F
    F -- "imbalance" --> A
    F -- "no evidence" --> B
    F -- "too much at once" --> C
    F -- "quality concern" --> D
    F -- "none of these" --> X
    A ==> PA
    B ==> PB
    C ==> PC
    D ==> PD

    class R core
    class F key
    class A,B,C,D detail
    class PA,PB,PC,PD good
    class X caution
```

---

## Limits of Patterns

- **Patterns decay.** A structure that suits one model version may behave differently after the model changes, so a pattern needs a recorded date and a re-test.
- **Patterns transfer unevenly.** A pattern tested on policy documents may fail on spreadsheets.
- **Patterns can hide judgement.** A tidy template can give the impression that the thinking is done, when the criteria inside it were never agreed.
- **Patterns invite overuse.** Applying a heavy pattern to a simple request adds cost and delay without improving the answer.

> **Watch out:** the most dangerous pattern is the one that is used without its context. A persuasive template applied to a case it was not designed for can look more reliable than an improvised answer, precisely because it looks finished.

**Figure 5.** The life of a pattern, from first use to retirement.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222

    D["Draft pattern card<br/>with context and forces"]
    T["Test on real inputs<br/>including known failures"]
    U["In use<br/>owner recorded"]
    F["Failure or model change<br/>observed"]
    R["Revise context<br/>or consequences"]
    X["Retire<br/>when context no longer applies"]

    D ==> T ==> U
    U -- "output checked" --> U
    U ==> F ==> R
    R -.-> T
    R -- "no longer applies" --> X

    class D key
    class T,R key
    class U good
    class F caution
    class X muted
```

---

## Working Examples of Patterns

- **Supplied material** — the model is given the source text and told to answer only from it, citing the passage used.
  - *e.g.* a policy question answered from the actual policy, not from memory.
- **Structured comparison** — two or more options assessed against the same named criteria in the same order.
  - *e.g.* vendor selection, or two drafts of a press release.
- **Critique before revision** — a draft is assessed against explicit criteria, then revised only where the criteria were not met.
  - *e.g.* checking a client email for tone, accuracy and commitments made.
- **Decomposition** — a hard question is broken into smaller questions, answered in order.
  - *e.g.* estimating a project budget from labour, materials and contingency.
- **Summary then expansion** — a short, dense summary is produced first and checked, then expanded only into the detail the reader needs.
  - *e.g.* a one-page brief followed by a full memo.

**Study card — Zamfirescu-Pereira and colleagues (2023), applied to patterns**

- The same study suggests a practical design rule. Non-specialists tended to draw conclusions from a few trials.
- A pattern that includes a fixed test set, with several inputs and an agreed failure list, guards against that habit.

---

## Case Study (illustrative): A Pattern Card at a Regional Insurer

- **Situation:** a regional insurer receives many requests from underwriters to summarise long policy wordings for brokers. Summaries disagree with each other, and two were found to state exclusions that do not appear in the wording.
- **Problem:** the team had no shared structure. Each underwriter wrote a different prompt, and nobody recorded which had been checked.
- **Actions:**
  1. The team wrote one pattern card for "supplied-material summary", with the fields described above.
  2. The context required the source wording to be attached and the output to cite the clause for every exclusion.
  3. The consequences section recorded that the pattern is slower and that it fails when clauses are split across pages, with a note to check page breaks.
  4. Five real wordings were used to test the pattern, and the failures were added to the card.
- **Result (illustrative):** the next round of summaries contained no uncited exclusions in the test set, and reviewers could see at once which clause a claim came from.
- **Side effects:** underwriters found the cited format slower for simple queries and asked for a shorter variant, which the team recorded as a separate pattern with its own context.
- **Lesson:** a pattern card earns its place through its context, its tested failures and its recorded trade-offs. The wording of the prompt matters less than the discipline around it.

---

## Open Questions

- **How much transfer can a pattern expect across models and languages?**
  - Published demonstrations are few and mostly in English, and results differ between tasks.
- **Should a pattern library record measured performance or only tested use?**
  - Measured performance is more informative, but it is costly to maintain and quickly out of date.
- **Can patterns capture judgement, or only structure?**
  - A pattern can require a criterion to be stated, but it cannot decide whether the criterion is the right one for the case.

---

## Summary

- A **prompt pattern** is a named, reusable solution to a recurring prompting problem, described with its problem, context, forces, solution and consequences.
- The idea comes from architecture (**Alexander and colleagues, 1977**) and software engineering (**Gamma and colleagues, 1994**), and it was applied to language models in a 2023 catalogue of patterns.
- Patterns reduce **rediscovery**, make outputs **comparable** and make failures **diagnosable**.
- A pattern is distinct from a **technique**, a **template** and a single **prompt**.
- Choosing a pattern begins with a precise diagnosis of the recurring failure and a check of the context.
- Patterns decay with model change, transfer unevenly and can hide unexamined judgement.

---

## Self-Check

1. Define a prompt pattern in your own words, and explain why the context field is as important as the solution field.
2. Explain why a pattern library is more useful to an organisation than a folder of individual prompts that work well.
3. Distinguish a technique, a pattern, a template and a prompt using one example for each.
4. A colleague says, "Our prompt works, so it is a pattern." What additional fields would you ask them to record before accepting that claim?
5. Describe how the software design tradition informs prompt patterns, and name one way in which the analogy breaks down.
6. A team's supplier comparisons keep omitting the total cost of ownership. Explain how a pattern can fix this, and what the pattern must still do to be trusted.
7. Why does a pattern need recorded consequences as well as a recommended use?
8. Explain how Zamfirescu-Pereira and colleagues' findings about ad hoc prompting justify a standard structure.
9. You are asked to adopt a pattern that worked for a legal team, for a marketing team. List three things you would test before adopting it.
10. An output follows a neat structure but contains a fact that does not appear in the source. What does this tell you about the limits of patterns?
11. Describe a situation in which a fixed pattern would be the wrong choice, and explain why.
12. Explain the difference between checking a pattern for fit and checking an individual output against a pattern.

### Answer Key

1. A pattern is a named, reusable solution that someone else can apply. The context field says when the solution is appropriate; without it, a solution is applied where it does not belong and fails without warning.
2. A folder of prompts records what was written, while a pattern records the problem, the conditions, the trade-offs and the failures. The pattern can be reused and improved by others, whereas an unexplained prompt is hard to adapt safely.
3. A technique is a general method, such as asking for stepwise work. A pattern is a named solution to a recurring problem that may combine techniques. A template is a prompt with placeholders. A prompt is the full text of one request. For example, "ask for stepwise work" is a technique; "critique before revision" is a pattern; a comparison form with placeholders for two options is a template; the filled-in form for one supplier is a prompt.
4. The colleague should record the context in which it works, the tests it has passed, the inputs on which it failed, the date and model version tested, and the owner who will maintain it.
5. The software tradition supplies the format of intent, problem, structure and consequences. The analogy breaks down because software patterns are usually checked by compilers and tests, whereas prompt outputs must be read and judged, so the evidence is weaker.
6. A pattern can fix the criteria, including total cost of ownership, and require them in the output. It must still be tested on real comparisons to show that the criteria are the right ones and that the output applies them consistently.
7. Consequences show where the pattern will cost time or accuracy, and where it may fail. Without them, users apply the pattern in cases where it is unsuitable.
8. If people without specialist training tend to try prompts ad hoc and generalise from a few results, a shared structure with a defined test set gives them a starting point and a discipline for testing.
9. Test whether the material, the terms and the criteria are the same in both teams; test whether the output still meets the marketing team's needs with real inputs; and test whether the failure cases from the legal team apply to marketing.
10. A neat structure can make an unsupported claim look checked. Patterns organise and constrain output but do not guarantee its truth, so each claim still needs to be traced to the source.
11. A fixed comparison pattern would be wrong for an open brainstorming session, where variety and surprise are the purpose and fixed criteria would suppress useful ideas.
12. Fit is judged when a pattern is adopted, using a set of representative inputs and its recorded context. Output checking happens every time the pattern is used. Both are needed, because a pattern can fit a context and still produce a bad output on a given day.

---

## Glossary

| Term | Meaning |
|---|---|
| Consequences (of a pattern) | The benefits, costs and side effects of applying the pattern |
| Context (of a pattern) | The conditions under which the recurring problem arises and the pattern applies |
| Forces | The competing considerations a solution must balance |
| Pattern card | A standard record of a pattern's fields, kept for reuse |
| Prompt pattern | A named, reusable, contextualised solution to a recurring prompting problem |
| Prompt | The full text sent to a model for one request |
| Technique | A general method for shaping a prompt or a model's work |
| Template | A prompt with fixed text and named placeholders |
