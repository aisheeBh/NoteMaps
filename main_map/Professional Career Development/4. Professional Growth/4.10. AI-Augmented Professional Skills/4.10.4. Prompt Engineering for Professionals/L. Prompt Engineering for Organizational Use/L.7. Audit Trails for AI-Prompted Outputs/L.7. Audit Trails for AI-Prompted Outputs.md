# L.7. Audit Trails for AI-Prompted Outputs

Three weeks after a customer letter is sent, the customer disputes a fee quoted in it. The team holds the letter, but not the prompt that produced the first draft, the version of the template it used, the model that generated the text, the document it was based on, or the name of the person who approved it. None of these can be recovered from memory. An audit trail is the record that keeps them available for as long as they may be needed.

> **Definition — Audit trail for AI-prompted output:** a time-ordered, tamper-evident record that links one output to the prompt version, model, inputs, settings, human decisions and delivery events that produced it, so that its origin can be explained and checked after the fact.

**Why it matters**

- An output that has left the organisation can be challenged long after it was produced. The organisation must be able to show what happened, not only what it intended.
- Records turn a dispute about a machine's words into a question about the organisation's own process, which is the question courts and tribunals ask.
- Accountability is a duty to be able to show compliance, not only to comply. Data protection law makes this explicit (see the discussion of accountability below).
- Without records, the organisation cannot learn from failures, because it cannot tell which change, input or approval produced them.

---

## Why Records Decide Disputes

Two cases from 2023 and 2024 show how the record of an AI-generated output becomes the centre of a dispute.

**Mata v. Avianca, Inc. (S.D.N.Y., 2023)**

- Lawyers used ChatGPT to draft a court filing. The filing cited judicial decisions that did not exist.
- In a sanctions order of 22 June 2023, Judge P. Kevin Castel found subjective bad faith under Federal Rule of Civil Procedure 11.
- The lesson for records: the conduct could be judged against the filing itself. An organisation facing a similar question must be able to reconstruct how its output was drafted, not merely say that a tool was used.

**Moffatt v. Air Canada, 2024 BCCRT 149 (British Columbia Civil Resolution Tribunal, 14 February 2024)**

- A passenger asked the airline's website chatbot about bereavement fares. The chatbot gave advice that the airline later declined to honour.
- The tribunal held the airline liable, treating the matter as negligent misrepresentation. It rejected the argument that the chatbot was a separate entity responsible for its own statements.
- The tribunal decision is not a court ruling, so its precedential weight is limited. Its practical message is still clear: the words an organisation's AI system gave to a customer are the words the organisation gave.
- The lesson for records: the decision turned on what the chatbot said and how it was presented. An organisation that cannot retrieve those exchanges cannot test its own position.

> **Watch out:** these cases involved an output that was relied on without adequate checking. An audit trail does not prevent such errors. It makes the error visible, traceable and explainable, which is what a dispute requires.

> **Key point:** after a dispute, the question is rarely "was the tool used?" It is "what exactly was produced, by which process, and who decided it could leave the organisation?" Only a record can answer that.

---

## What an Audit Trail Must Reconstruct

An audit trail is organised around an **output event**: one letter, one classification, one summary or one answer delivered to a person or a system. For each event, the organisation should be able to reconstruct the following elements.

- **The prompt version.**
  - The identifier of the prompt or template, with its version number, not merely its name.
  - The full text of the instructions as they were at that time, including any fixed components.
  - *e.g.* "fee-explanation template v3.2" rather than "the fee letter prompt".
- **The filled-in variables.**
  - The values that were inserted into the template for this event.
  - These are often the most sensitive part of the record and need the most careful handling (see the privacy discussion below).
- **The model and its identifier.**
  - The model name and version as reported by the provider at the time of the call.
  - Model identifiers can change or be retired, so the record must capture what was actually called, not what the team believes it uses.
- **The settings.**
  - Sampling and length settings, any tool permissions, and any system-level configuration that applied.
  - Settings matter for reproduction, but identical settings do not guarantee identical output, so the stored output itself is the primary evidence.
- **The inputs or references to them.**
  - The source documents, with identifiers and versions, such as "fee schedule, revision 7, issued 1 April".
  - Where the input is itself personal or confidential, a reliable reference may be kept instead of a copy.
- **The output as generated.**
  - The raw text returned by the model, before any human edit.
- **The human actions.**
  - Each edit, with who made it and when, and the difference between the generated text and the text finally used.
  - The reviewer's decision: approved, rejected, or approved with changes, and the criteria applied.
- **The delivery.**
  - Where the output went, to whom, by what channel and at what time.
- **Timestamps from a consistent source.**
  - Each entry should carry a time, and the times should be comparable across systems.

> **Remember:** the generated text, the edited text and the delivered text are three different things. A useful trail keeps all three, and shows which person changed which.

**Figure 1.** The elements an audit trail links to one output event.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    E["Output event<br/>one letter, label or answer"]

    subgraph P["What produced it"]
        PV["Prompt version<br/>exact template text"]
        MD["Model identifier<br/>and settings"]
        IN["Inputs by reference<br/>document identifiers and versions"]
    end

    subgraph H["What was done to it"]
        GO["Output as generated<br/>raw text"]
        ED["Human edits<br/>who changed what"]
        RV["Reviewer decision<br/>criteria and outcome"]
    end

    DL["Delivery<br/>recipient, channel, time"]

    E ==> P
    P ==> GO
    GO ==> ED ==> RV
    RV ==> DL
    TS["Consistent timestamps<br/>on every entry"]
    TS -.-> E

    class E core
    class PV,MD,IN key
    class GO,ED,RV detail
    class DL good
    class TS accent
```

---

## Levels of Detail

An organisation rarely needs to store everything in full. It must choose how much to keep for each class of output, and that choice trades evidence against cost and privacy.

**Table 1.** Three levels of capture and what each allows the organisation to show later.

| Level | What is stored | What can be shown later | Main cost or risk |
|---|---|---|---|
| Full capture | Prompt text, filled-in variables, raw output, edits, decision | Exactly what was produced and why it was approved | Stores personal and confidential data; largest storage and access burden |
| Reference capture | Prompt version, model identifier, input identifiers and versions, output hash or copy of the delivered text, decision | The process and the delivered text; the inputs can be retrieved from their own systems | Depends on the source systems still holding the inputs at the same versions |
| Summary capture | Output identifier, time, version identifiers and decision only | That an output was produced, approved and sent | Cannot explain how the content was produced; weak evidence in a dispute |

- **Choose by consequence.** High-consequence outputs, such as those that affect a person's money, rights or safety, need full or reference capture. Low-consequence internal drafts may need only summary capture.
- **Keep the same level for a whole class.** Mixed levels within one workflow make reconstruction unreliable, because a reviewer cannot tell whether a missing field was never captured or was deliberately omitted.
- **Reproduction is not the goal.** Re-running a prompt later may not give the same output, so the stored output, not a re-run, is normally the evidence.

**Figure 2.** Retention is a set of periods chosen for each record class, not one default.

![Figure 2. Retention is a set of periods chosen for each record class, not one default.](fig-L7-retention-periods.svg)

---

## Retention Periods

- **Retention is a decision, not a default.** Each record class needs a stated period, an owner and a reason.
- **The EU AI Act sets a floor for some systems.** Deployers of high-risk AI systems must keep the logs they control for a period appropriate to the intended purpose and of at least six months (Article 26(6)), subject to other applicable law.
- **Other periods come from other sources.** Sector rules, contractual terms, limitation periods for claims and internal policy may all require longer retention. The organisation should identify the longest applicable period for each class and apply it deliberately.
- **Legal hold overrides routine deletion.** When a dispute is foreseeable, relevant records must be preserved even if their normal period has ended.
- **Deletion must be recorded too.** The organisation should be able to show that a record was deleted under a rule, when, and by whom.

> **Watch out:** six months is a minimum for one category of system, not a standard for prompt records in general. An organisation that applies it everywhere may delete the records it needs for a complaint that arrives after six months.

---

## Logging Against Privacy

The record that proves what happened is often the record that exposes personal data.

- **Accountability requires evidence.** Under the GDPR, a controller is responsible for compliance with the principles in Article 5(1) and must be able to demonstrate that compliance (Article 5(2)).
- **Records of processing are a required artefact.** Article 30 requires records of processing activities, and those records must be made available to the supervisory authority on request (Article 30(4)). An audit trail for AI-prompted outputs is a natural place to find the evidence for those records.
- **Logs are themselves processing.** A log that holds names, identifiers or case details is a store of personal data. It needs its own purpose, its own retention rule and its own access controls.
- **Minimise what the log holds.** The audit trail can often hold a reference to a record, plus a hash or identifier, rather than a copy of the personal content. Retrieval then depends on the source system still holding the content at the same version.
- **Mask where the purpose allows.** Fields not needed for reconstruction can be removed before storage, provided the removal is itself recorded.
- **Restrict access to the trail.** Reading the trail should be a controlled act, logged in turn, because the trail is itself sensitive.

**Figure 3.** A decision path for what the trail stores for each output.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    Q1{"Does the output affect a person's<br/>money, rights or safety?"}
    Q2{"Do the inputs hold personal<br/>or confidential data?"}
    Q3{"Can the inputs be retrieved<br/>at the same version later?"}
    FC["Full capture<br/>prompt, variables, raw output, edits"]
    RC["Reference capture<br/>identifiers, versions, output hash"]
    SC["Summary capture<br/>identifiers, times, decision"]
    MK["Mask unneeded fields<br/>and record the masking"]
    NO["Do not store the content<br/>store only the decision"]
    AC["Restrict access to the trail<br/>and log each read"]

    Q1 -- "yes" --> Q2
    Q1 -- "no" --> SC
    Q2 -- "yes" --> Q3
    Q2 -- "no" --> FC
    Q3 -- "yes" --> RC
    Q3 -- "no" --> MK
    MK ==> FC
    SC ==> AC
    FC ==> AC
    RC ==> AC
    NO -. "only where no lawful purpose exists" .-> SC

    class Q1,Q2,Q3 key
    class FC,RC detail
    class SC good
    class MK accent
    class NO caution
    class AC core
```

> **Watch out:** a trail that stores every personal input in full is not automatically the safest or the most accountable design. It can create a second, poorly controlled copy of the data, and it may breach the purpose limits of the original processing.

---

## Tamper Evidence

An audit trail is only as useful as the trust placed in it. If an entry could be edited after the event without trace, a reviewer cannot tell whether the record is what happened.

- **Append-only storage.** New entries are added; existing entries are not overwritten. Corrections are new entries that refer to the old one.
- **Chaining.** Each entry carries a cryptographic hash of the entry before it, so altering an earlier entry breaks every later link. The mechanism is simple to check.
- **Separation of duties.** The people who produce outputs should not be the only people who can alter the trail, and no single administrator should be able to change it silently.
- **External anchoring.** Periodic copies of the latest hash, held outside the main system, let the organisation show that the trail has not been rewritten.
- **Consistent time.** Timestamps should come from a single trusted source, so that the order of events can be argued from the record.

**Figure 4.** A hash-chained trail: each entry depends on the one before it.

![Figure 4. A hash-chained trail: each entry depends on the one before it.](fig-L7-hash-chain.svg)

---

## Retrieving Evidence After a Complaint

When a dispute arrives, the organisation needs a repeatable way to reconstruct an event.

1. **Identify the event** from the customer's reference, the date, or the output identifier shown on the delivered document.
2. **Verify the trail** by checking its chain and external anchor before relying on any entry.
3. **Reconstruct the process**: the prompt version in force on that date, the model identifier and settings, the input versions, the raw output, the edits and the approval.
4. **Check the inputs** against the source systems at the recorded versions, and note any input that can no longer be retrieved.
5. **Record the reconstruction itself**, with who carried it out and what could not be established.
6. **Report what the record shows** and no more. A trail that is silent on a point must be described as silent, not filled in from assumption.

**Figure 5.** A retrieval sequence for a disputed output.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    autonumber
    participant C as Customer
    participant T as Complaints team
    participant L as Audit trail
    participant S as Source systems
    participant R as Reviewer
    C->>T: Disputes a figure in a letter
    T->>L: Find entries for the letter reference
    L-->>T: Entries and chain check result
    T->>S: Retrieve input versions named in the trail
    S-->>T: Versions held, or a note that one is missing
    T->>R: Reconstruction for review
    R-->>T: Decision on what the record shows
    T-->>C: Explanation limited to the evidence
```

---

## Case Study (illustrative): A Fee Letter in a Regional Lender

- **Situation:** Carrow Regional Lending (illustrative) used a generative AI tool to draft explanation letters about arrears fees. About two hundred letters a week were drafted, reviewed by a team member and sent.
- **Problem:** a customer disputed a late-payment fee quoted in a letter. The lender could show the letter, but not which template and which fee schedule had produced it.
- **Diagnosis:**
  - The trail held only the delivered letter and the reviewer's name. It did not record the template version or the fee schedule revision.
  - The team could not say whether the model had been changed during the period, because no model identifier had been stored.
  - Reviewers had sometimes edited drafts in a shared document that overwrote the generated text.
- **Actions:**
  1. Moved the trail to reference capture for arrears letters: template version, model identifier, fee schedule revision, the raw output and each edit as a separate entry.
  2. Made the trail append-only, with each entry carrying the hash of the one before, and published the latest hash weekly to a store held by the compliance function.
  3. Set a retention period for arrears letters longer than the minimum that applied to the category, because complaints could arrive after the minimum period had passed.
  4. Trained reviewers to record their decision in the trail, not only in the document.
- **Result (illustrative):** when the next dispute arrived, the team established within an afternoon that the letter had used fee schedule revision 6 rather than revision 7, and that the reviewer had approved it under an old checklist. The lender could explain the error, correct the customer's account and identify the other letters affected.
- **Side effects / caveats:** storage and access costs rose. Reviewers reported that recording each edit took time at first. The reference capture depended on the fee schedules still being retrievable at their recorded versions.
- **Lesson:** the value of the trail came from recording the versions and decisions in the order they happened. A complete copy of the letter alone would have shown the error but not its cause.

> **Example (illustrative):** the entry for one letter read: template arrears-explanation v3.2; model identifier as reported at the time of the call; fee schedule revision 6; raw output; one edit to the opening sentence by reviewer 14; approved against checklist version 4; released on the recorded date.

---

## Model Documentation as a Precedent

The practice of documenting a model in a short, standard form offers a precedent for documenting outputs.

**Study card — Mitchell and colleagues (2019), "Model Cards for Model Reporting" (FAT* 2019, Atlanta)**

- **Design:** the authors proposed model cards, short documents that accompany a trained model.
- **Content:** a card reports the model's evaluation across different conditions, such as demographic or cultural groups.
- **Length:** the authors framed a card as one to two pages.
- **Companion:** the authors described model cards as complementing datasheets, which document datasets.
- **Significance:** a short, standard record that travels with the thing it describes makes later questions easier to answer. An organisation can adapt the idea to its own prompts: a short card for each prompt version, stating its purpose, the model it was tested on, its known failure cases and the person accountable for it.

> **Watch out:** a card describes what was intended and tested. It is not a record of what happened on a given day. An audit trail and a card serve different purposes, and neither replaces the other.

---

## Common Errors in Audit Design

- **Logging everything is not auditing.** A store of unread, unindexed records cannot answer a question on the day it is needed.
- **Recording the prompt but not the version.** A name that is reused for a revised template makes the record ambiguous.
- **Recording the model by name only.** The identifier as reported at the time of the call is what matters; a team's belief about the model is not evidence.
- **Keeping only the delivered text.** Without the raw output and the edits, the record cannot show whether the error came from the model, the template or the reviewer.
- **Letting the trail be edited.** A trail that a team member can quietly correct is not evidence of anything.
- **Treating the trail as the customer's record.** The trail is an internal control. Its contents may be personal data and should be shared only as the purpose allows.

---

## Open Questions

- **How much of an input must be kept to explain an output?**
  - Keeping the full input can be the only way to reconstruct a decision, but it multiplies privacy risk. The balance depends on the consequence of the output and on the lawful basis for the processing, and no settled standard yet defines it.
- **What happens when a provider changes a model without notice?**
  - The trail can record the identifier reported at the time of the call, but it cannot always show what internal change the provider made. How organisations should handle that gap is still being worked out.
- **Can reconstruction be made reproducible?**
  - Re-running a prompt may not yield the same output, so reconstruction relies on stored evidence. Whether better tooling can close this gap is uncertain.
- **Who should hold the trail?**
  - Keeping the trail with the team that produces outputs is convenient; keeping it with an independent function gives stronger assurance. The right separation depends on the organisation's size and risk.

---

## Summary

- An **audit trail** links one AI-prompted output to the prompt version, model, inputs, settings, human decisions and delivery, so that its origin can be explained later.
- Disputes such as *Mata v. Avianca* (2023) and *Moffatt v. Air Canada* (2024) show that the organisation's position depends on what it can show about the output and its process.
- Record the generated text, the edited text and the delivered text separately, and record who made each change and why.
- Choose a **level of capture** for each class of output: full, reference or summary. Match the level to the consequence and the privacy exposure.
- Set **retention periods** deliberately. Deployers of high-risk AI systems must keep the logs they control for a period appropriate to the intended purpose and of at least six months (Article 26(6)), but that is a floor for one category, not a general rule.
- Under the GDPR, the organisation must be able to demonstrate compliance (Article 5(2)), and records of processing must be available to the supervisory authority on request (Article 30(4)). Logs are themselves personal-data stores and need their own controls.
- Make the trail **tamper-evident** with append-only entries, chained hashes, separation of duties and consistent timestamps.
- When a dispute arrives, verify the trail, reconstruct the process, check the inputs at their recorded versions and report only what the record shows.
- Model cards offer a precedent: a short, standard record that travels with a model; an organisation can adapt it for prompts.

---

## Self-Check

1. List five elements an audit trail should link to one AI-prompted output, and explain why the generated text, the edited text and the delivered text must be kept separately.
2. Explain why *Mata v. Avianca* and *Moffatt v. Air Canada* both make the question of records central, even though their facts differ.
3. Distinguish full, reference and summary capture. Give one class of output suited to each.
4. A reviewer says, "We record the model name, so we know what produced the letter." What is missing from that statement?
5. Why might re-running a prompt be a weak way to reconstruct an output? What should be stored instead?
6. The EU AI Act sets a six-month minimum for logs of certain high-risk systems. Explain why an organisation should not treat six months as its retention period for all prompt records.
7. Under the GDPR, why is an audit trail both evidence of accountability and a potential source of privacy risk?
8. Describe how a hash-chained trail reveals an edit made to an earlier entry. What does the chain not prove?
9. Propose a minimal design for an entry that records a reviewer's edit to a generated draft, and say which fields protect against later disputes about who changed what.
10. An organisation stores full copies of every customer input in its audit trail. Identify two risks and propose a less exposed design that still supports reconstruction.
11. How does a model card differ from an audit trail, and why does the difference matter for an organisation adopting a new prompt?
12. A complaint arrives fourteen months after a letter was sent. Walk through the steps for retrieving evidence, and say at what point the team should stop and report the limits of the record.

### Answer Key

1. The elements are: the prompt version, the model identifier and settings, the inputs by reference, the raw output, the human edits and decision, the delivery, and consistent timestamps. The three texts differ: the generated text shows what the model produced; the edited text shows what the human changed; the delivered text shows what the customer received. Disputes can turn on any of the three, and conflating them hides who introduced an error.
2. In *Mata v. Avianca*, the court found subjective bad faith after counsel filed a brief citing non-existent decisions produced with ChatGPT; the conduct had to be assessed from the filing and the account of how it was drafted. In *Moffatt*, the tribunal held the airline liable for what its chatbot told a passenger, so the content of the exchange was central. In both, the organisation's position depended on what could be shown about the output and its process.
3. Full capture keeps prompt text, filled-in variables, raw output, edits and decision; suited to high-consequence decisions about a person's money or rights. Reference capture keeps identifiers, versions and a hash or delivered text, relying on source systems to hold the inputs; suited to routine but consequential letters. Summary capture keeps identifiers, times and decisions only; suited to low-consequence internal drafts.
4. The model name does not identify the version reported at the time of the call, the prompt version, the input versions, the settings, the raw output, the edits or the approving reviewer. Without these, the team cannot say what produced the letter.
5. Outputs can vary between runs, and the model, prompt or input may have changed since. A re-run therefore shows what the current system would produce, not what produced the disputed output. The stored output, with its version and input identifiers, is the primary evidence.
6. The six-month minimum applies to certain high-risk systems and is a legal floor for that category. Complaints, sector rules, contracts and limitation periods may require longer retention. An organisation that deletes at six months everywhere may lose evidence it later needs.
7. Accountability requires the controller to be able to demonstrate compliance, so the trail is evidence for that purpose. But the trail holds inputs and outputs that may be personal data, so it is itself a processing activity with its own purpose, retention and access risks.
8. Each entry stores the hash of the previous entry. Changing an earlier entry changes its hash, which no longer matches the link stored in the next entry, so the break shows where alteration occurred. The chain does not prove who made the change, nor that the first entry was accurate; it shows only that the record has not been altered since it was chained, and external anchoring helps show this.
9. A minimal edit entry records: the identifier of the generated draft, the reviewer's identity, the time from a consistent source, the before and after text or a difference, the reason or category of the change, the previous entry's hash, and the decision that follows. The identity and time protect against disputes about who changed what; the difference shows what changed; the link protects the sequence.
10. Risks: the trail becomes a second, poorly controlled copy of personal data, and it may be used for purposes beyond those of the original processing. A less exposed design stores references to the inputs with their versions and a content hash, masks fields not needed for reconstruction, and restricts and logs access. Reconstruction then depends on the source systems holding the same versions.
11. A model card describes a model's evaluation in a standard form; it is prepared in advance. An audit trail records what happened to specific outputs over time. The card helps an adopting organisation decide whether to use a prompt; the trail shows what it did. Confusing them leaves the organisation with a description of intent and no evidence of events.
12. Step one is to identify the event from the reference. Step two is to verify the chain and external anchor. Step three is to reconstruct the prompt version, model identifier, settings, input versions, output, edits and approval. Step four is to check whether the input versions are still retrievable after fourteen months. The team should stop and report the limits when an element cannot be established, such as a missing input version or an absent entry, and must describe that gap rather than fill it from assumption.

---

## Glossary

| Term | Meaning |
|---|---|
| Append-only storage | Storage in which new entries are added and existing entries are not overwritten. |
| Audit trail | A tamper-evident, time-ordered record linking an output to the process that produced it. |
| Chained hash | A fingerprint of each entry that includes the fingerprint of the entry before it. |
| Full capture | Storing prompt text, variables, raw output, edits and decision for an output. |
| Legal hold | A requirement to preserve records when a dispute is foreseeable, overriding routine deletion. |
| Model card | A short standard document reporting a trained model's evaluation across conditions. |
| Output event | The unit an audit trail is organised around: one letter, label or answer delivered. |
| Provenance | Where something came from and what was done to it. |
| Raw output | The text returned by a model before any human edit. |
| Reference capture | Storing identifiers and versions of the prompt, model and inputs, relying on source systems for content. |
| Summary capture | Storing only identifiers, times and decisions for an output. |
| Supervisory authority | The public body that oversees compliance with data protection law. |
| Tamper evidence | Properties that make unauthorised alteration of a record detectable. |
