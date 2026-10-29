# A.12. Thinking Like a Prompt Engineer

Two people receive the same output from a model: a confident paragraph recommending a supplier. The first reads it, notes that it is persuasive, and forwards it.

The second asks what the model could have seen, what it was asked to value, what it would have said if the supplier had been worse, and whether the claims in the paragraph can be traced to anything in the material. Both have the same tool and the same text. The difference is a habit of thought, and that habit is the skill itself. Thinking like a prompt engineer means treating every prompt as a hypothesis about what a model will do, and every output as evidence to be weighed.

> **Definition — Prompt engineering mindset:** a set of habits of thought in which the writer anticipates how a model will read a request, specifies what a good result is before asking for it, and judges outputs by evidence rather than by fluency.

> **Definition — Hypothesis (in prompting):** a prediction about what a prompt will produce on a defined set of inputs, which can be tested and may turn out to be wrong.

**Why it matters**

- The skill is not a list of tricks. Tricks age as tools change; habits of thought carry over to new tools.
- Most poor results come from a mismatch between what the author meant and what the model could infer. Thinking from the model's side closes that gap.
- A practitioner who thinks like a prompt engineer is less likely to be impressed by fluency and more likely to ask for evidence.
- The mindset also covers the people who depend on the work: the reviewer, the customer and the next user of the prompt.

---

## Think From the Model's Side

A model receives text. It does not hold the author's intentions, the organisation's history or the purpose behind the request, unless those things appear in the text. A useful habit is to read a prompt as a reader who has only the page.

- **What does it know?** Only what is in the prompt and what it learned in training. Anything else is absent, however obvious it seems to the author.
- **What will it assume?** Where the prompt is silent, the model fills the gap with what is most typical. The gap is therefore a prediction about the output, not a neutral space.
- **What is it rewarded for?** A model trained to be helpful and fluent tends to produce an answer, even when the honest answer is that the material does not say.

> **Key point:** the question is never only "what do I want?" It is also "what will this text make the model do?"

**Figure 1.** The reading habit: a prompt is read as a model reads it, and each gap is treated as a prediction.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    P["Draft prompt"]
    R["Read it as the model:<br/>only the page is known"]
    G{"Is there a gap the<br/>model must fill?"}
    PR["Predict the typical fill<br/>and write it down"]
    CL["Close the gap in the text<br/>or allow an honest silence"]
    OK["Prompt ready to test"]

    P ==> R ==> G
    G -- "yes" --> PR ==> CL ==> OK
    G -- "no" --> OK

    class P core
    class R key
    class G key
    class PR accent
    class CL detail
    class OK good
```

---

## Specify the Success Before the Request

The habit of defining success first is the most valuable one a practitioner can build.

- **Write the failure before the success.** Ask what a wrong output would look like, and what it would cost. The answer shows what must be checked.
- **Name the consumer.** Who or what will use the output, and what they need from it. A reader wanting a decision and a parser wanting fields need different outputs.
- **Set the finish line.** State what finished looks like, so that the model does not stop too early or continue too long.

> **Watch out:** a success criterion written after seeing the output is an excuse for the output. Write it first.

---

## Treat Every Prompt as a Hypothesis

A prompt that works once has made a claim: that it will work on the inputs it will meet. That claim must be tested before it is trusted.

- **Predict before running.** Write down what the prompt should produce on a few inputs, and what would surprise you.
- **Look for the case that breaks it.** An experienced practitioner looks first for the input most likely to fail, not the most typical one.
- **Change one thing and observe.** A hypothesis about a cause is tested by changing that cause alone.

**Figure 2.** The hypothesis cycle: predict, test, compare and revise.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    H["Hypothesis: this prompt<br/>does X on these inputs"]
    PR["Predict the output<br/>and what would surprise"]
    T["Run on fixed inputs,<br/>including the breaking case"]
    C{"Does the result match<br/>the prediction?"}
    KP["Keep the hypothesis<br/>for wider testing"]
    RV["Revise the explanation<br/>and change one cause"]

    H ==> PR ==> T ==> C
    C -- "yes" --> KP
    C -- "no" --> RV
    RV -. "new hypothesis" .-> H

    class H core
    class PR key
    class T accent
    class C key
    class KP good
    class RV caution
```

---

## Weigh the Evidence in an Output

An output is evidence, not an answer. Its weight depends on what it could have been checked against.

- **Fluency is not evidence.** A well-written paragraph shows fluency. It says nothing about whether the claims are supported.
- **Explanations are claims.** A model's reasoning is text. It may describe the process that produced the answer, or it may not. Treat it as a claim to verify.
- **Agreement across runs is a signal.** Consistent results across several runs on fixed inputs are more informative than one good run.
- **Checks need access.** A self-check helps only when the model can compare its answer with something it can actually see, such as the source text.

> **Key point:** ask what the output could have been checked against, and whether that check was done.

**Figure 3.** The evidence weighing a practitioner applies to each output (schematic).

![Figure 3. The evidence weighing a practitioner applies to each output (schematic)](fig-A12-evidence-weighing.svg)

---

## Think About the Whole Chain

A prompt rarely stands alone. Its output feeds a reviewer, a system or a decision, and each link can change the meaning of the result.

- **The consumer.** What will the next person or system do with the output? A field that a system cannot read is a failure, however good the content.
- **The input.** Where did the material come from, and how complete and current is it?
- **The reviewer.** Who checks the output, against what, and with what time? A review that cannot happen in practice is not a control.
- **The record.** Will anyone be able to tell later which prompt, version and conditions produced this output?

**Figure 4.** The chain that a prompt sits within, from its inputs to the decision it supports.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    IN["Inputs<br/>source, completeness, currency"]
    PM["Prompt and version<br/>with recorded conditions"]
    OUT["Output"]
    RV["Reviewer<br/>checks against the source"]
    CN["Consumer<br/>system or person"]
    DC["Decision or action"]
    RC["Record<br/>prompt, version, date"]

    IN ==> PM ==> OUT ==> RV ==> CN ==> DC
    PM -.-> RC
    OUT -.-> RC

    class IN detail
    class PM core
    class OUT key
    class RV key
    class CN key
    class DC caution
    class RC good
```

---

## Expect Drift and Plan for It

- **Inputs change.** The material a prompt meets next year will differ from today's test set.
- **Models change.** A provider's update can alter results without any change to the prompt.
- **People change.** The author moves on, and the reviewer's standard shifts.

A practitioner plans for these by keeping the test set, the record and the review schedule alive, so that change is noticed rather than discovered by accident.

---

## Case Study (illustrative): A Practitioner's Review of a Prompt

- **Situation:** a grants officer at a foundation used a prompt to summarise applications for a panel. The summaries were fluent and consistent, and the panel liked them.
- **Problem:** a panel member noticed that one applicant's budget was described as larger than it was. The officer had not checked the summaries against the applications.
- **Diagnosis:**
  - the output was judged by its fluency, not against its source;
  - the prompt had no defined failure, so no one looked for omitted or misstated figures;
  - the consumer, the panel, had not been told which parts were generated and which were checked.
- **Actions:**
  1. Wrote the failure first: any figure that does not appear in the application, and any omitted funding source.
  2. Required each figure in a summary to be checked against its application page before release.
  3. Labelled the generated summaries as drafts, and recorded the prompt version used for each panel.
  4. Re-tested the prompt monthly on a fixed set of past applications.
- **Result (illustrative):** the next panel's summaries included two figure errors that the checks caught before release, and the panel received the checked summaries with their labels.
- **Side effects / caveats:** the checking took the officer about an hour per panel, and the panel had to accept a slower turnaround.
- **Lesson:** the thinking that matters is the thinking before and after the prompt: what failure looks like, who depends on the output and how the output is checked.

**Figure 5.** The sequence of practitioner habits applied in the grants case.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    F1["Fluent output trusted<br/>and forwarded"]
    H1["Failure defined first:<br/>figures not in the application"]
    H2["Consumer named:<br/>panel told which parts are checked"]
    H3["Every figure checked<br/>against its application page"]
    H4["Monthly re-test on<br/>fixed past applications"]
    OK["Checked drafts released<br/>with recorded versions"]

    F1 ==> H1 ==> H2 ==> H3 ==> H4 ==> OK

    class F1 caution
    class H1,H2 key
    class H3 accent
    class H4 detail
    class OK good
```

---

## Common Failures of the Mindset

- **Overconfidence after success.** One good result is taken as proof, and no test set is built.
- **Blaming the tool.** A poor result is attributed to the model when the specification omitted a purpose or a standard.
- **Attachment to a prompt.** A prompt that took effort to write is kept even when its tests show it failing.
- **Testing only on one's own inputs.** The author's examples are the easy cases, because the author already knows what was meant.
- **A review that is only nominal.** A reviewer who never finds errors, or who is given too little time to look, provides no control.
- **Ignoring the cost of checking.** A technique is adopted without estimating the effort needed to verify its outputs.

> **Watch out:** the most dangerous failure is the one that feels like competence. A practitioner who has stopped testing may be right for a long time, and wrong at the moment it matters most.

## Building the Habit

Habits of thought are built by repetition in ordinary work, not by a single insight. Several practices help the habit take hold.

- **Read the prompt before sending it.** Each time a request is about to be sent, read it once as the model would, with only its text in view, and note any gap.
- **Write the failure before the request.** A short sentence describing the most damaging wrong output, written before the request, changes what gets checked.
- **Keep a note of surprises.** When an output is not what was predicted, record the prediction and the result. The pattern of surprises shows where understanding is weakest.
- **Ask who relies on the output.** Naming the reader or the system that depends on the result makes the required standard clearer.
- **Revisit the test set.** A test set that has not been changed for months may no longer represent the inputs in use.

These practices take a few minutes each. Their value lies in being done every time, because the failures they prevent are rarely the ones anyone expects.

## Open Questions

- **Will the mindset remain necessary as tools improve?**
  - Some habits may be built into tools, but the need to define success and check evidence seems likely to persist. The balance is uncertain.
- **How can the habit of checking be taught at scale?**
  - Habits are slow to form and easy to abandon under time pressure. Effective ways to build them across organisations are not well established.
- **Where should responsibility sit when many people use one prompt?**
  - Authors, reviewers and consumers each share responsibility. Clear allocation is still a matter of local practice.

---

## Summary

- Thinking like a prompt engineer means reading a prompt as a model reads it, and treating gaps as predictions about the output.
- Define the **failure** and the **consumer** before asking for the output, and set the **finish line**.
- Treat every prompt as a **hypothesis**: predict, test on fixed inputs including the breaking case, and revise one cause at a time.
- Weigh an output as **evidence**: fluency is not support, explanations are claims, and checks need access to the source.
- Think about the whole chain, including the inputs, the reviewer, the consumer and the record.
- Expect **drift** from changing inputs, models and people, and keep the test set, record and review alive.

---

## Self-Check

1. Define the prompt engineering mindset. Why is it more durable than a list of techniques?
2. What does it mean to read a prompt as the model reads it? Give an example of a gap and the prediction it creates.
3. Why should the failure be written before the success?
4. Explain what is meant by treating a prompt as a hypothesis, and describe how to test it.
5. Why is a model's explanation of its reasoning a claim rather than evidence?
6. When is a model's self-check useful, and when is it not?
7. Name the four links of the chain a prompt sits within, and say which is most often neglected.
8. What are the three sources of drift a practitioner should plan for?
9. In the grants case, which habit was missing before the error was noticed?
10. A colleague argues that prompt writing is about finding the right words. Respond with two points about what the skill consists of.
11. How would you test whether a reviewer is an effective control rather than a formality?
12. Describe the habits a new practitioner should develop first, and explain why in order.

### Answer Key

1. The mindset is a set of habits of thought: anticipating how a model reads a request, specifying success before asking, and judging outputs by evidence. It lasts because tools change faster than habits of careful specification and checking.
2. It means reading the prompt with only its text in mind. A gap, such as no stated audience, invites a prediction, such as the model choosing a general audience; the practitioner writes that prediction down and then closes the gap or allows an honest silence.
3. The failure shows what must be checked, what it would cost and how to recognise it. Writing the success first tends to excuse outputs that look right but are wrong.
4. A prompt makes a claim about what it will produce on inputs it will meet. The claim is tested by predicting the output, running the prompt on fixed inputs including a breaking case, comparing the result with the prediction and revising one cause if they differ.
5. The explanation is text generated like any other, and it may not describe the process that produced the answer. It must be checked against the material.
6. A self-check is useful when the model can compare its answer with something it can actually see, such as the source text. It is not useful when the check depends only on the model's own confidence.
7. Inputs, the prompt and its version, the reviewer and the consumer, with the record linking them. The reviewer link is most often weak in practice, or the record is most often missing, depending on the team.
8. Changing inputs, changing models and changing people.
9. The habit of defining the failure first, and of checking each figure against the source before release, was missing. The output was judged by fluency, and the consumer was not told which parts were checked.
10. First, the words matter less than the specification and the test, which determine whether the words work. Second, the test must be run on inputs the prompt will meet, and its failures must be recorded.
11. Check whether the reviewer's findings change outputs: sample reviewed outputs, check whether errors were caught, and measure the time the review takes against the time allowed. A reviewer who never finds anything, or who cannot finish within the time allowed, is a formality.
12. Begin with reading the prompt as the model reads it, because that reveals gaps. Then define the failure and the consumer, because that sets what to check. Then treat prompts as hypotheses and test them, because that reveals whether they work. Last, weigh the evidence and plan for drift, because those habits sustain the work over time.

---

## Glossary

| Term | Meaning |
|---|---|
| Breaking case | A test input most likely to make a prompt fail. |
| Consumer | The person or system that uses an output, and needs it in a particular form. |
| Drift | Change in results over time caused by changing inputs, models or people. |
| Finish line | A statement of what counts as a completed output. |
| Hypothesis | A testable prediction about what a prompt will produce on defined inputs. |
| Mindset | A set of habits of thought applied to prompt writing and to judging outputs. |
| Self-check | A review of an output by the model itself, useful only when it can compare the output with a source it can see. |
