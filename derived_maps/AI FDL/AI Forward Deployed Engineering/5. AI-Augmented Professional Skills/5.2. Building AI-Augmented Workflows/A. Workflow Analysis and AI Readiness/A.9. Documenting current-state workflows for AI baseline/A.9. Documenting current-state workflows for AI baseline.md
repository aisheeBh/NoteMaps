# A.9. Documenting current-state workflows for AI baseline

A claims team (illustrative) is asked whether a new AI assistant has made its work faster. The team lead says it has, and the team agrees that it feels quicker. Nobody can say how long a motor claim took before the assistant arrived, which claims followed which path, or how many were sent back for missing documents. The question cannot be answered, because the work as it was before was never written down.

A bank's operations manager faces the same problem when a vendor promises a large saving on loan processing. A software team that adopts a code assistant finds that its only record of "before" is a memory of a difficult quarter.

In each case the missing object is the same: a **baseline**, a dated and evidenced description of the current workflow that can be measured again later.

> **Definition — Current-state workflow documentation:** a dated, evidence-based description of how work is actually performed today, covering its steps, actors, inputs, outputs, decisions, handoffs, tools, waiting points and exceptions, recorded in enough detail that the same work can be observed again.

> **Definition — AI baseline:** the documented and measured state of a workflow before an AI tool is introduced, against which any later change is judged.

**Why it matters**

- Improvement is a **difference**; without a recorded "before", any "after" is an opinion.
- Pilots that cannot be compared with a baseline tend to be judged by enthusiasm, anecdote or the most recent week's work.
- Documenting the workflow often reveals the work that the official process does not mention, which is where AI tools most often fail to fit.
- A baseline is also the reference point for detecting regression: if a tool quietly degrades quality, only a baseline shows it.
- Records made before a tool is chosen are far less prone to being shaped by the tool's promised benefits.

---

## What a Baseline Is For

A baseline is a **counterfactual**: it describes what would have happened without the change. Good experimental design asks the same question about any intervention. In a workflow, the counterfactual must match the post-AI work in scope, case mix, definitions and conditions. A baseline taken from an easy month, a different product line or a team with different staff will produce a comparison that looks precise and means little.

The baseline serves three purposes.

- **Justification.** It shows whether there is a problem worth solving and how large it is.
- **Measurement.** It supplies the reference values against which pilot results are compared.
- **Diagnosis.** The act of documenting exposes dependencies, duplicated effort and informal workarounds that determine where AI could help and where it could break something.

> **Watch out:** "We will remember how it used to work." Memory reconstructs the past rather than replaying it. Recollections of routine work tend to converge on the typical and the memorable, while the rare, awkward and time-consuming cases fade. A baseline must be recorded while the work is happening or reconstructed from evidence, not recalled.

### Scope, unit and granularity

Three decisions set the boundaries of any baseline before any evidence is collected.

- **Scope** — the start and end triggers. *e.g.* "from the moment a customer request enters the shared inbox until the request is closed in the case system". A scope that ends at "the work is handed over" silently excludes rework, which often costs more than the first pass.
- **Unit of analysis** — the thing that moves through the workflow: a case, a transaction, a ticket, a deliverable or a request. Every later metric counts or times units of this kind, so the definition must be written down and applied consistently.
- **Granularity** — how fine the steps are. A useful rule is to document at the level at which an AI tool would act. Documenting "review claim" as a single box hides the three distinct judgements that a triage assistant might support. Documenting every keystroke creates a record that nobody can maintain.

**Worked example (illustrative): choosing granularity for a contract-review workflow**

1. **Candidate AI action:** draft a summary of clause changes for a lawyer to check.
2. **Level 1 (stages):** receive draft → review → approve. Too coarse; the review stage hides everything the tool would touch.
3. **Level 2 (activities):** receive draft → compare against template → identify deviations → check against playbook → draft email to counterparty → log decision. Adequate, and it names each place where the tool could help or fail.
4. **Level 3 (tasks):** every click in the document editor. Too fine; it adds cost without changing the decision about where to pilot.
5. **Conclusion:** level 2 is the right baseline, with the playbook check recorded as a decision point because it requires judgement.

**Figure 1.** Deciding how fine each documented step should be.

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

    Q1{"Would the AI action change<br/>a decision at this step?"}
    Q2{"Does the step involve judgement<br/>or an exception path?"}
    K["Keep within a broader stage"]
    A["Document as its own activity"]
    D["Mark as a decision point<br/>with the criteria used"]
    G["Good baseline granularity"]

    Q1 -- "no" --> K
    Q1 == "yes" ==> Q2
    Q2 -- "no" --> A
    Q2 == "yes" ==> D
    A ==> G
    D ==> G

    class Q1,Q2 key
    class K muted
    class A detail
    class D accent
    class G good
```

---

## Two Versions of the Same Work

Every workflow exists in at least two forms. The **documented process** is what the procedure manual, the system configuration or the job description says should happen.

The **performed process** is what people actually do on a particular day under particular pressures.
The gap is normal, and it is often where the real value and the real risk lie. People add checks that the procedure omits, skip steps that they consider redundant, and build spreadsheets or side-channels to deal with exceptions the system does not handle. A baseline that records only the documented process will describe a workflow that nobody operates.

**Table 1.** Documented process compared with performed process

| | Documented process | Performed process |
|---|---|---|
| Source of information | Procedures, policies, system configuration | Observation, interviews, artefacts, logs |
| Typical number of paths | One, or a few named variants | Often many, with unusual ones in the tail |
| Exceptions | Usually a single "other" branch | Named workarounds, informal routes, personal conventions |
| Timing | Rarely recorded | Measured or estimated from evidence |
| Who holds the knowledge | The document's author | Often one or two experienced people |
| Risk if used alone | Describes a process nobody follows | Captures habits without their rationale |

> **Key point:** a baseline must describe the performed process, and it should record the documented process only as a reference point for comparison.

**Worked example (illustrative): a loan application workflow**

- **Documented:** five steps from application to decision, each with a stated time limit.
- **Performed:** nine recognised paths. About a third of applications were returned to the applicant for missing documents; the return was logged in a spreadsheet kept by one administrator, not in the case system.
- **Consequence:** an AI tool that extracted data from submitted documents would have been measured against the five-step process and appeared to help. The largest source of delay, document chasing, lay outside its measured scope.

---

## Methods for Gathering Evidence

No single method captures a workflow completely. Each has characteristic blind spots, so a baseline is normally built from several sources that check one another.

- **Structured interviews** — people describe what they do.
  - Ask about the last time a case went wrong, not about the typical case. The critical incident technique, introduced by John Flanagan in 1954, collects accounts of specific incidents rather than general opinions.
  - Interviews reveal intent and exceptions, but they are biased towards memory and self-image.
- **Direct observation and shadowing** — an observer watches the work.
  - Shows the actual sequence, delays and interruptions.
  - Observation can change behaviour; people often work more carefully while watched. The size of this **reactivity** effect is disputed: a 2011 re-analysis of the classic Hawthorne illumination data by Steven Levitt and John List argued that the popular account is not supported by the data, while leaving room for smaller effects.
- **Artefact review** — emails, forms, tickets, spreadsheets, templates and checklists.
  - Shows what information moves between people and where it is copied, re-keyed or annotated.
  - Artefacts are often outdated, and absence of an artefact is not evidence of absence of work.
- **System logs** — timestamps and events recorded by the tools people already use.
  - Accurate about what the system sees; blind to phone calls, meetings, paper and desk notes.
- **Self-logs and time diaries** — people record their own activities over a period.
  - Good coverage of invisible work; subject to rounding, omission and the effort of recording.
- **Walkthroughs** — the team traces real cases step by step.
  - The strongest validation method, because the people who do the work correct errors on the spot.

### Process mining as a source of evidence

Wil van der Aalst's monograph *Process Mining: Discovery, Conformance and Enhancement of Business Processes* (2011) is the standard reference for reconstructing processes from event data. Its central idea is that a system log records each case as a sequence of events, with an activity, an order and often a timestamp and a resource. Three kinds of analysis follow.

**Study card — van der Aalst (2011), monograph**

- **Design:** a systematic framework for analysing business processes from event logs, not an experiment.
- **Three analyses:**
  - **Discovery** — build a process model from the log without prior information;
  - **Conformance** — compare an existing model with the log to show where reality diverges;
  - **Enhancement** — extend or repair an existing model using observed data such as waiting times and frequencies.
- **Conclusion:** logs can reveal the variants that the documented process omits, and they can time each step.
- **Limits:** a log shows only what the system records. Work done outside the system is invisible, and poorly designed logs produce misleading models.

> **Definition — Process discovery:** the automated construction of a process model from an event log, showing the activities observed and the order in which they occur.

> **In practice:** the most useful early output of process mining is often a list of variants with their frequencies. It tells the team which paths deserve the most careful documentation, and it reveals rare paths that deserve scrutiny.

**Table 2.** Evidence sources compared for a baseline

| | Interviews | Observation | Artefacts | System logs | Self-logs |
|---|---|---|---|---|---|
| Detail on decisions | High | Medium | Low | Low | Medium |
| Coverage of informal work | Medium | High | Low | Low | High |
| Timing accuracy | Low | High | Low | High | Medium |
| Main bias | Memory, self-image | Reactivity | Outdated content | Blind to off-system work | Omission, effort |
| Cost | Medium | High | Low | Low to medium | Low |

**Figure 2.** Reconciling several evidence sources before a step enters the baseline.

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

    I["Interview account"]
    O["Observed sequence"]
    A["Artefact in use"]
    L["System log entry"]
    C{"Do at least two sources<br/>agree on this step?"}
    W["Walkthrough of real cases<br/>to resolve the conflict"]
    B["Step enters the baseline<br/>with its sources cited"]
    X["Disagreement recorded<br/>and marked as open"]

    I ==> C
    O ==> C
    A ==> C
    L ==> C
    C == "yes" ==> B
    C -- "no" --> W
    W -.-> C
    W -- "still unresolved" --> X

    class I,O,A,L detail
    class C key
    class B good
    class W accent
    class X caution
```

---

## Notation for the Baseline

A notation is a convention for drawing a workflow so that others read it the same way. The choice matters less than consistency, but a few features are essential for an AI baseline.

- **Flowcharts** show steps, decisions and loops. They are simple and sufficient for most teams.
- **Swimlane diagrams** place each step under the actor who performs it. They make handoffs visible, and handoffs are where information is most often lost.
- **BPMN** (Business Process Model and Notation) is a standardised notation maintained by the Object Management Group. It suits organisations that need formal, tool-supported models.
- **Value stream maps** from lean practice record each step together with its processing time and waiting time, and they include the flow of information that tells each step when to start. Lean practitioners use them to identify where time is spent waiting. Process cycle efficiency, the share of lead time spent on actual processing, is a common summary; the exact numerator used varies between sources, so any figure must state its formula.

> **Watch out:** a neat diagram can make an untidy workflow look controlled. The aim is an accurate map with its uncertainties marked, not an elegant one.

**Figure 3.** Steps for building a current-state baseline.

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

    S1["Fix scope, unit and<br/>granularity in writing"]
    S2["Gather evidence from<br/>at least three sources"]
    S3["Draft the performed<br/>process as swimlanes"]
    S4["Trace real cases<br/>end to end"]
    S5{"Does the draft match<br/>what the traces show?"}
    S6["Record unresolved<br/>disagreements"]
    S7["Issue dated baseline<br/>version with an owner"]

    S1 ==> S2 ==> S3 ==> S4 ==> S5
    S5 -- "no: revise" --> S3
    S5 == "yes" ==> S6 ==> S7

    class S1 key
    class S2,S3,S4 detail
    class S5 accent
    class S6 caution
    class S7 good
```

---

## Measuring the Baseline Together With the Process

The baseline documents the workflow; the metrics quantify it. Three principles belong to the documentation itself.

- **Record the conditions.** Volume, seasonality, staffing, system versions and policy changes all affect performance. A baseline with no conditions attached cannot be compared with a later period.
- **Record the variants separately.** An average over a dominant path and a rare, slow path can hide both. The distribution of paths is part of the baseline.
- **Record the rework.** Cases that return to an earlier step must be counted as they happen, not netted out.

**Formula — Path share:** share of cases on path *p* = cases following path *p* ÷ all cases in the sample.

**Worked example (illustrative figures):** a sample of 200 cases shows four paths.

| Path | Cases | Share | Mean handling time |
|---|---|---|---|
| Standard, complete documents | 118 | 59% | 2.1 days |
| Standard, one document chased | 46 | 23% | 4.6 days |
| Returned for missing documents twice | 24 | 12% | 9.8 days |
| Escalated to specialist | 12 | 6% | 14.0 days |

*Illustrative figures.* The average across all cases would be about 4.3 days, a number that describes almost none of the cases. The baseline should show the four paths and their timings, because an AI tool that speeds up the standard path may do little for the 18 per cent of cases that consume most of the elapsed time.

---

## Keeping the Baseline Honest

A baseline is a claim about the past, so it must be checked before it is used.

1. **Trace at least three real cases end to end** by someone who did not draw the map. Cases chosen by the team tend to be typical; include at least one case that the team regards as unusual.
2. **Triangulate each step.** A step supported by only one source, usually a document, is a hypothesis.
3. **Keep a disagreement log.** When interviews and logs conflict, record both versions and the reasons. Silent resolution destroys the information the baseline was meant to capture.
4. **Obtain a named sign-off.** The owner of the workflow confirms the description and its date.
5. **Version the baseline.** Workflows change for reasons unrelated to AI. A change to policy or staffing creates a new version, and comparisons must cite the version they use.

> **Key point:** a baseline is a dated artefact, not a permanent truth. Its value comes from being specific about when it was true and for which cases.

**Figure 4.** Documented, performed and unlogged paths in one workflow.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    R["Request received"]
    V["Check completeness<br/>in case system"]
    P["Process standard<br/>case"]
    C["Chase missing document<br/>by phone or email"]
    F["Flag suspicious case<br/>to specialist by phone"]
    D["Decision recorded<br/>in case system"]

    R ==> V
    V ==> P ==> D
    V -- "documents missing" --> C
    C -.-> P
    V -- "fraud signal" --> F
    F -. "off-system call,<br/>not logged" .-> D

    class R core
    class V,P,D key
    class C accent
    class F caution
```

**Figure 5.** A baseline version as the fixed reference for later comparisons.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222

    V1["Baseline version 1.0<br/>signed and dated"]
    P["AI pilot measured<br/>against version 1.0"]
    C["Workflow change<br/>policy, staffing or system"]
    V2["Baseline version 1.1<br/>conditions recorded anew"]
    R["Report cites the version<br/>and the conditions used"]

    V1 ==> P
    V1 -. "work changes" .-> C
    C ==> V2
    P ==> R
    V2 -.-> R

    class V1 core
    class P,V2 key
    class C accent
    class R good
```

---

## Case Study (Illustrative): Baselining Motor Claims Before an AI Triage Pilot

- **Situation:** an insurer's claims manager wanted to pilot an AI tool that would sort incoming motor claims into fast and slow tracks. Nobody had documented how claims were handled before.
- **Problem:** the manager's team estimated a typical claim took "about a week". The pilot's sponsor expected the tool to halve this.
- **Diagnosis and actions:**
  1. The team fixed the scope from first notification of loss to settlement, and the unit as one claim.
  2. Analysts extracted the case-system event log for the previous six months (illustrative figures: 9,400 claims).
  3. Process discovery identified 14 distinct paths. Six paths covered about 80 per cent of claims (illustrative figures).
  4. Analysts shadowed 40 claims and interviewed five handlers, using the critical incident technique on recent delays.
  5. The interviews revealed a fraud-flagged route in which handlers telephoned a specialist. That route left no trace in the log, so the timings for those claims were estimated from handler diaries.
  6. A walkthrough with three handlers, who had not drawn the map, traced six real claims. Two steps were corrected and the disagreement log recorded one unresolved question about a manager's sign-off.
- **Result:** baseline version 1.0 was signed by the claims manager and dated. The pilot was scoped to the three simplest paths, and the fraud-flagged route was excluded.
- **Side effects and caveats:** the baselining took four weeks and handlers felt that their work was being scrutinised. Diary estimates for the off-system route were less reliable than log timings, and the disagreement log recorded this.
- **Lesson:** the baseline's most valuable finding was the work the system did not record. Without it, the pilot would have been measured on the paths it was never going to affect.

---

## Common Errors in Documenting Workflows

- **Documenting the ideal.** Teams draw the procedure and call it the process. Correct it with traces of real cases.
- **Sampling only the typical.** Include unusual and escalated cases in the sample.
- **Ignoring the people in the loop.** A workflow with a person who holds a critical informal rule has a dependency that no system records.
- **Confusing activity with value.** Many steps exist to satisfy audit, not to advance the work. Record them, and record their purpose.
- **Treating the baseline as finished.** Without versioning, comparisons drift silently.
- **Recording monitoring without consent.** Screen recording and keystroke logging can change behaviour and may breach privacy rules. Obtain consent, minimise what is captured and explain how it will be used.

> **Watch out:** the act of documenting an operational workflow can affect how it is performed. Plan for this effect rather than assume it away, and record the period over which observation took place.

---

## Open Questions

- **How much detail is enough?**
  - Too little detail hides the step the AI would touch; too much makes the baseline expensive to keep current. No general rule has been validated across industries.
- **How should off-system work be captured?**
  - Interviews, diaries and observation each leave gaps. Evidence about how much of a typical workflow sits outside systems is limited.
- **How long does a baseline remain valid?**
  - Workflows change for many reasons. The rate at which a baseline loses validity is rarely measured.
- **Does documenting a workflow change it?**
  - Reactivity is plausible, but its size is disputed and may depend on how long observation lasts.

---

## Summary

- A **current-state workflow document** records the work as it is performed, with steps, actors, decisions, handoffs and exceptions, at a granularity matching the AI action being considered.
- An **AI baseline** is the dated, evidenced version of that workflow, used as a counterfactual for measuring any AI effect.
- The baseline must match the post-AI work in **scope, unit, granularity and conditions**; memory is not an adequate record.
- Documented processes and performed processes differ; the baseline must describe the performed process, including its **variants**, **workarounds** and **rework**.
- Use **several evidence sources** that check one another: interviews, observation, artefacts, system logs and self-logs, with walkthroughs for validation.
- **Process mining** (van der Aalst, 2011) reconstructs variants from event logs and times each step, but it cannot see off-system work.
- Notations such as flowcharts, swimlanes, BPMN and value stream maps serve different purposes; consistency matters more than the choice.
- Record **conditions**, keep a **disagreement log**, obtain a **named sign-off** and **version** every baseline.
- Monitoring people requires **consent** and minimal capture.

---

## Self-Check

1. Define current-state workflow documentation and an AI baseline in your own words.
2. Why is a baseline a counterfactual, and what must hold for a comparison with it to be fair?
3. A team says it "remembers" how the work was done before. Explain two ways recollection can mislead.
4. Distinguish scope, unit of analysis and granularity, and give an example of each.
5. Why might a baseline built at level 1 (stages) fail to support an AI pilot?
6. Explain the difference between the documented process and the performed process, with a workplace example of a workaround.
7. What does process discovery produce, and what can it not see?
8. Compare interviews and system logs as evidence sources, naming the main bias of each.
9. What is reactivity, and why does it matter for observation-based baselines?
10. Explain why an average handling time can mislead when a workflow has several paths.
11. Describe three steps you would take to validate a baseline before signing it off.
12. A baseline shows a fraud route with no log records. What follow-up would you recommend, and how would you label the estimates?
13. What information should a baseline version record so that a later comparison is valid?
14. Why might monitoring by screen recording be ethically or legally sensitive, and what safeguards reduce the risk?

### Answer Key

1. Current-state workflow documentation is a dated, evidence-based description of how work is done now, including steps, actors, decisions, handoffs, exceptions and timings. An AI baseline is the documented and measured version of that workflow taken before a tool is introduced, used to judge the tool's effect.
2. A counterfactual describes what would have happened without the change. The comparison is fair only if scope, unit, definitions, case mix and conditions such as volume and staffing match between the baseline and the post-AI period.
3. Memory reconstructs rather than replays the past, so it tends to favour typical and memorable cases and forget rare, awkward ones. It may also be shaped by current beliefs, for example a belief that the old way was slow, which makes the past look worse than it was.
4. Scope sets start and end triggers, for example "request received to case closed". The unit is the thing that flows, such as a claim. Granularity is the level of step detail, such as activities rather than keystrokes.
5. Stages hide the activities where a tool would act. A pilot for drafting contract summaries, for example, could not be assessed against a single "review" stage, because the tool's effect would be buried inside it.
6. The documented process is the official procedure; the performed process is what people do. A workaround example: a team keeps a personal spreadsheet to track returned applications because the system has no field for them.
7. Process discovery produces a process model from an event log, showing observed activities and their order. It cannot see work performed outside the system, such as phone calls, meetings or paper records, and it reflects only what was logged.
8. Interviews provide detail on decisions and intent but are biased by memory and self-image. System logs are accurate about timing and events in the system but blind to off-system work.
9. Reactivity is a change in behaviour caused by being observed. It matters because an observation-based baseline may describe more careful work than normal. Its size and direction are disputed in the research literature.
10. An average blends paths with very different durations. In the illustrative sample, a mean of about 4.3 days describes almost none of the cases, while one path takes 14 days.
11. Possible steps include tracing several real cases end to end by someone who did not draw the map, checking that each step has at least two supporting sources, logging unresolved disagreements, and obtaining a named sign-off with a date.
12. Recommend a targeted interview or diary study of the off-system route, with an explicit scope and a time window. Label the estimates as estimates and state their source, so that comparisons can distinguish logged timings from reconstructed ones.
13. The version number, date, scope, unit, granularity, conditions (volume, staffing, system versions, policy), sources used, unresolved disagreements, and the owner who signed it off.
14. Screen recording can capture personal or confidential information and can change behaviour. Safeguards include consent, data minimisation, clear purpose limitation, restricted access, retention limits and transparency about what is captured.

---

## Glossary

| Term | Meaning |
|---|---|
| AI baseline | The documented and measured state of a workflow before an AI tool is introduced. |
| Counterfactual | A description of what would have happened without the change being studied. |
| Critical incident technique | An interview method that collects accounts of specific incidents, such as a delay or failure. |
| Current-state workflow | The workflow as it is performed today, including exceptions and workarounds. |
| Disagreement log | A record of conflicts between sources and how they were handled. |
| Granularity | The level of step detail at which a workflow is documented. |
| Off-system work | Work performed outside the recording systems, such as calls, meetings or paper. |
| Performed process | The process as people actually carry it out. |
| Process discovery | Building a process model automatically from an event log. |
| Reactivity | A change in behaviour caused by being observed. |
| Scope | The start and end triggers that define which work a workflow includes. |
| Swimlane diagram | A flowchart with lanes that show which actor performs each step. |
| Triangulation | Checking a finding against several independent sources. |
| Unit of analysis | The item that moves through a workflow, such as a case or transaction. |
| Value stream map | A lean diagram recording steps, processing time, waiting time and information flows. |
| Variant | A distinct path that cases take through a workflow. |
