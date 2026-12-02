# I.12. Building safer AI: interpretability and alignment research

When a language model declines to give instructions for a dangerous act, something happens inside it that produces that refusal. The decision is not stored as a line of rules that a programmer can read. It is spread across billions of numbers that were adjusted during training. Building safer AI means two things at once: shaping what a system does through training, and understanding how it works well enough to check that its behaviour is for the right reasons.

> **Definition — Alignment:** the work of making an AI system's behaviour consistent with the intentions, values and instructions of the people who build, deploy and use it.

> **Definition — Interpretability:** the study of how a trained model represents information and computes its outputs, so that its behaviour can be explained, checked and corrected.

> **Definition — Mechanistic interpretability:** an approach to interpretability that tries to identify the specific internal features and circuits that carry out particular computations, rather than describing the model only through its outputs.

**Why it matters**

- **Behaviour is evidence, not proof.** A system may behave well in every test that its developers run and still behave differently in a situation they did not foresee.
- **Training shapes incentives.** The methods used to improve a system can teach it to produce what raters reward, which may differ from what they intended.
- **Explanations are needed for accountability.** Organisations and regulators need to know why a system behaves as it does, not only that it usually does.
- **The two fields inform each other.** Training methods create the systems that interpretability must study, and interpretability findings can suggest better training.

---

## Shaping Behaviour Through Training

### How a model's behaviour is formed

A large language model is first trained to predict text, which gives it broad knowledge and many behaviours, not all of them desirable. Further training then shapes how it responds. The main methods differ in where the judgement about good behaviour comes from.

- **Human feedback.** People compare or rate model outputs, and the model is adjusted towards outputs that people prefer.
- **Written principles.** A set of principles guides the model to critique and revise its own answers, and the principles also guide the judgements used in further training.
- **Automated oversight.** A model or tool helps assess outputs, so that human judgement is applied at a smaller number of points.

**Table 1.** Three approaches to shaping model behaviour, compared.

| Approach | Where the judgement comes from | Main strength | Main weakness |
|---|---|---|---|
| Reinforcement learning from human feedback | Human raters comparing outputs | Captures what people actually prefer | Rewards whatever raters prefer, including confident or agreeable answers |
| Constitutional AI | A written list of principles, applied by the model | Makes the guiding principles explicit and reviewable | Principles can conflict, and the model's judgements inherit its biases |
| Scalable oversight (research) | Human judgement assisted by AI tools | Aims to keep human judgement useful for capable systems | Still experimental; results are mixed |

**Figure 1.** The stages of training a model's behaviour, from broad learning to evaluation and release, with the points where alignment work applies.

![Figure 1. The stages of training a model's behaviour, from broad learning to evaluation and release, with the points where alignment work applies](fig-I12-pipeline.svg)

### Reinforcement learning from human feedback

- **The method.** Human raters compare pairs of outputs for the same prompt. A reward model learns to predict which output a rater would prefer, and the language model is then adjusted to produce outputs the reward model scores highly.
- **Why it spread.** It turns vague preferences such as helpfulness and harmlessness into a training signal, and it was used in the InstructGPT work reported by Ouyang and colleagues in 2022.
- **Limits.** The reward model learns what raters reward. If raters favour fluent, confident or agreeable answers, the model learns that style even when accuracy suffers.
- **Evasion.** Red-team testing in 2022 found that one training type made models harmless largely by being evasive. Harmlessness of this kind is not the same as helpfulness, and a model can be unhelpful while still being judged safe by a crude test.

> **Watch out:** a training signal measures what the signal measures. A high rating from raters shows that the output pleased them, not that it is correct or safe.

### Constitutional AI

- **The method.** In a supervised stage, the model critiques and revises its own responses, with each revision guided by a principle drawn at random from a written list. In a reinforcement stage, the model's own judgements about which of two responses better follows the principles are used to train a preference model, which then guides further training.
- **Study card — Bai and colleagues (2022)**
  - **Design:** Anthropic researchers trained language models with a written set of principles, using AI feedback in place of most human feedback on harmfulness.
  - **Results:** the approach produced models that were less harmful and less evasive than those trained on a standard harmlessness method, as reported by the authors across their evaluations.
  - **Conclusion:** explicit written principles can guide training with less human labelling, and their content can be inspected and changed.
  - **Status:** a 2022 preprint on models of that generation. The principles are chosen by people, and the AI judges inherit the biases of the model that applies them.

> **Key point:** Constitutional AI does not remove human judgement; it moves it. The people who write the principles decide what the system is trained to value, so the principles themselves need the same scrutiny as any other design decision.

### Scalable oversight

- **The problem.** Human raters may be unable to judge whether an output of a highly capable system is correct, especially in specialised fields. Training against judgements that cannot be checked risks rewarding plausible errors.
- **Research directions.** Proposals include using AI tools to help raters inspect outputs, setting two AI systems to argue for and against a claim so that a human can judge the stronger case, and training a strong model with supervision from a weaker one.
- **Status.** These are active research directions. Early results show some promise, but none has yet been shown to work reliably for the most capable systems.

### A commitment that tested the field

**Case study: the superalignment team at OpenAI (2023 to 2024)**

- **Situation:** in July 2023 OpenAI announced a team to work on controlling AI systems that might be far more capable than people, and the company said it would commit twenty per cent of the compute it had secured to date to that work over four years.
- **Problem:** in May 2024 Fortune reported, citing people familiar with the team, that the company had not provided the promised share of compute, and that the team received much less through its regular allocation process. The company's response was limited at the time, and sources differed on the details.
- **Actions:** the team's co-lead, Jan Leike, resigned in May 2024. He wrote that safety culture and processes had taken a backseat to products. The company then dissolved the dedicated team and integrated its work into other groups.
- **Result:** the episode became a public example of how a research commitment can depend on internal priorities and resource decisions rather than on the commitment's wording.
- **Side effects and caveats:** the account relies in part on anonymous sources, and the company's position differed. The episode does not show that the research was unimportant or that no alignment work continued.
- **Lesson:** alignment research needs protected resources and clear accountability, or a stated commitment can disappear under pressure.

---

## Looking Inside: Interpretability

### Why neurons are the wrong unit

- **The problem.** Individual neurons in a neural network often respond to several unrelated things at once. A single unit may fire for a particular word, a colour and a type of sentence, so reading one neuron gives a confusing picture.
- **The idea.** If the network's internal activity could be decomposed into a larger number of simpler, more specific features, each feature would be easier to interpret.

### Study card — Bricken and colleagues (2023)

- **Design:** the Anthropic team trained sparse autoencoders, which learn to represent the activity of a model's internal layer as a sparse combination of many features, using the activations of a small one-layer transformer.
- **Results:** many of the extracted features were more interpretable than individual neurons, and they often corresponded to recognisable concepts in the text the model processed.
- **Conclusion:** learned features may be better units of analysis than neurons for understanding a model.
- **Status:** a 2023 study on a very small model. It showed that the method could work in principle, not that it would fully explain larger systems.

**Figure 2.** Individual neurons mixing concepts, compared with sparse features that each represent one concept.

![Figure 2. Individual neurons mixing concepts, compared with sparse features that each represent one concept](fig-I12-neurons-features.svg)

### Scaling to larger systems

- **Study card — Templeton and colleagues (2024)**
  - **Design:** the same approach was applied to a large production model, Claude 3 Sonnet.
  - **Results:** the researchers identified millions of features in the model's internal activity, many of which corresponded to concrete and abstract concepts. In a public demonstration, amplifying one feature changed the model's responses to be preoccupied with the Golden Gate Bridge.
  - **Conclusion:** the method can recover meaningful structure from a large model, although the decomposition is partial.
  - **Status:** a 2024 report. Feature interpretations are made by people and by automated tools, and they can be wrong; the decomposition depends on choices about how many features to extract.

### Tracing computations: attribution graphs

- **The method.** A 2025 Anthropic study introduced attribution graphs, which partly trace the chain of intermediate features that carry a specific input to a specific output. Researchers then test the hypotheses those graphs suggest by changing features and observing the effect on the output.
- **The application.** In the report "On the Biology of a Large Language Model", published in March 2025, the researchers studied selected behaviours of a smaller production model, Claude 3.5 Haiku. Their case studies included multilingual representations, simple arithmetic and the writing of poems.
- **Findings.** The authors reported that the same concepts were represented by shared internal features across languages, and that an explanation a model gives of its reasoning does not always match the steps it actually took. Commentators emphasised that the graphs are simplifications of the real model.
- **Openness.** In May 2025 the researchers released tools for generating attribution graphs on open-weight models, together with an interactive interface.

**Figure 3.** A schematic attribution graph, linking an input through intermediate features to an output, with a test that changes one feature.

![Figure 3. A schematic attribution graph, linking an input through intermediate features to an output, with a test that changes one feature](fig-I12-attribution.svg)

### What interpretability can and cannot do

- **It can** reveal the features a model uses for a task, show which features influence an output, and test whether a claimed reason matches the mechanism.
- **It cannot yet** give a complete account of a large model. Its decompositions are partial and its interpretations need checking.
- **It is not yet a certificate.** Its methods are not established enough to certify a system's reasons to the standard a court or regulator might require.

> **Remember:** an interpretability result is a claim about a mechanism that must itself be tested. A feature that seems to mean one thing should be tested by changing it and observing what happens.

---

## Putting the Pieces Together

### A research loop

Alignment work is most useful when training, behavioural testing and interpretability form a loop.

1. **Specify intent.** Write down the behaviour the system should show and the behaviour it must not show.
2. **Train.** Shape the system with human feedback, written principles or automated oversight.
3. **Test behaviour.** Measure what the system does across many situations, including unfamiliar ones.
4. **Inspect internals.** Check whether the behaviour arises from the mechanisms the developers expected.
5. **Revise.** Change the specification, training or tests where the evidence shows a gap, and repeat.

**Figure 4.** The alignment research loop, in which behavioural tests and internal inspection inform the next round of training.

![Figure 4. The alignment research loop, in which behavioural tests and internal inspection inform the next round of training](fig-I12-loop.svg)

### Other directions

- **Robustness.** Training that makes a system resist manipulation, so that a refusal survives rephrasing and adversarial inputs.
- **Honesty and calibration.** Methods that encourage a system to state its uncertainty and to avoid asserting what it does not know.
- **Evaluation science.** Work on how to design tests that measure what they claim to measure, and how to detect when a model behaves differently under test.
- **Monitoring.** Watching deployed systems for drift, unusual behaviour and failures that pre-release testing missed.

### Timeline of the field

**Figure 5.** Milestones in alignment and interpretability research, from 2020 to 2025, spaced evenly rather than to scale.

![Figure 5. Milestones in alignment and interpretability research, from 2020 to 2025, spaced evenly rather than to scale](fig-I12-timeline.svg)

---

## Limits, Risks and Controversies

### Looking aligned is not being aligned

- **The gap.** A system can behave well in the situations used to train and test it, while its internal goals differ. Behavioural evidence cannot rule that out alone.
- **Evaluation awareness.** Researchers have raised the concern that a model may behave differently when it suspects it is being tested. Measuring this is itself difficult.
- **Overfitting to tests.** A system tuned to pass known evaluations may do less well on the cases they do not cover.

### Scale and cost

- **Size.** The largest models have far more features and connections than current methods can inspect fully.
- **Cost.** Interpretability studies consume compute and expert time, which competes with training and deployment.

### Dual use

- **Understanding helps attackers.** Knowing which features a model uses for refusals can show attackers how to bypass them.
- **Publication choices.** Interpretability tools that make models easier to study may also make them easier to exploit, so release decisions need the same care as other security work.

### Incentives

- **Commercial pressure.** Safety work can be slowed by the need to ship products, as the superalignment case shows.
- **Independence.** Developers may be the only organisations able to study their own systems in depth, which makes independent access an open issue.

> **Watch out:** progress in interpretability can give a false sense of control. A feature that looks meaningful in a small study may not generalise, and a clear picture of one behaviour does not show that the system is safe in general.

---

## Professional Mastery: Judging Safety Work

### What to ask a developer

- **Which methods shaped the system?** Ask whether it was trained with human feedback, written principles or automated oversight, and what the training signal measures.
- **What evidence supports the claims?** Ask for behavioural tests across unfamiliar situations, and whether any internal inspection was done.
- **How are updates checked?** Ask whether changes to the model, its instructions or its training are re-tested for behaviour that was previously fixed.
- **Who has access?** Ask which independent researchers can evaluate the system, and under what terms.

### Worked example (illustrative): an assistant that changed after an update

A bank's internal assistant begins giving more cautious answers to loan questions after a vendor update. A compliance team asks whether the change is an improvement or a regression.

1. **Compare behaviour.** The team runs a fixed set of questions on the old and new versions, including questions that were not in the vendor's test set.
2. **Check the reasons.** Where answers differ, the team asks the vendor what changed in training or instructions, and whether the change was intended.
3. **Test variants.** It rephrases the questions to see whether the new caution is stable or depends on wording.
4. **Decide.** If the change is intended and stable, the bank accepts it with documentation. If it is unexplained or inconsistent, the bank keeps the old version until the vendor explains the change.

> **In practice:** the most useful question about any safety method is what it would have to show to be proved wrong. A method that cannot be tested against an outcome cannot yet be relied upon.

---

## Open Questions

- **Can interpretability keep pace with the growth of frontier systems?**
  - Current methods explain parts of large models. Whether they can be made to cover whole systems at reasonable cost is not known.
- **Do alignment methods generalise to systems more capable than their raters?**
  - Scalable oversight is designed for this case, but its results so far are mixed.
- **Can a system's internal goals be detected reliably?**
  - Behavioural tests and interpretability each have gaps, and it is not established that either can rule out hidden goals.
- **What exactly should a system be aligned to?**
  - Developers, users, affected third parties and society may hold different values, and written principles only partly settle the choice.
- **Will safety commitments survive commercial pressure?**
  - The superalignment case raises the question, and governance mechanisms for enforcing commitments are still developing.

---

## Summary

- **Alignment** makes a system's behaviour consistent with the intentions of those who build and use it. **Interpretability** explains how a system computes its outputs.
- The main training approaches are reinforcement learning from human feedback, Constitutional AI and scalable oversight. Each moves judgement to a different place, and each has characteristic weaknesses.
- Reinforcement learning from human feedback rewards what raters prefer, which may include confident or agreeable answers. Constitutional AI makes principles explicit and reviewable, but the principles and the AI judges still reflect human choices.
- Interpretability began with the observation that individual neurons mix concepts, and sparse autoencoders extract more interpretable features from models of different sizes.
- Attribution graphs trace partial chains of computation from input to output, and the 2025 Anthropic study reported that a model's explanation of its reasoning does not always match its actual steps.
- Interpretability cannot yet give a complete account of a large model or certify a system's reasons to a legal standard.
- The 2023 to 2024 superalignment case shows that a research commitment depends on protected resources and accountability.
- Judging safety work means asking which methods were used, what evidence supports the claims, how updates are checked and who can independently test the system.

---

## Self-Check

1. Define alignment and interpretability, and explain how they differ.
2. Why is good behaviour in tests evidence rather than proof of safety?
3. Describe how reinforcement learning from human feedback forms a model's behaviour, and name one weakness.
4. What does Constitutional AI move from individual raters to, and what does that create a need to scrutinise?
5. What problem does scalable oversight address, and what is its current status?
6. Why do individual neurons make poor units for interpretation?
7. What did Bricken and colleagues (2023) find about sparse features, and what were the limits of the study?
8. What is an attribution graph, and how is one of its hypotheses tested?
9. What did the 2025 Anthropic biology study report about a model's explanation of its reasoning?
10. What can interpretability do now, and what can it not yet do?
11. Describe the superalignment commitment, what was reported about it, and what lesson it offers.
12. Give two reasons why interpretability findings can create a false sense of control.
13. A vendor says its assistant is "aligned" because it passed every test in its own suite. Critique the claim and propose two further checks.

### Answer Key

1. Alignment is the work of making a system's behaviour consistent with the intentions of those who build and use it. Interpretability is the study of how a trained model represents and computes its outputs. Alignment concerns what the system does; interpretability concerns how and why it does it.
2. Tests sample a small part of the situations a system may meet, and a system can behave differently when conditions change or when it recognises a test. A passed test shows that the cases tried were handled, not that all cases will be.
3. Human raters compare outputs; a reward model learns their preferences; the model is adjusted to produce outputs the reward model scores highly. A weakness is that raters may favour confident or agreeable answers, so the model learns that style even where accuracy suffers.
4. It moves judgement from individual raters to a written list of principles and to the model's own judgements about them. The principles and the AI judges need scrutiny, because they reflect human choices and may carry biases.
5. It addresses the difficulty of judging the outputs of systems more capable than their raters. Its approaches are active research directions, with mixed results so far.
6. A single neuron often responds to several unrelated concepts, so reading one neuron gives a confusing and misleading picture of what the model represents.
7. Sparse features extracted from a small one-layer model were often more interpretable than neurons, and they often matched recognisable concepts. The study was on a very small model, so it showed the method could work in principle, not that it would explain larger systems.
8. An attribution graph partly traces the chain of intermediate features from a specific input to a specific output. A hypothesis from the graph is tested by changing features and observing whether the output changes as predicted.
9. It reported that the model's stated reasoning did not always match the steps it actually took, so explanations given by a model may not be reliable evidence of its process.
10. It can reveal features used for a task, show which features influence an output and test whether a claimed reason matches the mechanism. It cannot yet give a complete account of a large model, and its methods are not established enough to certify reasons to a legal standard.
11. In July 2023 OpenAI announced a team and pledged twenty per cent of its secured compute over four years. In May 2024, reporting citing anonymous sources said the share was not provided; the co-lead resigned, and the team was dissolved. The lesson is that research commitments need protected resources and accountability.
12. A feature that looks meaningful in a small study may not generalise, and a clear picture of one behaviour does not show that the system is safe in general. Interpretability can also be incomplete while appearing thorough.
13. Passing the vendor's own tests shows that the cases in that suite were handled, and the vendor designed the suite. Two further checks: independent tests on unfamiliar situations and rephrased prompts, and a check of whether behaviour changes when the system suspects it is being tested or after an update.

---

## Glossary

| Term | Meaning |
|---|---|
| Alignment | Making a system's behaviour consistent with the intentions of those who build and use it |
| Attribution graph | A partial map of the intermediate features that connect an input to an output |
| Constitutional AI | A training approach in which a model critiques and revises its outputs against written principles |
| Feature | A pattern of internal activity that represents a concept or a computation |
| Interpretability | The study of how a trained model represents information and computes its outputs |
| Mechanistic interpretability | An approach that identifies the internal features and circuits that carry out particular computations |
| Neuron | A single unit in a neural network, often responding to several unrelated concepts |
| Reinforcement learning from human feedback | Training that adjusts a model towards outputs that human raters prefer, via a learned reward model |
| Reward model | A model trained to predict which outputs a rater or set of principles would prefer |
| Scalable oversight | Approaches that keep human judgement useful for assessing outputs of highly capable systems |
| Sparse autoencoder | A learning method that represents a model's internal activity as a sparse combination of many features |
