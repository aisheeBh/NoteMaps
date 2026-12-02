# L.2. Multimodal AI: text, image, audio, video combined

A customer photographs a torn appliance part, speaks a question about it aloud, and receives a spoken answer that names the part, quotes the warranty clause from a scanned manual and points to the correct screw. Until recently such an exchange required several separate tools stitched together by a developer. Multimodal AI is the attempt to handle that whole exchange inside one system, which accepts and produces several kinds of content, such as text, images, sound and video, and reasons across them as a single problem.

> **Definition — Modality:** one kind of information a system can receive or produce, such as written text, still images, speech and other sound, or moving video.

> **Definition — Multimodal model:** an AI system that accepts or generates more than one modality and relates them to each other, so that a question about one can draw on evidence from another.

**Why it matters**

- Most real work is multimodal: a clinical note includes a scan, a report includes a chart, a site inspection includes photographs and spoken observations.
- Systems that handle only text cannot see what they are asked about, and systems that handle only images cannot explain them in words a colleague can use.
- Multimodal capability changes who can use AI: people who cannot type easily, or who work with pictures, sound and objects, gain access to tools that once required writing.
- It also widens the range of risks, because a system that can see and hear can be misled by what it sees and hears, and can produce convincing images, voices and video.

---

## What Counts as a Modality

### The main channels

- **Text:** written language, code, tables written as characters, and symbols such as mathematical notation.
- **Still images:** photographs, diagrams, scanned pages, screenshots and charts, represented as grids of coloured points.
- **Audio:** speech, music and environmental sound, represented as a sequence of pressure values, usually converted to a spectrogram, which shows how the strength of each frequency changes over time.
- **Video:** a sequence of still images with time, so that motion, order and change become part of the content.
- **Structured signals:** sensor readings, medical waveforms and three-dimensional scans, which are increasingly handled in the same way.

> **Key point:** each modality arrives as numbers. What makes a system multimodal is not the type of input but the way it relates the numbers from one channel to those from another.

### Why text is the common language

- **Text as the default output:** most multimodal systems reply in text because text is easy to check, easy to copy and easy to act upon.
- **Text as a bridge:** a system can describe an image in words and then reason over the description, although some of the detail is lost in that step.
- **Limits of the bridge:** a description cannot capture everything a photograph shows, and a system that relies on descriptions alone inherits their omissions.

---

## Two Ways to Build a Multimodal System

There are two broad designs, and the difference between them determines much of how a system behaves.

### Pipelines of separate models

- **Definition:** a chain in which each component handles one modality and passes its output to the next.
  - *e.g.* a speech recogniser turns audio into text; a language model answers the text; a speech synthesiser turns the answer back into audio.
- **Strengths:** each component can be chosen, tested and replaced separately; a mature speech recogniser can be swapped in without retraining the rest.
- **Weaknesses:** errors compound at each handover, the timing adds up, and information that does not survive the conversion is lost.
  - Tone, hesitation, background sounds and the emphasis on a word are dropped when speech becomes text.
  - A misrecognised word leads the language model to answer a question that was never asked.

### Unified models

- **Definition:** a single model trained on several modalities together, so that it learns one internal representation shared by all of them.
- **Strengths:** information is not discarded between components, so the system can respond to tone, to the appearance of an object and to the words in the same exchange at once; response times are shorter because no handovers are needed.
- **Weaknesses:** training is more expensive and harder to debug; a unified model is harder to inspect, and a failure in one modality can be hard to attribute.

> **Study card — OpenAI's GPT-4o announcement (May 2024)**

- **Claim:** the model accepted and produced combinations of text, audio and images, and was trained end to end across them.
- **Latency:** OpenAI reported that audio responses could arrive in as little as 232 milliseconds, with an average of 320 milliseconds, close to typical human turn-taking in conversation.
- **Comparison:** OpenAI's earlier voice mode had average delays of 2.8 seconds for GPT-3.5 and 5.4 seconds for GPT-4, because it chained separate models.
- **Caveat:** these are the company's figures. The 232-millisecond value is a best case, and the 320-millisecond average is the more representative value; independent testing was not part of the announcement.

**Figure 1.** The same spoken question handled by a chain of three separate models, and by one unified model.

![Figure 1. A chained pipeline of three models compared with a single unified model](fig-L2-pipeline-vs-unified.svg)

**Figure 2.** Reported response delays for voice interaction, in seconds, from OpenAI's announcements of 2024. The 232-millisecond figure is a best case.

![Figure 2. Reported voice response delays in seconds](fig-L2-latency-bars.svg)

| Aspect | Pipeline of separate models | Unified multimodal model |
|---|---|---|
| Where information is lost | At each conversion between channels | Mainly in the model's own compression |
| Response time | Adds up across components | Can be much shorter |
| Ability to use tone and sound cues | Limited, unless the speech stage keeps them | Possible, when trained for it |
| Ease of swapping one part | High | Low |
| Ease of inspecting failures | Relatively clear, stage by stage | Harder; failures can be diffuse |

---

## How a Model Relates Different Channels

### Turning everything into tokens

- **Tokens:** the basic units a model reads and writes. Text is split into word fragments; images are split into small square patches, each converted into a vector of numbers; audio is split into short time slices.
- **Shared space:** each modality's pieces are mapped into a common space in which a picture of a dog and the word "dog" lie close together.
- **Attention across pieces:** the same attention mechanism that relates words in a sentence can relate a word to a region of an image, or a sound to a moment in a video.

### Learning the pairing

- **Image-text pairs:** early landmark systems were trained on large collections of images with captions found on the web, so that the model learned which words go with which pictures.
  - *e.g.* a caption saying "a red bicycle leaning on a fence" teaches the link between the colour, the object and the scene.
- **Contrastive learning:** a common method trains the model to give high similarity to matching pairs and low similarity to mismatched ones.
- **Limit of captions:** web captions are often vague, wrong or decorative, so the learned pairing inherits their noise.

> **Definition — Grounding:** the link between a word or statement and the part of the image, sound or video it refers to.

> **Watch out:** a system that can name an object may not be grounded in it. It may name the object because the scene is typical, not because it looked at that object.

---

## Vision in Practice

### Tasks vision now supports

- **Reading:** printed and handwritten text, forms, receipts and signs, including text inside photographs.
- **Document understanding:** tables, charts and layouts, where the meaning depends on the position and structure as well as the characters.
- **Scene description:** identifying objects, people's actions and relationships between objects.
- **Visual question answering:** answering a question about a specific image, such as which of two readings on a gauge is higher.

### Typical failures

- **Small detail:** a model may miss a number in a cluttered table or a faint mark on an X-ray.
- **Counting:** early systems often miscounted objects in a scene, especially when there were many of them.
- **Spatial relations:** left and right, above and below, and the order of stacked objects are error-prone.
- **Confident errors:** a model may describe content that is not there, particularly when the image resembles a common pattern.

> **Example:** a warehouse photograph shows a pallet with a label partly hidden by a strap. A model that reads the visible digits and fills the rest with a plausible number has produced an answer that looks complete and is wrong.

---

## Audio and Speech

### What audio adds

- **Content:** the words spoken, which speech recognition has handled well for years.
- **Paralinguistic cues:** pace, pitch, hesitation and emphasis, which carry meaning that the words do not.
- **Non-speech sound:** alarms, machinery noise, music and background conversation.
- **Speaker identity:** who is speaking, which matters for consent, for verifying identity and for attributing statements.

### Risks specific to audio

- **Voice cloning:** a short recording can be used to produce speech in a person's voice. This is a fraud and privacy risk and has led to legal and technical responses in several countries.
- **Consent and recording:** recording a conversation may be restricted by law, and transcripts of voice interactions can contain sensitive personal data.
- **Transcription error:** a word wrongly recognised in a medical or legal setting can change the meaning of an entire statement.

---

## Video and Time

### Why video is harder

- **Volume:** a minute of video contains thousands of frames, so systems usually sample frames, which can miss short events.
- **Temporal reasoning:** understanding that an action happened before another, or that an object was moved, requires the model to track content over time.
- **Cost:** processing video takes much more computation than processing a still image, which affects both price and speed.

### What video systems do

- **Summaries:** describing what happens in a recording, such as a training video or a security clip.
- **Search:** finding the moment when a particular event occurs in a long archive.
- **Generation:** producing short clips from text or an image. Several research groups and companies have demonstrated such systems since 2024; their realism and their potential for misuse both increased rapidly.

> **Watch out:** a generated video that looks convincing is evidence of the model's training, not of an event that occurred. Provenance and verification matter as much as realism.

---

## Cross-Modal Generation

- **Text to image:** a description becomes a picture; the model must combine objects, attributes and relations correctly.
- **Image to text:** a picture becomes a description, a caption or a report.
- **Speech to speech:** a spoken question becomes a spoken answer, potentially in another language.
- **Any-to-any:** a single system that accepts and produces several of these combinations. This is the direction of the frontier, and it is the design that the unified models above make possible.

> **Remember:** the more directions a system covers, the more ways it can fail, and the harder it is to test each one.

---

## Evaluating Multimodal Systems

### Benchmarks and their limits

- **Benchmarks** are fixed sets of questions with agreed answers, used to compare systems.
- **Developers' claims:** when Google launched the Gemini family in December 2023, it reported that its largest model had surpassed earlier results on 30 of 32 widely used academic benchmarks. Those are the company's own results from its launch materials, and they were reported without independent replication in the material available.
- **Saturation:** when many systems score near the maximum, a benchmark no longer separates them, and new benchmarks are required.
- **Contamination:** if test images or questions appeared in training data, a high score reflects memory, not capability.

### What a professional should check

- **Representative inputs:** test with the photographs, recordings and documents that the organisation actually has, including poor lighting, background noise and unusual formats.
- **Failure rates by modality:** measure errors for reading, for scene description and for audio separately.
- **Consistency:** ask the same question about the same input several times and compare the answers.
- **Verification path:** decide in advance which outputs need a human check before they are used.

---

## Case study (illustrative): claims triage in an insurance firm

- **Situation:** a regional insurer receives motor claims with photographs of damage, a written description and sometimes a recorded phone call.
- **Problem:** assessors spend most of their time matching photographs to policy wording and to the description, and the backlog grows each week.
- **Diagnosis:**
  - Most claims are straightforward, but a minority involve unusual damage, unclear fault or possible fraud.
  - Photographs are often taken at night, in rain or at an angle, which affects accuracy.
  - The phone recordings contain relevant detail, but transcription errors appear in about one case in ten in the test sample (illustrative figures).
- **Actions:**
  1. The firm uses a multimodal system to extract the damage description from photographs and to flag inconsistencies with the written account.
  2. Every claim flagged as unusual is reviewed by an assessor, and the system's reasons are recorded.
  3. Recordings are transcribed and the transcript is checked against the audio for the sections that carry the key facts.
- **Result (illustrative):** the average time to a first decision falls, and the proportion of claims that need a second review falls, because the system surfaces inconsistencies early.
- **Side effects:** the firm must manage consent for recordings and must protect the personal data in photographs and transcripts.
- **Lesson:** multimodal systems earn their value in the joins between channels, and the joins are where errors must be checked.

---

## Professional Use

- **Accessibility:** spoken and visual interfaces let people with limited sight, dexterity or literacy use digital services.
- **Field work:** inspectors, clinicians and technicians can capture evidence on a device and receive structured notes.
- **Knowledge retrieval:** staff can search archives of scanned documents, drawings and recordings by describing what they need.
- **Quality control:** manufacturers combine image and sensor data to flag defects that neither channel reveals alone.

> **In practice:** the decisive question is not "can the system handle images?" but "for this input, in these conditions, how often is it wrong, and who checks it?"

---

## Open Questions

- **Will unified models match specialist systems?**
  - In some tasks, such as medical imaging, dedicated models still outperform general ones; the balance may shift.
- **How reliable is grounding?**
  - Evidence that a system is looking at the right part of an image is still limited for many tasks.
- **How should generated audio and video be verified?**
  - Technical watermarks and provenance standards exist, but adoption and robustness vary.
- **What happens to tasks that depend on physical presence?**
  - Multimodal systems that see and hear are a step towards robots, but the link between perception and action is an open engineering problem.

---

## Summary

- A **modality** is one kind of information, such as text, image, audio or video; a **multimodal model** relates several of them.
- **Pipelines** chain separate models and lose information at each handover; **unified models** learn one shared representation and respond faster.
- Content is turned into **tokens** and mapped into a shared space; **grounding** is the link between words and the part of the input they describe.
- Vision handles reading, documents and scenes but fails on small detail, counting and spatial relations; audio adds tone and speaker identity but carries voice-cloning and consent risks.
- Video adds time, which increases cost and makes sampling a source of error.
- Multimodal benchmarks are useful but limited; professionals should test on representative inputs and by modality.

---

## Self-Check

1. Define modality and multimodal model, and give one example of each in a workplace.
2. Why does a pipeline of separate models lose information that a unified model may keep?
3. Explain why a 232-millisecond response is not the same as a 320-millisecond average.
4. How does a model turn an image and a sentence into a shared representation?
5. What is grounding, and why is a correct label not proof of grounding?
6. List three typical failures of vision systems and explain why each matters in practice.
7. Why is video harder than still images for AI systems?
8. A vendor reports that its model scored highest on a benchmark. What questions should a buyer ask?
9. Describe a case where a pipeline design is preferable to a unified model.
10. What risks arise from voice cloning, and what safeguards should an organisation consider?
11. Design a test to measure whether a system reads a chart correctly.
12. Why might a generated video look convincing while still being unreliable as evidence?

### Answer Key

1. A modality is one channel of information, such as the text of a manual. A multimodal model relates channels, for example answering a question about a photograph of a part by using the manual text in the same exchange.
2. Each conversion between components, such as speech to text, discards tone and emphasis. A unified model is trained on all channels together, so the cues can remain available to the model during reasoning.
3. The 232 milliseconds is the best case reported; the 320 milliseconds is the average. Quoting the best case alone overstates typical performance.
4. Images are split into patches and text into tokens; each piece is mapped to a vector, and training aligns matching pairs so that related content lies close together in the shared space, while attention relates pieces across channels.
5. Grounding is the link between a statement and the region or moment it refers to. A correct label can come from typical context rather than the object itself, so a correct label does not prove the system looked at the object.
6. Small detail is missed; counting is unreliable in crowded scenes; spatial relations such as left and right are confused. Each matters because it can produce a plausible but wrong answer that a reviewer may not catch.
7. Video adds volume, requiring frame sampling that can miss short events, and requires tracking content over time, which is computationally costly.
8. Which benchmark, who ran it, whether the test data could have appeared in training, whether the result is independently replicated, and whether the benchmark resembles the organisation's own inputs.
9. Where components must be replaced or audited separately, for example where a validated speech recogniser is required by regulation and the downstream language model is interchangeable.
10. Voice cloning enables impersonation and fraud. Safeguards include consent rules, verification steps for sensitive requests, detection tools, and clear policies on recording and retention.
11. Assemble a set of charts with known values, including difficult ones, ask the system to read specific values, compare with the known answers, record the error rate by chart type, and set a threshold for human review.
12. Realism shows the model's ability to generate plausible content, not that a particular event occurred; without provenance and verification, the output can mislead.

---

## Glossary

| Term | Meaning |
|---|---|
| Contrastive learning | A training method that makes matching pairs of inputs more similar and mismatched pairs less similar. |
| Grounding | The link between a word or statement and the part of an image, sound or video it describes. |
| Modality | One kind of information, such as text, still images, audio or video. |
| Multimodal model | An AI system that accepts or produces more than one modality and relates them. |
| Patch | A small square region of an image, converted into numbers for processing. |
| Pipeline | A chain of separate models in which each handles one stage and passes its output on. |
| Spectrogram | A representation of sound showing the strength of each frequency over time. |
| Token | A basic unit, such as a word fragment, image patch or audio slice, that a model reads and writes. |
| Unified model | A single model trained across several modalities to learn one shared representation. |
| Voice cloning | Producing synthetic speech that imitates a particular person's voice from a recording. |
