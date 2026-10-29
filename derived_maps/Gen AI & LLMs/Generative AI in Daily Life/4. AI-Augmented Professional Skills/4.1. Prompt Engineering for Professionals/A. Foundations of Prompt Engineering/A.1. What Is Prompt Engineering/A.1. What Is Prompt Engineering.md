# A.1. What Is Prompt Engineering

Two people ask the same language model for help with the same task on the same morning. One types a single line and accepts the first reply. The other states the purpose, supplies the material, sets the format, reads the answer against the source and then changes one part of the request. Only the second person's work can be relied on by a colleague, a client or an auditor. Prompt engineering is the name given to the discipline that turns the first kind of request into the second.

> **Definition — Prompt:** everything a language model receives for one request. It usually contains instructions, the material to work on, any examples, the required output and the request itself.

> **Definition — Prompt engineering:** the disciplined design, testing and revision of a prompt so that the output reliably meets a stated need, together with checking the output against that need.

**Why it matters**

- A model cannot see the purpose behind a request. The prompt is the only place where that purpose can be stated, so its quality limits what the output can achieve.
- An underspecified request leaves the model to guess. A guess can look exactly like an answer, which is why unchecked output is a common professional hazard.
- Prompts are increasingly work products. They are written, reviewed, shared and reused, and sometimes they are built into systems that other people depend on.
- The same skill separates occasional use of AI tools from repeatable, checkable AI-assisted work.

---

## Every Request Is a Specification

### What a casual request leaves out

A casual request is a short wish. A professional specification is a short contract. The difference lies in what has been decided before the words are typed.

- **Purpose** — what the output is for, such as a decision, a draft for review or input to another system.
- **Audience** — who will read it and what they already know.
- **Material** — exactly which documents, data or facts the answer should rely on.
- **Standard** — what a good answer looks like, so that a reader can tell whether it succeeded.
- **Form** — length, structure, tone and the fields or sections required.

> **Example (illustrative):** "Summarise this meeting transcript" leaves every item above to chance. "Summarise this transcript in six bullets for the project board, listing each decision and its owner, using only statements made in the transcript, and marking any action without a named owner as *unassigned*" fixes all five.

### The model fills every gap

- A language model always produces an output. When the request is silent, it chooses a length, a tone, a level of detail and an interpretation of the task.
- Those choices are often reasonable, which makes them easy to miss. The reader sees a fluent summary and does not see the decisions that produced it.
- Professional prompt writing therefore asks, for each sentence, "what would the model have to guess if I left this out?"

**Worked example (illustrative): the same task, three requests**

1. **Casual:** "Make this shorter." The model removes what it judges unimportant. The result may drop the one clause a lawyer needed.
2. **Partly specified:** "Make this a one-page summary for managers." Length and audience are fixed, but the criteria for importance are not.
3. **Specified:** "Summarise the attached contract clauses on termination for a non-lawyer manager, in one page. Keep every notice period and every fee exactly as written. List any clause you cannot summarise without legal wording, under a heading *Needs legal review*."

> **Watch out:** a long prompt is not automatically a specified prompt. Length helps only when each added sentence removes a guess.

---

## The Three Verbs: Specify, Test, Revise

Prompt engineering is best understood as a loop with three activities.

- **Specify** — state the task, the material, the audience and the standard before drafting.
- **Test** — run the prompt on inputs that matter and judge each output against the standard, not against impression.
- **Revise** — change the prompt in response to the evidence, changing one part at a time so that the cause of any change is known.

**Figure 1.** The prompt engineering loop: specify, test and revise until the output meets the stated standard.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    S["Specify<br/>task, material, audience, standard"]
    D["Draft<br/>first version of the prompt"]
    T["Test<br/>run on a fixed set of inputs"]
    J{"Does each output meet<br/>the written standard?"}
    R["Revise<br/>change one part"]
    G["Keep and record<br/>the version and its results"]

    S ==> D ==> T ==> J
    J -- "no" --> R
    R -. "test the same inputs again" .-> T
    J -- "yes" --> G

    class S core
    class D,T key
    class J key
    class R accent
    class G good
```

> **Key point:** the loop is what makes prompt work improvable. A single successful reply shows that a prompt can work once; repeated testing shows whether it works reliably.

**The one-change rule**

- Changing several things at once makes it impossible to say which change helped.
- A professional accepts slower progress in exchange for knowing why an output changed.
- The fixed set of test inputs is what makes two versions comparable. Without it, each attempt is judged against a different problem.

---

## Where the Term Came From

Before 2020, most language-processing systems were built for one task at a time, with training data and model changes for each. Writing a prompt meant something narrower: a formatted query to a search or retrieval system. The modern meaning arose when large general-purpose models began to perform new tasks from text alone.

### Study card — Brown and colleagues (2020)

**Language Models are Few-Shot Learners** (NeurIPS 2020)

- **Design:** a model with 175 billion parameters was given tasks described in plain text, with zero, one or a few demonstrations placed in the prompt.
- **Finding:** performance on several tasks improved as demonstrations were added, and no internal parameters of the model were retrained for each task.
- **Significance:** the prompt itself became a way of directing a general model. The terms *zero-shot*, *one-shot* and *few-shot* date from this work.
- **Caveat:** results were uneven across tasks, and the authors raised concerns about the large web-scraped data used for training.

### Study card — Reynolds and McDonell (2021)

**Prompt Programming for Large Language Models: Beyond the Few-Shot Paradigm** (CHI 2021 extended abstract)

- **Subject:** prompt programming with GPT-3, as the title states: an approach to using large models that goes beyond the few-shot paradigm.
- **Why it is cited:** the title names prompt programming as its subject. Its results are not restated, because they could not be checked against the full text.

> **Definition — Zero-shot prompting:** asking for a task with an instruction and no examples.
> **Definition — Few-shot prompting:** including a small number of worked examples in the prompt so that the model can follow the pattern.

**Figure 2.** Three landmarks in the spread of prompt writing, shown as a schematic timeline.

![Figure 2. Three landmarks in the spread of prompt writing, shown as a schematic timeline](fig-A1-origins-timeline.svg)

### From research technique to everyday practice

- In late 2022, OpenAI released ChatGPT, a conversational model, to the public. Prompt writing then reached a much wider group of people.
- Conversational access put prompt writing into the hands of very many people at once. Many of them learned by trial and error, which is why the professional discipline is worth stating explicitly.

---

## What Prompt Engineering Is Not

### Not a set of magic phrases

- A phrase that helped on one model version may have no effect on another, and providers change their models over time.
- Phrases such as "think carefully" or "you are an expert" are not reliable levers. Their effect must be measured on the task at hand.

### Not a substitute for knowledge

- A prompt can ask for a calculation method, but the professional must know whether the method is correct and suitable.
- Asking a model for an answer does not transfer responsibility for that answer.

### Not evidence of quality

- A fluent output shows that its text is fluent. It does not show that its claims are true.

### Not only for technologists

- Lawyers, nurses, analysts, teachers, engineers and managers all write prompts. The skill draws on precise specification, domain knowledge and disciplined checking, and the last two belong to the practitioner rather than to the tool.

> **Watch out:** the phrase "prompt engineering" is sometimes applied to attempts to make a model bypass its safeguards. That is a conduct and security matter. The discipline described here is about producing reliable, checkable work within a tool's intended use.

**Figure 3.** Reliability depends on whether the request is specified and whether the output is checked (schematic).

![Figure 3. Reliability depends on whether the request is specified and whether the output is checked (schematic)](fig-A1-specification-checking.svg)

**Figure 4.** Deciding whether a piece of work is prompt engineering or ordinary use of a tool.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    W["A request sent to a language model"]
    Q1{"Is the output meant to be<br/>used or relied on?"}
    Q2{"Will the request be written,<br/>tested and revised?"}
    Q3{"Is the material permitted<br/>for this tool?"}
    PE["Prompt engineering<br/>specified, tested, recorded"]
    CS["Casual use<br/>acceptable for personal exploration"]
    NO["Do not send the material<br/>until the question is settled"]

    W ==> Q1
    Q1 -- "no" --> CS
    Q1 -- "yes" --> Q2
    Q2 -- "no" --> CS
    Q2 -- "yes" --> Q3
    Q3 -- "no" --> NO
    Q3 -- "yes" --> PE

    class W core
    class Q1,Q2,Q3 key
    class PE good
    class CS detail
    class NO caution
```

**Figure 5.** A reliable AI-assisted task passes through a named author, the model, the source and an accountable reviewer.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant A as Author
    participant M as Model
    participant S as Source material
    participant R as Reviewer
    A->>S: Selects the permitted material
    A->>M: Sends prompt with purpose and standard
    M-->>A: Returns draft output
    A->>S: Checks each claim against the source
    A->>R: Passes output with the prompt version
    R-->>A: Approves or returns with reasons
```

> **Key point:** the author is accountable for the output. The model produces text; the professional decides whether that text may be relied on.

---

## Worked Example (Illustrative): Turning a Request Into a Reusable Task

**Situation:** a training coordinator must produce a short briefing on a new expenses policy for each new team.

1. **Write the purpose:** a briefing that a team lead can read in five minutes and act on.
2. **Name the material:** the policy document only, pasted in full, with no other sources.
3. **Set the standard:** every rule must be stated with its limit and its exception; anything the policy does not cover must be listed under *Not covered*.
4. **Draft and test:** run the prompt on the current policy and on an older version with known differences; check every limit against the text.
5. **Revise and record:** a missing exception leads to one added instruction; the version number and the test result are recorded.

**Figure 6.** How the same policy briefing request changes as each element is specified.

![Figure 6. How the same policy briefing request changes as each element is specified](fig-A1-briefing-revisions.svg)

> **Example:** the result is a prompt that any colleague can reuse, with a known standard and known limits. The first draft was a request; the final version is a specification.

> **Remember:** a prompt is worth reusing only when its standard is written down.

---

## Open Questions

- **Where does prompt writing end and system design begin?**
  - Some instructions move into fixed system configuration or tools, while others stay with the person writing each request. The boundary is shifting.
- **Will the skill remain necessary as models improve?**
  - Better models may need less specification for simple tasks. Whether the need for precise specification shrinks for complex work is not yet clear.
- **How should prompts be valued as work products?**
  - Organisations have few conventions for crediting, reviewing and maintaining prompts.

---

## Summary

- A **prompt** is everything a model receives for one request; **prompt engineering** is the disciplined design, testing and revision of that prompt, with checks on the output.
- A casual request leaves purpose, audience, material, standard and form to chance. A **specification** fixes them.
- The work has three verbs: **specify**, **test** and **revise**, changing one part at a time against a fixed set of inputs.
- The term grew from research showing that large models could perform new tasks from text alone; zero-shot and few-shot prompting date from that period.
- A broad public release in late 2022 brought prompt writing into everyday professional use.
- Prompt engineering is not a set of magic phrases, not a guarantee of truth, and not reserved for technologists.
- Reliability depends on specification and checking together; a fluent output is not a verified one.
- The author remains accountable for any output that is used.

---

## Self-Check

1. Define prompt and prompt engineering in your own words, and say which part of the definition is about checking.
2. List the five elements a specification should fix before a prompt is drafted.
3. Why does a model "fill every gap" in a request, and why is that dangerous when the output looks fluent?
4. Name the three verbs of the prompt engineering loop and explain why the test set must stay fixed.
5. Explain the one-change rule. What goes wrong when several parts of a prompt are edited at once?
6. What did Brown and colleagues (2020) show, and why did it matter for the idea of a prompt?
7. Why should a test design compare zero-shot and few-shot prompts on the same inputs, rather than assume that more examples are better?
8. Give two reasons why a phrase that worked once should not be treated as a reliable technique.
9. An analyst says, "The output reads well, so it is correct." Identify the error and describe a check that would expose it.
10. A colleague argues that prompt writing is only for software engineers. Give a counter-example from a non-technical role and name the skills it shares with engineering.
11. Describe the difference between a prompt that is reusable and one that is merely saved.
12. In Figure 4, which step carries accountability, and why does it not sit with the model?

### Answer Key

1. A prompt is everything the model receives for one request. Prompt engineering is the design, testing and revision of that prompt so that outputs meet a need. The checking clause, "together with checking those outputs against that need," is the part that separates the discipline from ordinary request writing.
2. Purpose, audience, material, standard and form. Each removes a decision the model would otherwise make without guidance.
3. The model must always produce output, so it chooses length, tone and interpretation when the request is silent. The choices are often plausible, so the reader may not notice them. Fluency makes an unchecked guess look like a verified answer.
4. Specify, test and revise. The test set is fixed so that two prompt versions are compared on the same problems; changing the inputs would make differences in results impossible to attribute to the prompt.
5. Each change may help or harm, and the effects can cancel each other out. Editing one part at a time keeps the cause of each change visible.
6. GPT-3, with 175 billion parameters, performed tasks described in plain text, improving as demonstrations were added, without retraining its parameters for each task. This showed that a prompt could direct a general model, which is the origin of the zero-, one- and few-shot vocabulary.
7. Either style can perform better on a given task, so a test design should compare the styles on the same inputs, rather than assume that more examples are always better.
8. Models and providers change, so the phrase may not transfer. Its effect also depends on the task, and a single success may reflect chance. Reliability needs repeated testing on the intended task.
9. Fluency is not accuracy. A check would compare each factual claim with the source text and record any claim the source does not support.
10. A school administrator writing a parental letter with a fixed structure, a required tone and a checklist of facts is one example. The shared skills are precise specification, knowledge of what a good result looks like, and checking.
11. A reusable prompt has a stated purpose, standard, test inputs, version and known limits, so that another person can run it and judge the result. A saved prompt lacks those things and cannot be trusted by anyone except its author.
12. The author, who checks outputs against the source and passes them with the prompt version to a reviewer. Accountability stays with people because the model does not know whether its text is correct, and it cannot be held responsible for consequences.

---

## Glossary

| Term | Meaning |
|---|---|
| Few-shot prompting | Including a small number of examples in a prompt to show the expected pattern. |
| Language model | A system that produces text by estimating likely continuations of the text it has been given. |
| One-change rule | Editing a single part of a prompt at a time so that the cause of any change is known. |
| Output | The text a model returns for a prompt. |
| Prompt | Everything a model receives for one request. |
| Prompt engineering | The disciplined design, testing and revision of prompts, with checking of outputs. |
| Specification | A written statement of purpose, audience, material, standard and form for a task. |
| Zero-shot prompting | Asking for a task with an instruction and no examples. |
