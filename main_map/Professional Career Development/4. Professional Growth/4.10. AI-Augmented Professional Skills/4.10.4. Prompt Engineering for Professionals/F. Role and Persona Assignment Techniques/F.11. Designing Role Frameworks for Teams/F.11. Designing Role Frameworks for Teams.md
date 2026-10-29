# F.11. Designing Role Frameworks for Teams

An insurer's claims department has forty staff, and most of them have written their own role for the AI model. One role, "claims reviewer", has been edited by six people, and no two versions set the same standard for what a reply must contain.

A letter drafted on Monday follows different rules from one drafted on Friday, and nobody can say which version was approved (illustrative). A role framework is the team's answer: a shared, governed catalogue in which a role means the same thing wherever it is used.

> **Definition — Role framework:** a governed set of roles that a team shares. Each role has a recorded purpose, reader, standard, scope, limits, owner, version and test evidence, and it changes only through an agreed process.

> **Definition — Role record:** the structured entry for one role in a framework, holding every field needed to use, review and retire it.

**Why it matters**

- A role changes the output of everyone who uses it. An unmanaged role spreads its faults as widely as its benefits.
- Individual roles drift. Small edits accumulate, and the reason for each one is lost.
- A role without an owner outlives the person who understood its limits.
- A shared catalogue lets a team learn: a failure found in one place can be fixed for everyone.

---

## What a Role Record Contains

### Fields that make a role usable

- **Identifier:** a stable code that never changes, such as a short prefix, a function and a number.
- **Display name:** a readable title. It may change; the identifier may not.
- **Purpose:** the job the role does, in one sentence.
- **Position and reader:** the professional function it represents and who receives the output.
- **Standard:** what a good output contains for that reader.
- **Scope:** the tasks and inputs the role is for.
- **Limits:** tasks the role must not be used for, and decisions it must not make.
- **Permitted data:** the data classes the role may receive, as set by the team's own rules.
- **Owner and reviewer:** named people, not teams alone.
- **Version and tested models:** the version number and the model versions it was tested on.
- **Test evidence:** where the test inputs, criteria and results are kept.
- **Known failure cases:** the inputs on which the role has been seen to fail.
- **Review date and retirement conditions:** when the role must be re-examined, and what makes it obsolete.

**Figure 1.** The fields of a role record, grouped by what they govern.

![Figure 1. The fields of a role record, grouped by what they govern](fig-F11-role-record.svg)

### Why some fields carry more weight

- **Scope and limits** carry most of the risk. They are the fields users most often leave out, and the fields a reviewer most needs to see.
- **Known failure cases** make a role safer. A user who knows where a role fails checks those places first.
- **Test evidence** turns a role from an opinion into a claim that others can re-check.

> **Watch out:** a record that holds a purpose and a standard but no limits invites users to apply the role to tasks the owner never considered.

---

## Naming, Versioning and Review

### Naming

- Name roles for the function and the reader, not for the person who wrote them.
- Keep identifiers stable. Display names can be improved freely, but identifiers are what prompts and workflows refer to, so renaming one breaks every reference to it.
- Avoid titles that promise a standard the record does not define, such as "expert" or "specialist". A title is not a standard.
- Avoid identity labels that are not the subject of the task. A professional function is a safer basis for a role than a demographic identity, because an identity can carry stereotypes into the output and is hard to test for.

### Versioning

- A **major** change alters the standard, scope or limits of a role. A **minor** change alters wording that is meant to keep the same behaviour. A **fix** corrects an error without changing intended behaviour.
- Every version carries its own test evidence. A change of wording is a change of behaviour until it has been tested.
- Keep earlier versions available so that past outputs can be reproduced. Deprecate a version rather than delete it.
- Record the model each version was tested on. A model change is a reason to re-test a role even when its text is unchanged.

**Figure 2.** Routing a proposed change to the right level of review.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    P["Proposed change<br/>to a role"]
    Q1{"Does it change the standard,<br/>scope or limits?"}
    Q2{"Does it change what<br/>readers receive?"}
    F["Fix or minor change:<br/>owner review, then retest"]
    M["Major change:<br/>peer review, full retest"]
    O["Organisational role:<br/>risk and data review, then approval"]
    N["New role:<br/>a new identifier, not an edit"]
    D["Deprecate the old version<br/>and record the reason"]

    P ==> Q1
    Q1 -- "no" --> F
    Q1 -- "yes" --> Q2
    Q2 -- "yes" --> M
    Q2 -- "no" --> F
    M ==> O
    M -.-> N
    O ==> D

    class P core
    class Q1,Q2 key
    class F detail
    class M accent
    class O good
    class N caution
    class D key
```

### Review

- Every change has a reviewer who is not its author.
- The reviewer checks the proposed text against the recorded standard, scope and limits, and compares before-and-after test results.
- A change that alters what readers receive needs the agreement of the reader's owner.
- A review that asks only whether the text reads well is a style review. It must also ask whether the standard is still met and whether any new input is now accepted.

> **Watch out:** an edit that looks minor can widen scope without anyone deciding to. A new sentence that permits a new kind of request is a scope change, whatever its length.

---

## Who May Create or Change a Role

### Matching the review to the reach

- Two things decide how much control a role needs: how many people it reaches, and how costly a faulty output would be.
- A role used once by its author carries little risk. A role used across a department for letters to customers carries a great deal.

**Figure 3.** Matching the level of control to the reach and cost of a role (schematic placement).

![Figure 3. Matching the level of control to the reach and cost of a role (schematic placement)](fig-F11-control-matrix.svg)

### Three tiers of role

- **Personal roles** are for one person's experiments. They are not used for outputs that reach other people, and they stay out of the shared catalogue.
- **Team roles** are shared within one team. They have a named owner, a peer reviewer and a test set before release.
- **Organisational roles** are used across teams or in work that reaches customers or the public. They have a named accountable manager, review by data protection and risk specialists, and formal approval before release.

### Separation of duties

- For organisational roles, the author, reviewer and approver should be different people.
- Edits to a published role go through a proposed copy. The published version does not change in place.
- When an owner leaves or changes function, the role is reassigned or retired within a set period.

> **Watch out:** a role with no owner is not neutral. It keeps producing output whose standard nobody can defend, and it is often the role that customers see.

---

## Connecting Roles to Shared Work

### Roles and prompt libraries

- A prompt library holds complete prompts. A role is one reusable part of them.
- A prompt should refer to a role by identifier and version, not copy its text. Copies create silent forks: a later correction does not reach them, and nobody can tell which copy is current.
- Keep a dependency list showing which prompts and workflows use which role version, so that an owner can see who a change will affect.

### Roles and governance

- Governance sets the rules a role must respect: the data it may receive, any disclosure it requires, and who may approve it.
- The record should carry these rules as fields, so that they travel with the role wherever it is used.
- Governance controls the catalogue. It does not replace the role's own test evidence.

### Roles and evaluation

- Each role carries the test inputs, criteria and results it was judged on, so that a later change can be re-tested against the same inputs.
- A role without a written standard cannot be evaluated at all. The standard in the record is therefore the link between the catalogue and any test.

**Figure 4.** The connections a role has to the rest of a team's work, at framework level.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    R["Role record<br/>identifier, version, standard"]
    L["Prompt library<br/>refers to role by identifier"]
    W["Workflows<br/>use a specific role version"]
    G["Governance rules<br/>data, disclosure, approval"]
    E["Test set and results<br/>kept with the role"]
    D["Dependency list<br/>who is affected by a change"]

    R ==> L
    L ==> W
    G -- "fields travel with the role" --> R
    R ==> E
    R -.-> D
    D -.-> W

    class R core
    class L,W key
    class G good
    class E detail
    class D accent
```

---

## Training People to Use Roles Well

### What users need to know

- Read the role record before using it: its purpose, scope, limits and known failure cases.
- Choose from the catalogue rather than writing a new role for each task. A new role is a proposal, not a personal habit.
- Report failures to the owner with the input and the output. A catalogue improves only if failures travel back to the people who can change the role.
- Recognise when a role should not be used: where the task depends on facts the role cannot supply, or where a decision about a person is involved.

### How to teach the framework

- Teach with the role record itself, not with general claims that expertise can be summoned by a title.
- Training should include cases in which a request falls just outside a role's limits, and learners identify where the role stops and what to do next.
- Competence is shown by correct choice of role and by timely reporting, not by the cleverness of the roles a person writes.

**Figure 5.** The lifecycle of a role, from proposal to retirement, which every user should understand.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    A["Propose<br/>record with purpose and limits"]
    B["Review<br/>peer or risk review"]
    C["Test<br/>on the fixed test set"]
    D["Approve and publish<br/>a stable identifier"]
    E["Use and report<br/>failures to the owner"]
    F["Review on schedule<br/>or after a model change"]
    G["Retire<br/>keep the record"]

    A ==> B ==> C ==> D ==> E
    E ==> F
    F -- "still meets standard" --> E
    F -- "fails or obsolete" --> G

    class A key
    class B,C key
    class D good
    class E detail
    class F accent
    class G caution
```

### Study card — Cemri and colleagues (2025), "Why Do Multi-Agent LLM Systems Fail?" (arXiv)

- *Checked against the arXiv abstract and a published summary.*
- **Design:** the authors analysed annotated traces from several multi-agent frameworks across many tasks, and built a taxonomy of the ways those systems failed.
- **Finding:** the failure modes fall into three categories: specification issues, inter-agent misalignment and task verification. The authors argue that many failures stem from system design, not only from the limits of the underlying models.
- **Significance for a team:** unclear role specifications are one category of failure. A record that states scope, limits and standard addresses that category directly.
- **Caveat:** the study concerns systems of several agents working together. Applying its categories to a single-user catalogue is an inference, not a finding.

---

## Case Study (illustrative): Rebuilding a Claims Team's Roles

### Case study (illustrative): one insurer, forty roles

- **Situation:** a claims department of forty staff used an AI model to draft customer letters and to summarise claim files. Each person kept personal role texts.
- **Problem:**
  - Letters on the same kind of claim differed in standard, length and what they included.
  - A letter that omitted the next step for a customer was sent after a manager assumed the role had checked it.
  - Nobody could say which role text had been approved, because none had.
- **Diagnosis:**
  - no shared record existed, so no role had a defined scope, limit or owner;
  - edits accumulated in individual copies;
  - roles had been tested by their authors, on their own inputs.
- **Actions:**
  1. Froze new personal roles for customer-facing work and consolidated forty texts into nine team roles, each with a record.
  2. Named an owner and a reviewer for each role, and set a rule that the owner could not approve their own changes.
  3. Built a fixed test set per role from past claims, with written criteria, and kept the results in the record.
  4. Replaced copied role text in the prompt library with identifiers and versions, and kept a dependency list.
  5. Ran a one-hour session for each team on reading the record, choosing a role, and reporting a failure.
- **Result (illustrative):** the letters on the same type of claim became consistent in standard, and each role had a named person to whom failures were reported. The consolidated roles were slower to write at first, and two teams found that the nine roles did not fit their work, so they added three.
- **Side effects / caveats:** the freeze slowed a few urgent requests, and the test sets reflected past claims, so new types of claim needed new tests.
- **Lesson:** consistency came from the record and the owner, not from better wording. Consolidation without owners would have recreated the problem.

---

## Open Questions

- **How many roles can a team keep under review before the catalogue goes stale?**
  - No established rule links team size or change rate to a safe review load.
- **Do version numbers track behaviour reliably across model updates?**
  - A role can change behaviour when the model changes, even when its text does not. Methods for detecting such changes early are still developing.
- **Who should own a role that serves several functions?**
  - Shared ownership risks no one acting; single ownership risks one function's view of the standard dominating others.
- **Does a shared catalogue reduce drift in practice?**
  - Teams report fewer conflicting versions, but controlled evidence on drift in professional work is limited.

---

## Summary

- A **role framework** is a governed, shared catalogue in which each **role record** holds purpose, reader, standard, scope, limits, owner, version and test evidence.
- **Scope and limits** carry most of the risk and are often the fields left out. **Known failure cases** make a role safer to use.
- Use **stable identifiers** and readable names. Identifiers are what prompts and workflows refer to, so they must not change.
- Version a role by the **kind of change**: major for standard, scope or limits; minor for wording; fix for errors. Every version is tested, and a model change is a reason to re-test.
- Review every change with a reviewer who is not its author, against the recorded standard, scope and limits.
- Match the level of control to the **reach and cost** of a role. Personal, team and organisational roles need different owners, reviewers and approvers.
- Prompts should **refer to** roles by identifier and version, not copy them. Keep a **dependency list** so that changes can be traced.
- Governance rules travel with the role as fields. The role's own test evidence remains its proof of fitness.
- Train people to choose from the catalogue, read the record, recognise when a role stops, and report failures to the owner.
- A role with no owner keeps producing output that nobody can defend.

---

## Self-Check

1. Define a role framework and a role record. How do they differ?
2. Name five fields of a role record and say which risk each one controls.
3. Why are scope and limits often the most important fields, and why are they often left out?
4. What is the difference between a major, a minor and a fix change to a role, and which requires a full retest?
5. Why should a stable identifier be kept even when the display name changes?
6. Why is a role titled "expert" a weak record, even if the text beneath it is detailed?
7. In the decision path for a proposed change, what question separates a change that needs peer review from one that is a simple fix?
8. Why should the author of a change not be its reviewer for an organisational role?
9. A prompt library copies a role's text into forty prompts. What problems follow when the role is later corrected?
10. Why does a model update call for a re-test even when a role's text has not changed?
11. Explain how governance and test evidence play different parts in a role record.
12. Cemri and colleagues (2025) describe specification issues as one category of failure. What does a role record do about that category, and what limitation applies to carrying the finding over to single-user catalogues?
13. In the insurer case, why did consolidating forty texts into nine roles not by itself fix the problem?
14. A colleague proposes a role that will draft letters to customers, and says that because it is a small wording change, it needs no review. What would you ask?

### Answer Key

1. A role framework is the governed catalogue a team shares, with changes made through an agreed process. A role record is the structured entry for one role within it. The framework is the whole system; the record is one unit of it.
2. Any five of: identifier (stable reference for prompts), purpose (what the job is), standard (what a good output contains), scope (what inputs the role is for), limits (what it must not do), owner (accountability for changes), version and tested models (what behaviour was checked), test evidence (proof), known failure cases (where to check first), and review date (when it must be re-examined).
3. They define where the role may be used and where it must not be. Without them, users apply the role to tasks the owner never considered, which is where most avoidable errors come from. Users leave them out because they seem obvious to the author.
4. A major change alters standard, scope or limits and needs peer review and a full retest. A minor change alters wording meant to keep behaviour the same and needs owner review and retesting. A fix corrects an error without intended change. Only major changes require a full retest by default, though any change that alters behaviour must be tested.
5. Prompts and workflows refer to the identifier. Changing it breaks those references and makes it hard to see which outputs used which version. The display name is cosmetic and can change freely.
6. The title promises a standard that the record does not define. A detailed text does not help if the standard, reader and limits are not stated as fields that can be checked.
7. Whether the change alters the standard, scope or limits. If it does, it is a major change and needs peer review and a full retest. If it changes only wording that keeps the same behaviour, it is a minor change or fix.
8. Separation prevents a single person from approving work they have shaped. For customer-facing or consequential roles, a second and independent view is the only check that does not depend on the author's assumptions.
9. Each copy becomes a silent fork. The correction does not reach the copies, and nobody can tell which copies are current. The fix is to refer to the role by identifier and version, and to keep a dependency list.
10. A model change can alter how the same text is interpreted, so behaviour may shift without any edit. Only a re-test against the fixed test set shows whether the role still meets its standard.
11. Governance supplies the rules the role must follow, such as data it may receive, disclosure and approval, and these are carried as fields. Test evidence shows whether the role meets its standard. A role can comply with governance and still fail its standard, and the reverse is also possible.
12. The record states scope, limits and standard, which addresses the specification category directly. The limitation is that the study concerns several agents working together; applying its categories to a single-user catalogue is an inference that should be tested, not assumed.
13. Consolidation reduces the number of versions but not the lack of owners, records or tests. Without those, the nine roles would drift as the forty did. The gains came from the owners, the records and the test sets.
14. Ask whether the change alters the standard, scope or limits, and whether it changes what customers receive. A letter role changes what customers receive, so the change needs review by the owner of customer communications and a retest, however small the wording. Size of edit is not the test.

---

## Glossary

| Term | Meaning |
|---|---|
| Dependency list | A record of which prompts and workflows use which version of a role. |
| Deprecation | Marking a role version as no longer to be used, while keeping it for reference. |
| Identifier | A stable code by which a role is referred to, unaffected by renaming. |
| Limits | Tasks and decisions a role must not be used for. |
| Major change | A change to a role's standard, scope or limits. |
| Organisational role | A role used across teams or in work that reaches customers or the public. |
| Owner | The named person accountable for a role's record and its changes. |
| Personal role | A role used by one person, kept out of the shared catalogue. |
| Role framework | A governed, shared catalogue of roles and their change process. |
| Role record | The structured entry for one role, holding every field needed to use and review it. |
| Scope | The tasks and inputs a role is intended for. |
| Separation of duties | Assigning authoring, review and approval to different people. |
| Standard | The criteria a good output must meet for a given reader. |
| Test evidence | The fixed inputs, criteria and results kept with a role. |
| Version | A numbered state of a role, with its own tested behaviour. |
