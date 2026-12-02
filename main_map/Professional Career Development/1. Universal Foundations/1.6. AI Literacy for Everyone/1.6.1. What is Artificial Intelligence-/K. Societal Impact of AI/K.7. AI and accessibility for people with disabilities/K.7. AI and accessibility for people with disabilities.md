# K.7. AI and accessibility for people with disabilities

A deaf student watches a lecture and sees words appear on the screen a second or two after the lecturer speaks them.

A blind shopper points a phone at a supermarket shelf and hears that the box is a tin of chopped tomatoes, not the tin of beans next to it. A woman who lost her voice to motor neurone disease types a sentence with her eyes and hears it spoken in a synthetic voice that was built from recordings she made before her diagnosis.

None of these tools was designed for an unusual audience alone. Each is an example of artificial intelligence turning something that was inaccessible into something a person can use.

> **Definition — Accessibility:** the degree to which a product, service or environment can be used by people with the widest practical range of abilities, including people with sensory, motor, cognitive and speech impairments, without needing special adaptation.

**Why it matters**

- Disability is common. The World Health Organization estimates that more than one billion people live with some form of disability, so accessibility concerns a very large share of any population, not a niche group.
- AI is unusually well suited to some accessibility problems. Recognising speech, describing images and rewriting text are exactly the tasks on which modern models have improved most.
- The same technology can also create new barriers. Interfaces built with AI can be inaccessible, and AI outputs that look correct can be wrong in ways a disabled user cannot easily detect.
- Accessibility therefore has to be judged at two levels: what AI makes possible for disabled people, and whether AI products are themselves usable by them.

---

## Three Ways of Thinking About Disability

Before looking at any tool, it helps to be clear about what "disability" means, because the answer changes what a good design looks like.

### The medical model

- **Medical model:** disability is located in the person. An impairment, such as blindness or a speech disorder, is the problem, and the remedy is treatment, correction or a device that compensates for the individual.
  - *e.g.* a screen reader is seen as a fix for a blind person, and the website is taken as given.
- The medical model is not wrong about the reality of impairment. Its limitation is that it places all responsibility for adaptation on the individual.

### The social model

- **Social model:** disability is produced largely by barriers in the environment, including buildings, information, attitudes and technology. A person with an impairment is disabled when a design excludes them.
  - *e.g.* a video with no captions excludes a deaf viewer; the same video with captions does not exclude them, even though their hearing is unchanged.
- The social model shifts attention from the person to the design. It asks who is excluded by a product and what would remove that barrier.

> **Key point:** under the social model, an accessibility error is a design error. Adding AI to a product can remove a barrier, or it can create one, and the question is always what the design now requires of the user.

### Universal design

- **Universal design:** designing from the start for the widest range of users, so that accommodations are built in rather than added afterwards.
  - It was developed first in architecture, with the example of a step-free entrance that serves wheelchair users, parents with pushchairs, and people carrying heavy shopping.
  - In digital products, it means a captioned video is designed for everyone, including people in a noisy room or watching without sound.
- Universal design is the aim for AI products. Assistive AI features, which serve a specific need, are a complement to it rather than a substitute.

**Watch out:** the phrase "assistive technology" is sometimes used as if it refers only to specialist devices. In practice, most assistive technology is a general product (a smartphone, a laptop, a television) used with a setting or an add-on, and that distinction matters for AI features that arrive as software updates.

---

## The Accessibility Standard: WCAG

Most public-sector and many commercial obligations for digital accessibility refer to the Web Content Accessibility Guidelines (WCAG), published by the World Wide Web Consortium (W3C). Understanding this standard is the starting point for judging any AI product.

### The four principles

WCAG organises its guidance around four principles, often abbreviated as POUR.

- **Perceivable:** information must be presentable in ways users can perceive. Text alternatives for images, captions for video, and sufficient contrast all serve this principle.
- **Operable:** interface components and navigation must be usable. Everything must work by keyboard, with enough time to act, and without triggering seizures.
- **Understandable:** information and operation must be understandable. Language must be clear and behaviour must be predictable.
- **Robust:** content must work reliably with current and future assistive technologies, such as screen readers and voice control.

**Figure 1.** The four WCAG principles, each with a short definition and an example of the kind of content it governs.

![Figure 1. The four WCAG principles, each with a short definition and an example of the kind of content it governs](fig-K7-wcag-principles.svg)

### Conformance levels

- **Level A:** the minimum; failure to meet these criteria blocks access for some users entirely.
- **Level AA:** the level most legal requirements refer to. It removes many remaining barriers.
- **Level AAA:** the highest level, which is not required across a whole site because some criteria cannot be met for all content.

> **Remember:** WCAG tests whether a page can be used. It does not test whether an AI-generated description is accurate, and that is where AI products need a second layer of checking.

WCAG 2.2 became a W3C Recommendation on 5 October 2023. It extended WCAG 2.1 with nine new success criteria, including requirements about focus visibility and the size of pointer targets. Some of the criteria most relevant to AI interfaces, such as those for consistent help and accessible authentication, concern whether a user can complete a task at all, including tasks that involve a CAPTCHA or a login step.

---

## What AI Does for Each Access Need

AI is not one accessibility technology. It is a set of capabilities that map onto different needs. The table below compares the main needs, the AI approach used, and the risk that most often matters.

| Access need | Typical AI approach | Main risk |
|---|---|---|
| Deaf and hard-of-hearing viewers | Automatic captions and live transcription from speech recognition | Missed or wrong words, delay, and no marking of speaker or tone |
| Blind and low-vision users | Image and scene description from vision-language models, text recognition | Confident but wrong descriptions, missing context, no way to check |
| Users who cannot use a pointer | Voice control, eye-gaze and switch interfaces, predictive text | Misrecognised commands that act on the wrong target |
| People with dyslexia or cognitive disabilities | Text simplification, summarisation, reading support | Changed meaning, lost nuance, over-simplified content |
| People who have lost speech | Speech synthesis, voice banking, predictive phrase selection | Voice that does not match the user, slow composition, misprediction |
| People whose speech is atypical | Speech recognition that adapts to the speaker | Systematically higher error rates for these speakers |

Each row is a different engineering problem, and each carries a different consequence when it fails. The rows are taken in turn below, followed by the accessibility of AI products themselves.

### Captions and transcription

- **Automatic captioning:** a speech recognition model converts audio to text in near real time.
  - It has made captions available for far more video, meetings and lectures than human captioners could cover at reasonable cost.
  - Live captions can be displayed on a phone or in a meeting room, which helps people who are deaf, hard of hearing or working in a noisy environment.
- **What captions leave out:** speaker identity, tone, laughter, background sounds and emphasis are often missing or represented poorly.
- **Error pattern:** speech recognition is most accurate for clear speech in a common accent and recording quality, and least accurate where those conditions do not hold.

> **Key point:** a caption is only as useful as its accuracy and timing. A caption that is 90 per cent right is not a small problem when the eight per cent that is wrong is the name of a medicine or a legal term.

### Image description for blind and low-vision users

- **Image description:** a vision-language model produces a sentence or paragraph describing a photograph, a document page, a chart, or a scene from a camera.
- **Alt text:** the short text alternative placed in a web page so that a screen reader can announce an image. Good alt text states the purpose of an image in its context, which is often different from a literal description.
  - *e.g.* a button showing a shopping basket should be described as "Add to basket", not "A picture of a basket".
- **Where it helps:** reading labels on packaging, identifying objects in a room, describing a shared photograph, or giving the gist of an unlabelled graphic.

Study cards on the reliability of such descriptions are still emerging. The following is representative of the 2025 work.

**Study card — Product recognition from photographs taken by blind users (one 2025 preprint)**

- **Design:** product photographs taken by blind and low-vision people were analysed for recognition by several large vision-language models.
- **Results:** the best model recognised products correctly on clear images at a high rate, but accuracy fell markedly when photographs had blur or rotation, and fell further when several quality problems were present.
- **Conclusion:** the reliability of a description depends on the photograph, and the user usually cannot see whether the photograph was poor.
- **Caveat:** a single preprint of this kind is not settled evidence. It is cited here for the pattern, which other work in the period also reports.

Work from the same year on users' experience points in one direction. In a study at a major accessibility conference, showing several AI-generated variations of a description made users noticeably better at spotting an unreliable claim than a single description did. That finding suggests that the interface, not only the model, decides whether a user can detect an error.

### Screen readers, voice control and text simplification

- **Screen readers:** software that speaks what is on screen. AI can improve them by describing images, summarising long pages, and answering questions about content.
- **Voice control:** speaking commands to operate a device. Speech recognition errors matter more here than in captioning, because a misheard command performs an action.
- **Text simplification:** rewriting text in plainer language, or with shorter sentences, for readers with dyslexia, intellectual disabilities or acquired brain injury.
  - Simplification can help a reader follow a contract, a benefit letter or a medical leaflet.
  - It can also change meaning, dropping a qualification such as "unless" or "only if" that changes a legal outcome.

**Watch out:** a simplified text is not a verified text. Simplification should be checked against the original, and for consequential documents by a person with the relevant expertise.

### Speech synthesis and voice banking

- **Speech synthesis:** the generation of spoken audio from text. Modern neural voices sound far more natural than the robotic voices of earlier decades.
- **Voice banking:** recording a person's voice before it is lost, usually for someone with a progressive condition such as motor neurone disease, so that a synthetic voice can later be built from their own recordings.
- **Why it matters:** a person's voice carries identity. A voice that sounds like the user, rather than a generic one, can change how others respond to them.
- **Risk:** voice cloning technology built for accessibility can be misused to impersonate people, so the same method needs safeguards that are proportionate to the risk.

### Eye-gaze, switch and other interfaces

- Eye-gaze systems track where a person looks and use it to select letters or commands. Switch systems allow one or two deliberate movements to make selections.
- AI contributes by predicting the next word or action, so that a user can select a whole phrase rather than typing each letter.
- The benefit is large for people whose typing speed is limited, because each prediction saves many selections. The risk is that a wrong prediction must be noticed and corrected, which takes effort from a person who may be tired or in pain.

### Prosthetics and assistive robotics

- AI is used in prosthetic limbs to classify muscle signals, and in mobility robots for navigation and obstacle detection.
- These are specialist domains with their own clinical evidence and regulation. They are mentioned here for completeness; the principles of verification and user control apply to them as well.

---

## Speech Recognition and Atypical Speech

Speech recognition is the clearest case of a technology that works well for most people and poorly for some. Many people with speech disabilities, including those with dysarthria following stroke, cerebral palsy or motor neurone disease, speak in ways that standard models were not trained to recognise.

### Dysarthria

- **Dysarthria:** a motor speech disorder in which the muscles used for speech are weakened, slow or uncoordinated. Speech may be slurred, too quiet, too fast, or irregular in rhythm and pitch.
- Dysarthria varies in severity. Mild dysarthria may be understood by most listeners; severe dysarthria may be understood only by familiar people.

### What the evidence shows

Research published in 2025 and early 2026 has tested several commercial and open speech models on dysarthric speech. Several themes recur.

- Commercial speech services perform very well on typical speech, with word error rates below about five per cent in one benchmark, but error rates rise sharply for speakers with dysarthria.
- In one 2025 study, a widely used speech model's average word error rate on a dysarthric benchmark was about 71 per cent. Tuning only the speech encoder on dysarthric data reduced it to about 32 per cent.
- The gains from adapting to a speaker can be large, but they require data from that speaker or from similar speakers, which is not always available.

**Figure 2.** Average word error rate of one speech model on a dysarthric benchmark, before and after tuning the encoder on dysarthric recordings.

![Figure 2. Average word error rate of one speech model on a dysarthric benchmark, before and after tuning the encoder on dysarthric recordings](fig-K7-speech-error.svg)

**Study card — Adapting speech recognition to dysarthric speech (2025)**

- **Design:** a speech recognition model was evaluated on dysarthric speech, then adapted by fine-tuning on dysarthric recordings.
- **Results:** average word error rate fell from about 71 per cent before adaptation to about 32 per cent after tuning the encoder.
- **Conclusion:** the model's failure was largely a failure of training data coverage rather than an inherent limit of the technology.
- **Caveat:** the figures come from one benchmark and one architecture. Results on severe dysarthria remain poorer than results on mild speech, and results differ between test sets.

**Worked example (illustrative figures):** word error rate is the number of substitutions, deletions and insertions, divided by the number of words in the reference transcript.

1. A speaker says 100 words. The system writes 100 words, but 25 of them are wrong: 15 substitutions, 6 deletions and 4 insertions.
2. Total errors are 15 + 6 + 4 = 25.
3. Word error rate is 25 divided by 100, or 25 per cent.
4. The number hides the distribution. If all 25 errors fall on the word "not" in a sentence about a medicine, the average looks moderate while the meaning is reversed.

> **Watch out:** an average error rate is not a measure of usefulness. Two systems with the same word error rate can differ greatly in whether they make the critical words wrong.

### Why speech models fail some speakers

- **Training data bias:** if the recordings used to train a model are mostly from people without speech disabilities, the model learns the patterns of typical speech.
- **Acoustic mismatch:** timing, pitch and articulation differ in atypical speech, and a model tuned to typical timing can insert or drop sounds.
- **Language model over-correction:** a language model may "correct" an unusual but intended phrase into a common one, which changes meaning while looking fluent.

The same mechanisms affect speakers with strong regional or non-native accents. Accessibility and fairness therefore overlap, and the groups affected are often the same.

---

## The Accessibility of AI Products Themselves

An AI feature can be helpful while the surrounding product is inaccessible. Several problems recur.

- **Interfaces:** chat interfaces that update content silently can leave screen reader users unaware that a response has arrived.
- **Controls:** icons without labels, custom widgets that do not respond to a keyboard, and time limits on responses can exclude users who cannot use a pointer or who need more time to read.
- **CAPTCHAs:** tests that require seeing distorted letters or identifying images exclude blind users, and audio alternatives are often weak. Some AI systems now make these tests easier to solve, which is a different problem from accessibility.
- **Alt text quality:** AI-generated alt text is produced at scale and is often generic. A generic description, such as "a person smiling", gives no information about why the image is there.
- **Consent and control:** users need the ability to switch automatic features off, to edit output, and to report errors.

**Watch out:** an AI feature that improves accessibility for one group can reduce it for another. An automatic summary may help a cognitive disability and hinder a screen reader user if the summary replaces the full content without a way to reach it.

---

## The Verification Gap

The most important risk in AI accessibility is one that is easy to overlook. Most people check an AI output by comparing it with what they can see. A blind person cannot do that for a photograph, and a deaf person cannot listen to a recording to check a transcript.

- **Invisible errors:** an error that the user cannot perceive reaches them as fact.
- **Calibrated trust:** a sighted user can check a description against the image and calibrate how far to trust the tool. A blind user has less means of calibration and may trust the tool more or less than it deserves.
- **Harm asymmetry:** a survey of blind and low-vision users reported that they were more likely than sighted users to be affected by errors they could not check. Respondents described mistakes that had real consequences, such as a wrong medicine, a wrong amount on a bill, or a wrong direction.

The figure below shows the path from an AI output to a decision, with the two routes that depend on whether the user can check it.

**Figure 3.** The path from an AI description to a decision, showing how the ability to verify changes the outcome.

![Figure 3. The path from an AI description to a decision, showing how the ability to verify changes the outcome](fig-K7-verification-gap.svg)

> **Key point:** an accessible AI feature needs its own accessible way to verify its output. Reading the description aloud is not enough; the user needs to know how confident the tool is, what it may have missed, and how to ask for another opinion.

### Over-reliance

- **Over-reliance:** accepting an AI output without checking, because the tool is usually right and checking is costly.
  - It is the same tendency that affects sighted users, but its consequences are larger when checking is hard.
- **Interface design:** confident phrasing, a single answer and no indication of uncertainty encourage over-reliance.
- **Mitigation:** present more than one reading where the image or audio is ambiguous, state uncertainty in plain words, and make the original content easy to reach.

Research on users of scene description tools has reported that the variation of descriptions can make users more cautious about unreliable claims. The lesson is that design choices change how people use the tool, not only what the tool produces.

---

## Replacement or Support

A central question for AI in accessibility is whether a tool supports disabled people in doing what they choose, or replaces a service or a relationship that they would prefer to keep.

- **Support:** a captioning tool lets a deaf student follow a lecture alongside their peers, with the same material.
- **Replacement:** an automated system answers a disabled customer's calls instead of a human advisor, because it is cheaper, and the customer loses the option of speaking to a person who understands their needs.
- **Substitution by default:** when an organisation decides that AI will handle accessibility enquiries, the disabled user may be left with the least responsive channel.

> **Remember:** a tool that reduces barriers for a disabled person can still be imposed in a way that removes their choices. Accessibility is about control as well as access.

**Case study (illustrative): A university lecture captioning rollout**

- **Situation:** a university adopts automatic captioning for all recorded lectures. The stated aim is to meet the needs of deaf and hard-of-hearing students.
- **Problem:** the captions are accurate for the lecturers who speak clearly into a good microphone, but poor for lecturers with regional accents, and for students who ask questions from the back of the room.
- **Actions:**
  - Disabled students are asked to test the captions on a sample of lectures, and their feedback is recorded.
  - The university keeps a human captioning service for live lectures in which students with a formal need have requested it, and publishes a route for students to report errors.
  - Lecturers are shown how to use a microphone and to repeat questions before answering.
- **Result:** most errors on technical terms are corrected by a glossary of course vocabulary. Errors on questions from the room remain, because the captions depend on the microphone.
- **Lesson:** captioning is a service with an error profile, and the design of the service, including who checks it and how errors are reported, matters as much as the model.

---

## Design Principles for Accessible AI

The points below follow from the evidence and principles above. They are not an exhaustive standard.

- **Start with the user's own goal.** Ask what the disabled user is trying to do, and whether the AI feature helps that goal or substitutes for it.
- **Involve disabled people throughout.** The principle "nothing about us without us" holds that disabled people should take part in decisions that affect them, not only consult on finished products. Its origin is in the disability rights movement, and it applies directly to AI: people who use a tool should shape how it is evaluated, not only how it is tested.
- **Show uncertainty and provide alternatives.** Where a description or transcript may be wrong, say so, and provide a route to the source material.
- **Test with disabled users, not only on benchmarks.** An average accuracy figure can hide a large gap for a specific group.
- **Keep a human route.** Users should be able to reach a person when the tool fails or when the matter is important.
- **Make the AI feature itself accessible.** Screen reader support, keyboard operation, clear labels and adjustable timing apply to the AI interface as to any other.

---

## Open Questions

- **How should accuracy be measured for disabled speakers and users?**
  - Benchmarks often under-represent severe speech and rare conditions, and most test data are gathered from people who are not disabled.
- **Who should own the error reports from accessibility tools?**
  - When a captioning or description error harms a user, it is not clear whether the developer, the deploying organisation or the user is responsible for correcting it.
- **Will AI close the access gap or widen it?**
  - Where AI lowers the cost of accessibility, more content may become accessible. Where it replaces accessible services, some users may lose access they previously had.
- **How should voice and image generation be governed for accessibility uses?**
  - Voice banking and image description rely on data from disabled people, and the rights to that data and to the resulting voice are not settled in most jurisdictions.

---

## Summary

- **Accessibility** means usability across the widest practical range of abilities, and the **social model** locates disability largely in barriers, including design.
- **Universal design** builds accommodations in from the start; assistive AI features complement it rather than replace it.
- **WCAG** organises accessibility into **perceivable, operable, understandable and robust** principles at levels A, AA and AAA; **WCAG 2.2** became a Recommendation on 5 October 2023.
- AI supports **captioning, image description, voice control, text simplification, voice synthesis and voice banking, and alternative input interfaces**, each with a distinct error profile.
- Speech models perform well on typical speech and much less well on **dysarthric** speech, although adaptation can reduce errors substantially.
- The **verification gap** is the central risk: errors that a sighted user could check are often invisible to a blind or low-vision user.
- **Over-reliance** and **replacement** of human services are the main social risks, and **nothing about us without us** is the principle that guards against them.
- AI products must themselves be accessible, including their interfaces, CAPTCHAs and alternative text.

---

## Self-Check

1. Explain the difference between the medical model and the social model of disability, and give an example of a design that fits each.
2. A video has no captions. Under the social model, where is the barrier located, and what change removes it?
3. Name the four WCAG principles and give one example of a failure for each.
4. What is the difference between Level A and Level AA conformance, and why does WCAG 2.2 matter for AI interfaces?
5. A caption tool has a word error rate of 15 per cent. Why might the average figure be misleading for a medical lecture?
6. Describe the verification gap. Why is it more serious for a blind user checking an image description than for a sighted user?
7. A product replaces its human support line with a chatbot that is faster for most customers. Assess the accessibility trade-offs for disabled customers.
8. Why is a text simplification tool that drops the word "unless" a problem, even if the result is easier to read?
9. Explain how speech recognition can fail a speaker with dysarthria while performing well for most users.
10. Give two reasons why a voice-banking feature should have strong safeguards.
11. What does "nothing about us without us" require of an organisation that is building an AI accessibility feature?
12. An AI alt-text generator writes "a person smiling" for every photo of a staff member. What is wrong, and how would you improve it?

### Answer Key

1. The medical model locates disability in the person and aims at treatment or compensation; a screen reader provided to a blind person as the sole answer to a website reflects it. The social model locates disability in barriers; a website with proper alternative text and keyboard support removes the barrier for everyone who uses a screen reader.
2. Under the social model the barrier is in the video, which delivers information only through sound. Adding accurate captions, ideally with a transcript, removes the barrier without any change to the viewer's hearing.
3. Perceivable (information can be perceived, e.g. text alternatives for images); operable (controls work by keyboard, with enough time); understandable (clear language and predictable behaviour); robust (works with assistive technologies). A failure example for each: an image with no alt text; a menu that only works with a mouse; an error message that gives no explanation; a custom control that a screen reader cannot announce.
4. Level A is the minimum, and failing it can block some users entirely. Level AA is the level most legal requirements refer to. WCAG 2.2 adds criteria relevant to tasks such as completing logins and using pointer targets, which many AI interfaces involve.
5. An average hides the distribution. If the errors concentrate on technical terms, drug names or the questions asked from the room, the important content may be wrong even though most words are right.
6. A sighted user can compare an image description with the image and so calibrate how far to trust it. A blind user cannot make that check, so an error may reach them as fact. This is more serious because the consequences of an error, such as a wrong medicine or amount, fall on the person least able to detect it.
7. Most customers gain speed, but disabled customers may lose access to a human who understands their needs, and a chatbot may not work with their assistive technology or may fail to understand their speech or communication style. The trade-off is only acceptable if a human route remains available and the chatbot is itself accessible.
8. The reader may be misled into believing a changed meaning is the original one. Dropping a qualifier changes the legal or practical outcome, so simplification must be checked against the source.
9. A model trained mostly on typical speech learns its timing and sound patterns. Speech with different timing and articulation falls outside those patterns, so errors rise sharply, while typical speech still scores well and hides the failure in averages.
10. A synthetic voice can be used to impersonate the person or others, so the safeguards need to control who can create a voice and how it is used. Consent and the ownership of the voice data also need protection, because the voice carries identity.
11. It requires involving disabled people in deciding the problem, designing and testing the feature, reviewing errors and setting the rules for use, not only in consultation on a finished design.
12. The description is generic and conveys no information. It should describe the image's purpose in its context, such as naming the person, role or event where that is relevant and known, and it should be checked by a person for accuracy and appropriateness.

---

## Glossary

| Term | Meaning |
|---|---|
| Accessibility | The degree to which a product or service can be used by people with the widest practical range of abilities |
| Alt text | A text alternative for an image that a screen reader can announce |
| Assistive technology | Hardware or software that helps a person with a disability perform a task |
| Captions | Text displayed with video or audio to show the spoken words and relevant sounds |
| Dysarthria | A motor speech disorder in which speech is weakened, slow or uncoordinated |
| Medical model | A view that locates disability in the person and treats it as a problem to fix |
| Over-reliance | Accepting an AI output without checking it, because the tool is usually right |
| Screen reader | Software that reads the content of a screen aloud or in braille |
| Social model | A view that locates disability largely in barriers, including design and attitudes |
| Speech synthesis | The generation of spoken audio from text |
| Universal design | Designing products to be usable by the widest range of people from the start |
| Verification gap | The difference between the errors a user can check and those they cannot |
| Voice banking | Recording a person's voice before it is lost, to build a synthetic voice later |
| WCAG | Web Content Accessibility Guidelines, the W3C standard organised as POUR principles |
| Word error rate | The proportion of words in a transcript that are substituted, deleted or inserted in error |
