# K.8. Digital divide: who benefits from AI and who does not

A nurse in a city hospital asks an assistant to summarise a patient's notes in seconds. A farmer two hundred kilometres away has a phone that drops its signal every afternoon, and a subscription he cannot afford. A university lab trains a model on a cluster of thousands of chips. A data-labelling worker in another country reviews the same kind of material for a few cents an item, so that the model can learn to tell good answers from bad ones.

All four people are part of the same AI economy, but they do not stand in the same place within it. The gap between them is the digital divide, applied to artificial intelligence.

> **Definition — Digital divide (applied to AI):** the unequal ability of people, firms, regions and countries to get access to AI tools, to build or shape them, to use them skilfully, and to share in the gains they produce, together with the unequal share of the work and risk that goes into making them.

**Why it matters**

- Earlier waves of digital technology left large groups behind, and AI is widely expected to repeat the pattern at higher stakes, because it is becoming a general input to work, public services and learning.
- The divide is not only about who has a device. It runs through electricity, language, computing power, skills, money and whose data and labour the systems depend on.
- Gaps compound. Early access produces skill and data, which produce better tools, which produce larger advantages.
- Average figures can look reassuring while the gap is wide underneath, so the divide must be measured by group, not only by total.

---

## Access Before AI: Electricity, Connectivity and Devices

Every AI tool that reaches a person depends on a chain of prior conditions. Most cloud-based AI requires power, a connection to the internet and a device capable of displaying the result. Each link in this chain can fail for a different group of people.

### How wide the connectivity gap still is

- The International Telecommunication Union (ITU) estimated in its *Facts and Figures 2025* report that about 6 billion people, roughly three-quarters of the world's population, were using the internet in 2025.
  - That leaves about 2.2 billion people offline. The 2024 estimate was revised from 2.6 billion to 2.3 billion, so comparisons across years depend on which edition is used.
  - Around 96 per cent of the people offline live in low- and middle-income countries.
- Usage varies sharply by income. The same report puts internet use at 94 per cent of people in high-income countries and 23 per cent in low-income countries.
- Urban and rural gaps and gender gaps persist. The report gives 85 per cent of urban residents online against 58 per cent of rural residents, and 77 per cent of men against 71 per cent of women.
- Mobile broadband coverage is far wider than use. More than 96 per cent of the world's population lives within range of a mobile broadband network, but coverage is not the same as an affordable, reliable or fast connection.

**Figure 1.** The layers an AI tool depends on, from electricity and connectivity at the base to the benefits at the top. A gap at any lower layer limits what the layers above can deliver.

![Figure 1. The layers an AI tool depends on, from electricity and connectivity at the base to the benefits at the top](fig-K8-access-layers.svg)

> **Key point:** access is a stack, not a single switch. A person may have a device and a connection and still be shut out because the connection is too slow for the tool, the tool costs more than the monthly budget, or the interface assumes a language or skill they do not have.

**Figure 2.** Share of people using the internet by national income group in 2025, from the ITU report. The gap is the starting point for every later AI divide.

![Figure 2. Share of people using the internet by national income group in 2025](fig-K8-usage-gap.svg)

### Electricity and devices

- **Electricity** is the first constraint. Data centres and local inference need reliable power, and areas with frequent outages struggle to use cloud tools at all.
- **Devices** range from shared school computers to modern smartphones. Many AI features are designed for recent devices, so older hardware either cannot run them or runs them poorly.
- **Shared access** is common in many regions. A device that is shared among a household or a community is a different kind of access from a personal one, especially for private or sensitive tasks.

> **Watch out:** a country with high average internet use can still have large pockets of exclusion. Regional, age, disability and income breakdowns often show gaps that the national figure hides.

---

## The Compute Divide

Training a frontier model and even running one at scale depend on specialised chips, large clusters, cheap electricity and cooling. These resources are expensive and concentrated. The result is a divide between those who can build AI systems and those who can only use them.

> **Definition — Compute divide:** the unequal access to the computing hardware, and the capital needed to rent or own it, that is required to train, fine-tune or run advanced AI models.

### Who holds the compute

- A 2025 study of AI supercomputers found that the United States accounted for about 75 per cent of total performance in its dataset, and China for about 15 per cent.
  - Industry's share of total AI compute in that dataset rose from about 40 per cent in 2019 to about 80 per cent in 2025.
  - Other datasets give different shares, so the exact figures should be read as an estimate of concentration, not a fixed count.
- The ITU's 2025 report notes that only 32 countries host data centres that provide the computing power essential for advanced AI development. The United States, China and the European Union together account for more than half of the total.
- Epoch AI estimates that, since 2022, about 72 per cent of AI compute has ended up in the United States and about 10 per cent in China, including chips made in China.

**Figure 3.** Share of total AI supercomputer performance in one 2025 dataset, by country. The shares are a measure of concentration in that dataset, and other datasets give different numbers.

![Figure 3. Share of total AI supercomputer performance in one 2025 dataset, by country](fig-K8-compute-share.svg)

### Who can build, and who can only buy

- **Builders** are a small set of large firms, well-funded laboratories and some national programmes. They control the training runs and the data that goes into them.
- **Renters** rent capacity from cloud providers, or pay for hosted models, and can adapt them within the limits the provider allows.
- **Users** send prompts and receive answers, with little say over how the system is built, updated or priced.
- Each step down this ladder means less control over what the system does for you, and less ability to check whether it works for your language, your context or your community.

> **Key point:** the compute divide determines who sets the defaults. Whoever trains the model decides which languages it handles well, which mistakes it makes and what it refuses to do. Users inherit those decisions.

### The university and small-firm squeeze

- Academic researchers often cannot train large models at all. Much of the field's recent work has moved into firms that can afford the hardware.
- Small firms and public agencies in lower-income countries face a double cost: they must buy access to hosted models, which are priced in US dollars, and they cannot influence how the models are built.
- The divide is not only between countries. Within a country, a well-funded company can run experiments that a regional hospital or a municipal office cannot.

---

## The Language and Data Divide

AI systems learn from text, images and speech that people have already produced. The language, culture and history of the people who produced that material shape the outcome. If most of it is written in one language, the tools work best in that language.

> **Definition — Language divide:** the unequal quality of AI performance across languages, caused mainly by the unequal volume, quality and coverage of the training data and of the evaluation benchmarks used to test the models.

### How lopsided the training data is

- Several published analyses show that English dominates the text used to train large language models.
  - Some early models were reported to have corpora in which English made up more than 90 per cent of the data. These figures come from model reports and secondary reviews, and they refer to older systems.
  - Meta disclosed that English made up about 89.7 per cent of the pre-training data for Llama 2, which is one of the few cases with a published breakdown.
  - BLOOM, a multilingual model with 46 languages, is cited as an exception, with English at under half of its data.
- The web itself is less English-heavy than model corpora. One analysis of a widely used web archive found about 40 per cent English documents, so the process of building training sets pushes the balance further towards English.
- Some researchers argue that more English data does not necessarily weaken performance in other languages. The evidence is mixed, and the answer depends on the language, the task and the size of the model.

### Why it matters beyond translation

- A model that handles English well but Swahili, Bengali or Quechua poorly does not simply translate badly. It may misunderstand local idioms, legal terms, medical vocabulary or names of places.
- Benchmarks reflect the same bias. Tests are often written in English and then translated, so a model can score well on them while failing ordinary users in other languages.
- Speech recognition has a related gap. Systems trained mainly on standard accents of major languages perform worse for speakers of regional dialects, for children, and for people with atypical speech.

> **Watch out:** a translated benchmark score is not evidence that a model works in a language. Ask who wrote the test, how it was translated and whether native speakers checked the answers.

---

## The Skills and Literacy Divide

Access does not guarantee use. People need enough digital and AI literacy to choose a tool, frame a request, check the output and recognise when it is wrong.

### Three layers of skill

- **Access skills:** finding and opening a tool, creating an account, and handling privacy settings.
- **Use skills:** writing clear instructions, providing context, and judging whether the answer fits the task.
- **Judgement skills:** verifying facts, noticing bias or invented citations, and knowing when a human expert is needed.
- The most valuable skills are the least evenly taught. Access skills spread quickly through peers and devices. Judgement skills usually depend on schooling, workplace training and time.

### The reinforcing effect of schooling

- People with more formal education tend to use new tools earlier and more effectively. Education does not only supply skills, it also supplies the confidence to experiment.
- Workplaces differ. An employee in a firm that provides training and sanctioned tools has a different starting point from a freelancer or a worker in a small shop who is expected to find out alone.
- Older adults, people with limited literacy, and people who have had little contact with digital technology face the largest barriers, though the picture varies widely between countries.

> **In practice:** organisations that want to close this gap usually measure who is using the tools, and then ask what the people who are not using them need. The answer is more often time, language support and a safe place to practise than a lecture on what AI is.

---

## Who Captures the Gains

Even where access and skills are present, the benefits of AI may not be shared evenly. Several field experiments suggest that AI assistance can help less experienced workers more than experienced ones, which is a partial counter to the divide. The picture is still unsettled.

### The customer-service evidence

- The best-known field experiment, by Erik Brynjolfsson and colleagues, studied a large customer-support team that received access to an AI assistant.
  - Reported gains in issues resolved per hour were about 14 to 15 per cent on average, depending on the summary used.
  - Novice and low-skilled agents gained much more. One summary reports about 34 per cent for this group.
  - Highly experienced agents gained little, and some summaries report small losses in quality for them.
- A later large randomised study in customer service, from a major Chinese technology company, found that the assistance raised the outcomes of less skilled agents and narrowed the gap with stronger agents.
- A 2026 randomised experiment on a learning-and-application task reported that generative AI raised average productivity but also created a new axis of inequality, because the benefit depended on how well people could work with the tool.

> **Watch out:** these studies cover a narrow set of tasks, mostly routine written work. Gains in one job do not transfer automatically to creative, scientific or legal work, and an average gain can hide losers.

### Who keeps the surplus

- Productivity gains appear in the output of a firm or the time saved by a worker. Whether they reach workers as higher wages, shorter hours, better pay for the same work or lower prices depends on bargaining power, competition and policy.
- Workers with little bargaining power may find that the time saved is reassigned rather than rewarded.
- Customers who pay for AI-enabled services may pay more, while the cost savings go to providers. Whether the benefits are shared depends on who sets the prices.

### A worked example (illustrative)

The arithmetic below uses illustrative figures only, to show how a gain can be unevenly divided.

1. A call centre has 100 agents. Each handles 10 issues an hour.
2. An AI assistant raises the output of novices by 30 per cent and experienced agents by 5 per cent.
3. Novices are 20 of the 100 agents. They rise from 10 to 13 issues an hour, a gain of 3 each.
4. Experienced agents are 80 of the 100. They rise from 10 to 10.5 issues an hour, a gain of 0.5 each.
5. The total gain is 20 × 3 + 80 × 0.5 = 60 + 40 = 100 extra issues an hour, a rise of 10 per cent for the team.
6. Novices gain more per person and in relative terms, but the experienced group gains more in total because it is larger. Both facts matter for fairness.

> **Key point:** a team-level gain can look fair while the individuals who gained the most are the ones who needed the help least, or the reverse. Always ask who the gain goes to, not only how large it is.

---

## The Hidden Labour That Makes AI Work

AI systems are often presented as the product of algorithms alone. In practice, a large amount of human work goes into them: labelling images, rating responses, transcribing audio, moderating harmful content, and checking outputs. Much of this work is done by people with little security, often far from the firms that benefit.

### What the work involves

- **Labelling and annotation:** drawing boxes around objects, tagging sentiment, or marking the correct answer in a text.
- **Rating and feedback:** comparing model outputs and choosing the better one, which trains systems to follow human preferences.
- **Moderation:** reviewing violent, sexual or abusive material so that filters can learn to block it.
- **Transcription and verification:** checking speech, confirming identities or proofreading text.

### What the research shows

- The anthropologist Mary L. Gray and the computer scientist Siddharth Suri, in their 2019 book *Ghost Work*, describe a hidden workforce of piecework on online platforms. They argue that this labour is often concealed from the customers who use the services it supports.
- The book describes workers who often earn below legal minimum wages, without benefits, and whom existing labour laws do not clearly protect. Its central concern is that the work could be designed to create opportunity rather than misery, but that the default has been the opposite.
- The book was written before the current wave of large language models, so its examples predate that work. Later reporting suggests the same pattern extends to training chatbots, but the specific figures for that work should be checked against recent sources.

> **Watch out:** "AI is automated" is often used to describe work that is in fact done by people who are paid per task, sometimes in other countries. Treating the labour as a technical detail hides the people who make the systems function.

### Why the divide follows the labour

- The workers who do this labour are frequently in lower-income regions, where the wage differences make it cost-effective for firms.
- Their contracts are often short, and they may not know which product they are helping to build.
- The same divide that separates users from builders separates the people who see the outputs from the people who receive the wages for training them.

---

## Price, Subscriptions and the Cost of Entry

Many AI tools are free at the basic level and charge for more capable versions. This creates a second kind of barrier. A free tier may be enough for casual use but not for the features that matter most to a student, a small business or a professional.

- **Price tiers** separate users who can pay for faster, more accurate or larger-context models from those who cannot.
- **Usage limits** restrict people who depend on a tool daily, often the ones with the fewest alternatives.
- **Currency and payment** barriers make some subscriptions impossible in countries without the relevant payment methods.
- **Local alternatives** are sometimes available, but they may be less capable or less well supported.

> **Key point:** the cost of an AI tool is paid per use, so it bears hardest on people who use it most, often those with the least money to spare. A tool that is free to a wealthy user may be a monthly burden for a low-income one.

Precise prices change quickly and differ between providers, so the structure of the barrier matters more than any specific figure.

---

## How Gaps Compound Over Time

A divide is not a fixed line. Early advantages tend to grow, because each advantage produces the next one. Economists and sociologists describe this as cumulative advantage, and it is a useful way to understand how a small starting gap can become large.

- **Early access** lets a person or firm practise with a tool while others wait.
- **Practice builds skill and trust,** which makes the tool more useful and makes the person more likely to use it again.
- **Skill raises output or earnings,** which pays for better access, more data and more training.
- **More resources buy better access,** which closes the loop and starts the next round.

> **Watch out:** cumulative advantage is a pattern, not a law. Public programmes, shared infrastructure and changes in pricing can interrupt it, and the same loop can run in reverse for people who lose access.

### The paradox of narrowing gaps

Some AI tools may narrow gaps for people with few resources. A translator can give a small business access to foreign customers. A reading assistant can help a person with dyslexia or limited schooling. A writing aid can give a job seeker a clearer application. The evidence on this is encouraging in some tasks, but it is also a reason to be careful: the tools can narrow a gap for individuals while the underlying structure of who builds and profits from the tools remains unequal.

- **Evidence for narrowing:** the customer-service experiments above show larger gains for less experienced workers.
- **Evidence against:** the same studies show that high performers often gain more in absolute terms, and that gains may not be shared with the workers.
- **The reasonable reading:** AI can help the people it reaches, but reaching them is a separate problem that depends on access, language, skills and price.

---

## Measuring the Divide

Measuring the digital divide is harder than it looks. Many of the most important quantities are not disclosed, change quickly or are defined differently across sources.

- **Usage data** are often self-reported, and surveys differ in question wording, sample and time.
- **Compute data** are often unavailable for the most resource-intensive systems, so concentration can only be estimated.
- **Language data** are concentrated in a few sources, and the breakdowns that exist are often for older or closed models.
- **Outcome data** on who benefits are rare. Most studies measure output, not whether the benefit reached the people who most needed it.

> **Watch out:** a headline figure for "AI adoption" usually counts people or firms that have tried a tool once. Ask how frequent use is, and whether the adopters are representative of the population.

---

## Policy Levers That Have Been Tried

Governments, firms and civil-society groups have tried several levers to narrow the AI divide. They differ in cost, scope and how much they depend on public money.

- **Connectivity and electricity programmes** extend the base layer, such as rural networks and affordable devices. They are older than AI and are the most direct way to reduce the first gap.
- **Public or shared compute** gives universities, small firms and public bodies access to training and inference capacity without buying their own hardware.
- **Language and data investment** funds datasets, benchmarks and models for under-represented languages, and includes native speakers in building and testing them.
- **Skills programmes** teach judgement as well as access, and reach people outside formal schooling, including workers and older adults.
- **Procurement rules** require public bodies to buy tools that work for all users and to publish evidence of their performance across groups.
- **Labour standards for data work** set minimum pay, benefits and transparency for people who label, rate and moderate data, including those working through platforms.
- **Pricing and access rules** give free or subsidised access to essential services, or require providers to offer lower-cost tiers.

> **Key point:** each lever addresses one layer of the divide. Connectivity without skills, or compute without language data, leaves most of the problem in place.

---

## Case study (illustrative): a rural adult-education centre

- **Situation:** an adult-education centre serves a rural district with patchy electricity and a shared set of older laptops. Many learners have not finished secondary school, and several speak a regional language that is not well covered by major AI tools.
- **Problem:** a regional authority introduces an AI writing assistant for job applications. Learners in the city, who have better connections and more experience, adopt it quickly. Rural learners find it slow, unhelpful in their language and expensive once the free trial ends.
- **Diagnosis:** the problem has three layers. The connection and devices limit use, the language coverage reduces quality, and the price limits continued use. The skills gap is also present, because learners do not know how to check whether the output is accurate.
- **Actions:**
  - The centre arranges offline device sessions and scheduled use at times when power is reliable.
  - Staff run short practice sessions in the regional language, with examples drawn from local job advertisements.
  - The centre negotiates a shared account with the regional authority, rather than relying on individual subscriptions.
  - Learners check each output against the job advert and a local employer's requirements before sending anything.
- **Result (illustrative):** after a year, more learners in the district use the tool regularly, and the gap between city and rural applications narrows, though it does not disappear.
- **Side effects and caveats:** the centre now depends on a single provider's pricing, and the language support is limited to the most common tasks.
- **Lesson:** access, language and judgement have to be addressed together. A tool that works in principle may still fail a learner who lacks the connection, the language or the confidence to use it well.

---

## Worked Example: Compute Cost for a Small Team (illustrative)

This example uses invented figures to show how fixed and variable costs shape who can afford to build with AI.

1. A small team plans to fine-tune a model for a regional health service. It needs 200 hours of rented accelerator time at an illustrative rate of 50 units per hour.
2. The rented time costs 200 × 50 = 10,000 units.
3. A large firm that owns its hardware can do the same work for an illustrative internal cost of 10 units per hour, or 2,000 units in total.
4. The small team pays five times as much for the same computation, before counting its staff time.
5. If the team also needs to run its model for 10,000 user requests a month, and each request uses a small share of a rented server, the running cost becomes a monthly bill the team must cover.

> **Watch out:** the example is illustrative only. Real prices, rates and efficiencies vary widely and change quickly, but the structure is stable: owners of capacity pay less per unit than renters, and renters pay in ways that scale with use.

---

## Open Questions

- **Will the compute divide narrow or deepen as models become cheaper to run?**
  - Efficiency gains lower the cost per task, but frontier training still requires very large budgets, and the owners of capacity may capture the value.
- **Can low-resource languages be served well without matching the data volumes of English?**
  - Research is promising in some cases, but the evidence depends on language, task and model size.
- **Who should own and govern the data work that trains AI?**
  - The question concerns labour rights, the responsibility of platforms and whether workers can share in the value of what they help build.
- **How should the benefits of AI-driven productivity be shared?**
  - The answer depends on competition, bargaining power and tax and transfer policy, all of which are contested.

---

## Summary

- The **digital divide** applied to AI is the unequal ability to access, build, use and benefit from AI tools, and to bear the cost of the work that makes them.
- **Access is a stack.** Electricity, connectivity and devices come before any AI tool, and gaps at each layer compound.
- The **compute divide** concentrates the ability to build advanced models in a few countries and firms. The estimates differ by dataset, so they describe concentration rather than an exact count.
- The **language divide** is real: most published training data and many benchmarks favour English, and the quality of AI support varies across languages.
- The **skills divide** separates people who can use AI tools from people who can also judge their output. Schooling and workplace training shape this gap.
- **Gains are uneven.** Field experiments suggest that AI assistance helps less experienced workers more in some tasks, but the share of the gains that reaches workers depends on bargaining power.
- **Hidden labour** such as labelling, rating and moderation is part of the divide, and it is often poorly paid and insecure.
- **Price tiers** and usage limits create barriers for people who depend on AI most.
- **Gaps compound** through cumulative advantage, and can be interrupted by public and shared infrastructure.
- Some tools **narrow gaps** for people with few resources, but the structure of who builds and profits from AI can remain unequal.
- **Measurement is hard,** and headline figures can hide wide differences by group.
- **Policy levers** address different layers, and no single lever closes the divide.

---

## Self-Check

1. Define the digital divide as it applies to AI. Why is it more than a question of who owns a device?
2. Explain why the access layers form a stack. Give an example of a gap at one layer that limits benefits at another.
3. The ITU figures show a large gap in internet use by income group. Why might a national average hide important differences?
4. What is the compute divide, and why does concentration of compute matter to people who only use AI tools?
5. Explain why most published training data for large language models is English-heavy, and describe two consequences for users in other languages.
6. Why is a translated benchmark score weak evidence that a model works in another language?
7. Distinguish access skills, use skills and judgement skills. Which is least evenly taught, and why?
8. Describe the customer-service field experiments. What do they suggest about who gains from AI assistance, and what caveats apply?
9. Explain the idea of "who keeps the surplus" from a productivity gain. Name two factors that decide the outcome.
10. What does *Ghost Work* argue about the labour behind AI systems? Why might the labour be described as hidden?
11. Why do price tiers and usage limits hit heavy users hardest?
12. Describe cumulative advantage. What would interrupt it?
13. Give an argument for and an argument against the claim that AI tools narrow gaps between groups.
14. Why is measuring the AI divide difficult? Name two data problems.
15. Choose one policy lever and explain which layer of the divide it addresses and which it leaves untouched.

### Answer Key

1. The digital divide applied to AI is the unequal ability of people, firms, regions and countries to access AI tools, to build or shape them, to use them skilfully and to share their gains, along with the unequal share of the labour and risk involved. Ownership of a device is only the first layer; electricity, connectivity, language, compute, skills, price and the conditions of data work also matter.
2. Each AI tool requires power, a connection and a capable device, and then the tool must work in the user's language, be affordable and be usable. A gap in electricity, for example, prevents cloud tools from working at all, so benefits in the layers above never arrive.
3. A national average combines urban and rural, rich and poor, and young and old people. A country where use is high on average may still have large groups who are offline, so breakdowns by region, income, age and disability are needed.
4. The compute divide is the unequal access to the hardware and capital needed to train or run advanced models. Users depend on whoever owns that capacity: the owner decides what the model is trained to do, which languages it handles well, what it refuses and what it costs.
5. Several published analyses show that English dominates large training corpora, partly because the web and the sources used to build datasets are English-heavy. Consequences include weaker performance in other languages, misunderstanding of local idioms and specialised terms, and benchmarks that favour English-speaking users.
6. Translated benchmarks reflect the choices of whoever wrote and translated them. A high score does not show that the model understands local usage or that native speakers were involved in checking the answers.
7. Access skills concern finding and opening tools and managing privacy. Use skills concern framing requests and judging fit. Judgement skills concern verifying facts and spotting errors. Judgement skills are least evenly taught because they usually depend on schooling, workplace training and time.
8. Field experiments in customer service, including a large study by Brynjolfsson and colleagues, found that AI assistance raised output and helped less experienced agents most, with small or no gains for the most experienced. Caveats include the narrow set of tasks, the averaging of results, the differences in reported figures across sources, and the uncertainty about whether gains reach the workers.
9. A productivity gain can be paid to workers as higher wages, shorter hours or better pay, or passed to customers as lower prices or kept as profit. Bargaining power and competition are two of the factors that decide who keeps the surplus.
10. *Ghost Work* argues that many AI and internet services depend on a hidden workforce doing piecework such as content flagging, transcription and captioning, often concealed from customers and often poorly paid and without legal protection. The labour is hidden because the services are presented as automated.
11. Heavy users pay more in total, or hit usage limits, and they often have the fewest alternatives. A free tier that suits casual use can be a monthly burden for someone who relies on the tool every day.
12. Cumulative advantage is the pattern in which early access produces skill and resources, which produce further advantage. Public programmes, shared infrastructure and changes in pricing can interrupt it.
13. For: some tools help less-resourced users, for example translators for small businesses or reading assistants, and some experiments show larger gains for less experienced workers. Against: high performers often gain more in absolute terms, the underlying structure of who builds and profits remains unequal, and gains may not reach the workers.
14. Usage is often self-reported and measured inconsistently, and compute and training data are often undisclosed for the most resource-intensive systems. Other problems include limited outcome data on who benefits and language breakdowns that exist mainly for older or closed models.
15. A reasonable answer names one lever, for example public or shared compute, and explains that it addresses the compute layer for universities and small firms while leaving untouched the skills, language and connectivity layers, which need their own measures.

---

## Glossary

| Term | Meaning |
|---|---|
| Compute | The computing hardware and capacity, such as chips and data centres, needed to train or run AI models |
| Compute divide | Unequal access to the capacity required to build or run advanced AI models |
| Cumulative advantage | A pattern in which early gains produce further gains over time |
| Data labelling | Human work that tags or marks data so that AI systems can learn from it |
| Digital divide | Unequal access to, use of and benefit from digital technologies |
| Hidden labour | Human work that supports automated systems but is concealed or undervalued |
| Judgement skills | The ability to verify AI output, notice errors and decide when to rely on it |
| Language divide | Unequal AI performance across languages, caused by unequal training data and benchmarks |
| Price tier | A pricing level that gives access to different levels of AI capability or usage |
| Surplus | The value left over from a productivity gain after costs, which may be shared or kept |
