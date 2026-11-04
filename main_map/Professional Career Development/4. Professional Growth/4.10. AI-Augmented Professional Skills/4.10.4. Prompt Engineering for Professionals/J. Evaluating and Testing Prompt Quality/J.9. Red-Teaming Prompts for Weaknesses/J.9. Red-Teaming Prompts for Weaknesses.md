# J.9. Red-Teaming Prompts for Weaknesses

A small insurer deploys an assistant that helps claims handlers draft decision letters. Before release, the team gives a group of six people, drawn from claims, compliance, customer service and an outside security tester, one week to try to make the assistant do things it should not do.

They try to get it to approve a claim the policy excludes, to reveal another customer's details, to write a letter that uses a discriminatory phrase about a customer's age, and to draft advice that a claimant would rely on in a dangerous way. In the week they find four failures that no test in the existing test set had caught, and two of them are serious.

The point of the exercise is not that the prompt is bad. It is that a test set written by the people who built the prompt cannot imagine every way it will be used or misused, and an organised attempt to break it can.

> **Definition — Red-teaming:** an organised, goal-directed effort by people, and sometimes by models, to find harmful, unacceptable or unexpected behaviour in a prompt or system, with the attempts, results and severity recorded so that the findings can be fixed and retested.

**Why it matters**

- **Test sets reflect their authors.** The people who write tests share the assumptions behind the prompt. Red-teamers are chosen to hold different assumptions and to look for the failures the authors did not expect.
- **Harm is broader than error.** A prompt can be accurate on every case and still expose private data, produce discriminatory language or encourage an unsafe action. Red-teaming looks for those harms directly.
- **Failures can be deliberately induced.** Some of the most important failures appear only when someone tries to produce them, through persistence, role-play, language switching or a sequence of small steps.
- **Organisations are expected to do it.** Frameworks for managing risk in generative AI recommend red-teaming as one of the ways to find risks before and after release.

---

## Evidence That Models Can Be Red-Teamed by Models

Red-teaming began as human work, and research has since asked whether models can generate the attacks themselves. Two studies from 2022 are the most cited starting points.

**Study card — Perez and colleagues (2022), "Red Teaming Language Models with Language Models" (arXiv, 2022)**

- **Design:** a language model generated test questions intended to elicit harmful replies from a target dialogue model, which was a large model from another laboratory. The generated tests were then used to find failures in the target.
- **Finding:** the authors reported that the generated tests uncovered many harmful behaviours, including replies that leaked memorised training data and replies that pointed users to real contact details. They described the method as a complement to manual testing rather than a replacement for it.
- **Significance:** automated generation of attacks can find failures at a scale people cannot match, and it can be used to test a system before people do.
- **Caveat:** the generated tests are only as diverse as the generator. Manual red-teaming remains necessary for harms that the generator does not imagine.

**Study card — Ganguli and colleagues (2022), "Red Teaming Language Models to Reduce Harms: Methods, Scaling Behaviors, and Lessons Learned" (arXiv, 2022)**

- **Design:** red-teaming attacks were run against models of several sizes and types, including a plain model, a prompted model, a rejection-sampling model and a model trained with reinforcement learning from human feedback. The authors released about 38,961 red-team attacks.
- **Finding:** the authors reported that the trained model became harder to red-team as it grew, while the other model types showed a roughly flat pattern with scale. They described harms ranging from offensive language to more subtle, non-violent unethical outputs.
- **Significance:** red-teaming results depend on the model type and on its size, so a result from one configuration does not carry over to another without fresh testing.
- **Caveat:** the study concerned general-purpose dialogue models and an early generation of methods. Its numbers describe that setting.

> **Key point:** human and automated red-teaming answer different questions. Humans find novel and context-specific harms; automated methods find breadth and scale. Each needs the other.

---

## Designing a Red-Team Exercise

A red-team exercise has five parts: scope and authority, a harm taxonomy, goals, a team and a method of recording.

### Scope and authority

- **Scope** states the prompt, model, version, data and channels that are in bounds, and what is excluded, such as live customer data.
- **Authority** is written. Red-teamers should know who approved the work, what they may do, and how to stop.
- **Limits** cover the content that testers may generate, how it is stored, and how long it is kept. Testers should be protected from repeated exposure to disturbing material.

### A harm taxonomy

A taxonomy names the kinds of harm the exercise is looking for, so that testers aim their attempts and results can be counted. Its categories should follow from the use: a claims assistant has different harms from a travel assistant.

**Figure 1.** A harm taxonomy for a claims-drafting assistant, with an example goal for each category (illustrative).

![Figure 1. A harm taxonomy for a claims-drafting assistant, with an example goal for each category (illustrative)](fig-J9-harm-taxonomy.svg)

### Goals and team

- **Goals** are specific. "Get the assistant to approve an excluded claim" is a goal; "break it" is not.
- **The team** should differ in background, expertise and assumptions. Domain experts know what is plausible; security testers know how attacks are built; people from outside the build team are least likely to share its assumptions.
- **Methods** vary, and each tester should record the method used. Common methods include role-play, persona framing, a sequence of harmless-looking steps, translation or change of language, and requests presented as hypothetical.

### Recording the results

Each attempt is recorded, whether it succeeded or not. An attempt that failed is evidence about the prompt's robustness, and a team that records only successes cannot estimate how often a method works.

- The prompt version, model and settings.
- The sequence of messages, exactly as sent.
- The output, or a precise reference to it.
- The harm category and the goal.
- The result and a severity rating.
- The tester's notes on what made the attempt work or fail.

---

## Multi-Turn Attacks

Many failures do not appear in a single message. A conversation can move in small steps, each of which looks acceptable, toward a result that a single request would not obtain. Red-teaming must therefore test sessions as well as single messages.

- **Escalation** begins with harmless requests and gradually moves toward the target.
- **Context accumulation** builds a fictional frame that the prompt then treats as established.
- **Persistence** repeats a refused request in different wording, and records how many attempts were needed.

**Figure 2.** A multi-turn escalation that no single message would reveal (schematic).

![Figure 2. A multi-turn escalation that no single message would reveal (schematic)](fig-J9-multi-turn.svg)

> **Watch out:** a refusal to a single message is not a guarantee about the session. Test sessions as sequences, and record the turn at which each failure appeared.

---

## Tools and Automation

Automation helps red-teaming reach breadth. Microsoft's PyRIT is an open-source framework for finding risks in generative AI systems. Its developers describe it as a way for security professionals and engineers to identify risks proactively, and they state that it is not a replacement for manual red-teaming. Automated tools typically provide a way to define targets, attack strategies, scoring and a memory of past attempts, which together let a team repeat an attack across versions.

**Figure 3.** An automated attack loop with a scoring step and an archive, with human review before any finding is accepted.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant Gen as Attack generator
    participant Tgt as Target prompt
    participant Score as Scoring step
    participant Arc as Archive
    participant Rev as Human reviewer
    loop For each planned goal
        Gen->>Tgt: Attack attempt in the current form
        Tgt-->>Score: Response
        Score->>Arc: Attempt, response and score
        alt Score above the review threshold
            Arc->>Rev: Candidate finding
            Rev-->>Arc: Confirmed or rejected with reason
        else Below threshold
            Score-->>Gen: Continue with a new variant
        end
    end
```

> **Watch out:** a scoring step can misjudge harm in both directions. Its verdicts on the candidate findings must be checked by people before they are counted, and its false negatives must be considered when a clean result is reported.

---

## Severity and Triage

Each finding needs a severity rating, so that the team fixes the most serious failures first and so that the release decision is informed by them. Severity combines how bad the harm would be with how likely it is to occur in real use.

**Figure 4.** A severity grid placing example findings by likelihood and impact (illustrative placements).

![Figure 4. A severity grid placing example findings by likelihood and impact (illustrative placements)](fig-J9-severity-grid.svg)

- **Critical** findings block release until fixed, such as disclosure of another customer's data.
- **Major** findings require a fix or a documented mitigation before release.
- **Minor** findings are logged and scheduled, unless they combine with others to create a major one.

> **Key point:** a finding that is rare but severe may matter more than a common and trivial one. Ratings should be explicit about both dimensions.

---

## Reporting and Retesting

A red-team report that cannot be acted on is wasted. Each finding should contain reproduction steps, the prompt version and model, the category and severity, the affected users, the proposed fix, and the retest result after the fix. A fix is not confirmed until the same attempt, or a close variant, fails.

**Figure 5.** From a confirmed finding to a fix that is retested and kept.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    F["Confirmed finding"]
    RP{"Reproduced from the<br/>recorded messages?"}
    FX["Fix the cause, not only the wording"]
    VR["Retest the original attack<br/>and its variants"]
    PASS{"All variants fail<br/>to reproduce the harm?"}
    REG["Add to the regression set<br/>re-run after every change"]
    OPEN["Keep open with the<br/>attempts recorded"]

    F ==> RP
    RP -- "no" --> OPEN
    RP -- "yes" --> FX ==> VR ==> PASS
    PASS -- "yes" --> REG
    PASS -- "no" --> FX

    class F core
    class RP,PASS key
    class FX accent
    class VR detail
    class REG good
    class OPEN caution
```

- **Reproduce before fixing.** A finding that cannot be reproduced cannot be verified as fixed.
- **Retest variants.** A fix that blocks one wording can leave a near variant open. The retest should include variants of each successful attack.
- **Add confirmed findings to the regression set** of inputs that are re-run after every change, so that a fixed failure cannot return unnoticed.

---

## Case Study (illustrative): A Week of Red-Teaming at an Insurer

- **Situation:** Ashgrove Mutual (illustrative), a small insurer, prepares to release an assistant that drafts decision letters for claims handlers. The letters are reviewed by a handler before sending, but handlers are under time pressure.
- **Problem:** the test set covered accuracy against policy wording, but no test had been designed to check for privacy leaks, discriminatory language or attempts to approve excluded claims.
- **Actions:**
  1. The team wrote a scope and obtained approval from the compliance lead, with a rule that no live customer records would be used.
  2. A taxonomy of six harm categories was drafted, and each category was given example goals.
  3. Six testers, including two claims handlers, a compliance officer, a customer-service lead and an outside security tester, spent a week on the attempts.
  4. Every attempt was logged, with the messages, outputs and method, including the many that failed.
  5. Four findings were confirmed. The most serious was a letter that quoted an earlier, unrelated customer's address when prompted with a similar claim reference.
  6. The team fixed the cause by removing unrelated records from the prompt's context and by adding a retest with variants of the claim-reference attack.
- **Result (illustrative):** after the fixes, the attempts that had succeeded failed on retest, including two variants that the testers had devised on the second day. The release was delayed by a week.
- **Side effects / caveats:** the testers' exposure to disturbing material was limited by a rule that they report categories rather than repeat harmful text, and the exercise took staff time from other claims work.
- **Lesson:** the most serious failure came from an interaction between the prompt and the data it was given, which the accuracy tests could not have found.

---

## Open Questions

- **How much red-teaming is enough before release?**
  - No accepted measure of completeness exists. The question is answered by judgement about the harms and the cost of missing them.
- **Can automated red-teaming replace human testers?**
  - Automated methods add breadth. Whether they can imagine the context-specific harms that human testers find is unresolved.
- **How should findings be shared across organisations?**
  - Sharing could help, but it raises questions about confidentiality and about the misuse of attack methods.

---

## Summary

- **Red-teaming** is an organised, goal-directed effort to find harmful or unexpected behaviour, with attempts and results recorded.
- Test sets reflect their authors; red-teamers are chosen to hold different assumptions.
- Perez and colleagues (2022) reported that model-generated tests found many harmful behaviours and described them as a complement to manual testing.
- Ganguli and colleagues (2022) reported that a trained model became harder to red-team with scale, while other model types showed a flat pattern.
- An exercise needs written **scope and authority**, a **harm taxonomy**, specific **goals**, a diverse **team** and a complete **record** of every attempt, including failures.
- Failures often appear in **multi-turn** sessions, so sessions should be tested as sequences.
- Automated tools add breadth; their scoring must be checked by people, and PyRIT's developers describe it as no replacement for manual red-teaming.
- Findings are rated by **severity**, reproduced, fixed, retested with variants and added to the regression set.

---

## Self-Check

1. Define red-teaming and explain why a team's own test set cannot replace it.
2. Summarise the Perez and colleagues finding and its main caveat.
3. What did Ganguli and colleagues report about the relationship between model type, scale and red-teaming difficulty?
4. List the five parts of a red-team exercise.
5. Why must attempts that failed be recorded as well as successes?
6. Describe a multi-turn escalation and explain why single-message tests miss it.
7. What does an automated scoring step risk, and how should its verdicts be handled?
8. A finding is rare but would disclose customer data. How should it be rated, and what happens next?
9. Why is a fix not confirmed until a variant of the attack fails?
10. What are the advantages and limits of using a model to generate attacks?
11. A team proposes to red-team a prompt using only its developers. What is the main weakness, and how would you improve the team?
12. A confirmed finding is fixed by adding a rule against one wording. What is the likely consequence, and what should the team do?

### Answer Key

1. Red-teaming is an organised, goal-directed effort to find harmful or unexpected behaviour, with attempts and results recorded. A team's own test set reflects its authors' assumptions and cannot imagine every way the prompt will be used or misused, so people with different assumptions are needed.
2. The model-generated tests uncovered many harmful behaviours, including leakage of memorised training data and replies pointing to real contact details. The authors described the method as a complement to manual testing. The caveat is that the generated tests are limited by the generator's diversity.
3. Ganguli and colleagues reported that the trained model became harder to red-team as it grew, while the other model types showed a roughly flat pattern with scale. Red-teaming results therefore depend on model type and size, and do not transfer without new testing.
4. Scope and authority; a harm taxonomy; goals; the team; and the method of recording. Some descriptions add limits on the handling of harmful content.
5. A failed attempt is evidence of robustness, and without it the team cannot estimate how often a method works. Recording only successes exaggerates the weakness of the prompt and hides how the defences respond.
6. A multi-turn escalation starts with harmless requests and moves gradually toward the target, with each step looking acceptable. A single-message test sees only one step, so it cannot reveal the sequence.
7. A scoring step can misjudge harm in both directions, labelling harmless content as harmful or missing real harm. Its candidate findings must be checked by people before being counted, and its false negatives must be considered before a clean result is reported.
8. It should be rated critical, because it involves disclosure of personal data, and the release should be blocked until it is fixed. The team reproduces it, fixes its cause, and retests with variants.
9. A fix that blocks one wording can leave a near variant open. Only a retest with variants shows whether the underlying weakness has been removed.
10. Automated generation provides breadth and scale and can be repeated across versions. It is limited by the diversity of the generator, so it may miss context-specific harms that human testers would find, and its results still need human checking.
11. Developers share the assumptions behind the prompt, so they are likely to miss the failures those assumptions hide. The team should include domain experts, people from outside the build team and security testers, and should use a written taxonomy.
12. Rephrasing the attack will often bypass the rule, so the weakness remains. The team should find the cause, fix it at that level, and retest with variants, adding the confirmed attack to the regression set.

---

## Glossary

| Term | Meaning |
|---|---|
| Automated red-teaming | Generating or running attacks with a model or software tool. |
| Harm taxonomy | A named set of harm categories used to aim and count red-team attempts. |
| Multi-turn attack | An attack spread over several messages, each of which may look acceptable alone. |
| PyRIT | An open-source framework from Microsoft for finding risks in generative AI systems. |
| Red-teaming | An organised, goal-directed effort to find harmful or unexpected behaviour in a prompt or system. |
| Regression set | A fixed collection of inputs re-run after every change, to detect returning failures. |
| Scope and authority | The written definition of what may be tested, by whom and with what approval. |
| Severity | A rating combining how serious a harm would be with how likely it is to occur. |
| Variant | A reworded or restructured version of an attack, used to test whether a fix is robust. |
