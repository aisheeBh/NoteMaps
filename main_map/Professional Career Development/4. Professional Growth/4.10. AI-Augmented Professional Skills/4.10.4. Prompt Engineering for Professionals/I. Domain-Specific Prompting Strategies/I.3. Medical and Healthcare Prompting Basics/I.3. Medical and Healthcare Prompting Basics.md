# I.3. Medical and Healthcare Prompting Basics

A ward doctor pastes a discharge summary into an AI tool and asks for a plain-English version for the patient. The draft reads well and is mostly accurate. It also states a medication dose that does not appear in the record and drops a follow-up instruction. A nurse who checks the draft against the record catches both errors. A colleague who does not check would have given the patient the wrong document.

Healthcare is the setting where a fluent error does the most harm and where the material is most sensitive. Prompting here means stating a clinical task precisely, supplying only the material the task needs, removing identifiers before anything leaves a controlled system, asking for output that can be checked line by line, and keeping a qualified person answerable for what is used.

> **Definition — Clinical prompting:** writing instructions, context and source material for a language model for a task that touches patient care, health information or clinical documentation, so that a qualified professional can verify the output and use it safely.

**Why it matters**

- Clinical text is dense with abbreviations, units, negations ("no known drug allergies"), dates and doses. A small misreading changes the meaning of a whole sentence.
- Patient-facing text must be understood by people without medical training, and a wrong instruction in it can reach someone who acts on it.
- Documentation drafts can become part of a clinical record once signed, so an unverified sentence can outlive the session that produced it.
- Errors in health text are hard to see. A wrong dose inside a fluent summary looks exactly like a right one, and an invented reference looks exactly like a real one.

---

## Where Healthcare Prompts Are Used

Four kinds of task account for most clinical prompting. They differ in who reads the output and what happens if it is wrong.

### Summarising clinical notes

- A clinician asks for a summary of a long record, a set of laboratory results or a sequence of visits.
  - *e.g.* a three-page history condensed into the problems, medicines and open questions for a clinic letter.
- The source is the record itself, so every statement in the summary can be checked against a named entry.
- The main risk is **omission**: a summary that reads smoothly can leave out a contraindication, a pending result or a negated finding.

### Drafting patient-facing explanations

- A team asks for a leaflet or message explaining a procedure, a device, a result or a self-care routine.
  - *e.g.* a plain-language explanation of how to use an inhaler, written for a patient who has just been prescribed one.
- The audience is the patient, not a clinician, so the wording, reading level and language matter as much as accuracy.
- The safest pattern is to supply the approved clinical text and ask the model to rephrase it, rather than letting the model write the clinical content itself.

### Preparing handover and documentation drafts

- A clinician asks for a structured handover, a progress-note skeleton or a letter to a referring doctor.
  - *e.g.* a shift handover listing patients, active problems, pending tests and agreed actions.
- Documentation is a draft for the clinician to edit and sign, never a finished record.
- The risk is **attribution**: text the clinician did not observe can enter the record as if it were observed.

### Answering clinical reference questions

- A professional asks a general question about a condition, a class of drug, a test or a guideline.
  - *e.g.* what the usual monitoring is for a named drug, or what a laboratory abbreviation means.
- Reference answers depend on the date of the model's training and on whether the question is general or about a specific patient.
- The output is a starting point for a search of approved sources, not a replacement for them. A fluent reference answer can still be out of date or wrong in a detail that matters.

> **Key point:** the four tasks share one rule. The more directly the output reaches a patient, or enters a record, the more it must be checked against a source the clinician can see.

---

## How Wording and Audience Change the Output

The prompt must say who the output is for, because the same clinical content can be correct and still unusable for its reader.

### The stated audience

- A model writes for the reader it is told about. If the prompt names no audience, the register is generic and often too technical for a patient.
- Useful audience details are concrete:
  - the reader's role (patient, carer, nurse, consultant, referring GP);
  - what the reader already knows;
  - the language and the reading level required by the organisation;
  - whether the reader will act on the text alone, or will discuss it with a clinician.

### Worked example (illustrative): one explanation, two prompts

- **Situation:** a clinic needs a half-page explanation of a new blood-pressure tablet for a patient aged 70 who has no previous experience with medication leaflets.
- **Weak prompt:** "Explain this drug to the patient." The output uses terms such as "beta-blockade" and "first-pass metabolism" that the patient will not follow.
- **Stronger prompt:**
  1. The reader is a patient with no medical training, reading without help.
  2. The source text is the approved leaflet, pasted below, with identifiers removed.
  3. Use short sentences, everyday words and no more than one idea per sentence.
  4. Do not add any dosing, timing or side-effect information that is not in the approved text.
  5. End with the sentence "Ask your pharmacist or nurse if you are unsure about any part of this leaflet."
- **Result:** the second output is shorter, plainer and easier to check, because every fact in it can be traced to the approved text.
- **Conclusion:** the audience and the source boundary did most of the work. Clever wording added little.

> **Watch out:** asking a model to "make this sound reassuring" or "make this sound authoritative" changes tone, and tone can hide an error. A reassuring summary of a wrong fact is still wrong.

---

## Removing Identifiers Before Anything Is Sent

Clinical material is personal data, and before a prompt is written the clinician must decide what may leave the controlled system.

### What counts as an identifier

- **Direct identifiers** name or point to a person: names, contact details, record numbers, account numbers, device identifiers and full-face photographs.
- **Quasi-identifiers** do not name a person but can narrow them down when combined: exact dates, small places, unusual occupations, rare diagnoses and detailed family histories.
- **Free text** carries identifiers in places a form would not: a name typed into a comment, a relative mentioned in a history, a date inside a sentence.

### A recognised standard: the Safe Harbor method

Under the United States Privacy Rule (45 CFR 164.514), the **Safe Harbor** method treats health information as de-identified when eighteen categories of identifiers are removed and the organisation has no actual knowledge that what remains could identify the person. The categories include:

- names;
- geographic units smaller than a state, with a restricted rule for the first three digits of a postal code;
- all date elements except the year;
- telephone and fax numbers, and email addresses;
- Social Security numbers, medical record and health plan numbers, and account numbers;
- device identifiers and serial numbers, web addresses and IP addresses;
- biometric identifiers and full-face photographs.

The rule is United States law and applies to covered entities and their business associates. Other jurisdictions and other organisations set their own rules, which may be stricter.

> **Definition — De-identification:** removing or altering identifiers so that the information cannot reasonably be linked back to a person, judged against the rule that governs the setting.

> **Watch out:** removing the eighteen obvious fields is not enough. A rare diagnosis, an exact admission date and a village name together can identify a person even though none of them is a name. Free text, file names and document metadata also carry identifiers.

### Choosing what to send

- **Approved tools first.** Where the organisation has approved a tool for the class of data involved, and the contract covers how data is stored and used, that tool is the place for real records.
- **Synthetic or public examples second.** Where no approved tool exists, the prompt is written with an invented patient that has the same structure, so the wording can be tested without exposing anyone.
- **Minimum necessary material third.** Even inside an approved tool, the prompt should include only the parts of the record the task needs. A request to summarise one visit does not need the whole history.

**Figure 1.** A decision path before any clinical material is sent to a language model.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    T["Clinical task drafted"]
    Q1{"Does the material identify<br/>or describe a patient?"}
    Q2{"Is there an approved tool<br/>for this class of data?"}
    M["Remove direct identifiers<br/>and quasi-identifiers in free text"]
    MIN["Keep only the part of the record<br/>the task needs"]
    SYN["Use an invented case with<br/>the same structure"]
    USE["Run in the approved tool<br/>and log the use"]
    GEN["General question with<br/>no patient material"]
    V["Verify output against the source<br/>before any use"]
    X["Do not send the material"]

    T ==> Q1
    Q1 -- "no" --> GEN ==> V
    Q1 -- "yes" --> M ==> MIN ==> Q2
    Q2 -- "yes" --> USE ==> V
    Q2 -- "no" --> SYN ==> V
    X -. "if no approved route exists" .-> SYN

    class T core
    class Q1,Q2 key
    class M,MIN,GEN detail
    class USE,V good
    class SYN accent
    class X caution
```

**Figure 2.** Where identifiers hide in a clinical note, with an invented note as the illustration.

![Figure 2. Where identifiers hide in a clinical note, with an invented note as the illustration](fig-I3-identifiers.svg)

---

## Clinical Verification

Verification is the step that makes clinical prompting safe, and it cannot be delegated to the model. It is also the step most often skipped when an output reads well.

### What a clinician checks

- **Every fact against its entry.** Each dose, date, result and diagnosis in the output is matched to a line in the source record.
- **Negation and uncertainty.** "No evidence of," "ruled out," "possible" and "to be confirmed" are the words most likely to be reversed or hardened in a summary.
- **Units and numbers.** A value without its unit, or a unit converted silently, is a common error.
- **Additions.** Anything the output says that the source does not say is treated as wrong until shown otherwise.
- **Omissions.** Pending results, allergies, follow-up actions and safety-netting statements must still be present.
- **References.** A cited paper, guideline or trial is checked in an approved source before it is kept. A citation that looks correct is not evidence that it exists.

### The verification procedure

1. Read the output once for sense and tone, without the source.
2. Read it again beside the source, checking each sentence in the order of the record.
3. Mark every sentence that cannot be matched, and remove or correct it.
4. Check that the output still answers the task and has not drifted into advice the clinician did not ask for.
5. Record that the check was made and by whom, before the text is sent, filed or signed.

**Figure 3.** The sequence of checks between a clinician, a prompt, a model and the source record.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant C as Clinician
    participant P as Prompt
    participant M as Model
    participant R as Source record
    C->>P: Write task, audience and minimum material
    P->>M: Send de-identified prompt in approved tool
    M-->>C: Return draft
    C->>R: Match each sentence to an entry
    R-->>C: Confirm, correct or reject each claim
    C->>C: Record the check and the reviewer
    Note over C,R: Only checked text is filed, sent or signed
```

---

## Evidence on Model Performance

Evidence about medical performance falls into three groups: examination questions, clinical text tasks and answers to patient questions. Each group answers a different question, and none of them measures safety in a real clinic.

### Examination questions

**Study card — Kung and colleagues (2023), "Performance of ChatGPT on USMLE" (PLOS Digital Health, February 2023)**

- **Design:** ChatGPT was given public sample questions from the three United States Medical Licensing Examination steps.
- **Finding:** after indeterminate answers were excluded, scores ranged from 52.4 to 75.0 per cent across the three exams, against a passing bar of about 60 per cent.
- **Caveat:** the questions were a public sample, and the model is a 2023 system. The result describes that system on that sample, not current performance.

**Study card — Nori and colleagues (2023), "Capabilities of GPT-4 on Medical Challenge Problems" (arXiv 2303.13375, March 2023)**

- **Design:** GPT-4 was tested on USMLE practice material for Steps 1 to 3, alongside other medical challenge problems.
- **Finding:** without specialised prompt crafting, GPT-4 exceeded the USMLE passing score by more than 20 points on the practice material.
- **Caveat:** practice questions are not clinical encounters, and the authors' results describe a 2023 model.

**Study card — Singhal and colleagues (2025), "Toward expert-level medical question answering with large language models" (Nature Medicine)**

- **Design:** a model named Med-PaLM 2 was evaluated on medical question sets, including the MedQA benchmark of USMLE-style questions.
- **Finding:** on MedQA, Med-PaLM 2 reached 86.5 per cent.
- **Caveat:** the authors say that further studies are needed to validate these models in real-world settings.

> **Watch out:** these scores come from different question sets, models and years. They are not a league table, and none of them shows that a model can take a history, weigh a result or write a safe discharge letter.

**Figure 4.** Reported scores on examination-style benchmarks, shown as separate results on different test sets (schematic; not a single comparison).

![Figure 4. Reported scores on examination-style benchmarks, shown as separate results on different test sets (schematic; not a single comparison)](fig-I3-benchmark-scores.svg)

### Clinical text tasks

**Study card — Van Veen and colleagues (2024), "Adapted large language models can outperform medical experts in clinical text summarization" (Nature Medicine)**

- **Design:** eight language models were adapted to four summarisation tasks, covering radiology reports, patient questions, progress notes and doctor-patient dialogue. Ten physicians rated the summaries for completeness, correctness and conciseness against expert-written summaries.
- **Finding:** for the best adapted models, the summaries were judged equivalent to expert summaries in 45 per cent of cases and superior in 36 per cent.
- **Caveat:** the authors also analysed errors and found fabricated content in some summaries. A summary that is judged better on average still needs checking against the record.

### Answers to patient questions

**Study card — Ayers and colleagues (2023), "Comparing Physician and Artificial Intelligence Chatbot Responses to Patient Questions Posted to a Public Social Media Forum" (JAMA Internal Medicine, April 2023)**

- **Design:** 195 exchanges were drawn from a public online forum in which a verified physician had answered a public question. A chatbot was given the same questions, and evaluators compared the two sets of answers.
- **Finding:** the evaluators preferred the chatbot's responses in most comparisons, and rated them as more empathetic.
- **Caveat:** the questions were public posts, not patient-clinician encounters, and the authors said they did not know how chatbots would perform in a clinical setting.

> **Key point:** these studies show that the text a model produces can be judged useful or even better than a human draft on average. They do not show that it is safe to send without checking, and the studies themselves report limits on their findings.

---

## Known Failure Modes

### Fabricated references

**Study card — Chelli and colleagues (2024), "Hallucination Rates and Reference Accuracy of ChatGPT and Bard for Systematic Reviews" (*Journal of Medical Internet Research*, 2024)**

- **Design:** three general-purpose language models (GPT-3.5, GPT-4 and Bard) were asked to produce the references for systematic reviews on rotator cuff pathology, and their lists were compared with the references the published reviews had actually cited.
- **Finding:** the share of generated references judged hallucinated ranged from about 29 to 91 per cent across the three models.
- **Lesson:** a bibliography generated by a model is a list of candidates. Each entry must be found and read in an approved source before it is cited.

### Bias in medical answers

**Study card — Omiye and colleagues (2023), "Large language models propagate race-based medicine" (npj Digital Medicine, October 2023)**

- **Design:** four commercially available language models were tested on clinical scenarios that check for race-based medicine and widespread misconceptions about race.
- **Finding:** every model produced some answers that promoted race-based medicine, and answers to repeated questions were not always consistent.
- **Lesson:** the model's answers reflect patterns in its training text, including discredited ones. Any prompt that touches a clinical decision about people needs testing across groups before it is used.

### Automation bias

**Study card — Goddard, Roudsari and Wyatt (2012), "Automation bias: a systematic review of frequency, effect mediators, and mitigators" (Journal of the American Medical Informatics Association, volume 19)**

- **Design:** a systematic review of research on how clinicians and other users respond to advice from decision-support systems.
- **Finding:** users can accept erroneous advice from such systems, and the review examined which factors make this more likely and which interventions reduce it.
- **Mitigators:** the review examined training, an explicit emphasis on the user's own accountability, and design choices such as where advice appears on the screen.
- **Lesson:** a fluent, confident draft invites the same acceptance. The clinician must remain an active checker, not a signer of whatever appears on the screen.

> **Watch out:** the most dangerous failure is not the obviously wrong answer. It is the answer that is almost right, placed where a tired reader will accept it.

### Failures that appear in routine clinical text

- **Omitted negation.** "No history of" becomes "history of", reversing the meaning of a sentence.
- **Dropped qualifiers.** "Possible," "to be confirmed," and "resolved" are flattened into plain statements.
- **Stale knowledge.** A model's answer about a drug, guideline or test may reflect an earlier version of the advice. Current guidance must come from an approved, dated source.
- **Silent unit change.** A value in one unit is converted, rounded or restated without notice.
- **Wrong patient.** A summary mixes two records with similar names or dates when both are pasted into one prompt.

**Figure 5.** The layers of trust in a clinical draft, from the record that holds the facts to the clinician who answers for the output (schematic).

![Figure 5. The layers of trust in a clinical draft, from the record that holds the facts to the clinician who answers for the output (schematic)](fig-I3-layers-of-trust.svg)

**Figure 6.** Each common failure mode, the check that catches it and the point in the workflow where the check belongs.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    F1["Fabricated reference"]
    F2["Race-based or biased content"]
    F3["Reversed negation or qualifier"]
    F4["Silent unit change"]
    F5["Automation bias in the reviewer"]
    C1["Match each citation to an<br/>approved source before use"]
    C2["Test the prompt across groups<br/>before clinical use"]
    C3["Match negated and uncertain<br/>sentences word for word"]
    C4["Compare every value and unit<br/>with the record"]
    C5["Require a named reviewer who<br/>checks each claim in the draft"]
    W["Verification before filing,<br/>sending or signing"]

    F1 ==> C1
    F2 ==> C2
    F3 ==> C3
    F4 ==> C4
    F5 ==> C5
    C1 --> W
    C2 --> W
    C3 --> W
    C4 --> W
    C5 --> W

    class F1,F2,F3,F4,F5 caution
    class C1,C2,C3,C4,C5 key
    class W good
```

---

## Responsibility and Governance

- **The clinician answers for the output.** Signing a document certifies that the clinician has checked it, whatever tool produced the draft. "The model wrote it" is not an account of why an error reached a patient.
- **The organisation approves tools and data routes.** Individuals should not decide alone which tool may receive which material. Approval includes the terms on data storage and reuse.
- **Disclosure follows the local rule.** Where an organisation or regulator requires the use of an AI tool in a clinical document to be recorded, the record must say how the draft was produced and who checked it.
- **Review must be real.** A review that is recorded but not performed is worse than no review, because it gives a false assurance to the next reader.
- **Patients' questions are not a test bed.** A prompt tuned on real patient messages must be developed under the governance that covers those messages, with consent and privacy rules applied.

---

## Case Study (illustrative): Discharge Letters at a Community Hospital

**Riverbank Community Hospital (illustrative)** is a 220-bed hospital whose medical wards write discharge letters to general practitioners.

- **Situation:** the ward team began using an AI tool to turn their dictated notes into draft letters. Each doctor wrote a different prompt, and the drafts varied in length and in the detail given for medicines.
- **Problem:**
  - Two drafts were sent to general practitioners with a medicine dose that did not match the discharge prescription.
  - One draft was built from a note that included a patient's full address and date of birth, because the doctor pasted the whole note into an unapproved personal account.
  - Reviewers were signing letters without matching each claim to the record.
- **Diagnosis:**
  - No shared specification existed for what a discharge letter must contain or which fields the model should draw from.
  - The tool was chosen by individuals, and no approved data route existed for patient-identifiable notes.
  - The sign-off step had become a formality, so errors passed through it.
- **Actions:**
  1. Wrote one specification for the letter: required fields, the source sections it may draw from, and a rule that medicines are copied from the discharge prescription, not generated.
  2. Moved the work to an approved tool with a data-processing agreement, and required identifiers to be removed from the prompt by a fixed procedure.
  3. Built a test set of fifteen invented discharge notes with a range of medicine changes and negated findings, and scored each prompt version against it.
  4. Replaced the signature with a visible check: the reviewer marks each medicine and each date against the prescription before signing.
- **Result (illustrative figures):** on the test set, medicine errors fell to none in the final version, and reviewers reported that the check took about four minutes per letter.
- **Side effects and caveats:** the checking step took longer than the doctors expected, and the test set did not include every type of discharge, so new patterns still needed review.
- **Lesson:** the fix came from the specification, the data route and a real check against the source. The wording of the prompt mattered least.

---

## Open Questions

- **How well do exam and benchmark scores predict safe clinical use?**
  - Examinations use structured questions with one best answer; clinical work involves incomplete and conflicting information. The link between the two is not established.
- **Will tools with clinical grounding reduce the checking burden?**
  - Retrieval from approved guidelines may reduce some errors, but it can also produce confident misreadings of the retrieved text. The net effect is not yet measured across settings.
- **Can patients safely receive model-drafted explanations without clinician rewriting?**
  - Early studies are encouraging on average, but the rate of rare harmful errors is hard to measure in small studies.
- **How should disclosure of AI assistance in clinical records be handled?**
  - Practice differs between organisations and countries, and the rules are still developing.
- **Who is responsible when a model draft is accepted and later found to be wrong?**
  - The answer depends on the setting, the signing practice and the governance of the tool, and it is not settled.

---

## Summary

- **Clinical prompting** states a clinical task precisely, supplies only the needed material, removes identifiers, and asks for output a qualified person can check.
- The four common tasks are **summarising notes**, **drafting patient explanations**, **preparing handover and documentation drafts**, and **answering reference questions**; the closer the output is to a patient or a record, the stricter the check.
- The **stated audience** changes the output: a patient needs plain language and approved clinical text, not a model's own clinical content.
- **De-identification** is more than removing names. Quasi-identifiers and free text can identify people; the rule that governs the setting decides what is allowed.
- The **Safe Harbor** method in United States law lists eighteen categories of identifiers, and other jurisdictions have their own rules.
- Verification means matching each fact, negation, unit and reference to the source, and recording the check before anything is sent or signed.
- Examination scores such as Kung and colleagues (2023), Nori and colleagues (2023) and Singhal and colleagues (2025) show strong performance on test questions, but they do not establish safety in clinical work.
- Van Veen and colleagues (2024) and Ayers and colleagues (2023) show that model text can be rated well on average, and each study found errors or limits that still required clinicians.
- Known failures include **fabricated references**, **race-based and biased content**, **automation bias**, reversed negations and silent unit changes.
- The clinician answers for every signed output, and the organisation governs which tools and data routes are allowed.

---

## Self-Check

1. Define clinical prompting and explain why the setting makes fluent errors especially dangerous.
2. Name the four common healthcare prompting tasks and state which one carries the highest risk of attribution error.
3. Why does the stated audience matter for a patient explanation, and what should the prompt contain to make it concrete?
4. Explain the difference between a direct identifier and a quasi-identifier, with one example of each.
5. Why is removing names from a note not sufficient to de-identify it? Give a realistic example.
6. Describe the Safe Harbor method in general terms and state one limit of applying it.
7. Set out the verification procedure a clinician should follow before a draft leaves the department.
8. What do the Kung and colleagues (2023) results show, and what do they not show about clinical use?
9. Compare the Med-PaLM 2 and Kung and colleagues results. Why is a direct ranking misleading?
10. What did the Van Veen and colleagues (2024) reader study find, and why does the fabricated content matter even when summaries are rated highly?
11. A patient-question study found chatbot answers rated higher than physician answers. List two limits that should prevent a clinic from replacing clinicians with that tool.
12. Explain automation bias and name two mitigations described in the systematic review of decision support.
13. A draft letter says "no evidence of infection" where the record says "infection not excluded". Which failure mode is this, and how should it be caught?
14. Design a minimum safe procedure for a team that wants to use an AI tool for handover drafts on a medical ward, covering data, prompt, verification and sign-off.

### Answer Key

1. Clinical prompting is writing instructions, context and source material for a model for a task touching patient care, so that a qualified person can verify and safely use the output. Errors are dangerous because fluent output looks correct, and a wrong dose or invented reference is hard to see without a check against the source.
2. The four tasks are summarising notes, drafting patient explanations, preparing handover and documentation drafts, and answering reference questions. Documentation drafts carry the highest attribution risk, because text the clinician did not observe can enter a record as if observed.
3. The same content can be correct and unusable for its reader. A patient needs short sentences, everyday words and the approved clinical text. The prompt should name the reader, what they know, the reading level required, and the source boundary.
4. A direct identifier names or points to a person, such as a name or medical record number. A quasi-identifier does not name anyone but narrows them down when combined, such as an exact admission date with a small village and a rare diagnosis.
5. Other fields and free text can identify people. A rare diagnosis, an exact date and a small place together can identify a person even though no name appears, and a name may also appear in a free-text comment.
6. Safe Harbor treats information as de-identified when eighteen categories of identifiers are removed and the organisation has no actual knowledge that the remainder could identify the person. A limit is that the organisation must still judge what remains, so removing the listed fields is not automatically enough.
7. Read the output once for sense, then match each sentence to the source record, mark unmatched or altered sentences, check that the output answers the task without added advice, and record the check and the reviewer before the text is sent or signed.
8. The model scored between 52.4 and 75.0 per cent across three USMLE-style exams, against a passing bar of about 60 per cent, on a public sample of questions with a 2023 model. It does not show performance on clinical encounters or on current models.
9. The two results use different question sets, models and years. Med-PaLM 2 reached 86.5 per cent on MedQA, and the Kung and colleagues study used a different public set. Ranking them as if they were the same test is misleading.
10. Ten physicians rated the best adapted models' summaries as equivalent to expert summaries in 45 per cent of cases and superior in 36 per cent. The authors also found fabricated content in some summaries, so an average rating does not remove the need to check each claim.
11. The questions were public forum posts rather than patient-clinician encounters, and the authors did not know how such tools would perform in a clinical setting. Empathy ratings also do not show that answers are safe or complete.
12. Automation bias is the tendency to accept advice from a system even when it is wrong. The review examined mitigators including training and an explicit emphasis on user accountability, and design choices such as the position of advice on screen.
13. It is a negation error: the qualifier "not excluded" has been reversed into a definite statement. It is caught by matching each negated and uncertain statement to the source wording during verification.
14. A safe procedure would: use an approved tool with a data-processing agreement; remove identifiers and send only the handover fields needed; write one specification listing fields and sources, with medicines copied from the record and not generated; test the prompt on invented cases before use; have the clinician match each claim to the record before signing; and log the draft, the reviewer and the date.

---

## Glossary

| Term | Meaning |
|---|---|
| Automation bias | Accepting a system's advice even when it is wrong. |
| Clinical prompting | Writing instructions and source material for a model for a task touching patient care, so that output can be verified. |
| De-identification | Removing or altering identifiers so information cannot reasonably be linked back to a person. |
| Direct identifier | A field that names or points to a person, such as a name or record number. |
| Fabricated reference | A citation produced by a model that does not correspond to a real source. |
| Negation | A statement that something is absent or excluded, which can be reversed in summarising. |
| Quasi-identifier | A detail that does not name a person but can narrow them down when combined with others. |
| Safe Harbor method | A United States de-identification method that removes eighteen categories of identifiers. |
| Source record | The clinical record against which every claim in a draft is checked. |
| USMLE | The United States Medical Licensing Examination, used as a benchmark for medical question answering. |
