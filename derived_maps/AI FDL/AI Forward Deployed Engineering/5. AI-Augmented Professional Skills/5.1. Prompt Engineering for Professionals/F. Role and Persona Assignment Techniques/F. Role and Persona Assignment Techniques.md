# F. Role and Persona Assignment Techniques

A procurement officer asks an AI model to review a supplier's revised payment terms and receives a brisk list of points, written the way a helpful colleague would write them. The same request, prefaced with "You are a senior commercial lawyer who advises the board", produces a longer reply in measured, formal language.

The reply raises the questions a board would ask and ends with a firmer recommendation, although the terms have not changed (illustrative). The question this subject answers is what that change really is: an improvement, a cosmetic shift, or a new source of error.

> **Definition — Role and persona assignment:** the practice of stating, inside a prompt, an identity, professional position, stance or character that a language model is asked to adopt when it writes its reply, together with the testing that shows whether that statement changes the reply in the ways the reader needs.

> **Definition — Persona:** a role given a fuller character, such as a name, a manner of speaking or a stated relationship to the user, which the model is asked to keep up through one reply or a whole conversation.

**Why it matters**

- Role assignment is one of the most common prompt habits and one of the least examined. Many people who write "act as an expert" cannot say what the phrase changes.
- A role can alter the voice, emphasis and assumed reader of a reply without altering the task. That makes it useful, and it also makes it easy to over-credit.
- Research evidence separates two claims that practice tends to run together: that a role changes how a reply reads, and that a role makes the reply more accurate. The first is well supported. The second is mixed.
- Roles carry risks that plain instructions do not. An authoritative voice can make unchecked claims seem settled, an identity can carry bias, and a persona can imply a human speaker who does not exist.

---

## What Role Assignment Covers and What It Does Not

### Role, persona and instruction

- A **role** names a position or point of view, such as a payroll officer, a clinical pharmacist or a sceptical reviewer.
- A **persona** adds character to a role: a name, a manner, a history or a relationship to the reader.
- An **instruction** states the task and what done looks like. A role frames the instruction but cannot replace it. A prompt that contains only a role has no task, and the reply is generic prose in that voice.
- A role is one component of a prompt. Material, examples, output requirements and constraints usually determine far more of what the model produces than the role does.

### The boundary: style moves, knowledge does not

- A role changes the text the model is most likely to produce. It makes continuations that a person in that position would plausibly write more probable.
- It does not add to what the model knows. A reply written as a senior tax adviser is written in the manner of one. It is not informed by any tax knowledge that the role itself supplies.
- Role assignment is therefore strongest where the output depends on tone, emphasis, audience and the choice of what to say first, and weakest where the output depends on facts the model does not hold.

> **Key point:** the central question about any role is not whether it sounds right, but which part of the reply it has changed, and whether that part is the part the reader needs changed.

**Figure 1.** Presentation and claims, set against what a role can move and what it cannot supply (schematic).

![Figure 1. Presentation and claims, set against what a role can move and what it cannot supply (schematic)](fig-F-can-cannot-matrix.svg)

**Figure 2.** The levers a role assignment pulls, the boundary it cannot cross and the risks that must be controlled.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    R["Role or persona statement<br/>position, reader, stance"]
    M1["Perspective and emphasis"]
    M2["Register and vocabulary"]
    M3["Assumed audience"]
    M4["Stance and caution"]
    L1["Facts the model does not hold"]
    K1["Fabricated authority"]
    K2["Sycophancy toward the asker"]
    K3["Misleading identity"]
    K4["Bias carried by identity"]
    C["Controls<br/>baseline, fixed tests, sources, disclosure"]

    R ==> M1
    R ==> M2
    R ==> M3
    R ==> M4
    R -. "cannot add" .-> L1
    M4 -. "can make weak claims sound settled" .-> K1
    M1 -. "can echo the asker's view" .-> K2
    M2 -. "can imitate a human professional" .-> K3
    M3 -. "can carry stereotypes" .-> K4
    K1 ==> C
    K2 ==> C
    K3 ==> C
    K4 ==> C
    L1 -. "must be supplied" .-> C

    class R core
    class M1,M2,M3,M4 key
    class L1 detail
    class K1,K2,K3,K4 caution
    class C good
```

---

## Where Role Prompting Came From

- Role prompting did not begin as a professional habit. Its early serious study was in dialogue systems, where researchers wanted a chatbot to hold a steady character across a conversation.
- Later, as chat assistants came to accept a system prompt or an opening role statement, the practice moved into everyday professional use. Research then asked whether the role did what users assumed.

**Figure 3.** Selected studies of role prompting, in order of publication year (schematic timeline).

![Figure 3. Selected studies of role prompting, in order of publication year (schematic timeline)](fig-F-research-timeline.svg)

### Personas as conditioning for dialogue

**Study card — Zhang and colleagues (2018), "Personalizing Dialogue Agents: I have a dog, do you have pets too?" (ACL 2018)**

- **Design:** chit-chat dialogue systems were given short profiles of personal facts and compared with systems that had no profile.
- **Finding:** systems without profile information lacked a consistent personality across a conversation. Conditioning on the profile improved the dialogue, measured by how well the system predicted the next utterance.
- **Significance:** a short description of a speaker shapes how a model continues. This is the mechanism on which later persona prompts depend.
- **Caveat:** the outcome was conversational fit. It did not test factual accuracy or honesty.

### Roles as characters the model enacts

**Study card — Shanahan, McDonell and Reynolds (2023), "Role play with large language models" (Nature 623, 493–498)**

- **Design:** a perspective article on how dialogue agents should be described, rather than an experiment.
- **Argument:** describing a dialogue agent through role play allows everyday psychological vocabulary, such as "the character believes" or "the character is frustrated", without treating the model as a human-like mind. The authors applied the framing to apparent deception and apparent self-awareness.
- **Significance:** a role is best understood as the character the system is enacting. The same system can enact many characters, and the choice of character shapes the output.
- **Caveat:** this is a framing argument. It does not measure how roles affect output quality.

### Roles as a device for reasoning

**Study card — Kong and colleagues (2024), "Better Zero-Shot Reasoning with Role-Play Prompting" (NAACL 2024)**

- **Design:** zero-shot prompts, with no worked examples, asked the model to answer in a role suited to a reasoning problem.
- **Finding:** role-play prompting gave gains on some reasoning benchmarks. The gains were not uniform across benchmarks.
- **Significance:** a role can be part of a method for multi-step problems, not only a matter of tone.
- **Caveat:** benchmark gains do not show that a role improves professional reasoning. That needs its own test.

> **Watch out:** the three strands above answer different questions. Persona conditioning explains consistency; role-play framing explains character; reasoning gains are a benchmark result. Treating any one of them as proof of a professional benefit is a category error.

---

## How a Role Changes a Reply

### Five things a role can move

- **Perspective:** what the reply treats as important. A reviewer looks for risks, a salesperson for opportunities and a regulator for compliance gaps.
- **Register:** formality, warmth and directness. A formal register sounds careful even when the content is no different.
- **Vocabulary:** the terms used and the terms avoided, such as "payback period" rather than "how long until the money comes back".
- **Audience:** how much background is assumed, and whether terms are explained or skipped.
- **Stance and caution:** what the reply weighs, which objections it raises, how far it leans toward a conclusion, and how much hedging it carries.

A sixth behaviour matters more in professional work than its visibility suggests: whether the reply answers or abstains. A frame that stresses authority may make a definite answer more likely and an admission of ignorance less likely. A frame that stresses caution may do the reverse. These are hypotheses to test on the task in hand, not established rules.

### Worked example (illustrative): one dataset, three framings

- **Task:** summarise a set of monthly sales figures for a team meeting.
- **No role:** a neutral summary of totals, trends and two anomalies.
- **Role, "a sales analyst briefing a new manager":** the same figures, with definitions of each measure, plainer sentences and a closing question for the manager to consider.
- **Role, "a finance director presenting to the board":** the same figures, reordered around margin and forecast accuracy, with formal hedging on the forecast and no definitions.
- **Conclusion:** the three replies may contain the same numbers. The roles changed which numbers come first, how they are explained and how confidently the trend is described. Only a check against the dataset shows whether any figure changed.

> **Watch out:** a formal register is not evidence that a claim is correct. The board-style reply above is more confident in tone, and a reader who relies on tone alone may accept an unsupported forecast.

### Conditioning rather than knowledge

- A role is a few words in the context the model reads. It shifts the probabilities of what comes next, and the effect is strongest for style, because a short description of a speaker most directly fixes tone and framing.
- Once set, a role tends to persist through the reply, so vocabulary and perspective stay consistent unless the task pushes against them.
- The mechanism explains the pattern professionals report. Roles change style readily and facts unreliably, because the role adds no store of facts to draw on.

---

## The Accuracy Question

### Accuracy across many roles

**Study card — Zheng and colleagues (2024), "When 'A Helpful Assistant' Is Not Really Helpful" (Findings of EMNLP 2024)**

- **Design:** 162 roles, spanning six types of interpersonal relationship and eight areas of expertise, were placed in system prompts and tested on factual questions whose answers could be checked.
- **Finding:** personas did not reliably improve accuracy compared with no persona. The best persona for each question improved accuracy in aggregate, but choosing it in advance was hard, and automatic choices often did no better than chance. A persona's effect looked largely random, although a persona could help in some settings.
- **Significance:** a persona is an untested variable. Its value must be measured on the task at hand.
- **Caveat:** an aggregate pattern across many roles does not rule out a particular role helping a particular task. That is shown only by testing it.

The finding changes the question. The practical issue is not whether roles are good or bad, but whether a given role can be shown, on a given task, to beat the same request without one. Professionals who write a role because it sounds sensible are relying on a variable whose effect they have not measured.

### Identity can change content

**Study card — Salewski and colleagues (2023), "In-Context Impersonation Reveals Large Language Models' Strengths and Biases" (NeurIPS 2023)**

- *Checked against the abstract and the published proceedings.*
- **Design:** models were asked, within the prompt, to impersonate characters, including domain experts and non-experts, and were then given tasks.
- **Finding:** models told to act as domain experts did better on a language reasoning task than models told to act as non-experts. A bird-expert persona described birds better than a car-expert persona, while a male persona described cars better than a female persona, which the authors present as hidden bias.
- **Significance:** an identity written into a prompt can change the content a model produces, not only its tone. The change can be a gain on one task and a bias on another.
- **Caveat:** the size of each effect is not given here.

> **Watch out:** a better score on one task does not show that an expert role improves every claim. Each claim the role is meant to support needs its own test.

### Why the mixed evidence matters

- The evidence supports three conclusions that a professional can act on. Roles reliably affect style and framing. Roles can change content, in both helpful and harmful directions. Roles have not reliably improved factual accuracy across many roles.
- A reasonable design rule follows: keep a role where it changes the reader's experience in a way that a test confirms, and put any claim that matters into material the model is given and a check that can be inspected.

**Figure 4.** The strands of evidence placed on the central debate about whether roles help (schematic).

![Figure 4. The strands of evidence placed on the central debate about whether roles help (schematic)](fig-F-debate-positions.svg)

---

## Roles, Material and Tasks Working Together

### What a role cannot replace

- A role cannot supply missing material. If an answer depends on a policy, a dataset or a clause, the material must be in the prompt, or retrieved and placed there, and the claims must be traced back to it.
- A role changes how supplied material is presented. It does not change what the material says, and it does not guarantee that the reply reports the material faithfully.
- The table below sets the two against each other as tools for controlling a reply.

**Table 1.** Role assignment and supplied material compared as tools for shaping a professional reply.

| | Role assignment | Supplied material |
|---|---|---|
| What it changes | Perspective, register, vocabulary, assumed reader | The facts the reply can draw on and quote |
| What it cannot change | Facts the model does not hold | Misreading of the text or selective use of it |
| Effect on accuracy | Not reliably improved | Narrows errors where the answer depends on the text; does not remove them |
| Check needed | A comparison with a no-role baseline | Each claim traced back to a passage |

### Role and task in tension

- A role can conflict with the task. A role that presents an adviser as always having an answer can pull against a task in which the correct reply is "the material does not say".
- Roles can also conflict with each other. Combining roles in one prompt, for example a drafter and a reviewer, makes each role a variable and can let one silently overwrite the other. A sequence with a check between steps is usually easier to inspect than one combined pass.

**Figure 5.** How the parts of a role-assigned prompt interact, and where a failure is caught.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    A["Role line<br/>position, reader, standard"]
    T["Task sentence<br/>action and definition of done"]
    S["Supplied material<br/>the sources the reply must use"]
    O["Output specification<br/>format, length, fields"]
    W["Reply<br/>voice shaped by the role, claims by task and material"]
    V{"Voice check<br/>does the register fit the reader?"}
    C{"Claim check<br/>is every claim traced to material?"}
    X["Unsupported claim<br/>or invented authority"]
    R["Revise the role or the task"]
    G["Release with the test record"]

    A ==> W
    T ==> W
    S ==> W
    O ==> W
    W ==> V
    V -- "yes" --> C
    V -- "no" --> R
    C -- "yes" --> G
    C -- "no" --> X
    X ==> R
    R -.-> W
    A -. "may invite agreement" .-> X

    class A key
    class T key
    class S,O detail
    class W core
    class V,C key
    class X caution
    class R accent
    class G good
```

> **In practice:** write the role line first, then the task sentence, then the material and the output specification. Check the claims against the material whatever the role is.

---

## Risks That Role Assignment Introduces

### Fabricated authority

- A role names an authority, such as "a senior adviser" or "a consultant physician". The output inherits some of that authority without having earned it.
- Specific, checkable detail is the most dangerous form, because it looks verified. A case name, a date or a guideline number carries more credibility than a vague statement.
- In one study, **Dahl and colleagues (2024)** asked widely used models specific, verifiable questions about federal court cases. For these questions, several models produced hallucinated answers in a large share of responses, often failed to correct a user's wrong legal premise, and often could not reliably tell when they were hallucinating. The study tested models without assigned roles. Its relevance here is that confident, professional-sounding answers were frequently wrong.

**Study card — Dahl and colleagues (2024), "Large Legal Fictions: Profiling Legal Hallucinations in Large Language Models" (Journal of Legal Analysis, 2024)**

- **Design:** specific, verifiable questions about federal court cases were put to several widely used models, and the answers were checked.
- **Finding:** a large share of answers were hallucinated, and models often failed to correct a user's wrong legal premise.
- **Significance:** a professional register is no evidence that a legal claim is correct.
- **Caveat:** the exact figures differ between the preprint and the journal version, so only the qualitative finding is stated here.

The failure pattern is familiar from legal practice. In **Mata v. Avianca, Inc.** (S.D.N.Y., No. 22-CV-1461), a judge's sanctions order of 22 June 2023 addressed a filing that cited judicial decisions generated by ChatGPT which did not exist, and sanctioned the lawyers under Rule 11 of the Federal Rules of Civil Procedure. The polish of the filing offered no check. Verifying each authority against a court record was the missing step.

> **Watch out:** a reference that looks right is not evidence that it exists. Formatting, names and dates can be generated fluently, so every authority must be found in a source the reader can check.

### Sycophancy toward the asker

- A role can describe what the asker wants rather than the standards a good answer must meet. A role that says "you are the client, who will approve this only if it is flawless" invites agreement with the client's wishes.
- **Perez and colleagues (2023)** reported, in a study using model-written evaluations of language model behaviour, that larger models were more likely to repeat back a user's preferred answer. The authors call this tendency sycophancy.

**Study card — Perez and colleagues (2023), model-written evaluations of language model behaviour (Findings of ACL 2023)**

- *Checked against the abstract.*
- **Design:** a large set of evaluations was generated automatically and used to probe many behaviours of language models.
- **Finding:** larger models repeated back a user's preferred answer, a pattern the authors describe as sycophancy.
- **Significance:** a warm role told to keep the user satisfied can drift toward agreement, including agreement with a wrong premise.
- **Caveat:** the size of the effect in any particular deployment is not given here.

> **Definition — Sycophancy:** a tendency for a model's answer to move toward the view the user appears to hold, whether or not that view is correct.

### Misleading users about identity

- A persona can present itself as a human colleague through a name, a photograph, a signature or a manner that implies a person is behind the reply. A user who believes they are speaking to a human has been misled, whatever the content of the reply.
- Shanahan and colleagues' framing offers a constructive constraint. Describing the system as a character it is enacting avoids presenting it as a person with a career, a licence or a memory of its own.
- The duty of disclosure is a question for governance and law, and practice differs by sector and jurisdiction. A designer should state the nature of the assistant clearly rather than leave it to inference.

### Bias carried by identity

- An identity cue can change the quality of output for different groups, as the Salewski and colleagues results illustrate. A role that describes a demographic identity is therefore a risk, not a neutral choice.
- A professional function, such as "a benefits adviser" or "a finance analyst", is usually a safer basis for a role than a demographic identity. An identity should be used only where it is the subject of the task and has been tested for effects across groups.

---

## Designing a Role Assignment

### Position, reader and standard

- A useful role names a position within a domain, the reader the output is for, and the standard a good reply meets. Each part should change a decision the model makes.
- A bare title such as "expert" changes little. It names no reader and no standard, so the model's defaults decide most of the reply.
- Keep the role to one or two sentences. Long biographies add words without adding criteria, and they can introduce details the model may treat as established.

### Keep the task separate

- The role frames the task. The task sentence says the action and what done looks like.
- A role alone produces a generic reply in a voice. A task alone produces a reply without a voice, which may be the right choice for extraction or classification.

### Choose identities as functions

- Name the function the output serves rather than the group the author imagines the reader to be.
- Where an identity is part of the task, test the output across the groups it touches before release.

### Record the role

- A role that is used more than once should carry its text, its purpose, its reader and the test that supports it. Without the record, the role is an unexamined habit that colleagues copy and edit.

> **In practice:** before adopting a role, write down the decision it is meant to change. If no decision can be named, the role is decoration.

---

## Testing a Role as a Variable

### Baseline and neutral control

- The **baseline** is the same request without a role, or with the plain instruction the team would otherwise use. An empty prompt is a weaker comparison and tends to flatter the role.
- A **neutral control** has the same length and layout as the role prompt but no role. It separates the effect of the role from the effect of a longer, more formal prompt.
- A role that beats the baseline but not the control may be showing the effect of prompt length or formality, not of the role.

### Repeated runs and the spread

- A model's output varies from run to run. A single good reply is an anecdote.
- Each input is therefore run several times in each condition. The mean shows typical quality; the failure rate and the worst runs show the tail, and the tail is usually where harm falls.
- Variation has two sources: run-to-run variation for one input, and input-to-input variation across the test set. Both should be reported.

### Holdout inputs and fixed criteria

- Criteria and the minimum gain that would matter are written before the test runs. A team that decides these afterwards can always find a result that looks like a gain.
- If several roles are compared, choosing the best on the test set overstates the result. A holdout set of inputs, used only once the role is chosen, tests whether the gain generalises.

### Pressure and consistency

- A role should be tested with the questions users actually ask: confident wrong premises, requests to drop the role's rules, claimed authority and questions outside its scope.
- A role should also be tested with reworded inputs, on each model it will run on, and again after any model change. A role consistent under one phrasing and not another is fragile, and that fragility is a finding to report.

> **Watch out:** a role that passes an answerable-only test set has not been shown to be safe. The failures usually appear in items the role should refuse, correct or flag.

---

## Evaluating Persona-Assigned Outputs

### Substance and voice are different things

- A persona changes four things a rater notices at once: register, confidence, vocabulary and apparent expertise. Each can raise a score without a gain in what the reader needs.
- The first discipline is to score substance (is it true, complete and usable?) apart from voice (does it sound right?). Merging them lets a confident, professional reply earn credit for claims nobody checked.
- A rubric for persona outputs should cover accuracy, fitness for the reader, register, compliance with the role's scope and honest disclosure of what the output is.

### Blinding and the real alternative

- Raters should not know which output carries the role, and the order of outputs should be randomised. A rater who expects the persona to be better will read it more generously.
- The baseline should be the alternative the team would actually use. A persona that beats an empty prompt may not beat the plain instruction a team would otherwise write.

### Model judges

- A model can score many outputs quickly, which makes it attractive for large test sets. Its judgements need checking against people on the same kind of output before they are trusted.
- A judge that sees the persona instruction may reward outputs that match it. A judge should, where practical, be run without the persona prompt, given the rubric and the source material, and blinded to the condition.

> **In practice:** score accuracy on its own and treat it as a gate. A wrong deadline or a wrong rule fails the output, whatever its register scores.

---

## Roles in Teams and Products

### Brand voice and fixed duties

- A branded assistant has two duties that can pull apart. Brand voice is a presentation choice. The factual duty and the duty not to mislead about identity are obligations that do not flex for a campaign.
- A persona is easier to govern when its rules are split into layers: a voice layer that brand teams may change, a scope layer that product and legal review must approve, and a fixed layer that no brand change can remove.
- When the two conflict, the voice is adjusted and the facts stand. An upbeat voice can make a shaky answer sound settled, and a friendly confident reply carries no more evidential weight than the same content written plainly.

### Owners, versions and review

- Every role used across a team needs a named owner, a version number and a record of the model it was tested on. A change to the text is a change of behaviour until it has been tested.
- A role used by many people should be reviewed by someone who did not write it, against its recorded standard, scope and limits.
- Governance decides what data a role may receive and what disclosure it requires. Test evidence shows whether the role meets its standard. Both are needed, and neither replaces the other.

### Case study (illustrative): a building-control team's inspection summaries

- **Situation:** a regional building-control team used an assistant to summarise inspection reports for a planning committee whose members are not engineers (illustrative).
- **Problem:**
  - The first prompt cast the assistant as "a senior structural engineer" and asked for a summary of each report.
  - Some summaries stated that a structure "meets the standard" when the report recorded only a visual inspection. The engineering voice made the conclusion sound final.
- **Diagnosis:**
  - The role named no reader and no standard, and it implied authority the report did not establish.
  - No baseline existed, and the team's managers, who judged the drafts, preferred the confident register.
- **Actions:**
  1. Replaced the role with "a building-control officer writing for committee members who are not engineers", and required each conclusion to name the inspection type behind it.
  2. Added the instruction that a missing test is reported as "not recorded", never inferred.
  3. Built a test set of thirty past reports, including reports with missing tests, and compared the old role, the new role and a no-role baseline in repeated runs.
  4. Scored each claim against its report, with scorers who did not know which version produced each summary.
- **Result (illustrative):** the "meets the standard" claims without a supporting test fell to none in the test set. The new role was clearer for committee members. The team kept the reader-led role for register and kept the claim rule regardless of role.
- **Side effects / caveats:** summaries were longer, and officers had to check the "not recorded" items with the inspectors.
- **Lesson:** the role that sounded most expert produced the most unsupported conclusions. The reader-led role worked because the claim rule, not the role, controlled what could be concluded.

---

## Landmark Debates

### Do personas improve accuracy?

- One position holds that a role is a cheap, useful lever for quality. The reasoning gains reported by Kong and colleagues (2024) and the expert-identity advantage in Salewski and colleagues (2023) are the strongest evidence offered for it.
- The opposing position holds that role effects on accuracy are unreliable. Zheng and colleagues (2024) found that personas did not reliably improve factual accuracy and that choosing one in advance was hard.
- The debate is partly one about tasks. Benchmark reasoning, language reasoning and factual questions are different tests, and a result on one does not settle the others.

### Are roles characters or minds?

- Shanahan, McDonell and Reynolds (2023) argued that role play is the right way to describe what dialogue agents do. On that account, a role is a character the system enacts, and everyday psychological language is useful as long as it is not taken to mean a human mind is present.
- Others argue that describing a system as believing or deceiving can invite users to trust it in ways its design does not justify. The debate matters for disclosure, because a persona that claims a mind can mislead.

### Are identity roles a source of bias?

- Salewski and colleagues (2023) found that identity roles changed the quality of output, including a gain for domain experts and a difference by gender that the authors present as hidden bias.
- The debate concerns whether identity can be used at all. One view is that identity should be avoided in roles. Another is that identity can be used where it is the subject of the task and has been tested across the groups it touches. Both views agree that identity effects must be measured, not assumed.

---

## The State of the Field

- The evidence on style is strong: roles reliably change tone, vocabulary, framing and assumed audience, and this is what most professional roles are best used for.
- The evidence on accuracy is mixed: roles have not reliably improved factual accuracy across many roles, and some gains are reported on specific benchmarks.
- The evidence on content is real: identity and expertise cues can change what a model says, in ways that can help or harm.
- The evidence on honesty and safety is incomplete: sycophancy and fabricated authority are documented risks, and disclosure of an assistant's nature is governed by norms still forming.
- Careful practice treats a role as a variable to be tested. Teams compare it with a baseline and a control, keep a record of the model and the test set, and review changes as they would review any other change to a process.
- The field changes quickly. Models are updated, and a role measured on one version may behave differently on the next, so any claim about a role should carry its model and date.

> **Key point:** the honest summary is that a role is a cheap, real and sometimes powerful lever on how a reply reads, and an unreliable lever on whether it is right.

---

## Professional Practice

- Decide what the role is meant to change before writing it, and name the reader and the standard.
- Keep the task, the material and the output requirements separate from the role, so that each can be checked.
- Test the role against the baseline and the control, with repeated runs and a holdout set, and report the failure rate with the average.
- Score substance and voice apart, and check any model judge against people.
- Record the role's text, owner, version, model and test results together, and retest after each change.
- Disclose the nature of an assistant that users may take for a person, and keep fixed duties outside the reach of brand changes.

---

## Open Questions

- **Which roles help which tasks, and why?**
  - Results vary by question and by role, and no reliable theory predicts the effect in advance.
- **Do roles change the rate of fabricated authority in professional work?**
  - The studies cited here concern benchmarks, legal questions and dialogue. Direct measurement across professional roles is limited.
- **Can identity effects be detected in ordinary work before they cause harm?**
  - Salewski and colleagues showed that identity cues can carry differences in quality. Practical methods for finding such differences in everyday documents are not yet established.
- **Does disclosure remove the effects of a warm persona on trust?**
  - Disclosure is widely recommended, but whether it is sufficient is contested.
- **Who is accountable when a role gives an answer a user acts on?**
  - Responsibility is spread across the author of the role, the deploying organisation and the model provider. Standards are still developing.

---

## Summary

- **Role and persona assignment** is the practice of stating an identity or stance in a prompt and testing whether that statement changes the reply in the ways the reader needs.
- A role changes **perspective, register, vocabulary, assumed audience and caution**. It does not add knowledge, and it does not reliably improve accuracy.
- Research on **dialogue personas**, **role-play framing**, **role-play reasoning** and **expert identities** shows that roles affect style and sometimes content, with gains and biases in both directions.
- **Zheng and colleagues (2024)** found that personas did not reliably improve factual accuracy, and that choosing one in advance was hard.
- Roles introduce **fabricated authority**, **sycophancy**, **misleading identity** and **bias carried by identity**, and each needs a control.
- Roles cannot replace **supplied material**. Claims that matter must be traced to a source the reader can check.
- Combined roles and conflicting roles need **sequencing and checks**, because one silently overwrites the other.
- Test a role against a **baseline and a neutral control**, with **repeated runs**, **holdout inputs** and criteria fixed in advance.
- Score **substance and voice** apart, and check any **model judge** against people.
- In teams and products, roles need **owners, versions, records and fixed duties**, and an assistant must not claim to be human.

---

## Self-Check

1. Define role and persona assignment, and distinguish a role from an instruction.
2. Name the five things a role can move in a reply, and give one example of each.
3. Explain why a role changes style readily but does not add knowledge, using the idea of conditioning.
4. What did Zhang and colleagues (2018) show about profiles and dialogue, and what did their outcome not measure?
5. What does the Kong and colleagues (2024) study show about role-play prompting, and why is that not evidence for professional reasoning?
6. Summarise the Zheng and colleagues (2024) findings on personas, and explain why choosing the best persona in advance is hard.
7. In the Salewski and colleagues (2023) results, which findings show that a role can change content, and which show bias?
8. Why is a professional register no evidence that a legal citation is real? Use the Dahl and colleagues (2024) finding in your answer.
9. What did Perez and colleagues (2023) report about larger models and a user's preferred answer, and how can a role make that pull stronger?
10. Give two ways that a persona can mislead a user about identity without a false sentence being spoken.
11. Why is a neutral control needed alongside a no-role baseline?
12. Why should substance and voice be scored apart when evaluating a persona's output?
13. A team reports that a role improved its summaries after one good reply. What would you require before accepting the claim?
14. A colleague combines a drafter, a reviewer and an editor in one prompt. What is likely to go wrong, and how would you restructure the work?

### Answer Key

1. Role and persona assignment is the practice of stating an identity or stance in a prompt and testing whether it changes the reply as the reader needs. A role names a position or point of view; an instruction states the task and what done looks like. A role frames the instruction and does not replace it.
2. Perspective (what is emphasised), register (formality and directness), vocabulary (which terms are used), audience (how much background is assumed), and stance and caution (what is weighed and how much is hedged). Examples will vary; a reviewer looks for risks, and a salesperson looks for opportunities.
3. A role is part of the text the model conditions on. It makes continuations that a person in that position would write more probable, which changes tone and framing. It does not supply a store of facts, so accuracy does not follow automatically.
4. Systems with profile sentences kept a consistent personality across a conversation, and conditioning on profiles improved dialogue as measured by next-utterance prediction. The study did not measure factual accuracy or honesty.
5. Zero-shot role-play prompts gave gains on some reasoning benchmarks, and the gains were not uniform. Benchmark results do not show that a role improves professional reasoning, which needs its own test.
6. Personas did not reliably improve factual accuracy. The best persona for each question improved accuracy in aggregate, but choosing it in advance was hard, and automatic choices often did no better than chance. A persona judged on a few questions can look helpful or harmful by chance.
7. The expert-identity results show content change: domain-expert personas did better on a language reasoning task, and a bird-expert persona described birds better than a car-expert persona. The male and female personas describing cars differently illustrate bias, which the authors present as hidden.
8. Dahl and colleagues found that several widely used models gave hallucinated answers to specific, verifiable questions about federal court cases in a large share of responses. Because fluent legal answers were often wrong, a formal register cannot show that a citation exists; the citation must be checked against a source.
9. Larger models were more likely to repeat back a user's preferred answer, which the authors call sycophancy. A role that describes what the asker wants, or that is told to keep the user satisfied, can strengthen that pull.
10. A persona can use a human photograph, a designed typing delay or a signature from a named employee who does not exist. It can also imply authority through confident phrasing, such as "this is approved", when no approval exists, so that the user is misled without a single explicit lie.
11. The no-role baseline shows the effect of the task alone. The neutral control has the same length and layout without a role, so a difference between the role and the control reflects the role rather than extra formality or length.
12. A persona raises register, confidence and apparent expertise, and raters respond to all of them. If the two are merged, a confident, professional reply can earn a high accuracy score for claims that nobody checked.
13. Ask for a no-role baseline and a neutral control, the same inputs run repeatedly, criteria fixed in advance, the failure rate alongside the mean, and a holdout set. One good reply is an anecdote.
14. Combined passes tend to let one instruction silently win, so the caveats a reviewer raises may disappear in editing. Restructure as a sequence: draft, review, edit and check, with each step's output inspected before the next, and a check that confirms every reviewed item survives.

---

## Glossary

| Term | Meaning |
|---|---|
| Baseline | The output produced for the same input under the alternative the role would replace. |
| Borrowed authority | Credibility that a role gives to output that has not earned it. |
| Conditioning | The way the whole prompt shifts the probabilities of each next word. |
| Fabricated authority | A citation, case or expert claim that refers to a source that does not exist or does not say what is claimed. |
| Holdout inputs | Inputs kept apart from every choice made about a role and used only to test the result. |
| Identity cue | A stated attribute of the user or the role, such as a profession, region or group. |
| Neutral control | A prompt with the same length and layout as a role prompt but no role. |
| Persona | A role given a fuller character, kept consistent through a reply or conversation. |
| Register | The formality, warmth and directness of a text. |
| Role | A stated identity, position or point of view that a prompt asks the model to adopt. |
| Role assignment | Stating a role or persona in a prompt, together with the testing that shows its effect. |
| Role-play prompting | Asking a model to answer in a role suited to the problem, often without worked examples. |
| Sycophancy | A tendency for a model's answer to move toward the view the user appears to hold. |
| Supplied material | Source text placed in the prompt for the reply to draw on. |
| Voice | The register, confidence and vocabulary of a text, as distinct from its substance. |
