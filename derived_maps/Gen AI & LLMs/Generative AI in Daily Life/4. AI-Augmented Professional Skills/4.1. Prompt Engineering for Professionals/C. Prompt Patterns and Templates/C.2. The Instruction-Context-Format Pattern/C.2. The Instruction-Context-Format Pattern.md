# C.2. The Instruction-Context-Format Pattern

A hospital trust's communications officer types a request: "Write a short note for patients about the new car park." The reply is three paragraphs of warm prose. It names the wrong entrance, promises a date that was never agreed, and does not match the four-heading layout the website uses for patient notices. Each problem has a different cause. The task was unclear, the facts were absent, and the format was never stated. Because all three were tangled into one sentence, the officer cannot tell which one to fix.

The instruction-context-format pattern separates those three things so that each can be written, checked and changed on its own.

> **Definition — Instruction-context-format pattern:** a prompt structure in which the task is stated in a clearly bounded instruction, the background and material are supplied in a separate, labelled context block, and the required output shape is specified in its own format block, so that each part can be inspected and revised independently.

**Why it matters**

- A model reads a prompt as one sequence of text. Without labels, it cannot reliably tell what is a request, what is evidence and what is a constraint on the answer.
- When the output is wrong, the three-block structure tells the reviewer where to look. A wrong fact points to the context; a wrong shape points to the format; a wrong focus points to the instruction.
- The structure is the simplest pattern in the subtopic and the foundation for most others. Patterns that add a role, a sequence of stages or a critique assume that these three parts are already clear.

---

## The Three Blocks

### Instruction

The instruction says what to do. It is the verb phrase of the request, stated once and in a fixed place.

- **Action** — the operation to perform, such as summarise, compare, classify, draft, check or explain.
- **Object** — the material or the artefact the action applies to.
- **Purpose** — the decision or use the output supports.
- **Boundaries** — what the output must not do, such as invent figures, give advice outside its remit or name individuals.
- **Definition of done** — the observable feature that tells a reviewer the task is complete.
  - *e.g.* "one paragraph per question, each ending with the clause number it relies on".

> **Key point:** the instruction should be readable on its own. If a reader needs the context to understand what the task is, the instruction is incomplete.

### Context

The context supplies what the model cannot know. It is evidence, background and the conditions that bear on the answer.

- **Source material** — the text, data or extract the output must be based on.
- **Background facts** — what the organisation or situation requires, which the model would not otherwise know.
  - *e.g.* the car park opens in March; the north entrance is closed for works.
- **Audience** — who will read the output and what they already know.
- **Status of each fact** — whether a statement is confirmed, provisional, or simply an assumption.
- **Gaps** — what is not known, so that the model does not fill them with plausible text.

> **Watch out:** the context block is the most common place for a prompt to grow without limit. Each addition feels useful, but material the task does not need dilutes what matters and makes the output harder to check.

### Format

The format block specifies the shape of the answer. It is the part of the prompt that a later step, a web page or a reviewer depends on.

- **Structure** — headings, sections, a table, a list or a short paragraph.
- **Order** — the sequence in which the parts must appear.
- **Length** — a limit on the number of sentences, words or items, stated as a number.
- **Fields** — the named elements each item must contain.
- **Tone and register** — the reading level and formality expected by the audience.
- **Handling of missing information** — the exact words to use when a required element cannot be found.

> **Remember:** a format that says "concise" does not define the output. A format that names four headings, a word limit for each and the text to use when a fact is unknown does.

---

## Table of the Blocks

Each block has its own purpose and its own failure. A quick comparison makes the separation concrete.

| Block | Answers the question | Typical content | Common failure when missing |
|---|---|---|---|
| Instruction | What should be done? | Action, object, purpose, boundaries, definition of done | The model chooses a task that sounds reasonable |
| Context | What must be known? | Source material, facts, audience, status of facts, gaps | The model supplies plausible but unsupported detail |
| Format | What shape should the answer take? | Structure, order, length, fields, tone, missing-data wording | Output cannot be used by the next step or the reader |

---

## Why Separation Helps

### Changing one block without disturbing the others

- A new fact changes only the context block. The instruction and format can stay exactly as they were.
- A new publication template changes only the format block.
- A different reviewer changes only the purpose line in the instruction.
- Because each block is stable in its own way, a test can be repeated after one change and the difference traced to it.

### Labels mark the boundaries

- Headings, numbered sections or consistent delimiters tell the model where each block begins and ends.
- The choice of delimiter matters less than its consistency. A team should pick one convention and use it in every template.
- Labels also help the human reader. A reviewer who sees "CONTEXT" in capitals can check the facts without rereading the whole request.

### Placement affects emphasis

- The instruction should appear early, so that the task is established before any long material is read.
- A critical constraint can be repeated near the point where the answer begins, especially after a long context block.
- Material that is not needed for the task should be removed rather than moved.

> **In practice:** many teams keep the instruction and format in a fixed template and fill the context from a source each time. The template then becomes stable and testable, and only the material varies.

---

## Worked Example: The Car Park Note

The same request, written in two ways, shows how the blocks change the output.

**Before — one sentence.**

> Write a short note for patients about the new car park.

**After — three labelled blocks.**

> **INSTRUCTION**
> Write a notice for patients explaining how to use the new multi-storey car park. The notice will be published on the patient information page. Do not state any date that is not in CONTEXT, and do not give advice about parking charges.
>
> **CONTEXT**
> - The car park opens on the date given in the confirmed bullet below.
> - Confirmed: the car park is accessible from Ring Road, entrance B.
> - Provisional: the opening date is still being agreed with the contractor. Use the words "in the coming weeks" in place of a date.
> - Confirmed: the north entrance is closed for works until further notice.
> - Audience: patients, families and visitors, many of whom are not familiar with the site.
>
> **FORMAT**
> - Four headings in this order: Getting there; Parking; Accessibility; Questions.
> - No more than 50 words under each heading.
> - Plain English, reading age about 9 years.
> - If information needed for a heading is not in CONTEXT, write "Details will be confirmed soon" under that heading and nothing more.

**What changed**

1. The instruction now names the object, the audience and the boundary on dates and charges.
2. The context separates confirmed facts from the provisional opening date and records the closure of the north entrance.
3. The format fixes the headings, the order, a limit on length and the exact wording for missing information.
4. A reviewer can now check each element: the entrance is right, no date appears, and the headings match the website.

> **Watch out:** the "after" prompt is longer, and that length is not a flaw in itself. It is only a flaw when a block contains material that the task does not use. Each line above answers a question the reviewer would otherwise have to ask.

---

## Designing the Blocks

### Writing the instruction

- Begin with the action verb and name the object immediately after it.
- State the purpose in one clause, because purpose often decides which details matter.
- Write a boundary for every foreseeable misuse, such as inventing numbers or making commitments.
- Keep the instruction stable across runs of the same task; change it only when the task itself changes.

### Assembling the context

- Put the source material in its own block, and mark where it begins and ends.
- Record the status of each fact next to the fact, using a small set of words such as confirmed, provisional and assumed.
- List known gaps explicitly, so that the output can name them instead of filling them.
- Remove any background that does not affect the output, and note the date on which each fact was last confirmed.

### Specifying the format

- Give the exact headings, fields or structure, in order.
- Use numbers for limits, because adjectives such as "brief" mean different things to different readers.
- Name the text to be used when a required element cannot be found, so that the model does not improvise an answer.
- Check that the format can be used by whoever receives the output, not only by the person who wrote the prompt.

### Checking for conflicts

- An instruction that asks for full coverage conflicts with a format that limits length, unless the trade-off is stated.
- A context that says a fact is provisional conflicts with an instruction to state it as fact.
- A format that requires a field the context cannot supply will produce invented content, unless the missing-data rule is written.

**Figure 1.** The three blocks of the pattern, with the checks a reviewer applies to each.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    subgraph B["Three labelled blocks"]
        I["INSTRUCTION<br/>action, object, purpose, boundaries"]
        C["CONTEXT<br/>source, confirmed facts, gaps"]
        F["FORMAT<br/>structure, order, limits, missing-data rule"]
    end

    M["Model reads the blocks<br/>as one sequence"]
    O["Output"]
    K1{"Right task?"}
    K2{"Right facts?"}
    K3{"Right shape?"}
    A["Accept"]

    I --> M
    C --> M
    F --> M
    M ==> O ==> K1
    K1 -- "no" --> I
    K1 -- "yes" --> K2
    K2 -- "no" --> C
    K2 -- "yes" --> K3
    K3 -- "no" --> F
    K3 -- "yes" --> A

    class I key
    class C key
    class F key
    class M core
    class O detail
    class K1,K2,K3 accent
    class A good
```

**Figure 2.** A prompt before and after the pattern is applied, showing which elements each block adds.

![Figure 2. A prompt before and after the pattern is applied, showing which elements each block adds](fig-C2-before-after.svg)

---

## Diagnosing Failure by Block

A wrong output is evidence about which block failed. The diagnostic questions below separate the causes, so that the fix is applied to the right place.

- **Wrong focus** — the output answers a neighbouring question or emphasises the wrong thing. The instruction is unclear or lacks a purpose.
- **Invented fact** — the output states something that is not in the source. The context lacks the fact, lacks the gap statement, or the format demands more detail than the context supplies.
- **Wrong structure** — the output has the right content in the wrong shape. The format is missing, ambiguous or ignored.
- **Excess material** — the output includes background no reader needs. The context contains material that the task does not use.
- **Contradiction** — the output tries to satisfy two blocks that conflict. Resolve the conflict in the text rather than hoping the model will choose correctly.

**Figure 3.** A diagnostic tree that traces each kind of failure to the block that should be changed.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    W["Output is wrong"]
    Q{"What kind of wrong?"}
    S1["Wrong focus"]
    S2["Invented fact"]
    S3["Wrong structure"]
    S4["Excess material"]
    S5["Contradictory result"]
    B1["Repair the instruction<br/>purpose and boundaries"]
    B2["Repair the context<br/>add the fact or a gap statement"]
    B3["Repair the format<br/>fields, order and limits"]
    B4["Remove from context<br/>what the task does not use"]
    B5["Resolve the conflict<br/>in the text of one block"]

    W ==> Q
    Q --> S1 --> B1
    Q --> S2 --> B2
    Q --> S3 --> B3
    Q --> S4 --> B4
    Q --> S5 --> B5

    class W core
    class Q key
    class S1,S2,S3,S4,S5 detail
    class B1,B2,B3,B4,B5 good
```

---

## Patterns for Each Block

Some recurring designs can be reused across tasks.

- **Fixed frame, variable content** — the instruction and format are fixed for a task type, and only the context changes per case.
  - *e.g.* a weekly status summary that always uses the same headings but draws on a new set of project notes.
- **Confirmed and provisional facts** — facts are tagged by status, and the instruction forbids stating a provisional fact as settled.
  - *e.g.* a client briefing where a contract date is still under negotiation.
- **Missing-data sentence** — the format names the exact words to use when a field cannot be filled.
  - *e.g.* "Not stated in the source" in a table column for any figure not present in the document.
- **Source-bound answer** — the instruction limits the answer to the context block and asks for a reference to the passage used.
  - *e.g.* a question about a policy answered only from the attached wording.

**Figure 4.** Blocks sorted by how often they change and how far they vary across tasks.

![Figure 4. Blocks sorted by how often they change and how far they vary across tasks](fig-C2-change-matrix.svg)

---

## Case Study (illustrative): Standardising Patient Notices at a Hospital Trust

- **Situation:** a hospital trust's communications team writes many notices for patients and visitors, such as changes to parking, visiting hours and clinic locations. A group of staff had begun using a model to draft them.
- **Problem:** the drafts were fluent but inconsistent. Some named outdated entrances, some promised unconfirmed dates, and few matched the website's layout. The team could not tell whether the fault lay in the request, the facts or the expected layout.
- **Diagnosis:** a review of thirty drafts showed that most errors came from missing context (eleven cases), with fewer from an unclear purpose (seven) and a few from format (six). Three drafts were fluent and correct but too long for the page they were meant for.
- **Actions:**
  1. The team wrote one instruction block for each notice type, naming the action, audience and boundaries.
  2. Each notice began with a context block in which every fact was tagged confirmed, provisional or unknown, and a named staff member was responsible for confirming each fact.
  3. The format block for the website was fixed, with headings, word limits and the exact wording for unknown details.
  4. Reviewers asked the same four questions of every draft before it was released, and the questions were kept outside the prompts themselves.
- **Result (illustrative):** in a later sample of thirty drafts, reviewers found no invented dates, and the number of drafts that needed format changes fell sharply. Editing time was spent on tone rather than on facts.
- **Side effects:** the context blocks took longer to assemble, and some staff felt the process was slower for simple notices. The team accepted this because the errors that remained were easy to trace to a named fact.
- **Lesson:** most of the reliability came from making the source of each fact visible and stating what was unknown. The instruction and format made the output consistent, but only the context made it correct.

> **Watch out:** a context block that is complete for one notice may be stale for the next. The date on each fact is part of the context, and a notice reused without checking its facts can repeat an error that was fixed months earlier.

**Figure 5.** The drafting exchange between the person who owns the facts, the drafter and the reviewer.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','actorBkg':'#FFFFFF','actorBorder':'#222222','actorTextColor':'#111111','signalColor':'#333333','signalTextColor':'#111111','noteBkgColor':'#F2F2F2','noteBorderColor':'#555555','titleColor':'#111111'}}}%%
sequenceDiagram
    participant O as Fact owner
    participant D as Drafter
    participant M as Model
    participant R as Reviewer
    O->>D: Confirmed and provisional facts with dates
    D->>M: Instruction, context and format blocks
    M-->>D: Draft notice
    D->>R: Draft with its context block attached
    alt Fact missing or wrong
        R-->>O: Question about the fact
        O-->>D: Updated context block
        D->>M: Revised context block only
    else All facts and format correct
        R-->>D: Approved for publication
    end
```

---

## Open Questions

- **How should a team decide how much background to include?**
  - Too little produces invented detail; too much dilutes the task. No general rule has been established, so tests on representative cases are the practical guide.
- **Do labels and delimiters affect output quality in a consistent way across models?**
  - Practitioners use many conventions. The effect of any single convention may vary between models and versions, so it should be tested rather than assumed.
- **Who should own a context block when several people contribute facts?**
  - The pattern requires that every fact has a status and an owner, but organisational responsibility for keeping facts current is a question of process as much as of prompting.

---

## Summary

- The **instruction-context-format pattern** separates a prompt into three labelled blocks: what to do, what to know and what shape the answer must take.
- The **instruction** names the action, object, purpose, boundaries and definition of done.
- The **context** holds the source material, the facts and their status, the audience and the known gaps.
- The **format** fixes the structure, order, limits and the wording to use when information is missing.
- Separation lets each block be changed and tested on its own, and it turns a wrong output into a diagnosis.
- Most failures trace to one of five causes, and each cause has a block that should be repaired.
- The pattern is simple, and most other patterns depend on it being done well.

---

## Self-Check

1. Name the three blocks of the pattern and state what each must contain.
2. Explain why a fact's status, such as confirmed or provisional, belongs in the context block rather than in the instruction.
3. A prompt asks for "a brief summary" with no word limit. Explain the problem and rewrite the format block.
4. Why does the pattern prefer a stated missing-data sentence over leaving the model to decide what to write when information is absent?
5. A reviewer sees an invented date in an output. Explain how the diagnosis proceeds through the three blocks.
6. Give an example of an instruction that conflicts with a format, and explain how to resolve the conflict.
7. Why is excess material in the context block a fault, even when every sentence is accurate?
8. Explain the difference between a fixed frame and variable content, and give an example of each for a weekly report.
9. A team uses the pattern for a dozen types of notice. What should be fixed across all of them, and what should vary?
10. The car park example is longer than the original request. Argue both that this is acceptable and that it could become a problem.
11. Describe how you would test whether a change to the format block improved the output without harming its accuracy.
12. Explain why the pattern is described as a foundation for other patterns.

### Answer Key

1. The instruction states the action, object, purpose, boundaries and definition of done. The context contains the source material, the facts with their status, the audience and the known gaps. The format specifies the structure, order, limits, fields, tone and the wording for missing information.
2. The status describes the reliability of a fact, which is part of the evidence the model is given. Placing it in the instruction would make the status look like a task, and the model may treat a provisional fact as settled.
3. "Brief" has no fixed meaning, so outputs will vary. A better format states a number, such as no more than 80 words, and names the headings or fields the summary must contain.
4. When information is absent, a model tends to produce plausible text. A stated sentence gives a safe and visible outcome that the reviewer can recognise and act on.
5. The reviewer first asks whether the instruction was clear. If it was, the next question is whether the context contained the date or a gap statement. If the context did not contain the date, the fault lies there, and the fix is to add a confirmed date or a sentence saying it is unknown.
6. A request for full coverage of every point conflicts with a limit of 100 words. The conflict should be resolved in writing, for example by ranking the points and stating which may be omitted.
7. Accurate material that the task does not need dilutes the important facts, increases the length of the output and makes the output harder to check, even though nothing in it is false.
8. A fixed frame is the stable instruction and format used for every instance of the task. Variable content is the context that changes each time. For a weekly report, the headings and length rules are fixed, while the project notes change each week.
9. The purpose, boundaries, definition of done and the structure of the context block should be fixed across the notice types, so that reviewers can compare them. The action, audience, facts and format details are specific to each notice type.
10. It is acceptable because each line answers a question a reviewer would otherwise ask. It becomes a problem if the length grows with material that does not affect the output, or if the prompt becomes too long to maintain.
11. Hold the instruction and context constant, change only the format, and run the same set of representative inputs before and after. Compare accuracy, invented content and structure against the criteria, and check that the accuracy did not decline when the format became stricter.
12. Other patterns add a role, stages, a critique or a comparison to a prompt. Each of these needs a clear task, sound context and a defined output, which this pattern supplies.

---

## Glossary

| Term | Meaning |
|---|---|
| Boundary (instruction) | A limit on what the output must not do |
| Context block | The labelled part of a prompt holding source material, facts and gaps |
| Definition of done | The observable feature that shows a task is complete |
| Delimiter | A label or marker that shows where a block begins and ends |
| Format block | The labelled part of a prompt that specifies the shape of the output |
| Instruction block | The labelled part of a prompt that states the action, object and purpose |
| Missing-data sentence | The exact wording a model is asked to use when a required element is absent |
| Provisional fact | A fact that is not yet confirmed and should be stated as such |
