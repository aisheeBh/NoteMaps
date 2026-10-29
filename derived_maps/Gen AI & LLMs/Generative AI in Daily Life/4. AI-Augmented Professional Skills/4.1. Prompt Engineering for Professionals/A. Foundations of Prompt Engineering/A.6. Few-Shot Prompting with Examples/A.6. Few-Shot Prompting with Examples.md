# A.6. Few-Shot Prompting with Examples

A claims team wants incoming insurance notes sorted into categories that only the team understands. The categories have names such as *pending evidence* and *settled on review*, and the boundary between them depends on wording that the team cannot easily describe. The team adds six short notes, each with its correct category, to the prompt before the new note. The model now follows the team's pattern closely. The examples have done what the instruction could not: they have shown the pattern.

> **Definition — Few-shot prompting:** including a small number of worked examples in a prompt, each pairing an input with its desired output, so that the model can follow the pattern for a new input.

> **Definition — One-shot prompting:** a few-shot prompt with a single example.

**Why it matters**

- Some patterns are easier to show than to describe. Examples carry tone, boundaries and format together, without requiring the author to state every rule.
- Few-shot examples are often the fastest way to fix an inconsistent classification or an unusual output format.
- Examples are also powerful in a less visible way: they teach the model every feature they contain, including the ones the author did not intend.
- The technique is cheap in writing and expensive in length, and it has specific failure modes that a beginner must learn to recognise.

---

## What an Example Does

- An example shows the model one complete instance of input and output. The model does not learn the example permanently; it uses the example as part of the context for the new request.
- Several examples together show a pattern: how the categories are used, how long the answers are, how borderline cases are handled and how the format is laid out.
- The examples therefore set a standard. A model that sees short, consistent answers in the examples tends to produce short, consistent answers for the new input.

**Study card — Brown and colleagues (2020), *Language Models are Few-Shot Learners* (NeurIPS 2020)**

- **Design:** a model with 175 billion parameters was given tasks with zero, one or a few demonstrations in the prompt, and no internal parameters were updated.
- **Finding:** performance on several tasks improved as demonstrations were added.
- **Significance:** demonstrations in the prompt became a practical way of directing a general model without retraining it.
- **Caveat:** the gains were uneven across tasks, and the same mechanism that helps can also teach unwanted patterns.

---

## Choosing the Examples

A few-shot prompt is only as good as its examples. A beginner can work through six decisions.

1. **Represent the real inputs.** Choose examples drawn from the kinds of input the prompt will meet, not from the easiest cases.
2. **Cover each category.** If there are five categories, each should appear in at least one example, so the model does not learn that some categories are absent.
3. **Include one borderline case.** A borderline example, with the reason for its label, shows where the boundary lies.
4. **Use one format throughout.** Every example should have the same layout, label and length rules as the instruction.
5. **Check every label.** An example with an error teaches the error, so each label should be confirmed by someone who knows the standard.
6. **Decide the order.** Choose an order deliberately and test whether it matters, rather than leaving it to chance.

> **Mnemonic — "RCBFLO":** Represent, Cover, Borderline, Format, Labels checked, Order decided.

**Figure 1.** The steps for choosing few-shot examples, with checks at the labelling and testing stages.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    S["Sample real inputs<br/>from the task's range"]
    C{"Does every category appear<br/>in at least one example?"}
    B["Add one borderline case<br/>with the reason for its label"]
    L{"Has an expert confirmed<br/>every label?"}
    O["Choose and record an order"]
    T["Test with the examples,<br/>and with other orders"]
    G{"Stable across orders<br/>and inputs?"}
    OK["Keep the examples<br/>with their version record"]

    S ==> C
    C -- "no" --> S
    C -- "yes" --> B
    B ==> L
    L -- "no" --> B
    L -- "yes" --> O
    O ==> T ==> G
    G -- "no" --> O
    G -- "yes" --> OK

    class S,B,O detail
    class C,L,G key
    class T accent
    class OK good
```

---

## How the Examples Bias the Answer

Examples are not neutral. Several effects have been studied, and each can be a source of error.

### Label and position effects

**Study card — Zhao and colleagues (2021), "Calibrate Before Use: Improving Few-Shot Performance of Language Models" (ICML 2021)**

- **Design:** the authors analysed GPT-3's behaviour on few-shot classification and looked for systematic biases in its answers.
- **Finding:** three biases were identified, including a majority label bias, in which the model favours labels that appear often among the examples, and a recency bias, in which it favours labels near the end of the prompt.
- **Significance:** the same examples can lead to different answers depending on how many of each label they contain and which comes last.
- **Caveat:** the authors also proposed a calibration method to reduce these biases. It is a technical step, not a reason to skip checking.

> **Example:** if a prompt's last example is labelled *settled*, the model may lean toward *settled* on an ambiguous new note. Changing the last example can change the answer, which is why label counts and order must be checked.

### Sensitivity to order

**Study card — Lu and colleagues (2022), "Fantastically Ordered Prompts and Where to Find Them" (ACL 2022)**

- **Design:** the same set of examples was presented in different orders to GPT-family models on text classification tasks.
- **Finding:** the order alone could separate strong few-shot results from results close to chance. A good order for one model did not transfer reliably to another.
- **Significance:** a few-shot prompt that scores well may owe its score to an accident of arrangement, and any evaluation must test several orders.
- **Caveat:** the authors also proposed a way to select a better order without a labelled development set. Their method was specific to the setting studied.

### Sensitivity to the label values themselves

**Study card — Min and colleagues (2022), "Rethinking the Role of Demonstrations: What Makes In-Context Learning Work?" (EMNLP 2022)**

- **Design:** the gold labels in demonstrations were replaced with random labels, and performance was compared across tasks and twelve models, including GPT-3.
- **Finding:** on classification and multiple-choice tasks, random labels caused only a small performance drop. The label space, the distribution of the input text and the format of the sequence accounted for much of the effect.
- **Significance:** it is a mistake to assume that the correctness of each label is the only thing that matters. The examples also teach categories, format and the typical shape of the input.
- **Caveat:** the finding applies to the tasks and models studied, and it does not mean that labels never matter.

> **Watch out:** a few-shot prompt can look sound because its examples are correct, while the wrong categories, the wrong format or an unrepresentative input distribution are doing most of the teaching.

---

## Worked Example (Illustrative): From Zero to Six Examples

**Situation:** a team asks a model to classify insurance notes as *pending evidence*, *settled on review* or *escalated*.

1. **Zero-shot baseline:** the instruction with category definitions gives sensible answers on clear notes and inconsistent ones on notes that mention evidence in passing.
2. **Add two examples:** one clear *pending evidence* and one clear *settled on review*. Results improve on clear notes but *escalated* is never chosen.
3. **Add a category example:** one *escalated* note is added. The model now uses all three labels.
4. **Add a borderline case:** a note that says evidence is awaited but the claim has been settled in principle. The label and its reason are shown.
5. **Test order:** the six examples are presented in three different orders. Two orders produce the same answers on the test set; one order changes four answers.
6. **Decide and record:** the team fixes the order that gave the most stable answers, records the version and the test results, and keeps the instruction and examples together.

> **Example:** the final prompt carries the definitions, six examples in the chosen order and the instruction to answer with the label only.

> **Remember:** each example must earn its place by covering a category, a boundary or a format that the instruction did not make clear.

**Figure 2.** Accuracy against the number of examples for a classification task (schematic, not plotted from data).

![Figure 2. Accuracy against the number of examples for a classification task (schematic, not plotted from data)](fig-A6-accuracy-curve.svg)

---

## Trade-Offs of Few-Shot Prompting

- **Length:** examples use part of the window and add cost on every request. A long example set can crowd out the material the task needs.
- **Consistency:** examples make the output more uniform, but they can also make the model copy surface features, such as length or wording, that the author did not intend.
- **Maintenance:** each change to the category scheme requires examples to be revised. An example set can go out of date while the instruction remains current.
- **Privacy:** examples are often drawn from real cases. An example containing a name or a claim number sends that detail with every request, so examples should be anonymised and checked.
- **Diminishing returns:** adding examples helps until the pattern is shown; beyond that, extra examples often add cost without adding accuracy. The point of diminishing returns must be found by testing.

> **Watch out:** a few-shot prompt can quietly become the specification. If the examples are the only place the boundary is recorded, a new team member cannot see the rule that the output follows.

**Figure 3.** How the same six examples change the answers when only the order is varied (illustrative figures).

![Figure 3. How the same six examples change the answers when only the order is varied (illustrative figures)](fig-A6-order-variation.svg)

---

## Designing Example Sets That Last

- **Record the reason for every example.** A one-line note on why it was chosen helps the next reviewer.
- **Keep a held-out test set.** Examples should not be the only test; use inputs the prompt has not seen.
- **Version the example set with the instruction.** A change to one should be a change to both.
- **Review examples when the task changes.** New categories or new kinds of input need new examples.

**Figure 4.** Flow for maintaining an example set after its first release.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    R["Release example set<br/>with version number"]
    M["Monitor a sample<br/>of real inputs"]
    D{"New category or<br/>new kind of input?"}
    U["Revise examples<br/>and the instruction together"]
    T["Re-test on held-out inputs<br/>and several orders"]
    K["Keep and record"]

    R ==> M ==> D
    D -- "yes" --> U ==> T ==> K
    D -- "no" --> K
    K -. "next review" .-> M

    class R core
    class M,D key
    class U accent
    class T key
    class K good
```

**Case study (illustrative): a claims team's example set**

- **Situation:** a claims team used a six-example prompt to classify notes, and it worked well for the first two months.
- **Problem:** after a product change, a new kind of note appeared that matched none of the existing categories. The model forced it into *pending evidence*, and the team did not notice for three weeks.
- **Diagnosis:**
  - the examples were the only record of the boundaries, so the new case had no written rule;
  - no monitoring of real inputs was in place;
  - the examples had been tested only on the original set.
- **Actions:**
  1. Wrote the category boundaries in the instruction, with the reason for each.
  2. Added a monthly sample of real notes, reviewed by a claims handler.
  3. Created a held-out test set that included the new note type, and re-ran the prompt on several example orders.
  4. Added one example for the new category, with its reason.
- **Result (illustrative):** the new note type was routed correctly in the held-out test, and the monthly review caught a second drift early.
- **Side effects / caveats:** the review took a claims handler about half a day each month, and the new example lengthened every request.
- **Lesson:** examples teach a pattern, but the boundaries and the reason for each example must be written down and monitored.

**Figure 5.** The sequence of failure and repair in the claims case study.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    F1["Product change creates<br/>a new kind of note"]
    F2["Forced into pending evidence<br/>for three weeks"]
    R1["Boundaries written into<br/>the instruction with reasons"]
    R2["Monthly sample of real notes<br/>reviewed by a handler"]
    R3["Held-out set includes<br/>the new note type"]
    R4["One example added<br/>for the new category"]
    OK["Routed correctly<br/>and drift caught early"]

    F1 ==> F2
    F2 -.-> R1
    R1 ==> R2 ==> R3 ==> R4 ==> OK

    class F1,F2 caution
    class R1,R2,R3 key
    class R4 accent
    class OK good
```

---

## Open Questions

- **How many examples are enough?**
  - Gains flatten at some point, but the point depends on the task, the model and the variety of inputs. No general rule has been settled.
- **Which features do examples teach beyond their labels?**
  - Min and colleagues suggest that label space, input distribution and format matter, but the full set of features that transfer is not well mapped.
- **Can example order be chosen without labelled data?**
  - Methods exist for some settings, but their reliability across tasks and models is still being tested.

---

## Summary

- **Few-shot prompting** includes a small number of input–output examples so that the model can follow a pattern for a new input.
- Examples set a standard for label, length, format and tone, and they are often the fastest fix for inconsistent results.
- Choose examples that represent real inputs, cover every category, include a borderline case, share one format and carry confirmed labels.
- Examples can bias answers through the number and position of labels; the label counts and the last example deserve particular attention.
- Order can change results substantially, so test several orders and record the one used.
- Min and colleagues found that the label space, input distribution and format often matter more than label correctness alone.
- Examples lengthen every request, can carry private data and can quietly become the only specification; record the boundaries they illustrate.
- Maintain example sets as the task changes, and version them with the instruction.

---

## Self-Check

1. Define few-shot prompting and one-shot prompting. What does an example contribute that an instruction alone may not?
2. List the six decisions for choosing examples, and identify the one most often skipped.
3. Why should an example set include a borderline case, and what should the case show?
4. Describe the majority label and recency biases that Zhao and colleagues (2021) reported, and say how they could change an answer.
5. What did Lu and colleagues (2022) find about the order of examples, and what does it imply for evaluation?
6. What did Min and colleagues (2022) find about the labels in demonstrations? Why does that finding not mean that labels are unimportant?
7. A few-shot prompt has six correct examples and still gives inconsistent answers. Give two explanations that do not involve incorrect labels.
8. Why is adding more examples not always an improvement? What trade-offs does each addition introduce?
9. Explain the privacy risk of using real cases as examples and how to reduce it.
10. In the worked example, which step revealed the order sensitivity, and what did the team do with the result?
11. The claims case study failed because the boundaries existed only in the examples. Propose a better record of the rule.
12. How would you decide between a few-shot prompt and a refined zero-shot instruction for a new task?

### Answer Key

1. Few-shot prompting gives the model input–output examples in the prompt so that it can follow a pattern for a new input. An example can show tone, boundaries and format together, which may be hard to describe in words alone.
2. Represent real inputs; cover each category; include a borderline case; use one format; check every label; decide the order. The label check, or the order decision, is often skipped, though either can change results.
3. Borderline cases show where the category boundary lies. The case should show the label and the reason, so the model and the reader see the rule rather than only the outcome.
4. The majority label bias favours labels that appear often among the examples; recency bias favours labels near the end of the prompt. If the final example carries a particular label, the model may lean toward it on an ambiguous input.
5. The same examples in different orders produced results ranging from strong to near chance. A good order for one model may not transfer to another, so evaluation must test several orders and report the spread.
6. Random replacement of correct labels caused only a small drop on the classification and multiple-choice tasks studied, which suggests that label space, input distribution and format carry much of the effect. Labels still matter in some settings, and the finding is limited to those tasks and models.
7. The examples may cover the categories unevenly, the format may differ between examples, the order may favour a label through recency, or the inputs may not match the real distribution.
8. Each example adds length and cost, and it can teach surface features or crowd out needed material. Beyond a point, extra examples add cost without improving accuracy, which testing must reveal.
9. Real cases may contain names, identifiers or claim details that are sent with every request. Examples should be anonymised and checked before use.
10. Testing the six examples in three orders revealed that one order changed four answers. The team chose the order with the most stable results, recorded it and tested its stability again.
11. Write the category boundaries and the reason for each in the instruction, kept with the example set, and version them together. A new reader can then see the rule without reconstructing it from examples.
12. Start with a refined zero-shot instruction and test it on representative inputs. Add examples only if the outputs are inconsistent because the pattern is hard to describe, and then test the examples in several orders against held-out inputs.

---

## Glossary

| Term | Meaning |
|---|---|
| Borderline case | An example near the boundary between two categories, shown with its reason. |
| Few-shot prompting | Including a small number of input–output examples in a prompt. |
| Held-out test set | Inputs kept aside from the examples, used to test a prompt. |
| Label bias | A tendency to favour labels that appear often or late in the examples. |
| One-shot prompting | Few-shot prompting with a single example. |
| Order sensitivity | Variation in results caused by the order in which examples are presented. |
| Recency bias | A tendency to favour answers that sit near the end of the prompt. |
