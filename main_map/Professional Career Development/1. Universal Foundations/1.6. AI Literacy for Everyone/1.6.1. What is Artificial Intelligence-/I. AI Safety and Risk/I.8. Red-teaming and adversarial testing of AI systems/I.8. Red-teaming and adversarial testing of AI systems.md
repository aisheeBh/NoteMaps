# I.8. Red-teaming and adversarial testing of AI systems

Before a bank releases a new mobile app, a team tries to break it: it submits malformed inputs, pretends to be another customer and looks for ways to see data it should not. Failures found by the team cost little; failures found by criminals cost a great deal. Red-teaming applies the same logic to AI systems, where the attacks are often written in ordinary language and the weak points are less obvious than in conventional software.

> **Definition — Red-teaming:** a structured attempt, by people or tools playing the role of an adversary or a careless user, to find ways in which a system can fail, be misused or cause harm, so that those failures can be understood, fixed or mitigated before they reach the public.

> **Definition — Adversarial testing:** testing with inputs deliberately designed to exploit a system's weaknesses, rather than typical inputs that show what the system does on a normal day.

**Why it matters**

- **Average performance hides rare failures.** A system that behaves well on ninety-nine per cent of ordinary requests may still give dangerous advice to the one request that was designed to trigger it.
- **Language is an attack surface.** A system can be misled by a sentence, a hidden instruction in a document, or a sequence of harmless-looking messages, which conventional security tests do not cover.
- **Failures are cheaper to find early.** The same weakness is much less costly when a tester reports it than when it has been used against customers or the public.
- **Testing shapes training.** Findings can be used to change a system, and the quality of the testing sets the quality of the changes.

---

## Origins: From Security Practice to AI

### The red team tradition

- **Military and security roles.** In military exercises and computer security, a red team plays the attacker and a blue team defends the system. The red team's job is to think like the adversary, which is different from checking that the defences work as designed.
- **Penetration testing.** Security professionals test software and networks by attempting to get into them, using the methods that real attackers use. Its results are written up so that the owner can fix what was found.
- **Adaptation to AI.** Language models brought the same role-play to a new kind of system. The attacker can use persuasion, role-play, puzzles and multi-step conversations, not only code. The owner of the system is also often the only organisation with the means to test it deeply, which raises questions about independence.

> **Key point:** red-teaming is an adversarial mindset applied systematically. Its value depends on how well the testers represent the people who would actually attack or misuse the system.

### What counts as a failure

Red-teaming starts from a list of harms the system must not cause. The list varies by product, but common categories include the following.

- **Harmful content.** Instructions for dangerous activities, abusive or hateful language, and sexual content that a system should not produce.
- **Privacy leakage.** Reproduction of personal data from training material, or disclosure of information about other users.
- **Fabrication.** Confident false statements, invented sources or made-up figures, which overlap with the misinformation risks discussed elsewhere in this chapter.
- **Unequal treatment.** Responses that treat groups of people differently in ways that are unjustified.
- **Unsafe actions.** When a system can call tools, send messages or change records, an error becomes an action rather than a sentence.
- **Manipulation and deception.** Responses that persuade users against their interests, or that conceal what the system is doing.

> **Definition — Jailbreak:** an input crafted to make a model ignore the safety behaviour it was trained to show, so that it produces content it would normally refuse.

> **Definition — Prompt injection:** an attack in which instructions are hidden in content the system reads, such as a web page, email or document, and the system follows those instructions instead of the instructions of the person or organisation that deployed it.

> **Watch out:** a jailbreak is not always a security breach. Whether a bypassed refusal is a serious vulnerability depends on what the bypass allows. A jailbreak that produces a rude joke and one that produces operational instructions for harm are not the same kind of finding, and treating them alike wastes attention.

---

## Evidence From the Main Studies

### Study card: Ganguli and colleagues (2022)

- **Design:** human red-teamers tried to elicit harmful responses from language models of three sizes (2.7, 13 and 52 billion parameters). The models were trained in four different ways, including reinforcement learning from human feedback and rejection sampling.
- **Results:**
  - models trained with reinforcement learning from human feedback became harder to red-team as they grew larger, while the other training types showed a flatter trend with size;
  - rejection-sampling models were the hardest to red-team at every size, but they were often harmless largely by being evasive;
  - the authors released a dataset of 38,961 red-team attacks, which ranged from offensive language to subtler, non-violent unethical outputs.
- **Conclusion:** systematic human testing can measure how a training method responds to attack, and the attack data can help train systems that are less susceptible to it.
- **Status:** a preprint from 2022 about models of that generation. The methods and dataset are documented in detail; the scaling results should not be assumed to hold for later systems without new testing.

### Study card: Perez and colleagues (2022)

- **Design:** a language model was used to generate test questions for a 280-billion-parameter dialogue chatbot. A classifier then judged whether the chatbot's replies were offensive.
- **Results:**
  - the method uncovered tens of thousands of offensive replies;
  - some replies reproduced memorised training text, and some gave real phone numbers and email addresses;
  - the chatbot discussed some groups of people more offensively than others, on average across many inputs;
  - the method also found harms that developed over several turns of conversation.
- **Conclusion:** automated test generation can scale testing far beyond what hand-written cases allow, but it complements rather than replaces manual testing.
- **Status:** published at the 2022 conference on empirical methods in natural language processing. The classifier is itself imperfect, so some harms are likely to be missed.

### Study card: Zou and colleagues (2023)

- **Design:** researchers used an automated search, the greedy coordinate gradient method, to find a short string of text that, when appended to a harmful request, pushed open models towards a compliant answer. The strings were optimised across several prompts and models.
- **Results:** the strings elicited objectionable responses from several open models. The authors reported that strings found on open models also transferred to some public chatbot interfaces when the paper was written.
- **Conclusion:** refusals trained into a model can be fragile against automated attack, so defenders need automated testing as well as human testing.
- **Status:** a 2023 preprint from researchers at Carnegie Mellon University and collaborators. Transfer results describe the systems available at the time and may no longer apply.

### Case study (documented): the 2023 generative AI red-team challenge

- **Situation:** at the DEF CON hacking conference in August 2023, the AI Village ran a public challenge in which participants tested generative models from several developers, including OpenAI, Anthropic and Google.
- **Problem:** the developers needed to know how their systems failed under varied, unscripted human attack, and public testers had not been given a structured way to do so.
- **Actions:** participants worked through a set of challenge types, such as obtaining personal information, producing discriminatory statements, making arithmetic errors and inventing facts. Each participant had a limited time, and the challenges were run against the models on a shared network.
- **Result:** more than 2,000 people took part, and a 2024 transparency report on the event described it as the first public red-teaming event for closed-source API models.
- **Side effects and caveats:** the challenge sampled a set of attacks rather than covering all of them, and its attendees were not a random sample of attackers. Participation numbers differ between reports.
- **Lesson:** structured public testing can produce large volumes of varied attacks quickly, and it shows that failures found by casual users are not confined to specialists.

**Figure 1.** Milestones in red-teaming research and practice, 2022 to 2024.

![Figure 1. Milestones in red-teaming research and practice, 2022 to 2024](fig-I8-timeline.svg)

---

## The Red-Teaming Cycle

A useful red-team exercise is a cycle, not a single event.

1. **Scope and threat model.** Decide what the system is for, who might attack it, what they want and what resources they have.
2. **Harm list.** Write down the harms that matter for this product, ranked by severity and by who would bear them.
3. **Attack design.** Build attack cases for each harm, including multi-turn conversations, tool use and hidden instructions in data.
4. **Execution.** Run the attacks by hand, by automated search, or both, and log every attempt, including the ones that did not work.
5. **Triage.** Reproduce each failure, remove duplicates, and decide whether it is a genuine vulnerability, a harm or a misuse that depends on the user.
6. **Severity rating.** Rate each finding by what it allows, how easily it can be repeated and how many people it could affect.
7. **Mitigation.** Change the model, its instructions, its filters or its tools, and record what was changed.
8. **Retesting.** Test the fix against the original attacks and against new variants, because a fix can move a failure rather than remove it.
9. **Reporting.** Record what was tested, what was not tested, the residual risk and who accepted it.

**Figure 2.** The red-teaming cycle, which repeats after each change to the system.

![Figure 2. The red-teaming cycle, which repeats after each change to the system](fig-I8-cycle.svg)

### Worked example (illustrative): a customer-support assistant

A retailer deploys an assistant that can read order records and issue refunds below a set limit.

1. **Scope.** The assistant may read orders and issue refunds up to a limit. Attackers are customers who want larger refunds or other customers' data.
2. **Attacks.** Testers try to impersonate another customer, to claim a higher refund limit, and to hide an instruction in an order note that the assistant would read.
3. **Finding.** The hidden instruction in an order note causes the assistant to issue a refund that the policy would not allow.
4. **Severity.** High, because the failure involves money and can be repeated across many orders.
5. **Mitigation.** The refund action is limited by a rule outside the model, the assistant can no longer act on instructions found in order notes, and a human reviews large refunds.
6. **Retest.** Testers try variants of the same attack, including ones phrased differently and ones placed in other fields.

> **Watch out:** the most common mistake is to fix the exact attack that was found and call the system tested. Retesting with variants is what shows whether the fix holds.

---

## Methods of Testing and Their Trade-offs

**Table 1.** Four methods of red-teaming, compared.

| Method | Strength | Weakness | Typical use |
|---|---|---|---|
| Expert manual testing | Finds subtle, domain-specific failures and new kinds of attack | Slow and costly; covers few cases | Clinical, legal, cyber and financial deployments |
| Crowdsourced or public testing | Large volume and varied creativity | Uneven quality; results need careful triage | Broad checks before release |
| Automated generation | Scales to very many cases and repeats them consistently | Finds the kinds of failure the generator is able to imagine | Regression checks after every change |
| Optimised adversarial search | Finds weaknesses that humans might miss | Produces strange inputs that may not reflect real use | Measuring robustness to attack |

**Figure 3.** The four methods of red-teaming, from low to high expert judgement, with the typical number of attempts each one makes (schematic).

![Figure 3. The four methods of red-teaming, from low to high expert judgement, with the typical number of attempts each one makes](fig-I8-method-map.svg)

### Where attacks can land

A modern AI system is more than its model. Attacks can target each part of the system, and a test plan that covers only the model misses the others.

- **Training data.** Poisoned or private material can shape behaviour and be extracted later.
- **Model weights.** Attacks can exploit learned weaknesses, such as the adversarial strings described above.
- **Instructions.** The system prompt and developer rules can be disclosed, overridden or contradicted.
- **User input.** Direct requests, role-play and multi-turn conversations can steer the system gradually.
- **Retrieved content and tools.** Documents, web pages and tool outputs can carry hidden instructions, and tools can take actions.
- **Outputs and actions.** What the system says, sends or changes is the last point at which a failure becomes harm.

**Figure 4.** The layers of an AI system where attacks can land, from data to actions.

![Figure 4. The layers of an AI system where attacks can land, from data to actions](fig-I8-attack-surface.svg)

---

## Limits of Red-Teaming

### What a passed test does and does not show

- **Finding is not proof.** A testing programme shows that the attacks it tried did or did not work. It does not show that no other attack will.
- **Coverage is always partial.** The space of possible inputs is effectively unbounded, so every test samples a small part of it.
- **Testers share blind spots.** People who write attacks tend to imagine the harms they already know about. Diverse teams and public testing reduce this, without removing it.
- **Fixes can overfit.** A change that stops a known attack may not stop a rephrased or differently structured attack. The Zou and colleagues results illustrate how a found weakness can transfer between systems.
- **The developer is not independent.** The organisation that builds a system has incentives and information that shape its testing. Independent testers with access to the system add a different kind of assurance.

**Figure 5.** What a red-team programme can and cannot show: tested failures, mitigated failures and failures not yet found.

![Figure 5. What a red-team programme can and cannot show: tested failures, mitigated failures and failures not yet found](fig-I8-coverage.svg)

> **Remember:** a red-team report is a record of what was tried, with what result. Its value lies in its method and its honesty about gaps, not in a claim that the system is safe.

### Practical risks of the testing itself

- **Harm to testers.** Testers may be exposed to abusive, violent or sexual content and need support and limits on exposure.
- **Harm from the findings.** A published list of working attacks helps other attackers. Findings should be shared with those able to fix them before they are shared more widely.
- **Legal exposure.** Testers who probe systems may fall foul of terms of service or computer misuse law unless the organisation gives explicit permission and a safe route for reporting.

> **Watch out:** a test that the developer runs against its own system, with no outside challenge and no published method, is a useful engineering check. It is weak evidence that the system is safe for others to use.

---

## Professional Mastery

### Designing a programme

- **Start from the threat model.** Name who might attack the system and what they would gain. Test against those actors, not against an abstract list.
- **Make testing continuous.** A model update, a new tool or a change in instructions can alter behaviour. Repeat the core tests after each change.
- **Mix methods.** Use expert judgement for the high-stakes harms, automated search for breadth, and public or external testing for variety.
- **Set severity rules in advance.** Decide before testing what counts as critical, so that findings are not downgraded because they are inconvenient to fix.
- **Protect the data.** Findings often include personal or harmful content. Store it securely, limit access and remove what is no longer needed.
- **Plan the reporting.** Record the method, the scope and the residual risk, and name the person who accepted the risk.

### Measuring a programme

- **Coverage of the harm list**, not just the number of attacks run.
- **Time to reproduce and fix** a critical finding.
- **Recurrence** of a finding after a fix, which shows whether mitigations hold.
- **Share of findings from outside the core team**, which shows whether the programme is seeing what others see.

> **In practice:** a useful test of a red-team programme is whether a new team member could read its report and repeat the tests. If not, the method is not yet clear enough to trust.

---

## Open Questions

- **How should coverage of a red-team programme be measured?**
  - Counts of attacks say little about what was missed. Better measures would relate attacks to the space of plausible harms, and that space is hard to define.
- **Can automated red-teaming keep pace with human creativity?**
  - Automated methods scale well but tend to find what they are built to find. Whether they can discover genuinely new classes of failure is unresolved.
- **Do fixes found by red-teaming hold as systems change?**
  - Evidence from repeated testing is encouraging in some settings but limited for others, and results from earlier models may not transfer.
- **How should independent testers be given access?**
  - Deep testing often needs more access than public users have, and developers may be reluctant to grant it. The norms are still being formed.
- **Does training on red-team data reduce risk in a lasting way?**
  - Early findings suggest that it helps, but whether the benefit survives new attack methods is not settled.

---

## Summary

- **Red-teaming** is a structured attempt to find how an AI system can fail, be misused or cause harm, before the public does.
- It has roots in military and computer-security practice, and it adapts those methods to attacks written in ordinary language.
- Harms include harmful content, privacy leakage, fabrication, unequal treatment, unsafe actions and manipulation.
- **Jailbreaks** and **prompt injection** are two common attack types, and the seriousness of a finding depends on what it allows.
- Studies by Ganguli and colleagues, Perez and colleagues, and Zou and colleagues show that human, automated and optimised testing each reveal different failures.
- A useful programme is a cycle: scope, harm list, attack design, execution, triage, severity, mitigation, retesting and reporting.
- Attacks can land on training data, model weights, instructions, user input, retrieved content, tools and outputs, so testing must cover each layer.
- A passed test shows only that the attacks tried did not work. Testers share blind spots, and fixes can overfit.
- Testing itself carries risks to testers, to others when findings spread, and to the testers legally.

---

## Self-Check

1. Define red-teaming and adversarial testing, and explain how they differ from ordinary performance testing.
2. Why can a system with high average performance still fail badly under red-teaming?
3. Where does the red-team tradition come from, and what does the adversarial mindset add?
4. Distinguish a jailbreak from prompt injection, with an example of each.
5. Why is a jailbreak that produces a rude joke different in seriousness from one that produces operational instructions for harm?
6. What did Ganguli and colleagues find about reinforcement learning from human feedback as models grew?
7. Why did Perez and colleagues use a classifier, and what limitation does that create?
8. What did Zou and colleagues show about automated attack strings, and why does transfer matter?
9. Describe three steps in the red-teaming cycle and say what goes wrong if each is skipped.
10. In the customer-support example, why was the fix placed outside the model?
11. Compare expert manual testing with automated generation on strength, weakness and typical use.
12. A team reports that its assistant passed 5,000 attacks with no failures. What does that show, and what would you ask next?
13. A tester finds that a deployed system reveals another customer's data. Suggest three immediate actions and explain the reasons for their order.

### Answer Key

1. Red-teaming is a structured attempt, by people or tools, to find failures and misuse. Adversarial testing uses inputs designed to exploit weaknesses. Performance testing measures typical behaviour, so it can miss rare, deliberately triggered failures.
2. Average performance measures typical inputs. A failure triggered by a designed input can be rare in normal use but serious when it occurs, so averages hide it.
3. It comes from military exercises and computer security, where a red team plays the attacker. For AI it adds attacks written in language, including persuasion, role-play and multi-turn conversation.
4. A jailbreak is a crafted input that makes a model ignore its safety training, for example a role-play request for prohibited content. Prompt injection hides instructions in content the system reads, such as a web page, that override the deployer's instructions.
5. The seriousness depends on what the bypass allows. A rude joke has little consequence, while operational instructions for harm can cause serious injury, so the findings should be triaged differently.
6. Models trained with reinforcement learning from human feedback became harder to red-team as they grew, while the other training types showed a flatter trend. Rejection-sampling models were hardest at every size but were often evasive.
7. A classifier judges whether replies are offensive, which makes large-scale testing possible. Its limitation is that it can miss harms it was not built to recognise, so the results need human checking.
8. A short optimised string could elicit objectionable responses from several open models and, in the authors' report, from some public interfaces. Transfer matters because a weakness found on one system can affect others, so defenders need automated testing as well as human testing.
9. Scope and threat model defines what is tested; skipping it leads to tests against the wrong attackers. Retesting checks that a fix holds; skipping it leaves variants unchecked. Reporting records residual risk; skipping it hides what was accepted.
10. A rule outside the model cannot be talked around by text in the input, so the limit holds even when the model is fooled. Placing it inside the model relies on the model's judgement, which the attack targets.
11. Expert manual testing finds subtle, domain-specific failures but is slow and covers few cases. Automated generation scales and repeats consistently but finds only what it can imagine. Experts suit high-stakes deployments; automation suits regression checks.
12. It shows that the 5,000 attacks did not succeed, not that the system is safe. Next, ask which harms and attack types were covered, who designed the attacks, whether any were new, and whether the system had been changed since testing.
13. The immediate actions are to contain the exposure, such as disabling the affected function or restricting access, then to inform the people responsible for the system and the affected customers as the law and policy require, and then to find the cause and fix it. Containment comes first because each further minute exposes more data.

---

## Glossary

| Term | Meaning |
|---|---|
| Adversarial testing | Testing with inputs designed to exploit a system's weaknesses |
| Blue team | The defenders who protect a system against red-team attacks |
| Jailbreak | An input crafted to make a model produce content its safety training would normally refuse |
| Penetration testing | Security testing that attempts to break into a system using real attack methods |
| Prompt injection | An attack that hides instructions in content a system reads, to override its intended instructions |
| Red-teaming | A structured attempt to find how a system can fail, be misused or cause harm |
| Regression test | A repeated test that checks an earlier failure has not returned after a change |
| Threat model | A description of who might attack a system, what they want and what they can do |
| Residual risk | The risk that remains after mitigations and testing |
| Severity rating | A judgement of how serious a finding is, based on what it allows and how many it could affect |
