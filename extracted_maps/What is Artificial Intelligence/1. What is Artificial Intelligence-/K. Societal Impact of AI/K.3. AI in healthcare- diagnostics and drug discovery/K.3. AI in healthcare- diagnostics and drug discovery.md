# K.3. AI in healthcare: diagnostics and drug discovery

A radiologist reads a mammogram at the end of a long shift and misses a small cluster of calcifications that a second reader, or a software tool, might have flagged.

A patient's chest X-ray is queued behind hundreds of others, and the report that would have flagged a collapsed lung sits unread for hours. Far from the reading room, a research team spends years and hundreds of millions of pounds testing molecules, most of which fail. AI is being applied to all three problems. In each case the question is not whether the software can perform a task impressively on a benchmark, but whether it changes what happens to patients, safely and for everyone.

> **Definition — Clinical AI:** software that uses machine learning or related methods to support a clinical or biomedical decision, such as reading an image, estimating a patient's risk, prioritising a case, or proposing a candidate molecule, and that is designed to be used under the responsibility of a clinician or researcher.

**Why it matters**

- Healthcare produces very large volumes of images, signals and records, and the people who interpret them are scarce and overloaded.
- The same pattern-finding ability that makes AI useful for a scan can make it confidently wrong on a patient who looks slightly different from the people it was built on.
- Healthcare is a domain where a single error can harm a person directly, so the bar for evidence is higher than in most other applications.
- Drug discovery is a different kind of problem: the cost is enormous and the failure rate is high, so even modest improvements in speed or selection have large economic effects.
- Understanding both the promise and the evidence gap is the working skill of anyone who buys, builds, regulates or relies on medical AI.

---

## Where AI Enters the Clinical Pathway

Medical AI does not replace the whole pathway from symptom to treatment. It occupies specific steps, and each step has its own task, its own error types and its own consequences when it fails.

### The main families of application

- **Image interpretation** — the most mature area.
  - *e.g.* a model highlights suspicious regions on a mammogram, a chest X-ray or a CT scan and gives a probability that a finding is present.
  - The clinician remains responsible for the report; the model acts as a second reader, a prioritiser or a detector.
- **Risk prediction** — estimating the chance that a patient will deteriorate, be readmitted or develop a condition within a time window.
  - *e.g.* a model that scores hospital inpatients for the risk of sudden deterioration so that nurses can review them earlier.
- **Triage and prioritisation** — reordering a queue so that the most urgent cases are read or reviewed first.
  - *e.g.* a system that moves a suspected intracranial bleed to the top of a radiologist's worklist.
- **Decision support from records** — summarising a patient's history, flagging interactions between prescribed drugs, or suggesting a diagnosis from a list of symptoms.
- **Drug discovery and molecular design** — predicting protein structures, screening very large libraries of compounds, and proposing new molecules with desired properties.
- **Clinical trials and administration** — finding eligible patients, drafting documentation, coding diagnoses and scheduling. These uses are less visible but affect costs and clinician time more than most diagnostic tools do.

> **Key point:** the medical value of an AI tool depends on which step it changes and what the clinician does with its output. A tool that flags a finding for a second reader and a tool that issues an automatic decision are different devices, even if they share the same model.

---

## How Diagnostic AI Is Built

### From labelled images to a model

- **Training data:** a collection of past cases, each with an image and a label, usually assigned by specialists.
  - The label is often a reference standard such as a biopsy result, a follow-up outcome or a consensus read by several experts.
  - The quality of this reference matters as much as the number of images.
- **Learning:** a deep neural network adjusts millions of internal weights until its output matches the labels on the training cases.
- **Output:** most systems produce a score or a probability rather than a diagnosis. The threshold at which the score becomes a positive result is a design choice with clinical consequences.

> **Definition — Reference standard:** the best available way of establishing the true condition of each case, against which an AI tool's output is compared. Its quality sets a ceiling on any claim of accuracy.

### Measuring performance

Accuracy in medicine is rarely a single number. Several measures describe different aspects of a tool's behaviour, and they can move in different directions.

- **Sensitivity** — the proportion of people who truly have the condition that the tool detects.
- **Specificity** — the proportion of people without the condition whom the tool correctly clears.
- **Positive predictive value** — among positive results, the proportion that are true. This depends heavily on how common the condition is in the population being screened.
- **Area under the receiver operating characteristic curve (AUC)** — a summary of how well a score separates cases from non-cases across all possible thresholds. A higher AUC means better separation, but says nothing about the threshold actually used.

> **Watch out:** a high AUC can coexist with poor performance at the operating threshold a hospital actually uses. Always ask which threshold was tested and what sensitivity and specificity it produced.

**Worked example (illustrative figures).** A screening tool is tested on 1,000 women, of whom 10 have cancer.

1. The tool detects 9 of the 10 cancers (sensitivity 90 per cent).
2. Of the 990 women without cancer, it correctly clears 891 (specificity 90 per cent) and wrongly flags 99.
3. Total positive flags: 9 + 99 = 108. The positive predictive value is 9 / 108, roughly 8 per cent.
4. Most positive flags therefore lead to a further test rather than a cancer diagnosis.

The lesson is not that the tool is poor. Positive predictive value is low whenever the condition is rare, so the same tool would look very different in a population with a higher prevalence. Illustrative figures are used here only to show the arithmetic.

---

## Evidence: The Central Question

The critical question for any medical AI tool is whether it improves patient outcomes in real clinical settings, not whether it scores well on a test set. The gap between those two things has been the main story of the field.

**Figure 1.** The four stages of evidence for a clinical AI tool, from accuracy on archived cases to patient outcomes in a randomised trial.

![Figure 1. The four stages of evidence for a clinical AI tool, from accuracy on archived cases to patient outcomes in a randomised trial](fig-K3-evidence-stages.svg)

### Retrospective and prospective evidence

- **Retrospective study** — a model is tested on archived cases, usually from the same institution or a closely similar one.
  - It is cheap and fast, and it is where many early published results come from.
  - It cannot show what happens when clinicians use the tool, because the tool's output was never acted on.
- **Prospective study** — the tool is used in real care, and outcomes are recorded as they happen.
  - It is expensive and slow, but it is the only design that shows the combined effect of the tool and the people who use it.
- **Randomised trial** — patients or sites are randomly assigned to use the tool or not.
  - It is the strongest design for showing a benefit, and the rarest for AI tools.

> **Key point:** a model that performs well retrospectively has shown that it can recognise patterns in the data it was given. It has not shown that using it improves care.

### What the systematic reviews find

- A 2025 systematic review of radiology AI models for CT, MRI and X-ray, registered in advance and following a standard reporting method, found that performance usually fell when models were tested on external data.
  - The median drop in AUC was small, about 0.03.
  - Specificity fell more sharply in some studies, by as much as roughly 24 percentage points.
  - The authors recommended mandatory external validation on diverse cohorts before clinical integration.
- A 2025 meta-analysis of lung cancer imaging studies reviewed 315 studies published up to January 2025.
  - Only six used prospective data; the other 309 were retrospective.
  - The authors called for prospective, multicentre validation before implementation.
- A systematic review of independent external validation of AI screening mammography found small possible gains in diagnostic accuracy, but noted that most validation work was retrospective and carried risks of bias and limited applicability.

> **Watch out:** a result that is "external" is not automatically "prospective". External validation means testing on data from a different site. Prospective validation means testing while care is actually delivered. Many studies are the first kind and far fewer are the second.

### A landmark prospective trial: screening mammography in Sweden

The MASAI trial is one of the largest randomised studies of AI in screening so far. It randomised women in a Swedish public screening programme to standard double reading by two radiologists or to AI-supported screening in which the AI system was used to support the reading.

- **Design:** more than 100,000 women were randomised in the Swedish programme, with the outcome measured in the screening round and in the following interval period.
- **Early results (2025):** an interim analysis in *Lancet Digital Health* reported more detection of in situ cancers in the AI arm, 68 compared with 45 in the control arm, with about half the extra cases high-grade. The authors concluded that AI helped detect clinically relevant cancers while reducing screen-reading workload without increasing false positives.
- **Full results (2026):** the larger randomised analysis, published in *The Lancet*, reported that 81 per cent of cancers were detected at screening in the AI arm (338 of 420) against 74 per cent in the control arm (262 of 355). The primary endpoint, the rate of interval cancers, was non-inferior in the AI arm.
- **Limits:** the study was conducted in one country, with one mammography device and one AI system, and only one screening round. Cost-effectiveness and effects over later rounds still needed study at the time of reporting.

**Figure 2.** Share of cancers detected at screening in the two arms of the full MASAI analysis.

![Figure 2. Share of cancers detected at screening in the two arms of the full MASAI analysis](fig-K3-masai-detection.svg)

> **Watch out:** the MASAI findings are encouraging but specific. They do not show that every AI tool works in every screening programme, and they say little about cost, about false-positive burden in other populations, or about how readers' skills change over time.

---

## Diagnostic AI in Practice

### The reader and the tool

- **Standalone use:** the tool's output determines the result, with no human reading the case. This is the least common design for clinical decisions because it removes the clinician's check.
- **Second reader:** a clinician reads the case and the tool then adds a second opinion. This is a common design in screening.
- **Triage:** the tool sorts cases so that urgent ones are read first. The risk is that cases the tool ranks low may be delayed further, so the ranking must be audited for missed urgent cases.
- **Assistance:** the tool highlights regions while the clinician reads. The effect depends on how the clinician responds to highlights, which is an empirical question.

### Automation bias

- **Automation bias** — the tendency of people to accept a machine's output without adequate independent checking, especially when the machine is usually right.
  - *e.g.* a reader follows a confident algorithmic prompt and does not look carefully at a region the tool did not mark.
- Studies of decision support in other fields have found that clinicians' errors can increase when the tool is wrong, particularly when it is presented as authoritative.
- Automation bias is not solved by telling people to be careful. It is reduced by designs that keep the clinician's independent reading, show uncertainty, and measure the effect of wrong advice on real decisions.

> **Remember:** an AI tool changes the error pattern of the whole team, not only its own output.

### Distribution shift and unequal performance

- **Distribution shift** — a model's performance drops when the patients, scanners, protocols or labelling practices differ from those used in training.
  - *e.g.* a model trained on images from one manufacturer's scanners performs worse on images from another manufacturer, because pixel statistics differ.
- **Subgroup performance** — a tool may be accurate on average but less accurate for particular groups defined by age, sex, skin tone, ethnicity, body habitus or disease severity.
  - Good reporting breaks performance down by these groups, and does not stop at overall averages.
- **Drift over time** — a deployed model can degrade as practice changes, new equipment arrives or the case mix shifts. Monitoring after deployment is therefore part of the evidence, not an optional extra.

**Case study (illustrative): a chest X-ray triage tool in a regional hospital**

- **Situation:** a regional hospital buys a tool that flags likely pneumothorax (collapsed lung) on chest X-rays and moves flagged studies to the top of the reporting list.
- **Problem:** the vendor's evidence comes from a single academic centre with one scanner type. The hospital's portable X-ray machines produce images of a different quality, and the population is older on average.
- **Diagnosis:** before full rollout, the hospital's radiology team runs a local silent evaluation, in which the tool scores cases but its output is not used. They compare its performance on portable and fixed scanners and across age bands.
- **Actions:** the team finds lower sensitivity on portable images and sets a separate threshold for that group. They keep a clinician check for all unflagged cases from the portable machines during the first six months and track delays for urgent cases.
- **Result:** the tool is used with the local threshold and audit. Time to report for flagged studies falls, and the audit shows no missed urgent case that the original workflow would have caught sooner.
- **Side effects / caveats:** the local threshold was tuned on a small sample and needed revision after six months. Staff time spent on the audit was a real cost.
- **Lesson:** a validated tool is not automatically a validated tool in your hospital. Local silent testing and subgroup checks are how clinical AI becomes safe to rely on.

### Worked example: reading the claims in a vendor brochure

1. A brochure claims "99 per cent accuracy in detecting fractures".
2. Ask which measure this is. Accuracy combines sensitivity and specificity, so a tool that clears almost every X-ray can appear accurate while missing fractures.
3. Ask for sensitivity and specificity at the operating threshold, and the prevalence of fractures in the test set.
4. Ask whether the test set came from the same hospitals, scanners and age groups as your own patients.
5. Ask whether any prospective study has measured patient outcomes, or only test-set performance.
6. If the answers are missing or vague, the claim is marketing rather than evidence.

> **Watch out:** an accuracy figure with no prevalence attached is almost uninterpretable. In a population where the condition is rare, a tool that always says "no" can score very high on accuracy.

---

## Drug Discovery and Protein Structure

Drug discovery is a different kind of AI problem. Instead of interpreting one patient's data, the task is to search an enormous space of molecules and biological targets for compounds that might treat disease. The process is long, expensive and mostly failure. AI is most useful where it can make the search cheaper or more accurate at a specific step.

### Why protein structure matters

- A protein's three-dimensional shape largely determines what it does and which molecules can bind to it.
- Determining a structure experimentally, by X-ray crystallography, cryo-electron microscopy or nuclear magnetic resonance, can take months or years for a single protein.
- Before AI systems of this kind, only a small fraction of known protein sequences had experimentally determined structures.

### What AlphaFold changed

- **AlphaFold** is a deep learning system from Google DeepMind that predicts a protein's structure from its amino acid sequence.
- The **AlphaFold Protein Structure Database**, run by Google DeepMind with the European Bioinformatics Institute (EMBL-EBI), was launched in 2021 and expanded in 2022 to over 200 million predicted structures, covering a large share of catalogued proteins.
- The predictions are not experimental measurements. Their confidence varies across the structure, and the database reports a confidence score for each residue so that users can see which regions to trust.

> **Key point:** a predicted structure is a hypothesis about shape. It is most useful for generating and testing ideas, and must be checked experimentally when it guides a costly decision.

### Where AI helps in the drug pipeline

- **Target identification:** finding proteins or pathways whose modification might affect disease.
- **Hit finding:** screening large libraries, real or generated, for molecules that bind a target.
- **Lead optimisation:** adjusting a candidate molecule to improve potency, selectivity and safety.
- **Prediction of properties:** estimating solubility, toxicity or metabolic stability before synthesis.
- **Clinical trial design:** selecting patients, choosing endpoints and predicting dropout.

**Figure 3.** Where AI acts along the early drug discovery pipeline, and the stage where it has changed least.

![Figure 3. Where AI acts along the early drug discovery pipeline, and the stage where it has changed least](fig-K3-drug-pipeline.svg)

| Stage | Traditional approach | AI-assisted approach | Main unresolved issue |
|---|---|---|---|
| Target identification | Large experimental screens and literature review | Pattern search across omics and literature data | Whether a predicted target is causal in people |
| Hit finding | High-throughput physical screening | Virtual screening of very large libraries | Whether virtual hits translate into real binding |
| Lead optimisation | Iterative chemistry and testing | Predicted properties guide design | Accuracy of property predictions for new chemistry |
| Clinical testing | Phased human trials | Patient selection and trial design | Whether AI-selected trials change success rates |

> **Watch out:** AI can make the early stages faster, but a molecule that binds well in a computer model still has to pass safety and efficacy tests in people. The stage where most candidates fail, clinical efficacy, is the one AI has least changed so far.

### Evidence in drug discovery

- Several AI-derived candidate molecules have entered clinical trials, and this is widely reported as evidence of progress.
- Published analyses of early-phase success rates for such molecules have been mixed, and at the time of writing the number of AI-derived drugs approved for routine use is small.
- The fair summary is that AI has changed how quickly candidates are generated and screened, while the evidence that it has shortened or cheapened the whole pipeline to approval is still limited and contested.

**Study card — AlphaFold and the protein structure problem**

- **Question:** can a model predict protein structures accurately enough to be useful, without experimental determination?
- **Method:** a deep learning system trained on known structures and multiple sequence alignments; predictions were evaluated in a community blind assessment of structure prediction.
- **Finding:** predictions for many proteins were accurate enough to be useful, and the team reported a large gain over previous methods in the assessment.
- **Caveat:** prediction quality is lower for some protein types, such as those with flexible regions or those that form complexes with other molecules.
- **Implication:** structure prediction is now a routine input to research, while experimental confirmation remains necessary for decisions that matter.

---

## Regulation and Clearance, Briefly

Regulation of medical AI is a large subject in its own right. What matters here is how regulators shape the evidence that reaches clinics.

- Many AI diagnostic tools are classed as medical devices and must be cleared or approved before use.
- In the United States, the Food and Drug Administration maintains a public list of AI-enabled medical devices that it has authorised. The list had passed 1,400 devices by the end of 2025 by one count, and later snapshots report more than 1,600.
- Most listed devices are cleared through the 510(k) pathway, which relies on showing substantial equivalence to an existing device rather than a new clinical trial. This pathway is a significant reason that many tools reach clinics with mainly retrospective evidence.
- Radiology accounts for roughly three-quarters of listed devices by one published analysis, which explains why most of the evidence discussed above comes from imaging.
- Clearance answers whether a device is safe and performs as claimed in its submitted testing. It does not answer whether the device improves patient outcomes in a particular hospital.

> **Remember:** a regulatory clearance is a minimum, not a proof of benefit. Hospitals that buy tools must still ask what evidence exists for their own population.

---

## Building Confidence in Clinical AI

### What good evidence looks like

- **Representative data:** development and test sets that match the patients and equipment where the tool will be used.
- **External validation:** testing on data from sites that did not contribute to training.
- **Subgroup reporting:** performance broken down by relevant patient and equipment groups, with confidence intervals.
- **Prospective evaluation:** measurement in live care, ideally randomised, with patient outcomes as well as accuracy.
- **Post-deployment monitoring:** ongoing checks for drift, for unexpected error patterns and for changes in how clinicians use the tool.

### Roles and responsibilities

- **Developers** must document intended use, training data, known limitations and the performance measures used.
- **Hospitals** must run local evaluations, set thresholds for their own populations and keep humans responsible for final decisions.
- **Clinicians** must understand what the tool does and does not detect, and must be trained to recognise when its output is probably wrong.
- **Regulators and funders** shape which evidence is required before wide adoption.

> **In practice:** a mature hospital AI programme keeps a register of deployed tools, records which population each was validated on, audits a sample of decisions each quarter, and withdraws a tool when its performance falls below an agreed level.

---

## Open Questions

- **Does AI-supported screening change long-term outcomes, not only detection rates?**
  - Detection and interval cancer rates are measured over short periods. Effects on later rounds, on over-diagnosis and on cost remain to be established.
- **Can prospective evidence be produced quickly enough to keep pace with model updates?**
  - Trials take years, while models can be retrained or updated in months, so a tool may change before its evidence is complete.
- **Do AI tools narrow or widen existing health inequalities?**
  - Tools can improve access in under-served areas, but they can also perform worse for groups under-represented in training data.
- **Will AI shorten drug development, or only shift effort to later stages?**
  - Early-stage speed is clearly improved. Whether this produces more approved drugs, or cheaper ones, depends on clinical success rates that are not yet known.

---

## Summary

- Clinical AI supports decisions in **image interpretation, risk prediction, triage, record-based support, drug discovery and administration**; each step has its own failure modes.
- Accuracy must be read as **sensitivity, specificity, predictive value and threshold together**, with **prevalence** always attached.
- Most evidence for diagnostic AI is **retrospective**; **external validation** often shows a drop in performance, and **prospective** evidence is much rarer.
- The **MASAI** trial in Sweden is a large randomised example, showing gains in detection in one setting, with clear limits on generalisability.
- **Automation bias**, **distribution shift** and **unequal subgroup performance** are the main deployment risks.
- **AlphaFold** and related systems have made protein structure prediction routine, but **clinical efficacy** remains the hardest stage of drug development.
- **Regulatory clearance** is a minimum standard; **local evaluation and monitoring** are what make a tool safe in a particular hospital.

---

## Self-Check

1. Name the four main stages at which AI can enter a clinical pathway, and give one example of each.
2. Explain the difference between a retrospective and a prospective evaluation of a diagnostic model.
3. A model has an AUC of 0.95 on its development data. Why is this not enough to decide whether to use it?
4. Define sensitivity and specificity, and explain why positive predictive value depends on how common the condition is.
5. Using the worked example, explain why most positive flags in a rare-disease screening programme may be false positives even when sensitivity and specificity are both 90 per cent.
6. What is automation bias, and why does it matter more when a tool is usually correct?
7. Describe two ways a model can perform worse in a new hospital than it did in its validation study.
8. What did the MASAI trial show, and what limits its generalisability?
9. What does AlphaFold predict, and why is a predicted structure a hypothesis rather than a measurement?
10. Why has AI changed the early stages of drug discovery more than the clinical efficacy stage?
11. What does regulatory clearance establish, and what does it leave unanswered for a hospital purchasing a tool?
12. A vendor claims "99 per cent accuracy". List the questions you would ask before accepting the claim.

### Answer Key

1. The four clinical uses are image interpretation, risk prediction, triage and prioritisation, and decision support from records. Image interpretation example: a model flags suspicious findings on a mammogram. Risk prediction example: a deterioration score for inpatients. Triage example: moving a suspected bleed to the top of a worklist. Records example: flagging drug interactions.
2. A retrospective evaluation tests a model on archived cases, so it cannot show what happens when clinicians act on the output. A prospective evaluation records outcomes while the tool is used in real care, showing the combined effect of tool and people.
3. A high AUC on development data shows the model separates cases in data it was built on. It does not show performance on external data, at the operating threshold, in a population with a different case mix, or that using the tool improves outcomes.
4. Sensitivity is the proportion of true cases detected; specificity is the proportion of non-cases correctly cleared. Positive predictive value is the share of positive results that are true, so when the condition is rare, even good sensitivity and specificity yield many false positives relative to true cases.
5. In a rare condition, most people are non-cases, so 10 per cent of them being wrongly flagged produces many false positives, while the small number of true cases gives few true positives. The worked example shows 9 true positives against 99 false positives.
6. Automation bias is the tendency to accept a machine's output without adequate independent checking. It matters more when the tool is usually right, because the user learns to trust it and is less alert in the rare cases where it is wrong.
7. Two examples: distribution shift, where different scanners or protocols change the input data; and unequal subgroup performance, where a tool that is accurate on average performs worse for a group under-represented in training data. Drift over time after deployment is a third.
8. MASAI showed more detection of cancers and reduced reading workload in a randomised Swedish screening programme, with interval cancer rates non-inferior in the full analysis. Limits: one country, one device, one AI system, and only one screening round reported; cost and later rounds were not established.
9. AlphaFold predicts a protein's three-dimensional structure from its amino acid sequence. It is a computational prediction with a confidence score per region, so it must be experimentally confirmed for decisions that matter.
10. Early stages involve screening and generating candidates, where computation can be cheap and fast. Clinical efficacy depends on how a molecule works in people over time, which computational models cannot yet reliably predict, so it has changed least.
11. Clearance establishes that a device meets safety and performance standards in its submitted testing, often through substantial equivalence. It does not establish benefit to patients in a given hospital, or performance on that hospital's population and equipment.
12. Sensitivity and specificity at the operating threshold; prevalence of the condition in the test set; whether the test data came from similar hospitals, scanners and patient groups; whether any prospective outcome study exists; and what the false-positive and false-negative rates mean for patients.

---

## Glossary

| Term | Meaning |
|---|---|
| Area under the ROC curve (AUC) | A summary of how well a score separates cases from non-cases across all thresholds |
| Automation bias | Accepting a machine's output without adequate independent checking |
| Distribution shift | A fall in model performance when new data differ from the training data |
| External validation | Testing a model on data from sites that did not contribute to training |
| Positive predictive value | The share of positive results that are truly positive |
| Prospective study | An evaluation in which outcomes are recorded during live care |
| Reference standard | The best available way of establishing each case's true condition |
| Retrospective study | An evaluation on archived cases rather than live care |
| Sensitivity | The proportion of true cases that a tool detects |
| Specificity | The proportion of non-cases that a tool correctly clears |
| Subgroup performance | Accuracy measured separately for defined groups of patients or equipment |
