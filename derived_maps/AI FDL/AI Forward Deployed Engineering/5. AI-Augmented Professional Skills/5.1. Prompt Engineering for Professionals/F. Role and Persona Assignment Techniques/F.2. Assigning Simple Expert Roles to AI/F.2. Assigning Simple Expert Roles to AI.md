# F.2. Assigning Simple Expert Roles to AI

A treasury analyst must explain a currency hedge to the sales team by the end of the day. Her first prompt opens with "You are an expert in finance" and returns a dense, technical answer that the sales team cannot use. Her second prompt names a specific position, the reader and the standard in one sentence, and the reply is usable on the first attempt. Both prompts contain a role. Only the second tells the model what the role is for (illustrative).

> **Definition — Role line:** one sentence at the start of a prompt that names a specific professional position, the reader the output is for, and the standard that a good reply must meet.

**Why it matters**

- Many prompts use a role badly. The role is a generic title, such as "expert", which tells the model little about register, audience or what good looks like.
- A specific role line turns a loose request into a set of choices the model can follow: how formal to be, how much to explain, which terms to define and which to leave out.
- A bare title does not reliably improve accuracy. Zheng and colleagues (2024) found that persona effects were hard to predict, which is a reason to test role lines rather than assume they help.
- A role line that is too grand can make a reply sound settled. Tone is then mistaken for reliability.

---

## What a Good Role Line Contains

### Four parts, each doing one job

- **Position:** a specific professional role within a domain.
  - "A payroll compliance officer" does more work than "an expert in HR".
  - *e.g.* the word "compliance" pulls in the vocabulary of obligations, deadlines and exceptions.
- **Reader:** who will read the reply and what they already know.
  - *e.g.* "for line managers who have never processed a payslip".
- **Standard:** what a good reply looks like for that reader.
  - *e.g.* "plain English, one worked example, no unexplained acronyms".
- **Purpose:** the job the reply does, such as briefing, reviewing, drafting or deciding.
  - *e.g.* "so that the manager can answer staff questions this week".

**Table 1.** A vague role line and a specific one, compared across the attributes that matter.

| Attribute | Vague role line | Specific role line |
|---|---|---|
| Register | Left to the model's default | Set by the stated standard |
| Reader | Implied, usually a generalist | Named, with a known background |
| Vocabulary | Unpredictable | Constrained by the reader's terms |
| Main risk | An authoritative tone with no clear job | The role still has to be checked against the facts |

> **Key point:** a role line is useful when each part changes a decision the model has to make. If a part changes nothing, it is decoration.

---

## Writing the Instructions Around the Role

### The role frames; the task does the work

- The role line sets the frame, and the task sentence says what to do.
- A role does not replace an instruction. "You are a payroll officer" with no task produces a generic reply in that voice.
- Keep the role line to one or two sentences. A long backstory adds words without adding criteria, and it can introduce details the model may treat as established.
- The usual order is role first, then task, then context, supplied material, output format and constraints.

**Figure 1.** The anatomy of a role line within a complete instruction.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    R["Role line<br/>one sentence at the start"]
    P["Position<br/>a specific professional role"]
    A["Reader<br/>who the reply is for"]
    S["Standard<br/>what a good reply meets"]
    U["Purpose<br/>the job the reply does"]
    T["Task sentence<br/>the action and what done looks like"]
    O["Output specification<br/>format, length and fields"]

    R ==> P
    R --> A
    R --> S
    R --> U
    R -. "frames the task, does not replace it" .-> T
    T ==> O

    class R core
    class P,A,S,U key
    class T good
    class O detail
```

### Surrounding parts that the role cannot supply

- **Context:** the facts the model cannot know, such as an internal policy, the reader's situation or the date that applies.
- **Supplied material:** the text to work on, clearly separated from the instructions so that it is not mistaken for them.
- **Output specification:** the fields, length and tone of the reply, so that it can be checked and used.
- **Constraints:** what to avoid, and which sources are allowed.

**Figure 2.** The parts of a prompt around a role line, read from top to bottom (schematic).

![Figure 2. The parts of a prompt around a role line, read from top to bottom (schematic)](fig-F2-prompt-skeleton.svg)

---

## Before and After

### Worked example (illustrative): explaining a currency hedge

- **Situation:** a treasury analyst must explain a currency hedge to sales staff who have no finance training.
- **Before:**
  - Prompt: "You are an expert in finance. Explain currency hedging."
  - Reply (illustrative): dense and accurate in places, but it uses forward contracts, options and basis risk without defining them, and runs to several pages.
  - Outcome: the sales team cannot use it.
- **After:**
  - Prompt: "You are a treasury analyst writing for sales staff with no finance training. Explain what a currency hedge is and why the company uses one, in plain English and in no more than 120 words. Define any financial term the first time it appears. End with one sentence that a salesperson can say to a customer."
  - Reply (illustrative): a short explanation using a familiar analogy, one defined term and a closing sentence that a salesperson could say.
- **Conclusion:** the second prompt contains no more expertise than the first. It contains more decisions.

**Figure 3.** Revising a vague role line one part at a time.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    V["Vague role line<br/>You are an expert in finance"]
    P1["Add a position<br/>treasury analyst at a manufacturer"]
    P2["Name the reader<br/>sales staff with no finance training"]
    P3["State the standard<br/>plain English, 120 words, terms defined"]
    P4["State the purpose<br/>so sales can answer customer questions"]
    G["Specific role line<br/>and a clear task sentence"]

    V ==> P1 ==> P2 ==> P3 ==> P4 ==> G

    class V caution
    class P1,P2,P3,P4 key
    class G good
```

> **Watch out:** adding parts is not the same as adding length. Each part should change a choice the model makes; a paragraph of biography changes none of them.

---

## Three Simple Roles in Practice

### Briefing frontline staff (illustrative)

- **Role line:** "You are a data protection officer briefing call-centre staff, who have a few minutes and no legal background."
- **Before:** the reply quoted article numbers from the regulation and defined each lawful basis for processing in full.
- **After:** the reply gave the three things staff must do, in order, and the one situation in which they must escalate.
- **Lesson:** the reader's time and background decided what to include.

### Reviewing a project update (illustrative)

- **Role line:** "You are a delivery manager reviewing a status update before it goes to a steering group that meets monthly."
- **Before:** "The update looks well structured overall." This is generic praise and says nothing about the project.
- **After:** the reply listed three claims in the update that were not supported by a date or an owner, and asked for each to be evidenced.
- **Watch out:** the role gives the model no experience of this project. It can only check what the update itself says, so the reply is a review of the text, not of the work.

### Drafting a job advertisement (illustrative)

- **Role line:** "You are an in-house recruiter writing for graduates who have not yet worked in this sector."
- **Before:** a long list of requirements, with sector jargon used throughout.
- **After:** a short description of the role, three must-have skills, and a plain explanation of the sector's terms.
- **Lesson:** naming the reader changed both the length and the vocabulary without changing the facts about the job.

---

## When a Role Helps and When It Misleads

A role is a lever for some tasks and a liability for others. Table 2 sets out the difference.

**Table 2.** Common professional tasks, when a role helps and when it misleads.

| Task | A role helps when | A role misleads when |
|---|---|---|
| Explaining to a defined reader | The reader's needs and register are clear | The explanation skips steps the reader needs |
| Changing register for an audience | The required tone is a matter of style | Style is used to disguise uncertain content |
| Answering factual questions | Rarely a reliable lever on its own | The reply sounds expert and its facts are unchecked |
| Weighing judgements with real stakes | The role states the criteria to weigh | The role's authority replaces checking |
| Using an identity-based role | The identity is itself the subject, and it is tested | The identity carries stereotypes into the output |

**Figure 4.** Where a role line earns its place, by the task's dependence on facts and on register (schematic).

![Figure 4. Where a role line earns its place, by the task's dependence on facts and on register (schematic)](fig-F2-role-matrix.svg)

> **Watch out:** a senior tone is not evidence of accuracy. The Dahl and colleagues (2024) study of legal questions found that model answers were often hallucinated and that models often failed to correct a user's wrong legal premise. A role that sounds authoritative needs the same verification as any other output.

> **Watch out:** identity-based roles can carry bias. In a study that is checked here against its abstract, Salewski and colleagues (2023) found that a model asked to be a man described cars better than one asked to be a woman, which the authors present as hidden bias. A professional role should describe a function, such as "a finance analyst", rather than a demographic identity, unless the identity is the subject of the task and has been tested.

> **Key point:** a role cannot supply missing material. If the answer depends on facts the model does not have, the role must be paired with the source text.

---

## Fixing a Role Line That Misleads

Most problems with a role line can be traced to a small number of causes. The diagram sets out the four checks that usually reveal them.

**Figure 5.** Diagnosing and fixing a role line that is not producing a useful reply.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    C1{"Does the reply sound certain<br/>while citing nothing checkable?"}
    F1["Add a checking criterion and<br/>require traceable sources"]
    C2{"Does the role name a group<br/>that the task does not need?"}
    F2["Replace the identity with the<br/>professional function and test it"]
    C3{"Does the role contradict the task,<br/>such as legal framing for a rota?"}
    F3["Align the role with the task<br/>or remove it"]
    C4{"Does the role run to several<br/>sentences of backstory?"}
    F4["Cut it to one sentence of<br/>position, reader and standard"]
    OK["Keep the role line and test it<br/>against a no-role baseline"]

    C1 -- "yes" --> F1
    C1 -- "no" --> C2
    C2 -- "yes" --> F2
    C2 -- "no" --> C3
    C3 -- "yes" --> F3
    C3 -- "no" --> C4
    C4 -- "yes" --> F4
    C4 -- "no" --> OK

    class C1,C2,C3,C4 key
    class F1,F2,F3,F4 accent
    class OK good
```

---

## Testing a Role Line Before Relying On It

- **Three versions:** no role, a generic title such as "expert", and the specific role line.
- **Same inputs:** five or more, including typical cases and awkward ones, run more than once.
- **Criteria written in advance:**
  - the reply suits the named reader;
  - required items are present;
  - every factual claim can be traced to supplied material;
  - the length and format are met.
- **Decision:** keep the specific version only where it wins on the criteria across inputs. A title that wins on tone alone is a style choice, not a reliability gain.

### Case study (illustrative): customer letters at a utilities company

- **Situation:** a utilities company's customer team used an AI model to draft letters to customers who had been overcharged.
- **Problem:**
  - Letters were long and formal, and some did not state a next step.
  - Staff could not tell which letters were safe to send without rewriting them.
- **Diagnosis:** the role line was "You are an expert customer-service writer". It named no reader, no standard and no purpose.
- **Actions:**
  1. Replaced the title with a specific role line: a team lead writing to a customer who has been overcharged, in plain English, with one clear next step.
  2. Supplied the billing facts as separate material, and specified three headed parts for the reply.
  3. Tested the old and new versions on twenty past complaints, scored for plainness, correctness of the stated amount and presence of a next step.
- **Result (illustrative):** the revised version produced shorter letters, and most test letters included a next step. The test caught two wrong amounts, which led to a rule that every amount must come from the supplied billing record.
- **Side effects:** complex disputes needed longer letters, so the team wrote a separate role line for them.
- **Lesson:** the specific role line improved usefulness, and the test found the errors that no role could prevent.

---

## Open Questions

- **Does a specific professional role beat a plain, well-specified instruction across tasks?**
  - Evidence on personas is mixed, and the comparison is rarely run on everyday professional work.
- **Which identity cues are safe to use?**
  - Identity effects can be large and hidden, and no general rule yet separates safe cues from unsafe ones.
- **How should a useful role line be stored for reuse?**
  - Teams rarely keep role lines with their test results, so a tested role is easily lost or copied without its evidence.

---

## Summary

- A **role line** is one sentence naming a **position**, a **reader**, a **standard** and a **purpose**.
- A specific role line changes the decisions the model makes; a generic title mainly changes the tone.
- The **task sentence** does the work. The role frames it and does not replace it.
- Surround the role with **context, supplied material, output specification and constraints**.
- Compare a role line with **no role** and with a **generic title** before relying on it.
- Role lines help most for **register and audience**, and least for **facts**, where the material must be supplied and checked.
- An authoritative tone is not evidence of accuracy. Verification is still required.
- **Identity-based roles** can carry bias. Prefer a professional function, and test any identity used.
- When a role misleads, the usual causes are missing checks, identity cues, contradiction with the task and excessive backstory.

---

## Self-Check

1. What are the four parts of a role line, and which decision does each change?
2. Why is "You are an expert in finance" a weak role line for explaining a hedge to sales staff?
3. Explain why a role does not replace the task sentence, using an example.
4. Give the usual order of the parts of a prompt around a role line, and say why the role comes first.
5. In the currency-hedge example, the second prompt contains no more expertise than the first. What does it contain instead?
6. Why should a role line not contain a long biography, even when the biography is accurate?
7. In the briefing example for call-centre staff, what decided what the reply included?
8. Why could the delivery-manager role not show that a project update is wrong about the work itself?
9. Which tasks does Table 2 suggest a role helps most, and which does it mislead most?
10. What did Salewski and colleagues find about identity-based roles, and what does that imply for choosing a professional function?
11. A reply sounds authoritative and cites no checkable source. Which diagnosis in the figure applies, and what is the fix?
12. Design a three-version test for a role line used to draft customer letters. Name the criteria and the decision rule.
13. In the utilities case, why did the team supply the billing facts as separate material rather than in the role line?
14. A colleague says a role line "obviously works" because the reply reads well. What would you ask for before accepting that claim?

### Answer Key

1. Position names the specific professional role, which pulls in domain vocabulary. Reader determines the background assumed and what is explained. Standard sets the criteria a good reply meets, such as plainness or caution. Purpose fixes the job the reply does, such as briefing or reviewing.
2. It names no position for the explanation, no reader and no standard. The model's default register and vocabulary are left to chance, and the tone is that of an expert without a clear job.
3. A role line such as "You are a payroll officer" states who speaks. Without a task sentence such as "Explain the new overtime rule in four bullets", the model has no action to take, so the reply is a generic piece of payroll prose.
4. Role, then task, then context, supplied material, output specification and constraints. The role comes first because it frames how the rest is read.
5. It contains more decisions: a named reader, a register, a length limit, a required definition and a closing sentence for the salesperson. These are what made the reply usable.
6. The biography adds words but no criteria. It can introduce details the model may treat as established, and it does not change any decision about register, reader or standard.
7. The reader's limited time and lack of legal background decided what was included. The role line named both, and the reply gave the actions and the escalation point rather than the legal detail.
8. The role gives no access to the project. It can only check what the update says and whether claims are supported within the text, which is a review of the document rather than of the work.
9. Table 2 suggests that a role helps most for explaining to a defined reader and changing register. It misleads most for factual answers, judgements with real stakes where authority replaces checking, and identity-based roles.
10. A model asked to be a man described cars better than one asked to be a woman, which the authors present as hidden bias. The implication is that identity roles should be avoided, or tested, and a professional function is a safer basis for a role.
11. The first check applies: the reply is certain and cites nothing checkable. The fix is to add a checking criterion and require traceable sources from the supplied material.
12. Three versions: no role, a generic title and the specific role line, run on the same letters several times. Criteria: plainness for the customer, correct amounts, presence of a next step, and length. Decision rule: keep the specific version only if it wins on the criteria across the test set.
13. Separate material keeps the facts distinct from the instructions, so that the model is less likely to mistake the billing record for guidance, and so the team can check each amount against its source.
14. Ask for the no-role and generic-title comparisons, the same inputs, criteria written in advance and scores. A reply that reads well is a judgement about style, which does not show that the role improves what the reader needs.

---

## Glossary

| Term | Meaning |
|---|---|
| Identity-based role | A role defined by a demographic or group identity rather than a professional function. |
| Position | The specific professional role named in a role line. |
| Purpose | The job the reply is meant to do, such as briefing, reviewing or deciding. |
| Reader | The person or group the reply is written for, and what they already know. |
| Role line | One sentence naming a position, reader, standard and purpose at the start of a prompt. |
| Standard | The criteria that a good reply must meet for its reader. |
| Supplied material | Source text placed in the prompt for the reply to work on, kept separate from instructions. |
| Task sentence | The instruction stating the action required and what done looks like. |
| Generic title | A role such as "expert" that names no position, reader or standard. |
| No-role baseline | The same task run without any role, used for comparison. |
