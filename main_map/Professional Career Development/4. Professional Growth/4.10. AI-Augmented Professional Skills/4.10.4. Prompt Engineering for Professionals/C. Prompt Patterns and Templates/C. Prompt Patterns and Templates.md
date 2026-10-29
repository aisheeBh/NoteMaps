# C. Prompt Patterns and Templates

A bid writing team wins a contract on the strength of a proposal drafted in a single afternoon by an experienced writer who had a clear sense of what the evaluation panel wanted. Six months later the same team must answer ten tenders in a fortnight.

The writer is busy, the newer colleagues do not share her sense of the panel, and the prompts they write for an AI model range from one line to a page of half-remembered instructions. The first drafts disagree on basic facts, and the team discovers that its best work existed only in one person's head and one saved conversation.

The remedy is not a longer prompt. It is a way of turning a good solution into something others can recognise, adapt, test and reuse. Prompt patterns name recurring problems and their proven shapes. Prompt templates fix the parts of a request that should not change and name the parts that should. Prompt libraries gather both, with the records that make them safe to share.

> **Definition — Prompt pattern and template practice:** the discipline of identifying recurring prompting problems, describing reusable solutions to them, turning those solutions into tested templates with stated scope and limits, and organising and governing the results so that others can find, trust, adapt and improve them.

**Why it matters**

- Most professional prompting is repetitive. The same comparisons, summaries, reviews, letters and classifications recur across a team, and each recurrence is an opportunity to get the work right once.
- Individual prompts are fragile. Small changes in wording, order or layout can change a result, so a prompt that works for one person may fail quietly for another.
- Reuse multiplies both benefits and mistakes. A flawed template passes its flaw to every user, so reuse must be matched by testing and governance.
- Organisations that reuse prompts well can share what they learn, protect what they have tested and retire what they no longer trust.

---

## Where the Discipline Comes From

Reusable solutions to recurring problems have a long record in design, and the prompt field has borrowed the approach.

- **Architecture.** Alexander, Ishikawa and Silverstein (1977) documented 253 patterns for towns and buildings. Each stated a recurring problem and a documented solution, and the patterns were presented as a language in which larger patterns are assembled from smaller ones.
- **Software.** Gamma, Helm, Johnson and Vlissides (1994) catalogued 23 design patterns in a shared format, making them searchable by problem and easy to discuss by name.
- **Prompting.** White and colleagues (2023) proposed a catalogue of prompt patterns for conversational language models, with a documentation framework and an explanation of how several patterns can be combined in one prompt.
- **Prompt programming.** Reynolds and McDonell (2021) described designing prompts as structures to be reused rather than written afresh, including a meta-prompt that asks a model to propose prompts for a task.

> **Key point:** each tradition learned that a catalogue is only as useful as its format, its searchability and its honesty about limits. The prompt field faces the same three requirements.

### What changed with language models

- A model responds to the whole text it receives, so a small change in wording, order or layout can change the response.
- Outputs are fluent whether or not they are correct, so a template's success is hard to see from a single output.
- Models change over time, so a template that worked before may not work now without re-testing.

**Study card — Zamfirescu-Pereira and colleagues (2023), "Why Johnny Can't Prompt" (CHI 2023)**

- **Design:** people without AI expertise attempted to design prompts for a task, using a prototype tool that supported systematic testing of prompting strategies.
- **Finding:** participants tried prompts in an ad hoc way, carried over assumptions from how they would instruct a person, and overgeneralised from a few results.
- **Significance:** without a shared structure and a test set, reuse is unreliable even among capable people, and each person rediscovers the same weaknesses.

---

## From a Single Prompt to a Shared Library

Reuse comes in stages. Each stage adds reach, and each requires more discipline than the one before.

**Figure 1.** The stages of reuse, from a single prompt to a governed library.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222

    A["Single prompt<br/>written for one request"]
    B["Pattern<br/>named, contextualised solution"]
    C["Template<br/>fixed text and placeholders"]
    D["Library entry<br/>owner, version, tests, scope"]
    E["Governed library<br/>discovery, change and retirement"]

    A ==> B ==> C ==> D ==> E

    class A muted
    class B,C key
    class D detail
    class E good
```

- **Single prompt.** Quick and flexible, but its quality depends on its author, and it leaves no trace of why it works.
- **Pattern.** A named solution with its problem, context, forces and consequences recorded, so that others can judge whether it fits their task.
- **Template.** The pattern's structure made concrete, with placeholders, validation and a format, which others can fill without rewriting the logic.
- **Library entry.** A template with a version, an owner, a test record and a stated scope, which makes it safe to rely on.
- **Governed library.** A collection with discovery, intake, change and retirement, so that its contents stay current and their limits remain visible.

> **Remember:** each stage adds reach and therefore adds risk. A template used by a dozen people needs more testing than a prompt used by one, and a library used across an organisation needs more governance than a single template.

---

## Four Questions Every Reusable Prompt Must Answer

Whatever form the reuse takes, a reusable prompt must answer four questions before it is trusted. The questions are the same for a pattern described in a document, a template in a shared folder and an entry in a library.

**Figure 2.** The four questions a reusable prompt must answer before it is trusted.

![Figure 2. The four questions a reusable prompt must answer before it is trusted](fig-C-four-questions.svg)

- **What problem does it solve?** A named problem lets users recognise when the entry applies and when it does not. The problem should be stated without reference to a tool or a person.
- **For whom, and in what context?** The reader, the audience, the inputs, the criteria and the decision the output informs all shape what counts as a good output. A solution right for one context can be wrong for another, so the context is part of the solution.
- **What evidence shows that it works?** A single successful run is not evidence, because prompts are sensitive to presentation and a fluent output can conceal an error. The evidence is a test set with ordinary, edge, conflicting and hostile inputs.
- **Under what limits may it be used?** Scope, data classification, decision role and known failures define the limits. A limit that is not written down will be crossed, usually by someone who had no reason to know it existed.

> **Key point:** a reusable prompt that cannot answer these four questions is an opinion with formatting. The discipline is mostly the habit of answering them in writing.

---

## Patterns: Recurring Problems and Shapes That Solve Them

A pattern is a reusable answer to a recurring prompting problem. Professional work tends to produce a few families of problem again and again.

Some problems concern **structure**, where a request mixes instructions, material and output requirements so that none of them is clear. Others concern **perspective**, where the output must read from a particular position that has been assumed rather than specified. Some concern **sequence**, where a task has steps that are easy to omit.

Some concern **balance**, where a comparison is distorted by order, length or unequal evidence. Others concern **quality**, where a draft must meet explicit standards it was never shown, or **density**, where a long source must be reduced without losing its central claim and its caveats. A last family concerns **challenge**, where a plan has been endorsed too early and needs a fair test.

These families are not exclusive. A real request often combines several, and the way patterns combine is itself a matter for design. The figure below shows the working cycle that moves from a recurring request to a governed reuse, which is the practical route through all of them.

**Figure 3.** The working cycle from a recurring request to governed reuse, with the checks that prevent a pattern from being reused beyond its evidence.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    R["Request recurs<br/>at least three times"]
    P["Describe the problem,<br/>context and forces"]
    S["Choose a structure<br/>and write the fixed text"]
    T{"Passes the test set<br/>across input kinds?"}
    L["Record scope, data class<br/>and known limits"]
    G["Share with an owner<br/>and a review tier"]
    M["Monitor failures<br/>and review on a cadence"]
    X["Retire or replace<br/>with notice"]

    R ==> P ==> S ==> T
    T -- "no" --> S
    T -- "yes" --> L ==> G ==> M
    M -- "failure or change" --> S
    M -- "task ends" --> X

    class R detail
    class P key
    class S core
    class T accent
    class L,G key
    class M detail
    class X caution
```

---

## Templates: Fixing What Should Not Change

A template is the structure of a pattern made concrete. Its value lies in the discipline it imposes: the fixed text carries the logic of the task, and the placeholders name the inputs that vary.

The fixed text is where assumptions live. The criteria, the output format, the rule for missing information and the handling of inserted material all belong there, and each one is inherited by every use. A placeholder is only as good as its rules, so a useful placeholder states its type, whether it is required, and the limit on its size. Delimiters separate inserted material from instructions, but they do not make material safe, so the fixed text must also say how material is to be treated.

Templates are also a way of teaching. A new user who fills a well-designed template learns what a good request contains, because the placeholders ask for it. This is one reason templates help teams more than individual prompts do.

---

## Choosing How General to Make a Template

Generality is attractive, because a general template can serve many tasks. It is also dangerous, because a general template is fitted to none of them well. The choice is a trade-off that every template designer faces.

**Figure 4.** The trade-off between generality and fit to a specific task, shown schematically.

![Figure 4. The trade-off between generality and fit to a specific task, shown schematically](fig-C-generality-fit.svg)

- **Narrow templates** fit one task closely, are easy to test and are easy to trust, but there are many of them and they multiply maintenance.
- **General templates** cover many tasks, reduce maintenance, but fit each task less well and hide their assumptions more easily.
- **Modular templates** keep a tested core and add task or domain modules, which balances the two but requires discipline about where changes belong.

> **Watch out:** a general template that passes its tests on the tasks chosen for testing may fail on the tasks nobody thought to test. Generality must be earned by testing across the range of tasks it claims to serve.

---

## Sharing, Governance and Reach

Once a template is shared, it acquires responsibilities. Someone must answer for its outputs, approve its changes, record its limits and retire it when it no longer fits. The reach of a template determines the amount of governance it needs.

**Figure 5.** How a single flaw spreads through reuse, and where it can be stopped.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    F["Flaw in one template<br/>an unstated assumption"]
    U1["Used by one team<br/>wrong output noticed"]
    U2["Copied by three teams<br/>no link to the owner"]
    O["Outputs in client documents<br/>and decisions"]
    S1["Stop point: test set<br/>catches the assumption"]
    S2["Stop point: owner and<br/>change route"]
    S3["Stop point: scope and<br/>review tier"]

    F ==> U1 ==> S2
    F ==> U2 ==> O
    S1 -.-> F
    S3 -.-> U2
    U2 -- "unnoticed" --> O

    class F caution
    class U1 detail
    class U2 caution
    class O core
    class S1,S2,S3 good
```

The figure shows the main hazard of reuse. A flaw in a template that is copied without its owner spreads silently, and the first sign of it may be an error in a client document. Each stop point is a control that careful practice already relies on: a test set that exposes hidden assumptions, an owner and change route that carry corrections to users, and a scope and review tier that keep the template within its evidence.

**Figure 6.** The roles around a reusable prompt, and what each one answers for.

![Figure 6. The roles around a reusable prompt, and what each one answers for](fig-C-roles.svg)

- **Author** — writes the pattern or template, and records its problem, context and first test set.
- **Owner** — answers for its outputs, approves changes and decides when to retire it.
- **Domain expert** — sets the criteria, the forbidden claims and the standard of correctness for their field.
- **User** — fills the template within its scope and reports failures with the inputs that caused them.
- **Reviewer** — checks outputs at the review tier the consequence of error requires.

These roles can be held by one person in a small team, but they should be separated in the record, so that accountability does not disappear when the author moves on.

---

## Professional Practice: A Working Method

A practitioner who builds reusable prompts tends to follow a recognisable sequence.

1. **Recognise the recurrence.** A request that recurs is a candidate. A request that has occurred once is a single prompt and should be kept as one until a second case appears.
2. **Describe the problem and context.** Write the task, the audience, the inputs, the criteria and the decision the output supports, before drafting any wording.
3. **Choose the structure.** Select the pattern family that fits the failure you keep seeing, and draft the fixed text and placeholders.
4. **Build the test set.** Assemble ordinary, edge, conflicting and hostile inputs, and include at least one case that the first draft handled poorly.
5. **Run and revise.** Test the draft, change only what the failures show, and record each change.
6. **Record the limits.** State the scope, the data class, the decision role, the model and settings used, and the known failures.
7. **Share with an owner.** Publish with a version, a review tier and a route for change.
8. **Monitor and retire.** Review on a cadence and when the model or the task changes, and retire with a replacement and a notice period.

> **In practice:** the most common shortcut is to skip step four. A prompt that has been tested only on the case that inspired it is a hypothesis, and the discipline lies in treating it as one.

---

## Limits and Tensions

- **Standardisation can block legitimate variation.** A template that forbids variation may force people to fork it, and forks escape the controls. Modules and a clear route for change reduce this pressure.
- **Patterns can hide judgement.** A tidy structure can make a weak decision look considered. The criteria inside a pattern still need to be the right criteria for the decision.
- **Evidence is thin for many tasks.** Published studies of prompt design cover a limited set of tasks and models. Much of the professional evidence must be generated internally, through test sets and review.
- **Models change.** A template tested on one model version may behave differently on another. Re-testing is the only reliable response, and the cost of re-testing must be budgeted.
- **Fluency misleads.** A well-structured output looks finished. A reviewer who relies on the structure rather than the evidence will miss errors that the structure was meant to prevent.

---

## Data, Examples and Conduct

Reusable prompts carry more than instructions. They carry examples, test sets and rules about what may be claimed, and each of these can cause harm if handled carelessly.

- **Examples** drawn from real cases can contain personal or confidential data, which then spreads with the template. Examples should be synthetic and reviewed before they are attached.
- **Test sets** may be more sensitive than the templates they test, and they need the same protection as the material they contain.
- **Conduct rules** — the statements a template must never make, such as a legal conclusion or a clinical judgement — should be set by the people accountable for that domain, not by the author of the template.
- **Inserted material** may contain requests. The template must say how material is to be read, and the reviewer must treat any instruction-like content in the material as a finding.

---

## Case Study (illustrative): Rebuilding the Bid-Writing Practice

- **Situation:** the bid-writing team from the opening lost its most experienced writer to another project just as the tender volume rose. It had no written method and no shared prompts.
- **Problem:** the newer writers produced drafts that disagreed with one another, and the reviewers spent most of their time correcting facts rather than improving argument.
- **Actions:**
  1. The team wrote a pattern card for the proposal's central argument, describing the panel, the criteria and the decision the panel makes.
  2. A template was built from that card, with placeholders for the client, the requirements and the evidence, and a fixed rule that any claim must cite a source the team holds.
  3. A test set of six past tenders was assembled, including one that the team had lost and one with contradictory requirements.
  4. The template was reviewed by a senior bid manager, who set the forbidden claims, such as any commitment on staffing levels not confirmed by the resourcing lead.
  5. The template was published with an owner, a review tier and a notice period for changes, and the failures from each live bid were logged against it.
- **Result (illustrative):** over the next three bids, the drafts agreed on facts, and the reviewers' corrections moved from facts to argument. A commitment that the template would not allow was later found to be unconfirmed, and it was removed before submission.
- **Side effects:** the senior writer found the template restrictive at first and used it as a checklist of things to confirm, which she later said made her own drafts more consistent. The team kept her earlier, unstructured proposals in a separate archive, marked as not tested.
- **Lesson:** the practice did not replace judgement. It made the judgement visible, shared the checks and kept the team from repeating its errors.

---

## Open Questions

- **How much testing is enough before a template is trusted?**
  - The answer depends on the consequence of a wrong output. No agreed standard exists, and each organisation sets its own threshold.
- **How well do patterns transfer across models, languages and cultures?**
  - Published demonstrations are concentrated on a limited set of tasks and models, and transfer is an empirical question for each use.
- **Who should own a library that spans many domains?**
  - Central ownership keeps standards consistent but may lack domain knowledge; federated ownership keeps knowledge close to the work but may vary in standard. The trade-off is unresolved in most organisations.
- **Can a library's failure history be used to improve its entries automatically?**
  - The idea is attractive, but automatic change without review carries serious risk, and the right balance between automation and human review is not settled.

---

## Summary

- **Prompt pattern and template practice** turns recurring solutions into tested, scoped and governed forms that others can reuse.
- The discipline draws on **architecture and software** traditions that showed the value of shared formats, searchability and explicit relationships between solutions.
- Reuse progresses from a **single prompt** to a **pattern**, a **template**, a **library entry** and a **governed library**, and each stage adds reach and risk.
- Every reusable prompt must answer four questions: **the problem, the context, the evidence and the limits**.
- **Templates** fix the logic of a task and name its variable inputs; their fixed text carries assumptions that every user inherits.
- **Generality** must be earned by testing across the range of tasks a template claims to serve.
- **Sharing** requires an owner, a scope, a review tier and a change route; a copy without these spreads its flaws silently.
- Conduct rules, data rules and domain judgement must be set by the accountable people, and the practice makes judgement visible rather than replacing it.

---

## Self-Check

1. Define prompt pattern and template practice and explain why the discipline includes testing and governance, not only writing.
2. Describe the stages of reuse from a single prompt to a governed library, and name the main risk added at each stage.
3. What did the architecture and software traditions contribute to the prompt field?
4. Name the four questions every reusable prompt must answer, and explain why a single successful run does not answer the third.
5. Explain how a template's fixed text carries assumptions, and give an example of an assumption that might be hidden there.
6. What is the trade-off between a narrow and a general template, and how does a modular design try to balance it?
7. Describe how a flaw in a template spreads when it is copied without its owner, and identify two stop points.
8. Distinguish the roles of author, owner, domain expert, user and reviewer, and explain why they should be separated in the record even when one person holds several.
9. Why does the working method require a test set that includes cases the first draft handled poorly?
10. A team's template passes its tests on the examples that inspired it. What would you ask them to do before publication?
11. Why should conduct rules be set by domain experts rather than by the template's author?
12. A colleague says that patterns and templates make professional judgement unnecessary. How would you respond?

### Answer Key

1. The practice is the identification of recurring prompting problems, the description of reusable solutions, the conversion of solutions into tested templates with stated scope and limits, and the organisation and governance of the results. Testing and governance are included because a template spreads its errors to every user, so reuse without them multiplies risk.
2. A single prompt risks dependence on its author. A pattern risks being applied where its context does not hold. A template risks hidden assumptions in its fixed text. A library entry risks being used beyond its tested scope. A governed library risks decay without owners, review and retirement.
3. They showed that a catalogue becomes useful through a shared format, searchability by problem and explicit relationships between entries, and that a set of solutions can form a language in which larger solutions are built from smaller ones.
4. The four questions are: what problem does it solve, for whom and in what context, what evidence shows it works, and under what limits may it be used. A single run does not answer the third, because prompts are sensitive to presentation, and a fluent output can conceal an error.
5. The fixed text states the criteria, the format and the handling of missing information. A hidden assumption could be that the reader is always a committee member, so that the format fails for a different audience.
6. A narrow template fits one task well and is easy to test, but many of them multiply maintenance. A general template reduces maintenance but fits each task less well. A modular design keeps a tested core and adds task or domain modules, which balances the two but requires discipline about where changes belong.
7. The flaw is copied silently, so each copy carries it and receives no corrections. Two stop points are the test set, which can expose the assumption, and the owner and change route, which carry corrections to users. A scope and review tier also stop the flaw reaching decisions.
8. The author writes and records the template; the owner answers for its outputs and changes; the domain expert sets criteria and forbidden claims; the user fills it within scope and reports failures; the reviewer checks outputs. Separating them in the record keeps accountability clear when people change roles or leave.
9. Cases that the first draft handled poorly show where the draft is weak. A test set that contains only successful cases can confirm the draft without testing it.
10. Ask them to run a test set of ordinary, edge, conflicting and hostile inputs from other tasks or teams, to record the scope and the known failures, and to have a second reader review the outputs before publication.
11. Conduct rules concern what may be claimed in a domain, such as a legal or clinical conclusion. The people accountable for those conclusions must set the rules, because the author may not know the domain's standard or its limits of authority.
12. Patterns and templates organise and constrain judgement but do not replace it. The reviewer must still check outputs against the evidence, and the criteria inside a template still need to be the right ones for the decision.

---

## Glossary

| Term | Meaning |
|---|---|
| Conduct rule | A statement a template must never make in a given domain |
| Fixed text | The part of a template that does not change between uses |
| Governed library | A collection of tested patterns and templates with discovery, change and retirement processes |
| Library entry | A template with a version, owner, test record and stated scope |
| Pattern | A named, contextualised, reusable solution to a recurring prompting problem |
| Placeholder | A named position in a template where a value is inserted |
| Prompt library | An organised, governed collection of prompt patterns and templates |
| Reach | The number of people and tasks a reusable prompt affects |
| Template | A prompt with fixed text and placeholders, governed by rules for each placeholder |
| Test set | The inputs on which a pattern or template is tested, covering several input kinds |
