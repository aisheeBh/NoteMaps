# K.10. AI cultural impact: art, music, and creativity

A painter sketches a composition, a songwriter hums a melody into a phone, and a novelist drafts a chapter at midnight. Each of these acts now has a machine nearby that can produce a finished image, a backing track or a page of prose in seconds. The question for culture is no longer only whether such output is good. It is what happens to the practices, markets, audiences and meanings that art, music and writing depend on when making things becomes cheap and abundant.

> **Definition — Cultural impact of AI:** the change that generative systems cause in how creative works are made, valued, distributed, consumed and understood, including the effects on the people who make them and the traditions they belong to.

**Why it matters**

- Creative work is one of the most visible places where AI meets everyday life, so its cultural effects are noticed quickly and argued about intensely.
- The effects are not only economic. They change what counts as a skill, who gets to call themselves an artist, what audiences trust, and which styles become common.
- Creative fields have absorbed earlier technologies before, which gives a useful but imperfect guide to what may happen next.
- The effects are uneven. Some creators gain new tools and audiences, while others face lower prices, thinner commissions and a flood of near-identical work.

---

## Creativity Before the Machine

Before judging what AI does to creativity, it helps to be precise about what creativity is. Researchers in psychology and the arts usually describe it as the production of work that is both **novel** and **useful** or **valuable** for a purpose. A joke, a building, a melody and a sales pitch can all meet that test. The definition is simple, but the two criteria pull in different directions, and that tension drives most of the arguments about AI.

### Novelty and value

- **Novelty** is the degree to which a work departs from what already exists, in its form, content or combination of elements.
  - *e.g.* a sonnet with an unexpected rhyme scheme is more novel than a sonnet that follows the usual pattern.
- **Value** is whether the work does something useful or meaningful, such as conveying a feeling, solving a design problem or pleasing an audience.
  - *e.g.* a sculpture can be wildly unusual and still fail to communicate anything to a viewer.
- A work that is novel but worthless is an oddity. A work that is valuable but wholly familiar is a competent repetition. Creative excellence usually combines both.

> **Key point:** creativity is judged at two levels, the individual work and the wider body of work across many makers. Much of the current debate turns on the distance between the two.

### Creativity as a process

- Psychologists often describe creative work as a cycle of preparation, incubation, insight and verification.
  - Preparation is the immersion in materials and techniques that gives a maker something to combine.
  - Incubation is a period in which ideas recombine without deliberate effort, which is one reason people report sudden insights while walking or showering.
  - Verification is the critical testing of an idea against the goal, often through repeated revision.
- Generative AI intervenes at several of these stages at once. It can supply preparation by summarising a field, provide candidate ideas that stand in for incubation, and offer rapid variants that accelerate verification.
- The cultural question is which stages the human maker still owns, and whether the choices made at those stages still express a personal point of view.

### Expertise and the creative self

- Creative expertise is built over years of practice, and it includes a sense of what to reject as much as what to make.
- Many artists describe their development in terms of an emerging voice: a recognisable set of choices that accumulates through repeated decisions.
- Because the voice is formed by deciding, a tool that makes the decisions for the maker threatens the process by which the voice develops, even when the output looks finished.

> **Watch out:** the claim that creativity is "uniquely human" is a contested position, not an established fact. Some researchers argue that machines can exhibit creative behaviour by the novelty-and-value definition, while others argue that the process of meaning-making is what matters and that it remains human. The evidence can support either view; the choice between them is partly philosophical.

---

## A History of Tools That Changed Art

Each major change in how art is made has provoked the same questions: is this real art, who is the author, and what happens to the people who used to do the work by hand. Looking at earlier cases shows both the patterns and the limits of comparison.

**Figure 1.** Three earlier tool changes in art and music, each of which expanded forms and reopened disputes, and the generative change that followed.

![Figure 1. Three earlier tool changes in art and music, each of which expanded forms and reopened disputes, and the generative change that followed](fig-K10-tool-history.svg)

### Photography

- Photography was announced to the public in 1839 and quickly became a commercial tool for portraits and landscapes.
- Painters at the time worried that the camera would make their skills redundant. Some did lose commercial portrait work, but the medium also prompted painters to move towards impression, colour and gesture, areas where a lens could not follow.
- The lasting effect was a change in what painting was for, rather than its disappearance.

### Synthesisers and electronic music

- Voltage-controlled synthesisers, developed in the 1960s, let composers generate sounds that no acoustic instrument could produce.
- Critics argued that electronic music lacked emotional depth, and some listeners still hear that as a difference in kind. Within a generation, synthesisers became central to pop, film scoring and experimental music.
- The new tool did not replace composers. It changed the sound palette and created new roles, such as the sound designer and the producer as creative author.

### Digital sampling and recording

- The first commercial sampling workstations appeared in the late 1970s, and affordable digital samplers spread through the 1980s.
- Sampling allowed artists to take fragments of recorded music and build new works from them. It produced some of the most celebrated genres of the late twentieth century, and it also provoked fierce disputes over credit, licensing and ownership.
- The lesson is that a tool can open new forms of creativity while simultaneously forcing the legal and social systems around art to renegotiate who owns and is credited for what.

> **Key point:** the history suggests that new tools usually expand the available forms and reshape the roles of makers, but they also create disputes over credit and value that take years to resolve.

### Why the comparison is imperfect

- Earlier tools were controlled by the maker, who decided what to play, frame or sample.
- Generative systems can produce complete outputs from short prompts, and they learn from large collections of existing work. That makes the questions of authorship, consent and influence sharper than in earlier cases.
- The scale and speed are also different. A camera or synthesiser was limited by one person's time. A generative system can produce thousands of images or tracks in the time a human artist spends on one.

---

## How Generative Systems Make Images, Music and Text

A working understanding of the technology explains many of the cultural effects. The details differ by medium, but the common core is statistical.

### The core mechanism

- Generative models are trained on very large collections of examples, such as images with captions, audio recordings, or text.
- During training, the model adjusts millions or billions of numerical parameters so that its outputs better match the patterns in the examples.
- When prompted, the model produces the most probable continuation of a pattern, sampling from a distribution rather than retrieving a stored item.
- The output is therefore new in the sense that it is not an exact copy, but it is shaped by the statistical regularities of the training data.

### Images

- Image models learn relationships between visual features and descriptive words, and then generate images from noise or from a partial image, guided by a text prompt.
- Their characteristic strength is fluency: smooth surfaces, polished lighting and familiar compositions. Their characteristic weakness is that they tend to converge on the most common styles present in the training set unless the user pushes against that tendency.

### Music

- Music models generate audio waveforms or symbolic representations of notes, often conditioned on a text description of genre, mood or instrumentation.
- Their output can sound convincing at the level of texture and genre conventions, which is why they have been used for background music, jingles and tracks uploaded to streaming services.
- Their weaknesses appear in structure over long durations, in the intentional use of silence and surprise, and in the coherence of a piece that is meant to develop a theme.

### Text

- Language models generate prose one token at a time, choosing likely continuations.
- They produce fluent, competent writing quickly. Their outputs often share a recognisable register, with balanced sentences, predictable transitions and conventional imagery, which is one reason that readers and editors have begun to notice a common "AI style".

> **Watch out:** "AI style" is a loose description rather than a precise measured property. Stylistic similarity depends on the prompt, the model, the editing applied afterwards and the kind of writing involved. Claims that all AI output looks alike are stronger than the evidence supports.

---

## The Homogenising Effect

One of the most important findings about creativity and AI is that the output of individuals may improve while the variety across many people declines. Researchers call this a **homogenising effect**.

> **Definition — Homogenising effect:** a reduction in the diversity of creative outputs across a group, even when each individual's output is judged to be better, because many people draw on the same underlying model and converge on similar choices.

### The study of short stories

- A study published in 2024 in *Science Advances* by Anil Doshi and Oliver Hauser examined whether generative AI could help people write short stories.
- The participants were nearly 300 non-professional writers. Some received a single AI-generated idea to use, while others could choose from several AI ideas. A control group wrote without AI.
- **Individual result:** stories written with access to AI ideas were rated as more creative, better written and more enjoyable. The gains were largest for the writers who started out weaker.
- **Collective result:** the AI-assisted stories were more similar to one another than the human-only stories. Across the group, the set of novel content shrank.
- The authors described the pattern as a social dilemma, in which each writer gains while the shared pool of ideas loses variety.

> **Study card — Doshi and Hauser (2024):**
>
> - **Design:** a controlled experiment in which non-professional writers produced short stories with or without AI-generated ideas.
> - **Result:** AI assistance raised individual ratings of creativity and quality, and it reduced the diversity of the resulting stories as a group.
> - **Conclusion:** individual benefit and collective diversity can move in opposite directions, so evaluating a tool only by its effect on one user can mislead.

**Figure 2.** Individual ratings rise with AI assistance while the group's range of stories narrows. The figure is schematic and does not show measured values.

![Figure 2. Individual ratings rise with AI assistance while the group's range of stories narrows](fig-K10-individual-collective.svg)

### Later evidence and its limits

- A 2026 pre-registered randomised trial of short-story writing, reported as an arXiv preprint, compared writers who used an AI model in different ways. When AI generated full drafts, the stories were strikingly similar. When people edited and co-created with the AI, the diversity of the stories increased substantially. Over the course of interaction, participants also moved away from the AI's initial suggestions, recovering much, though not all, of the diversity that the suggestions had suppressed.
- A meta-analysis published in 2026 pooled 19 studies and reported a small but statistically significant homogenising effect associated with AI use. The effect was stronger for tasks that constrained the range of possible ideas.
- A competing line of research reports that longitudinal writing data show more varied patterns than the homogenisation hypothesis predicts. The field has not settled the size of the effect across domains.

> **Key point:** the homogenising effect depends on how the tool is used. Full AI drafts pull outputs together; editing, rejecting suggestions and co-creating restores variety. The lesson for practice is about workflow, not only about the technology.

**Figure 3.** How the degree of human control over a creative workflow relates to the diversity of the output across a group. The arrangement shows reported patterns and is not drawn to scale.

![Figure 3. How the degree of human control over a creative workflow relates to the diversity of the output across a group](fig-K10-involvement-spectrum.svg)

### Why homogenisation happens

- A model that generates the most probable continuation favours common patterns, so repeated use produces similar outputs.
- Many people using the same tool, with similar prompts, draw from the same narrow region of possible outputs.
- Creative choices that once came from personal experience and idiosyncratic memory are replaced, in part, by the statistical centre of the training data.

### A worked example (illustrative)

Suppose a music platform has one hundred thousand new tracks in a week, and imagine that each track is a variation drawn from a small set of popular model presets. Even if each track is competently made, the platform's catalogue has far less variety than the same number of tracks produced by a hundred thousand independent composers. The number of tracks does not measure cultural richness; the number of distinct choices does.

> **Watch out:** a large number of outputs is not the same as a large amount of diversity. A flood of similar material can make it harder for distinctive work to be found, even when the total volume rises.

---

## The Flood of Output on Platforms

The homogenising effect operates alongside a second change: the sheer volume of creative material now reaching platforms.

### Music streaming

- Streaming services have reported rising shares of AI-generated tracks among new uploads. Deezer's own announcements, as reported in the trade press, show the share of daily uploads rising from about ten per cent in early 2025 to over a third by late 2025, with later reports higher still.
- The same company has said that AI-generated tracks make up a much smaller share of actual streams, about half a per cent, and that a large proportion of streams for fully AI-generated tracks were fraudulent.
- Upload share and listening share are different measures. A track that is never heard affects the platform's storage and recommendation systems, but it has little direct effect on listeners.

### Text and images

- Publishing platforms and image sites have faced floods of machine-generated submissions, and some have restricted submissions or required disclosure.
- Editors and curators face a practical problem: the cost of screening rises with the volume of submissions, even when most of them are low-value.

> **In practice:** a platform that wants to protect discovery typically combines three measures: disclosure rules for AI-made content, detection or provenance signals, and ranking systems that reward listening, reading or viewing rather than upload volume.

---

## Authorship, Authenticity and the AI Label

Audiences do not evaluate art only by looking at or hearing it. They bring expectations about who made it, why and with what effort. Labels shape those expectations.

### The label effect

- Several experiments have found that telling people a work was made by AI lowers their ratings of it, even when the work itself is identical to one labelled as human-made.
- A 2023 report in *Scientific Reports* by Horton, White and Iyengar used several experiments with several thousand participants. Art tagged as AI-made was rated lower on a range of dimensions, although most participants said the AI-labelled works were largely indistinguishable from human-made ones.
- A 2023 study in *Computers in Human Behavior* by Millet and colleagues reported a negative bias against AI-made paintings and music. A painting labelled as AI-made was reported to evoke less awe, and the effect was stronger among people who believed creativity to be uniquely human.
- Other studies have reported similar patterns with different materials and designs, and at least one has found the bias weakens when people judge works on objective criteria rather than subjective artistic merit.

> **Study card — Horton, White and Iyengar (2023):**
>
> - **Design:** several online experiments in which participants viewed artworks presented with different authorship labels.
> - **Result:** AI-labelled works were rated lower, even though participants often could not tell the difference in the works themselves.
> - **Conclusion:** part of the value of art lies in its attributed origin, and the label itself changes the judgement.

> **Watch out:** most of these studies rely on online samples, often from Western countries, and many use the same design in which the artwork stays fixed and only the label changes. The effect is well replicated in this design, but its size in real markets, where people choose what to buy, is much less clear.

### Authenticity and provenance

- Authenticity in art has traditionally rested on a chain of attribution: a known maker, a dated object, a record of ownership and sometimes a signature.
- Generative tools weaken that chain, because the object can be produced without a single identifiable maker's hand and because copies are cheap.
- Provenance systems attempt to restore the chain by recording how a work was made, who edited it and which tools were used. They help, but they depend on voluntary disclosure and on tools that cooperate with recording.

### Disclosure and trust

- A disclosure label can protect audiences from being misled, but it can also reduce the value of a work for reasons unrelated to its quality.
- The "liar's dividend" in media is relevant here too: when AI is widely associated with fakery, genuine human work may be doubted.

---

## Art Markets, Creative Labour and Income

The cultural questions cannot be separated from the economic ones. Creative work is often precarious, and any change in how it is produced affects the people who depend on it.

### What the surveys show

- Surveys of creative workers have reported a mix of experiences, with differences across countries, professions and survey methods.
- A 2024 survey of about 800 members of a British writers' organisation reported that roughly a quarter of illustrators said they had already lost work because of generative AI.
- A large 2024 survey in Japan, conducted by a freelancers' organisation with a sample of nearly 25,000 respondents across creative and other freelance fields, reported that about 12 per cent of manga artists, illustrators and other creators had seen their incomes fall in the past year because of generative AI.
- These surveys differ in sample, question wording and definitions of loss, and self-reports can overstate or understate the effect. They should be read as evidence of pressure, not as precise measures of the market.

> **Watch out:** a survey that reports work lost to AI does not establish cause. Demand for illustration and writing has been changing for other reasons too, including platform changes and the economy, so careful studies try to separate the effects.

### Where the pressure falls

- **Commissioned, low-cost work** is most exposed, because clients can use generated images or text for routine tasks such as stock images, product descriptions and background music.
- **Specialised, personal and high-status work** is less directly affected, because clients often pay for an individual's voice, reputation or relationship.
- **Early-career creators** may face the greatest risk, because routine commissions are often how they learn their craft and build a portfolio.

### The economics of attention

- In markets where attention is scarce, a flood of cheap output lowers the price of ordinary creative work while raising the value of recognised names and trusted curators.
- The result can be a polarised market: a small number of well-known creators with strong brands, and a large group of creators competing on price.

> **Key point:** AI changes the economics of creative labour most sharply in the middle and lower tiers of routine commissions, while the value of distinctive identity may rise.

---

## What Practitioners Actually Do

Much public discussion pictures AI as either a replacement for artists or a passing fad. Working creators describe something more varied.

### Uses in professional practice

- **Ideation and reference:** creators use models to generate rough options, mood boards or variations that they then develop by hand.
- **Drafting and prototyping:** designers and writers use generated drafts as a starting point to reject, reshape or contrast with their own work.
- **Production support:** musicians and illustrators use AI tools for stem separation, colour adjustment, cleaning up audio or automating repetitive tasks.
- **Accessibility and translation:** some creators use tools to produce captions, alternative text or translations, which widens who can take part in creative culture.

> **In practice:** the most productive workflows tend to keep the maker in control of the decisions that define the work. The tool proposes; the person selects, rejects, edits and integrates. This is the same pattern that the homogenising studies associate with greater diversity.

### Keeping authorship meaningful

- Professionals often separate the generation of material from the making of a work, keeping records of their own sketches, drafts and choices.
- Some reserve the right to disclose tool use and to decline commissions where clients want an output that replaces their voice.
- These practices protect the craft and the audience's trust, though they also add time, which affects cost.

### The creative economy beyond the individual

- Galleries, publishers, record labels and studios set many of the norms that govern what counts as acceptable use, how credit is given and how disclosure works.
- Their decisions shape incentives for the whole field, which is why cultural institutions have become active participants in these debates.

---

## Cultural Heritage and Museums

Museums and archives face the cultural impact of AI from a different angle: they preserve the past and interpret it, and they must now decide how to handle machine-generated images, reconstructions and attributions.

### Uses in heritage work

- AI can help catalogue large collections, transcribe handwritten archives, read damaged inscriptions and restore faded images.
- Reconstructions, such as filling gaps in damaged frescoes or imagining lost parts of a building, can be useful for learning, but they can also present speculation as fact.

### Risks of interpretation

- A generated reconstruction can look as authoritative as a documented one, which makes the distinction between evidence and inference harder for visitors to see.
- Attribution tools can suggest the maker or period of an object on the basis of statistical resemblance, and an error can enter the record and spread.
- Heritage bodies therefore tend to require clear labelling of any generated or reconstructed material, and to keep the documentary record separate from interpretation.

> **Watch out:** a convincing reconstruction is not evidence that the reconstructed object existed in that form. Clear labelling is a core professional duty in heritage work, not a cosmetic choice.

---

## Creative Quality and the Evidence on Originality

Whether AI-assisted work is better or worse depends on what is measured. Researchers have studied creative quality through ratings, expert judgement, originality measures and audience response. The findings are mixed and sensitive to design.

### Ratings of quality

- In experiments with non-professional participants, AI assistance often raises ratings of writing and ideas, especially where baseline skill is lower.
- Expert judges may respond differently, and they often value distinctive voice and risk, which tend to be underrepresented in model output.

### Originality and novelty

- Individual novelty can rise when people are exposed to new ideas, but group diversity can fall when everyone draws on similar sources.
- The distinction matters because a culture is sustained by the variety of its work, not only by the quality of individual pieces.

> **Study card — Creative quality and collective diversity (summary of the evidence):**
>
> - **Design:** a mixture of controlled experiments, reviews and surveys across writing, images and music.
> - **Result:** individual ratings often improve with AI assistance; group-level diversity often falls when full drafts are generated; diversity recovers when people edit and co-create.
> - **Conclusion:** a tool's cultural effect depends on the pattern of use across many makers, not only on the quality of a single output.

### Limits of the evidence

- Many experiments use short tasks with non-professional participants, which do not reflect the long, iterative work of professional artists.
- The field is moving quickly, and results from one model generation may not hold for the next.
- Measures of novelty and diversity depend on the choice of comparison set, which the researchers must define.

> **Watch out:** a single score cannot capture creative value. Treat claims that a tool "makes work more creative" with caution unless the study states what was measured, for whom and against which comparison.

---

## Audience Reception and Taste

Audiences respond to art in ways that mix the work, its context and the beliefs they hold about its origin. These responses affect which works succeed.

- **Expectation:** when people expect a work to be human-made, they often read it as expressing intention and effort.
- **Reading the work:** when people know a work is machine-generated, they may read it as a demonstration of technique rather than an expression of a person.
- **Familiarity:** repeated exposure to similar outputs can make people more comfortable with them, even while they claim to value originality.

These effects interact. A listener who loves a song may feel differently on learning that an AI tool produced its melody, and a reader who enjoys a story may judge it differently once told of its origin. The response is not fixed, and it is shaped by communication, context and the listener's own view of creativity.

> **Key point:** audiences judge art partly by their beliefs about its maker. A tool that changes those beliefs changes the value of the work, even when the work does not change.

---

## Open Questions

- **Will homogenisation become a lasting feature of creative culture?**
  - Current evidence is mixed. It depends on whether editing and co-creation become common and whether models become more varied.
- **Can the value of human authorship be sustained when the cost of imitation falls?**
  - Labels and provenance systems are early attempts, and their long-term effect on trust is unknown.
- **How will the next generation of creators learn their craft?**
  - If routine commissions shrink, the path to expertise may change in ways that are not yet measured.
- **Who should benefit from AI-generated creative output?**
  - Questions of consent, licensing and compensation are central, but they are mainly legal and ethical questions and are touched on only briefly here.

---

## Summary

- **Creativity** is judged by **novelty** and **value**, and the judgement operates at the level of the individual work and the wider body of work.
- Earlier tools such as **photography**, **synthesisers** and **digital sampling** reshaped art, markets and authorship, but generative systems differ in scale, speed and the source of their training material.
- Generative models produce **statistically probable** outputs from learned patterns, which favours common styles unless users push against them.
- The **homogenising effect** can raise individual ratings while lowering diversity across a group; **editing and co-creation** tend to restore variety.
- A **label** that says a work is AI-made often lowers its ratings, even when the work is identical to a human-made one.
- **Platform floods** of cheap output change discovery and attention, and survey evidence suggests **pressure on routine creative commissions**, while the causal picture is still being studied.
- Professionals use AI for **ideation, drafting and production support**, and keep authorship meaningful by retaining the decisions that define a work.
- **Heritage institutions** must label generated reconstructions clearly, because a convincing image is not evidence.

---

## Self-Check

1. Define creativity in terms of novelty and value. Why does the definition leave room for disagreement about AI?
2. Describe the four stages of creative work in the process model. Which stages does generative AI intervene in most directly?
3. What did Doshi and Hauser (2024) find about individual ratings and about the diversity of stories as a group?
4. Explain why a study can show that individual creativity improves while collective diversity falls. Give an example from a different domain.
5. What did the 2026 short-story trial find about full AI drafts compared with editing and co-creation?
6. How does the AI-label effect work, and why do researchers say the effect may depend on the design of the study?
7. Compare the historical cases of photography, synthesisers and digital sampling. What do they suggest about the future of creative work?
8. Why is a large number of uploads not the same as a large amount of cultural diversity? Use the worked example in your answer.
9. Why are survey results about lost creative work hard to interpret as causal evidence?
10. Explain why heritage institutions treat AI reconstructions differently from documented evidence.
11. A gallery wants to show AI-assisted work without misleading visitors. Describe two practical measures and the trade-off each involves.
12. Critically evaluate the claim that AI "makes art more creative". What would a rigorous study need to measure?

### Answer Key

1. Creativity is the production of work that is novel and valuable or useful for a purpose. The two criteria can conflict, and people weigh them differently. AI disputes arise because some observers count a fluent, novel-looking output as creative, while others require the work to express a human intention and voice. The definition allows both views, so the disagreement is partly about what should count.
2. The process model has preparation, incubation, insight and verification. Generative AI most directly intervenes in preparation (summarising a field), in the supply of candidate ideas that stand in for incubation and insight, and in rapid variants that speed verification.
3. Individual ratings of creativity, writing quality and enjoyment rose with AI assistance, with the largest gains for weaker writers. As a group, the AI-assisted stories were more similar to each other, so the set of novel content shrank.
4. The individual and the group are measured differently. A single writer who gets a strong idea improves, but if many writers draw on the same source, their outputs converge. A parallel from another domain is a city in which many architects use the same design template: each building may be better, but the skyline becomes uniform.
5. Full AI drafts produced stories that were strikingly similar to one another. When participants edited and co-created, diversity increased substantially, and participants moved away from initial AI suggestions, recovering much of the diversity they had lost.
6. Labelling a work as AI-made tends to lower its ratings, even when the work is identical to a human-made one. Researchers caution that many studies use online samples and a fixed design in which only the label changes, so the size of the effect in real purchase decisions is less certain.
7. Each earlier tool changed what artists could do and forced a renegotiation of roles, credit and ownership, but the disruption unfolded over years. The comparison suggests that generative tools may expand forms and create new roles while also producing disputes, though generative systems differ in scale, speed and training material, so the analogy is imperfect.
8. Cultural diversity depends on the number of distinct choices, not on the number of items. A large volume of similar items can make distinctive work harder to find. In the illustrative example, a catalogue of a hundred thousand variations from a few presets has far less variety than the same number of independent compositions.
9. Surveys often differ in sample, wording and definition of loss, and self-reports can overstate or understate an effect. Demand for creative work also changes for other reasons, so a report of lost work does not establish that AI caused it. Careful studies try to separate those influences.
10. A reconstruction can look authoritative while being speculative. Heritage bodies therefore require clear labelling and keep the documentary record separate from interpretation, because a convincing image is not evidence that the object existed in that form.
11. Two measures are clear disclosure labels at the point of display and provenance records that document how a work was made. The trade-off is that labels can reduce the perceived value of a work for reasons unrelated to its quality, and provenance records add time and cost and depend on voluntary cooperation.
12. The claim needs to say what was measured, for whom and against which comparison. A rigorous study would use independent expert ratings, measure novelty and diversity across a group of makers rather than one work, use realistic creative tasks by professionals and report the pattern of use, such as full drafts versus co-creation.

---

## Glossary

| Term | Meaning |
|---|---|
| AI label effect | The tendency for people to rate a work lower when told it was made by AI, even when it is identical to a human-made work. |
| Co-creation | A workflow in which a person and an AI tool shape a work through repeated exchanges, with the person making the key decisions. |
| Homogenising effect | A reduction in the diversity of creative outputs across a group, even when individual outputs are judged better. |
| Novelty | The degree to which a creative work departs from what already exists. |
| Provenance | A record of how a work was made, edited and by whom, used to establish its origin. |
| Statistical sampling (in generation) | Producing an output by choosing from a probability distribution learned from training data, rather than retrieving a stored item. |
| Value (in creativity) | Whether a work is useful, meaningful or effective for its purpose. |
