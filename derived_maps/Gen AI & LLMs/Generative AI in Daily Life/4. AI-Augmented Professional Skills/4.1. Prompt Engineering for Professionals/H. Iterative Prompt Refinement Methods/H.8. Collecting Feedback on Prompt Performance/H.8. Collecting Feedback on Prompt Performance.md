# H.8. Collecting Feedback on Prompt Performance

A team uses a prompt to draft replies to customers who ask about refunds. Over four weeks the thumbs-up rate stays near eighty per cent, and the team concludes that the prompt works. A reviewer then samples replies that were accepted without comment and finds that many quote the wrong refund window. The ratings were accurate about tone and layout. They said nothing about the one thing that mattered, because nobody was asked about it and most users did not look that closely.

Test sets and reviews show how a prompt performs on the inputs someone thought to include. Live use shows what happens to the inputs nobody thought of, and it does so continuously. Feedback is the channel through which that live evidence returns to the people who can act on it. Collecting it well is a skill of its own, because the signals are partial, uneven and easy to misread.

> **Definition — Feedback signal:** any observable event that carries information about whether an output met the need it was produced for.

> **Definition — Explicit feedback:** a signal that a person gives on purpose, such as a rating, a flag or a correction.

> **Definition — Implicit feedback:** a signal inferred from what a person does, such as editing, regenerating, abandoning or escalating an output, without any statement of judgement.

**Why feedback is worth collecting**

- Live inputs differ from the test set, so failures appear that no fixed test set contained.
- Failures often arrive in clusters, such as one customer segment or one document type, which a sample of live use can reveal.
- Feedback shows whether a prompt version that passed its tests still serves the people using it.
- A steady stream of signals is the raw material for the failure log, which records observed failures and their suspected causes.

**Scope.** The treatment covers how feedback is captured, how far each kind of signal can be trusted, who is and is not heard, and how each piece of feedback is tied to the prompt version and the test set that it concerns. Judging outputs with a trained reviewer against a written rubric is a separate method and is not covered here.

---

## Two Kinds of Signal

Feedback arrives in two forms that behave very differently. Explicit feedback is deliberate: someone chooses to say that an output was good, wrong or unsafe. Implicit feedback is incidental: the person was doing something else, and the behaviour carries information as a by-product.

**Table 1.** Explicit and implicit signals compared across the attributes that matter for use.

| Attribute | Explicit feedback | Implicit feedback |
|---|---|---|
| Given by | A person, on purpose | Incidental to the person's work |
| Says what was wrong | Sometimes, if a reason or correction is given | Rarely; the cause must be inferred |
| Volume | Low, and falls as users tire of it | High, and grows with use |
| Main bias | Responders skew toward complaints | Measures convenience and habit as well as quality |
| Best use | Naming causes and expected answers | Spotting where to look and tracking trends |

### Explicit feedback

- **Ratings** — a score or a thumbs-up or thumbs-down on an output.
  - Quick and comparable across time.
  - A bare rating does not say what was wrong, so a low score can mean a wrong fact, a wrong tone or a wrong length.
- **Flags** — a report that an output is harmful, unusable, off-topic or breaches a policy.
  - Usually rare, and often the most useful signal when it does appear, because the person has already judged the output a problem.
  - Flags are reported selectively, so their absence says little.
- **Corrections** — the person supplies the right answer or the right fact.
  - The richest signal, because it names the expected output.
  - Corrections may themselves be wrong, and they often arrive without the context that produced the error.
- **Free-text comments** — a sentence or two explaining the judgement.
  - Explain the reason better than any scale.
  - Costly to read at volume, and the most likely form to contain personal data (discussed below).

> **Key point:** an explicit rating tells you that someone was dissatisfied; a correction tells you what they expected. Design capture so that the second is possible whenever the first is given.

### Implicit feedback

- **Edits** — the person changes the output before using it.
  - An edit is evidence that the output was almost right, or that it was useful as a starting point.
  - The size and kind of edit matter. Changing a comma says something different from rewriting the conclusion.
- **Regenerations** — the person asks for another output for the same input.
  - Suggests the first answer did not satisfy, but the reason is not stated.
  - A person may also regenerate to explore options, so a regeneration is not always a complaint.
- **Abandonment** — the person leaves the session or stops using the output.
  - Can mean failure, or the person solved the problem elsewhere, or was interrupted.
- **Escalation** — the person hands the case to a colleague, a supervisor or a human process.
  - Often a sign that the output was not trusted enough to act on, though some escalations are routine.
- **Acceptance** — the output is copied, sent, filed or used downstream without change.
  - Strong evidence of use, but weak evidence of correctness. People send wrong answers that look plausible.

**Study card — Joachims and colleagues (2005), "Accurately Interpreting Clickthrough Data as Implicit Feedback" (SIGIR 2005)**

- **Design:** users' clicks on web search results were studied with eye-tracking, and the clicks were compared with manual relevance judgements of the same results.
- **Finding:** clicks carry information about relevance but are also biased. Absolute relevance is hard to read directly from a click, whereas relative preferences derived from clicks, such as a result being chosen over the one above it that was passed by, were reasonably accurate on average.
- **Significance:** an implicit signal should be read as a comparison and checked against independent judgement, not as a verdict.
- **Caveat:** the setting was web search, not generated text. The transfer to prompt outputs is an inference, and it needs its own checking.

**Study card — Agichtein, Brill and Dumais (2006), "Improving Web Search Ranking by Incorporating User Behavior Information" (SIGIR 2006)**

- **Design:** records of user behaviour on a commercial search engine, more than 3,000 queries and 12 million user interactions, were added as features to a ranking algorithm.
- **Finding:** the behaviour features improved the ranking, by up to 31 per cent over the original algorithm's performance on the authors' measures.
- **Significance:** behavioural signals, aggregated at scale, can carry real information about which outputs users value.
- **Caveat:** the gains were measured in a ranking task with a very large volume of traffic. A small team with a few hundred interactions will not see the same reliability.

> **Watch out:** an implicit signal is aggregated noise until it is linked to a cause. Edit rates, regeneration rates and abandonment rates rise and fall for many reasons, including changes in the input mix, outages and holidays.

---

## Reading Ambiguous Signals

Each signal can mean more than one thing. Before a signal is counted as evidence against a prompt version, the most likely alternative explanations should be listed and checked.

**Table 2.** Common signals, what they most often indicate, and the explanation that must be ruled out.

| Signal | Most likely meaning | Alternative explanation to rule out |
|---|---|---|
| Thumbs-down with no comment | The output was wrong or unhelpful in some respect | Tone, length or layout disliked while the content was right |
| Correction of a fact | The output contained a factual error | The correction itself is wrong, or refers to a newer policy |
| Edit of one sentence | The output was almost right | The sentence was simply a matter of house style |
| Regeneration | The first output did not satisfy | The user was exploring options and was satisfied with the first |
| Abandonment | The output did not help | The user was interrupted or solved the problem elsewhere |
| Escalation to a colleague | The output was not trusted enough to act on | Routine handover, or a policy that every such case is escalated |

**Worked example (illustrative): reading a burst of edits**

1. **Observation** — the edit rate for a meeting-summary prompt rises from about one in five outputs to about one in three over a single week.
2. **Question** — what changed? Check the change log for prompt versions, model updates and changes to the input source.
3. **Sample** — pull twenty edited outputs and classify each edit as formatting, wording, or substance.
4. **Result** — most edits are formatting. The rise came from a new template that uses a different heading style, which the users were correcting by hand.
5. **Conclusion** — the prompt's content was sound. The output specification was the cause, and the change belongs in the failure log as a formatting issue, not as a content regression.

> **Remember:** an edit rate is a question, not an answer. Sample the edits before drawing any conclusion from the rate.

**Figure 1.** How a live output becomes a feedback record, and what happens to the record next.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222

    L["Live output from a<br/>named prompt version"]
    E["Explicit signal<br/>rating, flag, correction"]
    I["Implicit signal<br/>edit, regeneration, escalation"]
    R["Feedback record<br/>linked to version and input"]
    X{"Does the signal<br/>name a cause?"}
    S["Sample and read<br/>the underlying output"]
    F["Failure log entry<br/>with suspected cause"]
    N["Rate only<br/>watch for a trend"]
    T["New case added to<br/>the test set after review"]

    L ==> E
    L ==> I
    E ==> R
    I ==> R
    R ==> X
    X -- "yes" --> S
    X -- "no" --> N
    S ==> F
    F -. "reproduced and fixed" .-> T

    class L core
    class E,I key
    class R detail
    class X key
    class S accent
    class F good
    class N muted
    class T good
```

**Figure 2.** Feedback signals ordered from direct statements of judgement to indirect behaviour.

![Figure 2. Feedback signals ordered from direct statements of judgement to indirect behaviour](fig-H8-signal-ambiguity.svg)

---

## Designing Feedback Capture

Capture design decides what evidence exists later. A poorly designed prompt for feedback produces ratings that cannot be interpreted, while a well-designed one makes the cause of a failure easy to name.

### Ask at the point of use, once

- **Timing** — ask immediately after the output is shown, while the reason for the judgement is still in mind.
  - Asking a week later produces ratings that reflect the whole interaction, not the output.
- **One primary question** — "Was this output usable as it stands?" is clearer than a five-point scale with four dimensions.
  - Additional questions should be optional and follow only when the primary answer is negative.
- **Reason options** — a short list of common reasons, such as "factually wrong", "wrong format", "off topic" and "other", with a free-text field for detail.
  - Reason lists make responses comparable. They also shape what people think of as a problem, so the list should be reviewed when new failure types appear.

### Make flagging cheap and correction possible

- A flag should take one action and no explanation.
- A correction field should accept the expected answer, so the reviewer does not have to rewrite the whole output.
- Avoid leading wording. "Was the answer wrong?" invites different responses from "Was the answer right?", and both differ from "Rate the quality."

### Keep the instrument stable

- Changing the wording of the question, the scale or the reason list breaks comparisons across time.
- If an instrument must change, record the change with its date in the change log and run old and new wordings side by side for a period.

> **Watch out:** a feedback instrument is itself a prompt for people. Its wording shapes the answers it receives, just as a prompt shapes a model's output.

---

## Reliability of the Signals

A signal is reliable when the same underlying quality produces the same signal, and when different people reading the same output agree about what it means.

- **Repeatability** — the same person, given the same output again, may give a different rating.
  - Ratings from one person on one day are weak evidence on their own.
- **Agreement between raters** — two people may rate the same output differently for different reasons.
  - Where feedback is used to judge a version, check agreement on a small shared sample before trusting the totals.
- **Signal strength over volume** — a few flags with a clear reason can outweigh hundreds of unexplained ratings.
- **Noise in implicit signals** — implicit signals have many causes, so each rate must be broken down by the reason it changed.
- **Stability over time** — a change in a rate is only interpretable if the input mix and the user population are similar before and after.

**Study card — Kelly and Teevan (2003), "Implicit Feedback for Inferring User Preference: A Bibliography" (SIGIR Forum)**

- **Design:** a review of research on using implicit feedback, such as observed behaviour, to infer what users prefer, with the methods classified by the kind of behaviour observed.
- **Finding:** implicit measures are generally thought to be less accurate than explicit ones. Because large volumes of implicit data can be gathered at no extra cost to the user, they are attractive, and they can be combined with explicit ratings to give a more accurate picture.
- **Significance:** the trade-off between cheap, plentiful implicit data and accurate, scarce explicit data is the central design choice in feedback capture.
- **Caveat:** the review concerns information retrieval and recommendation, not generated text, so its figures do not transfer directly.

**In practice:** use implicit signals to decide where to look and explicit signals, or samples read by a person, to decide what is wrong.

---

## Who Responds and Who Stays Silent

Feedback is not a random sample of outputs or users. The people who respond differ from those who do not, and the difference can mislead a team.

**Figure 3.** The groups of users who give feedback, by how strongly they feel about an output and how often they use the tool (schematic).

![Figure 3. The groups of users who give feedback, by how strongly they feel about an output and how often they use the tool (schematic)](fig-H8-response-skew.svg)

**Table 4.** Groups that tend to be over-heard or under-heard in feedback, and the check each requires.

| Group | Why they respond or stay silent | Distortion in the rate | Check before trusting it |
|---|---|---|---|
| Dissatisfied users | Want the problem fixed and act on it | Pulls the average down | Compare with acceptance and edit rates |
| Satisfied users | Assume the output is fine and move on | Hidden; rates look worse than use | Read acceptance and use volume |
| Power users | Use the tool often and rate habitually | Their needs dominate the sample | Report results by user group |
| Occasional users | Rarely see the rating control | Their experience is under-represented | Sample them directly |
| Users in unusual cases | Meet strange inputs and react strongly | Overstates the normal failure rate | Compare with the case mix |

### Complaint skew

- People who are dissatisfied are more likely to write something down than people who are merely satisfied.
  - A rating average can therefore fall without any real change in quality, when the mix of responders shifts toward those with a complaint.
- Satisfied users often say nothing, and their silence is read as a lack of comment rather than as approval.
- Acceptance, which is an implicit signal, is the only cue from satisfied users that the team can see easily. It is weak evidence of correctness, for the reasons given above.

### Selection of the responder

- **Power users** — frequent users give more feedback and their needs may differ from those of occasional users.
- **Cases in the tail** — the most unusual inputs prompt the most reactions, which can overstate the normal failure rate.
- **Time-of-day and workload effects** — people who are busy give less feedback, and their inputs may be systematically different.
- **Language and access** — people who write in another language, or who use assistive technology, may find the capture unusable, so their experience is missing from the data.

### Non-response as data

- A low response rate is itself information. A change in response rate may reflect a change in satisfaction, a change in the interface or a change in workload.
- Record the number of outputs shown and the number of feedback events, so that rates are computed on a known denominator.

**Case study (illustrative): a complaint-skew surprise in a benefits team**

- **Situation:** a benefits team gives its advisers a prompt that drafts plain-language summaries of policy changes. Advisers can rate each summary.
- **Problem:** ratings fell from about four in five positive to about three in five over two months (illustrative figures), and the team considered withdrawing the prompt.
- **Diagnosis:**
  1. The count of ratings had risen, but most new ratings came from one team that had been asked to test a new policy.
  2. Advisers who used the tool daily rated almost nothing, because they had stopped looking at the rating control.
  3. The new policy was harder, so the team's raters were reacting to real difficulty in the source material.
- **Actions:**
  1. The team reported ratings separately by adviser group and by policy area.
  2. Acceptance and edit rates were pulled for the daily users, who had not rated.
  3. A sample of twenty summaries from each group was read against the policy text.
- **Result (illustrative):** the daily users edited a small share of summaries and accepted most of them. The fall in ratings came from the new policy, which the prompt had not yet covered well. A targeted revision fixed that area.
- **Side effects / caveats:** the team had to read extra samples, and the first analysis had nearly led to withdrawing a prompt that worked for most users.
- **Lesson:** a change in a rating average is not a change in quality until the responders are compared.

> **Watch out:** a rate computed only over people who chose to respond describes those people. Report the denominator and the groups separately before comparing versions.

---

## Linking Feedback to the Prompt Version and the Test Set

A feedback record is only useful if it can be traced to the exact prompt version that produced the output, and to the place where that input sits in the test set. Without these links, feedback shows that something is wrong but not which version is responsible.

**Table 3.** The fields each feedback record should carry, and why each one is needed.

| Field | Purpose | What goes wrong without it |
|---|---|---|
| Prompt version identifier | Ties the output to one fixed wording and its settings | Every complaint is attributed to "the prompt", and version comparisons are impossible |
| Model identifier and settings | Separates a change in the prompt from a change in the model | A model update looks like a prompt regression, or the reverse |
| Input identifier | Links to the test set, or marks the input as new | Reproduction is guesswork, and the same failure is logged repeatedly |
| Output identifier | Ties the signal to the exact text shown | An edit or correction cannot be matched to the text that was edited |
| Timestamp and session | Orders the signals and shows drift | Trends mix old and new versions |
| Signal type and reason | Keeps explicit and implicit signals apart | Ratings and edits are averaged together as if they measured the same thing |

**Figure 4.** The parts of one feedback record and the links that connect it to a prompt version, an input and the test set.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    FB["Feedback record<br/>one signal, one time"]
    PV["Prompt version<br/>fixed wording and settings"]
    MD["Model and settings<br/>as run"]
    IN["Input identifier"]
    OUT["Output identifier<br/>exact text shown"]
    TS["Test set<br/>membership"]
    NEW["Not in test set<br/>candidate for review"]
    CL["Change log<br/>what changed and why"]
    BAD["Trace broken<br/>cannot attribute the signal"]

    FB ==> PV
    FB ==> MD
    FB ==> IN
    FB ==> OUT
    IN ==> TS
    IN -- "no match" --> NEW
    PV -.-> CL
    OUT -- "no output id" --> BAD

    class FB core
    class PV,MD,IN,OUT key
    class TS good
    class NEW accent
    class CL detail
    class BAD caution
```

### Attributing a signal

- **Version first** — every signal is counted against the version that produced the output, never against the prompt's name.
- **Model second** — if the model changed, a shift in the signals may come from the model. Check whether the model was updated in the same period.
- **Input third** — if the input matches a test set item, the test result for that version is the first thing to compare.

> **Watch out:** a version label typed into a feedback form by hand is often wrong, and a copied prompt can carry the old label. Generate the identifier from the stored prompt text or from the deployment record, not from memory.

### Turning signals into test cases

- A signal that reveals a real failure should be reproduced, classified and then added to the test set, so that every later version is checked against it.
- Inputs that gather many signals but have not yet been reproduced should stay in the failure log until they are understood.
- A new test case should be recorded with the date it was added, so that comparisons across the test set are not silently changed.

### Comparing versions fairly

- Compare rates per version, using the number of outputs shown as the denominator.
- Compare only signals gathered over similar periods and from similar groups of users.
- A version with few outputs has wide uncertainty. Report the count next to every rate.

---

## Privacy and Handling of Feedback Text

Feedback is often the most sensitive data a prompt system produces. A free-text comment can quote the input, name a customer, describe a health condition or reveal an internal decision, and it may be stored far longer than the output it refers to.

- **Minimise** — capture only the fields the analysis needs. A rating and a reason code may be enough for most purposes.
- **Redact at entry** — where free text is kept, remove names, identifiers and other personal details before storage, or warn the user not to include them.
- **Separate the text from the identifiers** — keep the linked record and the free text in stores with different access rules, so that routine analysis does not expose the text.
- **Limit access** — restrict reading of raw comments to people who need them for a stated purpose.
- **Set retention** — decide how long feedback text is kept and delete it when that period ends. Keep the aggregated counts longer if they are needed for trend analysis.
- **State the purpose** — tell users what feedback is used for, and do not reuse it for other purposes without a fresh decision.
- **Check before reuse** — feedback text that is later used as examples, in a test set or to train another model needs its own review for personal and confidential content.

**Figure 5.** The path a piece of feedback text takes before it can be stored, read or reused.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    C["Comment received<br/>free text"]
    P{"Does it contain personal<br/>or confidential detail?"}
    R["Redact names and<br/>identifiers"]
    S["Store text apart from<br/>the linked identifiers"]
    A{"Is the purpose<br/>stated and approved?"}
    U["Read by named<br/>people for that purpose"]
    X["Do not reuse<br/>without a new review"]
    D["Delete at the end<br/>of the retention period"]
    K["Keep aggregate counts<br/>for trend analysis"]

    C ==> P
    P -- "yes" --> R
    P -- "no" --> S
    R ==> S
    S ==> A
    A -- "yes" --> U
    A -- "no" --> X
    U ==> D
    D ==> K

    class C detail
    class P,A key
    class R accent
    class S good
    class U good
    class X caution
    class D core
    class K detail
```

> **Remember:** the reason a comment is useful is often the reason it is sensitive. Keep the reason code for analysis and restrict the free text.

---

## Feedback Over Successive Versions

A team that records feedback against each version can see how the prompt's performance changes as it is revised. The pattern over several versions is more informative than any single rate.

**Figure 6.** Feedback counts gathered against three successive prompt versions, with test-set additions marked (schematic).

![Figure 6. Feedback counts gathered against three successive prompt versions, with test-set additions marked (schematic)](fig-H8-version-feedback.svg)

- A drop in flags after a version change is encouraging only if the test set was not changed at the same time.
- A rise in corrections of one kind after a change points to the change as the cause, and the reason field should be checked to confirm it.
- New test cases added after a flag wave should be shown separately in the record, so that improvements are not attributed to a test set that has been made easier.

---

## Case Study (illustrative): Refund Replies

- **Situation:** a customer-service team uses a prompt to draft replies to refund queries. Agents can accept, edit or discard each draft, and a thumbs-up control appears under every draft.
- **Problem:**
  - The thumbs-up rate stayed high, and the team believed the prompt was working.
  - A reviewer found accepted drafts that quoted the wrong refund window.
- **Diagnosis:**
  1. Agents rated tone and layout, because the rating control asked "Was this reply helpful?" and not "Was every fact correct?"
  2. Acceptance was treated as correctness, although agents accepted drafts that looked right and were not checked against the policy.
  3. There was no link from the feedback to the prompt version or to the test set, so the team could not see that the errors clustered in one version.
- **Actions:**
  1. The rating was split into a usability question and a factual-accuracy question, with a correction field for the right window.
  2. Each feedback record was linked to the prompt version, the model setting and the input identifier.
  3. Every correction was reproduced and added to the test set, and the policy window cases were checked on each new version.
  4. Free-text comments were stored apart from the customer identifiers, with a fixed retention period.
- **Result (illustrative):** the factual-accuracy question revealed errors the thumbs-up rate had hidden. The version that caused most of them was identified within a week, and the test set caught the same error in the next version.
- **Side effects / caveats:** agents took longer to rate each draft, and some agents disliked the new questions. The volume of corrections was small, so the team read every one.
- **Lesson:** an overall positive rating can coexist with systematic factual errors. Separate the questions that matter and link each answer to the version that produced it.

---

## Open Questions

- **How much weight should implicit signals carry against explicit ones?**
  - The trade-off depends on volume, bias and the purpose of the analysis, and no general rule has been settled.
- **Can acceptance be treated as evidence of correctness?**
  - People accept plausible outputs they do not check. Methods that separate acceptance from verification are still limited.
- **How can feedback from silent users be reached without intruding on them?**
  - Sampling and passive measures help, but each raises questions about consent and fairness.
- **How long should feedback text be kept?**
  - The value of old comments for trend analysis must be weighed against the risk of holding sensitive text for longer than needed.

---

## Summary

- **Feedback signals** are explicit, given on purpose, or implicit, inferred from behaviour.
- **Explicit** signals include ratings, flags, corrections and comments; a correction says what was expected, and a rating says only that something was not right.
- **Implicit** signals include edits, regenerations, abandonment, escalation and acceptance; each has several possible meanings.
- **Ambiguity** is reduced by listing alternative explanations and sampling the underlying outputs before a signal is counted.
- **Capture design** asks once, at the point of use, with reason options, cheap flags and a correction field, and keeps the instrument stable.
- **Reliability** depends on repeatability, agreement between raters, and the strength of a signal with a clear reason.
- **Responders differ** from silent users, so complaint skew and selection can move a rate without any change in quality.
- **Every record** carries the prompt version, the model settings, the input and output identifiers and the signal type.
- **Feedback text** may contain personal or confidential data, so it is minimised, redacted, separated, restricted and retained for a stated period.

---

## Self-Check

1. Distinguish explicit from implicit feedback, with one example of each.
2. Why is a rating alone a weak basis for deciding what to change in a prompt?
3. What does a correction tell a team that a thumbs-down does not?
4. List three meanings an edit can have, and say how a team would tell them apart.
5. Why can a regeneration be a sign of satisfaction rather than failure?
6. Explain the Joachims and colleagues finding about relative preferences, and why it matters for reading implicit signals.
7. Describe complaint skew and explain how it can change an average without any change in output quality.
8. A rating rate falls from one period to the next. List three checks before concluding that quality fell.
9. What fields must a feedback record carry so that a signal can be attributed to a prompt version and a test set?
10. Why should a version label not be typed into a feedback form by hand?
11. Why is acceptance of an output weaker evidence of correctness than a verified check?
12. A comment says "the customer, Mrs Adeyemi, was charged twice". What privacy steps should apply before this text is stored or shown to a second team?
13. A team wants to add feedback comments to its test set. What should be checked first?
14. Explain why a rise in the rate of corrections of one kind, after a version change, is more informative than an overall rating average.

### Answer Key

1. An explicit signal is a rating, flag, correction or comment that a person gives on purpose. An implicit signal is inferred from behaviour, such as an edit to an output the person was going to use anyway.
2. A rating does not say what was wrong. A low score can reflect a wrong fact, a wrong tone or a wrong length, so the team cannot tell which part of the prompt to change without reading the outputs.
3. A correction names the expected answer, which shows the error and the target. A thumbs-down shows only dissatisfaction, so the cause is still unknown.
4. An edit may fix formatting, wording or substance. The team should classify a sample of edits as formatting, wording or substance, rather than counting all edits as equal.
5. A user may regenerate to compare options and then keep the first result. A regeneration therefore shows that the user explored, but not whether the first output failed.
6. The study found that clicks are informative but biased. Absolute relevance is hard to read from clicks, but relative preferences were reasonably accurate on average. For prompt feedback, this means an implicit signal should be read as a comparison and checked against independent judgement, rather than as a verdict.
7. Dissatisfied users are more likely to respond, so as the responders shift toward complaints the average falls. The quality of outputs may be unchanged while the rate changes.
8. Check the change in the mix of responders and their groups; check whether the input mix or the number of outputs shown has changed; check whether the prompt version, the model or the interface changed in the period.
9. The prompt version identifier, the model identifier and settings, the input identifier, the output identifier, the timestamp and the signal type and reason.
10. A hand-typed label is often wrong or out of date, and a copied prompt can carry an old label. The identifier should come from the stored prompt or deployment record.
11. People accept plausible outputs without checking them. Acceptance shows use, not correctness, so it must be confirmed by a check against the source.
12. The text names a customer and describes a billing matter. It should be redacted or the name removed, stored separately from the linked identifiers, restricted in access, and shared with the second team only if the purpose is stated and approved.
13. The text must be checked for personal and confidential content, the purpose and approval for reuse confirmed, and the case reproduced and classified before it is added as a test item.
14. The category breakdown points to a cause: a change in one kind of correction after a version change suggests that change. An overall average blends many causes and can hide a real shift.

---

## Glossary

| Term | Meaning |
|---|---|
| Acceptance | An output used or sent without change, which signals use but not necessarily correctness. |
| Abandonment | A user leaving a session or stopping use of an output. |
| Complaint skew | A bias in feedback toward dissatisfied people, who are more likely to respond. |
| Correction | A user-supplied expected answer or fact that replaces an output's content. |
| Edit | A change a user makes to an output before using it. |
| Escalation | Passing a case to another person or process because the output was not trusted enough to act on. |
| Explicit feedback | A signal given deliberately, such as a rating, flag or comment. |
| Failure log | The record of observed failures and their suspected causes. |
| Feedback record | One stored signal linked to the prompt version, input and output that produced it. |
| Flag | A report that an output is harmful, unusable or outside policy. |
| Implicit feedback | A signal inferred from behaviour, without a statement of judgement. |
| Prompt version | One fixed wording of a prompt, together with its settings. |
| Regeneration | A request for another output for the same input. |
| Relative preference | A judgement that one result is better than another, inferred from a choice between them. |
| Response rate | The share of outputs or users that produce a feedback event. |
| Test set | A fixed set of inputs used to compare versions. |
