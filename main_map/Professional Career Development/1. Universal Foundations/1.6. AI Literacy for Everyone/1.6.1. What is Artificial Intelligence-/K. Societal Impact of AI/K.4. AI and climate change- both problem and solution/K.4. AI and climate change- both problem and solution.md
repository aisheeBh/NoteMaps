# K.4. AI and climate change: both problem and solution

A grid operator in a windy region must decide, at dawn, how much gas to keep on standby for the afternoon. A data centre on the other side of the same grid is quietly drawing megawatts to answer millions of chatbot questions.

Both decisions are about electricity, and AI now touches both. The same class of technology that adds to electricity demand can also help the grid absorb solar and wind power more smoothly, so the honest answer to "is AI good or bad for the climate?" is that it is both, depending on where you measure and over what time frame.

> **Definition — Net climate impact of AI:** the total change in greenhouse-gas emissions that follows from building, running and using AI systems, minus the emissions those systems avoid elsewhere, judged against what would have happened without them.

**Why it matters**

- AI is now a visible driver of electricity demand, so its footprint is no longer a rounding error in the energy system.
- Claims of "AI will save the planet" and "AI is an environmental disaster" are both made with confidence and both rest on partial accounting.
- Professionals who buy, build or recommend AI systems are increasingly asked to report their energy and water use, and to justify the benefits they claim.
- The two directions interact: efficiency gains can make AI cheaper and therefore more widely used, which can cancel the saving.

---

## Two Directions, One Technology

### The problem: AI as a load on the energy system

- **Computing** — training and running AI models require large numbers of specialised processors (accelerators) that draw electricity continuously.
- **Cooling** — the electricity used by processors becomes heat, which data centres remove with fans, chillers or evaporative systems.
- **Water** — some cooling systems evaporate water, and the electricity generated at a power station may also use water. Both count as water footprint, but they are usually reported separately.
- **Hardware** — manufacturing chips, servers and buildings emits greenhouse gases before the first calculation is made.

### The promise: AI as a tool for the energy system

- **Forecasting** — models predict weather, solar output, wind output and electricity demand, so operators can plan with less fossil backup.
- **Materials and chemistry** — AI helps search for catalysts, battery materials and low-carbon cements faster than laboratory trial and error alone.
- **Monitoring** — models analyse satellite and sensor data to locate methane leaks and other emission sources.
- **Efficiency in buildings and industry** — control systems adjust heating, cooling and process settings in response to measured conditions.

> **Key point:** the question is not whether AI uses energy. Every computing system does. The question is whether the emissions it causes are smaller than the emissions it displaces, and whether the displacement would have happened anyway.

### Why the answer depends on the boundary

A single figure for "the footprint of AI" is always the result of decisions about what to include. Three boundaries matter most.

- **Direct operational energy** — the electricity used by chips and cooling during training or use.
- **Full lifecycle** — direct energy plus the emissions from manufacturing hardware, building facilities and decommissioning equipment.
- **System-level effects** — the emissions changed elsewhere in the economy because AI is used, including savings and additional consumption.

Most public disputes arise because one party quotes the first boundary and the other quotes the third.

---

## Where AI Energy Goes

### Training and inference

Building an AI model and using it are different kinds of energy use, and they should not be confused.

| Attribute | Training | Inference (serving requests) |
|---|---|---|
| When it happens | Once per model version, or periodically when a model is retrained | Every time a user or system sends a request |
| Typical scale of one run | Large; runs for weeks on thousands of processors in published cases | Small for each request; large in total when millions of requests are served |
| Who controls it | The developer, which can choose hardware, location and timing | Often the provider, but usage depends on customers |
| Main uncertainty | How many training runs were needed before the final model | How many people use the service and for what tasks |

- **Training** is concentrated and therefore easier to measure. It was the first focus of research.
- **Inference** is dispersed and grows with adoption. In many widely used services it is expected to account for a growing share of total AI computing, because one model can be queried by enormous numbers of people.
- **Watch out:** a figure for training energy does not tell you the total energy of a product. A model that is trained once and queried a billion times may consume far more in use than in training.

### Patterson and colleagues on large-model training

In 2021 a team at Google and collaborating institutions published measurements and estimates of the energy and carbon emissions of large neural network training. Their central argument was that the choices a developer makes change the footprint enormously.

> **Study card — Patterson and colleagues (2021), "Carbon Emissions and Large Neural Network Training"**
>
> - **Design:** energy and carbon estimates for several large models, using measured data from data centres and a comparison of hardware, locations and model architectures.
> - **Key estimate:** training GPT-3 was estimated at roughly 1,300 megawatt-hours of electricity. This figure appears in later secondary work, so it should be checked against the original paper before it is quoted.
> - **Central finding:** choices of processor, data centre location and model design could change the footprint of the same training task by roughly a factor of 100 to 1,000.
> - **Implication:** estimates built on assumed hardware and facilities can overstate the footprint. A 2025 scoping review reports that earlier estimates were overstated by up to a factor of 80 when compared with measured data. A single number is therefore only as good as its assumptions.

The study matters for two reasons. It shows that the same task can have very different footprints depending on engineering and placement, and it shows that published estimates can be wrong in either direction.

### Water, cooling and location

Water is harder to pin down than electricity because it depends on the type of cooling, the local climate and the power plants that supply the grid.

- **Onsite water** is evaporated or consumed at the data centre itself, mainly through evaporative cooling.
- **Offsite water** is used at power stations to generate the electricity the data centre draws. It usually dwarfs onsite use where the grid relies on thermal generation.
- **Scarcity matters more than volume.** The same litre means different things in a wet region and in one where water is already rationed.

A widely cited 2023 study, "Making AI Less Thirsty", led by Pengfei Li with Shaolei Ren as corresponding author, estimated the water footprint of training GPT-3 in Microsoft's U.S. data centres. Its first version reported about 700,000 litres of onsite water. Later versions included offsite water used to generate electricity and gave much larger totals, in the order of several million litres. The figures differ between versions because the scope and assumptions changed, so the headline number should always be read with its boundary.

> **Watch out:** a single headline figure for AI water use is often a snapshot of one model, one data centre, one cooling method and one year. It is not a national average, and it does not describe the water footprint of all AI.

---

## Measuring the Footprint Honestly

### The per-query problem

Individual people think in terms of single actions: one question, one image, one email summary. Companies now publish per-query figures to answer that intuition. They are useful, but they must be read carefully.

- In August 2025 Google published a methodology for a median Gemini app text prompt. Its headline values were about 0.24 watt-hours of energy, about 0.26 millilitres of water and about 0.03 grams of carbon dioxide equivalent.
- Google also reported a narrower, non-comprehensive measure that counts only the energy of the accelerator chips actively running the request, which gives about 0.10 watt-hours and 0.12 millilitres of water.
- Google stated that these figures had not been verified by an independent third party, and critics argued that they omit important context.

These are company-reported figures from a single provider, measured at one time, for one product. They tell us something real about one service, not the footprint of an average AI query.

**Figure 1.** Three boundaries for the same median text prompt, using company-reported values for one service in 2025.

![Figure 1. Three boundaries for the same median text prompt, using company-reported values for one service in 2025](fig-K4-measurement-boundaries.svg)

> **Watch out:** a narrow measure is not a dishonest one, but it is not comparable with a broad measure. A figure that counts only chips will always be smaller than a figure that also counts cooling, idle capacity and overheads.

### Why estimates differ so much

Public estimates for the same activity can differ by an order of magnitude. Reasons include:

- **Different boundaries** — chips only, whole facility, or whole lifecycle.
- **Different data** — measured energy from a provider, reported averages, or assumed hardware efficiency.
- **Different hardware and locations** — the carbon intensity of a grid can vary several-fold between regions, so the same electricity gives different emissions.
- **Different assumptions about use** — how many tokens a request consumes, how often models are retrained, and whether failed experiments count.
- **Commercial interest** — companies have reasons to publish favourable figures, and outside researchers often lack access to the data needed to check them.

> **Remember:** when a figure for AI energy or water appears, ask four questions: what is included, what year and hardware it describes, who measured it, and whether anyone independent has checked it.

### Operational and market-based accounting

Emissions can be reported in more than one way. Two common approaches are:

- **Location-based** — emissions are calculated using the average carbon intensity of the local grid where the electricity is drawn.
- **Market-based** — emissions reflect contracts for specific clean supply, such as renewable energy certificates or power purchase agreements.

Both can be valid, but they answer different questions. A company that buys clean power on paper may still draw electricity from a fossil-heavy grid at certain hours. Professionals reading a sustainability report should check which method is used and whether the company reports both.

### The wider digital footprint

- **Embodied emissions** — the carbon cost of making servers, accelerators, memory and buildings. These emissions occur before a system does any useful work and are amortised over its lifetime.
- **Networks and devices** — data transmission and the phones, laptops and sensors that generate and display AI output also consume energy.
- **Replacement cycles** — faster-changing hardware means more embodied emissions per year of service, so the lifetime assumption matters.

---

## The Scale Question

### What the projections say

The International Energy Agency's 2025 report on energy and AI is one of the most cited analyses of future demand. Its base case projects that electricity use by data centres more than doubles by 2030, to about 945 terawatt-hours, which would be a little under 3% of global electricity consumption in that year.

- **Growth drivers:** AI-focused, accelerated servers account for almost half of the net increase in data centre electricity use in the projection.
- **Concentration:** the United States and China account for most of the projected growth.
- **Uncertainty:** the agency presents scenarios, and by 2035 its range for data centre demand is very wide. A higher-efficiency case gives substantially lower demand than the base case, and a faster-growth case gives much higher demand.
- **Caution:** projections of this kind depend on assumptions about chip efficiency, data centre construction and grid capacity. A later update from the same agency reports rapid growth in data centre demand in 2025, but the baselines differ between publications, so numbers should be checked against the report they come from.

> **Key point:** the important comparison is not AI's electricity use against zero. It is AI's electricity use against the growth in total demand, the mix of generation that meets it, and the emissions avoided elsewhere.

### Carbon intensity of the supply

Electricity is not equally polluting everywhere or at all times.

- A kilowatt-hour from a coal-heavy grid can carry several times the emissions of a kilowatt-hour from a grid dominated by hydropower, nuclear or wind.
- The same data centre running at night in a windy region may have a far lower footprint than at peak evening demand in a fossil-heavy region.
- Flexible computing, which moves non-urgent training to times and places with cleaner power, is one of the few levers a developer controls directly.

> **Watch out:** locating a data centre where electricity is cheap is not the same as locating it where electricity is clean. Cheap power is often cheap because it is generated from cheap fuel with high emissions.

---

## How AI Can Reduce Emissions

### Grid forecasting and demand management

Electricity systems must balance supply and demand every second. Errors in forecasting force operators to hold spare capacity, which is often fossil-fuelled.

- **Demand forecasting** — models predict load from weather, calendars and past consumption, so generation can be scheduled more precisely.
- **Renewable forecasting** — solar and wind output can be predicted hours or days ahead, which reduces the need for backup plant that runs only as a precaution.
- **Demand response** — AI systems can shift flexible loads such as heating, cooling and industrial processes towards times when clean power is abundant.

A 2025 modelling study from the Grantham Institute at the London School of Economics, with the consultancy Systemiq, estimated that AI applied to power, food and mobility could reduce global emissions by 3.2 to 5.4 billion tonnes of carbon dioxide equivalent per year by 2035. Within that, the power sector is estimated to contribute up to about 1.8 billion tonnes a year by 2035, through grid management and efficiency gains. The study is a model, not a measurement, and it covers only three sectors.

> **Study card — Grantham Institute and Systemiq (2025), AI applied to power, food and mobility**
>
> - **Design:** scenario modelling of emissions reductions from AI applications in three sectors, compared with the energy use of data centres and AI systems.
> - **Result:** a range of 3.2 to 5.4 billion tonnes of CO2e per year by 2035, with the authors judging that reductions in these sectors would outweigh the projected increase in data centre and AI power consumption.
> - **Limits:** the study does not model system-wide spillover or rebound effects, and it counts only the three sectors chosen.

### Renewable integration and materials

- **Integration** — variable renewables are easier to use when forecasting and control software manage their output and the wider network.
- **Materials discovery** — AI models screen large numbers of candidate compounds for batteries, catalysts and building materials. The benefit depends on whether the candidates are later tested and manufactured at scale, and this is slow.
- **Engineering design** — optimisation tools shorten the design cycle for turbines, heat exchangers and structural components.

### Monitoring emissions

- **Methane detection** — satellite and aerial imagery can be analysed by models to find large leaks from oil, gas and waste sites, which allows operators to repair them.
- **Industrial sensing** — models analyse sensor data from factories and buildings to find energy waste that engineers would miss.
- **Accounting** — better emissions data is itself a benefit, because policies and investments depend on measurement.

### Agriculture and land

- **Precision agriculture** — models guide fertiliser, irrigation and pesticide application to the places and times where they are needed. This can reduce nitrous oxide emissions and water use, though the size of the reduction depends on farm practice.
- **Land monitoring** — models track deforestation and land-use change from satellite data.

### Climate modelling and its limits

AI can speed up weather and climate models. Machine-learning weather models have been developed for short-range forecasting, and some are used alongside conventional physics-based models. AI can also emulate parts of climate models at lower cost, which allows more scenarios to be tested.

- **Limit one:** a model trained on historical data may fail when conditions move outside that range, which is exactly what climate change does.
- **Limit two:** a faster forecast is useful only if the uncertainty is communicated honestly.
- **Limit three:** climate projection depends on physical understanding, observations and policy choices; AI does not remove those dependencies.

> **Watch out:** claims that AI "will solve climate change" usually depend on adoption at scale, on clean electricity and on the absence of large rebound effects. None of these conditions is guaranteed.

---

## Rebound and the Net Judgement

### What a rebound effect is

A rebound effect occurs when an efficiency improvement lowers the cost of a service and leads to more use, so that the total saving is smaller than the first calculation suggested.

- **Direct rebound** — a more efficient service is used more. A cheaper, faster model is embedded in more products.
- **Indirect rebound** — money or time saved is spent on other activities that also use energy, such as travel or additional consumption.
- **Systemic rebound** — changes in markets, business models and behaviour expand the total footprint of an entire sector.

> **Definition — Rebound effect:** the fraction of an expected efficiency saving that is cancelled by increased use of the service or by spending of the resulting savings elsewhere.

The historical pattern is sometimes called the Jevons paradox: when a resource is used more efficiently, total consumption of that resource can rise. The principle is debated in its exact form, but the mechanism is well documented in energy history.

**Figure 2.** How efficiency gains can be absorbed by more use and by spending elsewhere, so the net saving is smaller than the first calculation.

![Figure 2. How efficiency gains can be absorbed by more use and by spending elsewhere, so the net saving is smaller than the first calculation](fig-K4-rebound-loops.svg)

### The argument from 2025

A 2025 analysis presented at the ACM Conference on Fairness, Accountability, and Transparency by Sasha Luccioni, Emma Strubell and Kate Crawford argued that rebound effects undermine the assumption that technical efficiency alone will produce net reductions. The authors distinguished direct and indirect rebounds and noted that much of the debate has focused on direct effects, leaving indirect effects less studied. The paper is conceptual and policy-oriented rather than a measurement of how large the effect is for AI, so the magnitude remains unsettled.

> **Watch out:** a common misconception is that a 100-fold efficiency gain means a 100-fold reduction in footprint. It does not. The footprint falls only if total use stays constant, and in a fast-growing market that assumption rarely holds.

### How to judge net impact

A professional judgement of net impact needs four steps.

1. **Define the counterfactual** — what would have happened without the AI system: the task done manually, a different tool, or no task at all.
2. **Define the boundary** — which emissions and water effects are included, and over what period.
3. **Estimate the displaced emissions** — the emissions avoided by the change, measured in the same units.
4. **Test for rebound** — whether the saving leads to more use, and whether the freed resources cause emissions elsewhere.

> **Formula — Net effect (simplified):** net change = emissions from AI operation and manufacture + emissions from added activity − emissions avoided by the change. A small positive or negative result is uncertain unless every term is measured.

### Worked example (illustrative figures)

A logistics firm considers AI route planning for its delivery fleet.

- **Situation:** the software costs 300 MWh of electricity per year to run in its data centre, and embodied emissions are excluded for simplicity.
- **Assumed emissions factor:** 0.3 kg CO2e per kWh, so the software's operating emissions are about 90 tonnes of CO2e per year.
- **Avoided emissions:** route planning is assumed to avoid 6,000 tonnes of CO2e per year in fuel, through shorter routes and fewer empty miles.
- **Rebound test:** cheaper deliveries lead to 2% more trips, offsetting 120 tonnes of CO2e per year.
- **Result:** 6,000 − 90 − 120 = 5,790 tonnes of CO2e avoided per year, under these assumptions.
- **Lesson:** in this case the operating footprint is small against the avoided emissions, but the result depends entirely on the avoided-emission estimate, which is the hardest number to measure.

> **Example (illustrative):** the numbers above are invented to show the arithmetic. A real assessment would replace each one with measured or verifiable data.

---

## Case Study (illustrative): A Regional Grid Operator

- **Situation:** a regional grid operator with a large share of solar and wind power wants to reduce the gas plant it keeps running as a precaution.
- **Problem:** forecast errors force the operator to hold extra spinning reserve, and most of that reserve is fossil-fuelled.
- **Actions:**
  1. The operator deploys a forecasting model for solar and wind output, trained on historical weather and generation data.
  2. It pairs the forecast with a demand-response programme for flexible industrial loads.
  3. It measures the reserve held before and after deployment, and tracks the emissions of the marginal generation.
- **Result (illustrative):** the operator reduces standby gas running by a meaningful share over one year, and avoids some curtailment of renewable output.
- **Side effects and caveats:** the forecasting model runs in a data centre whose electricity has its own footprint, which the operator counts in its report. The benefit depends on whether the reserve reduction is real, which requires careful measurement against a baseline.
- **Lesson:** an AI system can produce a large benefit in a well-instrumented setting, but the benefit must be measured against a credible baseline and net of the system's own energy use.

---

## Professional Practice

### Measuring before claiming

- **Set the boundary first** — decide whether the assessment covers chips, facility, or lifecycle, and state it.
- **Use a baseline** — compare with what the process did before, not with an idealised alternative.
- **Report both direct and benefit figures** — a benefit claim without the operating footprint is incomplete.

### Choosing where to run AI

- **Time and place** — flexible workloads can move to hours and locations with cleaner electricity.
- **Hardware** — the efficiency of accelerators and servers differs widely, and procurement decisions lock in those differences for years.
- **Model size** — a smaller model that meets the requirement can use a fraction of the energy of a large one.

> **In practice:** many teams ask for a model that is "good enough" rather than "best available", and measure the energy difference as part of the decision. This is one of the simplest ways to reduce a footprint without reducing the value delivered.

### Reporting

- Professionals should report electricity, water and emissions with the method and boundary stated.
- Figures should carry the year, the hardware and whether they were measured, estimated or modelled.
- Claims of climate benefit should state the counterfactual and whether rebound effects were tested.

---

## Open Questions

- **How large is the rebound effect for AI?**
  - It is plausible that efficiency gains increase use, but the size of the effect across markets is not yet measured.
- **How fast will inference overtake training as the dominant energy use?**
  - The answer depends on adoption, model architecture and hardware, and it changes the policy picture.
- **Can per-query figures be verified independently?**
  - Without access to operational data, outside researchers cannot check company-reported values.
- **Will AI's climate benefits materialise at the scale claimed?**
  - Modelling studies are promising, but measured reductions in electricity, emissions and land use are still limited.

---

## Summary

- AI is both a **load** on the energy system and a **tool** for managing it, and the net effect depends on the boundary and the counterfactual.
- Energy use splits into **training** (concentrated, one-off per model version) and **inference** (dispersed, growing with adoption).
- Water use has **onsite** and **offsite** components, and published totals differ with scope and version.
- Company-reported per-query figures are useful but **unverified by independent parties** and specific to one service and one time.
- Projections of data centre electricity demand are **scenario-based**, and their baselines differ between publications.
- Carbon intensity of the supply grid matters as much as the amount of electricity used.
- AI's climate benefits include **forecasting, demand management, renewable integration, materials discovery, monitoring and agriculture**, with modelling-based estimates and limited independent measurement.
- **Rebound effects** can cancel part or all of an efficiency gain, and must be tested rather than assumed away.
- Judging net impact requires a **counterfactual**, a **boundary**, the **displaced emissions** and a **rebound test**.

---

## Self-Check

1. Define net climate impact of AI, and explain why the boundary chosen changes the answer.
2. Distinguish training from inference, and explain why a low training footprint does not guarantee a low product footprint.
3. Why are onsite and offsite water use reported separately, and why does scarcity matter more than volume?
4. Explain why a narrow per-query energy figure cannot be compared directly with a broad one.
5. Describe two reasons why published estimates for the same activity can differ by an order of magnitude.
6. What does a data centre's location-based emissions figure tell you that a market-based figure does not?
7. Summarise what a rebound effect is, and distinguish direct from indirect rebound.
8. A tool cuts energy per task by 50%, but usage doubles. What happens to total energy, and what would you need to know to judge the net effect?
9. Explain why forecasting in a grid can reduce emissions even though the forecasting model itself uses electricity.
10. A sustainability report claims an AI system avoids 10,000 tonnes of emissions a year. What questions would you ask before accepting the claim?
11. Why is the modelling of AI-enabled emissions reductions weaker evidence than a measured reduction at a single site?

### Answer Key

1. Net climate impact is the total change in emissions from building, running and using AI, minus the emissions avoided elsewhere, judged against a counterfactual. The boundary matters because chips-only, facility, lifecycle and system-level figures can differ by large factors, and each answers a different question.
2. Training is a concentrated, one-off cost per model version, while inference repeats with every request. A model trained cheaply but queried billions of times can have a large total footprint in use, so training figures alone understate the product's impact.
3. Onsite water is consumed at the data centre, and offsite water is used to generate the electricity it draws. They are separated because they have different sources and locations. Scarcity matters more than volume because the same litre has different consequences in water-stressed and water-rich regions.
4. A narrow figure counts only active accelerator energy, while a broad figure also counts cooling, overheads and idle capacity. The narrow figure will always be smaller, so comparing them misleads.
5. Different boundaries, different data sources (measured versus assumed), different hardware and grid assumptions, different assumptions about usage, and commercial incentives all contribute.
6. The location-based figure reflects the average carbon intensity of the local grid where electricity is drawn. The market-based figure reflects contracts for specific clean supply. The location-based figure shows the physical emissions of the electricity actually used; the market-based figure shows the accounting claim.
7. A rebound effect is the share of an expected efficiency saving cancelled by increased use or by spending the savings elsewhere. Direct rebound is more use of the same efficient service. Indirect rebound is spending saved time or money on other energy-using activities.
8. Total energy depends on the product of energy per task and number of tasks. Here energy per task halves and tasks double, so total energy is unchanged, ignoring other effects. To judge the net effect you need to know whether the extra tasks would have been done anyway, what the tasks displace, and the energy of the displaced activity.
9. Forecasting lets operators reduce spare fossil-fuelled capacity and integrate more renewable output. The model's electricity use is small compared with the scheduling savings it enables, if the forecast is accurate and the reserve reduction is real.
10. Ask what the boundary is, what the counterfactual is, what data were measured and by whom, whether rebound was tested, which year and hardware the figure describes, and whether an independent party checked it.
11. Modelling depends on assumptions about adoption, counterfactuals and behaviour, which may not hold in practice. A measured reduction at a single site, against a credible baseline, is direct evidence and can be checked.

---

## Glossary

| Term | Meaning |
|---|---|
| Accelerator | A specialised processor, such as a graphics or AI chip, used for model training and inference |
| Carbon intensity | Emissions per unit of electricity generated, which varies by grid and time |
| CO2e | Carbon dioxide equivalent: a measure that combines several greenhouse gases |
| Counterfactual | The situation that would have happened without the AI system, used as the baseline |
| Data centre | A facility housing computing equipment, with power, cooling and networking |
| Embodied emissions | Emissions from manufacturing and building equipment, incurred before use |
| Inference | Running a trained model to produce an output for a request |
| Location-based accounting | Emissions calculated from the average intensity of the local grid |
| Market-based accounting | Emissions adjusted by contracts for specific clean electricity supply |
| Offsite water | Water used to generate the electricity a facility draws |
| Onsite water | Water evaporated or consumed at the facility, mainly in cooling |
| Rebound effect | The share of an efficiency saving cancelled by increased use or spending elsewhere |
| Training | The process of building a model by adjusting its parameters on large datasets |
| Watt-hour | A unit of energy: one watt sustained for one hour |
