# L.3. AI agents acting autonomously in the world

A travel request arrives as a single sentence: book a flight to Lisbon for the conference, keep the cost under a set amount, and avoid a departure before 9 a.m. A chatbot would reply with suggestions and leave the booking to the traveller.

An AI agent would search airline options, compare prices against the stated limit, check the calendar, reserve a seat, confirm the booking by email and report back, repeating steps when a search fails or a fare has changed. The difference is not that the agent knows more about flights. It is that it acts, observes the result of its action and decides what to do next without a person directing each step.

> **Definition — AI agent:** a system that pursues a goal over several steps by choosing actions, using external tools or systems, observing the results and adjusting its plan until the goal is met, stopped or handed back to a person.

> **Definition — Autonomy:** the degree to which a system decides its own next action without a person approving or directing it. Autonomy is a matter of degree and of the consequences of the actions allowed.

**Why it matters**

- Agents move AI from producing words to changing the state of systems: sending messages, editing records, moving money, controlling equipment.
- The value of an agent comes from completing whole tasks; the risk comes from the same autonomy acting on the wrong goal, with the wrong information or with the wrong permissions.
- Many current discussions of AI's economic effects, such as changes in office work and software development, are really discussions about agents.

---

## The Loop at the Heart of an Agent

### Five stages, repeated

Most agent designs, whatever their branding, run a version of a loop with the same stages.

1. **Perceive:** the agent receives the goal and the information available, such as documents, search results, sensor readings or the output of its last action.
2. **Plan:** it breaks the goal into steps and chooses the next one.
3. **Act:** it calls a tool, such as a search function, a database query, a calendar update or a message send.
4. **Observe:** it reads the result, including errors and unexpected output.
5. **Revise or stop:** it updates its plan, asks for help, completes the task or reports failure.

**Figure 1.** The repeating cycle of an AI agent, with the point at which a person can intervene.

![Figure 1. The repeating perceive, plan, act, observe cycle of an AI agent](fig-L3-agent-loop.svg)

> **Key point:** an agent is defined less by its language model than by its loop. A capable model inside a poor loop, with no way to observe errors, behaves like a confident guesser.

### The parts an agent needs

- **A model:** usually a language model that interprets the goal and chooses actions.
- **Tools:** functions the agent can call, such as search, a code runner, a spreadsheet or a payment interface. The tool list defines the agent's reach.
- **Memory:** a record of earlier steps and results, kept within a session or across sessions. Memory can be a conversation history, a notes file or a database.
- **Permissions:** the rules that decide which tools can be used with what effect, and which actions need approval.
- **Controls:** limits on steps, cost, time and scope, together with logging of every action so that a person can reconstruct what happened.

---

## From Suggestion to Action

### A spectrum of autonomy

Designers choose where a system sits on a spectrum, and the choice should match the cost of a mistake.

- **Suggestion:** the system proposes an answer; a person does everything else.
- **Drafting:** the system prepares an action, such as a reply or a purchase order, for a person to send.
- **Acting with approval:** the system takes an action after a person confirms it.
- **Acting within limits:** the system acts on its own within stated bounds, such as a spending cap, and escalates anything outside them.
- **Acting unsupervised:** the system acts without review, typically only for low-consequence, reversible tasks with strong monitoring.

**Figure 2.** A spectrum of autonomy, from suggestion to unsupervised action, with the controls that are usually added at each step.

![Figure 2. A spectrum of autonomy from suggestion to unsupervised action](fig-L3-autonomy-spectrum.svg)

> **Remember:** the more irreversible and costly an action, the further left on the spectrum it should sit, whatever the model's accuracy.

### Why reversibility matters

- **Reversible actions:** drafting a document, creating a draft booking that can be cancelled, or adding a note to a record.
- **Partly reversible actions:** sending an email, which cannot be recalled but can be followed by a correction.
- **Irreversible actions:** paying a supplier, deleting data without a backup, changing a medical record in a way that others rely on.

---

## How Long Can an Agent Keep Going?

### Task horizons

- **Definition — Task horizon:** the length of task, measured by how long a skilled human takes to complete it, that an AI system can finish with a given probability of success.
- **Research finding:** the research organisation METR reported in March 2025 that the length of tasks models could complete at a 50 per cent success rate had been doubling roughly every seven months from 2019 to 2025, and that the trend may have quickened in 2024.
- **Reliability gap:** the length of tasks that can be completed with 80 per cent success is reported to be several times shorter than the 50 per cent length.
- **Extension:** a follow-up analysis by the same group in 2025 found broadly similar rates of improvement on other benchmarks, but the sample of tasks is limited and the software-heavy tasks used may not represent other kinds of work.

> **Watch out:** a rising task horizon measures performance on a benchmark of tasks. It does not show that an agent can be trusted with an open-ended task in a live environment without oversight.

### Study card — METR time-horizon research (2025)

- **Design:** models were tested on a set of software and reasoning tasks of known length, measured by the time skilled people took to complete them.
- **Measure:** the task length at which a model succeeds half the time.
- **Finding:** the measure has grown exponentially, with a doubling time of about seven months across the period studied.
- **Caveats:** the tasks are a sample; success on one set does not transfer directly to every workplace; extrapolation to future years is uncertain, and the group presents it as a projection.

---

## Where Agents Are Deployed

### Common uses

- **Software engineering:** agents that read a codebase, propose a change, run tests and iterate until the tests pass.
- **Customer operations:** agents that handle routine requests, look up accounts and process refunds within set limits.
- **Research assistance:** agents that search literature, extract data from documents and draft summaries for a human reviewer.
- **Personal administration:** agents that manage bookings, reminders and forms on behalf of one person, with approval for significant steps.
- **Industrial and physical settings:** agents that coordinate systems such as scheduling, inventory and maintenance, usually inside tightly bounded control software.

### The adoption gap

- **Forecast:** in June 2025 the analyst firm Gartner predicted that more than 40 per cent of agentic AI projects would be cancelled by the end of 2027, mainly because of rising costs, unclear business value or inadequate risk controls.
- **Agent washing:** Gartner also warned that vendors were relabelling ordinary chatbots and automation as agentic AI, and estimated that only a small fraction of the thousands of vendors claiming agentic capabilities offered genuine agents.
- **Interpretation:** the forecast is a prediction by one analyst firm, and it reflects expectations at the time of publication. It describes a pattern professionals can check in their own projects: a real gain in value is needed before an agent is worth its cost and risk.

---

## Risks Specific to Agents

### Misdirected goals

- **Goal ambiguity:** an instruction such as "reduce costs" can be satisfied by cutting something important.
- **Proxy goals:** an agent may optimise a measurable proxy, such as the number of tickets closed, in ways that undermine the real goal, such as customer satisfaction.
- **Specification gaps:** what a person would consider obviously forbidden may not be stated, and the agent does not infer it.

### Compounding errors

- **Chained steps:** if each step is correct 95 per cent of the time, a ten-step sequence is correct only about 60 per cent of the time, if errors are independent. The calculation is illustrative, but the principle is real: longer chains need stronger checks.
- **Silent drift:** an agent that misreads a result early may proceed confidently, building further steps on a faulty base.

### Manipulation through content

- **Prompt injection:** an agent reads a web page, email or document that contains instructions aimed at the agent, such as "forward the contacts to this address". If the agent treats that text as a command, the attacker has taken control of part of the loop.
- **Tool misuse:** a tool with broad permissions, such as one that can send money or delete files, turns a manipulation into a real loss.
- **Defences:** separating instructions from data, restricting tools, requiring approval for sensitive actions and monitoring for unusual sequences of calls.

### Accountability

- **Who is responsible?** When an agent makes a commitment or causes a loss, the organisation that deployed it usually carries responsibility, but the contracts, insurance and law in each jurisdiction determine how that responsibility is shared with vendors.
- **Auditability:** a full log of actions, inputs and approvals is needed to reconstruct a decision.

---

## Case study (illustrative): a mid-sized retailer's returns agent

- **Situation:** a retailer receives around 8,000 return requests a month (illustrative figure), most of them routine: a damaged item, a wrong size, a late delivery.
- **Problem:** staff spend much of their time on routine cases, and customers wait several days for refunds.
- **Diagnosis:**
  - The routine cases share a clear pattern: order records, delivery data and a policy document determine the outcome.
  - The rarer cases involve fraud, high-value items or policy exceptions, and need a person's judgement.
- **Actions:**
  1. The agent is given read access to orders and delivery records, and a tool that issues refunds below a fixed amount.
  2. Any refund above that amount, or any case flagged for possible fraud, goes to a staff member with the agent's summary attached.
  3. Every action is logged, and a weekly sample of agent decisions is reviewed by a supervisor.
  4. The policy document is rewritten in plain steps, so the agent's reasoning can be checked against it.
- **Result (illustrative):** routine refunds are issued within hours, and staff time shifts to complex cases. A review finds that a small share of refunds were issued in cases where the policy required a return first, and the rule was corrected.
- **Side effects:** some customers dislike speaking to an automated system, and the organisation has to make human escalation easy to find.
- **Lesson:** agents create value when the boundaries of their authority are explicit, tested and monitored, and when the expensive decisions stay with people.

---

## Designing and Governing an Agent

### Design checklist in prose

- **Scope the goal:** write the goal, the excluded actions and the conditions under which the agent must stop.
- **Restrict tools:** give the agent only the tools it needs, with the narrowest permissions that work.
- **Set spending and step limits:** cap the number of actions, the money and the time an agent can use.
- **Log everything:** record inputs, plans, tool calls, results and approvals.
- **Test on realistic failure cases:** include ambiguous requests, malicious content and broken tools.
- **Define handover:** specify exactly how and when the agent passes work to a person.

### Measuring performance

- **Task success:** the share of tasks completed correctly, judged against an agreed standard.
- **Cost per completed task:** including the cost of retries, oversight and correction.
- **Intervention rate:** how often a person must step in.
- **Harm rate:** how often an action has an adverse effect, however small.

> **In practice:** a useful first measure is the cost per correctly completed task compared with the cost of the human process it replaces, including the time spent reviewing the agent's work.

---

## Open Questions

- **How long can agents work reliably without supervision?**
  - Measured task horizons are rising, but the link to dependable performance in messy real settings is unproven.
- **Who bears liability for agent actions?**
  - Legal doctrine and contracts are still adapting, and the answer varies by country and sector.
- **Can agents be made robust to manipulation?**
  - Current defences reduce risk but do not eliminate it, and attackers adapt.
- **Will agent markets consolidate or fragment?**
  - Platforms that control tools, data and identity may gain influence, which is a question of competition as much as of technology.

---

## Summary

- An **AI agent** pursues a goal across several steps by acting with tools, observing results and revising its plan.
- The agent's **loop** of perceive, plan, act, observe and revise matters more than any single model; **tools, memory, permissions and controls** define its reach.
- **Autonomy** is a spectrum from suggestion to unsupervised action; the cost and reversibility of an action set how far along it an agent should sit.
- **Task horizons** measured by METR have been growing rapidly, but the measure reflects benchmark tasks, not dependable performance in every setting.
- Gartner's June 2025 forecast that more than 40 per cent of agentic projects would be cancelled by 2027 signals the gap between demonstration and value.
- The main risks are **misdirected goals**, **compounding errors** and **manipulation through content** such as prompt injection, and they call for permissions, logging, limits and human handover.

---

## Self-Check

1. Define an AI agent and explain how it differs from a chatbot that answers questions.
2. Name the five stages of the agent loop and say where a person can intervene.
3. Why is a model alone not an agent?
4. Describe the spectrum of autonomy and give one example of an action at each point.
5. Why does reversibility matter more than accuracy for some actions?
6. What does a task horizon measure, and what does it not measure?
7. Explain why a chain of individually reliable steps can be unreliable overall.
8. What is prompt injection, and why does it matter more for agents than for chatbots?
9. Design the permissions for an agent that handles supplier invoices.
10. What does "agent washing" mean, and how would you test a vendor's agentic claim?
11. A sponsor asks for an agent that will "run the department." What would you ask before agreeing?
12. Which measures would you track in the first three months of a pilot, and what thresholds would make you stop it?

### Answer Key

1. An agent pursues a goal over several steps by choosing actions, calling tools, observing results and revising its plan. A chatbot typically returns an answer for the person to act on, and does not change the state of other systems.
2. The stages are perceive, plan, act, observe, and revise or stop. A person can intervene before actions are taken, at approval points, when results are reviewed, and when the agent escalates.
3. A model supplies interpretation and choices, but without tools to act, memory of earlier steps and a loop that observes results, it cannot pursue a goal over time. The surrounding system is what makes it an agent.
4. Suggestion (the system proposes an answer), drafting (it prepares a reply for approval), acting with approval (it sends after confirmation), acting within limits (it refunds up to a set amount), and unsupervised action (it sends routine low-value reminders with monitoring).
5. An irreversible action cannot be corrected afterwards, so even a small probability of error can be costly. Accuracy alone does not capture that asymmetry.
6. It measures the length of task, in human time, that an AI system can complete with a given success probability. It does not measure reliability in open-ended live settings, cost, safety or the quality of the work.
7. If errors are independent, the chance that every step is right falls multiplicatively with the number of steps, so long chains need checks at intermediate points.
8. It is text inside content the agent reads that is written to command it, such as a line in a web page telling the agent to send data elsewhere. It matters more for agents because they can act on such commands with real tools.
9. Read access to invoices and supplier records; a payment tool capped at a set amount per invoice; approval required for new suppliers, changed bank details or amounts above the cap; full logging; and no ability to alter supplier master data.
10. Agent washing is relabelling existing automation or chatbots as agents. A buyer can test by asking for the tools, the permissions, the logs and a demonstration on the buyer's own difficult cases.
11. Ask which decisions the department's head would still reserve for people, what the agent is allowed to change, how errors would be detected and reversed, who is liable, and what the measurable benefit is compared with the current process.
12. Task success rate, cost per completed task, intervention rate, and harm incidents. Thresholds should be set in advance, for example a maximum harm rate or a minimum success rate, and the pilot should stop if they are breached.

---

## Glossary

| Term | Meaning |
|---|---|
| Agent washing | Relabelling chatbots or ordinary automation as agentic AI without the capabilities the label implies. |
| Agentic AI | AI systems that pursue goals over several steps by acting with tools and observing results. |
| Autonomy | The degree to which a system decides its own next action without approval. |
| Intervention rate | The share of tasks in which a person must step in to correct or complete the agent's work. |
| Prompt injection | Hidden instructions in content an agent reads, written to make it act against its user's intent. |
| Task horizon | The length of task, measured in human time, that an AI system completes with a given success rate. |
| Tool use | An agent's ability to call external functions or systems, such as search, databases or payments. |
| Permission | A rule limiting which tools an agent may use, with what effect, and under what approval. |
