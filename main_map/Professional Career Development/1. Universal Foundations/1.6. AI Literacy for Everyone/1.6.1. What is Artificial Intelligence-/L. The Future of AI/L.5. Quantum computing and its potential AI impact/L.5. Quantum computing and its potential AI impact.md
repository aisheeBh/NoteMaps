# L.5. Quantum computing and its potential AI impact

A pharmaceutical chemist wants to know how a candidate molecule will bind to a protein. The question depends on the quantum behaviour of electrons, and a classical computer must approximate it with methods whose cost rises steeply as the molecule grows.

Quantum computing proposes a different kind of machine, one that uses quantum effects to represent and manipulate information. For some problems this could be a large advantage. For many of the tasks that dominate today's AI, including the training of large language models, the advantage is far less clear. The gap between those two statements is what the rest of this account explores.

> **Definition — Quantum computing:** a method of computation that uses quantum-mechanical effects, such as superposition and interference, on units of information called qubits to perform certain calculations in ways classical machines cannot efficiently imitate.

> **Definition — Qubit:** the quantum counterpart of a classical bit. Where a bit is either 0 or 1, a qubit can be placed in a combination of both until it is measured, and qubits can be correlated with one another (entangled).

**Why it matters**

- Quantum hardware is advancing quickly, and claims about it are often made in terms that are hard for non-specialists to check.
- Some AI-relevant tasks, such as simulating molecules and certain optimisation problems, are natural candidates for quantum advantage.
- The technology also threatens current cryptography, which affects every organisation that stores data expected to remain secret for years.
- Investors, managers and researchers need a way to tell credible milestones from exaggerated headlines.

---

## What a Quantum Computer Is and Is Not

### Three ideas that matter

- **Superposition:** a qubit carries amplitudes for both 0 and 1 at once, so a register of qubits represents a combination of many states.
- **Interference:** the amplitudes can be made to reinforce the desired answers and cancel the undesired ones, which is the source of any speed-up.
- **Measurement:** reading a qubit gives one outcome with a probability set by the amplitudes. A quantum computation must therefore be designed so that the correct answer is the most likely outcome when it is read.

> **Key point:** a quantum computer does not try every answer in parallel and then pick the best. The advantage exists only where interference can be arranged to concentrate probability on the right answer, and that is a narrow requirement.

### What it is not

- **Not a faster general computer:** for most everyday tasks, including word processing, databases and web services, a classical computer is faster and cheaper.
- **Not a general AI accelerator:** the algorithms known to give clear speed-ups are specific. Most neural network training consists of multiplying large matrices of numbers, which is a task classical hardware performs very well.
- **Not free of error:** qubits are fragile, and noise destroys quantum information quickly unless it is managed.

---

## The Hardware Problem

### Noise and error correction

- **Physical qubits:** the individual devices, made from superconducting circuits, trapped ions, neutral atoms, photons or other platforms. Each one is sensitive to heat, vibration, stray fields and imperfect control.
- **Logical qubits:** an error-corrected qubit built by spreading one unit of information across many physical qubits, so that errors can be detected and corrected faster than they accumulate.
- **Threshold:** error correction works only when the physical error rate is below a threshold. Above it, adding qubits makes the system worse. Below it, larger encoded arrays can become more reliable.

**Figure 1.** The path from fragile physical qubits to a useful result, with the threshold condition that error correction must meet.

![Figure 1. The path from physical qubits through error correction and a logical qubit to a result](fig-L5-error-correction-path.svg)

### A milestone and its meaning

- **Google's Willow chip:** in December 2024 Google reported a 105-qubit superconducting chip on which larger arrays of encoded qubits, scaling from 3 by 3 to 5 by 5 to 7 by 7, reduced the logical error rate by about half at each step. Google presented the work in a paper in *Nature* and framed operation below the error threshold as a long-standing challenge in the field, which the result addresses.
- **What the result shows:** that the central engineering principle works at small scale on one platform.
- **What it does not show:** that a useful computation with an advantage over classical machines has been run, or that the error rate is low enough for large applications. Practical machines need far more logical qubits running far longer than current demonstrations.

> **Watch out:** a milestone in error correction is a step on a long path. It is not the same as a machine that solves a commercial problem faster than a classical computer.

---

## Where Quantum Advantage Could Matter for AI

### Molecular and materials simulation

- **The problem:** calculating the energy and behaviour of electrons in molecules requires resources that grow very rapidly with system size on classical computers.
- **The promise:** quantum systems can, in principle, represent such interactions more naturally.
- **Relevance to AI:** AI models that predict molecular properties, or that design molecules, could use better training data or better physical models if quantum simulation became practical. The link is indirect: the quantum computer generates data or physics, and the AI model learns from it.

### Optimisation

- **The problem:** choosing the best combination from a very large set of options, such as the best route for a fleet or the best allocation of a portfolio.
- **The promise:** some quantum methods may find good solutions faster for specific structures of problem.
- **The evidence:** for many optimisation problems, the speed-up has not been demonstrated against the best classical methods, which continue to improve. Claims of advantage are often revised when classical algorithms are refined.

### Machine learning

- **Quantum machine learning:** methods that embed data into quantum states and train quantum circuits to classify or generate.
- **The evidence:** several proposals have shown speed-ups for specific mathematical problems, but for typical machine learning tasks on realistic data the advantage is unproven. Some earlier quantum algorithms for data analysis were later matched by classical algorithms after careful analysis, which is a common pattern in the field.
- **The data problem:** loading a large classical dataset into a quantum state can take as long as the computation saves, which removes much of the advantage for data-heavy tasks.

> **Remember:** an AI system's bottleneck is usually the movement and storage of data, not only arithmetic. Quantum speed-ups for arithmetic do not automatically address that bottleneck.

---

## Study Card: Quantum Advantage Claims and Their Revision

**Study card — Sycamore and its successors**

- **Design:** in 2019 Google reported that its 53-qubit superconducting processor, Sycamore, completed a specific sampling task that the company estimated would take a leading classical supercomputer thousands of years.
- **Finding:** the claim of supremacy was widely reported, and later groups argued that classical methods could perform the same task in far less time. The debate over the claim continued for several years.
- **Lesson:** claims of quantum advantage are sensitive to the choice of task, the strength of the classical comparison and the assumptions about hardware. A claim is strongest when the classical comparison is the best available and the task is useful.
- **Caveat:** the task in that experiment was chosen to be hard for classical machines, not to be useful; its value was as a benchmark, not as an application.

---

## The Cryptography Problem

### Why this matters for every organisation

- **Public-key encryption:** much internet security relies on mathematical problems, such as factoring large numbers, that classical computers cannot solve efficiently at practical sizes.
- **The threat:** a sufficiently large, error-corrected quantum computer running Shor's algorithm, published in 1994, could break these schemes. No such machine exists today.
- **Harvest now, decrypt later:** an adversary can store encrypted data now and decrypt it later, so data with a long secrecy requirement is at risk before a quantum computer exists.

### The response

- **Post-quantum cryptography:** new algorithms based on mathematical problems believed to resist quantum attack.
- **Standards:** in August 2024 the US National Institute of Standards and Technology published its first three post-quantum standards: FIPS 203 for key establishment, FIPS 204 for digital signatures based on lattices, and FIPS 205 for hash-based signatures. The institute has since selected a further algorithm for standardisation.
- **Migration:** organisations need an inventory of where cryptography is used, a plan for replacing it and a schedule that matches how long their data must stay secret.

> **In practice:** the most urgent quantum task for most organisations is not buying a quantum computer. It is finding out which systems rely on vulnerable public-key cryptography and planning their migration.

---

## Professional Use Today

- **Research groups** use quantum simulators and cloud-accessible machines to test algorithms and to study hardware; the results are small-scale and often exploratory.
- **Industry pilots** test whether quantum methods can match classical benchmarks on particular problems, sometimes in hybrid workflows where a classical computer does most of the work.
- **Security teams** inventory cryptography and begin migration planning.
- **Strategy teams** track milestones in error correction, logical qubit counts and classical benchmarks, and treat claims with scepticism until they are independently checked.

### A decision framework

1. Identify the specific computational problem and its size.
2. Ask whether the problem has a known quantum algorithm with a proven advantage.
3. Compare with the best classical method available today, including recent improvements.
4. Estimate the hardware requirements, including error correction overhead, and the timeline.
5. Assess whether the data can be loaded and read out without losing the advantage.
6. Decide whether a pilot is worth its cost, and define what result would count as success or failure.

---

## Case study (illustrative): a battery chemistry team

- **Situation:** a battery company wants to find electrolyte molecules that remain stable at high temperatures. Its current search depends on expensive laboratory tests.
- **Problem:** the company's AI model predicts stability from molecular structure, but its training data is small, and the predictions are poor for molecules that differ from known examples.
- **Diagnosis:**
  - The gap lies in the physical accuracy of the calculations used to generate training data.
  - A quantum simulation could, in principle, improve those calculations for some molecules, but the molecules of interest are at the edge of what classical methods handle.
  - The company's laboratory data is the most reliable source it has.
- **Actions:**
  1. The team improves its classical simulations and uses its laboratory results to test them.
  2. It runs a small, bounded quantum pilot on a simplified version of one molecule, with the classical result as the benchmark.
  3. It records the cost, the time and the accuracy of each approach.
- **Result (illustrative):** the classical improvements yield most of the gain. The quantum pilot confirms the approach for a small molecule but does not yet reach the scale needed for the company's candidates.
- **Lesson:** a quantum project is most useful when the question is specific, the benchmark is strong and the team is prepared for the result to be "not yet".

---

## Open Questions

- **When will error-corrected machines run useful computations?**
  - Forecasts vary widely, and the answer depends on engineering progress across several platforms that has not yet been achieved.
- **Which AI tasks will benefit?**
  - Simulation is the strongest candidate; machine learning on typical data is uncertain.
- **Will classical methods keep catching up?**
  - Past claims have been revised by better classical algorithms, and that pattern may continue.
- **How fast will cryptographic migration proceed?**
  - Many systems are hard to inventory, and the deadline depends on how long data must remain secret.

---

## Summary

- **Quantum computing** uses superposition, interference and measurement on **qubits** to solve some problems that classical computers handle poorly; it does not accelerate every task.
- **Error correction** is the central hardware challenge: below a threshold, larger arrays of **logical qubits** can become more reliable; in December 2024 Google reported a 105-qubit chip demonstrating this at small scale.
- The clearest candidates for quantum advantage are **simulation of molecules and materials** and some **optimisation** tasks; evidence for a general advantage in **machine learning** is limited.
- **Data loading** and classical algorithm improvements often erode claimed advantages.
- **Shor's algorithm** threatens current public-key cryptography; in August 2024 NIST published its first **post-quantum standards**.
- Professionals should ask for a specific problem, a strong classical benchmark, a cost estimate and a clear criterion for success.

---

## Self-Check

1. Explain superposition and interference in plain terms, and why measurement limits what a quantum computer can deliver.
2. Why is a quantum computer not a faster general computer?
3. What is a logical qubit, and why is the error threshold important?
4. Describe what Google's 2024 result showed and what it did not show.
5. Why is simulation of molecules a more promising application than general machine learning?
6. Explain the data-loading problem and its effect on quantum machine learning.
7. What lesson does the Sycamore debate teach about quantum advantage claims?
8. Why does an organisation need to act on post-quantum cryptography before a large quantum computer exists?
9. What is "harvest now, decrypt later", and which data is most at risk?
10. A vendor claims its quantum optimiser "beats classical computers". What questions would you ask?
11. Why do classical algorithms sometimes overtake earlier quantum claims?
12. Design a pilot for a quantum project that is capable of failing cleanly.

### Answer Key

1. Superposition lets a qubit carry amplitudes for 0 and 1 together; interference combines those amplitudes so that correct answers reinforce and wrong ones cancel. Measurement gives one outcome with probability set by the amplitudes, so the algorithm must make the right answer the most likely outcome.
2. Quantum advantage exists only for specific problems that can be structured to exploit interference. Ordinary tasks such as databases or web services gain nothing and are often slower or costlier on quantum hardware.
3. A logical qubit is an error-corrected qubit encoded across many physical qubits. Below the threshold error rate, larger encodings suppress errors; above it, adding qubits makes performance worse.
4. It showed that the logical error rate fell as the encoded array grew from 3 by 3 to 5 by 5 to 7 by 7, on one platform, at small scale. It did not show a useful computation with an advantage over classical machines, nor a low enough error rate for large applications.
5. Molecular systems have quantum behaviour that classical methods approximate at growing cost, so a quantum method could be natural. General machine learning on typical data has no clear quantum speed-up, and loading the data is costly.
6. Preparing a large classical dataset as a quantum state can take as long as the computation saves, removing the advantage for data-heavy tasks.
7. Claims depend on the chosen task, the strength of the classical comparison and assumptions about hardware. A claim is strongest when the comparison is the best available classical method and the task is useful.
8. Data encrypted today with vulnerable schemes may be stored and decrypted later, so data needing long secrecy is at risk before a machine exists, and migration takes time.
9. An adversary records encrypted traffic now and decrypts it when a capable quantum computer is available. Data with long secrecy requirements, such as personal health records or state secrets, is most at risk.
10. Ask which problem and size, which classical baseline and whether it was the best available, how the comparison was run, whether results are independently reproduced, what hardware and error correction the claim needs, and what the cost is compared with a classical approach.
11. Researchers often find better classical algorithms or sharper analyses that match the earlier quantum result, so the apparent advantage shrinks.
12. Define the problem, the classical baseline, the metric and the stop criterion before starting; set a budget and a time limit; include a classical benchmark that the pilot must beat; and document the result whether it succeeds or not.

---

## Glossary

| Term | Meaning |
|---|---|
| Entanglement | A correlation between qubits such that the state of one cannot be described independently of the others. |
| Interference | The combination of quantum amplitudes so that some answers reinforce and others cancel. |
| Logical qubit | An error-corrected qubit encoded across many physical qubits. |
| Harvest now, decrypt later | Collecting encrypted data today to decrypt it once a capable quantum computer exists. |
| Physical qubit | An individual quantum device, such as a superconducting circuit or trapped ion, that stores quantum information. |
| Post-quantum cryptography | Encryption and signature methods designed to resist attack by quantum computers. |
| Qubit | The basic unit of quantum information, able to hold a combination of 0 and 1 until measured. |
| Quantum advantage | A demonstrated case in which a quantum computer solves a useful problem better than the best classical method. |
| Superposition | A quantum state that is a combination of several basic states at once. |
| Threshold | The physical error rate below which error correction makes larger quantum systems more reliable. |
