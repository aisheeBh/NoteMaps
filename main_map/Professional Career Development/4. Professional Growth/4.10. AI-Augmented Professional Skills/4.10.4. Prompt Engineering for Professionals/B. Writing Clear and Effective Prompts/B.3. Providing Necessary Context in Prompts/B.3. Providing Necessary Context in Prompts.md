# B.3. Providing Necessary Context in Prompts

An illustrative claims team asks an AI model to draft a reply to a customer whose policy lapsed in March. The draft is polite, well structured and confidently wrong about the refund rules. The firm measures the refund window from the date of the first payment, a rule every team member knows and nobody wrote into the request. The model did what it was asked; it had no way to know the rule existed, because the only place that knowledge could reach it was the prompt.

> **Definition — Necessary context:** the background a capable reader would need in order to produce the right output, which cannot be recovered from the words of the request alone.

**Why it matters**

- A language model reads the prompt and nothing else. Facts that the writer takes for granted, such as internal rules, the purpose of the work and the people who will use it, are simply absent unless they are written down.
- Missing context does not usually produce an obvious failure. The model fills the gap with the most plausible default, and the result reads as competent. That makes the error easy to miss.
- Too much context is a failure of its own. Background that does not bear on the task dilutes the instruction and invites the model to address the wrong issues.
- Context is the cheapest form of quality control available. A few well-chosen sentences often prevent more errors than any amount of rewording.

---

## What a Model Cannot Know

### The gap between writer and reader

The writer of a prompt carries a large store of knowledge that never appears on the page. It includes the organisation's history, its approvals and thresholds, the vocabulary its teams use, the customers it serves and the mistakes it has already made. The model holds none of this. It holds whatever general patterns it learned in training, plus the words of the prompt.

- **The writer's store** — purpose, audience, constraints, definitions, precedent and unwritten rules.
- **The model's store** — broad general knowledge, which may be out of date or may not apply to this organisation, plus the text in front of it.
- **The gap** — everything in the first store that is not in the second.

> **Key point:** a prompt is the only bridge across this gap. Whatever the writer does not put into it does not exist for the model.

**Figure 1.** Only what is written in the prompt crosses from the writer's knowledge to the model.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222

    W["Writer's knowledge<br/>norms, purpose, audience, history"]
    X["Unwritten assumptions<br/>never reach the model"]
    P["Written prompt<br/>the only channel"]
    T["General patterns<br/>learned in training"]
    M["Model<br/>reads the prompt and its patterns"]
    O["Output<br/>reads as competent"]

    W ==> P
    W -. "not written down" .-> X
    P ==> M
    T --> M
    M ==> O

    class W core
    class P key
    class X caution
    class T muted
    class M detail
    class O good
```

### Background, situation and constraints

Context can be sorted into a few kinds. Each kind fails in a different way when it is missing.

- **Organisational rules** — approvals, thresholds, policies, the house style of a document.
  - Without them, the output may be generally sensible but locally wrong.
- **Situation** — what has already happened, what stage the work is at, what decision is pending.
  - Without it, the model answers as if the matter were new.
- **Audience** — who will read the output, what they already know, what they will do with it.
  - Without it, the register, depth and assumed knowledge are a guess.
- **Definitions** — what a term means in this setting.
  - Without them, a common word takes its everyday meaning.
- **Constraints** — what must not be done, which sources may be used, which limits apply.
  - Without them, the model may produce something legitimate in general but forbidden here.

**Figure 2.** The background a prompt must carry, from the organisation's norms to the material the model processes.

![Figure 2. The background a prompt must carry, from the organisation's norms to the material the model processes](fig-B3-context-layers.svg)

> **Definition — Background knowledge:** the stock of facts, rules and assumptions that an insider uses without thinking and that an outsider must be told.

### What the model does with a gap

- A model does not respond to a gap by asking. Unless the setting has been designed for questions, it proceeds with the most plausible completion.
- The most plausible completion is usually the most generic one: the common rule, the typical audience and the standard definition.
- The generic completion is exactly what the organisation's rule was meant to override, which is why the error is systematic and not random.

**Figure 3.** How an unstated assumption becomes a confident error.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    A["Writer's unstated assumption<br/>the financial year starts in April"]
    B["Prompt omits the assumption"]
    C["Model fills the gap<br/>with the most plausible default"]
    D["Output reads as correct<br/>and confident"]
    E{"Does the reviewer<br/>know the assumption?"}
    OK["Error caught<br/>at review"]
    BAD["Wrong figures<br/>reach the decision"]

    A ==> B ==> C ==> D ==> E
    E -- "yes" --> OK
    E -- "no" --> BAD

    class A core
    class B detail
    class C key
    class D key
    class E key
    class OK good
    class BAD caution
```

---

## The Curse of Knowledge

### The bias that hides the gap

The main reason professionals leave context out is not carelessness. It is a bias in how knowledge is projected. Once a person knows something, it becomes difficult to imagine not knowing it, and the knowledge seems obvious to everyone.

> **Definition — Curse of knowledge:** the difficulty a better-informed person has in setting aside what they know when predicting how someone less informed will think or act.

**Study card — Camerer, Loewenstein and Weber (1989), "The Curse of Knowledge in Economic Settings: An Experimental Analysis" (*Journal of Political Economy*)**

- **Design:** experimental markets in which some participants held private information, such as the value of an item, that others did not have.
- **Finding:** better-informed participants often failed to act on the basis that others lacked their information. Market forces reduced the effect considerably, but did not remove it.
- **Significance:** knowledge that feels obvious to its holder can cost that holder in exchange, even when it is in their interest to take the other side's view.
- **Relevance to prompts:** a writer who knows the refund rule cannot easily imagine a reader who does not, so the rule goes unstated.

> **Watch out:** the curse is not a lack of intelligence. The more expert the writer, the harder the gap is to see, because expertise is precisely the knowledge that has become automatic.

### How the curse appears in prompts (illustrative examples)

- **The obvious definition** — the writer uses "active client" without saying the threshold is three transactions in twelve months.
- **The unstated approval** — the writer asks for a draft "ready to send" without saying that legal must approve any wording about liability.
- **The inherited constraint** — the writer asks for a summary "for the board" and does not say that the board wants only figures above a stated materiality threshold.
- **The shared history** — the writer refers to "the Hartley problem" without saying what happened.

> **Example (illustrative):** a writer who has spent months on a supplier dispute writes "summarise the position for the usual audience". The writer's usual audience is clear to them. The model must guess, and it will guess that the audience is general.

### The reverse check

- Before sending a prompt, a professional reads it as if they were a capable newcomer who had joined the team that morning.
- Every term, threshold, name and rule that such a newcomer would need to ask about is a candidate for the context block.
- The newcomer test is imperfect, because the writer cannot fully forget. It still catches most omissions.

---

## Common Ground and Grounding

### Why conversation does not face this problem

Human conversation solves the gap continually. When a colleague says "the usual form", the listener can ask which one, glance at a shared document, or simply recall the last time the phrase was used. The two people share a body of mutual knowledge, and they can repair misunderstandings as they go.

> **Definition — Common ground:** the mutual knowledge, beliefs and assumptions that two parties know they share, and rely on when they communicate.

**Study card — Clark and Brennan (1991), "Grounding in Communication" (in the edited volume *Perspectives on Socially Shared Cognition*, American Psychological Association)**

- **Design:** a conceptual analysis of how people coordinate meaning in conversation.
- **Finding:** conversation depends on common ground, which partners build up and update as they go. Contributions move through a presentation phase, in which one person speaks, and an acceptance phase, in which the partner signals understanding or asks for repair.
- **Significance:** establishing common ground costs effort, and the cost depends on the purpose of the exchange and the medium used.
- **Relevance to prompts:** a written prompt sent to a model has almost no acceptance phase. The model rarely signals confusion before it answers, so the writer must put the common ground into the prompt in advance.

### Grounding criterion and repair

- The **grounding criterion** is the standard that a message is understood well enough for the purpose at hand.
- In a conversation, repair is cheap: a listener says "which one?" and the speaker clarifies.
- In a prompt, repair is expensive. The writer must read the output, infer what went wrong, and add the missing context to a new version of the prompt.
- The implication is that a prompt should carry the common ground the writer would otherwise have supplied through repair in person.

**Figure 4.** The cycle of presenting a prompt, judging the response and repairing the prompt when the common ground was missing.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    W["Writer presents a prompt<br/>with the context it has"]
    M["Model responds<br/>from the prompt alone"]
    J{"Does the response show the<br/>intended understanding?"}
    A["Accept and log<br/>the prompt version"]
    R["Repair: write the missing<br/>context into the prompt"]

    W ==> M ==> J
    J -- "yes" --> A
    J -- "no" --> R
    R -. "next attempt" .-> W

    class W core
    class M key
    class J key
    class A good
    class R accent
```

---

## Deciding What Counts as Necessary

### Context is a choice, not a default

- Every prompt could carry more background than it does. The skill lies in selecting the background that changes the output.
- A useful way to decide is to ask, for each candidate fact, whether leaving it out would make a capable newcomer produce a different and worse answer.
- The question is about the output, not about how interesting or accurate the fact is.

### A test for each piece of context

The following sequence applies the test to each candidate. It keeps the context that changes the output, points to material that is already present, and drops general knowledge the model already has.

**Figure 5.** A test that decides whether a candidate fact belongs in the prompt.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222

    C["Candidate fact"]
    Q1{"Would a capable newcomer get the<br/>output wrong without it?"}
    Q2{"Is it specific to this organisation,<br/>client or task?"}
    Q3{"Is it already in the<br/>input material?"}
    Q4{"Does it change what the output<br/>should contain?"}
    IN["Include it, stated plainly"]
    PT["Point to the input<br/>rather than restate it"]
    SK["Omit it: general knowledge<br/>the model already holds"]

    C ==> Q1
    Q1 -- "no" --> SK
    Q1 -- "yes" --> Q2
    Q2 -- "no" --> Q4
    Q2 -- "yes" --> Q3
    Q3 -- "yes" --> PT
    Q3 -- "no" --> Q4
    Q4 -- "yes" --> IN
    Q4 -- "no" --> SK

    class C core
    class Q1,Q2,Q3,Q4 key
    class IN good
    class PT detail
    class SK muted
```

### Context the model needs versus context it merely enjoys

- **Needed:** the threshold, the definition, the approval rule, the audience and the constraint that the output must respect.
- **Enjoyed but not needed:** the history of how the organisation arrived at its rule, anecdotes about past projects, and details that the output will never use.
- **Needed later, possibly:** information that matters only for an edge case. It may be stated briefly and marked as applying only to that case.

> **Remember:** context that does not change the output is noise, however accurate it is.

---

## Relevance Versus Volume

### Why more material can make answers worse

- A longer prompt contains more material for the model to weigh. Some of that material will be irrelevant, and irrelevant material competes with the material that matters.
- Background can also contradict the instruction. A long history of an account may contain a rule that has since changed, and the model cannot tell which version is current unless the prompt says so.
- Volume also hides priority. If ten facts are given equal weight in a block of text, the writer has not said which one decides the answer.

**Figure 6.** Context blocks placed by their relevance to the task and their volume.

![Figure 6. Context blocks placed by their relevance to the task and their volume](fig-B3-relevance-volume.svg)

> **Watch out:** a long prompt is not a thorough prompt. Length is a cost that must be justified by what each sentence changes.

### Grice's maxims of quantity and relation

Paul Grice's essay "Logic and Conversation" (1975) describes the rules that cooperative speakers normally follow. Two are directly relevant to context.

- **Maxim of quantity** — make the contribution as informative as the purpose requires, and no more informative than that.
- **Maxim of relation** — be relevant to the purpose of the exchange. Some readings of Grice treat relevance as a way of meeting the quantity requirement.
- **Application:** the writer should supply what the purpose requires and withhold what it does not. Both errors are real: too little context leaves the output ungrounded, and too much hides what matters.

### Padded and focused context compared

The table compares two versions of the same background block for a request to draft a renewal letter.

| Feature | Padded version | Focused version |
|---|---|---|
| Length | Several pages of account history | Six labelled lines of rules and facts |
| Decisive rule | Appears in paragraph nine | Stated first, with its threshold |
| Audience | Implied by the history | Named, with what they already know |
| Risk for the model | Weights old and current rules equally | Has a single current rule to apply |
| Risk for the writer | Hard to review and easy to contradict | Easy to check line by line |

> **Key point:** the focused version is not shorter for the sake of brevity. It makes the decisive facts findable and checkable.

---

## Stating What the Organisation Takes for Granted

### Implicit rules

Every organisation carries rules that its members follow without remembering them. They are the most dangerous omissions, because nobody notices that they are missing.

- **Thresholds** — the point at which a case becomes a formal complaint, an escalation or a regulatory report.
- **Sequences** — the order in which approvals must occur.
- **Vocabulary** — the internal name for a product, the meaning of a code, the abbreviation used in a region.
- **Exclusions** — categories that are never discussed in a particular forum, or customers who are handled elsewhere.
- **Tone** — what is acceptable to say to a regulator, a client or a staff member, and what is not.

### How to surface them

- Ask the people who do the work what they would correct if a new colleague made a mistake. Their corrections are usually the unwritten rules.
- Review past failures. The causes of rework often reveal a rule that was never stated.
- Write the rule as a sentence with its boundary (illustrative rule): "A complaint becomes formal when the customer uses the word 'ombudsman' or when a second contact follows within fourteen days."
- Mark what is uncertain. If the rule is only usually followed, say so, so that the model does not treat it as absolute.

> **Watch out:** a rule written as a general principle is often misapplied. "Be fair to customers" gives the model no boundary. The threshold, the exception and the reason for the exception are what make the rule usable.

### Worked example (illustrative): an approval rule for a pricing note

- **Situation:** a sales operations team asks a model to draft a pricing note for a long-standing client.
- **Unstated rule:** any discount above a set level requires finance approval before the note is sent, and the note must not mention the approval.
- **Draft prompt (illustrative):** "Draft a pricing note for the client. Keep it friendly and brief."
- **Likely output:** a friendly note that offers a discount without any approval wording, which looks complete to someone who does not know the rule.
- **Revised context (illustrative):**
  1. Discounts above the agreed level need finance approval first.
  2. If the requested discount is above that level, the draft must say that the proposal is subject to approval, and must not state the discount as agreed.
  3. The audience is the client's procurement lead, who expects formal wording.
- **Lesson:** the revision adds no general wording, only the rule and its consequence for the output.

---

## Writing the Context Block

### Separate background from the material

- Background, instruction and input material should be visibly separate. The model can then tell which text sets the rules and which text is the item to be processed.
- A simple label such as "Background" or "Rules that apply" before the rules, and "Material to process" before the input, is usually enough.
- Separation also helps the writer. It is easier to review a context block that stands on its own than one woven through the instruction.

### Write facts with their status

- State what is known, and what is assumed. "The client's contract renews on 1 July" is a fact. "The client probably wants a shorter contract" is an assumption and should be labelled as one.
- Give the date or version of a rule where it may change. A rule that was current last year may be out of date.
- Do not present a guess as a rule. A model that reads a guess as a rule will apply it with the same confidence as a true rule.

> **Watch out:** a claim the model cannot check can be wrong without anyone noticing. Where the context matters, record its source in the prompt, so that a reviewer can verify it.

### Worked example (illustrative): an onboarding summary

- **Situation:** an HR team wants a model to summarise a new starter's onboarding plan for the line manager.
- **First attempt (illustrative):** "Summarise this onboarding plan for the manager."
- **Context added (illustrative):**
  1. Background: the organisation runs a six-week onboarding plan; week three is a compliance review that cannot be moved.
  2. Audience: the line manager is an experienced engineer who has not run onboarding before.
  3. Constraint: do not mention the employee's health or family information, even if it appears in the plan.
  4. Output: three headings, each with the actions due that week.
- **Lesson:** the second version names the deadline the summary must respect, the reader's level of knowledge and the category of information to omit. The first version left all three to chance.

---

## Case study (illustrative): Renewal letters at a regional insurer

- **Situation:** a regional insurer, Harrow and Vale (illustrative), used a model to draft renewal letters for a large batch of household policies each quarter.
- **Problem:**
  - Letters for customers who had recently made a claim often stated a premium that was not yet final.
  - Letters for customers in one postcode area used a product name that had been withdrawn.
  - The reviewing team caught most errors, but the rework consumed much of the time saved.
- **Diagnosis:**
  - The prompt contained the letter template and the customer data, but no background on how premiums were finalised after a claim.
  - The withdrawn product name was still in the team's shared glossary, but it was not in the prompt.
  - Nobody had asked the claims team what they would correct in a new colleague's letter.
- **Actions:**
  1. Interviewed the claims and pricing staff, and recorded the three rules they said a new colleague always gets wrong.
  2. Added a short background block to the prompt with the rule, its boundary and its date.
  3. Added the list of withdrawn product names, with the replacement for each.
  4. Stated the audience and the reading level the letters must meet.
  5. Tested the revised prompt on a set of past cases chosen to include claims, withdrawn products and mid-renewal changes.
- **Result (illustrative figures):** rework fell from roughly one letter in five to about one in twenty in the test set, and the reviewers reported that the remaining errors were more often matters of judgement than of fact.
- **Side effects / caveats:** the background block grew to about a page, and it had to be updated when pricing rules changed. The team set a review date for it.
- **Lesson:** the errors came from rules that everyone in the organisation knew and that the prompt never stated. Extracting those rules, rather than rewording the request, removed most of the problem.

---

## Open Questions

- **How much context is enough for a capable model?**
  - No general rule has been established. The right amount depends on the task, the model and how much the output is checked, and it is measured best by testing.
- **Can a model be trusted to ask for missing context?**
  - Some systems ask clarifying questions, but whether they ask the right ones, and how often they stop when they should not, is not well understood.
- **How should organisations capture unwritten rules at scale?**
  - Interviews and review of failures work for small teams. How to do this reliably across large organisations, where rules conflict and change, is still being worked out.
- **Does a longer context ever reduce the effort of checking?**
  - A full background gives a reviewer more to verify, but it also makes the reasoning easier to inspect. The balance is not settled.

---

## Summary

- **Necessary context** is the background a capable reader needs and cannot recover from the request alone.
- A model reads only the prompt. Unwritten rules, purpose and audience never reach it, and it fills gaps with generic defaults.
- The **curse of knowledge** makes experts underestimate what others do not know, which is why obvious rules go unstated.
- **Common ground** lets people repair misunderstandings in conversation. A written prompt has no repair channel, so the common ground must be written in advance.
- A **test** decides each candidate fact: would its absence change the output, and is it already present in the input?
- **Relevance** matters more than **volume**. Padding hides the decisive facts and invites conflicts between old and current rules.
- Organisational rules, thresholds, sequences, vocabulary and tone are the most likely omissions. Surface them by asking the people who do the work.
- Separate background from material, state the status of each fact, date rules that change, and record sources where the context matters.

---

## Self-Check

1. Define necessary context and explain why a prompt is the only route by which a model can receive it.
2. Name three kinds of background that are often missing from prompts, and describe the likely failure caused by each.
3. What is the curse of knowledge, and why does it affect experts more than novices?
4. Explain common ground and the grounding criterion, and say why a written prompt lacks the repair that a conversation has.
5. A writer adds the full history of a client account to a prompt, and the model answers using a rule that changed two years ago. What went wrong, and how should the context have been written?
6. Apply the test in Figure 5 to the fact "the organisation's year begins in April" in a prompt that asks for a quarterly variance summary. What should happen to the fact?
7. Distinguish relevance from volume. Why can a longer prompt produce a worse answer?
8. What does Grice's maxim of quantity require of a writer, and what are the two errors it guards against?
9. Give one example of an implicit threshold in a professional setting and rewrite it as a usable rule with its boundary.
10. Why should an unverified guess be labelled as an assumption rather than written as a rule?
11. A colleague says the model "should just know how we do things here". Explain why that expectation is mistaken and what the colleague should do.
12. Design a short interview with a team to surface the unwritten rules that a new colleague would get wrong.
13. A prompt contains a background block, a model answer that follows an old rule, and a reviewer who did not notice. Describe the chain of events and the one change to the process that would most reduce the risk.
14. Explain why background that does not change the output can still do harm.

### Answer Key

1. Necessary context is the background a capable reader needs to produce the right output, which cannot be obtained from the request alone. A model receives only the prompt text plus general patterns from training, so context that is not written into the prompt does not exist for it.
2. Organisational rules, where the output is generically sensible but locally wrong. Situation, where the model treats a pending matter as new. Audience, where the register and assumed knowledge are guessed. Definitions, where a term takes its everyday meaning. Constraints, where a legitimate output breaks a rule that applies here.
3. The curse of knowledge is the difficulty of setting aside one's own knowledge when predicting what less-informed people think or do. Camerer, Loewenstein and Weber (1989) studied it in economic exchanges, where better-informed participants often failed to account for what their counterparts lacked. Experts are more affected because their expertise has become automatic and therefore invisible to them.
4. Common ground is mutual knowledge that two parties rely on. The grounding criterion is the standard that a message is understood well enough for the purpose. In conversation a listener can ask for repair; a model rarely signals confusion before answering, so the writer must put the common ground into the prompt.
5. The history was too long and contained a superseded rule with no date or status, so the model weighted it as if it were current. The context should have stated the current rule, its date, and what had changed, and omitted the superseded history.
6. The fact is likely to change the output, because a variance summary depends on the period it covers, so it passes the test of changing the output. It is not general knowledge, so it should be included, stated plainly. It is probably not present in the input, so it should be stated rather than pointed to.
7. Relevance concerns whether material bears on the task; volume concerns how much is provided. Long prompts contain more irrelevant material, which competes for influence, can contradict the instruction, and hides which facts decide the answer.
8. The maxim requires contributions to be as informative as the purpose requires and no more informative. Too little context leaves the output ungrounded; too much hides what matters.
9. An example is a rule that an account becomes a formal complaint when the customer uses the word "ombudsman" or when a second contact follows within fourteen days. The rule states its trigger and boundary, so the model can apply it.
10. A guess written as a rule will be applied with the same confidence as a true rule. Labelling it as an assumption lets the model and the reviewer treat it accordingly and check it.
11. The model has no access to the organisation's practices unless they are supplied. The colleague should interview the people who know the practices, write the rules with their boundaries and test the prompt against past cases.
12. The interview should ask what a new colleague gets wrong, which corrections are most frequent, what past failures had in common, and where the team says "it depends". Answers should be turned into rules with thresholds and boundaries.
13. The chain is: an outdated or missing rule enters the prompt, the model applies it confidently, and the reviewer does not know the rule has changed. The most useful single change is to require each rule in the background block to carry a date and an owner, and to have reviewers check outputs against a named current rule.
14. Background that does not change the output dilutes the instruction, competes for the model's attention and makes the prompt harder to review. It can also introduce outdated or contradictory material that the model then uses.

---

## Glossary

| Term | Meaning |
|---|---|
| Background knowledge | Facts, rules and assumptions an insider uses without thinking and an outsider must be told. |
| Common ground | Mutual knowledge and assumptions that two parties know they share and rely on. |
| Curse of knowledge | The difficulty of setting aside one's own knowledge when predicting what less-informed people think. |
| Grounding | The joint process by which parties establish that they have understood each other. |
| Grounding criterion | The standard that a message is understood well enough for the purpose at hand. |
| Implicit rule | A rule that members of an organisation follow without it being written down. |
| Maxim of quantity | Grice's principle that a contribution should be as informative as the purpose requires, and no more. |
| Maxim of relation | Grice's principle that a contribution should be relevant to the purpose. |
| Necessary context | Background a capable reader needs to produce the right output and cannot recover from the request alone. |
| Omitted assumption | A premise the writer takes for granted and does not state, so the model fills it with a default. |
| Repair | Action taken in a conversation or a revised prompt to correct a misunderstanding. |
| Relevance | The degree to which a piece of information bears on the task at hand. |
| Tacit knowledge | Knowledge that is used in practice but cannot easily be stated. |
