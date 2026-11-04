# L.11. Building Prompt Engineering Centers of Excellence

A retail group (illustrative) created a prompt centre of excellence with six experts and a mandate to review every prompt before release. Within one quarter, twenty-two requests were waiting for review. Business teams began writing their own prompts and using them without approval, because waiting was costing them more than the risk they were told to avoid. The centre had been designed to protect quality, but its design made it the bottleneck, and it pushed much of the work outside its view.

Building a centre is therefore a design problem about authority, capacity and incentives, not only a question of who joins the team.

> **Definition — Centre of excellence (CoE) for prompt work:** an organisational unit with a written mandate, a defined set of services and a community of practitioners, which helps business units build, test and govern prompt-based work consistently.

**Why it matters**

- Prompt work is spread across the organisation, so without a deliberate unit, standards depend on whoever happens to be asked.
- A centre can concentrate scarce expertise where it is needed, and it can make that expertise available to teams that could not hire it.
- A badly designed centre creates delay and resentment, and pushes work into informal channels where no one checks it.
- The centre's design decides whether the organisation learns from its prompt work or repeats the same mistakes in each team.

> **Key point:** a centre succeeds when its mandate, capacity and service levels are matched. Expertise alone does not make it useful.

---

## Mandate and Charter

- **Mandate** — the decisions the centre may take, and the decisions it may only advise on.
  - A mandate written as a list of activities ("supports teams", "reviews prompts") gives no basis for resolving disputes.
  - A mandate written as decisions ("approves release for prompts that use internal case data", "sets the test standard for customer-facing prompts") can be enforced.
- **Charter** — the document that holds the mandate with the rest of the arrangement.
  - Purpose and scope.
  - The services it offers and those it does not.
  - Its authority, and the executive to whom it reports.
  - Its review date, and the measures by which the review will judge it.

> **Watch out:** the most common charter error is a centre that is told to "own prompt quality" without any power over the work that produces it. Ownership without authority produces either endless escalation or quiet non-compliance.

### Boundaries with neighbouring functions

- The centre sits beside other functions that already have authority: business owners of processes, risk and compliance teams, data protection staff, information security and quality assurance.
- A workable boundary states who decides what.
  - Business owners decide whether a process should use a prompt at all.
  - Risk and data protection set the rules for data classes and tools.
  - The centre decides how prompts are specified and tested within those rules.
- Each boundary should be written down and tested with a real case before launch.

---

## Operating Models

Three operating models are common. The labels are conventional rather than standard, and organisations often mix them.

- **Centralised model**
  - One team receives every request, writes or reviews every prompt, and releases it.
  - Strengths: consistent standards and a single record of decisions.
  - Weaknesses: capacity limits, distance from the business, and slow response.
- **Federated model**
  - Business units write and release their own prompts under rules set by a central function.
  - Strengths: speed and closeness to the work.
  - Weaknesses: uneven quality and drift between units, unless the rules are enforced.
- **Hub-and-spoke model**
  - A hub sets standards, tools, training and evaluation methods.
  - Spokes are practitioners embedded in business units, who keep day-to-day responsibility for their prompts.
  - Strengths: shared standards with local speed.
  - Weaknesses: spokes may have too little time for the hub's requirements, and the arrangement can fail quietly.

**Figure 1.** Where prompt decisions sit in three operating models.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    subgraph CEN["Centralised model"]
        CA["Central team receives every request"]
        CB["Central team writes and releases"]
    end
    subgraph FED["Federated model"]
        FA["Business units write and release"]
        FB["Shared rules set by a central function"]
    end
    subgraph HUB["Hub-and-spoke model"]
        HA["Hub sets standards, tools and evaluation"]
        HB["Embedded practitioners in each unit"]
    end

    CA ==> CB
    FA -.-> FB
    HA ==> HB

    class CA,CB caution
    class FA detail
    class FB key
    class HA core
    class HB good
```

### Choosing a model

- Choose by the volume of requests, the consequence of error, and how much local knowledge the work needs.
- A centralised model suits a small number of high-consequence prompts.
- A federated model suits many low-consequence uses with strong local knowledge.
- A hub-and-spoke model suits a mix, and it needs the hub's rules to be enforceable.

### Sizing the team

Capacity can be estimated before a team is hired.

> **Formula:** review staff needed = requests per month × review hours per request ÷ productive hours per reviewer per month.

> **Example (illustrative figures):** 40 requests a month × 6 hours each = 240 review hours. With 120 productive hours per reviewer per month, the centre needs 2 reviewers, before any time for training, maintenance or escalations.

> **Watch out:** the formula assumes requests arrive evenly. Batched arrivals, such as a new product launch, can create a backlog that the average hides.

**Figure 2.** Schematic backlog of open review requests under two models over the first year.

![Figure 2. Schematic backlog of open review requests under two models over the first year (schematic; not plotted from a single dataset)](fig-L11-backlog-schematic.svg)

---

## Services Offered to Business Units

A centre that offers few services becomes a gatekeeper. One that offers too many becomes a shadow IT department. Services should be stated as a catalogue with tiers.

- **Self-service tier** — approved tools, plain guidance and a clear rule for when to ask for help.
- **Supported tier** — advice on specifying a task, on designing evaluation and on handling edge cases, with a response time agreed in advance.
- **Co-delivered tier** — the centre and the business team build and test a prompt together, for high-consequence or unfamiliar work.
- **Governance review** — the step that applies when restricted data or external release is involved. Its rules are a separate subject from service design.
- **Training and community** — the centre's teaching and peer activity. Training design itself is a separate question.

**Figure 3.** How a request moves through intake, triage and the three service tiers.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    R["Business team submits a request<br/>purpose, users and data class"]
    T{"Triage: does the request<br/>use restricted or personal data?"}
    S["Self-service tier<br/>approved tools and guidance"]
    SU["Supported tier<br/>advice on specification and tests"]
    G["Governance review<br/>before any release"]
    CD["Co-delivered tier<br/>centre and team build and test"]
    L["Released and logged<br/>with a named owner"]

    R ==> T
    T -- "no" --> S
    T -- "yes" --> G
    S -- "needs help" --> SU
    SU -- "complex case" --> CD
    G ==> CD
    S ==> L
    CD ==> L

    class R key
    class T key
    class S detail
    class SU accent
    class G caution
    class CD core
    class L good
```

> **Watch out:** a catalogue that is announced but not resourced produces a queue with a new name. Service levels should be set only as high as the staffing allows.

---

## Staffing, Funding and Chargeback

- **Staffing** — a centre usually needs a lead, specialists in specification and evaluation, and practitioners who spend part of their time in business units. The career design for those roles is a separate question.
- **Central funding** — the centre is paid from a central budget.
  - It keeps demand visible and encourages use of the centre.
  - It can hide the true cost of each request and reduce the business's incentive to ask only for what matters.
- **Chargeback** — business units pay for the work they request.
  - It makes demand and cost visible to the people who decide.
  - It can discourage small, valuable uses, and push teams to avoid the centre.
- **Hybrid funding** — a central base for standards and community work, with charges for specific, large requests.

> **Watch out:** a chargeback model without a clear service catalogue leads to disputes about what each charge covers. Funding follows the service design, not the other way round.

---

## Measures of Success

Centres are often judged by counts of activity. Counts are easy to collect and easy to game. Three kinds of measure are more useful together.

**Table 1.** Kinds of measure for a prompt centre, with an example of each and the risk of gaming it.

| Kind of measure | Example | Risk of gaming |
|---|---|---|
| Service measures | Share of requests answered within the agreed time | Rushed decisions to meet the time, with little checking |
| Outcome measures | Rework rate and incidents in the work the prompts support | Narrow definitions that miss problems found later |
| Capability measures | Share of teams with a named owner and a passing test set | Owners named on paper without real decision rights |

- **Counts of prompts published** — a poor measure, because a larger number can reflect copies, duplicates or abandoned work.
- **Satisfaction scores** — useful for service quality, but they do not show whether the work is right.
- **Adoption in business units** — useful when it is measured by use of released prompts, not by attendance at sessions.

> **Key point:** choose measures that would show a failure, such as rework or uncontrolled use, not only measures that show activity.

---

## Common Failure Modes

- **Bottleneck** — every request waits for the centre, and business teams stop asking.
- **Shadow prompting** — teams build prompts outside the centre's view, because it is faster.
- **Ivory tower** — the centre sets standards that practitioners find unworkable, and the standards go unused.
- **Shelfware** — guidance is published and never read.
- **Mandate creep** — the centre absorbs decisions that belong to business owners or risk functions, and its staff lose the capacity for their core work.
- **Champion dependence** — the centre's work depends on one or two people, and it stops when they leave.

**Figure 4.** A short diagnostic for the most common failure patterns.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    Q1{"Do requests wait longer than<br/>the agreed review time?"}
    Q2{"Do teams build prompts<br/>without involving the centre?"}
    Q3{"Do published standards<br/>go unused by practitioners?"}
    B["Bottleneck: add self-service tiers<br/>and publish realistic service levels"]
    SH["Shadow prompting: give teams<br/>a fast, visible intake route"]
    IV["Ivory tower: place staff in business<br/>teams and collect their problems"]
    OK["Continue and review<br/>after the next quarter"]

    Q1 -- "yes" --> B
    Q1 -- "no" --> Q2
    Q2 -- "yes" --> SH
    Q2 -- "no" --> Q3
    Q3 -- "yes" --> IV
    Q3 -- "no" --> OK

    class Q1,Q2,Q3 key
    class B accent
    class SH caution
    class IV caution
    class OK good
```

### Case study (illustrative): the centre that became a queue

- **Situation:** Halden Retail Group (illustrative) created its centre with six experts. Its mandate required the centre to approve every prompt before release, across marketing, customer service and merchandising.
- **Problem:**
  - twenty-two requests were waiting after one quarter, and the average wait exceeded the time the business needed;
  - marketing staff began using unapproved prompts for product descriptions;
  - a merchandising prompt that had never been reviewed produced incorrect stock notes for one week.
- **Diagnosis:**
  - the mandate covered all risk levels equally, so a low-risk product description waited as long as a prompt reading customer complaints;
  - there was no intake triage, and no self-service tier;
  - the centre measured only the number of approvals, so it had no sign of the unapproved work.
- **Actions:**
  1. Split the mandate by data class. Low-risk prompts moved to a self-service tier with approved tools and a checklist the business owner could sign.
  2. Created a supported tier with a published response time for advice.
  3. Kept full review for prompts that used customer or restricted data.
  4. Moved one specialist into the marketing team for three months, and asked the team to bring its existing prompts to the centre.
  5. Added rework and use of released prompts to the centre's measures.
- **Result (illustrative):** within two quarters the queue for full review was short, and the unapproved prompts were brought into the intake route. The centre's approval count fell, but its rework measure fell with it.
- **Side effects / caveats:** the self-service tier needed monitoring, and two departments had different views of which data was restricted, which took a month to settle.
- **Lesson:** the mandate must match the risk. A centre that reviews everything equally will be bypassed for the cases that matter least and avoided for the cases that matter most.

---

## Cultivating a Community Inside the Centre

- A **community of practice** is a group of people who share a concern, and who learn together through regular interaction.
- Wenger, McDermott and Snyder (2002) argued that such communities form naturally, and that organisations can cultivate them deliberately. Their book sets out seven principles for doing so.
- For a prompt centre, the community is where practitioners compare failures, share test cases and agree on standards that they will actually use.

**Figure 5.** Participation in a community of practice inside a centre, shown as concentric groups (schematic).

![Figure 5. Participation in a community of practice inside a centre, shown as concentric groups (schematic)](fig-L11-community-rings.svg)

- **Practices that tend to sustain a community**
  - regular sessions in which practitioners bring a failed prompt and its test case;
  - a shared store of test cases, owned collectively and maintained by rotation;
  - recognition for contribution, such as crediting the author of a widely reused test case;
  - facilitation that rotates, so the community does not depend on one person.
- **Practices that tend to kill a community**
  - mandatory attendance with no outputs;
  - a single expert who answers every question;
  - reporting that rewards activity counts over shared learning.

> **Watch out:** a community is not a mailing list. A community that meets without producing shared standards or test cases is a social group, and its value to the centre is small.

---

## Open Questions

- **How can a centre's counterfactual value be measured?**
  - Its effect depends on what would have happened without it, which is rarely observed. The methods that are available are imperfect.
- **Do centres outlast the need for specialist prompt work?**
  - As tools and products absorb more of the specification, the centre's role may shift towards governance and evaluation. How quickly this happens is uncertain.
- **Where does authority over prompts belong when risk and business functions disagree?**
  - Many organisations have not yet settled which function decides, and the answer varies with regulation and sector.
- **Can a community of practice be sustained across distributed teams?**
  - Wenger and colleagues describe the conditions for communities, but there is limited evidence on how these translate to prompt work across time zones and contracts.

---

## Summary

- A **centre of excellence** is an organisational unit with a mandate, services and a community. Its design decides whether it helps or becomes a bottleneck.
- The **mandate** must be written as decisions the centre can enforce, matched to the risk of the work.
- Three **operating models** — centralised, federated and hub-and-spoke — trade consistency against speed and closeness to the work. The choice depends on volume, consequence and local knowledge.
- **Capacity** can be estimated from requests, review hours and productive hours; batched arrivals can hide a backlog.
- **Services** should be a tiered catalogue, with service levels no higher than the staffing allows.
- **Funding** follows the service design. Central funding hides demand; chargeback can discourage small, valuable uses.
- **Measures** should include service, outcome and capability measures, so that a failure shows up.
- Common **failure modes** are bottleneck, shadow prompting, ivory tower, shelfware, mandate creep and champion dependence.
- Wenger, McDermott and Snyder argued that communities of practice can be cultivated, and a centre's community is where shared standards and test cases are produced.

---

## Self-Check

1. Define a centre of excellence for prompt work and explain why a mandate written as a list of activities is weak.
2. What are the three operating models, and what is the main strength and weakness of each?
3. When would a centralised model be the right choice, and when would it create the bottleneck described in the case?
4. Using the sizing formula, estimate the reviewers needed for 60 requests a month, each taking 5 review hours, with 100 productive hours per reviewer per month.
5. Why can an average capacity figure hide a backlog, and what would you measure to detect it?
6. Describe the four service tiers in the catalogue and state which requests should not enter the self-service tier.
7. Compare central funding and chargeback, naming one risk of each.
8. Why is a count of prompts published a poor measure of a centre's success?
9. Give an example of a measure that would detect rework, and explain why it is more useful than an approval count.
10. Identify two failure modes from the diagnostic and state one action for each.
11. What did Wenger, McDermott and Snyder argue about communities of practice, and how would you apply that to a prompt centre?
12. Explain how the Halden Retail Group case shows that a mandate must match risk.
13. Which practices tend to sustain a community of practice, and which tend to undermine it?
14. A business leader asks whether the centre is worth its cost. Propose the evidence you would gather and why a single metric would not answer the question.

### Answer Key

1. A prompt centre is an organisational unit with a written mandate, services and a community, helping business units build, test and govern prompt work. A list of activities gives no basis for resolving disputes, because it does not say which decisions the centre can take.
2. Centralised: one team receives and releases all prompts; strong consistency, but capacity limits and distance from the business. Federated: business units release under central rules; speed and closeness, but uneven quality and drift. Hub-and-spoke: a hub sets standards and embedded practitioners do the work; shared standards with local speed, but spokes may lack time and the arrangement can fail quietly.
3. A centralised model suits a small number of high-consequence prompts, where consistency matters most and volume is low. It becomes a bottleneck when volume rises and the central team cannot keep pace, as in the case.
4. 60 × 5 = 300 review hours. 300 ÷ 100 = 3 reviewers.
5. A single average hides batched arrivals, such as a launch that produces a spike in requests. Measuring the number of open requests over time, and the age of the oldest one, would reveal the backlog.
6. Self-service: approved tools and guidance for low-risk work. Supported: advice on specification and tests with an agreed response time. Co-delivered: joint build and test for high-consequence or unfamiliar work. Governance review applies when restricted data or external release is involved. Requests using restricted or personal data should not enter the self-service tier.
7. Central funding keeps demand visible and encourages use, but can hide the cost of each request. Chargeback makes cost visible to decision-makers, but can discourage small, valuable uses.
8. A count can rise through copies, duplicates or abandoned work. It shows activity, not whether the work is correct, reused or safe.
9. A rework rate in the work the prompts support. It is more useful than an approval count because it shows whether released prompts produce work that has to be redone.
10. Bottleneck: add self-service tiers and realistic service levels. Shadow prompting: give teams a fast, visible intake route. Ivory tower: place staff in business teams and collect their problems. Shelfware: ask practitioners what they need and redesign guidance around it.
11. They argued that communities form naturally and that organisations can cultivate them deliberately, using seven principles. For a prompt centre, this means providing structure for practitioners to share failures, test cases and standards they will use, without making attendance the goal.
12. The centre reviewed every prompt equally, so low-risk requests waited as long as high-risk ones, and teams bypassed it. Splitting the mandate by data class, with self-service for low-risk work and full review for restricted data, restored speed where it did not matter and control where it did.
13. Sustaining: rotating facilitation, a shared test-case store, recognition for contribution, and regular sessions producing outputs. Undermining: mandatory attendance without outputs, a single expert answering every question, and reporting that rewards activity counts.
14. Gather service measures, outcome measures such as rework and incidents, capability measures such as named owners, and a view of unapproved work that has come inside. A single metric, such as cost per approval, rewards activity and cannot show whether the centre prevented harm or delay.

---

## Glossary

| Term | Meaning |
|---|---|
| Bottleneck | A point in a process where work queues because capacity is limited. |
| Centre of excellence | An organisational unit with a mandate, services and a community, which helps business units build and govern prompt work. |
| Chargeback | Charging business units for the work they request from a central unit. |
| Community of practice | A group of people who share a concern and learn together through regular interaction. |
| Federated model | An operating model in which business units write and release prompts under central rules. |
| Hub-and-spoke model | An operating model in which a central hub sets standards and embedded practitioners do the work. |
| Mandate | The decisions a unit may take, and those it may only advise on. |
| Shadow prompting | Building and using prompts outside the view of the governing unit. |
| Shelfware | Guidance that is published but not used. |
| Self-service tier | A level of service in which teams use approved tools and guidance without direct support. |
