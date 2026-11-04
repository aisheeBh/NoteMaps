# L. Prompt Engineering for Organizational Use

In June 2023 a federal judge in New York sanctioned lawyers who had filed a court brief containing case citations that a chatbot had invented. The citations were formatted correctly and read convincingly, and nobody had checked them against the court records. In February 2024 a British Columbia tribunal held an airline responsible for a discount policy that its website chatbot had described wrongly to a customer. Both failures were prompt-related, and in both the individual who produced the output was not the only party that carried the consequences.

Prompt work that is safe for one person at a desk becomes an organisational matter once other people depend on the output, once the prompt is shared, or once the output reaches a customer, a regulator or a court. Organisational prompt engineering is the discipline that governs that transition.

> **Definition — Prompt engineering for organisational use:** the design, ownership, testing, governance, measurement and improvement of prompts as shared, accountable assets, so that prompt-based work is repeatable across people and teams, traceable after the event and proportionate to the consequences of its errors.

**Why it matters**

- A prompt that one person understands is a personal tool. A prompt that a department relies on is a process component, and its failures reach people who never saw the prompt.
- Organisations are accountable for what their tools produce. In the two cases that follow, the court and the tribunal placed responsibility on the lawyers who filed the brief and on the airline that deployed the chatbot, not on the software.
- Individual gains do not add up automatically. Sector-level estimates are large, but the return to any one organisation depends on how prompts are built, checked, reused and retired.
- Records, owners and tests are what allow an organisation to answer questions later. Without them, a failure can be discovered only through its consequences.

---

## From Personal Craft to Shared Asset

A person who writes a good prompt usually knows why each sentence is there. The purpose, the definition of a good answer and the awkward cases live in that person's head. When the prompt moves to a team, that knowledge stays behind unless it is written down, and the prompt begins to drift as each new user edits it for their own case.

Organisational practice therefore treats a prompt as an artefact with an identity. It has a named owner, a stated purpose, a version, a set of tests and a record of where it is used. This is the shift that separates personal craft from an organisational asset.

- **Scaling the prompt** is the first step: how a prompt that works for its author is made to work for colleagues who did not write it. The variation between users, and the knowledge that must be transferred, are the main problems.
- **Shared libraries** give a prompt a place where others can find it, and where its owner can keep it current. Their operation raises questions of intake, cataloguing and retirement that a single folder does not answer.
- **Standards across departments** become necessary when several functions use similar prompts for different purposes. A common core can serve most needs, but local variants need a rule about how they differ.

> **Key point:** the unit of organisational control is the prompt in use, not the prompt on the author's screen. The same wording can be low-risk in one department and high-risk in another.

**Figure 1.** The organisational lifecycle of a shared prompt, from drafting to retirement.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    A["Author drafts a prompt<br/>for a stated need"]
    O["Named owner accepts<br/>responsibility"]
    T["Test on a fixed set<br/>including awkward cases"]
    G{"Criteria met and<br/>risk tier approved?"}
    R["Release as a<br/>versioned asset"]
    M["Monitor use and<br/>sample real outputs"]
    C{"Change needed<br/>or model changed?"}
    X["Retire, keeping<br/>the record"]

    A ==> O ==> T ==> G
    G -- "yes" --> R ==> M ==> C
    G -- "no" --> A
    C -- "change" --> T
    C -- "retire" --> X
    C -- "no change" --> M

    class A,O key
    class T,G key
    class R good
    class M core
    class C key
    class X accent
```

---

## What Grows With Scale

Scale changes the arithmetic of error. A single user who receives a wrong summary can check it, and the harm is limited to one decision. The same wrong summary, produced by a prompt used by a hundred colleagues across several departments, reaches many decisions before anyone notices a pattern.

Two studies are useful for thinking about how gains and losses are distributed as use spreads, though neither measures a particular organisation.

**Study card — Dell'Acqua and colleagues (2023), "Navigating the Jagged Technological Frontier" (Harvard Business School working paper)**

- **Design:** 758 consultants at a large consulting firm, with Boston Consulting Group, were randomly assigned to work without AI, with GPT-4, or with GPT-4 and an overview of prompt engineering. The tasks were drawn from consulting work.
- **Finding inside the frontier:** on tasks that the model handled well, consultants with AI completed 12.2% more tasks, 25.1% faster, with higher quality.
- **Finding outside the frontier:** on a task that the model handled poorly, consultants using AI were 19% less likely to produce correct solutions than those without it.
- **Significance:** the same tool helps and harms depending on the task, and the boundary is not obvious from outside. An organisation must find out, task by task, where its prompts are reliable.

**Study card — Brynjolfsson, Li and Raymond (2023; *Quarterly Journal of Economics*, 2025), "Generative AI at Work"**

- **Design:** a generative AI conversational assistant was introduced in a staggered way across 5,179 customer support agents, and issues resolved per hour were measured.
- **Finding:** productivity rose by about 14% on average. Novice and lower-skilled workers gained about 34%, while experienced workers gained little.
- **Significance:** the authors suggest that the tool spread practices of stronger workers to others. Scaling a prompt can transfer skill, but the gains may fall unevenly across the workforce.

> **Watch out:** a prompt that performs well on the people who designed it may not perform equally for everyone who inherits it. Scaling without testing across users and tasks transfers the author's assumptions, not their skill.

**Worked example (illustrative): one prompt, three departments**

- **Prompt:** "Summarise this claim file and list any policy exclusions that may apply."
- **Department A (routine motor claims):** the prompt is reviewed by a claims handler, who checks every exclusion against the policy document. Errors are caught in the normal workflow.
- **Department B (bereavement claims):** the same prompt is used without the handler's review, because the team assumes the summary is only background. An exclusion is omitted from one file.
- **Department C (complaints):** the summary is sent to the customer as the basis for a letter, without any review.
- **Conclusion:** the wording is identical. The organisation's controls differ, and the risk follows the consequence of an error in each department, not the wording.

> **Key point:** a prompt's risk is a property of its use. An organisation must record where each prompt is used, and at what consequence, before it can decide how much checking is enough.

---

## Control, Accountability and Evidence

Organisations are accountable for what their tools produce. The two cases that opened this subject show the principle in different settings.

- **Mata v. Avianca (2023):** on 22 June 2023 a federal judge in the Southern District of New York sanctioned the lawyers who had filed a brief citing cases generated by ChatGPT that did not exist. The judge found subjective bad faith under the rule governing court filings. The lesson is that a convincing citation is not evidence that the case exists, and that a professional who files output is responsible for checking it.
- **Moffatt v. Air Canada (2024):** the British Columbia Civil Resolution Tribunal found that the airline was liable for wrong information given by its website chatbot. The airline's argument that the chatbot was a separate entity was rejected. This is a tribunal decision rather than a court ruling, but it signals that an organisation cannot easily disown the outputs of a tool it deploys.

**Study card — Magesh and colleagues (2024), "Hallucination-Free? Assessing the Reliability of Leading AI Legal Research Tools"**

- **Design:** leading legal research products that used AI were tested with legal research questions, and their answers were assessed for hallucination.
- **Finding:** the two leading products tested hallucinated between 17% and 33% of the time. The authors concluded that vendors' "hallucination-free" marketing was overstated.
- **Significance:** a vendor's claim about a tool is an untested hypothesis for the organisation. Tools must be evaluated in the organisation's own domain before their outputs are trusted.

> **Watch out:** a policy document that says "outputs must be checked" is not a control. A control names the person who checks, the evidence they use, the record they keep and the consequence if they do not.

Several frameworks now give organisations structure for these responsibilities.

- **NIST AI 600-1** (July 2024) is a voluntary profile for generative AI, a companion to the AI Risk Management Framework. Its four functions, Govern, Map, Measure and Manage, give a useful vocabulary for deciding who is responsible for what.
- **ISO/IEC 42001:2023** (published December 2023) is a certifiable management-system standard for organisations that provide or use AI. It requires an organisation to establish, run and improve an AI management system rather than to certify a single prompt.
- **The EU AI Act** requires deployers of high-risk AI systems to keep the logs they control for a period appropriate to the intended purpose and of at least six months (Article 26(6)). Where prompts feed such systems, their logs become a legal matter as well as an operational one.
- **The GDPR** makes the controller responsible for, and able to demonstrate, compliance with its principles (Article 5(2)), and requires records of processing activities that must be made available to the supervisory authority on request (Article 30).

Two concerns sit beside accountability. Prompt security and misuse prevention covers confidential or personal data leaving the organisation through prompts, and deliberate attempts to make a tool break its rules. Audit trails record the prompt version, model, inputs and review behind each output, so that an organisation can reconstruct a decision after the event.

**Figure 2.** How value and risk change as a prompt reaches more people, with and without managed controls.

![Figure 2. How value and risk change as a prompt reaches more people, with and without managed controls](fig-L-growth-control.svg)

**Figure 3.** The roles that carry responsibility for an organisational prompt, and how their evidence flows.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222

    subgraph BUILD["Building and using"]
        AU["Prompt author<br/>drafts and tests"]
        OW["Prompt owner<br/>keeps it current"]
        RV["Reviewer<br/>checks outputs before use"]
    end
    subgraph DECIDE["Deciding and controlling"]
        RO["Risk owner<br/>sets the risk tier"]
        GF["Governance function<br/>sets rules and samples records"]
    end
    CE["Centre or community<br/>supports, trains and shares"]

    AU ==> OW ==> RO
    RV -- "evidence of checks" --> RO
    RO ==> GF
    GF -. "audit findings" .-> OW
    CE -. "support and training" .-> AU

    class AU,OW,RV key
    class RO,GF core
    class CE detail
```

---

## Scale, Standards and the Shared Library

Organisational prompt work benefits from shared material, and it is exposed to the problems that shared material creates. The same prompt can be copied, edited and redeployed without anyone noticing that its tests no longer match its purpose.

- **Shared prompts** must be discoverable, owned and kept current. A library without stewards becomes a graveyard of stale wording, which users may still trust.
- **Team-level reuse** brings its own problems: a prompt that works for one group may silently fail for another. Moving prompts between people is a skill of its own, and it depends on whether the author's assumptions are written down.
- **Standardisation across departments** can reduce duplication and make results comparable. It can also flatten real differences in risk, data and purpose, so departments need a mechanism for agreed variation rather than informal drift.

The question is not whether to share, but how to share without losing the reasons a prompt was built the way it was. Shared material should carry its purpose, its test cases and its known limits with it.

> **Watch out:** a common prompt is not automatically a good one. Standardisation spreads the quality of the standard, including any defect that was never tested.

---

## People, Skills and Structure

Organisational prompt work depends on people, and on the structures that connect them. Three concerns recur.

- **Training** determines whether staff can use prompts well in their own work. Training that teaches technique without transfer to the job is common, and the research on training transfer suggests that design, the trainee and the work environment all matter. The manager's reinforcement is often the difference between a skill that lasts and one that fades.
- **Careers** matter because prompt work is spread across several roles, and the people who do it need a path. Titles can outrun the competencies they describe, so organisations need clear role definitions and honest criteria for progression.
- **Centres of excellence** give prompt expertise a home. Their value depends on whether they serve business units or become a bottleneck. Wenger, McDermott and Snyder (2002) argued that communities of practice form naturally but can be cultivated deliberately, which is a useful way to think about the people who share prompt knowledge across a centre.

**Figure 4.** Five stages of organisational reach for one prompt, from personal use to an enterprise programme, with the typical owner and checks at each stage.

![Figure 4. Five stages of organisational reach for one prompt, from personal use to an enterprise programme, with the typical owner and checks at each stage](fig-L-spectrum.svg)

**Case study (illustrative): Penrith Housing Association**

- **Situation:** Penrith Housing Association (illustrative) is a social landlord with about 400 staff. Over eighteen months, twenty teams separately built prompts to draft tenant letters, summarise repair requests and triage complaints.
- **Problem:**
  - Prompts were stored in personal documents and copied between teams with local edits.
  - A letter prompt used for planned maintenance was reused for rent arrears, with a tone that the arrears team had not approved.
  - No one could say which prompts were in use, who owned them or what data they had been tested on.
- **Diagnosis and actions:**
  1. Established a register of prompts with an owner, a purpose and the consequence of an error for each.
  2. Created a small common core for tenant communications, with named local variants and a reason recorded for each variant.
  3. Required a test set for every prompt used in a complaint or arrears process, and a reviewer who could see the source record.
  4. Trained managers to ask for a recent prompt and its check at one-to-one meetings.
- **Result (illustrative figures):** in the first six months, the register listed 61 prompts, of which 19 were duplicates or retired. Complaint responses that used the common core needed fewer rewrites in a sample of 50 letters.
- **Side effects and caveats:** the register took time to maintain, and some teams felt that the core limited their responsiveness.
- **Lesson:** the value lay in knowing what existed, who answered for it and what it was for, more than in any single improvement to wording.

> **Example (illustrative):** a prompt for tenant letters was judged safe for planned maintenance and not safe for arrears, because the consequence of a wrong tone was far higher for a family facing eviction. The same wording needed different controls.

---

## Value, Process and Strategy

Organisations adopt prompt-based work to create value, and they must decide how to measure it, where prompts sit in business processes and how the work fits an enterprise portfolio.

- **Process integration** places a prompt inside a business step. The prompt needs defined inputs and outputs, a point where a person reviews the result, and a fallback when the model fails. A prompt that is not part of a process can be ignored; one that is embedded can cause harm if it is wrong.
- **Measurement** asks whether prompt-based work returns more than it costs. The return includes time saved, but also review, rework, governance and re-testing after a model changes. Gains can be real for one task and absent for another.
- **Strategy** decides which uses to pursue at enterprise scale, how much risk to accept and how to avoid dependence on a single provider. Strategic choices are shaped by where the frontier of reliable performance lies, which the Dell'Acqua study showed is uneven.

McKinsey's June 2023 report estimated that generative AI could add roughly 2.6 to 4.4 trillion US dollars a year across 63 use cases. That figure describes potential across the economy. It does not say what any organisation will earn from its prompts, and it should be read as context rather than a forecast for one firm.

**Figure 5.** The questions to answer before a prompt moves from personal use into shared organisational use.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    Q1{"Does a named owner<br/>accept responsibility?"}
    Q2{"Has it been tested on<br/>cases where it fails?"}
    Q3{"Is the data class allowed<br/>for the tool in use?"}
    Q4{"Can the consequence of<br/>an error be checked in time?"}
    OK["Release to shared use<br/>with a logged version"]
    HOLD["Hold and close the gap<br/>before release"]
    NARROW["Narrow the use or add<br/>a stronger review step"]

    Q1 -- "yes" --> Q2
    Q1 -- "no" --> HOLD
    Q2 -- "yes" --> Q3
    Q2 -- "no" --> HOLD
    Q3 -- "yes" --> Q4
    Q3 -- "no" --> HOLD
    Q4 -- "yes" --> OK
    Q4 -- "no" --> NARROW
    NARROW -. "retest after change" .-> Q2

    class Q1,Q2,Q3,Q4 key
    class OK good
    class HOLD caution
    class NARROW accent
```

> **Remember:** a prompt is ready for shared use when it has an owner, has been tested where it fails, is allowed to see the data it receives, and has a review that is fast enough to catch its errors.

---

## Watch Out for the Organisational Traps

- **Scale is not a substitute for quality.** A prompt copied to a hundred users is a hundred copies of its defects.
- **Policy is not a control.** A rule that outputs must be checked means little without a named checker, evidence and a record.
- **Averages hide distribution.** Gains from a tool may concentrate among less experienced staff, and losses may fall on the most demanding cases.
- **Model changes are silent.** A prompt that passed its tests last year may behave differently after a change the organisation did not make. Re-testing is the only reliable detection.
- **Ownership fades.** A prompt whose author has moved on, and whose owner was never named, will be used without anyone answering for it.

---

## Open Questions

- **How should organisations balance central control with local speed?**
  - Central review protects consistency and risk management, but it can slow departments whose needs differ. The right balance is not established across sectors.
- **How can prompt-based controls keep their value as models change?**
  - Tests that pass on one version may not predict behaviour on the next. Whether organisations can detect meaningful change early enough is still being studied.
- **How should gains be shared when they fall unevenly across staff?**
  - The evidence suggests that the least experienced people may gain most from assistance, but the long-term effect on skill and career progression is unclear.
- **Who is accountable when an approved prompt produces a wrong output?**
  - Tribunal and court decisions point towards the deploying organisation, but the allocation between the organisation, the tool provider and the individual reviewer is still developing.
- **How much evidence is enough before a prompt is shared?**
  - Testing takes time, and the appropriate depth depends on consequences that are hard to predict in advance.

---

## Summary

- **Organisational prompt engineering** treats prompts as shared, owned and tested assets whose controls grow with their reach and consequences.
- Scaling a prompt from one person to a team transfers the author's assumptions as well as their skill; testing must be done across users and tasks.
- The **Dell'Acqua** study showed that AI helped on tasks inside a reliable range and harmed correctness outside it, so organisations must find their own boundaries task by task.
- **Brynjolfsson, Li and Raymond** found large gains for less experienced staff, which suggests that shared practice can spread skill unevenly.
- **Accountability** rests with the organisation that deploys a tool: *Mata v. Avianca* (2023) and *Moffatt v. Air Canada* (2024) show the consequences of unchecked output.
- Vendor claims are hypotheses. The **Magesh** study found error rates of 17% to 33% for leading legal research tools.
- Frameworks such as **NIST AI 600-1** (Govern, Map, Measure and Manage), **ISO/IEC 42001** and the **GDPR** give structure to responsibility, records and evidence.
- Shared libraries, standards across departments, training, careers and centres of excellence each carry their own failure modes, and each needs an owner.
- Process integration, measurement and strategy decide whether prompt work returns value; sector estimates such as McKinsey's are context, not organisational forecasts.
- The test for readiness is simple: a named owner, tests where the prompt fails, permitted data and a review that can catch errors in time.

---

## Self-Check

1. Define prompt engineering for organisational use and explain why the unit of control is the prompt in use rather than the prompt as written.
2. Explain why a prompt that is safe for one user may be unsafe when it is shared with a department.
3. What did the Dell'Acqua study find inside and outside the frontier of reliable performance, and what does that imply for an organisation's testing?
4. The Brynjolfsson study reported larger gains for less experienced staff. What organisational risk does this pattern create, even when the average gain is positive?
5. Describe the two accountability cases in this subject and state the principle each one illustrates.
6. What does the Magesh study suggest about vendor claims, and how should an organisation respond to them?
7. Distinguish the four functions of NIST AI 600-1 and give one example of an organisational decision that falls under each.
8. Why is a policy requiring checks not, on its own, a control? Describe the elements that turn it into one.
9. A department proposes to reuse a shared prompt from another department without changes. Identify three questions the owner should answer before approving the reuse.
10. A prompt has been tested and approved, but the underlying model has since changed. What should the organisation do, and why?
11. Explain the difference between a sector-level value estimate and an organisational return on prompt-based work.
12. Using the four readiness questions, decide whether a prompt that summarises customer complaints should move into shared use, and state the evidence you would need.
13. What are the main reasons a shared prompt library can decay, and how does ownership help?
14. Explain why a centre of excellence can become a bottleneck, and name one design choice that reduces the risk.

### Answer Key

1. Organisational prompt engineering is the design, ownership, testing, governance and improvement of prompts as shared, accountable assets. The unit of control is the prompt in use, because the same wording can carry different consequences in different departments, and the risk follows the use.
2. The original author usually holds the purpose, the definition of a good answer and the awkward cases. A department inherits the wording but not the context, so it may use the prompt for cases the author never tested.
3. Inside the frontier, consultants with AI completed 12.2% more tasks, 25.1% faster, with higher quality. Outside it, consultants using AI were 19% less likely to produce correct solutions. The organisation must therefore test prompts on the tasks it actually performs, including tasks that are close to the edge of what the tool handles well.
4. A gain concentrated among novices can leave experienced staff without the support they need, and it can hide dependence on the tool. If novices rely on outputs they cannot check, their independent skill may not develop, which matters when the tool is unavailable or wrong.
5. In *Mata v. Avianca* (2023), a court sanctioned lawyers who filed citations generated by ChatGPT that did not exist; the principle is that the professional who files output is responsible for checking it. In *Moffatt v. Air Canada* (2024), a tribunal held the airline liable for its chatbot's wrong advice; the principle is that an organisation cannot easily disown the outputs of a tool it deploys.
6. The study found that leading legal research tools hallucinated between 17% and 33% of the time, and that vendors' hallucination-free claims were overstated. The organisation should treat such claims as hypotheses and test the tool in its own domain before relying on it.
7. Govern sets policies, roles and accountability; Map identifies the contexts and risks of each use; Measure assesses risks and performance with evidence; Manage prioritises and acts on risks. Examples: naming a risk owner (Govern); listing the departments and data each prompt touches (Map); sampling outputs for error (Measure); suspending a prompt that fails its tests (Manage).
8. A policy states an expectation but does not show that anyone meets it. A control names the person responsible for checking, the evidence they use, the record they keep and the action taken when a check fails.
9. Whether the second department's data class and consequences of error match those of the original; whether the tests cover the new cases; and who will own the reused prompt and its changes. A good answer also notes whether local variation should be recorded.
10. The organisation should re-run the test set on the new model before continuing use, and record the result. Model changes can alter behaviour without any change to the prompt, so a previous approval does not carry over automatically.
11. A sector-level estimate describes potential value across an economy or many use cases. An organisational return is the net benefit to one organisation after its costs, including review, rework, governance and maintenance. The two can differ greatly.
12. The answer depends on the consequence of error and on whether a reviewer can check the summary against the complaint record in time. Evidence needed: a test set of past complaints including difficult ones, scores against agreed criteria, a named owner, confirmation of data permissions, and a review step that is practical at volume. If review is impractical, the use should be narrowed.
13. Libraries decay when entries have no owner, are duplicated, are not retested after model changes, or remain listed after they are no longer used. Named ownership gives someone the responsibility to keep an entry current, retire it or explain why it remains.
14. A centre becomes a bottleneck when every prompt must pass through a small group that cannot keep pace with demand. A design choice that reduces the risk is to set risk tiers so that low-consequence work is handled by the business with guidance, and only high-consequence work needs central review.

---

## Glossary

| Term | Meaning |
|---|---|
| Accountability | The obligation to answer for an output and to show how it was produced and checked. |
| Audit trail | A record that allows an output to be traced to its prompt version, inputs, model and review. |
| Centre of excellence | An organisational unit that supports prompt practice through guidance, standards, training and shared expertise. |
| Frontier of reliability | The set of tasks on which a tool performs reliably, which is uneven and must be found by testing. |
| Governance | The rules, roles and decision rights that determine how prompts are approved, changed and retired. |
| Hallucination | Fluent, confident output that is not supported by the inputs or by reliable knowledge. |
| Organisational asset | A prompt treated as a named, owned, versioned and tested resource used across a group or enterprise. |
| Owner | The named person accountable for a prompt's purpose, tests, versions and currency. |
| Shared library | A managed collection of prompts that others can find, reuse and improve. |
| Standard core | The part of a shared prompt that must not vary, with local variants recorded and justified. |
| Test set | A fixed collection of inputs, including awkward cases, used to compare prompt versions against criteria. |
