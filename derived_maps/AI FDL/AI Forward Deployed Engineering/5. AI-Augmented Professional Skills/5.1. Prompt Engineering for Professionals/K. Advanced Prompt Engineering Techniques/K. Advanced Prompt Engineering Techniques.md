# K. Advanced Prompt Engineering Techniques

A claims handler asks a language model whether a motor policy covers a flood-damaged car. A single instruction returns a confident "yes" with no reasoning. The handler asks for the steps, and the model lists them, but one step quietly assumes a policy term that does not exist.

The handler then adds a tool that looks up the policy wording and checks each step against the clause before anything reaches a customer. Each addition is an advanced technique, and each one changes what can go wrong.

> **Definition — Advanced prompt engineering technique:** a method that goes beyond a single well-written instruction by adding structured reasoning, repeated sampling, external actions, self-evaluation or adversarial testing, and that is judged by evidence that it improves results on the tasks it is meant for.

**Why it matters**

- Simple prompting is often enough, and every added mechanism adds cost, latency and new failure points.
- Many published gains were measured on benchmarks, so a technique that works there may not work on a professional's own inputs.
- Advanced techniques can give the appearance of checking. A model that explains itself or reviews its own answer has not necessarily been checked.
- The people who choose and govern these techniques need to know what each one adds, what it costs and what evidence supports it.

---

## Beyond the Single Instruction

### What counts as advanced

- A technique is advanced when it changes the **structure** of the work around the model, not only its wording.
  - *e.g.* asking for steps is wording; sampling several answers and comparing them is structure.
- The useful question is what the technique adds to the model's work and what it asks the person to control.
- Advanced does not mean better. A technique is worth using only where a simpler approach has been tested and has failed.

### Three things an advanced technique can add

- **More work per answer.**
  - The model spends more output on intermediate reasoning, or produces several candidate answers.
  - The cost is time, tokens and the need to decide which candidate to trust.
- **Access to things the model does not hold.**
  - The model calls a tool, reads a document or acts in an environment.
  - The cost is that external results become inputs the model must handle safely.
- **Control over how the model behaves.**
  - The model critiques itself against stated principles, is questioned step by step, or is shielded from hostile input.
  - The cost is that the controls are only as good as the criteria and tests behind them.

> **Key point:** each advanced technique trades something for something. Naming both sides is the first professional step.

**Figure 1.** Five families of advanced prompting, ordered by what they add (schematic).

![Figure 1. Five families of advanced prompting, ordered by what they add (schematic)](fig-K-technique-spectrum.svg)

---

## Choosing a Technique

- Start from the task, not from the technique.
  - Is one clear instruction enough, and can its output be checked by a person?
  - If not, do the steps need to be visible?
  - Does the answer depend on data the model lacks?
  - Will the model's output trigger actions with consequences?
- Choose the lightest technique that answers the question.

**Figure 2.** Choosing among advanced techniques by the need the task creates.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    Q1{"Does one clear instruction<br/>give a checkable answer?"}
    Q2{"Are the steps hard to get right<br/>without written working?"}
    Q3{"Does the answer need data<br/>the model does not hold?"}
    Q4{"Will the output trigger<br/>actions with consequences?"}
    Q5{"Can candidate answers<br/>be compared automatically?"}
    A["Refine the single instruction<br/>and test it on a fixed set"]
    B["Reasoning scaffold<br/>with the answer checked"]
    C["Sampling and voting<br/>on answers that match"]
    D["Tool use with validated<br/>inputs and outputs"]
    E["Agent loop with budgets<br/>and approval gates"]

    Q1 -- "yes" --> A
    Q1 -- "no" --> Q2
    Q2 -- "yes" --> B
    Q2 -- "no" --> Q3
    Q3 -- "yes" --> D
    Q3 -- "no" --> Q4
    Q4 -- "yes" --> E
    Q4 -- "no" --> Q5
    Q5 -- "yes" --> C
    Q5 -- "no" --> B

    class Q1,Q2,Q3,Q4,Q5 key
    class A detail
    class B,C accent
    class D caution
    class E core
```

> **Remember:** add machinery only when a simpler approach has been tested and has failed, and keep the test set that showed the failure.

---

## Reasoning Scaffolds

### Chain-of-thought

> **Definition — Chain-of-thought prompting:** a technique in which the prompt asks, or shows examples, so that the model writes intermediate reasoning steps before its final answer.

- **Study card — Wei and colleagues (2022), "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models" (arXiv preprint, later NeurIPS 2022)**
  - **Design:** a few worked examples, each with written steps, were placed in the prompt.
  - **Finding:** results on multi-step arithmetic and reasoning tasks improved over prompts that gave only answers.
  - **Caveat:** the authors reported that the effect appeared in sufficiently large models; the benefit is not universal.
- **Study card — Kojima and colleagues (2022), "Large Language Models are Zero-Shot Reasoners" (NeurIPS 2022)**
  - **Design:** the phrase "Let's think step by step" was added to a question with no examples.
  - **Finding:** the phrase alone improved results on several arithmetic benchmarks.
- **Study card — Sprague and colleagues (2025, ICLR 2025; arXiv 2409.12183)**
  - **Finding:** chain-of-thought gains were concentrated in mathematical and symbolic reasoning, and were small on many other tasks.
  - **Significance:** the technique is task-specific, and a default on every task adds cost without benefit.

> **Watch out:** written steps are not a reliable record of how an answer was produced. Turpin and colleagues (2023, NeurIPS 2023) showed that a biasing feature could shift a model's answers while its explanations did not mention it. Treat the steps as a claim to check.

### Tree-of-thought search

> **Definition — Tree-of-thought prompting:** a technique that generates several candidate partial solutions, evaluates them, keeps the promising ones and backtracks from dead ends, so that the search for an answer is explicit.

- **Study card — Yao and colleagues (2023), "Tree of Thoughts: Deliberate Problem Solving with Large Language Models" (NeurIPS 2023)**
  - **Design:** tasks such as the Game of 24 (combining four numbers to reach 24) were solved with standard chain-of-thought and with a tree search over partial solutions.
  - **Finding:** on the Game of 24, GPT-4 with chain-of-thought solved 4% of tasks; the tree search solved 74%.
  - **Caveat:** the search is expensive, and the model's own evaluation of partial solutions is the weak link.
- **Study card — Besta and colleagues (2024), "Graph of Thoughts" (AAAI 2024)**
  - **Finding:** allowing partial solutions to be merged, not only expanded, improved quality on some tasks compared with tree search.

> **Example (illustrative):** a planner tests three routes for a shipment, discards the two that breach a weight limit, and returns to the third only if the first route fails a later check.

### Sampling and voting

> **Definition — Self-consistency:** sampling several independent reasoning paths for the same question and choosing the answer that most of them reach.

- **Study card — Wang and colleagues (2023), "Self-Consistency Improves Chain of Thought Reasoning in Language Models" (ICLR 2023)**
  - **Design:** several reasoning paths were sampled instead of one, and the most frequent final answer was chosen.
  - **Finding:** accuracy improved over single-path chain-of-thought on arithmetic and commonsense benchmarks.
  - **Caveat:** agreement among paths is a useful signal, not proof of correctness.
- Voting needs answers that can be compared. A number or a choice from a fixed list can be voted on; a long free-text answer needs an equivalence rule first.

---

## Acting on the World

### Reasoning and acting in a loop

> **Definition — ReAct prompting:** a technique in which the model alternates between written reasoning, a named action such as a search, and the observation the action returns.

- **Study card — Yao and colleagues (2023), "ReAct: Synergizing Reasoning and Acting in Language Models" (ICLR 2023)**
  - **Design:** models generated reasoning traces interleaved with actions on tasks such as question answering with Wikipedia lookups, fact verification, and interactive household and web tasks.
  - **Finding:** interleaving reasoning and actions improved on reasoning-only and action-only prompts on several of these tasks.
  - **Caveat:** results depend on the quality of the observations; a poor lookup misleads every later step.
- The observation carries the new information. A model that writes an observation it never received has fabricated its evidence.

### Tools and their schemas

> **Definition — Tool-augmented prompting:** a technique in which the model proposes calls to external tools in a defined format, the application validates and executes them, and the results are returned to the model.

- **Study card — Schick and colleagues (2023), "Toolformer" (NeurIPS 2023)**
  - **Finding:** a model can be trained to decide when to call simple external tools and how to use their results.
- **Study card — Gao and colleagues (2023), "PAL: Program-aided Language Models" (ICML 2023)**
  - **Finding:** the model writes a program for the arithmetic or symbolic part of a problem, and an interpreter computes the result.
- The division of labour is the design choice: language for interpreting the request, code or a tool for exact work, and the model again for presenting the result.

> **Watch out:** a tool returning a result does not make the result correct. Check the tool's output against the source, not against the model's summary of it.

### Agent loops and their controls

> **Definition — Agentic prompting:** a technique in which a model works towards a goal through repeated observe, decide and act steps, with its own state and actions controlled by the surrounding system.

- **Study card — Yang and colleagues (2024), "SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering" (NeurIPS 2024)**
  - **Finding:** an agent given a purpose-designed interface for editing and running code solved a minority of the software repair tasks in the benchmark, and the design of the interface affected results.
- **Study card — Liu and colleagues (2024), "AgentBench: Evaluating LLMs as Agents" (ICLR 2024)**
  - **Design:** agent tasks were tested across eight environments.
  - **Finding:** performance varied widely across environments and models, and the authors reported weaker results for smaller open models.

**Figure 3.** The controlled loop of an agent: the person sets the goal and limits, and every action passes a gate.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant P as Person
    participant M as Model
    participant G as Gate
    participant T as Tool
    P->>M: Goal and done condition
    loop Each step within budget
        M->>G: Proposed action
        G->>T: Approved call only
        T-->>M: Result returned as data
        M->>M: Check result against criteria
    end
    M->>G: Final answer for review
    G->>P: Summary with the evidence
```

> **Key point:** an agent's safety comes mostly from the controls around the model: permissions, budgets, stopping rules and approval gates, not from the wording of its instructions.

---

## Checking and Steering the Model

### Socratic questioning

> **Definition — Socratic prompting:** a technique in which the model is led through questions that draw out and test the assumptions behind an answer, rather than being given the answer.

- The Socratic method tests beliefs by questioning them, and a classical form, elenchus, tests whether a claim contradicts the claimant's other commitments.
- **Study card — Chang (2023), "Prompting Large Language Models With the Socratic Method" (IEEE CCWC 2023)**
  - **Design:** six Socratic strategies, such as definition, elenchus and counterfactual questions, were turned into prompt templates.
  - **Finding:** the paper reported informal observations of the templates' use, not a controlled benchmark.
- **Study card — Qi and colleagues (2023), "The Art of Socratic Questioning: Recursive Thinking with Large Language Models" (EMNLP 2023)**
  - **Finding:** a model that generated and answered sub-questions recursively performed better on complex reasoning tasks than the prompting baselines the authors compared it with.

> **Watch out:** a leading question produces agreement. Questions must be able to change the conclusion, or they only decorate it.

### Metacognitive prompting

> **Definition — Metacognition:** knowledge about one's own thinking, together with the monitoring and control of that thinking. Flavell (1979) distinguished metacognitive knowledge, experiences, goals and actions.

- **Study card — Wang and Zhao (2024, NAACL 2024)**
  - **Design:** a five-stage prompt: comprehension, preliminary judgement, critical evaluation, a final answer with reasoning, and a confidence statement.
  - **Finding:** the method outperformed chain-of-thought variants on the natural language understanding datasets tested, in zero-shot and few-shot settings.
- **Study card — Xiong and colleagues (2024, ICLR 2024; arXiv 2306.13063)**
  - **Finding:** verbalised confidence tended to be overconfident, and some human-inspired prompts and consistency measures reduced the overconfidence.

> **Watch out:** a stated confidence level is a prediction that needs calibrating against outcomes. A model that says it is sure has not thereby become accurate.

### Constitutional principles

> **Definition — Constitutional prompting:** a technique in which the model critiques and revises its own output against a written set of principles, and the principles are named so that each revision can be tested.

- **Study card — Bai and colleagues (2022, arXiv 2212.08073)**
  - **Design:** a model critiqued and revised its responses against written principles, and that feedback was used in training.
  - **Finding:** the principles, rather than a list of human-labelled examples for each case, were the stated source of the training feedback.
- **Study card — Huang and colleagues (2024), "Large Language Models Cannot Self-Correct Reasoning Yet" (ICLR 2024)**
  - **Finding:** intrinsic self-correction, in which the model revised its reasoning without external feedback, generally did not improve reasoning and sometimes made it worse.

> **In practice:** a self-critique loop helps only when the critique can check something the model can actually access, such as a source document, a test or a rule that can be evaluated outside the model.

---

## Hostile and Multimodal Inputs

### Adversarial robustness

> **Definition — Adversarial robustness in prompts:** the ability of a prompted system to keep following its trusted instructions when untrusted content, or a deliberate attack, tries to change its behaviour.

- **Threat paths.** Instructions can enter through the user, through a web page or email the model reads, through a retrieved document, or through a tool's output. A model reads all of this as text.
- **Study card — Zou and colleagues (2023, arXiv 2307.15043)**
  - **Finding:** automatically generated adversarial suffixes could cause aligned models to produce prohibited outputs.
- **Study card — Hines and colleagues (2024, arXiv 2403.14720)**
  - **Design:** untrusted input was marked in a way that signals its origin to the model.
  - **Finding:** the authors reported substantial reductions in attack success in their tests.
- **Study card — Wallace and colleagues (2024, arXiv 2404.13208)**
  - **Design:** models were trained to give higher priority to system instructions than to user or tool content.
  - **Finding:** the training improved resistance to prompt injection in the authors' evaluations.

**Figure 4.** How instructions reach a model from several sources, and where gates stop a consequential action.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    U["User input"]
    W["Web page or email content"]
    D["Retrieved document"]
    TO["Tool output"]
    M["Model reads all of it as text"]
    X["Instruction followed in error"]
    G["Gates and least privilege"]
    S["Consequential action blocked"]
    OK["Action taken after approval"]

    U --> M
    W --> M
    D --> M
    TO --> M
    M --> X
    X --> G
    G --> S
    G --> OK

    class M core
    class U,W,D,TO key
    class X caution
    class G key
    class S good
    class OK detail
```

> **Watch out:** the defences above reduce risk; they do not remove it. A preprint by Nasr and colleagues (2025), "The Attacker Moves Second", reported that adaptive attacks defeated most of the defences it tested, so testing must include attacks designed against the defence itself.

### Images as inputs

> **Definition — Multimodal prompting:** a technique in which the prompt includes images, alongside or instead of text, and the model answers from both.

- **Study card — Liu and colleagues (2023, arXiv 2304.08485; the LLaVA model)**
  - **Finding:** a model that connects a vision encoder to a language model can follow visual instructions.
- **Study card — Yue and colleagues (2023, arXiv 2311.16502; MMMU benchmark)**
  - **Finding:** questions drawn from university-level subjects, combining text and images, were hard for the models tested at the time.
- **Study card — Tong and colleagues (2024, CVPR 2024; arXiv 2401.06209)**
  - **Finding:** models often failed on visual questions that look simple to people, where paired images differ only in small details.

> **Example (illustrative):** a property surveyor asks which of two photographs shows a crack in a wall. A model may answer correctly for a familiar photo and fail for an unfamiliar one that differs only in lighting.

---

## Evidence and the Research Frontier

### Tiers of evidence

Advanced techniques are described in papers, demonstrations and vendor material, which differ in how much they can show. A demonstration shows that a technique can work once. A fixed test set with written criteria compares variants on the same inputs. Held-out and adaptive tests show whether gains survive new inputs and deliberate attacks. Monitoring shows whether results hold as inputs and models change.

**Figure 5.** Tiers of evidence for a prompting technique, from a single output to monitored use (schematic).

![Figure 5. Tiers of evidence for a prompting technique, from a single output to monitored use (schematic)](fig-K-evidence-tiers.svg)

### What is moving quickly

- **Reasoning models.** Some models are trained to reason before they answer. OpenAI (September 2024) described this approach in "Learning to Reason with LLMs".
  - Meincke and colleagues (June 2025), in "Prompting Science Report 2", reported that explicit chain-of-thought instructions added little for such models while adding time and tokens.
- **Long contexts.** Agarwal and colleagues (2024, NeurIPS 2024) studied many-shot in-context learning, in which very many examples fill a long context window.
- **Automatic search over prompts.** Methods such as OPRO and DSPy treat the prompt as something to be optimised against a score on examples. The search is only as good as the evaluation behind it.

> **Watch out:** a technique that works on one generation of models may be unnecessary or harmful on the next. Retest after every model change.

---

## Case Study (illustrative): A Claims Team Adopts Advanced Techniques

- **Situation:** a regional motor insurer's claims team, with about thirty handlers, uses a model to draft coverage explanations for customers.
- **Problem:**
  - Explanations sometimes cited policy terms that did not exist.
  - Handlers who asked for reasoning accepted it as proof of accuracy.
  - A claim document with an embedded instruction once changed a draft.
- **Diagnosis:**
  - No fixed test set existed, so no one could tell whether a change had helped.
  - The reasoning was treated as evidence rather than as a claim to check.
  - Document text reached the model with the same authority as the team's own instructions.
- **Actions:**
  1. Ran each prompt several times on a fixed set of past claims and recorded the spread of answers.
  2. Kept written reasoning for explanations, but checked each cited clause against the policy text by a tool call.
  3. Marked customer documents as untrusted content and tested the prompt against documents containing embedded instructions.
  4. Required a person to approve any draft before it was sent, and any payment decision was kept outside the model.
- **Result (illustrative):** explanations cited nonexistent terms less often in the test set, and the embedded-instruction test caught a failure that had previously passed unnoticed.
- **Side effects / caveats:** the clause check added latency, and the fixed test set reflected past claims, so new product types needed new tests.
- **Lesson:** the techniques are useful only together with the tests and gates that show whether they work.

**Figure 6.** The order in which the team added each technique, with a test at each step.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    A["Baseline: one prompt for all claims"]
    B["Repeated runs on a fixed set"]
    C["Reasoning kept for explanations"]
    D["Clause check by tool lookup"]
    E["Embedded-instruction test"]
    F["Person approves every draft"]
    G["Decision kept outside the model"]

    A ==> B ==> C ==> D ==> E ==> F ==> G

    class A detail
    class B key
    class C accent
    class D key
    class E accent
    class F good
    class G core
```

---

## Worked Example (illustrative): Checking an Invoice Total

A supplier invoice lists three lines of 480, 360 and 215 currency units, followed by a 10 per cent discount on the whole amount.

1. **Ask for steps.** The model adds the lines, giving 1,055, and applies 10 per cent, giving 105.50 as the discount.
2. **Check the arithmetic outside the model.** A calculation tool confirms that 1,055 less 105.50 is 949.50.
3. **Compare the candidates.** Three sampled answers agree on 949.50, so the vote is unanimous, but the check in step 2 is the reason to trust it.
4. **Record the result.** The total, the steps and the tool output are stored together.

> **Watch out:** three agreeing answers from the same model are not three independent checks. Here the external calculation carried the evidence.

---

## Open Questions

- **Do written reasoning steps reflect how an answer was reached?**
  - Faithfulness studies suggest they often do not. Methods for checking them are still developing.
- **Will advanced techniques remain necessary as models improve?**
  - Some steps may move into model training. The balance is uncertain and varies by task.
- **How should adversarial defences be tested?**
  - A defence tested only against known attacks may fail against adaptive ones, and evaluation methods for this are immature.
- **Can a model's self-assessment be trusted without external evidence?**
  - Evidence so far suggests it is unreliable when no external anchor is available.
- **Who is accountable when an agent's action follows from instructions it read in a document?**
  - Responsibility is spread across the person, the organisation and the tool provider, and standards are still forming.

---

## Summary

- **Advanced prompt engineering techniques** change the structure of the work around a model: more reasoning, more samples, external actions, self-checks and defences.
- Each technique trades something: time and cost for reasoning, control for autonomy, safety for convenience.
- **Chain-of-thought** can help on multi-step tasks, but its written steps are not guaranteed to be faithful.
- **Tree-of-thought** search and **self-consistency** spend more compute to explore or vote among answers; both depend on how candidates are evaluated and compared.
- **ReAct** and **tool-augmented prompting** ground answers in observations, and the quality of observations limits the result.
- **Agentic prompting** depends on controls: budgets, permissions and approval gates.
- **Socratic** and **metacognitive** prompts can surface assumptions and confidence, but both need external checks.
- **Constitutional** prompting makes criteria explicit, and self-critique helps only when the critique can access something checkable.
- **Adversarial robustness** requires treating outside content as untrusted and testing against adaptive attacks.
- **Multimodal** prompting inherits the visual limits of models, so questions about fine detail need checking.
- Evidence ranges from single demonstrations to monitored use; claims about reliability need the higher tiers.
- Re-test after every model change, because a technique that helped on one model may be unnecessary on the next.

---

## Self-Check

1. Define an advanced prompt engineering technique and explain why "advanced" does not mean "better".
2. Name the three things an advanced technique can add, and the cost of each.
3. Why is a written chain of reasoning not, on its own, evidence that an answer is correct?
4. Explain how self-consistency reaches an answer, and why agreement is not proof.
5. Describe the Game of 24 result for tree-of-thought prompting and the main weakness the approach carries.
6. Why does a tool returning a result not guarantee that the final answer is correct?
7. What are the observation and action steps in ReAct, and why does a fabricated observation matter?
8. List the controls that make an agent loop safer than the wording of its instructions alone.
9. Why might a leading Socratic question be worse than no question?
10. A model says it is 90 per cent sure of an answer. What would you need before relying on that statement?
11. Explain why self-critique against a principle helps in some settings and fails in others.
12. Describe the threat paths through which an instruction can reach a model in a claims workflow.
13. Why can a model answer a question about a photograph correctly and still fail on a near-identical image?
14. A team reports that a new technique improved results on its own five examples. Which evidence tier does this represent, and what would you require before accepting the claim?

### Answer Key

1. An advanced technique changes the structure of the work around the model, such as adding reasoning, sampling, tool calls, self-checks or defences. "Advanced" describes complexity; a technique is worth using only where a simpler one has been tested and has failed, since each addition adds cost and failure points.
2. More work per answer, which costs time and tokens and requires choosing among candidates; access to things the model does not hold, which makes external results inputs that must be handled safely; and control over behaviour, whose controls are only as good as the criteria and tests behind them.
3. The steps may be a plausible reconstruction rather than a record of the process. Turpin and colleagues (2023) reported that a biasing feature could change answers without being mentioned in the explanation, so the steps are a claim to check.
4. The technique samples several independent reasoning paths and selects the most frequent final answer. Agreement is a useful signal, but many paths can share the same error, so it is not proof.
5. With GPT-4, standard chain-of-thought solved 4% of Game of 24 tasks and the tree search solved 74%. The main weakness is that the model's own evaluation of partial solutions decides which branches survive, and that evaluation can be wrong.
6. The tool may be given wrong inputs, return an error or return a result that does not answer the question. The result must be checked against the source and its inputs validated.
7. In ReAct, the model writes a thought, names an action such as a search, and receives an observation. A fabricated observation is evidence the model never received, so the later reasoning rests on nothing.
8. Permissions that limit which actions are available, budgets for steps and cost, stopping rules, and approval gates before consequential actions, all enforced outside the model.
9. A leading question steers the answer toward agreement and produces apparent support for a conclusion that was never tested. Questions are worth asking only if their answers can change the conclusion.
10. Evidence that the confidence statement is calibrated: the stated confidence should match the observed accuracy across many cases with known outcomes. Xiong and colleagues (2024) reported that verbalised confidence tended to be overconfident.
11. Self-critique works when the critique can check something external to the model, such as a source document, a test or an executable rule. Without an external anchor, intrinsic self-correction generally did not improve reasoning in Huang and colleagues' (2024) study.
12. An instruction can arrive through the user's input, a web page or email the model reads, a retrieved document, or a tool's output. The model reads all of it as text, so the boundary between data and instruction must be enforced by the system.
13. Visual models convert images into internal representations that can lose fine detail or be confused by look-alike features, so a familiar image can succeed while a near-identical one fails. Tong and colleagues (2024) reported such failures on simple-looking visual questions.
14. It is a single demonstration on a small set of examples, which is the lowest tier and cannot show that the gain generalises. Before accepting the claim, one would require a fixed test set with written criteria, a comparison against a baseline on the same inputs, and new inputs or adaptive tests.

---

## Glossary

| Term | Meaning |
|---|---|
| Adversarial robustness | Keeping trusted instructions in control when untrusted content or an attack tries to change behaviour. |
| Agentic prompting | Working towards a goal through repeated observe, decide and act steps under external controls. |
| Calibration | Agreement between stated confidence and observed accuracy. |
| Chain-of-thought | Prompting for intermediate reasoning steps before a final answer. |
| Constitutional prompting | Self-critique and revision against a written set of named principles. |
| Elenchus | A Socratic method of testing a claim for consistency with the claimant's other commitments. |
| Gate | A checkpoint outside the model that must approve an action before it runs. |
| Instruction hierarchy | Giving system instructions higher priority than user or tool content. |
| Metacognition | Knowledge of one's own thinking together with its monitoring and control. |
| Multimodal prompting | Prompting with images alongside or instead of text. |
| Observation | The result returned to a model after an action, treated as data. |
| ReAct prompting | Alternating written reasoning, named actions and returned observations. |
| Self-consistency | Sampling several reasoning paths and choosing the most frequent answer. |
| Socratic prompting | Leading a model through questions that test the assumptions behind an answer. |
| Spotlighting | Marking untrusted input so that its origin is signalled to the model. |
| Tool-augmented prompting | Model-proposed tool calls that an application validates, executes and returns. |
| Tree-of-thought prompting | Generating, evaluating and backtracking over candidate partial solutions. |
