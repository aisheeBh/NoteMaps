# K.5. AI in criminal justice: risk scores and controversy

A judge deciding whether a person waits for trial at home or in jail may be shown a single number from one to ten. A parole board may see a similar score before deciding whether to release someone. A police force may direct patrols to streets that a software system has flagged for future crime.

In each case a statistical model has been placed inside a decision that changes how long a person spends in custody, where they are sent, and whether they are trusted by the state. The tools are often sold as more objective than human judgement. Their critics argue that they inherit the biases of the records they learn from and hide those biases behind the authority of a number.

> **Definition — Risk assessment instrument:** a standardised tool that estimates the probability that a person will show a specified future outcome, such as failing to appear in court, being rearrested, or being convicted of a new offence, and that is used to inform a decision about that person.

**Why it matters**

- Criminal justice is one of the few areas where a prediction directly limits liberty, so errors have immediate and sometimes irreversible costs.
- Risk tools are used at many points in the process, which means one flawed model can affect a very large number of decisions.
- The debate is not only about whether a tool is accurate. It is about which kind of error matters most, who bears it, and whether the tool's outputs can be checked by the people they affect.
- The controversy has shaped how governments, courts and technology companies think about AI in high-stakes settings, and it has produced some of the clearest public examples of the trade-offs that every automated decision system faces.

---

## Where Risk Scores Sit in the Justice Process

Risk tools are not one thing. They appear at several stages, and each stage asks a slightly different question.

### Pretrial decisions

- **Question:** should a person charged with an offence be released before trial, and on what conditions?
- **Typical outcomes predicted:** failure to appear at a court date, and rearrest for a new offence while released.
- **Typical use:** the score is one input to a bail or release decision, often alongside the charge and the defendant's record.

### Sentencing

- **Question:** what sentence, supervision level or programme is appropriate?
- **Typical outcomes predicted:** reconviction over a set follow-up period.
- **Typical use:** a score may guide the choice of supervision intensity, or be presented to the judge as context at sentencing. Its legal weight varies by jurisdiction.

### Parole and release

- **Question:** is a person who is already in custody ready for release, and what conditions should apply?
- **Typical outcomes predicted:** reoffending after release, and violations of supervision conditions.

### Supervision and case management

- **Question:** which people on probation or parole need more contact, treatment or monitoring?
- **Typical use:** here the score is often less about gatekeeping and more about allocating limited staff time. This is the setting where a score is most likely to be presented as help rather than as a verdict, which makes its errors harder to see.

> **Key point:** the same tool can carry very different consequences depending on whether it decides a release, a sentence or the allocation of attention. A score that feels advisory to a case manager can become decisive if no one is expected to override it.

---

## How a Risk Score Is Built

A risk score is a prediction learned from historical records. Its quality depends on three choices: what goes in, what the model is trained to predict, and how the outcome is recorded.

### Inputs

- **Criminal history:** counts of past arrests, charges, convictions and prison terms.
- **Age and age at first offence:** among the strongest and most widely used predictors in the research literature.
- **Questionnaire items:** answers about employment, housing, substance use, family and attitudes, often completed in an interview.
- **Other administrative data:** in some systems, school records, prior supervision outcomes or local data.

### The target variable

- **Definition — Target variable:** the outcome the model is trained to predict, in the historical data.
- The most common targets are rearrest and reconviction. Neither is a direct measure of whether a person committed a crime.
- An **arrest** records that police took action, which depends on where officers patrol, which offences are reported and how contact with the police is recorded.
- A **conviction** records a prosecutorial and judicial decision, which depends on charging practice, plea bargaining and the availability of evidence.
- The model therefore learns to predict the recorded outcome. Where the recorded outcome is a noisy or unequal proxy for offending, the prediction inherits that noise and inequality.

> **Watch out:** "recidivism" in a risk tool usually means "recorded reoffending within a defined period", not "committed a crime". The gap between those two things is the root of much of the controversy.

### Building and scoring

1. Historical cases are collected, with inputs and recorded outcomes for people followed over a fixed period.
2. A statistical model, often a logistic regression or a related method, is fitted to estimate the probability of the outcome from the inputs.
3. The probabilities are converted into bands, such as low, medium and high, or a score from one to ten.
4. The bands are checked on a different sample to estimate how well they discriminate between people who do and do not go on to the outcome.

> **Key point:** a score measures how well the model separates people with the recorded outcome from people without it, within the population the data came from. It says nothing by itself about whether the outcome was fair to record, or whether the population has changed since.

### Discrimination and calibration

- **Discrimination** asks whether people who go on to the outcome tend to score higher than people who do not. It is often summarised by the area under the receiver operating characteristic curve (AUC), where 0.5 is no better than chance and 1.0 is perfect.
- **Calibration** asks whether the scores mean what they say. Among people given a score of a particular band, does about the stated share go on to the outcome?
- A tool can be well calibrated overall and still make different kinds of error for different groups. Much of the later dispute turns on this point.

---

## The COMPAS Controversy

The most influential dispute about risk tools concerns COMPAS, a commercial instrument developed by Northpointe, now part of Equivant, and widely used in several US states. The dispute became public in 2016, when the journalism organisation ProPublica published an analysis of scores given to defendants in Broward County, Florida.

### The 2016 analysis

- **Data:** ProPublica examined the scores of more than 10,000 criminal defendants in Broward County, and compared the scores with whether those defendants were rearrested within two years.
- **Central finding:** among defendants who did not reoffend, Black defendants were far more likely than white defendants to have been labelled high risk. In other words, the false positive rate was higher for Black defendants.
- **Second finding:** among defendants who did reoffend, white defendants were more likely than Black defendants to have been labelled low risk. The false negative rate was higher for white defendants.
- **Interpretation:** the tool made different kinds of mistake for different groups. People who would not reoffend were more likely to be wrongly flagged if they were Black, and people who would reoffend were more likely to be wrongly reassured if they were white.

### The response

- **Northpointe's response:** the company argued that its score was fair in a different sense. A given score meant roughly the same probability of reoffending regardless of the defendant's race. This property is usually called predictive parity, or calibration within groups.
- **Base rates:** the company also argued that the comparison was affected by differences in how often each group reoffended in the data.
- **ProPublica's reply:** the newsroom replied that its analysis was built on the error rates that matter to a person facing a decision, and that the company's measure answered a different question.
- **The disagreement was not a simple error on either side.** Both sides computed correct numbers. They were measuring different properties of the same predictions.

> **Watch out:** the COMPAS dispute is often described as "the tool is biased" or "the tool is fair". Neither summary is precise. The accurate description is that the tool satisfied one fairness criterion that ProPublica did not weigh as heavily, and failed another that ProPublica did.

### Study card: Dressel and Farid (2018)

**Study card — Dressel and Farid (2018)**

- **Design:** researchers compared COMPAS with human participants recruited online, who were given short descriptions of defendants and asked to predict whether they would reoffend.
  - The human participants saw only a small number of features, while COMPAS used many more.
- **Results:** COMPAS was correct in roughly 65 per cent of cases. The human participants were correct at a similar rate, and the study reported that the difference was not significant.
  - A simple model with only two features, age and the number of prior convictions, performed about as well as COMPAS.
- **Conclusion:** a complex, proprietary tool was not clearly more accurate than simple prediction. The authors argued that this called into question the justification for using it.
- **Caveat:** the study was contested. Critics argued that accuracy is not the only purpose of a risk assessment, and that the study's comparison and framing were open to challenge. The finding is best treated as an argument about evidence, not as a settled verdict on any tool.

---

## Fairness Has More Than One Definition

The COMPAS dispute revealed a deeper problem. In a population where two groups reoffend at different rates, it is not possible for a risk score to satisfy every reasonable definition of fairness at the same time. Understanding why is essential to judging any risk tool.

### Three conditions that people want

- **Calibration within groups:** a score of a given value means the same probability of the outcome for each group.
- **Balance for the positive class:** people who will go on to the outcome receive, on average, the same score in each group. In practice this is often expressed as an equal false negative rate.
- **Balance for the negative class:** people who will not go on to the outcome receive, on average, the same score in each group. In practice this is often expressed as an equal false positive rate.

These conditions sound like they should all be achievable. They are not.

### Error rates and predictive value

- **False positive rate:** among people who do not reoffend, the share who are flagged as high risk.
- **False negative rate:** among people who do reoffend, the share who are labelled low risk.
- **Positive predictive value:** among people flagged as high risk, the share who go on to reoffend.
- These quantities are linked. When the underlying rate of reoffending differs between groups, a test cannot keep all of them equal at once unless it is perfect.

> **Definition — Base rate:** the proportion of a population that has the outcome being predicted, such as the share of people in a group who are rearrested within two years.

### Worked example (illustrative)

Suppose a single test has a sensitivity of 70 per cent and a specificity of 70 per cent. In other words, it flags 70 per cent of people who will reoffend and clears 70 per cent of people who will not. Apply it to two groups of 1,000 people with different base rates.

- **Group A (base rate 30 per cent):** 300 people will reoffend and 700 will not.
  - Flagged and reoffended: 210. Missed: 90.
  - Flagged but did not reoffend: 210. Correctly cleared: 490.
  - False positive rate: 210 out of 700, or 30 per cent. False negative rate: 90 out of 300, or 30 per cent.
  - Positive predictive value: 210 out of 420 flagged, or 50 per cent.
- **Group B (base rate 50 per cent):** 500 people will reoffend and 500 will not.
  - Flagged and reoffended: 350. Missed: 150.
  - Flagged but did not reoffend: 150. Correctly cleared: 350.
  - False positive rate: 150 out of 500, or 30 per cent. False negative rate: 150 out of 500, or 30 per cent.
  - Positive predictive value: 350 out of 500 flagged, or 70 per cent.

The test is identical in both groups. Its error rates are identical. Yet among the people flagged, half of Group A reoffend and seven in ten of Group B do. The figure below shows the same numbers.

**Figure 1.** Illustrative counts for one test applied to two groups with different base rates: the error rates are equal, but the share of flagged people who reoffend is not.

![Figure 1. Illustrative counts for one test applied to two groups with different base rates](fig-K5-base-rate-example.svg)

> **Watch out:** the figures are illustrative and are not drawn from any real tool. They show the arithmetic of base rates, which can make a tool look "fair" on one measure and "unfair" on another without any change to the tool.

### The impossibility results

- In 2016 and 2017, computer scientists Jon Kleinberg, Sendhil Mullainathan and Manish Raghavan proved that the three conditions above cannot all hold together, except in highly constrained special cases.
  - Those special cases include a perfect predictor, or groups that have the same base rate.
  - The result is a theorem about the mathematics of prediction, not a claim about any particular tool.
- Alexandra Chouldechova, in 2017, reached a closely related result for the combination of predictive parity, equal false positive rates and equal false negative rates. Where the base rates differ, these cannot all hold together.
- The practical consequence is that a fairness audit must choose which property to prioritise, and that choice has moral and legal content. It cannot be settled by a technical check alone.

> **Key point:** the COMPAS dispute was not a case where one side was right about the numbers and the other wrong. It was a dispute about which of several incompatible standards a fair decision should meet.

**Figure 2.** The three fairness conditions and why they cannot all hold when base rates differ.

![Figure 2. The three fairness conditions and why they cannot all hold when base rates differ](fig-K5-fairness-tradeoff.svg)

### What the trade-off means for practice

- Designers can choose a threshold that equalises false positive rates, accepting that predictive value will differ.
- They can choose one that equalises predictive value, accepting that false positive rates will differ.
- Either choice affects who is detained or supervised more often, so the choice is a policy decision as well as a statistical one.
- Several jurisdictions have responded by publishing which measures a tool was checked for and by requiring that its validation reports show them.

---

## Predictive Policing and Feedback Loops

Risk tools make predictions about individuals. Predictive policing systems make predictions about places and times. The same concerns about training data arise, with an added problem: the system's output influences the data it will be trained on next.

### What predictive policing does

- **Hot-spot prediction:** the system forecasts where crimes recorded in the past are likely to occur, and patrols are directed to those areas.
- **Person-based prediction:** some systems have attempted to identify people likely to be involved in violence, based on networks of association and arrest records. These are the most contested variant, because the person is the unit of prediction and the consequences fall on individuals.

### Study card: Lum and Isaac (2016)

**Study card — Lum and Isaac (2016)**

- **Design:** the researchers examined a predictive policing system, PredPol, using drug-offence records from a city in the United States. They also compared the predicted pattern of crime with an estimate of where drug use occurs, drawn from survey data.
- **Results:** the model directed attention to areas where police had recorded arrests, which were concentrated in neighbourhoods with more policing. Simulated predictions repeated the pattern of past recorded arrests rather than tracking the estimated spread of drug use across the city.
- **Conclusion:** when a system learns from data generated by the policing it is used to direct, it can reinforce existing patterns of enforcement and call them evidence of crime.
- **Caveat:** the analysis was a simulation on one dataset. The core mechanism, that recorded crime measures enforcement as well as offending, is the part of the argument that carries over to other systems.

### The feedback loop

1. Patrols are sent to an area because the model predicts crime there.
2. More officers in the area make more recorded arrests, including for low-level offences.
3. The new records confirm the prediction, and the model directs even more patrols to the same area.
4. Areas that were patrolled less produce fewer records, and the model appears to be right about them as well, because it is measuring where it looked.

> **Watch out:** the loop does not require any malice. It arises from a sensible-looking procedure applied to data that reflects past enforcement. The remedy is to audit the data generating process, not only the model's accuracy against its own labels.

### Case study (illustrative): A city reviews its patrol algorithm

- **Situation:** a city police department adopts a hot-spot system that is reported to reduce burglary in the pilot areas.
- **Problem:** an independent review notices that the pilot areas received much more patrol time than comparison areas, and that most of the recorded offences in those areas were minor drug and public-order arrests.
- **Diagnosis:**
  1. The outcome used to train the model was recorded arrests, not reported burglaries.
  2. Patrol intensity, which the model had caused, was not included in the analysis.
  3. The apparent reduction in burglary could not be separated from changes in patrol strength and reporting.
- **Actions:** the department switched its training outcome to reported victimisation for the relevant offences, ran a randomised comparison of patrol strategies for a defined period, and published the methods.
- **Result:** the reviewers found the effect of the system on burglary was much smaller than the original report had suggested and could not be distinguished from the change in patrol intensity.
- **Lesson:** a prediction system can change the behaviour it is meant to measure. The evidence for its benefit must come from a design that separates the two.

---

## Facial Recognition in Investigations

Facial recognition is not a risk score, but it enters the same justice process and raises related issues. A system compares a face in a photograph, often from a crime scene or a camera, against a database and returns candidate matches for a human to review.

### Why error matters here

- A match is a suggestion, not an identification. Its reliability depends on image quality, the size of the database searched, and the threshold chosen for returning results.
- Independent testing by the US National Institute of Standards and Technology has found that many face recognition algorithms show differences in error rates across demographic groups, although the size and direction of those differences vary widely between algorithms.
- The practical risk is that a match returned by software is treated as stronger evidence than it is, and that a weak lead becomes the basis for an arrest.

### Study card: NIST face recognition vendor testing

**Study card — NIST face recognition vendor testing**

- **Design:** the US National Institute of Standards and Technology evaluated a large number of commercial face recognition algorithms on standard test sets, measuring false positive and false negative rates for different demographic groups.
- **Results:** a substantial share of the algorithms tested showed higher false positive rates for some demographic groups than for others. The size of the difference varied greatly between algorithms.
- **Conclusion:** accuracy is not a single property of a technology. It depends on the algorithm, the data it was tested on, the image conditions and the decision threshold.
- **Caveat:** laboratory results on standard test sets do not guarantee performance on the poor-quality images that police often use.

### Case study: Robert Williams and the Detroit Police Department

- **Situation:** in 2020, Robert Williams was arrested at his home in Farmington Hills, Michigan, over a 2018 theft of watches from a store in Midtown, Detroit.
- **Problem:** according to the amended complaint filed on his behalf, the department's decision to seek an arrest warrant was primarily based on a facial recognition inquiry. The identification was wrong.
- **Diagnosis:** the complaint and later reporting showed that the department had not treated the match as a lead to be checked against other evidence before seeking a warrant. Other known wrongful arrests linked to facial recognition in Detroit involved Black people.
- **Actions:** the case was settled in 2024. The city paid Williams $300,000 and agreed to new limits on the police department's use of the technology.
- **Result:** Detroit police were barred from making arrests based only on facial recognition results, and were required to disclose the technology's known flaws and its use in arrests. An audit of past cases was ordered.
- **Lesson:** the settlement did not ban the technology. It showed that a match can be the sole basis for a serious action unless policy requires independent corroboration, and that the burden of an error falls on the person arrested.

> **In practice:** the professional standard in many agencies now treats a facial recognition match as an investigative lead that must be corroborated before any coercive action. Where a system's output is recorded without the reasons for the decision, the decision cannot be reviewed later.

---

## Evidence and Validation Standards

A risk tool is not validated merely because it works in the data used to build it. Validation asks whether it performs in new samples, in new places, and for the people it will affect.

### What a credible validation involves

- **Out-of-sample testing:** performance is measured on people not used to build the model.
- **External validation:** the tool is tested in a different jurisdiction or time period, because criminal justice practice varies a great deal between places.
- **Subgroup analysis:** discrimination and error rates are reported separately by sex, race or ethnicity, age and other relevant groups, using the fairness measures chosen in advance.
- **Revalidation:** tools are checked again after a period of use, because policing and court practice change and so does the population being scored.

> **Watch out:** a validation study that reports only overall AUC can conceal large differences in error rates between groups. A high overall score is compatible with a tool that is unacceptable for a particular population.

### Pretrial tools

- Pretrial risk assessment has been studied extensively in US jurisdictions, and many validation studies report moderate predictive accuracy for court appearance and rearrest.
- Predictive accuracy is usually reported as moderate rather than high, and results differ between sites.
- The strongest claims are for tools that are used to structure decisions, with explicit limits on how far the score can move a decision, and that are monitored after introduction.

### Standards for public use

- **Disclosure:** the methods, data and fairness measures should be public enough for independent review.
- **Proprietary models:** a tool whose internals are secret cannot be tested by the defence or by independent researchers in the way that a court often requires.
- **Contestability:** a person should be able to see the score, the factors that drove it, and how to challenge the data behind it.

---

## Human Judgement and Courts

The most common answer to the risks of risk tools is that a human makes the final decision. This answer is correct in principle and often weak in practice.

### Why the human check is weaker than it looks

- **Anchoring:** when a score is shown first, decision-makers tend to adjust from it rather than judge the case independently.
- **Accountability:** a judge who departs from a score may be criticised for doing so, while a judge who follows it is protected by the tool.
- **Workload:** when decisions must be made quickly for many people, a score is a way to save time, and the time saved can become a reason not to examine it.
- **Explanation:** a score that cannot be explained in plain terms cannot be meaningfully contested, even by a diligent decision-maker.

> **Key point:** a human who reviews a score is not a safeguard unless they have the information, the time and the institutional support to disagree with it.

### Courts and the right to challenge

- Courts in several countries have considered the use of risk scores in sentencing and have set conditions on their use, including that a score must not be the sole or determinative basis for a decision.
- The main legal question is whether a person can know and contest the information that the decision relies on. Commercial secrecy and technical complexity both make this difficult.
- A recurring question is whether a tool's predictions can justify a penalty for what a person might do rather than for what they did. Many legal systems treat that as a principle that must be respected even when prediction is accurate.

### Watch out boxes for practitioners

> **Watch out:** a tool that is accurate on average may still be unjust in a particular case, because justice is applied to individuals and not to averages.

> **Watch out:** removing race from a model does not remove racial disparity. Other inputs, such as postcode, employment history or prior arrests, can carry the same information.

> **Watch out:** a score that is well calibrated for one population may be miscalibrated after policy changes, such as new bail rules, changes in charging practice or new police deployment.

---

## Open Questions

- **Which fairness criterion should a justice system prioritise?**
  - The mathematics shows that the criteria cannot all hold together when base rates differ, so the choice is ethical and political as well as technical.
- **Can recorded outcomes ever be a fair training target?**
  - Arrests and convictions reflect enforcement as well as offending, and there is no clean replacement that is available at scale.
- **How should a tool's effect on enforcement be measured?**
  - A prediction system changes the data it is trained on. Randomised comparisons are possible but costly and politically difficult.
- **How far can human review correct a biased score?**
  - Evidence on automation bias suggests reviewers often defer to machine outputs, but the strength of this effect across justice settings is still being studied.

---

## Summary

- A **risk assessment instrument** estimates the probability of a future outcome and informs decisions at pretrial, sentencing, parole and supervision stages.
- Risk tools learn from **recorded outcomes**, such as arrests and convictions, which are proxies for offending and reflect enforcement as well as crime.
- The **COMPAS controversy** (2016) showed that the same tool could be described as biased or fair, depending on which fairness measure was used.
- The **impossibility results** of Kleinberg, Mullainathan and Raghavan, and of Chouldechova, show that calibration, equal false positive rates and equal false negative rates cannot all hold together when base rates differ.
- **Base rates** can make a test's predictive value differ between groups even when its error rates are equal.
- **Predictive policing** can create **feedback loops**, in which patrols generate the records that justify more patrols.
- **Facial recognition** matches are leads, not identifications, and the Detroit case showed the harm that follows when a match is treated as sufficient for an arrest.
- Good **validation** uses external and out-of-sample testing, subgroup analysis and revalidation over time.
- **Human review** is a safeguard only when the reviewer has the information, time and institutional support to disagree.

---

## Self-Check

1. Define a risk assessment instrument and name two decisions in criminal justice where one might be used.
2. Explain why a recorded arrest is a weaker target variable than the commission of a crime.
3. In the COMPAS dispute, what did ProPublica measure, and what did Northpointe argue was the correct measure?
4. Why can both sides in the COMPAS dispute have computed correct numbers and still disagree?
5. In the illustrative example, both groups have a 30 per cent false positive rate. Why is the share of flagged people who reoffend different?
6. State the three fairness conditions discussed above and explain when they cannot all hold.
7. Describe the feedback loop in predictive policing and identify the point at which the loop could be broken.
8. Why does a facial recognition match need corroboration before it is used to justify an arrest?
9. A validation report gives an overall AUC of 0.7 for a tool. Name two further analyses you would require before accepting it for use with a particular population.
10. Explain why removing race from a model does not automatically remove racial disparity in its predictions.
11. A court proposes that a risk score may be used only as one factor among several. What risks does this rule address, and what risks does it leave?
12. A policy-maker says that because a risk tool is accurate on average, its use is justified. Give the strongest reply.

### Answer Key

1. A risk assessment instrument is a standardised tool that estimates the probability of a specified future outcome and informs a decision about the person. Two examples are the decision on pretrial release and the decision on parole or supervision intensity. Other valid answers include sentencing and case allocation in supervision.
2. A recorded arrest depends on where police patrol, which offences are reported and how contact is recorded. It records enforcement as well as offending, so a model trained on it learns the pattern of enforcement. The actual commission of a crime is not directly observed.
3. ProPublica measured error rates: the false positive rate and the false negative rate for Black defendants and for white defendants. Northpointe argued that the relevant property was predictive parity, meaning that a given score carried the same probability of reoffending in each group.
4. Both computations are correct, but they measure different properties. One is about who is wrongly flagged among people who do not reoffend. The other is about how often a flag is correct. When base rates differ, these cannot all be equal, so each side can criticise the other's measure while being mathematically accurate.
5. The false positive rate is the same, but the base rates differ. A higher base rate means more of the flagged people will truly reoffend, so the positive predictive value is higher in the group with the higher base rate.
6. Calibration within groups, balance for the positive class (equal false negative rates) and balance for the negative class (equal false positive rates). They cannot all hold when base rates differ, except in special cases such as a perfect predictor.
7. Patrols go to an area because the model predicts crime there. More patrols produce more recorded arrests, which confirm the prediction. The loop could be broken by training on a less enforcement-dependent outcome, by auditing the data generating process, or by allocating patrols in a way that is randomised for evaluation.
8. A match is a suggestion produced under varying image quality and with error rates that can differ between groups. Treating it as sufficient for an arrest converts a weak lead into a serious action, and the person arrested bears the cost of any error.
9. Examples include subgroup analysis of error rates for the relevant groups, and external or out-of-sample validation in the local jurisdiction, with revalidation planned over time. Calibration by group and the choice of fairness measure should also be reported.
10. Other inputs, such as postcode, employment history or prior arrests, can be correlated with race because of past inequalities. The model can therefore reproduce the disparity through proxies.
11. The rule guards against a score being the sole or determinative basis for a decision, which is the most serious risk of automation. It does not address the risk that a human will defer to the score in practice, nor the errors that remain in the score itself.
12. Average accuracy does not show that the error rates or the decisions are fair across groups, and it does not show that a decision about an individual is justified. The strongest reply is that justice applies to individuals, and that an average can hide large harms to a particular group or person.

---

## Glossary

| Term | Meaning |
|---|---|
| Base rate | The proportion of a population that has the outcome being predicted |
| Calibration | The property that a score of a given value corresponds to the stated probability of the outcome |
| Discrimination | The ability of a score to separate people who will and will not have the outcome |
| False negative rate | Among people who will have the outcome, the share given a low-risk label |
| False positive rate | Among people who will not have the outcome, the share given a high-risk label |
| Feedback loop | A cycle in which a model's output shapes the data used to train its next version |
| Predictive parity | The property that a given score carries the same probability of the outcome across groups |
| Predictive policing | The use of statistical models to forecast where or when crime will occur, or who may be involved |
| Recidivism | In risk tools, a recorded return to the justice system within a defined period |
| Risk assessment instrument | A standardised tool that estimates the probability of a future outcome to inform a decision |
| Target variable | The outcome a model is trained to predict in historical data |
