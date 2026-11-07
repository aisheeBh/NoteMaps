# B.7. Gathering team feedback on AI tool pilots

At the end of a four-week pilot, a survey of twelve team members reports that nine find the assistant useful and most would recommend it. 

The usage log shows that four people used it more than twice, and two of those four had a manager who asked for weekly reports on usage. The interviews add a different picture: several people now check every sentence the tool drafts because they once sent a client a wrong figure. The survey said "useful"; the logs said "rarely used"; the interviews said "useful with a hidden cost". A decision based on any single source would be wrong.

> **Definition — Pilot feedback:** structured evidence from the people who used an AI tool during a pilot, about its usefulness, ease of use, trust, fit with their work and burden, gathered at defined points and read alongside records of actual use.

**Why it matters**

- Adoption depends on people choosing to keep using a tool once the pilot ends, so their views are a direct predictor of the outcome that matters most.
- Feedback reveals failure modes that timed measures miss: distrust, awkward handovers, unclear rules and extra checking.
- Feedback is also biased in predictable ways, so it must be collected with care and weighed against other evidence.
- Good feedback changes the tool, the workflow or the decision. Collecting opinions that never inform a choice wastes the goodwill of the people asked.

---

## Four Kinds of Evidence

Feedback is one of four kinds of evidence. Each answers a different question, and each can mislead when used alone.

- **Attitudes** — what people think, usually through rating scales.
  - *e.g.* "The tool helps me complete drafts faster."
- **Experience** — what happened in real use, usually through interviews, observation or diaries.
  - *e.g.* "I paste the client's brief, then rewrite the second paragraph every time."
- **Behaviour** — what people actually did, from logs and records.
  - *e.g.* the number of sessions per person per week, and the share of outputs accepted without edits.
- **Outcome** — what the work achieved, from quality reviews and business measures.
  - *e.g.* error counts on drafts, or time to client approval.

| | Attitudes | Experience | Behaviour | Outcome |
|---|---|---|---|---|
| Typical method | Short survey | Interview, observation | Usage logs | Blind review, business data |
| Strength | Cheap, comparable across people | Explains why | Shows real use | Shows effect on work |
| Main weakness | Reflects impressions and social pressure | Small samples, memorable episodes dominate | Says nothing about value or reasons | Slow, expensive, needs a baseline |
| Best used for | Spotting divergence between groups | Designing fixes | Judging adoption | Deciding whether to scale |

> **Key point:** the four sources are most useful together. Where they disagree, the disagreement is itself a finding that should be investigated before the decision.

---

## Theory: Why People Adopt or Reject a Tool

### The technology acceptance model

**Model — the technology acceptance model**

- **Core idea:** a widely used model holds that two beliefs shape whether people intend to use a technology and do use it: **perceived usefulness** (the belief that using the system improves one's performance) and **perceived ease of use** (the belief that using it is free of effort).
- **Qualification:** the model does not say how much each belief matters for a given tool, and the causal relation between the two beliefs is debated.
- **Lesson for pilots:** a survey that asks only about ease will miss the belief that matters more for continued use. Measure usefulness as well as usability.

> **Watch out:** the technology acceptance model describes beliefs and intentions. Its predictive power for a specific tool in a specific team varies, and it says little about trust, risk or the social pressures of a workplace. Use it as a checklist of beliefs to probe, not as a formula.

### Why trust and fit matter too

- **Trust** — whether people believe the output is correct often enough to rely on it.
- **Fit** — whether the tool slots into the steps the work actually involves, including handovers and approvals.
- **Burden** — the extra checking, formatting, logging or permissions work the tool creates.
- **Social context** — whether colleagues and managers expect use, and whether using the tool is seen as competent or as cutting corners.

These are rarely captured by a single usability question, so the feedback instrument should probe each.

---

## Measuring Usability: the System Usability Scale

**The System Usability Scale (SUS)** is a short questionnaire for perceived usability.

- **Format:** ten statements, each answered on a five-point scale from strongly disagree to strongly agree.
- **Alternating wording:** odd-numbered statements are positive, even-numbered ones negative, which reduces some kinds of response bias but can confuse respondents.
- **Scoring:**
  - for odd items, subtract 1 from the response;
  - for even items, subtract the response from 5;
  - add the ten converted values and multiply by 2.5.
- **Result:** a score from 0 to 100.
- **Benchmarks:** the most useful comparison is the same instrument used before and after a change, or an agreed internal target. Published averages depend on the products and users studied.

> **Watch out:** a SUS score of 70 is **not** "70% usable". The score is a scaled index, and comparisons are meaningful only against a similar benchmark or against the same instrument used before and after a change.

**Worked example (illustrative) — scoring one respondent**

| Item | Response | Converted value |
|---|---|---|
| 1 (positive) | 4 | 3 |
| 2 (negative) | 2 | 3 |
| 3 (positive) | 5 | 4 |
| 4 (negative) | 1 | 4 |
| 5 (positive) | 4 | 3 |
| 6 (negative) | 2 | 3 |
| 7 (positive) | 4 | 3 |
| 8 (negative) | 2 | 3 |
| 9 (positive) | 5 | 4 |
| 10 (negative) | 2 | 3 |

1. Sum the converted values: 3 + 3 + 4 + 4 + 3 + 3 + 3 + 3 + 4 + 3 = 33.
2. Multiply by 2.5: 33 × 2.5 = **82.5**.
3. Compare across the group, and across time, using the same questionnaire.

---

## Designing the Feedback Instrument

### Timing

Feedback is most informative when it is collected at three points, each with a different purpose.

- **Before use** — expectations, prior tools, concerns about data and quality. Without this, change cannot be measured.
- **Midpoint** — early experience, the first workflow changes, and problems that appear after the novelty fades.
- **End** — the considered view after enough use to form judgements, plus the intention to keep using the tool.
- **Optional later check** — two to four weeks after the pilot, when people have had to work without it or with it only occasionally.

**Figure 1.** Feedback collected at fixed points, each answering a different question.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222

    B["Before use<br/>expectations and concerns"]
    M["Midpoint<br/>early workflow and problems"]
    E["End<br/>considered view and intent to keep"]
    L["Later check<br/>use without the tool"]
    Q1["Baseline for change"]
    Q2["Failure modes before<br/>they become habits"]
    Q3["Judgement and adoption intent"]
    Q4["Whether the gain persists"]

    B ==> M ==> E ==> L
    B -.-> Q1
    M -.-> Q2
    E -.-> Q3
    L -.-> Q4

    class B,M,E key
    class L good
    class Q1,Q2,Q3,Q4 detail
```

### Question design

- **Ask about specific behaviour.** "In the last week, how often did you use the tool to draft a client email?" is more reliable than "How useful is the tool?"
- **Offer a "not used" option** so that non-users are not forced into an opinion.
- **Use balanced scales** with clear anchors, and keep wording identical across waves.
- **Ask one thing per question.** A question that combines speed and quality cannot be answered honestly by someone who finds the tool fast but inaccurate.
- **Follow rating scales with an open question** such as "What, if anything, would make you stop using it?"
- **Avoid leading phrasing.** "Given how much time the tool saves, how much do you agree?" presupposes its answer.

### Who to ask

- **Users across roles and experience levels**, not only the enthusiasts who volunteered.
- **People who stopped using the tool**, whose reasons are often the most useful evidence.
- **Non-users in the pilot group**, who can explain barriers.
- **Reviewers and recipients** of the work, who see the outputs but not the process.

> **Watch out:** if only volunteers respond, the feedback describes people who were already keen. Track response rates by role and report them with the results.

---

## Collecting Qualitative Feedback

Interviews and observation explain what the numbers cannot.

- **Walk through the last use.** Ask the person to describe their most recent session step by step, including what they did before and after.
- **Use critical incidents.** Ask about a time the tool helped a great deal, and a time it made the work worse. Specific episodes are more reliable than general impressions.
- **Observe a live task** where possible, noting workarounds, copying between windows and moments of hesitation.
- **Ask about workarounds.** People who quietly avoid a tool, or use it in ways the designers did not intend, have information the survey cannot capture.
- **Keep sessions short and neutral.** Interviewers who are the tool's sponsors should not conduct the interviews alone.

### Coding comments

1. Read all comments once without coding.
2. Draft a small set of codes from the research questions: usefulness, trust, fit, burden, data concern, social pressure, other.
3. Code each comment against the set; allow more than one code per comment.
4. Count how many people raised each theme, and in which role.
5. Keep a few verbatim quotations for each theme to show what people meant, without over-weighting memorable ones.

---

### When to stop interviewing

- Interviews continue until new themes stop appearing among participants in each role. This is called thematic saturation.
- Saturation is a practical judgement, not a fixed number. A small pilot rarely reaches it for every role, so the team should state which roles were covered and where the gaps lie.
- Quotations should be checked against the wider group: a theme raised by one person in a role is a lead, not a pattern.

**Figure 2.** Deciding when qualitative interviews have covered the range of views.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    I["Interview a participant<br/>from one role"]
    C["Code the account<br/>against the codebook"]
    N{"Did it raise a<br/>new theme?"}
    A["Add the theme<br/>and seek contrary views"]
    S{"Two more participants<br/>with no new theme?"}
    D["Saturation for this role<br/>record coverage"]
    G["Report the gaps<br/>for roles not covered"]

    I ==> C ==> N
    N -- "yes" --> A
    A -.-> I
    N -- "no" --> S
    S -- "no" --> I
    S -- "yes" --> D
    D ==> G

    class I key
    class C detail
    class N,S accent
    class A detail
    class D good
    class G core
```

## Bias in Pilot Feedback

Several biases are common in pilot feedback. Each has a design response.

- **Sponsor effect** — people are more positive towards the person who asked for the pilot. *Response:* have an independent person collect feedback, and promise anonymity where it is safe to do so.
- **Social desirability** — people say what they think the group wants to hear. *Response:* ask about behaviour and examples, and compare with logs.
- **Novelty** — early enthusiasm fades. *Response:* collect feedback at the midpoint and later.
- **Survivorship** — only those who kept using the tool respond. *Response:* actively seek people who stopped.
- **Acquiescence** — people agree with statements regardless of content. *Response:* balance positive and negative wording, and check for patterns of straight-lining.
- **Recency and memorable episodes** — one vivid failure or success dominates memory. *Response:* ask for frequency as well as examples.
- **Halo effect** — a tool seen as useful for one task is judged favourably for others. *Response:* ask task by task.

**Figure 3.** Where the four kinds of evidence should converge, and where disagreement should prompt investigation.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    A["Attitudes<br/>survey scores"]
    X["Experience<br/>interviews and observation"]
    Bh["Behaviour<br/>usage logs"]
    O["Outcome<br/>blind quality review"]
    C{"Do the four sources<br/>point the same way?"}
    D["Decision supported<br/>by converging evidence"]
    I["Investigate the gap<br/>before deciding"]

    A --> C
    X --> C
    Bh --> C
    O --> C
    C -- "yes" --> D
    C -- "no" --> I

    class A,X,Bh,O detail
    class C key
    class D good
    class I caution
```

---

## Analysing the Responses

Analysis should answer three questions: how many people responded, what the responses look like, and whether they agree with what people did.

- **Response rates by role and wave.** A 30% response from one group and 90% from another can make an average misleading.
- **Distributions, not only means.** Count how many people chose each rating. Eight people scoring 5 and six scoring 1 average near 3, yet describe a polarised group.
- **Segments.** Compare users with non-users, early responders with late ones, and each role with the others.
- **Minimum group sizes.** Do not report a segment so small that an individual can be identified. The threshold should follow the team's data-protection rules.
- **Coded themes.** Count how many participants raised each theme, by role. Report disagreement between participants, not a single representative quotation.
- **Identical items across waves.** Compare changes only where the question is unchanged; a reworded question measures something new.

**Figure 4.** From raw responses to findings that state their uncertainty.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000

    R["Responses and<br/>response rates"]
    D["Distributions<br/>by role and wave"]
    S["Segments, including<br/>non-users and leavers"]
    T["Coded themes<br/>counted by role"]
    L["Compare with<br/>usage logs and outcomes"]
    F["Findings with<br/>uncertainty stated"]
    X["Gaps and small groups<br/>flagged, not hidden"]

    R ==> D ==> S ==> T ==> L ==> F
    R -.-> X
    S -.-> X

    class R key
    class D,S,T detail
    class L key
    class F good
    class X caution
```

## From Feedback to Decision

Feedback should be linked to decisions before the pilot begins.

- **Define the decision rules.** For example: adopt for a task if at least 70% of users in that task group use it weekly by week four, and no reviewer rates the outputs lower than the baseline.
- **Report the spread.** A mean of 4 out of 5 can hide a group who find the tool unusable. Show distributions and segments.
- **Name what would change your mind.** Write down, in advance, the finding that would lead to rejection.
- **Separate fixable from fundamental problems.** A confusing prompt template is fixable; a tool that cannot meet the data rules is not.
- **Feed back to participants.** Tell people what was learned and what will change. Silence after a survey depresses the next round of responses.

**Figure 5.** From pilot feedback to a decision.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    F["Collect feedback at<br/>fixed points"]
    T["Triangulate with<br/>logs and outcomes"]
    P{"Is the problem<br/>fixable?"}
    FX["Change prompts,<br/>training or workflow"]
    FD{"Does the tool meet<br/>the data and quality rules?"}
    NO["Reject for this use"]
    GO["Adopt for the<br/>task group that passed"]
    R["Report back to<br/>participants"]

    F ==> T ==> P
    P -- "yes" --> FX
    P -- "no" --> FD
    FX ==> R
    FD -- "no" --> NO
    FD -- "yes" --> GO
    GO ==> R

    class F core
    class T key
    class P,FD accent
    class FX key
    class NO caution
    class GO good
    class R detail
```

---

## Case Study (Illustrative): A Marketing Team and a Drafting Assistant

- **Situation:** a marketing team of fourteen wrote campaign briefs, social posts and client-facing summaries. Leadership wanted to know whether a drafting assistant should be bought for the whole department.
- **Problem:** the first survey was very positive. Usage in the logs was uneven, and the account director had been the main advocate.
- **Diagnosis:**
  - The team collected baseline expectations, a midpoint pulse and an end survey, with anonymous responses.
  - Usage logs showed that three people accounted for most sessions.
  - Interviews with the other eleven showed a consistent concern: the assistant produced plausible but unverified statistics, and reviewers had found two errors that reached a client.
  - A blind review of 30 outputs found that factual errors were concentrated in summaries that included figures.
- **Actions:**
  1. The team restricted the tool to first drafts of copy with no numerical claims.
  2. A checklist for verifying figures was added to the workflow.
  3. The team measured again after four weeks.
- **Result:** use rose among the people who had stopped; the usefulness score on the revised workflow was higher than at the midpoint, and no client-facing errors were recorded. Two members remained sceptical about any use.
- **Lesson:** the survey alone would have supported a department-wide purchase; the combination of logs, interviews and blind review showed the failure mode and the fix.

---

## Common Errors in Pilot Feedback

- **Treating enthusiasm as adoption.** Ask what people did in the last week, not how they feel.
- **Averaging away the disagreement.** Two groups with opposite views can produce a mid-scale mean.
- **Changing the questions between waves.** Comparison then becomes impossible.
- **Ignoring the people who left.** Their reasons are the strongest evidence of barriers.
- **Asking questions that cannot change the decision.** Remove anything that will not inform the choice.
- **Over-reacting to a single quotation.** One memorable comment is an example, not a theme.

---

## Open Questions

- **How should feedback be weighted against measured performance?**
  - Feedback can be wrong about speed and quality, but it is the best predictor of whether people will keep using a tool; there is no agreed weighting.
- **Do feedback instruments transfer across tools?**
  - Scales such as the System Usability Scale were built for software interfaces; generative tools produce variable outputs, and their usability may need different measures.
- **How should trust be measured?**
  - Trust is central to adoption of generative tools, but standard instruments for it are still developing.
- **What is the right length of pilot for feedback to stabilise?**
  - Novelty effects and the slow build of habits suggest that short pilots capture first impressions rather than settled judgement.

---

## Summary

- **Pilot feedback** is structured evidence from users, gathered at fixed points and read alongside behaviour and outcomes.
- Four kinds of evidence: **attitudes, experience, behaviour and outcome**; each is useful and each can mislead alone.
- The **technology acceptance model** points to perceived usefulness and perceived ease of use; trust, fit, burden and social context also matter.
- The **System Usability Scale** gives a 0 to 100 score from ten alternating items; a score is an index, not a percentage, and benchmarks are approximate.
- Collect feedback **before, during and after** use, with specific questions, a "not used" option and responses from non-users and leavers.
- Qualitative methods, such as walk-throughs and critical incidents, explain the reasons behind survey scores.
- Known biases include **sponsor effect, social desirability, novelty, survivorship and acquiescence**; each has a design response.
- Where sources disagree, investigate before deciding; write decision rules in advance.
- Report back to participants; silence depresses the next round of feedback.

---

## Self-Check

1. Define pilot feedback and explain why it must be read alongside usage logs.
2. Compare the strengths and weaknesses of attitude surveys and usage logs.
3. What does the technology acceptance model propose about usefulness and ease of use, and what does it leave out?
4. Why does perceived usefulness matter for a tool's continued use, not only its ease of use?
5. Score the SUS responses 4, 2, 5, 1, 4, 2, 4, 2, 5, 2 and explain each step.
6. Why is a SUS score of 70 not "70% usable"?
7. Propose three timing points for feedback and state the question each should answer.
8. Write two questions that avoid leading the respondent, and explain what makes them better than a question like "How much does the tool save you?"
9. Why must people who stopped using the tool be included in the feedback?
10. Describe the sponsor effect and one design response to it.
11. In the marketing case, what did the logs add that the survey did not?
12. A group's mean satisfaction is 3.2 out of 5. What further analysis would you run before deciding?
13. Give one example of a fixable problem and one of a fundamental problem found in pilot feedback.
14. Design a feedback plan for a six-week pilot with thirty users, specifying instruments, timing, sampling, analysis and the decision rule.

### Answer Key

1. Pilot feedback is structured evidence from users about usefulness, ease, trust, fit and burden, gathered at fixed points. It must be read with logs because people's accounts of their use may differ from what they actually did.
2. Surveys are cheap and comparable but reflect impressions and social pressure. Logs show real use but not why, or whether the work improved.
3. The model proposes that perceived usefulness and perceived ease of use shape intention and use. It leaves out trust, risk and social pressure, which matter in workplace adoption.
4. A tool that is easy but unhelpful will not be kept. Usefulness predicts continued use, so measuring only ease would miss the belief that matters most for adoption.
5. Odd items: 4, 5, 4, 4, 5 minus 1 gives 3, 4, 3, 3, 4 = 17. Even items: 2, 1, 2, 2, 2 subtracted from 5 gives 3, 4, 3, 3, 3 = 16. Total 33 multiplied by 2.5 gives 82.5.
6. The score is a scaled index from 0 to 100, not a proportion of a maximum. It is best compared with the same instrument used before and after a change, or with an agreed internal target.
7. Before use: expectations and concerns, for the baseline. Midpoint: early problems and workflow changes. End: considered judgement and intention to keep using. Later check: whether gains persist without the tool.
8. Example: "In the last week, how often did you use the tool to draft a client email?" and "What, if anything, would make you stop using it?" The first asks for behaviour; the second invites a candid answer. The question about savings presupposes that the tool saves time.
9. Those who stopped have usually encountered the barriers the pilot needs to understand. Excluding them produces a survivorship bias that overstates acceptance.
10. Participants may be more positive towards the sponsor. A design response is to have an independent person collect feedback and to offer anonymity where safe.
11. The logs showed that a few people did most of the work, and that most others did not use the tool, which the enthusiastic survey had hidden. They also gave the pattern of use that the interviews could then explain.
12. Examine the distribution, the segments by role and experience, the share who use the tool weekly, and whether non-users differ. A mean of 3.2 can conceal a polarised group.
13. Fixable: a confusing prompt template. Fundamental: a tool that cannot meet the data-handling rules for the work.
14. Example: baseline, midpoint and end surveys with identical core items; logs for weekly use; interviews with a sample across roles including leavers; analysis by segment with the response rate reported; decision rule for adoption by task group, with a stop rule for data or quality failures.

---

## Glossary

| Term | Meaning |
|---|---|
| Acquiescence | A tendency to agree with statements regardless of their content. |
| Critical incident | A specific episode of helpful or harmful use, recalled by a participant. |
| Perceived ease of use | The belief that using a system is free of effort. |
| Perceived usefulness | The belief that using a system improves one's performance. |
| Pilot feedback | Structured evidence from users of a pilot about usefulness, ease, trust, fit and burden. |
| Sponsor effect | Positive bias towards a tool shown by people close to the person who requested it. |
| Survivorship bias | Distortion caused by studying only those who remained in a process. |
| System Usability Scale | A ten-item questionnaire giving a 0 to 100 index of perceived usability. |
| Technology acceptance model | A model linking beliefs about usefulness and ease of use to intention and use of technology. |
| Triangulation | Comparing several sources of evidence to see whether they agree. |
| Trust calibration | Matching reliance on a tool to how often its outputs prove correct. |
| Usage log | A record of how often, when and how a tool is used. |
