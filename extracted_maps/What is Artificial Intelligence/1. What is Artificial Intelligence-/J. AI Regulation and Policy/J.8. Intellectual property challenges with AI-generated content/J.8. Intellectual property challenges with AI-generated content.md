# J.8. Intellectual property challenges with AI-generated content

A short story typed into a chatbot, a logo produced by an image generator, and a song in the manner of a famous singer each raise a different intellectual property question. Who, if anyone, owns the output? Was the material used to train the model taken lawfully? Does the output copy a protected work, or imitate a brand?

Intellectual property law was built on the assumption that creative and inventive acts are performed by people, and that copying is an identifiable act by an identifiable party. Generative systems blur both assumptions. They are trained on very large collections of existing works, they produce outputs in seconds, and they can reproduce or imitate what they have learned. The law is responding unevenly, and several of the central questions are unresolved.

> **Definition — Intellectual property (IP):** legal rights over creations of the mind, including copyright in literary and artistic works, patents for inventions, trademarks for brand identifiers, and rights in confidential information.

> **Definition — Authorship requirement:** the rule that copyright protects only works created by a human, so that a work produced without human creative input is not protected by copyright in that jurisdiction.

**Why it matters**

- **It affects who can claim the output.** A business that relies on unprotected AI outputs may be unable to stop others from copying them.
- **It affects how models are trained.** Whether copying works to train a model needs permission is central to the economics of AI.
- **It affects liability for outputs.** A model that reproduces protected text, images or characters can expose its provider and user to infringement claims.
- **It affects creators.** Writers, artists, musicians and photographers have interests in how their work is used, licensed and compensated.
- **It is being decided in courts now.** Several landmark cases in the United States and United Kingdom have set early limits, and more are pending.

---

## Who owns what an AI produces?

Ownership of AI outputs depends first on whether the output is protected at all. In many jurisdictions copyright requires a human author.

### The authorship requirement in the United States

- **The Copyright Office.** In its report on copyrightability, published in January 2025, the US Copyright Office stated that copyright protects works of human authorship. Prompts alone, in its view, generally do not give the user authorship of the output, because the system determines the expressive details.
- **Human contributions.** Where a person selects, arranges, modifies or substantially edits AI-generated material, the human contribution may be protected, but only the human-authored part, and only where the contribution is creative.
- **The court ruling.** In *Thaler v. Perlmutter*, decided on 18 March 2025, the US Court of Appeals for the D.C. Circuit affirmed that the Copyright Act requires human authorship, so an AI system cannot be named as the author of a work. The court did not decide how much human involvement is enough.
- **Further appeal.** A further petition to the Supreme Court has been filed in the case, and its status should be checked before relying on the outcome.

**Figure 1.** A decision path for asking whether an AI-assisted output is protected by copyright in the United States.

![Figure 1. Decision path for copyright in AI-assisted outputs](fig-J8-authorship.svg)

> **Key point:** In the United States, the question is not whether AI was used but whether a human made creative choices that appear in the final work. Those choices, not the tool, carry the protection.

### Patents and inventorship

- **Inventorship.** Patent systems have so far required a human inventor. In the case concerning the DABUS system, courts in the United Kingdom and the United States held that an AI system cannot be named as inventor under those patent laws.
- **Human contribution.** A human who conceives an invention with AI assistance may still be the inventor, provided they make the inventive contribution.
- **Practical effect.** Companies that rely on AI for discovery must document the human conception of each invention to secure patent protection.

> **Watch out:** The inventorship requirement concerns the legal person who makes the inventive contribution. It does not prevent an invention made with AI from being patented, but it does require evidence of human conception.

---

## Training data: copying, fair use and text and data mining

The largest intellectual property question concerns the material used to train models. Training requires copying works, often at very large scale, and copyright law generally treats copying as an act that needs permission unless an exception applies.

### The United States: fair use

- **The approach.** US law permits some unlicensed uses under the fair use doctrine, which is decided case by case by weighing factors such as the purpose of the use, the nature of the work, the amount used and the effect on the market.
- **Bartz v. Anthropic.** In June 2025 a federal judge ruled that training a model on lawfully acquired books was a fair use, but that building a library from pirated copies was not. The parties then settled the piracy claims for a sum reported as 1.5 billion dollars. The court gave final approval to the settlement in July 2026, and the approved settlement covered about 482,000 books.
- **Why it matters.** The ruling separated the question of training from the question of how the training material was obtained, so the source of data became central to liability.

### The United Kingdom: a decision on secondary infringement

- **Getty Images v. Stability AI.** In November 2025 the High Court of England and Wales largely ruled for the developer. The court held that the model did not store or reproduce copies of Getty's images in a way that amounted to infringement, and that the secondary infringement claim failed. Getty succeeded only on narrow trademark points, where some generated images carried watermarks similar to its marks.
- **Why it matters.** The ruling suggests that a model which does not hold copies of the works may fall outside secondary infringement. It is a first-instance decision and may be appealed.

### The European Union: opt-outs and transparency

- **Text and data mining.** EU copyright law permits text and data mining, which includes the copying needed for analysis, but rights holders can reserve their rights by opting out in an appropriate machine-readable way.
- **General-purpose model duties.** Under the AI Act, providers of general-purpose models must have a policy to respect copyright and the reserved opt-outs, and must publish a sufficiently detailed summary of the content used for training.
- **Practical effect.** A developer who trains in the EU must check for opt-outs, and must document its training sources for transparency.

### Japan and other approaches

- **Japan.** Japan's copyright law permits the use of works for information analysis in many circumstances, which has made it attractive for training. The permission has limits where the use unreasonably prejudices the interests of the copyright owner.
- **Other jurisdictions.** The United Kingdom has consulted on whether to introduce a text and data mining exception with an opt-out, and other countries are considering similar choices.

> **Remember:** The jurisdictions differ on three questions: whether training is permitted without consent, whether rights holders can opt out, and whether developers must disclose their sources.

**Figure 2.** The stages of a training pipeline and the intellectual property questions that arise at each stage.

![Figure 2. Intellectual property questions across the training pipeline](fig-J8-training-chain.svg)

### Comparing the main approaches

| Attribute | United States | European Union | Japan |
|---|---|---|---|
| Basis for training use | Fair use, decided case by case | Text and data mining exception with rights-holder opt-out | Information analysis permission with limits |
| Source of lawful copies | Central to liability, following the piracy ruling | Lawful access is required; opt-outs must be respected | Permission depends on the nature of the use |
| Disclosure duty | Not a general statutory duty | Training content summary for general-purpose models | Not a general statutory duty |
| Current status | Litigation and settlements ongoing | Obligations in force under the AI Act | Settled statute, applied in practice |

> **Watch out:** A permissive training rule does not authorise every output. A model may be lawful to train and still produce an infringing output if it reproduces protected material.

---

## Infringing outputs and imitation

Even where training is lawful, outputs can infringe.

- **Reproduction.** A generated text that reproduces a substantial part of a protected work, or an image that copies a recognisable protected design, may infringe copyright.
- **Characters and style.** Copyright protects expression, not general style or ideas, so imitating a manner of painting is not usually infringing in itself. Reproducing a specific character may be.
- **Voice and likeness.** Some jurisdictions protect a person's voice or likeness through publicity or personality rights, which can apply to synthetic voices and images.
- **Trademarks.** An output that carries a brand's marks, or a watermark resembling a registered mark, may cause confusion, as the Getty case illustrated.

> **Example:** A marketing image generated for a product carries a recognisable watermark of a stock photo agency. The agency's trademark may be infringed even if the underlying image is not a copy of any single photograph.

### Case study (illustrative): a publisher's AI-assisted novel

- **Situation:** a small publisher uses a generative tool to draft a novel. An editor rewrites the plot, chapters and most of the dialogue, and the author selects the final text.
- **Problem:** the publisher wants to register the book and prevent copying of its text. It also wants to know whether the tool's training could expose the book to claims.
- **Diagnosis:**
  1. The protectable human contribution is the editor's and author's creative selection and arrangement, not the raw output.
  2. The publisher must identify which passages were generated and which were written by people.
  3. The tool's terms of service may give the provider rights to outputs or restrict commercial use.
- **Actions:**
  1. The publisher documents each stage of creative work and claims protection only for the human-authored material.
  2. It checks the tool's terms for ownership, indemnity and training practices.
  3. It runs originality checks on the final text against known works to reduce the risk of reproduction.
- **Result:** the registration covers the human contribution, and the publisher can explain its process to a court or registry.
- **Lesson:** protection follows documented human creativity, so records of creative decisions have commercial value.

---

**Worked example (illustrative): checking a generated image for trademark risk**

A design studio has generated a poster for a client. The image shows a bottle, a background pattern and a small logo in one corner that the studio did not design.

1. **List every visible mark.** Note each word, device or logo, including faint watermarks and partial marks at the edges, because a mark need not be complete to cause confusion.
2. **Search the registers.** Check whether any mark is registered or in use in the markets where the poster will appear, and note the goods and services each mark covers.
3. **Compare the goods and the context.** A mark used for a similar product in a similar market is more likely to create confusion than one used for unrelated goods.
4. **Assess likelihood of confusion.** Ask whether a reasonable consumer would believe that the brand owner endorses the poster or that the two businesses are connected.
5. **Remove or replace the element.** If confusion is likely, regenerate the image without the mark, or remove the mark by editing, and check again.
6. **Record the decision.** Keep the search results, the comparison and the final version, so that the studio can show what it checked if a complaint arrives.

> **In practice:** The Getty ruling showed that a generated image can carry a trademark problem even where no copyright infringement is established, so trademark checks belong in the same review as copyright checks.

## Contracts, licences and indemnities

Much of the practical management of AI intellectual property happens through contracts.

- **Licences for training data.** Developers may license content from publishers and collecting societies, which avoids disputes about unlicensed copying.
- **Terms of use.** Providers set rules about who owns outputs, whether outputs can be used commercially, and whether user prompts may be used for training.
- **Indemnities.** Some providers offer to defend customers against infringement claims arising from outputs, subject to conditions.
- **Data governance.** Companies should record the sources of their training data, the licences that cover them, and any opt-outs that apply.

> **In practice:** A procurement team buying a generative tool should ask who owns outputs, whether the provider trains on customer data, what indemnity is offered, and what evidence supports the training data.

---

## Open Questions

- **Should training be licensed or permitted?**
  - Rights holders argue for licensing and compensation; developers argue that training is a transformative use that should be permitted.
- **How much human input is enough for copyright?**
  - The US courts have not defined a threshold, and the answer will depend on the facts of future cases.
- **Who is liable for an infringing output?**
  - Responsibility may fall on the provider, the user, or both, and the answer varies by jurisdiction.
- **Will opt-out systems work at scale?**
  - Machine-readable reservations of rights are still developing, and their recognition across borders is uncertain.
- **Will AI-generated works fall into the public domain?**
  - Works without human authorship may be unprotected, which affects how businesses can use them.

---

## Summary

- **Copyright protects human authorship.** The US Copyright Office and the D.C. Circuit in *Thaler* require human creative contribution.
- **Patents require a human inventor**, so an AI cannot be named as inventor under the patent laws considered by courts so far.
- **Training is the central dispute.** The United States uses fair use, the EU uses an opt-out exception with transparency duties, and Japan permits information analysis.
- **Source of data matters.** The *Bartz* ruling separated lawful training from the use of pirated copies.
- **The UK ruling in Getty** found that the model did not hold infringing copies, though it may be appealed.
- **Outputs can infringe** through reproduction, trademark confusion and personality rights, even where training was lawful.
- **Contracts** govern much of the practical risk, including ownership, indemnity and training practices.

---

## Self-Check

1. Explain why a prompt alone may not give a user copyright in an AI output.
2. What did the D.C. Circuit decide in *Thaler v. Perlmutter*, and what did it leave open?
3. Why is inventorship a separate question from copyright authorship?
4. Describe the court's distinction in *Bartz v. Anthropic* between training and the source of the training material.
5. What did the High Court hold in *Getty Images v. Stability AI*, and why is it still provisional?
6. How do text and data mining rights and opt-outs work in the EU?
7. What transparency duty applies to providers of general-purpose AI models in the EU?
8. Compare the US and EU approaches to training on copyrighted material.
9. Give two examples of how an AI output can infringe even where training was lawful.
10. Why can an AI output carry a trademark problem even if the image is not a copy of any single work?
11. An editor substantially rewrites an AI-drafted chapter. What protection might the rewritten material have?
12. A company wants to buy a generative tool. List the contract terms it should examine.
13. Evaluate the argument that training on publicly available works should be free of charge.

### Answer Key

1. A prompt typically gives instructions to the system, and the system determines the expressive details of the output. In the US view, the user does not therefore become the author of the output simply by prompting.
2. The court affirmed that the Copyright Act requires human authorship, so an AI system cannot be named as the author of a work. It did not decide how much human involvement is enough for protection.
3. Copyright concerns works of authorship, and patent law concerns inventions. Patent systems so far require a human inventor, so an invention made with AI must have a human who makes the inventive contribution. Each regime applies its own test.
4. The court held that training on lawfully acquired books was a fair use, but that building a library from pirated copies was not. Liability therefore depended on how the material was obtained as well as on the use made of it.
5. The court held that the model did not store or reproduce copies of the images in a way that amounted to infringement, so the secondary infringement claim failed. Getty succeeded only on narrow trademark points. The ruling is first-instance and may be appealed, so it remains provisional.
6. EU law permits text and data mining, but rights holders can reserve their rights through an appropriate machine-readable opt-out, and developers must respect those reservations.
7. Providers must have a policy to respect copyright and the reserved opt-outs, and must publish a sufficiently detailed summary of the content used for training.
8. The US relies on case-by-case fair use, with the source of data central to liability after the Bartz ruling. The EU uses an exception with rights-holder opt-outs, plus transparency duties for general-purpose models.
9. An output may reproduce a substantial part of a protected text or a recognisable protected design. It may also carry a watermark resembling a registered trademark, or imitate a person's voice or likeness in a way that breaches personality rights.
10. A trademark protects brand identifiers. A generated image may show a mark, or a watermark resembling one, that causes consumers to believe there is a connection with the brand owner, even if the picture is not copied from a particular photograph.
11. The human editor's creative selection, arrangement and substantial rewriting may be protected, but only the human-authored material. The protection does not extend to the AI-generated text that remains unchanged, so the publisher should document which parts were human.
12. Ownership of outputs, permitted commercial use, whether the provider trains on customer data, indemnity against infringement claims and its conditions, data source and licence documentation, and any restrictions on use.
13. The argument has force where it reflects the value creators lose from unlicensed use. The counter-argument is that training may be transformative and that licensing every work at scale may be impractical. A balanced answer would examine whether opt-outs, licensing markets or statutory remuneration can address both concerns.

---

## Glossary

| Term | Meaning |
|---|---|
| Authorship requirement | The rule that copyright protects only works created by a human. |
| Fair use | A US doctrine that permits some unlicensed uses, decided case by case. |
| Inventorship | The legal identification of the person who makes the inventive contribution to a patent. |
| Opt-out | A reservation of rights by a rights holder, which excludes text and data mining of the work where the law allows it. |
| Secondary infringement | Liability for dealing with or using an infringing copy, rather than for copying directly. |
| Text and data mining | Automated analysis of texts and data, which in the EU is permitted subject to rights reservations. |
