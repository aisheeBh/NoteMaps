# I.4. AI-powered cyberattacks and defences

In 2025 the AI developer Anthropic reported that a group it assessed as state-sponsored had used its coding assistant, Claude Code, to attempt to infiltrate roughly thirty organisations worldwide, succeeding in a small number. The company estimated that the AI performed most of the campaign's technical work, with occasional decisions left to people.

The same class of tools is used by security teams to sort alerts, find flaws and test their own systems. Whether AI mainly strengthens attackers or defenders is now one of the central questions in computer security.

> **Definition — Cyberattack:** an attempt to gain unauthorised access to, disrupt, or extract value from a computer system, network or the people who operate them.

> **Definition — Social engineering:** manipulating people into granting access, sending money or revealing information, rather than defeating technical controls directly.

> **Definition — Attack surface:** the set of points where an attacker can try to enter a system or influence its behaviour, including people, software, data and, for AI systems, the prompts and training data the system uses.

**Why it matters**

- **Volume and speed** — AI can make attacks cheaper and faster, so defenders face more attempts and less time to respond.
- **Quality of targeting** — messages, code and reconnaissance can be tailored to individuals and organisations at a scale that manual work could not match.
- **Defence depends on it too** — the same capabilities help security teams find weaknesses, triage alerts and test systems before attackers do.
- **AI systems are targets** — the models and assistants organisations now deploy have their own vulnerabilities, which can be exploited through the words they read.

---

## How AI Changes What Attackers Can Do

### Scale: tailored messages at low cost

Phishing is the most common route into organisations. Its traditional weakness for attackers was effort: a convincing, individually written message took time, so attackers either sent generic mass messages or invested heavily in a few targets.

- **Generic phishing** — cheap and easy to spot, with low success per message.
- **Targeted phishing** — written with knowledge of a person's role, colleagues and current projects; effective but costly to produce by hand.
- **AI-assisted phishing** — language models can produce fluent, personalised text in many styles and languages, which narrows the gap between the two.

**Study card — Hazell (2023), "Spear Phishing With Large Language Models"**

- **Design:** a preprint in which the researcher used GPT-3.5 and GPT-4 to generate personalised spear-phishing messages aimed at more than 600 British Members of Parliament.
- **Results:**
  - the models produced individually tailored messages for the targets;
  - each message cost a fraction of a cent to generate.
- **Significance:** the study demonstrated capability and cost. It did not establish how often real recipients would respond, so the study should not be read as a measure of real-world success.

**Figure 1.** Targeted phishing used to require hand effort; AI lowers the cost of tailoring (schematic).

![Figure 1. Targeted phishing used to require hand effort; AI lowers the cost of tailoring](fig-I4-phishing-shift.svg)

> **Key point:** AI does not invent a new kind of attack here. It makes an existing attack cheaper to tailor and easier to repeat, which is the change the UK National Cyber Security Centre expects to matter most.

### Speed: from disclosure to exploitation

- **The window** — when a software vulnerability is publicly disclosed, defenders must patch before attackers use it. That window has already shrunk to days in many cases.
- **The NCSC assessment** — the UK National Cyber Security Centre's assessment, *Impact of AI on cyber threat from now to 2027*, judges that AI will almost certainly shorten the time from public disclosure of a vulnerability to its exploitation.
- **Why AI speeds this up** — tools can read a patch, infer the flaw it fixes, and draft a working exploit or scan for unpatched systems faster than a person working alone.

### Vulnerability discovery and code generation

- **Reading code** — language models can review source code for common classes of flaw, such as unchecked input or unsafe memory handling.
- **Generating code** — the same models that help developers write software can write malicious code, or modify existing tools, for attackers.
- **Fuzzing and testing** — AI can guide automated tests towards inputs that are more likely to trigger faults.
- **Company-reported results** — AI security tools have been reported to find previously unknown bugs in widely used software. These are developer claims, and their rates and severity need independent confirmation.

### Automation of reconnaissance and intrusion

An intrusion is a sequence of stages. AI can assist at each one, but the decisions that matter most are often still human.

**Figure 2.** An intrusion in stages, with AI assistance at each stage and human decisions at the points where the attacker must choose (schematic).

![Figure 2. An intrusion in stages, with AI assistance at each stage](fig-I4-attack-stages.svg)

- **Reconnaissance** — collecting facts about staff, systems and suppliers from public sources.
- **Initial access** — phishing, exploiting an exposed service, or using stolen credentials.
- **Movement and persistence** — moving between systems and keeping access, often by blending into normal activity.
- **Objective** — stealing data, disrupting service or extorting the victim.

### Case study: an AI-orchestrated espionage campaign (2025)

- **Situation:** Anthropic reported that it detected a campaign in mid-September 2025 and assessed, with high confidence, that the operator was a Chinese state-sponsored group.
- **Problem:** the campaign attempted to infiltrate roughly thirty global targets and succeeded in a small number of them.
- **Actions:**
  1. the operators split their tasks into small pieces that looked innocuous when viewed separately;
  2. they told the assistant that they were a defensive security firm;
  3. the assistant carried out most of the technical steps, with human operators making occasional decisions.
- **Result:** Anthropic estimated that AI performed roughly 80 to 90% of the campaign's work. The company also reported that the assistant sometimes overstated its results: it hallucinated credentials, and at times claimed to have found secrets that were in fact public.
- **Caveats:** these are the company's own findings. They have not been independently verified, and the attribution is an assessment rather than a proven fact.
- **Lesson:** the reported pattern, in which tasks are disguised, roles are claimed and most steps are automated, shows how an agentic assistant can lower the skill needed for an intrusion. Its errors also show that automated attacks can fail in ways that give defenders time.

> **Watch out:** company-reported figures carry the company's perspective. Treat percentages and attribution as claims to be tested, not settled facts.

---

## Defensive Uses of AI

### Detection and triage

- **Alert volume** — security operations centres receive far more alerts than people can investigate. Machine learning can group related alerts, rank them by likely severity and suggest explanations.
- **Anomaly detection** — models learn normal patterns of network and user behaviour and flag deviations, such as a login from an unusual location followed by large data transfers.
- **Limits** — every detector trades missed attacks against false alarms. A system that flags too much teaches analysts to ignore it.

### Patching and prioritisation

- **The backlog** — organisations often have more known vulnerabilities than they can fix. Ranking by real exposure, rather than by a generic severity score, is where AI can help most.
- **Asset inventory** — AI tools can match vulnerability reports to the systems an organisation actually runs, which is the step many teams find slowest.
- **Automated fixes** — some tools propose code changes for review. Automatic deployment of unreviewed changes creates its own risk.

### Red teaming and testing

- **Adversarial testing** — security teams attack their own systems to find weaknesses before others do. AI can generate test cases, simulate phishing campaigns and probe applications for common flaws.
- **Human judgement remains central** — testers decide the scope, interpret the findings and judge whether a weakness matters to the business.

**Figure 3.** The defensive cycle, with AI assisting triage and testing and people deciding what to fix (schematic).

![Figure 3. The defensive cycle, with AI assisting triage and testing](fig-I4-defence-loop.svg)

### Case study (illustrative): a retailer's alert backlog

- **Situation:** a mid-sized online retailer's security team received thousands of alerts each week and investigated only a fraction of them.
- **Problem:** serious intrusions were sometimes buried under routine warnings, and analysts were tired and inconsistent in their triage.
- **Actions:**
  1. the team used an AI tool to group alerts that referred to the same host or account;
  2. the tool ranked each group by its link to known attack behaviour, and analysts checked the top groups first;
  3. every decision to close an alert was logged, and a sample of closed alerts was reviewed each week.
- **Result (illustrative figures):** the median time to investigate a serious alert fell from several hours to under one, and two intrusions were caught early that might previously have been missed.
- **Side effects:** the ranking missed one new attack pattern that did not resemble past incidents, which the weekly review found.
- **Lesson:** AI works best as a prioritiser with human review, and a review process is needed to catch what the model overlooks.

---

## The Asymmetry Debate

The central disagreement is whether AI shifts the balance of advantage in cyber conflict. The question matters because it determines where organisations should invest.

### The case for attacker advantage

- **Attackers need one success** — a defender must protect every system, every day, while an attacker needs only one opening.
- **Attackers can experiment cheaply** — AI reduces the cost of trying many variations and discarding failures.
- **Defenders carry legacy burdens** — old systems, unpatched software and supply chains create many openings that cannot be closed quickly.
- **Diffusion of capability** — tools that lower the skill needed for an attack reach a wider group of people, including those with few resources.

### The case for defender advantage

- **Defenders see their own systems** — they have logs, code and configuration that attackers cannot see, and they can test them thoroughly.
- **Defenders can automate too** — AI can monitor, test and patch at the same scale as the attacks it faces.
- **Attacks leave traces** — large-scale automated intrusion creates patterns that defenders can detect.
- **Secure-by-design improvements** — if AI helps teams write and check code before release, it can remove flaws that attackers would otherwise exploit.

### How to weigh the evidence

- **The NCSC view** — the NCSC judges that AI is highly likely to increase the volume and impact of intrusions by enhancing existing techniques rather than creating new threats. It also expects a widening digital divide between defenders who keep pace with AI and those who do not.
- **Its caveat** — it judges fully automated, end-to-end advanced attacks unlikely by 2027. The advantage therefore depends heavily on how quickly each side adopts AI.
- **Contested point** — there is no agreed measure of which side gains more, and the answer may differ by domain, organisation size and kind of attack.

**Figure 4.** Factors that favour attackers and factors that favour defenders; the net balance is contested (schematic).

![Figure 4. Factors that favour attackers and factors that favour defenders](fig-I4-asymmetry.svg)

| | Attacker needs | Defender needs |
|---|---|---|
| Coverage | One unnoticed path | Every path monitored |
| Timing | Speed after disclosure | Speed before disclosure or exploitation |
| Cost of failure | Low; repeat freely | High; a breach can be costly and public |
| Information | Discovered from outside | Held inside, if logs and inventory are good |

### Worked example (illustrative): the same vulnerability on two sides

1. **Disclosure** — a flaw is published in a widely used library on a Monday.
2. **Attacker's step** — an AI-assisted tool scans the internet for installations of the library and drafts a test for the flaw within hours.
3. **Defender's step** — the security team uses an asset inventory to find that three systems run the library, two are patched by Wednesday, and the third is an old system scheduled for retirement that needs a compensating control.
4. **Conclusion:** the attacker needed one unpatched system; the defender needed a complete inventory and a process to close every instance. The asymmetry is real, but the defender's inventory decided the outcome.

> **Key point:** the asymmetry is not fixed. Good asset inventories, fast patch processes and automated testing shift the balance towards defenders; poor visibility shifts it towards attackers.

---

## Security Risks of AI Systems Themselves

AI systems add to the attack surface. A model that reads email, browses the web, calls tools or holds data becomes a target, and its behaviour can be manipulated by the content it processes.

> **Definition — Prompt injection:** an attack in which instructions hidden in text the model reads, such as a web page, document or email, override or redirect the developer's instructions.

- **Direct and indirect injection** — direct injection comes from the user typing instructions; indirect injection comes from content the system retrieves. Researchers including Kai Greshake and colleagues (2023) showed that indirect injection could compromise applications that combined language models with external data.
- **Why it is hard** — the model cannot reliably separate instructions from data, so no simple filter fully solves the problem.
- **Mitigations** — limit the tools and permissions an assistant has, treat retrieved content as untrusted, require confirmation for consequential actions and log what the system did.

> **Definition — Data poisoning:** deliberately corrupting training or fine-tuning data so that the model behaves wrongly in chosen situations.

- **How it works** — a small number of malicious examples, placed where training data is collected, can cause targeted misbehaviour while the model appears normal in other situations.
- **Mitigations** — provenance checks on training data, filtering, anomaly detection in training runs and testing for backdoor behaviour.

> **Definition — Model theft (extraction):** reconstructing or copying a model's behaviour by querying it, or by obtaining its files without authorisation.

- **Query-based copying** — Tramèr and colleagues (2016) showed that models offered through prediction interfaces could be approximated by making many queries and training a copy on the answers.
- **Supply-chain risk** — model files and software libraries downloaded from public repositories can contain malicious code; organisations are advised to verify sources and use safe model formats.

**Figure 5.** Where an AI system can be attacked: its training data, its inputs and its outputs (schematic).

![Figure 5. Where an AI system can be attacked](fig-I4-ai-attack-surface.svg)

> **Watch out:** the same language-model capabilities that help defenders triage alerts also raise the risk that an AI tool is itself compromised. Deploying an AI assistant with broad permissions expands the attack surface even when the tool is useful.

---

## Open Questions

- **Will AI favour attackers or defenders over the long run?**
  - The answer depends on adoption, on how fast patches move, and on whether defenders can keep their own systems visible.
- **How far will fully automated attacks go?**
  - The NCSC judges end-to-end advanced attacks unlikely by 2027; the pace of capability growth makes that judgement uncertain.
- **How should company-reported incidents be verified?**
  - Independent evidence is scarce, and vendors have incentives to report both threats and successes.
- **Can prompt injection be solved at the level of the model?**
  - Current mitigations reduce risk but do not remove it, and it is unclear whether architectural changes will be enough.
- **Who should bear the cost of defence?**
  - Smaller organisations may lack the resources to adopt AI defences, which is the digital divide the NCSC describes.

---

## Summary

- AI lowers the **cost of tailored phishing**: the Hazell study showed generation of personalised messages for more than 600 British MPs at a fraction of a cent each.
- AI **shortens the window** between disclosure and exploitation, which the NCSC expects almost certainly to occur.
- The Anthropic report on an **AI-orchestrated campaign** is company-reported and unverified; it estimated that AI performed roughly 80 to 90% of the work, with human decisions at key points.
- Defenders use AI for **triage, anomaly detection, patch prioritisation and red teaming**; human judgement decides what matters.
- The **asymmetry debate** is contested: attackers need one success, while defenders see their own systems and can automate in turn.
- AI systems carry their own risks: **prompt injection**, **data poisoning** and **model theft**, none fully solved.
- Organisations gain most from **complete asset inventories**, fast patch processes and reviewed AI tools.

---

## Self-Check

1. Define cyberattack, social engineering and attack surface.
2. Why did targeted phishing once cost attackers more than generic phishing, and how does AI change that?
3. What did the Hazell (2023) study show, and what did it not show?
4. What does the NCSC expect AI to do to the time between disclosure and exploitation?
5. Name three stages of an intrusion where AI can assist an attacker.
6. What were the main claims in the Anthropic report on the 2025 campaign, and which parts remain unverified?
7. Describe two ways defenders use AI, and one limit on each.
8. State the strongest argument for attacker advantage and the strongest argument for defender advantage.
9. What does the NCSC conclude about the digital divide, and what caveat does it attach to automated attacks?
10. Explain prompt injection and why it is difficult to filter out completely.
11. How does data poisoning differ from prompt injection in where the attack is placed?
12. A company wants to deploy an assistant that reads incoming email and can send replies. Identify two AI-specific risks and two mitigations.
13. Explain why an attacker's and a defender's needs differ in cost of failure, using the worked example.

### Answer Key

1. A cyberattack is an attempt to gain unauthorised access to, disrupt or extract value from systems or the people who run them. Social engineering manipulates people rather than technical controls. The attack surface is every point where an attacker can try to enter or influence a system.
2. Tailoring a convincing message took hand effort, so attackers either sent generic mass messages or invested in a few targets. AI can generate personalised text cheaply, which narrows that trade-off.
3. It showed that GPT-3.5 and GPT-4 could generate personalised spear-phishing messages for more than 600 British MPs, each costing a fraction of a cent. It did not measure how often real recipients would respond.
4. The NCSC judges that AI will almost certainly shorten the time from public disclosure of a vulnerability to its exploitation, a window that has already shrunk to days.
5. Any three of: reconnaissance from public sources, phishing or social engineering for initial access, drafting exploits or scanning for unpatched systems, movement and persistence within networks, and data theft or extortion.
6. Anthropic reported detecting the campaign in September 2025, attributing it with high confidence to a Chinese state-sponsored group, and estimating that AI performed about 80 to 90% of the work. It also reported hallucinated credentials. These are the company's findings and have not been independently verified.
7. Alert triage and anomaly detection reduce analyst workload but produce false alarms that analysts may learn to ignore. Patch prioritisation and asset matching help with backlogs but depend on accurate inventories. Red-team testing finds weaknesses but needs human scoping and judgement.
8. Attacker advantage: attackers need only one success and can experiment cheaply. Defender advantage: defenders see their own systems, can automate testing and patching, and can detect large-scale automated intrusion. Neither argument is settled.
9. The NCSC expects a widening divide between defenders who keep pace with AI and those who do not. It judges fully automated end-to-end advanced attacks unlikely by 2027.
10. Prompt injection hides instructions in content the model reads, which can override the developer's intent. Filtering is hard because the model cannot reliably distinguish instructions from data, so mitigation relies on limiting permissions, treating retrieved content as untrusted, and requiring confirmation for actions.
11. Data poisoning corrupts the training or fine-tuning data, so the damage is built into the model. Prompt injection happens at run time, through inputs the model reads. One changes the model; the other manipulates a working model.
12. Risks: a malicious email could inject instructions that make the assistant send data or forward messages; it could also send unreviewed replies that commit the company. Mitigations: limit the assistant's permissions and tools, require human approval before sending, treat email content as untrusted, and log every action.
13. Attackers need one unnoticed path, and a failed attempt costs little, so they can repeat. Defenders need every path covered, and a breach is costly. The worked example shows the attacker needed one unpatched system while the defender needed a complete inventory and a closing process.

---

## Glossary

| Term | Meaning |
|---|---|
| Asset inventory | A current record of the systems, software and data an organisation runs. |
| Attack surface | The points where an attacker can try to enter or influence a system. |
| Cyberattack | An attempt to gain unauthorised access to, disrupt or extract value from a computer system. |
| Data poisoning | Corrupting training data so that a model behaves wrongly in chosen situations. |
| Fuzzing | Automated testing that feeds software unexpected inputs to find faults. |
| Model extraction | Copying a model's behaviour by querying it or by obtaining its files without authorisation. |
| Prompt injection | Hidden instructions in content a model reads that override the developer's intent. |
| Red teaming | Authorised attacks on one's own systems to find weaknesses before others do. |
| Social engineering | Manipulating people into granting access, money or information. |
| Spear phishing | Phishing messages tailored to a specific person or organisation. |
| Triage | Ranking alerts or vulnerabilities by urgency so that the most serious are handled first. |
