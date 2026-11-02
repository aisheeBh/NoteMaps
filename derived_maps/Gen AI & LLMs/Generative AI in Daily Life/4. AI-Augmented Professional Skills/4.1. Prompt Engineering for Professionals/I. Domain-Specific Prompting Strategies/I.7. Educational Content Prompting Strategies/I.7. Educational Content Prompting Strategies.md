# I.7. Educational Content Prompting Strategies

A teacher asks a model for a worksheet on equivalent fractions for a Year 5 class. The worksheet arrives tidy and complete, with a full answer key at the foot of every page. Two lessons later the teacher notices that the pupils copy the answers without attempting the questions, and that several of the examples use a method the department does not teach. The request asked for content.

It did not say what the pupils should be able to do afterwards, what they already knew, or whether the worksheet should give answers at all.

Educational prompting is the discipline of specifying the learning objective, the learner, the prior knowledge and the teaching approach in the prompt, so that the material supports learning rather than only completing a task. It also includes checking the content for accuracy, level and fairness before learners use it.

> **Definition — Educational prompting:** the specification of a learning objective, a learner profile, the misconceptions to address and the pedagogical approach, given to a model so that the material it produces is aimed at learning, and checked for accuracy, level and fairness before use.

**Why it matters**

- Education is judged by what learners can do afterwards, not by how complete the material looks. A model optimises for the text it is asked for.
- Answers that are too easy to reach can make a lesson look successful while the learning does not happen.
- Learning materials reach people who cannot easily judge their accuracy. Errors in a worksheet are copied into a pupil's understanding.
- Learners are often under 18, and their data and their work carry extra protection in many places. Prompts must respect those rules.

---

## What an Educational Prompt Must Specify

### The learning objective

- The objective states what the learner should be able to do, under what conditions and to what standard.
  - *e.g.* "Pupils can decide whether two fractions are equivalent by simplifying both, and explain their reasoning in one sentence."
- A vague objective, such as "understand fractions", gives the model no way to decide what to leave out.
- The objective also tells the teacher how the material will be judged. If the objective says "explain in one sentence", the material must include a task that asks for one.

### The learner

- The learner profile covers the age or year group, the reading level, the language the learner uses, the time available and any support needs.
- A profile should describe the learners as they are, not as the teacher hopes they will become.
- Ask the model to match the reading level and sentence length to the profile, and check a sample against it, because models often write above the level requested.

### Prior knowledge and misconceptions

- A learner's prior knowledge decides which step is the next one.
- Misconceptions are predictable in most subjects. Naming the common ones in the prompt lets the model build tasks that expose and address them.
  - *e.g.* in fractions, many learners treat the numerator and denominator as separate whole numbers and compare them independently.
- The teacher should supply the misconceptions from their own experience or from assessment data, and not assume that the model knows which ones matter for a particular class.

### The pedagogy the content should follow

- The approach must be stated: worked examples followed by practice, enquiry, retrieval, discussion, or tutoring with hints.
- A prompt that asks for "an engaging lesson" without naming an approach produces material that looks active but may not require the learner to think.
- Specify what the material must not do, such as giving the answer before an attempt, or using a method the school has not taught.

> **Key point:** a useful educational prompt says what the learner must do, not only what the page should contain.

### Worked example (illustrative): two prompts for the same lesson

- **Weak prompt:** "Create a worksheet on equivalent fractions with answers."
  - Output: ten questions with answers printed beneath, using a cross-multiplication method the class has not learned, with some reading above the pupils' level.
- **Specified prompt:**
  1. Objective: decide whether two fractions are equivalent by simplifying both, and explain the reasoning in one sentence.
  2. Learners: Year 5 pupils, most reading at age level, some with reading support; 20-minute independent task.
  3. Prior knowledge: multiplication facts to 12 and simplifying by a common factor; not yet cross-multiplication.
  4. Misconceptions to address: comparing numerators and denominators separately; assuming a larger denominator means a larger fraction.
  5. Approach: two worked examples, then three practice questions, then one question asking the pupil to explain an error made by an imaginary classmate.
  6. Output: no answers on the pupil sheet; a separate teacher sheet with the answers and one common error for each question; reading level suitable for the profile; American spellings avoided.
- **Result:** the second prompt produces material aimed at a specific objective and misconception, which the teacher can check against the class's needs.

---

## Answers, Hints and Explanations

### The problem of answer leakage

- A learner who can see the answer before attempting the question has skipped the step that builds learning.
- Answer leakage happens in three common ways:
  - the answer is printed beside the question;
  - a worked example solves the very question the learner is asked;
  - a chat-based tutor gives the complete solution when asked for help.
- Prompts for learner-facing material should forbid the full answer and specify what help is allowed.

**Figure 1.** Answers that are easy to reach sit with low learning value; support that keeps the learner working sits with high value (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
quadrantChart
    title Answer design and learning value
    x-axis Answer given directly --> Learner works it out
    y-axis Low learning value --> High learning value
    quadrant-1 Productive struggle with support
    quadrant-2 Explanation without struggle
    quadrant-3 Answer without learning
    quadrant-4 Struggle without guidance
    Full solution to a homework problem: [0.1, 0.2]
    Answer key displayed beside the task: [0.05, 0.1]
    Worked example then a similar problem: [0.6, 0.75]
    Hint after a failed attempt: [0.8, 0.85]
    Open problem with no guidance: [0.9, 0.3]
```

### Hint ladders

- A hint ladder gives support in steps, from the least to the most specific.
  - Step one: a prompt to recall a relevant idea.
  - Step two: a question that narrows the approach.
  - Step three: a partial worked step, with the learner completing the rest.
  - Step four: the full worked solution, for use only after the learner has tried.
- The learner moves up the ladder only as needed. This keeps the cognitive work with the learner.

**Figure 2.** A hint ladder, with support given only as far as the learner needs.

![Figure 2. A hint ladder, with support given only as far as the learner needs](fig-I7-hint-ladder.svg)

### Explanation without answers

- Explanations can be generated for a learner's own error, not only for the question. *e.g.* "Your answer treats 3/4 and 4/3 as the same; what is the difference between them?"
- A model can be asked to produce a diagnostic question for each likely error. The teacher then checks that each question diagnoses the error it claims to.

---

## What the Evidence Shows About Tutoring

### Bloom's two sigma problem

**Study card — Bloom, "The 2 Sigma Problem: The Search for Methods of Group Instruction as Effective as One-to-One Tutoring" (*Educational Researcher*, 1984)**

- **Design:** the paper drew on dissertation studies by two of Bloom's doctoral students, in which students were taught by one-to-one tutoring with mastery learning, or by conventional whole-class teaching.
- **Finding:** the average tutored student scored about two standard deviations above the average conventionally taught student.
- **Significance:** the gap was large enough that Bloom framed the question as how to achieve group instruction at similar effectiveness.
- **Caveat:** the result comes from particular studies with particular outcome measures. It shows what was possible under those conditions. It is not a forecast for any particular classroom, and it says nothing about a model used as a tutor.

**Figure 3.** The size of the reported effect, shown as standard deviations above conventional teaching (schematic).

![Figure 3. The size of the reported effect, shown as standard deviations above conventional teaching (schematic)](fig-I7-tutoring-effect.svg)

> **Definition — Mastery learning:** an approach in which learners must reach a set standard on one unit before moving on, with feedback and further study for those who have not yet reached it.

> **Watch out:** the "two sigma" figure is often quoted without its conditions. Quote it as a result from specific one-to-one studies, not as a measure of what any tutoring tool achieves.

### Chatbot tutoring in a university course

**Study card — Kestin, Miller and colleagues, "AI tutoring outperforms in-class active learning" (*Scientific Reports*, 2025)**

- **Design:** a randomised crossover trial in an undergraduate physics course at Harvard University, with 194 students. Each student experienced both an AI tutor built on GPT-4 and an in-class session with active learning led by an instructor, in a randomly assigned order.
- **Finding:** students learned more in less time with the AI tutor than in the active-learning session, and reported higher engagement and motivation.
- **Caveats:** the study covered one course and short-term tests. Its tutor was carefully designed for the course, and the result does not show that any chatbot tutor, used in any way, would produce the same effect.
- **Significance:** a carefully designed tutor can support learning in a structured course. The design of the tutor, not its mere presence, appears to matter.

### Unrestricted assistance and later performance

**Study card — Bastani and colleagues, "Generative AI without guardrails can harm learning: Evidence from high school mathematics" (*Proceedings of the National Academy of Sciences*, 2025)**

- **Design:** a randomised trial at a large high school in Turkey during the Fall 2023 semester. Students were assigned to a control group without generative AI, to a group with an unrestricted GPT-4 assistant, or to a group with a tutor version whose prompts were designed to protect learning.
- **Finding:** access to the AI improved practice-session scores in both AI groups. On a later exam taken without AI, the unrestricted group performed worse than the control group, while the tutor group largely avoided that harm.
- **Interpretation:** the authors describe students using the unrestricted assistant as a crutch during practice, rather than attempting the problems themselves.
- **Caveat:** one school and one subject, at a time when the tools were new. The authors' results do not generalise to every setting.
- **Significance:** the design of a tool decides whether assisted practice builds or replaces independent ability.

> **Key point:** a learner who does better with the tool during practice is not necessarily learning more. The test that matters is the unaided one.

### What the studies jointly suggest

- Tutoring-style support can be powerful, and its benefit depends on the design of the interaction.
- Unrestricted answering during practice can lower later unaided performance, even when practice scores rise.
- Guardrails that require the learner to attempt the work, that withhold complete answers until after an attempt, and that check understanding, are the features the studies associate with the better outcomes.

**Figure 4.** The reported direction of effects in the Bastani and colleagues study, comparing practice performance with later unaided performance (schematic).

![Figure 4. The reported direction of effects in the Bastani and colleagues study, comparing practice performance with later unaided performance (schematic)](fig-I7-practice-exam.svg)

---

## Producing Teaching Material

**Figure 5.** The cycle from objective to classroom use, with an independent check of every answer before a resource reaches learners.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    O["Objective, learner profile<br/>and misconceptions"]
    P["Approach chosen<br/>and output limits stated"]
    D["Draft learner sheet<br/>and separate teacher sheet"]
    V{"Every answer solved<br/>independently?"}
    F["Correct the error<br/>and record the change"]
    T["Trial with a small group<br/>of learners"]
    U["Use in class<br/>and collect attempts"]

    O ==> P ==> D ==> V
    V -- "no" --> F
    F -.-> V
    V -- "yes" --> T ==> U

    class O core
    class P,D key
    class V key
    class F caution
    class T,U good
```

### Lesson plans and sequences

- A lesson plan prompt should give the objective, the prior knowledge, the sequence of activities, the time for each, and the assessment at the end.
- Ask the model for a sequence that moves from the concrete to the abstract, and check that each step depends on the one before it.
- Ask for the questions the teacher will ask in class, not only for the content, so that the discussion can be planned.

### Questions, rubrics and answer keys

- Questions should be tied to the objective and to a known misconception. A question that tests recall of a definition does not show that the learner can apply it.
- Rubrics should describe observable features of an answer at each level, such as "the pupil identifies a common factor of both fractions and divides both numbers by it".
- Answer keys must be checked line by line. Models can produce wrong answers with confident working, and a wrong answer key teaches the error.

> **Watch out:** an answer key the teacher has not solved independently is a risk to the class. Solve each question before the material is used, or check it with a second method.

### Differentiation and reading level

- Differentiated material should change the support, not the objective.
  - *e.g.* all pupils aim for the same understanding of equivalence, but some receive a hint ladder and some receive a sentence frame for explaining.
- Models tend to produce a single version of the text. Ask for each version explicitly, and check that the harder version does not simply add more questions of the same kind.
- Reading level should be checked on a sample, because a text can look simple and still use words the pupils do not know.

### Accessibility

- Ask for material that can be read with a screen reader, that does not rely on colour alone, and that uses clear headings and short sentences.
- Images and diagrams need descriptions that a learner using a screen reader can use. A model's description should be checked against the image.

---

## Checking Educational Content

### Accuracy of content

- Check every factual claim, definition and worked solution. The check is most important for content the teacher did not write.
- Where the material cites a source, check the source exists and says what the material claims. A plausible reference is not evidence.

### Level and alignment

- Check that the material matches the curriculum or syllabus used by the school, including the methods taught and the vocabulary used.
- A common failure is a method that is correct but not taught, which confuses learners and conflicts with the teacher's explanation.

### Bias and representation

- Examples and names in word problems can carry assumptions about families, occupations, places and abilities.
- Review a sample of the examples across a set of materials. Check whether some groups appear only in low-status roles, or whether examples assume a particular background.
- A bias that appears in one worksheet is copied into every lesson that uses it.

---

## Assessment and Academic Integrity

- A model can generate assessment questions quickly, but a question bank is only useful if its questions are new to the learners. Questions that circulate online are likely to be familiar to some learners.
- Where assessments are high-stakes, the teacher must decide in advance what assistance is allowed and how it will be detected or prevented.
- Designing assessment so that the learner must show the reasoning, not only the answer, makes the assessment more informative and makes unaided performance visible.

> **Watch out:** a teacher who uses a model to mark written work must check the marking. A model may reward fluent but wrong answers, and it may be inconsistent across similar scripts.

---

## Learner Data and Privacy

- Pupils' names, work and any information about their needs are personal data, and often data about children. Do not paste them into a tool unless the school's policy, the tool's terms and the applicable data-protection law allow it.
- Use anonymised examples, invented pupils or the class's own material that contains no personal data, when drafting prompts.
- Feedback to a pupil should not contain information about another pupil.

---

## Case Study (illustrative): Sandringham Academy's Mathematics Department

- **Situation:** Sandringham Academy (illustrative) is a secondary school with a mathematics department of nine teachers. Its teachers began using a model to draft worksheets, quizzes and explanations for students in years 7 to 9.
- **Problem:**
  - Worksheets included complete solutions, which students copied during lessons.
  - Two explanations used a notation the department had dropped two years earlier, so the classes received contradictory instructions.
  - A question bank had been drafted with answer keys that had not been checked; a teacher found three wrong answers in one set.
- **Diagnosis:**
  - No shared specification existed for what each resource was meant to achieve.
  - Teachers were not solving the questions before use.
  - Material for pupils and material for teachers were mixed in the same file, so answers were visible to pupils.
- **Actions:**
  1. Wrote a one-page specification for each resource type: objective, year group, misconception addressed, and whether answers are allowed on the learner sheet.
  2. Separated learner sheets from teacher sheets, and required that answers appear only on the teacher version.
  3. Required each answer key to be solved by a second teacher before use, with a record kept.
  4. Introduced a hint ladder for practice sheets and asked students to attempt each question before the next hint was available.
  5. Agreed the department's notation and included it in each prompt.
**Figure 6.** The review path that each resource follows before it reaches pupils.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant T as Teacher
    participant M as Model
    participant S as Second teacher
    participant P as Pupils
    T->>M: Specification with objective and misconceptions
    M->>T: Draft learner sheet and teacher sheet
    T->>S: Teacher sheet for independent solving
    S-->>T: Answers confirmed or corrected
    T->>P: Learner sheet only
    P-->>T: First attempts returned
```

- **Result (illustrative):** the contradictory notation disappeared from materials, and answer-key errors were caught before lessons. Students' written attempts increased on practice sheets, which the department recorded through a simple count of completed first attempts.
- **Side effects and caveats:**
  - Preparation time per lesson rose at first, and the department had to schedule the second-teacher check.
  - The hint ladder slowed students who wanted to see a complete method early; the teacher allowed a worked example on the first question of each sheet.
- **Lesson:** the value came from specifying the purpose of each resource and checking it, not from better wording. Answers in the wrong place undid the learning the material was meant to support.

---

## Watch Out

> **Watch out:** a model cannot see what a learner has understood. Its explanation is a guess about what will help, and it must be tested with learners before it is trusted.

> **Watch out:** a tutoring tool that always gives the next step removes the learner's chance to find it. Withholding help is not unhelpful; it is part of the design.

---

## Open Questions

- **Which tutoring designs build durable learning, and for which learners?**
  - Early studies favour designs that require the learner to attempt the work, but the effect across ages, subjects and prior attainment is not yet mapped.
- **Does tutoring gain transfer across subjects?**
  - The evidence so far comes from specific courses and subjects. Whether the same design principles apply across the curriculum is open.
- **How should assessment change when models can produce answers at will?**
  - Some assessment formats remain informative; others lose value. The balance between supervised and unsupervised work is still being decided by schools.
- **Can a model reliably judge a learner's error?**
  - Diagnosis of misconceptions is a skilled teacher's task. Model diagnoses should be checked against teacher judgement before they guide instruction.

---

## Summary

- **Educational prompts** state the objective, the learner, the prior knowledge, the misconceptions, the approach and the output limits.
- Material should be judged by what learners can do afterwards, not by how complete it looks.
- **Answer leakage** removes the attempt that builds learning. Keep answers off learner sheets and use hint ladders that give support only as needed.
- **Bloom's two sigma problem** reports that one-to-one tutoring with mastery learning produced results about two standard deviations above conventional teaching in the studies he drew on.
- **Kestin and colleagues (2025)** found that a carefully designed GPT-4 tutor in a Harvard physics course supported more learning in less time than an active-learning session, in a single course with short-term tests.
- **Bastani and colleagues (2025)** found that unrestricted AI assistance raised practice scores but lowered later unaided exam performance, while a tutor designed to protect learning avoided that harm.
- Teaching material must be checked for accuracy, curriculum alignment, reading level, accessibility and bias, and answer keys must be solved independently.
- **Learner data** is personal data, often about children, and must be handled under school policy and data-protection law.

---

## Self-Check

1. What must an educational prompt say about the learner, and why is the reading level a check, not an assumption?
2. Why does a complete worked answer printed beside a practice question reduce learning?
3. Describe a hint ladder and explain why support is given only as far as the learner needs it.
4. In Bloom's 1984 paper, what was the reported difference between tutored and conventionally taught students, and what conditions limit its use?
5. Describe the Kestin and colleagues design and state the caveats that apply to its finding.
6. What did the Bastani and colleagues study find about the unrestricted assistant and the tutor on the later exam?
7. Why is a practice score a poor measure of learning in an AI-assisted study?
8. A teacher asks for a differentiated worksheet. What should differ between versions, and what should stay the same?
9. A model produces an answer key with three wrong answers. What process should have caught them?
10. Give two examples of bias that can appear in word problems, and describe how to check a set of materials for it.
11. A school wants to use a model to mark written work. What must be checked before the marks are used?
12. Why should a teacher not paste a pupil's work and name into a tool, and what can be done instead?
13. Explain the difference between misconception-led prompting and generic prompting for the same lesson.
14. A department concludes that a tutoring tool works because students completed more practice questions. Evaluate the conclusion.

### Answer Key

1. The prompt should state the year group, the reading level, the language the learners use, the time available and any support needs. The reading level must be checked on a sample because models often write above the level requested; a stated level is a request, not a guarantee.
2. Printing the answer beside the question lets the learner check the answer without making the attempt. The attempt, including the errors it reveals, is where much of the learning occurs.
3. A hint ladder gives support in steps: first a prompt to recall an idea, then a question that narrows the approach, then a partial worked step, then the full solution. The learner moves up only as needed, so the cognitive work stays with the learner.
4. Bloom reported that the average tutored student scored about two standard deviations above the average conventionally taught student. The comparison was one-to-one tutoring with mastery learning against conventional teaching, drawn from dissertation studies, with outcome measures specific to those studies.
5. The study was a randomised crossover trial with 194 students in one large undergraduate physics course at Harvard. Each student experienced an AI tutor and an in-class active-learning session in an assigned order. The caveats are the single course, the short-term tests and the carefully designed tutor, which does not show that any chatbot would produce the same effect.
6. Both AI groups improved practice-session scores. On the later exam without AI, the unrestricted group performed worse than the control group, and the tutor group performed about the same as the control group.
7. Practice scores measure performance with the tool present. A student can do better during practice while learning less, because the tool carries part of the work. Only a later unaided test reveals what has been learned.
8. The support given should differ, such as hints or sentence frames, while the learning objective stays the same. The harder version should not simply contain more questions of the same kind.
9. Each key should have been solved independently by a teacher, or checked by a second method, before use. The process should have recorded who checked each set and when.
10. Examples may show certain groups only in low-status roles, or assume a particular background, such as a family pattern or an expensive pastime. Check a sample across the whole set of materials, counting how often each group appears and in what roles.
11. The marks must be checked against a rubric on a sample of scripts by a teacher, including fluent but wrong answers, and the consistency of marking across similar scripts must be examined.
12. A pupil's name and work are personal data, often about a child. Pasting them into a tool may breach school policy, the tool's terms or data-protection law. Use anonymised or invented examples, or the class's own material without personal data.
13. Misconception-led prompting names the errors learners commonly make and asks for tasks that expose and address them. Generic prompting produces a lesson on the topic without targeting the errors the class actually makes.
14. The conclusion is weak. Completed questions may reflect the tool doing the work, and the outcome that matters is unaided performance later. The department needs a delayed, unaided test and a comparison with students who did not use the tool.

---

## Glossary

| Term | Meaning |
|---|---|
| Answer leakage | Material that reveals the answer before the learner has made an attempt. |
| Bloom's two sigma problem | Bloom's 1984 framing of the gap between one-to-one tutoring and group instruction, reported as about two standard deviations. |
| Hint ladder | A sequence of support steps, from least to most specific, given only as needed. |
| Learning objective | A statement of what the learner should be able to do, under what conditions and to what standard. |
| Mastery learning | An approach requiring a set standard on a unit before moving on, with feedback and further study. |
| Misconception | A common mistaken idea that interferes with learning a topic. |
| Randomised crossover trial | A study in which each participant experiences more than one condition, in an order assigned at random. |
| Retrieval | Bringing knowledge back from memory, usually by answering a question without notes. |
| Standard deviation | A measure of spread in a set of scores, used to express the size of an effect. |
| Unaided performance | Performance without the support of a tool or a tutor, used to judge learning. |
