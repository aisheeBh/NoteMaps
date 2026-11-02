# I.5. Engineering and Technical Prompting

A software engineer asks a model for a function that throttles requests to a payment service. The code compiles, the unit tests the engineer wrote earlier pass, and the reply sounds confident. Two weeks later the service fails under peak load, because the function counts requests in seconds where the service's contract counts them in minutes. Nobody wrote a test for that case, and the model never saw the contract.

The error was not in the code's syntax. It was in the specification that the prompt failed to carry.

A structural engineer asks for a quick check of a beam's bending capacity. The answer shows the working in clean algebra, with a unit slip in the middle that goes unnoticed because the final figure looks plausible. Engineering prompting is the discipline of making technical requests specific enough that their outputs can be checked, and then checking them with methods that do not depend on how convincing the output looks.

> **Definition — Engineering prompting:** the specification of a technical task (code, calculation, design, document or analysis) with its interfaces, units, constraints and acceptance tests stated in the prompt, followed by verification of the output against those tests and against an independent method.

**Why it matters**

- Technical work has an unusual advantage: many of its outputs can be run, measured or recalculated. Code can be executed and calculations can be repeated by other means.
- The same property is a trap. Output that looks like working code or a neat calculation is easily mistaken for a verified result.
- Errors in technical work propagate. A wrong unit or a missed edge case can pass through several later stages before anyone sees its effect.
- Professional engineers are accountable for what they seal, sign or deploy. A model's output does not change who is responsible for it.

---

## What Engineering Work Asks of a Prompt

### The specification is the prompt

- An engineering request is a specification in miniature.
  - It names the inputs, the outputs, the constraints and the conditions under which the result must hold.
  - A model cannot infer the parts that are left out. It fills them with the most typical choices, which may not match the system the engineer is building.
- The typical omissions are predictable.
  - **Environment** — language version, operating system, framework and library versions.
  - **Interfaces** — the exact function signature, the data shapes and the protocol the code must speak.
  - **Units and scales** — metres or feet, seconds or minutes, gross or net, per-hour or per-second.
  - **Limits** — memory, latency, concurrency and safety margins.
  - **Failure behaviour** — what must happen on bad input, timeouts and partial failures.

> **Key point:** most technical errors that reach production were not chosen by the model. They were allowed by a specification that did not state the requirement.

### Four properties of a sound technical answer

- **Correct** — it does what the specification says for every valid input.
- **Consistent** — its units, names and assumptions agree with the rest of the system.
- **Checkable** — someone can verify it by running a test, repeating a calculation or tracing a rule to its source.
- **Traceable** — it records which requirement, standard or assumption each decision came from.

- Fluency tests none of these. A reply can be fluent and wrong in every property.
- Engineers therefore treat the model's output as a candidate, to be accepted only after it passes the checks that the prompt itself called for.

---

## Specifying the Technical Task

### Interfaces, environment and versions

- State the **language and version**, the **framework** and the **libraries** the code may use.
  - Omitting the version invites code that uses an interface removed or renamed in the version the team runs.
- Give the **exact signature** of any function the code must provide or call.
  - Include the types, the default values and what the function returns on failure.
- Provide **a small example of real input and expected output**, drawn from the system rather than invented.
  - An example from the production data format is worth more than a paragraph of description.

### Constraints and acceptance tests

- Write the **acceptance tests** into the prompt or attach them.
  - A requirement stated only in prose is hard to check; a test states exactly what passing means.
- Separate **hard constraints** (must never be violated) from **preferences** (should be respected where possible).
  - *e.g.* "the function must not allocate memory per request" is a hard constraint; "prefer readable names" is a preference.
- State what the code must **not** do.
  - *e.g.* "do not change the public signature", "do not add dependencies", "do not write to the database in this function".

### Worked example (illustrative): a rate limiter

- **Situation:** an engineer needs a rate limiter for an internal API. The contract allows 600 requests per minute per client, with short bursts permitted.
- **Weak prompt:** "Write a rate limiter in Python."
  - The output uses per-second counting, a fixed window with no burst handling, and a global lock that would serialise every request.
- **Specified prompt:**
  1. Language and version: Python 3.11, standard library only.
  2. Interface: `class RateLimiter` with `allow(client_id: str) -> bool`, returning `False` when the request should be rejected.
  3. Contract: 600 requests per rolling minute per client; a burst of up to 50 requests may be taken at once.
  4. Concurrency: safe to call from multiple threads; separate clients must not block one another.
  5. Acceptance tests: a client sending 600 requests in one minute is allowed; the 601st within the same minute is rejected; a burst of 50 followed by a steady rate is accepted; two clients do not affect each other.
  6. Do not add dependencies; do not change the signature.
- **Result:** the engineer receives code that states its assumptions, passes the tests written from the contract, and can be reviewed line by line.
- **Conclusion:** the improvement came from the contract and the tests, not from a cleverer phrasing of the request.

> **Watch out:** a rate limiter that passes its tests can still be wrong if the tests encode the engineer's misunderstanding of the contract. The tests must come from the contract, reviewed by the person who owns it.

---

## Writing and Repairing Code

### Tests as the specification

- Writing the tests before the code gives the model something concrete to satisfy.
  - It also gives the engineer a fixed yardstick that does not change when the model's answer changes.
- Tests written by the same model that writes the code are weak evidence.
  - The model may write tests that share its misunderstanding, so the tests pass for the wrong reason.
- Professional practice separates the author of the tests from the author of the code, or at least has a person review the tests against the contract.

### The repair loop

- When tests fail, the failing output and the error messages can be returned to the model as the next input.
  - This is a form of prompt chaining: each stage's output becomes the next stage's input.
- The loop works only where the feedback is informative and the tests are right.
- A loop without an end condition can run indefinitely or drift towards code that passes the tests while ignoring the contract. A limit on attempts and a human review at the end prevent both problems.

**Study card — Chen, Lin, Schärli and Zhou, "Teaching Large Language Models to Self-Debug" (ICLR 2024)**

- **Design:** the model generated a program, ran it on examples, received execution results and a natural-language explanation of its own code, and revised the program. No human judgement of correctness was supplied during the revision.
- **Tasks:** text-to-SQL, translation from C++ to Python, and text-to-Python programming.
- **Finding:** the authors reported gains over the baseline on each task. The gains were larger on tasks where test cases gave a clear signal, such as code translation and Python programming, than on text-to-SQL, where no unit tests were available.
- **Significance:** feedback from execution is a useful signal for repair, but it only corrects what the tests can detect.
- **Caveat:** a repair loop cannot fix a requirement that the tests do not express.

> **Definition — Execution feedback:** information produced by running code, such as test results, error messages, exceptions and outputs, returned to a model so that it can revise its answer.

### Measuring generated code

- Benchmarks for code generation pair a set of problems with unit tests and count how often generated solutions pass.
- **HumanEval**, introduced by Chen and colleagues in 2021, contains 164 hand-written Python problems with unit tests.
- Because a model can produce several samples for one problem, the benchmark reports **pass@k**: the probability that at least one of k samples passes.
- The paper gives an unbiased estimator for pass@k.
  - Generate n samples, count the c that pass the tests, and estimate the probability that a set of k samples contains at least one passing sample.

> **Formula — pass@k estimator:** pass@k = 1 − C(n − c, k) ÷ C(n, k), where n is the number of samples, c is the number that pass and C is the binomial coefficient. With n = 10 and c = 3, pass@1 = 1 − C(7,1) ÷ C(10,1) = 1 − 7 ÷ 10 = **0.3**; pass@2 = 1 − C(7,2) ÷ C(10,2) = 1 − 21 ÷ 45 ≈ **0.53**.

**Figure 1.** Schematic of pass@k for one problem: ten samples, three of which pass, and how the estimate changes with k.

![Figure 1. Schematic of pass@k for one problem: ten samples, three of which pass, and how the estimate changes with k](fig-I5-pass-at-k.svg)

**Figure 2.** The repair loop as a repeated cycle of generation, testing and review.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S["Contract, interfaces and tests written first"]
    G["Model proposes code"]
    R["Run tests and static checks"]
    Q{"All checks pass<br/>and the contract is met?"}
    F["Return failing output<br/>and error messages"]
    H["Engineer reviews the change<br/>against the contract"]
    A["Accept and record<br/>the prompt version"]
    X["Stop and escalate<br/>after the attempt limit"]

    S ==> G ==> R ==> Q
    Q -- "no" --> F
    F -.-> G
    Q -- "yes" --> H ==> A
    F -- "limit reached" --> X

    class S core
    class G,R key
    class Q key
    class F caution
    class H,A good
    class X detail
```

**Figure 3.** The conversation between engineer, model, test runner and reviewer for one change.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant E as Engineer
    participant M as Model
    participant T as Test runner
    participant R as Reviewer
    E->>M: Contract, interfaces and tests
    M->>E: Proposed change
    E->>T: Run the test suite
    T-->>E: Failures and messages
    E->>M: Failing output and error text
    M->>E: Revised change
    E->>R: Change with test record
    R-->>E: Approved or returned
```

### Productivity evidence

**Study card — Peng, Kalliamvakou, Cihon and Demirer, "The Impact of AI on Developer Productivity: Evidence from GitHub Copilot" (arXiv, 2023)**

- **Design:** software developers were asked to implement an HTTP server in JavaScript as quickly as possible. One group had access to the GitHub Copilot assistant and a control group did not.
- **Finding:** the group with the assistant completed the task about 56 per cent faster (reported as 55.8 per cent in the paper).
- **Caveat:** this was one controlled task. It does not show whether the code was more correct, easier to maintain or cheaper to review.
- **Significance:** speed on a well-specified task is one benefit. The study does not establish the benefit on ambiguous, large or safety-critical work.

> **Watch out:** a faster route to code is not a faster route to correct code. Time saved in writing can be spent many times over in debugging, review and repair if the specification was weak.

---

## Units, Quantities and Tolerances

### Dimensional discipline

- Every number in a technical answer has a unit, even when the prompt does not show one.
- Models commonly carry numbers across a chain of steps without confirming the units at each step.
  - A value expressed in one unit system can be used as though it were in another, without any visible sign.
- Engineers prevent this by stating units in the prompt, asking for every quantity to be labelled, and checking the units at each interface.

**Study card — Mars Climate Orbiter (NASA, 1999)**

- **Event:** the spacecraft was lost in September 1999 after it entered the Martian atmosphere far lower than planned.
- **Finding:** the Mishap Investigation Board's Phase I report, released in November 1999, identified a unit mismatch as the root cause. Ground software expressed thruster impulse in pound-force seconds, while the navigation software expected newton seconds.
- **Scale of the error:** one pound-force is about 4.45 newtons, so the navigation estimate of thruster effects was off by that factor.
- **Significance:** the failure involved no faulty physics and no faulty arithmetic. It came from a value passing silently between two systems that disagreed about its unit.

**Figure 4.** One value passing through four stages, where the unit changes at a boundary with no check.

![Figure 4. One value passing through four stages, where the unit changes at a boundary with no check](fig-I5-unit-chain.svg)

> **Watch out:** a prompt that says "use metric units" is not enough. The prompt must state the unit of every input and output, and the code or calculation must check that the unit it receives is the one it expects.

### Dimensional checks

- Ask the model to annotate each quantity with its unit, in variable names or comments, and to check that every equation is dimensionally consistent.
- Where possible, use a unit-typed library or an explicit conversion function, so that a mismatch fails loudly rather than silently.
- Include a test that deliberately supplies a value in the wrong unit and expects a clear error.

---

## Calculations and Engineering Judgement

### Separate computing from calculating

- A language model's arithmetic is not a reliable calculator.
  - Ask for the method, the formula and the input values, and then compute the result with a tool, a spreadsheet or a checked script.
- The model is most useful in setting up the calculation: choosing a method, listing assumptions and noticing missing inputs.
- The engineer owns the choice of method. A correct calculation by an inappropriate method is still an error.

### Independent checks

- An independent check uses a different route to the same answer.
  - *e.g.* an approximate hand estimate to confirm the order of magnitude of a computed value.
  - *e.g.* a second implementation written separately, compared on the same inputs.
  - *e.g.* a limiting case where the answer is known, such as zero load or zero flow.
- Agreement between two routes is evidence. Agreement between two outputs from the same model with the same prompt is much weaker evidence.

### Judgement about the boundary

- Technical judgement decides when a calculation is outside the conditions the method was built for.
  - *e.g.* a formula derived for small deflections used for large ones.
- Prompts can ask the model to list the conditions under which each method holds, but the engineer must verify that list.

> **Key point:** the model can help an engineer see the assumptions, but it cannot take responsibility for whether they hold.

---

## Standards, Codes and Traceability

- Many technical decisions are governed by standards, codes of practice and internal design rules.
  - These documents define acceptable values, test procedures and documentation.
- A prompt that refers to a standard in general terms invites the model to recall the standard from memory, which may be out of date or simply wrong.
  - Safer practice supplies the relevant clauses as text and asks the model to apply them.
- Ask the model to cite the clause it relied on, by its location in the supplied text, and check that the clause says what the answer claims.
- Keep a record of the standard edition used, the inputs and the version of the prompt. Traceability is what allows a later reviewer to repeat the work.

> **Watch out:** a plausible-looking clause number is not evidence that the clause exists. Any reference to a standard must be checked against the document itself.

---

## Design Prompts and Trade-offs

- Design requests ask the model to propose options, not to decide between them.
  - A useful prompt asks for two or three options, the assumptions behind each, the criteria that would separate them and the cases in which each would fail.
- Trade-offs must be stated in the prompt.
  - *e.g.* "optimise for maintainability over peak throughput; the team has three engineers and no on-call rota for this service."
- A design proposal is a hypothesis about the system. It needs review by people who know the operating conditions, the failure history and the cost of change.
- Ask for the failure modes of each option. A list of how a design can fail is often more useful than a list of its advantages.

---

## Verification Layers

No single check is enough for technical output. Professional practice combines several layers, each catching a different kind of error.

**Figure 5.** Verification layers for model-assisted technical work, from automatic execution to staged release.

![Figure 5. Verification layers for model-assisted technical work, from automatic execution to staged release](fig-I5-verification-layers.svg)

- **Execution tests** catch behaviour that differs from the acceptance tests.
- **Static and type checks** catch mismatched types, unused values and some unit errors where units are typed.
- **Independent calculation** catches errors of method and arithmetic.
- **Engineer review against the contract** catches misreadings of the requirement.
- **Staged release** catches conditions the earlier layers could not represent.

> **Remember:** each layer is blind to the errors that only the next one can see. Removing a layer to save time usually moves the cost of the error to a later and more expensive point.

---

## Risk Matched to Checking

Not every technical output needs the same scrutiny. The right level of review depends on how costly an error would be and how easily it can be checked.

- **Easy to check, costly if wrong:** execute it against tests in every case.
- **Hard to check, costly if wrong:** require an expert review and an independent calculation.
- **Hard to check, cheap if wrong:** draft freely and sample the output.
- **Easy to check, cheap if wrong:** automate the checks and move on.

**Figure 6.** Matching the depth of checking to the cost of error and the ease of checking.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
quadrantChart
    title Depth of checking for technical output
    x-axis Hard to check --> Easy to check
    y-axis Low cost of error --> High cost of error
    quadrant-1 Execute against tests in every case
    quadrant-2 Expert review and independent calculation
    quadrant-3 Draft freely and sample the output
    quadrant-4 Automate the checks
    Unit tests for a helper function: [0.85, 0.35]
    Pressure vessel sizing: [0.2, 0.9]
    Control logic for a plant: [0.3, 0.8]
    Internal design notes: [0.25, 0.2]
    Formatting a parts list: [0.9, 0.15]
```

---

## Case Study (illustrative): Halvorsen Pumping Systems

- **Situation:** Halvorsen Pumping Systems (illustrative) designs control software for water-pumping stations. Its team of about thirty engineers began using a model to draft control logic, configuration files and test scripts.
- **Problem:**
  - Engineers wrote prompts individually, so the same request produced different structures and naming.
  - A draft control routine used a pressure limit expressed in bar in one module and in pascal in another. A review caught it before release, but only because a reviewer checked units by hand.
  - Generated tests sometimes checked only the normal range of values and missed the boundaries where the pumps should switch off.
- **Diagnosis:**
  - No standard specification existed for control routines.
  - Units were not declared at the interfaces.
  - The tests had been written by the same person who prompted the model, with no review.
- **Actions:**
  1. Wrote a specification template for each control routine: inputs with units, outputs with units, operating limits, and failure behaviour.
  2. Required tests to be written from the specification by a second engineer before the model was asked for code.
  3. Added a static check that rejected interface declarations without units.
  4. Required a dimensional annotation for every equation in a generated calculation, and an independent hand check for any value that would be used in a safety interlock.
- **Result (illustrative):** the team reported fewer unit errors reaching review, and boundary cases were covered by the tests more consistently. Review time for each change increased, because reviewers had to read the specification as well as the code.
- **Side effects and caveats:**
  - Some engineers felt the template slowed simple changes; the team allowed a short form for changes that did not touch limits or interlocks.
  - The static check caught only units that were declared; undeclared quantities still required review.
- **Lesson:** the gain came from specifying the interfaces and the boundaries, and from separating the tests from the code. A better wording of the request would not have caught the unit error.

---

## Open Questions

- **How reliable is a generated test suite as evidence?**
  - A model may write tests that agree with its own code. The conditions under which generated tests detect real faults are not well mapped.
- **Does productivity on controlled tasks carry over to large systems?**
  - Early controlled studies measure speed on bounded tasks. Effects on long-lived systems, with shared ownership and legacy constraints, are less understood.
- **Who is accountable for a generated safety-relevant calculation?**
  - Professional responsibility remains with the engineer who signs. How that responsibility is shared with tool providers and organisations is still being worked out.
- **Can a model reliably reason about physical units?**
  - Dimensional checks help, but they catch only the mismatches that are declared. Whether models can detect undeclared mismatches consistently remains an open empirical question.

---

## Summary

- **Engineering prompting** states the specification, including interfaces, environment, units, constraints and acceptance tests, and then verifies the output against them.
- Most technical failures come from a specification that did not state a requirement, not from the model's choice of syntax.
- **Tests written from the contract**, separate from the code, are the central control for generated code.
- **Execution feedback** can drive a repair loop, but it corrects only what the tests can detect.
- **pass@k** measures the chance that at least one of k samples passes the tests; its estimator uses the number of samples and the number that pass.
- **Units** must be stated at every interface. The Mars Climate Orbiter loss in 1999 came from a unit mismatch between two systems, not from faulty physics.
- Model arithmetic is not a reliable calculator. Compute with a checked tool and verify with an independent route.
- Standards must be supplied as text and their clauses checked; a remembered clause number is not evidence.
- Verification is layered: execution, static checks, independent calculation, engineer review and staged release each catch different errors.
- The depth of checking should match the cost of error and how easily the output can be checked.

---

## Self-Check

1. What must a technical prompt state that a model cannot reliably infer, and why does omitting it matter?
2. Distinguish a hard constraint from a preference, with an example of each in a technical request.
3. Why is a fluent, confident answer not evidence that a technical output is correct?
4. Explain why tests should be written from the contract rather than from the code.
5. Describe the repair loop. What is required for it to be useful, and what can make it harmful?
6. In the Chen and colleagues study, why did gains depend on the availability of test signals?
7. Explain the pass@k estimator in words, using n = 10 samples and c = 3 passing as the example.
8. What lessons does the Mars Climate Orbiter case give for prompts that involve numbers passed between systems?
9. A model's calculation of a bending moment is correct in its method but contains an error in a unit conversion. Describe two checks that would catch the error before it reaches a safety decision.
10. Why is agreement between two outputs from the same model with the same prompt weak evidence?
11. An engineer cites a clause number from a model's answer. What should be done before the clause is relied upon?
12. Name three layers of verification for generated technical output and say what each is blind to.
13. A team uses a model to draft a design proposal for a new service. Which information should the prompt include, and what should the review focus on?
14. A colleague says that because a generated code change passed the unit tests, it can be merged without review. Evaluate the claim.

### Answer Key

1. The model cannot infer the environment and versions, the exact interfaces, the units and scales, the operating limits and the required failure behaviour. Each omission lets the model choose the most typical option, which may not match the system, and the error may appear only in production.
2. A hard constraint must never be violated, for example "do not change the public signature". A preference should be respected where possible, for example "prefer readable names". Mixing them up leaves the model free to trade away a requirement that mattered.
3. Fluency reflects how the text reads, not whether it satisfies the specification. A wrong answer can be fluent, and a confident tone does not change the calculation or the code's behaviour.
4. Tests written from the code tend to encode what the code does, so they pass even when the code is wrong. Tests derived from the contract state what the system must do, so they can detect a misreading of the requirement.
5. The repair loop returns failing output and error messages to the model, which revises its answer, and the cycle repeats. It is useful when the feedback is informative and the tests are correct. It can be harmful without an attempt limit and a human review, because it can drift towards code that passes tests while violating the contract.
6. The study's repair signal came from execution feedback on test cases. Where unit tests gave a clear signal, as in code translation and Python programming, the gains were larger. In text-to-SQL, where no unit tests were available, the gains were smaller, because the model had less reliable feedback.
7. Generate n = 10 samples and count c = 3 that pass. The estimator asks for the probability that a random set of k samples contains at least one passing sample, computed from the counts. For k = 1 this is simply 3 out of 10, or 0.3; for k = 2 it is about 0.53.
8. The failure came from a value passing silently between two systems that used different units, with no check at the interface. A prompt or specification must declare units at every input and output, and the system must check the unit it receives.
9. One check is a dimensional analysis: write each quantity with its unit and confirm that each equation is consistent. A second is an independent route, such as a hand estimate of the order of magnitude, which would reveal a value off by a large factor, such as one thousand between kilopascals and pascals.
10. Two outputs from the same model with the same prompt share the same errors of method and the same blind spots. Their agreement does not show that either is correct. Independent routes or independent implementations give stronger evidence.
11. The clause must be checked against the standard itself, supplied as text, to confirm that it exists and says what the answer claims. A clause number from memory is not evidence.
12. Execution tests are blind to requirements the tests do not express. Static and type checks are blind to unit errors that are not declared. Independent calculation is blind to errors shared by both routes. Engineer review is blind to conditions it does not examine. Staged release is blind to failures that occur only after release, and it carries real cost when they occur.
13. The prompt should include the problem and its context, the operating conditions, the constraints, the trade-offs to optimise, the failure history and the cost of change. The review should focus on whether the options were correctly constrained, whether the failure modes are realistic, and whether the assumptions hold in the actual operating environment.
14. The claim is weak. Passing tests shows that the code satisfies the tests, but the tests may be incomplete or written by the same process. Review is needed to check the contract, the tests' coverage and the code's fit to the system, and the depth of review should match the cost of an error.

---

## Glossary

| Term | Meaning |
|---|---|
| Acceptance test | A test that states exactly what passing a requirement means. |
| Dimensional consistency | The property that every term in an equation has compatible units. |
| Execution feedback | Results from running code, returned to a model to guide revision. |
| Hard constraint | A requirement that must never be violated. |
| Independent check | A verification that uses a different route to the same answer. |
| Interface | The defined points where one component exchanges data with another. |
| pass@k | The probability that at least one of k samples passes the tests. |
| Repair loop | A cycle in which failing output and errors are returned to a model for revision. |
| Static check | An automatic analysis of code or declarations without running them. |
| Unit mismatch | An error in which a value expressed in one unit is used as though it were in another. |
