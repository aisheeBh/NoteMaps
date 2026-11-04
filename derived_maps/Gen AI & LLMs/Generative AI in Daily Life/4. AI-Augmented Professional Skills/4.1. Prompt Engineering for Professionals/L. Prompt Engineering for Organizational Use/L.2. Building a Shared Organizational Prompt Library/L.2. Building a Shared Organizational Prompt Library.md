# L.2. Building a Shared Organizational Prompt Library

A bid team's prompt for turning client requirements into a compliance matrix lives in one person's notes file. A second copy sits in a shared drive under a name ending in "final_v3_USE_THIS". A third is pasted into a chat thread from last spring.

Three teams have rebuilt the same prompt, none of them knows which copy is current, and when one copy is corrected the others quietly stay wrong. A shared library is the organisation's answer to this problem, but a library is not a folder. It is a managed collection that people can find, trust and reuse, and it needs the same care as any other shared asset.

> **Definition — Prompt library (organisational):** a managed, searchable collection of prompts, each recorded with an owner, a purpose, a scope, its tested models and a status, and maintained so that people can find, judge and reuse it.

**Why it matters**

- Without a library, the same prompt is rebuilt many times, and each copy drifts from the others.
- Prompts that are only in private files cannot be reviewed, improved or retired by anyone else.
- A library gives an organisation a way to see which prompts are in use, which are stale and which carry risk.
- A library that is not maintained becomes a graveyard of plausible-looking prompts, which can be worse than having none, because people trust what they find.

---

## A Library Is an Operating Problem

Most organisations begin with a shared folder and discover the limits of that choice within months. The folder has no owner, no search by task and no way to show whether a prompt has been tested since the model changed.

- **Duplication** — the same job is solved several times in slightly different wording.
- **Drift** — copies diverge, so a fix in one place does not reach the others.
- **Invisibility** — people who would benefit from a prompt never learn it exists.
- **Orphaning** — a prompt whose author has left is still used, but nobody can say what it is for.

> **Key point:** a library's value depends less on how many prompts it holds than on how confidently a stranger can decide whether to use one.

The question of how knowledge circulates in organisations has a long history outside AI. Wenger, McDermott and Snyder (2002), in *Cultivating Communities of Practice*, argued that communities form naturally among people who work on shared problems, and that organisations can deliberately cultivate them using a set of principles. A prompt library works best when it is treated as a place where such a community contributes, rather than as a repository that someone must fill.

---

## What Goes In: Intake

Intake is the decision about what the library accepts. An open door fills the library with duplicates and abandoned drafts. A locked door leaves the best work in private files.

- **Named owner** — a person who will answer questions and keep the prompt current.
- **Stated purpose** — the task the prompt is for, and the people or processes it serves.
- **At least one test case** — a real input with the output the team expects, so that a later user can check the prompt before relying on it.
- **Declared data class** — whether the material the prompt is meant for is public, internal, personal or restricted.
- **Not a duplicate** — a check against existing entries that cover the same task.

**Figure 1.** Intake triage for a proposed library entry.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    P["Proposed entry<br/>from any author"]
    Q1{"Has a named owner<br/>and a stated purpose?"}
    Q2{"Has at least one<br/>test case?"}
    Q3{"Duplicates an existing<br/>entry for the same task?"}
    M["Merge into the<br/>existing entry"]
    A["Accept into library<br/>with status in use"]
    K["Keep as a local prompt<br/>outside the library"]
    R["Return to author<br/>with the missing items"]

    P ==> Q1
    Q1 -- "no" --> R
    Q1 -- "yes" --> Q2
    Q2 -- "no" --> R
    Q2 -- "yes" --> Q3
    Q3 -- "yes" --> M
    Q3 -- "no" --> A
    R -. "resubmitted" .-> P
    M ==> K

    class P,Q1,Q2,Q3 key
    class M accent
    class A good
    class K detail
    class R caution
```

> **Remember:** a prompt that is kept locally is not a failure. It becomes a problem only when people outside the team depend on it without knowing its status.

> **Watch out:** accepting everything is the most common error in early libraries. Each accepted entry adds a search result that someone must later judge, so acceptance should be selective.

---

## Catalogue Fields

Each entry needs a small set of fields that answer the questions a new user will ask. The fields describe the entry; they do not prescribe how the prompt itself is written.

- **Name** — describes the task, not the author or a version number.
- **Purpose and scope** — what the prompt is for, who may use it, and which tasks it is not for.
- **Owner and steward** — the person accountable for the entry, and the stewardship group that reviews it.
- **Data class** — the highest sensitivity of material the entry is meant to receive.
- **Models and settings tested** — the tools and model versions on which the test cases were run, and the date.
- **Test cases** — the reference inputs and expected outputs, or a pointer to where they are held.
- **Known limits** — the failures already recorded, so that users do not rediscover them.
- **Status** — one of a small, agreed set, such as draft, in use, under review or retired.

> **Key point:** the status field is the one that most users read first. A library in which status is always "in use" tells people nothing.

**Figure 2.** A library entry as a schematic card, with the fields a new user reads first.

![Figure 2. A library entry as a schematic card, with the fields a new user reads first](fig-L2-catalogue-entry.svg)

---

## Search and Discovery

People look for prompts by the job they need done, not by the name the author gave them. A library that indexes only names will be unused.

- **Index by task and output** — tags such as "summarise a tender", "draft a rejection letter" or "classify an incident report" match how people think.
- **Describe the output** — a short description of the output format helps people judge fit before opening the entry.
- **Show a worked example beside the prompt** — a real, redacted input and output let a user see the prompt working.
- **Show the known limits on the first screen** — a user who reads the limits first is less likely to misuse the prompt.
- **Keep the number of near-duplicates low** — a search that returns twelve similar entries forces users to guess which is right.

> **Watch out:** search quality depends on the discipline of the people who add entries. Without tags and a naming rule, the best prompt in the library may never be found.

---

## Stewardship and Curation

Stewardship is the ongoing work of keeping entries correct, current and findable. It is the cost that most libraries underestimate.

- **Stewards** — named people, usually with some protected time, who own a domain of entries and review them.
- **Review cycle** — each entry is confirmed by its owner at an interval the stewards agree, and any entry that is not confirmed is marked as under review.
- **Deduplication** — stewards merge entries that cover the same task, keeping the better tested version and redirecting users to it.
- **Retesting after change** — when a model or tool changes, the stewards decide which entries must be run again.

> **In practice:** the stewardship role should be written into job objectives or allotted time. A library with unpaid stewards usually stops being maintained within a year.

---

## Retirement

Retirement is the removal of a prompt from active use. It is the step most often skipped, and its absence is a major source of sprawl.

- **Triggers** — the task no longer exists, the tool or model it was tested on has been withdrawn, a better entry replaces it, or the owner has left and no successor has been named.
- **Method** — move the entry to an archive, mark its status, and point to any replacement.
- **Keep the record** — do not delete the entry. Past outputs may need to be explained, and an archived prompt can still show what was done at the time.

> **Watch out:** deleting a prompt removes the ability to explain outputs that were produced with it. Archive, never erase, unless a retention rule applies.

---

## Incentives to Contribute

A library grows only when contributing is easier than keeping a private copy and is recognised as useful work.

- **Make submission simple** — a short form and a clear intake route, with feedback within a stated time.
- **Credit contributors** — name the author on each entry and count contributions in recognition schemes.
- **Respond to use** — tell contributors when their entry is reused, and how it performed.
- **Avoid mandatory contribution** — a rule that every prompt must be submitted produces many thin, untested entries.

A library that treats contribution as a chore will receive chores.

**Figure 3.** The contribution loop between the people who write prompts, the stewards and the users.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000

    W["Writers<br/>submit tested prompts"]
    S["Stewards<br/>review, merge and confirm"]
    U["Users<br/>reuse and report results"]
    R["Recognition<br/>credit and feedback"]
    L["Library entries<br/>with status and limits"]

    W ==> S
    S ==> L
    L ==> U
    U -- "reports failures and results" --> S
    S -- "credits authors" --> R
    R -. "encourages more submissions" .-> W

    class W,U key
    class S core
    class R detail
    class L good
```

---

## Measuring Use

A library needs measures, but usage counts alone can mislead. A prompt that is used often may be used badly.

- **Entries in active use** — the number that have been confirmed by their owners within the agreed interval.
- **Reuse** — how often entries are used by teams other than the one that wrote them.
- **Coverage** — the share of recurring tasks in a function that have a library entry.
- **Reported failures per entry** — a rough signal of where stewardship effort is needed.
- **Time to find an entry** — measured by a short survey of users, since this is what discovery is meant to reduce.

> **Watch out:** a high usage count can reflect a prompt that is the only option, not one that works well. Pair usage with test results and reported failures before treating a popular entry as a success.

---

## Avoiding Sprawl

Sprawl is the gradual loss of control over a library's contents. It can be detected early by a few signs.

- **Near-duplicates** — several entries for the same task with different names.
- **Orphans** — entries whose owner cannot be reached or no longer works in the organisation.
- **Stale tests** — entries whose test cases were last run on a model that has since changed.
- **Unclear status** — entries that are "in use" without any confirmation in the review cycle.

The remedies are procedural: merge duplicates, reassign orphans, retest stale entries and move unconfirmed entries to under review. None of these needs new technology, but each needs a named person.

**Figure 4.** One prompt's copies before and after they are merged into a managed library entry.

![Figure 4. One prompt's copies before and after they are merged into a managed library entry](fig-L2-sprawl-before-after.svg)

**Figure 5.** The lifecycle of a library entry, from draft to retirement.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
stateDiagram-v2
    state "Draft" as D
    state "In use" as U
    state "Under review" as R
    state "Retired and archived" as X
    [*] --> D
    D --> U : accepted at intake
    U --> R : owner not confirmed or test stale
    R --> U : confirmed and retested
    R --> X : no owner or replaced
    U --> X : task withdrawn or replaced
    X --> [*]
```

---

## Worked Example (illustrative): Three Copies of One Prompt

- **Situation:** three teams in a professional services firm each keep a prompt that drafts a first reply to a client's request for a proposal change.
- **Step 1 — compare the copies:** the three versions differ in tone instructions, in the list of fee rules and in one missing constraint about confidential rates.
- **Step 2 — decide the owner:** the commercial team's contracts steward is named owner, because the fee rules are its responsibility.
- **Step 3 — build the test set:** the stewards collect six past requests, including two that involved confidential rates and one with an ambiguous scope change.
- **Step 4 — run each copy:** only the version with the confidential-rate constraint keeps those rates out of the draft in every test case.
- **Step 5 — merge and retire:** the strongest version is accepted as the single entry. The two other copies are archived with a pointer to it.
- **Conclusion:** the library now holds one tested prompt for the task, with a named owner and a recorded test set. The other copies are archived, not deleted, so that drafts produced from them can still be explained.

> **Example:** the entry's status reads "in use", its owner is the contracts steward, its data class is "confidential", and its last test date falls within the agreed review interval.

---

## Case Study (illustrative): A Library for Thornbury Engineering Consultancy

- **Situation:** Thornbury Engineering Consultancy (illustrative) is a firm of about 900 staff, with bid teams in four regions. Each bid team had developed its own prompts for summarising client requirements and drafting compliance tables.
- **Problem:**
  - The same requirement summary was produced in four different forms, so bid reviewers could not compare them.
  - A compliance-table prompt that omitted a standard clause had been copied into two regions before anyone noticed.
  - New bid staff could not find any prompt without asking a colleague by name.
- **Diagnosis:**
  - Ownership was informal, so nobody was responsible for fixing shared errors.
  - No test cases existed, so copies could not be compared on evidence.
  - Searching was by author rather than by task.
- **Actions:**
  1. A library was set up with an intake form that required an owner, a purpose, two test cases and a declared data class.
  2. Four bid-team leads were named as stewards, each with two days a month allotted to the role.
  3. The two most-copied prompts were tested against twelve past bids and rebuilt as single entries.
  4. Entries were indexed by task, such as "summarise requirements" and "build compliance table", and each entry showed a redacted worked example.
  5. A quarterly review cycle was introduced, and unconfirmed entries moved to under review.
- **Result (illustrative):** within two quarters, the number of distinct requirement-summary prompts in use fell from four to one, and new staff reported finding the right entry without asking a colleague.
- **Side effects / caveats:** the stewards' time was a real cost, and some bid leads initially kept private copies. The firm had to decide which private copies were allowed to remain.
- **Lesson:** the library worked because it had owners, tests and a review cycle. Storage was the least important part of it.

---

## Open Questions

- **How should a library balance one tested prompt per task against local variation?**
  - Teams with different clients, rules or risks may need variants. Where to draw the line between a legitimate variant and an unmanaged copy is not settled.
- **What is the right review interval for entries?**
  - Shorter intervals catch stale entries sooner but cost stewardship time. Evidence on the trade-off across organisations is limited.
- **Can usage measures show that a library improves work?**
  - Counts of use are easy to collect, but they do not show quality. Linking library use to outcomes remains difficult.

---

## Summary

- A **prompt library** is a managed, searchable collection, not a shared folder; each entry needs an owner, a purpose and a status.
- **Intake** should be selective, requiring an owner, a stated purpose, test cases and a declared data class.
- **Catalogue fields** answer a new user's questions; the status field is the one most users read first.
- **Search** works by task and output, and it shows worked examples and known limits beside each entry.
- **Stewardship** is continuing work that needs named people and protected time.
- **Retirement** is necessary to prevent sprawl; entries should be archived, not erased, so that past outputs can be explained.
- **Contribution** grows when submitting is simple, credited and responded to, and when it is not mandatory.
- **Usage counts** must be paired with test results and reported failures before they are read as success.
- Sprawl is detected through near-duplicates, orphans, stale tests and unclear status, and each has a procedural remedy.

---

## Self-Check

1. Define a prompt library and explain why it is more than a shared folder.
2. Name four symptoms of a library without an operating model, and say why each one matters.
3. What minimum information should an entry carry before it is accepted, and why is a test case included?
4. Why should the status field be read first by a new user?
5. A prompt is accurate but its name is "Bid summary FINAL 2". Explain what is wrong with the name and propose a better one.
6. What is the difference between archiving and deleting a retired entry, and when does the difference matter?
7. Why might a rule that every prompt must be submitted lower the quality of a library?
8. A popular entry has many uses but a steadily rising number of reported failures. What should the stewards do, and why is usage alone insufficient?
9. Describe how stewardship can be funded so that it does not depend on goodwill.
10. Two teams want different variants of the same prompt because their clients have different rules. Propose a way to keep a single managed entry while allowing legitimate variation.
11. What signs would tell a library owner that sprawl has begun?
12. Explain how Wenger and colleagues' view of communities relates to contribution to a prompt library.

### Answer Key

1. A prompt library is a managed, searchable collection in which each entry has an owner, purpose, scope, tested models and status. A shared folder lacks these, so a stranger cannot tell whether a prompt is trusted, current or fit for their material.
2. Duplication (the same job solved several times); drift (copies diverge after fixes); invisibility (people do not find prompts that would help them); orphaning (prompts used without an owner). Each leads to repeated effort, inconsistent results or unmanaged risk.
3. An owner, a stated purpose, at least one test case, a declared data class and a check against duplicates. The test case lets a later user verify the prompt before relying on it, which a description alone cannot do.
4. The status shows whether an entry is in use, under review or retired. Without it, every entry looks equally trustworthy, and a user cannot tell whether the prompt has been confirmed recently.
5. The name describes the author's file rather than the task and gives no sense of the version's standing. A better name describes the task and output, such as "summarise bid requirements into a checklist of mandatory items".
6. Archiving keeps the entry and its record out of active use, so past outputs can still be explained. Deleting removes that record. The difference matters when a past output is questioned, and when a retention rule applies.
7. A mandatory rule produces many thin, untested submissions, because people submit to comply rather than to share work that has been tested. The library then fills with entries that nobody trusts.
8. The stewards should review the failures, retest the entry, and either repair it, mark it under review or retire it. Usage can be high because the prompt is the only option, so usage does not show that the prompt works.
9. Allot protected time to named stewards, write the role into objectives, and report the stewardship effort alongside the library's use. Without these, stewardship depends on people's spare time.
10. Keep one managed entry with a defined core and a set of named variants, each with its own test cases and owner. The variant records what differs and why, so that the core does not fork silently.
11. Near-duplicates for the same task, orphaned entries with no reachable owner, entries whose tests predate a model change, and entries marked in use without any recent confirmation.
12. Contribution depends on whether contributors see a return for the effort. Credit for shared entries, feedback on their use and visible reuse are the practical levers that give contributors that return.

---

## Glossary

| Term | Meaning |
|---|---|
| Archive | Moving a retired entry out of active use while keeping its record. |
| Catalogue field | A standard piece of information recorded for each library entry. |
| Intake | The process that decides whether a proposed prompt is accepted into a library. |
| Near-duplicate | Two or more entries that cover the same task with small differences. |
| Orphan | A library entry whose owner cannot be reached or no longer holds the role. |
| Prompt library | A managed, searchable collection of prompts, each with an owner, purpose, scope and status. |
| Sprawl | The gradual loss of control over a library's contents through duplication, orphaning and staleness. |
| Steward | A named person who keeps a domain of library entries correct, current and findable. |
| Status | The recorded state of an entry, such as draft, in use, under review or retired. |
