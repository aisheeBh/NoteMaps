# L.10. Prompt Engineering Role and Career Path

At a regional insurer (illustrative), the most reliable prompts for summarising motor claims were written by a claims handler with twenty years of experience, not by anyone with a technical title. Her prompts worked because she knew which policy wording caused disputes and which phrases in a customer's account signalled a fraud referral.

When she was promoted to team leader, the prompts began to drift. Colleagues copied older versions, nobody owned the changes, and the summaries stopped reflecting current practice. The insurer did not lack prompt engineers. It had never decided which roles carried prompt work, what each role had to know, or how a person could build a career around it.

> **Definition — Prompt role:** a named responsibility within an organisation for writing, owning, checking or governing prompts, described by its tasks, its decision rights and the competencies it requires.

**Why it matters**

- Prompt work is already spread across functions, so the real question is who is accountable for each part of it.
- A job title says little. Two people with the same title can do very different work, and the same work is often done by people whose titles never mention prompts.
- Careers need stable expectations. Without them, capable people leave or stall, and their know-how leaves with them.
- Decisions about hiring and training depend on which competencies are scarce, and that depends on which roles the organisation chooses to define.

> **Key point:** a prompt role is defined by the decisions a person may make about prompts, not by the tools they use.

---

## Prompt Work Is Spread Across Functions

### Where the work sits

- **In operational teams** — staff draft prompts for the tasks they already perform, such as summarising cases, drafting replies or checking documents.
- **In specialist teams** — analysts, engineers or legal staff build prompts into their own tools and reports.
- **In central functions** — risk, data protection, information security and quality teams set the rules that prompts must follow.
- **In leadership** — managers decide which prompt-based uses are funded, which are stopped and who answers for their results.

> **Watch out:** when no one names the role, prompt work still happens. It happens informally, with nobody checking it and nobody able to say who changed it last.

### The roles that carry prompt work

- **Prompt author (practitioner)** — writes and tests prompts for a defined task.
  - Drafts and first-line testing belong here.
  - Does not approve a prompt for release.
- **Domain expert who prompts** — a subject-matter specialist who supplies the criteria, the examples and the judgement about what a correct answer looks like.
  - Often the most valuable person in the chain.
  - Often the least trained in prompt technique.
- **Prompt owner** — accountable for one prompt or one family of prompts.
  - Holds the purpose, the current version, the test set, the known failure cases and the decision to retire the prompt.
  - Works with the business owner of the process the prompt supports.
- **Evaluator or quality reviewer** — runs and records tests against agreed criteria.
  - Has the authority to block a release.
  - Works best outside the author's own line, so that no one marks their own work.
- **Governance specialist** — sets and checks the rules on data classes, approved tools and approvals.
  - This role is the rule-setting side of control, which is separate from deciding who writes a given prompt.
- **Centre lead** — runs the shared capability, its services and its community of practice.
  - Sets standards within a mandate and does not write every prompt.

**Figure 1.** How the roles hand a prompt from draft to release and use.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    DE["Domain expert<br/>supplies criteria and examples"]
    AU["Prompt author<br/>drafts and runs first tests"]
    EV{"Evaluator<br/>independent check against criteria"}
    OW["Prompt owner<br/>holds version and release decision"]
    GS["Governance specialist<br/>data classes and approvals"]
    CL["Centre lead<br/>shared standards and community"]
    RL["Released prompt in use"]

    DE ==> AU
    AU ==> EV
    EV -- "fails" --> AU
    EV -- "passes" --> OW
    GS -- "blocks restricted data" --> OW
    OW ==> RL
    CL -. "sets standards for" .-> OW

    class DE,AU key
    class EV key
    class OW core
    class GS caution
    class CL accent
    class RL good
```

> **Remember:** every released prompt needs a named author, a named owner, and an evaluator who is not the author.

### Decision rights

- **Decision rights** are the explicit permissions attached to a role: who may draft, who may change a released prompt, who may release it and who may retire it.
  - Without written decision rights, every change becomes a negotiation.
- **Common patterns**
  - the author drafts and the owner decides release, after an independent evaluator has signed the test results;
  - the owner may make minor wording fixes, but any change to criteria returns to the evaluator;
  - the governance specialist can stop any prompt that uses restricted data, whatever its owner decides.
- **Worked example (illustrative):** a benefits team decides that a prompt drafting standard letters may be edited by its owner, but a prompt that reads medical evidence must be re-tested by an evaluator before any change goes live.

> **Watch out:** combining the author and the evaluator in one person removes the check that matters most. It is acceptable in a pilot, provided the pilot's outputs are reviewed before any wider use.

---

## Competencies Each Role Needs

A competency is an observable ability to perform a class of work to a stated standard. Competencies are easier to develop and to assess than vague qualities such as "good with AI".

### Six competency families

- **Task specification**
  - turning a business need into a statement that can be tested: what the output is for, who reads it and what counts as success.
  - Needed by authors, owners and domain experts.
- **Domain judgement**
  - knowing whether an output is right in practice, and which errors matter most.
  - Needed by domain experts and evaluators. It cannot be replaced by skill in writing.
- **Evaluation literacy**
  - designing a small, representative test set, scoring outputs against criteria and reading results without mistaking fluent text for accurate text.
  - The methods are a specialist subject in their own right. This role needs enough literacy to read results and to challenge them.
- **Data and risk awareness**
  - knowing which data classes may be used with which tools, and when a case must be escalated.
  - Needed by owners, authors and governance staff.
- **Explanation and teaching**
  - stating a prompt's purpose, limits and known failure cases so that others can use it safely, and recording them where others can find them.
  - Needed by authors, owners and centre leads.
- **Process literacy**
  - seeing where a prompt's output goes next, who relies on it and who is affected when the prompt changes.
  - Needed by owners and centre leads.

**Figure 2.** Competency emphasis by prompt role (illustrative; not drawn from survey data).

![Figure 2. Competency emphasis by prompt role (illustrative; not drawn from survey data)](fig-L10-competency-profile.svg)

### Why domain judgement is not a writing skill

**Study card — Dell'Acqua and colleagues (2023), "Navigating the Jagged Technological Frontier" (Harvard Business School working paper)**

- **Design:** 758 consultants at Boston Consulting Group were randomly assigned to work without AI, with GPT-4, or with GPT-4 plus a prompt-engineering overview. The tasks included some inside and some outside the range where the model performed reliably.
- **Finding:**
  - inside the frontier, consultants using AI completed 12.2% more tasks, 25.1% faster and with higher quality;
  - on a task outside the frontier, consultants using AI were 19% less likely to produce correct solutions.
- **Caveat:** lower-skilled consultants gained more from AI inside the frontier than higher-skilled consultants did.
- **Significance:** knowing where the reliable boundary lies is a judgement that a prompt author needs. A well-written prompt does not reveal that boundary on its own.

> **Watch out:** a skilled writer with no domain knowledge produces confident, well-formed outputs that can be wrong in ways only a specialist will notice. Writing ability and domain judgement are separate competencies, and a role should be filled for both.

### Capturing the practice of strong workers

**Study card — Brynjolfsson, Li and Raymond (2023; *Quarterly Journal of Economics* 2025), "Generative AI at Work"**

- **Design:** a generative AI conversational assistant was rolled out in a staggered way to 5,179 customer support agents.
- **Finding:**
  - issues resolved per hour rose by about 14% on average;
  - novice and low-skilled agents gained about 34%;
  - experienced and highly skilled agents saw minimal gains.
- **Authors' interpretation:** the tool appeared to spread the practices of stronger workers to newer ones.
- **Significance:** the practices that make a prompt work are often held by a few people. Someone must be responsible for finding them, writing them down and passing them on. That work is a role in its own right.

> **Key point:** the strongest prompt practitioners are not always the people with the most prompting experience. They are often the people whose domain judgement makes the prompt's criteria right.

---

## Career Progression Without Title Inflation

**Title inflation** is the practice of giving a higher title without a wider scope of responsibility. It creates expectations the organisation cannot meet, and it leaves everyone else on a flat ladder with no clear way to grow.

### Levels defined by scope and evidence

A sound ladder defines each level by the scope of decisions a person makes and the evidence that they can make them. The table below is a template for an organisation to adapt, not a standard.

**Table 1.** Career levels for prompt-related work, defined by scope and evidence.

| Level | Scope of decisions | Evidence expected |
|---|---|---|
| Practitioner | Drafts and runs tested prompts within one task family | Prompts with recorded tests, and outputs that colleagues can reuse without rework |
| Specialist | Owns prompts across a domain, or leads evaluation for a family of tasks | Calibrated evaluations, reviews accepted by others, and prompts reused by teams other than the author's |
| Lead | Sets standards and priorities for a team or a shared capability | Capability built in others, decisions within a mandate that have held up, and governance accepted by the people it binds |

### Two tracks of equal standing

- **Specialist track** — deepens domain or evaluation expertise and may never manage anyone.
- **People track** — grows through teams of practitioners and the building of others' capability.
- Both tracks should reach the same level of seniority and influence, or talented people will choose the track with more status rather than the one that suits their strengths.

**Figure 3.** Possible movements between prompt roles over a career.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    P["Practitioner<br/>runs tested prompts in one task family"]
    DS["Domain specialist<br/>owns prompts across a domain"]
    ES["Evaluation specialist<br/>designs tests and judges release"]
    TL["Team lead<br/>builds capability in other people"]
    CL["Centre lead<br/>sets standards within a mandate"]

    P ==> DS
    P ==> ES
    DS ==> TL
    ES -- "moves into" --> CL
    TL -. "joins the shared capability" .-> CL

    class P detail
    class DS,ES key
    class TL accent
    class CL good
```

### Steps for building a ladder

1. Define each level by scope of decisions, not by tool familiarity.
2. Agree the evidence a person must show at each level, and who checks it.
3. Make both tracks visible, with example profiles for each.
4. Review the ladder when the work changes, because the scope of a role changes faster than its title.
5. Tie progression to the outcomes of the work, such as fewer rework cycles and clearer decision records, rather than to the number of prompts written.

> **Watch out:** promoting people for a skill that a tool makes routine removes the value of their judgement from the role. Promotion should follow the decisions a person now makes, not the mechanics they once had to perform.

---

## Hiring or Upskilling

The choice between hiring for a prompt role and developing one's own staff depends on several factors.

- **Volume of prompt work** — how many tasks need prompts, and how often they change.
- **Specialist technique needed** — whether the work requires methods beyond a shared, teachable approach.
- **Location of domain knowledge** — whether the knowledge needed sits with current staff or is absent from the organisation.
- **Speed** — how quickly the capability is needed.
- **Cost and consequence of error** — how much a mistake would damage, and how easily it would be caught.
- **Trainability** — whether existing staff have the aptitude and time to develop the competencies.

**Figure 4.** Choosing between upskilling and specialist support by volume of work and the specialist technique needed (schematic; positions are illustrative, not measured).

![Figure 4. Choosing between upskilling and specialist support by volume of work and the specialist technique needed (schematic; positions are illustrative, not measured)](fig-L10-decision-matrix.svg)

**Figure 5.** A decision path for hiring, upskilling or using a small specialist pool.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    Q1{"Is prompt work frequent<br/>and repeated?"}
    Q2{"Does the work need technique<br/>beyond a shared method?"}
    Q3{"Is the domain knowledge<br/>held by current staff?"}
    E["Keep a small pool and<br/>share written guidance"]
    U["Upskill existing staff<br/>with a shared method"]
    N["Name a domain prompt owner<br/>from current experts"]
    H["Add a specialist role or<br/>arrange external support"]
    C["Review the decision<br/>after the first quarter"]

    Q1 -- "no" --> E
    Q1 -- "yes" --> Q2
    Q2 -- "no" --> U
    Q2 -- "yes" --> Q3
    Q3 -- "yes" --> N
    Q3 -- "no" --> H
    U ==> C
    N ==> C
    H ==> C

    class Q1,Q2,Q3 key
    class E detail
    class U,N good
    class H caution
    class C accent
```

### Worked example (illustrative): a pensions administrator

- **Situation:** a pensions administrator has twelve prompt uses. Nine draft standard letters from approved text; three interpret scheme rules for complex cases.
- **Decision:**
  1. Upskill eight administrators on the shared method for the nine routine uses.
  2. Name two senior administrators as domain prompt owners for the three complex uses, because they hold the scheme knowledge.
  3. Add an evaluator from the quality team for the complex uses, since the authors of those prompts also work the cases.
  4. Review after one quarter, using the volume of rework and the number of escalations.
- **Conclusion:** the routine uses did not justify a specialist hire, while the complex uses needed domain ownership and independent review more than prompt technique.

---

## Case Study (illustrative): Restoring Ownership at Tallis Mutual

- **Situation:** Tallis Mutual Insurance (illustrative), with about sixty claims handlers, used prompts to summarise motor claims. The most-used prompt was written by one handler, Maya, who was then promoted to team leader.
- **Problem:**
  - the prompt was copied into four shared folders, each with a different edit;
  - no one owned the release decision;
  - two summaries omitted a clause that the claims manager had said should always be flagged.
- **Diagnosis:**
  - the work was real but unassigned;
  - the team had no evaluator independent of the authors;
  - the promotion had removed the only person who understood the criteria, and nothing had passed them on.
- **Actions:**
  1. Named a prompt owner for each of the four uses, with decision rights written down.
  2. Made the claims manager the domain expert for criteria, and an evaluator from the quality team the release signatory.
  3. Defined two levels: practitioner for handlers who run approved prompts, and specialist for owners who change them.
  4. Recorded Maya's criteria and examples before she moved on, and had her teach the specialist track.
  5. Retired the duplicate copies and kept one controlled version.
- **Result (illustrative):** the four copies became one controlled version within two months. Summaries that omitted the flagged clause stopped appearing in the evaluator's test set. Two handlers entered the specialist track.
- **Side effects / caveats:** the process added a release step that slowed small changes, and it required the claims manager's time, which was scarce.
- **Lesson:** the prompt was never the problem. The missing roles, decision rights and recorded knowledge were.

---

## Open Questions

- **Will prompt-specific roles persist as tools change?**
  - Some specification may move into products and standard tooling, while judgement about domain outcomes is likely to stay with people. The balance between the two is not yet clear.
- **How can prompt competence be assessed reliably?**
  - Practical tests can show whether someone can specify and evaluate a task, but there is little evidence on which assessments predict performance on real work over time.
- **How much domain expertise should a prompt author have?**
  - Organisations that separate author and domain expert gain independence but add coordination cost. The conditions under which each arrangement works best are not well studied.
- **Can a shared ladder serve both specialists and managers equally well?**
  - Two tracks of equal standing are easy to describe and hard to maintain when budgets and reporting lines favour one of them.

---

## Summary

- **Prompt roles** are defined by decision rights, not by tools. Typical roles are the author, the domain expert, the owner, the evaluator, the governance specialist and the centre lead.
- **Every released prompt** needs a named author, a named owner and an evaluator who is not the author.
- **Competencies** cover specification, domain judgement, evaluation literacy, data and risk awareness, explanation and process literacy. Writing skill is one of them, not all of them.
- Dell'Acqua and colleagues found that AI helped on tasks inside a frontier and harmed correctness outside it, so domain judgement about the boundary is a role requirement.
- Brynjolfsson, Li and Raymond found that an assistant spread the practices of stronger workers to newer ones, so capturing and passing on practice is a role in itself.
- **Career ladders** should define levels by scope of decisions and by evidence, with specialist and people tracks of equal standing.
- **Title inflation** creates expectations without scope; promotion should follow the decisions a person makes.
- **Hiring or upskilling** depends on the volume of work, the specialist technique needed, where domain knowledge sits, the speed required and the cost of error.
- Organisations that never name the roles still do prompt work, but without ownership, checks or memory.

---

## Self-Check

1. Define a prompt role and explain why decision rights are a better basis for it than a tool.
2. List the six roles that carry prompt work and state the main decision each one holds.
3. Why should the author and the evaluator of a released prompt be different people?
4. What is the difference between writing skill and domain judgement? Give a workplace example where each is missing.
5. Describe the design and main finding of the Dell'Acqua and colleagues study, and explain what it implies for the domain expert role.
6. What did Brynjolfsson, Li and Raymond report about novice and experienced agents, and what does it suggest about the role of capturing practice?
7. Define title inflation and explain how it damages a career ladder.
8. Distinguish the practitioner, specialist and lead levels in the table by scope and evidence.
9. Why might a specialist track and a people track fail to be of equal standing, and what would show that they are?
10. A small team of five has one prompt used by three departments. Propose a role assignment and justify it.
11. When would you hire a specialist rather than upskill existing staff, and when would you do the reverse?
12. In the pensions example, why were the complex uses given domain owners and an independent evaluator rather than upskilling alone?
13. An organisation promotes its best prompt writer to team lead, and the prompts begin to drift. Diagnose the likely causes and propose two changes.
14. Why is it misleading to measure prompt roles by the number of prompts written? Suggest a better measure of the work.

### Answer Key

1. A prompt role is a named responsibility for writing, owning, checking or governing prompts, described by its tasks, decision rights and competencies. Decision rights are a better basis because the same tool can serve very different roles, and the value lies in who may decide what.
2. Author: draft and test. Domain expert: supply criteria, examples and judgement of correctness. Owner: hold the version, test set and retirement decision. Evaluator: run and record tests and block a release. Governance specialist: set and enforce data and approval rules. Centre lead: set shared standards within a mandate and run the community.
3. A person who marks their own work removes the check most likely to catch errors. Independence means the evaluator's judgement is not shaped by the author's intentions or pressure to ship.
4. Writing skill concerns how well an instruction is formed. Domain judgement concerns whether the output is right in practice. An example of missing writing skill: vague criteria that produce inconsistent summaries. An example of missing judgement: a well-formed summary that omits a clause that matters for the case.
5. 758 consultants were randomly assigned to no AI, GPT-4, or GPT-4 with a prompt-engineering overview. Inside the frontier, consultants with AI completed 12.2% more tasks, 25.1% faster and with higher quality; on a task outside the frontier they were 19% less likely to be correct. The domain expert role must therefore know where the reliable boundary lies.
6. Issues resolved per hour rose about 14% on average; novice and low-skilled agents gained about 34%; experienced agents gained little. The authors suggested the tool spread the practices of stronger workers, so someone must capture and pass those practices on.
7. Title inflation is a higher title without a wider scope of responsibility. It creates expectations the organisation cannot meet and leaves others with no visible path, which weakens trust in the ladder.
8. Practitioner: runs tested prompts in one task family; evidence is tested prompts that others can reuse. Specialist: owns prompts across a domain or leads evaluation for a family; evidence is calibrated evaluations and reuse by others. Lead: sets standards for a team or shared capability; evidence is capability built in others and decisions that have held up.
9. Status and pay often follow reporting lines, so the people track may dominate. Equal standing would show in comparable seniority, influence over decisions and access to resources for both tracks.
10. Assign one owner who holds the version and the decision to change it, one domain expert per department for criteria, and one evaluator outside the owner's line. The owner decides release only after the evaluator signs the test results. This keeps authority and checking separate with a small team.
11. Hire or contract specialist support when the work is frequent and needs technique beyond a shared method, and no current staff hold the knowledge. Upskill when the work is repeated, a shared method suffices and staff have the aptitude and time.
12. The complex uses depended on scheme knowledge that the senior administrators held, and the authors of those prompts also worked the cases. Domain ownership supplied the criteria, and an independent evaluator prevented self-checking.
13. Likely causes: the promoted author held undocumented criteria, no owner was named, and copies were made without control. Two changes: write down the criteria and examples before the move, and name an owner with written decision rights for the prompt.
14. A count of prompts rewards volume rather than value, and it says nothing about whether the prompts work. A better measure is the proportion of prompts with a named owner and passing tests, together with rework and escalation rates in the work they support.

---

## Glossary

| Term | Meaning |
|---|---|
| Centre lead | The role that runs a shared prompt capability, its services and its community. |
| Competency | An observable ability to perform a class of work to a stated standard. |
| Decision rights | The explicit permissions attached to a role over drafting, changing, releasing or retiring a prompt. |
| Domain expert | A subject-matter specialist who supplies criteria, examples and judgement of correctness. |
| Domain judgement | The ability to tell whether an output is right in practice and which errors matter. |
| Evaluator | The role that runs and records tests and can block a release. |
| Governance specialist | The role that sets and checks data, tool and approval rules for prompts. |
| Prompt author | A practitioner who drafts and tests prompts for a defined task. |
| Prompt owner | The person accountable for a prompt's purpose, version, tests and retirement. |
| Prompt role | A named responsibility for writing, owning, checking or governing prompts. |
| Title inflation | Giving a higher title without a wider scope of responsibility. |
| Upskilling | Developing existing staff's competencies rather than hiring new people. |
