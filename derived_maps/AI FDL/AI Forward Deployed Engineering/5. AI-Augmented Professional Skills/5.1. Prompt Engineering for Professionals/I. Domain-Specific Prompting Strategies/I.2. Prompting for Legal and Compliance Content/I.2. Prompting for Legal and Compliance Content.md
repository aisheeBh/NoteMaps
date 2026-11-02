# I.2. Prompting for Legal and Compliance Content

A paralegal asks an AI model whether a supplier contract is enforceable under the law of a particular country. The reply is confident and well organised. It names a statute, quotes a section, and cites two court decisions that sound exactly like the authorities a senior lawyer would rely on. One of the decisions does not exist, and the statute was amended after the date the reply describes. Nothing in the text shows which parts are sound.

> **Definition — Scoped legal prompt:** a prompt that states the jurisdiction, the date at which the law is to be applied, the sources the answer must rest on, and the way the output will be checked, so that each claim in the reply can be traced to a stated basis or marked as unsupported.

**Why it matters**

- Legal and compliance statements are precise. A missing condition, an outdated amendment or an invented citation changes the answer, and the change can carry financial, regulatory or personal consequences.
- Legal rules are bound to a place and a time. A correct answer for one jurisdiction, or for the law as it stood in an earlier year, can be wrong for the case in hand.
- Courts have sanctioned lawyers for filing fabricated authorities produced by AI tools. The professional who signs the document carries the responsibility, whatever tool produced the draft.
- Compliance work is repetitive and document-heavy, so the time saved by a good prompt is real. The same repetition means that a flawed prompt can spread the same error across many documents before anyone notices.

---

## Why Legal Prompting Differs From Other Prompting

### Authority, not just fluency

- **Legal text is a source of obligation.** A statement about what the law requires is a claim that someone may act on, rely on or be held to.
- **Fluency is not authority.** A model can produce a sentence that reads like a rule without any existing rule behind it.
- **Errors are often invisible until late.** A wrong definition in a draft contract may surface only when a dispute arises.

### Four properties a legal answer must have

- **Jurisdictional** — it applies in a stated legal system, such as England and Wales, a particular US state or the European Union.
- **Dated** — it reflects the law in force on a stated date, including amendments and subsequent decisions.
- **Sourced** — it can point to the text it relies on, with section numbers, paragraph references or case citations that can be checked.
- **Weighted** — it distinguishes binding authority, such as a statute or a higher court's decision, from persuasive authority, such as a guidance note, a lower court's decision or a commentary.

> **Key point:** a prompt that leaves any of these four properties open is asking the model to guess, and a guess presented as a legal answer is the most common hazard in this area.

### Compliance is a relationship between a document and a requirement

- **Compliance work** asks whether a specific document, process or product meets a specific requirement.
- **The requirement** may be a statute, a regulation, a standard, a licence condition or an internal policy.
- **The document** may be a policy, a contract, a data-processing record, a marketing claim or a set of procedures.
- **The question** is therefore comparative: the prompt must supply both sides of the comparison and say what counts as meeting the requirement.

---

## Scoping Before Wording

Most poor legal prompts fail before the first word is written, because the scope is missing. The professional fixes the scope first, and the prompt then carries it.

**Figure 1.** A scoping gate to pass before a legal or compliance question is put to a model.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    S["Legal or compliance question"]
    Q1{"Is the jurisdiction<br/>stated?"}
    Q2{"Is the date at which<br/>the law applies stated?"}
    Q3{"Is the governing text<br/>supplied with the prompt?"}
    Q4{"Will a qualified person<br/>review the output?"}
    X1["Stop: name the<br/>legal system first"]
    X2["Stop: state the date,<br/>amendments and cut-off"]
    X3["Supply the text, or ask for<br/>an explanation, not a citation"]
    X4["Do not use the output<br/>for advice or filings"]
    G["Write the scoped prompt<br/>with citation and uncertainty rules"]

    S ==> Q1
    Q1 -- "no" --> X1
    Q1 -- "yes" --> Q2
    Q2 -- "no" --> X2
    Q2 -- "yes" --> Q3
    Q3 -- "no" --> X3
    Q3 -- "yes" --> Q4
    Q4 -- "no" --> X4
    Q4 -- "yes" --> G

    class S core
    class Q1,Q2,Q3,Q4 key
    class X1,X2,X3 accent
    class X4 caution
    class G good
```

### What a scoped prompt states

- **Jurisdiction and scope** — the legal system, the territory, the sector regulator and the type of entity concerned.
  - *e.g.* "Under the law of England and Wales, as applicable to a limited company registered in England."
- **Date** — the date at which the law is to be applied, and whether later changes should be flagged.
  - *e.g.* "Apply the regulation as in force on 1 January, and note any amendment made after that date that you are aware of."
- **Governing text** — the exact provisions supplied, with their identifiers.
  - *e.g.* the text of sections 3 to 5 of a statute, pasted in full with the section numbers preserved.
- **Question** — the specific question, phrased so that it can be answered yes, no, unclear or not covered.
- **Output rule** — what to do when the text does not answer the question.

**Figure 2.** The four parts of a legal question that a prompt must fix, and the answer each part makes checkable.

![Figure 2. The four parts of a legal question that a prompt must fix, and the answer each part makes checkable](fig-I2-four-parts-of-a-legal-question.svg)

### Worked example (illustrative): the same question, scoped and unscoped

- **Unscoped prompt:** "Can an employer deduct training costs from final pay?"
  - The model must choose a legal system, a date and a type of employment, all without being told.
  - Any confident answer may describe a rule from a different country or an earlier year.
- **Scoped prompt:** "Under the law of England and Wales, as at 1 October, for an employee with a signed training-cost agreement, using only the supplied extract of the relevant regulations, state whether a deduction from final pay is permitted and quote the provision relied on. If the extract does not answer the question, say so and list the further text that would be needed."
  - The jurisdiction, date, source and output rule are fixed.
  - The model can still be wrong, but the error can now be detected against the supplied extract.
- **Conclusion:** the scoped version does not make the model more knowledgeable. It makes its answer checkable, which is the precondition for professional use.

> **Watch out:** a scoped prompt that asks for "the current law" without supplying text, or with a date the model cannot know, invites the model to fill the gap from memory. Memory of legal rules can be out of date, and the model has no reliable way to know which rules have changed.

---

## Supplying Sources and Demanding Quotation

When the answer depends on specific wording, the most reliable design is to put that wording in the prompt and require the output to point back to it. This removes most of the need for the model to recall legal text, although it does not remove the need to check what the model says about the text.

### Supply the governing text

- **Paste the provision,** not a description of it. A paraphrase is itself a claim that may be wrong.
- **Keep identifiers intact** — section numbers, paragraph numbers, headings and defined terms.
- **Include the definitions section** when a term carries a defined meaning. A word such as "consumer", "control" or "personal data" may have a narrower legal meaning than its ordinary sense.
- **Mark the extract's boundaries** — state where the extract starts and ends, and whether it is the full provision or part of it.

### Demand quotation with location

- **Quote the exact words** that support each conclusion, with the location of the quotation.
- **Separate quotation from paraphrase.** A paraphrase may be placed beside a quotation, but it must not replace one.
- **Allow the answer "not in the text".** A prompt that offers no such option encourages the model to fill gaps.

### Design the instruction for the two kinds of claim

- **Claims from supplied text** — the model may state them, with a quotation and location.
- **Claims from outside the supplied text** — the model must label them as outside the text and, where a citation is required, tell the reviewer that it must be verified against an authoritative source.

> **Key point:** a prompt that forbids claims from outside the supplied text does not stop a model producing them. It makes such claims visible, so that a reviewer knows where to look first.

### Study card — Dahl, Magesh, Suzgun and Ho (2024)

- **Venue:** *Journal of Legal Analysis* (2024); an earlier preprint appeared on arXiv in January 2024.
- **Design:** general-purpose language models were asked specific, verifiable questions about randomly selected United States federal court cases.
- **Finding:** the models produced legal hallucinations between about 58 and 88 per cent of the time, depending on the model. The authors also found that the models often failed to correct false legal assumptions built into a question, and that they could not always tell when they were hallucinating.
- **Significance:** asking a model about a law it has not been shown, without a source to check against, is not a reliable route to a legal answer.

---

## The Documented Danger of Invented Authority

The most publicised failure in legal prompting is the invented citation: a case, statute or quotation that is fluent, specific and false. Courts and regulators have responded to it directly.

### Study card — *Mata v. Avianca, Inc.* (S.D.N.Y., 2023)

- **Court:** United States District Court for the Southern District of New York, before Judge P. Kevin Castel.
- **What happened:** a lawyer filed a brief that cited several judicial decisions produced by a language model. When opposing counsel and the court could not find the decisions, the court found that at least six of the cases were non-existent, with invented quotations and internal citations.
- **Outcome:** in June 2023 the court imposed a monetary penalty of $5,000 on the lawyers and firm involved, and required them to write to the judges falsely named as authors of the opinions.
- **Lesson:** the court's concern was not that a lawyer had used a tool, but that the lawyer had filed material without checking that it existed.

### Study card — *Ayinde v London Borough of Haringey* (Divisional Court, England and Wales, 2025)

- **Citation:** *Ayinde v London Borough of Haringey* and *Al-Haroun v Qatar National Bank* [2025] EWHC 1383 (Admin).
- **What happened:** in two linked matters, submissions cited fictitious case law. The Divisional Court heard the two matters together.
- **Holding in outline:** the court, led by Dame Victoria Sharp, said that tools such as ChatGPT are not capable of reliable legal research. It referred the lawyers involved to their regulators, and warned that more serious future misuse could lead to contempt proceedings.
- **Lesson:** the duty to check authorities applies to everyone who signs or presents them, whatever tool was used.

> **Watch out:** a citation that looks right is not evidence that the source exists. Fabricated references are built to resemble real ones, with plausible names, court levels, years and reporter formats.

### Study card — Magesh, Surani, Dahl, Suzgun, Manning and Ho, "Hallucination-Free? Assessing the Reliability of Leading AI Legal Research Tools" (*Journal of Empirical Legal Studies*, 2025)

- **Design:** commercial AI legal research tools, and a general-purpose model for comparison, were tested on legal research questions, and their answers were assessed for accuracy and for hallucination.
- **Finding:** the commercial tools still produced hallucinated answers on a substantial share of queries.
- **Significance:** a tool built for legal research reduces some errors but does not remove them. A provider's claim of reliability is not a substitute for checking each answer.
- **Caveat:** the questions and tools tested limit how far the findings extend to other tools and other areas of law.

**Figure 3.** The verification cycle for any authority named in an AI-assisted draft.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    A["Draft names an authority"]
    B{"Does the authority exist<br/>in an authoritative record?"}
    C{"Does the quoted wording<br/>appear in that record?"}
    D{"Is it in force, and<br/>binding in this jurisdiction?"}
    F["Remove it or replace it<br/>with a verified authority"]
    G["Accept for review<br/>and record the check"]

    A ==> B
    B -- "no" --> F
    B -- "yes" --> C
    C -- "no" --> F
    C -- "yes" --> D
    D -- "no" --> F
    D -- "yes" --> G

    class A core
    class B,C,D key
    class F caution
    class G good
```

**Figure 4.** Reported hallucination range for general-purpose models on verifiable federal court questions, from one study (schematic bar).

![Figure 4. Reported hallucination range for general-purpose models on verifiable federal court questions, from one study (schematic bar)](fig-I2-reported-hallucination-ranges.svg)

> **Watch out:** the range in Figure 4 describes one set of models, questions and dates. It illustrates that legal hallucination is common, not that any model or tool has a fixed rate.

### What the cases teach about prompts

- **Prompts cannot make invented authority impossible.** They can make it less likely and easier to detect.
- **Requiring citations raises the cost of fabrication.** A citation that must be quoted from supplied text is either present in that text or visibly absent.
- **Self-checking by the model is weak evidence.** In the study by Dahl and colleagues, the models could not always tell when they were hallucinating, so asking "are you sure?" does not verify an authority.

---

## Drafting Clauses

Drafting is the legal task most often delegated to a model, and it is where the prompt has the greatest influence on the result.

### Draft from an approved precedent

- **Supply the precedent** that the organisation has already approved, with its defined terms.
- **State what may change** — the parties, the dates, the governing law and the commercial figures, shown in brackets.
- **State what must not change** — the liability cap, the confidentiality terms or the termination mechanics, if they are fixed by policy.
- **Require bracketed decisions** — where the drafter must choose, the model marks the choice rather than making it silently.

### Ask for the reasoning behind changes

- **Require a change log** that lists each departure from the precedent and the reason.
- **Make the reviewer's task possible.** A reviewer can check a short change log against the precedent, but cannot easily detect a silent rewording in a long clause.

### Worked example (illustrative): a data-processing clause

- **Situation:** a software firm needs a short clause for a supplier agreement that requires the supplier to notify the firm of a personal data breach.
- **Scoped prompt:** the approved clause is supplied; the governing data protection rules are named and their relevant articles are pasted; the notification period is bracketed; the output is the revised clause plus a change log.
- **What the reviewer checks:** that each change maps to a stated requirement, that the bracketed period is a decision for the business and not a fact from the model, and that no obligation has been added without a basis.
- **Conclusion:** the prompt does not decide the legal position. It produces a draft whose every departure from the precedent is visible and attributable.

> **Watch out:** a model may draft a clause that reads well and omits a term that the precedent requires. Compare the draft against the precedent's list of required terms, not against the wording of the old clause alone.

---

## Summarising Statutes and Regulatory Guidance

Summaries are the most frequent use of AI in legal work, and the most likely to mislead, because a summary is trusted without being read against the original.

### Summarise by structure, not by impression

- **Ask for a section-by-section outline** with the section number beside each point.
- **Separate obligations from definitions and exceptions.** A summary that states a duty without its exception misrepresents the law.
- **Require the defined terms to be used as defined.** A summary of a regulation that paraphrases "significant" in ordinary English has changed the rule.

### Distinguish guidance from law

- **Statutes and regulations** are binding text. Their summaries must say which provision creates an obligation.
- **Regulatory guidance** explains how a regulator expects the rules to be applied. It is persuasive, and it is often revised.
- **Commentary and firm notes** are secondary sources. A summary that relies on them must say so.

> **Example:** a summary that states "the regulator requires X" must identify whether X is in the statute, in the regulations made under it, or in guidance that describes the regulator's approach.

### Study design for summaries

- **Use a fixed set of provisions** that the team already understands well, and compare the model's summaries with the reviewer's.
- **Record where the summary omitted an exception or changed a definition.** These are the errors that matter most, and they are often missed by a reader who only checks the headline point.

---

## Checking a Document Against a Requirement

Compliance checking asks whether a document meets a requirement, and the prompt must make the comparison explicit.

### Fix the requirement before the document

- **Quote the requirement** as a numbered list of tests, each with its source.
- **Define what counts as meeting each test.** "Mentions retention periods" is weaker than "states a retention period for each category of personal data, or states that none applies".
- **Define what counts as unclear.** A document that is ambiguous on a test should be marked unclear, not compliant.

### Require evidence for each finding

- **For each test, the output gives** a verdict (met, not met, unclear or not covered), the location in the document, and the quoted words relied on.
- **Missing evidence is a finding.** A test with no located passage is reported as not evidenced.
- **Do not let the model judge its own leniency.** The threshold for "met" is set by the requirement, not by the model's sense of the document.

### Study the failure modes of document checks

- **Silent omission** — a requirement with no matching passage is passed over rather than reported.
- **Plausible matching** — a passage that resembles the requirement is accepted as meeting it.
- **Position effects** — a passage near the end of a long document may be missed. A test set should include documents where the relevant clause is buried.

> **Watch out:** a model that reports "all requirements met" for a long document may simply have skipped the hard tests. A compliance check is complete only if every test has an explicit verdict.

---

## Compliance Memoranda

A compliance memorandum records a legal position, the evidence for it and the uncertainty in it. Prompting for such a memorandum is less about style than about structure.

### A structure that exposes uncertainty

- **Question** — the question, with jurisdiction and date.
- **Short answer** — the conclusion in one or two sentences, with its confidence stated in terms the reviewer can test, such as "supported by the supplied text" or "depends on a fact not yet established".
- **Sources relied on** — each with its location and whether it is binding.
- **Analysis** — the reasoning, connecting sources to the question.
- **What would change the answer** — facts or texts that would alter the conclusion.
- **Open points** — matters the supplied material does not settle.

### Ask for the opposing view

- **Require the strongest contrary reading** of the provisions, drawn from the supplied text.
- **Require a note on which facts the answer depends on**, so that a reviewer can check the facts rather than the law alone.

> **Key point:** a memorandum that states uncertainty in a structured place is more useful to a reviewer than one that hedges every sentence. Hedging spread through a text hides the points that actually need attention.

---

## Designing Prompts That Expose Uncertainty

A useful legal prompt does not try to eliminate uncertainty. It makes uncertainty visible, locatable and attributable.

### Give the model permission to say "not covered"

- **State the option explicitly:** "If the supplied text does not answer this, reply 'not covered by the supplied text' and name the missing provision."
- **Avoid pressure toward a conclusion.** A prompt that asks "which of these applies" presupposes that one does.

### Separate what is known from what is inferred

- **Label each statement** as taken from the supplied text, inferred from it, or drawn from outside it.
- **Require inferences to state their premises**, so that a reviewer can see which assumption a conclusion depends on.

### Calibrate with tests, not with self-report

- **Self-reported confidence is weak evidence.** Dahl and colleagues found that models could not always predict when they were producing legal hallucinations.
- **Test the prompt on questions with known answers,** including questions whose premise is false. A prompt that accepts a false premise will accept it in live use.

> **Watch out:** asking a model to "rate your confidence from one to ten" produces a number that reflects the form of the answer, not a measured reliability. Use it, if at all, only as a sorting aid for reviewers.

---

## Confidentiality, Privilege and Data Handling

Legal and compliance material is often confidential, privileged or personal. Sending it to a tool is therefore a professional decision, not only a technical one.

### What the professional rules say

- **ABA Formal Opinion 512** (issued by the American Bar Association on 29 July 2024) applies existing duties of competence, confidentiality and supervision to generative AI. Its treatment of these duties covers the lawyer's understanding of a tool, the protection of client information and the supervision of tool use within the firm.
- **Opinions of this kind are persuasive, not binding,** and state bar rules differ. The professional must check the rules of their own jurisdiction.

### Practical boundaries

- **Confidential client information** should be entered only into a tool that the organisation has approved for that class of data, with terms that govern retention and use.
- **Privilege** can be put at risk by disclosing privileged material to a third-party service without appropriate safeguards. Whether it is lost depends on the jurisdiction and the facts, so the question should be taken to the responsible lawyer.
- **Personal data** in legal files is subject to data protection rules, which apply to what is sent to a tool as well as to what the tool returns.
- **Redaction before prompting** is a sound default. Replace names, identifiers and sensitive figures with placeholders, and keep the key in a controlled place.

> **Watch out:** the content of a prompt can be sensitive even when the question seems general. A question that describes a client's dispute in detail may reveal the client's identity or strategy.

---

## Professional Review and Accountability

A model's output in legal work is a draft. The professional who adopts it carries the consequences, and the review must be real.

### What a real review involves

- **Checking every authority** against an authoritative record, as in Figure 3.
- **Checking every quotation** against the text, not against the model's summary of it.
- **Checking the scope** — jurisdiction, date, entity and facts — against the matter.
- **Checking the conclusion** against the strongest contrary reading.
- **Recording the review**, so that the file shows who checked what and when.

**Figure 5.** How far to rely on an AI-assisted legal output, by the cost of an error and how easily the output can be checked (schematic placement).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
quadrantChart
    title Reviewing AI legal output by stakes and checkability
    x-axis Hard to check --> Easy to check
    y-axis Low cost of error --> High cost of error
    quadrant-1 Check every point against the source
    quadrant-2 Escalate to a qualified reviewer
    quadrant-3 Use with caution and record it
    quadrant-4 Light review with a log
    Citations in a court filing: [0.6, 0.95]
    Compliance position on new rules: [0.2, 0.85]
    Summary of a statute for a briefing: [0.55, 0.45]
    Brainstorm of clause options: [0.85, 0.15]
    Unsourced overview of a foreign regime: [0.15, 0.3]
```

**Figure 6.** The review path for a compliance memorandum drafted with AI assistance.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    D["Scoped draft from<br/>supplied sources"]
    V["Verify every authority<br/>and quotation"]
    P{"Does the scope match<br/>the matter?"}
    R["Qualified reviewer<br/>tests the conclusion"]
    C{"Are privilege and data<br/>checks complete?"}
    F["Sign-off recorded:<br/>prompt version, model, reviewer"]
    H["Return to drafter<br/>and reprocess the points"]
    X["Do not issue"]

    D ==> V
    V ==> P
    P -- "no" --> H
    P -- "yes" --> R
    R ==> C
    C -- "no" --> X
    C -- "yes" --> F
    H -.-> D

    class D key
    class V,R detail
    class P,C key
    class F good
    class H accent
    class X caution
```

### Supervision and delegation

- **A supervising lawyer remains responsible** for work prepared with AI assistance by a junior colleague, and must review the work accordingly.
- **Delegation needs a standard.** Reviewers need to know what the output is supposed to achieve and which checks were applied to it.

> **Key point:** the appropriate depth of review depends on the cost of an error and the ease of checking. A brainstorm and a court filing both come from the same tool, but they do not call for the same review.

---

## Case Study (illustrative): Northmere Credit Union's Policy Mapping

- **Situation:** Northmere Credit Union (illustrative), a mid-sized lender with about 300 staff, uses an AI model to map its internal lending policies against new consumer-credit rules. Each policy owner prepared their own prompts.
- **Problem:**
  - Prompts were unscoped; some asked "is this compliant with the new rules" without supplying the rules.
  - Outputs cited rule numbers that did not match the published text.
  - Staff had pasted customer case notes, including names and account details, into a consumer chatbot.
- **Diagnosis:**
  - No shared definition existed of what a compliant policy must contain.
  - The team had no test set with known answers, so no one could tell whether the prompts worked.
  - Data rules were not explained to policy owners.
- **Actions:**
  1. The compliance team wrote a scoped prompt template with fields for jurisdiction, effective date, supplied rule text, the test list and the output rule ("not covered by the supplied text").
  2. Every rule citation in an output was checked against the published text before it reached a policy owner.
  3. The team built a test set of twelve policy clauses, five with known gaps, and compared each prompt version against it.
  4. Customer data was removed from all prompts, and a restricted tool was approved for internal documents that had no personal content.
  5. A second person signed off each mapping, and the file recorded the prompt version and reviewer.
- **Result (illustrative):** the scoped template caught the known gaps in the test set, and rule citations no longer contained invented numbers. Review time increased, and the team expected that increase to continue.
- **Side effects and caveats:** the twelve-clause test set was small and written by the same team that designed the prompts, so it could not show that the template would generalise to other policy types.
- **Lesson:** the reliability came from scope, source supply and review together. Better wording alone would not have fixed the missing rule text or the data exposure.

---

## Open Questions

- **How should professional duties be applied to AI-assisted legal work across jurisdictions?**
  - Bar rules and court practice directions are changing, and they differ between countries and between courts within a country.
- **Can legal research tools be shown to be reliable for a given area of law?**
  - Vendor claims are hard to test, and published evaluations cover only some tools and some areas.
- **Will required disclosure of AI use in filings become common?**
  - Disclosure is being debated in several legal systems; the scope and effect of any such requirement remain unsettled.
- **Can a model's expressed uncertainty be trusted to flag its own errors?**
  - Evidence so far suggests it cannot always do so, and better methods are still being studied.
- **Who is accountable when a supplied document, rather than the professional, introduces an error?**
  - Responsibility is shared between the professional, the organisation and the provider, and the allocation is not yet settled in most jurisdictions.

---

## Summary

- A **scoped legal prompt** fixes the jurisdiction, the date, the governing text and the output rule before the question is asked.
- Legal answers must be **jurisdictional, dated, sourced and weighted** by authority; fluency is not evidence of any of them.
- Supply the **governing text** verbatim, keep identifiers intact, and require **quotation with location**.
- Permit the answer **"not covered by the supplied text"**, and separate claims drawn from the text from claims that are not.
- **Invented authority** has led to sanctions: *Mata v. Avianca* (2023) and *Ayinde* (2025) show that the filing lawyer carries the duty to check.
- Legal hallucination is common in studies: Dahl and colleagues reported rates between about 58 and 88 per cent for general-purpose models on verifiable federal-court questions; a 2025 study of legal research tools found that they too hallucinated on a substantial share of queries.
- Verify every authority against an authoritative record, and every quotation against the text.
- Summaries must follow structure, keep exceptions and defined terms, and distinguish binding law from guidance.
- Compliance checks need **explicit verdicts** for every requirement, with the evidence located in the document.
- Confidentiality, privilege and personal data decide what may be sent; ABA Formal Opinion 512 applies these duties to generative AI.
- The depth of review should match the cost of an error and the ease of checking.

---

## Self-Check

1. Define a scoped legal prompt and list the four properties a legal answer must have.
2. Why is a missing jurisdiction or date a more serious problem in legal prompting than in many other kinds of writing?
3. Explain why a paraphrase of a statute supplied to a model is less reliable than the provision itself.
4. Design the output rule for a prompt that asks whether a regulation applies to a business. What should the model do when the supplied text does not answer the question?
5. Describe the court's concern in *Mata v. Avianca, Inc.* and explain why the lawyers' use of a tool was not the central issue.
6. Summarise what the *Ayinde* decision warned about, and identify the duty it placed on the lawyers who put material before the court.
7. Explain why a citation that looks plausible is not evidence that the authority exists, and list the checks in the verification cycle.
8. A model's summary of a statute omits an exception. Why is this a more serious error than a summary that omits a background fact?
9. Design a check for a long contract against a list of required terms. What must the output contain for each requirement?
10. Why does asking a model to rate its own confidence not establish that its answer is reliable?
11. A junior colleague pastes a client's case notes into an unapproved tool to save time. Identify the professional and data issues, and say what should happen next.
12. A brainstorm of clause options and a citation list for a court filing are both produced by the same tool. Explain how the review for each should differ, using the cost-and-checkability reasoning.
13. Explain how the Northmere case (illustrative) turned a vague compliance prompt into a test-driven one, and identify the limitation of its test set.
14. Why should a compliance memorandum state what would change its conclusion?

### Answer Key

1. A scoped legal prompt states the jurisdiction, the date at which the law applies, the governing text supplied with it, and the rule for what to do when the text does not answer. The four properties a legal answer must have are being jurisdictional, dated, sourced and weighted by authority.
2. Legal rules are bound to a legal system and a point in time, and a small change in either can reverse the answer. A confident answer for the wrong jurisdiction or year looks identical to a correct one, and it can carry legal consequences.
3. A paraphrase is itself a claim that may be wrong, and the model then reasons from the paraphrase rather than from the rule. Supplying the provision keeps the wording, numbering and exceptions available for checking.
4. The output rule should state that the question must be answered from the supplied text only, that a yes, no or unclear answer must cite the provision relied on, and that if the text does not answer the question the model must say "not covered by the supplied text" and name the missing provision.
5. The court's concern was that the brief contained decisions that did not exist, with invented quotations and citations, and had been filed without checking them. The court's objection was to filing unverified material; it did not treat the use of a tool as improper in itself.
6. The Divisional Court said that tools such as ChatGPT are not capable of reliable legal research, referred the lawyers involved to their regulators and warned that more serious future misuse could lead to contempt proceedings. The duty placed on lawyers is to check that every authority cited is real and accurately described before it is put forward.
7. Fabricated references are designed to resemble real ones, with plausible names, courts, years and reporter formats. The checks are: does the authority exist in an authoritative record; does the quoted wording appear in it; is it in force and binding in the relevant jurisdiction.
8. An omitted exception changes the legal rule itself, so a reader who relies on the summary will act on a wrong statement of the law. An omitted background fact usually leaves the rule intact.
9. Quote each required term with its source, define what counts as meeting it, and require the output to give for each term a verdict (met, not met, unclear or not covered), the location in the contract and the quoted words relied on. Missing evidence is reported as a finding.
10. Self-reported confidence reflects the form and tone of the answer. Dahl and colleagues found that models could not always predict when they were hallucinating, so a number supplied by the model is not a measurement of its reliability. Reliability has to be tested against known answers.
11. The colleague has sent client confidential and possibly personal data to a tool that is not approved for that data class, which may breach confidentiality duties, data protection rules and possibly privilege. The next step is to stop further use, report the disclosure under the organisation's incident process, identify what was sent and whether the tool retains it, and use an approved tool with redacted material.
12. The clause options are low-cost and easy to check against the user's own judgement, so a light review with a log is proportionate. The citation list is high-cost and must be checked against authoritative records, with every authority verified before filing, so it requires close review and sign-off by a qualified person.
13. The team replaced an unscoped request with a template that fixed jurisdiction, date, supplied rule text and the output rule, and then tested versions against known gaps. The limitation is that the test set was small and written by the same team that designed the prompts, so it cannot show that the template generalises.
14. A memorandum that identifies the facts and texts that would change its conclusion tells the reviewer where to focus checking, and shows the reader how far the conclusion depends on assumptions. It turns hidden uncertainty into a stated and testable position.

---

## Glossary

| Term | Meaning |
|---|---|
| Ayinde | Divisional Court decision in England and Wales (2025) on fictitious citations submitted in litigation. |
| Binding authority | A source that a court or decision-maker must follow, such as a statute or a higher court's decision. |
| Citation | A reference that identifies a legal authority, such as a case, statute or section. |
| Compliance check | A comparison of a document or process against a stated requirement, with a verdict for each test. |
| Dated scope | The statement of the date at which a law is to be applied. |
| Fabricated authority | A legal source that does not exist but is presented as real. |
| Hallucination | Output that is fluent and confident but not supported by the inputs or by reliable knowledge. |
| Jurisdiction | The legal system, territory or court structure whose law applies to a question. |
| Legal privilege | A protection that keeps certain communications with a lawyer confidential, subject to rules that vary by jurisdiction. |
| Mata v. Avianca | 2023 decision of the United States District Court for the Southern District of New York on filing AI-generated fictitious cases. |
| Persuasive authority | A source that a decision-maker may consider but is not bound to follow, such as commentary or a lower court's decision. |
| Scoped prompt | A prompt that states jurisdiction, date, source and output rule before the question. |
| Verification cycle | The sequence of checks that confirms an authority exists, is quoted accurately and is in force. |
