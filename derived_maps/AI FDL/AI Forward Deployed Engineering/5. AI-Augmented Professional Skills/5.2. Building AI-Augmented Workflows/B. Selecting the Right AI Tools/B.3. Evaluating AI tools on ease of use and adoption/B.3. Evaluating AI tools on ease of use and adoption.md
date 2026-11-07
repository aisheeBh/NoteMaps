# B.3. Evaluating AI tools on ease of use and adoption

A finance team buys a drafting assistant after a convincing demonstration. Three weeks later the licence is active for all forty staff, but only six people use it more than once a week. The others tried it, found that their templates did not paste cleanly, decided that checking the output took as long as writing it, and went back to their old routine.

The tool was not technically broken and the demonstration was not false. The tool simply did not fit the way the team worked, and nobody measured that before the purchase.

> **Definition — Adoption:** the extent to which intended users start using a tool, keep using it, and use it for the purpose it was chosen for.

> **Definition — Ease of use:** the degree to which a person believes, or can show by performance, that using a tool requires little effort, few steps and little mental strain to reach a result they need.

**Why it matters**

- A tool that is not adopted delivers no value, however capable it is.
- Ease of use and usefulness are different things. A tool can be easy and useless, or useful and so hard to use that people avoid it.
- A purchase decision based on a demonstration tests the best case. Adoption depends on the ordinary case, repeated over weeks.
- Most of what is measured in evaluations is self-reported. Experienced evaluators learn to check self-reports against behaviour.

> **Key point:** evaluate ease of use by watching people complete real tasks, and evaluate adoption by watching whether they keep doing so after the novelty has worn off.

---

## Why people adopt technology: the acceptance models

Researchers of information systems have spent decades asking why people adopt tools. Two models are used widely and are the basis for most adoption surveys. Both are general models of technology use, not models fitted specifically to generative AI, so they are used here as frameworks for questions rather than as predictions.

### The Technology Acceptance Model

> **Definition — Perceived usefulness:** the degree to which a person believes that using a system will improve their job performance.

> **Definition — Perceived ease of use:** the degree to which a person believes that using a system will be free of effort.

The model is a widely used framework in research on technology acceptance. It treats the two beliefs as the core drivers of whether people adopt a system. The framework was developed for organisational information technology rather than for generative AI, so its predictions for AI tools are a hypothesis to test rather than an established result.

- **How the two beliefs are used:** perceived usefulness is treated as the more direct influence on intention to use, while perceived ease of use is treated as shaping the belief that a tool is useful, since a tool that takes less effort can deliver results that seem more valuable.
- **How to apply it:** ask users separately how useful and how easy a tool is, then check whether their use follows the answer to the first question more closely than the second.

> **Watch out:** the model describes beliefs about a tool, not its objective usability. Two users with the same tool can hold different beliefs, and the beliefs drive the adoption decision.

### The unified model

> **Definition — Unified Theory of Acceptance and Use of Technology (UTAUT):** a unified framework that groups the drivers of technology acceptance found in several earlier models into four determinants of intention to use technology.

- **Performance expectancy:** the belief that the system will help the person do their job better. It corresponds closely to perceived usefulness.
- **Effort expectancy:** the belief that the system will be easy to use. It corresponds closely to perceived ease of use.
- **Social influence:** the belief that people who matter to the user think they should use it.
- **Facilitating conditions:** the belief that organisational and technical support exists to make the use possible, such as training, help desks and compatible equipment.

**Figure 1.** A schematic of the Technology Acceptance Model: beliefs about usefulness and ease shape attitude, intention and use.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222

    X["External factors<br/>training, design, organisation"]
    U["Perceived usefulness"]
    E["Perceived ease of use"]
    A["Attitude toward use"]
    I["Intention to use"]
    B["Actual use"]
    X -.-> U
    X -.-> E
    E ==> U
    U ==> A
    E ==> A
    A ==> I
    I ==> B
    class X muted
    class U key
    class E key
    class A detail
    class I detail
    class B good
```

---

## Measuring ease of use directly

Surveys ask people how easy a tool is. Observation shows how easy it is. Both are needed, and they often disagree.

- **Time to first useful output:** the time from first opening the tool to a result the person accepts as useful. Measured in observed sessions, not in recollection.
- **Steps and interruptions:** the number of actions, switches between applications and copy-and-paste operations needed to complete a standard task.
- **Error recovery:** how easily a person can see that something went wrong, understand why, and correct it.
- **Learning curve:** how the time for a standard task changes over the first weeks. A tool that is hard at the start and fast later may still be a good choice, if the learning cost is affordable.
- **Integration friction:** whether results move into the systems where the work lives without manual reformatting.

> **Remember:** ease of use is the effort the user actually spends to reach an acceptable result, including the effort of checking it.

**Table 1.** Ease-of-use measures and the question each answers.

| Measure | What it captures | How it is collected |
|---|---|---|
| Time to first useful output | Initial friction and clarity | Timed observation of a standard task |
| Steps and switches | Workflow fit | Recorded task walk-through |
| Error recovery | Trust and control | Planted errors in the test task |
| Learning curve | Cost of getting proficient | Repeated task timings over several weeks |
| Self-rated ease | Perceived effort | Short survey after each session |

---

## Adoption as a process

Adoption is not a single decision. It moves through stages, and each stage has its own barriers.

1. **Awareness:** the person knows the tool exists and what it is for.
2. **First trial:** the person uses it once, usually on a task that is easy to demonstrate.
3. **Repeated use:** the person returns to the tool for the same kind of task.
4. **Routine:** the tool is part of the usual way the person does the work.
5. **Advocacy:** the person recommends it, or helps others use it.

Each stage has a typical measure. Awareness is measured by recall, trials by first-use rates, repeated use by return rates after two to four weeks, routine by the share of relevant tasks performed in the tool, and advocacy by unprompted recommendation.

**Figure 2.** The stages of adoption, each with the measure that shows whether a team has reached it.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S1["Awareness<br/>measure: recall of purpose"]
    S2["First trial<br/>measure: first-use rate"]
    S3["Repeated use<br/>measure: return rate at weeks two to four"]
    S4["Routine<br/>measure: share of relevant tasks"]
    S5["Advocacy<br/>measure: unprompted recommendation"]
    D["Drop-off<br/>the user stops returning"]
    S1 ==> S2 ==> S3 ==> S4 ==> S5
    S2 -- "fails the first task" --> D
    S3 -- "finds the checking too slow" --> D
    class S1 detail
    class S2 key
    class S3 key
    class S4 good
    class S5 good
    class D caution
```

---

## Productivity perceptions and measured effects

Adoption depends on what people believe about the tool, and beliefs about productivity can be wrong. Two controlled experiments on AI coding assistants show how large the gap can be.

**Study card — Peng, Kalliamvakou, Cihon and Demirer (2023): GitHub Copilot in a controlled task**

- **Design:** developers were randomly assigned to a group with access to the GitHub Copilot assistant or to a control group without it, and were asked to build a simple HTTP server in JavaScript as quickly as they could. The experiment was run in 2022, shortly before the tool became generally available.
- **Results:** the group with the assistant finished the task faster on average. Both groups underestimated the size of the effect, and the group with the assistant expected a smaller gain than it achieved.
- **Conclusion:** on a well-defined, self-contained task, the assistant produced a large measured speed-up, and the speed-up was larger than people expected.
- **Caveats:** a single task and a short duration limit how far the result generalises. Speed on a bounded task is not the same as productivity across the full range of professional work, including review, maintenance and debugging.

**Study card — METR (2025): experienced developers on their own repositories**

- **Design:** a randomised controlled trial with a small group of experienced open-source developers, who worked on tasks drawn from large repositories they already contributed to. Some tasks were worked with AI assistance allowed and others without it; where assistance was allowed, developers could use any tools they chose, mainly the Cursor tool with Claude models.
- **Results:**
  - Before the study, the developers expected AI to make them faster.
  - With AI allowed, tasks took longer than without it.
  - After the experience, the developers still believed AI had made them faster.
- **Conclusion:** in this setting, the developers' belief about the tool's effect diverged sharply from the measured effect, and they did not notice the difference.
- **Caveats:** the sample was small and the setting was specific: experienced developers working on large codebases they knew well. The authors state that the results may not carry over to other settings, and they note that participants had only a few dozen hours of experience with the tool, which may be too little to show learning effects that could appear after much longer use. The findings are contested in that sense, and they should be read as a warning about self-reported productivity rather than as a general verdict on AI coding tools.

> **Watch out:** the two studies point in different directions on speed. The most useful reading is methodological: a measured result in one setting does not transfer to another, and a user's sense of speed is a poor substitute for timing the work.

**Figure 3.** The gap between expected, measured and remembered effects in the controlled developer trial. Schematic of the direction of the reported effects, not a plot of data.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    F["Forecast before the trial<br/>expected to be faster"]
    M["Measured time with AI allowed<br/>longer than without AI"]
    R["Belief after the trial<br/>still expected to be faster"]
    G["Gap between belief and measurement<br/>reported as large in this trial"]
    F -.-> M
    M -.-> R
    M ==> G
    R ==> G
    class F accent
    class M caution
    class R key
    class G core
```

---

## Ease of use across the adoption curve

Innovation research associated with Everett Rogers describes adopters as falling into groups over time: a small group of innovators and early adopters, then a larger early majority and late majority, and finally laggards. The groups are commonly illustrated with approximate percentages, but the exact shares vary between sources, so no percentages are quoted here.

- **What the groups mean for evaluation:** early adopters tolerate difficulty and report what is possible; the majority needs ease, support and evidence from colleagues; late adopters need the tool to be built into existing routines.
- **Watch out:** a pilot run by enthusiasts measures the tool for early adopters. The result will overstate how easily the rest of the organisation will adopt it.

---

## Social and organisational conditions

The UTAUT determinants of social influence and facilitating conditions point to factors that are often outside the tool itself.

- **Peer use:** people copy colleagues whom they respect. A tool used by respected people in the team is adopted faster than one promoted by a central department.
- **Training:** a short session on a standard task often works better than a long introduction to features, because it shows the person a result they will need.
- **Support:** a named person who answers questions within a day keeps early trial users from giving up.
- **Compatibility:** if the tool requires a different browser, a separate login or a copy of data into another system, the friction will be felt every day and will outweigh its features.
- **Policy:** if the approved tool is slower or weaker than an unapproved one, people will use the unapproved one. Adoption measures should therefore include the tools that staff use, not only those that were purchased.

**Figure 4.** Conditions outside the tool that decide whether a trial becomes routine use.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    T["A trial begins"]
    P1["Peer use<br/>respected colleagues show the task"]
    P2["Training on one standard task"]
    P3["Named support<br/>answers within a day"]
    P4["Compatible access<br/>no extra logins or copying"]
    P5["Policy that allows<br/>the tool people need"]
    R["Routine use<br/>the usual work is done in the tool"]
    X["Drop-off<br/>the trial ends unused"]
    T ==> R
    P1 --> R
    P2 --> R
    P3 --> R
    P4 --> R
    P5 --> R
    P4 -.-> X
    P5 -.-> X
    class T core
    class P1 key
    class P2 key
    class P3 key
    class P4 detail
    class P5 detail
    class R good
    class X caution
```

---

## Case study (illustrative): A finance team's three-month pilot

- **Situation:** Brightwater Finance (illustrative), a 120-person finance function, piloted a drafting assistant for variance commentary, the short explanations that accompany monthly results.
- **Problem:** the demonstration had been strong, but leaders did not know whether the tool would be used after launch.
- **Diagnosis and actions:**
  1. The team defined a standard task: writing variance commentary for one cost centre from a supplied table.
  2. They timed the standard task with and without the tool in observed sessions, with twelve volunteers (illustrative figures).
  3. They logged weekly returns to the tool for eight weeks, and asked a short ease survey after each session.
  4. They found that the template import was the main source of friction. The team changed the template format and added a one-page guide.
  5. They identified two colleagues who had used the tool daily and asked them to show the others a standard task.
- **Result:** the time to first useful output fell from about twenty minutes in the first session to about five minutes by the fifth session. Weekly returns rose from 20% to 55% of the volunteers, and the rate of unprompted recommendation increased (illustrative figures).
- **Side effects and caveats:** the twelve volunteers were self-selected and more enthusiastic than the rest of the function. The results did not show whether commentary quality improved, which required a separate review of accuracy.
- **Lesson:** the observed friction, and not the feature list, decided adoption. The pilot found the problem because it measured behaviour over weeks rather than satisfaction in one session.

**Figure 5.** The sequence of the illustrative pilot, from a defined task to a decision on wider rollout.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    A["Define a standard task<br/>agree the measures first"]
    B["Time the task with and<br/>without the tool"]
    C["Log weekly returns<br/>and short ease surveys"]
    D["Fix the main friction<br/>template import"]
    E["Enlist two daily users<br/>to show a standard task"]
    F["Decide on wider rollout<br/>from measured returns"]
    A ==> B
    B ==> C
    C ==> D
    D ==> E
    E ==> F
    class A key
    class B key
    class C detail
    class D accent
    class E accent
    class F good
```

---

## Worked example: scoring a pilot

A team invites eighty people to a two-week pilot of a meeting-summary tool. The team defines three measures in advance.

> **Formula — Activation rate:** the number of invited people who complete one real task in the first week, divided by the number invited.

> **Formula — Return rate:** the number of activated people who use the tool again in weeks three and four, divided by the number activated.

> **Formula — Time to acceptable output:** the median time from the first session to the first output accepted by the user, measured in the observed sessions.

1. **Invited:** 80 people.
2. **Activated in week one:** 52 people, an activation rate of 65% (illustrative figures).
3. **Returned in weeks three and four:** 31 of the 52, a return rate of about 60% (illustrative figures).
4. **Time to acceptable output:** 14 minutes in the first observed session and 6 minutes in the third, for the volunteers who were observed.
5. **Decision:** the tool passes the activation threshold agreed in advance, but its return rate is below the threshold, so the team reviews why people stopped before deciding on a wider rollout.

> **Example:** the activation rate shows that the first experience is acceptable; the return rate shows whether the tool earns a place in the routine. A high activation rate with a low return rate is a common pattern and points to a problem after the first use.

> **Watch out:** counting logins as use inflates adoption. A person who opens the tool and closes it without a task has not adopted it.

---

## Mastery: how experienced evaluators assess adoption

- **Define success before the pilot.** Agree the activation, return and time measures, and the threshold for each, before any user starts.
- **Use observation to test self-reports.** Survey answers about ease are useful, but they should be compared with timed tasks.
- **Test the checking, not only the creation.** The effort to verify an output is often larger than the effort to produce it, and that effort is what users remember.
- **Sample the users who stop.** Those who leave tell the team more about friction than the enthusiasts who stay.
- **Plan for the second wave.** Early adopters carry pilots. The rollout to everyone else needs support, guides and colleagues, not only a licence.
- **Watch the shadow alternatives.** If staff use tools that were not evaluated, the evaluation is measuring the wrong thing.

---

## Open Questions

- **Do the acceptance models transfer to generative AI?**
  - The models were developed for earlier forms of software. Generative tools produce variable output, which may change how usefulness and trust are judged, and the models do not yet have strong evidence on that.
- **How large are learning effects for AI tools?**
  - The METR authors suggested that effects of experience may appear only after much longer use than most pilots allow. It is unclear how long evaluations need to run.
- **Do stated and measured productivity converge with experience?**
  - Some people may learn to judge when a tool helps. It is not yet clear whether experience reduces the gap between belief and measurement.

---

## Summary

- **Adoption** is the continued and purposeful use of a tool, and it is a process with stages, each with its own measure.
- **Ease of use** is the effort actually needed to reach an acceptable result, including the effort of checking. It is measured by observation as well as by survey.
- The **Technology Acceptance Model** and the **UTAUT** model treat perceived usefulness, ease of use, social influence and facilitating conditions as the main determinants of intention to use.
- Controlled trials of coding assistants show **large measured effects in some settings** and a **gap between belief and measurement** in another, so self-reported productivity is an unreliable guide.
- Adoption depends on **peer use, training, support, compatibility and policy**, not only on the tool.
- A sound pilot defines **activation, return and time** measures in advance and treats the users who stop as the main source of learning.

---

## Self-Check

1. Define adoption and ease of use, and explain why they are different.
2. In the Technology Acceptance Model, what does perceived usefulness predict, and what does perceived ease of use add?
3. Name the four determinants in the UTAUT model and say which two correspond most closely to the TAM constructs.
4. Why might a user's belief about a tool diverge from its measured effect on their work?
5. What did the GitHub Copilot experiment measure, and what is the main reason its result may not generalise?
6. In the METR trial, what did developers expect, what happened, and what did they believe afterwards?
7. Why is counting logins a poor measure of adoption?
8. A pilot shows a high activation rate and a low return rate. What does this pattern suggest?
9. Design a standard task for timing a tool's ease of use. What must it include?
10. Why might an enthusiastic pilot overstate how easily the rest of an organisation will adopt a tool?
11. What does the facilitating conditions determinant suggest a team should do before a rollout?
12. A team finds that staff use an unapproved tool more than the approved one. Explain how this affects the evaluation.
13. Why is the effort of checking an output a part of ease of use?

### Answer Key

1. Adoption is the extent to which intended users start, keep and purposefully use a tool. Ease of use is the effort a person needs to reach an acceptable result. A tool can be easy but not adopted, if it does not help, or adopted despite difficulty, if it is essential.
2. In the framework's usual formulation, perceived usefulness is the more direct influence on intention and use. Perceived ease of use adds an explanation of why a tool comes to be seen as useful, because a tool that requires less effort can deliver results that seem more valuable.
3. The four determinants are performance expectancy, effort expectancy, social influence and facilitating conditions. Performance expectancy corresponds most closely to perceived usefulness, and effort expectancy to perceived ease of use.
4. A belief is shaped by feelings of speed, by the tasks remembered, and by expectation, and these can differ from timed results. The METR trial showed that developers' belief about speed did not match the measured change, and they did not notice the difference.
5. It measured the time taken to build a simple HTTP server in JavaScript with and without the assistant, in a randomised experiment. The result may not generalise because the task was single, bounded and short, which is different from the wider range of professional work.
6. They expected AI to make their work faster, the measured time was longer with AI allowed, and afterwards they still believed AI had made them faster.
7. A login shows only that the tool was opened. Adoption requires the person to complete a real task and return to the tool for the same purpose.
8. The first experience is acceptable, but people do not find the tool worth returning to. The usual causes are friction after the first use, poor results on repeat tasks or checking that takes too long. The team should investigate why people stopped.
9. The task should be realistic, repeated across users, timed from first opening the tool, include a result the user must accept, and include a check step with a planted error, so that error recovery is also observed.
10. Enthusiasts are self-selected, more skilled and more motivated. Their experience reflects early adopters, and the majority will meet more friction and need more support.
11. The team should provide training on a standard task, named support, compatibility with existing systems and clear policy on approved tools, because these conditions affect use independently of the tool's features.
12. The evaluation is incomplete, because the most-used tool is not being measured. The team should include the unapproved tools in its observation and consider why staff prefer them, which may reveal what the approved tool lacks.
13. Checking is part of the work the user performs to reach an acceptable result. If verification is slow or unclear, the total effort is high even if the tool produces a draft quickly, so omitting it would overstate ease.

---

## Glossary

| Term | Meaning |
|---|---|
| Activation rate | The share of invited people who complete one real task in the first week |
| Adoption | The continued and purposeful use of a tool by intended users |
| Effort expectancy | The UTAUT belief that a system will be easy to use |
| Ease of use | The effort a person needs to reach an acceptable result with a tool |
| Facilitating conditions | The UTAUT belief that support and compatible resources exist for use |
| Perceived ease of use | The TAM belief that using a system will be free of effort |
| Perceived usefulness | The TAM belief that using a system will improve job performance |
| Performance expectancy | The UTAUT belief that a system will improve job performance |
| Return rate | The share of activated people who use the tool again in a later period |
| Social influence | The UTAUT belief that people who matter think one should use a system |
