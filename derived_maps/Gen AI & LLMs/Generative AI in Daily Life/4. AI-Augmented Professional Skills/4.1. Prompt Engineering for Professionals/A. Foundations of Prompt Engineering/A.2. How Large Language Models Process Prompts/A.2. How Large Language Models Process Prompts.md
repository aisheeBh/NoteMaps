# A.2. How Large Language Models Process Prompts

A paralegal pastes a tenancy agreement into a chat tool and asks for the notice periods. The reply is confident and well formatted. It also quotes a notice period that appears nowhere in the agreement. The paralegal did not ask the tool to invent anything, and the tool did not look up a database. It produced the words that were most likely to follow the text it had been given. Understanding that one mechanism explains most of what goes right and wrong with prompts.

> **Definition — Language model:** a system that produces text by estimating which piece of text is most likely to come next, given the text it has been shown.

> **Definition — Token:** a unit of text, often part of a word, that the model reads and produces. Common words are usually one token; rare words, numbers, names and code are often split into several.

**Why it matters**

- The prompt is the only input the model conditions on in a request. Everything it knows about your task arrives as text inside the request.
- A model is a predictor, not a retriever. A prompt changes which continuations are likely; it does not open a file that holds the answer.
- Many common failures, including fluent invented detail, sensitivity to small changes in wording and loss of material placed in the wrong part of a request, follow directly from this design.
- Limits such as context length, cost and cut-off dates are properties of the same machinery and must be planned for.

---

## From Text to Tokens

### Splitting text into units

- Before any prediction, the text is broken into tokens by a fixed procedure called a **tokeniser**.
- The units are learned from data. Common fragments of text become single tokens; uncommon strings are split.
- **Study card — Sennrich, Haddow and Birch (2016), "Neural Machine Translation of Rare Words with Subword Units" (ACL 2016)**
  - **Problem:** neural translation systems had fixed vocabularies, so rare or unseen words could not be handled.
  - **Method:** words were segmented into subword units using a compression method called byte pair encoding, which repeatedly merges the most frequent pairs of symbols.
  - **Finding:** subword segmentation improved translation over a dictionary back-off method on two English translation tasks.
  - **Significance:** splitting text into pieces, rather than whole words, became a standard way of letting a model handle any string. Many modern tokenisers descend from this idea.

> **Example:** the word "unbelievably" may be one token in a common context and three or four in another. The model never sees whole words in the way a person does.

### What a token count means in practice

- OpenAI's published guidance for English gives a rough rule of thumb: about 100 tokens correspond to about 75 words, and one token to about four characters.
- The rule is an estimate. Sentence length, technical vocabulary, code and other languages change the ratio, so exact counts require the tokeniser of the model in use.
- Token counts drive three things a professional cares about: how much material fits in one request, what a request costs, and how long a response takes to produce.

> **Watch out:** a request that looks short in words can be long in tokens. Pasted tables, logs, code and identifiers are often token-heavy.

---

## How the Model Chooses the Next Token

### Prediction one step at a time

- A model produces its output one token at a time. After each token is chosen, it is appended to the text, and the model predicts the next one.
- For each step, the model assigns a probability to every token in its vocabulary. The next token is chosen from that distribution.
- The prompt and every token generated so far form the **context** on which each prediction depends.

**Figure 1.** The generation cycle: the prompt and output so far form the context, and each step adds one token.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    C["Context<br/>prompt plus output so far"]
    T["Tokenise into units"]
    P["Compute a probability<br/>for every possible next token"]
    S["Choose one token<br/>by the sampling setting"]
    O["Append it to the context"]
    E{"Stop condition reached?"}
    R["Return the completed output"]

    C ==> T ==> P ==> S ==> O ==> E
    E -- "no" --> C
    E -- "yes" --> R

    class C core
    class T,P key
    class S accent
    class O detail
    class R good
    class E key
```

### What the probabilities encode

- The distribution reflects patterns in the training text and in the adjustments made afterwards. It does not check the answer against the world.
- A plausible continuation can therefore be more probable than a correct one. A fluent but wrong citation is simply a continuation the model has learned to produce.
- A prompt shifts the distribution. Naming a task, showing an example or stating a format makes some continuations more likely and others less likely.

> **Key point:** prompting does not transfer facts into the model. It changes the probabilities of what the model writes next, and only the source text the prompt supplies can ground a claim.

---

## The Architecture Behind the Prediction

### Attention lets every token consult the others

- Modern language models are built on the **transformer**, introduced by Vaswani and colleagues at NeurIPS 2017.
- The paper proposed an architecture based solely on attention, dropping recurrence and convolution as the main way of relating parts of a sequence.
- **Attention** lets each position in the text weigh how much to draw on every other position when building its representation.

> **Definition — Attention:** a mechanism that computes, for each position, a weighted combination of the other positions in the sequence, so that the representation of a word can depend on words far away in the text.

- The practical consequence is that the model reads the whole context together. An instruction, a document and an example are combined in one pass, and their relative positions affect how they are used.
- The model has no separate store for "the instruction" and "the document". Clear labelling and ordering help a reader; they help a model in the same way, though how much they help varies.

### Training in stages

- **Pretraining** — the model learns to predict text from very large collections of written material. This builds broad language ability and a great deal of incidental knowledge.
- **Instruction tuning** — the model is further trained on examples of instructions and good responses, so that it follows requests rather than merely continuing text.
- **Feedback tuning** — human raters compare outputs, and the model is adjusted toward responses people prefer.

**Figure 2.** The three training stages and what each adds to the model's behaviour.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000

    P1["Pretraining<br/>predict text from large collections"]
    P2["Instruction tuning<br/>learn to follow requests"]
    P3["Feedback tuning<br/>prefer responses people rate highly"]
    B["Model used in a request<br/>conditions on the prompt"]

    P1 ==> P2 ==> P3 ==> B

    class P1 detail
    class P2 key
    class P3 key
    class B good
```

**Study card — Ouyang and colleagues (2022), "Training Language Models to Follow Instructions with Human Feedback" (NeurIPS 2022)**

- **Design:** GPT-3 was fine-tuned on examples written by people, a reward model was trained on human rankings of outputs, and reinforcement learning was then applied to that reward model.
- **Finding:** human raters preferred outputs of a much smaller model of this kind over outputs of the 175-billion-parameter GPT-3 base model.
- **Significance:** much of how a modern model responds to a request depends on this additional training, not only on the pretraining.
- **Caveat:** the authors reported remaining limitations, including outputs that were still untruthful or unsafe in some cases.

**Study card — Wei and colleagues (2022), "Finetuned Language Models are Zero-Shot Learners" (ICLR 2022)**

- **Design:** a large pretrained model was fine-tuned on more than sixty datasets, each rewritten as a natural-language instruction.
- **Finding:** the resulting model performed better than the base model on task types it had not been trained on, and it outperformed zero-shot GPT-3 (175 billion parameters) on most of the datasets evaluated.
- **Significance:** training on instructions made zero-shot prompting far more dependable. This is why a plain instruction often works without examples.

> **Definition — Instruction tuning:** further training on examples of instructions paired with appropriate responses, so that a model learns to follow requests in general.

---

## The Context Window

> **Definition — Context window:** the maximum amount of text, measured in tokens, that a model can take into account for one request, including the prompt and the output being produced.

- Everything the model can use must fit inside the window. Text outside it is not seen at all.
- Limits differ between models and change over time. A professional plans for the limit in use rather than for an assumed one.
- A longer window does not guarantee that all of its content is used equally well. Whether material is placed near the start, near the end or in the middle of the context is itself a design choice.
- Output also occupies the window. A long answer leaves less room for the material it must draw on.

**Figure 3.** A context window shown as a fixed-length strip that holds the prompt and the output being generated (schematic).

![Figure 3. A context window shown as a fixed-length strip that holds the prompt and the output being generated (schematic)](fig-A2-context-window.svg)

---

## Knowledge, Cut-Off and Memory

### What a model knows

- A model's knowledge comes from its training data, which ends at a training cut-off.
- Information after the cut-off, and information that was rare or absent in the training data, is not reliably available. It must be supplied in the prompt.
- Knowledge in a model is distributed across its parameters and cannot be inspected as a list of facts. This is why a model can state a fact confidently without any way for the reader to see where it came from.

### What a model remembers between requests

- Within one request, the model conditions only on the text in its context.
- Any memory across requests is provided by the surrounding system, which decides what text is passed back in. The model's prediction does not change because a previous request existed, unless that earlier text is included.
- A professional therefore asks where a tool's memory lives and what it includes, rather than assuming that the model remembers the last conversation.

> **Watch out:** a model that answers consistently with an earlier discussion may be using text that the system placed in the new request, not anything it has retained. The source of the consistency matters when outputs are checked.

---

## Why the Mechanism Produces Hallucination

> **Definition — Hallucination:** output that is fluent and confident but not supported by the model's inputs or by reliable knowledge.

- A 2023 survey in *ACM Computing Surveys* by Ji and colleagues reviewed hallucination across natural language generation, describing it as a recurring problem across tasks and systems rather than a rare glitch.
- The mechanism explains why it occurs. The model produces the most probable continuation; when the evidence in context is missing or weak, a continuation that merely sounds right can be chosen.
- Supplying the source text and asking the model to quote it narrows the set of likely continuations. It does not make the output verified; checking remains necessary.

**Figure 4.** The probability of candidate next tokens for one step of generation (illustrative probabilities for a simple sentence).

![Figure 4. The probability of candidate next tokens for one step of generation (illustrative probabilities for a simple sentence)](fig-A2-next-token-probabilities.svg)

---

## Worked Example (Illustrative): Tracing One Request

**Situation:** a procurement analyst asks a model to list the payment terms in a supplier contract.

1. **Tokenisation:** the contract text and the request are split into tokens; a long clause with numbers is split into many small units.
2. **Context assembly:** the instruction, the contract text and any formatting request form one sequence.
3. **First prediction:** the model estimates the probability of each possible first token. The most probable opening, "Payment", is chosen.
4. **Continuation:** each new token is predicted from the full context, including the contract's own wording.
5. **Failure point:** if the contract does not state a payment term for one service, the most probable continuation may still be a typical term for such services. Unless the prompt asks the model to say when the text is silent, that gap can be filled by plausible invention.

> **Example:** adding "If a term is not stated in the text, write *not stated* and quote nothing" changes the probabilities of the continuation in the exact situation where invention is most likely.

> **Remember:** a model fills silence with what is likely. A prompt must make silence an acceptable answer.

**Figure 5.** Where the failure enters a request, and where a prompt can close it.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    Q["Request: list the payment terms"]
    F{"Is the term stated<br/>in the contract text?"}
    A["Quote the stated term<br/>with its location"]
    N["Plausible typical term<br/>without source support"]
    P["Prompt says: write not stated<br/>when the text is silent"]
    OK["Silence is an acceptable answer"]
    CK["Reviewer checks the output<br/>against the contract"]

    Q ==> F
    F -- "yes" --> A
    F -- "no" --> N
    N -. "without the added instruction" .-> CK
    P ==> OK
    OK ==> CK
    A ==> CK

    class Q core
    class F key
    class A good
    class N caution
    class P accent
    class OK detail
    class CK good
```

---

## Open Questions

- **How much of a model's behaviour can be traced to particular parts of its input?**
  - Interpretability methods are improving, but a general account of why a particular continuation was chosen is not yet available.
- **Will tokenisation remain a stable concern?**
  - Different models use different tokenisers, so the same text can cost and behave differently across tools. Whether future designs will reduce this variation is unclear.
- **How reliable is a model's use of long contexts?**
  - Models can handle long inputs, but whether they weigh every part of a long input equally is an active research question.

---

## Summary

- A **language model** predicts the most likely next **token** from the context it is given; it does not look up answers.
- **Tokens** are subword units. Rough guidance is about 100 tokens to 75 English words, and token counts drive limits and cost.
- Generation proceeds one token at a time, with each new token appended to the context.
- The **transformer** architecture, introduced in 2017, relates all positions in the context through **attention**.
- Training has stages: pretraining, instruction tuning and feedback tuning. Instruction tuning is why plain instructions often work.
- The **context window** limits what a model can use in one request, including its own output.
- Knowledge ends at a training cut-off and is not inspectable as a list of facts; memory across requests comes from the surrounding system.
- Hallucination follows from prediction: a fluent continuation can be chosen when supporting evidence is weak.
- Prompts shift probabilities. They do not transfer facts, so claims must be grounded in supplied text and checked.

---

## Self-Check

1. Define a language model and explain why "predicting the next token" is not the same as "retrieving an answer".
2. What is a token, and why do numbers, names and code often use more tokens than ordinary words?
3. Using the rough guidance on tokens and words, estimate how many tokens a 1,500-word report would need. Why is the estimate only approximate?
4. Describe the generation loop in four steps, and say where a prompt has its influence.
5. What does attention allow a model to do that a simple left-to-right reader could not?
6. Distinguish pretraining, instruction tuning and feedback tuning. Which stage most affects whether a plain instruction works?
7. What is a context window, and why does the output also occupy it?
8. Why might a model state a fact confidently without any way for a reader to check its source?
9. A tool answers consistently with an earlier conversation. List two explanations that do not involve the model remembering, and say how you would tell them apart.
10. Explain, using the probability view, why a fluent but invented citation is produced.
11. A prompt tells the model to write "not stated" when a term is missing. What change in the probabilities is this instruction trying to produce, and why is it not a guarantee?
12. Two models use different tokenisers. What practical differences could a professional notice when moving the same prompt between them?

### Answer Key

1. A language model estimates which continuation is most likely given its context. Retrieval would look up stored records; prediction produces text that fits the patterns learned from training and the context supplied, which may or may not be correct.
2. A token is a unit of text, often part of a word, chosen by the tokeniser. Numbers, names and code are less common in training patterns and are often split into smaller units, so they take more tokens.
3. Using about 100 tokens to 75 words, a 1,500-word report needs roughly 2,000 tokens. The figure is approximate because technical vocabulary, code and language change the ratio; the exact count depends on the model's tokeniser.
4. The context (prompt plus output so far) is tokenised; the model assigns probabilities to possible next tokens; one token is chosen; the token is appended and the loop repeats until a stop condition. The prompt influences the probabilities at every step.
5. Attention lets each position draw on any other position in the context, so meaning can depend on material far away. A strictly left-to-right reader would need to carry everything forward in a single summary.
6. Pretraining learns language and broad knowledge from large text collections; instruction tuning teaches the model to follow requests; feedback tuning adjusts it toward responses people prefer. Instruction tuning most directly affects whether a plain instruction works without examples.
7. The context window is the maximum amount of text, in tokens, that the model can use in one request. The output being generated is counted within it, so a long answer reduces the room for material.
8. Knowledge is distributed across the model's parameters and is not stored as an inspectable list of sources. The model can produce a fact without any attached reference, so confidence in tone is not evidence of origin.
9. Explanations include the earlier text being included in the new request by the surrounding system, or a stored user profile supplied by the tool. To tell them apart, one could inspect what the tool passes to the model or test the same request in a fresh session with the same text included and excluded.
10. The model chooses the most probable continuation. A citation in the right format and style may be more probable than the absence of a citation, even when no real source supports it.
11. The instruction raises the probability of the "not stated" continuation in cases where the model would otherwise invent a term. It is not a guarantee, because the probability can still favour invention in some cases; the output must still be checked.
12. Token counts, and therefore how much fits in one request and the cost of a request, can differ. Words may split differently, so behaviour on rare terms, numbers or code can vary. Prompt length limits and output quality may need retesting.

---

## Glossary

| Term | Meaning |
|---|---|
| Attention | A mechanism that weights the influence of other positions in a sequence when building a representation. |
| Context | The prompt and the output produced so far, on which each prediction depends. |
| Context window | The maximum amount of text, in tokens, a model can use in one request. |
| Hallucination | Fluent, confident output not supported by the inputs or by reliable knowledge. |
| Instruction tuning | Further training on instructions paired with suitable responses. |
| Language model | A system that estimates the likely next piece of text given its context. |
| Pretraining | Initial training on large collections of text to learn language and broad patterns. |
| Token | A unit of text, often part of a word, that a model reads and produces. |
| Tokeniser | The procedure that splits text into tokens. |
| Transformer | A neural network architecture built on attention, which underlies modern language models. |
