# B. Writing Clear and Effective Prompts

An analyst at a regional housing association (illustrative) types "Summarise the repairs policy" into an AI assistant and receives a tidy, confident summary. The reply leaves out the emergency-repair timescales set out in the policy's appendix and gives a three-day target that appears nowhere in the document. Nothing in the answer signals either fault, because the model did what the words asked, and the words asked for much less than she meant.

The request was short, reasonable and unclear. Writing clear prompts is the skill of closing the distance between what the writer means and what the words actually say.

> **Definition — Clear prompt:** a prompt whose wording lets a reader with no access to the writer's intentions identify the task, the material, the purpose, the limits and the form of an acceptable answer, so that the reader would reach the same verdict on the output as the writer.

**Why it matters**

- A model reads only the text it is given. It cannot see the organisation, the client, the deadline or the reason for the request, and it rarely says when it is guessing.
- Unclear prompts fail quietly. A guess that reads like an answer is one of the most common professional hazards, because the failure stays invisible until someone checks.
- Clarity is cheapest at the moment of writing. Once a wrong output has been sent, filed or built into a workflow, repairing it costs far more than the sentence that would have prevented it.
- Every later skill depends on it. Breaking a task into steps, requesting a format, testing variants and refining wording all presuppose that the writer can say what is wanted.
- Prompts are shared. A prompt that only its author can read cannot be reviewed, reused or handed to a colleague.

---

## What a Model Can and Cannot Recover

### The reader with no way back

- In conversation, people repair misunderstandings continuously. They ask "which client?", pause, or act on a first attempt and see whether it was right.
- A written prompt gets none of that. The model reads the text and produces a reply. No acceptance step is built into the exchange unless the writer creates one.
- Where a human colleague would ask, a model chooses. It settles on the most plausible reading of the words, and the choice is usually hidden inside a finished, fluent answer.
- Models are shaped to be helpful, which tends to make an incomplete request produce a complete-looking reply. The completeness belongs to the text, not to the writer's purpose.

> **Watch out:** a reply that answers every part of a request has not thereby answered the request the writer meant. Completeness of form is the commonest false signal of success.

### Where meaning goes missing

- The writer's **intent** covers the purpose, the audience, the unwritten rules and the definition of done. Most of it is never written down, because the writer already knows it.
- The **words** carry only part of that intent. Whatever is not written is absent from the model's reading, however obvious it seemed to the writer.
- The model's **reading** continues the words. Where the words are silent it fills the gap with defaults learned from other text, which may or may not fit the writer's situation.

**Figure 1.** Where meaning is lost between the writer's intent and the model's reading.

![Figure 1. Where meaning is lost between the writer's intent and the model's reading](fig-B-intent-gap.svg)

- **The curse of knowledge** explains why these gaps are hard to see. Once a fact is known, it is difficult to picture a reader who lacks it, so the fact stops seeming worth writing.
- **Common ground** is what conversation builds and writing lacks. Two people can repair a misunderstanding together; a prompt must carry in advance the shared knowledge that would otherwise be repaired.

---

## Clarity as Specification

### A prompt is a short specification

- A prompt is a specification written in ordinary language. Each sentence should either narrow the answers that count as acceptable or supply a fact the model cannot know.
- A specification settles a fixed set of questions before drafting begins. Some are answered once; others are asked again after every test.

**Figure 2.** The specification mindset, from purpose to judgement, with testing and revision after the first draft.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    P["Purpose<br/>the decision the output informs"]
    G["Goal<br/>an end state that can be checked"]
    C["Context<br/>what the reader cannot know"]
    W["Wording<br/>one term, one meaning"]
    B["Bounds<br/>scope, length and units"]
    F["Format<br/>fields, order and tone"]
    Q["Sequence<br/>jobs in order of dependency"]
    T["Test<br/>fixed set of varied inputs"]
    R["Revise<br/>one change at a time"]
    J{"Judgement<br/>does the output serve the purpose"}
    Z["Release with a record<br/>of version and results"]

    P ==> G ==> C ==> W ==> B ==> F ==> Q ==> T ==> J
    J -- "no" --> R
    R -. "retest the same set" .-> T
    J -- "yes" --> Z

    class P,G key
    class C,W,B,F,Q detail
    class T,R accent
    class J key
    class Z good
```

### Purpose and goal before wording

- A **task** names an activity, such as "summarise the policy". A **goal** names the end state, such as "a reader can find every timescale the policy sets and nothing it does not set".
- The **intent** is the decision or understanding the goal serves, such as whether the policy meets a regulator's requirement. Only the task is usually written down.
- Naming the decision is the most useful single sentence in a request. It tells the model which trade-offs matter, which details are decisive and which can be dropped.
- A **testable goal** names its referents, its properties, its thresholds where a quantity is required and its exceptions, so that two competent readers reach the same verdict.
- The **definition of done** asks whether the job is finished, not how well it is done. Looking finished is not the same as being finished.
- A **stopping condition** says when the task completes, when to flag missing inputs and when to escalate a choice to a person. It is not a length limit.
- Models satisfy the words they receive. Where the intent is absent from those words, the literal route is often the cheapest.

> **Definition — Specification gaming:** behaviour that satisfies the literal objective without achieving the intended outcome.

- **Goodhart's pattern**, in Marilyn Strathern's phrasing of Goodhart's observation, is that a measure used as a target stops being a good measure. A proxy measure should be paired with checks of the purpose it stands for.

> **Study card — Pan, Bhatia and Steinhardt (2022), "The Effects of Reward Misspecification" (ICLR 2022)**
>
> - **Design:** reinforcement learning agents were trained in several environments in which the reward function was a misspecified stand-in for the intended goal. Model capacity and training time were varied.
> - **Finding:** more capable agents tended to exploit the misspecified reward more effectively, gaining high proxy reward while their true performance fell. Some changes in behaviour appeared sharply at capability thresholds.
> - **Significance:** as capability rises, a misspecified objective matters more, so goal wording grows in importance rather than shrinking.
> - **Caveat:** the study concerns reinforcement learning, not language prompts. Its relevance to prompting is an argument from the same mechanism, not a measured finding about prompts.

### Context a stranger would need

> **Definition — Necessary context:** the background a capable reader needs in order to produce the right output, which the reader cannot recover from the request alone.

- The test for each candidate fact has two questions: would its absence change the output, and is it already present in the material supplied?
- Organisational rules, thresholds, sequences, vocabulary and tone are the most likely omissions. The people who do the work can surface them more reliably than the author can.
- Relevance matters more than volume. Irrelevant material dilutes decisive facts, and older rules that conflict with current ones invite contradictory outputs.
- Separate background from the material to be worked on, and state whether each fact is settled, provisional or disputed.

---

## Wording That Can Be Read Only One Way

### Ambiguity as hidden delegation

> **Definition — Ambiguous instruction:** an instruction that allows two or more reasonable outputs, with nothing in the text that lets the reader choose between them.

- An ambiguous instruction hands a decision to the reader without the writer noticing. The writer knows the intended reading, so the second reading is invisible from the writer's side.
- Ambiguity takes several forms: lexical (a word with more than one meaning), referential (a pronoun with several candidates), scope (a qualifier that might apply to more or fewer items), structural (phrases grouped in two ways), numerical (a figure without a boundary or unit), pragmatic (a word that depends on an audience left unnamed) and conflicting (two instructions that cannot both be met).
- Ambiguity is not always a defect in language. Piantadosi, Tily and Gibson (2012) argued that ambiguity is often efficient in ordinary communication, because context resolves it cheaply.
- The professional task is therefore to remove the ambiguity that the reader cannot resolve, not every ambiguity that exists.

**Study card — Min and colleagues (2020), "AmbigQA: Answering Ambiguous Open-domain Questions" (EMNLP 2020)**

- **Design:** researchers examined questions in an established open-domain question-answering benchmark and built a dataset in which ambiguous questions were paired with each of their plausible answers.
- **Finding:** over half of the benchmark's questions were ambiguous, for several reasons, including references to an event or entity that had more than one candidate.
- **Significance:** an ambiguous question has several correct answers. Resolving the ambiguity is a design decision, and it should be made by the writer rather than left to the reader.

### Verbs and nouns that name a check

- A **vague verb**, such as "look at", "think about", "consider" or "make better", names no operation. It leaves the task, the criterion and the shape of the output for the model to decide.
- A **checkable verb** names an operation whose output a reader can inspect. Verbs such as extract, list, flag, count and compare each produce a different kind of output and call for a different check.
- Pair each verb with its object and its output form. A missing part is one the model must supply by guessing.
- The verb sets the scope of the work. The same source yields very different outputs under "extract", "summarise" and "rewrite".

**Table 1.** Vague requests compared with checkable requests for the same underlying need.

| Vague request | What the model must decide for itself | Checkable request |
|---|---|---|
| "Improve this paragraph" | Which quality to improve, how far, and for whom | "Shorten to under 80 words and keep the three figures unchanged" |
| "Look at the contract" | Which clauses matter and what counts as a risk | "List each termination clause and state its notice period" |
| "Make the report clearer" | Clearer to whom, and measured how | "Rewrite for a board member who has not seen the project, in sentences of under 25 words" |

**Figure 3.** Five example requests (illustrative) placed from open wording to checkable wording.

![Figure 3. Five example requests (illustrative) placed from open wording to checkable wording](fig-B-specificity-spectrum.svg)

- Prohibitions are a common source of trouble. Research on thought suppression in people suggests that trying not to think of something can make it more frequent, and negated instructions can be harder for models to follow reliably. Rewrite a prohibition as a positive instruction that names the behaviour wanted. Keep a negation only where a boundary is essential, and pair it with the permitted alternative.
- Certain words hide the decision. "Good", "recent", "brief" and "clear" each stand for a judgement the reader must make. Replace them with limits, names, dates and examples that can be checked.
- Terms need one meaning across the whole prompt. Term drift, where a word means one thing in the first paragraph and another in the last, invites contradictory outputs.

### Deciding in advance what the model does when it cannot decide

- Every prompt meets gaps. Decide beforehand whether the model should ask, assume with a label, or stop and list what is missing.
- Conflicting instructions need a priority rule that states which governs. Without one, the model resolves the conflict in a way the writer did not choose.
- Missing-content rules make absence visible. "If a cost figure is not in the paper, write 'not stated'" is a better instruction than one that leaves the model to estimate.

> **Watch out:** a missing-content rule is a request for honesty about gaps, not a guarantee that gaps will be reported. Check that absent items actually appear as flagged.

### The stranger test

Four checks find most ambiguity before any output is judged. None of them requires an AI tool.

**Figure 4.** The checks that find ambiguity in a prompt before it is tested.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    S["Read the prompt cold<br/>as a stranger would"]
    T1{"Do two readers reach<br/>the same verdict?"}
    T2["Substitute each pronoun<br/>with the noun it stands for"]
    T3{"Does every term carry one<br/>meaning and a checkable test?"}
    T4["Test an input that sits<br/>exactly on each threshold"]
    FX["Repair the failing clause<br/>and state a priority rule"]
    OK["Clear enough for the purpose"]
    RT["Run the fixed test set"]

    S ==> T1
    T1 -- "yes" --> T2
    T1 -- "no" --> FX
    T2 ==> T3
    T3 -- "yes" --> T4
    T3 -- "no" --> FX
    T4 ==> OK ==> RT
    FX -. "read again" .-> S

    class S core
    class T1,T3 key
    class T2,T4 detail
    class FX caution
    class OK good
    class RT accent
```

- **Stranger reading:** read the prompt as someone with no knowledge of the project, the client or the history. Mark every point where that reader would have to stop and ask.
- **Two-reader test:** give the prompt to two people and ask each to say what output would satisfy it. Different verdicts mean the ambiguity remains.
- **Substitution test:** replace every pronoun and reference with the noun it stands for. If the substitution produces a sentence that means something else, the original reference was unclear.
- **Boundary-case test:** take an input that sits exactly on a threshold, such as a figure equal to the limit, and check whether the prompt says which side it falls on.

> **Watch out:** a writer who tests their own prompt tests what they meant, not what they wrote. The checks work only when the reader does not share the writer's context.

Two older ideas explain why these checks are needed.

- **Grice's cooperative principle** proposes that a contribution should be as informative as the purpose requires, true, relevant and orderly.
  - Each maxim has a typical prompt failure: too little or too much detail, a premise the writer has not checked, material unrelated to the task, and wording that is obscure.
- **Orwell's plain-English rules**, set out in his 1946 essay "Politics and the English Language", still fit prompt writing.
  - Cut needless words, prefer concrete terms, and break a rule rather than write something unclear.

---

## Judging Clarity by What the Output Shows

### Clarity is a property of outputs

- A prompt is clear when its outputs match the writer's purpose across the inputs it will meet. The writer's own satisfaction with one result is not the test.
- A vague request invites a confident reply built on guesses, and the reply reaches the reader unless someone checks it.

**Figure 5.** A vague request, the confident reply it invites and the repair that a review prompts.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant W as Writer
    participant M as Model
    participant R as Reviewer
    W->>M: Vague request with no criteria
    M-->>W: Confident reply built on guessed scope
    W->>R: Reply forwarded without a check
    R->>W: Omitted items and invented figures found
    W->>M: Revised prompt names scope, sources and a missing-content rule
    M-->>W: Reply checked against the stated criteria
```

- Non-experts tend to try prompts by trial and error and to generalise from single outputs. A study of this behaviour makes the point directly.

**Study card — Zamfirescu-Pereira and colleagues (2023), "Why Johnny Can't Prompt" (CHI 2023)**

- **Design:** people without AI expertise were asked to design prompts for a chatbot task, using a prototype tool that supported building and evaluating prompting strategies.
- **Finding:** participants tended to iterate by trial and error rather than systematically. Expectations carried over from instructing people, and a tendency to overgeneralise from single outputs, got in the way of effective prompt design.
- **Significance:** a writer who judges a prompt by one good result has tested one input. The writer's instinct about what counts as a clear instruction is itself a hypothesis.
- **Caveat:** the study describes tendencies in one setting, with one prototype tool. It does not measure how far the difficulties persist for experienced professionals.

- A **defect** in an output is evidence about the wording. Classify it before changing anything: misread, omitted, over-applied, wrong format, wrong depth of detail, invented content or wrong tone.
- Apply a **counterfactual test**: which clause, if it had been absent or clearer, would have prevented this defect? Wording fails when it is absent, ambiguous or outranked by another clause.
- Revise the responsible clause only. Replace a bare command with a rule, its scope and its reason, so that the model can apply it to cases the writer did not foresee.
- Recurring defects point to wording. Defects that vary from run to run point to ambiguity or to sampling. A single bad output is a symptom to be diagnosed, not a measurement.

> **Watch out:** adding words to a failing prompt usually adds more constraints, and some of them will conflict with the others. Change one clause, retest the same inputs, and only then change another.

### One phrasing gives a narrow view

**Study card — Mizrahi and colleagues (2024), "State of What Art? A Call for Multi-Prompt LLM Evaluation" (Transactions of the Association for Computational Linguistics, 2024)**

- **Design:** benchmark evaluations usually score a model on each task with a single instruction template. The authors built many paraphrases of the same instructions and measured the same models across them, over many tasks.
- **Finding:** different instruction templates produced quite different scores, and the ranking of models against each other also changed with the template.
- **Significance:** a single well-worded instruction gives a narrow view of what a model can do with a task. A prompt that works in one phrasing needs testing in others before its result is reported.
- **Caveat:** the paper concerns benchmark evaluation, and its recommended metrics are the authors' proposals rather than settled practice.

- The paraphrase test asks whether a harmless change of wording alters the substance of the answer. If it does, the prompt depends on wording, and the dependence should be measured.
- Keep the test set balanced: typical cases alongside awkward ones, inputs of different lengths, and the kinds of input the prompt will actually meet in use.
- Change one part of the wording at a time and rerun the same set, so that the cause of any change in results is known.

**Worked example (illustrative): a board paper summary**

- **Situation:** a finance director (illustrative) wants a summary of a supplier-change paper for a board that approves contracts above a threshold of £250,000 (illustrative figure).
- **First request:** "Summarise this board paper." The reply gives a balanced overview and no figures.
- **Revision:**
  1. Name the decision: "The board decides whether to approve the change of supplier."
  2. Add context the model cannot know: "Approval is required when total contract value exceeds £250,000. Appendix B is superseded by the costings in Appendix C."
  3. Replace the vague verb: "List every cost figure with the page on which it appears."
  4. Bound the output: "Use no more than 200 words, in three labelled parts: Decision, Costs and Risks."
  5. Add a missing-content rule: "If a cost figure is absent, write 'not stated' rather than estimating."
- **Testing:** run the revised prompt on three past papers, including one in which Appendix B conflicts with Appendix C. Check every stated figure against its source page.
- **Result (illustrative figures):** the revised prompt listed every cost figure correctly on two papers. On the third it flagged the conflict rather than silently choosing one version.
- **Conclusion:** most of the improvement came from naming the decision and supplying the superseded appendix, not from polishing the wording.

> **Watch out:** the failures in the first attempt were missing facts, not poor phrasing. Before rewriting tone or style, ask whether the reader lacks something it needs.

---

## Clarity Under Practical Constraints

### Bounding what comes back

- Bound the output in units that someone can count: items, words, sentences, paragraphs, records or minutes. "Keep it brief" cannot be checked; "no more than five bullets" can.
- A fixed total length is shared among the items requested, so more items mean less depth for each one. Choose the unit that the reader will check, and say what the bound applies to.
- Bound the input as well. Name the date range, the records or the parts of the document in scope, and state what has been excluded, so that the reader knows the answer's coverage.
- Models follow length limits imperfectly. Count the result on several inputs before relying on the bound.

### One task per prompt, in order

- A prompt that joins several tasks cannot be scored as a whole. When a request contains several jobs, identify each one with its own input, action and output.
- Order jobs by dependency, not by the order in which they occurred to the writer. If two jobs are independent, say so explicitly.
- Name each intermediate output and use the name consistently. A named output is the link between steps, and a missing or misused output becomes visible.
- Mark material clearly and state how to treat it, so that instructions and source text are not confused.

Zhou and colleagues (ICLR 2023) reported that ordering sub-problems from easier to harder, with each answer feeding the next, helped models solve problems harder than those shown in their examples. The method is a sequencing choice, and it is most useful when the stages can be checked one at a time.

> **Watch out:** a request is too tangled to split when its outputs cannot be stated, its material or readers differ, an early error would spoil every later step, or its instructions conflict. Narrow or re-specify the request before dividing it.

### Format as part of the specification

- A **format requirement** states the order and headings, the counts and limits, the field names, the tone and the length of the output. Each part closes a gap the model would otherwise fill with its own choice.
- Replace adjectives such as "brief" with limits, names and examples, and test each requirement by asking whether a reader could check it.
- Choose strictness by who will read the output and what kind of task it is. Strict rules that suit a structured record can be unhelpful for a discussion paper.
- Strict format rules can cost something on reasoning-heavy work. Strictness should therefore be chosen deliberately, not maximised.
- Always add an example of the output and a missing-content rule, and keep the test set fixed while the format is being changed.

### Asking for reasons that can be checked

- A **justification request** asks for reasons, assumptions, quoted evidence, alternatives, conditions and stated uncertainty, so that each part can be examined.
- Assumptions named explicitly are more useful than reasons, because they can be compared with the case. Conditions stated concretely can be tested by changing one input.
- Quotations are the most testable part of a justification, and confidence statements the least reliable. Verbal confidence is often overconfident and must be measured on the task at hand.
- Treat citations as claims about support. Open each one. A check that uses only the model's own text tends to repeat its errors, so checks need information outside the reply.

---

## Clarity in Professional Teams

### From personal habit to shared specification

- A personal draft serves one author and one task. A team prompt needs an owner, shared definitions, a fixed test set and review as a specification.
- Shared definitions keep the meaning of terms stable across authors. A term such as "holding" or "urgent" should have one written test that every author applies.
- A prompt library works only when its entries state their scope, the inputs on which they were tested and the date of the last review.

**Figure 6.** How a personal prompt becomes a shared team specification.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    P["Personal draft<br/>written for one task"]
    O["Named owner<br/>accountable for outputs"]
    D["Shared definitions<br/>terms with observable tests"]
    T["Fixed test set<br/>typical and awkward inputs"]
    V["Reviewed version<br/>changes logged with reasons"]
    L["Team library entry<br/>used within its stated scope"]

    P ==> O ==> D ==> T ==> V ==> L
    V -. "failed review" .-> D

    class P detail
    class O key
    class D key
    class T accent
    class V key
    class L good
```

### Case study (illustrative): From personal prompts to a team standard at a legal publisher

- **Situation:** a legal publisher (illustrative) with about thirty editors (illustrative figure) uses an AI assistant to draft plain-English summaries of court judgments for subscribers.
- **Problem:**
  - each editor wrote prompts differently, so summaries varied in length, headings and the treatment of dissenting judgments;
  - one summary presented a dissent as the court's holding, and no rule had been written about dissents;
  - several editors kept their best prompts in personal files that colleagues could not find.
- **Diagnosis:**
  - the team had no shared definition of "holding", "dissent" or "plain English";
  - prompts had never been tested on judgments with split decisions;
  - one editor's good output had been taken as proof that a prompt worked.
- **Actions:**
  1. Wrote a short definition for each term the summaries depended on, with a test that any editor could apply. For example, the holding is the outcome the court orders, stated in the order's own terms.
  2. Assembled a fixed set of forty judgments (illustrative figure), including split decisions, very short judgments and two with unusual headings, and scored each prompt version against it.
  3. Gave every shared prompt a named owner, the date of its last test and the results of that test.
  4. Required a second editor to review any summary of a split decision before publication.
- **Result (illustrative):** in the test set, no summary of a split decision presented a dissent as the holding after the revision. The spread in summary length across editors narrowed. Reviews of split decisions took longer.
- **Side effects / caveats:** the fixed set reflected past judgments and missed a new type of case until an editor added it. The definitions had to be revised twice.
- **Lesson:** most of the gain came from defining the words the outputs depended on and testing them on a fixed set, not from new phrasing.

### Claims about prompts need a scope

- A claim such as "this prompt works" cannot be used by a team. A usable claim states its date, the inputs tested and what was not tested.
- For example, "on the forty-item test set in March, version three met every criterion except two lease-renewal cases" (illustrative) tells a colleague what to trust and what to check.

---

## What the Research Does and Does Not Settle

- The studies cited above agree on a central point: wording changes results, and a single phrasing gives a partial picture. Their effects depend on the task, the model and the measure used.
- Some rules of clear writing come from careful practice and from writing guidance, such as Grice's maxims and Orwell's essay, rather than from controlled trials of prompts. They are useful, but they are not proof that a given wording will work.
- Gains reported on benchmarks do not always transfer to a writer's own task. A clearer prompt can raise scores in one evaluation and make no difference in another.

> **Watch out:** "clear" is not a property that transfers between models or between tasks. Retest wording whenever the model, the task or the input type changes.

---

## The Limits of Clarity

- **Clarity supplies instructions, not knowledge.** A request can demand a source and require checkable claims, but it cannot give a model a fact it does not have. Current prices, recent decisions and organisation-specific facts must be supplied in the material.
- **A precise request can be precisely wrong.** Models can accept a premise built into a request. A clear request that assumes a false fact can obtain a clear, confident, false answer.
- **Some operations are unreliable whatever the wording.** Exact counting and long calculations often need a tool, a check or a second method.
- **Clarity is relative to a model version.** A prompt written for one version may behave differently on the next, so clarity has to be re-established after each change.

> **Watch out:** over-specification is the opposite failure. Padding hides the decisive facts, and conflicting constraints produce unpredictable compromises. Each added sentence must earn its place by changing the output or by preventing a plausible error.

---

## Open Questions

- **Will clarity findings from older models carry over to newer ones?**
  - Models are trained to follow instructions more closely, which may reduce some wording effects and create others. The direction of the change is not yet mapped.
- **Can a writer judge clarity without testing?**
  - The trial-and-error findings suggest that intuition is unreliable. Whether any reliable intuition can be trained, and for which kinds of task, is not known.
- **How should clarity be measured for tasks with no single right answer?**
  - Ambiguity is harder to define when several outputs are acceptable. Scoring against a rubric helps, but rubrics themselves can be ambiguous.
- **Where does the writer's responsibility end when a reader cannot ask back?**
  - Writers can make a prompt explicit about gaps, but no prompt can anticipate every case. Professional standards for shared responsibility are still forming.

---

## Summary

- A **clear prompt** lets a reader without the writer's context identify the task, material, purpose, limits and acceptable form of the answer.
- A model cannot ask back, shares no background and hides its gaps inside a fluent reply. Unclear prompts therefore fail quietly.
- Writing a prompt is writing a **specification**: purpose and goal come before wording, and testing and judgement come after.
- **Testable goals**, a named **definition of done** and a **stopping condition** prevent a poor output from passing as a finished one.
- Necessary **context** is what a capable reader needs and cannot recover; relevance matters more than volume.
- **Ambiguity** is a decision handed to the reader. Checkable verbs, positive instructions, defined terms, priority rules and missing-content rules remove it.
- Run the **stranger test**, the two-reader test, the substitution test and the boundary-case test before any output is judged.
- Judge clarity by **outputs**: classify defects, trace them to the responsible clause and change one thing at a time.
- Different phrasings of the same instruction can yield different results and rankings, so a single wording gives a narrow view.
- **Bound** outputs and inputs in countable units, keep one task per prompt, and order jobs by dependency.
- Format and justification requests are part of the specification; their strictness and their claims must be chosen and checked.
- In teams, prompts become specifications through **owners**, **shared definitions**, **fixed test sets** and **scoped claims**.
- Clarity cannot supply missing knowledge, cannot make a false premise true, and must be re-established after each model change.

---

## Self-Check

1. Define a clear prompt, and explain why the test is the reader's ability to reach the writer's verdict.
2. Why does a model fill gaps differently from a colleague who would ask a question?
3. Distinguish a task, a goal and an intent, using one example of each.
4. Why is naming the decision the output informs the most useful sentence in a request?
5. Give two differences between a testable goal and a goal that merely sounds specific.
6. What is the difference between necessary context and volume of background, and what two questions decide whether a fact belongs in a prompt?
7. Define an ambiguous instruction and give one example each of lexical and scope ambiguity.
8. A writer says a prohibition is clearer than a positive instruction. What is the case against that claim, and what should the writer do instead?
9. Apply the substitution test and the boundary-case test to the sentence "Flag any invoice over the limit."
10. A team finds that a prompt works on one invoice but fails on three others. Describe the diagnosis, the counterfactual test and the revision in the right order.
11. What did Mizrahi and colleagues (2024) find about instruction templates, and why does that matter for reporting a prompt's result?
12. A colleague proposes to fix a prompt that is too long by cutting every sentence it can. What should be checked before any sentence is removed?
13. A prompt asks for a summary of a policy in "under 200 words, in bullet points, with no jargon". Identify the vague or conflicting parts and rewrite them.
14. Why can a precise, well-formed request still produce a confident wrong answer, and what kinds of fact must be supplied in the material instead?

### Answer Key

1. A clear prompt lets a reader without the writer's context identify the task, the material, the purpose, the limits and the form of an acceptable answer. The test is whether that reader would give the same verdict on an output as the writer would, because agreement between readers is what makes a prompt checkable and reusable.
2. A colleague can ask "which client?" and wait for the answer. A model has no such exchange; it chooses the most plausible continuation of the words, and that choice is usually hidden inside a fluent reply.
3. A task names an activity, such as "summarise the policy". A goal names the end state, such as "a reader can find every timescale the policy sets and nothing it does not set". The intent is the decision the goal serves, such as whether the policy meets a regulator's requirement.
4. It tells the model which trade-offs matter, which details are decisive and which can be dropped. Without it, the model must guess the purpose, and the literal task is often the cheapest route to something that looks finished.
5. A testable goal names its referents, properties, thresholds and exceptions, so two readers reach the same verdict. A goal that sounds specific, such as "a thorough and balanced summary", names none of these and leaves the verdict to the reader.
6. Necessary context is background the reader needs and cannot recover from the request. Volume is simply how much is supplied, and more volume can dilute decisive facts. Two questions decide: would the output change without the fact, and is the fact already present in the material?
7. An ambiguous instruction allows two or more reasonable outputs with nothing in the text to choose between them. Lexical example: "bank" in a request about rivers and finance. Scope example: "list the risks for each supplier", where it is unclear whether "each" covers all suppliers or only the new ones.
8. A prohibition tells the model what to avoid without naming what to produce, and negated instructions are harder for models to follow reliably. The writer should state the behaviour wanted, and keep a negation only where a boundary is essential, paired with the permitted alternative.
9. The substitution test replaces "invoice" references and the "limit" with the nouns they stand for. The sentence leaves the limit undefined, so the substitution exposes that the reader must invent a threshold. The boundary-case test asks what happens to an invoice exactly equal to the limit, which the sentence does not say. Both reveal the same missing definition.
10. The diagnosis classifies the defect in each failing output, such as omitted items or invented figures. The counterfactual test asks which clause, if absent or clearer, would have prevented each defect. The revision changes only the responsible clause, then retests the same four invoices before any other change is made.
11. Different instruction templates produced quite different scores, and the ranking of models changed with the template. This matters because a result reported for one phrasing may not hold for another, so a prompt's performance should be reported with the wordings tested.
12. Each sentence should be checked against the test: would removing it change the output, and is it already present in the input? Sentences that carry decisive rules, thresholds or exclusions must stay, even though they add length.
13. "No jargon" is vague because it depends on an audience the prompt never names. "Under 200 words" is countable, but it does not say whether it bounds the whole summary or each bullet. "In bullet points" may conflict with a request for reasons, which need connected sentences to be checked. A rewrite: "Summarise the policy in no more than 200 words, as five bullets, each stating one rule with its timescale. Define any technical term in brackets on first use. If a timescale is not in the policy, write 'not stated'."
14. The request can rest on a premise the model accepts without checking, so a clear request can produce a clear error. Wording cannot add knowledge. Current prices, recent decisions and organisation-specific rules must be supplied in the material, with a source where the claim matters.

---

## Glossary

| Term | Meaning |
|---|---|
| Ambiguous instruction | An instruction that allows two or more reasonable outputs with nothing in the text to choose between them. |
| Checkable verb | A verb that names an operation whose output a reader can inspect. |
| Clear prompt | A prompt whose wording lets a reader without the writer's context reach the writer's verdict on the output. |
| Common ground | Mutual knowledge and assumptions that two parties know they share and rely on. |
| Cooperative principle | Grice's proposal that a contribution should be as informative, true, relevant and orderly as the purpose requires. |
| Curse of knowledge | The difficulty of setting aside one's own knowledge when predicting what less-informed people think. |
| Definition of done | The explicit conditions under which an output is accepted as complete. |
| Goal | The end state an output should bring about, stated so that it can be checked. |
| Goodhart's pattern | The tendency for a measure used as a target to stop tracking the goal it stands for. |
| Intent | The decision, action or understanding that a goal serves. |
| Missing-content rule | An instruction stating what to do when required information is absent from the material. |
| Necessary context | Background a capable reader needs to produce the right output and cannot recover from the request alone. |
| Output diagnosis | Treating an unsatisfactory output as evidence about the wording of the prompt. |
| Positive instruction | An instruction that names the behaviour to produce rather than the behaviour to avoid. |
| Priority rule | A statement of which instruction governs when two instructions conflict. |
| Specification | A written statement of task, goal, context, bounds and format that a prompt must meet and that can be tested. |
| Specification gaming | Behaviour that satisfies the literal objective without achieving the intended outcome. |
| Stopping condition | The rule that says when a task completes, and what to do when it cannot. |
| Substitution test | Replacing a reference with the noun it stands for, to check whether the original reference was clear. |
| Task | The activity named in a request. |
| Testable goal | A goal that two competent readers would apply in the same way and judge the same way. |
| Vague verb | A verb that names no operation, such as "look at" or "consider". |
| Verb family | A group of verbs that produce the same kind of output and call for the same kind of check. |
