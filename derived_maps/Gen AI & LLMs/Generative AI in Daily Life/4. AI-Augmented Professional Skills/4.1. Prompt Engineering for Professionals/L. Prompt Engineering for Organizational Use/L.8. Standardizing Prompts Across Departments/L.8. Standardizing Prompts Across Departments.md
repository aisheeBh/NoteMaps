# L.8. Standardizing Prompts Across Departments

A city council's housing team asks an AI tool to summarise case files, and the planning team asks the same tool to summarise planning applications. Both use the word "vulnerable". For housing it means a resident who needs urgent help to keep a home; for planning it means a neighbourhood with heritage constraints. A resident who appears in both files receives two summaries that cannot be compared, and a referral made on one reading is not understood on the other.

Nobody decided that the word should mean two things. It happened because each department wrote its own prompts, adapted them to its own work and never agreed what was shared.

> **Definition — Standard core:** the part of a prompt that is fixed across departments because the same duty, term, data rule or output field applies wherever the prompt is used.

**Why it matters**

- Outputs that are compared, combined or relied on by another department must mean the same thing in each place.
- Divergence seldom comes from a single decision. It accumulates as each team adapts prompts to its own needs, and by the time it is noticed the variants are hard to reconcile.
- Shared terms that quietly differ make training, audit and complaint handling harder, because the same answer may be right in one department and wrong in another.
- Standardising too much, however, removes the local knowledge that makes prompts accurate. The task is to decide deliberately which parts are common and which are not.

---

## Why Departments Drift Apart

Departments differ in legal duties, risk, vocabulary, data classes, audiences and the tools they can use. Those differences are often legitimate. Problems arise when the differences are not visible to anyone who could judge them.

- **Local adaptation is rational.** A team that finds a prompt failing on its own documents will change the prompt. Each change may be sensible on its own.
- **Drift is cumulative.** Small edits made by different people, at different times, produce variants that nobody has compared.
- **Shared words are the most dangerous.** Terms such as "urgent", "high risk", "vulnerable" or "confidential" look shared, so their differences go unnoticed.
- **Copies diverge from their source.** A department that copies a central prompt and then edits it has created a fork that will not receive later improvements.

> **Key point:** divergence is not a failure in itself. It becomes a failure when it is unrecorded, unexplained and affects something another department relies on.

### Worked example (illustrative): one word, two meanings

1. **Situation:** a council summarises case files for housing and planning, using prompts written separately.
2. **Observation:** the housing prompt instructs the model to flag "vulnerable" residents using five indicators. The planning prompt uses "vulnerable" to describe a building that needs protection.
3. **Consequence:** a planning officer reading a housing summary that mentions a vulnerable resident may assume a building issue.
4. **Conclusion:** the shared word needs one definition for anything that crosses departments, with local meanings given different names.

---

## Three Layers of a Standard

A workable standard separates three layers, each with a different owner and rate of change.

- **Common core.** Duties, definitions, output fields used across departments, data handling rules and the criteria for a pass. Owned centrally. Changed rarely and through a formal decision.
- **Departmental extension.** Domain criteria, examples, local vocabulary and the specific checks a department needs. Owned by the department, within the core. Changed by the department, with notice to the core owner.
- **Situational adjustment.** Length, tone, channel and format for a particular purpose. Owned by the person using the prompt. Changed freely, provided it does not alter the core.

**Figure 1.** Deciding which layer an element belongs to.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S["An element of a prompt"]
    Q1{"Is it compared, combined or<br/>relied on by another department?"}
    Q2{"Does it depend on local law,<br/>practice or data?"}
    Q3{"Does it change how the output<br/>is judged, or only how it reads?"}
    CC["Common core<br/>owned centrally, changed by decision"]
    RC["Common core with<br/>a recorded local variant"]
    DE["Departmental extension<br/>owned locally, within the core"]
    SA["Situational adjustment<br/>owned by the user, never alters the core"]

    S ==> Q1
    Q1 -- "yes" --> Q2
    Q1 -- "no" --> Q3
    Q2 -- "yes" --> RC
    Q2 -- "no" --> CC
    Q3 -- "yes" --> DE
    Q3 -- "no" --> SA

    class S core
    class Q1,Q2,Q3 key
    class CC good
    class DE detail
    class SA accent
    class RC caution
```

> **Remember:** an element that another department depends on belongs in the core, however local its origin.

---

## Shared Definitions

Standardisation begins with shared language, because a common instruction means little if its key terms are read differently.

- **Define each shared term once.** A short entry states the meaning, the observable criteria and the examples that do and do not qualify.
- **Use observable criteria.** "Vulnerable" becomes a list of indicators that a reviewer can check against a file, not a feeling about the resident.
- **Name local meanings differently.** A department that needs its own sense of a word should use a different label, such as "heritage-constrained" for planning, rather than reusing the shared word.
- **Map legacy terms.** Where older documents use old terms, a mapping table records which new term each old one corresponds to, and what changed.
- **Test the definition with cases.** Two readers agreeing on a word does not show that they apply the same criteria. A set of cases, including borderline ones, shows where they differ.

> **Watch out:** agreement on a word can hide disagreement about the criteria. Two departments may both say "high risk" while using different thresholds. Only cases reveal this.

**Table 1.** Fields of an entry in the shared definitions.

| Field | Purpose | Common omission |
|---|---|---|
| Term and meaning | Gives one agreed sense | Meaning written in general terms that cannot be checked |
| Observable criteria | Lets reviewers apply the term | Criteria left implicit |
| Boundary cases | Shows where the term stops applying | Only clear examples given |
| Departments using it | Shows where the term crosses boundaries | Not kept up to date |
| Owner and review date | Keeps the definition alive | No owner after the first version |

---

## The Variance Register

A variance is any departure from the common core that a department has been allowed to make. The register is the record of those departures. Without it, a standard is only a hope.

- **Each variance has a reason.** Why the departure is needed, what law, practice or evidence supports it, and what it changes in the output.
- **Each variance has an owner and an expiry.** Variances are reviewed. A variance without a review date tends to become permanent without anyone deciding so.
- **Each variance is tested.** The departmental test set should show that the variant performs as its reason claims, and that the core criteria still hold where they must.
- **Unrecorded variance is a defect.** Any variant found in use but absent from the register is treated as a finding, not as an acceptable local choice.

A register entry should be short enough to read in a minute, and specific enough that someone can decide whether it still applies.

> **Watch out:** a register that only grows is a sign of weak standards. Each entry should be reviewed for whether the core could absorb the change instead.

---

## Harmonising Criteria

Harmonising means making the criteria for judging an output agree where they must, and allowing them to differ where difference is justified. It does not mean averaging.

- **Shared criteria for shared outputs.** If two departments' outputs are compared, both must be judged on the same criteria, with the same test cases for the shared elements.
- **Recorded thresholds for local outputs.** Where a threshold legitimately differs, the reason is recorded and the threshold is stated, rather than hidden inside a prompt.
- **Cross-department test cases.** A shared set includes cases drawn from each department, plus the boundary cases where departments disagree. Running it reveals drift before it reaches the public.
- **Keep differences visible.** Averaging scores across departments can make a serious failure in one of them disappear. Differences are information and should be reported separately.

**Figure 2.** How divergence grows over time without a register, and how it is held in check with one.

![Figure 2. How divergence grows over time without a register, and how it is held in check with one.](fig-L8-variants-over-time.svg)

---

## Retiring Local Variants

Variants should be retired as often as they are added. Retirement is the step most often skipped, and its absence is what turns a standard into a patchwork.

- **Retirement triggers.** A change in the law or in the practice that justified the variant; a core change that now covers the same need; repeated failure in testing; a merger or a change of tool; an owner who has left and no successor.
- **A sunset with notice.** The variant is given an end date, the department is told, and the replacement is available before the end date.
- **Protect active cases.** Work in progress may need the old variant until it closes. The register should say how long the old version is allowed to serve those cases.
- **Record the retirement.** The register keeps retired entries with the reason and the date, so that a later reader can see why the variant existed.

**Figure 3.** The path a proposed local variant takes through the standards group.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    autonumber
    participant D as Department owner
    participant G as Standards group
    participant O as Core owner
    participant R as Register
    D->>G: Proposes a variant with its reason
    G->>D: Requests the cases it must pass
    D->>G: Returns results on the shared and local test sets
    G->>O: Asks whether the core could absorb the need
    O-->>G: Core change, or no change
    alt Core absorbs the need
        G->>R: Records retirement of the variant
    else Variant is justified
        G->>R: Records the variant with owner and expiry
    end
    G-->>D: Decision and review date
```

---

## Arbitration Between Departments

Conflicts are inevitable when two departments need opposite handling of the same element. The standard must say who decides and how.

- **A standards group with a fixed remit.** It considers proposed changes to the core, the register and the shared definitions. Its membership should include each department that uses the core, and a chair who is not a stakeholder in the dispute.
- **Escalation to a senior owner.** Where the group cannot agree within a set time, the question goes to a named senior owner, who decides and records the reason.
- **Decision records.** Every decision states what was decided, why, which departments were affected, and when it will be reviewed. Without this, the same argument recurs.
- **Ground rules for fairness.** A department should not be able to shape a shared definition in its own favour without the others seeing the change.

> **Watch out:** deciding by seniority alone tends to make the most powerful department's view the standard, even where the evidence points elsewhere. The criteria should be decided on the evidence from the test sets.

---

## Balancing Consistency and Fit

Standards can fail in two directions.

- **Over-standardised.** Local needs are ignored, departments build workarounds outside the standard, and the standard is bypassed. The organisation loses consistency anyway, and gains no visibility of the workarounds.
- **Under-standardised.** Each department adapts freely, shared terms drift and outputs cannot be compared. The organisation loses both consistency and the ability to explain a difference.

Signs of each are visible. Frequent requests for exceptions, and workarounds found in practice, indicate over-standardisation. Shared terms with unexplained differences, and variants absent from the register, indicate under-standardisation.

**Figure 4.** Deciding how far to standardise an element, by whether it is shared and what an inconsistency would cost.

![Figure 4. Deciding how far to standardise an element, by whether it is shared and what an inconsistency would cost.](fig-L8-standardise-choice.svg)

**Figure 5.** Reading the signs that show which way a standard is failing.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    O["Observed signs of drift or friction"]
    Q1{"Frequent exception requests<br/>or workarounds outside the standard?"}
    Q2{"Shared terms with differences<br/>nobody can explain?"}
    Q3{"Variants in use that are<br/>absent from the register?"}
    OV["Over-standardised<br/>review the core for local need"]
    UN["Under-standardised<br/>tighten shared definitions and criteria"]
    UR["Unrecorded variance<br/>stop, review and register or retire"]
    OK["Standard holding<br/>keep the review cycle"]

    O ==> Q1
    Q1 -- "yes" --> OV
    Q1 -- "no" --> Q2
    Q2 -- "yes" --> UN
    Q2 -- "no" --> Q3
    Q3 -- "yes" --> UR
    Q3 -- "no" --> OK

    class O core
    class Q1,Q2,Q3 key
    class OV accent
    class UN caution
    class UR caution
    class OK good
```

---

## Case Study (illustrative): Eastmoor Borough Council

- **Situation:** Eastmoor Borough Council (illustrative) has four departments that use AI to summarise casework: housing, planning, licensing and adult social care. Each began with a shared prompt from the digital team and then adapted it.
- **Problem:**
  - The housing and social care summaries used "vulnerable" with different indicators, and a resident referred from one to the other was described inconsistently.
  - Licensing had rewritten the risk categories, so its "high" meant something different from the council's risk framework.
  - Nobody knew how many variants existed. A count found eleven versions of the summary prompt in use across the four departments.
- **Diagnosis:**
  - The shared words had no agreed criteria.
  - The core had no owner for changes, so local edits were the only route to fix a problem.
  - There was no register, so variants were invisible and no one could judge whether they were justified.
- **Actions:**
  1. Defined a common core: data classes, the three risk categories of the council framework, and the output fields used in referrals. Each term received observable criteria and boundary cases.
  2. Renamed the local meaning in planning from "vulnerable" to "heritage-constrained", and kept the housing and social care indicators as a shared definition with a single list.
  3. Created a register of the eleven versions. Four were removed because the core covered them. Five were kept with reasons and expiry dates. Two were found to be unrecorded and were stopped pending review.
  4. Formed a standards group with a chair from the digital team, a representative from each department and a senior owner for escalation. Set a fortnightly review and a decision record.
  5. Built a shared test set from anonymised cases from all four departments, including the cases where the departments had disagreed.
- **Result (illustrative):** the referral summaries used the same definition of vulnerability, and the planning summaries no longer used the word in its housing sense. Staff said that the register made it clear which local choices had been agreed. The shared test set found two regressions in the first month, both caught before release.
- **Side effects / caveats:** the review fortnight meant that some changes waited weeks. Two departments were reluctant to retire variants they had built carefully, and the senior owner had to make one decision the group could not reach.
- **Lesson:** the standard did not succeed by making the prompts identical. It succeeded because the shared meanings were fixed, the differences were recorded with reasons, and someone had the authority to decide disputes.

> **Example (illustrative):** the housing variant of a summary carried the note that it uses the shared vulnerability indicators, a reason (statutory duties for tenancy support), an owner in housing and an expiry twelve months after its last review.

---

## Open Questions

- **How much divergence is legitimate?**
  - Local law, practice and risk can justify real differences. There is no settled test for how many differences a single standard can carry before it stops being a standard.
- **Who should own a shared definition when the law is ambiguous?**
  - Legal teams, service leads and digital teams each have a claim. Where the owner sits affects which reading wins, and organisations are still working out the arrangements.
- **Can shared test sets be built without exposing each department's data?**
  - Anonymisation may remove the cases that matter most. Whether synthetic or redacted cases can preserve the boundary behaviour is not yet well understood.
- **Does a single standard make departments less responsive to local need?**
  - The evidence on this is limited. The answer probably depends on how quickly the core can be changed when a department has a legitimate need.

---

## Summary

- **Standardising prompts across departments** means separating a **standard core** from departmental extensions and situational adjustments, and deciding deliberately which element belongs where.
- Divergence accumulates unnoticed. **Shared words** are the most dangerous, because their differences look like agreement.
- Define shared terms with **observable criteria** and **boundary cases**, and give local meanings their own names.
- A **variance register** records each departure from the core with its reason, owner, test results and expiry. Unrecorded variants are defects.
- **Harmonise criteria** where outputs are compared, and record thresholds where they legitimately differ. Do not average across departments.
- **Retire variants** as deliberately as they are added, with sunset dates, protection for active cases and a retirement record.
- Settle disputes through a **standards group with a fixed remit**, escalation to a senior owner and decision records based on test evidence.
- Standardise too little and outputs cannot be compared; standardise too much and workarounds replace the standard.

---

## Self-Check

1. Why can two departments using the word "vulnerable" produce outputs that are wrong for each other even when neither prompt is badly written?
2. Describe the three layers of a standard and state who owns each.
3. An element is used only by one department and has little consequence if it differs. Which quadrant of the decision figure applies, and what treatment follows?
4. Distinguish a shared term that has a single definition from a shared term that has observable criteria. Why does the second matter?
5. What does a variance register record, and why is an unrecorded variant treated as a defect rather than a local choice?
6. Two departments both set a "high risk" threshold, at different levels. What should a harmonisation review check, and what should it not do?
7. Why is averaging scores across departments a poor way to report on a shared standard?
8. Name three retirement triggers for a local variant, and explain why active cases must be protected during a sunset.
9. A department asks for a variant that changes only the length and tone of its summaries. Which layer does the change belong to, and what check should apply?
10. Describe the decision path a proposed variant should follow through the standards group, and identify the point at which evidence should decide the question.
11. A senior manager proposes that the standard be enforced by requiring identical prompt text across all departments. Identify the strongest argument against it.
12. Describe how a cross-department test set should be built, and explain why it should include the cases where departments have disagreed.

### Answer Key

1. The word has no shared definition or criteria, so each prompt applies a different reading. Each output may be consistent with its own prompt and still inconsistent with the other department's use of the same term. The fault lies in the absence of a shared definition, not in the quality of either prompt.
2. The common core covers duties, shared definitions, cross-department output fields and data handling, and is owned centrally and changed by formal decision. The departmental extension covers domain criteria, examples and local checks, and is owned by the department within the core. The situational adjustment covers length, tone and channel, and is owned by the user, who must not alter the core.
3. An element shared by one department with low consequence falls in the lower-left quadrant. The treatment is to keep it local and review it periodically, without a central requirement.
4. A single definition states what a term means in words. Observable criteria state how a reviewer can tell whether the term applies to a case. Two people can agree on the words and still apply different thresholds; criteria make disagreement visible and testable.
5. The register records each departure from the core, with the department, the reason, the risk accepted, the owner, the test results and the expiry. An unrecorded variant has no reason that anyone has reviewed, so it cannot be judged, and its existence signals that the governance of the standard has failed.
6. The review should check whether the outputs are compared or relied on across departments, whether the difference is justified by a stated reason, and whether the cases where the thresholds disagree are tested. It should not average the thresholds or assume that the higher or lower one is correct without evidence.
7. Averaging can hide a serious failure in one department behind good results in another. Differences between departments are information that the standard needs to report.
8. Three triggers: a change in the law or practice that justified the variant; a core change that now covers the same need; repeated failure in testing, a change of tool or merger, or an owner who has left. Active cases must be protected because a sunset that interrupts work in progress creates errors and disputes.
9. It belongs in the situational adjustment layer, because length and tone do not alter the criteria or the shared fields. The check is that the change does not alter any core element, which the test set should confirm.
10. The department proposes the variant with its reason; the group requests the cases it must pass; the department returns results on shared and local test sets; the group asks whether the core could absorb the need; the core owner decides whether to change the core or accept the variant; the register records the outcome with an owner and expiry. Evidence from the test sets should decide whether the variant is justified and whether the core absorbs the need.
11. Identical text removes the local knowledge the departments need. Prompts tuned for one set of documents and duties may fail on another, and the standard then becomes a source of errors. Identical meaning, tested on shared cases, is the aim; identical wording is not.
12. The set should draw anonymised or redacted cases from each department, cover typical, edge and borderline cases, and be run against the shared core criteria. Including disputed cases matters because those are the points where the departments' readings differ, and where drift or misunderstanding is most likely to appear.

---

## Glossary

| Term | Meaning |
|---|---|
| Arbitration | A decision by a named authority when departments disagree about a shared element. |
| Boundary case | An example near the edge of a definition, used to test whether criteria are applied consistently. |
| Common core | The part of a standard that is fixed across departments and changed only by formal decision. |
| Departmental extension | Domain criteria and examples a department adds within the common core. |
| Harmonisation | Making criteria agree where outputs are shared, and recording differences where they are justified. |
| Legacy term | An older word or label that a new definition replaces, kept in a mapping table. |
| Shared definition | A term with one agreed meaning and observable criteria, used across departments. |
| Situational adjustment | A change to length, tone, channel or format that does not alter the core. |
| Sunset | A dated end to a variant, given with notice and a replacement. |
| Variance | A departure from the common core that a department has been permitted to make. |
| Variance register | The record of every permitted variance, with its reason, owner, tests and expiry. |
