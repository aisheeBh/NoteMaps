# I. Domain-Specific Prompting Strategies

A paralegal asks a model for the limitation period in a contract dispute and receives a confident answer that cites a case which does not exist. A clinician asks for a discharge letter and finds that the draft has quietly dropped a change to a medicine. A finance analyst asks for a margin figure and receives a number that looks right but does not reconcile to the ledger. Each request was reasonable. Each failure happened because a professional task was treated as general writing.

> **Definition — Domain-specific prompting:** the design of prompts that state a field's terms, governing standards, intended use and standard of correctness, and that select and test strategies according to the checks the field's own experts can apply to the output.

**Why it matters**

- Professional outputs are judged by field rules, not by fluency. A summary that reads well can still break a statute, a dosing rule or an accounting convention.
- A generic prompt leaves the model to guess which meaning of a word is intended, which standard applies and who will rely on the result.
- The people who can check an output are domain experts. A prompt those experts cannot check has not been tested, however polished it looks.
- The same underlying tools are used in fields with very different consequences. What differs is the specification, the source material and the review built around the model.

---

## What Changes When a Prompt Enters a Profession

### The general method still applies

- Domain prompting uses the ordinary cycle of specifying a task, drafting a prompt, testing it on a fixed set of cases and revising one change at a time.
- What changes is the content of each step.
  - The specification names field terms and standards.
  - The test set is drawn from real cases the field would recognise.
  - The revision is judged by experts against field criteria, not by impression.
- A domain prompt is therefore not a separate technique. It is the general method applied with knowledge the model does not hold by itself.

### What a domain adds

- **Terminology.** Many professional words have a field meaning that differs from everyday use. "Material" in an accounts review, "consideration" in a contract and "significant" in a safety standard each carry a specific sense.
- **Governing standards.** A statute, a clinical guideline, an accounting framework or an internal policy sets what is acceptable. The prompt must say which one applies.
- **Implicit constraints.** Professionals work inside constraints they rarely state aloud: data may not leave a jurisdiction, a figure must reconcile to a ledger, a sentence must not promise an outcome the firm cannot deliver.
- **Audience and purpose.** The same content serves a regulator, a customer and a manager in different forms, and each form has different tolerances for error.
- **Stakes and checkability.** The cost of an error and the ease of catching it decide how much review the output needs.
- **What counts as correct.** Without an agreed answer key, rubric or source, no test can show whether a domain prompt works.

> **Key point:** a domain prompt is a specification in which field knowledge is written down. The model contributes fluency; the field contributes the standard against which fluency is judged.

**Table 1.** General prompting and domain-specific prompting compared.

| | General prompting | Domain-specific prompting |
|---|---|---|
| What the prompt states | Task, format and tone | Task, field terms, governing standards, intended use and correctness criteria |
| Source of truth | Often the reader's judgement | Named sources such as ledgers, guidelines, policies or case records |
| How output is checked | Spot-checking for quality | Checks by qualified people against a written rubric, with automated checks where they exist |
| Typical failure | Vague or generic prose | Plausible but wrong content: invented authority, misstated figures, dropped constraints |
| Who owns the prompt | The individual writer | A named expert and an accountable owner |

**Figure 1.** How field knowledge enters a domain prompt, and how the output is checked against it.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    T["Field terms<br/>meanings used in this profession"]
    S["Governing standards<br/>law, guideline or policy"]
    U["Use and audience<br/>who relies on the output"]
    K["Correctness criteria<br/>what counts as right"]
    P["Domain prompt<br/>specification plus sources"]
    M["Language model<br/>predicts the continuation"]
    O["Output"]
    C{"Do qualified reviewers<br/>accept it against the criteria?"}
    A["Accept and log<br/>prompt version and reviewer"]
    R["Revise the specification<br/>one change at a time"]

    T ==> P
    S ==> P
    U ==> P
    K ==> P
    P ==> M ==> O ==> C
    C -- "yes" --> A
    C -- "no" --> R
    R -. "back to the specification" .-> P

    class T,S,U,K key
    class P core
    class M,O detail
    class C accent
    class A good
    class R caution
```

### Why the specification must be domain-shaped

- A model reads one sequence of text. A field term left undefined is read in its most common everyday sense, and the output then looks plausible while using the wrong meaning.
- A standard left unnamed is replaced by whatever the model has seen most often, which may be a different jurisdiction, edition or company.
- A constraint left unstated is simply not applied. The model cannot honour a rule the professional never wrote down.

---

## Origins: Lessons That Shaped the Discipline

The discipline did not begin with prompts. It grew from failures in which a tool was trusted with work whose correctness depended on field knowledge that had not been specified. Several episodes, some of them decades old, show what the domain specification must prevent.

- **Units that were never stated.** In 1999 NASA's Mars Climate Orbiter was lost after ground software reported thruster data in pound-force seconds while navigation software expected newton-seconds. The investigation also cited weak verification and validation, not only the units themselves.
- **Tutoring as a benchmark.** In 1984 Benjamin Bloom published "The 2 Sigma Problem" in *Educational Researcher*, reporting that students tutored one-to-one with mastery learning performed about two standard deviations better than conventionally taught students. Many later attempts to build automated tutoring have been judged against that gap.
- **Hiring tools that learn the past.** In 2018 Reuters reported that an experimental recruiting tool at Amazon had penalised resumes containing the word "women's", because it had learned from a decade of historical applications, most of them from men.
- **Invented authority in court.** In *Mata v. Avianca* (2023) a United States federal judge sanctioned lawyers who had filed a brief containing six case citations generated by ChatGPT that did not exist; the hallucinated authorities were the core of the problem. In 2025 the High Court of England and Wales, in *Ayinde v London Borough of Haringey*, stressed that AI-generated content cannot be taken at face value in legal practice.
- **Invented references in science.** In 2023 William Walters and Esther Wilder reported in *Scientific Reports* that ChatGPT fabricated many of the bibliographic citations it generated.
- **Customer-facing answers bind the firm.** In *Moffatt v. Air Canada* (2024 BCCRT 149), the British Columbia Civil Resolution Tribunal held an airline responsible for wrong fare information given by its website chatbot.

### Study card — Walters and Wilder (2023)

- **Source:** "Fabrication and errors in the bibliographic citations generated by ChatGPT", *Scientific Reports*, 2023.
- **Design:** the authors examined bibliographic citations that a chatbot generated on a set of topics and checked them against the literature.
- **Finding:** a substantial share of the citations were fabricated, and the errors were hard to spot because the references looked authentic.
- **Significance:** a reference that looks right is not evidence that the source exists. Any domain prompt that asks for citations needs a check against the source itself.

### Study card — Bloom (1984)

- **Source:** "The 2 Sigma Problem: The Search for Methods of Group Instruction as Effective as One-to-One Tutoring", *Educational Researcher*, 1984.
- **Design:** Bloom summarised experimental comparisons of instruction methods, including one-to-one tutoring with mastery learning and conventional classroom teaching.
- **Finding:** one-to-one tutoring with mastery learning produced results about two standard deviations above conventional instruction. Mastery learning delivered to a whole class produced roughly one standard deviation of gain.
- **Caveat:** Bloom judged one-to-one tutoring too costly for most societies to provide at scale. The question he posed was how to achieve similar gains in group settings.
- **Significance:** domain-specific tutoring prompts aim at the feedback quality of a good tutor, and the gap Bloom described is the benchmark they must be tested against.

---

## Families of Domain Strategies

Domain prompting does not reduce to one technique. Strategies cluster by the kind of risk a field carries, and each cluster shapes what the prompt must contain.

### Grounded strategies

- Where the answer depends on a specific text, the prompt should carry that text and require the answer to rest on it.
- Legal work is the clearest case. A legal question is only as good as the authority it rests on, so the prompt must name the jurisdiction, the source set and the form of citation that a reviewing lawyer can check. Invented authority is the hazard the courts have repeatedly met.
- Medical and healthcare prompting shares the same logic, with the added constraint that identifiers must be removed before any material leaves a controlled setting, and that outputs must be fit for a qualified clinician to review.
- Research prompting applies the principle to the scientific record. The model may help organise what a researcher has read, but every factual claim must trace to a source a person has opened.

### Computation and verification strategies

- Where the answer is a number, the prompt should not ask the model to produce the number from memory. It should supply the source data, ask for the calculation to be shown, and have the figure recomputed or reconciled by a tool or a person.
- Financial analysis depends on this discipline. A ratio, a variance or a forecast is accepted only when it reconciles to the ledger and its inputs can be traced.
- Engineering and technical work pushes the principle further. Units, tolerances and interfaces must be stated, and generated code must be judged by tests written from the specification rather than by how it reads. The Mars Climate Orbiter failure is the standing reminder that a value which looks reasonable can be in the wrong unit.

### Register and audience strategies

- Some domains are judged by how the words land. The risk is less factual error than content that is misleading, off-brand, inappropriate for its reader or unlawful in its claims.
- Marketing and copywriting prompts must specify the audience, the single message, the permitted claims, the evidence behind each claim and the brand voice as a set of examples and prohibitions, because adjectives alone produce generic copy.
- Customer service and support prompts define what the assistant may say, what it must not promise and when it must hand over to a person. The *Moffatt* decision shows why these limits belong in the specification: the firm answers for what its assistant tells customers.
- Creative and narrative prompts are a special case. The risk is not wrongness but sameness, and the prompt must demand distinctiveness while the writer keeps control of intent and final choice.

### Assessment and feedback strategies

- Educational prompts must separate producing a correct answer from producing learning. A prompt that gives the answer to a learner removes the attempt that builds understanding.
- HR and people management prompts sit at the boundary between drafting and deciding. A model can help draft a policy note or a feedback message; a decision about a person needs job-related criteria written before the prompt, and it needs fairness testing.
- Both fields show that the design of the interaction decides what the learner or employee gains. The same model can help or harm depending on whether its prompt supplies answers or structured support.

### Strategies for building systems

- When a domain needs repeated use across many staff or customers, prompts stop being individual texts and become parts of a system.
- A domain expert prompt system combines a curated source layer, modular prompts for recurring tasks, retrieval of current material, tool use for calculation and an evaluation set maintained by experts.
- The system view matters because each component can fail independently. A correct prompt linked to an out-of-date source still produces a wrong answer.

**Figure 2.** The evidence ladder for a domain prompt, from a benchmark score to routine use with monitoring (schematic; not plotted from a single dataset).

![Figure 2. The evidence ladder for a domain prompt, from a benchmark score to routine use with monitoring (schematic; not plotted from a single dataset)](fig-I-evidence-ladder.svg)

**Figure 3.** Indicative placement of domain tasks by stakes and checkability (schematic; placements are judgements, not measurements).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
quadrantChart
    title Stakes and checkability of domain tasks
    x-axis Hard to check --> Easy to check
    y-axis Low stakes --> High stakes
    quadrant-1 Sampled checks against sources
    quadrant-2 Strongest machinery and qualified review
    quadrant-3 Light review and logging
    quadrant-4 Automate checks and spot-check
    Legal filing: [0.25, 0.92]
    Clinical summary: [0.3, 0.85]
    Lending decision: [0.2, 0.75]
    Staff appraisal: [0.35, 0.68]
    Customer refund reply: [0.6, 0.62]
    Engineering code: [0.7, 0.8]
    Financial variance pack: [0.72, 0.58]
    Marketing copy: [0.55, 0.3]
    Educational worksheet: [0.78, 0.35]
    Creative draft: [0.3, 0.12]
```

---

## How the Parts Interact

### Stakes and checkability set the machinery

- Stakes ask how much harm an error would do. Checkability asks how quickly and reliably a qualified person would notice it.
- A high-stakes, hard-to-check output, such as a legal filing or a clinical summary, needs the strongest machinery: sources supplied in the prompt, an explicit refusal to answer beyond them, and review by a qualified person before use.
- A low-stakes, easy-to-check output, such as a draft of a worksheet, needs far less. Adding machinery to it adds cost and new failure points without a matching benefit.
- Figure 3 shows the logic as a placement rather than a formula. Real tasks sit in different places depending on who uses them and what checks exist.

### Supplied material reduces some errors and creates others

- Supplying the source text reduces invented content, because the model can be asked to answer from what it has been given.
- It does not remove misreading. A model can still misread a clause, weigh a passage wrongly or ignore a passage placed in the middle of a long input.
- Each added source is also a point where stale or irrelevant material can mislead, so source sets need owners and dates.

### Computation and review trade speed for trust

- Recomputing figures and reconciling them to data takes time, but it removes a class of error that reading cannot catch.
- Expert review is slow and expensive. It is worth most where the reviewer can see a mistake that the model cannot see in itself.
- Automated checks, such as schema validation or a check that every figure appears in the source, are cheap and fast, but they test form far more than substance.

### Automation makes the specification more important

- When a person reads every output, an ambiguous prompt is tolerable, because the reader repairs it.
- When outputs flow into other systems, the specification is the only control. Its ambiguities become defects that nobody sees until a downstream step breaks.

---

## Evidence Across Domains

Evidence for domain-specific prompting is uneven. Most studies test one tool in one setting, and few compare prompt designs directly. The findings below are the ones professionals most often rely on, and each should be read with its limits.

### Study card — Kestin and colleagues (2025)

- **Source:** "AI tutoring outperforms in-class active learning", *Scientific Reports*, 2025.
- **Design:** a randomised crossover trial with 194 undergraduate physics students at Harvard, comparing in-class active learning with at-home sessions using a custom AI tutor designed to scaffold students rather than hand them answers.
- **Finding:** on a short-term test, students using the AI tutor learned more in less time than students in the in-class sessions.
- **Caveats:** the test measured short-term learning, the tutor was custom-designed for one course, and the authors did not assume that all AI tutoring would beat classroom teaching.

### Study card — Bastani and colleagues (2025)

- **Source:** "Generative AI without guardrails can harm learning: Evidence from high school mathematics", *PNAS*, 2025.
- **Design:** a field experiment in a Turkish high school with nearly a thousand students, comparing an unrestricted GPT-based assistant, a tutor prompt designed to avoid giving answers, and no AI.
- **Finding:** the unrestricted assistant raised scores on practice problems but lowered scores on a later exam taken without AI. The tutor prompt largely offset that harm, though it did not clearly improve learning beyond the control group.
- **Significance:** the same underlying technology produced opposite effects on learning depending on the prompt's design. The prompt is a design decision with consequences.

### Study card — Brynjolfsson, Li and Raymond (2025)

- **Source:** "Generative AI at Work", *Quarterly Journal of Economics*, 2025; the working paper appeared in 2023.
- **Design:** about five thousand customer-support agents at one firm were compared with and without access to an AI assistant.
- **Finding:** issues resolved per hour rose by roughly 14 to 15 per cent, depending on the version reported. The gain was concentrated among less experienced agents, and little changed for the most experienced.
- **Caveat:** the study concerns one firm and one assistant design. Its effect on quality beyond issues resolved per hour is a separate question.

### Study card — Doshi and Hauser (2024)

- **Source:** "Generative AI enhances individual creativity but reduces the collective diversity of novel content", *Science Advances*, 2024.
- **Design:** an online experiment in which participants wrote short stories, some with access to generative AI ideas and some without.
- **Finding:** stories written with AI ideas were rated more creative, better written and more enjoyable, with the largest benefit for less creative writers. The stories were also more similar to one another than human-only stories.
- **Significance:** a prompt that helps each individual can narrow the range produced across a group. Domain teams that standardise prompts should measure diversity as well as quality.

> **Watch out:** a single trial in one firm, one school or one course is not evidence that a domain strategy will work everywhere. Results depend on the tool, the task, the users and the measure. Treat each study as a pointer to what to test in your own setting.

---

## Landmark Debates

### Does a domain benchmark show that a prompt is ready?

- Benchmarks score a model on a fixed set of questions. They are useful for comparing models, but they measure a narrow thing.
- A high score on a public legal or medical question set does not show that the model will handle the documents, terms and exceptions of a particular firm or clinic.
- The debate is about where the evidence should come from. Many professionals argue that the decisive evidence is a test built from real local cases and judged by local experts, not a published score.

### Should a domain tool answer, or should it teach?

- The Bastani and Kestin studies, read together, sharpen a question that every domain faces. A tool that gives answers can raise immediate output while weakening the capability the user later needs.
- Advocates of answer-giving argue that most professional work requires output, not practice, and that time saved is the point.
- Advocates of structured support argue that professionals must keep the capability to judge output, because the judgement is what the review depends on.
- The evidence does not settle the question for every field. It suggests that the answer depends on whether the professional must still perform the task unaided later.

### Who is accountable for a domain answer?

- The courts in *Mata* and *Ayinde* placed the duty to check citations on the lawyers who filed them, not on the tool.
- *Moffatt* placed responsibility for a website chatbot's statements on the firm that deployed it.
- The EU AI Act sets transparency duties for AI systems. From 2 August 2026, Article 50 requires providers to ensure that people are told they are interacting with an AI system unless this is obvious from the context.
- The consistent principle is that the organisation and the professional who use an output own its consequences. The debate concerns how far the specification must anticipate those consequences.

### Does standardising prompts reduce creativity?

- The Doshi and Hauser study suggests that AI-assisted writing can raise individual quality while narrowing the range of results across a group.
- Some practitioners respond by keeping prompts loose for ideation and tightening them only at the point of final production.
- Others argue that standardisation is a necessary control, and that diversity can be restored by changing the brief rather than abandoning the specification.
- The question is open. What is known is that the effect must be measured, not assumed.

---

## Professional Practice

### Who owns the domain prompt

- Every domain prompt needs a named expert who defines the field terms, identifies the governing standards and approves the test set.
- The prompt also needs an accountable owner who decides when it is released, when it is changed and when it is withdrawn.
- Where these roles are missing, prompts drift. Each user adapts the text to their own case, and no one can say which version produced a given output.

### Building the specification

- Before drafting, the professional writes the task, the audience, the inputs, the source set, the field terms, the governing standards, the correctness criteria and the data class of the material.
- The data class decides whether the material may be sent to a given tool at all. Personal, confidential and restricted material each require a different route.
- Writing these items first is what makes the prompt testable. A prompt whose correctness criteria are not written cannot be shown to be wrong.

**Figure 4.** The strategy families around the domain specification, each with its main risk and its main control.

![Figure 4. The strategy families around the domain specification, each with its main risk and its main control](fig-I-strategy-families.svg)

### Testing with experts

- The test set should contain typical cases, edge cases and cases where the model is likely to fail, drawn from real work and anonymised where necessary.
- Experts judge outputs against the written criteria. Their disagreements are informative: they show where the specification is unclear.
- The test set is kept stable so that versions can be compared. New failures are added, not silently removed.

**Figure 5.** The sequence of a domain prompt's development, from specification to release (schematic of roles).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant E as Domain expert
    participant W as Prompt author
    participant M as Language model
    participant R as Reviewer
    E->>W: Supplies field terms, standards and criteria
    W->>M: Sends draft prompt on the fixed test set
    M-->>W: Returns outputs for each test case
    W->>R: Passes outputs with the criteria
    R-->>W: Records pass or fail with reasons
    alt Any failures
        W->>M: Revises one element and retests
    else All criteria met
        E->>W: Approves the version for release
    end
```

### Deciding how much review is enough

- The consequence of an error and the ease of catching it set the review. The decision path in Figure 6 applies the principle before any release.
- Outputs that affect a person's rights, health, money or safety receive review by a named qualified person, documented before use.
- Outputs that are drafts and that a professional will edit anyway receive lighter review, but the draft label must travel with them.

**Figure 6.** Deciding how much review a domain output needs, by consequence and checkability.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    Q1{"Does the output affect a person's<br/>rights, health, money or safety?"}
    Q2{"Can a qualified person check it<br/>against the source quickly?"}
    H["Named qualified reviewer<br/>checks against sources before use"]
    S["Sampled expert review<br/>plus automated checks"]
    D["Draft label travels with the text<br/>editor checks before release"]
    X["Do not release<br/>until the specification is fixed"]

    Q1 -- "yes" --> Q2
    Q1 -- "no" --> D
    Q2 -- "no" --> H
    Q2 -- "yes" --> S
    H ==> X
    S ==> X

    class Q1,Q2 key
    class H caution
    class S accent
    class D detail
    class X good
```

---

## Case Study (illustrative): One Specification Standard for Three Teams

- **Situation:** Brackenmoor Group (illustrative), a regional services company of about two thousand staff, had legal, HR and customer-support teams that each began using a language model in the same quarter.
- **Problem:**
  - Each team wrote its own prompts, so outputs varied with the author.
  - The legal team's summaries of contract terms sometimes cited clauses that did not exist in the source.
  - The HR team drafted screening criteria that mentioned university names, which the policy prohibited as a proxy.
  - The support team's assistant promised refunds the policy did not allow.
- **Diagnosis:**
  - No team had written the field terms, standards and correctness criteria for its tasks.
  - No prompt had been tested on cases where it was likely to fail.
  - Data rules were unclear, so staff did not know which material could be sent to which tool.
- **Actions:**
  1. Each team's expert wrote a specification with field terms, governing standards, the source set and the correctness criteria.
  2. Each team built a fixed test set from real anonymised cases, including the failures already seen, and scored every prompt version against it.
  3. The legal summaries were required to quote the clause text they relied on, and a person checked every quotation against the source.
  4. The HR criteria were reviewed by the people team against the job analysis, and the prompt was barred from receiving any field that could act as a proxy for a protected characteristic.
  5. The support assistant received an explicit list of permitted and forbidden commitments, and it handed over to a person for any refund request.
- **Result (illustrative):** the legal team's unsupported clause references were caught by the quotation check before release; the HR criteria were rewritten; the support assistant stopped offering refunds outside policy in the test set.
- **Side effects and caveats:** the review steps lengthened turnaround. The test sets had to be extended each time a new kind of case appeared, and the quotation check did not catch a clause that was quoted accurately but misread.
- **Lesson:** the specification, the test set and the review worked together. Better wording alone would not have closed the gaps, because each gap was a missing field term, standard or constraint.

---

## Worked Example (illustrative): Turning a Generic Request Into a Domain Specification

- **Situation:** an employee in a property-management company asks a model to "summarise this lease" before a tenancy dispute.
- **Generic request:** the output is a readable summary, but it does not separate the tenant's obligations from the landlord's, and it paraphrases a repair clause in terms the tenancy does not use.
- **Domain specification:**
  1. **Field terms:** the summary uses the lease's defined terms in capitals exactly as the lease defines them.
  2. **Governing standard:** the summary applies only the national tenancy law listed in the file, and it marks any point where the lease and the law may conflict.
  3. **Source:** the lease text is supplied in full, and every statement carries a clause number.
  4. **Audience and purpose:** the reader is a dispute officer who will compare the summary against the lease line by line.
  5. **Correctness criteria:** every clause number exists in the lease, every quoted phrase appears verbatim, and no obligation is attributed to a party the lease does not name.
  6. **Output:** a table of obligations by party with clause numbers, followed by a list of unclear points for a lawyer.
- **Checking:** the dispute officer checks a sample of statements against the lease and records any failure. Each failure becomes a new test case.
- **Conclusion:** the specification changes what the model is asked to do and what the reader can verify. The content of the request is the same; the standard is what has been written down.

> **Watch out:** the most common error is to add the words "you are an expert in tenancy law" and assume the answer is now expert. The role changes the register. The specification supplies the standard, the source and the criteria. Only the last three make the answer checkable.

> **Watch out:** a field term used in a model's answer may not be the field's term. Check that defined terms are copied exactly and that everyday words are not used in the field's sense when the field means something narrower.

---

## Open Questions

- **Will domain specifications transfer across model versions?**
  - Providers update models, and a prompt tuned on one version may behave differently on the next. Whether test sets can detect meaningful change reliably is still being worked out.
- **How much evidence does a domain need before a prompt is trusted?**
  - Published studies are few, and most test one tool in one setting. Professional bodies have not agreed what evidence should accompany a domain prompt.
- **Should domain tools teach or answer?**
  - The Bastani and Kestin results point in different directions for different designs. The boundary between useful support and replaced capability is not yet mapped for most professions.
- **How will standards and regulation keep pace?**
  - Disclosure duties and fairness rules for automated tools are changing. A specification written now may not meet the rules that apply in two years.
- **Can diversity and quality be protected together?**
  - The Doshi and Hauser study shows that individual gains can narrow collective variety. Whether briefs and tests can restore variety without losing quality is not settled.

---

## Summary

- **Domain-specific prompting** writes field knowledge into the prompt: terms, governing standards, implicit constraints, audience and purpose, stakes and checkability, and what counts as correct.
- The general method of specifying, testing and revising still applies. What changes is the content of each step, and the people who judge the output.
- Failures in professional settings often come from missing field knowledge: invented authority in court, unstated units, hiring tools that learn historical bias, and chatbots whose statements bind the firm.
- Strategies cluster by risk: **grounded** strategies for law, medicine and research; **computation and verification** for finance and engineering; **register and audience** for marketing, customer service and creative work; **assessment and feedback** for education and people management; and **system design** where prompts become shared infrastructure.
- Stakes and checkability decide how much machinery a task needs. Supplied sources reduce invented content but not misreading.
- Evidence is uneven. The Bastani and Kestin studies show that tutoring design changes outcomes; Brynjolfsson and colleagues found gains concentrated among less experienced workers; Doshi and Hauser found individual gains with collective narrowing.
- Accountability sits with the organisation and the professional who use an output. The courts, the *Moffatt* decision and EU transparency duties all point the same way.
- Professional practice needs a named expert, an accountable owner, a fixed test set built from real cases, documented versions and review proportionate to consequence.

---

## Self-Check

1. Define domain-specific prompting, and explain how it differs from the general method of specifying, testing and revising a prompt.
2. Name the kinds of domain context discussed in this subject, and say which one is hardest to notice when it is missing.
3. Why does a field term left undefined produce a plausible but wrong output?
4. What did the Mars Climate Orbiter failure show about stating units and verifying interfaces, and why does that matter for generated engineering content?
5. Describe the *Mata v. Avianca* episode and the principle the courts drew from it.
6. Explain why supplying source text reduces invented content but does not remove misreading.
7. Using Figure 3, place a clinical summary and a creative draft on stakes and checkability, and state the machinery each needs.
8. A team says its prompt "works" because it scored well on a public benchmark. What would you require before accepting that claim for a professional use?
9. Compare the Kestin and Bastani studies. What do they suggest about whether a domain tool should answer or teach?
10. The Doshi and Hauser study found individual gains with collective narrowing. How should a team that standardises prompts respond?
11. Explain why a persona or role instruction does not supply knowledge, and what the specification must contain instead.
12. A customer-support assistant told a customer a refund was available when policy forbade it. Who is responsible under the reasoning in *Moffatt v. Air Canada*, and what controls should have been in place?
13. Design a review regime for two outputs from one team: a draft internal memo and a summary sent to a client. Justify the difference.
14. Why is the data class of material decisive before any domain prompt is run?

### Answer Key

1. Domain-specific prompting writes field knowledge into the prompt, including terms, governing standards, intended use and correctness criteria, and tests strategies against the checks experts can apply. The general method still applies, but its steps are filled with field content and judged by field experts.
2. Terminology, governing standards, implicit constraints, audience and purpose, and stakes and checkability; correctness is also needed for testing. Implicit constraints are often missing, because professionals rarely state them aloud.
3. The model reads the term in its most common everyday sense. The output looks fluent and reasonable while using a different meaning from the one the field intends, so a reviewer may not notice without knowing the specification.
4. Units must be stated and interfaces verified. A value in the wrong unit can look reasonable. Generated engineering content needs explicit units, tolerances and tests from the specification, because plausible text can carry an unnoticed error.
5. A federal judge sanctioned lawyers who filed a brief containing six case citations generated by ChatGPT that did not exist. The principle is that the professional who files the material owns its accuracy and must check authorities against their sources.
6. Source text gives the answer something to rest on, which reduces invented content. The model can still misread, ignore or over-weight passages, so the output must still be checked against the source.
7. A clinical summary is high stakes and hard to check quickly. It needs supplied sources, constraints on what may be stated, de-identification and review by a qualified clinician. A creative draft is lower stakes and easier to judge by its effect, so it needs a clear brief, iteration and the writer's control of the final choice.
8. Ask for a test set built from real local cases, judged against written criteria by local experts, with results across repeated runs and across model versions. A public benchmark score does not show that the prompt suits the documents, terms and exceptions of the particular setting.
9. The studies show that the same technology can help or harm learning depending on the prompt's design. A tool that gives answers can raise immediate output while weakening later unaided capability. A scaffolded tutor can help. The choice depends on whether the professional must still perform the task unaided.
10. Measure diversity as well as quality, keep prompts looser for ideation where variety matters, tighten them only at the point of final production, and change the brief to restore variety rather than abandoning the specification.
11. A role changes tone, register and assumed audience. It does not add facts or standards the model lacks. The specification must instead state the terms, sources, standards, criteria and constraints.
12. The airline was held responsible for information on its website, including information from a chatbot. The organisation deploying an assistant answers for what it tells customers. Controls should have included an explicit list of permitted commitments, a check against the refund policy, and a handover to a person for refund decisions.
13. The internal draft is low stakes and is labelled as a draft, so light review by its author and a label may suffice. The client summary is externally relied upon, so it needs a named qualified reviewer who checks it against the source and records approval. The difference follows from consequence and from who relies on the output.
14. The data class decides whether the material may be sent to a particular tool at all, under confidentiality, personal data and contractual terms. Running a prompt on material that may not be sent creates a breach before any question of output quality arises.

---

## Glossary

| Term | Meaning |
|---|---|
| Accountable owner | The person responsible for releasing, changing and withdrawing a domain prompt and its outputs. |
| Checkability | How quickly and reliably a qualified person can detect an error in an output. |
| Correctness criteria | Written tests that define what a correct domain output must satisfy. |
| Data class | The sensitivity category of material, such as public, internal, personal or restricted, which governs where it may be sent. |
| De-identification | Removing or masking information that could identify a person before material is processed. |
| Domain-specific prompting | Designing prompts that state field terms, standards, intended use and correctness criteria, and test them with field experts. |
| Evidence ladder | A sequence of increasingly demanding tests, from benchmark scores to routine use with monitoring. |
| Field term | A word whose meaning in a profession differs from its everyday sense. |
| Governing standard | A law, guideline, framework or policy that sets what is acceptable in a domain. |
| Hallucination | Fluent, confident output that is not supported by the inputs or by reliable knowledge. |
| Implicit constraint | A rule professionals apply without stating, which the prompt must make explicit. |
| Invented authority | A citation, case or source that the model produces but that does not exist. |
| Quotation check | A review step in which every quoted passage is compared verbatim with its source. |
| Scaffolding | Support that is given in measured amounts and withdrawn as the learner gains capability. |
| Specification | The written statement of task, audience, inputs, sources, standards and criteria from which a prompt is built. |
| Stakes | The harm that an error in an output would cause to people, money, rights or safety. |
