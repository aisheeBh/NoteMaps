# I.7. Concentration of AI power: big-tech risks

A small business builds its customer service on one provider's language model, which runs on one company's cloud platform, which in turn depends on chips designed by a single firm. When the provider raises its prices or changes its terms, the business has few practical alternatives. Nothing in the software has failed. The risk lies in how few organisations control the parts the whole system depends on.

Advanced AI is being built by a small group of firms with very large resources, and that concentration shapes who can use the technology, on what terms, and whose values are built into it. The question is not only what AI can do, but who controls it.

> **Definition — Concentration of AI power:** the degree to which the capabilities needed to build, train, host and distribute advanced AI systems are controlled by a small number of firms or states, so that a few actors set the terms on which everyone else uses the technology.

**Why it matters**

- **Terms are set by few.** Prices, access rules, usage limits and data policies for widely used AI are largely decided by the firms that supply them.
- **Dependence becomes lock-in.** A business or public body that builds on one provider's models, data formats and cloud services can find switching expensive and slow.
- **Decisions about safety and values are centralised.** The defaults that govern what a system will refuse, how it weighs competing interests and what it reports about itself are chosen by a small number of teams.
- **Failure spreads.** When many services rely on the same infrastructure, one fault or one policy change can reach many users at once.
- **Public accountability is harder.** A handful of firms can have more resources than many regulators, which affects how rules are written, enforced and tested.

---

## The Stack That Can Be Concentrated

### Layers of control

Advanced AI is not one product. It is a stack of layers, and control at any layer can give leverage over the others.

- **Chips (accelerators).** Specialised processors that perform the large volumes of arithmetic needed to train and run models. Design is concentrated in a few firms, and manufacturing depends on a small number of specialist fabricators.
- **Compute capacity.** Data centres and cloud platforms that rent processing power to developers and customers. A few large cloud providers account for much of this capacity.
- **Data.** Large collections of text, images, code and interaction records. Firms with large user bases and platforms have access to data that others cannot easily obtain.
- **Models.** The trained systems themselves. Only a limited number of organisations can afford to train the largest models.
- **Distribution.** Phones, operating systems, productivity software, search engines and app stores through which AI reaches people.
- **Talent.** People able to design and train frontier systems, who cluster in a few firms and places.

> **Definition — Compute:** the processing power used to train and run AI models, usually measured in chip-hours or in floating-point operations. Compute is the most physical of the layers and the easiest to count.

> **Key point:** control of one layer is not the same as control of the whole stack. A firm that owns the chips may not own the models, and a firm that owns the models may depend on a rival's cloud. The risk comes from the combinations.

**Figure 1.** The layers of AI production, with the layers where a few suppliers are reported.

![Figure 1. The layers of AI production, with the layers where a few suppliers are reported](fig-I7-stack.svg)

### Why the stack tends to concentrate

- **Capital intensity.** Training the largest models and building the data centres to run them require sums that only a small number of organisations can raise or fund from their own revenue.
- **Scale economies.** Each additional user or customer lowers the average cost of running a service, so larger providers can offer lower prices and win more users.
- **Specialised supply.** When a few designers and fabricators make the most advanced chips, a new entrant cannot easily buy its way into the same supply.
- **Data advantages.** A firm with a very large user base can observe usage and collect feedback that a newcomer cannot match quickly.
- **Network effects.** Tools that are integrated into widely used platforms gain users because others already use them.
- **Vertical integration.** A firm that controls chips, cloud and models can offer bundled services that smaller rivals find hard to match on price or convenience.

> **Watch out:** these forces explain why concentration is likely, not that it is inevitable or permanent. Many AI capabilities have become cheaper and more widely available over time, and new entrants and open-weight models have narrowed some gaps. Whether the top of the market remains concentrated is an open question.

---

## Measuring Concentration

### What the numbers show

Measuring concentration in AI is harder than measuring it in a conventional market, because the layers differ in what they count. Three measures illustrate the point.

- **Notable models.** The 2025 Stanford AI Index reported that industry produced nearly 90 per cent of notable AI models in 2024, up from about 60 per cent in 2023. Academic institutions still lead on many highly cited research papers, so the shift is about who builds the largest systems rather than all research.
- **Accelerator chips.** Estimates of Nvidia's share of AI accelerator supply differ widely. Epoch AI, which measures shipped computing capacity in equivalent units of one widely used chip, estimated that Nvidia held about 68 per cent of tracked AI chip supply in the fourth quarter of 2025, with Google about 19 per cent. Its figures exclude some designers, so each tracked share is slightly overstated. Other methods, such as analyst estimates of units or revenue, give different shares, and their methods are often not fully disclosed.
- **Cloud services.** The OECD's 2025 work on competition in AI infrastructure describes cloud services as highly concentrated, with few providers at each level of the supply chain.

> **Watch out:** the figures measure different things, over different scopes and periods. A share of units, a share of computing capacity, a share of revenue and a share of wafers produced can all tell different stories. Compare methods before comparing numbers.

### Comparing measures

| Measure | Typical source | What it counts | Caveat |
|---|---|---|---|
| Share of notable models | Stanford AI Index | Models judged notable by the index authors | Reflects counting rules; says little about market share |
| Share of accelerator supply | Epoch AI tracking | Equivalent capacity shipped by tracked designers | Excludes some designers, so shares are overstated |
| Share of accelerator market | Investment and analyst estimates | Units, revenue or wafers, by varying methods | Methods rarely disclosed in full |
| Share of cloud services | Competition reviews | Revenue or capacity of major providers | Market definitions differ between reviews |

**Figure 2.** Epoch AI's estimates of two designers' shares of tracked AI chip supply in the fourth quarter of 2025.

![Figure 2. Estimates of one firm's share of AI chip supply, by method. The bars differ because the methods differ](fig-I7-share-estimates.svg)

---

## Partnerships and the Problem of Influence Without Ownership

### Why partnerships matter

Large firms do not always need to buy AI developers to shape them. Equity stakes, long-term cloud contracts, revenue-sharing and priority access to compute can create dependence without a formal merger.

- **Equity and revenue rights.** A cloud partner may hold a stake in an AI developer and share in its revenues, which gives it an interest in how the developer's products are sold and hosted.
- **Compute commitments.** A developer that depends on one provider for capacity may find that its roadmap, costs and timing are influenced by that provider.
- **Acqui-hires.** A large firm may hire a startup's leadership and key staff, and license its technology, without acquiring the company. The OECD notes that such arrangements, together with strategic partnerships, can fall below the thresholds that trigger merger review.

**Figure 3.** A dependence loop: cloud capacity, investment and revenue reinforce one another over time.

![Figure 3. A dependence loop: cloud capacity, investment and revenue reinforce one another over time](fig-I7-feedback-loop.svg)

### Study card: the FTC staff report on AI partnerships (2025)

- **Design:** a study by the staff of the US Federal Trade Commission, using orders issued under its powers to study industries (Section 6(b) of the FTC Act) in January 2024. It examined three partnerships: Microsoft with OpenAI, and Amazon and Google each with Anthropic.
- **Findings:** the partnerships gave the cloud partners significant equity and, in some cases, revenue-sharing rights. The report discussed how such arrangements could create lock-in, deprive start-ups of key inputs such as compute and sensitive information, and weaken fair competition.
- **Dissent:** the Commission voted to allow publication, but two commissioners dissented from Section 5, which contains the staff's speculation about possible implications of the partnerships. They argued that the analysis was hedged and narrow, and that it was not well suited to predicting where the industry is heading.
- **Conclusion:** the staff judged the partnerships to raise competition concerns that warranted watching. The conclusions are the views of a regulator's staff, not a court finding.
- **Status:** published in January 2025, near the end of a US administration. Its concerns have been debated since, and the report does not decide whether any partnership broke the law.

---

## How Concentration Becomes Power

### Five channels of influence

- **Price and terms.** A dominant provider can raise prices, restrict usage or change contract terms, knowing that customers have few alternatives.
- **Lock-in.** Integration with proprietary tools, data formats and workflows makes switching costly. The more a business builds around one system, the harder it is to leave.
- **Access gatekeeping.** A firm that controls cloud capacity, chips or a major distribution platform can decide which rivals and which customers get access, and on what timetable.
- **Agenda setting.** The firms that build frontier systems decide which capabilities are developed first, which safety defaults are set and which risks are measured.
- **Political influence.** Large firms can fund research, lobbying and public campaigns. Their influence on the rules that govern them is a legitimate concern, although its size is hard to measure.

**Figure 4.** The five channels through which concentrated control reaches the people who depend on it.

![Figure 4. The five channels through which concentrated control reaches the people who depend on it](fig-I7-channels.svg)

> **Definition — Lock-in:** a condition in which a customer's cost of switching to another supplier is high enough that the customer continues with the original supplier even when alternatives are better.

### Single points of failure

- **Shared infrastructure.** When many services use the same models, cloud platforms or chips, an outage, security flaw or policy change can reach many organisations at once.
- **Correlated decisions.** If many organisations rely on the same model, they may make the same errors, and a flaw in that model may appear in many products simultaneously.
- **Reduced diversity.** A market with few providers has fewer independent ways of testing, challenging and correcting the technology.

> **Remember:** concentration matters both for what a dominant firm might do and for what happens when that firm fails.

---

## The Case for Scale and the Limits of the Concern

### What concentration can provide

- **Resources for safety and reliability.** Large developers can fund dedicated safety teams, large evaluations and reliable infrastructure, which smaller organisations may not afford.
- **Lower prices and wider access.** Scale can lower the cost of each unit of AI service, and large providers can serve users in many countries.
- **Coherent standards.** A few large developers can set common practices that others copy, which can speed the spread of good safety measures.

### Why the concern is still serious

- **Scale is not the same as accountability.** A large firm that serves many users can still make decisions that users cannot inspect, challenge or reverse.
- **Benefits can be captured by the provider.** Savings from scale may stay with the provider rather than being passed to customers.
- **Standards can serve the leader.** Common practices set by a dominant firm can entrench its position and make entry harder.

> **Watch out:** the strongest form of the concern, that a few firms will inevitably control AI, is contested. Others argue that the field is young, fast-moving and open to entry, and that open-weight models and competition between frontier developers keep power contestable. The fair position is that the outcome depends on policy and market choices that are not yet settled.

---

## Case Study (illustrative): A Hospital Network and One Provider

- **Situation:** a regional hospital network builds a scheduling and triage assistant on a single provider's AI service, which is hosted on the provider's cloud. The network's clinical teams like the tool and its integration with the electronic record.
- **Problem:** the provider announces a large increase in usage charges and a change to its data-retention terms. The network's contract allows the provider to change terms with thirty days' notice.
- **Diagnosis:** the network discovers that its prompts, workflow rules and staff training are written specifically for the provider's interface. Moving to another service would require rewriting integration code, retraining staff and re-validating the tool for clinical use.
- **Actions:**
  1. The network maps every dependency: model, cloud, data store, and the clinical validation record.
  2. It negotiates a longer notice period and an explicit clause on data deletion.
  3. It builds a thin integration layer, so that the model can be changed without changing clinical workflows.
  4. It tests a second provider on a sample of past cases, with clinicians reviewing differences in the output.
- **Result:** the network keeps its service and gains a credible option to switch. The integration layer adds cost and maintenance work.
- **Side effects and caveats:** the second provider's outputs differ in some cases, and the clinical team must re-validate the tool before any switch. Lower dependence is bought with extra work.
- **Lesson:** dependence on one AI provider is a governance risk as well as a cost. Contracts, architecture and tested alternatives are the means of managing it.

---

## Policy Responses and Their Limits

### Competition law

- **Merger control** asks whether an acquisition would substantially reduce competition. It was designed for ownership changes, so arrangements that stop short of control, such as licences, hiring deals and minority stakes, can escape it unless authorities choose to examine them.
- **Market studies** by competition authorities examine how a market works, without necessarily deciding that any firm has broken the law. Several authorities have studied AI and cloud markets.
- **Conduct rules** for designated platforms, such as the European Union's Digital Markets Act, can restrict self-preferencing and require interoperability. The Commission has opened investigations that cover cloud services.
- **Enforcement** has been limited so far across OECD members, according to the OECD's 2025 review. Investigations are under way, and their outcomes will test how well existing tools fit AI markets.

### Other approaches

- **Interoperability and portability.** Requirements that let customers move data, and that let different systems work together, reduce lock-in.
- **Open models and shared infrastructure.** Publicly funded compute, open-weight models and shared evaluation resources can widen access.
- **Transparency on dependence.** Public reporting on who controls key inputs helps regulators, customers and researchers see where risks sit.
- **Procurement rules.** Public bodies can require exit plans, data portability and multiple suppliers in their contracts.

> **Watch out:** remedies that reduce one form of concentration can create another. A regulator that favours one open model or one public cloud may simply move the dependence to a new point.

---

## Professional Mastery: Managing Dependence in Practice

### Assessing a provider

- **Map the stack.** For each AI service, list the model, the hosting cloud, the chips where relevant, the data stores and the people who can change the configuration.
- **Read the terms.** Look for price-change rights, notice periods, data-retention clauses, rights to use customer data for training, and the process for ending the service.
- **Test portability.** Estimate what it would cost to move. Count the integrations, prompts, evaluations and staff training that would have to be redone.
- **Keep an alternative warm.** Run a small share of workload on a second provider, or keep a tested fallback, so that switching is a known procedure rather than a crisis.
- **Track decisions made by the provider.** Changes to default behaviour, model versions and safety settings can alter results. Record them and check outputs after each change.

**Figure 5.** A review cycle for dependence on a provider, repeated whenever the provider changes its terms, models or settings.

![Figure 5. A review cycle for dependence on a provider, repeated whenever the provider changes its terms, models or settings](fig-I7-exit-steps.svg)

> **In practice:** a common sign of unhealthy dependence is that no one in the organisation can say how long a switch would take. Asking that question once a year is a cheap governance control.

### Worked example (illustrative): an exit estimate

A team estimates the cost of moving a document-review service to another provider.

| Dependency | Items to change | Effort (illustrative) | Risk if neglected |
|---|---|---|---|
| Model interface | API calls and output parsing | Two weeks | Silent format errors |
| Prompts and rules | Prompts tuned to one model's behaviour | Three weeks | Different outputs, unseen by reviewers |
| Evaluation set | Re-run tests on the new model | One week | No evidence the replacement is as good |
| Staff training | Changes to review procedures | Two weeks | Errors missed during transition |

1. Add the effort in each row and compare it with the cost of staying.
2. Identify the rows that carry the greatest risk, usually prompts and evaluation.
3. Decide whether to invest in reducing those dependencies now.
4. Record the estimate and repeat it when the provider changes.

> **Watch out:** estimates made without a test tend to understate the work. The first real switch usually reveals behaviours that no one had documented.

---

## Open Questions

- **Will the frontier remain concentrated?**
  - Scale economies pull towards concentration, while falling costs and open-weight models pull the other way. The balance is not yet clear.
- **Do partnerships that stop short of ownership reduce competition?**
  - The evidence is limited, and two commissioners dissented from the FTC staff report's speculative section.
- **Can existing competition law reach AI markets in time?**
  - Enforcement is slow relative to the pace of product change, and the tools were designed for different markets.
- **Who should decide default safety and values for widely used systems?**
  - Concentration makes these decisions consequential, but there is no agreed process for making them accountable.
- **Would public or shared compute reduce dependence without creating new risks?**
  - The idea is widely discussed, but its costs, governance and effects on innovation are not settled.

---

## Summary

- **Concentration of AI power** means that a few firms or states control the layers needed to build, host and distribute advanced AI, and so set the terms for others.
- The stack has layers (chips, compute, data, models, distribution and talent), and control of one layer can give leverage over the rest.
- Capital intensity, scale economies, specialised supply, data advantages and network effects all push towards concentration, though not inevitably.
- Measures differ. Epoch AI's tracking puts Nvidia at about 68 per cent of tracked accelerator supply in the fourth quarter of 2025, with Google at about 19 per cent; other methods give other shares.
- Partnerships, equity stakes and acqui-hires can create dependence without a merger, as the 2025 FTC staff report examined.
- Concentration works through price and terms, lock-in, access gatekeeping, agenda setting and political influence.
- Single points of failure and correlated errors make concentration a resilience risk as well as a market risk.
- Competition law, interoperability, procurement and open infrastructure are the main responses, and each has limits.
- Professionals reduce dependence by mapping the stack, reading terms, testing portability and keeping tested alternatives.

---

## Self-Check

1. Define concentration of AI power and explain why it concerns more than market share.
2. Name the six layers of the AI stack and say which one is the most physical and easiest to count.
3. Why does control of one layer not guarantee control of the whole stack?
4. List three forces that push AI towards concentration, and explain why concentration is not inevitable.
5. Why do the estimates of Nvidia's share of accelerator supply differ so widely?
6. What is an acqui-hire, and why can it escape merger review?
7. What did the 2025 FTC staff report examine, and why did two commissioners dissent from part of it?
8. Explain lock-in with a workplace example.
9. How can a dominant provider influence safety defaults without any formal rule?
10. Why is a correlated error a resilience risk, not just a quality risk?
11. In the hospital case, what did the network do to reduce dependence, and what did it accept as a cost?
12. Assess whether a regulator's remedy of mandating open models could create a new concentration. What would you check?
13. A vendor offers a discount if your organisation commits to exclusive use for three years. Judge the offer using the ideas of lock-in, portability and single points of failure.

### Answer Key

1. Concentration of AI power is the degree to which the capabilities needed to build, host and distribute advanced AI are controlled by a few actors, who then set terms for everyone else. It matters beyond market share because it affects safety defaults, access, resilience and accountability.
2. Chips, compute capacity, data, models, distribution and talent. Chips are the most physical and easiest to count, in units or in equivalent capacity.
3. A firm that owns chips may not own models, and a model owner may depend on a rival's cloud. Power depends on how the layers combine.
4. Capital intensity, scale economies, specialised supply, data advantages, network effects and vertical integration. Concentration is not inevitable because costs fall, new entrants appear and open-weight models narrow some gaps.
5. The estimates use different measures (units, equivalent computing capacity, wafers, revenue), different scopes (some exclude designers) and different methods, which are often not fully disclosed.
6. An acqui-hire is a hiring arrangement in which a large firm takes a startup's leadership and staff and often licenses its technology without buying the company. It can avoid merger review because it does not transfer control in the form that the thresholds measure.
7. It examined three partnerships between cloud providers and AI developers, and found significant equity and revenue-sharing rights. Two commissioners dissented from Section 5, the staff's speculation about implications, arguing it was hedged and narrow; the report's concerns are therefore the staff's view rather than a Commission finding of wrongdoing.
8. A business that builds prompts, integrations and staff training around one provider's tools faces high costs to switch. Even a better alternative may be rejected because moving would be slow and costly.
9. By choosing which safety defaults ship, what the system refuses, how it reports uncertainty and what it is tested on. These choices are made by a few teams without an external process for scrutiny.
10. If many services share one model or cloud, one fault or one flaw can appear in all of them simultaneously. The harm is systemic, not confined to one product.
11. It mapped dependencies, negotiated notice and deletion terms, built a thin integration layer and tested a second provider. The cost was extra engineering and maintenance work, and the need to re-validate the tool before any switch.
12. An open model chosen by a regulator, or hosted on one public cloud, can become a new point of dependence. The check is whether the remedy supports several independent providers, portable data and tested alternatives.
13. The discount trades short-term savings for lock-in. Exclusivity for three years removes the alternatives that keep prices and terms honest, so the organisation should price the switching cost, insist on portability and exit terms, and keep a tested alternative.

---

## Glossary

| Term | Meaning |
|---|---|
| Accelerator | A specialised processor used to train and run AI models |
| Acqui-hire | A deal in which a firm hires a startup's key staff and often licenses its technology without buying the company |
| Compute | Processing power used to train and run AI models |
| Concentration of AI power | A few actors controlling the capabilities needed to build and distribute advanced AI |
| Lock-in | High cost of switching supplier, which keeps a customer with an existing one |
| Market study | An inquiry by a competition authority into how a market works, without a finding of wrongdoing |
| Open-weight model | A model whose trained parameters are publicly released for others to use and adapt |
| Single point of failure | A component whose failure stops or degrades a larger system |
| Stack | The layers of AI production, from chips and cloud through models to distribution |
| Vertical integration | Control of several successive stages of a supply chain by one firm |
