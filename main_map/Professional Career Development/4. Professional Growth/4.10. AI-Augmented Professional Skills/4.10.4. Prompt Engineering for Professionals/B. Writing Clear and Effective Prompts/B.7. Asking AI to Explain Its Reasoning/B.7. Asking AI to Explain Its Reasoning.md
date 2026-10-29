# B.7. Asking AI to Explain Its Reasoning

A risk analyst asks an AI model why it rated a loan applicant as high risk. The reply gives four tidy reasons, each sounding sensible. Two of them quote income figures that are not in the file, and a third cites a policy clause that does not exist. The analyst asked for reasons because she must defend the decision to a credit committee. She now has four claims to check, and no reliable way to tell which of them, if any, actually drove the rating.

A request for reasons is one of the most useful additions a professional can make to a prompt, and one of the easiest to misread. Done well, it turns a bare answer into a set of statements that a person can test against the source, the assumptions and the alternatives. Done carelessly, it produces a persuasive story that looks like an audit trail and is not one.

> **Definition — Justification request:** an instruction asking a model to state the reasons, assumptions, supporting evidence, alternatives, conditions and expressed uncertainty behind an answer, so that each part can be checked.

**Why it matters**

- A bare answer gives the reader nothing to test. A justification gives each part its own way to be wrong, which makes errors findable.
- Professionals must defend decisions to colleagues, clients, auditors and regulators. A justification request can prepare that defence, but only if each part of it is verified.
- The request changes what the reader is inclined to believe. A reasoned answer is persuasive whether or not the reasoning is sound.
- The request costs a single sentence to add, which is why it is often added without thought and why its output is often accepted without checking.
- Asking for reasons is also a way of asking for more of the model's text. More text means more claims, and more claims means more places for error.

---

## What a Justification Can Ask For

A request for reasoning is not one thing. It can ask for several distinct parts, and each part serves a different purpose and fails in a different way.

### Reasons for the claim

- **Reasons** are the considerations that support the answer, stated in the model's own words.
  - *e.g.* "The applicant's debt-to-income ratio is above the threshold in the policy."
- Reasons are the most common request and the least informative on their own. They read as explanations whether or not they match the material.
- A good reason names something that could be looked up: a figure, a rule, a date or a passage.

### Stated assumptions

- **Assumptions** are the things that must be true for the answer to hold, but which the model has taken for granted.
  - *e.g.* "This assumes the applicant's income is reported net of tax."
- Assumptions are often the most valuable part of a justification, because a wrong assumption can invalidate a correct-looking answer.
- They are also the part most often missing. A model that is not asked to state assumptions will usually not volunteer them.

### Evidence quoted from the supplied input

- **Quoted evidence** is a passage from the material the model was given, reproduced word for word and located so that a reader can find it.
  - *e.g.* the exact sentence from a policy document, with its section and page.
- Quotation is the only part of a justification that can be checked mechanically: either the words appear in the source or they do not.
- A request for evidence without a locator is weak. A quotation with no page, section or line can be invented at no cost.

### Alternatives considered

- **Alternatives** are other answers the reader might reasonably expect, and the reason each was set aside.
  - *e.g.* "A medium-risk rating was considered, but the missed payment in the last year outweighs the stable employment history."
- Alternatives help a reader see whether the answer was chosen from a live range or was the first thing offered.
- They can be padding. A list of three alternatives that nobody would seriously consider adds length without adding checkable content.

### Conditions that would change the answer

- **Conditions** are the facts or changes that would make the answer different.
  - *e.g.* "If the applicant's arrears were cleared before the decision date, the rating would move to medium."
- Conditions are the most useful part of a justification for decision-making, because they tell the reader what to verify before acting.
- They turn a justification from a story about the past into a set of testable predictions about the input.
- They also expose dependence. An answer that cannot name any condition under which it would change is probably not sensitive to the evidence at all.

### Expressed uncertainty

- **Expressed uncertainty** is a statement of how confident the model is, and why that level of confidence is appropriate.
  - *e.g.* "Moderately confident. The arrears figure is clear, but the employment status is ambiguous in the file."
- Uncertainty statements are only useful if they vary with the evidence. A model that is always "fairly confident" tells the reader nothing.
- Expressed uncertainty is the most studied of these components, and the evidence on it is set out in the next part.

> **Key point:** each component answers a different question for the reader — *why*, *on what basis*, *according to what*, *compared with what*, *what would change it* and *how sure*. A justification is complete only when the components together let the reader answer each question.

**Figure 1.** The components of a justification request, and the question each answers for the reader.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    R["Justification request<br/>asked together with the task"]
    C["Claim<br/>the answer itself"]
    W["Reasons<br/>why the claim seems right"]
    A["Assumptions<br/>what must be true"]
    E["Quoted evidence<br/>passages with locators"]
    L["Alternatives<br/>other answers and why set aside"]
    K["Conditions<br/>what would change the answer"]
    U["Expressed uncertainty<br/>how sure, and on what basis"]

    R ==> C
    C --> W
    C --> A
    C --> E
    C --> L
    C --> K
    C --> U

    class R core
    class C key
    class W,A,L,K,U detail
    class E good
```

---

## Verbalised Confidence and What It Measures

### Two ways a model can signal confidence

- **Token probability** is the likelihood a model assigns to the words it generates. It is a property of the text generation process.
- **Verbalised confidence** is confidence the model states in words or as a number in its reply, such as "I am fairly sure" or "70 per cent".
- The two need not agree. A verbal statement is a piece of text, and text is generated by the same process as the answer it accompanies.

> **Definition — Calibration:** the degree to which stated confidence matches the frequency with which answers at that confidence turn out to be correct. A model that says "80 per cent" and is right about eight times in ten is well calibrated on that set of questions.

**Study card — Lin, Hilton and Evans (2022), "Teaching Models to Express Their Uncertainty in Words" (*Transactions on Machine Learning Research*, 2022)**

- **Design:** GPT-3 was trained to give an answer followed by a confidence level in words, on a set of arithmetic questions the authors called CalibratedMath. Its verbal confidence was compared with its probability estimates.
- **Finding:** the stated confidence levels, once converted to probabilities, were described by the authors as well calibrated on the test suite. Calibration held only partly when the questions were moved away from those the model had been trained on.
- **Significance:** a model can be taught to state uncertainty in words, and such statements can carry information, but the match with accuracy is conditional on the kind of question.

**Study card — Kadavath and colleagues (2022), "Language Models (Mostly) Know What They Know" (Anthropic, arXiv 2022)**

- **Design:** models were asked to answer multiple-choice and true-or-false questions, and then to say whether their own answers were true. For open-ended questions, the model first proposed an answer and then estimated the probability that it was true.
- **Finding:** larger models were fairly well calibrated on multiple-choice and true-or-false questions when the question was formatted correctly. The authors described the self-evaluation results on open-ended tasks as encouraging.
- **Significance:** models carry some information about their own reliability, which can be elicited. The method depends on the format and the task, so its value must be tested on each use.

**Study card — Tian and colleagues (2023), "Just Ask for Calibration" (EMNLP 2023)**

- **Design:** models tuned with human feedback were asked for their confidence in two ways: as probabilities read from their outputs, and as confidence stated in words. Both were compared with how often the answers were correct.
- **Finding:** confidence stated in words was better calibrated than the probabilities read from the model's output.
- **Significance:** for chat-tuned models, the stated confidence can be a better guide to reliability than the raw probabilities. It is still not perfect, and the authors do not present it as a guarantee.

**Study card — Xiong and colleagues (2024), "Can LLMs Express Their Uncertainty?" (ICLR 2024)**

- **Design:** an empirical comparison of ways to elicit confidence from models through prompts alone, including verbalised confidence and methods that sample several responses and measure how consistently they agree.
- **Finding:** models that verbalise their confidence tend to be overconfident. Consistency among multiple responses, and better ways of combining them, help reduce that overconfidence. No single technique consistently outperformed the others, and all methods struggled on tasks that need specialised professional knowledge.
- **Significance:** verbal confidence is a useful signal but a biased one, and it is worth comparing with agreement across repeated answers.

> **Watch out:** the studies above concern specific models, question sets and methods. They support a cautious statement, not a general one: stated confidence is sometimes informative and often overconfident. The reader must test it on the task at hand.

**Figure 2.** Stated confidence against how often answers were right, in a schematic overconfident pattern and a closer one.

![Figure 2. Stated confidence against how often answers were right, in a schematic overconfident pattern and a closer one](fig-B7-calibration-schematic.svg)

### Why expressed uncertainty is easy to misread

- **Precise-looking numbers** such as "87 per cent" suggest measurement that has not been done.
  - A number generated in a reply is a piece of text, not a calibrated estimate, unless its calibration has been tested.
- **Hedging language** such as "may" or "possibly" is often generic. It appears whether or not the model has any real basis for doubt.
- **Confidence in a repeated answer** is not the same as independent confirmation. The same model asked twice may give the same wrong answer with the same assurance.
- **Uncertainty about the wrong thing** is common. A model may express doubt about a trivial detail while stating an invented figure with complete confidence.

> **Watch out:** a request for a confidence percentage is not a request for accuracy. It is a request for text that looks like a confidence estimate. Its usefulness has to be measured against known answers.

---

## What Each Request Is Good For

Each component of a justification helps with a particular kind of checking and carries its own limit. The table compares the most common requests.

**Table 1.** Common justification requests, what each is good for and its main limit.

| Request | Good for | Main limit |
|---|---|---|
| Reasons for the answer | Seeing the logic a reader can follow and dispute | Reads as persuasive whether or not it matches the material |
| Stated assumptions | Finding the premises that a correct-looking answer depends on | Assumptions the model does not recognise as assumptions stay hidden |
| Quoted evidence with locators | Checking each claim against the source in minutes | Quotations can be invented or taken out of context if not checked |
| Alternatives considered | Testing whether the answer was chosen from a real range | Easily padded with alternatives nobody would consider |
| Conditions that would change the answer | Deciding what to verify before acting | Generic conditions such as "if the facts changed" add nothing |
| Expressed uncertainty | Triage: deciding which outputs need a closer look | Often generic, and not reliably matched to accuracy |

- **The strongest requests are the ones that can be tested.** Quotations and conditions can be checked against the input or by changing it. Reasons and confidence are harder to check and need more care.
- **Asking for several components together** lets each one check the others. A reason that does not match a quoted passage, or an assumption that does not appear in any condition, is a visible inconsistency.

**Figure 3.** Common justification requests placed by how much they reveal and how easily their claims can be checked (schematic placement, a judgement rather than a measurement).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
quadrantChart
    title Justification requests by how much they reveal and how easily they are checked
    x-axis Hard to check --> Easy to check
    y-axis Reveals little --> Reveals much
    quadrant-1 Reveals much and easy to check
    quadrant-2 Reveals much but hard to check
    quadrant-3 Reveals little and hard to check
    quadrant-4 Easy to check but reveals little
    Quoted passages with locators: [0.82, 0.70]
    Stated assumptions: [0.55, 0.80]
    Conditions that would change the answer: [0.62, 0.90]
    Alternatives considered: [0.40, 0.62]
    Expressed uncertainty: [0.22, 0.45]
    Bare percentage confidence: [0.12, 0.40]
    Bare explanation of steps: [0.15, 0.25]
    Yes or no with no reasons: [0.92, 0.10]
```

---

## Writing the Request

### Ask for the reasons in the same request

- A justification is most useful when it is requested with the task, not as an afterthought in a second message.
  - Asking "why?" after the answer invites a reconstruction, which may not match the reasoning that produced the answer.
- Tell the model what the reasons are for. "The reasons will be checked against the policy document by a second reviewer" changes what counts as an adequate reason.
- State the purpose once. A purpose stated at the start shapes every part of the reply.

### Anchor each part to the input

- Ask for evidence in terms the input can satisfy.
  - *e.g.* "For each reason, quote the sentence from the policy that supports it, and give its section number."
- Ask the model to say when the input does not contain support. "If no sentence in the policy supports a point, say so and do not infer one" is a plain instruction the model can follow or break, and whose breach is visible.
- Keep the material available. A request to cite a document the model cannot see produces citations that look plausible and are unsupported.

### Ask for assumptions explicitly

- Assumptions do not appear unless asked for, because they are the background the answer was built on.
- Ask for them by name: "List the assumptions this answer relies on, including any about dates, currency, definitions or the applicant's circumstances."
- Ask which assumptions the answer would be most sensitive to. This turns a list into a ranking that a reviewer can act on.

### Ask for conditions in concrete terms

- A vague request for "caveats" produces hedges. A request for conditions produces testable statements.
  - *e.g.* "Name one change to the input that would reverse the rating, and say what that change would be in the file."
- Conditions are most useful when they can be checked against the source or by a person. A condition that depends on facts outside the file must be flagged as unverified.

### Ask for the alternatives in a useful form

- Ask for the strongest alternative a competent colleague might propose, and why the answer prefers the chosen one.
- Limit the number. Two serious alternatives are more useful than five weak ones.

### Ask for uncertainty with a basis

- A request for a confidence level should always ask for the reason for that level.
  - *e.g.* "Give a confidence level from low to high, and name the single fact that most limits it."
- A named limiting fact is checkable. A bare adjective is not.

> **In practice:** a useful justification request names the purpose, the input, the parts required and the form each part must take, in plain sentences. It does not ask for a long explanation of everything.

---

## Reading the Output as a Claim

A justification is a set of claims about the answer. It is not a record of how the answer was produced. This is the single most important habit: the reasons are a draft to check, and each part must pass its own test before it is relied upon.

- **A plausible explanation is evidence of fluency.** That a reason reads well says little about whether it is the reason.
- **Each claim has a different check.** A quotation is checked against the source. An assumption is checked against the case. A condition is checked by changing the input. Uncertainty is checked against evidence of past performance.
- **A check must use information the reader can access.** Asking the model to re-examine its own reasons, without giving it the source or an external result, often produces the same reasons again.

**Figure 4.** Checking a justified answer before relying on it, with a route for claims that cannot be verified.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    S["Justified answer received"]
    Q1{"Does every quoted passage<br/>appear in the source?"}
    Q2{"Do the stated assumptions<br/>hold for this case?"}
    Q3{"Does changing one input<br/>change the answer as stated?"}
    Q4{"Is the confidence supported<br/>by the evidence?"}
    OK["Accept the claim<br/>for its stated purpose"]
    FX["Verify independently<br/>with a person or record"]
    RJ["Reject or rewrite<br/>the claim"]

    S ==> Q1
    Q1 -- "yes" --> Q2
    Q1 -- "no" --> RJ
    Q2 -- "yes" --> Q3
    Q2 -- "no" --> FX
    Q3 -- "yes" --> Q4
    Q3 -- "no" --> FX
    Q4 -- "yes" --> OK
    Q4 -- "no" --> FX
    FX -.-> RJ

    class S core
    class Q1,Q2,Q3,Q4 key
    class OK good
    class RJ caution
    class FX accent
```

### Check the quotation first

- Find each quoted passage in the source, word for word. A quotation that does not appear is a clear failure, and it casts doubt on the rest of the justification.
- Read the passage around the quotation. A real sentence can still be used to support a claim it does not make.
- Check the locator. A correct quotation with a wrong page is a warning sign, not a harmless typo.

**Study card — Gao and colleagues (2023), "Enabling Large Language Models to Generate Text with Citations" (EMNLP 2023)**

- **Design:** systems that generated long answers with citations were evaluated on whether the cited sources actually supported the statements they were attached to. The evaluation used both automatic checks and human annotation.
- **Finding:** on the long-form questions drawn from the ELI5 question set, the best systems still lacked complete citation support in about half of their answers.
- **Significance:** a citation is a claim about support, and that claim fails often even in systems designed to produce citations. Every citation needs to be opened.

### Test the assumptions against the case

- Ask whether each assumption holds for this case, not in general. An assumption about currency or tax treatment may be correct for one market and wrong for another.
- Mark any assumption that cannot be checked from the file. Its presence is a reason for caution, not an acceptance.

### Change one input and see whether the answer moves

- Take a condition the model named and apply it to the input. If the answer does not move as the justification predicts, the justification was not describing what drove the answer.
- Change one thing at a time. A simultaneous change makes it impossible to tell which factor mattered.
- Be cautious about a result that is confirmed only once. Repeated trials give a better picture of sensitivity.

### Compare confidence with evidence

- Ask what the confidence rests on. A high level with no named basis, or a basis the file does not contain, should be lowered.
- Check the stated confidence against past performance on similar questions, where that record exists. Calibration is a property of a model on a task, and it must be measured there.
- Where several answers to the same question agree, the agreement is useful evidence. It is still not proof, because the answers may share the same error.

> **Watch out:** a justification that cites a clause, a passage or a figure is not verified because the citation looks precise. Precision of form is not accuracy of content.

> **Watch out:** asking a model to rate its own justification is a weak check. If it has no access to new information, its second opinion will usually echo its first.

### Read the whole justification together

- Look for inconsistencies between parts. A reason that relies on an assumption the answer later rejects, or a confidence level that conflicts with the conditions named, signals a problem.
- A justification with no visible weak point is not necessarily sound. It may simply be written to persuade.

**Figure 5.** A justified answer as layers, each checked against a different kind of evidence.

![Figure 5. A justified answer as layers, each checked against a different kind of evidence](fig-B7-layered-justification.svg)

---

## Worked Example and Case Study

### Worked example (illustrative): a recommendation for a supplier

- **Situation:** a procurement analyst at a mid-sized food manufacturer asks a model to recommend one of two packaging suppliers. The supplier price lists and delivery records are attached.
- **Weak request:** "Which supplier should we use, and why?" The reply recommends the cheaper supplier, with reasons about price and reliability. Two reasons quote delivery times that do not appear in the attachments.
- **Improved request:**
  1. State the purpose: the recommendation goes to a category manager, who will check it against the attached delivery records.
  2. For each reason, quote the sentence from the attached records that supports it, with the table or page it comes from.
  3. List the assumptions, especially about volumes, currency and the treatment of delivery surcharges.
  4. Name one change to the inputs that would reverse the recommendation.
  5. Give a confidence level and the single fact that most limits it.
- **Checked reply (illustrative figures):** the quotations are found in the records, except one which belongs to a different supplier. The assumption that volumes stay flat is marked as a major risk. The condition named is a 10 per cent rise in urgent orders, which would reverse the recommendation.
- **Lesson:** the improved request did not make the model more correct. It made each claim testable, and the one false quotation showed that the cheaper answer should not yet be accepted.

> **Watch out:** the figures in the worked example are illustrative figures, not data from any real supplier.

### Case study (illustrative): a credit committee and an unchecked rationale

- **Situation:** a regional lender, Harbourside Credit (illustrative), began using a model to draft written reasons for each small-business loan decision, so that declines could be explained to applicants.
- **Problem:**
  - Drafts were persuasive and well organised.
  - Two decline letters cited a turnover threshold that was not in the lender's policy, and one cited a sector restriction that had been withdrawn.
  - The loan officers signed the letters without opening the policy, because the letters read as if they had been checked.
- **Diagnosis:**
  - The request asked for reasons but not for the sentences in the policy that supported them.
  - No one was asked to verify assumptions about the applicants' sectors.
  - Confidence was not requested at all, so reviewers had no sign of which decisions were borderline.
- **Actions:**
  1. Changed the request to require a quoted policy sentence, with its section, for every reason.
  2. Required a list of assumptions, and a named condition that would change each decline.
  3. Set a rule that any decline whose quoted policy sentence could not be found was returned for review.
  4. Trained loan officers to change one applicant detail at a time and see whether the letter's reasons moved as stated.
- **Result (illustrative figures):** in the first month of the revised process, the review rule returned a share of drafts for correction, and the phantom threshold did not reach an applicant again.
- **Side effects / caveats:** the revised letters were longer, and officers reported that the checking took time they had not planned for.
- **Lesson:** the value of a stated reason lies in its checkability. A reason that cannot be traced to the policy is not a reason the lender can rely on.

---

## Watch Out for These Traps

> **Watch out:** a stated reason may not be the reason that drove the answer. Explanations can read as a faithful account while omitting the factors that actually mattered, so each one is a claim to check rather than a record.

> **Watch out:** asking for "more detail" lengthens the reply without making it more accurate. Length is not evidence of thoroughness, and a longer justification contains more claims to verify.

> **Watch out:** a confidence number invites trust it has not earned. Ask what the number rests on, and whether its calibration has been tested on questions like this one.

> **Watch out:** when a justification names a source, check that the source is in the material provided. A named but absent source is the most common form of fabricated support.

> **Watch out:** a set of alternatives may be arranged to make the chosen answer look like the obvious winner. Ask for the strongest alternative, not the most convenient one.

---

## Open Questions

- **Can a model's stated reasons ever be treated as evidence about its process?**
  - Faithfulness studies show that explanations can omit real influences on an answer. Methods for checking explanations against behaviour are being developed, and their reliability is not yet settled.
- **How well does expressed uncertainty track accuracy across tasks and domains?**
  - The studies cited above show partial calibration on particular question sets. Whether the match holds for professional judgements, such as credit or clinical triage, is not well mapped.
- **Do conditions named by a model reliably predict the effect of changing an input?**
  - Little systematic evidence exists on whether a model's stated sensitivity matches its actual sensitivity over many inputs.
- **Which justification components are worth their cost?**
  - Each component adds length and checking time. The best combination for a given professional task is largely untested.
- **Who is responsible when a justified but wrong decision is acted upon?**
  - The professional who signs, the organisation that deployed the tool and the tool provider share the answer. Standards for proportionate checking are still forming.

---

## Summary

- A **justification request** asks for reasons, assumptions, quoted evidence, alternatives, conditions and expressed uncertainty, so that each part can be checked.
- Each component serves a different purpose: **quotations** and **conditions** are the most testable, while **reasons** and **confidence** need the most care.
- **Verbalised confidence** can be informative for some models and tasks, and it is often **overconfident**; **calibration** must be measured on the task at hand.
- Studies of verbal uncertainty (Lin and colleagues, Tian and colleagues, Kadavath and colleagues, Xiong and colleagues) support a cautious statement, not a general guarantee.
- Requests work best when they **name the purpose**, **anchor evidence to the input**, **ask for assumptions by name**, and ask for **conditions in concrete terms**.
- Read a justification as a set of **claims to check**: quotations against the source, assumptions against the case, conditions by changing one input, and confidence against evidence.
- Citations are claims about support, and such claims fail often even in systems built to produce them. Open every citation.
- A check that uses only the model's own text tends to repeat its errors. Checks need information outside the reply.
- Long, polished or precise-looking justifications are not evidence of soundness.

---

## Self-Check

1. Name the six components a justification request can ask for, and give one example of each.
2. Why is a quotation with a locator more useful than a general reference to "the policy"?
3. Distinguish token probability from verbalised confidence. Why might they disagree?
4. Define calibration. A model says "90 per cent" on a set of questions and is right about half the time. What does that show?
5. Summarise what the Lin and colleagues study found about verbal uncertainty, and state the limit the authors placed on it.
6. What did Xiong and colleagues report about verbalised confidence and consistency across repeated answers?
7. Why does a request to "check your reasons" often fail to improve the reasons? What would make such a check meaningful?
8. A justification names a clause that does not appear in the attached policy. What does this tell you about the other parts of the reply, and what would you do next?
9. Write a condition that would change an answer in a way that is testable, and explain why "if the facts changed" is not a useful condition.
10. A colleague says a justification is sound because it has no obvious weak point. Give two reasons why this inference is weak.
11. In the supplier example, why was the cheaper recommendation not accepted even though one quotation was the only false one?
12. Design a short test to check whether a model's stated sensitivity to one input matches its actual behaviour.

### Answer Key

1. Reasons (the considerations that support the answer), stated assumptions (premises taken for granted), quoted evidence (passages with locators), alternatives considered (other answers and why they were set aside), conditions that would change the answer (testable changes to the input), and expressed uncertainty (a confidence level with a basis). An example of each: "the ratio exceeds the policy threshold"; "income is reported net of tax"; "section 4.2 states the threshold"; "a medium rating was considered"; "clearing the arrears would move the rating to medium"; "moderately confident, because employment status is ambiguous".
2. A locator allows a reader to find the passage in minutes and check that it supports the claim. A general reference cannot be checked without a search, and an invented reference costs nothing to produce.
3. Token probability is the likelihood the model assigns to the words it generates. Verbalised confidence is a statement in the reply. Both come from the same generation process, but a stated level is text and may not match the probability, so they can disagree.
4. Calibration is the match between stated confidence and the frequency of being right at that confidence. Saying 90 per cent while being right about half the time shows overconfidence on that set of questions.
5. Lin and colleagues trained GPT-3 to state confidence in words on arithmetic questions. The authors described the stated levels, once converted to probabilities, as well calibrated on that suite, but calibration held only partly when questions moved away from the training distribution.
6. They reported that verbalised confidence tends to be overconfident, that consistency among multiple responses and better aggregation can mitigate this, and that no single technique consistently outperformed the others.
7. A model asked to re-check its reasons without new information usually reproduces the same reasoning. A meaningful check requires access to the source or to an external result the model did not produce.
8. The fabricated clause is evidence that the quotations and other claims may not match the source. Other parts should be treated as unverified, and each quotation should be checked against the policy before the reply is used.
9. A testable condition: "If the applicant's arrears were cleared before the decision date, the rating would move to medium." It names a specific change that can be made in the file and checked. "If the facts changed" names no change and so cannot be tested.
10. First, a justification may be well written to persuade, so smoothness is not soundness. Second, the weak point may simply be unexamined, because the assumptions and conditions were never requested.
11. The quotation that failed meant the reasons could not be trusted as stated, and the recommendation depended on a cost comparison that the assumptions had not yet tested. The false quotation was a signal that the rest needed checking first.
12. Choose one input and one condition the model named. Create matched inputs that differ only in that factor, several times each. Record whether the answer changes as predicted. Compare the observed change with the change the justification predicted, and report any mismatch.

---

## Glossary

| Term | Meaning |
|---|---|
| Assumption (stated) | A premise a justification relies on, named explicitly so that it can be checked. |
| Calibration | The match between stated confidence and how often answers at that confidence are correct. |
| Citation support | The degree to which a cited source actually supports the statement it is attached to. |
| Condition that would change the answer | A specified change to the input that would alter the answer, stated so that it can be tested. |
| Expressed uncertainty | A statement, in words or numbers, of how confident a model is and on what basis. |
| Justification request | An instruction asking a model to state reasons, assumptions, evidence, alternatives, conditions and uncertainty. |
| Overconfidence | Stated confidence that exceeds the rate at which answers are correct. |
| Quotation locator | The page, section or line that tells a reader where a quoted passage can be found. |
| Self-assessed confidence | Confidence a model reports about its own answer, whether in words or as a probability. |
| Token probability | The likelihood a model assigns to the next unit of text it generates. |
| Verbalised confidence | Confidence stated in the words or numbers of a model's reply. |
