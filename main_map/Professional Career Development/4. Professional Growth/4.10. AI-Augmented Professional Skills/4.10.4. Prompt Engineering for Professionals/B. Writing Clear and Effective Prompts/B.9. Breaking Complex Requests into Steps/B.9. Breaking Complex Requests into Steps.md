# B.9. Breaking Complex Requests into Steps

A procurement analyst pastes a supplier contract into an AI model and asks, in one paragraph, for a comparison with last year's prices, a list of clauses that breach company policy, and a short email to the supplier. The reply writes the email well, skips the price comparison without saying so, and places the internal policy findings inside the email, which would have passed them to the supplier.

The request was not unreasonable. It held three jobs with no order between them, no link from one job to the next, and no statement of what each job should produce.

> **Definition — Multi-part request:** a single prompt that asks for several pieces of work, in which each piece is identified, ordered where order matters, linked to the pieces it depends on, and specified so that the whole can be completed in one response and checked piece by piece.

**Why it matters**

- Many professional tasks have several jobs: read, extract, compare, judge, write. A prompt that names them loosely leaves the model to decide what counts as a job, in what order, and how the jobs connect.
- Missing parts are hard to see. A reply can look complete while one requested element is absent, which is why the analyst in the example did not notice the missing comparison at first.
- Order decides quality. A judgement built on a figure that was never computed carries the error into everything that follows.
- Output that mixes purposes creates risk. Internal findings placed in customer-facing text is a common and costly error.
- Clear wording about jobs, order and outputs is the cheapest control available before any output exists.

---

## Why One Paragraph Hides Several Jobs

### Reading a request for its jobs

- A **job** is a unit of work with its own input, action and output. "Compare prices with last year's" is a job; "write an email" is another.
- Jobs often appear disguised as clauses joined by "and", "also", "then" or "make sure".
  - Listing the action verbs is a quick test, because each one usually marks a job.
  - *e.g.* "read, compare, flag and draft" names four jobs.
- Some verbs describe a judgement rather than a transformation, such as "flag", "decide" or "prioritise". These need a stated criterion, or the model will invent one.
- Some words are constraints rather than jobs, such as "briefly", "in plain English" or "for a board that has not read the reports". They apply across the jobs and should be stated apart from them.

> **Example:** the procurement request contains three jobs (compare prices, flag clauses, draft an email), one constraint (the email goes to the supplier) and one hidden dependency (the email must draw on the price comparison but must not repeat the internal flags).

### What the model does with a list of jobs

- The model receives the whole request as one sequence of text. Nothing in that text guarantees that each job is attempted, that the jobs are attempted in the order the writer intended, or that one job's output is used by the next.
- A job can be skipped silently. The reader can only see what was done if each job's output appears under its own label.
- Jobs can blend. When two jobs share a subject, the model may write one answer that serves both and satisfies neither. Separate labels keep them apart.
- The writer's intention is invisible unless it is written. "Obviously the email should be customer-friendly" is obvious only to the writer.

> **Watch out:** a reply that reads smoothly and covers the main topic is not evidence that every requested job was completed. Check the output against the list of jobs, one job at a time.

**Figure 1.** The parts of an ordered request: each job names its input and its output, and a later job takes its input from an earlier output by name.

![Figure 1. The parts of an ordered request: each job names its input and its output, and a later job takes its input from an earlier output by name](fig-B9-request-anatomy.svg)

### Jobs that belong together, and jobs that must be kept apart

- Jobs that transform the same material in the same way can share one instruction.
  - *e.g.* "Extract each payment term and each renewal date from the contract", with both extractions in one table.
- Jobs that produce different kinds of output for different readers should be kept apart in the wording.
  - *e.g.* an internal risk list and a customer email.
- Jobs that need different degrees of certainty should also be separated, so that a confident sentence in one job does not spread into another.

---

## Ordering the Steps

### Order by dependency, not by habit

- A step **depends** on another when it cannot be done correctly without that step's output.
- Put a step after the steps it depends on. Writers often list jobs in the order they thought of them, which is seldom the order the work requires.
- Where two steps are independent, say so. A sentence such as "these two extractions do not depend on each other" stops the model from inventing a link between them.

**Figure 2.** Order set by dependency: two independent extractions feed a comparison, the email draws only on the comparison, and the internal flags stay out of the email.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    A["Extract payment terms<br/>output PAYMENT_TERMS"]
    B["Extract renewal dates<br/>output RENEWAL_DATES"]
    C["Compare with last year<br/>output PRICE_CHANGES"]
    M["Draft supplier email<br/>uses PRICE_CHANGES only"]
    G["Flag clauses that breach policy<br/>output POLICY_FLAGS"]
    N["Internal note for the buyer<br/>never quoted in the email"]

    A ==> C
    B ==> C
    C ==> M
    G -.-> N

    class A,B key
    class C core
    class M good
    class G accent
    class N caution
```

### Number what must happen in sequence

- Use numbered steps when the order changes the result.
- Use a plain list when the jobs are parallel and the reader needs only to know what to deliver.
- Numbering signals sequence but does not enforce it. The model may still merge steps or reorder them, so named outputs (below) are what make the sequence checkable.

### Give the reason for the order

- A short sentence that gives the reason for an order helps with cases the writer did not foresee.
  - *e.g.* "Carry out step 2 only after step 1 is complete, because the comparison uses the extracted prices. If step 1 finds no prices, write 'not stated' and do not estimate them."
- The reason also helps the writer. When the reason does not hold for a real document, the order should change.

---

## Naming and Handing On Intermediate Outputs

### Name each output

- Give each intermediate result a short label and use the same label everywhere the output is used.
  - *e.g.* "Call the list of extracted payment terms PAYMENT_TERMS."
- A named output can be referred to later without being repeated in full. This keeps long requests short and makes each link between steps unambiguous.
- Labels should describe content, not position. "PAYMENT_TERMS" is more useful than "Output 1".
- Use each label consistently. A label that changes between "terms", "payment terms" and "conditions" invites the model to treat them as three different objects.

> **Remember:** a label defined once and never used is decoration. A label is only a link when a later step names it.

### State what each step must hand on

For every step, state four things:

- **Input:** what the step works on, and where that input comes from: the material, or a named output of an earlier step.
- **Action:** what is done to the input, using a precise verb such as extract, compare, flag or draft.
- **Output:** the result, under its label and in a stated format.
- **Handover:** what the next step needs from it, and what must not be passed on.

The fourth element is the one most often missing. Stating it is what prevents internal findings from reaching a customer email.

### Checkpoints inside one response

- Ask for each intermediate output to appear under its own heading before the next step begins.
- The reader can then see an error where it arises, rather than discovering it only in the final text.
- A checkpoint shows what the model produced. It does not prove the output is correct. A plausible intermediate figure can be wrong, and every later step will build on it.

**Figure 3.** How an early error travels through dependent steps, and where a checkpoint stops it.

![Figure 3. How an early error travels through dependent steps, and where a checkpoint stops it](fig-B9-error-carry-forward.svg)

> **Watch out:** asking a model to verify its own intermediate result helps only where the check uses information it can actually reach. A line such as "please double-check" with nothing to check against asks for more confidence, not more accuracy.

---

## Separating the Task From the Material

### Two kinds of text in one request

- **Task text** is the set of instructions, rules, steps and output format.
- **Material text** is the document, data, email or transcript that the task acts on.
- When the two are mixed, the model cannot easily tell which words are instructions and which are content to be worked on.

**Figure 4.** Task text, material and output specification occupy separate, marked places in one request.

![Figure 4. Task text, material and output specification occupy separate, marked places in one request](fig-B9-material-boundary.svg)

### Marking the boundary

- Put visible markers around material: named tags, ruled lines, headings or quoted blocks. The marker matters less than using one consistently and naming it in the instructions.
  - *e.g.* "The contract appears between the lines CONTRACT START and CONTRACT END. Use only that text."
- Published prompting guidance from major model providers commonly recommends delimiters of this kind for the same reason: they make the parts of a prompt easy to tell apart.

**Table 1.** Common ways of marking material, with the strength and weakness of each.

| Marker | Strength | Weakness |
|---|---|---|
| Named tags around the material | Unambiguous and easy to refer to by name | The material may contain the same tag text |
| Ruled lines or dashes | Simple to type and easy to read | Confused with dashes or table rules inside the material |
| Plain headings such as "Material:" | Readable by people at a glance | A weak boundary when the material has headings of its own |
| Quoted blocks | Familiar to most readers | Quotation marks inside the material can break the block |

### Telling the model how to treat the material

- Say whether the material is a source to quote, a data set to count, or a draft to edit.
- Say what to do when the material is silent or inconsistent.
  - *e.g.* "If the contract does not state a renewal date, write 'not stated'."
- Material containing imperative sentences, such as "the buyer must pay within thirty days", can be mistaken for instructions. Stating that the material is to be analysed, not obeyed, lowers that risk without removing it.

> **Watch out:** a boundary is a request about how to read text, not a security control. Anything the model reads can shape what it writes, so consequential actions need human review outside the prompt.

---

## Keeping Each Step to One Job

- A step that contains "and also" has two jobs. Split it into two labelled steps.
- A step with no stated output has no end point. The model decides when it is finished, and the writer cannot check it.
- A step that asks for a judgement across many items at once is hard to check. "Flag each clause that breaches policy, one line each, with the clause number" can be checked; "review the contract for risk" cannot.

---

## Asking for Steps Is Not Asking for Reasoning

- A numbered list in a request specifies work the writer wants done. It is different from asking the model to reason its way to an answer, and the discussion here concerns only the wording of the work.
- A numbered task list is not a record of what happens inside the model. The order in which steps are written sets the order of the output, but a model may still blend or reorder them.
- Write steps as imperatives: "Extract", "Compare", "Flag", "Draft". Vague verbs such as "look at" or "consider" hide the job.

> **Watch out:** numbered steps make a request look rigorous. They do not make the result rigorous. The check is in the output, not in the layout of the request.

---

## Recognising a Request That Is Too Tangled

### Signs of a tangle

- The writer cannot state the output of each job in one sentence.
- The jobs need different source material, different output formats or different readers.
- Jobs form a chain of three or more dependent steps, and an early error would silently spoil the rest.
- Instructions conflict on length, tone or audience, such as "brief, but cover every point in full".
- Some steps succeed and others fail across repeated attempts, in no stable pattern.

**Figure 5.** Deciding whether a request can stay in one prompt, or must be narrowed or re-specified first.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    Q1{"Can the writer state the output<br/>of every job in one sentence?"}
    Q2{"Do all jobs use the same material<br/>and produce the same kind of output?"}
    Q3{"Could an early error spoil the rest<br/>with no check in between?"}
    Q4{"Do the instructions conflict on<br/>length, tone or audience?"}
    R["Narrow the scope or<br/>specify the unclear job first"]
    S["Give each job its own<br/>labels and marked material"]
    N["Name the outputs, add<br/>checkpoints and state handover"]
    K["Keep in one prompt<br/>as labelled steps"]
    X["Treat as a design problem<br/>beyond one prompt"]

    Q1 -- "yes" --> Q2
    Q1 -- "no" --> R
    Q2 -- "yes" --> Q3
    Q2 -- "no" --> S
    S ==> Q3
    Q3 -- "yes" --> N
    Q3 -- "no" --> Q4
    N ==> Q4
    Q4 -- "yes" --> R
    Q4 -- "no" --> K
    R -. "still tangled after narrowing" .-> X

    class Q1,Q2,Q3,Q4 key
    class R accent
    class S,N detail
    class K good
    class X caution
```

### Options before any split

- Narrow the scope: fewer jobs, fewer items, one period, one subset.
- Fix the order and name the outputs. This often removes the tangle without changing the number of jobs.
- Move reference material out of the request, and state how it is to be used.
- Remove a job the writer cannot yet specify, and specify it on its own before adding it back.
- When a request still resists, the work may need to be arranged across several prompts. That is a separate design question from the wording discussed here.

> **Key point:** a tangled request is usually a specification that has not yet been finished. Splitting the prompt before finishing the specification moves the confusion; it does not remove it.

---

## Ordering Sub-problems: Least-to-Most Prompting

### Study card — Zhou and colleagues (2022), "Least-to-Most Prompting Enables Complex Reasoning in Large Language Models" (arXiv preprint, 2022)

- **Design:** a hard problem was first broken into easier sub-problems, which were stated in an order that let each answer support the next. The method was tested on symbolic tasks, including a benchmark in which commands are mapped to actions, using test problems longer than the examples provided.
- **Finding:** on the test problems that were harder than the examples, the ordered approach reached accuracy far above that of a standard chain-of-thought prompt.
- **Significance:** the order in which sub-problems are stated, from easier to harder and with each answer feeding the next, can matter as much as their content.
- **Caveat:** the tasks were constructed for the study, so the result does not establish the same effect for everyday professional requests. The original procedure ran its stages as separate model calls; the lesson used here is the ordering of the work, not that mechanism.

> **Watch out:** ordering helps when sub-problems genuinely depend on one another. Imposing an order on independent items adds length and invents a dependency that the model may then respect incorrectly.

---

## Worked Example (illustrative): From One Paragraph to an Ordered Request

- **Situation:** a grants officer at an invented charity, Lowmere Trust (illustrative), wants a board summary of three funders' progress reports.
- **First version:** "Read these three reports, compare what each funder asked for, say what we have delivered against it, highlight risks and write a short board summary."
- **Problems visible in the output:**
  - the comparison blended the three funders into one set of requirements;
  - risks were listed in the model's words rather than the reports';
  - the summary quoted delivery figures that did not appear in any report.
- **Revised version**, compared with the first in Table 2.

**Table 2.** A tangled request and an ordered request, compared on the features that matter for checking.

| Feature | Tangled version | Ordered version |
|---|---|---|
| Jobs | Four, merged into one sentence | Four, each labelled |
| Order | Not stated | Extract, then check delivery, then flag, then summarise |
| Outputs | Unnamed | FUNDER_REQUIREMENTS, DELIVERY_EVIDENCE, RISK_FLAGS, BOARD_SUMMARY |
| Material | Mixed into the request | Between markers, with a rule for missing information |
| Handover | Not stated | Only RISK_FLAGS and DELIVERY_EVIDENCE feed the summary |

The ordered version reads:

1. Read only the text between the markers. For each report, list each requirement the funder states under FUNDER_REQUIREMENTS, quoting its wording.
2. Using only FUNDER_REQUIREMENTS, list for each funder the evidence of delivery that the reports state, under DELIVERY_EVIDENCE. Where a requirement has no evidence, write "not stated".
3. Flag any requirement that DELIVERY_EVIDENCE shows as unmet, under RISK_FLAGS, naming the funder and the requirement.
4. Write BOARD_SUMMARY in five sentences for a board that has not read the reports. Use only RISK_FLAGS and DELIVERY_EVIDENCE, and do not repeat the funders' own wording.

- **Show each output under its label** before the next step begins.
- **Result (illustrative):** the second version kept the three funders separate, marked two requirements as "not stated", and produced a summary whose every figure could be traced to a label. The officer still checked each figure against the reports.
- **Lesson:** labels and handover rules did not make the content correct. They made the errors visible at the point where they arose.

---

### Case study (illustrative): A learning lead's competency gap report

- **Situation:** Tomasz, a learning and development lead at an invented energy company, Northfield Energy Services (illustrative), wants a gap report for two field-engineering roles, using role profiles, training attendance records and a summary of last year's appraisal themes.
- **Problem:**
  - One paragraph asked for the comparison, the gaps, a development plan for each manager and an email to the managers.
  - The output mixed attendance counts into the development plan.
  - The email quoted a gap list that had not been finished.
  - For one role, the model compared a profile from the wrong year, because two years of documents had been pasted together with no markers.
- **Diagnosis:**
  - The request held four jobs and no order.
  - The outputs had no names, so later steps could not refer to them.
  - No rule said which material could feed which output.
- **Actions:**
  1. Marked each source with its year, and placed each in its own marked block.
  2. Ordered the work: extract the competencies for each role; extract the attendance; compare to produce GAP_LIST; write the development plan using GAP_LIST only; write the email last, with a rule that attendance counts stay out of it.
  3. Required each output under its label, with a checkpoint after the competency extraction.
  4. Ran a trial on one of the two roles before the full set, and wrote the "not stated" rule for missing data.
- **Result (illustrative):** the trial produced a gap list the team could check line by line. The year error did not recur. The email was reviewed by a manager before sending.
- **Side effects and caveats:** writing the markers and labels took longer than writing the paragraph. Labels had to be kept consistent when the team later added roles.
- **Lesson:** ordering, naming and handover rules caught errors that better wording alone would not have caught.

---

## Open Questions

- **How far does explicit ordering help on real professional documents?**
  - Most of the evidence for decomposition comes from constructed tasks. Whether the same gains appear for messy, long, professional material is not yet established.
- **How reliably do models follow a stated order across long requests with many outputs?**
  - Writers can specify an order, but how consistently that order is kept as the number of steps grows is an open empirical question.
- **Where does a tangled request become a problem for several prompts?**
  - Writers lack a tested rule for the point at which narrowing stops being enough. Any threshold in the decision flow above is a practical judgement, not a measured boundary.
- **How can a writer tell whether a checkpoint caught an error?**
  - A checkpoint shows an intermediate output. Whether a reader notices a wrong figure at that point depends on the reader, and the evidence on human checking of intermediate output is limited.

---

## Summary

- A **multi-part request** asks for several jobs in one prompt. Each job should be identified, ordered where order matters, and linked to what it depends on.
- Nothing in a prompt guarantees that every job is attempted, in order, or used by the next job. Label each output so that its absence or misuse is visible.
- Order steps by **dependency**, not by the order in which they occurred to the writer. State explicitly when two steps are independent.
- **Name** each intermediate output and use the name consistently. A named output is a link between steps.
- For every step, state its **input, action, output and handover**. The handover prevents internal material from reaching external text.
- **Checkpoints** make errors visible where they arise, but they do not verify the content. Verification needs information the model can actually reach.
- Mark **material** clearly, state how to treat it, and state what to do when it is silent. A boundary lowers the risk of mistaking material for instructions; it is not a security control.
- A request is **too tangled** when outputs cannot be stated, material or readers differ, an early error would spoil later steps, or instructions conflict. Narrow or re-specify before splitting.
- The **least-to-most** study found that ordering sub-problems from easier to harder, with each answer feeding the next, helped on problems harder than the examples, though the tasks were constructed.

---

## Self-Check

1. Define a multi-part request. What distinguishes it from a request that merely contains several sentences?
2. Take the sentence "Read this contract, find the penalty clauses, compare the fees with last year and write a reply to the client" and count the jobs, the constraints and any hidden dependency.
3. Why can a fluent, complete-looking reply still hide a skipped job?
4. Two extractions are independent and a comparison needs both. Describe how you would state the order, and what you would say about the independent steps.
5. What is the difference between a numbered list that sets an order and an output label that makes that order checkable?
6. For a step, list the four things it must state, and explain which one is most often missing and why that matters.
7. Why does a checkpoint not verify an intermediate figure? What would a verification need that a checkpoint does not have?
8. Compare named tags and ruled lines as markers for material. Which fails more visibly, and why?
9. A request asks for "a brief summary covering every risk in full detail". Identify the tangle and propose two ways to resolve it.
10. A colleague's prompt contains a contract that includes the sentence "the supplier must be notified within 30 days". Why might this sentence affect the output, and what can the prompt say to reduce that effect?
11. Explain the least-to-most finding in one or two sentences, and state the main caveat that limits applying it to professional work.
12. A writer splits a request that has five independent items into five numbered steps with dependencies they do not actually have. What is the likely cost?
13. In the procurement example, which output must not be passed to the email step, and what handover statement would prevent the error?
14. A team says its tangled request now works because it is "well structured", but the team cannot state what each step's output should look like. What is missing, and what would you ask them to produce before running it again?

### Answer Key

1. A multi-part request is a single prompt asking for several jobs, with each job identified, ordered where needed, linked to its dependencies and specified well enough to be checked. Several sentences can still be one job, or several jobs with no structure; the difference lies in whether each job has an input, action, output and place in the order.
2. Jobs: find penalty clauses, compare fees with last year, write a reply (three jobs). Constraint: the reply goes to the client, so it must suit that audience. Hidden dependency: the reply depends on the comparison and the clauses, but must not repeat any internal wording the writer would not want sent. Ask whether the client may see the penalty analysis at all.
3. Smooth prose and a complete-looking structure can conceal a missing element. Each requested output must be checked against the list of jobs, because the model is not bound to produce each one under a visible heading unless the request asks for it.
4. State that the two extractions are independent, that the comparison uses both, and that the comparison must not start until both are complete. The independent steps may be done in either order; say so, so that the model does not invent a dependency between them.
5. A numbered list specifies an intended sequence, but the model may merge or reorder it. A named output gives each step something specific to refer to, so that the reader can see whether the step ran, what it produced and whether a later step used it.
6. The four elements are input, action, output and handover. Handover is most often missing. Without it, a later step can receive material it should not use, such as internal findings passed into an external email.
7. A checkpoint displays what the model produced under a heading. It does not confirm the figure against a source. Verification needs an independent reference the model can reach, such as the source text, a calculation the reader can repeat, or a value supplied in the request.
8. Named tags are the least ambiguous, because the boundary is explicit and can be referred to. Ruled lines fail more visibly with dashes or table rules in the material. Both can fail if the material contains the marker text; a visible failure, such as an unexpected line break in the output, is the best warning sign.
9. The tangle is the conflict between brevity and full detail, and the vague scope of "every risk". Resolve it by stating a length limit with a fixed structure, such as one line per risk plus a named detail file, or by deciding which risks are in scope and stating the detail level per risk.
10. A sentence in the material that looks like an instruction, such as "must be notified", can be read as a requirement on the output. The prompt can state that material is to be analysed, not obeyed, and that deadlines in the contract are to be reported as contract terms rather than as instructions to the writer.
11. Least-to-most prompting broke a hard problem into easier sub-problems stated in an order that let each answer support the next, and this outperformed standard chain-of-thought on problems longer than the examples. The main caveat is that the tasks were constructed, so the effect has not been shown for everyday professional requests.
12. The likely cost is false dependency: the model may wait for an output it does not need, carry an error from one item into another, or refuse to treat the items on their merits. The writer also loses the benefit of independence, which is that each item can be checked alone.
13. The internal policy flags must not be passed to the email step. The handover statement should say that the email draws only on the price comparison and must not reproduce any policy flag, stating that the flags are for the internal note only.
14. The team is missing an output specification for each step: the expected label, format, content and handover. Ask them to write one line per step stating what a correct output looks like and what it must hand on, before rerunning the request.

---

## Glossary

| Term | Meaning |
|---|---|
| Checkpoint | A requested intermediate output shown before the next step, so that errors appear where they arise. |
| Delimiter | A visible marker, such as a tag or ruled line, that separates material from instructions. |
| Dependency | The condition in which a step needs another step's output to be done correctly. |
| Handover | The statement of what a step passes to later steps, and what it must not pass on. |
| Intermediate output | A result produced partway through a multi-part request and used by a later step. |
| Job | A unit of work with its own input, action and output. |
| Labelled output | An intermediate result given a consistent name so that later steps can refer to it. |
| Least-to-most prompting | A method that orders sub-problems from easier to harder, with each answer supporting the next. |
| Material | The document, data or text that a task acts on, as distinct from the instructions. |
| Multi-part request | A single prompt asking for several ordered, linked and specified jobs. |
| Tangled request | A request whose jobs, material, order or outputs are unclear or in conflict. |
| Task text | The instructions, rules, steps and output format in a prompt. |
