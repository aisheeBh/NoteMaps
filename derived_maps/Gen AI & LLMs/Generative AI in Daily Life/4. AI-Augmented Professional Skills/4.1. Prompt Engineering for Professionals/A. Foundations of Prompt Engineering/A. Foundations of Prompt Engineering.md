# A. Foundations of Prompt Engineering

A consultant asks a model for a briefing on a client's pricing model. Two briefings come back from the same tool on the same day. One is organised, cautious about what it does not know and easy to check against the client's files. The other is confident and wrong about a discount structure that the client abandoned a year ago. The tool did not decide which was produced.

The difference lay in what each request told the model about its purpose, its material, its standard and the way its output would be judged. Those things are the foundations on which every technique in prompt engineering rests.

> **Definition — Foundations of prompt engineering:** the body of ideas about how a language model reads text, what a prompt must contain to be usable, how its results vary and how they are tested and recorded, together with the habits of thought that connect these ideas to professional work.

**Why it matters**

- Specific techniques, such as examples, chains or structured outputs, are applications of foundations. Without the foundations, a technique is a recipe applied without knowing when it will fail.
- Foundations change slowly while tools change quickly. Someone who understands how a model turns text into probabilities can adapt to a new tool faster than someone who has memorised its interface.
- Most professional failures with AI tools are foundational: a missing purpose, an unchecked claim, a result judged once, a prompt with no record. These are preventable by understanding, not by cleverness.
- Foundations give a shared vocabulary. A team that agrees what a prompt, a token, a context window and a test set are can discuss problems without first disagreeing about terms.

---

## The Model Reads Text and Predicts What Follows

The starting point is the mechanism. A language model receives a sequence of tokens and predicts the most likely continuation, one token at a time. It does not check its output against the world or look up its inputs in a database, unless a surrounding system supplies that capability. Several consequences follow directly.

- **Output is a prediction.** A plausible answer can be more probable than a correct one, which is the root of confident invention.
- **The prompt shapes probabilities, not knowledge.** It can make some continuations more likely and others less likely, but it cannot supply facts the model lacks unless those facts are in the text.
- **Length is a constraint.** Everything the model can use must fit in its context window, and output occupies the same space.
- **Behaviour depends on training.** Instruction training and feedback training shape how a model responds to requests, so the same prompt can behave differently on different models.

The mechanism is the reason the rest of the foundations matter. Each foundation is a response to one of these consequences.

**Figure 1.** The foundational chain from a request to a reviewed output, and the points where each foundation applies.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    S["Specify purpose, material,<br/>standard and form"]
    B["Budget the window<br/>for input and output"]
    M["Model predicts<br/>the continuation"]
    V["Check the output<br/>against the standard"]
    T["Test on fixed inputs<br/>and vary the settings"]
    R["Record the version<br/>and the conditions"]
    OK["Reliable, reusable work"]

    S ==> B ==> M ==> V ==> T ==> R ==> OK
    V -. "fails" .-> S

    class S key
    class B accent
    class M core
    class V caution
    class T key
    class R detail
    class OK good
```

> **Key point:** every foundation answers a consequence of prediction. Specification compensates for the model's lack of purpose, checking for its fluency, testing for its variation and recording for the change over time.

---

## The Specification: What Every Prompt Must State

A prompt is a specification written in natural language, and its usefulness depends on what it states. The foundational parts are the purpose the output serves, the material it draws on, the standard by which it will be judged and the form in which it should be delivered. A prompt that omits any of these leaves the model to guess, and a guess can look exactly like an answer.

The parts of a well-formed prompt, including the instruction with its finish line, the context the model cannot know, the marked input, the output specification and the constraints, give a practical way to check that nothing essential has been left out. A part that is missing is usually the cause of a poor result, and the fix is usually to add a missing part rather than to reword the whole prompt.

Two further habits make specifications reliable. The first is defining the terms that carry the decision: a category such as "urgent" or "significant" must be defined with a boundary case. The second is allowing an honest silence. A prompt that requires a value in every field invites invention, whereas one that permits *not stated* keeps the output truthful about the limits of its material.

> **Watch out:** a specification that is long because it is repetitive is not necessarily complete. Length helps only when each added element removes a guess.

---

## Instructions, Examples and the Shape of a Task

The foundations of instruction and example are closely connected, because both show the model what a task is. An instruction describes the action and the standard, which works well when the task is clear and common. An example shows the pattern, which works well when the pattern is easier to show than to describe.

The distinction matters because it changes where the effort goes. A clear instruction with no examples is the cheapest starting point, and many well-defined tasks are handled reliably that way. When the outputs are inconsistent, the cause is usually an undefined term, an unshown format or a missing exit rather than a lack of examples. When examples are added, they carry a responsibility of their own: they teach their categories, their format and their label distribution, and not only their individual answers.

**Study card — Min and colleagues (2022), "Rethinking the Role of Demonstrations" (EMNLP 2022)**

- **Design:** the gold labels in a set of demonstrations were replaced with random labels, and performance was compared across tasks and models, including GPT-3.
- **Finding:** on classification and multiple-choice tasks, random labels caused only a small drop in performance.
- **Significance:** the value of examples lies partly in the label space, the distribution of inputs and the format they establish, not only in each label being correct.
- **Caveat:** the finding describes the tasks and models studied. It does not show that labels never matter.

> **Key point:** an example set is a small specification of the whole task, so it must be checked as carefully as an instruction.

---

## Controlling Variation

Models do not give identical outputs by default, and the sources of variation are part of the foundations. The main controls are the sampling settings, which shape how the next token is chosen. Temperature concentrates or spreads the choice; top-p limits it to a group of likely tokens. Lower settings usually give more repeatable output and suit tasks with a single right answer; higher settings suit tasks where variety is the purpose.

Settings are not a cure: models configured to be deterministic can still vary across runs, so variation is something to measure rather than assume away. The professional foundation is to judge a prompt by its spread across repeated runs on a fixed set of inputs, and to record the settings that produced the result.

> **Remember:** a single run tells the reader that a prompt can work once. Several runs on a fixed set tell them how reliably it works.

---

## Budgets, Length and Limits

Every request has a token budget, shared between the instructions, the material, any examples and the space reserved for the output. Budgeting is a foundation because a request that exceeds the window does not fail visibly. The part beyond the limit is simply absent, and the answer may read as complete.

Length also has effects beyond fit. Information placed in the middle of a long input may receive less use than information near its start or end, and long prompts can bury the purpose of the task. Professionals therefore plan the output before the input, trim material the task does not need and, where the material is too large, divide it or summarise it in stages with a shared standard.

The approximate relation between tokens and words, which OpenAI's published guidance gives as roughly 100 tokens to 75 English words, is a useful planning figure. It is an estimate, and exact counts depend on the tokeniser of the model in use.

---

## Testing, Recording and Reuse

A prompt is a claim that it will work on the inputs it will meet, and the foundations of testing turn that claim into evidence.

A test set is a fixed collection of inputs with known or agreed correct outputs, chosen to include typical, edge and awkward cases. Criteria for structure, content and behaviour are written in advance, so that two people reach the same judgement. Each version is run on the same set, and changes are made one at a time, so that the cause of any difference is known.

Testing without recording is only half the discipline. A prompt record holds the purpose, the exact text, the conditions under which it was run, the test set and results, the known limits and the change log. This record allows a result to be repeated, a change to be explained and a model update to be detected. The same logic supports a personal library of tested prompts, where each entry states what it is for and where it fails.

The idea of documenting a model's intended uses and conditions of measurement, proposed by Mitchell and colleagues (2019) in their model cards, carries over to prompts. A short record that states what a prompt is for and where it fails helps the next user decide whether to rely on it.

---

## Common Mistakes and How to Diagnose Them

Most poor results can be traced to a small set of foundational mistakes: no stated purpose, no finish line, undefined terms, missing material, assumed context, contradictory requirements, demands for certainty the material cannot support, no exit for silence, trust in fluency, a single run judged as a success, no format for the next step and sensitive material sent without a decision.

A diagnosis works backward through the same sequence. Was the purpose stated? Was the material present and sufficient? Were the terms defined? Did the requirements conflict? Was an exit allowed? Was the result tested beyond one run? Asking these questions in order usually locates the cause, and the fix is then a single addition, not a rewrite.

**Figure 2.** A diagnostic path for a poor output, from the most common cause to the least.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    Q0["Poor output"]
    Q1{"Was the purpose and<br/>finish line stated?"}
    Q2{"Was the material present<br/>and sufficient?"}
    Q3{"Were terms defined<br/>and requirements consistent?"}
    Q4{"Was an exit for silence<br/>allowed?"}
    Q5{"Was the result tested<br/>beyond one run?"}
    FX["Add the missing element<br/>and retest"]

    Q0 ==> Q1
    Q1 -- "no" --> FX
    Q1 -- "yes" --> Q2
    Q2 -- "no" --> FX
    Q2 -- "yes" --> Q3
    Q3 -- "no" --> FX
    Q3 -- "yes" --> Q4
    Q4 -- "no" --> FX
    Q4 -- "yes" --> Q5
    Q5 -- "no" --> FX
    Q5 -- "yes" --> OK["Cause lies in the<br/>wider process"]

    class Q0 core
    class Q1,Q2,Q3,Q4,Q5 key
    class FX good
    class OK caution
```

---

## Maturity: From a Single Request to a Practice

Individuals usually begin with single requests. Professional use grows through a sequence of steps, each adding a foundation that the previous step lacked. A first request becomes a specification when its purpose and standard are written down. A specification becomes a tested prompt when it is run on a fixed set. A tested prompt becomes a reusable entry when its conditions and limits are recorded. Entries become a practice when a team shares their standards, reviews and records.

**Figure 3.** A schematic of how practice matures from single requests to recorded, shared work (schematic, not measured).

![Figure 3. A schematic of how practice matures from single requests to recorded, shared work (schematic, not measured)](fig-A-maturity-path.svg)

The path is not a ladder of achievement. A practitioner may need a careful test for a high-stakes output and only a clear instruction for a low-stakes one. The foundations give the judgement to choose the right level of rigour for the cost of an error.

---

## Case Study (illustrative): A Practice Built on Foundations

- **Situation:** a regional housing association, with about thirty staff in its tenancy and repairs teams, adopted an AI tool for drafting letters, summarising repair reports and answering routine queries.
- **Problem:** staff used the tool individually. Letters varied in tone, one repair summary omitted a safety instruction, and a letter quoted a rent figure that had changed months earlier.
- **Diagnosis:**
  - the requests lacked purpose and standards, so each person guessed differently;
  - no check compared outputs with the source records;
  - the tool's conditions and the figures in use were not recorded.
- **Actions:**
  1. Wrote a short specification for each common output: purpose, source, required content, forbidden claims and an exit for silence.
  2. Built a test set of past repair reports and letters, including two reports with safety instructions and one letter that quoted an outdated figure.
  3. Required a second person to check every figure and safety statement before release.
  4. Recorded each prompt version, its test results and the model used, and set a monthly re-test on the fixed set.
- **Result (illustrative):** the tone of letters became consistent, and the safety omission and the outdated figure were caught in the test set before they reached residents. The review step lengthened turnaround.
- **Side effects / caveats:** staff needed training to write specifications, and the test set needed updating each quarter as rents and procedures changed.
- **Lesson:** the foundations, applied together, turned individual guesses into a shared and checkable practice.

**Figure 4.** The first steps a team takes to move from individual use to a foundational practice.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    I["Individual requests<br/>with no stated standard"]
    W["Written specification<br/>for each common output"]
    TS["Fixed test set from<br/>past real examples"]
    CK["Second-person check<br/>against source records"]
    RC["Recorded versions<br/>and monthly re-test"]
    OK["Shared, checkable practice"]

    I ==> W ==> TS ==> CK ==> RC ==> OK

    class I caution
    class W key
    class TS accent
    class CK detail
    class RC key
    class OK good
```

---

## Professional Judgement at the Foundations

The foundations do not replace judgement; they inform it.

A professional decides how much rigour a task needs, by asking what an error would cost and how easily the output could be checked. A quick draft for internal brainstorming can rest on a clear instruction and a light review. A customer letter, a regulated summary or a figure that feeds a decision needs a specification, a test and a named reviewer. The same prompt can therefore deserve different treatment in different uses, and the difference is a matter of judgement anchored in the foundations.

Judgement also includes knowing where the foundations run out. Models change, settings differ between tools, and some tasks rest on knowledge that a model cannot reliably supply. A professional who understands the mechanism will recognise these limits earlier than one who relies on a sequence of successful results.

**Figure 5.** The layers of judgement that sit above the mechanism, from the model to the practice that depends on it (schematic).

![Figure 5. The layers of judgement that sit above the mechanism, from the model to the practice that depends on it (schematic)](fig-A-foundation-layers.svg)

---

## Open Questions

- **Which foundations will remain fixed as models improve?**
  - Specification, checking and recording seem likely to persist, but the amount of explicit specification needed for simple tasks may shrink. The balance is uncertain.
- **How should foundations be taught to people who will never write a prompt themselves?**
  - Many people use outputs without writing prompts. What they need to know about the mechanism and its limits is not yet well defined.
- **Can the foundations be verified automatically?**
  - Structure can be checked by machine; content and purpose largely cannot. How far automated checks can substitute for human review is open.

---

## Summary

- The **foundations of prompt engineering** are the ideas about how models read text and predict continuations, what a prompt must state, how results vary and how work is tested and recorded.
- Every technique is an application of these foundations, and most poor results are foundational failures that can be prevented.
- A prompt is a **specification**: its purpose, material, standard and form must be stated, and a permitted silence protects against invention.
- Instructions show the action and standard; examples show the pattern, and their label, category and format effects matter as much as their correctness.
- Variation is real even at low settings, so it must be measured across repeated runs.
- The **token budget** must cover instructions, material, examples and the reserved output; length affects use as well as fit.
- Results are judged against **tests** on fixed sets, and recorded in **prompt records** and libraries that carry conditions and known limits.
- Mistakes can be diagnosed in a fixed sequence, and practice matures from single requests to shared, checkable work.
- Judgement chooses the level of rigour that the cost of an error requires.

---

## Self-Check

1. Define the foundations of prompt engineering. Why are they more durable than specific techniques?
2. Explain how next-token prediction leads to confident invention. Which foundation responds to it most directly?
3. List the four things a prompt must state, and explain why a permitted silence is part of a good specification.
4. What is the difference between an instruction and an example in the foundations of task design?
5. What did Min and colleagues (2022) find about labels in demonstrations, and what does that imply for checking an example set?
6. Why is a single successful run an unreliable basis for trusting a prompt?
7. Explain how a token budget can fail without any visible error, and name two ways to manage a request that is too long.
8. Describe the sequence of a diagnosis for a poor output, in the order you would ask the questions.
9. What is a prompt record, and which of its sections are needed to repeat a result?
10. How does the idea of model documentation proposed by Mitchell and colleagues (2019) apply to prompts?
11. In the housing association case, which foundations were missing before the problems appeared?
12. Explain how a professional decides how much rigour a given prompt needs.
13. A colleague argues that because models are improving, the foundations will soon be unnecessary. Give two reasons to be cautious.

### Answer Key

1. The foundations are the ideas about how models read text, what prompts must state, how results vary and how work is tested and recorded. They last longer than techniques because techniques depend on particular tools and versions, whereas the consequences of prediction, variation and limited context persist.
2. The model produces the most probable continuation, which can be a plausible invented detail when supporting evidence is absent. The foundation that responds most directly is checking against the source, together with a specification that permits silence.
3. Purpose, material, standard and form. A permitted silence protects against invention when the material does not support an answer, so the output remains honest about its limits.
4. An instruction states the action and the standard; an example shows the pattern of a good answer. Instructions suit clear, common tasks; examples suit patterns that are hard to describe in words.
5. Random replacement of correct labels caused only a small performance drop on the classification and multiple-choice tasks studied, so the label space, input distribution and format carry much of the effect. A correct-looking example set must therefore be checked for categories, format and distribution as well as for label accuracy.
6. Outputs vary between runs, so one success may be luck. Several runs on a fixed set show how reliably the prompt works and where it fails.
7. A request over the window is truncated, and the part beyond the limit is absent without any error message, so the answer can read as complete. Two management options are trimming irrelevant material and summarising in stages with a shared standard; dividing by structure or narrowing the question are also valid.
8. Was the purpose and finish line stated; was the material present and sufficient; were terms defined and requirements consistent; was an exit for silence allowed; was the result tested beyond one run. Each answer narrows the cause before the prompt is rewritten.
9. A prompt record holds identity, purpose, text, conditions, data class, test set, results, known limits, change log and review date. The text, the conditions and the test set are the minimum needed to repeat a result.
10. Model cards describe intended uses and the conditions of measurement, so users can judge suitability. A prompt record that states purpose, tests and known failures plays the same role for a prompt.
11. The purpose and the standards were not specified, no check compared outputs with source records, and the conditions and the figures in use were not recorded.
12. By asking what an error would cost and how easily the output could be checked. A low-cost, easily checked draft needs a clear instruction and light review; a high-cost, hard-to-check output needs a specification, a test and a named reviewer.
13. First, the foundations describe the consequences of prediction, which apply to any model that produces text from a context. Second, models change without notice, so the need to record conditions and test results is growing, not shrinking.

---

## Glossary

| Term | Meaning |
|---|---|
| Context window | The maximum amount of text a model can use in one request, including its output. |
| Foundations of prompt engineering | The ideas about how models read text, how prompts must be specified, how results vary and how work is tested and recorded. |
| Prompt | Everything a model receives for one request. |
| Prompt record | A written document holding a prompt's purpose, text, conditions, tests, limits and history. |
| Sampling setting | A control, such as temperature or top-p, that shapes how the next token is chosen. |
| Specification | A written statement of purpose, material, standard and form for a task. |
| Test set | A fixed collection of inputs with known or agreed correct outputs. |
| Token | A unit of text, often part of a word, that a model reads and produces. |
