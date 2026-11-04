# K.1. Chain-of-Thought Prompting Explained

A finance analyst asks a model to price a consulting engagement: six consultants, 7.5 hours a day, 14 working days, £85 an hour, less a 12% discount. The model replies with one figure and no working, so she cannot see whether a wrong input, a missed multiplication or a misplaced discount produced it. When she asks for each step, the reply shows 630 hours, then £53,550, then the discount, and every line can be checked on its own.

> **Definition — Chain-of-thought prompting:** a prompting method in which the model is shown examples of, or asked to write, a sequence of intermediate reasoning steps before it states its final answer.

**Why it matters**

- A bare answer hides the route to the answer, so an error in the route is invisible to the reader.
- Many professional questions are multi-step: budgets, eligibility rules, schedules, costings, root-cause analyses. Errors in such questions compound from one step to the next.
- The technique is cheap to apply. It needs only a change in wording, or a few worked examples, and on some benchmarks it changed results substantially.
- Writing the steps down is also the simplest way to make AI-assisted work auditable, because a colleague can check the route as well as the destination.

---

## Deciding When to Ask for Steps

Chain-of-thought prompting is not a universal improvement. Its value depends on whether the task has a chain of dependent parts and whether the steps can be inspected afterwards.

**Figure 1.** Deciding whether to ask for intermediate steps, and how to check them.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    Q0["Task to be answered"]
    Q1{"Does the answer depend on<br/>several dependent steps?"}
    Q2{"Can the steps be checked<br/>against the source?"}
    D1["Ask directly with a<br/>clear output format"]
    C1["Ask for numbered steps<br/>and a labelled final answer"]
    C2["Ask for steps and check<br/>each one against the source"]
    W1["Fluent steps can still<br/>contain a wrong premise"]

    Q0 ==> Q1
    Q1 -- "no" --> D1
    Q1 == "yes" ==> Q2
    Q2 == "yes" ==> C1
    Q2 -- "no" --> C2
    C2 -.-> W1

    class Q0 core
    class Q1,Q2 key
    class D1 detail
    class C1 good
    class C2 key
    class W1 caution
```

- **Multi-step with dependencies** — each step uses the result of the one before. A single early slip spreads to everything after it. Steps are most useful here.
- **Single-step lookup or simple classification** — there is no chain to expose. Extra steps add length and cost without adding checkability.
- **Checkable steps** — the reader can verify each step against a source document, a formula or a calculator. The steps then have real value as evidence.
- **Uncheckable steps** — the reader can only judge the prose. The steps still help the model, but they do not guarantee the answer.

> **Key point:** ask for steps when the route to the answer is part of what must be trusted, and plan how each step will be checked.

---

## Three Ways to Request Reasoning

Three request styles are in common use. They differ in what the prompt contains and in how much writing the person must do before asking.

| | Direct answer | Few-shot chain of thought | Zero-shot chain of thought |
|---|---|---|---|
| What the prompt contains | The question and the output format | The question, plus worked examples whose answers are reached through written steps | The question and a short instruction to reason step by step |
| Preparation needed | None | Writing a few exemplars that match the task | Almost none |
| Typical use | Simple lookups and tasks where the answer alone is needed | Recurring tasks where the team wants a consistent reasoning pattern | Quick requests and tasks where no examples are available |

### Few-shot chain-of-thought prompting

- **Exemplar** — a worked example placed in the prompt before the live request.
  - It shows the question, the intermediate steps and the final answer.
- **Pattern copying** — a model tends to continue the layout it has been shown.
  - Exemplars therefore set both the depth of reasoning and the format of the answer.
- **Exemplar quality matters** — a poorly reasoned or ambiguous exemplar teaches the model the same weakness.
  - Exemplars should be checked as carefully as any other part of the prompt.

**Figure 2.** The parts of a few-shot chain-of-thought prompt, in the order the model reads them.

![Figure 2. The parts of a few-shot chain-of-thought prompt, in the order the model reads them](fig-K1-prompt-anatomy.svg)

### Zero-shot chain-of-thought prompting

- **Trigger phrase** — adding an instruction such as "think step by step" can elicit reasoning without any exemplar.
  - Kojima and colleagues found that this single phrase substantially raised accuracy on the arithmetic and logic benchmarks they tested.
- **Practical advantage** — no preparation, so it suits one-off professional questions.
- **Practical limit** — the form of the steps is left to the model, so they are harder to compare across requests.

> **Definition — Zero-shot chain-of-thought:** a request that adds a reasoning instruction to a question without providing any worked example.

---

## Why Writing the Steps Helps

### Intermediate text becomes working context

A language model produces its output one token at a time, and each token is conditioned on everything that came before it. When the model writes a result on the page, that result becomes part of the context for the next step. One common explanation is that the written steps let the model carry partial results forward instead of resolving the whole problem in a single jump to an answer. This explanation is widely used but not fully established, and it does not apply equally to every task.

> **Key point:** the steps help partly because they are visible context for the model itself, and partly because they make the reasoning inspectable for the person reading it.

### Scale decides whether the effect appears

**Study card — Wei and colleagues (2022), "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models" (arXiv preprint)**

- **Design:** exemplars with written reasoning were used to prompt large language models on arithmetic, commonsense and symbolic reasoning tasks.
- **Main result:** prompting a 540-billion-parameter model with eight such exemplars reached state-of-the-art accuracy on GSM8K, a benchmark of grade-school maths word problems. The authors reported that this surpassed a fine-tuned GPT-3 model that used a verifier.
- **Scale finding:** the authors state that such reasoning abilities "emerge naturally in sufficiently large language models".
- **Conclusion:** the benefit of chain-of-thought prompting depended strongly on model size, and was not reliably present in the smaller models studied.

**Figure 3.** How the benefit of chain-of-thought prompting changes with model size, in schematic form.

![Figure 3. How the benefit of chain-of-thought prompting changes with model size, in schematic form](fig-K1-scale-accuracy.svg)

> **Watch out:** the scale finding describes the models tested in 2022. It does not show that a particular current model will benefit, and later models differ from those studies. Test the technique on the model actually in use.

> **Definition — Emergence:** a capability that is absent or weak in smaller models and becomes clearly present above some scale, rather than improving smoothly from the start.

### The zero-shot finding

**Study card — Kojima, Gu, Reid, Matsuo and Iwasawa (2022), "Large Language Models are Zero-Shot Reasoners" (NeurIPS 2022)**

- **Design:** zero-shot prompts with and without the phrase "Let's think step by step", tested on arithmetic and logic benchmarks.
- **Main result:** with the InstructGPT model text-davinci-002, accuracy rose substantially on both benchmarks shown in the table below. The paper also reports similar gains for the 540-billion-parameter PaLM model.
- **Conclusion:** a reasoning instruction alone can recover a large part of the benefit that was previously obtained with worked examples.

| Benchmark (text-davinci-002) | Standard zero-shot prompt | Zero-shot chain of thought |
|---|---|---|
| MultiArith (arithmetic word problems) | 17.7% | 78.7% |
| GSM8K (grade-school maths word problems) | 10.4% | 40.7% |

> **Watch out:** these measurements come from one older model and a fixed set of benchmarks. They show that the phrase can matter a great deal, not that every task will improve by the same margin.

---

## Where Chain-of-Thought Helps and Where It Does Not

### Mathematical and symbolic tasks

**Study card — Sprague and colleagues (2025), "To CoT or not to CoT? Chain-of-thought helps mainly on math and symbolic reasoning" (ICLR 2025)**

- **Design:** prompting comparisons across many task types, with and without chain-of-thought prompting.
- **Main result:** strong benefits appeared mainly on tasks involving mathematics or logic; gains on other task types were much smaller.
- **Finding on broad knowledge questions:** on the MMLU benchmark, direct answering was almost as accurate as chain-of-thought prompting, unless the question or the model's response contained an equals sign.
- **Interpretation:** much of the benefit came from carrying out symbolic operations step by step. The authors also noted that chain-of-thought prompting still underperformed a dedicated symbolic solver.

The table below summarises how the benefit is distributed across task types. The first two rows rest on the studies above; the last row reflects general practice and is not a measured result.

| Task type | Typical effect of chain-of-thought prompting | Basis |
|---|---|---|
| Multi-step arithmetic and word problems | Large gains | Wei et al. (2022); Kojima et al. (2022) |
| Symbolic manipulation and formal logic | Large gains | Sprague et al. (2025) |
| Broad factual recall in multiple-choice questions | Little difference unless calculation is needed | Sprague et al. (2025) |
| Simple lookup, extraction or classification | Usually unnecessary; adds length and cost | General practice |

### Tasks that need knowledge rather than working

- **Recall-heavy questions** — the answer depends on facts the model either holds or does not.
  - Writing steps does not supply missing facts, and it can make an invented fact look better supported.
- **Judgement and preference** — there is no single chain that leads to the answer.
  - Steps can then be a justification written after the fact rather than a derivation.
- **Source-bound questions** — the answer depends on a document the model has been given.
  - Steps are useful only if each step cites the passage it relies on.

> **Remember:** chain-of-thought prompting helps most where the answer is produced by a procedure, and least where it is produced by recall or judgement.

---

## Building a Chain-of-Thought Prompt

### Writing a worked exemplar

- **Choose a case that resembles the live task** — the same kind of inputs and the same kind of output.
- **Write one step per line** — each line should contain one operation or one inference.
- **Name the intermediate quantities** — "hours worked", "gross amount", "discount" — so the model learns to name what it computes.
- **End with a labelled final answer** — for example, "Answer:" on its own line — so the reply can be read and compared mechanically.

### Asking for a checkable format

- **Numbered steps** make the number of operations visible and easy to compare between replies.
- **Separating reasoning from answer** makes it simple to pass the answer to another system without the reasoning text.
- **Asking the model to restate the given data first** helps catch a misread input, which is a common source of error in professional work.

### Worked example (illustrative): the consulting invoice

*Situation.* Six consultants each bill 7.5 hours a day for 14 working days at £85 an hour. The client is entitled to a 12% discount on the total.

1. Hours: 6 × 7.5 × 14 = **630 hours**.
2. Gross amount: 630 × £85 = **£53,550**.
3. Discount: 12% of £53,550 = £6,426.
4. Net total: £53,550 − £6,426 = **£47,124**.

*Conclusion.* The steps let the analyst check the hours, the rate and the discount separately. The bare answer offers none of these checkpoints.

> **Watch out:** a model may state step 3 as "12% of the hours", or apply the discount before multiplying by the rate. The reply reads well either way, which is why each line must be checked against the original terms.

**Figure 4.** The same invoice question answered as a bare figure and as a chain of checkable steps.

![Figure 4. The same invoice question answered as a bare figure and as a chain of checkable steps](fig-K1-answer-vs-steps.svg)

> **In practice:** a sensible habit is to keep a short set of tested exemplars for each recurring task, and to version them as carefully as any other template.

---

## Reasoning That Looks Right but May Not Be

### Written steps are not a readout of the model

The steps in a chain-of-thought reply are text the model produces. They are not guaranteed to be the process that generated the answer.

**Study card — Turpin, Michael, Perez and Bowman (2023), "Language Models Don't Always Say What They Think: Unfaithful Explanations in Chain-of-Thought Prompting" (NeurIPS 2023)**

- **Design:** prompts were altered with biasing features, such as ordering the few-shot multiple-choice options so that the correct answer was usually option (A). The authors then compared the models' answers with their written explanations.
- **Main result:** the biasing features changed the models' answers, but the written explanations usually did not mention the features. When a model was pushed toward a wrong answer, its explanation often rationalised that answer.
- **Scale of the effect:** across 13 BIG-Bench Hard tasks, the biases reduced accuracy by up to 36% for GPT-3.5 and Claude 1.0.
- **Social bias:** on a social-bias task, explanations justified stereotype-consistent answers without acknowledging the bias.
- **Conclusion:** chain-of-thought explanations can be plausible yet misleading, and should not be treated as a guarantee of how the answer was produced.

> **Definition — Faithfulness (of reasoning):** the degree to which a written explanation accurately reflects the factors that actually produced an answer.

> **Watch out:** a fluent, orderly chain of steps is evidence of a fluent reply, not of a correct process. A step-by-step answer that is wrong is often more persuasive than a bare wrong answer.

### Checking the steps as a professional

- **Verify each numerical or factual step against its source** — not just the final figure.
- **Reproduce one step independently** — recompute a single line with a calculator or spreadsheet.
- **Ask for the premise** — request which input or passage each step relies on, then check that input.
- **Change an irrelevant detail and rerun** — if the answer moves when only the order of options or the wording of a label changes, the answer is sensitive to something other than the content.

**Figure 5.** A review loop in which the analyst checks each step against the source before accepting the answer.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','actorBkg':'#FFFFFF','actorBorder':'#222222','actorTextColor':'#111111','signalColor':'#333333','signalTextColor':'#111111','noteBkgColor':'#F2F2F2','noteBorderColor':'#555555','noteTextColor':'#111111'}}}%%
sequenceDiagram
    participant A as Analyst
    participant M as Model
    participant S as Source document
    A->>M: Request with worked steps and labelled answer
    M-->>A: Numbered steps and final answer
    A->>S: Check each input and each step
    alt Every step matches the source
        A->>A: Accept the answer and record the steps
    else A step does not match
        A->>M: Ask for the step again with the cited passage
        M-->>A: Corrected steps and answer
        A->>S: Check the corrected steps
    end
```

---

## Reasoning Models That Work Before They Answer

Some recent models are trained to produce extended reasoning before a final reply. The distinction matters for prompting, because a request to "show your steps" then interacts with reasoning the model may already be doing.

**Study card — DeepSeek-AI and colleagues (2025), "DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning" (arXiv preprint)**

- **Design:** reasoning ability was encouraged through reinforcement learning, without human-labelled reasoning trajectories.
- **Main observation:** the authors report emergent patterns such as self-reflection, verification and dynamic strategy adaptation.
- **Relevance to prompting:** the report describes how reasoning behaviour was trained, not how to word a request. Whether an explicit request for steps still helps a given reasoning model is a question to test rather than assume.

> **Remember:** with a model that already reasons internally, an explicit request for steps may add cost without adding accuracy, and it may change what the visible output contains. Compare the two on the actual task.

---

## Cost, Length and Error Propagation

- **Longer replies cost more.** Steps add output, which adds time and usage cost, sometimes many times over for a long chain.
  - Budget for this when a technique is applied to high-volume work.
- **Errors propagate.** A wrong premise in step two is carried through every later step, and the final answer can look well supported.
  - Check the early steps first, because they determine everything after them.
- **Steps can be padded.** A long chain can repeat the question, restate obvious facts or add filler that dilutes the important steps.
  - Ask for brevity together with completeness, and read the steps rather than counting them.
- **Format drift.** Without a fixed format, the position of the final answer moves from reply to reply.
  - A labelled final line makes automatic extraction and comparison reliable.

---

## Chain-of-Thought in Professional Work

### Case study (illustrative): Reconciling a Supplier Statement

- **Situation:** a procurement officer receives a supplier statement listing 48 invoices and a stated balance. She needs to know whether the balance matches the invoices and payments on her ledger.
- **Problem:** a first attempt, using a bare request, returned "the balance is correct". The reply gave no list of what had been compared, so she could not tell whether the model had reconciled anything at all.
- **Diagnosis and actions:**
  1. She rewrote the request to ask for the steps in order: list the invoices, list the payments, total each list, subtract, and compare with the stated balance.
  2. She gave two worked exemplars from earlier reconciliations, each with a labelled final line.
  3. She asked the model to quote the invoice number behind every line in the total.
  4. She checked the invoice totals against the ledger herself.
- **Result:** the steps exposed a duplicate invoice, counted twice in the model's total. The original bare answer had hidden the problem entirely.
- **Side effects and caveats:**
  - The replies were several times longer, and writing the exemplars took time.
  - In one run the model misread a date format, which the step list made visible but did not prevent.
  - A human check on every line remained necessary.
- **Lesson:** the benefit came from making the route inspectable and from requiring a source reference for each line, not from the steps alone.

---

## Open Questions

- **Can visible steps be trusted as an account of the answer?**
  - The Turpin and colleagues findings suggest that they can be misleading, yet many users rely on them. Methods for improving faithfulness are still developing.
- **How much benefit remains when a model already reasons internally?**
  - Whether explicit steps add anything for such models needs measurement on each task, because the answer may depend on the model and the task.
- **Which tasks beyond mathematics and logic benefit?**
  - The available evidence is concentrated in those domains, and professional questions in law, policy or strategy have been studied much less.
- **Does a worked exemplar teach the reasoning or only the format?**
  - Evidence points to both, but the balance between them is not well measured.

---

## Summary

- **Chain-of-thought prompting** asks the model to write intermediate reasoning steps before its answer.
- It helps most on **multi-step, procedural tasks** such as arithmetic, symbolic manipulation and formal logic, and least on recall and judgement.
- **Few-shot** versions use worked exemplars; **zero-shot** versions add a reasoning instruction such as "think step by step".
- Early studies tied the benefit to **model scale**, and later models differ from those studied.
- **Steps are checkable only if** each one can be compared with a source, a formula or a calculator.
- Written steps are **not guaranteed to be faithful** to the process that produced the answer.
- With **reasoning models**, explicit requests for steps should be tested rather than assumed to help.
- Steps cost **length and time**, and an early error propagates through the rest of the chain.

---

## Self-Check

1. Why does a bare numerical answer make it difficult to find an error, and how do intermediate steps change that?
2. What is the difference between few-shot and zero-shot chain-of-thought prompting, and what preparation does each need?
3. In the invoice example, why is the step "630 × £85" more useful to a reviewer than the final figure alone?
4. What did Wei and colleagues report about the relationship between model size and the benefit of chain-of-thought prompting?
5. What effect did adding "Let's think step by step" have on MultiArith accuracy in the Kojima and colleagues study?
6. According to Sprague and colleagues, on which types of task is chain-of-thought prompting most beneficial?
7. Why might a request for steps add little for simple lookup or classification tasks?
8. What does the Turpin and colleagues study suggest about whether written explanations reflect the factors that produced an answer?
9. Describe two checks a professional can run on the steps of a reply, other than re-reading them.
10. Why does an early error matter more in a chain of steps than in a single bare answer?
11. A team wants every reply to be extractable by a script. What two features of the prompt would help, and why?
12. A colleague says that a fluent step-by-step answer is therefore correct. Explain why this inference is unsafe.

### Answer Key

1. A bare answer gives the reader nothing to check except the conclusion, so an error must be found by solving the whole problem again. Intermediate steps split the problem into checkable parts, and an error can be located at the line where it occurs.
2. Few-shot prompting includes worked exemplars with written steps, so it needs writing and testing those examples. Zero-shot prompting adds a reasoning instruction to the question and needs almost no preparation, but the form of the steps is left to the model.
3. The step shows a specific operation that can be recomputed and compared with the source terms. The final figure reveals only that the total differs from what was expected, not where the difference arises.
4. They reported that the reasoning ability appeared naturally in sufficiently large models, and that a 540-billion-parameter model prompted with eight exemplars reached state-of-the-art accuracy on GSM8K. The smaller models studied did not show the same reliable benefit.
5. For text-davinci-002, accuracy on MultiArith rose from 17.7% under standard zero-shot prompting to 78.7% with the phrase. The same paper reports large gains on GSM8K as well.
6. The benefit was concentrated on mathematical and logic tasks, especially symbolic operations. Gains on other task types were much smaller.
7. Such tasks have no dependent chain to expose. Extra steps add length and cost without making the answer more checkable.
8. The study suggests that explanations can omit or misrepresent the factors that influenced the answer, so they should not be treated as a faithful account of the reasoning.
9. A professional can verify each numerical or factual step against its source, recompute one line independently with a calculator or spreadsheet, ask which input each step relies on, or rerun the question with an irrelevant detail changed to see whether the answer moves.
10. Each later step is built on the earlier ones, so a wrong premise propagates through the chain and can make the final answer look well supported. A bare answer offers no intermediate premises to inspect.
11. A labelled final line, such as "Answer:", lets a script locate the answer reliably. A fixed numbered-step format with the same structure in every exemplar keeps the position of the answer consistent across replies.
12. Fluency reflects how the text is written, not whether its steps are correct or faithful to the process that produced the answer. Each step still needs checking against a source or by recomputation.

---

## Glossary

| Term | Meaning |
|---|---|
| Chain-of-thought prompting | Asking for or demonstrating intermediate reasoning steps before the final answer. |
| Intermediate reasoning step | A single operation or inference written between the question and the answer. |
| Few-shot prompting | Including several worked examples in the prompt before the live request. |
| Exemplar | A worked example used in a few-shot prompt. |
| Zero-shot chain of thought | Adding a reasoning instruction to a question without any worked example. |
| Emergence | A capability that appears clearly only above some model scale. |
| Faithfulness | The degree to which a written explanation reflects what actually produced the answer. |
| Reasoning model | A model trained to produce extended reasoning before its visible reply. |
| Answer extraction | Reading the final answer from a reply automatically, usually from a labelled line. |
| Error propagation | A wrong early step carrying its error into every later step. |
