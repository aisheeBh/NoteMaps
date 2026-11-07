# B. Selecting the Right AI Tools

A team sees a demonstration of an assistant that drafts client letters in seconds. By the following week, three people are pasting client files into a free account, and a feature has quietly switched on inside software the firm already pays for. Nobody has decided anything, yet the organisation has already chosen a tool, a data route and a cost. Selecting an AI tool for professional work means making that choice on purpose, before it is made by default.

> **Definition — AI tool selection:** deciding whether, which and how a tool that uses an AI model should serve a defined body of work. It matches what the tool can reliably do to the steps of that work, tests it on those steps, and approves its use against the data, cost, people and vendor conditions that apply.

**Why it matters**

- **A tool choice binds other things.** It fixes where data flows, which contract terms apply, who can reach what, how costs change with use, and which habits will be hard to undo.
- **Demonstrations are selected.** A showcase presents examples chosen by the provider. It shows what is possible, not how often the tool succeeds on the work a team actually does.
- **Unmanaged use is the default route.** Features arrive inside software already licensed, and staff open accounts without involving purchasing. Use of this kind, outside the approval of the organisation responsible for the data, is called shadow AI. The governed route must therefore be practical as well as correct.
- **The market moves faster than a single decision.** Products, underlying models and terms change within months, so the process must be repeatable as well as sound.

Figure 1 shows the chain of decisions a sound selection follows. Any stage can stop the process, and each depends on the one before being done honestly.

**Figure 1.** The sequence from defining the job to a governed, reviewed decision, with gates that can exclude an option before scoring begins.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222
    J["Define the job and its data"]:::core ==> D1{"Highest data class and risk tier"}:::key
    D1 --> M["Match capability to each workflow step"]:::key
    M --> G1{"Gates passed?"}:::accent
    G1 -- "no" --> X["Exclude the option"]:::caution
    G1 -- "yes" --> T["Trial on a fixed task bank"]:::detail
    T --> S["Score evidence with anchored scales"]:::detail
    S --> W["Weigh options and test sensitivity"]:::detail
    W --> DEC{"Stop, adapt, pilot or reject"}:::accent
    DEC ==> A["Approve, contract and govern"]:::good
    A -.-> R["Review, measure and plan exit"]:::muted
```

## What a selection decides

A selection decides four things together: which tool is used, for which steps of which work, by which people, and under which terms. Changing any one changes the answer. A tool that suits internal summaries may be unacceptable for correspondence containing personal data.

The common error is to treat the tool as the unit of decision. A tool is a bundle of models, interfaces, data rules, pricing and support. The unit that matters is the job, described by its inputs, outputs, volumes, error tolerance and reviewers. The useful question is which tool, if any, fits that job.

- **No tool is best in general.** "Which assistant is best?" has no answer until the work and the conditions are specified.
- **Criteria come from the job.** Criteria copied from a vendor's comparison chart measure what the vendor chose to emphasise.
- **Doing nothing is a decision.** Without a deliberate process, the tools staff already use become the selection, usually without the evidence, data terms or cost limits that should have applied.

## The tool landscape in categories

Products change faster than the kinds of tool they belong to, so the field is best organised by category. Five categories cover most professional use.

- **General-purpose assistant.** An application for open-ended conversation with a foundation model. Its reliability varies widely with the task.
- **Embedded assistant.** An AI feature inside software already used for the work. Its data route is usually the existing one, which is an advantage and also a quiet expansion of scope.
- **Workflow automation.** A service that connects applications and triggers steps, sometimes calling a model as one step. Its risk lies in what the steps are allowed to do.
- **Agentic tool.** A system that plans steps, calls other tools and acts over several turns toward a goal. The test is whether it can act on other systems without a person approving each step.
- **Vertical tool.** An AI tool designed for one profession or industry. It may reduce set-up effort and concentrate risk in one supplier's assumptions.

Figure 2 places a candidate by asking the questions in order. The agentic question comes first because a tool's reach matters more than its location.

**Figure 2.** Placement questions for the five categories of AI workflow tool, asked in order.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    Q1{"Does it act on other systems without a person at each step?"}:::accent
    Q1 -- "yes" --> AG["Agentic tool"]:::caution
    Q1 -- "no" --> Q2{"Built for one profession or industry?"}:::accent
    Q2 -- "yes" --> VT["Vertical tool"]:::key
    Q2 -- "no" --> Q3{"Lives inside software already in use?"}:::accent
    Q3 -- "yes" --> EA["Embedded assistant"]:::key
    Q3 -- "no" --> Q4{"Connects applications and triggers steps?"}:::accent
    Q4 -- "yes" --> WA["Workflow automation"]:::key
    Q4 -- "no" --> GA["General-purpose assistant"]:::core
```

Two cautions apply. A product may fit more than one category, and the relevant one is how it will be used in this workflow. And marketing often relabels existing software as agentic. Gartner, in a June 2025 release, estimated that only a small minority of the thousands of vendors claiming agentic products offered genuinely agentic technology, a practice it called agent washing.
## Matching capability to the work

Capability fit is the match between what a tool can reliably do and what a workflow step requires. It is judged by the step, not the feature list. Each step is matched to a capability type: generation, transformation, classification, answering from supplied sources, calculation, code, reading images or taking actions. Each type fails differently. A transformation that adds an unsupported claim has failed even if it reads well.

- **Grounding supports checking; it does not remove error.** An answer tied to sources can be traced, but the citation may support only part of the claim.
- **The MATCH questions connect steps to requirements.** They ask about volume, access to information, error tolerance, the connections a step needs and the human review that follows.

### The jagged frontier

AI capability is uneven across tasks that look alike. Dell'Acqua and colleagues, in a 2023 working paper that used the phrase jagged technological frontier, studied management consultants at Boston Consulting Group who worked with or without a GPT-4 model, on tasks inside the model's range and one designed to lie outside it.

> **Study card — Dell'Acqua and colleagues (2023)**
>
> - **Design:** a pre-registered field experiment with 758 consultants, randomly assigned to use the model or not, on realistic consulting tasks.
> - **Results:** inside the frontier, consultants with access completed more tasks, worked faster and produced output rated higher. On the task outside the frontier, those using the model were less likely to be correct.
> - **Conclusion:** a tool can strengthen work on one task and degrade it on a neighbouring one, and users cannot easily see the boundary.
>
> **Watch out:** published summaries differ on exact magnitudes, and the study covers one set of tasks and one population. Only the qualitative pattern is relied on here.

Figure 3 is a schematic of the pattern. The line is illustrative, not data, but it shows why a demonstration on easy examples says little about the hard cases a team will meet.

**Figure 3.** Schematic of the jagged frontier: output reliability across neighbouring tasks, with a human-only baseline.

![Figure 3. Schematic of the jagged frontier: output reliability across neighbouring tasks, with a human-only baseline](fig-B-jagged-frontier.svg)

A selection must therefore test the tool on tasks near the boundary, where a confident wrong answer is most likely and reviewers are most likely to be fooled.

## Ease of use and adoption

Adoption is the continued and purposeful use of a tool by its intended users. It is a process with stages. Activation is first real use, return is use in a later period, and depth is use that changes what people do. Each stage needs its own measure, because a tool can be tried widely and used rarely.

Ease of use is the effort needed to reach an acceptable result. The effort includes checking. A tool that drafts in seconds but needs twenty minutes of verification before anyone trusts it may be harder to use than a slower tool that is easier to check.

Acceptance models name the beliefs that drive adoption. The common family proposes that perceived usefulness and perceived ease of use shape intention to use a system. Later unified models combine several earlier theories into a few core determinants, such as expected performance, expected effort, social influence and supporting conditions.

> **Definition — Perceived usefulness:** the belief that using a system will improve one's job performance. It is the main predictor of intention to use in the acceptance model.

These models are useful for choosing what a pilot measures. They describe beliefs, not outcomes, and stated intention is a weak guide to behaviour. Two studies of AI coding assistants show how far belief and measurement can diverge.

> **Study card — Peng and colleagues (2023)**
>
> - **Design:** a randomised controlled experiment in which software developers were given an AI pair-programming tool or none, while implementing an HTTP server in JavaScript.
> - **Results:** the group with access completed the task 55.8 per cent faster, as stated in the paper's abstract, with a wide confidence interval.
> - **Conclusion:** a large speed-up on one well-defined task. It does not establish the effect on other tasks or experience levels.

> **Study card — METR randomised trial (published July 2025; secondary summaries)**
>
> - **Design:** 16 experienced developers, working in large open-source repositories they knew well, completed 246 tasks with AI tools allowed or not, assigned at random.
> - **Results:** tasks took about 19 per cent longer with AI allowed. The developers had expected a speed-up of about 24 per cent, and afterwards still believed they had been about 20 per cent faster.
> - **Conclusion:** in this setting, with tools of early 2025, the measured effect was negative and belief was not a reliable guide to it.>
> **Watch out:** a small, specific study that conflicts with the earlier result. Both are evidence about particular settings, and the disagreement is unresolved.

The lesson for selection is that self-reported productivity is not a dependable measure of benefit. A pilot that relies on how people feel about a tool will be biased toward the answer they hoped for. Peer use, training, support and policy also decide whether people keep using a tool, often more than its features do.

## Cost and value

Total cost of ownership is the full cost of acquiring, running, governing and retiring a tool. It includes fees, set-up and integration, training, the time spent reviewing output, governance and risk control, and the cost of leaving. The invoice is usually the smallest item for a tool used seriously, and review time is the one most often omitted.

Net value is the benefit actually accepted and used, minus total cost of ownership, over a stated period and in the same units. Benefit that reviewers reject has no value, and costs that fall outside the period can make a tool look cheap in year one and expensive later.

> **Formula:** net value = accepted benefit − total cost of ownership, over a stated period.
>
> **Worked example (illustrative figures):** a tool saves a person two hours a week before checking, and checking takes half an hour. Only the net 1.5 hours is accepted benefit, priced at the agreed rate and compared with fees, training and governance for the same period.
>
> **Watch out:** if review time is not measured in the pilot, benefit is overstated by exactly the time reviewers spend correcting output.

Pricing structures change how cost behaves as use grows, and that matters more than the headline price.

| Structure | What is charged for | How cost behaves as use grows | Main risk |
|---|---|---|---|
| Per-person pricing | A fixed fee for each named user | Rises in steps with people, whatever the use | Paying for licences rarely used |
| Usage-based pricing | Volume of work processed | Rises with each unit of work, sometimes sharply | Overruns from unplanned automation |
| Outcome-based pricing | A charge per completed outcome | Rises with results | Disputes over what counts as an outcome |

Two tests help. The break-even number of active users is the number at which net value is zero for a fixed fee. A sensitivity analysis shows how the result changes as each assumption varies. Figure 4 illustrates the logic with a schematic that is not based on data.

**Figure 4.** Schematic of break-even: accepted benefit against total cost under two pricing structures, plotted against active users.

![Figure 4. Schematic of break-even: accepted benefit against total cost under two pricing structures, plotted against active users](fig-B-break-even.svg)

A per-person fee is expensive at low use and can be cheap at high use. A usage-based charge can be cheaper at low use and dearer once use is heavy. Which is better depends on the expected pattern of use, which is itself an assumption to test.

> **Watch out:** forecasts about agents are not measurements of value. In June 2025 Gartner predicted that more than 40 per cent of agentic AI projects would be cancelled by the end of 2027, citing escalating costs, unclear business value and inadequate risk controls. It is a forecast, and a reminder that cost and value are often not examined before purchase.
## Security, data and compliance fit

Security and compliance fit asks whether a tool's data handling, access controls, contract terms and vendor assurance match the sensitivity of the data and the obligations that apply. The first step is the data class, set by the most sensitive item the workflow could send, not the item the team intends to send. The data's route is then mapped: input, processing, retention, any secondary use by the provider, output and telemetry.

- **Processor terms.** Under the EU General Data Protection Regulation, a provider that processes personal data for a customer is a processor. The law expects a written contract, control over sub-processors, and help for the controller with its duties. The controller decides purpose and means and is responsible for assessing the impact of high-risk processing.
- **The EU AI Act applies in stages.** Different obligations start at different times, and the timing of the high-risk obligations has been under review. The current official text must be checked before a decision relies on any date.
- **NIST AI Risk Management Framework.** Version 1.0 was released on 26 January 2023. It is voluntary. Its companion profile for generative AI, NIST AI 600-1, followed on 26 July 2024 and can inform questions to vendors.
- **ISO/IEC 42001.** Published in December 2023, it is a management-system standard for governing AI, certifiable by an accredited body. Its value depends on the certificate's scope. It says nothing about whether a particular output is correct.
- **Assurance reports.** Independent reports on a provider's controls are common in purchasing. Some examine whether controls are designed properly at one date; others examine whether they operated over a period. A design-only report is weaker evidence for the same scope, so check the report's type and scope.

> **Definition — Controller and processor:** the controller decides why and how personal data is processed; the processor handles it on the controller's behalf. The roles determine which clauses are needed and who carries which duty.

Assistants that read documents, email or web pages add threats that conventional software does not have. **Indirect prompt injection** places malicious instructions inside content the assistant retrieves, which it may follow as though the user had written them. **Excessive agency** gives an assistant more tools or permissions than a task needs, so that manipulation or error does more damage. The remedy is to limit reach, not to trust the assistant to refrain.

> **Watch out:** a questionnaire answered well is not a test. Verify single sign-on, removal of access when a person leaves, connector permissions and audit logs in a trial, using dummy data. Record each decision with its evidence, conditions and a review date.

## Trials, pilots and decision gates

A demonstration shows what a tool can do. A proof-of-concept trial tests whether it helps on defined tasks. A pilot tests it at small scale with live work and real consequences. Moving from demonstration straight to production is the most common route to regret.

Figure 5 shows the sequence and the outcomes a gate can reach.

**Figure 5.** The sequence from demonstration to production, with the outcomes a gate can reach.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    D["Demonstration: provider chooses examples"]:::detail ==> P["Proof-of-concept trial: named decision question"]:::key
    P ==> PI["Pilot: small scale, live work, real support"]:::key
    PI ==> PR["Production: approved use on permitted data"]:::good
    P -- "stop or adapt" --> X1["Stop or rework the workflow"]:::caution
    PI -- "reject" --> X2["Reject with recorded reasons"]:::caution
```

A proof-of-concept trial needs its decision question, measures, thresholds and stop rules written down before the first task. The question should be specific, for example whether a tool shortens the first usable draft of one kind of report without adding errors found in review.

- **Representative tasks, fixed in advance.** Include hard cases and cases near the capability boundary, and fix the list before the trial, so tasks are not chosen to suit the tool.
- **A baseline.** Compare with the current method on the same tasks, with random or counterbalanced allocation where practical.
- **Crossover and washout.** In a crossover design each participant experiences both conditions in sequence, with a washout period between them. Some learning effects cannot be washed out.
- **Measures.** Record activity time, review time, quality judged by reviewers who do not know the condition, errors, rework, adoption and cost. Treat perceptions as a separate kind of evidence.
- **The whole path.** Analyse from input to outcome. A saving in drafting can disappear in review, and a faster draft can create more rework.
- **A gate with a recorded outcome.** Stop, adapt, pilot or reject, with the reasoning written down so the decision can be audited later.

## Evidence from the people who use the tool

Pilot feedback is structured evidence from users, gathered at fixed points and read alongside behaviour and outcomes. Four kinds of evidence are useful, and each misleads alone: attitudes (what people say), experience (what the work felt like), behaviour (what they did, from usage logs) and outcome (what the work produced).

- **Calibrated trust.** The aim is not maximum trust but reliance that matches how often outputs prove correct for the task.
- **Collect before, during and after use.** Ask specific questions, include a "not used" option, and survey non-users and leavers, who hold most of the information about barriers.
- **Explain scores with qualitative methods.** Walk-throughs and critical-incident recall, in which a participant describes a specific episode, show why a score is what it is.
- **Use standard instruments with care.** Standard usability questionnaires produce an index rather than a percentage, and benchmark comparisons are approximate. They measure perceived usability, not correctness.

> **Watch out:** feedback is biased in predictable ways. A sponsor effect is positive bias from people close to whoever requested the tool. Social desirability produces expected answers. Novelty inflates early enthusiasm. Survivorship bias arises when only those who stayed are asked. Acquiescence is agreement regardless of content. Each has a design response: independent facilitators, anonymous responses, a comparison period, inclusion of leavers, and reversed items.

Where sources disagree, investigate before deciding, and write the decision rule in advance. Report back to participants, because people who see no response stop giving feedback.

## Integration and the working stack

Integration compatibility is the degree to which a tool exchanges data, identity and events with the systems it must work with, reliably, securely, observably and affordably. It is assessed in layers: identity, authorisation, data exchange, events, write-back, reliability, observability, and change and exit. A tool can pass at one layer and fail at another.

- **Delegated access beats shared accounts.** An integration that acts with the rights of the user who invoked it keeps the existing permission boundary. A broad shared service account removes it.
- **Choose the pattern by control, speed and maintenance.** Native connectors are quick but leave design largely to the vendor. Middleware can enforce validation, rules and logging. A fast pattern that bypasses approval is an unmanaged one.
- **Validate output before writing it.** Check model output against an agreed schema, and test with repetition, because the same input can produce different output.
- **Test limits, duplicates and partial failure.** Rate limits, repeated requests and half-completed writes are where integrations fail. A small test does not predict behaviour at volume.
- **Verify write-back.** Know what changed, who or what changed it, whether it can be reversed, and whether approval was respected.

Figure 6 shows how these concerns sit in a working stack. The layers assign ownership; they are not a technical standard.

**Figure 6.** A working stack for teams, from the base controls to the workflows that people use.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TB
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    subgraph WF["Workflows used by people"]
        W1["Drafting, review and approval"]:::detail
    end
    subgraph GW["Model gateway"]
        G2["Access, routing, logging and output checks"]:::accent
    end
    subgraph RT["Retrieval over permitted sources"]
        R2["Passages filtered by the requester's rights"]:::key
    end
    subgraph BL["Base layer"]
        B2["Identity, data governance and cost controls"]:::core
    end
    WF --> GW
    GW --> RT
    RT --> BL
```

Retrieval is a common design for professional assistants. Lewis and colleagues, in 2020, set out retrieval-augmented generation, in which a model answers with passages drawn from an external index, and reported gains on open-domain question answering. For selection the consequence is that retrieved text is data, not instruction, and retrieval must respect the permissions of source documents, or the assistant will expose what its user may not see.

- **Portability is decided layer by layer.** Abstract the commodities so they can be replaced, and document the components that give the team its distinctive capability.
- **Open protocols reduce bespoke connectors but widen the need for scoping.** The Model Context Protocol, introduced by Anthropic on 25 November 2024, standardises how assistants connect to tools and data. It does not decide what a connected assistant may read or write.
- **Change control keeps the stack honest.** Run a fixed evaluation set before and after every change to model, prompt, index or connector, and monitor the same measures in production.

A stack is well designed when a team can answer three questions quickly: where the data went, which model produced an output, and whether that output is still right.

## Vendor support, roadmaps and lock-in

A vendor's support is a set of commitments defined by scope, severity, response and resolution, remedies and exclusions. A closed ticket does not prove that output is sound.

- **Preview products carry weaker commitments.** A pilot on a preview product is a pilot on an unstable component.
- **Model lifecycles set the pace of change.** A model typically moves from active use to legacy, then deprecated, then retired. The buyer inherits the timetable of the model provider, which may not be the tool vendor.
- **Notice terms are minimums.** Compare the provider's notice with the buyer's own time to re-test, re-approve and migrate.
- **A roadmap is a forecast.** Only a contract with a remedy turns a roadmap item into an obligation.
- **Fourth-party dependencies.** A tool built on another provider's model depends on that provider's pricing, availability and policies.
- **Lock-in accumulates.** It grows from product-specific prompts, workflows, integrations and skills. The exit test is practical: export the data and configuration, import it elsewhere, and check that it works.

Credibility is shown by dated release history, a record of deprecations, documentation, pricing stability and comparable references. The contract secures the rest: notice periods, data return, processing instructions, remedies for missed commitments and exit assistance. A verbal assurance about a future feature has no standing in a dispute.

## Deciding: criteria, gates and weights

A decision matrix ranks options against criteria using explicit scores and weights. It forces the criteria and their importance into the open, but its numbers are not more precise than the evidence behind them. The procedure has a fixed order.

1. **Apply gates first.** A gate is a pass-or-fail requirement, such as an acceptable data location or a signed processing agreement. An option that fails is excluded, not scored low.
2. **Define anchored scales.** Each score needs an observable description, so a rater can say what a three means, and scores must come from trial evidence and documents, not claims.
3. **Set the weights.** By direct allocation of fixed points, equal weights, or pairwise comparison. Direct allocation invites inflation of whatever the team cares about most; pairwise comparison takes effort and can be inconsistent.
4. **Treat the weighted total as ordinal.** It ranks options; small differences are within the noise of the scores.
5. **Test sensitivity.** A winner that depends on one weight is fragile.

The analytic hierarchy process derives weights from pairwise comparisons and includes a consistency check, which flags judgements that contradict each other. When the check fails, the judgements are revised. How strict the cut-off should be is debated, so report the consistency measure rather than treating any threshold as a law.

> **Study card — Dawes (1979)**
>
> - **Design:** an argument, supported by examples, in the American Psychologist, about models that combine predictors with non-optimised weights, which Dawes called improper models.
> - **Results:** in the cases discussed, equal weighting performed robustly, and in one admissions example an equally weighted composite predicted later performance better than the committee's judgement.
> - **Conclusion:** simple unit weighting can predict well with known predictors and a numerical outcome. Applying this to tools is an extrapolation.

Matrix decisions also suffer recurring biases. Demonstration bias gives weight to what the demonstration showed best. Anchoring makes the first option the reference for all others. Single-criterion dominance lets one attractive criterion decide. Post-hoc weighting adjusts weights after scores are known. Process controls them: fix criteria before any demonstration, record weights before scores are seen, and randomise the order of evaluation where possible.

## Governing the decision after it is made

Selection does not end at signature. A procurement framework governs who may buy, what evidence is needed, who approves, and what follows the purchase. It must cover features added to existing contracts and free accounts used for work.

Figure 7 shows a typical lifecycle of gates. The names and owners vary by organisation.

**Figure 7.** The purchase lifecycle for AI tools as a sequence of gates, with re-tiering when a use changes.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    T["Assign risk tier"]:::key ==> DD["Due diligence"]:::detail
    DD ==> C["Contract"]:::detail
    C ==> PL["Pilot on permitted data"]:::accent
    PL ==> PA["Production approval"]:::key
    PA ==> RE["Renewal or exit"]:::good
    RE -.-> T
```

The risk tier sets the evidence, the approvers and the review interval. It is set by a few questions: whether the use involves personal data, influences decisions about people or customers, reaches the public, or takes actions in other systems. The highest answer sets the tier. Tiers must be recalculated when a use changes, since a tool first used for internal drafting may be reused for customer correspondence without anyone deciding that it should be.

- **A register records every use**, with its owner, tier, contract and review date.
- **Residual risk is accepted by a named approver**, after controls have been applied.
- **A fast, approved route for low-tier uses.** If the compliant path is slower than the informal one, people take the informal one.
- **Measure the framework** through coverage of known uses, time to decision, open conditions, incidents and readiness to exit.
- **Model documentation travels with the model.** Mitchell and colleagues proposed model cards in 2019: short documents reporting a model's intended use and its performance across groups and conditions. Their effect on buying decisions has not been established, so a card is a starting point for vendor questions, not proof of fitness.

> **Watch out:** a framework that covers only new purchases misses the most common route into use. Embedded and free AI features belong in scope from the start.

## Case study (illustrative): Choosing an assistant for claims correspondence

- **Situation:** a regional insurance broker wanted to speed up routine letters to policyholders. Several staff already used a free general-purpose assistant, and the claims system had just added an embedded drafting feature.
- **Problem:** the letters contain personal and health-related details and must be accurate about policy terms. No one had tested either tool on real letters.
- **Diagnosis:** the highest data class applied, placing the use in the highest tier. The free account failed the first gate, with no processing agreement and unclear retention. The embedded feature's data route was undocumented.
- **Actions:**
  1. Free accounts were stopped for client data, and the existing use was entered in the register.
  2. The team wrote a task bank of real letter types, including hard cases near policy boundaries, and fixed it before any trial.
  3. The embedded feature was tested with dummy data for access, logging and removal of a leaver's access, after the vendor documented its data route.
  4. A blind-review trial compared drafts with the current method on review time, errors and rework.
  5. The outcome was adapt: the feature was allowed for routine letters, and letters touching health details were written without it.
- **Result:** review time fell for routine letters, and reviewers found no rise in errors on that set. On hard cases the feature produced confident errors about policy terms, which were recorded and used to set the rule.
- **Side effects / caveats:** the trial covered one set of letter types over a short period, so a review was scheduled and the conditions for reopening the decision were written down.
- **Lesson:** the data class, the gate and the task bank made the decision, not the demonstration. The informal route was brought into the register and given a practical approved alternative.

## Worked example (illustrative): comparing two candidates on one workflow

A team compares two tools for turning internal meeting records into action lists. The counts below are illustrative figures.

1. **Define the job.** Records contain staff names and occasional performance remarks, so the data class is internal with a personnel element.
2. **Match the capability.** The step is transformation with classification: no invented actions, and each action assigned to a named person.
3. **Apply the gates.** One candidate fails on processing terms and is excluded.
4. **Run the trial.** Twelve recorded meetings, two with ambiguous ownership, are summarised by the remaining candidate and by the manual method, in random order, and reviewers do not know which produced which.
5. **Score and test sensitivity.** The result holds when the weight on review time is halved, but the winner changes when ownership errors are down-weighted, so the team makes ownership accuracy a gate.

| Criterion | Candidate A | Candidate B |
|---|---|---|
| Processing terms | Acceptable | Fails gate |
| Completeness of actions in trial | Higher on routine meetings | Not scored |
| Invented actions in trial | Found in two of twelve summaries | Not scored |
| Review time per summary | Lower than manual on routine meetings | Not scored |

> **Watch out:** a table like this is a record of evidence, not a score. Its value lies in showing which gate removed an option and which errors appeared on which meetings.

## Open Questions

- **Does measured productivity generalise across tasks and people?**
  - The two coding studies point in opposite directions on speed, and the tools change quickly, so neither settles the effect for a given team.
- **How far does a short trial predict use over months?**
  - Learning with a tool can take many hours to appear, and a short pilot may capture early awkwardness rather than settled benefit. The length needed is not known in general.
- **Does equal weighting transfer from prediction to tool choice?**
  - Dawes's results concern numerical predictions. Whether they carry over to criteria that interact is an empirical question.
- **Do forecasts of agent cancellation describe real failures?**
  - Cancellations have causes that vary between firms, and it is unclear how many will fail for the reasons predicted.
- **How will the timing of the EU AI Act's high-risk obligations settle?**
  - The timing has been under review, and buyers must plan under uncertainty about dates until the official position is clear.
- **Do certificates and reports show that controls work?**
  - A certificate or design-only report shows what was examined, on a date, within a scope. Whether an operating report is enough for a given data class is still debated.

## Summary

- **Selection is a decision about a job**, covering the tool, the steps it serves, the people who use it and the terms under which it runs.
- **Categories last longer than products.** Placing a candidate by category and reach shows the risks it carries.
- **Capability fit is judged by the step.** The jagged frontier means a tool can help on one task and mislead on a neighbouring one.
- **Adoption is a process**, and self-reported productivity is an unreliable guide to benefit.
- **Cost is total cost of ownership**, including review time, and net value depends on accepted benefit over a stated period.
- **The data class comes first** in security and compliance, followed by processor and controller duties, the framework and the scope of any certification.
- **Trials need a named decision question**, fixed tasks, a baseline, blind review, stop rules and a recorded gate outcome.
- **Integration and vendor risk** turn on permissions, schemas, write-back, support commitments, model lifecycles, notice terms and exit.
- **Decision matrices** apply gates before scores, use anchored scales, fix weights in advance and treat totals as ordinal.
- **Governance continues after purchase** through risk tiers, a register, named acceptance of residual risk and re-tiering when use changes.

## Self-Check

1. Why is the tool a poor unit of decision, and what should be used instead?
2. Name the five categories of AI workflow tool and state one question that separates two of them.
3. What is the jagged frontier, and why does a demonstration on easy examples mislead?
4. Distinguish a demonstration, a proof-of-concept trial and a pilot.
5. Why is self-reported productivity unreliable? Cite one study that supports this reasoning and one that complicates it.
6. How do per-person, usage-based and outcome-based pricing behave as use grows, and which is most exposed to unplanned spending?
7. Write the formula for net value and name two costs that are commonly left out.
8. Why must the highest data class govern the tier, and what should a processor contract cover?
9. What does an operating-period assurance report add to a design-at-one-date report, and why does scope matter?
10. Why should gates be applied before scoring, and what goes wrong if an excluded option is scored?
11. A trial shows a tool is fast on drafting but its errors surface only in later review. What must the team measure?
12. Why is retrieval a security question as well as a quality one, and what does the Model Context Protocol leave undecided?
13. A winning option's lead depends entirely on one weight. What does this show and what should the team do?
14. A vendor offers an attractive roadmap feature. What makes it an obligation?

### Answer Key

1. A tool bundles models, interfaces, data handling, pricing and support, and its suitability depends on the work. The unit should be the job, described by inputs, outputs, volumes, error tolerance and reviewers, against which the tool is tested.
2. General-purpose assistant, embedded assistant, workflow automation, agentic tool and vertical tool. For example, whether the tool is built for one profession (vertical) or lives inside software already in use (embedded).
3. The jagged frontier is the uneven boundary of reliable performance across neighbouring tasks. A demonstration shows the inside of the frontier, while the cases near the boundary, where errors are most likely and least visible, go untested.
4. A demonstration is a showcase of provider-chosen examples. A proof-of-concept trial is a scoped, time-limited test of a named question. A pilot is a small-scale test with live work and real support.
5. Beliefs can diverge from measurement: in the METR study developers believed they were faster when measured as slower. Peng and colleagues measured a large speed-up on one task, which shows measured effects can be large in some settings. The answer depends on measurement and setting.
6. Per-person pricing rises in steps with named users whatever the use, so unused licences cost money. Usage-based pricing rises with each unit of work and is most exposed, since automation can multiply volume quickly. Outcome-based pricing rises with results but depends on a definition of outcome that can be disputed.
7. Net value equals accepted benefit minus total cost of ownership over a stated period, in the same units. Commonly omitted costs include review and correction time, governance, training and exit.
8. One sensitive element raises the risk of the whole use. A processor contract should cover a written agreement, control over sub-processors and assistance to the controller with its duties.
9. A design-at-one-date report shows controls were built correctly on that day; an operating-period report shows they worked over time. Scope defines which products, locations and services the report covers, so a report for one scope says nothing about another.
10. Gates are pass-or-fail. Scoring an excluded option lets a strong score compensate for a failed requirement, producing a ranking that is meaningless.
11. Review time, errors found in review, rework and the quality of the output that reaches use, so the drafting saving is set against the downstream cost.
12. Retrieval can expose material the user may not see, and retrieved text can carry instructions. The protocol standardises connections but leaves permissions, scope and write controls to the organisation.
13. The preference is fragile and rests on a judgement about weights rather than on evidence. The team should check whether the criterion should be a gate, test the ranking across plausible weights, and record its reasoning.
14. Only a contract that sets it as a commitment with a remedy, such as credits or termination rights, if it is not delivered by the stated time.

## Glossary

| Term | Meaning |
|---|---|
| Adoption | The continued and purposeful use of a tool by its intended users |
| Agent | A system that plans steps, calls tools and acts over several turns toward a goal |
| Agent washing | Relabelling conventional software as agentic AI |
| Analytic hierarchy process | A method that derives weights from pairwise comparisons of criteria |
| Anchored scale | A scoring scale with an observable description for each level |
| Baseline | The measured performance of the current method, used for comparison |
| Break-even | The amount of use at which accepted benefit equals total cost |
| Capability fit | The match between a tool's proven abilities and the tasks of a workflow step |
| Controller | The organisation that decides the purpose and means of processing personal data |
| Data protection impact assessment | A structured assessment of risk to individuals from high-risk processing, owned by the controller |
| Decision gate | A predefined point at which a trial leads to a stop, adapt, pilot or reject outcome |
| Demonstration | A showcase of a tool on examples chosen by its provider |
| Embedded assistant | An AI feature built into software already used for the work |
| Excessive agency | Giving an AI system more tools or permissions than a task needs |
| Fourth-party dependency | A reliance on a supplier of a supplier, such as a model provider behind a tool |
| Gate | A pass-or-fail requirement that must be met before an option is scored |
| Grounding | Tying an answer to supplied sources so that it can be traced |
| Jagged frontier | The uneven boundary of a tool's reliable range across neighbouring tasks |
| Lock-in | A condition in which leaving a supplier is costly enough that staying is practical |
| Model Context Protocol | An open standard for connecting AI applications to tools and data |
| Model card | A document accompanying a trained model, reporting its intended use and evaluation |
| Net value | Accepted benefit minus total cost of ownership over a stated period |
| Pilot | A test of a tool at small scale, with live work and real support |
| Processor | An organisation that processes personal data on behalf of a controller |
| Prompt injection | Input crafted to make a model follow instructions its user did not intend |
| Proof-of-concept trial | A scoped, time-limited test designed to answer a named decision question |
| Residual risk | The risk that remains after controls are applied, accepted by a named approver |
| Retrieval-augmented generation | Generating an answer with reference to passages retrieved from an external index |
| Risk tier | A category of use, set by questions about data and impact, that determines the evidence and approval required |
| Sensitivity analysis | Testing how a result changes when assumptions or weights change |
| Shadow AI | Use of AI tools without the approval of the organisation responsible for the data |
| SOC 2 | An independent report on a provider's controls against chosen trust criteria |
| Total cost of ownership | The full cost of acquiring, running, governing and retiring a tool |
| Trust calibration | Matching reliance on a tool to how often its outputs prove correct |
