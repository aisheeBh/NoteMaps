# B.10. Testing Prompts Across Varied Inputs

A customer-experience team at an invented telecommunications company, Brightwater Telecom (illustrative), wrote a prompt that turned complaint emails into a one-line summary with a category. The writer tested it on three clean, typical emails, and it worked every time.

On the first live batch, short messages were given categories that the text did not support, a thread with a contradiction reported only one of the two statements, and a complaint written in Portuguese came back summarised in English without anyone asking for that. Each failure was predictable from the wording. None had been tested, because every test input looked like the one that inspired the prompt.

> **Definition — Varied input set:** a small, deliberately chosen collection of inputs that differ from one another along the dimensions a prompt will meet in use, used to reveal where the prompt's wording is ambiguous or fragile.

**Why it matters**

- A prompt is usually tested on the example that inspired it. That example is the most typical, cleanest input the writer has, so it shows the prompt at its best.
- Real inputs vary in length, completeness, consistency, language and phrasing. The gap between the writer's test and real use is where fragile wording causes failures.
- Varied testing turns vague worry into specific findings. A failure on a short message points at a named gap; a general sense that the prompt "might not be robust" does not.
- A failure found before release costs a rewrite. The same failure found by a customer costs far more.
- The habit is cheap. A set of eight to twelve inputs, reused, is often enough to find the main weaknesses of a prompt.

---

## Why a Single Good Result Proves Little

### The writer's test is not a sample of use

- A writer chooses the test material from what they have to hand, which is usually clean, complete and similar to the examples that shaped the wording.
- The prompt is therefore tested on the cases it was designed for. Its wording never meets the cases the writer did not think of.
- **Watch out:** a prompt that passes the examples it was written from has shown that it can work on those examples. It has not shown anything about the rest of the inputs it will receive.

### Testing to find limits

- The question to ask is "where does this prompt fail?", not "does it work?". A question that can be answered yes by the writer's own examples will be answered yes.
- Each input in the set should pose a specific question about the wording. "What happens when the date is missing?" is a useful question; "Does it look right?" is not.
- Good test inputs are chosen to be awkward in one known way, so that a failure can be traced to that way.

### The cycle of finding and fixing

**Figure 1.** The cycle of testing across varied inputs: failures point to a specific part of the wording, one change is made, and the same set is run again.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    A["Choose inputs that differ<br/>along the dimensions of use"]
    B["Run the same prompt<br/>on each input"]
    C["Check each output against<br/>the features it must have"]
    D{"Does a feature fail<br/>on some inputs only?"}
    E["Find the wording that<br/>leaves the case open"]
    F["Change one part<br/>of the wording"]
    G["Rerun the same set<br/>and record the result"]
    H["Widen the set to a<br/>dimension not yet covered"]

    A ==> B ==> C ==> D
    D -- "yes" --> E
    E ==> F ==> G
    G -. "back to the same set" .-> B
    D -- "no" --> H
    H ==> A

    class A,B,C key
    class D key
    class E caution
    class F accent
    class G good
    class H detail
```

---

## Building a Small Input Set

### Start from real material

- The most useful inputs come from the material the prompt will actually receive: past emails, records, transcripts or documents.
- Where data rules restrict what may be copied into a test, use anonymised or invented material that keeps the same structure.
- Keep a short note beside each input of why it is in the set. The reason is what allows the set to grow when a new failure is found.

### Dimensions worth varying

- **Typical:** a clean, complete example. It is the baseline against which the others are compared.
- **Length:** one very short input and one very long input, such as a thread with many replies and signatures.
- **Completeness:** an input missing a field the prompt relies on, such as a date, a reference number or a name.
- **Consistency:** an input in which two statements conflict, or in which the material contradicts the request.
- **Phrasing:** the same request stated in several ways that preserve its meaning.
- **Language and register:** material in another language, informal wording, slang, abbreviations or technical jargon.
- **Format:** pasted tables, broken line breaks, duplicated text, or characters lost in copying.

**Figure 2.** An input set built around one typical case, with the variations the prompt is most likely to meet placed around it.

![Figure 2. An input set built around one typical case, with the variations the prompt is most likely to meet placed around it](fig-B10-input-set-design.svg)

- **Vary one dimension at a time first.** A failure then has one cause. Combined variations come later, once each single variation is understood.
- **Include a few combinations.** A short message in another language, or a missing date in a long thread, can fail where each variation alone does not.

### How many inputs

- No research establishes a minimum size. The aim is coverage: each dimension the prompt will meet should appear at least once.
- A set of eight to twelve inputs is common in practice for a single prompt. It is enough to show the main gaps, and small enough to rerun after each change.
- **Watch out:** a set that is varied but contains inputs the prompt will never meet tells the writer little about real use. Relevance to the real workload matters more than the number of inputs.

---

## Reading What Varies and What Does Not

### Read by feature, not by impression

- Before running the set, list the features every acceptable output must have. Examples include: each theme cites a passage; the count is correct; no item is invented; the output uses the language the instruction asks for.
- Read each output against that list, one input at a time, and record which features hold.
- A general impression that an output "looks fine" is the same mistake as testing only on the writer's own example. The features make the reading specific enough to compare across inputs.

**Figure 3.** Which features hold for each input in an illustrative set, for an invented complaint prompt.

![Figure 3. Which features hold for each input in an illustrative set, for an invented complaint prompt](fig-B10-feature-matrix.svg)

### Patterns that point to fragility

**Table 1.** Patterns of variation, what each usually indicates and the first response to try.

| Pattern in the results | What it usually indicates | First response |
|---|---|---|
| A failure only on very short or very long inputs | The wording assumes a typical size | State how to handle the extremes, such as a rule for brief input |
| A failure only on inputs with missing items | No rule for missing information | Add an explicit rule, such as "write 'not stated'" |
| A failure only when material contradicts itself | The prompt expects one consistent source | Say what to do with conflicting statements, such as listing both |
| A failure only when the request is reworded | A key word carries an unintended meaning | Find the word whose change alters the result, and define it |
| Output changes with irrelevant features | The wording is sensitive to form | Test equivalent formats and make the rule independent of form |

- **Read the pattern, not the single failure.** One failure may be bad luck; a failure that clusters around one kind of input shows where the wording is weak.
- **Change one part at a time.** When several parts change at once, the cause of any improvement or new failure cannot be identified.

**Figure 4.** From a pattern in the results to the first change worth trying.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222

    Q1{"Do failures cluster<br/>on one kind of input?"}
    Q2{"Is that kind missing or<br/>conflicting material?"}
    Q3{"Is that kind an extreme<br/>length or a very short message?"}
    Q4{"Does a reworded request<br/>change the result?"}
    A1["Define the extreme case<br/>and state a rule for it"]
    A2["Define the key word that<br/>carries the change"]
    A3["Add a rule for missing<br/>or conflicting statements"]
    A4["Check the form of the output<br/>and state the rule plainly"]
    N["Rerun the same input<br/>before drawing a conclusion"]
    R["Rerun the whole set<br/>after one change"]

    Q1 -- "yes" --> Q2
    Q1 -- "no" --> N
    Q2 -- "yes" --> A3
    Q2 -- "no" --> Q3
    Q3 -- "yes" --> A1
    Q3 -- "no" --> Q4
    Q4 -- "yes" --> A2
    Q4 -- "no" --> A4
    A1 ==> R
    A2 ==> R
    A3 ==> R
    A4 ==> R

    class Q1,Q2,Q3,Q4 key
    class A1 accent
    class A2 caution
    class A3,A4 detail
    class N muted
    class R good
```

> **Watch out:** a failure that appears on one run and not the next can be random variation rather than a wording problem. Rerunning the same input before drawing conclusions separates the two, but it does not replace a set of varied inputs.

---

## Paraphrase and Re-reading Tests

### Paraphrase tests

- A **paraphrase test** writes three to five rewordings of the same request, keeps the input fixed, and compares the results.
- If the substance of the output changes across rewordings, the wording depends on something that the writer did not intend. The changed word or phrase is the lead to investigate.
- Each rewording must preserve the meaning. A paraphrase that changes what is asked tests a different request and proves nothing about fragility.

**Study card — Mizrahi and colleagues (2024), "State of What Art? A Call for Multi-Prompt LLM Evaluation" (*Transactions of the Association for Computational Linguistics*, 2024)**

- **Design:** instructions for many tasks were rewritten into paraphrases using automatic methods, with the paraphrases checked by hand. The same models were then evaluated across all of the paraphrases, not only the original wording.
- **Finding:** the authors analysed about 6.5 million instances, covering 20 language models and 39 tasks from three benchmarks. Performance shifted substantially depending on which instruction template was used, both in absolute terms and in how models compared with one another.
- **Significance:** a single wording gives a narrow view of how a prompt behaves. Paraphrase variation is a direct way to see how much a result depends on wording.
- **Caveat:** the study concerned how models are evaluated across many tasks. Its scale does not transfer directly to one professional prompt, but the principle of testing more than one wording does.

### Re-reading tests

- Give the prompt to a colleague who has not seen the writer's intentions, and ask them to state, before running it, what the output should contain. Compare their description with the writer's.
- Where the colleague's expectation differs from the intended output, the difference locates the ambiguity in the wording.
- A similar check can be run with the model: ask it to list the questions it would need answered before starting. Those questions show which parts of the wording it considers unclear. The list shows how the wording was read, not that the model will act on every input in the same way.

**Figure 5.** A paraphrase test: the same request is worded three ways, run on one input, and any change in substance is traced to a word.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    O["Original request<br/>one fixed input"]
    P1["Rewording one<br/>same meaning"]
    P2["Rewording two<br/>same meaning"]
    P3["Rewording three<br/>same meaning"]
    R{"Does the substance of<br/>the output change?"}
    W["Identify the word or phrase<br/>that differs between versions"]
    K["Define that word in the<br/>prompt and retest"]
    S["Output is stable<br/>across rewordings"]

    O ==> P1
    O ==> P2
    O ==> P3
    P1 --> R
    P2 --> R
    P3 --> R
    R -- "yes" --> W
    W ==> K
    K -. "run the paraphrases again" .-> R
    R -- "no" --> S

    class O core
    class P1,P2,P3 key
    class R key
    class W caution
    class K accent
    class S good
```

---

## Combining Variations

### Where two edges meet

- A single variation shows what a prompt does at one edge of its inputs. A combination shows what happens where two edges meet.
- A useful combination is one that two ordinary variations could produce together.
  - *e.g.* a two-line message written in Portuguese with no account reference. A rule written for typical English messages may not cover that input at all.
  - *e.g.* a long thread in which the date appears only in a quoted reply.
- Add combinations after the single variations are understood, and keep them few. Each combination that fails should be split back into its single parts, so that the cause can be found.

## Language, Register and Format Variation

### Language

- The instruction and the material may be in different languages. The prompt should say which language the output must use, because a model may follow the language of the material rather than of the instruction.
- Test at least one input in each language the prompt will meet. Check the output language, the handling of names and the translation of technical terms separately.
- **Watch out:** an output that is fluent in another language is not proof that the content is faithful to the original. Someone who reads that language must check a sample.

### Register and jargon

- Informal messages, abbreviations and internal jargon can change how a prompt is read. A message such as "still broken, third time" may be classed as a complaint about a repair, a billing problem or a general mood, depending on the wording of the prompt.
- Test with inputs written in the register the prompt will receive, not only in the register the writer uses.

### Format and damage

- Pasted tables, duplicated text, broken line breaks and lost characters are common in real material. A prompt that works on clean text can behave differently on damaged text.
- Include one input that has been damaged in a realistic way, and check whether the prompt still extracts the parts it needs.

---

## Study Card: Behavioural Testing by Varying Inputs

**Study card — Ribeiro and colleagues (2020), "Beyond Accuracy: Behavioral Testing of NLP Models with CheckList" (ACL 2020)**

- **Design:** the authors proposed a method for testing language-processing systems by behaviour, borrowing from software testing. Tests are organised as a matrix of linguistic capabilities against test types. Three test types are central:
  - **minimum functionality tests**, which are simple cases targeting one specific behaviour;
  - **invariance tests**, in which the output should stay the same after a change that does not alter the meaning, such as introducing typographical errors;
  - **directional expectation tests**, in which a meaningful change should move the output in a predictable direction.
- **Finding:** the authors reported failures in commercial and research systems on the tasks examined, including failures that held-out accuracy did not reveal. In a user study, a team that had already tested its commercial sentiment model extensively used the method and found further bugs.
- **Significance:** a model can score well on a standard test set and still fail on simple variations of its inputs. Varying inputs deliberately is a way to find those failures.
- **Caveat:** the study concerned language-processing models, and its tests were built for those tasks. The transferable idea is the invariance test: a change in wording that should not change the substance of the answer should not change it.

> **In practice:** a professional invariance test takes a working input, makes a harmless change such as a typing error, a different date format or a reordered list, and checks that the substance of the output does not change. A change that does alter the output identifies a dependency on surface form.

---

## Worked Example (illustrative): Testing a Complaint Summary Prompt

- **Situation:** the Brightwater Telecom team's prompt turns complaint emails into a one-line summary and a category from five agreed categories.
- **Input set:** eight inputs, built as follows.
  1. A typical email with a clear date and product.
  2. A very short message: "No signal since Tuesday."
  3. A long thread of twelve replies with signatures and disclaimers.
  4. An email with no date or account reference.
  5. An email in which the customer says the bill has been paid and also that it has not.
  6. The same complaint reworded, with the same facts in different words.
  7. A complaint written in Portuguese.
  8. A pasted message with broken line breaks and a duplicated paragraph.
- **Results (illustrative figures):** of the eight inputs, five produced a satisfactory summary, and three did not. The short message was given the category "other" with a summary that invented a fault type. The contradictory email summarised only the customer's first statement. The Portuguese message was summarised in English without any instruction to do so.
- **Changes, one at a time:**
  1. Added a rule: where the message is too brief to classify, use "unclear" and quote the message.
  2. Added a rule: where the customer's statements conflict, list both, with the sentence in which each appears.
  3. Stated the output language explicitly.
- **Retest:** the same eight inputs were rerun after each change. The short message and the contradictory email were then handled as specified, and the Portuguese message was summarised in Portuguese. The paraphrase test then showed that one rewording of the request, which said "problem" instead of "complaint", produced a different category for one input. The team defined "complaint" in the prompt.
- **Lesson:** the wording gaps appeared at the edges of the input range. The writer's original examples would never have revealed any of them.

> **Watch out:** a set of inputs chosen only to break the prompt can show a prompt as worse than it is in normal use. Balance the set with typical cases, so that the reader can see which failures matter in practice.

---

## Open Questions

- **How many varied inputs are enough for a professional prompt?**
  - No research establishes a minimum. Coverage of the dimensions of use is the working principle, but how much coverage is enough for a given risk is not settled.
- **Do paraphrase-based tests predict the failures real users will encounter?**
  - Paraphrases written by a writer may differ from the phrasing that real people use. How closely the two match is not well measured.
- **How should a varied set be maintained as material changes?**
  - New document types and new kinds of input arrive over time. Keeping the set current, and deciding when an old input is no longer representative, has no agreed practice.
- **How should rare but high-stakes inputs be tested?**
  - A rare input may matter far more than its frequency suggests, yet it is also the input least likely to appear in a small set. Balancing the two is a judgement that current guidance does not settle.

---

## Summary

- A prompt tested only on the example that inspired it has been shown to work on that example, and nothing more.
- A **varied input set** differs from one input to another along the dimensions of use: typical, length, completeness, consistency, phrasing, language and format.
- Test to find **limits**, using inputs chosen to pose a specific question about the wording.
- Read results **by feature**, and look for patterns: a failure that clusters on one kind of input points to a specific gap in the wording.
- Use **paraphrase tests** to find words whose change alters the result, and **re-reading tests** to find where a reader would interpret the wording differently.
- The **invariance** idea from behavioural testing: a harmless change to an input should not change the substance of the answer.
- Mizrahi and colleagues (2024) found that model performance shifted substantially with the instruction template, so a single wording gives a narrow view.
- Change **one part of the wording at a time**, and rerun the same set after each change, so that the effect of each change is known.
- Keep the set **balanced**: typical cases alongside awkward ones, and inputs that the prompt will actually meet.
- How outputs are scored against a standard is a separate question from which inputs to test.

---

## Self-Check

1. Why is a prompt tested only on the example that inspired it a weak test?
2. Define a varied input set and list at least five dimensions along which inputs can vary.
3. What is the difference between testing to find limits and testing to confirm that a prompt works? Which is more useful early on?
4. A prompt fails only on very short messages. What does that pattern suggest, and what would you try first?
5. Why should a writer vary one dimension at a time before combining variations?
6. Describe a paraphrase test. What must be true of each rewording for the test to be valid?
7. What does a change in output after a paraphrase tell you, and what does it not tell you?
8. Explain the invariance idea from behavioural testing and give a professional example of an invariance test.
9. Why might a prompt that works in English fail on a complaint written in another language, even when its instruction is also in English?
10. A colleague says the prompt is "robust" because it worked on twenty varied inputs. What would you ask about those inputs before accepting the claim?
11. The team fixed a failure on one input and the failure on a second input appeared. What does that suggest about how the changes were made?
12. A writer includes only inputs designed to break the prompt. What is the risk of that choice, and how would you correct it?

### Answer Key

1. The inspiring example is usually the cleanest and most typical input, so it shows the prompt at its best. A test that can only confirm the writer's expectation reveals little about the wider range of inputs the prompt will receive.
2. A varied input set is a small, deliberately chosen collection of inputs that differ along the dimensions a prompt will meet in use, chosen to reveal ambiguity or fragility. Dimensions include typical content, length, completeness, consistency, phrasing, language, register and format.
3. Testing to find limits asks where the prompt fails and designs inputs to answer that question. Testing to confirm that it works looks for success on expected cases. Early on, finding limits is more useful, because it directs the next change.
4. The pattern suggests the wording assumes a typical length, or gives no guidance on brief input. The first response is to state how brief input is to be handled, for example by using a defined category for unclear messages and quoting the input.
5. Changing several parts at once makes it impossible to tell which change caused an improvement or a new failure. Varying one dimension at a time gives a single cause for each observed effect.
6. A paraphrase test writes several rewordings of the same request, runs each on a fixed input, and compares the substance of the outputs. Each rewording must keep the same meaning; otherwise the test is checking a different request.
7. A change after a paraphrase shows that the wording depends on something the writer did not intend. It does not identify which word is responsible, and it does not show how the prompt will behave on other inputs or on real users' phrasing.
8. An invariance test checks that the output stays the same when a change that does not alter the meaning is made, such as a typing error. A professional example is a complaint with a different date format, where the category assigned should not change.
9. The model may follow the language of the material rather than the language of the instruction. The prompt must state the required output language, and the prompt should be tested on inputs in each language it will meet.
10. Ask how the twenty inputs were chosen, whether they spanned the dimensions of use, whether they included awkward cases, and whether the features of a good output were checked for each. Twenty similar inputs show less than a smaller, deliberately varied set.
11. The changes were probably not isolated, or the second fix introduced a new dependency. The team should revert to the earlier version, apply one change at a time, and rerun the whole set after each.
12. The risk is that the prompt looks worse than it is in normal use, which may lead the writer to over-correct for rare cases. The correction is to balance the set with typical inputs and to weight the awkward cases by how often they occur in practice.

---

## Glossary

| Term | Meaning |
|---|---|
| Directional expectation test | A test in which a meaningful change should move the output in a predictable direction. |
| Invariance test | A test in which the output should not change after a change that preserves meaning. |
| Minimum functionality test | A simple test case that targets one specific behaviour. |
| Paraphrase test | Running the same request, worded in several ways that keep its meaning, and comparing the results. |
| Re-reading test | Asking a reader, human or model, to state what they expect the output to be before it is produced. |
| Register | The degree of formality and style of language in an input or an instruction. |
| Varied input set | A small, deliberately chosen collection of inputs that differ along the dimensions of use. |
