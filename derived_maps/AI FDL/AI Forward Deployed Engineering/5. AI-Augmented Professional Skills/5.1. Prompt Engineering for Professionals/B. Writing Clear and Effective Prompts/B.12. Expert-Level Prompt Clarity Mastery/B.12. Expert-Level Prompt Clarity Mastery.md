# B.12. Expert-Level Prompt Clarity Mastery

A legal operations lead has maintained a library of contract-summary prompts for a year. After a provider's model update, several prompts began producing answers with different structure, and nobody could say which wording changes had caused it. Experts resolve situations like this with judgements rather than phrases, and those judgements are the subject here.

> **Definition — Clarity judgement:** the practice of deciding, for a particular reader and purpose, how much to state, which requirements conflict, what wording can and cannot achieve, and how to keep a prompt clear over time and across the people who use it.

**Why it matters**

- Clear wording is cheap to write and hard to judge. Experts recognise the difference between a prompt that reads well and one that constrains the output.
- The same prompt can be clear for one model version and unclear for the next, so clarity is a property that has to be re-established, not a permanent attribute of the text.
- A team that shares prompts shares their defects. A definition that means one thing to one writer and another to a second produces outputs that cannot be compared.
- Overclaiming is a professional hazard. A prompt that is said to work, without evidence of the conditions under which it was tested, misleads everyone who relies on it.

---

## Deciding How Much to Say

### Brevity and completeness pull apart

- A short prompt leaves more to the model's defaults. A long prompt gives more to attend to, and not all of it is useful.
- Brevity is therefore not a virtue in itself. The right length is the one in which every sentence carries a requirement, an input or a fact that the reader cannot supply.
- Experimental work has shown how extra text can hurt. Experiments that insert irrelevant sentences into arithmetic word problems have found that accuracy can fall, which is evidence that material which does not bear on the task can change the answer.

### Two kinds of error: padding and starvation

- **Padding** adds material that does not constrain the output. Examples include "be thorough and accurate", "think carefully", and a restatement of the task in three different wordings. These phrases feel protective but name no requirement that a reviewer could test.
- **Starvation** omits the requirement that a competent colleague would need. The writer, who knows the house rules, does not notice that the model has none of them.
- Experts treat the two errors as opposites. Cutting a padded prompt and adding a starved one are both required in a mature revision.

### Judging each sentence

- For each sentence, ask whether a competent colleague would miss the requirement if it were absent.
- If not, ask whether the sentence constrains the output in a way that a reviewer could test. A constraint that can be tested is worth keeping, even when a colleague would manage without it.
- If the sentence adds material that the output does not need, remove it or move it to where it belongs. Extra material is not neutral.

**Figure 1.** Deciding whether a sentence belongs in a prompt.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S["Candidate sentence"]
    Q1{"Would a competent colleague miss<br/>this requirement if it were absent?"}
    Q2{"Does it constrain the output in a<br/>way that a reviewer could test?"}
    Q3{"Does it add material the output<br/>does not need?"}
    K1["Keep, stated in<br/>checkable terms"]
    K2["Keep as a short constraint"]
    X["Remove or move to where<br/>it is needed"]
    C["Remove: padding or<br/>generic exhortation"]

    S ==> Q1
    Q1 -- "yes" --> K1
    Q1 -- "no" --> Q2
    Q2 -- "yes" --> Q3
    Q2 -- "no" --> C
    Q3 -- "yes" --> X
    Q3 -- "no" --> K2

    class S core
    class Q1,Q2,Q3 key
    class K1,K2 good
    class X caution
    class C detail
```

---

## Spotting Contradictions and Unstated Trade-offs

### Contradictions hide in different paragraphs

- A prompt that asks for an exhaustive review and also for a reply under one hundred and fifty words contains a contradiction. Its author rarely sees it, because the author knows which requirement matters more and reads the other as a courtesy.
- Contradictions multiply in long prompts that have been revised by several people. Each revision adds a requirement, and the requirements are never read together.
- The model resolves a contradiction in a way that the writer did not choose. The reply may satisfy one requirement and quietly drop the other, and the reply will look like a reasonable answer.

### Unstated trade-offs

- Many tasks force a choice between two goods. A flagging task trades missed risks against false alarms. A summary trades coverage against precision. A drafting task trades speed against careful checking of each fact.
- A prompt that does not say which error is worse leaves the choice to the model. Experts decide the trade-off in advance and write the decision into the prompt.

**Table 1.** Common trade-offs in professional prompts, what each side costs and what the prompt must state.

| Trade-off | What one side costs | Decision the prompt must state |
|---|---|---|
| Coverage against precision | Long lists include weak items; short lists miss real ones | Which kind of omission is more costly, and how many items are wanted |
| Recall against false alarms | Flagging everything wastes review time; flagging little misses risks | Which error the reviewer will accept, and what happens to a borderline case |
| Speed against verification | Quick drafts carry unchecked facts | Which claims must be verified, and how the output marks unverified content |
| Concision against traceability | Short answers cannot show where facts came from | Whether a source reference is required, and in what form |

### A procedure for finding conflicts

1. List every requirement as an action with a limit, such as "list each open item, at most twelve".
2. Compare each pair of requirements and ask whether both can be met on every plausible input.
3. Where they cannot, decide which governs, and state the decision and its reason.
4. Where the decision has not been made by the people accountable for the output, ask them before writing the prompt. A model cannot make a business decision for its user.

**Figure 2.** Finding and resolving conflicts between requirements in a prompt.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    L["List each requirement<br/>as an action with a limit"]
    P["Compare every pair<br/>of requirements"]
    Q1{"Can both be met on<br/>every plausible input?"}
    Q2{"Has the accountable owner<br/>already decided the trade-off?"}
    OK["No conflict: keep both"]
    D["State the decision<br/>and its reason"]
    A["Ask the owner which error<br/>is worse, then state it"]
    W["Warning: the model's own choice<br/>is not a decision"]

    L ==> P ==> Q1
    Q1 -- "yes" --> OK
    Q1 -- "no" --> Q2
    Q2 -- "yes" --> D
    Q2 -- "no" --> A
    A ==> D
    W -. "applies if left unstated" .-> Q1

    class L,P key
    class Q1,Q2 key
    class OK good
    class D good
    class A accent
    class W caution
```

> **Watch out:** the writer who spots a contradiction after it has produced a bad output is already late. Read a prompt for conflicts before it is used, and read it again after each revision, because revisions create most of the conflicts.

---

## What a Prompt Can and Cannot Fix

### Wording supplies instructions, not knowledge

- A prompt can tell the model what to do with a rule, a fact or a document that is included in the request. It cannot supply a fact that is neither in the request nor reliably known to the model.
- Before revising wording, an expert asks where the shortfall lies: in what the writer knows, in what the material contains, or in what the model can do reliably. Wording repairs only the first, and only when the information is brought into the prompt or the material.

**Figure 3.** Sorting a shortfall by whether the information is present and whether the model can perform the operation.

![Figure 3. Sorting a shortfall by whether the information is present and whether the model can perform the operation](fig-B12-what-wording-can-fix.svg)

### Stated statements are used, unstated ones are not

- Research on what language models learn from one direction of a statement has found a limitation. Berglund and colleagues (ICLR 2024) fine-tuned models on statements of the form "A is B" and found that they did not reliably answer the reverse question, "what is A?", about the same facts.
- The same work reported that when the statement is supplied within the prompt, the reverse relation can be deduced. The practical lesson is that a fact the model needs must be placed in the request, not assumed to be retrievable from what the model has learned.

### Long-tail facts are not reliably remembered

- Mallen and colleagues (ACL 2023) studied open-domain questions and found that language models struggled with less popular factual knowledge, and that increasing model scale did not appreciably improve memorisation of such long-tail facts.
- Their experiments found that retrieving passages for the model helped in these cases, which is why supplying the relevant source is more reliable than asking for recall.
- **In practice:** a prompt that asks the model to recall a regional tax rate, a current price or an internal policy number will sometimes be fluent and wrong. The repair is to supply the source and to ask the model to answer from it.

### Wording cannot create reliable capability

- Some operations are unreliable for a model, whatever the wording. Long multi-step arithmetic on large tables, exact counting across long documents and faithful reproduction of very long records are examples.
- Wording may reduce the damage, for example by asking for a stated method or by asking for the result to be checked against the table, but it cannot make the operation reliable.
- The expert remedy is to change the task design: split it, use a tool that performs the operation exactly, or accept human checking for that step.

### Case study (illustrative): Two requests for one fact

- **Situation:** an analyst at an invented logistics firm, Harbourline Freight (illustrative), needed the customs duty on a product.
- **Problem:** she asked a model to state the duty from memory, then reworded the request eleven times. The replies varied, and some were wrong.
- **Diagnosis:** no amount of rewording could supply a current tariff that the model did not hold reliably.
- **Action:** she attached the current tariff schedule and asked the model to find the line that applied, quote it and say so if no line applied.
- **Result (illustrative):** the replies quoted the same line each time, and the answers could be checked against the schedule in seconds.
- **Lesson:** the wording changed once; the supplied source changed the outcome.

> **Watch out:** a model's fluent answer about a current fact is not evidence that the fact is current. Where the answer depends on recent or local information, the source must be supplied, and the prompt should say what to do when the source is silent.

---

## Clarity Across Model Versions

### Clarity is relative to a model

- A prompt is clear to the model it was tested on. A new version may read the same wording differently, because its training, tuning or defaults have changed.
- Chen, Zaharia and Zou (2023), in a study comparing March and June 2023 versions of GPT-3.5 and GPT-4, reported large changes in behaviour over time. GPT-4's accuracy on identifying prime numbers fell markedly between the two versions, and the authors linked part of the change to a shift in how the model responded to step-by-step prompting. The reported figures differ between versions of their paper, so only the direction and scale of change are relied on here.

**Study card — Chen, Zaharia and Zou (2023), "How Is ChatGPT's Behavior Changing over Time?"**

- **Design:** the same tasks were run on two dated versions of two models, and performance and behaviour were compared.
- **Finding:** performance and behaviour changed substantially between versions, including on tasks where the wording stayed fixed.
- **Caveat:** the exact figures differ between versions of the paper, so no number is quoted here.
- **Significance:** a prompt that was clear to one version has to be re-tested on the next. A change in the provider's model is a change to the prompt's environment.

**Figure 4.** One prompt, a fixed test set and five model snapshots, with and without revision at each snapshot (illustrative figures).

![Figure 4. One prompt, a fixed test set and five model snapshots, with and without revision at each snapshot (illustrative figures)](fig-B12-snapshot-drift.svg)

### Writing for portability

- Avoid wording that works only because of an unusual feature of one version, such as an accidental emphasis on a word that a later version treats differently.
- State the criteria so that a reviewer, or a new model, can be judged against them without reference to the wording that produced the earlier output.
- Keep the test set separate from the prompt. A test set that is written down can be re-run after a model change, while a memory of what worked cannot.

### Pinning and migration

- Where the provider allows a model version to be fixed, prefer a fixed version for production prompts and plan a deliberate migration, rather than accepting silent updates.
- When migrating, run the same test set on the old and new versions, compare the results against the stated criteria and revise only the wording that the comparison shows to be responsible.
- Record the migration in the prompt's history, with the model identifier, the date and the results of both runs.

> **Watch out:** a model update can change behaviour with no change to the prompt. If no test runs after an update, the first sign of a problem will be a user's complaint.

---

## Clarity Across a Team

### Shared definitions

- A team that uses "high-risk", "churn", "open item" or "material change" in its prompts must give each term one meaning. Without a shared definition, two prompts that look alike will select different cases.
- Definitions belong in a glossary that the prompts reference, not in each prompt separately. A definition copied into many prompts drifts as the copies are edited.
- A definition should be operational: it states the test that decides whether a case falls within the term.

### Prompt libraries

- A library is a store of prompts with their purpose, owner, required inputs, known limits, model versions tested and date of last test.
- Entries should carry the data class of the material they expect, so that a user can see whether the prompt may be used for a given document.
- Libraries decay. Without owners and review dates, prompts outlive the processes they were written for, and users continue to run them on material they were not designed for.

**Figure 5.** The life of a library entry, from drafting through testing, release and retesting after each change to the model or the source.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    D["Drafted with owner,<br/>purpose and approved data class"]
    T["Tested on a recorded<br/>set with stated criteria"]
    Q{"Meets the stated criteria<br/>on the recorded set?"}
    R["Released with model identifier,<br/>version and test date"]
    U["Used by the team,<br/>with known limits recorded"]
    C{"Has the model version or<br/>the source material changed?"}
    X["Retest on the same set;<br/>revise only what fails"]

    D ==> T ==> Q
    Q -- "no" --> D
    Q -- "yes" --> R ==> U ==> C
    C -- "yes" --> X
    C -- "no" --> U
    X ==> T

    class D,T key
    class Q,C key
    class R good
    class U detail
    class X caution
```

### Reviewing prompts as specifications

- A prompt that will be used by others is a specification, and it should be reviewed as one. A reviewer asks different questions from those asked of an ordinary text.
- Reviewers ask what each requirement means in operational terms, whether any two requirements conflict, what the output should do when the material is silent, and which errors matter most.
- Reviewers also ask whether the owner would sign the prompt as a statement of what the output must achieve, since a prompt that no one is accountable for will not be maintained.

**Study card — Khattab and colleagues (2023), "DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines" (ICLR 2024)**

- **Design:** the authors proposed a programming model in which language-model pipelines are written as declared modules with stated inputs, outputs and metrics, and an optimiser compiles them into prompts, rather than hand-writing prompt templates.
- **Finding:** the authors reported that compiled programs could outperform standard few-shot prompting, and that programs compiled for small open models could be competitive with expert-written prompt chains for a proprietary model.
- **Significance:** the stable artefact can be the specification, with the wording treated as a derived and replaceable product. This is a research direction, and its practical adoption is still developing.

> **Example (illustrative):** a team's library entry for contract summaries records that the prompt must list each termination right with its clause number, that a missing clause is reported as missing rather than inferred, and that the prompt is valid only for documents in the agreed data class. Anyone reviewing the entry can test whether the prompt meets those statements without reading the wording at all.

---

## Calibrating Clarity to the Reader

### The model is a literal and unforgiving reader

- The model does not know what you meant in the meeting where the task was agreed. It reads the request as text, and fills what is missing with defaults.
- Expert writers therefore test their prompts by asking what the most literal reading would produce, and whether that reading is the one intended.
- The expert does not assume the reader is careless. They assume the reader is faithful to the words, which is a different and more demanding standard.

### Calibrated instruction

- Instruction should be as strong as the requirement and no stronger. A required rule is stated once, clearly. A preference is stated as a preference, with the cases in which it may give way.
- Repeated insistence and typographic emphasis are not calibrated instruction. They signal importance without stating what is required, and they do not show which requirement governs when two conflict.
- Calibration also means stating what the prompt is not for, when that boundary matters. A prompt for summarising contracts is not a prompt for advising on their enforceability.

### Honest claims about a prompt

- A claim about a prompt is a claim about evidence. "This prompt works" is a statement that needs a test, a date, a model version and a set of inputs to support it.
- An honest claim states its scope: "On sixty recorded agreements, using model version X in March, the prompt met the criteria in fifty-six cases; it was not tested on scanned documents or on agreements in other languages."
- An honest claim also states its uncertainty. A prompt that has been tested on a few typical cases has an unknown failure rate on atypical ones, and the report should say so.

### Case study (illustrative): Ashworth Legal Services and its prompt library

- **Situation:** an invented firm, Ashworth Legal Services (illustrative), had a library of about forty prompts for contract summaries, written by different lawyers over two years.
- **Problem:** after the provider changed its model, several prompts produced summaries with different structure and, in a few cases, omitted termination rights. The team could not say which prompts were affected, because nobody had recorded the model version each was tested on.
- **Diagnosis:**
  - the prompts used different words for the same concepts, such as "exit", "termination" and "break", so one term selected different clauses in different prompts;
  - two prompts contradicted each other on whether a missing clause should be reported or inferred;
  - no prompt recorded its owner, its test set or the data it was approved for.
- **Actions:**
  1. Wrote a short glossary of six operational definitions, referenced by every prompt.
  2. Resolved the reporting conflict by a decision from the head of the practice group, who was named as owner, and stated it in every affected prompt.
  3. Recorded each prompt's owner, model version, test set, approved data class and date of last test.
  4. Fixed the model version for production use and ran the test set before any migration.
  5. Replaced claims such as "reliable" with dated statements of scope and of the cases not tested.
- **Result (illustrative):** after the migration, the team could say which prompts had changed behaviour and why, and the omissions were traced to a single missing definition. Reviews took longer at first because reviewers had to read the library as a set of specifications.
- **Side effects / caveats:** the library grew more formal and some lawyers found it slow to update. The team accepted the cost because a prompt that could not be audited was not acceptable for client work.
- **Lesson:** the team's improvement came from shared definitions, owners and honest scope, more than from any change to a single prompt's wording.

> **Watch out:** a prompt library that is reviewed only by its author is not a shared specification. Each reviewer must be able to test the entry against its stated criteria without needing the author's knowledge.

---

## Open Questions

- **How can prompt clarity be measured independently of outputs?**
  - Current practice judges clarity by its effects on outputs. Whether a reviewer can assess a prompt's clarity before running it, reliably and across tasks, is not established.
- **Do prompts transfer across model families, or must each be re-specified?**
  - Some principles appear to carry over, but the evidence on which wording transfers is limited and mixed.
- **Can specifications written in natural language be standardised?**
  - Shared vocabularies and templates help, but there is no widely accepted standard for the operational definitions that make a prompt testable.
- **How should uncertainty about a prompt be communicated to people who will not read it?**
  - Stakeholders need a simple, honest statement of scope. How much detail to give, without overstating confidence, is an unresolved practical question.
- **Will specification move into system design as models change?**
  - Some requirements may be encoded in tools, schemas or compiled programs, while others remain in wording. The balance is uncertain.

---

## Summary

- **Clarity judgement** decides, for a reader and purpose, how much to state, which requirements conflict, what wording can repair and how the result is kept clear over time.
- Brevity is not a goal in itself. Remove **padding** and supply **starved** requirements, and keep only sentences that a competent colleague would miss or a reviewer could test.
- Irrelevant material can reduce accuracy, so each added sentence must earn its place.
- Look for **contradictions** across paragraphs and **unstated trade-offs**; decide which error matters more and state the decision.
- Wording supplies instructions, not knowledge. Facts must be present in the request, long-tail facts are unreliable without supplied sources, and some operations are unreliable whatever the wording.
- Clarity is relative to a model version. Re-test prompts after any change, and treat version changes as changes to the prompt's environment.
- In a team, shared operational **definitions**, owned **libraries** and review of prompts **as specifications** keep meaning stable.
- Calibrate instruction to the requirement, and make claims about a prompt only with a date, a scope and an account of what was not tested.

---

## Self-Check

1. Define clarity judgement and explain why a short prompt is not necessarily a clear one.
2. Distinguish padding from starvation, and give one example of each.
3. Describe the three questions to ask of a candidate sentence in a prompt, and say what each outcome implies.
4. Why might irrelevant material in a prompt reduce the accuracy of the answer, and what does this imply about what to include?
5. A prompt asks for an exhaustive review and a reply under one hundred and fifty words. What kind of problem is this, and how would an expert resolve it?
6. Explain why a trade-off must be decided by the accountable owner rather than left to the model.
7. Using the four-quadrant figure, place these shortfalls: a company policy the model has never seen; long arithmetic on a large table; a fact that is in the attached document but not named in the request.
8. What did Berglund and colleagues find about facts learned in one direction, and what practical conclusion follows for a prompt that needs a fact?
9. Why does Mallen and colleagues' work argue against relying on recall for specific, less common facts?
10. What happened to clarity for a prompt when a model version changed, and why must a prompt be re-tested after such a change?
11. Describe what a prompt library entry should record, and explain why owners and review dates matter.
12. Why should a reviewer treat a prompt as a specification, and what questions does this review add to those of ordinary proofreading?
13. Rewrite the claim "this prompt is reliable" as an honest, scoped statement with a date, a model version and a test set.
14. A team member says that adding "very important" to each rule will make the model follow the rules. What would you ask before accepting the claim, and what is the more calibrated alternative?

### Answer Key

1. Clarity judgement is the practice of deciding, for a particular reader and purpose, how much to state, which requirements conflict, what wording can achieve, and how to keep a prompt clear over time and across people. A short prompt can be ambiguous, because brevity can leave out the requirements that a reader needs, so length is not the measure of clarity.
2. Padding is material that constrains nothing, such as "be thorough and accurate". Starvation is a missing requirement that a competent colleague would need, such as the house rule about which clauses must always be reported.
3. First, would a competent colleague miss this requirement if absent? If yes, keep it, stated in checkable terms. If not, does it constrain the output in a way a reviewer could test? If yes, check whether it adds unnecessary material; if it does, remove or move it, and if not, keep it as a short constraint. If it is neither needed nor testable, remove it as padding.
4. Irrelevant text can change the answer, as experiments with distractor sentences in arithmetic problems have shown. The implication is to include only material that bears on the task.
5. It is a contradiction between two requirements, which the model will resolve in a manner the writer did not choose. An expert would decide which governs, or ask the accountable owner, and state the decision in the prompt.
6. A trade-off, such as which error is more costly, is a business decision about the consequences of the output. The model cannot make it for its user, and if it is left unstated, the model's resolution may silently favour one error.
7. A company policy the model has never seen is absent from the prompt and material, but applying a supplied rule is within the model's capability, so it sits in the upper-left quadrant, where supplying the policy repairs it. Long arithmetic on a large table has the information present but is an unreliable operation, so it sits in the lower-right quadrant. A fact in the attached document but not named in the request is present and within capability, so it sits in the upper-right quadrant, where naming it is usually enough.
8. Models fine-tuned on "A is B" did not reliably answer the reverse question, and the reverse relation could be deduced when the statement appeared within the prompt. The conclusion is that a needed fact must be placed in the request, not assumed to be retrievable from training.
9. Their study found that language models struggled with less popular factual knowledge and that scale did not appreciably improve memorisation of such facts, while retrieving supplied passages helped. Recall for specific, less common facts is therefore unreliable, and the source should be supplied.
10. The prompt's clarity was tied to the earlier model's behaviour, and the new version produced differently structured answers. A prompt must be re-tested because provider updates can change behaviour without any change to the prompt text, and only a test run detects it.
11. The purpose, owner, required inputs, known limits, model versions tested, approved data class and date of last test. Owners make accountability clear, and review dates reveal prompts that outlive the processes they were written for.
12. A prompt used by others makes requirements that others depend on. A specification review tests whether each requirement is operational, whether requirements conflict, what happens on silence and which errors matter, which go beyond proofreading the wording for grammar and style.
13. For example: "On 60 recorded agreements, with model version X, tested on 1 March 2026, the prompt met the stated criteria in 56 cases. It has not been tested on scanned documents or on agreements in other languages." The date, version, test set and untested cases are all stated.
14. Ask whether the claim was tested: on which inputs, with what baseline, how many repetitions, and whether the rule-following improved on new inputs. The more calibrated alternative is to state each rule once, clearly and as required, state what happens when rules conflict, and test the output against the rules.

---

## Glossary

| Term | Meaning |
|---|---|
| Clarity judgement | Deciding how much to state, which requirements conflict, what wording can achieve and how to keep a prompt clear over time. |
| Contradiction | Two requirements in a prompt that cannot both be met on some input. |
| Long-tail fact | A specific, less common fact that a model is unreliable at recalling. |
| Operational definition | A definition stated as the test that decides whether a case falls within a term. |
| Padding | Material in a prompt that constrains nothing and adds length. |
| Prompt library | A stored collection of prompts with their owners, inputs, limits, test records and dates. |
| Reversal relation | A fact learned in one direction, such as "A is B", that the model does not reliably apply in the reverse direction. |
| Starvation | Omission of a requirement that a competent reader would need. |
| Trade-off | A choice between two goods or two kinds of error, which the prompt must decide. |
| Model snapshot | A dated version of a model whose behaviour may differ from other versions. |
| Pinning | Fixing a model version for production use so that updates do not change behaviour silently. |
| Specification review | Review of a prompt as a statement of requirements, testing its operational meaning and conflicts. |
