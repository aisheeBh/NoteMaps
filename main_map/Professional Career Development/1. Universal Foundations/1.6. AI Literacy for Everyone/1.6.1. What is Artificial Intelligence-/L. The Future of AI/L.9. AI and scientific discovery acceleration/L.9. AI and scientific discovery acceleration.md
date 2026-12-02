# L.9. AI and scientific discovery acceleration

For fifty years, determining the three-dimensional shape of a protein from its sequence of amino acids was one of biology's hardest problems. A single structure could take a research group months or years of laboratory work with X-ray crystallography or electron microscopy. In 2020 a system called AlphaFold2 predicted structures for proteins with an accuracy that many experimentalists considered a breakthrough, and in 2024 the Nobel Prize in Chemistry was shared between its developers and the computational protein designer David Baker. AlphaFold showed that a machine could help scientists answer a question that had resisted human effort for decades.

It also showed how much of the value lies not in the prediction itself but in what it allows scientists to do next.

> **Definition — AI-accelerated discovery:** the use of machine learning, search or generative models to propose, prioritise or interpret hypotheses, designs and measurements in science, so that the cycle of discovery runs faster or reaches places that unaided search would not.

> **Definition — Hypothesis generation:** the production of candidate explanations or designs that can be tested, which AI systems can now propose at scale in some fields.

**Why it matters**

- Scientific progress drives medicine, materials, energy, agriculture and computing, so changes in the speed of discovery affect almost every other area of this future.
- AI changes the economics of research: a prediction that costs little can guide expensive experiments toward the most promising options.
- The same tools raise questions about reproducibility, credit, validation and the risk of misleading results at scale.

---

## What Changed With AlphaFold

### The problem

- **Protein structure:** a protein's function depends on how its chain of amino acids folds into a three-dimensional shape.
- **The difficulty:** the number of possible folds is astronomically large, and experimental determination is slow and expensive.
- **The long-standing challenge:** a biennial competition, the Critical Assessment of protein Structure Prediction (CASP), had measured progress for decades, and the field had advanced slowly until the late 2010s.

### The breakthrough

- **In 2020** DeepMind's AlphaFold2 achieved accuracy in CASP that many experimentalists judged close to experimental quality for a large share of proteins.
- **In 2021** the developers and the European Molecular Biology Laboratory's European Bioinformatics Institute launched a public database of predictions, which has since grown to more than 200 million protein structures from over a million organisms.
- **Usage:** the Nobel committee reported in 2024 that more than two million researchers in 190 countries had used AlphaFold2.

> **Key point:** the value lies in the database as a shared resource, not only in the model. Researchers can check a prediction, use it in their own experiments and build new tools on top of it.

### The Nobel recognition

- **The 2024 Nobel Prize in Chemistry** was split: half to David Baker for computational protein design, and half jointly to Demis Hassabis and John Jumper for protein structure prediction.
- **What the prize recognised:** the ability to predict and to design proteins, which together have opened new routes to medicines, enzymes and materials.

---

## The Discovery Cycle

### Where AI enters

Scientific discovery is a loop: propose a hypothesis, test it, observe the result and revise. AI can enter at each stage.

1. **Propose:** models suggest candidate molecules, materials, mechanisms or equations, drawing on patterns in existing data.
2. **Prioritise:** predictive models rank candidates so that scarce experimental capacity is spent on the most promising.
3. **Test:** automated laboratories run experiments, sometimes with robotic equipment that operates continuously.
4. **Interpret:** models analyse images, spectra and sequences to extract patterns that humans might miss.
5. **Revise:** results feed back into the next round of proposals.

**Figure 1.** The discovery loop, with the points at which AI proposes, prioritises, tests and interprets, and the validation step that determines whether a result is accepted.

![Figure 1. The discovery loop with points where AI proposes, prioritises, tests and interprets results](fig-L9-discovery-loop.svg)

> **Remember:** AI shortens the loop only where testing is fast and cheap enough to keep up. If each test takes months, the proposal stage is no longer the bottleneck, and the loop is limited by the laboratory.

### Where the bottleneck sits

- **Validation:** a proposed candidate must be checked by experiment, which often remains slow.
- **Data quality:** models trained on poor or biased data produce confident errors.
- **Measurement:** many scientific measurements are noisy, and models can fit the noise.
- **Reproducibility:** results from one laboratory may not replicate in another, especially when protocols are not fully documented.

---

## Study Card: Protein Structure Prediction (CASP, 2020)

**Study card — AlphaFold2 at CASP14**

- **Design:** a blind competition in which teams predict protein structures that have been determined experimentally but not published, and the predictions are scored against the experimental structures.
- **Finding:** AlphaFold2 scored well above other entrants, with accuracy that the organisers and many experimentalists described as a major step forward.
- **Interpretation:** the competition showed that a learned model could predict many structures with near-experimental accuracy, which was not expected from earlier methods.
- **Caveats:** predictions are not experiments; accuracy varies by protein and by region of a protein; some proteins in complexes, with ligands or in unusual states remain difficult. The model predicts structures from sequences and related data, not the dynamic behaviour of proteins in a cell.

---

## Other Domains

### Materials

- **Search:** models can propose crystal structures and compositions that might be stable, which narrows the list for laboratory synthesis.
- **Challenge:** a predicted material must be synthesised and characterised, and many predicted compounds turn out to be unstable or difficult to make.

### Weather and climate

- **Forecasting:** learned models have been developed that produce medium-range weather forecasts at much lower computational cost than conventional numerical models, in some measures comparable in accuracy.
- **Caveat:** forecast skill is assessed against established benchmarks, and models have limits in extreme events and in longer ranges.

### Mathematics and algorithms

- **Search for constructions:** some systems have found new examples or improved bounds in specific combinatorial problems, by generating candidates and keeping those that score well.
- **Verification:** where a result can be checked formally, as with a proof assistant, confidence is high; where it cannot, human review remains essential.

### Biology and medicine

- **Drug discovery:** models help prioritise molecules, predict properties and design candidates, but clinical trials remain the decisive test.
- **Genomics:** models that predict the effect of genetic variants help interpret data, though interpretations must be validated.

> **Watch out:** a headline that says "AI discovers a new drug" usually means an early candidate has been proposed. The claim is about the proposal, not about a therapy that has been tested in patients.

---

## Case study (illustrative): a materials laboratory

- **Situation:** a company developing battery electrolytes has a laboratory that can synthesise and test about forty candidate materials a week. Its library of possible compounds runs to several million.
- **Problem:** random or intuition-led testing will explore a tiny fraction of the space before the funding ends.
- **Diagnosis:**
  - A predictive model trained on the company's own test data can estimate stability and conductivity for unseen candidates.
  - The model's accuracy is strongest for compounds similar to those already tested, and weak elsewhere.
  - Each new test result improves the model, so the choice of which candidates to test matters as much as the model itself.
- **Actions:**
  1. The team trains a model on existing results and checks its predictions on held-out compounds.
  2. It uses an uncertainty measure to choose a mix of promising and uncertain candidates for each week's tests.
  3. Results are fed back into the model every week, and failed predictions are analysed for patterns.
- **Result (illustrative):** the laboratory finds two candidates that meet the target within six months, where the previous approach had found none in two years.
- **Side effects:** the team discovers that many predicted compounds fail on a manufacturing property the model did not include, and adds it to the next version.
- **Lesson:** AI accelerates discovery when it is coupled to fast validation, honest uncertainty and a feedback loop that corrects the model's blind spots.

---

## Reproducibility, Credit and Trust

### Reproducibility

- **Models are tools, not authorities:** a prediction must be independently tested before being accepted.
- **Documentation:** training data, code, evaluation protocols and failure cases should be available for others to examine.
- **Benchmarks:** shared benchmarks help compare methods, but they can be overfitted or become outdated.

### Credit and authorship

- **Who discovered it?** When a model proposes a candidate, credit is shared among the model's developers, the scientists who designed the experiment and those who validated the result.
- **Norms are unsettled:** journals and funders are developing rules on disclosure, authorship and the use of AI in analysis.

### Trust and misuse

- **Fabricated results:** generative tools can produce plausible text, figures and data; scientific publishing needs checks that detect fabrication.
- **Dual use:** tools that design molecules or organisms can be misused, which requires governance of the most sensitive capabilities.
- **Overclaiming:** the pressure for attention can lead to exaggerated claims, which damage trust when they fail.

> **Key point:** a result that cannot be checked by others has not yet entered science, however impressive the system that produced it.

---

## Professional Use

- **Research leaders** should invest in validation capacity alongside prediction, since the loop is only as fast as its slowest test.
- **Data stewards** should record experiments in structured form, because models learn from records that others can read.
- **Funders** should measure outcomes that matter, such as validated results and replications, rather than counts of model-generated candidates.
- **Regulators** in medicine and other fields need standards for evaluating AI-derived evidence.

> **In practice:** the most productive teams pair a model with a laboratory process that can reject its ideas quickly, and they publish both successes and failures.

---

## Open Questions

- **Can AI produce ideas that are genuinely new, not only recombinations of known ones?**
  - Evidence so far shows novel candidates in specific domains, but the breadth of genuine conceptual novelty is debated.
- **Will automated laboratories reach the speed needed for AI to scale?**
  - Progress is real, but many experimental steps remain manual and slow.
- **How should credit be assigned?**
  - Norms for authorship and attribution are still forming.
- **Which scientific claims can be trusted when produced by systems that are hard to inspect?**
  - Transparency and independent replication are the main answers, and their practice varies.

---

## Summary

- **AlphaFold2** predicted protein structures with near-experimental accuracy in 2020; a public database now holds over **200 million** structures, and the 2024 Nobel Prize in Chemistry recognised structure prediction and protein design.
- AI can enter the **discovery loop** at proposal, prioritisation, testing and interpretation, but the loop runs only as fast as **validation**.
- Results in materials, weather, mathematics and biology show real progress, with each domain carrying its own validation challenge.
- Claims of AI-driven discovery usually describe a **proposal**, not a tested result; professionals should ask what has been validated.
- **Reproducibility**, **credit** and **misuse** are unsettled and need institutional responses.
- The most productive pattern pairs a model with a laboratory process that can reject its ideas quickly.

---

## Self-Check

1. Why was protein structure prediction a long-standing problem, and what did AlphaFold2 demonstrate in 2020?
2. Describe the five stages of the discovery loop and where AI enters.
3. What is the main bottleneck when AI proposes many candidates?
4. Explain what the CASP competition measures and why blind testing matters.
5. Why does a predicted structure not equal an experimentally confirmed one?
6. What does the 2024 Nobel Prize in Chemistry recognise?
7. A headline says "AI discovers a new drug". What should you check?
8. Describe how a feedback loop can correct a model's blind spots.
9. Why is the public database of predictions important beyond the model itself?
10. How should a research funder evaluate an AI-driven programme?
11. What makes a model-generated result trustworthy enough to enter science?
12. Identify two risks of using generative tools in scientific writing and one safeguard for each.

### Answer Key

1. Protein folding is combinatorially difficult, and experimental determination is slow and costly. AlphaFold2 predicted many structures with accuracy that experimentalists regarded as close to experimental quality, in a blind competition.
2. Propose (candidates generated), prioritise (ranking for testing), test (experiments, often automated), interpret (analysis of results), and revise (feedback into the next round). AI can enter each stage.
3. Validation: candidates must be tested, and if testing is slow, the number of proposals is not the limiting factor.
4. CASP compares predicted structures with experimentally determined structures that were not yet published, scoring accuracy. Blind testing prevents the model from having seen the answers, which makes the comparison credible.
5. A prediction is a model's estimate, which may be inaccurate for some regions or conditions; only experiment confirms the structure, and predicted structures do not capture every dynamic state of a protein.
6. It recognised the development of structure prediction and of computational protein design, which together enabled new routes to proteins for medicine and materials.
7. Whether the candidate has been validated in experiments, whether it has entered clinical trials, what the efficacy and safety evidence is, and whether the claim is about a proposal or a tested therapy.
8. Each experimental result is added to the training data, and failed predictions reveal systematic errors, which the next model version can correct.
9. It gives researchers a shared, checkable resource, enabling independent use, criticism and new tools, which multiplies the value of the prediction.
10. Measure validated results, replications and downstream use, not counts of candidates; check the validation capacity and the quality of documentation.
11. Documented data and methods, independent replication, validation by experiment and transparent reporting of failures, so that others can check the claim.
12. Fabricated or plausible but wrong text, which requires verification of data and references; and undisclosed use of tools, which requires disclosure and author responsibility for every claim.

---

## Glossary

| Term | Meaning |
|---|---|
| AlphaFold | A family of AI systems from DeepMind that predict protein structures from amino acid sequences. |
| Blind test | An evaluation in which the answers are withheld from the system being tested. |
| CASP | The Critical Assessment of protein Structure Prediction, a biennial blind competition. |
| Discovery loop | The cycle of proposing, testing, interpreting and revising hypotheses in science. |
| Hypothesis generation | The production of candidate explanations or designs that can be tested. |
| Protein folding | The process by which a protein chain takes its three-dimensional shape. |
| Replication | Repeating a study or measurement independently to see whether its results hold. |
| Validation | Testing a proposed result by experiment or independent check. |
