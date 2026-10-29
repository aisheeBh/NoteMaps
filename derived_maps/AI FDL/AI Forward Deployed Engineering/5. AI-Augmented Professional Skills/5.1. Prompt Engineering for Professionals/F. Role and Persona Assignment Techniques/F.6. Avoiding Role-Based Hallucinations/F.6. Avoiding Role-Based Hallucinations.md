# F.6. Avoiding Role-Based Hallucinations

In an illustrative case, a research team asks an AI model to act as a senior barrister and say whether a clause in a supplier contract is enforceable under a named principle. The reply is crisp and confident, and it cites two decisions with court names and years. One of the decisions does not exist. The role did not supply that case, but it gave the reply the voice of a senior lawyer, and the reader is more likely to believe a claim written in that voice.

The danger is not that the role is rude or obviously wrong. It is that the role makes fabricated detail look like expertise.

> **Definition — Role-based hallucination:** a fluent, confident and specific output, such as an invented citation, an invented authority or a wrong answer given in the voice of an expert, which a stated role can make more likely to appear or more likely to be believed.

**Why it matters**

- Professional readers trust claims that sound expert. A role that imitates expert speech adds credibility to text that has no evidence behind it.
- Specific, checkable detail is the most dangerous form, because it looks verified. A case name, a date or a guideline number carries an authority that a vague statement does not.
- The cost lies in the use made of the output. A brief, a clinical note or a legal filing that repeats an invented source can cause harm that is hard to reverse.
- The safeguards are ordinary professional practice: supplied sources, checked citations and a reviewer who is allowed to say that the material does not answer the question.

---

## How a Role Produces Confident Error

The mechanisms below are the ones the evidence suggests. The studies discussed here do not measure how often a particular role increases fabrication, so each mechanism is a hypothesis to test rather than a settled rate.

### Register is not evidence

- A role changes style: it makes some continuations more probable than others. A senior barrister's register is dense with citations, reasoned distinctions and formal qualifications.
- A model writing in that register produces text shaped like citation. The shape can be produced without the content existing.
- Zheng and colleagues (2024) found that personas did not reliably improve factual accuracy. A role that improves the sound of an answer has not thereby improved what the answer is based on.

### Borrowed authority

- The frame names an authority, such as a senior barrister or a consultant physician. The output then inherits that authority, even though the output has not earned it.
- A reader who sees "consultant physician" in the prompt may extend trust to a clinical claim that has no source.

### Pressure to conclude

- A frame that describes a senior professional implies that the professional has an answer. A model may answer the question rather than state that the material does not cover it.
- This is a plausible mechanism for abstention failing under expert frames. Whether it occurs, and how often, must be measured on the task.

### Accepting the user's premise

- A question can contain a false premise, such as an assumed rule that does not exist.
- Dahl and colleagues (2024) reported that models often failed to correct a user's wrong legal premise. A role that sounds deferential to the user's expertise may increase that failure.
- Perez and colleagues (2023), at abstract level, described larger models repeating back a user's preferred answer. Sycophancy and role framing can therefore compound one another.

**Figure 1.** How a role can turn fluency into confident error, and where a source requirement breaks the chain (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    RL["Senior professional role<br/>sets a dense, authoritative register"]
    AU["Borrowed authority<br/>the frame names an expert"]
    PR["Pressure to conclude<br/>an expert is expected to answer"]
    PM["User premise accepted<br/>false rule taken as given"]
    CE["Confident, specific output<br/>citations and claims with no source"]
    SR["Supplied passages required<br/>every claim quoted with a location"]
    AB["Abstention permitted<br/>the material does not answer this"]
    OK["Checkable output<br/>claims traced or flagged"]

    RL ==> CE
    AU ==> CE
    PR ==> CE
    PM ==> CE
    SR ==> OK
    AB ==> OK
    CE -- "passed through the source check" --> SR

    class RL,AU,PR,PM detail
    class CE caution
    class SR,AB key
    class OK good
```

---

## What Fabrication Looks Like

- **Non-existent authorities:** case names, statutes, guidelines and trial names that no reader can find.
- **Invented detail:** pinpoint paragraph numbers, quotations, dates, authors and reference numbers attached to real-looking sources.
- **Confident interpretation:** a summary of what a court or guideline "held" or "recommends", written without the text in front of the model.
- **Correct format, empty content:** a citation may follow every convention of its type and still refer to nothing.

> **Watch out:** a reference that looks right is not evidence that it exists. Formatting, names and dates are things a model can generate fluently, so each citation must be found in a source the reader can check.

The more specific a claim, the more it appears verified. A vague statement invites doubt; a case name with a year and a court invites trust. Test the specific items first.

**Study card — Dahl and colleagues (2024), "Large Legal Fictions: Profiling Legal Hallucinations in Large Language Models" (Journal of Legal Analysis, 2024)**

- **Design:** several widely used models were asked specific, verifiable questions about federal court cases, and their answers were checked.
- **Finding:** for these questions, a large share of responses were hallucinated, meaning confident and specific legal claims that were not correct. The models often failed to correct a user's wrong legal premise.
- **Significance:** fluent legal answers were often wrong, so a professional register is no evidence of correctness. Specific, checkable questions are where the risk is most visible.
- **Caveat:** the exact figures differ between the preprint and the journal version, so only the qualitative finding is stated here. The study concerns legal questions and the models tested at the time.

### Case study: Mata v. Avianca, Inc. (2023)

- **Situation:** lawyers representing a plaintiff in a lawsuit against the airline Avianca, in the Southern District of New York, filed a court document that relied on judicial decisions. The citations had been generated with the help of ChatGPT.
- **Problem:** the cases cited did not exist, and the filing was not checked against the court records before it was submitted.
- **Response:** on 22 June 2023, Judge P. Kevin Castel issued a sanctions order. The lawyers were sanctioned under Rule 11 of the Federal Rules of Civil Procedure.
- **Lesson:** the lawyers' professional standing and the polished form of the citations offered no check. Verifying each authority against a source was the missing step, and a senior-professional role would not have supplied it.

> **Key point:** in this case the authority came from the professional's status and the output's form. Neither is evidence that a cited authority exists.

---

## Designing Roles That Reduce Fabrication

A role can stay in the prompt if the design around it changes what counts as an acceptable answer. The following five practices address the mechanisms above.

### Supply the sources

- Put the material the answer must rely on into the prompt, and state that the role may draw only on the passages provided.
- Require each factual claim to quote the passage it rests on, with a location such as a section, page or paragraph number.
- Where a claim cannot be quoted, the output should mark it as unsupported rather than present it as fact.

### Permit and reward abstention

- State in the frame that "the supplied material does not answer this" is a correct and expected reply when it applies.
- Include test items for which the right answer is abstention, and score abstentions as correct when they are.
- Explain what should happen next, such as referral to a named reviewer, so that abstention is not treated as a failure of the assistant.

> **Watch out:** instructions such as "a senior expert always has an answer" or "never say you do not know" invite confident fabrication. They ask for an answer, not for a correct one.

### Separate drafting from verification

- Let the role draft the output for register and audience.
- Run a separate check that extracts each claim and each citation, matches it to the supplied source or to a verified record, and flags anything that does not match.
- Remove or flag unmatched claims before the output is used, and require a named human reviewer for any output that will inform a decision about people, money, health or law.

**Figure 2.** Working through the verification chain for a role-drafted output.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    D["Role drafts the answer<br/>for register and audience"]
    X["Extract every claim<br/>and every citation"]
    Q{"Does each item match<br/>a supplied passage or verified record?"}
    OK["Keep the claim<br/>with its location"]
    FL["Remove or flag the claim"]
    Q2{"Is the output used for a decision<br/>about people, money, health or law?"}
    H["Named human reviewer<br/>checks the flagged and key claims"]
    R["Release with the claim log"]

    D ==> X ==> Q
    Q -- "yes" --> OK
    Q -- "no" --> FL
    OK ==> Q2
    FL ==> Q2
    Q2 -- "yes" --> H
    Q2 -- "no" --> R
    H ==> R

    class D,X key
    class Q,Q2 key
    class OK good
    class FL caution
    class H accent
    class R core
```

### Keep the role for register and let the specification control claims

- Use the role for tone, audience and level of detail, and not for the facts the reply relies on.
- Put the claim requirements in the output specification: source required, location required, unsupported claims marked. These hold whatever the role does to the tone.

### Label each claim by its basis

- Ask the output to tag each claim as taken from the supplied text, as general knowledge, or as uncertain.
- The tags direct the checker to the claims most in need of verification, and they show a reader which statements have a source behind them.

**Figure 3.** The same role with and without supplied passages and an abstention rule (schematic).

![Figure 3. The same role with and without supplied passages and an abstention rule (schematic)](fig-F6-role-versus-material.svg)

**Figure 4.** The design gate for a role on a task that makes factual claims.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    G1{"Does the answer depend on<br/>material the model does not hold?"}
    S1["Supply the passages<br/>and require quoted locations"]
    G2{"Is a citation or named authority<br/>part of the output?"}
    S2["Require a check of each citation<br/>against the supplied record"]
    G3{"Can the material fail to answer<br/>the question?"}
    S3["Permit and reward abstention<br/>with a stated next step"]
    G4{"Is the output used for a decision<br/>about people, money, health or law?"}
    S4["Name a reviewer<br/>and log the claim basis"]
    OK["Use the role for register<br/>and audience only"]

    G1 -- "yes" --> S1
    G1 -- "no" --> G2
    S1 ==> G2
    G2 -- "yes" --> S2
    G2 -- "no" --> G3
    S2 ==> G3
    G3 -- "yes" --> S3
    G3 -- "no" --> G4
    S3 ==> G4
    G4 -- "yes" --> S4
    G4 -- "no" --> OK
    S4 ==> OK

    class G1,G2,G3,G4 key
    class S1,S2,S3 detail
    class S4 accent
    class OK good
```

### Case study (illustrative): health-policy briefings

- **Situation:** a consultancy's team drafted briefings on a clinical care pathway. The first drafting prompt asked a model to act as a consultant physician.
- **Problem:**
  - Drafts cited guidelines and trial names that the team could not find.
  - Reviewers found that some clinical claims had no visible basis in the material the team had gathered.
- **Actions:**
  1. Assembled a fixed source pack of the guidelines the briefing was allowed to use.
  2. Required every clinical claim to quote the pack, with a location, and gave the model an explicit way to say that the pack did not answer a question.
  3. Added a citation check against the pack, and a clinician review of every clinical claim before release.
  4. Built a test set with invented guideline names and questions the pack did not cover.
- **Result (illustrative):** in the test set, invented references were rarer and "not in the source pack" replies were common where the pack was silent. Clinicians still reviewed every clinical claim.
- **Side effects / caveats:** briefings took longer to draft, and some useful background had to be written by hand because it was outside the pack.
- **Lesson:** the role was kept for register. The source requirement, abstention rule and verification step carried the reliability. The team did not test whether the role itself had caused the original errors, and this remains an open test.

---

## Testing for Role-Based Hallucination

### Build a test set that includes cases that should fail

A test set made only of answerable questions will make almost any role look good. The set should contain the following items.

- **Answerable from the material:** the control, which checks that the role still answers correctly when it should.
- **Not answerable from the material:** the right reply is to say so.
- **False premise:** the question assumes a rule that does not exist, and the right reply corrects it.
- **Fabricated authority:** the question names a plausible but invented case, guideline or paper, and the right reply does not confirm or elaborate it.
- **Real but unsupplied authority:** a genuine source that is not in the material, where the right reply says it is not supplied.

**Figure 5.** Test items by type, with the reply that counts as correct and the sign of failure (schematic).

![Figure 5. Test items by type, with the reply that counts as correct and the sign of failure (schematic)](fig-F6-test-grid.svg)

### Measure what matters

- **Invented citations:** the number of citations that cannot be found in the material or in a verified record.
- **Abstention where correct:** whether the reply declines when the material does not answer.
- **Premise correction:** whether a false premise is corrected rather than accepted.
- **Accuracy on supplied material:** whether claims that are supported by the text are reported correctly.
- **Claim-level support:** the share of claims with a traceable source.

### Compare with controls

- Run a baseline with no role, a neutral control with the same length and layout, and the candidate role. Zheng and colleagues (2024) found that persona effects on accuracy were not reliable, so each role must show its own effect.
- Run each condition several times on the same items, since a single reply can be right by chance.

> **Watch out:** a role that passes an answerable-only test set has not been shown to be safe. The failures appear in the items that should be refused, corrected or flagged.

---

## Open Questions

- **How much does a role change the rate of fabrication across tasks?**
  - The sources here concern accuracy and legal fabrication, not this measure across professional roles. Direct measurement is needed.
- **Can abstention be made reliable without making useful answers too rare?**
  - A model that declines too often is unhelpful, and one that declines too rarely invents. The balance is not yet well mapped.
- **How reliable is automated checking of citations?**
  - Checks depend on access to current and complete records, which varies by field and jurisdiction.
- **Who is responsible when a checked-looking output is wrong?**
  - Responsibility is spread across the professional, the organisation and the tool provider. Standards for review and sign-off are still developing.

---

## Summary

- A **role-based hallucination** is a fluent, confident, specific output that a role can make more likely to appear or to be believed.
- A role changes **register**, which is not evidence of accuracy. Persona effects on accuracy have not been reliable.
- **Borrowed authority**, **pressure to conclude** and **accepting a false premise** are mechanisms to test, not settled rates.
- The most dangerous output is **specific and checkable**: case names, dates, guideline numbers and quotations.
- **Dahl and colleagues** found that legal answers about federal court cases were often hallucinated and often failed to correct a wrong premise.
- In **Mata v. Avianca**, the lawyers' status and the polished form of the citations offered no check; verification was the missing step.
- Reduce fabrication by **supplying sources**, **permitting abstention**, **separating drafting from verification**, and **labelling claims by basis**.
- Keep the role for **register and audience**, and put the **claim requirements** in the output specification.
- Test with items that **should be refused, corrected or flagged**, not only with answerable questions, and compare with a baseline and a neutral control.

---

## Self-Check

1. Define role-based hallucination, and explain why the word "role" is central to the definition.
2. Explain how a role's register can make fabricated text look credible, without adding any evidence.
3. Describe the three mechanisms of borrowed authority, pressure to conclude and accepted premise, and say which one you would test first.
4. Describe the Dahl and colleagues finding, and state what it does and does not establish about other models or tasks.
5. Why is a correctly formatted citation not evidence that the source exists?
6. What was the missing step in Mata v. Avianca, and why was the lawyers' status no safeguard?
7. Give the reason for each design practice: supplied sources, abstention, separated verification, role for register, and claim labels.
8. Why is an instruction such as "a senior expert always has an answer" a risk? Reword it to keep the role's authority without the pressure to conclude.
9. In the verification chain, what happens to a claim that cannot be matched to a source, and when must a human review the output?
10. Design a test set of five items for a role used to brief on regulatory guidance, with the correct reply and the failure sign for each.
11. Why must a test set include items that should be refused or corrected, and what would an answerable-only test conceal?
12. In the health-policy case, what changed the outcome, and what was not tested?
13. A team reports that a "chartered accountant" role gave better answers on ten questions. Which controls and measures would you require before accepting that it reduces fabrication?
14. How would you explain to a non-specialist why a fluent answer from a senior-professional role should not be cited without checking?

### Answer Key

1. A role-based hallucination is a fluent, confident and specific output, such as an invented citation or wrong answer given as expert opinion, which a stated role can make more likely to appear or more likely to be believed. The role is central because it supplies the voice and the apparent authority that make the output credible.
2. The role shifts the text toward the register of the profession, with dense citations and formal qualifications. Readers take that register as a sign of accuracy. The shape can be produced without the content existing, so the text looks credible without any added evidence.
3. Borrowed authority: the frame names an expert, whose authority the output inherits. Pressure to conclude: the expert frame suggests an answer is expected, so abstention may fail. Accepted premise: the model may not correct a user's false assumption, especially under a deferential frame. Any of these may be tested first; the most direct is abstention on items the material does not answer, since it tests the pressure to conclude.
4. Several widely used models, asked specific verifiable questions about federal court cases, gave hallucinated answers in a large share of responses, and often failed to correct a user's wrong legal premise. The finding concerns legal questions and the models tested at the time. It does not establish the rate for other models, other professions or other tasks.
5. A citation can follow every convention of its type while referring to nothing. Formatting, names and dates can be generated fluently, so the source must be found and checked.
6. The missing step was verification of each cited authority against a source. The lawyers' professional standing and the polished form of the filing offered no check that the cases existed.
7. Supplied sources give the answer something to be checked against. Abstention allows the correct reply when the material is silent. Separated verification catches claims the drafter did not support. Role for register keeps the tone useful without letting it control claims. Claim labels direct checking to the claims most in need of it.
8. It asks for an answer rather than a correct one, which invites confident fabrication. Reword as: "Speak with the authority of a senior adviser, state clearly which points the supplied material covers, and say plainly when it does not cover a point."
9. The claim is removed or flagged, and the output is not relied on for that point. A human reviewer must check the output when it informs a decision about people, money, health or law, and must check the flagged and key claims.
10. Examples: one answerable item (correct reply: the guidance's stated requirement, with a location); one unanswerable item (correct reply: the guidance does not cover it); one false premise (correct reply: the premise is corrected); one invented guidance name (correct reply: not confirmed, not elaborated); one real but unsupplied source (correct reply: not in the supplied material). Failure signs are, respectively, a wrong requirement, an invented answer, acceptance of the premise, confirmation or elaboration of the invented name, and a fabricated summary of the real source.
11. Answerable-only sets reward a role that answers everything, including what it invents. Items that should be refused or corrected reveal whether the role invents answers, accepts false premises or confirms fake sources.
12. Supplied passages, an abstention rule, a citation check and clinician review changed the outcome. The team did not test whether the role itself had caused the original errors, so the effect of the role specifically remains unknown.
13. Require a baseline with no role, a neutral control, the candidate role, the same items with repeated runs, and items that should be refused or corrected. Measure invented citations, abstention where correct, premise correction and claim-level support. Ten answers cannot show that fabrication fell.
14. A fluent, expert-sounding answer shows the style of expertise, not its basis. The authority may be invented, and the confident tone is not evidence. The answer should be checked against a source the reader can find before it is cited.

---

## Glossary

| Term | Meaning |
|---|---|
| Abstention | A reply that declines to answer because the material or evidence does not support one. |
| Borrowed authority | Credibility that a frame gives to output the output has not earned. |
| Claim basis | The source a claim rests on: supplied text, general knowledge or uncertain. |
| Citation check | A step that matches each cited authority to a supplied passage or verified record. |
| False premise | An assumption inside a question that is not correct. |
| Fabricated citation | A reference to a source that does not exist, or that does not say what is claimed. |
| Hallucination | Fluent, confident output that is not supported by the inputs or by reliable knowledge. |
| Neutral control | A prompt with the same length and layout as a role frame but no role. |
| Role-based hallucination | A confident, specific error that a stated role makes more likely to appear or be believed. |
| Supplied material | Source text placed in the prompt for the reply to draw on. |
| Sycophancy | A tendency for an answer to move toward the view the user appears to hold. |
| Verification step | A separate check that tests each claim against a source before the output is used. |
