# A.10. Documenting Prompts for Repeatability

A pharmacy group's head of operations asks why a prompt that drafted patient leaflet summaries last spring now produces different text. The author has left the company. Nobody can say which version was approved, which model it was run on, what the test set contained or why a sentence about dosage was changed. The prompt still exists, but its history does not. Repeating the good result is now guesswork, and defending the leaflets to a regulator is impossible.

> **Definition — Repeatability:** the ability to obtain the same kind of result from a prompt again, by someone other than its original author, on the same kind of input, with a stated and recorded method.

> **Definition — Prompt record:** a written document that states what a prompt is for, the exact text used, the settings and model it was run with, how it was tested, what it is known to get wrong, and how it has changed.

**Why it matters**

- A prompt is a work product. If it is used for decisions, customers or regulated outputs, it needs the same kind of record as any other method.
- Repeatability depends on information that the prompt text does not contain: the model, the settings, the date, the test set and the reasons for each change.
- A recorded failure is more useful than a silent one. Known limits tell the next user where to check.
- Documentation lets a team reuse a prompt across people and projects without relearning its lessons.

---

## What Repeatability Requires

- **The same text.** The exact prompt, character for character, including any examples and the output specification.
- **The same conditions.** The model, the version, the settings and any tool features that alter the input.
- **The same test.** A record of the test set, the criteria and the results, so that a repeat can be compared.
- **The same reading of results.** Written criteria that another person can apply in the same way.

Model providers change their systems, and sampling settings introduce variation of their own. A record cannot make a result identical; it can make a repeat measurable.

**Study card — Mitchell and colleagues (2019), "Model Cards for Model Reporting" (FAT* 2019)**

- **Design:** the authors proposed a standard form of documentation to accompany released machine-learning models, covering the intended uses, the conditions under which performance was measured and the groups or contexts where performance may differ.
- **Finding:** the proposal was a structured document that users can read before deciding whether a model suits their purpose.
- **Significance:** the same logic applies to prompts. A short, consistent record of purpose, tests and known failures helps others to decide whether a prompt suits theirs.
- **Caveat:** model cards are a proposal for reporting, and their content depends on the quality of the evaluation behind them.

---

## The Contents of a Prompt Record

A useful record has a fixed set of sections, so that every prompt is documented in the same way. The sections below are a minimum for a prompt used beyond its author's own work.

1. **Identity** — the prompt's name, a unique identifier, its owner and its current version.
2. **Purpose** — the decision, use or reader the output serves, and what the prompt must not be used for.
3. **Text** — the exact prompt, including the output specification and any examples, with the version it belongs to.
4. **Conditions** — the model, its version, the settings, the date of the last test and any tool features.
5. **Data class** — whether the inputs are public, internal, personal or restricted, and the approved tool for that class.
6. **Test set** — how many items it has, what kinds of case it covers and where it is stored.
7. **Results** — the criteria, the pass rates and the failures found, with their descriptions.
8. **Known limits** — what the prompt is known to get wrong and what the reviewer must check.
9. **Change log** — each version, its date, the reason for the change and the test results before and after.
10. **Review** — when the record was last reviewed and when the next review is due.

**Figure 1.** The sections of a prompt record and the question each answers.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    R["Prompt record"]
    I["Identity<br/>who owns it, which version"]
    PU["Purpose<br/>what it is for and not for"]
    TX["Text<br/>exact wording and examples"]
    CO["Conditions<br/>model, settings, date"]
    DC["Data class<br/>what may be sent"]
    TS["Test set and results<br/>what was checked"]
    KL["Known limits<br/>where to look harder"]
    CL["Change log<br/>why each version changed"]

    R ==> I
    R ==> PU
    R ==> TX
    R ==> CO
    R ==> DC
    R ==> TS
    R ==> KL
    R ==> CL

    class R core
    class I,PU,TX key
    class CO,DC accent
    class TS key
    class KL caution
    class CL good
```

> **Key point:** the text of a prompt is only one of its ten sections. Without the conditions, the test set and the change log, the text cannot be repeated or judged.

---

## Versioning Prompts

- **Number each version.** A version number changes whenever the text, the examples, the output specification or the intended use changes.
- **Separate the prompt from the model.** A change in the model is a change to the conditions, not to the prompt, and it must be recorded and tested.
- **Keep old versions.** A previous version is needed to explain past outputs, and to roll back if a new version fails.
- **Record the reason.** A change without a reason is hard to review and easy to reverse by mistake.

**Figure 2.** The life of a prompt version, from drafting to retirement.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    D["Draft"]
    T["Tested and recorded"]
    A["Approved for use"]
    U["In use"]
    M["Monitored"]
    C["Change needed"]
    RT["Retired with reason"]

    D ==> T ==> A ==> U ==> M
    M -- "issue found" --> C
    C -. "new draft version" .-> D
    M -- "no longer needed" --> RT

    class D detail
    class T key
    class A good
    class U core
    class M key
    class C accent
    class RT caution
```

---

## Recording the Conditions

The conditions are the part most often missing, and they are the part most likely to explain a change.

- **Model and version.** The name and version of the model used, as the tool reports it.
- **Settings.** Any temperature, top-p or other setting, and any system-level instruction the tool adds.
- **Date.** The date of the run, because provider changes can alter results without any change to the prompt.
- **Inputs.** The source of the material, and whether it was complete, extracted or summarised before use.

> **Watch out:** a prompt that worked last month may fail today because the model or a tool setting changed. A dated record of the conditions is the only way to tell an unchanged prompt from a changed environment.

---

## A Worked Example (Illustrative): Documenting a Leaflet Prompt

**Situation:** a pharmacy group keeps a prompt that drafts plain-language summaries of medicine leaflets for its staff. The summaries are checked by a pharmacist before any use.

- **Identity:** a leaflet-summary prompt, version 3, owned by the clinical governance lead.
- **Purpose:** to draft a summary for pharmacist review; not to be used for patient communication without review.
- **Text:** the exact prompt, with the output specification of five labelled sections and a rule to write *not stated* where the leaflet is silent.
- **Conditions:** the approved business tool, its named model version, the default settings as configured, and the test date.
- **Data class:** public leaflet text only; no patient details may be added to the prompt.
- **Test set:** thirty leaflets, including two with unusual layouts, with the pharmacist's reference summary for each.
- **Results:** pass rates by section; two failures where a dosage line was paraphrased; both recorded with the exact wording.
- **Known limits:** dosage wording requires pharmacist checking in every case.
- **Change log:** version 2 added the *not stated* rule after a missing side-effect line was invented; version 3 changed the dosage section after the two paraphrase failures.

> **Example:** a new pharmacist can read the record and know what the prompt is for, what it was tested on, where it is weak and what changed.

> **Remember:** a prompt without its record is a text whose results nobody can reproduce.

**Figure 3.** A condensed prompt record for the leaflet summary, as an illustrative layout.

![Figure 3. A condensed prompt record for the leaflet summary, as an illustrative layout](fig-A10-record-card.svg)

---

## Case Study (illustrative): The Undocumented Forecast Prompt

- **Situation:** a regional logistics firm used a prompt to write weekly delivery-delay summaries for its operations managers. The prompt was built and maintained by one analyst.
- **Problem:** when the analyst moved to another project, the summaries began to differ in their conclusions. No one knew which version was in use or what test had been run.
- **Diagnosis:**
  - the prompt text was in a personal folder, with no version number;
  - no record of the model or the settings existed;
  - the change in conclusions followed a model update that the team had not noticed.
- **Actions:**
  1. Recovered the text and recorded it as version 1, with the date of the first use.
  2. Re-ran the last known test set on the current model and compared the results with those from the original run.
  3. Wrote a full prompt record, moved it into a shared repository, and assigned an owner.
  4. Set a monthly re-test on a fixed set of past weeks.
- **Result (illustrative):** the re-test showed that the current model had changed how it treated delays with unknown causes. The team wrote that rule into the prompt and recorded the change.
- **Side effects / caveats:** the monthly re-test required about two hours each month, and the shared repository needed an access policy.
- **Lesson:** a prompt's results depend on conditions that the prompt text does not hold; the record must hold them.

**Figure 4.** The steps taken to restore repeatability in the logistics case.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    L["Summaries change<br/>with no known cause"]
    V["Recover text as version 1"]
    R["Re-run the old test set<br/>on the current model"]
    C{"Do the results differ<br/>from the original run?"}
    W["Write the full record<br/>and assign an owner"]
    M["Monthly re-test on<br/>a fixed set of past weeks"]
    N["Add the new rule<br/>and record the change"]

    L ==> V ==> R ==> C
    C -- "yes" --> N
    C -- "no" --> W
    N ==> W ==> M

    class L caution
    class V detail
    class R key
    class C key
    class N accent
    class W key
    class M good
```

**Figure 5.** How a fixed monthly re-test separates a model change from a prompt change.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    T["Re-run the fixed set<br/>with recorded conditions"]
    C{"Do results differ from<br/>the recorded baseline?"}
    SAME["No change detected<br/>record the date"]
    CM{"Did the model or a<br/>setting change?"}
    MC["Record the model change<br/>and re-approve the prompt"]
    PC["The prompt text changed<br/>check the change log"]
    INV["Investigate: input data<br/>or the test set itself"]

    T ==> C
    C -- "no" --> SAME
    C -- "yes" --> CM
    CM -- "yes" --> MC
    CM -- "no" --> PC
    PC -. "no recorded edit" .-> INV

    class T core
    class C,CM key
    class SAME good
    class MC accent
    class PC detail
    class INV caution
```

---

## Keeping Records Light Enough to Maintain

- **Start with what repeats a result.** The text, the conditions, the test set, the results and the change log are the core. The other sections are added when the stakes justify them.
- **Keep the record beside the prompt.** A record in a system that nobody opens is not a record. It should be where the people who use the prompt will look.
- **Name the surrounding system.** When a prompt runs inside an automated workflow, the conditions include the system instructions, the pipeline version and any preprocessing step, because each can change the output.
- **Use review dates.** A record with no review date looks current long after it has stopped being so.
- **Describe restricted test items.** When test items contain restricted material, the record can describe them in enough detail to repeat the test without reproducing the material.

> **Watch out:** a heavy record that is never completed is worse than a light one that is kept current. Keep the record as small as the prompt's stakes allow, and grow it when a failure shows what was missing.

## Open Questions

- **How much detail should a record hold to be useful?**
  - A short record is easy to keep current, and a long one is more complete. The balance depends on the stakes and on the number of people who rely on the prompt.
- **Can records be checked automatically against outputs?**
  - Some conditions, such as the model name and the date, can be captured by tools. Whether the content of a record can be verified automatically is not yet clear.
- **Who should own a prompt after its author leaves?**
  - Ownership and accountability for prompts are not yet settled in most organisations, and the answer affects how records are kept.

---

## Summary

- **Repeatability** means obtaining the same kind of result again, by someone else, with a stated and recorded method.
- A **prompt record** holds identity, purpose, text, conditions, data class, test set, results, known limits, change log and review date.
- The text alone is not enough; the **model**, **settings**, **date** and **test set** are needed to repeat or judge a result.
- Number each version, keep old versions, record the reason for every change and treat a model change as a change to the conditions.
- Record known failures, because they tell the next user where to check.
- The idea parallels model documentation proposed by Mitchell and colleagues (2019), which describes intended uses and the conditions of measurement.
- Re-test on a fixed set when the model or the environment changes, and record the outcome.

---

## Self-Check

1. Define repeatability and a prompt record. Why is the prompt text alone insufficient for repeatability?
2. List the ten sections of a prompt record in order, and identify the two that most often go missing.
3. Why should the data class be recorded with a prompt that uses real material?
4. What is the difference between a change to the prompt and a change to the conditions? Give one example of each.
5. Why are old versions worth keeping?
6. Describe what Mitchell and colleagues (2019) proposed for models, and explain how the idea applies to prompts.
7. In the pharmacy example, what did version 2 change, and what prompted the change?
8. What does a dated record of conditions allow a team to distinguish?
9. In the logistics case, why could the team not repeat the summaries from the prompt text alone?
10. Describe a monthly re-test that would detect a model change, and what it should be compared against.
11. A colleague says a prompt is documented because its text is saved in a shared folder. What is missing?
12. How should a prompt be retired, and what should the record say?

### Answer Key

1. Repeatability is the ability to obtain the same kind of result again, by someone else, with a stated and recorded method. The prompt text is insufficient because the model, settings, date, test set and criteria also determine the result.
2. Identity, purpose, text, conditions, data class, test set, results, known limits, change log and review. Conditions and test set (with its criteria) most often go missing.
3. The data class determines whether the material may be sent to the tool at all, and which tool is approved for it. Without it, a later user may send material that should not leave the approved environment.
4. A change to the prompt is an edit to its text, examples or output specification. A change to the conditions is a change in the model, settings or tool. For example, adding a rule is a prompt change; a provider updating the model is a condition change.
5. They explain past outputs, support rollback if a new version fails, and show how wording evolved and why.
6. A structured document accompanying a released model, recording intended uses, the conditions of measurement and where performance may differ, so that users can judge suitability. For prompts, a short record of purpose, tests and known failures plays the same role.
7. Version 2 added the rule that a missing field must be written as *not stated*, after a missing side-effect line was invented.
8. Whether an unchanged prompt has produced a different result because of a changed environment, such as a new model or setting. Without dated conditions, the two cannot be told apart.
9. The text did not record the model version or the settings, and the model had changed without notice, so the same text produced different conclusions.
10. Run a fixed set of past inputs on the current model and settings each month, and compare the results with the recorded baseline for each criterion. A material change in results is a signal to investigate the model or setting.
11. The text is saved, but the conditions, test set, results, limits, change log and owner are missing. The text cannot be repeated or judged without them.
12. Record the final version, the date of retirement, the reason, the replacement if any, and where the record and past outputs are kept for reference.

---

## Glossary

| Term | Meaning |
|---|---|
| Change log | A dated record of each prompt version, its reason and its test results. |
| Conditions | The model, settings, date and tool features under which a prompt was run. |
| Data class | The sensitivity category of material, which determines the tools it may be sent to. |
| Known limits | Failures or weaknesses recorded so that later users know where to check. |
| Model card | A structured documentation form for a released model, describing its intended uses and measured performance. |
| Prompt record | A written document holding a prompt's purpose, text, conditions, tests, limits and history. |
| Repeatability | The ability to obtain the same kind of result again, by someone else, with a stated method. |
| Version | A numbered state of a prompt, changed whenever its text, examples, output or intended use changes. |
