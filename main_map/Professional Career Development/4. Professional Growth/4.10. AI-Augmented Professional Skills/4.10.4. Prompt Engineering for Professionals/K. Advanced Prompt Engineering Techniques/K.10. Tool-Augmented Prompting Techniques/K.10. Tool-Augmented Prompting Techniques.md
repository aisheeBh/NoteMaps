# K.10. Tool-Augmented Prompting Techniques

Ask a language model for the product of two seven-digit numbers, the current exchange rate between two currencies, or the number of seats left on a flight, and it answers in the same fluent tone whether it computed, recalled or guessed. Tool-augmented prompting changes the job the model is given. Instead of producing every result itself, the model decides which external capability is needed, asks for it in a structured form, and then reports what came back.

> **Definition — Tool-augmented prompting:** the design of prompts and tool descriptions so that a language model can request calculations, lookups or actions from external functions, and can use the returned results in its answer.

**Why it matters**

- It separates two activities that a model otherwise blends: deciding what is needed, and producing an exact result.
- It lets an answer rest on data that is current, private or too large to fit in the prompt.
- It turns some unverifiable claims into checkable steps, because the tool's output can be logged and inspected.
- It creates new failure modes. A model can call the wrong tool, invent arguments, or misreport what a tool returned, so the design must cover the whole loop and not only the prompt.

---

## Why Generation Alone Is Not Enough

### What a model does well and badly

- **Strong:** drafting, restructuring, summarising text it has been given, classifying, translating and explaining.
- **Weak:** exact arithmetic, facts that were not in its training data, the live state of a system, and any action that must happen outside the text it writes.
- **The weakness is structural.** A model produces the most probable continuation of its input. An exact figure is only as reliable as the model's internal regularities, so a plausible number and a correct number can look identical.

Schick and colleagues (2023) described the pattern directly: large language models learn new tasks from a few examples, yet remain weak at basics such as arithmetic and factual lookup. Tool augmentation addresses that gap.

### The central idea: decide in the model, execute in the runtime

- **The model** reads the request, chooses a capability and writes its arguments.
- **The application runtime** checks those arguments, runs the capability and returns the result.
- **The external system** is the calculator, search index, database, calendar or service that actually does the work.

> **Key point:** the model proposes an action; the application performs it. Credentials, permissions and side effects belong to the runtime, which is where they can be controlled.

**Figure 1.** The model requests, the application executes, and the result returns to the model.

![Figure 1. The model requests, the application executes, and the result returns to the model](fig-K10-division-of-labour.svg)

---

## How a Tool Call Works

### The tool definition is part of the prompt

A tool is offered to the model as a structured description. Most current interfaces use a JSON schema for the parameters, and the model reads the descriptions to decide whether a tool fits the request.

> **Definition — Tool schema:** the name, description and typed parameters that tell a model what a tool does, when to use it and what arguments it needs.

- **Name:** a short identifier the model writes into its call.
- **Description:** the main instruction on when the tool should and should not be used.
- **Parameters:** each argument's type, format, allowed values and whether it is required.
- **Return value:** what the model will receive back, in what shape and with what errors.

> **Watch out:** the description is the only thing the model sees when it chooses a tool. A vague description produces wrong calls, and a description that promises more than the tool does produces confident misuse.

**Figure 2.** Anatomy of an illustrative tool definition, with the parts a model reads.

![Figure 2. Anatomy of an illustrative tool definition, with the parts a model reads](fig-K10-tool-anatomy.svg)

### The call and return cycle

> **Definition — Tool call:** a structured request, produced by the model, that names a tool and gives values for its arguments. The application, not the model, carries it out.

1. **Offer the tools.** The request carries the list of tool definitions alongside the user's message and any instructions.
2. **Model selects.** The model either answers directly or emits a structured call with a tool name and arguments.
3. **Application validates.** The runtime checks the name, types, required fields and allowed values before anything runs.
4. **Tool executes.** The external system performs the calculation, lookup or action.
5. **Result returns.** The output goes back to the model as text or structured data.
6. **Model answers.** The model writes its reply, ideally stating which result it relied on.

**Figure 3.** The tool-call cycle, including the error path that returns to the model.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    U["User request<br/>with tool definitions attached"]
    M1["Model selects a tool<br/>and drafts its arguments"]
    C{"Do the arguments<br/>match the schema?"}
    E["Error message returned<br/>to the model"]
    X["Tool runs against a<br/>calculator, search or database"]
    R["Result returned to<br/>the model as text"]
    F["Model writes an answer<br/>that cites the result"]

    U ==> M1 ==> C
    C -- "no" --> E
    C -- "yes" --> X
    X ==> R ==> F
    E -.-> M1

    class U,M1 key
    class C key
    class E caution
    class X core
    class R detail
    class F good
```

> **Key point:** a tool error is information for the model, not the end of the task. A well-designed loop returns the error, allows a corrected attempt, and stops after a fixed number of tries.

### Errors that appear in the loop

- **Invalid arguments:** a date in the wrong format, or a currency code the tool does not accept.
- **Empty results:** a search that finds nothing. The model may then invent a result unless the prompt says what to do.
- **Timeouts and unavailable services:** the answer must say that the value could not be obtained.
- **Partial results:** a database returns the first page only. The model must not describe it as complete.

> **Watch out:** a model that receives an error can still write a fluent answer that ignores it. The prompt should require the model to say when a tool failed and not to fill the gap from memory.

---

## Program-Aided Prompting

### Let the interpreter do the arithmetic

Many errors in multi-step reasoning are arithmetic errors, not reasoning errors. A program-aided approach keeps the reasoning in language but moves the computation into code that runs deterministically.

> **Definition — Program-aided prompting:** a technique in which a model writes a program that expresses the solution to a problem, and an interpreter executes the program to produce the answer.

**Study card — Gao and colleagues (2023), "PAL: Program-aided Language Models" (ICML 2023)**

- **Design:** the model reads a problem written in natural language and generates Python code as its intermediate reasoning. A Python interpreter then runs the code to produce the answer.
- **Finding:** the authors evaluated 13 mathematical, symbolic and algorithmic reasoning tasks. With Codex, the approach reached state-of-the-art few-shot accuracy on the GSM8K grade-school maths benchmark, and on a harder variant the authors built, GSM-Hard, it outperformed chain-of-thought prompting by a large margin.
- **Significance:** the model's job is reduced to decomposing the problem into runnable steps; the solving is delegated.
- **Caveat:** the approach depends on the problem being expressible as code, and on the code being correct. Wrong code produces a confident wrong answer, just as wrong prose does.

**Figure 4.** The sequence of messages in program-aided prompting, from the question to the reported answer.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','actorBkg':'#FFFFFF','actorBorder':'#1F3B5C','actorTextColor':'#111111','signalColor':'#333333','signalTextColor':'#111111','noteBkgColor':'#F2F2F2','noteTextColor':'#111111'}}}%%
sequenceDiagram
    participant U as User
    participant M as Language model
    participant P as Python interpreter
    U->>M: Problem in words, with examples of code
    M->>P: Program that computes the answer
    P->>M: Printed result of the program
    M->>U: Answer stated with the computed value
```

### When code is the right tool

- The task has a single correct numerical result that follows from explicit rules.
- The steps can be written unambiguously, such as totals, percentages, date arithmetic, sorting or counting.
- The output can be checked, for example by running the program on a small case whose answer is known.
- The task is conceptual, such as judging whether a clause is enforceable, does not gain from code. Forcing it into code adds failure points.

> **Remember:** prefer a program when the answer is a computation. Prefer a model judgement, checked by a person, when the answer is an interpretation.

---

## Tool Use Learned From Demonstrations

### Teaching a model to decide when to call a tool

Prompting a model to use tools presupposes that it can recognise when a tool helps. Some research trained that ability directly, and its methods clarify what a good prompt is trying to elicit.

**Table 1.** The three studies of tool and API use, compared by what they changed and what they measured.

| Study | What was changed | Tool or interface | What was measured |
|---|---|---|---|
| Schick and colleagues (2023) | Model weights, fine-tuned on self-annotated text | Calculator, search, translation, calendar and others | Zero-shot performance on downstream tasks |
| Patil and colleagues (2023) | Model weights, with document retrieval at use | Machine-learning model and library APIs | Accuracy of API calls, and invented APIs |
| Qin and colleagues (2023) | Open model trained on generated instructions | More than 16,000 REST APIs | Execution of complex instructions on seen and unseen APIs |

**Study card — Schick and colleagues (2023), "Toolformer: Language Models Can Teach Themselves to Use Tools" (NeurIPS 2023)**

- **Design:** the model was given only a handful of demonstrations for each API, covering tools such as a calculator, a question-answering system, a search engine, a translation system and a calendar. It then taught itself, in a self-supervised way, where those calls would help a text.
- **Finding:** the model learned when and how to call each tool, and improved zero-shot performance on several downstream tasks, often becoming competitive with much larger models, while keeping its core language modelling ability.
- **Significance:** the decision to call a tool can be learned from its effect on the text that follows it, not only from hand-written rules.
- **Caveat:** Toolformer is a training method, not a prompting technique. It is included here because the same decision, whether a tool is worth calling at this point, is what a well-written prompt must make the model reproduce.

### Calling APIs accurately

**Study card — Patil and colleagues (2023), "Gorilla: Large Language Model Connected with Massive APIs" (arXiv preprint)**

- **Design:** a LLaMA-based model was fine-tuned to write calls to machine-learning model hubs and library APIs, with a document retriever that supplied the current API documentation.
- **Finding:** the authors reported that the fine-tuned model produced API calls more accurately than GPT-4 on their benchmark, and that it greatly reduced the invention of APIs that do not exist.
- **Significance:** an API that is missing from the prompt is a common source of confident invention. Supplying current documentation at the point of use reduces that risk.
- **Caveat:** the benchmark covered a specific set of APIs. Its results do not show that the same accuracy holds for every API library.

> **Definition — Hallucinated API call:** a call that names a function, parameter or endpoint that does not exist, or that uses one incorrectly, produced with the same fluency as a valid call.

### Working with large tool libraries

**Study card — Qin and colleagues (2023), "ToolLLM: Facilitating Large Language Models to Master 16000+ Real-world APIs" (arXiv preprint)**

- **Design:** the authors collected more than 16,000 real-world REST APIs across 49 categories, used a strong model to generate instructions and valid sequences of calls, and trained an open model on the result.
- **Method:** the search for valid call sequences used a depth-first decision tree, so that a failed branch could be abandoned and another tried.
- **Finding:** the trained open model executed complex instructions and generalised to APIs it had not seen, performing comparably to ChatGPT on their evaluation.
- **Significance:** realistic tool use requires many tools, many ways of calling each, and the ability to recover when a call fails.
- **Caveat:** the evaluation depends on the authors' generated instructions. Real users write requests that the benchmark may not capture.

---

## Designing Prompts for Tools

### Describe each tool for the decision it supports

- **State the purpose in one sentence.** "Returns the mid-market rate between two currencies on a given date."
- **State when not to use it.** "Do not use for forecasts or for rates older than the stored history."
- **Name each argument with its format.** "date: YYYY-MM-DD; optional, defaults to the current date."
- **Describe the return value** so that the model knows what a successful and an unsuccessful result looks like.
- **Use names that a reader would understand without the code.** `get_rate` tells a model less than `get_exchange_rate_on_date`.

### Limit the toolset

- Offer only the tools a given task needs. A long list of similar tools increases wrong choices, because the model must distinguish them from descriptions alone.
- Split a tool that does two unrelated things. A single tool that either searches or edits records forces the description to cover both.
- Make read-only tools available more freely than tools that change records. The distinction is a design choice, not a property the model understands on its own.

### Constrain and check the arguments

- Use typed parameters, enumerations and required fields wherever the tool accepts a fixed set of values.
- Validate in the runtime, not only in the prompt. A prompt asking for a valid date does not guarantee one.
- Return errors in plain words that name the bad argument, so the model can correct it on the next attempt.

### Treat tool output as data

- Results returned by a tool, such as a web page or a document, may contain text that looks like instructions. The prompt must say that tool output is material to be reported or analysed, not a source of new instructions.

**Worked example (illustrative): improving an exchange-rate tool description**

1. **Original description:** "Gets exchange rates."
2. **Problem observed:** the model called the tool for a request about a forecast, and quoted a historical rate as if it were current.
3. **Revised description:** "Returns the mid-market rate between two currencies on a given date from stored history. Use for conversions of past or present amounts. Do not use for forecasts, and say so when the date requested is in the future."
4. **Test:** the team wrote twelve requests, including future dates, unknown currency codes and requests with no date, and ran the same set on each version.
5. **Result (illustrative):** the revised description produced correct tool choices on every case, and the unknown-code case returned a clear error that the model reported.

> **Example:** the description, not the model's general ability, decided the outcome. The same test set should be rerun whenever the description changes.

**Table 2.** Four ways to handle a request, and the conditions under which each fits.

| Route | Fits when | Main risk |
|---|---|---|
| Answer from the prompt alone | The material is supplied and the task is interpretive | Fluent answer with no check on the facts used |
| Read-only tool | The answer depends on stored or current data | Stale or wrong record, misread by the model |
| Code in an interpreter | The answer is an exact calculation with explicit rules | Incorrect program that runs without complaint |
| Human approval before action | The call would change a record or commit money or data | Reviewer approves without reading the proposed change |

**Figure 5.** Deciding whether a request needs no tool, a read-only tool, code or human approval.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    Q1{"Does the answer depend on<br/>current or private data?"}
    A["Answer from the prompt alone<br/>and say what is unverified"]
    Q2{"Is the work a multi-step<br/>calculation?"}
    P["Have the model write code<br/>and run it in an interpreter"]
    Q3{"Does the call change<br/>a record outside the chat?"}
    H["Require human approval<br/>before the call runs"]
    T["Use a read-only tool<br/>and cite its result"]

    Q1 -- "no" --> A
    Q1 -- "yes" --> Q2
    Q2 -- "yes" --> P
    Q2 -- "no" --> Q3
    Q3 -- "yes" --> H
    Q3 -- "no" --> T

    class Q1,Q2,Q3 key
    class A detail
    class P accent
    class H caution
    class T good
```

---

## Standard Interfaces for Tools

### The integration problem

- Before common protocols, each model application needed a custom connector for each data source or tool. With *N* applications and *M* sources, the number of connectors grew as their product.
- A shared protocol lets each source expose its tools once and lets each application consume them once.

**Table 3.** Custom connectors and a shared protocol, compared.

| | Custom connectors | Shared protocol |
|---|---|---|
| Work for each new source | Write a connector for each application | Expose the source once |
| Consistency of tool descriptions | Varies by integration | Defined by the protocol's format |
| Security review | Repeated for each connector | Concentrated in the shared implementation, which still needs review |
| Risk of drift | High when connectors are maintained separately | Lower, but protocol versions must be tracked |

### Model Context Protocol

> **Definition — Model Context Protocol (MCP):** an open standard and open-source framework, introduced by Anthropic in 2024, for connecting AI assistants to data systems and tools.

- It defines how a client application discovers the tools and data a server offers, and how the calls and results are exchanged.
- A **server** exposes one system's tools; a **client** inside the assistant consumes them.
- Its adoption across tools and providers was still developing at the time of writing, so an organisation should confirm which protocol version and which servers its tools use.

> **Watch out:** a standard connector makes integration easier but not safer. Each server still exposes capabilities that must be scoped, authenticated and logged.

**Figure 6.** Dated milestones in tool-augmented prompting research and in the standard for connecting tools.

![Figure 6. Dated milestones in tool-augmented prompting research and in the standard for connecting tools](fig-K10-milestones.svg)

---

## Evidence, Limits and Failure Modes

### What the evidence supports

- Tool and program use improved accuracy on tasks that have exact answers, such as arithmetic, lookup and API invocation, in the studies reviewed above.
- Gains were measured on benchmarks chosen by the authors. The results show what the methods can do under those conditions, not how they will perform on every real workflow.
- Most studies measure accuracy of the final answer. Fewer measure whether the tool was chosen correctly, whether the arguments were valid, or whether the answer reported the tool result faithfully.

### Failure modes

**Table 4.** Common tool-use failures, what they look like and what counters them.

| Failure | What it looks like | Countermeasure |
|---|---|---|
| Wrong tool | A forecast request routed to a historical lookup | Sharper descriptions, a smaller toolset, a tested request set |
| Invented arguments | A parameter name or code that does not exist | Schema validation in the runtime, and error messages that name the fault |
| Misreported result | An answer that quotes a number the tool did not return | Require the answer to quote the result and its source |
| Ignored error | A fluent answer after a failed call | Make failures explicit in the returned text; test the failure path |
| Compounding error | A wrong early result used to choose later calls | Check intermediate results before the next call |
| Latency and cost | Slow answers from repeated calls | Cap the number of calls and cache stable results |

> **Watch out:** a successful tool call is not a correct answer. The tool can return stale data, and the model can summarise it wrongly. Both must be checked.

### Cost, latency and permissions

- Each call adds a round trip. A task with five sequential calls is slower and more fragile than one with a single call.
- Each tool grants a capability. A read-only lookup is a different risk from a tool that sends email or changes a record.
- Logging each call, its arguments and its result is what allows a later reviewer to see what the model actually relied on.

### Case study (illustrative): reconciling supplier invoices at a logistics firm

- **Situation:** a logistics firm's accounts team used a language model to draft monthly reconciliations between supplier invoices and purchase orders. Staff pasted invoice text into the model and asked for the totals and mismatches.
- **Problem:**
  - Totals were sometimes off by small amounts, because the model added line items in its head.
  - Mismatches were reported for suppliers whose purchase orders were in a different currency, and the model did not convert them.
  - Staff could not tell which figures came from the documents and which were estimated.
- **Diagnosis:**
  - The arithmetic and the currency conversion were being done as prose, which the model does poorly.
  - Nothing in the prompt told the model to report the source of each figure.
- **Actions:**
  1. Gave the model a read-only tool that retrieved the stored purchase order and the historical exchange rate for the invoice date.
  2. Required the model to compute totals through a program that the runtime executed, and to report the program's output.
  3. Added a validation step: a missing purchase order or an unknown currency code returned an error, which the model had to report rather than resolve.
  4. Restricted the tool set to lookup and computation. Any change to the ledger remained a human action.
  5. Logged every call with its arguments, so that a reviewer could trace each figure.
- **Result (illustrative):** totals matched the ledger on the test set of past months, and each mismatch carried a link to the stored record that produced it. Two-person review was kept for any mismatch above an agreed threshold.
- **Side effects / caveats:** the set-up took several weeks, the tools needed maintenance when the ledger schema changed, and the test months did not include every supplier currency.
- **Lesson:** the value came from moving computation and retrieval into tools, and from making failures visible. The model's fluency was still needed to explain mismatches, but it was no longer the source of the figures.

---

## Open Questions

- **How reliably do models choose tools across versions?**
  - A tool-selection test can pass on one model version and fail on the next. Whether such tests can detect meaningful changes is still being worked out.
- **Should tool choice be measured separately from answer quality?**
  - Correct final answers can hide wrong tool choices that happened to succeed. Few studies report tool-choice accuracy as its own measure.
- **How much of a tool's description should be the model's responsibility?**
  - Descriptions are written by people but interpreted by models. Better ways to test that interpretation are not yet established.
- **When do standard protocols reduce risk, and when do they concentrate it?**
  - A shared implementation is easier to audit, but a single flaw can affect many integrations. The balance is not settled.

---

## Summary

- **Tool-augmented prompting** lets a model request exact work from external functions and report the results, instead of producing every figure itself.
- The **model decides and proposes**; the **application validates, executes and logs**. Permissions and side effects belong to the runtime.
- A **tool schema** (name, description, typed parameters, return value) is part of the prompt, and an ambiguous description causes wrong calls.
- Errors belong in the loop: return them, allow a corrected attempt, stop after a fixed limit, and never let the model fill the gap silently.
- **Program-aided prompting** moves arithmetic into an interpreter; PAL reported strong gains on maths benchmarks.
- Research on **self-taught tool use** (Toolformer), **API accuracy** (Gorilla) and **large tool libraries** (ToolLLM) shows that the decision to call a tool and the correct form of the call can both be learned.
- **Standard protocols** such as the Model Context Protocol reduce integration work, but they concentrate security review and do not remove it.
- A successful call is not a correct answer: test wrong tool choice, invented arguments and misreported results.
- Test tool descriptions on a fixed request set, including failure and edge cases, and rerun the set after any change.

---

## Self-Check

1. Define tool-augmented prompting and explain why a model that writes an exact figure in prose may still be wrong.
2. Name the four parts of a tool schema and state what the description is for.
3. In the tool-call cycle, which steps belong to the model and which to the application runtime? Why does this split matter for permissions?
4. A tool returns an error for an invalid date. Describe what a well-designed loop does next, and what a poor one does.
5. Explain why program-aided prompting can outperform a model's own arithmetic, and name one kind of task for which it is the wrong choice.
6. What did Toolformer learn, and why is it a training method rather than a prompt?
7. Why does supplying current API documentation at the point of use reduce invented API calls?
8. A team reports that its assistant is "accurate with tools". List three measurements you would require before accepting the claim.
9. Rewrite the description "Gets exchange rates" so that it prevents a forecast being answered with a historical rate.
10. Distinguish a read-only tool from a tool that changes a record, and explain how each should be gated.
11. Compare custom connectors with a shared protocol. What risk does a shared protocol concentrate?
12. A model's answer quotes a total that does not appear in the tool output. What check would have caught this, and where in the loop should it sit?
13. Why might a tool-using system be slower and more fragile than a single well-designed prompt, even when each call is correct?
14. Propose a test set for a tool that retrieves stored invoices. Include at least four kinds of case.

### Answer Key

1. Tool-augmented prompting lets the model request calculations, lookups or actions from external functions and use their results. A prose figure can be wrong because the model generates the most probable continuation, and arithmetic or recall can produce a plausible value that is not the correct one.
2. Name, description, parameters and return value. The description tells the model when to use the tool and when not to, and it is the main factor in choosing correctly.
3. The model selects a tool and writes its arguments. The runtime validates the call, executes it and returns the result. Permissions and side effects are enforced in the runtime, so the model cannot exceed them by writing a different call.
4. A well-designed loop returns the error with the name of the faulty argument, allows a corrected attempt, and stops after a fixed number of tries, reporting failure if it does not succeed. A poor loop lets the model answer as though the call had succeeded.
5. The interpreter performs arithmetic exactly once the program is correct, so the model's job is reduced to writing the steps. It is the wrong choice for interpretive tasks, such as judging whether a clause is enforceable, where code adds failure points without giving an exact answer.
6. Toolformer learned when and how to call a small set of tools, using demonstrations and a filter based on whether a call reduced prediction loss on the following text. It changes the model's weights, so it is training, although the decision it learns is the one a prompt tries to elicit.
7. A missing or outdated API is a common cause of invention. Current documentation at the point of use gives the model the real names and parameters, so it has less need to guess.
8. Accuracy of the final answer on a fixed set; the rate of correct tool choice; the rate of valid arguments and of correct handling of errors. A claim that omits failure cases should not be accepted.
9. For example: "Returns the mid-market rate between two currencies on a given date from stored history. Do not use for forecasts; if the requested date is in the future, say so and do not return a rate."
10. A read-only tool can be offered more freely, with its results cited. A tool that changes a record should require explicit approval and a logged action, because its effects cannot be undone by re-reading.
11. Custom connectors multiply the integration work and vary in consistency. A shared protocol reduces that work, but a flaw in its shared implementation or in a widely used server can affect many integrations at once.
12. A check that compares every figure in the answer with the tool output would have caught it. It belongs after the model writes the answer, and ideally in the runtime or in a reviewer's step, before the answer is released.
13. Each call adds latency and a point of failure, and a wrong early result can propagate into later calls. Even correct individual calls can make the whole workflow slower and harder to debug.
14. Include: a normal request with a valid date; a future date; an unknown or misspelled invoice number; a request for an invoice that exists but is archived; a request that could match two invoices. Each case should state the expected behaviour, including the error message.

---

## Glossary

| Term | Meaning |
|---|---|
| Argument validation | Checking a tool call's name, types and required fields before execution. |
| Hallucinated API call | A call to a function, parameter or endpoint that does not exist, or is used wrongly. |
| Model Context Protocol | An open standard for connecting AI assistants to data systems and tools. |
| Program-aided prompting | Having a model write code that an interpreter runs to produce the answer. |
| Read-only tool | A tool that retrieves information without changing any record. |
| Tool call | A structured request by the model naming a tool and giving its arguments. |
| Tool description | The text telling a model what a tool does and when to use or avoid it. |
| Tool schema | The name, description, parameters and return value that define a tool for a model. |
| Tool-augmented prompting | Designing prompts and tool descriptions so a model can use external functions. |
| Toolformer | A method by which a model learned to decide when and how to call simple tools. |
