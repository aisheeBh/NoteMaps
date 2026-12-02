# L.6. Neuromorphic chips and energy-efficient AI

A data centre that serves a popular AI assistant needs electricity to run its processors, electricity to cool them, and a supply that does not fail during peak demand.

The human brain, which performs a remarkable range of perception, memory and movement, runs on roughly twenty watts. The contrast is one reason engineers have looked to the brain for design ideas. Neuromorphic chips are processors built to resemble neural circuits, in which computation happens where memory is stored and signals are sent only when something changes. Their promise is much greater energy efficiency for some kinds of AI, although the promise is not yet a replacement for mainstream hardware.

> **Definition — Neuromorphic computing:** the design of hardware whose structure and operation are inspired by biological neural systems, often using spiking signals, local memory and parallel activity.

> **Definition — Energy efficiency (for AI):** the amount of useful computation, such as inferences or synaptic operations, delivered per unit of energy consumed.

**Why it matters**

- Electricity has become a constraint on AI growth. The International Energy Agency estimated that data centres used about 415 terawatt-hours in 2024, roughly 1.5 per cent of global electricity use.
- Energy cost also shapes where AI can run: a phone, a hearing aid, a drone or a sensor on a remote pipeline has a limited power budget.
- Neuromorphic designs test whether AI can be done with far less energy, which affects cost, carbon and where intelligence can be placed.

---

## Why Conventional Chips Spend So Much Energy

### The memory and processor are apart

- **Von Neumann architecture:** most computers keep a processor and a memory store separate, and move data between them for every operation.
- **The bottleneck:** much of the energy and time in AI computation goes into moving numbers, such as the weights of a neural network, rather than into arithmetic on them.
- **Large models amplify this:** a model with billions of weights must be read from memory again and again during computation, which is costly even when each operation is cheap.

### The brain works differently

- **Memory and computation are interleaved:** synapses store connection strengths close to where signals are processed.
- **Signals are sparse:** a neuron fires a brief spike only when its input crosses a threshold, so most neurons are quiet at any moment.
- **Communication is local:** neurons mostly connect to nearby partners, which saves energy compared with long wires that carry data across a chip.

**Figure 1.** A conventional design moves data between separate memory and processor, while a neuromorphic design keeps memory and computation together and communicates through sparse spikes.

![Figure 1. Conventional separate memory and processor compared with co-located neurons that communicate by spikes](fig-L6-memory-architecture.svg)

| Attribute | Conventional accelerator | Neuromorphic chip |
|---|---|---|
| Where memory sits | Separate, with data moved for each step | Local to each neuron or core |
| Signalling | Dense, clocked at a fixed rate | Sparse spikes, sent when activity occurs |
| Typical strength | Dense matrix arithmetic at high speed | Low power for sparse, event-driven input |
| Typical limit | Energy spent moving data | Harder to program and train; weaker support for dense models |
| Mature software | Very mature | Early and fragmented |

---

## Spiking Neurons

### How a spiking neuron behaves

- **Integration:** the neuron accumulates input over time, and its internal state leaks away gradually if input stops.
- **Threshold:** when the state crosses a threshold, the neuron emits a spike and resets.
- **Timing:** information can be carried by which neurons spike, how often and when relative to others.
- **Event-driven operation:** hardware does work only when a spike occurs, so idle neurons consume little power.

> **Definition — Spiking neural network:** a network in which units communicate through discrete spikes in time rather than through continuous values at every step.

> **Key point:** the efficiency of spiking hardware depends on sparsity. If most inputs are active all the time, the event-driven advantage largely disappears.

### Why training is harder

- **Discrete spikes are not smooth:** standard training methods rely on small, continuous changes in outputs, which a spike does not provide.
- **Workarounds exist:** researchers use approximations, such as surrogate gradients or converting a trained conventional network into a spiking one, but each has costs in accuracy or in time.
- **Result:** many neuromorphic demonstrations use models that are simpler than the large transformers behind current assistants.

---

## Landmark Systems

### Study card: IBM's TrueNorth (2014)

- **Design:** a chip with 4,096 neurosynaptic cores, developed under a US defence research programme called SyNAPSE.
- **Scale:** 1 million programmable neurons and 256 million programmable synapses.
- **Power:** reported at about 70 milliwatts when running, which the team presented as a large efficiency gain for brain-like computation.
- **Significance:** it showed that a large spiking system could be built on a single chip at low power.
- **Limit:** the programming model was difficult, and many tasks that run well on conventional hardware were hard to map onto it.

### Study card: Intel's Hala Point (2024)

- **Design:** a research system at Sandia National Laboratories built from 1,152 Loihi 2 neuromorphic processors in a six-rack-unit chassis.
- **Scale:** Intel reports 1.15 billion neurons and 128 billion synapses across 140,544 neuromorphic cores.
- **Power:** a maximum of 2,600 watts for the whole system, which includes conventional processors used for supporting tasks. This is a ceiling, not a typical operating figure.
- **Caveats:** the efficiency figures Intel reports for conventional deep networks depend on sparsity and test conditions; Intel calls the system a research prototype rather than a commercial product.

**Figure 2.** Power draw of three reference points in watts, on a logarithmic scale: a single TrueNorth chip at its reported running power, a human brain at its commonly cited power, and Hala Point at its maximum power.

![Figure 2. Power draw in watts on a logarithmic scale for TrueNorth, the human brain and Hala Point](fig-L6-power-scale.svg)

> **Watch out:** comparing a whole research system's power with a single chip's power, or with the human brain's, is a comparison of different units of capability. Neurons, synapses, operations and tasks are not interchangeable, and a neuron count alone does not indicate what the system can do.

---

## Energy Efficiency Across the Stack

### Where the savings come from

- **Algorithms:** pruning, quantisation (using fewer bits per number) and sparse models reduce the arithmetic needed for a result. These benefit conventional hardware too.
- **Hardware:** specialised accelerators, faster memory and better chip packaging reduce energy per operation.
- **Architecture:** neuromorphic designs reduce data movement and idle activity, which is the source of their potential advantage.
- **System design:** cooling, power delivery and the choice of where to compute, such as on the device or in a data centre, affect the total energy used.

### Measuring efficiency honestly

- **Define the task:** a benchmark for image recognition is not a benchmark for language.
- **Count the whole system:** include support processors, cooling and idle power.
- **Report accuracy with energy:** a low-power result that is much less accurate is not an equivalent result.
- **Use the same conditions:** sparsity, batch size and precision all change the comparison.

> **Remember:** energy per useful answer is the figure that matters to a buyer. Peak operations per second and watts on a data sheet are necessary context but not the whole answer.

---

## Where Neuromorphic Hardware Fits

### Strong candidates

- **Sensors that produce events:** event-based cameras and audio sensors output changes rather than full frames, which suits spiking input.
- **Always-on devices:** detecting a wake word or a specific sound with a very small power budget.
- **Robotics and control:** fast responses to sensor changes with low power, especially where latency matters.
- **Research into brain function:** using hardware to test models of neural computation.

### Weak candidates

- **Large language models:** these depend on dense arithmetic and large memories, where conventional accelerators are well developed.
- **Tasks with dense, constant input:** if every input changes every step, the sparsity advantage shrinks.
- **Work requiring mature software tools:** neuromorphic toolchains are still early.

---

## Case study (illustrative): a factory vision system

- **Situation:** a manufacturer wants cameras that detect defects on a fast production line. The cameras are battery-powered and mounted in places where cables are hard to run.
- **Problem:** a conventional camera with a processor needs frequent recharging and produces large amounts of data, most of it showing unchanged scenes.
- **Diagnosis:**
  - Most frames show nothing new, so most of the processing is wasted.
  - Defects appear as changes in a small region of the image.
  - The available neuromorphic event camera reports only changes, which matches the task.
- **Actions:**
  1. The team uses an event-based sensor with a small spiking network to detect unusual activity.
  2. Suspicious events are passed to a conventional processor for a detailed check.
  3. The team compares energy and accuracy with a conventional camera running the same detection.
- **Result (illustrative):** the energy used per hour falls substantially, and detection accuracy is close to the conventional system on the defect types tested. The conventional check remains necessary for the final decision.
- **Side effects:** the team must maintain two software stacks, and training the spiking detector took longer than expected.
- **Lesson:** neuromorphic hardware is most valuable where the data is sparse and the task is well defined; a hybrid design often beats a pure one.

---

## Professional Use

- **Engineers** match hardware to the task, measure energy per correct result and keep conventional fallbacks.
- **Product managers** ask for the power budget, the latency, the accuracy under real conditions and the cost of maintaining the software.
- **Sustainability teams** count the energy of the whole system, including cooling and standby, and track the trend over the product's life.
- **Procurement** asks vendors for independent measurements on their own data, not only for headline figures.

> **In practice:** a credible efficiency claim names the task, the dataset, the accuracy, the power measurement method and the conditions under which it was taken.

---

## Open Questions

- **Can spiking networks reach the accuracy of dense models on large tasks?**
  - Training methods have improved, but the gap on large language models remains large.
- **Will neuromorphic hardware become a mainstream product?**
  - Research systems are advancing; commercial adoption depends on software, standards and a demand that is not yet proven.
- **How much energy will AI as a whole consume?**
  - Estimates depend on the rate of adoption and on efficiency gains, and they vary widely; the IEA's 2025 base case projects data-centre demand roughly doubling by 2030, with a range that is much wider by 2035.
- **Is the brain the right guide?**
  - Biology constrains neurons in ways that may not be useful for silicon, and some efficient designs may have no biological counterpart.

---

## Summary

- **Electricity** is becoming a binding constraint on AI; data centres used about **415 TWh** in 2024, around **1.5 per cent** of global electricity.
- Conventional chips spend much of their energy **moving data** between memory and processors; **neuromorphic** designs keep memory and computation together.
- **Spiking neurons** communicate in sparse events and do work only when they fire; their efficiency depends on sparsity.
- **TrueNorth** (2014) demonstrated a chip with one million neurons at about **70 milliwatts**; **Hala Point** (2024) is a research system with **1.15 billion** neurons and a maximum power of **2,600 watts**.
- The best fits are **event-based sensors**, **always-on devices** and **robotics**; the weakest are **large dense models**.
- Honest comparisons use the same task, count the whole system and report accuracy alongside energy.

---

## Self-Check

1. Define neuromorphic computing and explain how it differs from a conventional accelerator.
2. Why does moving data cost so much energy in AI computation?
3. What is a spiking neuron, and why does sparsity matter for its efficiency?
4. Why is training spiking networks harder than training conventional networks?
5. Compare TrueNorth and Hala Point on neurons and on power, and explain why the comparison must be cautious.
6. Why is the 2,600-watt figure a ceiling rather than a typical power draw?
7. Name three algorithmic methods that reduce energy use on conventional hardware.
8. What makes event-based sensors a good match for neuromorphic chips?
9. Why might a neuromorphic system underperform on a large language model?
10. A vendor claims "a hundred times more efficient than a GPU". What would you ask before accepting the claim?
11. Design a fair energy comparison between two chips for the same vision task.
12. A factory is deciding whether to invest in neuromorphic sensors. What evidence should drive the decision?

### Answer Key

1. Neuromorphic computing designs hardware inspired by neural systems, with spiking signals, local memory and parallel activity. A conventional accelerator keeps memory separate and performs dense arithmetic at a fixed clock.
2. Most of the energy in large models goes into reading and moving weights and activations between memory and processor, which is costly even when each arithmetic step is cheap.
3. A spiking neuron integrates input over time, leaks slowly and emits a brief spike when it crosses a threshold. Sparsity matters because hardware does work mainly when spikes occur; dense activity removes the saving.
4. Spikes are discrete, so the small smooth changes that standard gradient methods use are not available; approximations add cost and can reduce accuracy.
5. TrueNorth had 1 million neurons at about 70 milliwatts in 2014; Hala Point has 1.15 billion neurons with a maximum of 2,600 watts in 2024. Neuron counts and power refer to different systems and tasks, and the research system includes support processors, so the comparison is not like-for-like.
6. It is the maximum power the whole system can draw; typical operation depends on the workload and is usually lower.
7. Pruning, quantisation and sparse models; any two of these, or other valid methods, with a note that they also benefit conventional hardware.
8. They output changes rather than full frames, so the processing matches the sparse, event-driven nature of spiking hardware.
9. Large language models rely on dense arithmetic and large memories, where conventional accelerators are mature and efficient, and where spiking methods are less developed.
10. Ask for the task, dataset, accuracy, measurement method, whether the comparison used the same precision and sparsity, whether the GPU baseline was optimised, and whether the figure includes the whole system.
11. Use the same dataset, the same accuracy target, measured energy at the wall or from the device, the whole system including support hardware, repeated runs with error bars, and disclosure of the software versions and settings used.
12. Measured energy per correct detection on the factory's own footage, the detection accuracy on real defects, the cost and maintenance of two software stacks, the battery and replacement schedule, and a pilot result compared with the existing system.

---

## Glossary

| Term | Meaning |
|---|---|
| Event-driven | Operating only when an input change or spike occurs, which saves energy when activity is sparse. |
| Leaky integrate-and-fire | A simple spiking neuron model in which input accumulates, leaks over time and triggers a spike at a threshold. |
| Neuromorphic | Describing hardware designed to resemble biological neural circuits. |
| Quantisation | Representing numbers with fewer bits to reduce memory and arithmetic energy. |
| Sparsity | The share of units or values that are inactive; high sparsity can reduce computation. |
| Spiking neural network | A network whose units communicate through discrete spikes in time. |
| Von Neumann bottleneck | The limit on speed and energy created by moving data between separate memory and processor. |
| Synapse | A connection between neurons that stores a strength used in signal transmission. |
