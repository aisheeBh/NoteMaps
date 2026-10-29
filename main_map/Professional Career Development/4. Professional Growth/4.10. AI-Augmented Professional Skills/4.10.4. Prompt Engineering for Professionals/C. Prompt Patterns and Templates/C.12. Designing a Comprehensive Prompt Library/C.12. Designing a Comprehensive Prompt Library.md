# C.12. Designing a Comprehensive Prompt Library

A government agency discovers that its staff have written several hundred prompts in the past year. Some are excellent, many are near-duplicates, a few are dangerous, and most are known only to the person who wrote them. When a new analyst needs to summarise a consultation, she has no way of knowing that a colleague in another department solved the same problem eighteen months earlier, or that the solution was retired after a failure.

The agency decides to build a prompt library. The first attempt is a shared folder with three hundred files and no index. It fails within a quarter, because nobody can tell which file is current, what it was tested on, or whether it is safe to use.

A prompt library is a designed system, not a folder. It has an architecture that makes entries findable, an entry standard that makes them trustworthy, governance that keeps them current and measures that show whether the library is doing its job.

> **Definition — Prompt library:** an organised, governed collection of tested prompt patterns and templates, with a classification that lets users find the right entry for a task, a catalogue record for each entry that states its purpose, scope, owner, version, test record and limits, and processes for intake, testing, change, feedback and retirement.

**Why it matters**

- A library turns individual learning into collective capability. The lessons of one team's failure become protection for another.
- It makes gaps visible. A library that records requests for entries it does not have shows where the organisation's work is not yet supported.
- It creates a single place where controls can be applied consistently, from data rules to approval tiers.
- Without design, a library becomes a dumping ground, and its volume makes it less useful than no library at all.

---

## Lessons From Earlier Catalogues

Pattern catalogues have a long history in other fields, and their designers faced the same problems a prompt library faces.

- **Alexander and colleagues (1977)** described 253 patterns for towns, buildings and construction. Each pattern stated a recurring problem and a documented solution, and the book presented the patterns as a language, in which larger patterns are built from smaller ones.
- **Gamma and colleagues (1994)** catalogued 23 design patterns for object-oriented software, with a common format for intent, structure and consequences, which made the catalogue searchable by problem as well as by name.
- **White and colleagues (2023)** proposed a catalogue of prompt patterns on the same model and explained how several patterns can be combined into a single prompt.

The lessons from these works apply directly. A catalogue succeeds when its entries share a format, when they can be found by the problem they solve, and when they show how they combine. A language of patterns is more useful than an unordered list, because it tells the user how the parts fit.

> **Key point:** the most valuable feature of a catalogue is often its relationships. An entry that says which other entries it works with, and which it should not be combined with, prevents more errors than its text does.

---

## The Architecture of the Library

A library has four layers, each with its own purpose. Designing them separately makes the whole easier to change.

**Figure 1.** The four layers of a prompt library: discovery, entries, tests and governance.

![Figure 1. The four layers of a prompt library: discovery, entries, tests and governance](fig-C12-architecture.svg)

### Discovery

- **Classification** — entries are grouped by the task they serve, the output they produce, the domain they belong to and the risk tier of their use.
- **Search** — users can find entries by problem, not only by name. A user who asks "how do I compare two options fairly" should find the comparison entry.
- **Naming** — names follow one convention, and each name describes the task or the move, not the author's project.
- **Tags** — a short list of controlled tags, maintained by the library owner, so that synonyms do not fragment the collection.

### Entries

Each entry has a standard form. Patterns and templates are two entry types, and a template may point to the pattern it implements.

- **Pattern card** — the fields described for a single pattern: name, intent, problem, context, forces, solution, consequences and example.
- **Template** — the fixed text, placeholders, validation rules and format for a task, with its version.
- **Relationships** — the entries it combines with, supersedes or must not be combined with.
- **Examples** — synthetic examples, labelled as such, showing a typical input and output.

### Tests

- **Entry test set** — the inputs on which each entry is tested, covering ordinary, edge, conflicting and hostile cases.
- **Regression set** — when an entry changes, the tests of every entry that depends on it are re-run.
- **Model record** — the model and settings used in each test, since results change when either does.

### Governance

- **Owners** — a named owner for each entry, and a library owner responsible for the classification and standards.
- **Tiers** — the review required for each entry, matched to the consequence of error, as set out for shared templates.
- **Review cadence** — a fixed interval for re-checking entries, and triggers for an earlier review, such as a model change or a failure report.
- **Retirement** — the rules for deprecating and removing entries, with a replacement and a notice period.

---

## Intake: How Entries Enter the Library

Entries should enter through a defined route. An open door admits the best and the worst equally.

**Figure 2.** The intake route for a new entry, from request to publication.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    S["Submission<br/>pattern card, template, test set"]
    D{"Duplicate or overlap<br/>with an existing entry?"}
    M["Merge or extend<br/>the existing entry"]
    C{"Complete record<br/>and tests present?"}
    R["Returned to the author<br/>with the missing items"]
    T["Testing against the<br/>regression set"]
    G{"Approval for the tier"}
    P["Published with owner,<br/>version and scope"]
    X["Declined with a reason<br/>recorded in the gap log"]

    S ==> D
    D -- "yes" --> M
    D -- "no" --> C
    C -- "no" --> R
    C -- "yes" --> T ==> G
    G -- "approved" --> P
    G -- "not approved" --> X

    class S key
    class D,C,G accent
    class M detail
    class R caution
    class T core
    class P good
    class X caution
```

- **Duplicate check** — an entry that overlaps an existing one is merged or extended, rather than duplicated. Duplicates are the most common source of contradictory advice in a library.
- **Completeness check** — a submission without a test set or a scope is returned, however good its wording.
- **Tiered approval** — the reviewer is chosen by the tier, and a tier three entry needs a domain expert.
- **Gap log** — declined and returned submissions are recorded, because they often show a need the library has not met.

---

## Composition: Entries That Fit Together

A library becomes more than the sum of its entries when they can be combined. The combinations need the same care as the entries themselves.

**Figure 3.** A composition map, showing how a comparison template draws on several patterns and which combinations the library does not support.

![Figure 3. A composition map, showing how a comparison template draws on several patterns and which combinations the library does not support](fig-C12-composition.svg)

- **Layered composition.** A template may draw on several patterns, such as a persona, a decomposition and a critique. The composition map records which patterns are used and in what order.
- **Conflicting composition.** Some patterns pull in opposite directions, such as a pattern that asks for maximum brevity and another that asks for full coverage. The library should record these conflicts and say how to resolve them.
- **Untested composition.** A combination that has not been tested should be marked as such, rather than presented as supported.

> **Watch out:** combining two well-tested entries does not produce a tested combination. Each composition needs its own test set, and the library should say which compositions it has tested.

---

## Prioritising What to Build

A library cannot hold everything at once. Priorities should follow frequency and consequence.

**Figure 4.** Candidate entries placed by how often the task recurs and how serious a wrong output would be (schematic).

![Figure 4. Candidate entries placed by how often the task recurs and how serious a wrong output would be, drawn schematically](fig-C12-priority-matrix.svg)

- **High frequency, high consequence** — build first and build carefully, because errors are both common and costly.
- **High frequency, low consequence** — build simply, with a light test set, to save effort across many uses.
- **Low frequency, high consequence** — consider a single reviewed entry, or leave the task to a specialist workflow.
- **Low frequency, low consequence** — do not build; let individuals work as they choose.

**Table 1.** A prioritisation of task families from an inventory of recurring prompts (illustrative).

| Task family | Approximate uses per month | Consequence of a wrong output | Proposed treatment |
|---|---|---|---|
| Meeting minutes | Many | Low to moderate | Simple template, light tests |
| Consultation summaries | Several | Moderate | Template with source rule and tests |
| Vendor comparisons | Several | High | Comparison pattern, full swap test |
| Client-facing letters | Many | High | Critique entry with commitment rules |
| Contract clause review | Few | High | Reviewed entry; conduct rules set by lawyers |
| Brainstorming prompts | Many | Low | Light guidance, no fixed template |

*Illustrative figures.*

---

## Measuring Whether the Library Works

Measures should show whether the library is useful and safe, and they should not reward usage alone. A library that is used heavily but fails often is not succeeding.

- **Coverage** — the share of recurring tasks with an entry, measured against the inventory.
- **Use** — how often entries are used, and by how many teams, with the trend.
- **Failure reports** — the number and seriousness of failures reported, and how many were fixed within the agreed period.
- **Freshness** — the share of entries reviewed within their cadence.
- **Gap requests** — the number of requests for entries that do not exist, and how many were met.
- **Retirement** — the number of entries retired, and whether dependent users moved within the notice period.

> **Remember:** a rising number of failure reports can be a sign of a healthy library, if reports are being raised and fixed. A falling number can also mean that people have stopped reporting. Read the measures together.

**Figure 5.** The feedback loop that connects use, failure and gaps to the library's next release.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    U["Entries used across teams"]
    F["Failure reports<br/>with inputs attached"]
    G["Gap requests<br/>for missing tasks"]
    I["Library owner reviews<br/>the reports and gaps"]
    N["Next release<br/>fixes, new entries, retirements"]
    V["Verified on the regression set"]

    U -- "outputs checked" --> F
    U -- "unmet need" --> G
    F ==> I
    G ==> I
    I ==> N ==> V
    V -. "improved entries" .-> U

    class U core
    class F caution
    class G key
    class I key
    class N detail
    class V good
```

---

## Worked Example (illustrative): The First Release

- **Inventory.** The agency collected sixty prompts used in the past quarter, through a short survey and a review of the shared folder. Many were near-duplicates, and they fell into about a dozen task families.
- **Prioritisation.** The team placed each family by frequency and consequence, using the approximate uses per month and the consequence of a wrong output, as in Table 1.
- **Selection.** The first release included four entries: consultation summaries, vendor comparisons, meeting minutes and client letters. The contract review was kept for a specialist workflow because its consequence required lawyers to set the conduct rules.
- **Build.** Each entry was written as a pattern card and a template, with a test set of at least twelve inputs and a scope.
- **Pilot.** Two departments used the four entries for six weeks. Their failure reports led to two changes: the consultation template gained a rule for quoting sources, and the comparison pattern gained a required statement of the decision it supports.
- **Result (illustrative):** the second quarter's failure reports were fewer and more specific, and the gap log showed the next three families to build. The shared folder was archived.

> **Key point:** the first release was small on purpose. A library with four well-tested entries earns trust more quickly than one with sixty untested files.

---

## Case Study (illustrative): A Library That Stopped Growing

- **Situation:** a regional public agency built a prompt library with a generous intake rule: any team could submit an entry, and the library owner approved submissions within a week.
- **Problem:** after a year the library held over two hundred entries. Many overlapped, and users could not tell which to use. Failure reports were rarely acted on, because the owner was overwhelmed.
- **Actions:**
  1. The owner paused intake and merged duplicates, reducing the library by almost half.
  2. Each remaining entry was given a tier, an owner and a test record, and entries without an owner were marked for retirement.
  3. Intake was reopened with the stages in the intake route, and the gap log was made visible to all teams.
  4. A standing review was set up, with a rota of owners, so that the library owner did not carry every decision.
- **Result (illustrative):** the library shrank, but its searches succeeded more often, and the number of entries reviewed within their cadence rose sharply. Teams reported that they trusted the entries they found.
- **Side effects:** some teams felt their entries had been removed unfairly, and the owner had to explain the merge decisions one by one. A short note on each merge reduced the complaints.
- **Lesson:** the library's growth had been the problem, not its size. Limiting intake and assigning owners restored the trust that made the library useful.

> **Watch out:** a library that grows without a stopping rule becomes a catalogue of unmaintained files. Intake should be deliberately slower than the rate at which entries can be reviewed.

---

## Failure Modes of a Library

- **Dumping ground.** Entries are added without tests, scope or owners. The remedy is an intake route that refuses incomplete submissions.
- **Duplication.** Several entries solve the same task differently. The remedy is a duplicate check at intake and regular merging.
- **Standardisation too early.** A single template is imposed on tasks that need variation, and teams fork it. The remedy is to standardise the core and allow modules, and to measure whether teams fork.
- **Metrics that reward use.** A library rewarded for usage encourages popular entries to spread regardless of quality. The remedy is to read use together with failure reports.
- **Orphaned entries.** Entries whose owners have left continue to be used. The remedy is a rule that an entry without an owner is marked for review within a fixed period.
- **Library as authority.** Users treat an entry as correct because it is in the library. The remedy is a visible statement of scope and limits on every entry, and a reminder that outputs are still checked.
- **Security drift.** An entry includes examples with real data, or a template is changed to allow inputs it was not designed for. The remedy is the data rules applied to every entry, checked at each review.

---

## Open Questions

- **How large should a library become before its architecture needs to change?**
  - No general threshold has been established. Organisations tend to find the limit when search quality or review capacity falls.
- **How should a library represent entries that are only partly validated?**
  - A status such as provisional, with a stated scope, is one option, but it can be misread. The right representation depends on the users.
- **Can a library learn from its own failure reports automatically?**
  - Automated suggestions could be useful, but changes made without review carry a serious risk, so how much automation is appropriate is an open question.

---

## Summary

- A **prompt library** is an organised, governed collection of tested patterns and templates, with classification, catalogue records, tests, governance and feedback.
- Earlier **pattern catalogues** show the value of a common format, search by problem and explicit relationships between entries.
- The library has four layers: **discovery, entries, tests and governance**.
- **Intake** should be deliberate: duplicates are merged, incomplete submissions are returned, and approval follows the tier.
- **Composition** must be tested, because combinations of tested entries are not themselves tested.
- Entries should be built according to **frequency and consequence**, starting with a small, well-tested release.
- Measures should cover **coverage, use, failure reports, freshness and gaps**, and should be read together.
- Growth must be limited to the rate at which entries can be **reviewed**, or the library will decay into a folder.

---

## Self-Check

1. Define a prompt library and name its four layers.
2. What did the earlier pattern catalogues contribute that a prompt library should imitate?
3. Why is the relationship between entries a valuable part of a catalogue?
4. Describe the intake route and explain the purpose of the gap log.
5. A submission duplicates an existing entry but with a better wording. What should happen to it?
6. Why must combinations of entries be tested separately?
7. Explain the four quadrants of the prioritisation matrix and say what each implies.
8. In the worked example, why was the contract review kept out of the first release?
9. Name three measures of a library and explain why they should be read together.
10. A library's use is rising, but its failure reports are also rising. What would you conclude, and what would you check?
11. What is the orphaned-entry failure mode, and how would you prevent it?
12. Why might intake that is too generous harm a library more than intake that is too slow?

### Answer Key

1. A prompt library is an organised, governed collection of tested patterns and templates, with classification, catalogue records, tests, governance and feedback. The four layers are discovery, entries, tests and governance.
2. They showed that a common format, searchability by problem and explicit relationships between entries make a catalogue usable, and that a set of patterns can form a language in which larger solutions are built from smaller ones.
3. Relationships tell users how entries fit together and which combinations to avoid, which prevents errors that the text of a single entry cannot reveal.
4. A submission passes a duplicate check and a completeness check, then testing, then approval matched to its tier. The gap log records returned and declined submissions, because they show needs the library has not met.
5. It should be merged into the existing entry, with the better wording adopted, rather than published as a second entry. Duplicates create contradictory advice.
6. Each composition can behave differently from its parts. Two well-tested entries may conflict when combined, so the combination needs its own test set.
7. High frequency and high consequence: build first and carefully. High frequency and low consequence: build simply with light tests. Low frequency and high consequence: consider a single reviewed entry or a specialist workflow. Low frequency and low consequence: do not build.
8. Its consequence was high and required lawyers to set the conduct rules, which could not be completed in the first release. It was kept for a specialist workflow until the rules were available.
9. Coverage, use, failure reports, freshness and gap requests. They should be read together because use can rise while quality falls, and a fall in failure reports may mean that reporting has stopped.
10. The rise in failure reports may reflect more careful reporting, or it may reflect worse entries. Check the severity of the failures, whether they are being fixed, and whether the new use is in scope for the entries involved.
11. An orphaned entry is one whose owner has left, so it is used without anyone answering for it. The prevention is a rule that any entry without an owner is marked for review within a fixed period.
12. Generous intake fills the library with untested and duplicate entries, which destroys trust and makes searches fail. A slower intake that keeps pace with review preserves quality, and a library with fewer, trusted entries is more useful.

---

## Glossary

| Term | Meaning |
|---|---|
| Catalogue record | The standard description of an entry, including its purpose, scope, owner, version and test record |
| Composition | The combination of several entries into a single prompt or workflow |
| Coverage | The share of recurring tasks with a library entry |
| Gap log | A record of requests and submissions that show needs the library does not yet meet |
| Intake | The route by which new entries enter the library |
| Orphaned entry | An entry whose owner has left, so no one answers for it |
| Prompt library | An organised, governed collection of tested patterns and templates |
| Regression set | The tests re-run whenever an entry changes, and whenever an entry it depends on changes |
| Tag | A controlled keyword used to classify and find entries |
