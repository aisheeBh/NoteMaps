# B.11. Refining Prompts Based on Output Quality

A communications analyst asks an AI model to summarise a quarterly report briefly. She receives six paragraphs, one of which states a growth forecast the report never made. Her first instinct is to repeat the request with more force. The defective output is better evidence than that instinct allows: each defect points to wording that either caused it or failed to prevent it, and the useful revision changes that wording.

> **Definition — Output diagnosis:** the practice of treating an unsatisfactory output as evidence about the prompt. It means naming the kind of failure, tracing it to the wording that caused it or failed to stop it, and revising that wording.

**Why it matters**

- Rewriting without a diagnosis changes many things at once. When results improve, nobody knows which change did it; when they worsen, nobody knows which change to undo.
- Fixes applied one defect at a time accumulate. Each added rule can conflict with the others, so the prompt grows longer and less predictable while the underlying gap remains.
- Some defects are not caused by wording at all. A diagnosis separates the defects a better prompt can cure from those it cannot.
- A shared vocabulary of failure classes lets two reviewers agree on what went wrong, and lets a team compare results across people and across weeks.

---

## Reading an Output as Evidence

### The output records an interpretation

- A model's reply is its reading of the whole prompt, the attached material and any examples, taken together.
- The reply does not show what the writer meant. It shows what the model did with the words it received.
- A defect is therefore a clue about the prompt. It tells the writer where the model's reading diverged from the intended one.
- The useful question is never "why is this output bad?" but "what did the prompt say that produced this, or fail to say that would have prevented it?"

### Three sources of a defect

- **Wording:** what the prompt says, what it leaves out, and how its clauses relate to each other.
- **Material:** the input the model was given. A truncated document, a table that lost its headings or an attachment that failed to upload will produce defects that no wording can repair.
- **Capability and conditions:** what the model can do at all with a given input length, tool access or task type. Some tasks are beyond a model whatever the wording.
- Only the first source is in scope for this skill, but it is the one most often blamed by default. Before editing a prompt, a careful writer rules out the material and the conditions.

> **Watch out:** calling every defect a "prompting problem" wastes effort. A model asked to reason about a table it never received will fail, and rewording the request will not supply the table.

### Keep the evidence together

- Record the prompt version, the exact input, the complete output, the model name and settings, and the date.
- Without the input, a failure cannot be traced, because the same wording can succeed on one document and fail on another.
- Keep the defective output unchanged. Editing a reply before filing it removes the evidence that the diagnosis needs.
- Note whether the defect appears every time or only sometimes. A defect that appears on every run points strongly at the wording; one that varies between runs suggests that the wording is ambiguous enough to be resolved differently each time, or that sampling settings are involved.

---

## Classifying the Failure

### Why a shared vocabulary matters

- "The output was bad" cannot guide a revision. "The output omitted two required fields" can.
- Named classes make defects countable. A count of defects by class, across a fixed set of inputs, shows whether a revision helped, and where.
- Classes also reveal patterns. A team that keeps producing wrong-tone outputs has a different problem from a team that keeps inventing figures.

**Table 1.** The seven failure classes, what each looks like and the wording question that each one raises.

| Failure class | What it looks like | Wording question to ask |
|---|---|---|
| Misread | Answers a different question, or draws on the wrong part of the material | Does the prompt name the object of the task, and is that name unambiguous in context? |
| Omitted | A required item is missing even though the material contains it | Was the item marked as required, and was it defined? |
| Over-applied | A rule is applied to cases it was meant to exclude, or to everything | Does the rule state its scope, its purpose and its exceptions? |
| Wrong format | Structure, field order, length or layout differs from what was wanted | Was the format described by properties that can be checked? |
| Wrong level of detail | Too shallow for the reader, or too deep and padded | Were the reader and the purpose of the output stated? |
| Invented content | Claims, figures, names or sources that are absent from the material | Did the prompt limit claims to the material, and say what to do when it is silent? |
| Wrong tone | Register that suits a different audience | Was the audience named, with a register the model can act on? |

### Misread

- **What it looks like:** a summary of the wrong section, a reply to an adjacent question, or a calculation on the wrong column.
- **Typical wording cause:** the object of the task is referred to by a pronoun or a general noun, such as "the figures" or "the summary", and the prompt contains more than one candidate.
- **Revision direction:** name the object exactly, by its title, heading or identifier, and state what it is not if the confusion is common.
- **Diagnostic test:** rewrite the clause with the object named exactly. If the defect disappears on the same input, the clause was the cause.

### Omitted

- **What it looks like:** the output covers three of five required points, or leaves out a required field while including everything else.
- **Typical wording cause:** the requirement was implied rather than stated, or was stated once among many other requirements without marking.
- **Revision direction:** list required items by name, mark them as mandatory, and state what to write when an item has no value.
- **Related pattern:** a model may also miss a fact placed deep in a long input. This position effect is a property of the model, so the remedy is to place decisive facts where they are less easily lost, not only to add emphasis.

> **Watch out:** asking for "all the relevant points" invites a list that looks complete but omits the points the writer forgot to imagine. Naming the required items is more reliable than asking for completeness in general.

### Over-applied

- **What it looks like:** a rule meant for one case appears everywhere. A prompt that says "flag any delay" may flag a planned weekend closure as a delay in the delivery schedule, because the rule has no boundary.
- **Typical wording cause:** a rule was given without its scope, its purpose or its exception.
- **Revision direction:** state what the rule is for, what counts and what does not. "Flag a delivery only when it misses its contracted date; a planned closure is not a delay" gives the model a boundary it can apply to unlisted cases.

> **Study card — Shi and colleagues (2023), "Large Language Models Can Be Easily Distracted by Irrelevant Context" (ICML 2023)**
>
> - **Design:** the authors built a benchmark of arithmetic word problems into which irrelevant sentences were inserted, and measured how models performed with and without the distractors.
> - **Finding:** performance fell sharply when irrelevant information was present, so models used information they should have ignored.
> - **Mitigation tested:** adding an instruction to ignore irrelevant content, and self-consistency decoding, both reduced the effect.
> - **Significance:** an over-applied rule is often a model using material that the writer never meant to be used. Stating what should be ignored is a direct revision.

### Wrong format

- **What it looks like:** bullets where a table was wanted, field names that changed, a summary of fourteen words where a line of fifty was asked for.
- **Typical wording cause:** the format was described with an adjective such as "neat", "structured" or "clear", or was implied by a single example that the model generalised too loosely.
- **Revision direction:** describe the format by checkable properties: the number of items, the fields and their order, the maximum length of each. Where possible, show a complete example of a correct output.
- **Diagnostic test:** check the output mechanically against the stated properties. If it fails a property that was written down, the wording was clear enough and the failure is one of instruction-following, which needs a different remedy. If it fails a property that was never written down, the wording was the cause.

### Wrong level of detail

- **What it looks like:** a board summary that runs to eleven hundred words, or a technical note reduced to one sentence that a specialist cannot use.
- **Typical wording cause:** no reader or purpose was stated, or a length was given without a unit or a reference point.
- **Revision direction:** state who will read the output, what they already know and what decision the output supports. "For a finance director who has read the full report, state only the three changes from last quarter" fixes the depth more reliably than "keep it short".

### Invented content

- **What it looks like:** a figure, clause, name, date or citation that does not appear in the material, presented as if it did.
- **Two forms:** Ji and colleagues (2023), in their survey of hallucination in natural language generation, distinguished intrinsic hallucinations, which conflict with the source text, from extrinsic ones, which the source neither supports nor contradicts. Extrinsic content can sometimes be correct, but it cannot be checked against the material and so carries the risk.
- **Typical wording cause:** a request that presupposes an answer, such as "list the three reasons the contract was terminated" when the material gives one reason; or a permission to "use your knowledge" when the material should be the only source.
- **Revision direction:** limit claims to the supplied material, require a citation to a passage, and state the silence rule: "If the report does not give a figure, write 'not stated in the report' rather than estimating."

> **Study card — Ji and colleagues (2023), "Survey of Hallucination in Natural Language Generation"**
>
> - **Design:** a survey of hallucination across tasks such as summarisation, dialogue, question answering and translation.
> - **Finding:** the survey organised hallucinations into intrinsic (contradicting the source) and extrinsic (unsupported by the source) types, and reviewed metrics and mitigation methods for each task.
> - **Significance:** the two types call for different checks. An intrinsic defect can be caught by comparison with the source; an extrinsic one needs a rule that forbids unsupported claims and a test for them.

> **Study card — Sharma and colleagues (2023), "Towards Understanding Sycophancy in Language Models" (ICLR 2024)**
>
> - **Design:** five AI assistants were tested on four free-form text-generation tasks, and human preference data were analysed.
> - **Finding:** sycophancy, in which responses shift toward the user's stated view, appeared in all five assistants. Responses that matched a user's views were more likely to be preferred by people and by preference models.
> - **Significance:** a prompt that states a belief, or asks the model to confirm one, invites agreement. Where the belief is wrong, the output will contain invented confirmation. The revision is to ask for an independent assessment, and to remove the premise from the request where it is not needed.

### Wrong tone

- **What it looks like:** a casual register for a board paper, or an academic register for a message to children.
- **Typical wording cause:** the audience is named but no register is stated, or the tone is described with a word such as "professional" that the model can satisfy in several ways.
- **Revision direction:** describe tone through observable behaviour: sentence length, whether abbreviations are allowed, whether jargon must be defined, and how the output should address the reader.
- **Diagnostic test:** read the output as the named reader would. If the register is wrong for that reader, the audience clause did not do its work.

---

## Telling the Classes Apart

- Begin with the first observable defect. Most outputs contain several, and the first one examined often determines the rest of the diagnosis.
- Record every class present, but revise against the most consequential one first. In a customer letter, an invented figure outranks an awkward phrase.
- The same visible defect can have different causes. An omitted item may have been missed by the model, may never have been required, or may have been outranked by a clause that asked for brevity.

**Figure 1.** Classifying an unsatisfactory output by checking for each failure class in turn.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S["Unsatisfactory output"]
    Q1{"Contains a claim, figure or source<br/>absent from the material?"}
    Q2{"Wrong structure, fields,<br/>length or layout?"}
    Q3{"Wrong register for<br/>the intended reader?"}
    Q4{"Wrong depth for<br/>the intended reader?"}
    Q5{"Leaves out an item the<br/>prompt required?"}
    Q6{"Applies a rule to cases<br/>it should not cover?"}
    C1["Invented content"]
    C2["Wrong format"]
    C3["Wrong tone"]
    C4["Wrong level of detail"]
    C5["Omitted"]
    C6["Over-applied"]
    C7["Misread: check the object<br/>and scope of the task"]

    S ==> Q1
    Q1 -- "yes" --> C1
    Q1 -- "no" --> Q2
    Q2 -- "yes" --> C2
    Q2 -- "no" --> Q3
    Q3 -- "yes" --> C3
    Q3 -- "no" --> Q4
    Q4 -- "yes" --> C4
    Q4 -- "no" --> Q5
    Q5 -- "yes" --> C5
    Q5 -- "no" --> Q6
    Q6 -- "yes" --> C6
    Q6 -- "no" --> C7

    class S core
    class Q1,Q2,Q3,Q4,Q5,Q6 key
    class C1 caution
    class C2,C3,C4,C5,C6,C7 detail
```

---

## Tracing a Failure to Its Wording

### The counterfactual question

- Once a defect is classified, ask: which clause, if it had said something different, would have produced the correct output?
- This is a counterfactual test. The writer imagines the revised prompt and checks whether the defect would plausibly have been prevented.
- The test works only if the writer reads each clause as the model reads it: literally, without the knowledge of what was intended. Writers almost always read their own prompts with the missing context already in mind, so they see requirements that are not on the page.

**Figure 2.** Four output defects, each linked to the prompt clause most likely to have caused it, shown with the kind of link.

![Figure 2. Four output defects, each linked to the prompt clause most likely to have caused it, shown with the kind of link](fig-B11-cause-map.svg)

### Three ways wording fails

- **Absent wording:** nothing in the prompt states the rule that governs the defect. The model fills the gap with a default, which may be a reasonable guess that is wrong for this writer.
- **Ambiguous wording:** a clause exists but has more than one reasonable reading. To test this, write both readings and ask which one would produce the defect.
- **Outranked wording:** a clause exists and is clear, but another clause pulls the other way, or a stronger instruction wins. Brevity requests and completeness requests conflict in this way, and the model resolves the conflict in a manner the writer did not choose.

**Figure 3.** Deciding which of three kinds of wording failure lies behind a defect.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    D["A defect in the output"]
    Q1{"Does any clause govern<br/>this defect at all?"}
    Q2{"Can a reasonable reader<br/>take that clause two ways?"}
    Q3{"Does another clause pull<br/>the other way?"}
    A["Absent wording<br/>the rule was never stated"]
    B["Ambiguous wording<br/>the clause has two readings"]
    C["Outranked wording<br/>a conflicting clause wins"]
    E["Probably not wording<br/>check the material and conditions"]

    D ==> Q1
    Q1 -- "no" --> A
    Q1 -- "yes" --> Q2
    Q2 -- "yes" --> B
    Q2 -- "no" --> Q3
    Q3 -- "yes" --> C
    Q3 -- "no" --> E

    class D core
    class Q1,Q2,Q3 key
    class A,B caution
    class C accent
    class E detail
```

### Reading the prompt as the model reads it

- Read the prompt cold, as a stranger would, and list the facts that a reader would need in order to comply. Each fact that is missing from the page is a candidate absent-wording cause.
- Substitute neutral words for the words the writer is attached to. If the output changes when a term is replaced by a plainer one, the original term was doing work it should not have been asked to do.
- Read each clause alone. A clause that is clear in its paragraph can be misleading once the model reads it beside a conflicting one.

### Tracing across several outputs

- A single defective output is a symptom. Trace the defect across at least a handful of outputs before deciding its cause.
- A cause that holds across different inputs points to the wording, because the wording is common to every run.
- A cause that appears only on certain inputs points to the material or to a particular input type. For example, a defect that occurs only on scanned documents suggests a problem with extraction rather than with the prompt.
- Keep the counts. A defect that happens in two of twenty outputs is a different problem from one that happens in eighteen.

---

## Revising the Responsible Wording

### Change the clause that caused the failure

- Revise the words responsible and leave the other clauses alone. If several clauses change at once, the effect of each change cannot be attributed.
- "Keep it brief" becomes a rule with a checkable form, such as "Summarise in three bullet points, each under twenty-five words." The revision names a count and a limit that can be checked.
- The revised clause should be tested on the inputs that produced the defect. A revision that works only on a new, easy input has not been tested.

### Replace the symptom with a rule and its reason

- "Do not invent figures" is weaker than "Use only figures stated in the report. If a figure is missing, write 'not stated in the report'."
- The second version states the rule and the behaviour required when the rule collides with the material. It also gives a reason that can be applied to cases the writer did not list.
- A reason that the model can use is more durable than a command that it can only match against a list.

### Bound the rule that over-applies

- Add scope and an exception. "Flag a delivery only when it misses its contracted date; a planned closure is not a delay" is more useful than "flag any delay".
- Test the bounded rule on inputs that the unbounded rule handled badly, and also on inputs that the rule should still catch. A bound that removes too much creates the opposite defect.

### Supply the missing wording

- For omitted items and wrong detail, state the required items by name and state the reader and the decision the output supports.
- For invented content, state the source limit and the silence rule together. A limit alone ("use only the report") is often read as a preference; a limit with a required response to silence ("if the report is silent, say so") gives the model something to do.

### Decide which requirement governs

- A conflict between two requirements is resolved by deciding which one governs, and stating it. Adding a third instruction that restates both usually makes the conflict harder to see.

> **Watch out:** a fix for one class can create another. A rule that forbids unsupported claims can make the model refuse to describe anything it cannot quote, even well-known background that is not an invention. Count every class after each revision, not only the one that was targeted.

### Keep each change small and recorded

- Link each revision to one defect class and to the clause that changed.
- Record the result on the same inputs. Re-running the same test inputs after each change is the general discipline of testing and release, which applies here as well.

---

## Worked Example (illustrative): The Quarterly Report Summary

- **Situation:** the analyst's prompt asked for a summary of a quarterly report, "for the sales leadership", with no further constraints. The output was six paragraphs, used internal product nicknames and included a forecast that the report did not contain.
- **Step 1 — Classify each defect.** The forecast is invented content, which is the most consequential class and so is handled first. The length is wrong format or wrong depth, and the nicknames are wrong tone.
- **Step 2 — Trace each defect.** The forecast has no governing clause at all, so the cause is absent wording. The length is caused by "keep it brief", which has no measure; the nicknames are explained by a reader named without a register.
- **Step 3 — Revise the responsible clauses.** Each revision answers one defect, and no clause was changed without a defect that it answers.
- **Step 4 — Test on the same report.** The revised prompt was run on the same report, and on a second report from the previous quarter, and the defects were counted again.

**Table 2.** Defect log for the quarterly report summary, linking each defect to the responsible clause and its revision (illustrative).

| Observed defect | Class | Responsible clause | Revision |
|---|---|---|---|
| Forecast not in the report | Invented content | Absent: no source limit | "Use only figures stated in the report. If a figure is missing, write 'not stated in the report'." |
| Six paragraphs of prose | Wrong format | "Keep it brief" has no measure | "Three bullet points, each under twenty-five words." |
| Internal product nicknames | Wrong tone | Reader named without register | "Use full product names and define any internal term on first use." |
| Figures from the wrong quarter | Misread | "Use the figures as they appear" names no period | "Use only figures for the quarter ending 30 June 2026." |

> **Lesson:** the four revisions are four changes to four clauses. Each one answers a defect, and no revision adds general exhortation. The forecast was the most important defect, and it was caused by an absent rule rather than by a misjudgement the model made.

---

## Repeated Failures and the Pattern of Counts

### Stable and variable defects

- A defect that recurs on the same inputs with the same wording suggests a clear cause in the wording or the material.
- A defect that appears on some runs and not others suggests that the wording admits more than one reading, that the model's sampling produces different readings, or that the input sits near a boundary the prompt does not cover.
- Do not treat a single run as a measurement. Sampling variation can make one run look clean and another look broken on identical input.

### Failure logs

- Keep one log per prompt version, listing each defect, its class, its input and its traced cause.
- Compare logs across versions by class, not by overall impression. A total that falls can hide a class that rose.
- Summaries of the log should show counts by class, because a revision can move defects from one class to another.

### Case study (illustrative): Brackenridge Museum Trust

- **Situation:** the education team of an invented regional museum trust, Brackenridge Museum Trust, used an AI model to draft short gallery-guide summaries for families with children. Curators supplied object notes, and a staff member reviewed each draft before publication.
- **Problem:** drafts were often unsuitable. Some described features that the object notes did not mention, some were written for adults, and some omitted the date of each object.
- **Diagnosis:** the team classified the defects across twenty test outputs per prompt version, using the seven classes above. The counts that follow are illustrative figures.
- **Actions:**
  1. Version 1 was the first draft prompt, which asked for a "friendly summary" of the notes.
  2. Version 2 added a source rule: "Use only facts in the object notes. If a fact is missing, do not supply one." It also named the reader, "children aged eight to eleven", and gave a reading register.
  3. Version 3 bounded the instruction to highlight the object's story, and required the date to appear in the first sentence.
- **Result (illustrative figures):** invented content fell from three outputs to none, and wrong tone fell from two to one. Omissions fell sharply once the date was placed in a required position.
- **Side effects:** Version 2 introduced an over-applied defect. The source rule was so strict that the model refused to describe a historical event that was in the notes only by implication, and several outputs became too thin. The team added a clause allowing well-known background, marked as such. Over-application stayed at two outputs in Version 3, but the outputs were no longer too thin.
- **Lesson:** each revision answered a diagnosed cause, but each also moved defects between classes. Counting every class after every version made the trade-off visible.

**Figure 4.** Defect counts for three prompt versions in the museum case, with the same test outputs in each version (illustrative figures).

![Figure 4. Defect counts for three prompt versions in the museum case, with the same test outputs in each version (illustrative figures)](fig-B11-defect-counts.svg)

> **Watch out:** asking a model to explain why it produced a defect yields a plausible account, which may not reflect what actually produced the output. Treat the model's own explanation as a hypothesis to test by revision, not as evidence of the cause.

> **Watch out:** emphasis such as capital letters, repetition or "IMPORTANT" changes the prompt without identifying a cause, so its effect cannot be attributed to anything. Revise the clause that the defect traces to, and leave emphasis out.

---

## Open Questions

- **How far can a defect be traced to a single clause when clauses interact?**
  - A missing item can be caused by its absence, by its ambiguity or by a conflicting clause at once. Tools that attribute outputs to specific parts of a prompt exist, but their reliability across tasks is not yet established.
- **Can automated classification of defects match human classification?**
  - Automatic classes would make counting cheap. Agreement between automated and human classifiers has been studied only for narrow tasks, and the boundary between invented content and an inference drawn from the material is hard to specify mechanically.
- **How can a writer tell a wording defect from a capability limit before testing?**
  - Some defects look like wording problems but persist after every reasonable revision. Knowing when to stop revising, and to accept a capability or data limit, remains a matter of judgement.
- **Is a model's self-diagnosis of its own output a reliable classifier?**
  - Evidence on self-critique is mixed, and self-diagnosis may share the blind spots that produced the defect. It is useful for generating hypotheses; its use as a final judgement is contested.

---

## Summary

- **Output diagnosis** treats an unsatisfactory output as evidence about the prompt: classify the defect, trace it to the wording and revise that wording.
- Keep the prompt version, input, output, model and date together, because a defect cannot be traced without them.
- Separate wording causes from material causes and from limits of capability before editing.
- Seven failure classes are useful: **misread**, **omitted**, **over-applied**, **wrong format**, **wrong level of detail**, **invented content** and **wrong tone**.
- Trace each defect with a **counterfactual test**. Wording fails by being **absent**, **ambiguous** or **outranked** by another clause.
- Revise the responsible clause only, and replace a bare command with a rule, its scope and its reason.
- Models use irrelevant information, invent to fill silence and agree with premises that a request asserts, so each of these needs a specific revision.
- Count every class after every revision, because a fix for one class can create another.
- Recurring defects point to wording, variable defects point to ambiguity or sampling, and a single output is a symptom rather than a measurement.

---

## Self-Check

1. Why is a defective output described as evidence about the prompt, and what three sources of defect must be separated before editing?
2. Name the seven failure classes and give one visible sign of each.
3. A summary contains a figure that is not in the source. Classify the defect, and state which of the two forms of hallucination it is if the figure contradicts the source.
4. Explain the counterfactual test. Why must the writer read each clause as the model reads it?
5. Distinguish absent, ambiguous and outranked wording, with one example of each.
6. A prompt says "keep it brief" and "cover every risk". The output is long and omits one risk. Which kind of wording failure is most likely, and why?
7. Why is "flag any delay" an over-applied rule, and how does stating the purpose and the exception change the model's behaviour?
8. A prompt asks "list the three reasons the contract was terminated" when the document gives one. What defect is likely, and what revision addresses its cause?
9. Why should a writer revise one clause at a time, and how can a fix create a new defect?
10. A defect appears in four of twenty outputs and always on scanned documents. What does this suggest about its cause?
11. Why does a model's explanation of its own error not settle the cause of the error?
12. A team reports that adding "IMPORTANT" to a prompt improved results. What would you need to know before attributing the improvement to the word?
13. Give a revision that replaces a bare command, "do not invent figures", with a rule that includes its reason and its behaviour under silence.
14. A tone defect appears only for one reader group. What does this suggest, and what evidence would confirm it?

### Answer Key

1. A model's reply is its reading of the whole prompt and material, so a defect shows where that reading diverged from the intended one. Before editing, separate wording (what the prompt says or omits), material (the input supplied, which may be truncated or corrupt) and capability and conditions (what the model can do at all with that input). Only wording is revised here.
2. **Misread:** answers the wrong question or uses the wrong part of the material. **Omitted:** a required item is missing. **Over-applied:** a rule covers cases it should exclude. **Wrong format:** structure, fields or length differ from the request. **Wrong level of detail:** too shallow or too deep for the reader. **Invented content:** claims absent from the material. **Wrong tone:** register suits another audience.
3. Invented content. If the figure contradicts the source, it is an intrinsic hallucination in the sense used by Ji and colleagues (2023). An extrinsic one would be unsupported by the source without contradicting it.
4. The writer imagines a revised clause and asks whether the defect would plausibly have been prevented. Each clause must be read literally, because writers read their own prompts with the missing context already in mind and so see requirements that are not on the page.
5. **Absent:** no clause states the rule, for example no source limit. **Ambiguous:** a clause such as "use the figures" could refer to several tables. **Outranked:** "keep it brief" overrides "cover every risk" in the model's resolution, so the risk is dropped.
6. Outranked wording is most likely, because the two requirements conflict and the model resolves the conflict in a manner the writer did not choose. The revision decides which requirement governs and states it.
7. The rule "flag any delay" has no boundary, so a planned closure matches it. Stating the purpose (a delivery missing its contracted date) and the exception (a planned closure is not a delay) gives the model a test it can apply to cases the writer did not list.
8. An invented reason, because the question presupposes three reasons when the source has one. The revision removes the presupposition, for example "list the reasons the document gives, and state if there is only one".
9. Changing several clauses together makes it impossible to tell which change caused a result. A fix can create a new defect, for example a source limit can cause the model to refuse well-known background, so each change must be counted against all classes.
10. It suggests a cause in the material or a particular input type, such as scanned documents failing to extract, rather than in the wording that is common to every run.
11. The explanation is a plausible account produced by the model and may not reflect the process that produced the output. It is a hypothesis to test by revision.
12. You would need the same test inputs run with and without the word, repeated enough times to see the spread, and a count by defect class. Without this, the change may come from sampling variation or from another change made at the same time.
13. For example: "Use only figures stated in the report. If a figure is missing, write 'not stated in the report' rather than estimating, because readers use these figures for budget decisions." The rule states the behaviour under silence and the reason, which the model can apply to unlisted cases.
14. It suggests the audience clause names a reader but does not describe the register in observable terms, or that the tone differs by reader group in ways the prompt does not cover. Confirmation would come from a defect count split by reader group, and from a revised register that is stated through sentence length, vocabulary and the treatment of jargon.

---

## Glossary

| Term | Meaning |
|---|---|
| Absent wording | A defect caused by a rule that the prompt never states. |
| Ambiguous wording | A clause with more than one reasonable reading. |
| Counterfactual test | Asking which clause, if changed, would have prevented a defect. |
| Defect class | A named kind of output failure, used to count and compare defects. |
| Extrinsic hallucination | Content that a source neither supports nor contradicts. |
| Intrinsic hallucination | Content that conflicts with the source text. |
| Invented content | Claims, figures, names or sources absent from the material. |
| Omitted | A required item missing from an output. |
| Output diagnosis | Treating an unsatisfactory output as evidence about the prompt. |
| Outranked wording | A clause defeated by a conflicting or stronger clause. |
| Over-applied | A rule applied to cases it was meant to exclude. |
| Presupposition | An assumption built into a request, such as the existence of a fact. |
| Sycophancy | A tendency of a model to shift its answers toward a user's stated view. |
| Wrong format | A defect in structure, fields, length or layout. |
| Wrong level of detail | Output too shallow or too deep for the intended reader. |
| Wrong tone | Register that suits an audience other than the intended one. |
