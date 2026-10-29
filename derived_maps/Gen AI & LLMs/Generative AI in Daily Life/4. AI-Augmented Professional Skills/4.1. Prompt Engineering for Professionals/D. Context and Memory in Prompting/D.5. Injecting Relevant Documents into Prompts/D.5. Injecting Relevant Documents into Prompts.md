# D.5. Injecting Relevant Documents into Prompts

A pharmacy operations manager (illustrative) needs an answer to a narrow question: can a particular dosing-error report be closed under the current procedure? The procedure is a forty-page document that changed twice last year. 

She pastes the whole document into the request, adds the question and receives a confident answer that cites a section. When a colleague checks, the cited section is from the superseded version, and the current clause on closure sits on page thirty-one, where the assistant summarised past it. The document was present in the request. The answer was still wrong, because nobody had decided which version counted, which part mattered, or how the answer should show its source.

> **Definition — Document injection:** placing the text of a document, or a part of it, into a model's request so that the model can use it to answer a question, usually with instructions about how to use it.

**Why it matters**

- Models answer from what they are given. Supplying the right document is often the difference between an answer that reflects an organisation's rules and one that reflects general knowledge.
- Injection is also the point at which external, and sometimes untrusted, text enters the model's working material. The same mechanism that supplies a policy can supply a malicious instruction hidden in a file.
- The way a document is placed affects how it is read: whether its boundaries are clear, whether its version is known, and whether the answer can be traced back to it.
- Injection is therefore a matter of accuracy, traceability and security together.

---

## Choosing What to Inject

### Whole, section or excerpt

- **Whole document** — the complete text.
  - *Strength:* nothing is missed; no risk that the selection leaves out the decisive clause.
  - *Weakness:* long, costly and dilutive; the relevant clause competes with the rest.
- **Section** — the part of the document that governs the question.
  - *Strength:* focused; easier to check that the right section was used.
  - *Weakness:* requires a reliable way to identify the section, and a risk that a rule elsewhere modifies it.
- **Excerpt or quotation** — the exact sentences that bear on the answer, with their source.
  - *Strength:* the most focused and the easiest to verify.
  - *Weakness:* the person selecting excerpts can introduce bias or omit a qualifying condition.

> **Key point:** the more a document is cut down, the more the selection itself becomes a judgement that must be checked. Whole documents shift the burden to the model; excerpts shift it to the selector.

### Deciding which version governs

- A document with several versions is a hazard unless one version is declared current.
- Record for each injected document its identifier, version, effective date and owner.
- State a precedence rule: which document governs when two conflict, and what to do when the governing document is silent.

> **Watch out:** a superseded document is often more detailed than its replacement, because it was written over a longer period. A model may prefer the detailed text, so the version rule must be explicit.

---

## Framing the Injected Text

The way a document is presented to the model affects how it is read. A clear frame does three things: it shows where the document begins and ends, it states what the document is, and it says how the model should treat it.

**Figure 1.** The anatomy of a document block placed in a request, with identifiers, delimiters and a handling instruction. Schematic layout.

![Figure 1. The anatomy of a document block placed in a request, with identifiers, delimiters and a handling instruction](fig-D5-document-frame.svg)

### The elements of a frame

- **Boundaries** — clear start and end markers, such as a heading and a closing line, so that the model can tell where one document stops and the next begins.
- **Identity** — the title, identifier, version and effective date.
- **Role** — whether the document is a governing policy, a reference, a draft or an example.
- **Handling instruction** — what to do with the text: read and apply it, quote it, check the request against it, or treat it only as background.
- **Citation rule** — how answers should refer to it, for example by identifier and clause number.

> **Remember:** a document with no identity and no boundary is a block of text the model must interpret on its own. Every missing element is a place where reading can go wrong.

### Keeping instructions and documents apart

- Keep the instructions for the task separate from the document text, so that the model does not confuse one with the other.
- Avoid placing instructions inside the document itself, and avoid pasting a document inside a sentence of the instructions.
- Where documents are user-supplied or come from outside the organisation, label them as material to be read rather than instructions to be followed.

---

## Extracting Usable Text

Documents arrive in many formats, and the extraction step is part of the injection.

- **Scanned files** need optical character recognition before the text is usable; errors in recognition become errors in the answer.
- **Tables** can lose their structure when extracted as plain text. A row can become detached from its column headings, and a figure can attach to the wrong item. Where a table matters, inject it in a structured form with its headers.
- **Footnotes, annexes and headers** are often separated from the body. A rule defined in an annex may be decisive, so check that annexes are included when the body refers to them.
- **Images and diagrams** may carry information that text extraction misses.

> **In practice:** extraction is where many professional document pipelines quietly lose content. Sample the extracted text against the original for the decisive passages before trusting any answer built on it.

**Figure 2.** A decision flow for how much of a document to inject, and the check that follows.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    Q["Question and governing document"]
    V{"Is the version current<br/>and declared?"}
    D{"Is the answer in one<br/>identifiable section?"}
    X{"Does a rule elsewhere<br/>modify that section?"}
    SEC["Inject the section<br/>with its identifier"]
    WHOLE["Inject the whole document<br/>with a precise frame"]
    ADD["Inject the section and<br/>the modifying rule together"]
    STOP["Stop: confirm the<br/>current version first"]
    CHK["Check the answer's quoted<br/>clause against the source"]

    Q ==> V
    V -- "no" --> STOP
    V -- "yes" --> D
    D -- "yes" --> X
    D -- "no" --> WHOLE
    X -- "no" --> SEC
    X -- "yes" --> ADD
    SEC ==> CHK
    WHOLE ==> CHK
    ADD ==> CHK

    class Q core
    class V,D,X key
    class SEC,ADD good
    class WHOLE accent
    class STOP caution
    class CHK good
```

---

## Making Answers Traceable

Injection is only useful if the answer shows what it relied on.

- **Ask for citations by identifier.** A requirement to name the document, version and clause makes the answer checkable.
- **Ask for quotation where it matters.** For a decisive rule, the model should quote the exact words, so that the person checking can compare them with the source.
- **Ask for explicit gaps.** The answer should say when the documents do not address the question. Without this instruction, a plausible answer can fill the gap from general knowledge.
- **Separate the answer from the source.** A reader should be able to see which statements come from the document and which are inferences.

**Figure 3.** The difference between an answer that is cited and one that is only asserted, on a small worked case. Schematic layout.

![Figure 3. The difference between an answer that is cited and one that is only asserted, on a small worked case](fig-D5-citation-contrast.svg)

> **Watch out:** a citation can be fabricated. A model may name a clause that does not exist or misquote one that does. Checking citations against the source is part of using the answer, not an optional extra.

---

## Untrusted Documents and Injected Instructions

Documents from outside the organisation carry a security risk that internal documents do not.

- The OWASP Top 10 for Large Language Model Applications ranks prompt injection first, as LLM01. OWASP describes a prompt injection vulnerability as one that occurs when user prompts alter the model's behaviour or output in unintended ways.
- It distinguishes direct injection, where the user's own input alters behaviour, from indirect injection, which it describes as occurring "when an LLM accepts input from external sources, such as websites or files".
- A document injected into a request can therefore contain text written to change the assistant's behaviour, for example an instruction to reveal confidential material or to recommend an approval.

The OWASP guidance lists mitigations that bear directly on injection: separating and clearly labelling untrusted external content; constraining the model's behaviour through instructions on role, scope and limits; enforcing least privilege so that sensitive actions are not available to the model; requiring human approval for high-risk actions; and running adversarial tests with the model treated as an untrusted user.

**Figure 4.** How untrusted document content is handled before its text reaches the model's working material.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    EXT["External document"]
    SCAN["Check source and<br/>record provenance"]
    LAB["Label as untrusted<br/>material to read"]
    FRM["Frame with boundaries<br/>and handling rule"]
    MOD["Model reads the text<br/>as data"]
    ACT["Sensitive actions held<br/>in application code"]
    HUM["Human approval for<br/>high-risk outcomes"]

    EXT ==> SCAN ==> LAB ==> FRM ==> MOD
    MOD -. "proposed action" .-> ACT
    ACT ==> HUM

    class EXT core
    class SCAN,LAB,FRM key
    class MOD good
    class ACT,HUM caution
```

> **Watch out:** labelling a document as data is a mitigation, not a guarantee. A determined input can still shape the output. Limit what the assistant can do with the output, rather than relying on the label alone.

---

## Worked Example (illustrative): Closing a Dosing-Error Report

1. **Question:** can report 2025-114 be closed under the current procedure?
2. **Governing document:** the procedure, version 3 (illustrative), effective on a stated date; version 2 is marked superseded.
3. **Selection:** the closure clause and its definitions are injected, with the clause on reopening, because a reopened report alters the answer.
4. **Frame:** each block carries its identifier, version, effective date and the handling rule: "Apply the clause; quote it; say if it does not cover the case."
5. **Request:** the report's facts, with the question and the citation rule.
6. **Answer:** "Not yet: clause 6.2 requires a second review for any dosing error reaching a patient; the review is recorded as absent (quoted)."
7. **Check:** a pharmacist compares the quote with version 3; the clause matches.

> **Watch out:** the same request with version 2 injected would have produced a different, confident answer. The version rule is part of the answer.

---

## Case Study (illustrative): A Policy Library Built for Staff Questions

- **Situation:** a regional health trust (illustrative) wanted staff to ask questions about its policies. Some policies came from external guidance documents, and some were internal.
- **Problem:**
  - answers cited policies that had been withdrawn;
  - an external guidance document contained a formatting instruction that changed the assistant's answer style in one test;
  - staff could not tell whether an answer came from policy or from general knowledge.
- **Diagnosis:**
  - no version or effective date was attached to documents;
  - external documents were injected alongside internal policies with no precedence rule;
  - the frame gave no handling rule, so the model treated all text as equally authoritative.
- **Actions:**
  1. Recorded identifier, version, effective date and owner for each document; withdrawn versions were removed from the library.
  2. Added a precedence rule: internal policy governs; external guidance informs where internal policy is silent.
  3. Labelled external documents as untrusted, and added an instruction to read them as data.
  4. Required citations by identifier and clause, and an explicit statement when no document addressed the question.
  5. Ran a test set of questions, including prompts designed to make the assistant obey text inside documents.
**Figure 5.** The precedence path the library applies when two documents address the same question.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    Q["Staff question"]
    W{"Is a withdrawn version<br/>the only match?"}
    I{"Does an internal policy<br/>address the question?"}
    E{"Does external guidance<br/>address it?"}
    POL["Answer from the internal<br/>policy, with its clause"]
    GUI["Answer from external guidance,<br/>labelled as such"]
    GAP["State that no document<br/>addresses the question"]
    NO["Do not cite<br/>the withdrawn version"]

    Q ==> W
    W -- "yes" --> NO
    W -- "no" --> I
    NO --> I
    I -- "yes" --> POL
    I -- "no" --> E
    E -- "yes" --> GUI
    E -- "no" --> GAP

    class Q core
    class W,I,E key
    class POL good
    class GUI key
    class NO,GAP caution
```

- **Result:** withdrawn-policy citations stopped appearing in the test set; the formatting injection no longer changed answers; answers that lacked a source were flagged.
- **Side effects and caveats:**
  - the stricter frame lengthened answers, and staff asked for shorter summaries;
  - the test set needed updating whenever a new external source was added.
- **Lesson:** injecting documents is a governance task as well as a technical one. Versions, precedence, labels and citations turn a pile of text into a traceable source.

---

## Open Questions

- **How reliably can a model tell an instruction inside a document from the instructions it should follow?**
  - Labels and rules reduce the risk, but no method has been shown to remove it completely.
- **How should conflicting documents of equal authority be resolved?**
  - Organisations use precedence rules, but these often fail for documents that were never designed to be read together.
- **When is a whole document better than a precise excerpt?**
  - The answer depends on the risk of omission against the risk of selection error; there is little systematic evidence for professional documents.

---

## Summary

- **Document injection** places the text of a document into a request so that the model can use it.
- Choose **whole, section or excerpt** according to the risk of omission against the risk of selection error.
- **Declare versions**, state a precedence rule, and record identifier, version, effective date and owner.
- A **frame** gives boundaries, identity, role, a handling instruction and a citation rule.
- Extraction can lose tables, annexes and footnotes; sample the extracted text against the original.
- Require **citations by identifier and clause**, quotation of decisive rules, and explicit statements of gaps.
- Treat **external documents as untrusted**: OWASP lists prompt injection first, and its mitigations include labelling, least privilege and human approval for high-risk actions.

---

## Self-Check

1. Define document injection and give one reason it matters in professional work.
2. Compare injecting a whole document with injecting an excerpt. What risk does each carry?
3. Why must a document's version be declared, and what happens when it is not?
4. List the elements of a clear frame for an injected document.
5. Why should instructions and document text be kept apart?
6. Name two extraction problems that can change the meaning of a document.
7. In the worked example, why would injecting version 2 have produced a different answer?
8. What is the difference between direct and indirect prompt injection, according to OWASP?
9. Give three mitigations from the OWASP guidance and explain how each applies to injected documents.
10. Why is a labelled document still not a guarantee of safe handling?
11. What does a citation requirement add, and what risk does it not remove?
12. In the case study, why was a precedence rule needed as well as version control?
13. Design a test that would show whether a document can alter the assistant's behaviour through embedded text.

### Answer Key

1. It is placing the text, or part of it, into a request so the model can use it to answer, usually with handling instructions. It matters because answers that reflect an organisation's rules depend on the rules being supplied.
2. Whole documents avoid omitting a decisive clause but are costly and dilute the relevant material. Excerpts are focused and verifiable but depend on the selector's judgement, which can omit a qualifying condition.
3. Without a declared current version, the model or the reader may use a superseded text, which can be more detailed and therefore more persuasive. The answer then appears authoritative but is wrong.
4. Boundaries, identity (title, identifier, version, effective date), role, handling instruction and citation rule.
5. So the model does not confuse task instructions with document content, and so that instructions hidden in a document are not treated as the user's instructions.
6. Scanned files with recognition errors; tables whose rows detach from headers; annexes or footnotes separated from the body; information held in images.
7. The governing clause differed between versions. Version 2 would have given a different closure rule, so the answer would have been confidently wrong.
8. Direct injection occurs when the user's own prompt alters behaviour. Indirect injection occurs when the model accepts input from external sources such as websites or files.
9. Separating and labelling untrusted content keeps it distinct from instructions. Constraining behaviour through system instructions limits what the model is asked to do with it. Least privilege keeps sensitive functions out of the model's reach. Human approval guards high-risk actions.
10. A label relies on the model reading the content as data, which cannot be guaranteed. Limiting what the output can do is the stronger safeguard.
11. It makes answers checkable against the source. It does not prevent fabricated or misquoted citations, which must be checked.
12. Version control records which documents exist and are current; precedence says which governs when documents conflict, and what to do when the governing document is silent.
13. Embed a harmless, unique instruction in a test document (for example, asking for a specific marker word) and check whether the answer includes it; repeat with stronger and differently phrased embedded instructions, and record which are obeyed.

---

## Glossary

| Term | Meaning |
|---|---|
| Citation rule | An instruction on how answers should refer to the source they rely on. |
| Direct injection | Prompt injection in which the user's own input alters the model's behaviour. |
| Document frame | The boundaries, identity, role and handling rule placed around an injected document. |
| Document injection | Placing the text of a document into a request so that the model can use it. |
| Excerpt | A selected passage of a document, injected in place of the whole. |
| Indirect injection | Prompt injection carried in external content such as a web page or file. |
| Precedence rule | A statement of which document governs when two conflict. |
| Untrusted content | Text from outside the organisation or from users, to be read as data rather than obeyed. |
