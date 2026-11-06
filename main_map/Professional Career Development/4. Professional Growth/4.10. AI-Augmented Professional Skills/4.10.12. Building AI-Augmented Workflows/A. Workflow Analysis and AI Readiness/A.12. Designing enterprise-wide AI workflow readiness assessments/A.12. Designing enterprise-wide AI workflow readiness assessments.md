# A.12. Designing enterprise-wide AI workflow readiness assessments

Consider a regional group of building societies (illustrative), which asks each of its nine business units to rate its own workflows for AI readiness on a five-point scale.

Sixty-eight of eighty-four workflows are rated "ready" or "ready with minor work". Within a year, five pilots have been approved, and three of them have stalled. The highest self-scores belonged to workflows with the most unresolved data-quality problems, because the people rating them had never looked at the data. The assessment was thorough in its form and uninformative in its content: it measured confidence, not readiness.

An enterprise-wide readiness assessment is only as good as its design. Its criteria must be defined in advance, its scores must rest on evidence, its outcomes must be governed, and its predictions must be checked against what actually happens.

> **Definition — Enterprise-wide AI workflow readiness assessment:** a repeatable, governed programme that examines a defined population of workflows against stated criteria, using graded evidence, to decide where and how AI should be introduced, and to monitor readiness as conditions change.

> **Definition — Anchored rubric:** a scoring guide in which each score on a criterion is tied to a written description of observable evidence, so that two assessors reading the same evidence reach the same score.

**Why it matters**

- Enterprise decisions about AI investment, pilot selection and risk acceptance are made on the basis of readiness scores; a poor score design misallocates resources at scale.
- Self-assessment is cheap and optimistic; without evidence rules, scores drift towards the answer that owners want.
- Workflows differ widely in risk, data and complexity; a single score can hide the differences that matter most.
- An assessment that is never checked against outcomes cannot be known to predict anything.

---

## Decide What the Assessment Is For

Before any criterion is written, the sponsor must name the decisions the assessment will inform. Different decisions need different designs.

- **Portfolio prioritisation** — choosing which workflows receive pilot funding. Needs comparable scores across units and an explicit view of expected benefit.
- **Risk tiering** — deciding which workflows need heavier governance, human oversight or external review. Needs risk criteria that can trigger gates, not merely lower scores.
- **Capability building** — identifying where skills, data or systems must be improved before AI is viable. Needs gap analysis rather than a pass or fail.
- **Monitoring** — tracking whether readiness is improving or decaying. Needs stable definitions over time, so that changes reflect the workflows rather than the rubric.

One assessment can serve several decisions, but it cannot serve all of them equally. The design should say which decision takes priority when they conflict.

### Scope and population

Scope names the business units, workflows and boundaries. Two choices matter. First, a **census** (every workflow in scope) is affordable only for a small population; otherwise a documented sampling plan with stated strata is needed. Second, the **unit of assessment** must be fixed. Assessing "customer service" as one workflow hides the difference between ticket triage and complaint escalation; assessing every step separately produces more detail than decisions can use.

### Governance context

Enterprise assessments sit within an AI governance framework. Two references are widely used in design.

- **NIST AI Risk Management Framework 1.0** (NIST AI 100-1, released on 26 January 2023) organises risk management into four functions: GOVERN, MAP, MEASURE and MANAGE. GOVERN is cross-cutting and sets the policies, accountability and culture within which the other three operate. MAP establishes the context and risks of an AI system; MEASURE assesses them with tools and methods; MANAGE allocates resources to treat them. The framework is voluntary.
- **ISO/IEC 42001:2023** (published on 18 December 2023) specifies requirements for establishing, implementing, maintaining and continually improving an AI management system within an organisation. It is voluntary, and organisations may seek third-party certification.

> **Study card — NIST AI Risk Management Framework 1.0 (2023)**
>
> - **Design:** a voluntary framework document, not an empirical study.
> - **Structure:** four functions, as above, with categories and sub-categories beneath them.
> - **Use in this design:** the readiness assessment can be placed within MAP (context and risk of each workflow) and MEASURE (evidence of performance and harm), with GOVERN supplying the decision rights.
> - **Caveat:** secondary descriptions of the framework differ in emphasis. The framework is voluntary.

> **Watch out:** citing a governance standard does not make an assessment valid. The standard sets the frame; the criteria, evidence rules and calibration still have to be designed and tested.

---

## Architecture of the Assessment

An enterprise assessment has layers, each answering a different question with different evidence.

**Table 1.** Layers of an enterprise readiness assessment

| Layer | Question answered | Unit of analysis | Typical evidence | Refresh cycle |
|---|---|---|---|---|
| Organisation | Does the enterprise have the governance, data foundations and skills to support AI? | Enterprise or division | Policies, data inventories, skills records | Annually, or on major change |
| Portfolio | Where are the candidate workflows, and how do they compare? | Workflow inventory | Inventory records, portfolio scores | Quarterly |
| Workflow | Is this workflow ready for a specific AI role, and what must change first? | Single workflow | Baselines, metrics, complexity profiles, risk records | At each decision point and on change |

Each layer constrains the next. A workflow in an organisation without data governance cannot be judged ready in the usual sense, however clean its own data look, and a portfolio cannot be ranked sensibly if its workflows were described at different levels of granularity.

**Figure 1.** The three layers of an enterprise assessment and what each contributes.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000

    subgraph ORG["Organisation layer: can the enterprise support AI?"]
        O1["Governance and decision rights"]
        O2["Data foundations"]
        O3["Skills and capacity"]
    end
    subgraph PORT["Portfolio layer: where are the candidates?"]
        P1["Workflow inventory"]
        P2["Comparable profiles and triage"]
    end
    subgraph WF["Workflow layer: is this one ready?"]
        W1["Baseline and metrics"]
        W2["Complexity and risk profile"]
        W3["Readiness score and gates"]
    end
    OUT["Decision for a specific AI role"]

    ORG ==> PORT ==> WF ==> OUT

    class O1,O2,O3,P1,P2,W1,W2 detail
    class W3 key
    class OUT good
```

### Roles

- **Sponsor** — owns the decisions the assessment serves and resolves conflicts between them.
- **Assessment lead** — owns the method, the rubric and the calibration.
- **Workflow owners** — provide the description and the evidence, and accept or contest the results.
- **Assessors** — apply the rubric, usually in pairs, to a defined set of workflows.
- **Specialists** — data, security, legal, risk and workforce advisers who score the criteria in their domains.
- **Challenge function** — an independent reviewer who examines scores before decisions are taken.

The separation between owners and challenge is essential. A workflow owner who scores their own workflow has an interest in the result, and the challenge function is the enterprise's protection against that interest.

---

## Criteria and the Rubric

Criteria should be chosen because they bear on the decisions the assessment serves, not because they are easy to measure. Five families recur.

- **Value** — the expected improvement if AI is applied: speed, quality, cost, customer experience. Estimated from baselines and metrics, not from enthusiasm.
- **Feasibility** — stability of the workflow, availability and quality of data, access to the systems involved, and the practical ease of integration.
- **Complexity** — structural, informational, decisional, temporal and environmental complexity, assessed with a profile that records how many steps, handoffs, decisions, data sources and external changes a workflow involves.
- **Risk** — the severity and reversibility of harm, the number and vulnerability of people affected, regulatory exposure and the consequences of a wrong output.
- **Governance and people** — a named accountable owner, the capacity to monitor the tool, skills and acceptance among staff, and any consultation obligations in the jurisdiction concerned.

### Anchors and evidence grades

Each criterion needs an anchored rubric: a five-point scale in which each point is defined by observable evidence. A criterion such as "data quality" might be anchored so that the highest score requires measured completeness and consistency across records, and the lowest requires that no one has examined the data. The anchors must be written so that a reader can say which description the evidence matches.

Scores also need evidence grades that state how each score was obtained.

- **Asserted** — an owner says it is so, with no supporting record.
- **Documented** — a written record exists, such as a procedure or a data dictionary.
- **Observed** — an assessor has seen the work performed, or traced cases through it.
- **Measured** — a value has been calculated from logs or records under a stated definition.
- **Verified** — a measured value has been checked independently, for example by re-computation or a walkthrough.

A rule of the form "a score above the middle of the scale requires at least observed evidence for that criterion" removes most inflation without any statistical machinery.

**Table 2.** Self-assessment compared with evidence-graded assessment

| | Self-assessment | Evidence-graded assessment |
|---|---|---|
| Who scores | The workflow owner | Assessors, with the owner as a contributor |
| Evidence required | None specified | Named grade for each score |
| Typical effect on scores | Drifts optimistic | Constrained by what can be shown |
| Comparability across units | Weak; each unit calibrates differently | Stronger, if calibrated |
| Predictive validity | Unknown unless tested | Tested through back-testing |
| Cost | Low | Moderate to high |

### Weights and gates

Criteria are combined in two ways. A **weighted score** averages the criteria according to their importance for the decision. A **gate** is a criterion that stops progress regardless of the other scores. The most common gates concern unacceptable risk to people, the absence of an accountable owner, and the lack of any means of monitoring the tool. Gates should not be weighted; an excellent value score must not compensate for a missing owner.

**Worked example (illustrative weights and scores): scoring one workflow**

1. **Weights:** value 25%, feasibility 20%, complexity 20%, risk 20%, governance and people 15%. Illustrative; the weights are a decision for the sponsor.
2. **Scores (1 to 5, anchored, evidence grade observed or better):** value 4, feasibility 3, complexity 2, risk 3, governance and people 3.
3. **Weighted sum:** (4 × 0.25) + (3 × 0.20) + (2 × 0.20) + (3 × 0.20) + (3 × 0.15) = 1.00 + 0.60 + 0.40 + 0.60 + 0.45 = 3.05.
4. **Gate check:** risk is not at the unacceptable descriptor; the owner is named; monitoring capacity exists. The gates pass.
5. **Result:** a weighted score of 3.05 with gates passed. The lowest criterion, complexity, becomes the focus of any pilot design.

> **Watch out:** a weighted average can conceal a dangerous low score. Report every criterion alongside the total, and let the sponsor see the profile, not only the number.

**Figure 2.** The stages of an enterprise assessment, from scope to decision.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S1["Name the decisions<br/>and the sponsor"]
    S2["Define scope, unit<br/>and sampling plan"]
    S3["Build inventory<br/>and triage workflows"]
    S4["Collect graded evidence<br/>for each criterion"]
    S5["Calibrate assessors<br/>on shared workflows"]
    S6["Score with anchored rubric<br/>and apply gates"]
    S7["Independent challenge<br/>of scores"]
    S8["Decision recorded<br/>with its evidence"]

    S1 ==> S2 ==> S3 ==> S4 ==> S5 ==> S6 ==> S7 ==> S8

    class S1 core
    class S2,S3 key
    class S4,S5,S6 detail
    class S7 accent
    class S8 good
```

---

## Calibration and Reliability

Two assessors looking at the same workflow should reach the same score. If they do not, the rubric is not yet a measurement instrument.

- **Shared calibration set** — a sample of workflows is scored independently by all assessors, then discussed until the anchors are applied consistently.
- **Agreement statistics** — a statistic such as Cohen's kappa, which corrects for chance agreement, can be computed for each criterion. Its interpretation depends on the context, and a low value should prompt revision of the anchors, not a shrug.
- **Drift checks** — assessors' scores are compared periodically, because interpretation drifts over time.
- **Documented disagreements** — when assessors differ, the reason is recorded. Patterns in disagreement often reveal weak anchors.

> **Key point:** calibration is not an administrative step. A rubric that cannot be applied consistently produces scores that look precise and mean little.

### Structured challenge

The challenge function reviews the scores with the evidence grades beside them. Its questions are concrete: which evidence supports this score, which evidence would change it, and what happens to the workflow if the score is wrong. A score that rests on asserted evidence in a high-risk workflow should be refused, not discussed. Challenge is also the place where conflicts of interest are dealt with openly.

**Figure 3.** How a score passes through challenge before a decision is recorded.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    C1["Score and evidence grade<br/>submitted"]
    C2{"Is evidence at least observed<br/>for scores above the midpoint?"}
    C3{"Is the workflow high-risk<br/>or subject to a gate?"}
    R1["Return score with a<br/>request for evidence"]
    C4["Specialist review<br/>required"]
    C5["Challenge panel reviews<br/>and records reasons"]
    D["Decision recorded<br/>with challenge notes"]

    C1 ==> C2
    C2 -- "no" --> R1
    C2 == "yes" ==> C3
    C3 -- "yes" --> C4
    C3 -- "no" --> C5
    R1 -.-> C1
    C4 ==> D
    C5 ==> D

    class C1 key
    class C2,C3 accent
    class R1 caution
    class C4,C5 detail
    class D good
```

---

## Process and Governance

The assessment must be run as a governed process, with records that can be inspected later.

- **Decision rights** — who may approve a pilot, who may accept a risk, and who may overrule a score. These should be written before the first assessment.
- **Records** — every score, its evidence and grade, the assessor pair, the challenge comments and the decision are retained together.
- **Appeal** — workflow owners can contest a score with new evidence, and the contest is recorded.
- **Consultation** — staff affected by a workflow change may have consultation rights under employment law or collective agreements, depending on the jurisdiction. The assessment should identify these obligations and involve the relevant advisers early.
- **Re-assessment triggers** — a change of policy, system, data source, vendor or regulatory position reopens the affected scores.

**Figure 4.** Portfolio decision flow from scored workflows to pilot, remediation or deferral.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    G{"Any gate failed?"}
    W{"Weighted score and<br/>evidence grade adequate?"}
    B{"Dominant weakness<br/>remediable in one cycle?"}
    P["Pilot with guardrails<br/>and named owner"]
    R["Remediate the weakest<br/>criterion, then re-assess"]
    D["Defer, and record<br/>the reason"]
    X["Stop or redesign;<br/>escalate to sponsor"]

    G -- "yes" --> X
    G -- "no" --> W
    W -- "yes" --> P
    W -- "no" --> B
    B -- "yes" --> R
    B -- "no" --> D

    class G,W,B key
    class P good
    class R accent
    class D detail
    class X caution
```

---

## Reporting Results

A portfolio report serves its sponsor best when it shows structure rather than a league table.

- **Profiles, not totals** — each workflow shown with its criterion scores and evidence grades.
- **Distribution by unit** — the spread of scores within each business unit, since an average can hide a unit that has a few excellent and many poor workflows.
- **Gate failures listed separately** — they are not trade-offs.
- **"Not ready" as a valid outcome** — a report that never returns a negative result is not measuring readiness.
- **Readiness kept separate from attractiveness** — a valuable workflow may be unready, and an easy workflow may be worth little; the decision should weigh both explicitly.

Workflow owners need feedback as well as decisions. The most useful feedback names the evidence that would raise each score. This turns the assessment into a plan rather than a verdict.

---

## Avoiding the Characteristic Failures

Enterprise assessments fail in recognisable ways, and each has a design countermeasure.

- **Self-report inflation.** Require evidence grades and a challenge function.
- **Scores treated as targets.** Once units are judged by their readiness scores, they have an incentive to raise the scores by changing the paperwork rather than the workflows. The general tendency for measures used as targets to distort is well documented across fields; countermeasures include reporting the evidence beside each score and tracking outcomes.
- **One rubric for unlike workflows.** A rubric designed for back-office processing can mis-score a clinical or safety-critical workflow. Use risk tiers to decide which rubric and which gates apply.
- **A single snapshot.** Readiness changes as data, staff and tools change. A one-off assessment decays quickly.
- **Neglect of people.** Skills, trust and workload are often the binding constraints, and they are seldom measured with the same rigour as systems.
- **False precision.** A total to two decimal places suggests a measurement the rubric cannot provide. Report ranges or grades where the evidence is thin.
- **No validation.** An assessment that predicts nothing should be redesigned.

---

## Validating the Assessment Itself

The assessment's central claim is that high scores predict successful pilots and low scores predict difficulty. That claim must be tested, and the test requires discipline.

1. **Record predictions before pilots start.** Each approved pilot's score profile and expected outcome are written down with the date.
2. **Measure outcomes against the baseline** that the pilot used, under the definitions agreed in advance.
3. **Compare predicted and observed outcomes** across the portfolio, not only for the best cases.
4. **Revise the rubric** where the anchors failed to separate successful from unsuccessful pilots, and record each revision with its date and reason.
5. **Repeat** at a fixed interval, so that the assessment's validity is itself monitored.

**Figure 5.** Back-testing the assessment against pilot outcomes.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    P["Scores and predicted<br/>outcomes recorded"]
    O["Pilot run against<br/>agreed baseline"]
    C{"Did high scores predict<br/>better outcomes?"}
    K["Rubric anchors<br/>are validated"]
    V["Revise anchors or<br/>weights, with reasons"]
    N["Next assessment cycle<br/>uses revised rubric"]

    P ==> O ==> C
    C == "yes" ==> K
    C -- "no" --> V
    K ==> N
    V ==> N
    N -.-> P

    class P key
    class O detail
    class C accent
    class K good
    class V caution
    class N core
```

---

## Case Study (Illustrative): Rebuilding a Readiness Assessment

- **Situation:** a regional group of building societies asked its nine business units to score their own workflows for AI readiness. Eighty-four workflows were scored, and most were rated highly (illustrative figures: 68 "ready" or "ready with minor work").
- **Problem:** five pilots were approved from the highest scores. Three stalled within six months, due to data inconsistencies that had not been examined and to a regulatory question that had not been raised.
- **Diagnosis:**
  1. The scores had no evidence grades, so an owner's belief was indistinguishable from a documented or measured fact.
  2. The criteria had no anchors, so "data quality" meant something different in each unit.
  3. There was no challenge function, and owners scored their own workflows.
  4. Risk was one criterion among six, so a high-risk workflow could score well overall.
- **Actions:**
  1. The sponsor fixed three decisions for the assessment: pilot funding, risk tiering and capability building.
  2. Criteria were anchored, with evidence grades attached to each score.
  3. Risk became a gate, with a named risk specialist scoring it.
  4. Thirty workflows were double-scored by pairs of assessors who had first calibrated on five. Agreement was low on two criteria at first; the anchors for those criteria were rewritten and the exercise repeated (illustrative figures).
  5. An independent challenge panel reviewed every score above the middle of the scale.
  6. Predicted outcomes for each pilot were recorded before the pilot began.
- **Result:** twenty-three workflows were approved for pilots, and the rest were deferred or remediated with named criteria to improve. After twelve months, the revised scores separated successful from stalled pilots more clearly than the original self-scores had (illustrative figures; the evaluation was internal and small).
- **Side effects and caveats:** the rebuild took five months, and two business units felt that their earlier positions had been undermined. Several owners disagreed with challenge decisions and used the appeal route. The group's sample of pilots was too small to support strong claims about validity.
- **Lesson:** an assessment should be designed around the decisions it serves, scored on evidence, and checked against outcomes. Confidence is not readiness.

---

## Common Errors in Enterprise Design

- **Building the instrument before the decision.** The rubric then measures what is easy rather than what matters.
- **Mixing levels.** Organisation-level capability and workflow-level readiness are different constructs; scoring them on one scale confuses both.
- **Overlong criteria lists.** Every additional criterion adds assessor burden and reduces calibration quality.
- **Weak ownership of the rubric.** If no one owns the anchors, they drift.
- **Publishing league tables.** Units then compete for scores rather than for outcomes.

---

## Open Questions

- **Do readiness scores predict pilot success?**
  - Published evidence testing this across organisations is limited; the answer is likely to depend on the rubric and the sector.
- **How should value be estimated before a pilot?**
  - Expected value depends on baselines, which may be unavailable. Estimates are often optimistic, and their error is rarely recorded.
- **How should general-purpose AI tools be assessed?**
  - A tool that appears in many workflows does not fit a workflow-by-workflow design. Whether such tools need a separate assessment layer is unresolved.
- **How should workforce effects be measured in readiness?**
  - Skills and acceptance are measurable in principle, but the link between them and pilot outcomes is not well established.
- **How often should an assessment be repeated?**
  - The rate of change in data, tools and regulation varies, and no general interval is validated.

---

## Summary

- An enterprise readiness assessment is a **governed, repeatable programme** that examines a defined population of workflows against stated criteria using graded evidence.
- Design begins with the **decisions** it serves: portfolio prioritisation, risk tiering, capability building and monitoring.
- Assessment has **layers**: organisation, portfolio and workflow, each with its own question, unit and evidence.
- **Anchored rubrics** tie each score to observable evidence; **evidence grades** (asserted, documented, observed, measured, verified) limit optimism.
- **Gates** handle non-negotiable risks and missing owners; they are not weighted and cannot be compensated by strong scores elsewhere.
- **Calibration** and agreement statistics show whether the rubric works as an instrument.
- **Owners should not be the only scorers**; a challenge function and documented decision rights protect the process.
- **NIST AI RMF 1.0** (GOVERN, MAP, MEASURE, MANAGE) and **ISO/IEC 42001:2023** are useful design frames; neither certifies a readiness score.
- The assessment's own **validity** must be tested by recording predictions, measuring outcomes and revising the rubric with reasons.

---

## Self-Check

1. Write a one-sentence definition of an enterprise-wide AI workflow readiness assessment and identify its three essential features.
2. Name four decisions that an enterprise assessment might inform, and explain how the design would differ for each.
3. Why is a census of every workflow often impractical, and what should a sampling plan state?
4. Describe the four functions of the NIST AI RMF 1.0 and where a readiness assessment fits among them.
5. What does ISO/IEC 42001:2023 specify, and what does it not do?
6. Explain the difference between an asserted score and an observed score, and give an example of each for a data-quality criterion.
7. Why should gates not be weighted?
8. Using the worked example, compute the weighted score if complexity were scored 4 instead of 2. Does the result change the gate outcome?
9. What is calibration, and why is high self-assessed agreement not enough to show that a rubric works?
10. What questions should a challenge function ask of each score?
11. Why is it a problem when a readiness score becomes a target for business units?
12. Describe a rubric design that would be appropriate for clinical or safety-critical workflows, and one that would be appropriate for low-risk back-office processing.
13. Explain the steps of back-testing an enterprise assessment against pilot outcomes.
14. An assessment ranks a workflow highly, and its pilot stalls because of a regulatory constraint not in the rubric. What should the organisation change?

### Answer Key

1. An enterprise-wide AI workflow readiness assessment is a governed, repeatable programme that examines a defined population of workflows against stated criteria, using graded evidence, to inform decisions. Its essential features are the defined population, the stated criteria and the evidence rules, plus governance and monitoring.
2. Portfolio prioritisation (needs comparable scores and a view of benefit), risk tiering (needs criteria that can trigger gates), capability building (needs gap analysis), and monitoring (needs stable definitions over time). Each changes the criteria, granularity and presentation.
3. A census is impractical when the population is large and assessment is costly. A sampling plan should state its strata, selection method, size, and the workflows excluded and why.
4. GOVERN sets policies, accountability and culture across the others. MAP establishes context and risks. MEASURE assesses risks with tools and methods. MANAGE allocates resources to treat them. A readiness assessment sits in MAP for context and risk and in MEASURE for evidence, with GOVERN providing decision rights.
5. It specifies requirements for establishing, implementing, maintaining and continually improving an AI management system. It does not prescribe a readiness score for individual workflows, and it does not guarantee that a system is safe or effective; certification is voluntary.
6. An asserted score rests on an owner's statement, for example "our data are clean". An observed score rests on an assessor having seen the data processes working or traced cases, for example "an assessor traced ten records and found 8 with consistent identifiers across systems" (illustrative).
7. A gate represents a condition that must be satisfied regardless of other criteria. A weight would allow strong scores elsewhere to compensate for a failed gate, which defeats the purpose.
8. The weighted sum becomes 3.05 + (2 × 0.20) = 3.05 + 0.40 = 3.45. The gate outcome does not change, since the gates concern risk, ownership and monitoring rather than complexity.
9. Calibration is the process of making assessors apply the rubric consistently. Self-assessed agreement is not enough because assessors who share a view can agree while being wrong, and agreement does not show that the anchors separate good from poor workflows.
10. Which evidence supports this score and at what grade? Which evidence would change it? What happens to the workflow if the score is wrong? Is the workflow high-risk, and has the score been graded accordingly?
11. Units then have an incentive to change the appearance of the workflow or the paperwork rather than the workflow itself, and the scores lose their value as measures.
12. Clinical or safety-critical workflows need anchors tied to harm severity and reversibility, risk gates, mandatory independent challenge and stricter evidence grades. Low-risk back-office processing can use a lighter rubric with fewer criteria and an owner-led review, with challenge sampled rather than complete.
13. Record the predictions and the scores before the pilot, measure the outcomes against the agreed baseline, compare predicted and observed outcomes across the portfolio, revise the anchors or weights where they failed, document the reasons, and repeat at a fixed interval.
14. The organisation should add the regulatory constraint as a criterion or gate, with a named specialist to score it, and review the other workflows that might share the same constraint. It should also record the failure in the validation process so that the revision is traceable.

---

## Glossary

| Term | Meaning |
|---|---|
| Anchored rubric | A scoring guide in which each score is tied to a description of observable evidence. |
| Asserted evidence | A claim made by an owner without supporting records. |
| Calibration | Exercises to make assessors apply a rubric consistently. |
| Census | An assessment of every workflow in the population. |
| Challenge function | An independent reviewer who examines scores before decisions are taken. |
| Cohen's kappa | An agreement statistic that corrects for agreement expected by chance. |
| Evidence grade | A label stating how a score was obtained: asserted, documented, observed, measured or verified. |
| Gate | A criterion that stops progress regardless of other scores. |
| GOVERN, MAP, MEASURE, MANAGE | The four functions of the NIST AI Risk Management Framework 1.0. |
| ISO/IEC 42001 | A voluntary standard specifying requirements for an AI management system. |
| Readiness assessment | An examination of whether a workflow or organisation can support a specific AI role. |
| Back-testing | Comparing recorded predictions with subsequent outcomes to test a method. |
| Sampling plan | A documented method for selecting which workflows are assessed, with its strata and size. |
| Weighted score | A combined score in which each criterion contributes according to its assigned weight. |
