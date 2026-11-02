# H.2. Reading and Diagnosing Poor AI Outputs

In an illustrative case, a contracts analyst asks a model to list the payment terms in a supplier agreement. The reply is confident, neatly tabulated and gives a payment window of thirty days, citing a clause number. The agreement says forty-five days, and the cited clause concerns delivery, so the answer is wrong in two separate ways. Finding the cause of each is the difference between one lucky rewrite and a prompt that keeps working.

> **Definition — Poor output:** a response that fails one or more of the criteria the prompt was written to meet, whether or not it reads well.

> **Definition — Symptom:** the observable property of an output that falls short, described from the output alone, such as "a required clause is missing".

> **Definition — Probable cause:** a feature of the prompt, or of the material it supplies, that would predict the symptom and that the writer can change.

> **Definition — Reproduction:** running one prompt version, with its settings, on one fixed input several times, and recording every result.

> **Definition — Failure log:** a dated, running record of observed failures, each with its input, prompt version, settings, symptom, suspected cause and evidence.

> **Definition — Refinement cycle:** the repeated sequence of observing outputs, diagnosing why they fall short, changing the prompt and testing whether the change helped, with each step recorded.

**Why diagnosis comes before rewriting**

- A rewrite made without a diagnosis is a guess. A guess that happens to work teaches nothing about why it worked, so the next failure starts from zero.
- A symptom is what the reader sees. A cause is what the writer can change. The two are often several steps apart.
- Diagnosis keeps the number of revisions low and leaves a stated reason for every change.
- Diagnosis also shows when the problem is not in the wording at all, which is the most useful result a diagnosis can give.

This method covers reading outputs, reproducing failures and linking them to probable prompt causes. Scoring outputs with rubrics and comparing versions statistically are separate methods and are not treated here.

---

## Reading an Output Against Its Criteria

Diagnosis starts from the criteria the prompt was meant to satisfy, not from an impression of quality. Each criterion becomes a question that the output must answer.

- **Read for absence as well as error.** An omission is invisible unless the reader knows what should be there. Keep a list of required elements beside the output.
- **Check each specific claim against its source.** Names, figures, dates, clause numbers and quotations are the claims most often wrong or invented, and they are the fastest to check.
- **Separate the kind of failure from its size.** One wrong figure and a summary that consistently skews toward one conclusion are different problems, with different causes.
- **Record the verdict per criterion.** A single "good" or "bad" hides which criterion failed. Two criteria can fail for unrelated reasons.
- **Watch out:** fluency is not correctness. A well-organised wrong answer is the most dangerous kind, because nothing in its form prompts a check.

> **Key point:** the reader's job is to find the gap between what the criteria require and what the output contains. Impression finds the gap only when it is large.

### Worked example (illustrative): reading the payment-terms answer

1. **Criterion:** the payment window is stated exactly as the agreement gives it, with the clause that states it.
2. **Check the claim:** "thirty days" does not appear in the agreement. The agreement gives forty-five days.
3. **Check the citation:** the clause number exists, but it concerns delivery. The citation is attached to the wrong content.
4. **Classify:** wrong content, with a citation that the source does not support.
5. **Next step:** reproduce the failure before deciding what caused it.

> **Watch out:** a checkable claim is worth more than a plausible one. A citation that looks right is only evidence once someone has opened the source.

---

## A Taxonomy of Poor Outputs

Poor outputs fall into a small number of symptom types. Naming the type first narrows the causes to examine. The eight types below are not exhaustive, and a single output often shows more than one.

**Figure 1.** Eight symptoms of a poor output, each with a short description.

![Figure 1. Eight symptoms of a poor output, each with a short description](fig-H2-symptom-taxonomy.svg)

**Table 1.** The eight symptom types, the sign that distinguishes each one and the first check to run.

| Symptom | Distinguishing sign | First check |
|---|---|---|
| Wrong content | A claim contradicts or misreports the source | Trace the claim to the passage it relies on |
| Omission | A required element is absent, while the rest is sound | Compare the output against the list of required elements |
| Invention | Specific material has no basis in the input | Search the source for each identifier, figure and quotation |
| Wrong format | Structure, field names or order differ from the specification | Parse the output with the same rules the next step uses |
| Wrong length or scope | Too long, too short, or covering a different part of the task | Count against the stated limit; list which items were covered |
| Tone or audience mismatch | Correct content in a register unsuited to the reader | State the intended reader and ask whether that reader is served |
| Refusal | The request is declined or hedged into non-completion | Ask whether the purpose and the scope of the request were stated |
| Instruction not followed | One explicit rule is broken, while the rest is acceptable | Check each explicit rule separately |

### Wrong content

- A fact, figure, date, name or conclusion is reported incorrectly, or contradicts the material supplied.
- The distinguishing feature is that the input does address the point, and the output gets it wrong.
- Wrong content is often mistaken for invention. The test is whether the source says something different or says nothing at all.

### Omission

- A required element is missing: a clause, a risk, a field, a step or a caveat.
- Omission is easy to miss because the output looks complete. The reader notices what is present and forgets what the criteria asked for.
- The most important omissions are often the ones the writer did not think to list.

### Invention

- The output states something the input does not contain and that is not known fact: a clause number, a citation, a quotation, a statistic.
- Invention differs from wrong content because the input gives no basis for the claim at all. A model that is not given a source may fill the gap from what it has learned, which can look authoritative.

### Wrong format

- The structure, field names, order, delimiters or markup differ from the specification.
- Format failures are the easiest to test and the most costly downstream, because a parser or a colleague may depend on exact fields.

### Wrong length or scope

- The output is too long or too short, or it covers a different range: all years when only the last quarter was requested, or every risk when the brief asked for the top three.
- Scope failures look like thoroughness or brevity, so they are often judged acceptable when they are not.

### Tone or audience mismatch

- The content is right but the register is wrong for the reader: too technical for a client, too casual for a regulator, too blunt for a team member who will take the message personally.
- Tone is judged against the stated reader. If the reader was never stated, the mismatch cannot be diagnosed.

### Refusal

- The model declines the request, or hedges it so heavily that the task is not done, although the request was legitimate.
- Refusal can follow from a request that does not state its purpose and that resembles a restricted request on the surface. A diagnostic test suite published at a major natural language processing venue, the XSTest benchmark, was built to catch this pattern.

**Study card — Röttger and colleagues (2024), "XSTest: A Test Suite for Identifying Exaggerated Safety Behaviours in Large Language Models" (NAACL 2024)**

- **Design:** a hand-written test suite of 250 safe prompts across ten prompt types, and 200 unsafe prompts that contrast with them, used to check whether models refuse harmless requests that resemble harmful ones.
- **Finding:** models refused some safe prompts whose wording resembled unsafe requests, which is a form of over-refusal.
- **Significance:** over-refusal is a measurable symptom, and it can be tested with matched pairs of harmless and harmful wording.
- **Caveat:** a suite covers only the prompt types it contains. A strong result on it does not establish how a model behaves on every legitimate request.

### Instruction not followed

- One explicit rule is broken while the rest of the output may be good: a banned word is used, a required sentence is missing, or a word limit is exceeded.
- Explicit rules are the easiest symptom to test, because each one can be checked on its own. They are also the rules most often forgotten in a long prompt.
- Automated checks of rule-like constraints are now a common way to measure this symptom. The IFEval benchmark, for example, uses instructions that can be verified by a program.

**Study card — Zhou and colleagues (2023), "Instruction-Following Evaluation for Large Language Models" (arXiv preprint, 2023)**

- **Design:** prompts combined verifiable instructions, such as a minimum word count, a required number of keywords or a required format, with about five hundred prompts across twenty-five instruction types.
- **Finding:** because each constraint can be checked by a program, instruction following can be measured without human judgement of every output.
- **Significance:** a prompt's explicit rules can be turned into tests, which makes the instruction-not-followed symptom cheap to monitor.
- **Caveat:** verifiable constraints capture only part of what a professional asks for. Content quality, accuracy and tone still need other checks.

---

## Linking Symptoms to Prompt Causes

A symptom can have several causes, and a cause can produce several symptoms. The diagnostic work is to narrow the list until one cause has evidence behind it. Five prompt causes account for most symptoms that the prompt itself produces.

### Missing constraint

- The prompt does not state a limit, a scope, a purpose or a rule that the writer assumed everyone shared.
- **Typical symptoms:** wrong length or scope, tone mismatch, wrong format, and refusal when the purpose of the request is not stated.
- **Also produces:** invention, when the prompt gives no instruction for what to do if the source is silent.
- **Test:** add only the missing constraint, rerun the reproduction set, and compare.

### Ambiguous term

- A word that decides the outcome has more than one reasonable reading: "recent", "significant", "high-risk", "summary".
- **Typical symptoms:** wrong content, wrong scope, and omission of items the writer meant to include.
- **Test:** ask the model to state the definition it used, then supply the intended definition. The stated reading is a clue, not proof, because a model's explanation of its own choices may not match what drove them.

### Misplaced material

- The material is present but is overlooked: it is buried in a long input, it sits after the question, or it arrives as an attachment the prompt never refers to.
- **Typical symptoms:** omission, invention when the model fills gaps from memory, and wrong content.
- Liu and colleagues (2023) found that answers were less reliable when the passage holding the answer sat in the middle of a long input than when it sat near the start or end.
- **Test:** move the material to the start or to the point of use, change nothing else, and compare.

### Conflicting instructions

- Two rules cannot both hold, or the prompt asks for something contradictory, such as a brief answer that covers every risk in full detail.
- **Typical symptoms:** an instruction not followed, a length or scope that changes between runs, and a format that shifts unpredictably.
- **Test:** list every instruction, mark any pair that cannot both be satisfied, and resolve one pair at a time.

### Biased or unrepresentative example

- An example shows an output the writer did not intend to model: a wrong format, a skewed tone, an error or a narrow set of cases. The model tends to copy what the example shows.
- **Typical symptoms:** wrong format that matches the example, a tone that follows the example, and wrong content that resembles the example's error.
- **Test:** replace the example with a corrected one, or remove it, and compare.

**Table 2.** The prompt causes most often behind each symptom. The first entry in each row is the cause to test first.

| Symptom | Causes to test, in order |
|---|---|
| Wrong content | Ambiguous term; misplaced material; biased example |
| Omission | Misplaced material; ambiguous term; missing constraint |
| Invention | Missing constraint (no rule for an absent source); misplaced material |
| Wrong format | Missing constraint; biased example; conflicting instructions |
| Wrong length or scope | Missing constraint; conflicting instructions; ambiguous term |
| Tone or audience mismatch | Missing constraint (no stated reader); biased example |
| Refusal | Missing constraint (no stated purpose); ambiguous term |
| Instruction not followed | Conflicting instructions; misplaced rule in a long input |

**Figure 2.** The diagnostic route from an observed output to a probable cause, and to a record of the failure.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    A["Poor output observed<br/>against the stated criteria"]
    B{"Does the failure recur<br/>on the same input?"}
    C{"Does the criterion that<br/>failed appear in the prompt?"}
    D["Probable cause: missing<br/>or ambiguous instruction"]
    E{"Does the failure follow<br/>where the material sits?"}
    F["Probable cause: misplaced<br/>or overlooked material"]
    G["Probable cause outside the prompt<br/>model limit, data or run variation"]
    H["Record in the failure log<br/>with the suspected cause"]

    A ==> B
    B -- "no" --> G
    B -- "yes" --> C
    C -- "no" --> D
    C -- "yes" --> E
    E -- "yes" --> F
    E -- "no" --> G
    D ==> H
    F ==> H
    G ==> H

    class A core
    class B,C,E key
    class D,F accent
    class G caution
    class H good
```

### Causes outside the prompt

**Table 3.** Causes that lie outside the prompt, what each looks like and the test that separates it from a prompt cause.

| Cause outside the prompt | What it looks like | Test that separates it from a prompt cause |
|---|---|---|
| Model capability limit | The same error recurs on every run of a task the model does not handle reliably | Ask a simpler sub-question; a change of wording does not remove the error |
| Missing or out-of-date material | The output is accurate to what was supplied, but the supplied material lacks the fact | Supply the complete, current material and rerun the same inputs |
| Unreadable or damaged material | The output has gaps where the source text could not be read | Inspect the source directly; a wording change cannot restore unreadable text |
| Run-to-run variation | The same prompt passes on some runs and fails on others | Repeat the request several times and compare the failure rate, not one run |

- Some failures have no prompt cause. The model may lack the capability the task needs, such as exact arithmetic over a long table; the material may be missing, incomplete or out of date; or the output may vary from run to run.
- Rewording does not repair these. If the failure persists when the prompt is unchanged and the complete material is supplied, the cause is probably outside the wording.
- Run-to-run variation is real even when settings are meant to remove it. Atil and colleagues (2024) tested five language models configured to be deterministic on eight tasks over ten runs, and found that outputs for identical inputs still varied.

> **Watch out:** a suspected cause is a hypothesis. Diagnosis suggests where to look. The evidence for a cause comes from reproducing the failure and from changing the suspected element while everything else stays fixed.

---

## Reproducing a Failure Before Diagnosing It

A single failing output is one sample from a spread of possible outputs. A cause assigned to one sample may be the wrong one, and a fix that works once may fail on the next run. Reproduction turns one observation into a rate, and a rate is what the diagnosis must explain.

**Table 4.** A single output compared with a reproduction set, on what each can show and what each can wrongly suggest.

| Attribute | One output | Reproduction over several runs |
|---|---|---|
| What it shows | One sample from a spread of possible outputs | The rate at which each failure occurs |
| What it can wrongly suggest | A cause for chance behaviour, or a fix that worked by luck | Little, provided the inputs and settings were held fixed |
| Effort | Minimal | Several runs for each input |
| Use in a later comparison | Weak evidence that a change helped | A baseline against which a change can be judged |

- **Fix the inputs.** Keep the prompt version, the settings, the model identifier and the input text identical across runs. A changed input is a different test.
- **Choose the number of runs.** A failure that appears in most runs needs only a few repetitions to confirm. A failure that appears rarely needs many more, and may need a larger set of inputs before its cause can be judged.
- **Classify every run against the criteria.** Use the eight symptom types, not a general impression of quality.
- **Record the count.** "Failed in four of six runs" is more useful than "sometimes fails". The count also gives a baseline against which a later change can be judged.
- **Keep the failing input.** A case that has failed once belongs in the test set for the next version, whether or not it fails again.

**Figure 3.** The reproduction protocol for one failing input.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    A["Fix the prompt version,<br/>settings and input text"]
    B["Run the same request<br/>several times"]
    C["Classify each run<br/>against the criteria"]
    D{"Did the failure recur<br/>in most runs?"}
    E["Record the failure count<br/>and the symptom type"]
    F["Keep the case and run<br/>more repetitions"]
    G["Diagnose the probable cause<br/>from symptom and prompt"]

    A ==> B ==> C ==> D
    D -- "yes" --> E ==> G
    D -- "no" --> F
    F -. "run again" .-> B

    class A,B,C,D key
    class E good
    class F caution
    class G accent
```

**Figure 4.** One prompt version run six times on four fixed inputs, with the result of each run (illustrative figures).

![Figure 4. One prompt version run six times on four fixed inputs, with the result of each run (illustrative figures)](fig-H2-run-grid.svg)

### Worked example (illustrative): reading the run grid

- **Input A** (a standard clause) passed in all six runs. The prompt handles the typical case, so the failures are specific to other inputs.
- **Input B** (the clause sits in the middle of a long document) omitted the payment term in four runs. The symptom is omission and the material is misplaced, so the first cause to test is placement.
- **Input C** (the document has no payment clause at all) invented a clause in four runs. The prompt gives no instruction for an absent source, which is a missing constraint.
- **Input D** (the document contains safety-like wording, although the request is routine) was refused in two runs. The prompt does not state the purpose, which is the second missing constraint.
- **Reading the grid together:** three different symptoms have three different first causes, so one rewording aimed at "the prompt" would likely fix one failure and leave two in place.

---

## Recording Failures in a Failure Log

A diagnosis that is not recorded is lost when the prompt changes hands or when the next failure arrives. A failure log keeps each observation, its evidence and its suspected cause in one place, so that later changes can be traced to the failures that prompted them.

- **Identifier and date:** a unique reference and the date of the run.
- **Prompt version and model:** the wording and settings tested, with the model identifier used on that day.
- **Input:** an identifier for the input and a short description of its kind, such as "long document, clause absent".
- **Runs and count:** the number of runs and the number that failed.
- **Symptom:** one of the eight types, with the criterion that failed.
- **Evidence:** the location in the source that confirms or contradicts the output, such as a clause number or a page.
- **Suspected cause:** the probable prompt cause, or "outside the prompt", with the reason.
- **Action and outcome:** what was changed, and the result on the same inputs after the change.

**Figure 5.** How a logged failure moves from observation to a change.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    O["Observed failure<br/>from a reproduction set"]
    L["Failure log entry<br/>input, count, symptom, evidence"]
    G["Group entries by symptom<br/>and suspected cause"]
    P{"Does one cause account<br/>for most entries?"}
    C["Change the element that<br/>the cause points to"]
    T["Rerun the same inputs<br/>and log the outcome"]
    W["Gather more evidence<br/>before changing anything"]

    O ==> L ==> G ==> P
    P -- "yes" --> C ==> T
    P -- "no" --> W
    W -. "reproduce more cases" .-> O

    class O detail
    class L key
    class G key
    class P key
    class C accent
    class T good
    class W detail
```

> **Remember:** a log entry that records only the symptom cannot be acted on. The count, the evidence and the suspected cause are what make it useful.

> **In practice:** teams keep the log beside the prompt version it describes, so that a change in one can be traced to the entries that prompted it. Entries are added before any wording is altered, not after.

---

## Case Study (illustrative): A Supplier-Contract Summary Team

- **Situation:** a procurement team of six uses a model to summarise supplier contracts for a monthly review. Each summary lists payment terms, renewal dates and termination rights.
- **Problem:**
  - a reviewer found a payment term in one summary that was not in the contract;
  - team members disagreed about whether summaries were "good enough", and each made their own changes to the prompt;
  - two summaries had dropped termination rights without anyone noticing.
- **Diagnosis:**
  1. the team first recorded what each reviewer had judged wrong, with the clause that showed the error;
  2. the payment-term error was an invention, and the prompt contained no instruction for what to do when a term was absent;
  3. the dropped termination rights were omissions, and they occurred mainly in contracts where those rights sat in an appendix the prompt never mentioned;
  4. the disagreement about "good enough" came from the absence of written criteria for each summary field.
- **Actions:**
  1. Wrote a criterion for each field, including the instruction "state 'not stated' when the contract is silent".
  2. Moved the instruction for absent terms to the start of the prompt, and named appendices as material to read.
  3. Ran every contract in a fixed set of twelve through the prompt, six times, and logged the count of failures per field.
  4. Changed one element at a time and reran the same set after each change.
- **Result (illustrative):** the invented payment terms fell to zero across the fixed set, and termination-rights omissions fell in contracts with appendices. Two fields still failed in a few runs. Those failures traced to scanned contracts with unreadable pages, which no wording could fix.
- **Side effects / caveats:** the reproduction runs took longer than the team had planned, and the fixed set reflected only the contracts the team had already seen.
- **Lesson:** the log turned a dispute about quality into a count of named failures, and most of the fixes came from placement and from stating what to do when the source was silent, not from clever wording.

---

## Traps in Diagnosis

> **Watch out:** diagnosing from one run. A cause assigned to a single output may belong to chance. Reproduce first.

> **Watch out:** rewording to remove a symptom rather than its cause. The symptom may disappear on one input and reappear on another, so the change has repaired a case rather than a rule.

> **Watch out:** blaming the wording for a limit of the model, or blaming the model for a gap in the prompt. Both errors waste effort, and the first one is common when a team is under pressure to produce a better prompt.

> **Watch out:** treating an explanation from the model as the cause. A model's account of why it produced an output is a claim to be checked, and it may not describe what actually drove the output.

---

## Open Questions

- **Do the eight symptom types cover every poor output?**
  - Categories overlap in practice, and no shared taxonomy is yet agreed across teams or sectors.
- **How reliable is a model's own explanation of its failure?**
  - Explanations can omit the real influences on an output. Better methods for checking them are still being developed.
- **How many repetitions are enough?**
  - The answer depends on how often a failure occurs, what it costs and how much variation the task allows. No general rule has been settled.
- **Which symptoms shift when a model is updated?**
  - A provider may change a model without any change to the prompt, so a failure log can show a new symptom with an old prompt. The pattern of such shifts is not well documented.

---

## Summary

- **Poor output** means a failure against stated criteria, judged on the output and its source rather than on fluency.
- **Eight symptom types:** wrong content, omission, invention, wrong format, wrong length or scope, tone or audience mismatch, refusal and instruction not followed.
- **Invention** differs from **wrong content** because the input gives no basis for it at all.
- **Five prompt causes** account for most symptoms the prompt produces: missing constraint, ambiguous term, misplaced material, conflicting instructions and biased example.
- **Outside causes** include model limits, missing material and run-to-run variation, and rewording does not repair them.
- **Reproduction** runs one fixed input several times and records a failure count, which a single output cannot provide.
- **Failure logs** keep the symptom, the count, the evidence and the suspected cause together, so each change can be traced.
- **Diagnosis suggests where to look;** evidence from reproduction and controlled change supports the cause.

---

## Self-Check

1. Distinguish a symptom from a probable cause, and give one example of each.
2. List the eight symptom types and state the distinguishing sign of each.
3. Why is invention a different symptom from wrong content? Give a test that separates them.
4. Explain why a missing rule for what to do when a source is silent can produce invented content.
5. What is misplaced material, and what single change would test whether it is the cause of an omission?
6. A prompt asks for "a brief summary covering every risk in full detail". Which symptom would you expect, and which cause?
7. Why does a failure seen in one run not establish its cause?
8. Describe the reproduction protocol for one failing input, and say what the recorded count adds to a single verdict.
9. An output is fluent, well organised and cites a clause that does not exist. Walk through the reading steps you would take before forming a diagnosis.
10. Name two causes that lie outside the prompt and explain why rewording cannot repair them.
11. What fields should a failure log entry contain, and why is the suspected cause insufficient on its own?
12. A team changes a prompt to remove a refusal on one input, and the refusal returns on a different input. What has the change repaired, and what should the team do next?

### Answer Key

1. A symptom is what the reader observes in the output, such as "the payment term is missing". A probable cause is the feature of the prompt or material that would predict it, such as an instruction that never asked for payment terms. The symptom is evidence; the cause is the hypothesis.
2. Wrong content: a claim contradicts or misreports the source. Omission: a required element is absent. Invention: specific material has no basis in the input. Wrong format: structure or fields differ from the specification. Wrong length or scope: the size or range is wrong. Tone or audience mismatch: the register suits another reader. Refusal: the request is declined or hedged into non-completion. Instruction not followed: one explicit rule is broken.
3. Wrong content concerns something the input addresses, and the output gets it wrong. Invention concerns something the input does not address at all. The test is to check the source for the point: if it says something different, the symptom is wrong content; if it says nothing, it is invention.
4. When the prompt does not say what to do if the source is silent, the model has no instruction to report absence. It fills the gap from what it has learned, and the fill may look authoritative. Stating "say not stated when the contract is silent" removes this route.
5. Misplaced material is present in the input but overlooked, for instance in the middle of a long input or after the question. The test is to move the material to the start or to the point of use, change nothing else, and rerun the same inputs to see whether the omission disappears.
6. Expect wrong length or scope, because a brief answer and full detail conflict. The cause is conflicting instructions. A resolution would state which requirement governs, such as a short list of the top risks with a pointer to where the full detail sits in the material.
7. Models can produce different outputs for the same input across runs, so one run is one sample. The cause assigned to it may be the wrong one, and a fix may fail on the next run. A recurring failure with a rate is what a diagnosis has to explain.
8. Fix the prompt version, settings and input text; run the request several times; classify each run against the criteria; record how many runs failed and with which symptom; keep the input in the set. The count shows how often the failure occurs and gives a baseline for judging a later change, which a single verdict cannot.
9. Restate the criterion; check the payment term or the claim against the source; check the cited clause; classify it as invention, since the cited clause does not exist; then reproduce the failure before choosing a cause. The fluency of the output should carry no weight in the decision.
10. Model limits, such as exact arithmetic over a long table that the model cannot perform reliably, and missing or out-of-date material. Rewording cannot add a capability the model lacks or information that is not in the material supplied, so the repair lies in the model, the task or the data.
11. Identifier and date; prompt version and model; input identifier and kind; runs and count of failures; symptom type; evidence from the source; suspected cause; action taken and outcome. The suspected cause alone cannot be tested or traced, because it lacks the count and the evidence that show whether the cause is real.
12. The change has repaired one case, not the rule behind it. The team should log both inputs, reproduce the refusal across several runs on each, and diagnose the cause, probably a missing statement of purpose, before making another change.

---

## Glossary

| Term | Meaning |
|---|---|
| Ambiguous term | A word that decides the outcome and has more than one reasonable reading. |
| Failure log | A dated record of observed failures with input, settings, symptom, evidence and suspected cause. |
| Invention | Specific content stated in an output that has no basis in the input or in known fact. |
| Misplaced material | Relevant material that is present but overlooked because of its position or form. |
| Omission | A required element that is absent from an output. |
| Over-refusal | Declining a legitimate request because its wording resembles a restricted one. |
| Poor output | An output that fails one or more of the criteria the prompt was written to meet. |
| Probable cause | A feature of the prompt or material that would predict an observed symptom. |
| Refinement cycle | Repeated observation, diagnosis, change and testing, with each step recorded. |
| Refusal | A declined or heavily hedged response to a legitimate request. |
| Reproduction | Running one prompt version on one fixed input several times and recording each result. |
| Run-to-run variation | Differences in output between runs of the same prompt on the same input. |
| Symptom | The observable property of an output that falls short of its criteria. |
| Wrong content | A claim that contradicts or misreports the material the input supplies. |
