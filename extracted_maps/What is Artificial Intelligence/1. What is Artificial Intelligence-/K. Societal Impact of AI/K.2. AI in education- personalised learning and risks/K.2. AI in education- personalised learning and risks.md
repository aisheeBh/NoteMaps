# K.2. AI in education: personalised learning and risks

A year-nine pupil who is stuck on a fractions problem at nine o'clock on a Sunday night can now type the question into a chatbot and receive a fluent, patient explanation within seconds.

The same pupil can also paste in the problem and receive the finished answer, copy it into homework, and never discover the step where the reasoning went wrong. Both events are now ordinary. Education is one of the places where AI is adopted fastest, and where the gap between a tool that helps learning and a tool that merely produces output matters most.

> **Definition — AI in education:** the use of machine learning and generative AI systems to support teaching, learning, assessment and the running of schools, colleges and universities, where the system takes over or shapes some part of the instruction, feedback, practice or administration.

**Why it matters**

- Education is where the promise of personalised learning has been tested longest, so it offers the clearest evidence on what AI can and cannot do for a learner.
- The same technology that tutors one pupil can also do the pupil's work, which changes what assessment measures and what counts as learning.
- Schools make decisions about children's data, attention and time. These decisions carry consequences that last far longer than a single product cycle.
- Teachers are the people who must integrate these tools, and their workload, judgement and professional standing shape whether the tools help or harm.
- The benefits are not spread evenly. Students with stronger support at home and better-resourced schools often gain the most, which can widen existing gaps.

---

## What AI Does in Education

Educational AI is not one technology. It is a group of uses that differ in what the system knows about the learner and what it is allowed to produce. The distinctions matter because a risk that belongs to one use may be absent from another.

### Five broad roles

- **Intelligent tutoring** — a system that poses problems, judges answers, gives hints and chooses what to present next, using a model of what the learner currently knows.
  - *e.g.* a maths platform that notices a student keeps making sign errors in equations and returns to that skill before moving on.
- **Adaptive practice** — the same idea applied to sets of exercises: difficulty and sequence change according to performance.
  - *e.g.* a language app that repeats vocabulary the learner is about to forget and advances words that are already secure.
- **Feedback and writing support** — systems that comment on drafts, explain errors or suggest revisions.
  - *e.g.* a writing assistant that flags a weak thesis sentence and asks what the student is arguing.
- **Content generation** — tools that produce explanations, quizzes, lesson plans, worksheets or example texts for teachers and students.
  - *e.g.* a teacher asks for ten exam-style questions on the French Revolution at two difficulty levels.
- **Administration and analytics** — timetabling, admissions screening, attendance monitoring, early-warning systems that flag students at risk of leaving.
  - *e.g.* a dashboard predicting which first-year students are unlikely to progress, so that staff can offer support.

> **Definition — Intelligent tutoring system (ITS):** a computer system that adapts instruction to an individual learner using an explicit model of the learner's knowledge, usually updated after every response. Classic ITSs were rule-based; modern ones may use machine learning or generative models.

**Figure 1.** The adaptive tutoring loop: each response updates the learner model, which then chooses the next task and the form of help.

![Figure 1. The adaptive tutoring loop: each response updates the learner model, which then chooses the next task and the form of help](fig-K2-adaptive-loop.svg)

### The loop at the heart of a tutor

- **Present** — the system shows a task at an estimated difficulty.
- **Observe** — it records the answer, the time taken, the hints requested and the pattern of errors.
- **Update** — it revises its estimate of the learner's mastery of each underlying skill.
- **Choose** — it selects the next task, the level of hint, or whether to move on or revisit.
- **Feedback** — it tells the learner what was right or wrong, and why.

> **Key point:** the power of a tutor lies less in its explanations than in the **quality of its model** of the learner. A system that misjudges what a student knows will give the wrong practice, however well it explains.

### Generative AI changes the loop

- Earlier tutors chose from a bank of pre-written problems and hints. Generative systems can produce new problems, respond to free-text answers and explain in many ways.
- This flexibility is valuable, but it also means the system can supply the **answer** as easily as the hint. A tutor that cannot control this is not a tutor in the classic sense.
- The central design question has shifted from "can the system explain?" to "does the system withhold what the learner must do for themselves?"

---

## Personalised Learning: The Idea and Its Limits

Personalised learning is the idea that instruction should respond to each learner's current knowledge, pace, interests and misconceptions. The idea predates AI. Teachers have always adjusted their lessons. What AI promises is to do this continuously, for every student, at a cost that does not grow with class size.

> **Definition — Personalised learning:** instruction adjusted to individual learners on the basis of evidence about what they already know and how they learn, with the aim of moving each learner forward from where they are rather than where the average learner is.

### The two-sigma challenge

- In 1984 the educational psychologist Benjamin Bloom reported that students taught one-to-one with a tutor, using mastery methods, performed on average about two standard deviations above students taught in conventional classes.
- The claim became known as the **two-sigma problem**: how could ordinary classrooms achieve the same effect?
  - An average student under tutoring outperformed about 98 per cent of students in the control class.
- It inspired decades of research into mastery learning and tutoring, and it remains a common reference in education policy.

**Study card — Bloom (1984), the two-sigma tutoring claim**

- **Design:** a review of earlier dissertation-level comparisons of conventional classes, mastery-learning classes and one-to-one tutoring, using the control class's standard deviation as the unit.
- **Result:** the tutored group averaged about two standard deviations above the control group, on the specific tests used in those studies.
- **Later evidence:** subsequent reviews of tutoring studies found effects much smaller than two standard deviations in most cases. Critics noted that the original studies were small, covered narrow content and were not independently replicated at that size.
- **Conclusion:** tutoring can be very effective, but the two-sigma figure should be treated as an upper bound drawn from a few studies, not a typical result.

> **Watch out:** the two-sigma figure is still quoted as if it were an established benchmark for AI tutors. It is not. Treat any claim that an AI tutor "matches two-sigma tutoring" as unsupported unless the study is recent, controlled and replicated.

### What the evidence says about intelligent tutoring

- **Comparisons decide the answer.** An intelligent tutoring system compared with a student who receives no instruction usually shows a large advantage. Compared with a good classroom lesson, the advantage shrinks. Compared with a skilled human tutor, it is often small or absent.
- **Meta-analysis of tutoring systems (2014)** — a review by Ma and colleagues found an average effect of about 1.23 standard deviations when intelligent tutors were compared with no instruction, falling to about 0.41 when they were compared with conventional instruction. Against one-to-one human tutoring, the difference was not statistically significant.
- **Recent K-12 synthesis (2025, preprint)** — a pooled analysis of U.S. K-12 studies reported a positive but modest overall effect of about 0.27 standard deviations on learning outcomes. This has not yet been through peer review, so it should be read as a preliminary estimate.
- **Heterogeneity** — effects vary widely with subject, age, dosage (how long pupils use the system), the quality of the design and whether teachers are involved.

> **Key point:** intelligent tutoring has a respectable evidence base for modest, real gains over ordinary instruction. It has not been shown to replace the best human teaching, and the gains depend heavily on how the system is used.

### Mastery learning and the logic of adaptation

> **Definition — Mastery learning:** an approach in which learners must demonstrate mastery of one unit before progressing to the next, with corrective instruction given to those who fall short.

- Mastery learning and adaptive systems share a logic: **sequence instruction by readiness**, not by calendar.
- A student who has not secured fractions should not be pushed into algebra, because the missing foundation will cause repeated failure.
- Adaptive systems automate the diagnosis that teachers do informally, and they can track thousands of students in parallel.

**Worked example — a diagnostic decision**

1. A student answers three problems on linear equations. Two are wrong, both by sign errors when moving a term across the equals sign.
2. The system's model lowers its estimate of the student's mastery of "rearranging equations" but not of "solving equations with one step".
3. It presents two items that isolate the sign-handling skill, with the hint "what happens to the sign when a term moves?".
4. Two correct answers raise the estimate; the system returns to standard equations.
5. **Conclusion:** the system has diagnosed the specific gap and targeted it, which a whole-class lesson would have done only if the teacher had noticed the same pattern.

> **Watch out:** the diagnosis is only as good as the evidence. A wrong answer can come from carelessness, a misread question or a guess. A model that treats every error as a gap in knowledge may over-correct and waste a student's time.

---

## Generative AI in Coursework

The arrival of general-purpose chatbots changed the central problem. The earlier question was whether a tutor could help a learner. The new question is whether a student who has access to a capable writing and problem-solving tool still does the thinking that the task was designed to develop.

### Performance is not learning

> **Definition — Performance versus learning:** performance is how well a learner does while a support is present; learning is what the learner can do later, unaided, in a new situation. A support can raise the first while leaving the second unchanged or even reducing it.

- A student who receives a worked solution during practice will often perform well on similar practice problems.
- When the support is removed and the student must solve a new problem alone, the gain may vanish or reverse.
- The effect is known as the **performance-learning gap**. It is the single most important idea for understanding AI in coursework.

**Study card — Bastani and colleagues (2025, PNAS), "Generative AI Without Guardrails Can Harm Learning"**

- **Design:** nearly a thousand high school students in Turkey, practising mathematics over a semester with three conditions. One group had a standard chatbot (GPT Base); one had a tutor version (GPT Tutor) that gave hints and was prompted not to reveal solutions directly; a control group had no AI.
- **Practice results:** both AI groups improved their practice-session scores, the tutor group more strongly.
- **Exam results:** students with the standard chatbot did worse on the unassisted exam than the control group. Students with GPT Tutor scored roughly the same as the control group on the exam.
- **Interpretation:** the authors describe the standard chatbot as a crutch that students leaned on during practice, and the guardrails in the tutor version as what prevented the harm. The guardrails did not produce a clear exam gain.
- **Conclusion:** design determines whether an AI tool harms or merely fails to help. A tool that feels effective during practice may still reduce learning.

> **Watch out:** the study was carried out at one school in one subject and one country. It shows what can happen, not what always happens. It does, however, show that practice-session results are a poor guide to learning.

### Designed tutors and general chatbots

The OECD's Digital Education Outlook 2026 reviews evidence on generative AI in education. Its main conclusion is that the tool matters less than the **pedagogical purpose** built into it.

- **General-purpose chatbots** — produce better work in the short term, but the advantage often fades or reverses on exams once the tool is removed. The report links this to risks of *metacognitive laziness*, where the learner stops monitoring their own understanding because the tool does the monitoring.
- **Purpose-built educational tools** — show more sustained learning gains when they are designed around learning science, for example by asking questions, prompting reflection and adapting strategies through dialogue.
- **Collaborative settings** — when generative tools are used within structured group work grounded in learning science, they can support argumentation and knowledge building.
- **Teacher involvement** — tools co-designed with teachers are more likely to fit real lesson goals.

> **Key point:** the question for any tool is not "does it use AI?" but "what does it make the learner do?" A tool that asks the learner to commit to an answer before receiving feedback is a different instrument from one that simply supplies the answer.

### Designing for the learner's own thinking

- **Withhold the answer on the first attempt** — give hints, a question about the approach, or a worked example of a similar problem.
- **Require visible reasoning** — the learner explains each step before the system confirms it.
- **Fade the support** — reduce hints as competence grows, so that the learner's independence increases over the course.
- **Test without the tool** — periodic unaided assessment reveals whether the learning has transferred.
- **Use retrieval** — ask the learner to recall before showing the material, because recall is one of the most reliable ways to strengthen memory.

> **Mnemonic — HINTS:** **H**ints before answers; **I**nterrogate the reasoning first; **N**o solutions on the first attempt; **T**est without the tool; **S**upport fades over time.

---

## Academic Integrity and Assessment

Assessment is the institutional means by which schools decide what a learner knows. When an AI tool can produce a passable essay or a correct solution on demand, the evidence on which assessment rests becomes weaker.

- **The validity problem** — an essay submitted at home no longer reliably shows that the student wrote it. The grade may reflect the tool, the student's prompting skill or the student's own work, and there is no direct way to tell which.
- **The detection problem** — many schools have tried to detect AI-written text. Detectors have high error rates and their verdicts are often unreliable.

**Study card — Liang and colleagues (2023), "GPT detectors are biased against non-native English writers"**

- **Design:** researchers tested several widely used AI-text detectors on essays written by two groups: U.S.-born eighth-grade students, and non-native English speakers taking a standard English proficiency test. All essays were human-written.
- **Results:** the detectors were close to flawless on the U.S. students' essays but labelled a majority of the non-native speakers' essays as AI-generated: about 61 per cent on average, with 89 of 91 essays flagged by at least one of seven detectors.
- **Proposed cause:** the detectors rely on measures of text predictability, which tend to score simpler, more constrained vocabulary and grammar as machine-like.
- **Conclusion:** detectors can wrongly accuse students who write in a second language. The authors advised against relying on them in educational settings.

> **Watch out:** a detector score is not evidence of misconduct. False accusations can damage a student's record and wellbeing, and detectors can be evaded by simple rewriting. Any integrity decision should rest on a conversation with the student and on a body of work, not on a percentage from a tool.

### Redesigning assessment

- **Process evidence** — drafts, version histories, notes and reflections that show how the work developed.
- **Oral checks** — short conversations in which the student explains the reasoning behind their submitted work.
- **Controlled tasks** — some assessment conducted in class, without devices, to establish independent performance.
- **Authentic tasks** — problems tied to local data, personal experience or class discussion, which are harder to outsource.

**Worked example — a blended assessment in history**

1. The class writes an essay over two weeks, with drafts submitted at stages.
2. Each draft shows the sources used and the changes made in response to teacher comments.
3. In the final week, each student answers two questions in a ten-minute oral check about their argument and a source they cited.
4. The grade combines the written work, the drafts and the oral check, with the weighting stated in advance.
5. **Conclusion:** the assessment now tests the student's understanding as well as the product, so a polished essay that the student cannot explain carries less weight.

---

## Teachers, Workload and Professional Judgement

Teachers are the people who will integrate AI into schools, and their time is the scarcest resource in most systems. AI tools are often promoted as a way to reduce workload, and some of them do.

- **Time savings in preparation** — generating drafts of quizzes, differentiated worksheets, lesson outlines and feedback comments can save considerable time.
- **Time costs of checking** — every generated item must be checked for accuracy, level and bias, and some error-checking is more tiring than writing the material.
- **Hidden tasks** — teachers may spend time supervising student use, handling disputes about integrity and explaining to parents what the tools are for.
- **Professional judgement** — decisions about what to teach, how to respond to a struggling pupil and when to give a second chance rest on judgement that a tool cannot replace.

The OECD's summary of the 2024 TALIS teacher survey reports that about 37 per cent of lower-secondary teachers said they used AI in their work, and that about 72 per cent expressed concern about academic integrity. The two figures together describe a profession that is adopting the tools while worrying about what they do to learning.

**Worked example — a workload calculation (illustrative figures)**

1. A teacher spends four hours each week writing practice questions.
2. An AI tool, with checking, cuts that to 1.5 hours.
3. The saving is 2.5 hours a week.
4. Across a 36-week teaching year, the saving is 2.5 × 36 = **90 hours**.
5. **Conclusion:** the saving is real, but it is only worth having if the teacher spends the time on feedback or planning rather than on additional administration.

> **Watch out:** a time saving on paper can disappear if the new work of checking, correcting and responding to students expands to fill it. Measure the whole cycle, not only the drafting step.

### Case study (illustrative): a secondary maths department

- **Situation:** a department of six teachers in a mid-sized school introduces an AI tutor for Year 10 homework, with a licence paid by the school.
- **Problem:** after two months, test scores on the unit on simultaneous equations are unchanged, and the teachers notice that homework answers look identical across pupils who struggled in class.
- **Diagnosis:** the tool was set to give full worked solutions on request. Pupils used it at the end of each homework and rarely attempted problems first. The department had not asked the vendor to change the default.
- **Actions:**
  1. The department switched the tool to hint mode and required a written first attempt before any hint.
  2. Each class was given two unaided checks a month, marked by the teacher.
  3. Teachers reviewed a sample of students' error patterns in each check and used them to plan the next lesson.
- **Result:** after a term, unaided check scores improved for the students who had previously relied on full solutions. Teachers reported that the diagnosis from the error patterns was more useful than the tool's own progress report.
- **Side effects and caveats:** the department had to accept more teacher time in the first term for setup and monitoring. The result is a single school's experience and was not compared with a control group.
- **Lesson:** the default setting of a tool is a pedagogical decision, and it should be made by teachers who know what the homework is for.

---

## Student Data and Privacy

Educational AI systems collect a great deal of information about learners. Some of it is obvious, such as answers and grades. Much of it is less visible and more sensitive.

- **Interaction data** — every answer, timing measure, hint request, pause and error pattern.
- **Conversation data** — the text students type into a chatbot, which may include personal disclosures, worries and details of home life.
- **Inferred data** — the system's estimates of ability, attention, motivation or likelihood of dropping out, which may be treated as facts by staff and parents.
- **Third-party data** — vendors may process data in other jurisdictions, use it to train their models, or share it with subcontractors.

> **Definition — Data minimisation:** the principle that a system should collect only the data it needs for its stated purpose and keep it only as long as necessary.

**Key risks**

- **Profiling** — inferences about a child can follow them into later stages of education, sometimes without their knowledge.
- **Retention** — data kept for years after a course has ended, often for purposes never explained to students.
- **Secondary use** — data collected to tutor a child used to train a commercial model or to market products.
- **Vendor lock-in** — schools that cannot export or delete a child's data when they change providers.

> **Watch out:** a privacy notice does not make a practice acceptable. Many students and parents cannot judge what a system infers from their data. The right question is not only "was consent given?" but "is the collection proportionate to the educational purpose?"

Data protection law differs across countries, but the principles of purpose limitation, minimisation and the rights of children to protection are widely shared. Schools that deploy AI tools should check what each vendor does with data, not assume it.

---

## Risks Specific to Schools

Several risks recur across schools and colleges. Each has a mechanism and a sign by which it can be recognised.

| Risk | Mechanism | Usual sign | Countermeasure |
|---|---|---|---|
| Over-reliance | The tool supplies answers, so effort falls | Good homework, weak unaided tests | Hint-first design; unaided checks |
| Deskilling | Core skills are not practised because a tool does them | Students cannot do the task without a device | Protected practice time; fading support |
| Unequal access | Learners without devices, data or quiet space gain less | Gaps widen between schools and homes | Shared devices; in-school access; equitable funding |
| Biased output | Models reflect unrepresentative training data | Consistent errors for some groups | Testing across groups; teacher review |

> **Key point:** these risks are not signs that AI should be excluded from schools. They are the conditions under which AI must be deployed with care.

### Over-reliance and deskilling

- **Metacognitive laziness** — learners stop monitoring whether they understand, because the tool does the checking.
- **Fluency illusion** — polished explanations feel like learning, so students overrate what they have absorbed.
- **Atrophy** — skills not exercised weaken. A learner who never drafts a paragraph may struggle later to write one.

> **Watch out:** the fluency illusion is especially strong with generative tools, which produce confident, well-structured text. Confidence in the output is not evidence that the learner has understood.

### Bias and error in tutoring output

- Generative tutors can state incorrect facts, worked solutions with errors, or explanations that are plausible but wrong. Students with less background knowledge are least able to catch these errors.
- Adaptive models can also be biased. If a model learned its patterns mainly from one group of students, it may misjudge the progress of others. Fairness in automated decisions is a wider question; here the concern is their direct effect on classroom practice.

### Unequal access

- A tool that helps only students with a quiet space, a reliable device and an adult who can check their work will widen the gap it was meant to close.
- Who benefits from AI beyond the school gate is a wider question of access and social position. This section keeps to what happens inside schools.

---

## Designing for Learning Across a Course

A school or university that adopts AI well tends to share a small number of design principles.

- **Pedagogy first** — the lesson goal defines the tool's role, not the other way round.
- **Scaffolding with fading** — support is generous at first and withdrawn as competence grows.
- **Feedback that asks** — tools ask learners to explain their reasoning, not only to correct them.
- **Teacher visibility** — teachers can see where pupils struggle, not only the final scores.
- **Assessment alignment** — assessment measures what the course claims to teach, including unaided performance.
- **Evaluation over time** — schools test whether gains persist when the tool is removed, not just during use.

**Figure 2.** Two routes from the same chatbot request lead to different practice and exam outcomes in one controlled study.

![Figure 2. Two routes from the same chatbot request lead to different practice and exam outcomes](fig-K2-routes.svg)

**Figure 3.** Four areas where school AI deployments create risk, each with the control that addresses it.

![Figure 3. Four areas where school AI deployments create risk, each with the control that addresses it](fig-K2-risk-controls.svg)

### A reasoning framework for a school decision

- **Step 1 — Name the learning goal.** What should a learner be able to do without the tool at the end of the unit?
- **Step 2 — Map the tool's behaviour.** Does it give answers, hints, questions or feedback? On the first attempt or only on request?
- **Step 3 — Test without the tool.** Plan an unaided measure before deployment and after the tool is removed.
- **Step 4 — Check the data.** What is collected, inferred, kept and shared?
- **Step 5 — Check equity.** Who cannot use the tool, and what happens to them?
- **Step 6 — Review.** Decide in advance when the decision will be revisited, and on what evidence.

> **In practice:** schools that make these decisions well write the learning goal and the unaided test before they buy the licence. Vendors' claims are then tested against the school's own measures.

---

## Open Questions

- **Do gains persist after the tool is removed?**
  - Most studies measure performance during use or shortly after. Long-term effects on retained knowledge are still uncertain.
- **What happens to skills that are not practised?**
  - Deskilling over years of schooling has not been measured directly, and its size could be large or small.
- **How large is the effect of purpose-built tutors across subjects and ages?**
  - Strong results come from mathematics, physics and language learning. Evidence for humanities, arts and younger children is thinner.
- **Can assessment remain valid in a world of capable tools?**
  - Oral, process-based and controlled assessment help, but they cost time that schools may not have.
- **Who should set the default behaviour of a classroom tool?**
  - Vendors, schools, teachers and governments each have some claim, and the balance is still being worked out.

---

## Summary

- **AI in education** covers tutoring, adaptive practice, feedback, content generation and administration, and each use carries different risks.
- **Intelligent tutoring** works by updating a model of each learner and choosing the next task and form of help. Its evidence shows modest gains over ordinary instruction and small or no gains over skilled human tutoring.
- **Personalised learning** is an old aspiration. Bloom's two-sigma claim is an upper bound from a few studies, not a benchmark for AI.
- **The performance-learning gap** means that a support can raise practice scores while leaving or reducing unaided learning. Design decides which happens.
- **Purpose-built tutors** that withhold answers and ask questions perform better than general chatbots on learning outcomes.
- **Integrity detectors** are unreliable and can wrongly accuse students who write in a second language. Assessment should be redesigned around process and explanation.
- **Teacher workload** can fall, but only if the time saved is not consumed by checking and supervision.
- **Student data** is collected, inferred and retained in ways that often exceed what learning requires.
- **Over-reliance, deskilling, biased output and unequal access** are the recurring risks, each with a recognisable sign and a countermeasure.

---

## Self-Check

1. Name the five broad roles of AI in education and give one example of each.
2. Explain the difference between an intelligent tutoring system and a general-purpose chatbot used for homework.
3. What is the performance-learning gap, and why does it make practice-session results an unreliable guide to learning?
4. Describe the loop that an adaptive tutor runs after each student response.
5. Why is the two-sigma figure from Bloom's 1984 work an upper bound rather than a typical benchmark?
6. What did the 2025 Turkish study find about the standard chatbot and the guardrailed tutor on the unassisted exam?
7. A school shows that a tool improves homework scores but unaided test scores fall. Which design features would you examine first, and why?
8. Why does a detector score not count as evidence of academic misconduct?
9. Propose a blended assessment for a secondary subject that reduces the value of an essay produced by a tool alone. What evidence would it generate?
10. A teacher's preparation time falls by two hours a week, but marking time rises by three hours. What has happened, and how should the school respond?
11. Identify three kinds of data an educational AI system may collect, and one risk for each.
12. Explain how unequal access can turn an educational tool into a source of wider gaps.

### Answer Key

1. The five roles are intelligent tutoring (for example, a maths platform that targets a specific sign error), adaptive practice (a vocabulary app that repeats words about to be forgotten), feedback and writing support (a tool that asks what a student is arguing), content generation (a teacher producing graded exam-style questions) and administration and analytics (an early-warning dashboard for at-risk students). Each has different data needs and risks.
2. An intelligent tutoring system holds an explicit model of the learner's knowledge and chooses tasks and hints accordingly. A general chatbot responds to the request in front of it, with no model of what the student has mastered unless one is built in. The tutor can be designed to withhold answers; the chatbot will supply them if asked.
3. The performance-learning gap is the difference between what a learner does while a support is present and what they can do later, unaided. Practice-session results measure the first. A tool can raise practice scores while the unaided score stays flat or falls, so practice results alone cannot show learning.
4. The tutor presents a task at an estimated difficulty, observes the answer, time and hint use, updates its estimate of mastery for the underlying skills, chooses the next task or form of help, and gives feedback.
5. It was drawn from a small number of studies with narrow content and specific tests, and later reviews of tutoring found much smaller effects in most cases. It describes what the best case looked like under particular conditions, not what a typical tutor achieves.
6. Students with the standard chatbot scored lower on the unassisted exam than the control group. Students with the guardrailed tutor scored roughly the same as the control group, so the guardrails prevented the harm but did not show a clear exam gain.
7. Examine whether the tool gives answers on the first attempt, whether it requires a written attempt, and whether hints are graded. The gap points to over-reliance: the tool is doing the reasoning that the homework was meant to exercise.
8. Detectors score text on measures such as predictability, and they can misclassify human writing, particularly from non-native speakers. Their error rates and biases mean a score cannot establish who wrote a text. A conversation and a body of work are needed.
9. A blended design could combine drafts with version history, a short oral check on the argument and sources, and a controlled in-class task. This generates evidence of process, explanation and independent performance, which a submitted essay alone cannot provide.
10. The preparation saving has been partly offset by checking and correcting work the tool generated, so the net saving is one hour, not two. The school should measure the whole cycle, set guidelines for what must be checked, and decide whether the net time is worth the cost of the tool.
11. Interaction data (answers, timings, hint requests), conversation data (typed messages that may include personal disclosures), and inferred data (estimates of ability or risk of dropping out). Risks include profiling that follows a child, retention beyond the course, and secondary use such as training a commercial model.
12. Tools that assume a device, reliable connectivity, a quiet space or an adult able to check work help students who already have those things most. Students without them gain less, so the average gain can hide a widening gap, even when the tool helps everyone who can use it.

---

## Glossary

| Term | Meaning |
|---|---|
| Adaptive practice | Exercises whose difficulty and sequence change with the learner's performance |
| Data minimisation | Collecting only the data needed for a stated educational purpose and keeping it no longer than necessary |
| Feedback | Information to a learner about how their work compares with the goal, and how to improve it |
| Intelligent tutoring system | A computer system that adapts instruction to a learner using a model of their knowledge |
| Learner model | The system's running estimate of what a learner knows and can do |
| Mastery learning | Progressing to a new unit only after demonstrating mastery of the current one |
| Metacognitive laziness | Reduced self-monitoring of understanding, encouraged when a tool performs the checking |
| Performance-learning gap | The difference between support-assisted performance and unaided learning |
| Personalised learning | Instruction adjusted to each learner's current knowledge, pace and misconceptions |
| Scaffolding | Temporary support that is withdrawn as the learner becomes competent |
| Two-sigma problem | Bloom's 1984 claim that one-to-one tutoring can raise performance about two standard deviations, and the question of how classrooms could match it |
