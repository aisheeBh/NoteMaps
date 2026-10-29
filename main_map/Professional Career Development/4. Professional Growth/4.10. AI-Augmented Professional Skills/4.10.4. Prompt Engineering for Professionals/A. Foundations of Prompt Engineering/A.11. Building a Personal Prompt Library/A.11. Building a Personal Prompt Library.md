# A.11. Building a Personal Prompt Library

An analyst who has used AI tools for a year finds that she has written the same kind of request dozens of times. Some of the best versions are buried in old chat histories, a few are in a notebook, and one is only in her memory. When a colleague asks how she gets reliable summaries of quarterly results, she cannot say which version she used or why it works.

A personal prompt library solves this problem: a small, organised, tested collection of the prompts that have proved their worth, each recorded well enough to be reused.

> **Definition — Prompt library:** an organised collection of prompts, each stored with its purpose, conditions, tested inputs and known limits, so that it can be found, reused and maintained.

> **Definition — Library entry:** one prompt together with the information needed to use it correctly: what it is for, when it should not be used, an example input and output, and its version history.

**Why it matters**

- Repeated tasks are where prompt work pays off most. A library turns one good result into a dependable method for the next one.
- Good prompts are often lost because they are stored in conversation histories that cannot be searched by purpose.
- A library forces the writer to state the purpose and the limits of a prompt, which improves the prompt itself.
- A personal library is also the foundation of any shared library a team may build later, because the same disciplines apply.

---

## What Belongs in a Library

Not every prompt deserves an entry. A prompt is worth keeping when it is used more than occasionally, when its result matters, or when it took effort to get right.

- **Recurring tasks** — weekly summaries, meeting notes in a fixed form, standard email replies with the right tone.
- **Tasks with a costly error** — anything whose wrong output would cause a decision or a cost.
- **Hard-won prompts** — a prompt that took several revisions to work, and whose lessons would otherwise be lost.
- **Prompts for others** — a prompt that a colleague or client will use and that must be trusted.

> **Watch out:** a library that holds every prompt ever written becomes a second chat history. Keep entries that are tested, used and still relevant, and remove the rest.

---

## The Anatomy of an Entry

A library entry should hold enough that a reader who did not write the prompt can use it safely.

1. **Name and task** — a short title that names the task, such as "weekly customer-complaint themes".
2. **Purpose** — the decision or reader the output serves.
3. **When not to use it** — the situations in which the prompt is unsuitable.
4. **Prompt text** — the exact wording, with any placeholders marked clearly.
5. **Example input and output** — one short, anonymised pair that shows the expected form.
6. **Conditions** — the tool and model used, and the settings where they matter.
7. **Known limits** — the failures found, with what to check when using the prompt.
8. **Version and date** — a version number and the date of the last test.

**Figure 1.** The sections of a library entry and the question each answers.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    E["Library entry"]
    N["Name and task<br/>what is this for"]
    P["Purpose and<br/>when not to use it"]
    T["Prompt text<br/>exact wording"]
    X["Example input and output<br/>anonymised"]
    C["Conditions<br/>tool, model, settings"]
    L["Known limits<br/>what to check"]
    V["Version and date<br/>last test"]

    E ==> N
    E ==> P
    E ==> T
    E ==> X
    E ==> C
    E ==> L
    E ==> V

    class E core
    class N,P key
    class T key
    class X detail
    class C accent
    class L caution
    class V good
```

---

## Organising the Library

- **Organise by task, not by tool.** Tools change; the tasks an analyst performs change less often. A folder for "reporting" or "client communication" outlasts any particular product.
- **Use a consistent name.** A name that starts with the task and then the output, such as "summary, quarterly results", can be found by search.
- **Tag by risk.** Mark each entry by the cost of an error, so that the entries requiring the most checking are visible.
- **Keep one home.** A single library, in one place that is backed up, is easier to maintain than copies in several places.

**Figure 2.** A library arranged by task, with entries marked by the cost of an error (illustrative).

![Figure 2. A library arranged by task, with entries marked by the cost of an error (illustrative)](fig-A11-library-shelves.svg)

---

## Adding an Entry

Before an entry is added, two questions must be answered. The first is whether the prompt works. The second is whether it can be stored.

- **Test it.** Run the prompt on several inputs, including one awkward case, and record the results.
- **Check the data.** Remove identifying details from the example input and the test material, and confirm that the material may be kept in the library at all.
- **Write the limits.** Record at least one thing the prompt gets wrong, if one has been found. An entry with no limits is usually an entry that has not been tested.

**Figure 3.** The check that must be passed before any entry enters the library.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    A["Candidate prompt"]
    T{"Does it work on several inputs,<br/>including an awkward one?"}
    D{"Is the example and test material<br/>free of identifying detail?"}
    S{"Is storing it permitted<br/>for this data class?"}
    L{"Are known limits written down?"}
    IN["Add the entry"]
    RW["Revise or remove the prompt"]
    NS["Do not store the material"]

    A ==> T
    T -- "no" --> RW
    T -- "yes" --> D
    D -- "no" --> NS
    D -- "yes" --> S
    S -- "no" --> NS
    S -- "yes" --> L
    L -- "no" --> RW
    L -- "yes" --> IN

    class A core
    class T,D,S,L key
    class IN good
    class RW detail
    class NS caution
```

---

## Maintaining the Library

A library decays unless it is maintained. Each entry needs an owner, which for a personal library is the user, and a review habit.

- **Re-test on change.** When the tool or model changes, re-run the entries for high-risk tasks.
- **Review at intervals.** A schedule, such as a quarterly review of the entries used most, keeps them current.
- **Retire deliberately.** An entry for a task that no longer exists should be removed, with a note of its replacement if any.
- **Update the limits.** Each new failure is added to the known limits, so that the library gets better rather than merely bigger.

**Figure 4.** The life of a library entry, from addition through review to retirement.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    AD["Added after testing"]
    US["In regular use"]
    RV["Scheduled review"]
    RT["Re-test after a tool<br/>or model change"]
    UP["Limits and version updated"]
    RM["Retired with a note<br/>of its replacement"]

    AD ==> US ==> RV
    RV -- "still works" --> US
    RV -- "changed" --> RT ==> UP ==> US
    RV -- "task gone" --> RM

    class AD good
    class US core
    class RV key
    class RT accent
    class UP key
    class RM caution
```

---

## Reusing an Entry With Placeholders

A library entry can be reused for a new case by replacing a small number of clearly marked placeholders, such as the name of the client or the period covered. The placeholders must be filled deliberately, and the rest of the text left unchanged, so that the entry still means what its tests show.

> **Example:** a placeholder "[PERIOD]" in a quarterly-summary entry is replaced by "the quarter ended 30 June". Nothing else in the text is altered, and the entry's test results still apply.

> **Watch out:** changing the substance of an entry while reusing its name makes its recorded results misleading. A materially changed prompt is a new entry or a new version.

---

## Worked Example (Illustrative): A Library for a Consultant

**Situation:** a management consultant spends much of her week turning interview notes into findings, writing status updates and drafting client emails.

- **Initial state:** prompts were scattered across chat histories and one notebook; none had a purpose or limits recorded.
- **Selection:** she kept four entries: interview-note themes, status update, client follow-up email and a weekly findings table.
- **Testing:** each was run on six of her own past examples, anonymised, including one with a difficult client tone.
- **Recording:** the interview-note entry recorded a limit: it sometimes merged two themes that the notes kept separate.
- **Review:** after a tool update, the status-update entry was re-tested and found to add an unrequested heading; the entry was revised to version 2.
- **Result:** she could find the right entry in seconds, and a colleague who used the findings table produced consistent outputs without a briefing.

> **Example:** the library replaced memory and scrolling with a short set of tested, dated and bounded prompts.

> **Remember:** a library is valuable only if its entries are tested, bounded and kept current.

**Figure 5.** Entries in a personal library by task category (illustrative counts).

![Figure 5. Entries in a personal library by task category (illustrative counts)](fig-A11-category-counts.svg)

---

## Sharing an Entry With a Colleague

- **Share the entry, not the chat history.** The purpose, conditions, limits and version are what the colleague needs. A raw conversation contains detours and private material that do not belong in a shared record.
- **Remove what should not travel.** Example inputs with personal or confidential detail must be anonymised or replaced, and the data class must allow the colleague's tool.
- **Check the conditions.** An entry tested on one tool may not behave the same on another. The colleague should confirm the tool and settings before relying on the recorded results.
- **Ask for failures back.** A shared entry improves when its user reports the cases it gets wrong, and those reports become new limits.

## Growing the Library Safely

- **Start small.** Five well-tested entries are more useful than fifty untested ones.
- **Add only what is used.** An entry used several times in a month earns its place; one written for a single project may not.
- **Review after a month.** A short review shows which entries are used, which need revision and which should be retired.
- **Avoid a library nobody maintains.** A collection that grows faster than it is reviewed becomes a second chat history with a folder name.

## Reviewing the Library Over Time

A library's value changes as its tools, tasks and standards change, so its review needs a few fixed questions.

- **Is the entry still used?** An entry with no use for several months is a candidate for retirement, not for silent neglect.
- **Does the entry still work?** Re-running a recent test on the current tool shows whether the recorded results still hold.
- **Has the standard changed?** A new expectation from a manager, a client or a regulator may make an old entry inadequate even if its output looks the same.
- **Have new limits appeared?** Failures noticed during use should be recorded as limits, with the input that caused them, so that the next user knows what to check.

Keeping the review short matters more than making it thorough. A ten-minute monthly look at the most used entries is more likely to happen than a quarterly audit of everything.

## Common Mistakes When Building a Library

- **Storing without testing.** Entries are added because they were written with care, not because they were shown to work.
- **Keeping the conversation.** The whole chat is saved, including detours, so that the useful part is hard to find.
- **Omitting the limits.** The entry reads as complete, and the first failure is discovered by a colleague instead of by the record.
- **Mixing tasks.** Entries for different kinds of work sit together, so that a prompt is reused for a case it was never tested on.
- **Duplicating entries.** Several near-identical versions accumulate, and no one knows which is current. A single entry with a version history is easier to trust.

## Open Questions

- **How should a personal library be shared without losing its records?**
  - Sharing invites reuse, but the conditions and limits must travel with each entry. Practices for doing so are still forming.
- **How often should entries be re-tested?**
  - A schedule based on risk is sensible, but the right interval depends on how often tools change and on the cost of an error.
- **Who is responsible for a library entry used by others?**
  - Personal responsibility is clear for one's own library; it is less clear when someone else relies on an entry.

---

## Summary

- A **prompt library** is an organised collection of prompts, each stored as an **entry** with its purpose, conditions, example, limits and version.
- Keep recurring, costly and hard-won prompts; remove those that are untested or no longer used.
- Organise by task rather than by tool, name entries consistently and mark them by the cost of an error.
- Before adding an entry, test it on several inputs, remove identifying detail, confirm that storage is permitted and write its limits.
- Maintain entries by re-testing after tool or model changes, reviewing on a schedule and retiring deliberately.
- Reuse an entry by filling clearly marked placeholders, and treat a substantive change as a new version.

---

## Self-Check

1. Define a prompt library and a library entry. What separates a library from a chat history?
2. Name four kinds of prompt that deserve an entry, and explain why each does.
3. List the eight sections of an entry and identify which one most often prevents misuse.
4. Why should entries be organised by task rather than by tool?
5. What three checks must be passed before an entry is added?
6. Why is a prompt that has no recorded limits probably untested?
7. Describe when an entry should be re-tested, and what the re-test should compare against.
8. What is the risk of filling placeholders carelessly?
9. In the consultant case, what did the review after a tool update reveal, and what was done?
10. A colleague wants to store a prompt with a client's name in the example input so that it is "realistic". What should you advise?
11. How would you decide that an entry should be retired rather than revised?
12. What would make a personal library valuable to a team, and what would make it a liability?

### Answer Key

1. A prompt library is an organised collection of prompts, each stored as an entry with its purpose, conditions, tested inputs and limits. A chat history records conversations in order; a library organises tested prompts by task so that they can be found and reused.
2. Recurring tasks, because repeated use multiplies the value of a good prompt; tasks with costly errors, because they need known limits; hard-won prompts, because their lessons would otherwise be lost; and prompts for others, because they must be trusted.
3. Name and task, purpose, when not to use it, prompt text, example input and output, conditions, known limits, version and date. The "when not to use it" section most often prevents misuse, because it marks the situations the prompt was never tested for.
4. Tasks change less often than tools, so a task-based organisation remains useful when a product is replaced.
5. The entry must work on several inputs including an awkward one; the example and test material must be free of identifying detail; and storing the material must be permitted for its data class. The limits must also be written down, as a final check.
6. Every prompt has some limits, and an entry that records none has usually not been tested on enough inputs to reveal them.
7. When the tool or model changes, or on a scheduled review. The re-test compares current results with the results recorded when the entry was last tested.
8. A careless fill can change the substance of the request, so the tested behaviour no longer applies to the new case.
9. The status-update entry added an unrequested heading. It was re-tested and revised to version 2 with the change recorded.
10. Advise against it. Use an anonymised or invented client name in the example, and check that the material is permitted in the library at all.
11. Retire an entry when its task no longer exists or when re-testing shows it cannot be made to work reliably. Revise it when a limit can be addressed by a change that is then tested.
12. Shared records of conditions, tests and limits would make it valuable; uncontrolled copies, untested entries and sensitive material in examples would make it a liability.

---

## Glossary

| Term | Meaning |
|---|---|
| Library entry | One prompt with the information needed to use it correctly. |
| Placeholder | A clearly marked gap in a prompt text that is filled for a new case. |
| Prompt library | An organised, tested and maintained collection of prompts. |
| Retirement | The deliberate removal of an entry, with a note of its replacement. |
| Scheduled review | A planned re-examination of entries, usually by risk or frequency of use. |
| Known limits | Failures or weaknesses recorded for an entry, with what to check. |
