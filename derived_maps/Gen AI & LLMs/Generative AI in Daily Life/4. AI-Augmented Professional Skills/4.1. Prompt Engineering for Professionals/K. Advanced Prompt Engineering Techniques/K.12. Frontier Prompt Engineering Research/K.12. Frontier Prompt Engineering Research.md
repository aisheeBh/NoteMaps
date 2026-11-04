# K.12. Frontier Prompt Engineering Research

A team finds a prompt that scores well on its test set in March. By June a new model version is released, and the same wording produces different answers, while a rival group reports that a prompt written entirely by a program beats the team's careful version. Prompt engineering research moves quickly. Some findings from one year describe the model of that year, and some hold across generations. Frontier research asks which of the current claims are likely to last, and where the evidence is still early.

> **Definition — Frontier research:** recent work, often published as preprints, that extends or challenges established prompting methods, where the evidence is newer, narrower or less replicated than the established literature.

**Why it matters**

- Prompting advice is only as durable as the evidence behind it. A claim about one model version can become misleading after the next release.
- Several recent developments change what a prompt is for. Prompts can be optimised by search, examples can fill a very large context, and some models spend their own computation on reasoning before they answer.
- A professional who can separate a robust result from an early one can adopt new methods without repeating the errors that followed earlier hype.
- The same questions apply to the research itself. Benchmarks, judges and comparisons are tools that can be misused.

---

## Reading the Evidence Behind a New Claim

### Evidence comes in tiers

- **Preprint:** a manuscript posted for comment before peer review. Many of the most influential prompting studies first appeared this way.
- **Peer-reviewed publication:** a paper accepted at a conference or journal after review. Acceptance does not establish that the result will generalise.
- **Independent replication:** another group obtains the result with its own models and data. Replication is the strongest form of support available for an empirical claim.
- **Vendor or company report:** a description of a product's performance, written by its maker. It is valuable, but the methods are often not available for inspection.

**Table 1.** Evidence tiers for prompting claims, compared by what each shows and what it does not.

| Tier | What it shows | What it does not show |
|---|---|---|
| Preprint | A result the authors found and described | That reviewers accepted the method or the conclusions |
| Peer-reviewed | The method and results passed review at a venue | That the result holds on other models or tasks |
| Independent replication | The result recurs under separate conditions | That it transfers to a particular business workflow |
| Vendor report | What the maker measured on its own systems | How the figures would compare under neutral conditions |

**Figure 1.** Evidence tiers for a prompting claim, from a preprint to independent replication, with the question each tier answers.

![Figure 1. Evidence tiers for a prompting claim, from a preprint to independent replication, with the question each tier answers](fig-K12-evidence-tiers.svg)

> **Watch out:** a result that depends on one model version is a finding about that version. Before relying on it, ask whether it was tested on the model you use, and whether it was tested again after the model changed.

---

## Prompts Learned by Optimisation

### Search over instructions

Automatic prompt optimisation treats the instruction as something to be searched rather than written. Early work showed that a model could propose candidate instructions and that the best of them could compete with human-written ones. More recent work tightened the loop.

**Study card — Yang and colleagues (2023), "Large Language Models as Optimizers" (arXiv preprint; ICLR 2024)**

- **Design:** the method, named OPRO, describes the optimisation task in natural language. At each step the model receives earlier candidate prompts together with their scores, and proposes new candidates that it expects to score higher.
- **Finding:** on GSM8K and Big-Bench Hard tasks, the best optimised prompts outperformed human-designed prompts by up to 8 per cent on GSM8K and by up to 50 per cent on some Big-Bench Hard tasks. The authors also reported that prompts optimised on one benchmark transferred to related benchmarks in the same domain.
- **Significance:** the scoring function is the specification. A prompt is improved by the metric that judges it, not by the author's sense of what reads well.
- **Caveat:** the optimiser inherits the biases of its scoring data. A prompt that scores well on the training items may not score well on new ones.

**Figure 2.** The optimisation loop: candidate prompts are proposed, scored on examples, and the scores guide the next proposals.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    T["Task, metric and<br/>development examples"]
    P["Model proposes candidate<br/>prompts from past scores"]
    E["Each candidate is scored<br/>on the development examples"]
    K{"Has the score stopped<br/>improving?"}
    B["Best candidate kept"]
    H["Score on a held-out set<br/>the search never used"]

    T ==> P ==> E ==> K
    K -- "no" --> P
    K -- "yes" --> B ==> H

    class T core
    class P,E,K key
    class B detail
    class H good
```

### Compilation of language-model programs

**Study card — Khattab and colleagues (2023), "DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines" (NeurIPS 2023 workshop)**

- **Design:** DSPy represents a pipeline of language-model calls as a program with declared inputs, outputs and modules. A compiler then tunes the modules toward a chosen metric, using examples to choose demonstrations and, in some settings, adjusting weights.
- **Finding:** the authors reported that compiling a short program could let a model bootstrap its own demonstrations and outperform standard few-shot prompting, and that compiled programs for small open models could be competitive with expert-written prompt chains for a proprietary model.
- **Significance:** the prompt becomes an artefact produced by a compiler, which changes the professional's job from writing text to specifying tasks and metrics.
- **Caveat:** the results depend on the metric and the development data, and a compiled program is harder to audit line by line than a written prompt.

### Gradients expressed in text

**Study card — Yuksekgonul and colleagues (2024), "TextGrad: Automatic 'Differentiation' via Text" (arXiv preprint)**

- **Design:** a language model produces natural-language feedback on the output of each component of a compound system. That feedback is passed backward through the system, in the manner of backpropagation, to revise each component's text.
- **Finding:** the authors applied the framework to question answering, molecule optimisation and radiotherapy treatment planning, and reported improvements from refining the components of each system.
- **Significance:** feedback written in language can serve as the training signal for prompts and intermediate outputs, which widens the set of problems to which optimisation applies.
- **Caveat:** the feedback is itself produced by a model. Its quality limits what the optimisation can achieve, and the reported gains need replication on new tasks.

**Table 2.** Three approaches to optimising prompts, compared by what changes and what signal drives the change.

| Approach | What changes | Signal that drives change | Main open question |
|---|---|---|---|
| Model-proposed search (OPRO) | Instruction text | Scores on development examples | Whether gains survive a new, unseen set |
| Compiled programs (DSPy) | Demonstrations and modules, sometimes weights | A declared metric | How much of the result depends on the metric |
| Textual gradients (TextGrad) | Each component's text | Natural-language feedback from a model | How reliable the generated feedback is |

> **Key point:** all three methods move the question from "what wording is best?" to "what measure defines best, and on which examples?". The answer to the second question is the professional's responsibility.

---

## Many Examples and Long Context

### From few-shot to many-shot

- **Few-shot prompting** supplies a handful of examples, because the context window was small.
- **Many-shot prompting** supplies hundreds or thousands of examples, which is possible when the context window is very large.
- The two regimes differ in cost, in the examples that can be used, and in the kinds of pattern a model can learn from them.

**Study card — Agarwal and colleagues (2024), "Many-Shot In-Context Learning" (arXiv preprint, April 2024; NeurIPS 2024)**

- **Design:** the authors studied in-context learning with hundreds to thousands of examples, using a model with a context window of one million tokens in their experiments.
- **Finding:** moving from few-shot to many-shot prompting produced large gains across the tasks studied. Many-shot learning could override some of the model's pretraining biases and learn numerical functions in high-dimensional spaces.
- **Alternatives to human examples:** the authors proposed reinforced in-context learning, which uses model-generated reasoning in place of human-written rationales, and unsupervised in-context learning, which drops rationales altogether. Both worked well in the many-shot regime, particularly on complex reasoning tasks.
- **Cost and diagnosis:** the authors reported that inference cost grows roughly linearly with the number of examples, and that next-token prediction loss was a weak predictor of downstream performance.
- **Significance:** examples have become a resource that can be curated at scale, not only a handful chosen by hand.
- **Caveat:** the results were obtained with one family of very large models. The regime's cost and its benefit must be measured for each model used.

**Figure 3.** How performance may change as the number of in-context examples grows (schematic).

![Figure 3. How performance may change as the number of in-context examples grows (schematic)](fig-K12-many-shot.svg)

**Table 3.** Three ways to supply task knowledge, compared by what they require and what they cost to maintain.

| Method | What it requires | Cost to change | Typical risk |
|---|---|---|---|
| Few-shot examples | A handful of hand-chosen examples | Low: edit the examples | Results depend on which examples are chosen |
| Many-shot examples | A large, curated set of examples | Moderate: curate and retest the set | Cost grows with examples; examples may carry bias |
| Fine-tuning | Training data and a training process | High: retrain for each change | Model is fixed to the data it was trained on |

> **Watch out:** a large example set can hide a poor specification. If the examples disagree with one another, the model will average across them, and the average may be wrong for every case.

---

## Reasoning Models and the Changing Role of Explicit Reasoning

### Reasoning trained into the model

- Earlier prompting work asked models to write out intermediate steps, because the model had not been trained to do so by default.
- Later models were trained to produce extended reasoning before an answer. In one widely studied line of work, the authors of DeepSeek-R1 reported that reasoning ability could be developed through reinforcement learning, without a supervised stage of human-labelled reasoning, in their first model, DeepSeek-R1-Zero.
- Published in *Nature* in 2025, that work showed that reinforcement learning can strengthen reasoning behaviour, which later models build on.

**Study card — DeepSeek-R1 authors (2025), "DeepSeek-R1 Incentivizes Reasoning in LLMs through Reinforcement Learning" (arXiv preprint, January 2025; *Nature*, 2025)**

- **Design:** a base model was trained with large-scale reinforcement learning, and the released model added a multi-stage pipeline around that training.
- **Finding:** the authors reported that reasoning ability could be developed through reinforcement learning without human-labelled reasoning trajectories, in the first model.
- **Significance:** explicit reasoning is now something a model can learn to do internally, so an instruction to reason is no longer the only route to it.
- **Caveat:** the authors' benchmark figures are specific to the tasks and versions tested. The training recipe is not a prompting method, although its results change prompting practice.

### Spending compute at answer time

**OpenAI (2024), "Learning to Reason with LLMs" (product announcement, 12 September 2024)**

- **Reported finding:** the announcement described a reasoning model trained with reinforcement learning to refine its chain of thought, recognise its own mistakes and try different approaches, and reported that performance improved with more reinforcement-learning training and with more time spent thinking before answering.
- **Significance:** the amount of computation spent on a problem at answer time is a variable, separate from the wording of the prompt.
- **Caveat:** this is a vendor's description of its own system, and the methods and benchmark conditions are reported only in summary.

**Figure 4.** Performance as a function of training computation and of answer-time reasoning, shown as two schematic curves.

![Figure 4. Performance as a function of training computation and of answer-time reasoning, shown as two schematic curves](fig-K12-compute-curves.svg)

### Does asking for explicit reasoning still help?

**Study card — Meincke and colleagues (2025), "Prompting Science Report 2: The Decreasing Value of Chain of Thought in Prompting" (working paper, June 2025)**

- **Design:** the authors compared prompts that asked for explicit step-by-step reasoning with direct prompts, across a set of current models, on difficult multiple-choice science questions, with repeated trials per condition.
- **Finding:** for reasoning models, the explicit request added little accuracy. Some reasoning models gained a few percentage points, one model lost a few, and every condition took longer and used more tokens. For non-reasoning models, explicit reasoning gave modest average gains, though it sometimes made answers less consistent.
- **Significance:** the value of a reasoning instruction depends on the model. Asking a reasoning model to think step by step may repeat work it already does.
- **Caveat:** the study covers a particular task type and a snapshot of models. Results on other tasks, and for later model versions, must be measured.

**Table 4.** Whether an explicit reasoning request is worth testing, by model type.

| Model type | Typical effect of an explicit reasoning request | Cost | Test before adopting |
|---|---|---|---|
| Non-reasoning model | Modest average gains on hard questions | More output tokens and time | Accuracy and consistency across repeated runs |
| Reasoning model | Little or no accuracy gain in the study reported | More time and tokens for the same answer | Whether accuracy changes at all |

**Figure 5.** Whether to ask a model to spell out its reasoning, given the model type and the cost of a slower answer.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    Q1{"Is the model a reasoning<br/>model that reasons by default?"}
    Q2{"Is the task hard enough<br/>that a slower answer is worth it?"}
    D["Send the task without a<br/>reasoning request"]
    T["Test both forms on the same<br/>examples, with repeated runs"]
    K{"Does the reasoning request<br/>improve accuracy enough?"}
    A["Adopt the reasoning request<br/>and record the cost"]
    R["Keep the direct prompt<br/>and record the result"]

    Q1 -- "yes" --> Q2
    Q1 -- "no" --> T
    Q2 -- "no" --> D
    Q2 -- "yes" --> T
    T ==> K
    K -- "yes" --> A
    K -- "no" --> R

    class Q1,Q2,K key
    class D detail
    class T accent
    class A good
    class R detail
```

---

## Evaluating Frontier Claims

### Holding out data that the optimiser never sees

- An optimiser that searches many candidate prompts will find some that score well by chance on the examples it uses.
- A development set is used to choose among candidates; a held-out set is used once, to report the result.
- Results should be reported with the size of each set and the number of candidates tried, so that the reader can judge how much selection is hidden in the figure.

**Figure 6.** The order of steps that keeps a reported prompt result honest, from the development set to the held-out report.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','actorBkg':'#FFFFFF','actorBorder':'#1F3B5C','actorTextColor':'#111111','signalColor':'#333333','signalTextColor':'#111111','noteBkgColor':'#F2F2F2','noteTextColor':'#111111'}}}%%
sequenceDiagram
    participant A as Analyst
    participant O as Optimiser
    participant D as Development set
    participant H as Held-out set
    A->>O: Task, metric and candidate budget
    O->>D: Score each candidate prompt
    D->>O: Scores returned for selection
    O->>A: Best candidate with its search size
    A->>H: Score the chosen prompt once
    H->>A: Result reported with set sizes
```

### Benchmarks and their limits

- A benchmark is a proxy for a task. A high score shows competence on the items, not on every version of the task.
- Public benchmarks can leak into the data used to build models, which inflates results. Where a benchmark is public, its results should be checked against fresh items.
- Comparisons across vendors' reports are hard to interpret when the prompts, the settings and the scoring rules are not published alongside the results.

### Where the evidence is early

- Prompt optimisation has shown large gains on named benchmarks. Whether those gains persist across tasks, languages and model updates is not yet established.
- Many-shot prompting shows that examples can be used at scale. Its cost and its failure modes on real data are less well documented.
- Reasoning models have changed the value of explicit reasoning requests. The results for one task type do not settle the question for others.

**Case study (illustrative): deciding whether to adopt an automatically optimised prompt at a bank**

- **Situation:** a bank's model-risk group was asked whether an automatically optimised prompt should replace a hand-written prompt used to summarise complaint letters for a case team.
- **Problem:**
  - The optimised prompt scored higher on the development set of past letters.
  - The team could not tell whether the gain would persist on new letters.
  - The optimiser had used the same scoring rule as the evaluation, so the score was not an independent check.
- **Diagnosis:**
  - The development set was too small to show the spread of results.
  - No held-out set had been reserved, and the number of candidate prompts tried was not recorded.
- **Actions:**
  1. Reserved a held-out set of letters from a later period, including letters with complaint types that were rare in the development set.
  2. Recorded the number of candidates tried and the scoring rule used in the search.
  3. Scored both prompts on the held-out set with repeated runs, and reported the spread.
  4. Asked two reviewers to score a sample of summaries against the bank's own rubric, which the optimiser had not used.
- **Result (illustrative):** the optimised prompt kept most of its advantage on the held-out set for common complaint types, but lost it for rare types. The team adopted it for the common types only, and kept the hand-written prompt for the rest.
- **Side effects / caveats:** the held-out set was small, and the review process took several weeks.
- **Lesson:** an optimised prompt is only as good as its evaluation. The gain has to survive data the search did not see.

**Worked example (illustrative): reading a new headline claim**

1. **Headline:** "Adding a reminder to think carefully raises accuracy by twenty points."
2. **Ask which model:** a reasoning model or a non-reasoning model. The effect may differ by type.
3. **Ask which task and how many items:** a small set of multiple-choice items supports a weaker claim than a large, varied set.
4. **Ask about repetition:** a single run per condition shows less than repeated runs with a measure of spread.
5. **Ask about cost:** a gain bought with three times the output length may not be worth adopting.
6. **Conclusion:** the claim is a hypothesis to test on the professional's own items, with the same steps applied to a held-out set.

---

## Open Questions

- **Will prompt optimisation replace hand-written prompts, or change what they are for?**
  - The gains are real on named benchmarks, but the role of the human specifier in defining the metric is unsettled.
- **How much of explicit reasoning is still useful for reasoning models?**
  - Early evidence suggests the value is conditional on task and model. A general rule has not emerged.
- **Can many-shot prompting be made cheap enough for routine work?**
  - Cost grows with the number of examples, and the trade-off against fine-tuning is not well mapped.
- **Which evaluation methods remain trustworthy as models improve?**
  - Benchmarks saturate, leak and change. The methods that will remain reliable over several model generations are not yet known.
- **How should claims from vendors be weighed against independent results?**
  - Vendor reports are informative, but their conditions are often hard to reproduce. Agreed norms for disclosure in prompting results are still forming.

---

## Summary

- **Frontier research** extends established methods, and its evidence ranges from preprints to independent replication; a claim's tier should shape how far it is trusted.
- **Optimisation** treats prompts as things to search for, using a metric and examples. **OPRO**, **DSPy** and **TextGrad** each change what is optimised and what drives the change.
- An optimiser inherits the biases of its scoring data, so gains must be checked on held-out examples the search never used.
- **Many-shot** prompting uses hundreds or thousands of examples when the context window allows, with gains reported across tasks and costs that grow with the number of examples.
- **Reasoning models** have been trained to reason, and answer-time computation is now a variable in its own right.
- An explicit request to reason may add little for reasoning models, and it adds time and tokens; it should be tested rather than assumed.
- Public benchmarks can leak into training data, and vendor reports are hard to reproduce without their conditions.
- Claims about specific models and versions expire, so each claim needs a date and a model before it is relied on.

---

## Self-Check

1. Distinguish a preprint, a peer-reviewed result and an independent replication, and say what each does and does not show.
2. Describe the optimisation loop used by OPRO, and identify the component that acts as the specification.
3. What does an optimiser inherit from its scoring data, and how would you detect that it has overfitted?
4. Explain what DSPy means by compiling a program, and say what a professional still has to specify.
5. What does TextGrad treat as a gradient, and what limits the quality of the optimisation?
6. Distinguish few-shot and many-shot prompting, and name one cost and one risk of the many-shot regime.
7. Why might a large example set produce a worse result than a small, well-chosen one?
8. Explain why training a model to reason changes the case for an explicit reasoning instruction.
9. According to the 2025 working paper on chain of thought, what did an explicit reasoning request add for reasoning models, and what did it cost?
10. Design a test to decide whether an explicit reasoning request should be used with a non-reasoning model for a classification task.
11. A vendor reports a large gain on a public benchmark. List three checks before you accept the figure.
12. A headline claim names a model that is no longer offered. What does that do to the claim, and what would you do instead?
13. Explain why a development set and a held-out set must be kept separate, and what should be recorded about the search.
14. Propose a research question about prompt optimisation that could be answered in six months, with its measure and its main threat to validity.

### Answer Key

1. A preprint is an unreviewed manuscript that shows what the authors found. A peer-reviewed result has passed review, which does not establish that it generalises. An independent replication shows that another group obtained the result under separate conditions, which is the strongest support available.
2. The optimiser receives earlier candidate prompts and their scores, proposes new candidates, and the scores decide which candidates guide the next round. The metric and development examples act as the specification.
3. It inherits the biases of the examples and of the scoring rule, so it can prefer prompts that exploit those features. Overfitting shows as a gap between development and held-out scores, which should be checked on data the search never used.
4. It treats the pipeline as a program with declared inputs, outputs and modules, and a compiler tunes it toward a metric. The professional still has to specify the task, the metric and the examples the compiler uses.
5. It treats natural-language feedback from a model as a signal that is passed backward through the components of a system. The quality of the feedback model limits the quality of the optimisation.
6. Few-shot uses a handful of examples; many-shot uses hundreds or thousands. A cost is that inference cost grows with the number of examples; a risk is that examples may carry bias or disagree with one another.
7. Examples that disagree make the model average across them, and the average may be wrong for every case. A small set chosen for clarity may give a more coherent pattern.
8. Models trained to reason can produce extended reasoning without being asked, so an instruction may add little and repeat work the model already does.
9. For reasoning models, the explicit request added little accuracy, with some small gains and one small loss, and it increased response time and token use.
10. Choose a labelled sample of items; run the direct prompt and the reasoning-request version several times each; measure accuracy and consistency; compare the change with the extra output length; adopt only if the gain is material and stable on held-out items.
11. Check whether the conditions were disclosed (prompt, settings and scoring); whether the benchmark may be contaminated or public; and whether the result was replicated by an independent group on the professional's own data.
12. The claim cannot be tested on the stated model, and it may not survive a change of model. Instead, test the method on a model you can use, with a dated record of the version.
13. The development set is used for choosing among candidates, so its scores are biased upward. A held-out set used once gives an unbiased estimate. The search size and scoring rule should be recorded to show how much selection is hidden in the result.
14. For example: does an optimised prompt keep its advantage on a held-out set drawn from a later period? Measure: held-out accuracy with its spread. Threat: the held-out set may be too small or too similar to the development set to show a shift.

---

## Glossary

| Term | Meaning |
|---|---|
| Automatic prompt optimisation | Searching for better instructions using a model to propose candidates and a metric to score them. |
| Compiled program | A language-model pipeline whose prompts or demonstrations are tuned automatically toward a metric. |
| Development set | Examples used to choose among candidate prompts. |
| Frontier research | Recent work that extends or challenges established prompting methods, with newer or narrower evidence. |
| Held-out set | Examples reserved for a single final evaluation and never used in the search. |
| Many-shot prompting | Supplying hundreds or thousands of examples in the context of a single request. |
| Reasoning model | A model trained to produce extended reasoning before its answer. |
| Test-time compute | Computation spent by a model when it answers, such as longer reasoning. |
| Textual gradient | Natural-language feedback passed backward through a system to revise its components. |
| Train-time compute | Computation spent in training a model, such as reinforcement learning. |
