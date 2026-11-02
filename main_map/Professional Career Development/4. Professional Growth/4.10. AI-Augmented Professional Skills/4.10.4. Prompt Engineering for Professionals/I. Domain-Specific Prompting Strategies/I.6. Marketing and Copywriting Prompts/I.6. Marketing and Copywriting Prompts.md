# I.6. Marketing and Copywriting Prompts

A copywriter asks a model for twenty subject lines for a seasonal sale. The list arrives quickly and reads well, but most of the lines use the same two ideas and the same phrase, "don't miss out". One line describes the product as "clinically proven to last", a claim nobody on the team can support. The request was reasonable. The brief was not. It named a product and a discount, but said nothing about who the customers are, what the company can prove or which words the brand avoids.

Marketing copy is written to persuade, and it must do so inside rules on honesty, on evidence and on what counts as an endorsement. Marketing prompting is the discipline of stating the audience, the offer, the proof, the voice and the limits in the prompt, testing the copy against outcomes that matter, and checking every claim before it reaches the public.

> **Definition — Marketing prompt:** a specification that gives a model the audience, the offer, the evidence available for each claim, the brand voice and the constraints on wording, so that the copy it produces can be tested for effect and checked for accuracy before publication.

**Why it matters**

- Copy is judged by what it does to a reader, and by whether it is true. Fluent copy can fail both tests.
- Models write quickly and in volume, which makes it easy to publish claims that no one checked.
- Variation is a commercial asset in testing and a risk in creative work. A model that proposes the same idea many times wastes budget even when every line is well written.
- Regulators in many markets treat unsupported claims and fake endorsements as breaches. The duty falls on the business that publishes the copy, not on the tool that drafted it.

---

## What a Marketing Brief Must Contain

### Audience, need and the single message

- The **audience** is a specific group of people with a need, not a general population.
  - *e.g.* "first-time buyers of outdoor equipment who are planning a multi-day walk" is more useful than "outdoor enthusiasts".
- The **need** is the problem the reader is trying to solve, stated in their words where possible.
- The **single message** is the one thing the copy must make the reader understand or do. A brief with three messages produces copy that makes none of them clearly.

> **Key point:** a model cannot choose the audience for the business. If the brief does not name one, the output will address the most typical reader, who may be nobody the campaign is for.

### Offer, price and conditions

- Copy must state the offer exactly as it is available: price, dates, eligibility, exclusions and what the customer must do.
- Conditions that are stated in small print in the real offer must appear in the brief, or the copy will make promises the terms do not support.
- Ask the model to reproduce numbers and dates from the supplied text, not to restate them from memory.

### Proof and the claims it can support

- The brief should list each claim the copy may make, with the evidence for it: a test report, a survey with its method, a certification, a customer's documented result or a plain fact about the product.
- Claims without evidence must be listed separately as **not permitted**, so that the model is told where the boundary lies.
- A subjective claim, such as "a favourite for weekend hikes", is different from an objective one, such as "waterproof to a stated depth". Each needs different proof, discussed below.

### Voice as a specification

- Brand voice is a set of decisions about register, rhythm, vocabulary and what the brand will not say.
- A voice stated only as adjectives ("friendly, bold, premium") produces copy that is friendly, bold and premium in the most generic way.
- A stronger specification gives:
  - two or three approved examples of existing copy that the team judges on-brand;
  - a list of words and phrases the brand avoids, with reasons;
  - the reading level and sentence length the audience expects;
  - the forms of address the brand uses, and those it does not.

**Figure 1.** The parts of a marketing brief, in the order in which the decisions are made.

![Figure 1. The parts of a marketing brief, in the order in which the decisions are made](fig-I6-brief-layers.svg)

### Worked example (illustrative): the same request with and without a brief

- **Weak prompt:** "Write twenty subject lines for our summer sale."
  - Output: lines built on urgency and superlatives, several promising "the best prices ever", none linked to a product or an audience.
- **Specified prompt:**
  1. Audience: existing customers who bought a rucksack in the last two years and have not returned in six months.
  2. Offer: 20 per cent off waterproof jackets from the summer range, valid to a stated date, excluding clearance items.
  3. Single message: the jacket they already need for autumn walks is on offer now.
  4. Permitted claims: "waterproof to the rating printed on the label"; no comparative claims about competitors.
  5. Voice: plain, warm, second person; no exclamation marks; no words from the banned list.
  6. Output: twenty subject lines, each under 45 characters, grouped by strategy (the offer, the season, the customer's previous purchase), with one line per strategy marked as the strongest and the reason given.
- **Result:** the second prompt yields lines that a marketer can compare, check and test, rather than a pool of interchangeable phrases.
- **Conclusion:** the improvement came from defining the audience and the permitted claims, not from a more persuasive instruction.

---

## Voice Without Drift

### Examples that show the voice

- Examples work better than adjectives, provided they are typical of the brand and not of the best campaign the brand ever ran.
- Include a negative example where useful, labelled as a failure, so that the model learns what to avoid.
- Over a long campaign, outputs tend to drift towards the model's habitual style. Re-check a sample of outputs against the examples at intervals.

### Words to avoid and words to keep

- A banned-word list is a blunt tool, but it removes the clichés that models produce by habit.
- Words that carry legal or regulatory meaning must be kept exactly as the approved text uses them, such as "guaranteed", "free", "natural" or "clinically tested", and their use must match the evidence.

### Consistency across channels

- A campaign runs across email, a website, social posts and printed material. Each channel has its own length limits and conventions.
- Keep one brief for the campaign and derive channel-specific prompts from it, so that the single message and the claims stay the same across channels.
- Ask the model to check the channel versions against the master brief, but do not treat that check as sufficient. A person compares the claims line by line.

---

## Claims, Proof and the Rules

### Substantiation before publication

- In the UK, the CAP Code governs non-broadcast advertising, sales promotions and direct marketing. Its central requirement is that marketing communications must be legal, decent, honest and truthful.
- The Code places primary responsibility on the marketer, and agencies and other service suppliers also accept an obligation to follow it.
- Advertisers must hold evidence for objective claims that an average consumer would take to be verifiable. Without adequate substantiation, the advertising regulator is likely to find the claim misleading.
- Ads must not mislead through inaccuracy, ambiguity, exaggeration or omission.

> **Watch out:** a model cannot hold the substantiation. A claim it writes is a proposal, and the evidence file that supports it must exist before the copy is published.

### Puffery and its limits

- Obvious or humorous exaggeration, sometimes called puffery, generally needs no substantiation.
  - *e.g.* "the best day of the week for a walk" is an obvious figure of speech.
- Puffery stops being safe once it makes a claim that could be substantiated.
  - *e.g.* "the lightest jacket we have ever made" is a measurable claim and needs evidence.
- Models tend to produce superlatives freely. A review step should flag every superlative and decide whether it is puffery or a claim.

### Qualifications

- A qualification may clarify a claim but must not contradict it.
  - *e.g.* "waterproof in light rain" qualifies the claim; "waterproof, though not for heavy rain" contradicts the cover that the product actually offers.
- Ask the model to put qualifications next to the claim they qualify, not in a footnote. A separated qualification is often missed by readers.

### Fake reviews and testimonials

**Study card — FTC final rule on fake reviews and testimonials (United States, 2024)**

- **Announcement and effect:** the US Federal Trade Commission announced the final rule on 14 August 2024, and it took effect on 21 October 2024.
- **Scope:** the rule prohibits fake consumer reviews and testimonials, including reviews that misrepresent who wrote them and reviews generated by artificial intelligence. It also covers suppressing negative reviews.
- **Position on AI:** the rule does not ban generative AI. It applies to the reviews the tools produce, so a company that generates or reuses reviews is accountable for them.
- **Significance:** a model that writes testimonials, or that drafts reviews for customers to post as their own, creates legal exposure for the business that commissions them.

> **Watch out:** a request for "ten five-star reviews of our kettle" is a request for fabricated endorsements. A prompt should never ask for testimonials that the named customers did not give.

### Health, finance and comparisons

- Claims about health, medicines, cosmetic results, financial returns and comparisons with named competitors attract stricter scrutiny than most product claims.
- The CAP Code treats health claims with high scrutiny and requires evidence that is appropriate to the product.
- A prompt for these categories should name the approved evidence and forbid any claim that is not in it. A review by a regulatory specialist is standard, not optional.

---

**Figure 2.** Sorting claims by how easily they can be substantiated and how much harm an unsupported version would cause.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
quadrantChart
    title Handling of claims before publication
    x-axis Hard to substantiate --> Easy to substantiate
    y-axis Low harm if unsupported --> High harm if unsupported
    quadrant-1 Keep with the evidence on file
    quadrant-2 Remove or rewrite the claim
    quadrant-3 Check it is obvious exaggeration
    quadrant-4 Use with a light review
    Lightest in its class: [0.15, 0.85]
    Waterproof to the printed rating: [0.85, 0.8]
    Best day of the week for a walk: [0.3, 0.15]
    A favourite for weekend walks: [0.7, 0.25]
```

## Variation, Quality and Sameness

### What the studies show about writing

**Study card — Noy and Zhang, "Experimental evidence on the productivity effects of generative artificial intelligence" (*Science*, 2023)**

- **Design:** college-educated professionals were asked to complete mid-level writing tasks, such as a press release and a policy briefing, with and without access to ChatGPT.
- **Finding:** participants who used the tool completed the tasks in substantially less time, and the quality of their work, as judged by graders, was higher.
- **Caveat:** the tasks were short and self-contained. The study does not show how the same gains apply to a long campaign, to work reviewed by a regulator, or to copy that must be correct in every detail.
- **Significance:** speed and quality gains are real on bounded writing tasks. They do not remove the need to check facts or claims.

### Diversity in creative output

**Study card — Doshi and Hauser, "Generative AI enhances individual creativity but reduces the collective diversity of novel content" (*Science Advances*, 2024)**

- **Design:** writers produced short stories, and some were offered story ideas generated by GPT-4 as starting points.
- **Finding:** stories written with the AI ideas were judged more creative, better written and more enjoyable, with the largest gains for writers who were less creative to begin with. The AI-assisted stories were, however, more similar to one another than stories written without it.
- **Significance:** each writer gains, but the collection of outputs narrows. Campaigns that rely on the same prompt across many writers or many campaigns can converge on the same ideas.
- **Caveat:** this was a study of short fiction, not of commercial copy. The mechanism the authors describe, a shared source of ideas, is a plausible concern for marketing, but its size in commercial settings is not established.

**Figure 3.** Ideas from writers working alone and from writers drawing on one shared source.

![Figure 3. Ideas from writers working alone and from writers drawing on one shared source](fig-I6-range-narrowing.svg)

> **Key point:** in marketing, sameness is a cost, because a campaign that looks like every competitor's campaign is forgotten. A higher average quality of lines does not compensate for a lack of distinct strategies.

### Designing for variety

- Ask for distinct **strategies**, not distinct **wordings** of one idea.
  - *e.g.* "one line built on the product's use, one on the customer's history, one on the season, one on the risk of waiting."
- Ask the model to state the angle of each output in a sentence, so that duplicates can be seen.
- Screen batches for near-duplicates. A simple check for shared phrases across outputs exposes repeated structure.
- Use a different source of ideas for each writer or each campaign, where practical, so that the model does not supply the same concept to everyone.

---

## Testing Copy

### Hypothesis and variants

- A test compares variants that differ in one important respect, so that any difference in result can be attributed to it.
- Each variant should be written from a stated hypothesis.
  - *e.g.* "customers who bought a jacket before respond more to the offer than to the season."
- Testing ten wordings of the same idea tells the team little about strategy. Testing three different strategies tells it a good deal.

### Measures that matter

- **Primary measure:** the outcome the campaign is for, such as purchases, sign-ups or renewals, not opens or clicks alone.
- **Guardrail measures:** complaints, refunds, unsubscribes and reports to the advertising regulator where applicable.
- **Quality measures:** a sample of copy rated against the brief by a trained reviewer, with the claims checked.

> **Watch out:** a subject line that raises opens while lowering purchases, or that brings in customers who return the product, has not improved the campaign. Judge copy by the outcome it causes, and by whether the outcome lasts.

### Holdouts and novelty

- A holdout group receives no campaign, so that the effect of the copy can be separated from seasonal demand and from customers who would have bought anyway.
- A new wording often performs well for a few days because it is new. A test that runs for only a short time can mistake novelty for quality.
- Repeat the strongest variants over a longer period before concluding that they are better.

**Figure 4.** The three strategies and the holdout group, each compared on the primary outcome and read with the guardrail measures.

![Figure 4. The three strategies and the holdout group, each compared on the primary outcome and read with the guardrail measures](fig-I6-test-design.svg)

**Figure 5.** From brief to publication, with the claim check and legal review before any copy is released.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    B["Brief: audience, offer,<br/>single message, voice"]
    E["Evidence file for<br/>each permitted claim"]
    D["Draft variants from<br/>distinct strategies"]
    C{"Every claim supported<br/>and qualified?"}
    X["Remove or rewrite<br/>the unsupported claim"]
    L["Legal and regulatory<br/>review of the final copy"]
    T["Test against a holdout<br/>on the primary outcome"]
    P["Publish the tested<br/>version and log it"]

    B ==> D
    E -.-> C
    D ==> C
    C -- "no" --> X
    X -.-> D
    C -- "yes" --> L ==> T ==> P

    class B core
    class E,D key
    class C key
    class X caution
    class L accent
    class T key
    class P good
```

---

## Worked Example (illustrative): Testing Two Strategies

- **Situation:** a meal-kit company wants to win back lapsed subscribers. The team has three strategies drafted with a model: an offer, a reminder of favourite recipes, and a story about the farms that supply the ingredients.
- **Design:**
  1. Each strategy is written as three subject lines and one short email body, all from the same brief.
  2. The audience of lapsed subscribers is split at random into four groups: three receive one strategy each, and one receives no email, as the holdout.
  3. The primary measure is the number of subscribers who place an order within three weeks.
- **Result (illustrative figures):** the recipe reminder produces the most orders from the email groups, and the offer produces the most orders in the first two days but a higher refund rate in the following month.
- **Interpretation:**
  - The holdout shows how many subscribers would have returned without any email, so the true effect of each strategy is the difference from it.
  - The offer's early advantage and its later refund rate are both part of the result.
  - The farm story produces the fewest orders but the most replies from customers who ask questions, which the team records as a separate measure.
- **Lesson:** the test separated strategies, not wordings. A team that had tested ten lines of the offer would have learned much less.

---

## Case Study (illustrative): Kettlewood Outfitters

- **Situation:** Kettlewood Outfitters (illustrative) is a retailer of walking and camping equipment with eleven shops and a large online business. Its marketing team of six began drafting campaigns with a model.
- **Problem:**
  - Each team member wrote prompts in a different style, so campaigns across channels disagreed about product features.
  - A social post described a rucksack as "the lightest in its class", a comparison nobody had checked.
  - A campaign used five reviews written by staff members under customer-sounding names. A customer noticed and complained.
- **Diagnosis:**
  - No brief existed for each campaign, so claims were not linked to evidence.
  - The team had no list of claims that were not permitted.
  - The review step was informal, and it did not cover reviews or testimonials as a separate category.
- **Actions:**
  1. Introduced a one-page brief for each campaign, listing the audience, the offer, the single message and the permitted claims with their evidence files.
  2. Maintained a list of banned claims and words, with the reason each was banned.
  3. Withdrew the staff-written reviews, and adopted a rule that testimonials are used only with the customer's written permission and the customer's actual words.
  4. Required a claim check and a review by a second person before any comparative or performance claim was published.
**Figure 6.** The review path that each customer-facing claim now follows before publication.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant C as Copywriter
    participant M as Model
    participant R as Claims reviewer
    participant L as Second approver
    C->>M: Brief with permitted claims and evidence references
    M->>C: Variants built on distinct strategies
    C->>R: Variants with a list of every claim
    R-->>C: Each claim marked supported or removed
    C->>L: Final copy with the evidence file
    L-->>C: Approved or returned for rewriting
```

- **Result (illustrative):** campaigns across channels used the same product facts, and the team stopped publishing comparisons it could not support. Lead times lengthened by about a day per campaign, which the team judged acceptable.
- **Side effects and caveats:**
  - Some writers felt the brief limited their creativity; the team kept the brief short and asked for several strategies within it.
  - The evidence files had to be created, which took time for products that had never been formally tested.
- **Lesson:** most of the risk lay in unsupported claims and fabricated endorsements, not in weak wording. The fix was the brief and the evidence, and a rule that a person checks claims before publication.

---

## Watch Out

> **Watch out:** a model's claims about a competitor's product come from its training data and may be out of date or simply wrong. Never publish a comparison that has not been checked against the competitor's current, public material.

> **Watch out:** an emotional story about a real customer, a real farm or a real founder must be true. A model can invent detail that sounds authentic, and invented detail presented as fact is a misleading claim.

> **Watch out:** personalisation drawn from customer data must respect the rules on that data. A prompt that includes customers' purchase histories is handling personal data, and the same care applies as in any other data-handling task.

---

## Open Questions

- **Does model-assisted copy homogenise a market?**
  - Individual writers gain, but a shared source of ideas may narrow what the market sees. Evidence on commercial campaigns is still thin.
- **How should responsibility be shared when a tool writes a claim?**
  - The business that publishes the claim is accountable. Whether tool providers share responsibility depends on contracts and on law that is still developing.
- **Can automated checks detect unsupported claims reliably?**
  - Simple checks can find superlatives and banned words. Judging whether a claim is substantiated still requires a human who reads the evidence.
- **What does long-run brand voice look like when copy is generated at volume?**
  - Short-term tests favour the copy that wins clicks. The effect on a brand's distinctiveness over years is hard to measure.

---

## Summary

- **Marketing prompts** state the audience, the offer, the single message, the permitted claims, the evidence for each claim and the brand voice.
- **Brand voice** is a specification made of examples, banned words, reading level and forms of address; adjectives alone produce generic copy.
- **Claims** need substantiation before publication. The UK CAP Code requires marketing communications to be legal, decent, honest and truthful, and objective claims need evidence.
- **Puffery** is generally safe only when it is obvious exaggeration; measurable superlatives are claims.
- **Fake reviews and testimonials** are prohibited in the United States under the FTC rule that took effect on 21 October 2024, including those generated by artificial intelligence.
- **Writing speed and quality** improve in bounded tasks, but the gains do not remove the need for checks.
- **Creative variety** matters: a shared source of ideas can make many writers' outputs more similar.
- **Testing** should compare distinct strategies, judge them on the primary outcome, use a holdout and allow for novelty effects.
- A **review step** that checks claims, qualifications and endorsements before publication is part of the prompt's specification, not an afterthought.

---

## Self-Check

1. What must a marketing brief state before a model is asked for copy, and why does the audience come first?
2. Distinguish an objective claim from a subjective one, with an example of each, and state what each needs before publication.
3. Why do adjectives alone produce generic brand voice, and what should replace them?
4. What is puffery, and when does an obvious exaggeration become a claim that needs evidence?
5. Explain how a qualification can clarify a claim without contradicting it, with a product example.
6. What does the 2024 FTC final rule cover, and why does it matter for a prompt that asks for customer reviews?
7. Describe the Noy and Zhang study and state what it does not show about commercial campaigns.
8. The Doshi and Hauser study found more similar outputs among AI-assisted stories. Explain why this matters for a campaign with many writers.
9. A team tests ten wordings of one offer. What would a better test design look like?
10. A subject line raises opens but lowers purchases. How should the team judge it?
11. What is a holdout, and why does it matter for measuring a campaign's effect?
12. A model writes a comparison claim about a competitor. Describe the checks that must happen before publication.
13. A colleague proposes asking the model to write customer testimonials for a launch page, since "they sound authentic". Evaluate the proposal.
14. Propose a review regime for a small business that publishes social posts, email campaigns and a product page, justifying the depth of checking for each.

### Answer Key

1. The brief must name the audience, the offer as available, the single message, the permitted claims with their evidence, and the voice. The audience comes first because the model otherwise addresses the most typical reader, who may not be the campaign's target, and every later choice depends on that reader.
2. An objective claim, such as "waterproof to a stated rating", can be verified and needs evidence before publication. A subjective claim, such as "a favourite for weekend walks", expresses an opinion or experience and needs substantiation only where it is presented as a verifiable fact. The objective claim needs a test report or certificate; the subjective one needs a basis for presenting it as an experience.
3. Adjectives describe a tone that many brands claim, so models produce the most generic version of it. Examples of on-brand copy, a list of banned words, the reading level and the forms of address specify the voice in ways the model can follow and a reviewer can check.
4. Puffery is obvious or humorous exaggeration, such as a figure of speech, and generally needs no substantiation. It stops being safe when it makes a claim that could be substantiated, such as a measurable "lightest we have made", which needs evidence.
5. "Waterproof in light rain" limits the claim to conditions the product actually handles and so clarifies it. "Waterproof, though not for heavy rain" would contradict a claim of general waterproofing if the product was sold on that basis. The qualification must sit next to the claim it qualifies.
6. The rule prohibits fake consumer reviews and testimonials, including reviews that misrepresent who wrote them and reviews generated by artificial intelligence, and it covers suppression of negative reviews. A prompt asking for customer reviews may ask for fabricated endorsements, which the business would be responsible for publishing.
7. The study used short mid-level writing tasks with college-educated professionals. Participants with the tool were faster and produced work graders rated higher. It does not show how the gains apply to long campaigns, to copy that a regulator reviews, or to copy that must be exact in every detail.
8. If many writers use the same source of ideas, their outputs may converge, and a campaign built from them can look like the competitors' campaigns. Distinct strategies and different idea sources help preserve variety.
9. A better design compares a few distinct strategies, each written from a stated hypothesis, with a holdout group and a primary outcome such as orders. Ten wordings of one idea test very little about strategy.
10. The team should judge it by the primary outcome, which is purchases in this case, and by the guardrail measures, such as returns. A line that raises opens but lowers purchases has not improved the campaign.
11. A holdout is a group that receives no campaign. It shows how many people would have acted without it, so the effect of the copy can be separated from seasonal demand and existing behaviour.
12. The claim must be traced to evidence before publication, compared with the competitor's current public material, checked for accuracy and fairness, and reviewed by a second person or a legal reviewer. If the evidence does not exist, the claim must be removed.
13. The proposal should be rejected. Testimonials written by a model or a staff member under customer-sounding names are fabricated endorsements, which the FTC rule prohibits. Testimonials must come from real customers, in their own words, with their permission.
14. Social posts can use a lighter check of claims and a second look at superlatives. Email campaigns with offers need checks of conditions and dates and a review of claims. The product page carries the most weight, because its claims are relied on for purchase, so it needs an evidence file for each claim and a review before publication. The depth follows the cost of an unsupported claim.

---

## Glossary

| Term | Meaning |
|---|---|
| Brand voice | The consistent register, vocabulary and forms of address a brand uses. |
| CAP Code | The UK code governing non-broadcast advertising, sales promotions and direct marketing. |
| Guardrail measure | A measure of harm, such as refunds or complaints, that a test must not worsen. |
| Holdout group | A group that receives no campaign, used to measure what would have happened anyway. |
| Objective claim | A claim that can be verified against evidence. |
| Puffery | Obvious or humorous exaggeration that generally needs no substantiation. |
| Qualification | A limit or condition attached to a claim to clarify it without contradicting it. |
| Substantiation | Evidence held before publication that supports a claim. |
| Testimonial | A statement attributed to a real customer about their own experience. |
| Single message | The one idea a piece of copy must make the reader understand or do. |
