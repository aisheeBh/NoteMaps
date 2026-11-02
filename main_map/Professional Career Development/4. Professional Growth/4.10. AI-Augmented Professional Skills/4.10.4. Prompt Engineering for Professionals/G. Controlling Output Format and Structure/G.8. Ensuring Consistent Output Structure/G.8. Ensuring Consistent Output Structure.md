# G.8. Ensuring Consistent Output Structure

**Illustrative scenario.** A programme manager asks an AI assistant for a weekly status report to send to a steering group. In the first week the report has three headings: "Progress", "Risks" and "Next steps". In the second week "Risks" has become "Issues", "Next steps" has disappeared and a new section called "Notes" sits at the end. Each report reads sensibly on its own. Taken together they cannot be compared, and the dashboard that collects the reports by heading name stops working.

> **Definition — Output structure:** the set of sections in a reply, with their names, their order and the kind of content each one holds.

> **Definition — Structural consistency:** the property that repeated outputs for comparable inputs share the same sections, names and order, so that a reader or a program can rely on where each part will be.

> **Definition — Output template:** a fixed skeleton of sections, with named placeholders, supplied in the prompt so that each output fills the same shape.

**Why it matters**

- Readers compare reports over time. A section that moves or changes its name forces them to re-read instead of compare.
- Programs find things by name or position. A renamed heading is a silent failure for any tool that expects the old name.
- An output that is consistent in structure is easier to review, because the reviewer learns where to look.
- Structure can be right in one run and wrong in the next. Without a deliberate control, the variation is invisible until someone notices a gap.

---

## Where Variation Comes From

A prompt does not fix a structure unless it says what the structure is. Several forces produce differences between outputs that look identical on paper.

### Sampling produces different wording

- A language model generates text by choosing among likely continuations, so the same prompt can produce different wording on each run.
- Wording differences are usually harmless. They become structural when the choice of a heading or of a section's presence is left open.
- **Remember:** one run tells you what the model can produce, not what it will produce every time.

### An unspecified structure is free to change

- "Give me a status report" leaves the model to decide the headings, their order and their number.
- Each run then makes its own decisions, and a change of wording in the prompt makes different decisions again.
- The fix is to name the structure, not to hope that it will be obvious.

### The input changes the shape

- A week with no risks, a week with twenty, and a week with a missing owner call for different content.
- A model may drop a section that seems to have nothing in it, or invent a section to hold an unusual item.
- **Watch out:** the sections most often lost are the ones that are empty in that particular input, such as risks in a quiet week.

### Formatting details shift results

**Study card — Sclar, Choi, Tsvetkov and Suhr (2024), "Quantifying Language Models' Sensitivity to Spurious Features in Prompt Design" (ICLR 2024)**

- **Question:** how sensitive are model results to formatting choices that carry no meaning for the task?
- **Results:**
  - small formatting changes in few-shot settings produced accuracy differences of up to 76 points for LLaMA-2-13B;
  - the sensitivity persisted as model size, the number of examples and instruction tuning changed.
- **Conclusion:** a single prompt format can hide a large source of variation, and the authors recommend reporting a range across plausible formats.

> **Watch out:** a template that works in one layout may behave differently after its punctuation, spacing or example order is changed. Test the template as it will be used, not as it was first drafted.

### Models and prompts change over time

- A new model version, a reworded instruction or a different example can change the structure of every output.
- The same prompt is not a fixed specification. It is a request that a particular model at a particular time answers.

| Source of variation | What changes | Control |
|---|---|---|
| Sampling | Wording, and occasionally whether a section appears | Several runs per input, compared by structure |
| Unspecified structure | Heading names, order and number of sections | Named sections in a fixed order |
| Input shape | Empty, very long or conflicting content | Edge-case inputs in the test set, and a rule for empty sections |
| Formatting details | Layout, spacing and order of examples | A fixed template, tested across plausible layouts |
| Model or prompt version | Structure may shift after a change | Version identifiers and a regression set |

**Figure 1.** Sources of structural variation in repeated outputs and the control that addresses each one (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    O["Repeated outputs for<br/>the same kind of input"]
    V1["Sampling<br/>different wording each run"]
    V2["Open structure<br/>headings chosen afresh"]
    V3["Input shape<br/>empty or heavy content"]
    V4["Formatting details<br/>layout and example order"]
    V5["Version change<br/>model or prompt reworded"]
    C1["Several runs per input"]
    C2["Named sections in fixed order"]
    C3["Edge-case inputs and an empty-section rule"]
    C4["Fixed template tested across layouts"]
    C5["Version identifiers and a regression set"]
    R["Consistent structure<br/>that can be checked"]

    O ==> V1
    O ==> V2
    O ==> V3
    O ==> V4
    O ==> V5
    V1 --> C1
    V2 --> C2
    V3 --> C3
    V4 --> C4
    V5 --> C5
    C1 ==> R
    C2 ==> R
    C3 ==> R
    C4 ==> R
    C5 ==> R

    class O core
    class V1,V2,V3,V4,V5 caution
    class C1,C2,C3,C4,C5 key
    class R good
```

---

## Anchoring the Structure in the Prompt

### Name every section and its order

- List the headings exactly, in the order they must appear, and say that no others may be added.
- *e.g.* "Use these headings, in this order, and no others: Progress; Risks; Next steps."
- A named list removes the choice that would otherwise be made differently each run.

### Define what each section holds

- A heading name alone does not fix content. Say what goes under each heading.
- *e.g.* "Risks: one risk per line, each with an owner and a date. If there are none, write 'None this week.'"

### Say what to write when a section is empty

- An empty section is the most common cause of a missing heading.
- Require the heading to appear, with a fixed phrase for the empty case, so that the structure never depends on the content.

### Fix the vocabulary of values

- Use a closed set for categories and statuses, such as "Green, Amber or Red", and forbid synonyms.
- A closed set lets a program count values and lets a reader compare weeks without translating words.

### Show one complete example, labelled as an example

- A single filled example shows spacing, punctuation and the fixed phrases better than a description does.
- **Watch out:** the model may copy the content of the example rather than its shape. Use an example with invented content that is clearly different from the real input, and say that it is an example.

**Figure 2.** Section presence across six runs of one template, for three kinds of input (illustrative figures).

![Figure 2. Section presence across six runs of one template, for three kinds of input (illustrative figures)](fig-G8-run-presence.svg)

**Figure 3.** Anatomy of a fixed output template with named sections, fixed phrases and closed values (schematic).

![Figure 3. Anatomy of a fixed output template with named sections, fixed phrases and closed values (schematic)](fig-G8-template-anatomy.svg)

---

## Testing Structure Across Repeated Runs

### A structure signature

> **Definition — Structure signature:** the ordered list of section names extracted from one output, used to compare outputs without comparing their wording.

- Extract the headings in order; ignore the content underneath.
- Two outputs with the same signature share their shape, whatever their wording.
- Record the signature of every output in the test set, so that a change can be seen across runs.

### Run each input several times

- A single run tells little about how often the structure holds.
- Run each input several times and count how many runs match the expected signature.
- A count per input shows where the template is stable and where it needs a rule.

### Test with inputs that stress the shape

- Include a normal input, an empty input, a heavy input, an input with missing data and an input with conflicting data.
- *e.g.* a week with no risks tests whether the empty-section rule holds; a week with twenty risks tests whether the section stays one section.
- **Remember:** the test set should be chosen to break the template, not to flatter it.

### Worked example (illustrative): testing one template across six runs

1. **Fix the template.** Three headings, a fixed phrase for an empty section and a closed status vocabulary.
2. **Choose three inputs.** A normal week, an empty week and a heavy week.
3. **Run each input six times.** Eighteen outputs in total.
4. **Extract the signature.** Record the heading order for each output.
5. **Count the matches.** Compare each signature with the expected three-heading shape.
6. **Read the mismatches.** Decide whether each one needs a rule in the prompt or a change of input.

| Input type | Runs matching the expected signature (of six) | Typical mismatch |
|---|---|---|
| Normal week | 6 | None |
| Empty week, no risks | 4 | Risks section dropped in two runs |
| Heavy week, many risks | 3 | Risks split into extra headings in three runs |

*Illustrative figures.*

> **In practice:** the empty-week mismatch is solved by the fixed phrase rule. The heavy-week mismatch is solved by a limit on the content of each section. Each fix is tested by running the same inputs again.

---

## Consistency Is Not Correctness

A structure can be perfectly consistent and still wrong. The same heading order can hold a wrong figure every week, and a changed heading can hide a correct one.

**Figure 4.** Structural consistency and content correctness treated as two separate properties (schematic).

![Figure 4. Structural consistency and content correctness treated as two separate properties (schematic)](fig-G8-consistency-matrix.svg)

- **Consistent and correct:** the target state, where both properties are tested.
- **Consistent and wrong:** the most dangerous quadrant, because the stable shape makes the errors look routine.
- **Inconsistent and correct:** the content is right but cannot be read by a program or compared with other weeks.
- **Inconsistent and wrong:** the output is unusable and should be regenerated.

> **Watch out:** a green check on structure says nothing about the facts in the sections. Test content with its own checks, as a separate step.

Tam and colleagues (2024) report that stricter format constraints generally reduced reasoning performance. A structure that forces every answer into a rigid shape therefore deserves a test on the quality of its content, not only on its layout. One design response is to separate the work from the report: the model reasons in one step, and the fixed report is written in a later step, with both tested.

---

## Controlling Change Over Time

### Version the template

- Give each template an identifier and a version number.
- Record the model, its settings and the date with every output set, so that a later difference can be traced to a change.

### Keep a regression set

- A regression set is a fixed group of inputs, including the edge cases, that is run after every change.
- Compare the signatures before and after the change. A change that alters a signature must be justified or reverted.

### Follow the lifecycle of a template

**Figure 5.** The lifecycle of an output template, from first draft to revised and re-tested version (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
stateDiagram-v2
    [*] --> Draft
    Draft --> Pilot : run regression set
    Pilot --> Frozen : signatures stable
    Pilot --> Draft : signatures drift
    Frozen --> Revised : change proposed
    Revised --> Pilot : re-test every input
```

### Approve changes with evidence

**Figure 6.** Change control for an output template: each proposed change is tested against the regression set before it is adopted (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant A as Author
    participant M as Model
    participant R as Regression set
    participant O as Owner
    A->>M: Run proposed template on each input
    M-->>R: Outputs for all test inputs
    R-->>A: Signature report against the frozen version
    alt Signatures match and content checks pass
        A->>O: Request approval of the new version
        O-->>A: Adopt the version
    else Any signature changes without reason
        A->>A: Revert or revise the template
    end
```

---

## Case study (illustrative): a steering group report that drifted

- **Situation:** a programme office generated weekly status reports for twelve programmes. A dashboard collected the reports by heading name.
- **Problem:** in one week, three of the twelve reports had no "Next steps" heading, and the dashboard recorded them as incomplete. (Illustrative figures.)
- **Diagnosis:**
  - the prompt listed topics to cover but named no headings and no order;
  - empty sections were omitted, so a programme with no risks lost its risks heading;
  - the model used for the reports changed during the quarter, and no regression set existed to reveal the change.
- **Actions:**
  1. The prompt named the three headings and their order, and forbade additional headings.
  2. Each heading received a fixed phrase for the empty case.
  3. The status values were limited to a closed set.
  4. A regression set of eight inputs was built, including an empty week and a week with conflicting dates.
  5. Each template version and model was recorded, and signatures were checked before a new version was adopted.
- **Result (illustrative):** on the regression set, every output carried the three headings in order, and the dashboard recorded no incomplete reports in the test week.
- **Side effects:** the prompt grew longer, and the first version was too rigid for programmes that had no risks, which was solved by the empty-section rule.
- **Lesson:** structure belongs to the pair of prompt and model. Both must be recorded, and both must be tested together when either changes.

---

## Open Questions

- **How much structural variation is acceptable to a given reader?**
  - Some readers need identical headings; others need only the same information in roughly the same place. No general threshold is agreed.
- **How stable are structures across model versions?**
  - Models and their settings change over time, and a template's behaviour on one version says little about another. Stability across versions has to be tested locally.
- **Can sampling settings alone remove structural variation?**
  - Lower variation in wording may still leave variation in sections. The relation between settings and structure is not well mapped.
- **How far should a template constrain content before reasoning suffers?**
  - Tam and colleagues report reduced reasoning under format restrictions. Where the balance lies for a specific task is an open judgement.

---

## Summary

- **Structural consistency** means repeated outputs share sections, names and order, so readers and programs can rely on them.
- Variation comes from **sampling**, from **open structure**, from the **shape of the input**, from **formatting details** and from **version changes**.
- Sclar and colleagues found that formatting details alone can shift accuracy by large amounts, so a template should be tested across plausible layouts.
- Anchor the structure: name the sections and their order, define each one, give a **fixed phrase** for empty sections and use a closed vocabulary.
- Test with a **structure signature** over several runs per input, including inputs that stress the shape.
- Consistency is not correctness. A consistent structure can repeat a wrong fact, so content needs separate checks.
- Stricter format demands can reduce reasoning quality, so test the content as well as the layout.
- Version every template, keep a **regression set** and approve changes only when the signatures and content checks pass.

---

## Self-Check

1. What is the difference between structural consistency and content correctness?
2. Name three distinct sources of structural variation in repeated outputs.
3. Why does a prompt that asks for "a status report" produce different structures on different runs?
4. Explain what the Sclar and colleagues study found about formatting details, and what they recommend.
5. Why is an empty section a common cause of a missing heading, and how would you prevent it?
6. What does a closed vocabulary achieve for a program and for a reader?
7. Design a structure signature for a monthly risk register and explain how you would use it.
8. Why should each input be run several times when testing a template?
9. A team reports that every output has the correct headings but two outputs in five contain a wrong budget figure. Explain why this is a content problem and propose a test.
10. Tam and colleagues found that stricter format constraints generally reduced reasoning performance. How would you test whether a rigid template harms the quality of a reasoning task?
11. A model version changes in the middle of a quarter and the outputs look fine to the authors. What should the team have in place to detect structural drift?
12. Propose a change-control process for an output template used by a dashboard, including what must be tested before a change is adopted.

### Answer Key

1. Structural consistency concerns whether the sections, names and order repeat across outputs. Content correctness concerns whether the facts inside the sections are true. An output can have either property without the other, so each needs its own test.
2. Sampling (different wording or section choices on each run), open structure (headings chosen afresh), input shape (empty or heavy content), formatting details (layout or example order) and version change (a new model or reworded prompt). Any three are acceptable.
3. The prompt leaves the headings, their order and their number to the model. Each run makes its own choices from a range of plausible options, so the structure varies.
4. Small formatting changes in few-shot settings produced accuracy differences of up to 76 points for LLaMA-2-13B, and the sensitivity persisted across model size, number of examples and instruction tuning. The authors recommend reporting a range across plausible formats rather than a single format.
5. When a section has no content, the model may omit its heading altogether. A fixed phrase for the empty case, such as "None this week.", requires the heading to appear whatever the content.
6. A closed vocabulary lets a program count and compare values without translation, and lets a reader compare weeks without reinterpreting synonyms.
7. The signature for a risk register is the ordered list of its section names, for example Identifier, Description, Owner, Rating and Mitigation, with the rows of the register set aside. Each output is compared with the expected signature across several runs of each test input, and mismatches are read individually.
8. One run shows what the model can produce, not how often it produces that shape. Several runs per input give a count of matches, which shows whether the structure is stable and where it breaks.
9. Headings are a structural property, and the wrong budget figure is a content property. The structure test passes while the content fails. A content test would compare the figure with the source data for each output and flag any mismatch.
10. Run the same reasoning tasks with the rigid template and with a looser or two-step design, then compare the correctness of the answers, not only their layout. Use inputs that need reasoning, and judge the content with checks that do not depend on the layout.
11. The team should have a versioned template, a record of the model and settings, and a regression set run after every change. Without those, a drift that looks acceptable to the authors is not detected until a downstream program fails.
12. The process should propose the change in writing with a version identifier; run the regression set and compare signatures against the frozen version; check content on the same inputs; obtain approval from the dashboard owner; adopt the new version with a recorded model and date; and revert if any signature changes without a stated reason.

---

## Glossary

| Term | Meaning |
|---|---|
| Closed vocabulary | A fixed set of allowed values, such as statuses or categories, with synonyms forbidden. |
| Empty-section rule | An instruction that a section must appear even when it has no content, with a fixed phrase for that case. |
| Fixed phrase | A set wording used in a template for a recurring situation, such as an empty section. |
| Format sensitivity | The degree to which a model's results change with formatting details that do not change the task. |
| Output template | A fixed skeleton of sections with named placeholders, supplied in a prompt. |
| Output structure | The sections of a reply, with their names, order and content. |
| Regression set | A fixed group of test inputs run after every change to detect unintended differences. |
| Sampling variation | Differences in wording or form between runs caused by a model choosing among likely continuations. |
| Structural consistency | The property that repeated outputs share sections, names and order. |
| Structure signature | The ordered list of section names extracted from one output, used to compare shapes. |
