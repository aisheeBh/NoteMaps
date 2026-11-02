# H.7. Versioning Prompts for Traceability

A benefits team receives a complaint that a letter gave the wrong appeal deadline, drafted with an AI tool two months earlier. The team holds the current prompt, a folder of older drafts named "final2", and no record of which wording, settings or model produced the sentence that was sent.

Reconstruction takes two weeks and ends in a plausible guess. Traceability prevents this outcome: every output can be linked to the exact prompt version, settings, model identifier and date that produced it.

> **Definition — Traceability (in prompting):** the ability to link any output to the exact prompt version, settings, model identifier, conditions and date that produced it, and to show that link later to a person who was not present when the output was made.

> **Definition — Prompt version:** one fixed wording of a prompt, together with its settings, given an identifier that is never reused for different wording.

> **Definition — Rendered prompt:** the complete text sent to the model for one request, after every template field has been filled with its value for that request.

> **Definition — Content hash:** a short fingerprint computed from a piece of text by a fixed procedure. Identical text always gives the same fingerprint, and any edit, however small, gives a different one.

> **Definition — Model identifier:** the name a provider uses for the model that served a request. It may be a dated snapshot, which stays fixed while it remains available, or an alias, which the provider can point at a different model.

**Why it matters**

- An output is the product of three things: the wording, the conditions under which it was produced, and the input. Recording only the wording leaves two of the three unexplained.
- Traceability answers the questions that arise after the fact: which version produced this output, what exactly was sent, and whether the wording or the conditions changed.
- Without it, a fault found in one output cannot be traced to its cause, and a good result cannot be reused with confidence.
- The effort is small when it is built in from the start and very large when it is reconstructed afterwards.

The general contents of a prompt record are a foundational matter for the subject. The discussion below concentrates on the link from output to version, on naming and numbering, on reproducing old outputs and on retiring versions.

---

## Three Things Change Without Anyone Editing the Prompt

A prompt that has not been touched can still produce different outputs, for three reasons.

- **The model changes.** A provider may release a new model, retire an old one, or repoint an alias to a newer model. The wording is identical, but the system producing the output is not.
- **The serving configuration changes.** Even under the same model name, the infrastructure and configuration that serve a request can change. Some providers return a fingerprint that identifies the combination in use, which makes such changes visible in the record.
- **The input and the material around it change.** A prompt that refers to "the attached policy" behaves differently when the attachment differs. When a system retrieves documents before answering, the documents in its index are part of the conditions.

> **Watch out:** a trace that records only the prompt text cannot distinguish a change of wording from a change of model. Both appear as the same symptom: "the output changed".

**Figure 1.** Deciding which recorded change can explain a different output.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S["Output differs from<br/>an earlier output"]
    Q1{"Did the rendered<br/>prompt text change?"}
    Q2{"Did settings or tools<br/>change?"}
    Q3{"Did the model identifier<br/>or serving configuration change?"}
    Q4{"Did the input or the<br/>retrieved material change?"}
    C1["Wording change:<br/>compare versions, one change at a time"]
    C2["Settings change:<br/>record the values and re-run the test set"]
    C3["Model change:<br/>re-run the same wording on the same test set"]
    C4["Input change:<br/>judge the input and its source"]
    U["Unexplained:<br/>check the record before concluding anything"]

    S ==> Q1
    Q1 -- "yes" --> C1
    Q1 -- "no" --> Q2
    Q2 -- "yes" --> C2
    Q2 -- "no" --> Q3
    Q3 -- "yes" --> C3
    Q3 -- "no" --> Q4
    Q4 -- "yes" --> C4
    Q4 -- "no" --> U

    class S core
    class Q1,Q2,Q3,Q4 key
    class C1,C2,C3,C4 detail
    class U caution
```

The order of the questions in Figure 1 matters. Wording is checked first because it is the cheapest to compare, and each later question is asked only when the earlier ones have been ruled out. An investigator who checks only the wording and finds it unchanged will often stop there, which is the most common reason an unexplained change goes unresolved.

---

## What a Version Record Must Pin Down

A version record is the stored description of one prompt version. Its fields must allow the exact request to be rebuilt in principle, and must say which conditions were in force when it ran. Table 1 lists the core attributes, the question each answers and the failure that follows when it is missing.

**Table 1.** Attributes that make a version traceable, the question each answers, and the failure when it is missing.

| Attribute | Question it answers | Failure when missing |
|---|---|---|
| Rendered text and content hash | What exactly was sent? | Only the template is kept; after the template is edited, the old request cannot be rebuilt |
| Settings as values | Under which sampling values and output limits? | A changed provider default silently alters length or variety |
| Model identifier | Which model served the request? | An alias repointed by the provider is recorded as if it were a fixed model |
| Provider fingerprint, where returned | Did the serving configuration change? | Output differences are blamed on the wording |
| Input reference | Which material was processed? | Only the prompt survives, so a wrong answer cannot be checked against its source |
| Date and time | When did it run, relative to other changes? | Events cannot be ordered against deployments and provider announcements |
| Author and reviewer | Who wrote it and who approved it? | Responsibility for the wording and its outputs is unclear |

**Figure 2.** The six groups of fields in one version record.

![Figure 2. The six groups of fields in one version record](fig-H7-version-anatomy.svg)

- **Store the rendered text, not only the template.** Templates are edited, and variables are often scattered across other systems. The rendered text is the object that was actually sent. Its content hash should be stored beside it, so that a later copy can be compared in seconds.
- **Record settings as values.** A setting left at the provider's default may change when the provider changes its defaults. Write the value into the record even when it equals the default at the time.
- **Record the seed if one is used.** OpenAI's cookbook example on reproducible outputs describes a seed parameter that gives best-effort determinism, and states that determinism is not guaranteed. The seed is part of the conditions and belongs in the record.
- **Record the provider's fingerprint when one is returned.** The same guidance describes the system fingerprint as an identifier for the combination of model weights, infrastructure and configuration that produced a completion, and advises monitoring it for changes.

> **Watch out:** a content hash proves what was sent only if it was computed from the text that was actually sent. A hash taken from the template file, or a version label typed into the body of the prompt, gives a false sense of security.

---

## Model Identifiers: Aliases and Dated Snapshots

Providers commonly offer two kinds of model name, and the kind a prompt uses changes what its trace can prove. A **dated snapshot** names a fixed release. An **alias** names a moving target that the provider can repoint to a newer release.

- **Dated snapshot.** The identifier stays the same while the snapshot remains available. Retirement is announced by the provider, typically on a deprecation page, and after retirement the identifier stops serving requests.
- **Alias.** The identifier stays the same while the provider changes its target. Outputs recorded under one alias name may come from different models on different dates.
- **Consequence for traces.** A record that says "model: current" tells an investigator nothing about the model. Where the provider's response reports which identifier served the request, that value should be recorded beside the alias that was requested.

**Figure 3.** Runs logged under an alias and under a dated snapshot, before and after the alias moves (illustrative timeline).

![Figure 3. Runs logged under an alias and under a dated snapshot, before and after the alias moves (illustrative timeline)](fig-H7-identifier-timeline.svg)

The runs in Figure 3 that were logged only under the alias, after it moved, are the ones that cannot be explained later. Runs logged under the dated identifier can be explained for as long as that snapshot is served. A dated identifier fixes the model, however, and not the output: sampling and serving configuration still produce variation, as discussed below.

---

## Naming and Numbering Versions

Each prompt version needs three names that serve different readers.

- **A stable task name**, such as `benefits-letter-deadline`. The name identifies the job the prompt does and is never reused for a different job.
- **A version label**, which people read and quote in conversation and in reports.
- **A content hash**, which systems use as a machine key. It is generated by the system, never typed by a person.

**Sequential or three-part labels**

- **Sequential integers** (version 1, version 2 and so on) are simple and carry no hidden meaning. They suit small teams, where everyone can read the change log.
- **Three-part labels** follow the pattern of Semantic Versioning 2.0.0, published at semver.org. In that specification the MAJOR number changes for incompatible changes to a public interface, the MINOR number for backward-compatible additions, and the PATCH number for backward-compatible bug fixes.

The idea transfers to prompts only after "compatible" is redefined. A prompt's interface is what downstream steps rely on: the output fields, their format, the category names a consumer expects and the meaning a consumer attaches to them. The wording itself is not the interface.

**Figure 4.** Matching kinds of prompt change to version labels, by whether downstream steps are affected.

![Figure 4. Matching kinds of prompt change to version labels, by whether downstream steps are affected](fig-H7-change-bumps.svg)

- **A patch label does not promise an unchanged behaviour.** A reworded sentence can move outputs for some inputs even when no field changes. The label therefore cannot replace the measured result, and every label should sit beside the test result that justified it.
- **A model change is not a version bump.** It changes the conditions under which the same wording runs. Logging it as a version change hides which of the two moved the result.
- **A label is never reused.** After a version is retired or withdrawn, its label is kept in the record forever, so that old outputs can still be matched to it.

---

## Linking Every Output to Its Version

The link should be created by the system that sends the request, not by the person who writes the prompt. A manual link depends on the author remembering to type it, and it breaks the first time a copy is pasted into another tool. The system assigns the version identifier, the request identifier and the time, and stores them with the response.

- **Request record.** The version identifier, the request identifier, the requested model identifier, the identifier returned by the provider if any, the settings, the time and the content hash of the rendered text.
- **Output record.** A new output identifier linked to the request identifier, the text returned, and a content hash of that text, so that later edits can be detected.
- **Review record.** Any human check, rating or correction, linked to the output identifier and to the reviewer's role. Later feedback is linked in the same way.
- **Input reference.** The input itself may be personal, confidential or restricted. Where the data rules forbid keeping a copy, the record holds a reference to the source, a hash, or an identifier in an approved store, and the access to that store is controlled.

**Figure 5.** How a trace links an audit question from any output back to the exact wording and conditions.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    V["Version record<br/>identifier, text hash, settings"]
    R["Request record<br/>request and version identifiers,<br/>model identifier, time"]
    I["Input reference<br/>held under the data rules"]
    O["Output record<br/>output identifier linked to request"]
    F["Review record<br/>linked to output identifier"]
    Q["Audit question<br/>from any output to the exact wording"]

    V ==> R
    I -.-> R
    R ==> O ==> F
    O -.-> Q
    F -.-> Q

    class V core
    class R,O key
    class I accent
    class F detail
    class Q good
```

> **Key point:** a trace is useful only if the identifiers are created automatically and stored where the output is stored. A version label that exists only in a document does not link anything.

### Worked example (illustrative): a short change log

A change log is the human-readable companion to the records. It states what changed, why, and what the test results were before and after. The figures below are illustrative and describe a prompt that extracts appeal deadlines from correspondence, tested on a fixed set of sixty documents.

- **1.0.0, 3 February: initial wording.** Model requested under an alias. Test result: 52 of 60 deadlines extracted correctly (illustrative).
- **1.1.0, 17 February: added rule.** A deadline stated as a number of days from receipt must be reported with the receipt date as its anchor. Reason: five failures in the test set had no anchor. Test result: 57 of 60, and no document that passed before now fails.
- **1.1.1, 2 March: punctuation only.** Changed one example's punctuation; no field, rule or category changed. Test result: 57 of 60, identical on all sixty documents.
- **Condition event, 1 April: alias repointed.** The provider moved the alias to a newer model, and the wording was unchanged. Re-running the test set gave 55 of 60 (illustrative). No version number changed, because the wording did not.
- **2.0.0, 24 April: output field renamed.** The downstream case system now reads `deadline_date`, not `due_date`. The change is major because a later step depends on the field name. Test result: 57 of 60 under the same alias, with the field name checked by a validation step.

> **Watch out:** without the condition event, the drop from 57 to 55 would appear to be a regression in version 1.1.1, and the team would search the wording for a cause that is not there.

The log shows the three purposes of a change log. It explains why each version exists, it ties every label to a test result, and it records changes to conditions so that the two kinds of change can be separated.

---

## Reproducing an Old Output

Reproduction is the act of re-creating an earlier output from its record, in order to check what produced it or whether the same result can be obtained again. It is more constrained than it appears, and the constraints should be known before anyone relies on a re-run.

1. **Read the output record.** Note the version identifier, the request identifier, the requested model identifier and any identifier returned by the provider.
2. **Verify the rendered text.** Retrieve the stored text and compare its hash with the stored hash. If they differ, stop. The record is damaged, and a re-run would not reproduce anything that can be trusted.
3. **Retrieve the input by reference**, under the same data rules that governed its original use.
4. **Check whether the model identifier is still served.** If it is, re-run with the recorded settings, the seed if one was used, and the retrieval snapshot if the system used one.
5. **If it is not, use a successor model only for the purpose of comparison.** Label the result as coming from a different model.
6. **Compare the result** first by the properties that matter for the task, such as the presence of a deadline and its value, and then by exact text.
7. **Record the outcome** as one of three states: reproduced exactly, reproduced in substance, or not reproduced.

**Figure 6.** The reproduction path from an output record to one of three recorded outcomes.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    A["Read the output record<br/>version, request and model identifiers"]
    B{"Does the stored hash<br/>match the rendered text?"}
    C["Stop: the record is damaged,<br/>so a re-run proves nothing"]
    D{"Is the recorded model<br/>identifier still served?"}
    E["Re-run with the recorded<br/>settings, seed and input"]
    F["Run a successor model<br/>for comparison only"]
    G{"Same text, or same<br/>properties that matter?"}
    H["Reproduced exactly"]
    I["Reproduced in substance"]
    J["Not reproduced:<br/>keep the original as evidence"]

    A ==> B
    B -- "no" --> C
    B -- "yes" --> D
    D -- "yes" --> E
    D -- "no" --> F
    E ==> G
    G -- "same text" --> H
    G -- "same properties only" --> I
    G -- "differs" --> J
    F -- "cannot reproduce the original model" --> J

    class A key
    class B,D,G key
    class E detail
    class F accent
    class C,J caution
    class H good
    class I accent
```

Exact reproduction is rare for generated text, even with a recorded seed and identical settings. OpenAI's guidance describes the seed as best effort, not a guarantee. The useful standard is therefore reproduction in substance: the same properties hold, and any difference in wording is recorded.

> **Watch out:** a re-run on a successor model does not reproduce the old output. It shows what the successor does with the same wording. Recording it as a reproduction would make a model change look like a faithful copy.

---

## Retiring Versions

A version moves through stages, and each stage has its own rule. Retirement changes status; it never deletes the record.

**Figure 7.** The stages of one prompt version, with rollback as the only way back into active use.

![Figure 7. The stages of one prompt version, with rollback as the only way back into active use](fig-H7-version-lifecycle.svg)

- **Draft.** Wording being written. Drafts are not used on real work, so they need no full record, but any draft that is later tested must be given its identifier at that point.
- **Tested.** The version has been run on the fixed test set and its results logged.
- **Active.** The version is the live wording for its task. Only one version of a task should be live at a time, unless the team is deliberately comparing two.
- **Superseded.** A later version has replaced it. It is kept so that its outputs can be traced.
- **Retired.** The version is no longer used. Its identifier is never reused.

Several rules keep retirement safe.

- **Retire when the model is retired, the task ends, or a successor has passed its tests.** A version tied to a retired model cannot be re-run, so the record should say so.
- **Find the dependants first.** Automations, saved templates and other teams' integrations may name the version or the alias. Retiring the version without updating them produces failures that look like model faults.
- **Keep rejected versions with the reason for rejection.** A recorded failure stops the same wording from being tried again and again.
- **Pair retention of versions with a retention rule for outputs.** Keeping every output forever may conflict with data protection principles, which require personal data to be limited to what is necessary for the purpose. The rule for outputs should be set deliberately, and the version records kept regardless.

> **Watch out:** deleting old drafts to tidy a library removes the evidence of why a wording was rejected, and the next person repeats the experiment.

Rollback is the only route back from superseded to active use. A rollback restores earlier wording as a new version with a new identifier, because the earlier identifier already names a particular state of the record. Reusing the old number would make the history ambiguous.

---

## What Traceability Cannot Do

Traceability is strong at answering what happened. It is weak in several other respects, and a team that expects too much from it will be disappointed.

- **It does not make the model deterministic.** Atil and colleagues (2024) tested five language models configured to be deterministic on eight tasks over ten runs, and reported accuracy shifts of up to 15 per cent between runs. A complete trace records that variation; it does not remove it.
- **It does not establish correctness.** A traced wrong answer is still wrong. The trace shows provenance, and the judgement of whether the output was right still depends on checking it against the source.
- **It cannot recover what a provider no longer serves.** Once a model is retired, its outputs can be explained but not re-generated. Traceability preserves the evidence; it does not preserve the capability.
- **It cannot see inside a closed tool.** Where a vendor's product adds its own hidden instructions or retrieval, the record can hold only what the team controls. The gap should be written down, not ignored.
- **It creates its own risks.** Stored inputs and outputs are often personal data. A trace that keeps everything can become a larger liability than the problem it solved, so access, retention and deletion must be designed with it.
- **It does not replace testing.** A version record tells the team which wording ran. Only a test shows whether it did the job.

> **Key point:** traceability answers "what produced this?" and nothing more. Its value is in making every later question answerable, not in making any single answer right.

---

## Applying the Trail in Practice

### Case study (illustrative): tracing a wrong deadline in a letter

- **Situation:** a local benefits team of eight staff uses an approved AI tool to draft letters from case notes. Each drafter keeps a personal copy of the drafting prompt.
- **Problem:** a claimant complains that a letter stated an appeal deadline of 21 days, where the policy allows 28. The letter was sent six weeks earlier, and nobody can say which prompt produced it.
- **Diagnosis / Actions:**
  1. Found three different copies of the drafting prompt in personal folders. They differed in one sentence about deadlines.
  2. Re-ran each copy on anonymised case notes under the alias then in use. The copy without the deadline sentence produced the wrong figure in four of five runs (illustrative); the other two copies did not produce it in those runs.
  3. Introduced a shared prompt registry in which the system assigns a version identifier to each request, and stores the content hash, the requested alias, any identifier returned, and the settings.
  4. Built a deadline test set of twelve cases, including the wording from the complaint, with pass criteria for each stated deadline.
  5. Set a rule that no letter may be sent from a version without a stored record and a passing test result.
- **Result (illustrative):** the team could show within a day that the letter came from a copy without the deadline rule. The original output could not be reproduced exactly, because the alias had since been repointed, and the record did not show when that happened. The team no longer needed to guess, and the faulty wording was retired with its reason recorded.
- **Side effects / caveats:** the stored inputs were personal data, so the team had to add access control and a retention limit. The registry added about a minute to each batch (illustrative).
- **Lesson:** a trace must answer "what exactly was sent, by which version, under which model" within minutes. The two-week reconstruction happened only because none of this had been recorded.

---

## Open Questions

- **How much of a provider's serving configuration can an organisation pin?**
  - Fingerprints identify a combination but do not describe its contents, so a team cannot always say what changed when the fingerprint changed.
- **Should a prompt version carry a meaning of compatibility at all?**
  - Downstream dependence on generated wording is hard to specify, so the mapping from change to label is a team agreement rather than a settled rule.
- **How long should versions, outputs and their inputs be kept?**
  - Legal duties, data protection principles, storage cost and the value of old evidence pull in different directions, and no common answer exists.
- **Can outputs be traced across providers?**
  - Each provider names and serves models differently, so a shared format for model identifiers and configuration records is not yet established.

---

## Summary

- **Traceability** links each output to the exact prompt version, settings, model identifier, input reference and date that produced it.
- **Three things change** an output without any edit to the prompt: the model, the serving configuration and the input.
- **A version record** must hold the rendered text with its hash, the settings as values, the model identifier, any returned fingerprint, the conditions of use and the evidence for the version.
- **Aliases move; dated snapshots stay fixed** while they are served. A record that names only the alias cannot show which model ran.
- **Semantic Versioning** offers a useful pattern for labels, but compatibility for a prompt means what downstream steps rely on, not the wording itself.
- **Identifiers must be created by the system** that sends the request and stored with the output, so that links do not depend on memory.
- **A change log** states each change, its reason and its test results, and records condition changes separately from wording changes.
- **Reproduction** is best described in three states; a re-run on a successor model is a comparison, not a reproduction.
- **Retirement** changes status, never deletes the record, never reuses an identifier, and requires finding every dependant first.
- **Traceability does not make a model deterministic**, does not prove correctness and cannot restore a retired model.

---

## Self-Check

1. Define traceability in prompting, and name the three things an output is the product of.
2. Why is recording only the prompt text insufficient when an output changes?
3. Name four attributes a version record must hold beyond the wording, and say what each prevents.
4. Explain the difference between a dated snapshot and an alias, and why the difference matters for an audit.
5. Why should a content hash be computed from the rendered text rather than the template file?
6. A prompt's label changes from 1.2.0 to 1.2.1 after a reworded sentence. Under what conditions is that label defensible, and what evidence should accompany it?
7. Why is a model change not a version change, and how should it be recorded?
8. Describe the seven questions a team should answer when reproducing an old output, in the order they should be asked.
9. An investigator re-runs an old prompt on a successor model and gets the same deadline but different wording. Which of the three reproduction outcomes applies, and why is the label important?
10. Outline the rules for retiring a version safely.
11. A colleague proposes deleting all draft versions to keep the library tidy. What evidence would be lost, and what rule would you put in its place?
12. A vendor tool adds hidden instructions to every request. Which parts of traceability still work, and what should the team record about the gap?

### Answer Key

1. Traceability is the ability to link any output to the exact prompt version, settings, model identifier, conditions and date that produced it, and to show that link later. An output is the product of the wording, the conditions and the input.
2. A change in the output may come from the model, the serving configuration or the input rather than the wording. Recording only the text cannot separate these causes, so an investigator who finds the text unchanged has no further lead.
3. Four of several possible attributes: the rendered text with its hash, which prevents the loss of the exact request; settings as values, which prevent silent changes to defaults; the model identifier, which shows which model served the request; and the input reference, which allows a wrong answer to be checked against its source.
4. A dated snapshot names a fixed release and keeps its identifier while it is served. An alias names a target that the provider can repoint. An audit that finds only the alias cannot say which model produced an output.
5. A hash taken from the template reflects the template, not the text sent. The rendered text, after variables are filled, is the object that was actually sent, so only its hash proves what the model received.
6. It is defensible only if the change is a reworded sentence that alters no field, category or rule that downstream steps depend on. Evidence should show the test result before and after, and confirm that no previously passing case now fails. A patch label is not a promise that behaviour is unchanged.
7. A model change alters the conditions under which an unchanged wording runs. Recording it as a version change would obscure which of the two moved the result. It should be recorded as a condition event with the identifier and the re-run results.
8. Read the output record; verify the stored hash against the rendered text; retrieve the input under its data rules; check whether the model identifier is still served; re-run with recorded settings and seed, or use a successor for comparison only; compare by properties and then exact text; record the outcome. Any step that fails should be recorded, not skipped.
9. The deadline and wording are different, so the outcome is reproduced in substance at most, and only if the properties that matter hold. The run was on a successor, so it cannot be recorded as reproduction of the original. The label matters because a re-run on a different model can look like a faithful copy.
10. Retire when the model is retired, the task ends or a successor has passed its tests. Find dependants first, including automations and other teams' integrations that name the version or alias. Keep the record with its status changed, never delete it, and never reuse the identifier.
11. Rejected wordings and the reasons they failed would be lost, so the team would repeat the same experiments. The rule should be that drafts which were tested are kept with their results and a rejection reason, and that untested scratch drafts may be removed.
12. Records of the request, the version identifier, the settings, the model identifier and the output can still be kept, and reproduction in substance can still be attempted. The hidden instructions cannot be recorded or pinned, so the team should write down the gap, state that outputs cannot be fully explained by the record, and seek the vendor's documentation on what is added.

---

## Glossary

| Term | Meaning |
|---|---|
| Alias | A provider's model name that can be repointed to a different model over time. |
| Change log | A dated record of each version, its reason and its test results before and after. |
| Content hash | A fingerprint computed from text, identical for identical text and different after any edit. |
| Dated snapshot | A model identifier that names a fixed release while it remains served. |
| Model identifier | The name a provider uses for the model that served a request. |
| Prompt version | One fixed wording of a prompt with its settings, under an identifier never reused. |
| Provider fingerprint | An identifier returned by some providers for the serving configuration used for a completion. |
| Rendered prompt | The complete text sent for one request, after template fields are filled. |
| Retirement | Changing a version's status to no longer used, while keeping its record. |
| Rollback | Restoring earlier wording as a new version. |
| Seed | A request parameter intended to make sampling repeatable, on a best-effort basis. |
| Semantic versioning | A three-part labelling pattern whose parts signal the size of an interface change. |
| Traceability | The ability to link an output to the exact conditions that produced it. |
| Version record | The stored description of one prompt version and the conditions and evidence attached to it. |
