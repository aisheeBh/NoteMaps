# H. Iterative Prompt Refinement Methods

A first prompt for giving students feedback on CV bullet points often reads well. The feedback is polite, specific in tone and quick to produce.

Tested on twenty real CVs, the same prompt may praise weak bullet points and overlook missing measures of achievement, and nothing in its fluent output reveals either fault. What turns such a prompt into a dependable tool is a method: a repeatable way to find out what the prompt actually does, to change it on purpose, and to confirm that each change helped without breaking what already worked.

> **Definition — Iterative prompt refinement:** the disciplined improvement of a prompt through repeated cycles of running it, observing its outputs against stated criteria, diagnosing why they fall short, making a deliberate change and testing whether the change helped, with each step recorded.

**Why it matters**

- A first draft is a hypothesis about how a model will read a request. It is rarely right for every input that matters, and its writer usually cannot see where it fails.
- Fluent output rewards impression. A reviewer who reads one answer and feels satisfied has tested one input, under one set of settings.
- Changes that are not recorded cannot be repeated, audited or handed to a colleague, so the same mistakes return after each new edit.

---

## What the Subject Covers

- Iterative prompt refinement is the revision stage of professional prompt work. It begins once a prompt exists and continues for as long as the prompt is in use, because inputs change and models are updated.
- The subject covers the cycle itself and the families of methods that make each stage dependable. These range from ways of reading a failure, to ways of judging whether a change helped, to ways of keeping a team's prompts under control.
- It excludes the craft of writing a first prompt and the reusable patterns that recur across tasks. Those come before refinement and have their own logic, although refinement depends on them.

> **Watch out:** refinement is not rewording. Changing a sentence and reading the new answer is a guess. Refinement needs a fixed set of inputs, a stated criterion and a record of what changed. Without these, an apparent improvement may be an accident of the one example that happened to be read.

---

## Three Traditions and a Newer Strand

The practice is young as a named discipline, but its methods were borrowed from older fields. Three traditions matter most: experimental design, software testing and quality improvement. A fourth strand, research on whether models can improve their own output, is the newest and the most contested.

**Figure 1.** Milestones in the traditions and studies that shaped the practice, from 1935 to 2024.

![Figure 1. Milestones in the traditions and studies that shaped the practice, from 1935 to 2024](fig-H-origins-timeline.svg)

### Experimental design

- The central idea is controlled comparison: change one factor, hold the rest fixed and compare the outcome with a baseline.
- Ronald Fisher's *The Design of Experiments* (1935) argued that varying one factor at a time cannot reveal how factors interact. An effect that depends on another factor looks inconsistent when the factors are varied separately. Factorial designs, which vary several factors together, can detect such interactions.
- Clinical and agricultural trials added randomisation, control groups and blinding. Each reduces the chance that a difference reflects how cases were chosen or judged, rather than the treatment itself.

### Software testing practice

- Software teams have long kept regression suites: fixed sets of cases that must still pass after every change. Version control and release gates sit beside them.
- Prompt work borrowed these habits. A prompt behaves like code in one respect: a small edit can have effects elsewhere, and everyone who depends on the prompt needs to know what changed.
- Behavioural testing carried the idea into language-model evaluation. Ribeiro and colleagues (2020) argued that held-out accuracy tends to overstate how well language models perform, and proposed organising tests by capability and by test type.

**Study card — Ribeiro, Wu, Guestrin and Singh (2020), "Beyond Accuracy: Behavioral Testing of NLP Models with CheckList" (ACL 2020)**

- **Design:** a testing method built on a matrix of linguistic capabilities and test types, with a tool for generating many test cases, and a user study of practitioners who used it.
- **Finding:** the authors argued that accuracy on a held-out set can hide specific failures. In the user study, practitioners using the tool wrote more tests and found more bugs than those who did not.
- **Significance:** borrowing behavioural testing from software engineering gave language-model evaluation a way to target particular failures rather than average them away.
- **Caveat:** the tests are only as good as the capabilities and cases the tester chooses to cover, so coverage has to be argued for, not assumed.

### Quality improvement cycles

- Walter Shewhart's 1939 cycle of specification, production and inspection set out a loop in which a process is designed, run, examined and adjusted.
- W. Edwards Deming taught a plan-do-check-act variant to Japanese engineers in 1950. He later revised it to plan-do-study-act, preferring *study* to *check* because the aim is to learn from a result rather than only to inspect it.
- Prompt refinement inherits the loop and its emphasis on learning from each pass. The first design is treated as a plan to be tested, not a verdict.

### Research on model self-refinement

- A newer strand asks whether a model can improve its own output. Madaan and colleagues (2023) showed that one model could generate an output, write feedback on it and refine the output in a loop, with gains on several tasks and no additional training.
- Bai and colleagues (2022) trained assistants whose responses were critiqued and revised against a written list of principles. The standard for criticism was made explicit rather than left to the model's unstated judgement.
- Saunders and colleagues (2022) trained models to write critiques that help people check summaries. Their question is the one refinement must answer: how much of any improvement comes from the model, and how much from the information the model is given.

**Study card — Saunders, Yeh, Wu and colleagues (2022), "Self-critiquing models for assisting human evaluators" (arXiv preprint, June 2022)**

- **Design:** language models were fine-tuned to write natural-language critiques of summaries, and people checking summaries were compared with and without the critiques.
- **Finding:** with the model's critiques to help them, human evaluators found more of the flaws in summaries than they did unaided. Larger models wrote more useful critiques, but the critiques were still less helpful than critiques written by people.
- **Significance:** a model's critique is most useful as an aid to a human judge, rather than as a replacement for one.
- **Caveat:** this is a preprint, tested on one summarisation task. Its setup differs from everyday prompting, so its results cannot be assumed to transfer directly.

---

## The Central Refinement Cycle

Every method in this subject serves one loop. The loop has four working stages, a decision and a stopping rule. The four stages are observe, diagnose, change and test, and the record is kept throughout.

**Figure 2.** The refinement cycle, which repeats until a stopping rule is met.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    OB["Observe<br/>run one version on the fixed test set"]
    DG["Diagnose<br/>name the symptom and a probable cause"]
    CH["Change<br/>one component, logged with its reason"]
    TS["Test<br/>same inputs, same settings, same criteria"]
    DC{"Did the target failure improve<br/>without new failures?"}
    RJ["Revert or rethink<br/>record why the change failed"]
    AC["Accept the version<br/>record it with its results"]
    SR{"Stopping rule met?"}
    MN["Release and monitor<br/>sample real use"]

    OB ==> DG ==> CH ==> TS ==> DC
    DC -- "no" --> RJ
    RJ -.-> DG
    DC -- "yes" --> AC ==> SR
    SR -- "no" --> OB
    SR -- "yes" --> MN

    class OB,DG,CH,TS key
    class DC,SR accent
    class RJ caution
    class AC good
    class MN core
```

> **Definition — Refinement cycle:** the repeated sequence of observing a prompt's outputs, diagnosing why they fall short, changing the prompt and testing the change against the same inputs.

> **Definition — Prompt version:** one fixed wording of a prompt, together with the settings it was run with and the identifier under which it is recorded.

> **Definition — Test set:** a fixed set of inputs, chosen before a comparison begins, used to compare prompt versions. Its contents do not change while versions are being compared.

> **Definition — Stopping rule:** a condition written down in advance that decides when a version is accepted or when revision ends.

### Observe and diagnose

- **Observe.** Run one prompt version on the test set, with fixed settings, and read each output against written criteria. Reading is also recording: every failure is entered in a failure log with its input, version, settings, symptom and suspected cause.
- **Diagnose.** Name each symptom in terms of the output, such as an invented clause number or a missing exception. Then propose a probable cause in terms of the prompt, such as an ambiguous term, a fact placed far from the task or an absent example.
- A diagnosis is a hypothesis. It should predict where else the symptom will appear, so that the next test can check it.

### Change and test

- **Change.** Make the smallest edit that tests the hypothesis, and record it in a change log together with the reason for it.
- **Test.** Run the new version on the same test set, under the same settings, and compare it with the baseline. Check for new failures as well as the one that was targeted, because a fix that breaks another case is not a fix.

> **Key point:** the cycle is only as sound as its test set and its stopping rule. A test set edited to suit the latest version tests nothing, and a cycle without a stopping rule runs until the budget or the patience runs out.

**Formula:** pass rate for a version = cases passed ÷ cases in the test set. Compare versions only on the same test set, and report the size of the set, so that a small set is not mistaken for a large one.

### The records behind the cycle

The cycle depends on four records, each with a different purpose. They are often confused, and a team that keeps only one of them usually cannot answer the question it most needs answered.

**Table 1.** The four records that support refinement, what each holds and the question each answers.

| Record | What it holds | Who keeps it | Question it answers |
|---|---|---|---|
| Failure log | Dated observed failures, with input, version, settings, symptom and suspected cause | Whoever runs the tests and reviews real use | What is going wrong, and how often? |
| Change log | Each change, its reason, and the test results before and after it | The prompt's owner | What changed, and why did it change? |
| Test set | Fixed inputs, with the criteria each output must meet | The team, held stable across versions | Compared with what? |
| Version record | The wording, model identifier, settings and identifier of each release | The release process | Which exact prompt produced this output? |

### Why one change at a time

- If two components change together, a gain or loss cannot be credited to either. This is the practical lesson of Fisher's argument. Teams apply it by changing one component per version, where a component is a separable part of the prompt: the instruction, an example, the context or the output format.
- Single-change steps are slower. Teams accept that cost when a wrong attribution would be expensive to repeat, and they relax it when a change is cheap to reverse and cheap to test.

**Figure 3.** Two version histories for the same prompt: one records single changes, the other records several changes together.

![Figure 3. Two version histories for the same prompt: one records single changes, the other records several changes together](fig-H-version-history.svg)

> **Watch out:** one change at a time is not always enough. Two components can interact, so an edit that helps only in combination with another will look like a failure when tested alone. Such cases need a deliberate joint test, not an accumulation of unexplained edits.

### Knowing when to stop

- Revision has diminishing returns. A stopping rule set before the cycle begins keeps the work honest. It may name a target pass rate on the test set, a number of versions without a new critical failure, or a budget.
- Stopping is a release decision, not the end of the work. After release, sampled real use reveals inputs that the test set did not contain, and the cycle begins again from observation.

---

## Families of Methods

Six families of methods make the cycle dependable. They answer different questions, carry different risks and are rarely used alone. Working teams combine several of them, and the combination matters more than the choice of any single method.

**Table 2.** The six families of methods, the question each answers, the evidence it produces and its main risk.

| Family | Question it answers | Typical evidence | Main risk |
|---|---|---|---|
| Diagnostic methods | Why is this output failing? | Reproduced failures and the failure log | A diagnosis that fits the story but not the data |
| Controlled comparison | Did this version beat the baseline? | Paired results on a fixed test set | Too few cases to separate a gain from noise |
| Judgement methods | Is this output good enough? | Ratings against anchored criteria, and model critiques | Raters disagree, or critiques share the author's blind spots |
| Traceability and regression | What changed, and what broke? | Version records and regression sets | Records that drift from the text actually sent |
| Feedback and team process | Where do failures come from, and who acts on them? | Explicit and implicit signals, and agreed workflows | Signals that mislead, or ownership that stalls |
| Automated search | Which candidate prompt scores best on a measure? | Scores on a development set | Optimising a measure that does not match the need |

- **Diagnostic methods.** Reading an output against its criteria and reproducing a failure before explaining it both come before any change. Much wasted revision follows from a wrong diagnosis, not from a poor edit.
- **Controlled comparison.** Fixed baselines, paired inputs and simple tests of whether one version beats another. Running many comparisons across many versions raises the chance of a spurious gain, so comparison needs its own discipline.
- **Judgement methods.** Human rating against anchored criteria, with calibration between raters, remains the reference. Model critique can add speed, but it must be checked against that reference before its verdicts are trusted.
- **Traceability and regression.** Every output must link back to the exact version that produced it, and a fixed set of past failures must keep passing after each change.
- **Feedback and team process.** Signals from people who use the outputs, whether explicit or inferred from their behaviour, feed the failure log. A workflow decides what happens to them and who owns each prompt.
- **Automated search.** A model or a program proposes candidate prompts and a score selects among them. It multiplies the number of versions tested, so the quality of the scoring measure becomes the main limit on the result.

---

## How the Methods Interact

The families are not independent stages. Each one changes what the others can do, and most failures of a refinement programme come from a broken link between two families rather than from a weak method on its own.

**Figure 4.** How the method families feed one another in a working refinement programme.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    FB["Feedback and team process<br/>where failures come from"]
    DI["Diagnostic methods<br/>what is failing, and why"]
    CC["Controlled comparison<br/>did this version beat the baseline"]
    JU["Judgement methods<br/>how quality is scored"]
    TR["Traceability and regression<br/>what changed, and what broke"]
    AS["Automated search<br/>proposes candidate versions"]
    HO["Held-out set<br/>confirms a choice on new inputs"]

    FB -- "new failures" --> DI
    DI ==> CC
    JU -- "scores" --> CC
    CC ==> TR
    TR -. "regressions reopen diagnosis" .-> DI
    AS -- "candidates" --> CC
    JU -. "scores drive the search" .-> AS
    CC ==> HO
    HO -- "confirms or rejects" --> TR

    class CC core
    class FB,DI,JU,AS key
    class TR good
    class HO accent
```

- **Diagnosis sets the next change.** A poor diagnosis wastes a whole cycle, because the change tests the wrong idea.
- **Comparison is only as good as judgement.** A difference between two versions is meaningful only if the scores on which it rests are reliable.
- **Traceability makes comparison possible over time.** Results from different weeks can be compared only when the version and the model identifier are pinned.
- **Feedback keeps the cycle supplied.** Failures reported in use become entries in the failure log, which then feed diagnosis again.
- **Automated search needs a check it cannot see.** Because it tries many candidates, a search will eventually find one that scores well by chance. A held-out set, which the search never sees, is the usual safeguard.

> **Definition — Held-out set:** a set of inputs kept back from any search or selection, used only to confirm that a chosen version performs well on new inputs.

> **Definition — Overfitting:** tuning a prompt so closely to the inputs in the test set that its performance on new inputs is worse than the test results suggest.

> **Key point:** a regression set and a held-out set answer different questions. The regression set asks whether known failures still pass. The held-out set asks whether an improvement survives inputs the team has not already seen.

---

## Landmark Debates

### Can a model reliably critique its own output?

This is the central debate of the field, and the evidence is mixed.

- **The case for self-refinement.** Madaan and colleagues (2023) reported gains from a loop in which one model generated, critiqued and revised its own output. The appeal is cost: no extra data and no training are needed.
- **The case against intrinsic self-correction.** Huang and colleagues (2024) found that models asked to revise their own reasoning without external feedback did not reliably improve, and sometimes got worse. They argued that many earlier positive results relied on oracle labels, which tell the system when an answer is wrong. A deployed system does not have that information.
- **The role of outside evidence.** Gou and colleagues (2024), in CRITIC, let a model check its output with external tools, such as a search engine or a code interpreter. They reported that removing the tools weakened the gains, which suggests that the evidence the critic can see matters more than its own confidence.

**Study card — Kamoi, Zhang, Zhang, Han and Zhang (2024), "When Can LLMs Actually Correct Their Own Mistakes? A Critical Survey of Self-Correction of LLMs" (Transactions of the Association for Computational Linguistics, 2024)**

- **Design:** a critical survey of published self-correction studies, examining how their research questions, frameworks and evaluations were set up.
- **Finding:** the authors reported that few prior studies showed successful self-correction with feedback from prompted models, except in tasks well suited to it. Self-correction worked well when reliable external feedback was available.
- **Significance:** whether self-correction works depends heavily on the evidence the correction is allowed to use, and on how the experiment is designed. Claims of success need that design to be stated.
- **Caveat:** a survey's conclusions depend on the studies it reviews, and this area is moving quickly.

The resolution that is emerging is practical rather than absolute. A critique is worth acting on when the critic can compare the draft against something it can see. A critique that draws only on the draft's own wording is a second opinion, and it needs a human or an external check before it is relied on.

**Figure 5.** A decision path for deciding how far to trust a model's critique of its own output.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    Q1{"Can the critic compare the draft<br/>with evidence it can see?"}
    Q2{"Does the revised version beat<br/>the baseline on held-out inputs?"}
    U1["Use the critique as a checklist<br/>and verify each flagged fault"]
    U2["Accept the revision<br/>and log the critique method"]
    H1["Treat the critique as a second opinion<br/>and keep human review"]
    H2["Reject the revision<br/>and record the failure"]

    Q1 -- "yes" --> U1 ==> Q2
    Q1 -- "no" --> H1
    Q2 -- "yes" --> U2
    Q2 -- "no" --> H2

    class Q1,Q2 key
    class U1 accent
    class U2 good
    class H1 caution
    class H2 caution
```

### Should automated search replace hand-written prompts?

- **The case for search.** Automated methods can propose instructions that match or beat those written by people on some tasks. Khattab and colleagues (2023) proposed DSPy, a programming model in which pipelines of model calls are tuned against a metric using demonstrations, rather than edited by hand.
- **The case against.** Search optimises the measure it is given. A weak measure produces a prompt that scores well and serves the wrong purpose. The quality of the measure, not the cleverness of the search, usually decides the outcome.
- **Where the debate stands.** Most practitioners treat automated search as a way to explore candidates, with humans choosing among them and checking the result on held-out inputs. Full replacement of human judgement is not yet supported by the evidence.

> **Watch out:** a prompt that scores higher on a development set may have learned that set's quirks. Its improvement is real only if it survives a held-out set that was never used in the search.

### How much testing is enough?

- **Small sets mislead.** With a few cases, the difference between two versions can be noise. A team that declares a winner on eight inputs has made a claim it cannot support.
- **Exhaustive testing is impractical.** Teams cannot test every possible input, so they test a representative spread and concentrate effort where a failure would be most costly.
- **Proportionate rigour.** The debate is less about one correct amount than about matching the depth of testing to the cost of an error and the ease of checking, as set out in Figure 6 below.

### Can people and models judge quality?

- Model judges scale to large volumes of output, but they can carry systematic biases, including preferences for particular positions or lengths.
- Human judges are slower and disagree with one another unless they are trained and calibrated against shared anchors.
- The working consensus is to calibrate both: check a model judge against people on a sample, and use people where a wrong verdict would be costly.

---

## The State of the Field

- **Practice has moved from individual craft to evaluation-driven work.** Test sets, version records and regression runs are increasingly expected for prompts that reach customers or feed automated systems.
- **Automated optimisation is an established research direction.** It is built into some development tools, but its reliability still depends on the quality of the measure it optimises.
- **Evidence about self-correction is mixed.** The field is still establishing which conditions make a model's critique of its own output reliable, and which do not.
- **Field studies are fewer than benchmark studies.** Most published evidence comes from controlled tasks, so practitioners must test a refinement method in their own setting before trusting it.
- **Model updates change behaviour under a fixed prompt.** Refinement is therefore never finished. Regression testing after each model change is widely treated as a basic professional discipline.

---

## Professional Use

### Scaling effort to stakes

Professionals do not apply the full cycle to every prompt. They match the depth of testing and review to the cost of an error and to how easily the output can be checked.

**Figure 6.** Matching the depth of refinement and evaluation to the cost of an error and the ease of checking the output.

![Figure 6. Matching the depth of refinement and evaluation to the cost of an error and the ease of checking the output](fig-H-stakes-matrix.svg)

- **High cost, hard to check.** The full cycle applies: people judge against a rubric, versions are logged, regression sets run after every change, and release is staged.
- **High cost, easy to check.** Automated checks and a fixed test set carry most of the load, with a named reviewer for each release.
- **Low cost, hard to check.** A small test set and a clear statement that outputs are drafts are often enough, with sampled review in use.
- **Low cost, easy to check.** A few quick one-change trials and a short change log are proportionate.

### Roles around the cycle

- **Owner.** One named person is accountable for the prompt's wording, its version history and its release decisions.
- **Tester.** A person who runs the test set and records results without being the person who made the change.
- **Reviewer.** A second person who checks each proposed change before it is accepted.
- **In practice:** a prompt with no named owner tends to accumulate edits that nobody can explain. The owner's job is less to write the prompt than to keep its history intelligible.

### Practical habits

1. **Start from real failures.** Gather a small set of real inputs, including awkward and borderline ones, before the first revision.
2. **Freeze the test set.** Add to it deliberately, with a record, rather than editing it to flatter the latest version.
3. **Change one component per version,** and write the reason before running the test.
4. **Compare on the same inputs, under the same settings,** and report the number of cases alongside the result.
5. **Re-run the regression set after every model change,** even when the prompt has not been touched.

> **In practice:** data rules apply to test sets as much as to live prompts. A test set built from real customer messages carries the same obligations as the messages themselves, and it should be governed in the same way.

---

## Worked Example (illustrative): Tracking a Test Set Across Three Versions

- **Situation:** a team refines a prompt that extracts payment terms from supplier letters. The test set holds twenty letters, chosen before the first run, including four with unusual wording and two with conflicting dates.
- **Steps:** the baseline's most frequent failure was a conflict between two dates, which the prompt never addressed. The team added one rule for conflicting dates, reran the same set, checked for new failures and logged the version with its results.

**Table 3.** Results for three versions on the same test set (illustrative figures).

| Version | Change made | Cases passed | Pass rate | Failure found next |
|---|---|---|---|---|
| V0 | Baseline wording | 12 of 20 | 60% | Conflicting dates resolved arbitrarily |
| V1 | Rule added for conflicting dates | 16 of 20 | 80% | Unusual currency wording missed |
| V2 | Currency examples added | 18 of 20 | 90% | One letter misreads a net-30 clause |

- **Conclusion:** each gain can be traced to one change, so the team knows which rule to keep and which to test again after a model change.
- **Watch out:** the figures are illustrative. A difference of two cases on twenty inputs is too small to claim a reliable improvement, and the team would need a larger test set before drawing that conclusion.

---

### Case study (illustrative): A Careers Service Feedback Prompt

- **Situation:** a university careers service plans to give students instant feedback on CV bullet points. A staff member drafts a prompt that asks for specific, constructive comments on each bullet. The first version reads well when tried by hand.
- **Problem:** when the service tests the prompt on twenty real CVs, it praises bullet points that describe duties rather than results, and it overlooks bullets with no measure of achievement. Staff reviewing a sample of outputs did not notice either pattern, because each comment sounded helpful.
- **Diagnosis:**
  1. The failure log shows that most missed bullets describe duties in the passive voice, which the prompt never mentions.
  2. The prompt has no definition of a measure of achievement, so the model accepts any number as evidence.
  3. Reviewers judged each output by impression, with no written criteria.
- **Actions:**
  1. Wrote three criteria, each answerable yes or no: the bullet names an action, it names a result, and the result has a measure or a clear description.
  2. Changed one component per version: first the definition of a measure, then an example of a duties-based bullet with a constructive rewrite, then the output format.
  3. Fixed a test set of twenty CVs, including some from students with little work experience, and reviewed a stated sample of outputs against the criteria with two reviewers.
  4. Kept a change log, and ran a second check after the university changed the model the service used.
- **Result:** the final version caught most duties-based bullets in the test set, and its comments were more consistent between reviewers. A few bullets from students with little work experience were still judged unfairly, and the team recorded that as an open failure.
- **Side effects / caveats:** the review process lengthened the time from drafting to release, and the criteria favoured quantified achievement, which may penalise some valid bullets in fields where results are hard to measure. The team added a reviewer from the careers team for those fields.
- **Lesson:** the improvement came from making criteria explicit and changing one thing at a time. Wording alone would not have revealed the failure, and a fluent output would have hidden it.

---

## Open Questions

- **Can a model's critique of its own output be made reliable without outside information?**
  - The evidence so far suggests that critique helps mainly when the critic can compare the draft with something external. Whether better methods can close that gap, without outside checks, is not settled.
- **Which measures are good enough to drive automated search?**
  - A search finds whatever the measure rewards. Methods for building measures that track what people actually need are still developing.
- **How small can a test set be before its conclusions become unreliable?**
  - Practical guidance is easy to state but hard to justify. The answer depends on how much variation the task has and on how large a difference the team needs to detect.
- **How should refinement be governed when a model changes under a fixed prompt?**
  - Regression testing can detect change, but it cannot always say whether the change is acceptable. Deciding that requires criteria that may not yet exist for many tasks.
- **Who answers for a prompt that was refined automatically?**
  - Responsibility is shared among the people who wrote the criteria, the people who ran the search and the organisation that deployed the result. How these roles should be recorded is still being worked out in professional practice.

---

## Summary

- **Iterative prompt refinement** is the repeated cycle of observing outputs, diagnosing failures, changing one component and testing the change against a fixed test set.
- **Its roots** lie in experimental design, where controlled comparison and interaction effects were established; in software testing, where regression suites and version records were developed; and in quality improvement, where the plan-do-study-act loop emerged.
- **Model self-refinement** is the newer strand. Its central question is whether a model can judge its own output, and the evidence says it can help mainly when the critic can check the draft against outside information.
- **The records** are the failure log, the change log, the test set and the version record. Each answers a different question, and each is needed.
- **Six families of methods** support the cycle: diagnosis, controlled comparison, judgement, traceability and regression, feedback and team process, and automated search. They work best in combination.
- **Interactions matter.** A weak diagnosis wastes a cycle, a weak judgement undermines every comparison, and an automated search needs a held-out set to guard against chance gains.
- **Stopping rules** written in advance keep revision honest. Release is a decision, and monitoring after release restarts the cycle.
- **Professional use** scales the depth of testing and review to the cost of an error and to how easily the output can be checked.
- **Open questions** include the reliability of self-critique, the quality of measures for automated search, the size of test sets, and the governance of prompts when models change.

---

## Self-Check

1. Define iterative prompt refinement and name the four stages of the refinement cycle.
2. What is the difference between a failure log and a change log, and why does a team need both?
3. Why did Fisher argue that varying one factor at a time is insufficient for understanding a system?
4. Name two habits that software testing contributed to prompt refinement, and explain what each protects against.
5. What did Huang and colleagues (2024) find about intrinsic self-correction, and what did they suggest about earlier positive results?
6. A team's revised prompt scores 18 of 20 on its test set, but the test set was edited after each revision. Why is this result weak evidence of improvement?
7. Explain why changing two components in one version makes it hard to attribute a gain to either.
8. A diagnosis says a prompt fails because its instruction is ambiguous. What prediction should this diagnosis make, and how would you test it?
9. A model critiques its own draft and reports no faults. Under what conditions should the team trust that result, and what would they need in addition?
10. Describe the trade-off between a single broad test set and several narrow ones for a team that refines a prompt used by many departments.
11. An automated search finds a prompt that scores 95 per cent on its development set but does 10 points worse on a held-out set. What does this suggest, and what should the team do next?
12. A prompt that drafts customer letters is refined carefully, but the model it uses is updated without notice. Describe the steps that should have caught any change in behaviour.
13. A small clinic uses a prompt to summarise patient messages for a nurse to read. Using the stakes matrix, decide how much refinement and review it needs and justify the choice.

### Answer Key

1. Iterative prompt refinement is the disciplined improvement of a prompt through repeated cycles of running it, observing outputs against criteria, diagnosing shortfalls, making a deliberate change and testing whether it helped, with each step recorded. The four stages are observe, diagnose, change and test, followed by a decision that is governed by a stopping rule.
2. The failure log records observed failures with their input, version, settings, symptom and suspected cause; it answers what is going wrong. The change log records each change, its reason and the test results before and after; it answers what changed and why. A team needs both because the failure log drives diagnosis and the change log makes the causal story repeatable.
3. Fisher argued that a factor's effect may depend on the level of another factor. Varying one factor at a time cannot detect that interaction, whereas factorial designs can, which is why one-at-a-time experiments can mislead about how a system behaves.
4. Regression suites protect against a change breaking cases that previously worked. Version control and records protect against being unable to say which exact prompt produced an output, or what changed between two versions.
5. Huang and colleagues (2024) found that models asked to revise their own reasoning without external feedback did not reliably improve, and sometimes got worse. They suggested that many earlier positive results relied on oracle labels that tell the system when its answer is wrong, which a deployed system does not have.
6. The test set was changed to fit the revisions, so the score no longer measures the same thing across versions. The result cannot be compared with earlier scores. The team should freeze the test set, record any additions with a reason, and test the revision on a held-out set.
7. If two components change together, any difference in results could come from either change or from their interaction. Without separate tests, the team cannot say which change helped, so it cannot be sure the gain will persist if one component is later edited.
8. The diagnosis predicts that inputs in which the ambiguous term has two plausible meanings should fail, and that clarifying the term should fix those inputs without harming others. The test is a single-change version that defines the term, run on a set that includes inputs where the ambiguity matters, with the same settings.
9. The team should trust the result only if the critic can compare the draft with information it can see, such as the source text or a tool result. Even then, the team should check the revision on held-out inputs and keep human review for consequential outputs.
10. A single broad set covers many uses but may hide weaknesses in any one department. Several narrow sets reveal those weaknesses but cost more to maintain and make overall comparison harder. A practical compromise is a shared core set, plus a regression set per department that must keep passing.
11. The search has overfitted to the development set, so the 95 per cent figure overstates real performance. The team should reject that version as the final choice, record the gap, and either widen the development set or change the search, then confirm any new candidate on a held-out set.
12. The steps that should have caught the change are a fixed test set re-run after each model change, a regression set of past failures, and a version record that names the model identifier. Sampled monitoring of real outputs would catch changes the test set missed.
13. Clinical messages carry a high cost of error and summaries are hard to check quickly, so the matrix points to the full cycle: people judging against a rubric, logged versions, regression runs after each change and a staged release with clinical review. The nurse's reading is a human check, but it should not be the only one.

---

## Glossary

| Term | Meaning |
|---|---|
| Automated prompt search | A procedure in which a model or program proposes candidate prompts and a score selects among them. |
| Baseline version | The unchanged prompt version against which each candidate change is compared. |
| Change log | The record of each change to a prompt, its reason and the test results before and after it. |
| Controlled comparison | Comparing prompt versions under identical conditions, changing one thing at a time. |
| Failure log | A dated record of observed failures, each with its input, version, settings, symptom and suspected cause. |
| Factorial design | An experiment that varies several factors together, so that their interactions can be detected. |
| Held-out set | Inputs kept back from any search or selection and used only to confirm a chosen version. |
| Iterative prompt refinement | The repeated cycle of observing, diagnosing, changing and testing a prompt, with each step recorded. |
| Overfitting | Tuning a prompt so closely to its test inputs that it performs worse on new inputs. |
| Prompt version | One fixed wording of a prompt, with its settings and identifier. |
| Refinement cycle | The repeated sequence of observing outputs, diagnosing shortfalls, changing the prompt and testing the change. |
| Regression set | A subset of past failures and cases that must keep passing after every change. |
| Self-critique | A step in which a model assesses output it has produced against stated criteria. |
| Stopping rule | A condition written in advance that decides when a version is accepted or revision ends. |
| Test set | A fixed set of inputs used to compare prompt versions under identical conditions. |
