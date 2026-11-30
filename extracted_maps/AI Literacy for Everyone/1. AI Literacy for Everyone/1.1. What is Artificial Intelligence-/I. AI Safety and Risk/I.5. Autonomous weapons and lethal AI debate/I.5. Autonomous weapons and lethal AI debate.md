# I.5. Autonomous weapons and lethal AI debate

On 2 December 2024 the United Nations General Assembly voted 166 to 3, with 15 abstentions, on a resolution expressing concern about lethal autonomous weapons systems. The scale of the vote shows broad unease, yet it did not create a treaty and three states voted against it. Underneath the diplomacy sits a practical question for engineers, commanders and lawyers: at what point does a machine that selects and attacks targets stop being a tool a person uses and become the decision-maker?

> **Definition — Lethal autonomous weapon system (LAWS):** a weapon system that, once activated, can select and engage targets without further intervention by a human operator.

> **Definition — Meaningful human control:** a contested term used by campaigners and some governments for the idea that people must understand, direct and be able to stop a weapon's use closely enough to answer for its effects. Its precise meaning is still under negotiation.

**Why it matters**

- **Moral weight** — choosing to kill a person is treated in law and ethics as a human act that carries responsibility.
- **Legal design** — the law of armed conflict assumes that people make judgements about targets, harm and precautions.
- **Speed and scale** — a software-controlled weapon can act faster than a person can review, and can be produced and copied in large numbers.
- **Engineering reality** — for these systems the decision logic is software, so its design, testing and change control are matters of life and death.
- **Proliferation** — technology that is cheap, commercial and widely available spreads beyond the states that first build it.

---

## What Makes a Weapon Autonomous

### Automatic is not the same as autonomous

- **Automatic weapons** follow a fixed rule once triggered. A pressure-activated mine fires when a vehicle drives over it; a fixed sentry gun fires at anything that crosses a line.
- **Automated systems** carry out sequences of steps that people designed in advance, with little variation.
- **Autonomous systems** take in sensor data in an open environment and decide, by their own processing, which object to engage. The key difference is that the choice of target is made by the machine rather than fixed by the designer or the operator.

> **Watch out:** the boundary is blurry. A defensive system that intercepts incoming rockets chooses its targets from sensor data, yet most people do not call it a lethal autonomous weapon. Definitions in negotiations turn on what is selected, what is engaged and how much human involvement remains.

### Degrees of human involvement

Military writing often describes autonomy by where the human sits in the engagement cycle, which is the sequence of finding, deciding and acting on a target.

| Degree | Where the human sits | What the machine does alone | Illustrative example |
|---|---|---|---|
| Human in the loop | Approves each engagement before it happens | Detects and ranks possible targets | An aid that proposes targets, with an operator who confirms each one |
| Human on the loop | Supervises and can veto within a time window | Selects and engages within limits set in advance | A defensive interceptor that a supervisor can halt |
| Human out of the loop | Sets the mission, then takes no part in individual engagements | Selects and engages without any human check | The fully autonomous weapon that the debate concerns |

**Figure 1.** Three degrees of human involvement in an engagement (schematic).

![Figure 1. Three degrees of human involvement in an engagement (schematic)](fig-I5-scope.svg)

- **The labels are a shared vocabulary, not a legal test.** Governments define autonomy in different ways, and critics argue that "on the loop" supervision can be nominal if the operator has seconds to act.

---

## The Technical Problems

### Targeting error

- **Learned recognition** — most modern target recognition is a statistical classifier trained on examples. It recognises patterns that were correlated with a target class in the training data.
- **Civilian look-alikes** — a person carrying a tool, a farm vehicle and a military truck can share visual features, and a civilian object can resemble a military one.
- **Benign test ranges** — accuracy measured on clean, well-lit scenes says little about performance in dust, smoke, night, urban clutter or deliberate concealment.
- **Confidence is not correctness** — a classifier can report high confidence in a wrong answer, so a confidence score is not by itself a safety guarantee.

### Brittleness outside training conditions

- **Distributional shift** — when the conditions of use differ from the conditions of training, performance can fall sharply. Changes in terrain, weather, sensors, clothing or camouflage all count.
- **Silent failure** — a system may keep producing answers with the same confident format after its inputs have moved outside what it learned, so the failure is not obvious to an operator.

### Adversarial manipulation

- **Adversarial examples** — researchers have shown since 2013 that small, deliberate changes to an input can cause an image classifier to produce a confident wrong label. The changes can be too small for a human observer to notice.
- **Physical adversaries** — a pattern on a vehicle, a designed garment or deliberate decoys could aim to exploit a recognition system, and an adversary has every incentive to try.
- **Link attacks** — jamming, spoofing or cutting a communications link can leave a system acting on its own with stale information. The designers must decide in advance what it does when it loses contact.

### Speed and the limits of oversight

- **Short engagement windows** — in some defensive and anti-vehicle roles a decision may be needed within seconds, leaving little time for a person to review the information.
- **Automation complacency** — people who supervise a reliable-looking system tend to approve its recommendations quickly, and their attention drifts. Supervision can therefore become a formality.

> **Key point:** the technical problems are not only about whether a machine can recognise a target. They are about whether a person can know when the machine is wrong, and whether there is time to stop it.

### Case study (illustrative): adding autonomous recognition to a loitering munition

- **Situation:** a defence ministry upgrades a loitering munition, which hovers over an area before striking, with a vision model so that it can keep tracking a target when its radio link is jammed.
- **Problem:** the supplier's results come from open test ranges in daylight. Nobody has tested the system in an urban setting at dusk, where people and vehicles overlap.
- **Diagnosis and actions:**
  1. The programme office proposes an "on the loop" mode, in which the machine engages anything it recognises with confidence.
  2. Engineers propose a confidence threshold. A review board asks what the system does when confidence is 0.6, and no one has an answer.
  3. The review board asks for logs of every engagement decision, and the supplier cannot show how the model was validated for the conditions of use.
- **Result:** the programme keeps human confirmation for any engagement in which a person may be present, and allows autonomous action only against vehicles in a pre-defined area.
- **Side effects and caveats:** early trials show operators approving most recommendations within seconds, which raises the question of whether the confirmation is real.
- **Lesson:** the decision about when the machine may act is taken in requirements, testing and procurement, long before any engagement.

**Figure 2.** Points where a recognition-based system can fail in use (schematic).

![Figure 2. Points where a recognition-based system can fail in use (schematic)](fig-I5-technical.svg)

---

## International Humanitarian Law

The law of armed conflict, also called international humanitarian law (IHL), governs the conduct of hostilities. Its core is the Geneva Conventions of 1949 and Additional Protocol I of 1977. Its principles apply to any weapon, including one that is autonomous, and that is the basis for most of the legal argument.

| Principle | What it requires in an attack | Why it is hard for a machine |
|---|---|---|
| Distinction | Separate combatants from civilians, and military objectives from civilian objects | Recognition depends on context such as surrender, injury or whether a person is taking part in hostilities |
| Proportionality | Expected harm to civilians must not be excessive compared with the concrete and direct military advantage anticipated | The comparison involves value judgements that are hard to reduce to measurable inputs |
| Precaution | Verify the target, choose means that minimise civilian harm, and cancel or suspend an attack if it proves wrong | Verification and last-minute changes depend on information that a system may not have |

**Figure 3.** The three IHL principles and the judgements each requires (schematic).

![Figure 3. The three IHL principles and the judgements each requires (schematic)](fig-I5-ihl.svg)

> **Watch out:** whether a machine can satisfy these principles is contested. Supporters argue that narrow systems can meet them in well-defined settings, and that the principles bind the people who deploy a weapon rather than the weapon itself. Critics argue that proportionality and distinction involve contextual human judgement that cannot be fully specified in advance.

### Human judgement in defence policy

> **Study card — US Department of Defense Directive 3000.09 (2012)**
>
> - **Content:** the directive requires appropriate levels of human judgement over the use of force for autonomous and semi-autonomous weapon systems.
> - **Significance:** a national policy that accepts autonomy in principle but makes human judgement a requirement, and that places senior review before such systems are developed or fielded.
> - **Limit:** a directive is an internal policy. It binds the department that issued it and is not a treaty.

### Accountability under the law

- **Individual responsibility** — IHL attaches responsibility to the people who plan, decide and carry out an attack. A commander who deploys an unlawful weapon can be held to account, but identifying the decisive human act in a learned system is harder.
- **The responsibility gap** — some scholars argue that when a system's behaviour was learned rather than specified, no individual can fairly be blamed for an outcome that nobody chose. Others reply that responsibility is distributed across the designers, testers, commanders and operators who each made choices.
- **The crumple zone** — when a system combines automation and people, blame often falls on the nearest operator, even if the design gave that person little real control.

---

## Arguments for Prohibition or Regulation

### The case for a prohibition

- **Human dignity** — campaigners, including the Stop Killer Robots coalition, argue that delegating the decision to kill to a machine is morally unacceptable in itself, whatever its accuracy.
- **Legal fit** — some argue that distinction and proportionality require human judgement, so systems that remove it cannot comply with IHL in general.
- **Predictability** — learned systems can behave in ways their designers did not foresee, which is hard to reconcile with the law's requirement that attacks be controlled.
- **Stability** — low cost and mass production could lower the threshold for using force and accelerate an arms race.
- **Accountability** — where no one can be clearly answerable, the law's deterrent and remedial functions are weakened.
- **The ICRC position** — the International Committee of the Red Cross has called for new rules that prohibit unpredictable autonomous weapons and anti-personnel autonomous weapons, and restrict other autonomous weapons.

### The case for regulation without a new prohibition

- **Existing law applies** — supporters argue that the Geneva framework already governs any weapon, so the priority is strict compliance rules for use, rather than a new category of weapon.
- **Definition problem** — "autonomy" is hard to define in a way that law can enforce, and a ban that depends on a definition may be evaded by changing the design.
- **Verification** — the same software and sensors serve civilian and military purposes, and a system's behaviour cannot easily be inspected from outside.
- **Military value** — some states and analysts argue that defence against very fast attacks, and the protection of their own forces, may require automation.
- **Possible humanitarian benefit** — some researchers, such as the roboticist Ronald Arkin, have argued that machines need not suffer fear or anger and could in principle follow rules more consistently than stressed soldiers. This is contested: critics doubt that such systems can be shown to perform better in real conflict.

| Position | What it proposes | Typical argument |
|---|---|---|
| Prohibition | A binding treaty banning some or all autonomous weapons | Dignity, legal fit, predictability, stability |
| Restriction | Bans on the most dangerous categories and binding limits on the rest | Some uses may be lawful if human control is kept |
| Existing law with guidance | No new treaty; compliance rules and national policy | The law already applies; definitions are hard |
| Pro-development | Development and use guided by policy and testing | Defence value; possible humanitarian gains |

**Figure 4.** Positions in the debate, from prohibition to development under existing policy (schematic).

![Figure 4. Positions in the debate, from prohibition to development under existing policy (schematic)](fig-I5-positions.svg)

---

## The Diplomatic Process

### Talks under the Convention on Certain Conventional Weapons

- **Forum** — the Convention on Certain Conventional Weapons (CCW) has hosted discussions of autonomous weapons since 2014.
- **Consensus** — the CCW makes decisions by consensus, so a small number of states can block a step that most others support.
- **Output so far** — the discussions have produced a shared set of guiding ideas, but not a binding instrument, and disagreement persists over what the ideas require.

### The UN General Assembly votes

- **December 2023** — a resolution on lethal autonomous weapons systems passed with 152 votes in favour, 4 against and 11 abstentions.
- **December 2024** — resolution 79/62, sponsored by Austria, passed with 166 votes in favour, 3 against and 15 abstentions. The three against were Belarus, the Democratic People's Republic of Korea and the Russian Federation.
- **Content** — the resolution expressed concern about the negative consequences of these systems for security and stability. It did not mandate treaty negotiations, but it called for new international consultations.
- **Advocacy response** — Human Rights Watch argued that the vote should spur treaty negotiations on a ban.

> **Watch out:** a growing majority in a General Assembly vote is not a treaty. Such resolutions are not binding, and the abstentions and opposing votes show where the practical resistance lies. Rising support and a stalled forum can both be true at once.

**Figure 5.** Milestones in the diplomatic process, 2012 to 2024 (schematic timeline).

![Figure 5. Milestones in the diplomatic process, 2012 to 2024 (schematic timeline)](fig-I5-diplomacy.svg)

---

## Professional Issues for Engineers, Companies and Procurement

### Engineers

- **Define the decision boundary** — state exactly what the system may select, what it may engage and under which conditions, and write this down before building the target logic.
- **Test where it will be used** — validate against the environments, lighting, clutter and adversarial conditions of the intended use, and report the cases where it fails.
- **Log decisions** — record the inputs, confidence, mode and human actions for each engagement so that events can be reconstructed.

### Companies

- **Choice of customers and uses** — a company that builds recognition software decides whether it will supply weapon programmes at all, and on what terms.
- **Dual-use products** — the same vision model can serve search and rescue, traffic monitoring and targeting, so restrictions in contracts and acceptable-use policies matter.

### Defence procurement

- **Requirements and acceptance** — procurement sets the operational envelope, the test standard and the accountability rules before a system is delivered.
- **Software change control** — updates to a fielded system change its behaviour, so procurement contracts should require re-testing and records of each change.
- **Audit access** — buyers need access to data, logs and validation evidence, not only to a supplier's summary of results.

---

## Open Questions

- **Can autonomy be defined in a way that law can enforce?**
  - Definitions turn on which functions are delegated, and states disagree about where the line lies.
- **Can the performance of a weapon's learned recognition be verified for its real conditions of use?**
  - Testing covers finite cases, and adversaries may find cases that testers did not.
- **Does automation reduce or increase harm to civilians?**
  - Plausible arguments exist on both sides, and the evidence from real conflicts is limited and contested.
- **Can a binding treaty be negotiated under consensus rules when major militaries are cautious?**
  - The General Assembly route and the CCW route may lead to different outcomes.
- **How can meaningful human control survive shrinking decision times?**
  - Faster systems leave less room for oversight, and no agreed standard for an adequate time window exists.

---

## Summary

- A **lethal autonomous weapon system** selects and engages targets without further human intervention; the boundary between automatic, automated and autonomous is blurred.
- **Human in, on and out of the loop** describe degrees of human involvement, and the labels are not a legal test.
- Technical problems include **targeting error**, **brittleness** under distributional shift, **adversarial manipulation**, short decision windows and **automation complacency**.
- **International humanitarian law** requires **distinction**, **proportionality** and **precaution**, and whether machines can satisfy them is contested.
- **DoD Directive 3000.09 (2012)** requires appropriate levels of human judgement over the use of force.
- The case for a **prohibition** rests on dignity, legal fit, predictability and stability; the case against a new treaty rests on existing law, definitional problems, verification and military value.
- The **CCW** has discussed the issue since 2014 under consensus rules, while the **General Assembly** voted 166 to 3 with 15 abstentions in December 2024 on a non-binding resolution.
- For practitioners, the central question is whether a human can notice, understand and stop a machine's decision in time, and whether that is designed, tested and bought as a requirement.

---

## Self-Check

1. Define a lethal autonomous weapon system and explain why the definition is contested.
2. Distinguish an automatic weapon, an automated system and an autonomous system with one example of each.
3. Describe the three degrees of human involvement and say what the human does in each.
4. Why is a high accuracy score on an open test range weak evidence of performance in urban clutter at dusk?
5. What is an adversarial example, and why does it matter for a targeting system?
6. Explain what automation complacency is and how it weakens human oversight.
7. State the three principles of IHL relevant to attacks and the judgement each requires.
8. Give the strongest argument for a prohibition and the strongest argument against a new treaty.
9. What does DoD Directive 3000.09 require, and what is its status?
10. What are the responsibility gap and the moral crumple zone, and how do they differ?
11. Summarise the votes of December 2023 and December 2024, and say what the 2024 resolution did and did not do.
12. Why does the consensus rule in the CCW matter for the diplomatic outcome?
13. In the illustrative loitering munition case, which decision was the critical one, and why?
14. Write a requirement for human oversight of an autonomous defensive interceptor that a procurement team could test.

### Answer Key

1. A system that selects and engages targets without further human action once activated. "Select", "engage" and "meaningful human control" are read differently by different states, so the scope of any treaty depends on the definition.
2. An automatic weapon fires on a fixed trigger, such as a pressure mine. An automated system runs a designed sequence. An autonomous system chooses which object to engage from sensor data.
3. In the loop: the human approves each engagement. On the loop: the human supervises and can veto within a time window. Out of the loop: the human sets the mission but takes no part in individual engagements.
4. Clean daylight tests omit dust, smoke, night, clutter and concealment, so accuracy there does not predict performance in those conditions.
5. An input changed in a small, deliberate way so that a classifier gives a confident wrong answer. A hostile party could exploit this, and the operator may not notice.
6. Operators of a reliable-looking system tend to trust and approve its outputs quickly, so the human check becomes a formality.
7. Distinction requires separating combatants from civilians and military objectives from civilian objects. Proportionality requires that expected civilian harm not be excessive. Precaution requires verifying targets, minimising harm and halting an attack that proves wrong.
8. For prohibition: the decision to kill should not be delegated to a machine, and legal judgement cannot be fully specified in advance. Against a new treaty: existing IHL already governs any weapon, and autonomy is hard to define and verify.
9. It requires appropriate levels of human judgement over the use of force and senior review before such systems are developed or fielded. It is an internal defence policy, not a treaty.
10. The responsibility gap is the concern that no one can fairly be blamed for a learned system's behaviour. The crumple zone is blame falling on the nearest operator who had little real control.
11. December 2023: 152 in favour, 4 against, 11 abstentions. December 2024: 166, 3 and 15. The 2024 resolution expressed concern and called for consultations, but did not mandate treaty negotiations.
12. Under consensus, a small number of states can block progress in the CCW, which is one reason the General Assembly has become an alternative route.
13. The critical decision was to allow autonomous engagement without a validated confidence standard for the conditions of use, and without an answer for low confidence. It was taken in requirements and procurement, before any engagement.
14. A sound requirement names the harm to avoid, the required operator action, a minimum response time, the information the operator must see, and a default of holding fire if the operator does not act. It is testable by timed trials.

---

## Glossary

| Term | Meaning |
|---|---|
| Adversarial example | An input changed in a small, deliberate way so that a classifier gives a confident wrong output. |
| Automation complacency | Over-trust in a reliable-looking automated system, leading to quick approval and weak supervision. |
| Brittleness | A system's tendency to fail sharply when conditions differ from those it was built for. |
| Convention on Certain Conventional Weapons (CCW) | A UN treaty framework under which states have discussed autonomous weapons since 2014 by consensus. |
| Crumple zone | The tendency to blame the nearest human operator for an automated system's outcome. |
| Distinction | The IHL principle of separating combatants from civilians and military objectives from civilian objects. |
| Distributional shift | A change between the conditions of training and the conditions of use that reduces performance. |
| Human in the loop | Arrangement in which a person approves each engagement before it happens. |
| Human on the loop | Arrangement in which a person supervises and can veto within a time window. |
| Human out of the loop | Arrangement in which a person sets the mission but takes no part in individual engagements. |
| International humanitarian law (IHL) | The body of law that governs the conduct of armed conflict, also called the law of armed conflict. |
| Lethal autonomous weapon system | A weapon that selects and engages targets without further human intervention once activated. |
| Meaningful human control | A contested term for enough human understanding and authority over a weapon's use to answer for its effects. |
| Precaution | The IHL principle requiring feasible steps to verify targets, minimise civilian harm and halt an attack that proves wrong. |
| Proportionality | The IHL principle that expected civilian harm must not be excessive relative to anticipated military advantage. |
| Responsibility gap | The concern that no person can fairly be held responsible for a learned system's behaviour. |
