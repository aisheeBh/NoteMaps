# C.7. The Summarize-Then-Expand Pattern

A regional rail operator must send a board paper summarising a 90-page safety investigation report. The first attempt asks a model for "a two-page briefing for the board". The result reads smoothly, follows the report's chapter order and gives the same weight to a minor signalling fault as to the central finding about crew fatigue.

The board's chair notices that the most important recommendation appears in the seventh paragraph, after two pages of background. The briefing was long enough and fluent enough, but it had no decided view of what mattered.

The summarize-then-expand pattern separates the two jobs. The first pass produces a short, dense summary that fixes the central claims and their order. The summary is checked against the source. Only then is it expanded into the longer form, with each addition tied to a point in the summary.

> **Definition — Summarize-then-expand pattern:** a two-pass prompt structure in which a short, dense summary of a source is produced and checked first, and the longer form is then built by expanding named points of that summary, so that the ordering of content is set by the summary and every addition can be traced back to it and to the source.

**Why it matters**

- A long text written in one pass tends to follow the order of its source and to give weight by length, not by importance.
- A summary forces decisions about priority, which are the main editorial judgement in most professional writing.
- A checked summary is a cheap point at which a reviewer can catch misreadings before they are multiplied through several paragraphs.
- Expansion from a checked summary keeps fluent prose from hiding errors, because each paragraph can be matched to the point it develops.

---

## Two Passes, Two Jobs

### Pass one: compress and decide

- **Purpose** — to decide what the source is saying, in order of importance.
- **Output** — a short summary, often a few bullet points or a single paragraph, with each point stated as a claim.
- **Check** — a reviewer compares each claim with the source, and confirms the order.
- **Discipline** — the summary is not allowed to introduce anything the source does not support, and it must state any important caveat.

### Pass two: elaborate under control

- **Purpose** — to turn each summary point into the detail the audience needs.
- **Output** — the longer form, arranged so that each section develops one or more summary points.
- **Rules** — no new claim may appear unless it is in the source; each paragraph names the summary point it develops; any point in the summary that receives no development is either expanded or deliberately left short.
- **Check** — the reviewer checks the expansion against the source for each claim, not only against the summary.

> **Key point:** the summary is a **specification** for the expansion. If the summary is wrong, every expanded paragraph will be wrong in the same direction, so the check on the summary carries the most weight.

---

## Why Density Matters

A summary can be **dense**, packing many specific facts into few words, or **sparse**, giving only the broad idea. Each has a cost. Dense summaries carry more information but can be harder to read. Sparse summaries are easy to read but may omit facts that the audience needs.

**Study card — Adams and colleagues (2023), "From Sparse to Dense" on chain-of-density prompting (arXiv 2023; workshop publication December 2023)**

- **Design:** a language model was asked to summarise an article repeatedly, each time adding missing salient entities without increasing the length, so that successive summaries became denser. The densest summaries were then compared with those from a standard summarisation prompt, and a human study used 100 news articles from the CNN/DailyMail collection.
- **Finding:** readers tended to prefer the denser summaries, with density approaching that of human-written summaries. The authors also reported that the denser summaries were more abstractive and fused information more freely, with less lead bias, meaning that they drew less of their content from the opening of the article.
- **Caveat:** the authors described a trade-off between informativeness and readability. Density is therefore a setting to choose, not a goal in itself.
- **Significance:** the density of a summary is a design choice that should follow the audience's needs. A board may need a dense summary of facts, while a general reader may need a sparse one with a clear structure.

> **Watch out:** the study concerned summaries of news articles, and its finding does not transfer automatically to a safety report, a contract or a clinical record, where a missing caveat can matter more than a missing fact.

---

## The Summary as a Spine

The summary works best when it is treated as the spine of the longer form. Each expansion section is hung from one or more spine points.

- **Central claim** — the single most important conclusion, stated first.
- **Supporting findings** — the findings that support the central claim, in order of weight.
- **Qualifications** — the caveats, uncertainties and limits that the reader must not miss.
- **Actions or implications** — what follows, and for whom.

**Figure 1.** The two-pass pipeline, with a check after each pass.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S["Source document<br/>full text supplied"]
    subgraph P1["Pass one: compress and decide"]
        D["Dense summary<br/>ordered claims"]
        C1{"Each claim traced<br/>to the source?"}
    end
    subgraph P2["Pass two: expand under control"]
        E["Expansion sections<br/>each tied to a spine point"]
        C2{"Each paragraph traced<br/>to a claim and a passage?"}
    end
    O["Board or client version"]

    S ==> D ==> C1
    C1 -- "no" --> D
    C1 -- "yes" --> E ==> C2
    C2 -- "no" --> E
    C2 -- "yes" --> O

    class S core
    class D key
    class E detail
    class C1,C2 caution
    class O good
```

---

## Writing the Two Prompts

### The summary request

- **Source** — the full text, or the sections that matter, with their titles.
- **Length** — a number of points or words, not an adjective.
- **Order** — importance first, unless the audience needs chronology.
- **Required elements** — the central claim, the principal qualifications and any figures the audience will act on.
- **Rule of sourcing** — each point must be traceable to a named section or paragraph of the source.

### The expansion request

- **Spine** — the checked summary, pasted as the specification.
- **Sections** — the headings for the expanded version, each assigned to one or more spine points.
- **Depth** — the amount of detail each section needs, stated as a number of paragraphs or words.
- **Restriction** — no claim without a source passage, and no reordering of the spine except where a stated reason applies.
- **Marking** — each expanded paragraph ends with the spine point it develops, which the reviewer can check and then remove.

> **Remember:** the expansion request should not ask the model to make the summary "more interesting". That instruction licenses rhetorical emphasis, which can move the weight of the argument.

---

## Worked Example (illustrative): The Rail Safety Briefing

**Source.** A 90-page investigation report with eleven findings, seven recommendations and a long appendix of timetable data.

**Pass one.** The summary request asks for five ordered points, each traceable to a section. The output gives:

1. The central finding: a shift pattern allowed two crew members to exceed the recommended maximum duty time on three occasions in one month. (Section 4.2)
2. The contributory finding: the rostering system did not flag the breach to the duty manager. (Section 5.1)
3. The principal recommendation: change the rostering rules and add an automatic alert. (Section 7.1)
4. The qualification: the investigation found no evidence of a crew member being impaired on duty. (Section 6.3)
5. The implication: the change affects all depots using the same system. (Section 7.4)

The reviewer checks each point against its section. Point four is accepted only because the qualification was in the report; the reviewer adds a note that the report's wording is cautious.

**Pass two.** The expansion request turns each point into a paragraph under a heading, with the central finding first, the recommendation second and the qualification in its own short paragraph. The appendix is not expanded at all, because no spine point depends on it.

**Result (illustrative).** The board briefing gives the central finding in its opening paragraph. The signalling fault in the source, which had a minor role, appears only in one sentence, because it did not appear in the spine.

> **Watch out:** the minor signalling fault was dropped by the summary, and the expansion could not restore it. The reviewer must decide whether dropped material matters. The pattern makes the decision visible; it does not make it for the reviewer.

---

## Failure Modes

- **Propagated error.** An error in the summary becomes several paragraphs of confident prose. The remedy is the check on the spine before expansion.
- **Lost qualification.** A caveat in the source is dropped in the summary, and the expansion has no reason to restore it. The remedy is a required-elements list that includes qualifications.
- **Fluency concealment.** The expanded text reads well, which makes the reviewer less likely to check it against the source. The remedy is a paragraph-level trace.
- **Lead bias.** The summary draws most of its content from the opening pages, because they are easiest to read. The remedy is a rule to sample the whole source, and the density study's observation about lead bias is one reason to check it.
- **Invented connection.** The expansion links two points with a causal claim that the source does not make. The remedy is a rule that connecting language must match the source's wording.

**Figure 2.** The trade-off between density and readability, shown schematically.

![Figure 2. The trade-off between density and readability, shown schematically](fig-C7-density-tradeoff.svg)

**Figure 3.** The trace from each expanded paragraph back to a spine point and a source passage.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000

    P["Expanded paragraph"]
    SP["Spine point<br/>one checked claim"]
    SR["Source passage<br/>named section"]
    V["Reviewer confirms<br/>wording matches source"]
    X["Paragraph kept"]

    P -- "develops" --> SP
    SP -- "states" --> SR
    SR ==> V ==> X
    P -. "no spine point" .-> R["Paragraph removed<br/>or spine extended"]

    class P detail
    class SP key
    class SR core
    class V key
    class X good
    class R detail
```

---

## Choosing the Length and Density

The right length depends on what the reader will do with the output, not on the length of the source.

- **For a decision-maker who will act on it** — a short, dense summary with the central claim and the caveats, followed by a structured expansion for the questions the decision raises.
- **For a reader who needs understanding** — a moderate summary with more explanation, and fewer figures per sentence.
- **For a reader who will check the source** — a summary that points closely to passages, with the expansion limited to what the summary says.

**Figure 4.** The spine of an expansion, with each section hung from one or more checked points.

![Figure 4. The spine of an expansion, with each section hung from one or more checked points](fig-C7-spine.svg)

**Figure 5.** The decision on whether an expansion is ready for the audience.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    A["Expansion complete"]
    Q1{"Every spine point<br/>developed or deliberately short?"}
    Q2{"Every qualification<br/>present in the expansion?"}
    Q3{"Any claim without a<br/>source passage?"}
    R["Return to the spine<br/>or the source"]
    G["Ready for the audience"]

    A ==> Q1
    Q1 -- "no" --> R
    Q1 -- "yes" --> Q2
    Q2 -- "no" --> R
    Q2 -- "yes" --> Q3
    Q3 -- "yes" --> R
    Q3 -- "no" --> G

    class A core
    class Q1,Q2 key
    class Q3 caution
    class R caution
    class G good
```

---

## Case Study (illustrative): A Council Consultation Summary

- **Situation:** a city council received 1,400 written responses to a proposal to change bus routes. A small team had to brief the cabinet within a week.
- **Problem:** a single-pass summary tended to report the most frequent comments, which were often the most vocal rather than the most affected groups. The first draft gave the proportion of responses by theme but not the distribution of affected residents.
- **Actions:**
  1. The team first asked for a dense summary of themes, ordered by the number of residents affected, with each claim linked to a sample of responses.
  2. The summary was checked by two analysts against a random sample of responses, and an analyst corrected three misclassifications.
  3. The expansion was built around the summary's spine: the main concerns, the groups most affected, the proposed mitigations and the open questions.
  4. The final briefing listed the sampling method and the limits of the consultation, which were drawn from the summary's required qualifications.
- **Result (illustrative):** the cabinet briefing put affected residents, not the largest number of responses, at the centre of the discussion, and the sampling limits were visible in the paper.
- **Side effects:** the first check took longer than expected, because the team had to read responses directly rather than relying on the theme counts.
- **Lesson:** the summary was the place where editorial judgement was exercised. Checking it against a sample protected the cabinet from a plausible but misweighted account.

---

## Open Questions

- **How much compression is safe for different kinds of source?**
  - The density study concerned news articles. Safety, legal and clinical material may need different limits, and the answer is not established.
- **Can an expansion ever reveal an error in its spine?**
  - Sometimes, when a paragraph cannot be written without a claim the spine does not support. But the pattern relies on the reviewer, not the expansion, to catch the error.
- **What is the right balance between a summary's density and its readability for a lay audience?**
  - The trade-off is real, and the best setting depends on the reader's task and background.

---

## Summary

- The **summarize-then-expand pattern** separates a compression pass, which decides priorities, from an expansion pass, which develops them.
- The **summary is a specification**: its errors are copied into the expansion, so it receives the strictest check.
- **Density** is a design choice. Denser summaries carry more information but can be harder to read, and one study of news summaries found that readers tended to prefer the denser versions.
- The summary acts as a **spine**, and each expanded paragraph should trace to a spine point and to a source passage.
- Typical failures are propagated errors, lost qualifications, fluency that hides mistakes and lead bias.
- Sampling the source and checking the spine against it are the most effective safeguards.

---

## Self-Check

1. Define the summarize-then-expand pattern and describe the job of each pass.
2. Why is the summary described as a specification for the expansion?
3. Explain the difference between a dense and a sparse summary, and name a cost of each.
4. What did the Chain of Density study find about reader preference, and what caveat did its authors give?
5. Why is a safety report not automatically suitable for the density finding of a news study?
6. A briefing gives its most important recommendation in the seventh paragraph. Explain how the pattern would prevent this.
7. What is the danger of an expansion that reads very fluently?
8. Describe how the reviewer should trace an expanded paragraph.
9. The summary dropped a minor point that the reader later needed. Whose responsibility is this, and how could it be prevented?
10. Describe the role of lead bias and how a reviewer could detect it.
11. Why should the expansion request not ask the model to make the summary "more interesting"?
12. Name two qualifications that a summary of a clinical or legal document must not omit, and explain why.

### Answer Key

1. The first pass compresses the source into a short, ordered, checked summary that decides priority. The second pass expands the summary's points into the longer form, with each paragraph tied to a point and a source passage.
2. The expansion takes its structure, order and content from the summary, so an error in the summary is reproduced in every paragraph built on it. The summary therefore has to be correct before the expansion begins.
3. A dense summary packs many specific facts into few words. It carries more information but can be harder to read. A sparse summary is easier to read but may omit facts the audience needs.
4. Readers tended to prefer the denser summaries, with density approaching that of human-written summaries. The authors described a trade-off between informativeness and readability, so density should be a chosen setting rather than a goal.
5. The density finding concerned news articles and their readers. Safety reports carry different risks, and a missing caveat or a misweighted finding can matter more, so the finding cannot be transferred without testing.
6. A summary that orders claims by importance would place the recommendation near the start. The check on the summary would confirm the order against the source's findings before expansion.
7. Fluent prose makes the reader less likely to check it. An error can then pass unnoticed, because the paragraph sounds right.
8. The reviewer checks that the paragraph develops a named spine point, and that the wording matches a named passage in the source.
9. Responsibility lies with the reviewer who approved the summary, because the summary is the editorial decision. Prevention is a required-elements list and a rule for what may be dropped.
10. Lead bias is a tendency to draw content from the opening of a text. A reviewer can detect it by checking whether the summary's points come from the whole source, not just its first pages.
11. Making a summary more interesting licenses emphasis that can change the weight of the argument, which the summary was meant to fix.
12. A clinical document must not omit its contraindications or the population to which a finding applies. A legal document must not omit the conditions or exceptions attached to a clause. Each changes what the reader may do.

---

## Glossary

| Term | Meaning |
|---|---|
| Dense summary | A summary that packs many specific facts into few words |
| Expansion | The longer form built from the points of a checked summary |
| Lead bias | A tendency to draw content disproportionately from the opening of a source |
| Qualification | A caveat or limit attached to a finding |
| Sparse summary | A summary that gives only the broad idea, with few specific facts |
| Spine point | A checked claim in a summary to which an expanded section is attached |
| Trace | A link from an expanded paragraph to the spine point and source passage it relies on |
