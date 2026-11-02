# G.3. Prompting for Bullet Lists and Outlines

**Illustrative scenario.** A project lead asks an AI assistant for "the key risks" and receives fourteen bullets. Each one opens differently: some are full paragraphs, some are fragments, and two say the same thing in different words. A second request asks for "an outline of the brief" and receives a flat list in which nothing shows which points support which. Both replies used bullets, and both failed in a different way, because neither request said what each item was, how the items should be ordered or how they relate.

> **Definition — Bullet list:** a set of items at one level, each intended to stand on its own and to be read without the others.

> **Definition — Outline:** a hierarchical list in which each item is a heading for the items nested beneath it, so that depth records the relation between items.

> **Definition — Parallel form:** items written in the same grammatical and logical pattern, so that a reader can compare them directly and notice when one is missing.

**Why it matters**

- Bullets make items easy to scan, compare and edit, and a reader can find one item without reading the rest.
- An outline makes the logic of a document visible before any prose exists, which is the cheapest point at which to correct it.
- Bullets and outlines are often the first form a reader sees, so their shape shapes the reader's first impression of completeness.
- Both forms can hide what they leave out. A tidy list looks complete even when important items were never generated.
- A request that names the item, the form and the order gets a result that can be reviewed in seconds.

---

## When a Bullet List Fits

A bullet list is the right form when its items are independent, comparable and of the same kind. Each item can then be read on its own, in any order, without losing meaning.

- **Independent items** — each can be understood without the others.
  - *e.g.* a list of open decisions, each with an owner and a date.
- **Comparable items** — each is the same kind of thing, so a reader can run an eye down the list.
  - *e.g.* five candidate suppliers, each with the same four attributes.
- **Items read out of order** — the reader selects what they need.
  - *e.g.* a set of questions a reviewer may answer in any sequence.

**Figure 1.** Deciding whether a bullet list, an outline or connected prose suits the content (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    A["Content to present"]
    Q1{"Are the items<br/>independent of one another?"}
    Q2{"Do the items share<br/>one kind of thing?"}
    Q3{"Does the reader need<br/>to see how items connect?"}
    L["Bullet list<br/>in parallel form"]
    O["Outline with<br/>nested levels"]
    P["Connected prose<br/>with headings"]

    A ==> Q1
    Q1 == "yes" ==> Q2
    Q1 -- "no" --> Q3
    Q2 -- "yes" --> L
    Q2 -- "no" --> O
    Q3 -- "yes" --> P
    Q3 -- "no" --> O

    class A core
    class Q1,Q2,Q3 key
    class L good
    class O accent
    class P detail
```

---

## When Bullets Mislead

### Lost connections

- A bullet list removes the words that carry relations: *because*, *unless*, *only if*, *therefore*.
- The reader is left to guess whether two bullets are causes, alternatives or simply neighbours.
- *e.g.* "Supplier concentration" and "lock-in at exit" appear as separate bullets, but the first makes the second worse. The list does not say so.

### False independence

- Items presented in one list look equally weighted and separable.
- A reader may act on one bullet while ignoring the condition attached to another.

### Coverage that looks complete

- Fourteen bullets look more thorough than four, even when several are repetitions.
- A list does not show what is missing, because omissions leave no visible gap.

### Fragments that need decoding

- Bullets written as fragments save words but shift the work onto the reader.
- *e.g.* "Renewal: 12 months, notice" tells a reader little about who must give notice or when.

> **Watch out:** a bulleted reply can make an argument look finished when it has only been listed. Read each bullet as if it were the only thing the reader sees, and ask whether the reader would know what to do with it.

---

## Specifying a Bullet List

A request for bullets should state five things. Without them, the model chooses each one, and the choices vary between runs.

### Name the item

- Say what each bullet is: a risk, a decision, an action, a finding, a question.
- *e.g.* "each bullet is one open decision, with the decision stated first and the owner last" fixes the unit that the reader will count and act on.

### Name the parallel form

- Ask for a repeated pattern: each bullet opens with a verb, or with the party affected, or with the date.
- A parallel form makes missing or odd items visible at a glance.

### Name the order

- Order by importance, by date, by owner or by stage of the process.
- Without an order the list may change its sequence on every run, and a reader cannot compare two versions.

### State whether the list is complete

- Say whether the list must be exhaustive ("every risk in the document") or selective ("the three most material risks, with reasons").
- A selective list must say how selection was made, otherwise the reader cannot tell what was left out.

### Name the lead element

- Ask for the first words of each bullet to be emphasised, so that the list can be skimmed.
- Keep the lead element short, and define it: "a bold label of two to four words naming the risk".

### Checking the structure

Some structural rules can be checked by a program, and that is worth knowing when a list feeds a process.

**Study card — Zhou, Lu, Mishra, Brahma, Basu, Luan, Zhou and Hou (2023), "Instruction-Following Evaluation for Large Language Models" (IFEval, arXiv 2311.07911)**

- **Design:** about 500 prompts containing 25 types of verifiable instructions, such as a minimum word count or a keyword that must be repeated a set number of times.
- **Method:** each response is checked automatically, rather than by a model acting as judge.
- **Significance:** a structural instruction written so that code can test it gives a result that does not depend on a judge's opinion.

> **Watch out:** a program can check only what it has been told to check. "Each bullet starts with a verb" needs a stated test, such as a first word taken from an approved list of verbs. Without one, the program passes a list that a person would reject.

---

## Outlines: Depth as Relation

An outline is more demanding than a list because each level makes a claim about the level above it. The top level states what the reader must see. Each level beneath it supports, explains or exemplifies the item it sits under.

### What each level means

- **Level one** — the main claims or parts, such as a recommendation, a cost, a set of risks and the next steps.
- **Level two** — the reasons, components or evidence for a level-one item.
- **Level three** — specific examples, figures or conditions for a level-two item.
- Few documents need more than three levels. Each extra level must earn its place by making a distinction the reader needs.

### Specifying an outline

- **Number of levels** — state the maximum, so the depth does not grow without limit.
- **Numbering scheme** — numbers such as 1, 1.1 and 1.1.1 show position and make cross-reference easy; letters or unnumbered headings suit less formal work.
- **What each level contains** — say whether level-one items are claims, parts or questions.
- **Balance** — ask for each parent to have between two and four children, or to state why it has one.
- **Placement of caveats** — say where limitations sit, such as under the relevant claim rather than in a final paragraph.

**Figure 2.** A procurement brief as an outline, with each child supporting the item above it (schematic).

![Figure 2. A procurement brief as an outline, with each child supporting the item above it (schematic)](fig-G3-outline-tree.svg)

### Flat versus nested

- A flat list of eight items implies that all eight are equal and parallel.
- The same items arranged in an outline show that three of them support one claim and two support another.
- The nested form exposes gaps: a level-one item with no children is either self-evident or unsupported, and the reader can see which.

### Worked example (illustrative): an outline for a supplier decision

1. **State the decision.** The committee must choose one of two suppliers for a three-year contract.
2. **Draft level one.** Four items: the recommendation, the cost comparison, the risks and the next steps.
3. **Attach level two.** Under the cost comparison: the year-one price and the renewal terms. Under the risks: a single-supplier dependence, a lock-in at exit and a data-transfer condition.
4. **Check the relations.** Each risk should name the claim it affects. The recommendation should be stated once, not repeated under the risks.
5. **Confirm the coverage.** The outline should reach every question the committee asked in the brief, and nothing should appear that the brief did not ask for.

> **Remember:** an outline is an argument in skeleton form. If a level-two item does not support its parent, move it, merge it or delete it.

---

## Outline First, Then Draft

A reliable way to use an outline is to agree it before any prose is written. Errors in structure are cheap to fix at that stage and expensive to fix in finished paragraphs.

**Figure 3.** Outline first, then draft: a checked structure precedes the prose (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    A["Brief states the audience<br/>and the decision"]
    B["Outline drafted with<br/>levels and labels"]
    C{"Does every level-two item<br/>support its parent?"}
    D["Outline revised:<br/>move, merge or delete"]
    E["Draft written from<br/>the agreed outline"]
    F["Draft checked against<br/>the outline and the brief"]

    A ==> B
    B ==> C
    C -- "no" --> D
    D --> C
    C == "yes" ==> E
    E ==> F

    class A core
    class B key
    class C key
    class D caution
    class E detail
    class F good
```

- **Stage one:** the outline is generated from the brief, with the levels, numbering and labels specified in advance.
- **Stage two:** the outline is checked for support, coverage and balance before drafting begins.
- **Stage three:** the prose is written from the agreed outline, and each paragraph is traced to its place in it.
- **Stage four:** the draft is checked against the outline. Any paragraph that does not appear in the outline is either a gap in the outline or material to remove.

> **In practice:** many professionals keep the outline as the working document for a review. Reviewers comment on structure first, which is faster and more useful than comments on finished wording.

---

## Bullets Versus Prose: The Connective Problem

When the content is an argument, the relations between items carry most of its meaning. A bullet list tends to drop those relations, while connected prose keeps them.

**Figure 4.** The same three risks and one mitigation, as separate items and as connected prose (schematic; wording invented for illustration).

![Figure 4. The same three risks and one mitigation, as separate items and as connected prose (schematic; wording invented for illustration)](fig-G3-bullets-versus-prose.svg)

- **Use bullets** for parallel items that carry no relation to one another.
- **Use prose** when one item changes the meaning of another, or when a condition applies across several items.
- **Use an outline** when items relate as parts to a whole, or as claims to their support.
- **Convert with care:** when bulleted reasoning is turned into prose, check that each relation survives the conversion.

> **Key point:** a list shows what the items are; prose shows how they bear on one another. Ask for the form that carries the relation the reader needs.

---

## Putting the Request Together

A strong request for a list or an outline names the parts that the model would otherwise choose. Each part can be checked afterwards, so the output can be reviewed quickly.

**Figure 5.** The elements to state in a request for bullets or an outline (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
mindmap
  root["Bullet or outline request"]
    item["What each item is"]
    form["Parallel form of each item"]
    order["Order of the items"]
    scope["Complete or selected"]
    depth["Depth and numbering"]
      levels["Maximum number of levels"]
      support["What each level supports"]
    check["A rule a program can test"]
```

> **Mnemonic — ITEMS:** **I**tem defined, **T**ied relations stated, **E**qual form, **M**aximum depth, **S**ort order. The mnemonic covers the five parts that most often go missing.

---

## Case Study (illustrative): The Risk Register That Became a Heap

- **Situation:** a facilities team (illustrative) asked an assistant for the risks of relocating its office. The output was to go to a steering group that met once a month and read each paper in full before the meeting.
- **Problem:** the first reply was a list of twenty-two bullets. The steering group could not tell which risks were the most serious, which were duplicates and which depended on a decision not yet taken.
- **Diagnosis:**
  - the request asked for "the key risks", with no unit, order or scope;
  - the bullets mixed causes, effects and mitigations in the same list;
  - two bullets described the same lease clause in different words;
  - no bullet said which decision would resolve it.
- **Actions:**
  1. The request was rewritten to ask for one level-one item per risk, with its effect, likelihood band and owner as level-two items.
  2. The risks were ordered by the decision that would resolve them, so that the steering group could act on each decision in turn.
  3. Mitigations were placed under the risk they addressed, rather than in a separate list.
  4. The team reviewed the outline before any paper was drafted, and merged the two duplicate risks.
- **Result (illustrative):** the steering group received a structure of nine risks, each with its dependent decision, and the paper was agreed in one meeting.
- **Side effects:** the outline omitted a minor risk that the team had initially listed. It was restored under a general heading after a reviewer noticed its absence.
- **Lesson:** the structure of a list is a decision about what the reader will see first and what they will be able to act on. A list that is not designed around that decision will be read as a list of unrelated worries.

---

## Open Questions

- **How much structure is too much for a short document?**
  - Deep outlines help complex briefs, but they can make a short memo look bureaucratic, and the threshold depends on the reader.
- **Can a program reliably check whether bullets are parallel?**
  - Simple proxies, such as a first word from a list, can be tested. Whether a proxy captures the intended parallelism is a judgement that remains with a person.
- **Does a bullet's position suggest importance to a reader, whatever the order says?**
  - Readers may treat the first item as the most important even when the order was chosen for another reason, and it is not settled how far this bias can be corrected by wording alone.

---

## Summary

- A **bullet list** suits items that are independent, comparable and of one kind, and a reader can take them in any order.
- **Bullets mislead** when they remove the words that carry relations, present unequal items as equal, or make a list look complete when it is not.
- A request for bullets should name the item, the parallel form, the order, whether the list is complete, and the lead element.
- Structural rules that a program can test are the most reliable kind. IFEval-style verifiable instructions show that such rules can be checked automatically.
- An **outline** is a hierarchy in which each level supports the level above it, so depth records a claim about relation.
- Outlines should specify the number of levels, the numbering, the content of each level, the balance of children and the placement of caveats.
- Agree the outline and check its support before drafting. Structural errors are cheaper to fix at that stage.
- When the content is an argument, connected prose keeps the relations that bullets drop. Check that the relations survive any conversion.

---

## Self-Check

1. What makes items suitable for a bullet list, and what would make a list the wrong form?
2. Name three words that carry relations and that bullet lists tend to remove.
3. Why does a list of fourteen bullets not necessarily show better coverage than a list of four?
4. A request asks for "key risks". Name the four things that a rewritten request should state.
5. What does IFEval show about structural instructions, and what is its key limitation for a writer?
6. Explain what each level of an outline should do in relation to the level above it.
7. A level-one item in an outline has no children. Give two possible explanations and say how a reviewer would tell them apart.
8. Why is it useful to agree an outline before drafting prose, and what should be checked at that stage?
9. Convert these four bullets into a single paragraph, keeping every relation: single supplier holds the data; lock-in risk at contract exit; data transfer risk on exit; mitigation is dual sourcing. Which connecting words did you need?
10. A writer proposes that the most serious risk always goes first. What is the strength of this rule and what does it miss?
11. A reviewer says an outline is "too deep". What questions would you ask before changing it?
12. A steering group receives a list of twenty items in no particular order. Describe a request that would produce a better structure, and explain why.

### Answer Key

1. Items suit a bullet list when they are independent, comparable and of the same kind, and when the reader may take them in any order. A list is the wrong form when items depend on one another, when one changes the meaning of another, or when the argument needs connecting words.
2. Examples include *because*, *unless*, *only if* and *therefore*. Any three of these, or similar words such as *so* and *but*, are acceptable.
3. Length does not show coverage. Several bullets may repeat one another, and a long list can hide gaps just as easily as a short one. Coverage depends on whether each needed item appears once, and this must be checked against the brief.
4. The request should state what each item is, the parallel form of each item, the order of the items and whether the list is complete or selected. A lead element can also be named.
5. IFEval shows that instructions such as minimum word counts or required keyword repetitions can be checked automatically rather than by a judge. The limitation is that a program checks only what it has been told to check, so vague rules such as "clear" cannot be tested without a stated proxy.
6. Each level should support, explain or exemplify the item above it. A level-two item is a reason or component of its parent, and a level-three item is a specific example or condition for a level-two item.
7. One explanation is that the item is self-evident and needs no support. Another is that the item is unsupported and missing its evidence. A reviewer can distinguish them by asking whether the reader would need any support to accept the claim.
8. Structural errors are cheaper to correct in an outline than in finished prose. At that stage, check that each child supports its parent, that no level-one item is duplicated and that the outline covers the brief without adding material it did not ask for.
9. The answer depends on the bullets used. The key is to retain the words that show the relation, such as "so" for consequence and "but only if" for condition. A good paragraph keeps the mitigation's condition attached to the mitigation.
10. The rule gives the reader a reliable starting point, and it suits a steering audience that reads the first item most carefully. It misses items that become serious only in combination, and it may bury a dependency that should be resolved first.
11. Ask whether each level-two item supports its parent, whether any level is needed for the reader's decision, and whether the depth matches the complexity of the brief. Change the depth only after these questions are answered.
12. Ask for one level-one item per category of concern, ordered by the decision each one depends on, with each item's effect and owner under it. The order and the grouping give the reader a structure they can act on, which a list in no particular order does not.

---

## Glossary

| Term | Meaning |
|---|---|
| Bullet list | A set of items at one level, each meant to be read on its own. |
| Lead element | The short opening words of a bullet or heading, used so that the reader can skim. |
| Level | A position in an outline, at which items share a depth and a relation to the level above. |
| Outline | A hierarchical list in which depth records the relation between items. |
| Parallel form | A common grammatical and logical pattern across items, so that they can be compared. |
| Verifiable instruction | An instruction whose compliance can be checked automatically, such as a word count or a required keyword. |
