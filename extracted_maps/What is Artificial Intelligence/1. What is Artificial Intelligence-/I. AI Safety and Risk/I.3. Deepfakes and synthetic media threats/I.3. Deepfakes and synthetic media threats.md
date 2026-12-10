# I.3. Deepfakes and synthetic media threats

In early 2024 an employee of the engineering firm Arup joined a video call with what appeared to be the company's chief financial officer and several colleagues. The people on the screen were AI-generated recreations, and the employee went on to make fifteen transfers totalling about US$25 million.

In the same year a robocall that imitated the voice of President Joe Biden urged New Hampshire voters not to take part in their primary. Both incidents rest on one capability: software that can make a real person appear to say or do something they never said or did.

> **Definition — Synthetic media:** images, audio, video or text that an AI system has generated or substantially altered, rather than recorded or written directly by the person or event they appear to show.

> **Definition — Deepfake:** synthetic media that realistically depicts a real person saying or doing something they did not say or do.

**Why it matters**

- **Fraud scales** — a convincing copy of a trusted person can be produced quickly and cheaply, and used against many targets.
- **Trust in evidence weakens** — recordings once served as strong proof; when fakes are easy to make, genuine recordings lose some of their force.
- **Individuals are harmed directly** — a person's face or voice can be used in sexual imagery, harassment or defamation without their consent.
- **Institutions must respond** — companies, election authorities, courts and regulators all need verification practices that do not depend on looking or listening.

---

## What Counts as Synthetic Media

### Four kinds of output

- **Faces** — still images of people who do not exist, or of real people placed into new scenes or wearing new expressions.
- **Voices** — speech in a particular person's voice, saying words they never spoke. This is often called **voice cloning**.
- **Video** — moving images in which a real person's face, lips or body are altered, or in which an entire scene is generated.
- **Text** — written material produced by a language model. Machine-written text raises its own concerns, but the discussion here concentrates on images, audio and video, where the thing being faked is a person's face or voice.

**Figure 1.** The main kinds of synthetic media and the human features they copy (schematic).

![Figure 1. The main kinds of synthetic media and the human features they copy](fig-I3-scope.svg)

### Edited real media and wholly generated media

- **Manipulated real media** starts with a genuine recording and changes part of it: a swapped face, a lip movement dubbed onto new words, a cut edit that changes the meaning.
  - Simple edits that take real footage out of context are sometimes called **cheapfakes**. They require little technology and are often as misleading as AI-generated content.
- **Wholly generated media** starts from nothing: a model produces the whole image, clip or voice recording.
- **Why the distinction matters:** harm depends on what the audience believes, not on how the content was made. But the distinction matters for detection, because the two kinds leave different traces.

> **Watch out:** "AI-generated" and "fake" are not synonyms. Many synthetic items are harmless, such as dubbing, accessibility voices or film effects. The problem is deception, not generation.

---

## How the Technology Works

### Learning patterns from examples

- **Training** — a generative model is shown very large collections of images, audio or video and learns the statistical regularities of faces, voices and scenes.
- **Generation** — once trained, it produces new material that shares those regularities but does not copy any single source.
- **Generative adversarial networks (2014)** — Ian Goodfellow and colleagues proposed two networks trained against each other: a generator that produces samples and a discriminator that tries to tell them from real data. The contest pushes the generator towards realism.
- **Diffusion models** — the now-common approach for images starts from random noise and removes it step by step, guided by what the model learned from data.
- **Voice cloning** — a model learns a speaker's timbre, accent and rhythm from recorded samples, then speaks new sentences in that voice. Quality depends on the amount and cleanliness of the samples, and modern systems can work from short recordings.
- **Face and lip manipulation** — models map one person's expressions or mouth shapes onto another person's footage, so that the new speech appears to come from the original face.

### Learning to spot the fake

- **Classifiers** — a detector is trained on labelled examples of real and synthetic material and learns statistical traces that generation tends to leave, such as unusual textures, inconsistent lighting, or irregularities in the frequency patterns of an image.
- **Physiological cues** — early detectors looked for signs such as unnatural blinking or missing pulse signals. Later generators reproduced these cues, so the signals stopped being reliable.
- **The arms race** — every improvement in detection gives generators a target to learn to avoid. A detector trained on one generator's output often performs worse on output from a newer or different one.

**Figure 2.** Generation and detection pursue each other; detection never settles the contest (schematic).

![Figure 2. Generation and detection pursue each other](fig-I3-detection-loop.svg)

**Study card — Buolamwini and Gebru (2018), "Gender Shades"**

- **Design:** three commercial gender-classification systems were tested on face images grouped by skin type and by gender, published in the *Proceedings of Machine Learning Research*.
- **Results:**
  - darker-skinned women were the most often misclassified group, with error rates of up to **34.7%**;
  - lighter-skinned men had error rates of up to **0.8%**.
- **Significance:** a system that looks accurate on average can fail badly for particular groups. The same kind of uneven performance must be tested for in detectors, which are also trained on face data and used on varied people, devices and video quality. Whether a given detector shows such gaps is an empirical question that each detector must answer for itself.

> **Key point:** a detector produces a **score**, not a verdict. A score near the threshold tells you that the item is uncertain, and an overconfident reading of a score can wrongly accuse a genuine recording.

---

## The Threats

### A map of harms

| Threat | Who is harmed | How it works | Typical defence |
|---|---|---|---|
| Fraud and impersonation | Employers, banks, families, customers | A trusted voice or face asks for money, data or access | Call-back to a known number; agreed verification steps |
| Non-consensual intimate imagery | Individuals, mostly women and girls | A real person's face is placed into sexual content | Takedown processes; criminal and civil remedies; platform rules |
| Political manipulation | Voters, candidates, election authorities | A fake recording of a candidate or official is spread before an election | Rapid rebuttal; election-law rules; provenance on official media |
| Erosion of trust | Anyone relying on recordings as evidence | Genuine evidence is doubted because fakes exist | Provenance of original recordings; corroboration; courts' evidence rules |

**Figure 3.** Two routes from synthetic media to harm: fabrication, and the liar's dividend (schematic).

![Figure 3. Two routes from synthetic media to harm](fig-I3-threat-paths.svg)

### Fraud and impersonation

- **Voice and video impersonation** — attackers extend familiar scams, such as a supposed executive asking for an urgent payment, into voice calls and video meetings.
- **Family emergency scams** — a cloned voice of a relative in distress is used to pressure a family member into sending money. These cases have been widely reported; their total scale is hard to measure.
- **Identity checks** — processes that confirm identity by a face or voice can be attacked with synthetic copies, which is why they increasingly add further checks.

### Case study: the Arup video-call fraud (2024)

- **Situation:** an employee of Arup, the engineering firm, in its Hong Kong operations was asked to make a confidential transaction.
- **Problem:** the employee joined a video call with what appeared to be the company's chief financial officer and other staff. They were deepfake recreations.
- **Actions by the attackers:**
  1. the attackers recreated the executives' likenesses and voices (the method has not been publicly detailed);
  2. they held a multi-person call, so the employee saw several familiar faces on screen;
  3. the employee made **fifteen transfers**, over about a week in January 2024, totalling **HK$200 million** (about **US$25.6 million**) to five bank accounts.
- **Result:** police first disclosed the case in February 2024 without naming the firm; Arup confirmed in May 2024 that it was the victim.
- **Caveats:** the account rests on police and company statements, and the investigation was still ongoing when they were made.
- **Lesson:** a video call is no longer proof of identity. Payments and access changes need verification through a channel the attacker does not control, such as calling a number already on record.

### Non-consensual intimate imagery

- **The harm** — a person's face is placed into sexual content they never made or consented to. The material can spread quickly, is hard to remove completely, and causes lasting reputational and psychological damage.
- **Who is targeted** — reported abuse overwhelmingly targets women and girls, including minors.
- **Legal response** — many jurisdictions have added offences covering the creation or sharing of such material, alongside civil remedies and platform takedown duties.

> **Watch out:** a legal prohibition on sharing does not stop creation. Effective responses combine rules on creation, distribution, platform obligations and support for victims.

### Political manipulation

- **Case study: the New Hampshire robocall (2024)**
  - **Situation:** in January 2024, before the New Hampshire presidential primary, voters received robocalls with an AI-generated voice imitating President Joe Biden, urging them not to vote in the primary.
  - **Response:** the US Federal Communications Commission ruled in February 2024 that robocalls using AI-generated voices fall under the rules against unlawful robocalls. It proposed a **$6 million** fine in May 2024 and finalised it in September 2024 against the consultant Steve Kramer. A New Hampshire jury acquitted Kramer of the criminal charges in June 2025, and he has said he will not pay the FCC penalty.
  - **Lesson:** the cost of producing a convincing election fake is low, and a single call can reach thousands of people within hours. Regulators had to apply existing telecommunications rules to a new technology.
- **Contested effect:** whether such material changes votes is hard to measure. Its more certain effects are confusion, harassment of officials and the drain on the time of election staff who must rebut it.

### Erosion of trust and the liar's dividend

- **Chesney and Citron (2019)** — in a law-review article, Robert Chesney and Danielle Citron described a **liar's dividend**: once people know that convincing fakes exist, anyone caught on genuine recordings can claim that the recording is fake.
- **Why it matters** — the benefit goes to wrongdoers who can plausibly deny real evidence, and the cost falls on victims and on courts that must weigh contested material.
- **Evidence limits** — the dividend is a plausible and widely discussed mechanism. How often it succeeds in practice is not well measured.

> **Key point:** synthetic media harms trust in two directions. It makes false evidence easier to create, and it makes true evidence easier to dismiss. The second harm is harder to see and may be the larger.

---

## Detection and Provenance

### Why detection alone is not enough

- **Probabilistic results** — a detector gives a likelihood; a false positive can label a genuine recording a fake and damage its subject, while a false negative lets a fake pass.
- **Re-encoding damage** — uploading to social media compresses and re-encodes video and audio, which can remove the traces a detector relies on.
- **Generalisation** — performance on known generators does not guarantee performance on new ones.
- **Human judgement** — people are poor judges of high-quality fakes by eye and ear, and familiarity with a person's face or voice can make a fake more convincing.

### Provenance: proving where media came from

Provenance reverses the question. Rather than asking whether an item is fake, it records whether a real item can be traced to its origin.

- **Content credentials** — a set of signed metadata attached to media, describing its capture device, the date and the edits applied. The C2PA standard, developed by a coalition of technology and media organisations, defines how such credentials are structured and verified.
- **How a viewer checks** — software reads the credential, checks the signature and reports who made the content and what changed. An item without credentials is not proven fake; it is simply unverified.
- **Limits:**
  - metadata can be stripped when an image is re-saved or shared on a platform that removes it;
  - credentials help only where the chain of devices and software supports them;
  - a signature proves who signed a record, not that the record is true.

**Figure 4.** A provenance chain records origin and edits; a viewer checks the record (schematic).

![Figure 4. A provenance chain records origin and edits](fig-I3-provenance.svg)

### Watermarks

- **Invisible watermarks** — some AI developers embed a hidden signal into the content their systems generate. Google DeepMind, for example, has described its SynthID system in company-reported material.
- **What a watermark proves** — that content was produced by a particular system that embeds the signal. It does not prove that the content is false or that other content is genuine.
- **Limits** — watermarks work only for systems that use them; open-source models can be run without one; and deliberate editing may weaken the signal. Robustness is therefore claimed by the developers and remains a matter for independent testing.

> **In practice:** organisations treat provenance as one layer in a stack: credentials on official media, watermark detection where available, classifier scores as a prompt for review, and a human decision with a documented process behind it.

---

## Legal and Policy Responses

### Using existing law

- **Robocall and consumer rules** — the New Hampshire case showed that existing telecommunications rules can apply to AI-generated voices, even before AI-specific rules are in place.
- **Fraud, defamation and harassment law** — deepfakes can often be prosecuted under laws that predate them, though proving intent and identifying perpetrators remain hard.
- **Specific offences** — several jurisdictions have added offences for non-consensual intimate deepfakes and for election deepfakes.

### The EU AI Act

- **Entry into force** — the EU AI Act entered into force on 1 August 2024.
- **Transparency obligations** — Article 50 requires deployers to disclose that content is AI-generated or manipulated, including deepfakes. These obligations apply from **2 August 2026**.
- **Creative and satirical works** — reduced disclosure duties apply where content is evidently artistic, creative, satirical or fictional, so that the disclosure does not spoil the work.
- **Penalties** — breaches of the transparency rules can be fined up to **EUR 15 million or 3% of worldwide annual turnover**, whichever is higher.
- **Guidance** — the European Commission's guidance on these duties is non-binding; the legal text governs.

**Figure 5.** Key dates in the legal responses discussed above (schematic; dates as stated in the legislation and the cited actions).

![Figure 5. Key dates in the legal responses](fig-I3-legal-timeline.svg)

### Voluntary and organisational frameworks

- **Risk frameworks** — voluntary standards such as the US NIST AI Risk Management Framework 1.0 (January 2023) ask organisations to identify and manage risks from generated content through governance, testing and monitoring, rather than through a legal duty.
- **Industry commitments** — AI developers have made voluntary pledges on provenance and labelling; their scope and enforcement vary and are largely self-reported.

### Case study (illustrative): a finance team's payment rule

- **Situation:** a mid-sized firm's finance team approved payments on the instruction of senior staff, often by phone or video.
- **Problem:** the team had no rule for verifying an unusual request that arrived through a call, so a convincing voice or face was enough to trigger a transfer.
- **Actions:**
  1. the firm required a call-back to a number already on record for any new or unusual payment;
  2. two people had to approve transfers above a set limit, and neither could be the person who made the request;
  3. staff were trained to treat urgency and secrecy as warning signs.
- **Result (illustrative figures):** in the following year, the firm stopped two attempted transfers that came through calls it could not verify.
- **Side effects:** approvals took a little longer, and some senior staff found the rule irritating until they saw the scenario it prevented.
- **Lesson:** the defence against a convincing fake is a process that does not depend on recognising the face or voice.

---

## Open Questions

- **Can provenance work at internet scale?**
  - Credentials must survive re-saving and platform processing, and most content is not yet signed.
- **Will detection keep pace with generation?**
  - The arms race favours whoever moves first, and the balance between the two sides is unclear.
- **Where should the line fall for satire, art and parody?**
  - Disclosure rules that are too strict can burden legitimate creative work; rules that are too loose can allow deception.
- **How large is the liar's dividend in practice?**
  - The mechanism is plausible, but its frequency and effect on outcomes are not well measured.
- **Who should bear the cost of verification?**
  - Platforms, creators, device makers and individuals each have a claim, and the answer shapes how responsibility is shared.

---

## Summary

- **Synthetic media** covers AI-generated or altered faces, voices, video and text; **deepfakes** depict real people doing things they did not do.
- Generation uses learned patterns and models such as **GANs** and **diffusion models**; **detection** is a contest that generation keeps moving.
- Threats include **fraud and impersonation** (the Arup case), **non-consensual intimate imagery**, **political manipulation** (the New Hampshire robocall), and the **liar's dividend**.
- Detection gives probabilistic scores that can fail for particular groups, after re-encoding, or on new generators.
- **Provenance** proves where genuine media came from through signed content credentials; **watermarks** mark content from particular systems. Both are partial.
- The **EU AI Act** requires disclosure of deepfakes from 2 August 2026, with penalties of up to EUR 15 million or 3% of worldwide turnover.
- The strongest practical defence is a **verification process** that does not depend on recognising a face or voice.

---

## Self-Check

1. Define synthetic media and deepfake, and state how they differ.
2. Name the four kinds of synthetic output and one harm each can enable.
3. Why is a cheapfake as misleading as an AI-generated video, even though it uses no generative model?
4. Describe the two networks in a generative adversarial network and what the contest between them produces.
5. Why do detectors often lose accuracy on new generators?
6. What did Buolamwini and Gebru find, and why does it matter for detector testing?
7. Explain why a detector's output should be treated as a score rather than a verdict.
8. Walk through the Arup case: how the attack worked, and what control would have stopped it.
9. What was the New Hampshire robocall, and how did US regulators respond?
10. Define the liar's dividend and explain why it can harm the genuine victims of real recordings.
11. How do content credentials differ from detection, and what are their main limits?
12. What does a watermark prove, and what does it fail to prove?
13. Summarise the EU AI Act's transparency duties for deepfakes, including the creative-work exception and the penalty ceiling.
14. A regional bank receives an urgent video call from a senior director asking it to release funds. Design a verification procedure and justify each step.

### Answer Key

1. Synthetic media is any content generated or substantially altered by AI. A deepfake is synthetic media that realistically depicts a real person doing or saying something they did not. All deepfakes are synthetic media; much synthetic media depicts no real person.
2. Faces: fabricated identities or altered real people, enabling impersonation and sexual or defamatory imagery. Voices: cloned speech, enabling fraud and fake instructions. Video: altered footage, enabling fake evidence and political manipulation. Text: fluent written material, enabling fake statements and scams; this is the least distinctive threat here.
3. Harm depends on what the audience believes. A real clip with a false caption deceives people just as a generated clip does, and it needs no sophisticated model; detection based on generation traces would miss it entirely.
4. The generator produces samples; the discriminator tries to distinguish them from real data. Training pushes the generator to produce samples the discriminator cannot tell from real ones, which increases realism.
5. Detectors learn traces specific to the generators in their training data. New generators may leave different traces, so a detector's accuracy can fall. Re-encoding and compression also remove traces.
6. Commercial gender-classification systems had error rates up to 34.7% for darker-skinned women and up to 0.8% for lighter-skinned men. It shows that average accuracy can hide large gaps, so detectors must be tested across groups and conditions.
7. A score gives a likelihood with uncertainty. A verdict treats it as certain. Acting on a borderline score can wrongly accuse a genuine recording, so decisions need context and review.
8. Attackers recreated executives' likenesses and voices and held a multi-person video call. The employee made fifteen transfers totalling HK$200 million. A control that confirms payment instructions through an independently established channel, such as calling a known number, would have stopped it.
9. An AI-generated voice imitating President Biden urged voters not to take part in the January 2024 primary. The FCC ruled in February 2024 that AI-voice robocalls fall under the unlawful robocall rules, proposed a $6 million fine in May 2024 and finalised it in September 2024 against the consultant involved.
10. The liar's dividend is the benefit gained by denying genuine evidence on the ground that fakes exist. Real victims, such as people whose genuine recordings show misconduct, can be disbelieved, and courts face contested evidence.
11. Detection asks whether an item looks fake; provenance records and verifies where a real item came from. Credentials depend on adoption and survive only if metadata is kept. An unsigned item is unverified, not proven fake.
12. A watermark proves that content was produced by a system that embeds that signal. It does not prove the content is false, true, or unedited, and it applies only to systems that use it.
13. Deployers must disclose AI-generated or manipulated content, including deepfakes, from 2 August 2026. Evidently artistic, creative, satirical or fictional works have reduced duties. Breaches can be fined up to EUR 15 million or 3% of worldwide annual turnover, whichever is higher.
14. Hang up and call back using a number already on record, not one supplied in the request; require a second approver independent of the requester; confirm the instruction through a separate system, such as the bank's internal payment platform; treat urgency and secrecy as warning signs; log the verification. Each step works without relying on recognising a face or voice.

---

## Glossary

| Term | Meaning |
|---|---|
| Cheapfake | Simple, low-technology editing or recontextualisation of real media to mislead. |
| Content credentials | Signed metadata recording a media item's origin and edits, checked by viewers. |
| Deepfake | Synthetic media that realistically depicts a real person doing or saying something they did not. |
| Detection | Analysis that estimates whether a media item was generated or altered. |
| Diffusion model | A generative model that creates content by removing noise step by step. |
| Generative adversarial network | Two networks, a generator and a discriminator, trained against each other. |
| Liar's dividend | The advantage gained by dismissing genuine evidence as fake because fakes exist. |
| Non-consensual intimate imagery | Sexual images of a person created or shared without consent, including synthetic ones. |
| Provenance | Verifiable record of where a media item came from and how it was changed. |
| Synthetic media | Content generated or substantially altered by an AI system. |
| Voice cloning | Generating speech in a specific person's voice from recorded samples. |
| Watermark | A hidden signal embedded in generated content to indicate the system that produced it. |
