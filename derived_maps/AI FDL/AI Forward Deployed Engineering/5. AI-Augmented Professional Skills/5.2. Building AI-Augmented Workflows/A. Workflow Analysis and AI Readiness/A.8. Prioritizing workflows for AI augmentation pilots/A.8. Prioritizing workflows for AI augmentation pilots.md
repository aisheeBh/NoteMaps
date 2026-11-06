# A.8. Prioritizing workflows for AI augmentation pilots

A professional services firm has thirty candidate workflows for AI augmentation, a budget for three pilots and a board that expects results within a year.

Every department champions its own proposal.

The most visible proposals are the ones that have the most enthusiastic sponsors. Without a method, the firm will choose the workflows that are loudest rather than those where a pilot can teach the firm the most and deliver a measurable gain. Prioritisation is the discipline of turning a long list of possibilities into a short list of pilots that are worth running, with clear reasons for each choice.

> **Definition — Pilot:** a bounded trial of a changed workflow, with defined scope, a set period, agreed measures and a decision at the end about whether to stop, extend or scale.

> **Definition — Prioritisation:** the ordering of candidate workflows by explicit criteria, so that limited time, money and attention go to the options with the best expected return.

**Why the definition matters**

- Pilots consume scarce capacity: people, data access, review time and management attention.
- A pilot that is badly chosen can fail for reasons unrelated to AI, and the failure then discourages later attempts.
- A well-chosen pilot produces evidence that the organisation can use to decide what comes next.

---

## What a Good Pilot Candidate Looks Like

A candidate workflow is worth piloting when several conditions hold at once. No single criterion decides the question.

- **Value** — the gain, if the pilot succeeds, is large enough to matter.
  - Value can be time released, quality improved, error reduced, revenue protected, or risk lowered.
  - The gain must be measurable in the workflow's own terms, not only as a general feeling of improvement.
- **Frequency** — the workflow runs often enough for the gain to accumulate and for the pilot to produce enough cases to judge.
  - A monthly task produces few observations in a quarter; a daily task produces many.
- **Feasibility** — the task can be done by AI with acceptable accuracy and checking cost.
  - It asks whether the work suits AI at all; here it is one input to the score, not the whole decision.
- **Readiness of the surroundings** — the inputs, approvals and systems the workflow depends on are stable enough for the pilot to be fair.
  - A pilot run inside an unstable process tests the process, not the AI.
- **Sponsorship and willingness** — people who do the work are prepared to try the change and to report honestly on it.
- **Risk and reversibility** — the consequences of a poor result can be contained and the old method can be restored quickly.
- **Learning value** — the pilot will answer a question the organisation needs answered, such as how to check outputs or how to measure time saved.

> **Key point:** the best pilot is seldom the most impressive one. It is the one whose result would change a decision, and whose failure would teach something.

---

## Minimum Gates

Gates are yes-or-no tests applied before any scoring. They remove candidates that cannot yield a fair pilot, however attractive their scores might be.

- **Measurable value** — the workflow already produces a measure that would show a gain, or one can be created before the pilot.
  - A proposal whose benefit can only be described as "better client experience" fails this gate until a measure is agreed.
- **Accessible data** — the data the pilot needs can be reached within the firm's controls, in a timely way.
  - A candidate that depends on a system nobody is permitted to query is set aside, not scored.
- **Reversibility** — the old method can be restored quickly if the pilot fails.
  - A workflow that would be hard to unwind, because its outputs are irreversible or external, needs a stronger case before it is considered.
- **Named owner** — someone accountable for the workflow has agreed to take part.

> **Remember:** a candidate that fails a gate is not rejected for good. It becomes a prerequisite project, and it can return to the list when the gate is met.

## Scoring Methods

Scoring turns judgements into a comparable list. It does not remove judgement; it makes the judgement explicit and open to challenge.

- **Impact–effort matrix** — each candidate is placed by its expected impact and the effort needed to pilot it.
  - Strength: quick and visual.
  - Weakness: impact and effort are often estimated loosely, and the matrix hides how confident the estimates are.
- **Weighted criteria scoring** — each criterion receives a weight, each candidate a score on each criterion, and the weighted total ranks the candidates.
  - Strength: makes the weights visible, so that the organisation can debate them.
  - Weakness: the result depends heavily on weights chosen before the scores are known.
- **RICE scoring** — a formula with four factors: reach, impact, confidence and effort.
  - It is commonly credited to the software company Intercom; accounts of its origin and date vary, so cite it as a commonly used product-management method.

> **Formula — RICE score:** (Reach × Impact × Confidence) ÷ Effort. Reach is the number of people or cases affected in a period; impact is the size of the gain per case on an agreed scale; confidence is the team's estimate of how reliable the other inputs are, expressed as a fraction; effort is the work needed, in agreed units such as person-weeks.

Each method has a trade-off between simplicity and fidelity to the decision.

| Method | Makes uncertainty visible? | Suitable when | Main risk |
|---|---|---|---|
| Impact–effort matrix | Weakly | Few candidates; quick debate | Estimates are treated as facts |
| Weighted criteria | Through weights and scores | Several stakeholders with different priorities | Weights are tuned to favour a preferred option |
| RICE | Through the confidence factor | Many candidates with comparable data | Reach and impact are guessed from enthusiasm |

> **Watch out:** every scoring method can be gamed by the team that proposes the workflow. Ask the team that does the work, and the team that will check the output, to score the same candidates independently before comparing.

**Figure 1.** From the full list of candidate workflows to a short list of pilots.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000

    L["Long list of candidate workflows"]
    G1{"Pass minimum gates?<br/>measurable value, data access,<br/>reversible if it fails"}
    X1["Set aside or revisit<br/>after prerequisites"]
    S["Score independently by<br/>doers, checkers and sponsors"]
    R["Rank by agreed method<br/>and examine disagreements"]
    P["Short list with stated<br/>reasons for each choice"]
    Q{"Portfolio balanced?<br/>quick wins, bets and learning"}
    F["Pilot portfolio of two or three"]

    L ==> G1
    G1 == "yes" ==> S
    G1 -- "no" --> X1
    S ==> R ==> P ==> Q
    Q == "yes" ==> F
    Q -- "no" --> P

    class L detail
    class G1,Q key
    class S,R core
    class P good
    class F good
    class X1 caution
```

---

## Measuring Value Before the Pilot

- A pilot can only show a gain if the workflow's performance before the pilot is known.
  - Without a baseline, every later result is compared with memory, which tends to flatter whatever changed last.
- Choose measures that the workflow already produces, where possible, such as cycle times, error counts, rework and returned items.
- Estimate the cost of checking alongside the time saved, because the net benefit is the gain after checking.
- Record the time of the people who will run the pilot, including training and the review of outputs.
- Agree, before the pilot starts, what counts as a success and what counts as a failure.

> **Remember:** the success criteria must be fixed before the first output is produced. A criterion written after the result is a rationalisation.

### Reach and frequency

- Reach determines how much a successful pilot is worth if it scales.
  - A workflow run ten times a year offers little, even if each run saves a day.
- Reach should count the cases a pilot can actually cover in its period, not the whole theoretical population.
- Frequency also determines learning speed: a frequent workflow produces enough cases for a result in weeks, a rare one may need months.

### Impact and confidence

- Impact should be estimated for the gain per case in measured terms, and separately for the risk.
- Confidence should reflect the evidence, not the enthusiasm.
  - An estimate supported by a sample of cases deserves more confidence than one supported by a sponsor's experience.
- A high-impact estimate with low confidence is a candidate for a small, cheap test that improves the confidence before a full pilot is funded.

---

## Worked Example: Scoring Four Candidates

A team scores four candidates with the RICE formula. Reach is measured as cases per quarter that a pilot could cover; impact is the expected gain per case on a scale from 0.25 to 3; confidence is a fraction; effort is person-weeks for the pilot.

| Candidate | Reach | Impact | Confidence | Effort | RICE score |
|---|---|---|---|---|---|
| Invoice matching against purchase orders | 1,200 | 1.0 | 0.8 | 4 | 240 |
| Summaries of client calls for account teams | 300 | 2.0 | 0.5 | 3 | 100 |
| Draft board commentary on forecast changes | 40 | 3.0 | 0.4 | 6 | 8 |
| Drafting of routine internal policy updates | 60 | 0.5 | 0.9 | 2 | 13.5 |

*Illustrative figures.* The calculation for the first row is (1,200 × 1.0 × 0.8) ÷ 4 = 240.

1. **Read the ranking with care.** The invoice matching candidate ranks first largely because its reach is high. Its impact per case is modest, and its checks are simple.
2. **Examine the middle candidates.** The client-call summaries have a high impact per case but low confidence; a short sample of calls, reviewed by account leads, would sharpen the estimate before a pilot is funded.
3. **Question the low-scoring candidate.** Board commentary has the largest impact per case, but its reach is small and its confidence is low. It is better handled as a bounded learning exercise than a scaled pilot.
4. **Check the method.** If the team changed the effort estimate for one candidate after seeing the scores, the ranking is no longer evidence.

> **Watch out:** a formula produces a number that looks precise. The inputs are estimates, and the ranking is only as good as the least reliable of them.

**Figure 2.** The four candidates placed by value and ease of verification (schematic placement; illustrative).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
quadrantChart
    title Candidates by expected value and feasibility
    x-axis Hard to pilot --> Easy to pilot
    y-axis Low expected value --> High expected value
    quadrant-1 Pilot first
    quadrant-2 Estimate or bound before piloting
    quadrant-3 Defer
    quadrant-4 Pilot as a cheap test
    Invoice matching: [0.82, 0.58]
    Client call summaries: [0.42, 0.74]
    Board commentary: [0.20, 0.86]
    Policy updates: [0.78, 0.22]
```

---

## Designing the Pilot

A pilot is a small experiment in a real workflow. Its design determines whether the result can be trusted.

1. **Bound the scope.** State which cases, teams and steps are included, and which are excluded.
2. **Set the period.** A fixed time box, long enough to produce enough cases and to include a delayed check on quality.
3. **Name the owner.** One accountable person owns the result, the decisions and the stopping rule.
4. **Define the comparison.** Use a comparison group, or a before-and-after measure with the baseline described above, and say which is used.
5. **Specify the checks.** Decide how outputs are checked, by whom, on what sample, and how errors are recorded.
6. **Fix the success and kill criteria.** Success means the agreed gain with accuracy at or above an agreed level. A kill criterion is a result that stops the pilot early, such as a serious error in a high-consequence case.
7. **Plan the data governance.** Confirm what information the tool may see, where it is stored and who may access the outputs.
8. **Schedule reviews.** Hold short reviews at intervals, to catch problems early and to record what is learned.

**Figure 3.** The stages of a pilot, with decision points that allow it to stop, extend or scale.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    B["Baseline measured<br/>before any change"]
    T["Trial with bounded scope<br/>and checked outputs"]
    D1{"Checkpoint:<br/>kill criterion met?"}
    E["Evaluate against<br/>success criteria"]
    D2{"Success criteria<br/>met after the period?"}
    SC["Scale in stages<br/>with monitoring"]
    EX["Extend or redesign<br/>for a second trial"]
    ST["Stop and record<br/>what was learned"]

    B ==> T ==> D1
    D1 -- "no" --> E
    D1 -- "yes" --> ST
    E ==> D2
    D2 == "yes" ==> SC
    D2 -- "partly" --> EX
    D2 -- "no" --> ST

    class B key
    class T core
    class D1,D2 accent
    class E key
    class SC good
    class EX accent
    class ST caution
```

> **Key point:** a pilot that cannot be stopped is not a pilot. Agree the stopping rule before the trial starts, and honour it.

---

## From Pilot to Scale

A successful pilot does not guarantee a successful rollout. The conditions of the pilot are usually more favourable than those of the wider organisation.

- **Selection** — pilot teams are often the most motivated, best supported and most skilled.
- **Attention** — people may change how they work because they know they are observed, a pattern called the Hawthorne effect after studies at Western Electric's Hawthorne Works.
  - The original findings are now widely doubted, so treat attention as a possible cause of early gains to control for, not as a proven one.
- **Integration** — at scale, the workflow meets legacy systems, different data and other teams.
- **Ownership** — a pilot has a sponsor; a rollout needs a permanent owner and budget.
- **Unmeasured costs** — checking time, training, support and rework often appear only at scale.

**Figure 4.** The conditions of a pilot compared with the conditions of a full rollout.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    subgraph PIL["Pilot conditions"]
        P1["Motivated, selected team"]
        P2["Close attention<br/>from the project"]
        P3["Bounded scope<br/>and clean data"]
    end
    subgraph ROLL["Full rollout conditions"]
        R1["Whole workforce,<br/>including sceptics"]
        R2["Routine attention<br/>and competing priorities"]
        R3["Legacy systems,<br/>mixed data, other teams"]
        R4["Permanent owner<br/>and budget needed"]
    end
    P1 -.-> R1
    P2 -.-> R2
    P3 -.-> R3
    P3 -.-> R4

    class P1,P2,P3 key
    class R1,R2 detail
    class R3,R4 caution
```

> **Caution (contested):** a 2025 report attributed to MIT researchers, as described in secondary coverage, claimed that most enterprise generative-AI pilots produced no measurable return. Its method and sample have been questioned, so treat the claim as unverified.

> **Watch out:** headline percentages about AI success or failure are often repeated without their method. Ask what was counted, over what period and against what baseline before using any such figure to justify a decision.

---

## Building a Balanced Portfolio

- **Quick wins** — low effort, modest impact, and a short time to a result.
  - They build confidence and show that the change is feasible, but they seldom change how the organisation works.
- **Strategic bets** — higher effort, uncertain confidence, and a potentially large effect on value.
  - They need longer time boxes and clear sponsorship, and their failures can be expensive.
- **Learning pilots** — chosen for what they will teach, such as how to check outputs or how staff respond to a change.
  - Their value is in the knowledge they produce, which later pilots can use.

A portfolio made only of quick wins teaches little about difficult workflows. A portfolio made only of strategic bets risks an expensive run of failures with no visible gain. Two or three pilots, with a mix of these types, usually balance evidence and risk better than a single large trial.

> **In practice:** the most useful pilot is often one whose expected result is modest but whose measures are excellent. It shows the organisation how to measure, and that skill transfers to the larger candidates.

**Figure 5.** The three types of pilot in a portfolio, with the return each offers and the risk each carries.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    PF["Pilot portfolio<br/>two or three pilots"]
    QW["Quick win<br/>low effort, short time<br/>to a result"]
    SB["Strategic bet<br/>high effort, large possible value"]
    LP["Learning pilot<br/>chosen for what it teaches"]
    RQ["Return: confidence and<br/>proof of feasibility"]
    RS["Return: potentially large<br/>change in how work runs"]
    RL["Return: method and skills<br/>for later pilots"]
    RK1["Risk: teaches little<br/>about hard workflows"]
    RK2["Risk: expensive failure<br/>with no visible gain"]
    RK3["Risk: result is modest<br/>and must be used"]

    PF ==> QW
    PF ==> SB
    PF ==> LP
    QW -.-> RQ
    SB -.-> RS
    LP -.-> RL
    QW -.-> RK1
    SB -.-> RK2
    LP -.-> RK3

    class PF core
    class QW,SB,LP key
    class RQ,RL good
    class RS accent
    class RK1,RK2,RK3 caution
```

---

## Case study (illustrative): choosing three pilots from thirty

- **Situation:** a professional services firm with around thirty proposed workflows and a budget for three pilots, under pressure to show results within a year.
- **Problem:** the first shortlist was made of the proposals with the most senior sponsors; two of them had weak data access and one involved client-facing judgement that the partners wanted to keep.
- **Diagnosis:**
  - sponsorship was strong but measurement was weak;
  - no candidate had a baseline;
  - the frequency of several proposals was low, so they could not produce results within a year.
- **Actions:**
  1. The team applied minimum gates: measurable value, accessible data and reversibility.
  2. Doers, checkers and sponsors scored the surviving candidates independently, and the team compared the disagreements.
  3. Three pilots were chosen: a high-frequency invoice-matching workflow (quick win), a client-call summary process with a sampled check (learning pilot), and a proposal-drafting workflow with partner review (strategic bet).
  4. Baselines were measured for four weeks before any change.
  5. Each pilot had an owner, a kill criterion, a sampling plan and a review date.
- **Result (illustrative):** the invoice pilot reached its success criteria within the period; the call-summary pilot showed the value of a sampled check and changed the accuracy threshold for the next stage; the proposal pilot was extended for a second period with a redesigned review step.
- **Side effects / caveats:** two sponsors were disappointed that their proposals were deferred, and the firm had to explain its reasons openly to keep them engaged.
- **Lesson:** the choice of pilots decided what the organisation could learn; the gates and independent scoring protected that choice from the loudest proposals.

---

## Common Errors in Prioritisation

- **Choosing by visibility** — the most senior or most public proposal is taken first.
  - Remedy: apply explicit criteria and independent scoring.
- **Scoring after the answer is known** — the weights or scores are adjusted to suit a preferred option.
  - Remedy: fix the method and its inputs before the candidates are compared.
- **Ignoring confidence** — a large estimated impact with weak evidence is treated as certain.
  - Remedy: report confidence alongside the score and test the weakest input.
- **Running too many pilots** — attention is spread so thinly that none is properly measured.
  - Remedy: keep the portfolio small enough for each pilot to have an owner and a review.
- **Declaring success without a baseline** — the result cannot be compared with anything.
  - Remedy: measure the baseline first, however briefly.

---

## Open Questions

- **Which scoring method gives the most reliable decisions for AI pilots?**
  - Methods are widely used; comparative evidence on their accuracy in this setting is limited.
- **How long should a pilot run to predict scaled performance?**
  - The answer depends on frequency, variability and the cost of checking, and no general rule is agreed.
- **Do early pilots bias organisations towards easy tasks?**
  - Plausibly, but the size of this effect is not established.
- **Are the figures reported for AI success and failure in the market reliable enough to inform decisions?**
  - Several headline figures have been contested on method; better measurement is still needed.

---

## Summary

- **Prioritisation** orders candidate workflows by explicit criteria so that scarce capacity goes to the most valuable and most informative pilots.
- A good candidate has measurable **value**, sufficient **frequency**, workable **feasibility**, stable surroundings, willing people, containable **risk** and **learning value**.
- Scoring methods — impact–effort matrices, weighted criteria and **RICE** (reach, impact, confidence, effort) — make judgement explicit; each has risks that must be managed.
- Measure a **baseline** before the pilot, and fix success and kill criteria in advance.
- A pilot needs a bounded scope, a set period, a named owner, a comparison, checking, data governance and scheduled reviews.
- Pilot conditions are usually more favourable than conditions at scale; **integration**, **ownership** and unmeasured costs appear later.
- Headline claims about AI pilot failure are **contested** on method and should not be used as established rates.
- A balanced **portfolio** mixes quick wins, strategic bets and learning pilots.

---

## Self-Check

1. Define prioritisation and explain why it is needed when many workflows are proposed.
2. List four criteria for a good pilot candidate and explain why each matters.
3. Why is a high-value candidate sometimes a poor first pilot?
4. Compare impact–effort matrices and weighted criteria scoring, with one strength and one weakness each.
5. Write the RICE formula and explain each factor.
6. Why does a low-confidence estimate deserve a cheap test before a full pilot?
7. In the worked example, why does the invoice candidate rank first, and what would you check before accepting that ranking?
8. What must be measured before a pilot starts, and why?
9. Describe the elements of a pilot design that make the result trustworthy.
10. Distinguish a kill criterion from a success criterion, with an example of each.
11. Explain three reasons why results at pilot scale may not hold at full scale.
12. Why is the 2025 claim about enterprise AI pilot returns described as contested, and what should a reader ask before relying on it?
13. Describe the three types of pilot in a balanced portfolio and the risk of having only one type.
14. A sponsor insists that their proposal goes first because it is strategically important. How would you respond within a prioritisation method?

### Answer Key

1. Prioritisation orders candidates by explicit criteria so that limited people, data access and attention go to the options with the best expected return. Without it, the most visible or most senior proposals tend to win.
2. Value (the gain must matter and be measurable), frequency (enough cases to accumulate gains and produce results), feasibility (the task can be done with acceptable accuracy and checking cost), readiness of surroundings (a pilot in an unstable process tests the process), and risk or learning value. Each matters because it affects whether a pilot can succeed and what it will teach.
3. It may depend on surroundings that are not ready, carry high consequences if it fails, or be hard to measure. Its failure could also discourage later efforts.
4. The impact–effort matrix is quick and visual, but estimates are often loose. Weighted criteria make the weights visible and debatable, but results depend on weights chosen before scoring.
5. RICE = (Reach × Impact × Confidence) ÷ Effort. Reach is cases or people affected in a period; impact is gain per case on an agreed scale; confidence is the reliability of the estimates as a fraction; effort is the work required.
6. Because the estimate may be wrong, and a small test is cheap relative to the cost of a full pilot built on a mistaken estimate. The test improves the confidence in the score.
7. Its reach is high, so even a modest impact per case gives a high score. Before accepting the ranking, check the reach figure, the impact estimate and whether the checking cost was included.
8. The baseline performance of the workflow on the agreed measures, such as cycle time, errors and rework. Without it, any change is compared with memory, which is unreliable.
9. Bounded scope, a fixed period, a named owner, a comparison group or a baseline comparison, a checking plan with sampling, agreed success and kill criteria, data governance, and scheduled reviews.
10. A success criterion states the result that counts as the pilot working, such as a gain with accuracy above an agreed level. A kill criterion stops the pilot early, such as a serious error in a high-consequence case.
11. Pilot teams are often selected for motivation and skill; the pilot may benefit from observation; integration with other systems and teams only emerges at scale; and checking, training and support costs often appear later.
12. It is contested because critics have questioned the calculation, the sample and the measure of return. A reader should ask what was counted, over what period, against which baseline and with what sample before relying on it.
13. Quick wins build confidence but teach little about difficult work; strategic bets have large potential but may fail expensively; learning pilots generate knowledge for later pilots. A portfolio with only one type either teaches little or risks expensive failure without evidence.
14. Acknowledge the strategic importance and then score the proposal on the same criteria as others. If it ranks lower because its data access or measurement is weak, explain that a pilot without these conditions cannot show a result, and suggest steps that would make it ready.

---

## Glossary

| Term | Meaning |
|---|---|
| Baseline | The measured performance of a workflow before a change, used for comparison. |
| Confidence (RICE) | The reliability of the estimates used in a score, expressed as a fraction. |
| Frequency | How often a workflow runs, which affects how quickly a pilot produces results. |
| Hawthorne effect | A change in performance caused partly by being observed. |
| Impact–effort matrix | A chart placing candidates by expected impact and the effort needed. |
| Kill criterion | A result that stops a pilot early. |
| Pilot | A bounded trial of a changed workflow with agreed measures and a decision at its end. |
| Portfolio | The set of pilots run together, balanced across types of return and risk. |
| Prioritisation | Ordering candidates by explicit criteria to direct limited capacity. |
| Reach (RICE) | The number of people or cases a candidate affects in a period. |
| RICE | A scoring formula: reach, impact, confidence and effort. |
| Success criterion | The agreed result that counts as a pilot working. |
