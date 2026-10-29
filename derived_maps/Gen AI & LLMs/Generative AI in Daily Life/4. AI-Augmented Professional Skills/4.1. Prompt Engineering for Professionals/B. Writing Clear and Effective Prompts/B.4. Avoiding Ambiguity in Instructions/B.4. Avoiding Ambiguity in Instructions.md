# B.4. Avoiding Ambiguity in Instructions

An illustrative operations manager asks an AI model to "list the invoices from last quarter that are overdue, and flag any over the limit before Friday". The reply is tidy and confident. It measures "overdue" from the invoice date rather than the due date, applies a credit limit that finance retired last year, and reads "before Friday" as the coming Friday rather than the deadline agreed in a meeting. Each reading was reasonable. None was the one the manager meant, and the instruction gave no way to choose.

> **Definition — Ambiguity in an instruction:** a property of an instruction when a careful reader could reasonably produce two or more different outputs from it, and nothing in the text lets that reader choose between them.

**Why it matters**

- An ambiguous instruction produces a plausible wrong answer rather than an obvious failure, so the error is easy to miss.
- In many single-request uses, a model resolves an ambiguity by choosing one reading and proceeding. It does not usually stop to ask which reading was intended.
- Ambiguity compounds in a workflow. Each unclear step passes its guess to the next, and the final output may be consistent with the guesses but wrong for the purpose.
- The writer cannot easily see ambiguity, because the writer already knows which reading is meant. The reader has only the words.

---

## Why Instructions Carry Less Meaning Than They Seem

### Meaning is completed by the reader

- Ordinary language is underspecified. Almost no instruction states everything needed to act on it.
- Human readers complete the gaps using shared knowledge, the situation and the ability to ask. A colleague who reads "send the list to the team" will usually know which team, and will ask if they do not.
- A model completes the same gaps from the words of the prompt and from its general training. It has no shared history with the writer, so its completion may differ from the writer's intention.
- Each choice of reading is a decision the writer did not make. Ambiguity is therefore a hidden delegation of decisions to the reader.

> **Key point:** an instruction is unambiguous only relative to a particular reader. The professional question is whether this reader, with only this text, could act in one way only.

**Figure 1.** One instruction branches into three defensible readings, each producing a different output.

![Figure 1. One instruction branches into three defensible readings, each producing a different output](fig-B4-readings-branch.svg)

---

## Kinds of Ambiguity

Ambiguity takes several recognisable forms. Each has its own signature and its own remedy, so naming the kind helps in finding and fixing it.

**Table 1.** The main kinds of ambiguity in instructions, an example of each and the typical effect on the output.

| Kind | Example | Typical effect |
|---|---|---|
| Lexical | "Approve the draft" (sign off, or check for errors?) | The model performs the wrong action on the right object |
| Referential | "Move the report and the draft to the archive, then rename it" | The wrong item is renamed |
| Scope | "Each manager must approve the change" (all managers, or one each?) | Too few or too many approvals in the workflow |
| Structural | "Summarise the contracts and the complaints from the North region" (does the region apply to both?) | Part of the material is included or excluded |
| Numerical | "Flag invoices over 30 days" (is exactly 30 days flagged, and from which date?) | Boundary cases fall on the wrong side |
| Pragmatic | "Keep it brief" (brief for whom, and how brief?) | Length and depth miss the audience's need |
| Conflicting | "Keep it under 100 words" and "include every risk and its mitigation" | The model resolves the clash silently, in an unpredictable direction |

**Figure 2.** The kinds of ambiguity an instruction can contain, and the fix each one usually needs.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    I["An instruction"]
    Q1{"Could a careful reader produce<br/>two or more different outputs?"}
    OK["Clear enough:<br/>keep the wording"]
    K{"Which kind of<br/>ambiguity is it?"}
    LX["Lexical<br/>a word with several meanings"]
    RF["Referential<br/>a reference with several candidates"]
    SC["Scope<br/>a qualifier with unclear reach"]
    ST["Structural<br/>phrases grouped two ways"]
    NU["Numerical<br/>an unclear boundary or unit"]
    PR["Pragmatic<br/>a word that depends on the audience"]
    CF["Conflicting<br/>two rules that clash"]
    FX["Define, fix, state<br/>or set a priority"]

    I ==> Q1
    Q1 -- "no" --> OK
    Q1 -- "yes" --> K
    K --> LX
    K --> RF
    K --> SC
    K --> ST
    K --> NU
    K --> PR
    K --> CF
    LX --> FX
    RF --> FX
    SC --> FX
    ST --> FX
    NU --> FX
    PR --> FX
    CF --> FX

    class I core
    class Q1,K key
    class OK,FX good
    class LX,RF,SC,ST,NU,PR detail
    class CF caution
```

### Lexical ambiguity

> **Definition — Lexical ambiguity:** a word that has more than one meaning in the context, so that the reader cannot tell which is intended.

- Common examples in professional work include "draft" (a noun for a version, or a verb for writing), "issue" (a problem, or to publish), "critical" (urgent, serious or essential), and "approve" (sign off, or check).
- Lexical ambiguity is often invisible to the writer, because the writer uses one meaning without noticing the others.
- The remedy is to define the word in the instruction, or to replace it with a word that has only one meaning in the setting.

### Referential ambiguity

> **Definition — Referential ambiguity:** a pronoun, demonstrative or other reference whose antecedent could be more than one earlier item.

- Words such as "it", "this", "they", "the former" and "the latter" are the usual sources.
- In "Move the report and the draft to the archive, then rename it", the word "it" could refer to the report, the draft or the archive.
- A reference that is clear to the writer, who remembers which item was just discussed, may be unclear to the model, which sees only the text.

**Figure 3.** How an unresolved referent turns into a confident error in a workflow.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    E1["Instruction: move the report and the<br/>draft to the archive, then rename it"]
    E2{"What does it refer to?"}
    E3["Reading one: the report"]
    E4["Reading two: the draft"]
    E5["Report renamed,<br/>draft left unchanged"]
    E6["Draft renamed,<br/>report left unchanged"]
    E7["Reviewer sees a tidy list<br/>and does not check the names"]

    E1 ==> E2
    E2 -- "reads as the report" --> E3
    E2 -- "reads as the draft" --> E4
    E3 --> E5
    E4 --> E6
    E5 ==> E7
    E6 ==> E7

    class E1 core
    class E2 key
    class E3,E4 detail
    class E5,E6,E7 caution
```

### Scope ambiguity

> **Definition — Scope ambiguity:** uncertainty about which items a quantifier, negation or qualifier applies to.

- Words that carry scope include "all", "each", "every", "only", "except" and "not".
- "Each manager must approve the change" can mean that every manager must approve, or that each manager approves their own change. These produce different workflows.
- "Include only active accounts and trial accounts" can be read as two separate inclusions or as a restriction that applies to both kinds.

### Structural ambiguity

- Ambiguity can arise from how phrases are grouped, regardless of the meaning of individual words.
- "Summarise the contracts and the complaints from the North region" may mean that both lists come from the North region, or that only the complaints do.
- A fix is to separate the parts: "Summarise the contracts. Separately, summarise the complaints from the North region."
- Long lists of conditions are a frequent source. Breaking them into a numbered list usually reveals the grouping problem.

### Numerical ambiguity

- Thresholds are often unclear about whether the boundary is included. "Over 30 days", "more than 30 days" and "at least 30 days" differ on the case of exactly thirty days.
- A quantity needs a unit, a base and a date. "Ten per cent" of what, and "30 days" from which event?
- Dates are a classic trap. The string "03/04/2026" means 3 April in some countries and 4 March in others. The instruction should state the date in an unambiguous form.
- Currency, rounding and approximations ("about", "roughly", "a few") need the same treatment.

### Pragmatic ambiguity

> **Definition — Pragmatic ambiguity:** an instruction whose meaning depends on the audience, purpose or situation, and where those are not stated.

- Words such as "brief", "soon", "professional", "as usual", "the usual format" and "a few" depend on context that the reader may not share.
- A pragmatic word is usually a sign that a criterion has been left for the reader to invent. The fix is to replace it with a checkable criterion.

### Conflicting instructions

- Two instructions conflict when they cannot both be satisfied in some case.
- A conflict is an ambiguity because the reader must decide which rule governs. If the writer has a priority in mind, the instruction should say so.
- Example: "Keep the summary under 100 words" conflicts with "include every risk and its mitigation" whenever the risks need more than 100 words. Without a priority rule, the model will choose silently.

---

## Detecting Ambiguity

### Reading as a stranger

The most reliable detection method is to read the instruction as someone with no knowledge of the situation would read it. The following procedure formalises that reading.

**Figure 4.** Reading an instruction as a stranger would, from the first reading to a tested and logged version.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    S1["Read the instruction aloud<br/>as someone with no context"]
    S2["List every noun, pronoun,<br/>number and qualifier"]
    S3{"Can each one be read<br/>in only one way?"}
    S4["Write each reading and<br/>the output it would produce"]
    S5["Choose one reading and<br/>define it in the instruction"]
    S6["Test on an input at the<br/>boundary of the rule"]
    S7{"Do two colleagues<br/>produce the same output?"}
    S8["Keep the instruction<br/>and log the test"]

    S1 ==> S2 ==> S3
    S3 -- "no" --> S4 ==> S5 ==> S6
    S3 -- "yes" --> S6
    S6 ==> S7
    S7 -- "no" --> S5
    S7 -- "yes" --> S8

    class S1 core
    class S2 detail
    class S3,S7 key
    class S4 accent
    class S5 detail
    class S6 accent
    class S8 good
```

- **Step one** is to read it aloud. Ambiguity is often easier to hear than to see.
- **Step two** is to list each word that refers to something, each number and each qualifier.
- **Step three** is to ask, for each item, whether it has only one reasonable reading in this setting.
- **Step four** is to write out the readings and their outputs. Writing them makes the difference concrete.
- **Step five** is to choose one reading and state it.
- **Step six** is to test the revised instruction on an input at the boundary, where readings diverge most.
- **Step seven** is to ask two colleagues who did not write the instruction to produce the output independently. If their outputs differ, the instruction is still ambiguous.

### Substitution test

- Replace each pronoun or demonstrative with the noun it refers to.
- If the sentence reads the same and the choice of noun did not need deciding, the reference was clear. If you had to decide which noun was meant, the reference was ambiguous.

### Two-reader test

- Give the instruction, without explanation, to two people who did not write it.
- Ask each to state the output they would produce.
- Differences between their outputs locate the ambiguity. A difference in what they treat as the deadline, the audience or the scope is more informative than a difference in wording.
- Varied outputs from a model given the same prompt can also reveal ambiguity. They can equally come from sampling, so the two causes must be separated by repeated testing.

### Boundary-case test

- Choose an input that sits exactly on a threshold, such as an invoice due today or a customer with exactly two complaints.
- If the instruction cannot say whether that input is in or out, the instruction is ambiguous at the boundary.
- Boundary cases are the most efficient test, because they expose several kinds of ambiguity at once.

> **Watch out:** familiar terms are the most dangerous. The writer has used "overdue" every working day and does not experience it as a word with alternative meanings. Familiarity hides ambiguity in the same way that it hides missing context.

---

## Removing Ambiguity

**Figure 5.** The repair cycle that removes an ambiguity, repeated until no tested case is open to two readings.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    R1["A vague word or unclear<br/>reference has been found"]
    R2["Replace it with an observable<br/>criterion or one named referent"]
    R3["Test the revised instruction<br/>on boundary and awkward cases"]
    R4{"Is any case still open<br/>to two readings?"}
    R5["Record the definition<br/>with the instruction"]

    R1 ==> R2 ==> R3 ==> R4
    R4 -- "yes" --> R2
    R4 -- "no" --> R5

    class R1 accent
    class R2 key
    class R3 detail
    class R4 key
    class R5 good
```

### Define terms that carry weight

- Choose the words in the instruction that determine the output. For an overdue-invoice list, these are "overdue", "limit" and "last quarter".
- Define each with an observable criterion. "Overdue means unpaid more than thirty days after the due date printed on the invoice" is usable. "Overdue means late" is not.
- Use a single term for a single thing. A synonym introduces the question of whether it is the same thing.

### Fix every referent

- Replace each pronoun that matters with the noun it refers to, or state the referent once and then use the same name every time.
- Avoid "the former" and "the latter" in any instruction longer than a sentence. Name the items.
- Where a referent refers to an output of an earlier step, name the step and the output.

### Make scope explicit

- Use an enumeration when several items are involved, and state whether each item must satisfy the condition.
- Put the qualifier next to the item it governs. "Summarise the complaints from the North region and the contracts from all regions" is clearer than a single sentence with a shared qualifier.
- State whether "only" or "except" applies to every item in a list.

### State numbers with boundaries and units

- Say whether a threshold is inclusive. "Thirty days or more" and "more than thirty days" are different instructions.
- Give the unit, the base and the date. "Thirty calendar days after the due date, as at 31 October 2026" is complete.
- Write dates in an unambiguous form, such as "3 April 2026", and currency in full.
- State rounding rules where they matter.

### Replace pragmatic words with checkable criteria

- "Brief" becomes "no more than 150 words, in three bullets".
- "Soon" becomes a date.
- "The usual format" becomes the format written out, or attached as an example.
- "Professional" becomes a description of the register: "plain English, no jargon, addressed to the client by name".

### Resolve conflicts with a priority rule

- Where two rules can clash, state which wins. "If the word limit and the risk list conflict, keep the word limit and list the omitted risks in a final line."
- A priority rule is not always right, but it converts a silent choice into a visible one, which a reviewer can check.

### Instruct the model on missing information

- Many instructions fail because the data they depend on is absent, and the instruction says nothing about what to do then.
- The writer should decide in advance what should happen when a fact is missing, and say so. The three main options are described in the next section.

---

## Handling Missing Information

### Three responses to a gap

When a fact needed for the task is missing or unclear, the reader can respond in one of three ways. The writer should choose one and state it in the prompt.

**Table 2.** Three ways to respond to missing or unclear information, when each works best and its main risk.

| Response | Works best when | Main risk |
|---|---|---|
| Ask a clarifying question | A person can answer quickly and the cost of guessing is high | Delays the work, or the question is vague and the answer is still unclear |
| Proceed with a labelled assumption | The cost of error is low, or a reviewer will check the assumption | The assumption is read as fact by someone downstream |
| Stop and list the gaps | No one can answer now, and a wrong fact would cause harm | Work stops, and the list of gaps is not acted on |

- **Asking** works only if the question is precise. "Which invoices do you mean?" is weaker than "Should overdue be measured from the due date or from the invoice date?"
- **Assuming** works only if the assumption is visible in the output. An unlabelled assumption is indistinguishable from a fact.
- **Stopping** is the safe default for consequential decisions, but it should return a useful list of what is missing, not a bare refusal.

### Deciding between them

- Two questions decide the choice: how costly is an error, and can a person answer now?
- Figure 6 places the three responses on that grid.

**Figure 6.** Choosing a response to missing information by the cost of error and whether someone can answer now.

![Figure 6. Choosing a response to missing information by the cost of error and whether someone can answer now](fig-B4-missing-information.svg)

### Writing the instruction for gaps

- A sentence such as "If a record has no due date, do not estimate it. List the record under 'Missing due date' and continue with the others" removes the guesswork.
- A sentence such as "Where the source does not state a date, assume the invoice date and mark the assumption in the output" gives a labelled default.
- Where the reader can ask, the instruction should say what kind of question is welcome and when to stop asking.

> **Watch out:** a labelled assumption is only useful if the reviewer reads the label. Assumptions buried in footnotes are usually missed.

---

## Worked Examples

### Worked example (illustrative): reading an instruction as a stranger

- **Situation:** a project lead wants a model to review supplier contracts before a renewal meeting.
- **Original instruction (illustrative):** "Review the supplier contracts and flag any that need attention before Friday, and send the list to the team."
- **Ambiguities found:**
  1. "Review" — what checks are included: price, term, liability, data protection?
  2. "Need attention" — by what criterion?
  3. "Before Friday" — which Friday, and is Friday itself included?
  4. "Any" — all contracts, or only those renewing this quarter?
  5. "The team" — which team, and what form should the list take?
- **Revised instruction (illustrative):**
  1. Check each contract for three things: renewal date within 90 days of today, price change above 5 per cent, and liability cap below the policy minimum.
  2. Flag a contract when any one of the three checks fails, and state which check failed.
  3. Include only contracts renewing between today and 31 October 2026, inclusive.
  4. Send the list to the procurement lead, in a table with columns for contract name, renewal date and failed check.
- **Lesson:** most of the revision defines terms and boundaries. The wording became longer but the set of acceptable outputs became much smaller.

**Table 3.** The same request under two readings, showing how the output changes.

| Element | Reading the writer intended | Reading the model may take |
|---|---|---|
| Overdue | Unpaid thirty days after the due date | Unpaid thirty days after the invoice date |
| Limit | The current credit limit held by finance | A limit mentioned in an older document |
| Before Friday | By the deadline agreed on Thursday | By the next Friday on the calendar |
| Send to | The finance team's shared inbox | Whoever is listed as the invoice owner |

### Case study (illustrative): Contract review at Calder Freight

- **Situation:** Calder Freight (illustrative), a mid-sized logistics company, used a model to review supplier contracts before each annual renewal round.
- **Problem:**
  - Reviewers received lists that differed in what they flagged, even though the same instruction had been used.
  - Some contracts with expiring liability caps were not flagged, and some with unchanged terms were flagged for price changes that did not exist.
  - Reviewers spent much of their time reconciling the lists.
- **Diagnosis:**
  - The instruction used "need attention", "any" and "before Friday", none of which had a stated meaning.
  - The word "review" covered at least three different checks, and the team members who used it each had a different set in mind.
  - No one had decided what should happen when a contract lacked the information needed for a check.
- **Actions:**
  1. Ran the stranger procedure on the instruction and listed each ambiguous word, with the readings it allowed.
  2. Defined the three checks, the threshold for each, and the rule for a missing value, which was to list the contract under "Information missing" and not estimate it.
  3. Stated the date window with its inclusive boundary, and wrote every date in full.
  4. Tested the revised instruction on six past contracts chosen to sit on the boundaries of each check, and asked two reviewers to reproduce the expected output independently.
  5. Added a priority rule: if a contract failed one check and lacked data for another, it was flagged for the failure and the gap was listed.
- **Result (illustrative figures):** the two reviewers' lists matched on five of the six test contracts after the first revision, and on all six after a second revision that clarified the price-change threshold. Reconciliation time fell by roughly half in the next renewal round.
- **Side effects / caveats:** the instruction became about four times as long, and the procurement lead had to agree the thresholds before the team could use it. The test set covered only the contract types that had been used in the past.
- **Lesson:** the ambiguities were ordinary words, not technical problems. Defining three terms, fixing one boundary and writing a missing-data rule removed most of the disagreement.

---

## Research on Ambiguity and Clarification

### Ambiguity in questions

**Study card — Min and colleagues (2020), "AmbigQA: Answering Ambiguous Open-domain Questions" (EMNLP 2020)**

- **Design:** the authors defined a task in which an open-domain question may have several valid answers, depending on how it is read. For each ambiguous question, the task requires finding all plausible answers and rewriting the question so that each reading has its own specific form. A dataset, AmbigNQ, was built on an existing open-domain question-answering benchmark.
- **Finding:** questions that look clear can admit several valid answers, and a system that returns a single answer will be right for only one of them.
- **Significance:** an ambiguous question should be treated as several questions, and the answer should say which interpretation it addresses.
- **Caveat:** the approach of answering every interpretation is expensive and impractical in some settings, such as speech or small screens. Later work, including a 2023 EMNLP Findings paper on asking clarification questions in open-domain question answering, explored asking a single clarifying question instead.
- **Relevance to instructions:** the same choice faces a writer. Either the instruction resolves the ambiguity in advance, or the reader must ask, or the output must state the reading it chose.

### Ambiguity in ordinary language

**Study card — Piantadosi, Tily and Gibson (2012), "The Communicative Function of Ambiguity in Language" (*Cognition*)**

- **Design:** an information-theoretic argument about efficient communication, tested through corpus analyses of English, Dutch and German.
- **Finding:** the authors argue that efficient communication systems will tend to be ambiguous when context is informative about meaning. In the corpora studied, shorter and more frequent words were more likely to be ambiguous.
- **Significance:** ambiguity is not simply a defect of language. Much of it is tolerated because context usually resolves it for the listener.
- **Watch out:** this does not justify ambiguous instructions. Context that resolves a word for a colleague may not resolve it for a model that has only the prompt, and the writer cannot assume the context is shared.

> **Key point:** natural language is ambiguous by design, so the professional task is not to eliminate all ambiguity but to remove the ambiguity that the reader cannot resolve from the text.

### The maxim of manner

- Paul Grice's essay "Logic and Conversation" (1975) lists conversational maxims. The maxim of manner asks the speaker to avoid obscurity and ambiguity, and to be orderly.
- The maxim is a standard that a writer can apply deliberately. Each ambiguity found in a prompt is a departure from it, and each removal is an improvement in manner.

---

## Common Traps

### Ambiguity that looks like precision

- A long, detailed instruction can still be ambiguous. Detail does not guarantee that the details are unambiguous.
- Several precise-looking numbers with unstated units or bases can be less clear than one short, well-defined rule.

### Ambiguity created by revision

- Adding a new rule to an existing prompt can make an old phrase ambiguous, because the old phrase now has a neighbour that it could be read against.
- After every revision, the stranger procedure should be repeated on the changed parts and their immediate neighbours.

### Ambiguity hidden by examples

- An example can resolve an ambiguity for the writer while leaving it open for the reader, because the reader may take the example as one of several possible patterns.
- Where an example is used to show a rule, state the rule in words as well.

> **Watch out:** when a model appears to handle an ambiguous instruction well, it may have chosen the reading that the writer expected by chance or by familiarity. Testing on boundary cases is the only reliable check.

---

## Open Questions

- **Should a model ask clarifying questions by default?**
  - Asking reduces silent guessing, but it adds delay and may ask unnecessary questions. The balance depends on the task and on whether the person can answer, and it is not settled.
- **How much ambiguity can a reviewer detect in a long output?**
  - Reviewers tend to notice errors in the parts they read closely. How to design review so that ambiguous choices are visible across a long output is still being studied.
- **Can ambiguity be measured before a prompt is used?**
  - Two-reader and boundary-case tests work for small prompts. Automated detection of ambiguity in long workflows is an active area, and its reliability is not yet established.
- **Which ambiguities matter most for a given purpose?**
  - A small ambiguity in a brainstorm may be harmless, while the same ambiguity in a compliance check may be serious. A general ranking of ambiguity by consequence has not been developed.

---

## Summary

- An **ambiguous instruction** allows two or more reasonable outputs, and the text does not let the reader choose.
- Ambiguity is a **hidden delegation** of decisions to the reader, and it is easy to miss because the writer already knows the intended reading.
- The main kinds are **lexical**, **referential**, **scope**, **structural**, **numerical**, **pragmatic** and **conflicting**. Each has a typical example and a typical remedy.
- Detect ambiguity by reading as a **stranger**, by the **substitution** test, by the **two-reader** test and by the **boundary-case** test.
- Remove it by defining terms with observable criteria, fixing every referent, making scope explicit, stating numbers with boundaries and units, replacing pragmatic words with checkable criteria and stating a priority rule for conflicts.
- Decide in advance how the model should respond to **missing information**: ask, assume with a label, or stop and list the gaps.
- Research on ambiguous questions, including Min and colleagues (2020), shows that one question can have several valid answers, and that resolving them is a design choice.
- Piantadosi, Tily and Gibson (2012) show that ambiguity is often efficient in ordinary language, which is why the professional task is to remove the ambiguity the reader cannot resolve, not all ambiguity.

---

## Self-Check

1. Define ambiguity in an instruction and explain why it can produce plausible but wrong outputs.
2. Why is an ambiguity often invisible to the person who wrote the instruction?
3. Distinguish lexical from referential ambiguity, and give one example of each.
4. Give two readings of "Each manager must approve the change" and describe the workflow that each produces.
5. Why does "over 30 days" need further specification? Rewrite it so that the boundary and the start date are both stated.
6. What is a structural ambiguity, and how can a long list of conditions reveal one?
7. Describe the seven steps of reading an instruction as a stranger, and identify the step most likely to be skipped.
8. What does the two-reader test reveal, and what limitation applies when the outputs come from a model?
9. Explain why the boundary-case test is efficient, and give an example of a boundary that an instruction often leaves open.
10. Rewrite "Keep the summary brief and professional" as criteria a reviewer could check.
11. Compare asking a clarifying question, proceeding with a labelled assumption and stopping to list the gaps. When is each the right response?
12. The instruction "keep it under 100 words" conflicts with "include every risk". Write a priority rule and explain why the conflict must be resolved in advance.
13. What do Min and colleagues (2020) show about questions with several valid answers, and what design choices follow from it?
14. Piantadosi, Tily and Gibson (2012) argue that some ambiguity is efficient. Why does this not license ambiguous instructions?

### Answer Key

1. An instruction is ambiguous when a careful reader could produce two or more different outputs and the text does not let them choose. The output that follows one reading looks competent and complete, so the error is not visible as an error.
2. The writer already knows the intended meaning, and familiar terms do not feel like words with alternatives. The writer cannot easily simulate a reader who lacks that knowledge.
3. Lexical ambiguity arises from a word with several meanings, such as "approve" meaning sign off or check. Referential ambiguity arises from a pronoun or demonstrative with several candidates, such as "it" in "move the report and the draft, then rename it".
4. In one reading, every manager must approve, so a change needs approval from all of them. In the other, each manager approves changes in their own area, so each change needs one approval from the relevant manager. The first creates a long chain of sign-offs; the second assigns approval by area.
5. "Over" may or may not include exactly thirty days, and the start date is unstated. A rewrite is: "Flag invoices unpaid thirty or more calendar days after the due date printed on the invoice, as at 31 October 2026."
6. A structural ambiguity arises from how phrases are grouped, such as whether a qualifier applies to one item or two. Numbering the conditions in a list usually exposes the grouping, because each condition must be assigned to items explicitly.
7. The seven steps are: read aloud as a stranger; list the nouns, pronouns, numbers and qualifiers; check whether each has one reading; write the readings and their outputs; choose and define one reading; test at the boundary; ask two colleagues to produce the output independently. The independent test with colleagues is most often skipped.
8. It reveals ambiguity through differences in the outputs of people who lack the writer's knowledge. For a model, varied outputs can come from sampling as well as from ambiguity, so repeated testing is needed to separate the causes.
9. Boundary inputs are where different readings disagree, so one test can expose several ambiguities. An instruction often leaves open whether an invoice due on the reporting date is included, or whether a customer with exactly the threshold number of complaints is flagged.
10. "Brief" becomes a word limit, such as no more than 150 words. "Professional" becomes a register description, such as plain English with no jargon, addressed to the client by name. A reviewer can check both.
11. Asking suits cases where a person can answer quickly and an error is costly. Proceeding with a labelled assumption suits cases where errors are cheap or a reviewer will check the assumption. Stopping suits cases where errors would be serious and no one can answer now, provided the list of gaps is useful.
12. A priority rule such as "keep the word limit and list omitted risks in a final line" converts a silent choice into a visible one. It must be settled in advance because the model would otherwise resolve the conflict unpredictably.
13. Min and colleagues (2020) showed that an open-domain question can have several valid answers depending on interpretation, and proposed finding all answers and rewriting the question for each reading. The design choice that follows is that an output should state which interpretation it addresses, or that the question should be clarified before answering.
14. Efficiency in ordinary language relies on context that the listener shares. A model reading only the prompt does not share the writer's context, so an ambiguity that a colleague would resolve may not be resolved for the model. The writer must not assume context is shared.

---

## Glossary

| Term | Meaning |
|---|---|
| Ambiguity | A property of an instruction that allows two or more reasonable readings with no means of choosing. |
| Boundary-case test | Testing an instruction on an input that sits exactly on a threshold. |
| Conflicting instructions | Two instructions that cannot both be satisfied in some case. |
| Lexical ambiguity | Uncertainty caused by a word that has more than one meaning in context. |
| Maxim of manner | Grice's principle that a contribution should avoid obscurity and ambiguity and be orderly. |
| Pragmatic ambiguity | Uncertainty about meaning that depends on an audience or purpose left unstated. |
| Priority rule | A statement of which instruction governs when two instructions conflict. |
| Referential ambiguity | Uncertainty about which earlier item a pronoun or reference points to. |
| Scope ambiguity | Uncertainty about which items a quantifier, negation or qualifier applies to. |
| Structural ambiguity | Uncertainty caused by how phrases are grouped within a sentence. |
| Substitution test | Replacing a reference with the noun it stands for, to check whether the choice was clear. |
| Two-reader test | Giving an instruction to independent readers and comparing the outputs they would produce. |
