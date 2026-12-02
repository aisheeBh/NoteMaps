# L.4. Brain-computer interfaces and AI

A man who has lost the ability to speak because of motor neurone disease sits in a research laboratory with a thin array of electrodes resting on the surface of his motor cortex.

He tries to say a sentence silently. A computer screen shows words as he attempts them, and a speech synthesiser voices the result in a tone close to his own. The sentence is produced from the electrical activity of his brain, interpreted by a machine learning model that has been trained on his own recorded attempts. Brain-computer interfaces, or BCIs, make such exchanges possible, and AI has become the part of the system that turns faint, noisy neural signals into intended action.

> **Definition — Brain-computer interface:** a system that records activity from the nervous system, decodes it into an intended command or message, and sends that output to a device, a computer or the person's own body.

> **Definition — Neural decoding:** the process of estimating what a person intends, perceives or is doing from the pattern of recorded neural activity.

**Why it matters**

- BCIs are being developed first for people who have lost movement, speech or sensation, for whom even slow communication restores a great deal of independence.
- They are also the clearest example of AI working on the boundary between biology and machines, where errors are not merely inconvenient but can affect a person's body and identity.
- The field raises questions about privacy, consent and what counts as a person's own thought that will outlast any single device.

---

## Reading the Brain

### Three broad approaches

The main design choice in a BCI is how close the sensors are to the neurons they record. Closer sensors give clearer signals, but require surgery and carry risks.

| Approach | How it records | Typical strengths | Typical limits |
|---|---|---|---|
| Non-invasive | Sensors on the scalp (electroencephalography, magnetoencephalography) or measures of blood flow | No surgery; safe to repeat; widely available | Signals are blurred by the skull and scalp; low detail and low speed for fine control |
| Partly invasive | Electrodes placed on the surface of the brain under the skull (electrocorticography) | Clearer signals than the scalp; larger area covered | Requires surgery; covers a broad region rather than single neurons |
| Invasive | Microelectrode arrays implanted into the cortex that record the activity of many individual neurons | The most detailed signal; enables fast, fine decoding | Surgery; risk of infection and tissue response; signals can drift or fade over time |

> **Key point:** the choice is always a trade-off between signal quality and the cost, risk and permanence of the implant. There is no single best approach for every purpose.

### What is actually recorded

- **Electrical activity:** neurons communicate by brief electrical spikes, and the population of nearby neurons produces slower field potentials. Electrodes capture either the individual spikes or the summed activity.
- **Blood flow:** activity in an area draws more oxygenated blood to it, a change that some non-invasive techniques measure with a delay of a few seconds.
- **Context:** a recording is always of a particular region during a particular activity, and the same pattern can mean different things in different people.

---

## From Signal to Command

### The processing chain

A BCI is a pipeline, and each stage can introduce errors.

1. **Acquisition:** the sensors record activity, with noise from muscles, electronics and movement mixed in.
2. **Preprocessing:** the signal is filtered, artefacts are removed and channels with poor contact are excluded.
3. **Feature extraction:** the system computes measures that summarise the activity, such as the power in particular frequency bands or the rates of spikes across electrodes.
4. **Decoding:** a model maps the features onto an intended output, such as a cursor movement, a letter or a word.
5. **Output and feedback:** the result drives a device, and the person sees or senses the outcome, which lets them adjust their attempts.

**Figure 1.** The stages of a brain-computer interface, from neural signal to output, with the feedback loop that lets the user adjust.

![Figure 1. The stages of a brain-computer interface from neural signal to output](fig-L4-decoding-pipeline.svg)

> **Remember:** the decoder is the only stage that learns. The others are fixed engineering, so the quality of the decoder and the quality of the feedback determine most of what the user experiences.

### Why AI is central

- **Mapping is unknown in advance:** no one has written down the rule that converts a pattern of neural activity into the intention "move left". The model learns the mapping from examples.
- **Each person is different:** the pattern for a given intention varies between people, between electrode positions and between days.
- **Training requires attempts:** a decoder is usually trained while the person tries to perform the intended action, so that the model can learn which pattern goes with which intention.
- **Adaptation is continuous:** signals drift over days and weeks, so the decoder must be recalibrated, or designed to adapt on its own.

---

## Study Card: Speech Decoding From the Motor Cortex

**Study card — Willett and colleagues (2023), BrainGate collaboration**

- **Design:** a single participant with amyotrophic lateral sclerosis, who could no longer speak clearly, had microelectrode arrays implanted in the area of the brain that controls the articulators of speech. Researchers recorded activity while the participant attempted to say sentences, and trained a model to decode the attempted speech into text.
- **Results:** the system's word error rate was 9.1 per cent on a 50-word vocabulary. On a vocabulary of about 125,000 words, the error rate was 23.8 per cent across all sessions where the participant attempted to speak.
- **Interpretation:** the approach produced usable communication for a person who could not speak, and showed that the error rate rises steeply as vocabulary grows.
- **Caveats:** one participant; a controlled setting with carefully recorded attempts; performance depends on the training data and on recalibration. Later preprints from the same collaboration have reported lower error rates on large vocabularies, but these are not yet established by the same methods across many participants.

**Figure 2.** Word error rates reported for the 2023 speech decoding study, for a 50-word and a 125,000-word vocabulary.

![Figure 2. Word error rates for a 50-word and a 125,000-word vocabulary](fig-L4-error-rates.svg)

---

## What the Systems Can Do Now

### Communication

- **Text entry:** decoders that let people with paralysis write or select characters, with rates that have improved steadily in laboratory studies.
- **Speech:** attempted-speech decoders, which map neural activity to words and then to a synthetic voice.
- **Cursor control:** people with paralysis have used implanted arrays to move a cursor and select targets on a screen, which can then support email, web browsing and simple games.

### Movement and sensation

- **Robotic limbs:** decoders that translate intended movements into commands for a prosthetic arm or a robotic hand.
- **Functional electrical stimulation:** signals from the brain are used to activate a person's own muscles, bypassing a spinal injury.
- **Sensory feedback:** stimulation of sensory areas can produce a sense of touch or pressure, which improves control of a prosthesis. This is an active research area with early results rather than established treatment.

### Non-medical uses

- **Consumer headsets:** non-invasive devices that detect simple signals such as attention or drowsiness, usually with much lower accuracy than clinical systems.
- **Gaming and interface research:** experimental uses with healthy volunteers, which show the principles but seldom reach clinical standards.

> **Watch out:** a consumer headset that reports "focus" or "relaxation" measures a proxy from the signal. It does not read thoughts, and its scores should not be treated as a clinical or personnel assessment.

---

## Clinical and Regulatory Status

### Where trials stand

- **Research trials:** implanted BCIs are being tested in small numbers of people in several countries, with regulators allowing early studies under investigational device exemptions.
- **Limited clearances:** one company's thin-film electrode device has received US clearance for surgical use over periods of up to thirty days, which is not the same as a permanent implant for daily use.
- **Market approval:** no implanted BCI for long-term everyday use had been confirmed as approved by the US Food and Drug Administration in the sources reviewed. This status changes quickly, and later regulatory decisions would supersede it.

### What the trials measure

- **Safety first:** infections, device failures, tissue responses and the need for removal.
- **Function:** the accuracy, speed and reliability of communication or control, measured in the person's home and daily life rather than only in the laboratory.
- **Stability:** how long the signal and the decoder remain usable without re-calibration.
- **Quality of life:** whether the person's independence and wellbeing improve in ways they value.

---

## Mechanisms and Limits

### Why decoding is hard

- **Signal-to-noise:** the signals from individual neurons are small and are mixed with noise from muscles, electronics and other brain activity.
- **Drift:** the position of electrodes relative to neurons shifts slightly, and the tissue around them changes, so the same pattern can produce different readings.
- **Ambiguity:** different intentions can produce similar patterns, and an error can be a plausible but wrong word.
- **Training burden:** a decoder often needs many sessions of calibration, which takes time and effort from the participant.

### Why AI helps and why it can mislead

- **Helpful:** learning models can find patterns across many channels that simple rules would miss, and can adapt to drift.
- **Misleading:** a model can produce fluent output that feels like the person's intention even when the decoder has guessed. A language model used to correct decoded text can add words the person did not mean, which is a form of autocompletion that must be disclosed.
- **Verification:** the user needs a way to check and correct output, and the system should show uncertainty rather than present guesses as confident text.

---

## Ethics, Privacy and Identity

### Neural data

- **Sensitivity:** neural recordings can reveal information about a person's health, attention, emotional state and possibly intentions, so they warrant strong protection.
- **Ownership and use:** questions arise about who owns the recordings, whether they may be used to train models, and whether a company can continue to hold them after a device is removed.
- **Legislation:** several jurisdictions have begun to consider neural data as a special category of personal data. The details differ, and the field is changing.

### Agency and identity

- **Authorship:** when a decoder completes a sentence, whose words are they? The answer matters for the person's dignity and for legal responsibility.
- **Identity drift:** a person who relies on a device for communication may find that the device's style or defaults shape their expression.
- **Consent over time:** consent given before implantation may not cover later uses of the device or the data it produces, so ongoing and specific consent is needed.

### Safety and access

- **Cost and maintenance:** implants require surgery, follow-up and eventual replacement, which makes access uneven.
- **Security:** a wireless implant can be attacked, so cybersecurity is part of medical safety.

---

## Case study (illustrative): a communication system for a patient

- **Situation:** a woman in her fifties has lost the ability to speak after a stroke and uses an eye-tracking device to type slowly. She joins a clinical study of a brain implant for speech.
- **Problem:** her existing device works, but she wants to speak in her own voice and in real time during family conversations.
- **Diagnosis:**
  - Her motor cortex still shows clear activity when she attempts to speak, which makes it a candidate for decoding.
  - Her error rate rises with unfamiliar vocabulary, so the team builds a personal vocabulary from her everyday words.
  - The team calibrates the decoder each week to compensate for drift.
- **Actions:**
  1. The team trains the decoder on her attempts during the first month.
  2. The output is shown as text first, with a confidence indicator, and she confirms each sentence before it is spoken.
  3. Her family is involved in choosing the voice and in agreeing how conversation logs are stored.
- **Result (illustrative):** after several months she can hold short conversations at a pace much faster than eye-tracking, with a small share of errors she corrects by confirming each sentence.
- **Side effects:** the implant requires follow-up surgery at one point, and the team must plan for the device's replacement when it ends.
- **Lesson:** the user's control over confirmation, and the quality of the calibration routine, matter as much as the raw accuracy of the decoder.

---

## Professional Use

- **Clinical teams** must plan for training, calibration and follow-up, and for the psychological support that people need when a communication system changes their daily life.
- **Engineers** need measures of accuracy that reflect real use, such as the number of corrections per sentence, not only laboratory word error rates.
- **Data governance staff** must treat neural recordings as highly sensitive and define retention and deletion before any study begins.
- **Investors and buyers** should ask for independent evidence of durability, not only short-term laboratory demonstrations.

> **In practice:** a credible BCI programme reports how often it is recalibrated, how long devices last, what fraction of sessions produce usable output and what happens when the device fails.

---

## Open Questions

- **How long can an implant work reliably?**
  - Evidence on years of use is limited, and biological responses differ between people.
- **Can non-invasive systems reach clinical quality?**
  - The skull limits detail, and advances in signal processing may narrow but not remove the gap.
- **How should neural data be governed?**
  - Law and professional practice are still forming, and the balance between research use and personal control is unsettled.
- **Will bidirectional systems that write signals back to the brain be safe and useful?**
  - Sensory feedback has shown promise in early studies, but long-term safety and effectiveness are unproven.

---

## Summary

- A **brain-computer interface** records neural activity, decodes it into intention and sends the result to a device; **neural decoding** is the step where AI does most of its work.
- The main trade-off is between **signal quality** and the **cost and risk** of implanting sensors: non-invasive methods are safe but blurred, invasive arrays are detailed but surgical.
- The processing chain runs from **acquisition** to **preprocessing**, **feature extraction**, **decoding** and **feedback**; only the decoder learns, and it must be recalibrated as signals drift.
- The 2023 BrainGate speech study reported a **9.1 per cent** word error rate on a 50-word vocabulary and **23.8 per cent** on a 125,000-word vocabulary, in one participant.
- Implanted BCIs are in trials, with some device clearances for limited use; long-term market approval had not been confirmed at the time of writing.
- Neural data is highly sensitive, and questions of authorship, consent and access are as important as technical accuracy.

---

## Self-Check

1. Define a brain-computer interface and neural decoding in your own words.
2. Compare non-invasive, partly invasive and invasive approaches, naming one advantage and one limit of each.
3. What are the five stages of a BCI processing chain, and which of them learns from data?
4. Why must a decoder be recalibrated over time?
5. Explain the difference between a word error rate on a 50-word vocabulary and one on a 125,000-word vocabulary.
6. Why is a single-participant study an important caveat for a speech result?
7. A consumer headset reports "focus". What does it measure, and what should it not be used to conclude?
8. What risk arises when a language model corrects decoded text?
9. Design the consent process for a study that records neural data for two years.
10. Why might laboratory accuracy overstate performance at home?
11. A company promises that a BCI will "read thoughts". How would you test the claim?
12. What would you need to see before recommending a BCI to a family member?

### Answer Key

1. A brain-computer interface records neural activity, decodes it into an intended command or message, and sends the output to a device or the person's body. Neural decoding is the estimation of intention or activity from the recorded pattern.
2. Non-invasive methods avoid surgery but blur the signal through the skull; partly invasive electrodes on the brain surface give clearer signals over a broad area but require surgery; invasive arrays record individual neurons in detail but carry surgical and biological risks and may drift.
3. Acquisition, preprocessing, feature extraction, decoding and output with feedback. Only the decoder learns from data; the others are engineered rules.
4. Electrodes shift relative to neurons, tissue changes and the signal pattern for the same intention varies, so a decoder trained on earlier data becomes less accurate.
5. The two figures measure error on different vocabularies. Error rises with vocabulary size because more words are confusable, so a low error on a small set does not predict performance on a large one.
6. One participant cannot show that the method works for others, and the results may depend on that person's anatomy, condition and training.
7. It measures a proxy, such as an estimated attention level from brain signals, with limited accuracy. It does not read thoughts, and it should not be used for clinical diagnosis or personnel decisions.
8. The language model may add words that the person did not intend, producing fluent but unfaithful text that appears to be the person's own.
9. Explain the procedures, risks, data uses, retention and deletion, and withdrawal rights in plain language; obtain consent in stages; review consent at intervals; allow the person to stop without losing care; and confirm consent for any new use of data.
10. Home settings include noise, fatigue, changing routines and different tasks, and the decoder was trained under controlled conditions, so accuracy often falls.
11. Ask for a published, peer-reviewed description of what is measured; test it on tasks where the true intention is known and hidden from the device; compare with chance; and check whether the system can be used without training on the individual.
12. Evidence on function and safety from several participants over time; a clear account of surgical risks, follow-up, replacement and cost; the approval status with the regulator; the provider's data policy; and an honest description of what the device cannot do.

---

## Glossary

| Term | Meaning |
|---|---|
| Brain-computer interface | A system that records neural activity, decodes it into a command or message and sends the output to a device. |
| Calibration | Adjusting a decoder to a person's current signals, often at the start of a session or on a schedule. |
| Electrocorticography | Recording electrical activity from electrodes placed on the surface of the brain under the skull. |
| Feature extraction | Computing summary measures from raw neural signals for use by a decoder. |
| Neural decoding | Estimating a person's intention or activity from the pattern of recorded neural signals. |
| Neural data | Information recorded from the nervous system, treated as sensitive personal data. |
| Signal drift | Gradual change in recorded signals over time, caused by electrode movement or tissue changes. |
| Word error rate | The share of words in decoded output that differ from the intended words. |
