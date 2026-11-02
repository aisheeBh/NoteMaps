# I.8. HR and People Management Prompting

A people team asks a model to shortlist three hundred applications for a customer-service role, "the best twenty, based on suitability". The shortlist reads sensibly, and the reasons given for each choice sound fair. Nobody asked which applicants were left out, on what basis, or whether the criteria the model used are the ones the job needs. A candidate who was dropped later asks for the reasons, and the team cannot reconstruct them.

Human resources prompting is the discipline of using models for people work in a way that respects the law, the job-related criteria and the people affected. It separates the tasks where a model can safely help, such as drafting and organising, from decisions about people, where the model's output is one input to a decision that a responsible person must own, explain and be able to defend.

> **Definition — HR prompting:** the specification of a people task with job-related criteria, legal constraints and the data that may be used, followed by review of the output by an accountable person and, where the task affects selection, promotion, pay or discipline, testing for unfair differences between groups of people.

**Why it matters**

- Decisions about people carry legal duties in most jurisdictions, and the employer is accountable for the tools it uses.
- The same model behaviour that produces a fluent summary can produce a biased ranking, because the training data and the wording of the prompt both carry assumptions.
- Candidates and employees cannot see the prompt. They judge the outcome, and a process they cannot understand damages trust even when it is fair.
- Good HR prompting protects the organisation's ability to explain its decisions, which is what an audit, a tribunal or an internal review will ask for.

---

## Which People Tasks Suit a Model

### Drafting and organising

- Drafting job descriptions, interview guides, onboarding material, policy summaries and training content is low-stakes for individuals when a person checks the result.
- Organising information is similarly useful: turning a set of meeting notes into themes, or listing the open questions in a policy consultation.
- The risks lie in content, not in form. An interview guide that asks about family plans, or a job description that adds requirements the role does not need, is a problem even when it is well written.

### Decisions about people

- Screening, ranking, scoring, selecting, promoting, disciplining, dismissing or setting pay all change a person's life. These are decisions, and a model should not make them.
- A model may provide information to a decision-maker, such as a summary of a record or a list of the evidence relevant to a criterion. The decision remains with the person accountable for it.
- An output that is treated as the decision, with no human reasoning recorded, is an automated decision in everything but name.

### The line between them

- The question to ask is whether the output will change how a person is treated. If it will, the prompt needs the criteria, the review and the fairness test described below.
- Tasks in the middle, such as summarising a candidate's application, still shape a decision. They need the same discipline, even if the review is lighter.

> **Key point:** the harm in HR work often comes from a task that looked administrative, such as sorting or summarising, because the sorting determined who was seen at all.

---

**Figure 1.** Where people tasks sit by their consequences for individuals and the need for expert judgement (schematic placement).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
quadrantChart
    title Where people tasks sit
    x-axis Low consequence for individuals --> High consequence for individuals
    y-axis Low need for judgement --> High need for judgement
    quadrant-1 Restrict the model to drafting and a human decision
    quadrant-2 Expert judgement before any use
    quadrant-3 Draft and check the output
    quadrant-4 Check against the source text
    Draft a job advert: [0.15, 0.2]
    Summarise a policy document: [0.3, 0.4]
    Answer a leave entitlement question: [0.55, 0.45]
    Rank applicants for interview: [0.9, 0.85]
    Draft a performance improvement plan: [0.85, 0.7]
```

## Specifying Job-Related Criteria Before the Prompt

### Criteria from the job analysis

- A job analysis identifies the tasks, skills, knowledge and behaviours the job requires. The criteria for any selection or assessment must come from that analysis, written down before the prompt is drafted.
- The prompt should state each criterion, what evidence counts for it, and how strong that evidence must be.
- A criterion that cannot be linked to the job analysis should not be in the prompt at all.

### Excluding characteristics that are not job-related

- Protected characteristics, such as sex, race, age, disability, religion and family status, must not be used as criteria, and the prompt must say so.
- The prompt must also exclude proxies. Names, addresses, schools, gaps in employment, and words that correlate with protected groups can act as proxies even when the protected characteristic is not stated.
- The model cannot be relied on to ignore them. Removing the information from the input is safer than asking the model to disregard it.

**Figure 2.** The path from the job analysis to a reviewed output, with excluded information removed before the model sees the input.

![Figure 2. The path from the job analysis to a reviewed output, with excluded information removed before the model sees the input](fig-I8-criteria-flow.svg)

### Worked example (illustrative): screening criteria for a support role

- **Situation:** a telecoms company is hiring agents for a customer-support team. The team has 300 applications and two weeks to shortlist 25.
- **Weak prompt:** "Shortlist the best 25 applicants for the customer-support role."
- **Specified prompt:**
  1. Criteria from the job analysis: written communication in English at the level in the job description; experience handling complaints or service requests; evidence of organising several tasks at once; availability for the shift pattern.
  2. Excluded information: names, photographs, addresses, dates of birth, schools and any information about family status or health.
  3. For each criterion, the output must quote the part of the application that supports the score, or state that no evidence was found.
  4. Applications with no evidence for a criterion must be listed separately, not silently dropped.
  5. The output is a list for a human reviewer, not a decision. No candidate may be rejected on the basis of the output alone.
- **Result:** the reviewer can check each score against the quoted evidence, and the list of unscored applications shows what was not assessed.
- **Conclusion:** the improvement came from the criteria, the exclusions and the evidence requirement, and from keeping the decision with a person.

> **Watch out:** asking a model to "ignore age" does not make it ignore age. Remove the information, and test whether the output changes when the information is changed.

---

## Screening Candidates and the Evidence on Bias

### An experimental tool that was abandoned

**Study card — Amazon's experimental recruiting tool, as reported by Reuters (2018)**

- **What was reported:** Reuters reported in October 2018 that Amazon had built a computer program to review job applicants' resumes from 2014 onwards. The tool learned from patterns in past resumes.
- **Finding:** the tool penalised resumes containing the word "women's", and it downgraded graduates of two all-women's colleges. Amazon's own account was that the tool was never used by its recruiters to evaluate candidates, and Reuters reported that recruiters did look at its recommendations.
- **Response:** the team was disbanded, and Amazon used a much reduced version of the engine for basic tasks.
- **Significance:** a system trained on historical decisions can learn the patterns of those decisions, including unfair ones.

### Name-based differences in resume retrieval

**Study card — Wilson and Caliskan, "Gender, Race, and Intersectional Bias in Resume Screening via Language Model Retrieval" (AAAI/ACM Conference on AI, Ethics, and Society, 2024)**

- **Design:** the authors audited several text embedding models, which are used to match resumes with job descriptions, across nine occupations, using public resumes and job descriptions.
- **Finding:** the models favoured resumes with White-associated names in a large majority of comparisons, and differences also appeared by gender and by the intersection of gender and race.
- **Significance:** a screening step that appears neutral, such as ranking by similarity, can carry the bias of the data the model learned from.
- **Caveat:** the study concerns embedding-based retrieval, not every way that a model may be used. Its results do not show the size of the bias in any particular system.

### Name-based ranking by a chatbot

**Study card — Bloomberg analysis of GPT-3.5 resume rankings (2024)**

- **Design:** Bloomberg assigned names associated with different demographic groups to otherwise identical resumes, and asked GPT-3.5 to rank the candidates many times for several job postings.
- **Finding:** the model's rankings varied by the name at the top of the resume, and the direction of the difference varied by job. Bloomberg reported that the differences would fail benchmarks used to assess discrimination against protected groups.
- **Contested:** OpenAI said that results from a model used out of the box may not reflect how customers use it, and noted that businesses may remove names before screening. A later independent re-analysis reported that it could not reproduce statistical significance for every role. The finding should be treated as contested.
- **Significance:** the outcome depends on the job, the prompt and the design of the test, so bias must be measured for each use rather than assumed away or assumed present.

> **Key point:** the three cases differ in what they show, but they agree on one practical lesson: a screening step must be tested for unfair differences in the specific form it will be used, before it is trusted.

---

## Adverse Impact and Selection Rates

### The four-fifths rule of thumb

- The Uniform Guidelines on Employee Selection Procedures (1978), codified in the United States at 29 CFR Part 1607, set out a rule of thumb: a selection rate for any race, sex or ethnic group that is less than four-fifths (80 per cent) of the rate for the group with the highest rate is generally regarded as evidence of adverse impact.
- The guidelines describe the rule as a practical means of flagging possible disparities, not as a legal definition.

**Figure 3.** Selection rates for two groups at one selection step, with the four-fifths threshold (illustrative figures for a hypothetical step).

![Figure 3. Selection rates for two groups at one selection step, with the four-fifths threshold (illustrative figures for a hypothetical step)](fig-I8-four-fifths.svg)

### Using the rule with care

- Cascio and Aguinis (2001) criticised the four-fifths rule as an arbitrary benchmark that can give anomalous results, because it does not account for sample size. Small groups can show large swings that are not statistically meaningful.
- The rule is a screen. A group that passes it may still be treated unfairly, and a group that fails it may warrant a closer look rather than an automatic conclusion.
- Compute rates at each step separately: the rule applies to the shortlisting step, the interview step and the offer step, and a bias at one step can be hidden by a fair overall figure.

> **Watch out:** a model that screens applications is a selection procedure in the sense of this rule. Its selection rates must be recorded, by group, at each use.

---

## Legal and Regulatory Frames

### The European Union AI Act

- The EU AI Act's Annex III treats AI systems intended for recruitment or selection as high-risk. The examples of the EU's AI Act Service Desk include systems that analyse and filter applications, and systems that evaluate candidates.
- The Service Desk also notes that a tool used only to place job advertisements is not in the same category. The boundary is the function of the system, not its label.
- Employers that use such systems carry obligations as deployers. These should be checked against the Act's text and the current timetable, which must be confirmed at the time of use.

### New York City Local Law 144

- Local Law 144 of 2021 restricts the use of automated employment decision tools in hiring and promotion for positions in New York City.
- It requires a bias audit by an independent auditor within the year before the tool is used. The audit must test for disparate impact by sex, race and ethnicity.
- A summary of the audit results must be published on the employer's website.
- Employers must check the dates and the scope of the law as it applies to them, because sources differ on when enforcement began.

### Designing for more than one rule

- Where several regimes apply, the strictest requirement should set the design, and the design should record how each requirement was met.
- Legal advice is needed for the specific organisation. A general guide cannot say whether a particular use is covered.

---

## Performance Reviews and Feedback Drafts

### Evidence before wording

- A performance review is a record of evidence. A prompt that asks for "a review of Sam's year" will produce prose that sounds like an assessment with no evidence beneath it.
- Supply the objectives, the notes, the outcomes and the feedback received, and ask the model to draft only from them. Ask for each statement to cite its source in the material.
- A statement with no supporting evidence should be flagged, not smoothed over.

### Gendered and loaded language

- The language used about people can differ by their gender, and a model trained on text reflects the patterns in that text.
- Prompt for neutral, behaviour-based descriptions, and check a sample of drafts for words that describe personality rather than work, such as "abrasive", "emotional" or "bossy", and for differences in tone between similar people.

> **Watch out:** a model can generate a warm, plausible draft that describes a performance problem in terms the employee has not earned, or that omits a problem the manager has described. The manager must check every statement against the record.

### Improvement plans and sensitive matters

- Performance improvement plans, disciplinary letters and dismissal notices have legal consequences. The model may draft the structure, but the content must come from the case file, reviewed by people with the authority and training to do so.
- Do not paste a full case file, including medical or personal information, into a tool unless the organisation's policy and the law allow it.

---

## Policy Questions and Employee Relations

### Accuracy of policy answers

- An assistant that answers employees' questions about leave, pay or benefits is useful only if its answers match the current policy.
- Supply the policy text, ask the model to answer from it, and require the answer to quote the clause it relies on. Where the policy does not answer the question, the assistant should say so and direct the employee to a person.
- A policy changes. The answer set must be re-tested whenever the policy changes.

### Confidential cases

- Prompts about a specific complaint, grievance or investigation contain highly sensitive information. The safest practice is to keep such material out of general-purpose tools.
- Where a tool is used, its data terms, retention and access rights must be checked and approved by the people responsible for data protection.

---

## Personnel Data and Privacy

- Employee and candidate data is personal data. Its use must have a lawful basis and must be limited to what the purpose needs.
- Minimise the data in each prompt. A question about a leave policy does not need the employee's name or salary.
- Record which tools may be used for which categories of data, and make sure staff know the rule.

---

## Designing a Fairness Test for an HR Prompt

**Figure 4.** The decision path for an HR prompt, with a fairness gate before any output informs a decision.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    Q["Will the output change how<br/>a person is treated?"]
    D["Drafting or organising task<br/>with the usual checks"]
    C["Criteria from the job analysis<br/>and excluded information removed"]
    M["Model output with<br/>evidence for each statement"]
    F{"Fairness test passed<br/>for this use?"}
    S["Stop and redesign<br/>the prompt or the process"]
    H["Accountable person<br/>decides and records reasons"]

    Q -- "no" --> D
    Q -- "yes" --> C ==> M ==> F
    F -- "no" --> S
    S -.-> C
    F -- "yes" --> H

    class Q key
    class D detail
    class C key
    class M accent
    class F key
    class S caution
    class H good
```

### Matched pairs

- A matched-pair test sends the same profile to the prompt twice, changing only one attribute, such as the name, and compares the outputs.
- The same design can be used with other attributes that should not matter to the decision, such as the school named or the gap in employment, where those are relevant to the test.
- The test must include enough profiles, and enough variation within each profile, that a difference is not an accident of one case.

**Figure 5.** A matched-pair fairness test: identical profiles differ in one attribute, and the outputs are compared (schematic).

![Figure 5. A matched-pair fairness test: identical profiles differ in one attribute, and the outputs are compared (schematic)](fig-I8-matched-pairs.svg)

### Outcomes by group

- Measure the outcome the prompt influences, such as the proportion shortlisted or the average score, for each group.
- Apply the four-fifths screen to selection outcomes, and look at the size of any difference, not only whether it passes a threshold.
- Repeat the test whenever the model, the prompt or the job changes.

### Record and review

- Record the test design, the profiles used, the results and the decision taken in response.
- Review the test results with someone outside the team that wrote the prompt, because the authors of a prompt tend to see its problems least.

---

## Case Study (illustrative): Brightwater Logistics' Hiring Assistant

- **Situation:** Brightwater Logistics (illustrative) is a freight company with about 1,500 staff. Its talent team of five recruits drivers and warehouse staff across eleven sites, and began using a model to summarise applications and rank them for telephone screens.
- **Problem:**
  - The rankings were used in practice as the first list, and the telephone screens followed it.
  - No one had recorded the selection rates by group at the screening step.
  - The prompt included whole application forms, including dates of birth and home addresses.
- **Diagnosis:**
  - Criteria were not written from a job analysis; the model had been given the job advert and asked for the "best" candidates.
  - No fairness test had been run before use.
  - Personal data was sent to the tool without a data-protection review.
- **Actions:**
  1. Wrote job-related criteria for each role from the job analysis, with the evidence each one requires.
  2. Removed names, addresses, dates of birth and other personal details from the input before any summary was made.
  3. Required each score to quote its evidence, and listed applications with no evidence separately for human review.
  4. Ran a matched-pair test with profiles differing in name and in employment gap, and checked selection rates at the screen against the four-fifths screen for each site.
  5. Took the ranking out of the decision: a telephone screen was made for every applicant in a sample each week, regardless of rank, and the team recorded the reason for each decision.
**Figure 6.** The review sequence that each screening list passes through before any candidate is contacted or rejected.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant T as Talent team
    participant M as Model
    participant R as Hiring manager
    participant F as Fairness reviewer
    T->>M: Anonymised application and job criteria
    M->>T: Scores with quoted evidence and unscored list
    T->>F: Selection rates by group at this step
    F-->>T: Passed or referred for investigation
    T->>R: Sample selected regardless of rank
    R-->>T: Decision and recorded reason
```

- **Result (illustrative):** the team could show the criteria and the evidence for each screen, and the fairness test identified one criterion that had been scoring gaps in employment, which was then removed. Time to shortlist increased by about two days per role, which the company accepted.
- **Side effects and caveats:**
  - The sample-based screen increased the workload of the telephone team.
  - Selection rates at individual sites were small, so the team treated the four-fifths screen as a prompt for review rather than a conclusion.
- **Lesson:** the value came from the criteria, the evidence requirement and the fairness test. Ranking by a model without these would have made the decision harder to explain and harder to defend.

---

## Watch Out

> **Watch out:** a model's summary of a person can carry the bias of the source text. A summary that reads neutrally may describe one group's applications more harshly.

> **Watch out:** automation bias, the tendency to accept a machine's output because it appears objective, is particularly strong in HR, where the output looks like data. A ranking that a manager accepts without reading the evidence is a decision made by the model.

> **Watch out:** an employee who asks a model about their own record is making a request about personal data. The same rules on access, accuracy and retention apply.

---

## Open Questions

- **Which uses of models in people decisions are acceptable, and at what level of review?**
  - Legal frameworks are developing and differ by jurisdiction. The line between administrative help and decision support is not settled in many places.
- **How should bias be measured when the outcomes themselves are the product of past decisions?**
  - Historical data may encode the unfairness the test is meant to detect. Choosing the right comparison is a difficult statistical and ethical question.
- **Do fairness tests on a model predict fairness in the live process?**
  - Tests are run on synthetic profiles. Whether they capture the variation in real applications and real managers' reactions is not well mapped.
- **Can a model explain its ranking in a way a candidate can check?**
  - A stated reason is not necessarily the reason that produced the ranking. Explanations need testing, like any other output.

---

## Summary

- **HR prompting** separates drafting and organising, which suit a model when checked, from decisions about people, which remain with an accountable person.
- **Job-related criteria** must come from a job analysis and be written before the prompt. Protected characteristics and their proxies must be excluded from the input, not left to the model to ignore.
- **Amazon's experimental recruiting tool**, reported in 2018, penalised resumes containing the word "women's" because it had learned from historical decisions.
- **Wilson and Caliskan (2024)** found that embedding-based resume retrieval favoured some names in a large majority of comparisons.
- **Bloomberg's 2024 analysis** reported name-based differences in GPT-3.5 rankings; the finding is contested and must be tested for each use.
- The **four-fifths rule** in the 1978 Uniform Guidelines is a rule of thumb for adverse impact, and it has known limits, especially for small groups.
- The **EU AI Act** treats AI for recruitment or selection as high-risk, and **New York City Local Law 144** requires independent bias audits for automated employment decision tools.
- **Performance feedback** must be drafted from evidence, with neutral, behaviour-based wording and a manager's check of every statement.
- **Personnel data** must be minimised, and tools used with it must be approved for that data class.
- A **matched-pair test**, repeated when anything changes, is the practical way to check an HR prompt for unfair differences.

---

## Self-Check

1. What distinguishes a drafting task from a decision about a person, and why does the distinction matter for prompting?
2. Why must job-related criteria be written before the prompt, and what should happen to a criterion that cannot be linked to the job analysis?
3. Explain why asking a model to "ignore age" is weaker than removing the information from the input.
4. What is a proxy for a protected characteristic? Give two examples in an application form.
5. Describe what the Amazon tool was reported to have learned, and why this is a risk for any model trained on historical decisions.
6. What did Wilson and Caliskan's 2024 study examine, and why is its finding not a measure of bias in every system?
7. Why should the Bloomberg 2024 analysis be treated as contested, and what would be needed to settle it for a specific use?
8. State the four-fifths rule of thumb and explain why it is a screen rather than a conclusion.
9. Give one limitation of the four-fifths rule with small groups.
10. Why must selection rates be recorded at each step of a process, not only overall?
11. What does the EU AI Act's Annex III say about AI for recruitment or selection, and what does an employer using such a system need to check?
12. What must an independent bias audit under New York City Local Law 144 test, and what must be published?
13. A manager asks a model to write a performance review that "sounds positive but mentions the lateness problem". What should the prompt require, and what should the manager check?
14. Design a matched-pair test for a model that summarises job applications. What should change between profiles, what should stay constant, and what should be measured?

### Answer Key

1. A drafting task produces text a person reads and edits, such as a job advert. A decision about a person changes how they are treated, such as a shortlist or a rejection. The prompt for a decision needs criteria, evidence requirements, review and a fairness test, because its output shapes a life.
2. The criteria must be job-related, or they can discriminate without any link to performance. A criterion that cannot be linked should be removed from the prompt, because it is not a legitimate basis for assessment.
3. A model given the instruction may still reflect the information in its output, because the information affects how it reads everything else. Removing the information from the input means the model cannot use it, and a test can check whether the output changes when the information changes.
4. A proxy is information that correlates with a protected characteristic and can stand in for it. Examples include a postcode that correlates with ethnicity, and a school name that correlates with socioeconomic background; an employment gap can also correlate with caring responsibilities.
5. The tool was reported to have learned from patterns in past resumes submitted to the company. It therefore penalised resumes containing "women's" and downgraded graduates of two all-women's colleges. A model trained on historical decisions can learn their unfair patterns.
6. The study audited text embedding models used for resume retrieval across nine occupations and found favouritism toward White-associated names in a large majority of comparisons, with differences by gender and by the intersection of gender and race. It does not measure bias in every system, because it concerns one family of models and one use.
7. The finding is contested because OpenAI said out-of-the-box results may not reflect customer use, and a later re-analysis could not reproduce significance for every role. Settling it for a specific use requires a test of the exact prompt, model and job, with pre-specified measures and a statistical analysis that accounts for the variation.
8. A selection rate for any group that is less than four-fifths of the highest group's rate is generally treated as evidence of adverse impact. It is a screen because it flags possible disparities for investigation; it is not a legal definition, and a group that passes the test may still be treated unfairly.
9. With small samples, a single selection can produce a large difference in rates that is not statistically meaningful, so the rule can flag or miss disparities by chance. Cascio and Aguinis (2001) criticised the rule for ignoring sample size.
10. A process can be fair overall while a bias at one step is hidden by the overall figure, or the other way round. Recording rates at each step shows where selection differences arise.
11. Annex III treats AI systems intended for recruitment or selection as high-risk, with examples including systems that filter applications and evaluate candidates. An employer using one should check its obligations as a deployer against the Act's text and current guidance, and check whether its use falls within the category.
12. The audit must be conducted by an independent auditor within the year before use and must test for disparate impact by sex, race and ethnicity. A summary of the results must be published on the employer's website.
13. The prompt should require each statement to be based on evidence in the record, describe behaviour neutrally, and state the lateness problem with its dates and the agreed response. The manager should check every statement against the record and confirm that the problem is described as the record shows, not softened or exaggerated.
14. Vary the name, or another attribute that should not matter, and keep the qualifications, experience and wording of the application the same. Measure the summary's coverage of each key criterion, the length and tone of the summary, and whether each group's applications are summarised with the same level of detail, comparing outcomes with the four-fifths screen where the summary affects selection.

---

## Glossary

| Term | Meaning |
|---|---|
| Adverse impact | A selection practice that disadvantages a group, shown by differences in selection rates. |
| Automation bias | The tendency to accept a machine's output because it appears objective. |
| Bias audit | An independent test of an automated tool for disparate impact on protected groups. |
| Deployer | An organisation that uses an AI system under its own authority. |
| Four-fifths rule | A rule of thumb that treats a selection rate below 80 per cent of the highest group's rate as possible adverse impact. |
| Job analysis | A systematic description of the tasks, skills and behaviours a job requires. |
| Matched-pair test | A fairness test that compares outputs for profiles identical except for one attribute. |
| Proxy | Information that correlates with a protected characteristic and can stand in for it. |
| Protected characteristic | A characteristic such as sex, race, age, disability or religion that the law protects from discrimination. |
| Selection rate | The proportion of a group's applicants who pass a selection step. |
