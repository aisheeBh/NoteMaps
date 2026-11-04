# L.12. Strategic AI Prompting at Enterprise Scale

A global insurer (illustrative), the Corvane Insurance Group, reached a point where its prompt-based work had outgrown its planning. After a year, about 140 prompt-based pilots were running across nine countries.

Eleven had moved into production, and nobody could say how many were duplicates, which depended on a single model provider, or which had been reviewed for the data they used. When the board asked what the company was getting for its effort, the honest answer was a list of activities rather than a view of value and risk.

Enterprise-scale prompting is a question of choosing where to invest, how much error to tolerate and how to avoid depending on any one provider, not only of writing better prompts.

> **Definition — Prompt portfolio:** the set of prompt-based uses that an enterprise funds, governs and measures as one investment set, with each use classified by its estimated value, the consequence of its errors and its dependencies.

**Why it matters**

- Individual prompt decisions add up to a strategy, whether or not one is written down.
- Value is not evenly spread. Some uses repay their cost many times over, and others add review burden without benefit.
- Risk accumulates across uses. An error pattern that is tolerable in one place can be serious in another.
- Dependence on a provider, a dataset or a small group of people is a strategic exposure that appears only when it fails.

> **Key point:** at enterprise scale, the central decision is which uses to pursue, how far to trust them and what to do if they stop working. The wording of any single prompt is a small part of that decision.

---

## From Pilots to a Portfolio

- **Pilots multiply** when every team can start one. Most are small, and few are designed to reach production.
- **Sector context.** McKinsey's June 2023 report estimated that generative AI could add roughly 2.6 to 4.4 trillion US dollars a year across 63 use cases. That is an estimate of potential across the economy. An individual enterprise captures only the part it selects and runs well.
- **Triage** reduces a long list of candidates to a portfolio.

**Figure 1.** Triage of candidate prompt uses by value, consequence of error and dependence.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    A["Candidate prompt use<br/>with a stated business purpose"]
    V{"Is the estimated value<br/>clear and measurable?"}
    R{"Could an error reach a customer,<br/>a regulator or a decision about people?"}
    D{"Does the use depend on one provider,<br/>one dataset or one person?"}
    SC["Scale: fund production<br/>with a named owner"]
    RD["Redesign: add checks,<br/>narrow the scope or split the task"]
    ST["Hold or stop: value unproven<br/>or risk not acceptable"]

    A ==> V
    V -- "no" --> ST
    V -- "yes" --> R
    R -- "yes" --> RD
    R -- "no" --> D
    D -- "yes" --> RD
    D -- "no" --> SC

    class A key
    class V,R,D key
    class SC good
    class RD accent
    class ST caution
```

---

## Plotting the Portfolio

A two-dimensional view is a useful first pass. The vertical axis shows estimated value. The horizontal axis shows the consequence of error, adjusted for how easily the output can be checked. Each position is a judgement and should be recorded with its reasons.

**Figure 2.** Illustrative placements of prompt uses by consequence of error and estimated value.

![Figure 2. Illustrative placements of prompt uses by consequence of error and estimated value (illustrative placements; not measured)](fig-L12-portfolio-plot.svg)

- **Upper left** — high value, low consequence. Scale with light review and a named owner.
- **Upper right** — high value, high consequence. Scale only with independent checks and a documented decision.
- **Lower left** — low value, low consequence. Allow under guidance, without funding.
- **Lower right** — low value, high consequence. Hold or stop.

> **Watch out:** estimated value is often inflated by counting time saved as money earned. Time saved is only valuable if it is redeployed, and the portfolio should record how.

---

## Mapping the Frontier by Task

Whether a use suits prompting depends on the task, not only on the function. A study of consultants is the clearest evidence.

**Study card — Dell'Acqua and colleagues (2023), "Navigating the Jagged Technological Frontier" (Harvard Business School working paper)**

- **Design:** 758 consultants at Boston Consulting Group were randomly assigned to work without AI, with GPT-4, or with GPT-4 plus a prompt-engineering overview. The tasks included some inside and some outside the range where the model performed reliably.
- **Finding:**
  - inside the frontier, consultants using AI completed 12.2% more tasks, 25.1% faster, with higher quality;
  - on a task outside the frontier, consultants using AI were 19% less likely to produce correct solutions.
- **Caveat:** the study covers one kind of professional work and one set of tasks. It shows the pattern, not the boundary for any given organisation.
- **Significance:** the boundary is uneven, so an enterprise must map its uses task by task. A function that is strong on most tasks can still fail on one that matters.

**Figure 3.** Illustrative mapping of tasks by how far they lie within a reliable range, with the level of human involvement each needs.

![Figure 3. Illustrative mapping of tasks by how far they lie within a reliable range, with the level of human involvement each needs (illustrative classification; each organisation must map its own tasks by testing)](fig-L12-frontier-map.svg)

### How to map the frontier

1. List the tasks in each candidate use, not the function's overall job.
2. Test each task on representative cases with the criteria agreed in advance.
3. Record where the output was reliable, where it was not, and why.
4. Assign each task a level of human involvement: light review, testing of each case, or human-led.
5. Re-map when the model, the data or the task changes, because the boundary moves.

> **Remember:** a portfolio should record the boundary, not just the decision. A decision without its boundary cannot be re-checked when things change.

---

## Investment Horizons

- **Near-term uses** have clear value, low dependence and a tested boundary. They are funded to reach production.
- **Medium-term redesigns** change the task or the process so that a use becomes viable, such as splitting a task so that the checkable part is automated.
- **Longer capability bets** build data, evaluation methods or skills that several future uses will need. Their payoff is uncertain and should be funded in a way that allows them to stop.
- A portfolio concentrated in one horizon is fragile. Only near-term uses leave no capability behind. Only long bets leave the business without results to show.

> **Watch out:** a capability bet is easy to justify and hard to stop. Give each one a review date and a stated test of progress.

---

## Dependence on Model Providers

Enterprise dependence takes three forms: on a provider's model, on a provider's data handling and on a provider's continued service.

- **Concentration risk** arises when many uses depend on one model. A change in that model can alter behaviour across the portfolio at once.
- **Portability** depends on how the specification is kept. A prompt tuned for one model often does not behave the same way on another, so portability needs testing rather than assumption.
- **Contract terms** on data use, retention, change notice and exit determine what the enterprise can do if a relationship changes.

**Figure 4.** Options for managing dependence on a model provider.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    P["Specification kept separate<br/>from any one provider"]
    T["Test each use on a second model<br/>before it is needed"]
    C{"Is the use concentrated<br/>on one provider?"}
    K["Keep a documented fallback<br/>and a tested exit route"]
    N["Contract terms on data,<br/>retention and change notice"]
    OK["Accept the concentration<br/>with a named review date"]

    P ==> C
    C -- "yes" --> T
    T ==> K
    C -- "no" --> OK
    K ==> N
    N -.-> OK

    class P key
    class C key
    class T detail
    class K accent
    class N good
    class OK core
```

> **Watch out:** a multi-provider design is not automatically safer. Two providers that each need separate testing and maintenance can cost more than one well-managed relationship, so the decision should be made use by use.

---

## From Pilot to Production

A use reaches production only when it has an owner, evidence and a way to be run and monitored. The gates below make that explicit.

1. **Value case** — the estimated benefit, the measure that will show it, and the cost of running the use.
2. **Evaluation** — results on representative cases, with the criteria agreed before testing.
3. **Risk review** — the consequence of error, the data classes involved and the controls.
4. **Operational ownership** — a named owner and a team that runs the use day to day.
5. **Monitoring and change control** — how outputs are sampled, how model changes are tested and who may stop the use.

**Figure 5.** Stage gates from a pilot to a production use.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    G1["Gate 1<br/>value case"]
    G2["Gate 2<br/>evaluation"]
    G3["Gate 3<br/>risk review"]
    G4["Gate 4<br/>operational owner"]
    G5["Gate 5<br/>monitoring and change control"]
    LIVE["Production use<br/>reviewed on a schedule"]
    HOLD["Held for rework<br/>or stopped"]

    G1 ==> G2 ==> G3 ==> G4 ==> G5 ==> LIVE
    G2 -- "fails" --> HOLD
    G3 -- "fails" --> HOLD
    LIVE -. "model or data change" .-> G2

    class G1,G2,G3,G4,G5 key
    class LIVE good
    class HOLD caution
```

> **Key point:** the costs that are missed most often are not the build cost. They are review time, monitoring, re-testing after a model change and the handling of incidents.

---

## Risk Appetite

Risk appetite is the amount of error an enterprise is prepared to accept for a class of use. It should be stated, because otherwise each team decides for itself.

- **Stating it** — in terms the business can act on, such as "no unreviewed output may reach a customer on a decision about money" rather than "AI must be safe".
- **Differentiating it** — internal brainstorming, customer letters and decisions about people carry different consequences and need different tolerances.
- **Using a framework** — the NIST AI 600-1 Generative AI Profile, published in July 2024, is a voluntary companion to the AI Risk Management Framework. It organises action around four functions: Govern, Map, Measure and Manage.
  - **Govern** sets the policies and accountability.
  - **Map** identifies the contexts and risks of each use.
  - **Measure** assesses how well risks are controlled.
  - **Manage** acts on the results.

**Study card — Magesh and colleagues (2024), "Hallucination-Free? Assessing the Reliability of Leading AI Legal Research Tools"**

- **Design:** researchers from Stanford tested leading AI legal research products from 2024 on legal questions.
- **Finding:** the two leading products hallucinated between 17% and 33% of the time in the tests, and the authors found that vendors' hallucination-free claims were overstated.
- **Significance:** an enterprise should verify a product's reliability in its own tasks and not rely on marketing claims.

**Study card — Mata v. Avianca, Inc. (S.D.N.Y., 22 June 2023)**

- **Event:** lawyers filed a court brief that cited non-existent cases generated by ChatGPT.
- **Finding:** the judge, P. Kevin Castel, found subjective bad faith under Federal Rule of Civil Procedure 11 and imposed sanctions.
- **Significance:** an unmapped risk becomes a legal and reputational exposure. The people who filed the work were held responsible for it.

**Study card — Moffatt v. Air Canada (2024 BCCRT 149, tribunal decision of 14 February 2024)**

- **Event:** a customer relied on wrong advice from the airline's website chatbot.
- **Finding:** the British Columbia Civil Resolution Tribunal held the airline liable for the information its chatbot gave.
- **Significance:** an enterprise cannot separate itself from the outputs of a tool it deploys to customers. This is a tribunal decision, so its weight is limited.

---

## Aligning with a Management System

- **ISO/IEC 42001:2023** is an international standard for an AI management system, published in December 2023. It sets requirements to establish, implement, maintain and improve such a system. Organisations can be certified against it.
- A management system gives an enterprise documented policies, defined roles, objectives and a cycle of review. It is a way of making the portfolio's decisions repeatable.
- Certification says that the system exists and is run. It does not show that any particular prompt is correct, so it should be paired with evaluation of individual uses.

> **Watch out:** a certificate can be used to suggest that AI outputs are reliable. It shows a management process, and the reliability of each use must still be tested.

---

## Worked Example (illustrative): Scoring a Portfolio

Five uses from the Corvane Insurance Group (illustrative) were scored on three dimensions: estimated value, the consequence of error and dependence. The figures are illustrative judgements, not measurements.

**Table 1.** Illustrative scoring of five prompt-based uses, with the resulting portfolio decision.

| Use | Estimated value | Consequence of error | Dependence | Decision |
|---|---|---|---|---|
| Standard policy letters from approved text | High | Low to medium | One provider | Scale, with a tested fallback |
| Claims summary for handlers | High | High | One provider and one dataset | Redesign, with independent checks |
| Internal meeting notes | Low | Low | None significant | Allow under guidance |
| Draft regulatory filing text | Medium | Very high | One provider | Hold until evaluation is complete |
| Automated complaint triage | High | High | Two datasets | Redesign, then reassess |

- The first use is a candidate for scaling because its errors are visible and checkable. Its dependence is managed by a tested fallback.
- The claims summary has high value but high consequence, so it is redesigned to add checks rather than scaled as it is.
- The filing text is held because the consequence of error is very high and the evaluation is incomplete.

---

## Case Study (illustrative): Corvane Insurance Group

- **Situation:** Corvane Insurance Group (illustrative) had about 140 prompt-based pilots in nine countries after a year. Eleven had reached production.
- **Problem:**
  - many pilots duplicated one another;
  - most production uses depended on one model provider;
  - two production uses had not been reviewed for the personal data they handled;
  - the board had no view of value and risk across the portfolio.
- **Diagnosis:**
  - the company had funded pilots by team, not by value or risk;
  - no one had mapped which tasks were reliable and which were not;
  - contract terms with the provider did not cover change notice.
- **Actions:**
  1. Created a portfolio register with value, consequence of error and dependence recorded for each use, and a single decision owner.
  2. Stopped or held the lowest-value, highest-risk pilots, and merged duplicates into shared uses.
  3. Mapped the tasks of the highest-value uses and tested each against agreed criteria.
  4. Introduced the five stage gates, and applied the two unreviewed production uses to them before they continued.
  5. Renegotiated the provider contract to cover data retention and advance notice of model changes, and tested a second provider for the two most critical uses.
  6. Adopted a management system aligned to ISO/IEC 42001 for the portfolio, with a named review date.
- **Result (illustrative):** the portfolio fell from about 140 pilots to a register of about 40 active uses, of which 9 had passed all gates. The two unreviewed uses were reviewed, and one was redesigned. The board received a view of value and risk by quarter.
- **Side effects / caveats:** several teams felt the central review slowed them, and the register needed a dedicated owner whose time was scarce.
- **Lesson:** strategic prompting at enterprise scale is a discipline of choosing, bounding and reviewing uses. Individual prompt skill is needed, but it does not decide which uses should exist.

---

## Open Questions

- **How much of the estimated value at sector level can an individual enterprise capture?**
  - Sector estimates describe potential. The share that a given enterprise realises depends on choices and execution that are hard to compare across organisations.
- **How stable can a frontier map be when models change?**
  - A task that was reliable on one model may not be on the next. How often maps must be redrawn, and how to detect change early, is not well established.
- **Where should concentration risk be accepted and where should it be avoided?**
  - Multiple providers add cost and testing burden. There is little evidence on the break-even point for prompt-based portfolios.
- **How should accountability be divided when a provider, a vendor and the enterprise share a use?**
  - Tribunal and court decisions point towards the deploying organisation, but the allocation of responsibility across contracts and supply chains is still developing.

---

## Summary

- A **prompt portfolio** is the set of prompt-based uses an enterprise funds, governs and measures as one investment set.
- Sector estimates, such as McKinsey's 2023 range of 2.6 to 4.4 trillion US dollars a year across 63 use cases, describe potential. An enterprise captures only what it selects and runs well.
- Triage asks whether value is measurable, whether errors could reach customers or decisions about people, and whether a use depends on one provider or dataset.
- The **frontier is uneven**: Dell'Acqua and colleagues found AI helped inside a reliable range and harmed correctness outside it. Enterprises must map uses task by task and re-map when models change.
- **Investment horizons** should balance near-term uses, medium-term redesigns and longer capability bets with review dates.
- **Dependence** on a provider is a strategic exposure. Portability requires testing, and contract terms on data and change notice matter.
- **Production** requires gates for value, evaluation, risk, ownership and monitoring. Review, monitoring and re-testing are the costs most often missed.
- **Risk appetite** should be stated per class of use. The NIST AI 600-1 profile organises action around Govern, Map, Measure and Manage.
- Court and tribunal decisions, including Mata v. Avianca and Moffatt v. Air Canada, show that enterprises and their staff are answerable for outputs they deploy or file.
- **ISO/IEC 42001** provides a management system for repeatable decisions, which should be paired with evaluation of individual uses.

---

## Self-Check

1. Define a prompt portfolio and explain why individual prompt decisions add up to a strategy.
2. What does the McKinsey 2023 estimate measure, and why is it sector context rather than an organisational return?
3. Using the triage flow, decide what happens to a use whose value is unmeasurable.
4. Describe the design and main finding of the Dell'Acqua and colleagues study, and explain why it implies task-by-task mapping.
5. What caveat limits how far the consultant study can be generalised to an enterprise's portfolio?
6. List the steps for mapping the frontier and state when the map must be redrawn.
7. Compare near-term uses, medium-term redesigns and longer capability bets, and name one risk of concentrating a portfolio in a single horizon.
8. Explain concentration risk and why a prompt tuned for one model may not transfer to another.
9. Name the five production gates and identify the cost most often missed.
10. What does the Magesh and colleagues study suggest about relying on vendor claims?
11. What did the court decide in Mata v. Avianca, and what does it imply for the staff who file work?
12. Explain what the tribunal in Moffatt v. Air Canada decided, and why its weight is limited.
13. Explain what ISO/IEC 42001 provides and why certification does not show that a particular prompt is correct.
14. In the Corvane example, five uses are scored. Justify the decision for the claims summary and for the filing text.

### Answer Key

1. A prompt portfolio is the set of prompt-based uses an enterprise funds, governs and measures together, with each use classified by value, consequence of error and dependence. Individual decisions add up because they commit money, risk and dependence, whether or not a strategy is written down.
2. It estimates the potential value of generative AI across 63 use cases in the economy, in a range of about 2.6 to 4.4 trillion US dollars a year. It is not an organisation's return, because an enterprise captures only the uses it selects and runs well.
3. The triage flow sends a use with unmeasurable value to hold or stop, because the first question fails. It can return only when a measure of value is defined and tested.
4. Some 758 consultants at Boston Consulting Group were assigned to no AI, GPT-4, or GPT-4 with a prompt-engineering overview. Inside the frontier, AI users completed more tasks, faster and with higher quality; outside it, they were 19% less likely to be correct. Because the boundary is uneven, uses must be mapped task by task.
5. The study covers one kind of professional work and one set of tasks. It shows a pattern, not the boundary for any organisation or any task outside those studied.
6. List the tasks; test each on representative cases with criteria agreed in advance; record where the output was reliable and why; assign a level of human involvement; re-map when the model, data or task changes.
7. Near-term uses bring results but leave little capability behind. Medium-term redesigns change tasks so uses become viable. Longer bets build capability with uncertain payoff. A portfolio concentrated in one horizon is fragile: only near-term uses leave no capability; only long bets leave no results.
8. Concentration risk arises when many uses depend on one model, so a change in that model affects the portfolio at once. A prompt tuned for one model often behaves differently on another, so portability has to be tested.
9. Value case, evaluation, risk review, operational ownership, and monitoring with change control. The costs most often missed are review time, monitoring, re-testing after model changes and incident handling.
10. It suggests that an enterprise should verify a product's reliability on its own tasks rather than rely on marketing claims, because the vendors' hallucination-free claims were overstated for the tools tested.
11. The court imposed sanctions after finding subjective bad faith under Rule 11, because lawyers had filed a brief citing non-existent cases generated by ChatGPT. It implies that those who file or deploy work are responsible for checking it.
12. The tribunal held the airline liable for wrong advice from its website chatbot, rejecting the argument that the chatbot was separate from the airline. Its weight is limited because it is a tribunal decision rather than a court ruling.
13. ISO/IEC 42001 sets requirements for an AI management system, with policies, roles, objectives and continual improvement, and organisations can be certified against it. Certification shows the management process exists, not that any particular prompt's outputs are correct, so each use still needs evaluation.
14. The claims summary has high value but high consequence and one provider plus a shared dataset, so it is redesigned with independent checks before scaling. The filing text has very high consequence and an incomplete evaluation, so it is held until testing is complete.

---

## Glossary

| Term | Meaning |
|---|---|
| Capability bet | A longer investment in data, evaluation or skills that several future uses will need, with an uncertain payoff. |
| Concentration risk | Exposure created when many uses depend on one provider, model or dataset. |
| Frontier (jagged) | The uneven boundary within which AI performs reliably on some tasks and not others. |
| Gate | A checkpoint a use must pass before it moves to the next stage of production. |
| Investment horizon | The time frame over which a use or capability is expected to pay back. |
| Management system | A documented set of policies, roles and review cycles used to run a function repeatedly. |
| Portability | The degree to which a specification can be moved from one model or provider to another. |
| Prompt portfolio | The set of prompt-based uses an enterprise funds, governs and measures together. |
| Risk appetite | The amount of error an enterprise is prepared to accept for a class of use. |
| Triage | Sorting candidate uses by value, consequence of error and dependence to decide what happens next. |
