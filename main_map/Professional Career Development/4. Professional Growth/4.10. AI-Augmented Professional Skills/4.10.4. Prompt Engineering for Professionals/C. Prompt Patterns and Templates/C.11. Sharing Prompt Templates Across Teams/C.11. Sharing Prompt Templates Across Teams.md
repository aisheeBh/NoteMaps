# C.11. Sharing Prompt Templates Across Teams

A claims team at an insurance company builds a template that sorts incoming motor claims by urgency and flags possible fraud indicators for a human handler.

It works well, and within a month a second team has a copy in its shared drive, a third team has rewritten the criteria for its own purposes, and a fourth is using the template for property claims without knowing that its fraud criteria were designed for motor cases. Nobody did anything reckless. The template was distributed, not shared, and the difference between the two is where most of the problems begin.

Sharing a template means more than making a file available. It means making its purpose, owner, limits, test record and change process visible, so that people in other teams can decide whether to use it, adapt it safely or ask for a change.

> **Definition — Sharing a prompt template:** making a tested template available to people in other teams together with its purpose, owner, version, known limits, test record and route for requesting changes, and with rules on the kinds of data it may be used with and the decisions it may support.

**Why it matters**

- A shared template saves effort only if people can find it, trust it and use it within its design.
- A copy that is changed locally becomes a fork, and forks diverge silently, so a correction made in one place does not reach the others.
- Templates that support decisions carry responsibility, and that responsibility must be assigned to someone who can answer for them.
- The conditions of sharing, such as data classification and scope, must travel with the template, because a recipient cannot otherwise know them.

---

## Distribution, Sharing and Forking

These three words describe different relationships with a template. Confusing them is the root of most sharing failures.

- **Distribution** — a copy is sent or stored where others can take it. Nothing links the copy to its owner, and no changes reach it.
- **Sharing** — a template is published with an owner, a version and a route for change. Recipients use the current version, and their feedback reaches the owner.
- **Forking** — a recipient changes a copy for their own use. The fork may serve them well, but it no longer receives updates and may no longer be safe for the original purpose.

> **Key point:** a template that is distributed without its owner, version and limits is not shared. It is a document that may be used for purposes its author never tested.

---

## What a Shared Template Must Carry

Each shared template needs a record that any reader can understand without asking its author.

- **Name and purpose** — what the template does and for which kind of task.
- **Owner and maintainers** — a named person who answers for the template, and a second person who can act in their absence.
- **Version and change summary** — the current version and what changed in it.
- **Scope** — the teams, tasks and kinds of output for which it was tested, and those for which it was not.
- **Data classification** — the kinds of data the template may be used with, such as public, internal, confidential or personal.
- **Decision role** — whether the output informs a decision, supports a routine task or is used in a regulated or client-facing context.
- **Test record** — the test set's size, categories, date and the model and settings used.
- **Known limits and open issues** — the failures that are known and not yet fixed.
- **Route for change** — how to request a change, report a failure or propose a new module.
- **Deprecation status** — whether the template is current, under review, or scheduled for retirement.

> **Watch out:** a shared template's most important metadata is often its scope. A template tested for claims in one line of business may appear to work in another while being subtly wrong for it.

---

## Tiers of Control

Not every template needs the same control. The level of review should follow the consequence of an error and the nature of the decision the output supports.

**Figure 1.** Tiers of control for shared templates, with the review required at each tier.

![Figure 1. Tiers of control for shared templates, with the review required at each tier](fig-C11-risk-tiers.svg)

- **Tier one: routine drafting.** Internal templates for drafting that a person reads and edits before use. A named owner and a test record are sufficient.
- **Tier two: client-facing or team decision support.** Templates whose output is read by clients or used to inform team decisions. These need a second reader's review and a documented test set.
- **Tier three: regulated, safety-related or consequential decisions.** Templates whose output may affect a regulated decision, a safety judgement or a significant financial outcome. These need domain expert approval, a documented scope, a complete test record and a formal change process.

---

## Models of Sharing

Three arrangements are common, and each suits a different scale.

- **Central library.** A single owner or team maintains templates for the organisation, and teams take them from one place.
  - *Advantage:* one version, one set of controls.
  - *Risk:* the library can become a bottleneck, and teams may stop requesting changes and fork instead.
- **Owning team with cross-team listing.** Each template belongs to the team that built it, and a shared catalogue lists it with its owner.
  - *Advantage:* the expert team stays close to the work.
  - *Risk:* standards vary between owning teams.
- **Community of practice.** People who use templates in the same field maintain shared templates together, with agreed rules.
  - *Advantage:* the knowledge is distributed and the templates reflect practice.
  - *Risk:* accountability can be diffuse, so a named owner is still needed.

**Figure 2.** A sharing map, showing templates held by owning teams, listed in a catalogue, and used by others with a route back to the owner.

![Figure 2. A sharing map, showing templates held by owning teams, listed in a catalogue, and used by others with a route back to the owner](fig-C11-sharing-map.svg)

---

## The Change Route

A shared template changes over time. Each change should follow a route that protects the people who depend on it.

**Figure 3.** The route for a change request, from a report of a failure to a published version.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    R["Failure or change request<br/>with the inputs that caused it"]
    T{"Tier affected?"}
    O["Owner triages<br/>and reproduces the failure"]
    C["Change drafted<br/>and tested on the full set"]
    A{"Approval for the tier"}
    P["New version published<br/>change summary and scope updated"]
    N["Users notified<br/>with what to re-check"]
    X["Request declined<br/>with a reason"]

    R ==> T
    T ==> O
    O ==> C ==> A
    A -- "approved" --> P ==> N
    A -- "not approved" --> X

    class R detail
    class T key
    class O key
    class C core
    class A accent
    class P good
    class N good
    class X caution

```

The route has three features that matter. A failure report includes the inputs that caused it, so the owner can reproduce it. The change is tested on the full set, not only on the failing input. Users are told what to re-check, because a change can alter outputs that were previously accepted.

---

## Deprecation

Templates are retired as well as created. A retired template left in circulation is a hazard, particularly when it is still referred to in other documents.

**Figure 4.** The states a shared template passes through, from current use to retirement.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','titleColor':'#111111'}}}%%
stateDiagram-v2
    [*] --> Current
    Current --> UnderReview: failure, change in task, or new model
    UnderReview --> Current: revised version passes tests
    UnderReview --> Deprecated: replacement named
    Deprecated --> Retired: notice period ends
    Retired --> [*]
```

- **Deprecated** — still available, but marked with the replacement and the date on which it will be withdrawn.
- **Retired** — removed from the catalogue, and links to it in other documents redirected or flagged.
- **Notice period** — a fixed time, long enough for dependent teams to move to the replacement and re-test.

---

## Worked Example (illustrative): Sharing a Minutes Template

- **Situation:** a finance team has a template that converts a meeting transcript into minutes with decisions, owners and dates. Operations and procurement teams want to use it.
- **Tiering.** Minutes are internal records that other people act on, so the template is placed in tier two. Procurement must not use it for meetings that discuss individual supplier evaluations, because those records carry confidential material. The scope says so.
- **Metadata card.** The shared record names the finance owner and a deputy in operations, gives version 2.1, lists the test categories (short, long, multi-speaker, no decisions) and the known limit that transcripts in other languages have not been tested.
- **Adoption.** Operations runs three real meetings through the template and reports two issues: action owners were sometimes recorded by first name only, and dates in the transcript were in a different format. Both were added to the known issues list, and the first was fixed in version 2.2.
- **Result (illustrative):** the procurement team did not adopt the template for supplier meetings, as the scope required, and used a separate template it had validated for that purpose.

> **Key point:** the scope limit was the most valuable line in the record. It prevented an unintended use, and it did so without any technical barrier.

---

## Case Study (illustrative): Motor Claims Triage Across an Insurer

- **Situation:** the claims team's triage template had been distributed informally. Four teams were using copies, and one had rewritten the fraud criteria for property claims.
- **Problem:** the rewritten criteria flagged far more property claims than the handlers could review, and nobody knew which version was current. A correction to the motor criteria had not reached the copies.
- **Actions:**
  1. The owning team withdrew the distributed copies and published one version in the catalogue, with its scope stated as motor claims only.
  2. Each team that had forked the template was asked to describe its change. Two changes were judged reasonable and were proposed as modules; two were withdrawn.
  3. A change route was set up, with a named owner for each module and a tier for the fraud criteria, which required domain expert approval.
  4. Users were told which copies were retired and given a fixed notice period to move.
- **Result (illustrative):** the property team adopted a separate, tested template for property claims, and the fraud criteria for motor claims were reviewed by the claims experts. Handlers reported that the flagged cases were manageable again.
- **Side effects:** the forks had solved real local problems, and some teams felt their work was undervalued. The owning team responded by crediting the proposed modules to the teams that wrote them.
- **Lesson:** the template was not wrong; it was used outside its scope, and its distribution removed any way to see that. Sharing with scope, owner and change route would have prevented the problem.

> **Watch out:** credit matters for sharing to work. A team that writes a useful change and receives no recognition will fork the next one instead of proposing it.

---

## Data and Examples in Shared Templates

Shared templates often include examples, and examples are a common source of data leaks.

- **Real examples** — an example drawn from a real case may contain personal data, client names or confidential figures, which then spread with the template.
- **Test sets** — test inputs stored with a template may be more sensitive than the template itself.
- **Filled-in copies** — a copy of a completed template kept as a model can carry the previous user's data.

> **Remember:** examples in a shared template should be synthetic, reviewed for personal and confidential content, and labelled as examples. A test set with real data should be stored with the same protection as the data it contains.

**Figure 5.** The handling of an example before it is attached to a shared template.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    E["Example drafted from a real case"]
    Q{"Contains personal or<br/>confidential content?"}
    S["Replace with synthetic values<br/>that keep the structure"]
    L["Label as an example<br/>and state its origin as synthetic"]
    R["Second reader checks<br/>for residual identifiers"]
    P["Attached to the shared template"]

    E ==> Q
    Q -- "yes" --> S ==> L
    Q -- "no" --> L
    L ==> R ==> P

    class E detail
    class Q key
    class S caution
    class L key
    class R key
    class P good
```

---

## Open Questions

- **How should the costs of governance be weighed against the benefits of reuse?**
  - Heavy controls protect against harm but discourage sharing; light controls encourage sharing but allow drift. The right balance depends on the tiers and on the organisation's appetite for risk.
- **How should credit and authorship be recorded when many people contribute modules?**
  - Current practice varies, and disputes are common when contributions are not recorded at the time.
- **Can a shared template keep pace with changes in the underlying models?**
  - A shared template may need re-testing whenever a model changes, and the frequency and cost of that testing are not settled.

---

## Summary

- **Sharing** means publishing a template with its owner, version, scope, data classification, test record and change route. **Distribution** and **forking** are different relationships, and both weaken control.
- A shared template's **scope** is among its most important facts, because it prevents unintended use.
- **Tiers of control** should match the consequence of error, from routine drafting to regulated or consequential decisions.
- Common **models of sharing** are a central library, owning teams with a cross-team catalogue and a community of practice, each with its own risk.
- A **change route** should require a reproduced failure, a full test, approval for the tier and notice to users.
- **Deprecation** with a replacement and a notice period prevents retired templates from remaining in use.
- **Examples and test sets** can carry sensitive data and need the same protection as the material they contain.

---

## Self-Check

1. Distinguish distribution, sharing and forking, and give one risk of each.
2. Name five items a shared template must carry.
3. Why is the scope of a template among its most important facts?
4. Describe the three tiers of control and give an example of a template in each.
5. Compare a central library with an owning-team catalogue, naming one advantage and one risk of each.
6. What three features of the change route protect dependent users?
7. Why should a retired template have a replacement and a notice period?
8. In the insurer case, why did the forked criteria cause harm even though the forks were well intended?
9. What is the risk of a filled-in example kept as a model, and how would you prevent it?
10. Why does a team's willingness to propose changes depend on recognition?
11. A colleague says a shared template needs no owner because the whole team uses it. How would you respond?
12. How would you decide which tier a new template belongs to?

### Answer Key

1. Distribution sends a copy with no link to the owner, so changes do not reach it. Sharing publishes the template with an owner, version and route for change, so users receive the current version. Forking changes a copy for local use, which may fit local needs but no longer receives updates and may be unsafe for the original purpose.
2. Any five of: name and purpose; owner and maintainers; version and change summary; scope; data classification; decision role; test record; known limits; route for change; deprecation status.
3. Scope states the tasks, teams and outputs for which the template was tested. Without it, a recipient may use the template in a context where it was never checked.
4. Tier one is routine drafting, such as an internal template whose output a person edits. Tier two is client-facing or team decision support, such as a summary read by clients. Tier three is regulated, safety-related or consequential, such as a template informing a significant financial or safety judgement.
5. A central library gives one version and one set of controls, but it can become a bottleneck that pushes teams to fork. An owning-team catalogue keeps experts close to the work, but standards may vary between owners.
6. A failure report includes the inputs that caused it so the owner can reproduce it; the change is tested on the full set; and users are told what to re-check after a change.
7. Without a replacement, users have nowhere to go. Without a notice period, dependent teams cannot move and re-test in time, and the retirement causes disruption.
8. The forks changed the criteria for a different kind of claim, so they flagged far more cases than the handlers could review. Their good intent did not make them valid for their new use, and no one could see which version was current.
9. The example may contain the previous user's personal or confidential data, which then spreads with the template. The prevention is to use synthetic examples and to review them for sensitive content before publication.
10. People will propose changes through the route only if their contributions are credited. Without recognition, they have little reason to propose and may fork instead.
11. A template with no owner has no one to answer for its outputs, approve its changes or retire it. Heavy use increases the need for an owner, not the reverse.
12. Consider the consequence of error, the audience of the output, whether the output informs a decision or is a routine draft, and whether the domain is regulated or safety-related. The highest applicable consequence sets the tier.

---

## Glossary

| Term | Meaning |
|---|---|
| Catalogue | A listing of shared templates with their owners, versions and scopes |
| Change route | The defined path by which a shared template is changed |
| Deprecation | The formal withdrawal of a template, with a replacement and a notice period |
| Distribution | Making copies of a template available without a link to its owner |
| Fork | A changed copy of a template that no longer receives the owner's updates |
| Scope | The tasks, teams and outputs for which a template was tested |
| Tier of control | A level of review matched to the consequence of an error |
