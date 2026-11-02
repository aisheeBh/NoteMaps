# I.1. Why Domain Context Improves Prompts

An asset planner at a water utility asks an AI model to summarise a pipe inspection log. The reply says that a main has "failed" and needs "immediate exposure."

To the model, the words are generic. To a utility engineer, "failed" is a defined grade with a particular repair obligation, and "exposure" means digging up the pipe. The summary is fluent and wrong in the one way that matters: it uses the right words for the wrong meaning, because nothing in the prompt said which field it was working in.

> **Definition — Domain context:** the knowledge about a specialised field that is stated in a prompt, or otherwise shared with the model, so that the model reads the task in that field's terms, standards and purposes.

**Why it matters**

- A language model has no way to ask which field a request belongs to. It answers from the words it is given, and most professional words have more than one meaning.
- Domain context narrows the readings the model can take, so the output is aimed at the right kind of answer rather than the most common one.
- Domain context also states what a professional would take for granted: the rule that applies, the reader who will act on the result, and what a mistake would cost.
- The same request can be a good request in one field and a poor one in another. Without a stated domain, the model cannot tell which case it is in.

---

## What Domain Context Is

### Five things a professional knows without saying

A competent professional carries a body of knowledge that rarely appears in a request. When that knowledge is missing from a prompt, the model fills the gap with the most common reading of the task. Domain context supplies it. Five kinds recur across fields.

- **Terminology** — the defined meanings of words.
  - *e.g.* in an insurance file, "claim" means a request for payment under a policy, not an assertion.
- **Governing standards** — the rules, codes or methods the work must follow.
  - *e.g.* a particular inspection standard, a named accounting framework or a clinical guideline.
- **Implicit constraints** — limits that are so familiar to the team that nobody writes them down.
  - *e.g.* a recommendation must not require equipment the crew does not own; a summary must not name a patient.
- **Audience and purpose** — who will read the output, what they already know and what they will do with it.
  - *e.g.* a board member needs a decision and its risk; an engineer needs the failure mode and the measurement.
- **Stakes and checkability** — how costly an error is, and how easily a reader could catch one.
  - *e.g.* a misspelt internal memo is cheap; a misstated dosage is not.

A seventh element, what counts as a correct answer, is treated under checking below. The five above are the ones a prompt most often leaves out.

> **Key point:** domain context is not extra information for its own sake. It fixes the reading of the task, the standard the answer must meet and the consequences of getting it wrong.

**Figure 1.** How a domain brief changes the reading of a request before the model produces its answer.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    R["Bare request<br/>summarise this log"]
    B["Domain brief<br/>terms, standards, audience, stakes"]
    M["Model reads both<br/>as one sequence of text"]
    P1["Plausible generic reading<br/>the most common sense of each word"]
    P2["Field-specific reading<br/>the defined meaning in this field"]
    O1["Fluent answer<br/>wrong for this reader"]
    O2["Answer aimed at the<br/>professional standard"]

    R ==> M
    B ==> M
    M -- "without a brief" --> P1 --> O1
    M ==> P2 ==> O2

    class R,B detail
    class M core
    class P1 caution
    class P2 key
    class O1 caution
    class O2 good
```

---

## How a Model Reads a Domain Term

### One word, several fields

Most technical words are ordinary words with a narrower meaning. The narrow meaning is what the field relies on, and it is the one a model is least likely to choose unless the prompt asks for it. The model reads the words it is given, and a word that is common in everyday speech has a high prior probability of its everyday meaning.

**Figure 2.** The same term carries different meanings in different professional fields.

![Figure 2. The same term carries different meanings in different professional fields](fig-I1-same-words-different-fields.svg)

- **"Claim"** — in insurance, a request for payment; in patent work, the numbered part that defines what is protected; in everyday speech, an assertion that may need support.
- **"Exposure"** — in finance, the amount of value at risk; in occupational health, contact with a hazard; in security, a weakness that an attacker could reach.
- **"Significant"** — in ordinary speech, important; in statistics, a result that clears a threshold chosen in advance. A report that says a difference is "significant" can mean something quite different to each reader.

> **Watch out:** a term that sounds technical is not automatically a term of art. The risk is highest for ordinary words that a field has quietly redefined, because nobody thinks to explain them.

### Standards change the answer, not only the vocabulary

A field's rules decide what a good answer looks like. Two summaries of the same document can both be readable and yet differ in what they must include. A regulatory summary must list obligations and their deadlines; a commercial summary must list cost and risk. A model that is not told which standard applies will usually produce a balanced general summary, which satisfies neither.

- **Named standards** narrow the answer to the required content and order.
  - *e.g.* "Structure the summary under the headings of the agreed reporting template, and mark any section the source does not address."
- **Unnamed standards** leave the model to guess the most typical version of the field, which may be out of date or from another jurisdiction.
  - *e.g.* a summary that quotes a rule from one country for a client in another.

### Implicit constraints appear as surprises

Constraints that the team takes for granted are the most common source of unusable output, because the model cannot see them. A recommendation that is correct in general can still be useless in a particular plant, practice or market.

- **Resource constraints** — the equipment, staff, budget or permissions that exist.
- **Process constraints** — the approvals, sign-offs and sequencing that must be respected.
- **Boundary constraints** — information that must not be used, repeated or inferred.

**Study card — Nori and colleagues (2023), *Can Generalist Foundation Models Outcompete Special-Purpose Tuning? Case Study in Medicine* (arXiv 2311.16452)**

- **Design:** a general-purpose model was used on medical question sets with a prompting method that combined general techniques and did not add domain-specific expert content. Its results were compared with models that had been specially tuned for medicine.
- **Finding:** the general method performed strongly on the medical benchmark suite, and the authors reported results that compared favourably with a specially tuned medical model.
- **Significance:** domain knowledge does not have to come only from special training. How a task is specified and how the model is asked to reason can carry much of the difference.
- **Caveat:** this is a preprint, and the authors' comparison depends on the benchmarks and evaluation they chose. Strong benchmark performance is not the same as safe use in a clinic.

---

## What Changes When Context Is Supplied

### Three shifts in the output

Adding a domain brief tends to change the output in three ways. These are patterns a professional can look for, not guaranteed effects.

- **Vocabulary moves into the field.** Defined terms are used as defined, and the model stops offering its common-sense synonyms.
- **Content moves toward the standard.** The answer includes the items the field requires and leaves out the items it does not.
- **Uncertainty becomes visible.** When the brief states what counts as a gap, the model is more likely to say that the source does not answer a point, instead of supplying a plausible answer.

None of these shifts is a promise. A brief that is detailed but wrong, or out of date, can move an answer in the wrong direction with full confidence.

### Worked example (illustrative): an inspection-log summary

**Situation:** a planner needs a one-page summary of a pipe inspection log for a capital-works meeting.

**Bare request:** "Summarise this inspection log."

- The output lists every entry in order.
- It says a main has "failed" because a fault is recorded, without saying what grade the utility's standard assigns to it.
- It recommends "immediate exposure" for a pipe whose fault the standard grades as monitoring-only.

**Domain brief added:**

1. **Terms** — "Grade 3" means a defect needing repair within the agreed period; "failed" is not used unless the grade is 4 or 5.
2. **Standard** — the summary follows the utility's inspection standard, and any entry it cannot grade is marked "ungraded".
3. **Constraints** — no recommendation may assume a road closure, because closures need a permit the planning team does not hold.
4. **Audience** — a capital-works committee that decides which mains to replace this year.
5. **Stakes** — a missed grade-4 defect can cause a burst, so every ambiguous entry is flagged rather than dropped.
6. **Correct answer** — each asset appears once, with its grade and the line of the log it came from.

**Result:** the summary uses the defined grades, lists the ungraded entries separately and recommends no road closures.

> **Watch out:** the brief improved the summary only because the planner knew the grades. If the planner had written the wrong grade definitions, the model would have applied them faithfully and the result would have been wrong.

---

## The Evidence

### Domain benchmarks and their limits

Domain-specific question sets are the usual way to measure whether a model knows a field. They are useful, but they measure a narrow thing: performance on a fixed set of questions with known answers.

**Study card — Singhal and colleagues (2023), "Large language models encode clinical knowledge" (*Nature*, 620, pp. 172–180)**

- **Design:** the authors assembled a medical question-answering benchmark, MultiMedQA, from six existing medical datasets and a new set of questions drawn from online health searches. They tested large language models on it and then had human raters assess the answers on several axes, including factuality, precision, possible harm and bias.
- **Finding:** an instruction-tuned model reached 67.6 per cent accuracy on a US medical-licensing-style question set, surpassing the previous state of the art on that set. The human evaluation then revealed gaps that accuracy alone had hidden.
- **Significance:** a high benchmark score does not establish that answers are safe or useful for the reader who relies on them. Expert rating is a separate step.
- **Caveat:** the authors' own tuned model was still judged inferior to clinicians on the human evaluation.

### Domain knowledge written by professionals

How a benchmark is built affects what it measures. When professionals write the tasks, the tasks are more likely to reflect the decisions the field actually makes.

**Study card — Guha and colleagues (2023), "LegalBench: A Collaboratively Built Benchmark for Measuring Legal Reasoning in Large Language Models" (NeurIPS 2023)**

- **Design:** a benchmark of 162 legal reasoning tasks, drawn from 36 data sources, covering six types of legal reasoning. Many tasks were written by legal professionals, and the benchmark was built collaboratively with them.
- **Finding:** the benchmark gave a structured picture of where models succeeded and failed across types of legal reasoning, rather than a single legal score.
- **Significance:** the domain context lives in the task design as well as in the prompt. A model prompted with generic instructions will be judged on whatever the test writers thought mattered.
- **Caveat:** a benchmark of tasks is still a sample of the field's work, and it does not cover every jurisdiction, client or practice.

### What the evidence does not show

- **More context is not always better.** Long, unfocused briefs can bury the decisive rule, and the placement of material in a long input is a separate design question.
- **Domain benchmarks are narrow.** A high score on an exam-style set does not show that the model handles the messy, incomplete material that professionals meet.
- **Most published work uses fixed test sets.** Results on live tasks, with real users and changing sources, are much less well documented.
- **Confidence is not evidence.** A model can use the vocabulary of a field fluently while misapplying it.

> **Key point:** domain context is a strong lever, not a guarantee. Its effect is measured on the task at hand, by experts, using inputs the prompt will actually meet.

---

## Stating Domain Context Well

### A short, stable domain brief

A domain brief is a short block of text that travels with every request in a field. It is written once, reviewed by someone who knows the field, and revised when the standard changes. It contains the six components in Figure 3, and nothing else.

**Figure 3.** The six components of a domain brief, with an example of each.

![Figure 3. The six components of a domain brief, with an example of each](fig-I1-brief-components.svg)

- **Terminology** — list the few terms whose field meaning differs from common use, with their definitions.
- **Standards** — name the rule, code, template or method, and its edition or date.
- **Constraints** — state the limits the team takes for granted, including what must not be used.
- **Audience** — name the reader and what that reader needs to decide or do.
- **Stakes** — say what an error costs and what the model should do under doubt, such as flagging rather than omitting.
- **Correct answer** — describe what a good output contains, in terms that can be checked.

### What to leave out

- **Background essays.** A paragraph on the history of the field adds length, not constraint.
- **Unverified rules.** A brief that quotes a standard from memory will carry that memory's errors into every answer.
- **Sensitive data.** A brief is sent with each request. It should describe the field, not carry client or patient details, and it should follow the same data rules as any other input.
- **Contradictory guidance.** When two standards conflict, the brief should say which takes precedence, or say that the conflict must be flagged.

> **In practice:** write the brief with a practitioner, then have a second practitioner try to break it with awkward requests. Where they find a term the brief did not define, the brief is incomplete.

---

## Checking Domain Output

### Experts as designers of the test

A domain prompt is only as good as the cases used to test it. Those cases should be chosen by people who know where the field's difficulties lie. The test set should include typical requests, borderline cases, and inputs that look similar to the typical ones but call for a different standard.

**Figure 4.** Placing a task by how specific its domain is and how costly an error would be. Schematic placement.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
quadrantChart
    title Domain specificity against cost of error (schematic)
    x-axis General wording --> Field-specific wording
    y-axis Low cost of error --> High cost of error
    quadrant-1 Specific and costly
    quadrant-2 General and costly
    quadrant-3 General and cheap
    quadrant-4 Specific and cheap
    Internal meeting notes: [0.15, 0.15]
    Product description copy: [0.30, 0.20]
    Board paper on a risk: [0.55, 0.80]
    Defect grading from a log: [0.85, 0.90]
    Clause summary for a contract: [0.80, 0.70]
```

- **Lower-right tasks** can tolerate a looser brief and lighter review.
- **Upper-right tasks** need a full brief, expert-written test cases and documented review.
- **Upper-left tasks** are costly even without field jargon, so the brief should still state the stakes and the audience.

### Error patterns that matter

Domain errors follow recognisable patterns. Testing should look for them specifically, because a general accuracy figure can hide them.

- **Right word, wrong meaning** — a defined term used in its everyday sense.
- **Right rule, wrong jurisdiction or edition** — an outdated or foreign standard applied with confidence.
- **Omission of a required item** — a complete-looking answer that lacks one mandatory element.
- **Silent assumption** — a constraint the brief did not state, filled in by the model.

**Figure 5.** Evidence for a domain prompt, in four kinds of increasing closeness to real use. Schematic.

![Figure 5. Evidence for a domain prompt, in four kinds of increasing closeness to real use](fig-I1-evidence-stages.svg)

### Recording the brief and its review

- The domain brief is a controlled document. It has a version, an owner, the date of the last review and the standard it cites.
- Every change to the brief is tested again on the same set of cases before it is released.
- A risk-management framework can help organisations plan this. NIST's *Generative AI Profile* (NIST AI 600-1, July 2024) is voluntary guidance that companions the AI Risk Management Framework, and it is one reference point for deciding which generative-AI risks a team should manage and how.

**Figure 6.** The loop for writing, testing and revising a domain brief. Schematic process.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    W["Write the brief<br/>with a practitioner"]
    T["Run a fixed set of cases<br/>typical, borderline, misleading"]
    E{"Do experts accept<br/>the answers?"}
    F["Record each failure<br/>by its error pattern"]
    R["Revise one part of the brief"]
    G["Release with version,<br/>standard and review date"]
    C["Watch for a change<br/>in the standard or the model"]

    W ==> T ==> E
    E -- "no" --> F ==> R
    R -. "rerun the same cases" .-> T
    E -- "yes" --> G ==> C
    C -. "standard or model changed" .-> W

    class W,T key
    class E key
    class F caution
    class R accent
    class G good
    class C core
```

---

## Limits and Trade-offs

- **Cost of a brief.** A brief takes practitioner time to write and review. It pays off most in tasks that recur and in costly fields.
- **Maintenance.** A brief goes stale when standards change. Stale briefs are more dangerous than none, because they look authoritative.
- **Over-constraint.** A brief that forbids too much can make the model refuse reasonable requests or produce a list of caveats that hides the answer.
- **Judgement is not transferred.** A brief can state the criteria, but a professional still decides whether an unusual case fits them.

> **Watch out:** a confident answer in a field's vocabulary is not evidence that the model knows the field. Check the terms the answer uses, not only its style.

> **Watch out:** a domain brief can encode the biases of the people who wrote it. A standard that was applied unevenly in the past will be applied unevenly again if the brief repeats it unchanged.

---

## Case Study (illustrative): a Utility's Inspection Summaries

- **Situation:** a regional water utility with about thirty asset planners began using an AI model to summarise pipe inspection logs for a quarterly capital-works committee.
- **Problem:**
  - Each planner wrote a different request, so summaries varied in grade terms and in layout.
  - Some summaries described defects as "failed", a word the utility's standard reserves for a specific grade, and so overstated some risks.
  - A summary recommended a road closure that the planning team could not obtain.
- **Diagnosis:**
  - The planners shared the standard in their heads, but not in any prompt.
  - No set of test logs contained borderline grades, so the problem never appeared in testing.
  - The team had never written down its constraints about closures and permits.
- **Actions:**
  1. A senior engineer and a planner wrote a one-page domain brief covering the grade definitions, the standard's edition, the permit constraints, the committee's needs and the cost of a missed grade-4 defect.
  2. The team built a fixed set of forty past logs, including borderline and ungraded entries, and had two engineers mark the expected grade for each.
  3. Each prompt version was scored against the marked set, and every failure was classified by its error pattern.
  4. The brief was reviewed each quarter, and when the standard was revised, the test set was rerun before the brief was released.
- **Result (illustrative):** summaries used the agreed grade terms consistently, ungraded entries were listed rather than silently dropped, and the road-closure recommendations stopped appearing. The engineers spent more time on setup than the planners had expected.
- **Side effects / caveats:** the test set reflected past logs, so a new defect type needed new test cases. Some planners felt the brief limited their freedom to phrase summaries, and the committee had to accept a more uniform layout.
- **Lesson:** the improvement came from writing down what the field already knew and testing it against cases chosen by experts. Better wording of the request alone would not have caught the grade errors.

---

## Open Questions

- **How much domain context is enough?**
  - Briefs that are too short leave silent assumptions; briefs that are too long dilute the decisive rule. No general rule for the right length is established.
- **Does domain knowledge transfer across jurisdictions and editions?**
  - Standards differ between regions and change over time, and it is not yet clear how reliably a model applies the right version when the brief is incomplete.
- **Can benchmark results predict performance on live professional work?**
  - Published evaluations mostly use fixed question sets. The gap between such sets and real, messy inputs is not well measured in most fields.
- **Who is accountable for a brief?**
  - When a brief encodes a standard that is later found to be wrong, responsibility is shared between the author, the reviewer and the organisation. Practice is still settling.

---

## Summary

- **Domain context** is the field knowledge stated in a prompt, so that a model reads a task in the field's terms, standards and purposes.
- Five kinds recur: **terminology**, **governing standards**, **implicit constraints**, **audience and purpose**, and **stakes and checkability**. A sixth, **what counts as a correct answer**, is needed for testing.
- Most professional words have several meanings. The **field-specific meaning** is the one a model is least likely to choose unless the prompt asks for it.
- Supplied domain context tends to move vocabulary, content and visible uncertainty toward the professional standard. None of these shifts is guaranteed.
- Domain benchmarks measure a narrow thing. Strong scores do not establish safe or useful performance; **expert review** is a separate step.
- Benchmarks written by professionals reflect the field's real decisions more closely; LegalBench is one example.
- A **domain brief** is short, stable, reviewed by a practitioner and versioned. It states the terms, the standard, the constraints, the audience, the stakes and the correct answer.
- Test domain output with **expert-chosen cases**, and look for specific error patterns: right word with wrong meaning, outdated or foreign rule, omitted element and silent assumption.
- Recheck the brief when the standard or the model changes, because a stale brief looks authoritative and is more dangerous than none.

---

## Self-Check

1. Define domain context and explain why a bare request in a specialised field is often read in the wrong sense.
2. List the five kinds of domain context that a professional usually leaves unstated.
3. Give two examples of one term that means different things in two fields.
4. Why does naming a governing standard change the content of an answer, not only its vocabulary?
5. An answer is fluent and uses correct field vocabulary. Why is that not sufficient evidence that the answer is right?
6. Describe the Singhal and colleagues study and explain why its human evaluation mattered alongside the benchmark score.
7. What did Nori and colleagues suggest about the source of domain performance, and what caveat applies to it?
8. What does the LegalBench study add to the argument that professionals should shape domain tests?
9. Name three things a domain brief should not contain, and explain why each is a risk.
10. A brief lists every rule in a 200-page standard. What problems might this cause, and how would you shorten it?
11. Explain why "correct answer" needs to be defined before a domain prompt is tested.
12. A planner's summary recommends an action that the team is not permitted to take. Which component of the brief was missing, and how would you test for the gap?
13. Plot a clause-summary task and a meeting-notes task on the domain-specificity and cost-of-error axes. What review regime follows from each placement?
14. A standard changes after a brief is released. Describe the steps that should follow, and say what must be retested.

### Answer Key

1. A term used in a field often has a narrower defined meaning than in everyday speech. The model has no means of knowing the field unless the request says so, so it tends to choose the most common reading, which can be fluent and wrong for that field.
2. Terminology, governing standards, implicit constraints, audience and purpose, and stakes and checkability. They are usually omitted because the professional takes them for granted.
3. For example, "claim" means a request for payment in insurance and a defined part of a patent in patent work. "Exposure" means value at risk in finance and a reachable weakness in security.
4. A standard specifies required content, order and sometimes the sources that may be used. A summary written under a named template includes different items from a general summary of the same document, so the content changes as well as the wording.
5. Fluency and correct vocabulary show that the text reads like field writing. They do not show that the content meets the standard, that the facts are right or that the reader can rely on it. Expert checking against the criteria is needed.
6. The study built a medical benchmark from existing and new question sets, and a tuned model reached 67.6 per cent accuracy on a US licensing-style set. Human evaluation then revealed gaps in factuality, reasoning and harm that the accuracy figure did not show, so a benchmark score alone cannot establish safe use.
7. The authors argued that a general model with a carefully built prompting method, without domain-specific expert content, could match or exceed a specially tuned medical model on the benchmarks. The caveat is that it is a preprint and that the result depends on the chosen benchmarks and evaluation.
8. It shows that benchmark tasks written by professionals reflect how the field actually reasons, and that results can then be reported across types of reasoning. It also shows that a benchmark is a sample and does not cover every jurisdiction or practice.
9. Background essays (they add length, not constraint), unverified rules (errors are carried into every answer), sensitive client or patient data (it is sent with each request), and contradictory guidance (the model must resolve it unpredictably).
10. It may overwhelm the decisive rules, make the request slow and costly, and bury conflicts. Shorten it to the terms, the governing sections, the constraints and the stakes that recur in the work, and link the rest to a reviewed reference the team consults when needed.
11. Without a definition of success, the test set cannot judge outputs consistently, and different reviewers will apply different standards. The definition makes each output checkable against the same criteria.
12. The constraint about permitted actions was missing from the brief. Test for such gaps by writing requests whose correct answer depends on a limit, and checking whether the output respects it.
13. A clause summary is specific and costly, so it needs a full brief, expert-written cases and documented review. Meeting notes are general and cheap, so a short brief and light spot-checking are sufficient.
14. Identify the affected parts of the brief, revise them, update the cited edition and date, rerun the fixed test set, have experts review the changed cases, then release a new version with the reason for the change.

---

## Glossary

| Term | Meaning |
|---|---|
| Benchmark | A fixed set of tasks or questions used to measure performance. |
| Domain brief | A short, versioned statement of field knowledge that accompanies requests in a field. |
| Domain context | Field knowledge stated in a prompt so that a model reads the task in the field's terms. |
| Field-specific meaning | The defined sense a word has within a professional field. |
| Governing standard | A rule, code, template or method that a piece of professional work must follow. |
| Implicit constraint | A limit a team takes for granted and rarely writes down. |
| Human evaluation | Expert or trained rating of model outputs against written criteria. |
| LegalBench | A legal reasoning benchmark of 162 tasks, many written with legal professionals. |
| MultiMedQA | A medical question-answering benchmark combining six existing datasets and a new set of online health questions. |
| Quadrant chart | A two-axis placement of items, used here to compare domain specificity and cost of error. |
| Stakes | The cost of an error in a task and how easily an error could be caught. |
| Term of art | A word with a specific, defined meaning in a profession. |
