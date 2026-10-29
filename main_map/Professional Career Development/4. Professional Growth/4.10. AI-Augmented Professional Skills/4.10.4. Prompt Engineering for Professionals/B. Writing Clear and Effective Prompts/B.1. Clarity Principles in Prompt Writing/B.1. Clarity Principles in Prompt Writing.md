# B.1. Clarity Principles in Prompt Writing

A department head types "Summarise the complaints and tell me what matters" into an assistant and receives four paragraphs on tone, staffing and seasonal trends. She meant something narrower: the three complaint themes that need a decision this month, with the number of complaints behind each. The model did not misbehave by its own standard. Her words admitted several reasonable readings, and nothing in the prompt told the model which one to choose.

> **Definition — Clarity (in a prompt):** the property of a prompt that lets a reader with no access to the writer's intentions identify the same task, the same material and the same purpose that the writer had in mind.

**Why it matters**

- A prompt is the only channel through which the writer's intentions reach the model. Whatever the writer does not write down is, for the model, simply absent.
- Unclear prompts rarely fail visibly. They produce fluent output for a slightly different task, which is harder to notice than an error message.
- Clear writing is the cheapest improvement available to most professionals. It costs minutes, needs no new tool and works across models.
- The same habits make prompts easier for colleagues to review, reuse and repair when the model changes.

---

## Why a Model Reads Differently From a Colleague

A capable colleague given the same sentence would usually ask a question before acting. A model reads the text it receives and produces a continuation of it. It does not share the writer's office, history or sense of what "good" means. The difference matters because much ordinary speech relies on the listener to repair gaps, and a written prompt removes most of the repair channels.

### How a listener repairs a gap

- **Interruption** — a listener stops the speaker when a term is unfamiliar or when two readings are possible.
- **Proposal and confirmation** — a listener offers an interpretation and waits for a nod or a correction.
- **Context outside the words** — tone, pauses, the setting and shared history carry meaning that never reaches the page.
- **Visible failure** — a puzzled look, or a wrong action that is corrected in the next exchange, shows that something went wrong.

### What a model usually has

- **One block of text in, one block of text out.** Many setups never invite a question. When a model does ask one, the question is generated from the same text and may be a guess dressed as a question.
- **Only what the prompt and the conversation contain.** It has no access to the last month of work, the team's vocabulary or the sensitivities of the audience unless these are written down.
- **Failure that reads as success.** A completed, confident reply hides the gap. The reader must discover the mismatch by checking.

**Table 1.** Repair mechanisms available to a human listener and to a language model reading a prompt.

| Attribute | Human colleague | Language model reading a prompt |
|---|---|---|
| Asks a clarifying question | Usually, at the moment of confusion | Only if the setup invites it, and the question may be a guess |
| Shares background with the writer | Often, through a team, a history or a role | Only what the prompt and any earlier exchange contain |
| Reads tone and setting outside the text | Yes | No, except what is written |
| Signals failure during the exchange | Yes, by hesitation or correction | Rarely; the output reads as finished |
| Fills gaps with | Shared knowledge, then questions | Its own plausible assumptions |

> **Key point:** write the prompt as though the reader can do nothing except act on the words. Every repair the writer would otherwise have to hope for has to be done in advance.

### Grounding: how people establish understanding

> **Definition — Common ground:** the mutual knowledge, beliefs and assumptions that two parties take to be shared, and that they keep updating as a conversation proceeds.

> **Definition — Grounding:** the joint activity by which conversational partners establish that they have understood each other well enough for their current purpose.

**Study card — Clark and Brennan (1991), "Grounding in Communication"** (in *Perspectives on Socially Shared Cognition*)

- **Design:** a theoretical account of how partners in conversation establish mutual understanding, based on everyday talk and on the constraints of different media.
- **Proposal:** each contribution has a *presentation* phase, in which a speaker offers an utterance, and an *acceptance* phase, in which the listener gives feedback that shows understanding.
- **Criterion:** the partners must be confident that they understood the meaning well enough for the purposes at hand. Grounding is the process by which they try to reach that standard.
- **Significance:** understanding is an achievement reached jointly, and it costs effort when one party cannot respond.
- **Caveat:** the account was built mainly for face-to-face talk and has been applied to mediated communication more widely. Applying it to text-only exchanges with a machine is an extension, not something the original study tested.

**Figure 1.** Repair in a conversation with a colleague, compared with a single prompt sent to a model.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant W as Writer
    participant C as Colleague
    participant M as Model
    W->>C: Summarise the complaints for the board
    C-->>W: Which complaints, and what does the board decide?
    W->>C: Three themes needing a decision this month
    C-->>W: Understood, and here is the count for each
    W->>M: Summarise the complaints for the board
    M-->>W: A general overview of tone, staffing and trends
    Note over W,M: No question returns, and the gap is hidden inside a finished reply
```

Grounding fails quietly when the listener cannot signal back. The writer therefore has to supply the acceptance work in the prompt itself, by stating the decision the reader must support and the subset of the material that matters.

---

## The Cooperative Principle and Four Maxims

The philosopher H. P. Grice gave the most widely used account of how ordinary conversation makes sense of what is left unsaid. His starting point was that talk is cooperative: speakers and listeners assume that each contribution is what the exchange currently requires.

**Study card — Grice (1975), "Logic and Conversation"** (in *Syntax and Semantics*, vol. 3, edited by Peter Cole and Jerry Morgan)

- **Design:** a philosophical analysis of the rational principles that underlie conversation. The paper grew out of lectures Grice gave at Harvard in 1967.
- **Proposal:** a cooperative principle, under which contributions should be as the purpose of the exchange requires, and four categories of expectation, called maxims.
- **Argument:** listeners often understand more than the literal words, because they assume the speaker is following these expectations. When a speaker appears to break one, the listener looks for a reason, such as irony, a joke or a hidden purpose.
- **Significance:** the account explains why an underspecified request is misread. The reader fills gaps using assumptions about relevance and completeness, and those assumptions may not match the writer's.
- **Caveat:** the maxims describe expectations of human talk. They are not verified rules for how language models process text. Use them as a lens for diagnosing failures, not as a theory of model behaviour.

The four maxims, in simplified form:

- **Quantity** — give as much information as the exchange needs, and no more.
- **Quality** — do not say what you believe to be false, or what you lack evidence for.
- **Relation** — say things that bear on the purpose of the exchange.
- **Manner** — be clear, brief and orderly, and avoid obscurity and ambiguity.

**Figure 2.** The cooperative principle and the four maxims that support it.

![Figure 2. The cooperative principle and the four maxims that support it](fig-B1-cooperative-principle.svg)

**Table 2.** Each maxim, the way it typically fails in a prompt, and the repair.

| Maxim | Typical failure in a prompt | Repair |
|---|---|---|
| Quantity | A long block of background that buries the request, or a bare request that leaves out what the task needs | Keep what the task needs; remove what it does not |
| Quality | A stated fact the writer has not checked, such as "the policy changed in March", which the model then repeats | Mark what is uncertain; attach or paste the source |
| Relation | Company history included in a request for a decision summary | Remove material that does not bear on the decision |
| Manner | Three names for one thing, or a sentence with several possible referents | Use one term for one thing; short, ordered sentences |

> **Watch out:** the maxims can pull against one another. A complete account can be long, and a brief one may omit what matters. A prompt cannot satisfy both fully, so the writer must choose which to favour for this task, and say so.

---

## Plain Language and Orwell's Rules

George Orwell's essay "Politics and the English Language" (1946) is still the most quoted short statement of good plain writing. Its central claim is that vague and inflated language hides thought, and it offers six rules, which can be paraphrased as follows:

- **Avoid stale figures of speech** that readers have seen so often they no longer carry meaning.
- **Prefer short words** to long ones when they do the same job.
- **Cut every word that can be cut.**
- **Prefer the active voice** to the passive when both are available, so that the actor is visible.
- **Avoid jargon** when a plain word exists.
- **Break any of these rules** rather than write something outright unclear.

Orwell did not present the rules as mechanical. He warned that following them does not guarantee good writing. Applied to prompts, they give practical guidance:

- A phrase such as "add real value" sounds purposeful, but it names no test the output can pass. The plain replacement names the thing that must be added.
- A passive sentence such as "the complaint should be reviewed" hides who reviews it. The active form, "the team lead reviews each complaint", tells the model what the task is.
- Cutting words can remove a constraint. "Do not include personal data" shortened to "no personal data" is shorter and still clear. Shortened to "no data" it has changed meaning entirely.
- Jargon from one's own workplace is often the reader's unknown. Define domain terms once, in plain words, rather than assume they are understood.

> **Watch out:** plain language is not the same as short language. A prompt stripped of every explanatory word can be short and still ambiguous. The aim is to remove words that do no work, not to remove the words that carry the task.

---

## Precision: One Term, One Meaning

> **Definition — Precision (in a prompt):** the property that every term carries one stated meaning in the prompt, and that the same term is used for the same thing throughout.

Precision is more demanding than it looks, because professional vocabulary drifts. A writer who calls the same group "clients" in one sentence, "customers" in the next and "account holders" in a third may think of one group, or three. The model has no means of knowing which.

- **Term drift** — the gradual change of a term's meaning, or the switching between near-synonyms, within one piece of writing.
- **Stop words** — words such as "good", "recent", "relevant", "significant" and "important" feel precise to their writer, but each depends on a standard the writer carries silently.
  - *e.g.* "recent complaints" means the last thirty days to one team and the last quarter to another.
- **Defined terms** — a term given a meaning once, in the prompt, and then used only in that sense.

> **Definition — Stop word (in this sense):** a word that sounds specific but has no fixed meaning until the writer supplies one.

**Figure 3.** Keeping one meaning for each term in a prompt.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    L["List every key term<br/>the task depends on"]
    Q1{"Does the term carry<br/>more than one meaning?"}
    D["Define it once in plain words<br/>at its first use"]
    Q2{"Is a near-synonym<br/>used elsewhere in the prompt?"}
    R["Replace it with the defined term,<br/>or state that the two are the same"]
    V["Read each sentence and check<br/>the term keeps its meaning"]
    G["Term is precise"]

    L ==> Q1
    Q1 -- "yes" --> D
    Q1 -- "no" --> Q2
    D ==> Q2
    Q2 -- "yes" --> R
    Q2 -- "no" --> V
    R ==> V
    V ==> G

    class L core
    class Q1,Q2 key
    class D,V detail
    class R accent
    class G good
```

### Worked example (illustrative): one term in a churn analysis

- **Situation:** an analyst asks a model to list "active customers who may churn", then to compare "active accounts" with last year's figures.
- **Problem:** the model treats "customer" and "account" as the same, because the prompt never says they differ. The comparison mixes households with individual contracts.
- **Revision:**
  1. Define the two terms: a customer is a person or household with at least one live contract; an account is one contract.
  2. Use "customer" for every count of people and "account" for every count of contracts.
  3. Define "active" once, in the prompt, by a rule the data can apply.
- **Result (illustrative):** the comparison now answers the question actually asked, and the analyst can see which numbers are per-person and which are per-contract.

> **Watch out:** defining a term at the top and then drifting to a synonym halfway through defeats the definition. Reread the whole prompt looking for the synonyms, not just the definition.

---

## Concrete Over Abstract

> **Definition — Abstract wording:** a description that names a quality without giving a test for it, such as "high quality", "professional" or "impactful".

> **Definition — Concrete wording:** a description that names an observable property, a value or a test that a reader can apply to the output.

Abstract words are comfortable because they feel complete. They are seldom complete for the reader. Each abstract adjective hides a list of properties that the writer has in mind but has not written.

- **Quality** — which properties make an output good for this task? Accuracy, completeness, brevity, a particular tone, a particular structure?
- **Professional** — to which profession, in which setting, for which audience? A professional tone for a bank's customer letter is not a professional tone for a conference paper.
- **Impactful** — impact measured how, and on whom?

Concrete wording replaces each adjective with the properties it stood for. The gain is not length for its own sake. It is that the reader can now check the output.

**Figure 4.** The same request at four points on a scale from vague to precise.

![Figure 4. The same request at four points on a scale from vague to precise](fig-B1-precision-spectrum.svg)

### Worked example (illustrative): "Professional tone"

- **Situation:** a team wants replies to customer emails "in a professional tone".
- **First attempt:** "Reply in a professional tone." Replies are polite but vary: some are formal and cold, others chatty.
- **Concrete version:**
  1. Address the customer by first name, as in the first line of the incoming message.
  2. Use short sentences, no more than about twenty words each.
  3. Avoid exclamation marks and emoji.
  4. Apologise once, at the start, and only if the company caused the problem.
- **Result (illustrative):** the replies vary less, and the reviewer can check each reply against four properties rather than an impression.

> **Watch out:** concrete does not mean exhaustive. A prompt that lists thirty style rules can bury the purpose and conflict with itself. Choose the properties that matter for the decision, and leave the rest to the reader's judgement.

---

## Stating the Purpose

A prompt that states only what to do leaves the model to guess why. A prompt that also states the purpose lets the model make sensible choices where the writer did not foresee the case.

- **What-only:** "Shorten this text."
- **What and why:** "Shorten this text so the board can decide in five minutes whether to approve the budget. Keep every figure that affects the decision."
- **Effect:** the second version tells the model which details are essential, so it can cut the rest without asking.

> **Definition — Purpose (in a prompt):** the decision, action or understanding that the output is meant to support.

- Purpose is a clarity matter because it is the reader's only guide to trade-offs. Without it, every cut is a guess.
- A stated purpose is also a test. If the writer cannot say what the output is for, the request is probably not ready to send.

**Figure 5.** Drafts plotted by how precise their wording is and how clearly their purpose is stated.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
quadrantChart
    title Drafts of one request as they are revised
    x-axis Vague wording --> Precise wording
    y-axis Purpose unstated --> Purpose stated
    quadrant-1 Precise and purposeful
    quadrant-2 Purposeful but loosely worded
    quadrant-3 Vague and unexplained
    quadrant-4 Precise but unexplained
    First draft: [0.12, 0.10]
    Better wording: [0.72, 0.18]
    Purpose added: [0.22, 0.80]
    Final version: [0.85, 0.82]
```

> **Key point:** precision and purpose are separate. A prompt can name every term exactly and still fail because nobody said what the output is for.

---

## Sentence Structure That Carries Meaning

Sentence structure affects how easily a reader can recover the intended meaning. Several simple habits help.

- **One instruction per sentence** where possible. A sentence that asks for a summary, a list of risks and a recommendation in one breath invites the reader to decide which part matters most.
- **Positive statements first.** "Use only figures from the attached report" is easier to apply than a chain of negatives such as "do not add figures that the report does not contain, and do not drop figures that it does".
- **Separate the instruction from the material.** A plain line such as "The text to work on follows" makes it clear where the request ends and the content begins. This prevents the content from being read as more instruction.
- **Define before use.** A definition placed after the first use leaves the earlier sentence open to misreading.

> **Remember:** if a sentence has to be read twice to be understood, a reader may already have misread it once.

---

## Why Clarity Is Hard to See

The most dangerous unclear prompt is the one its author finds clear. The writer knows the purpose, the terms and the audience, so the gaps are invisible from inside.

**Study card — Zamfirescu-Pereira, Wong, Hartmann and Yang (2023), "Why Johnny Can't Prompt" (CHI '23)**

- **Design:** people without AI expertise were asked to design prompts for LLM-based tasks, using a prototype tool built to support building and testing prompting strategies. The study observed how they worked.
- **Finding:** participants tried prompt variations on impulse rather than in a planned way, and they tended to generalise from single results.
- **Finding:** expectations carried over from instructing people were a barrier. Readers of a prompt do not behave like human colleagues, and instructions that work on people did not work on the model.
- **Significance:** clarity cannot be left to intuition. Without a method for checking the prompt, writers keep believing in a version that has not been tested.
- **Caveat:** the study concerns how non-experts worked with a prototype. It describes patterns of behaviour; it does not measure how often a given prompt will fail.

> **Watch out:** a prompt that reads as clear to its author and to one colleague is not thereby clear. Clarity is shown by consistent results from readers and inputs the author did not choose.

### Reviewing a prompt for clarity

- **Read it as a stranger.** Imagine a capable newcomer who knows nothing of the team, its vocabulary or its goals. What would they think the task is?
- **Look for the terms.** Underline each noun and adjective that carries a standard, and ask where that standard is written.
- **Test the purpose.** Ask what decision the output supports. If the answer is missing from the prompt, add it.
- **Run the prompt on awkward inputs.** An unclear prompt often succeeds on the typical case and fails on the edge.

**Figure 6.** A review pass for clarity, applied to each sentence before a prompt is used.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S["Take one sentence of the prompt"]
    P{"Are the key terms precise<br/>and used consistently?"}
    L{"Is each requirement stated<br/>in literal, concrete words?"}
    A{"Is the purpose stated<br/>so trade-offs can be made?"}
    I{"Are the ideas in plain words<br/>that a newcomer would follow?"}
    N{"Does the sentence rely on<br/>background the reader lacks?"}
    OK["Sentence is clear"]
    F["Rewrite the sentence<br/>and review it again"]

    S ==> P
    P -- "no" --> F
    P -- "yes" --> L
    L -- "no" --> F
    L -- "yes" --> A
    A -- "no" --> F
    A -- "yes" --> I
    I -- "no" --> F
    I -- "yes" --> N
    N -- "yes" --> F
    N -- "no" --> OK
    F -. "review the rewrite" .-> S

    class S key
    class P,L,A,I,N key
    class F caution
    class OK good
```

> **Mnemonic — "PLAIN":** Precise terms, Literal and concrete wording, Aim stated, Ideas in plain words, No unstated background. Passing all five is a fair sign that a stranger would read the prompt as intended.

> **In practice:** a team that wants reliable prompts keeps a short shared glossary of its terms, asks a colleague from another team to read each new prompt cold, and treats any sentence that needed a verbal explanation as unfinished.

---

## A Worked Revision (illustrative)

- **Situation:** a housing association wants a model to draft replies to tenants who report damp in their homes.
- **Draft 1:** "Write a helpful reply to this tenant."
  - Problem: "helpful" is a stop word. Replies were friendly but sometimes promised repairs the association could not make.
- **Draft 2:** "Write a reply to this tenant that is clear, friendly and professional. Explain that the repairs team will visit within the timescale in the policy."
  - Problem: "the timescale in the policy" assumes the model has the policy. It did not, so it invented a timescale.
- **Draft 3:**
  1. Purpose: the tenant should know the next step and the date by which the repairs team will contact them.
  2. Source: the policy text is pasted below the request, and the reply may only quote timescales found there.
  3. Terms: "repairs team" means the association's own team; "report" means the tenant's written report of damp.
  4. Plain style: second person, short sentences, one apology at most.
  5. Missing information: if the policy text gives no timescale, the reply says so and asks the staff member to add it, rather than guessing.
- **Result (illustrative):** the replies stopped inventing dates. Staff reviewing them could check each claim against the pasted policy.
- **Lesson:** the improvement came from stating purpose, supplying the source and defining terms, not from more adjectives.

---

### Case study (illustrative): Letters at a housing association

- **Situation:** Harbour Row Housing (illustrative) has six case officers who each write tenant letters with an AI assistant. The letters are sent without a second read unless the officer chooses one.
- **Problem:**
  - The same kind of letter reads differently depending on the officer.
  - Some letters promise repairs on dates that the policy does not allow.
  - Officers who joined recently ask the team lead what "priority" means in their prompts, and the answers differ.
- **Diagnosis:**
  - Terms such as "urgent", "priority" and "soon" were used as if everyone shared a definition.
  - Purpose was rarely stated, so the model chose its own tone and detail.
  - Policy text was not supplied, so the model filled gaps from its general knowledge.
- **Actions:**
  1. The team lead, Dana Whitfield (illustrative), wrote a one-page glossary of the association's terms, with one meaning for each.
  2. Each letter prompt was rewritten to state its purpose in one sentence and to paste the relevant policy extract.
  3. A cold review was introduced: a colleague from another team reads each new prompt and says in one line what the task is.
  4. Recurring stop words such as "soon" were replaced by the dates or ranges the policy defines.
- **Result (illustrative):** officers' letters on the same case type began to match in structure and promises. The cold reviews caught several prompts that the author had considered clear.
- **Side effects / caveats:** the glossary needed updating when policy changed, and some officers felt the prompts were slower to write.
- **Lesson:** most of the gain came from defining terms and supplying the source, not from better sentences.

---

## Open Questions

- **Can a model be trusted to ask for what it lacks?**
  - Clarifying questions could close gaps that a prompt leaves open. Whether models ask the right questions, at the right moments, and without inventing answers is still under study.
- **How much clarity is enough for a given risk?**
  - Clarity thresholds are not standardised. A short internal draft and a letter to a customer call for different standards, and no agreed measure marks where one ends and the other begins.
- **Do the principles of cooperative conversation apply to machines?**
  - Grice's maxims were built for human talk. Whether a model's processing of text responds to the same expectations, and in what ways, is not settled.
- **Which clarity habits survive model changes?**
  - Terms, purposes and sources are likely to matter across models, but the size of each effect may differ, and the evidence for specific claims is thin.

---

## Summary

- **Clarity** means a stranger with no access to the writer's intentions can identify the task, the material and the purpose.
- A model cannot repair gaps the way a listener does: it rarely asks back, shares no background and hides its failures inside a finished reply.
- **Common ground** and **grounding** describe how people repair understanding; a written prompt has no guaranteed acceptance step, so the writer must do that work in advance.
- Grice's **cooperative principle** and four maxims (quantity, quality, relation, manner) explain how readers fill gaps, and each maxim has a typical failure in prompts.
- Orwell's plain-language rules still apply: avoid stale figures, prefer short words, cut needless words, prefer the active voice, avoid unnecessary jargon, and break a rule rather than write something unclear.
- **Precision** means one term, one meaning. Watch for **term drift** and **stop words** such as "good" and "recent".
- **Concrete wording** replaces abstract adjectives with properties the reader can check.
- **Purpose** is the reader's guide to trade-offs; a prompt can be precise in its terms and still fail for lack of a stated purpose.
- Clarity is hard to see from inside. Zamfirescu-Pereira and colleagues (2023) found that non-experts tested prompts impulsively and generalised from single results.
- Review each sentence with the PLAIN test and read the prompt cold, as a stranger would.

---

## Self-Check

1. Define clarity in a prompt. Why does a writer's intention not reach the model unless it is written down?
2. Name three ways a human listener repairs a misunderstanding that a model reading a prompt usually cannot use.
3. Explain common ground and grounding. Why does a written prompt lack a guaranteed acceptance phase?
4. State Grice's four maxims in your own words.
5. Choose two maxims and give a typical prompt failure for each, together with a repair.
6. The prompt "Make the reply professional" uses an abstract adjective. Rewrite it using concrete properties, and say what each property lets a reviewer check.
7. A team uses "customer", "client" and "account holder" interchangeably. What can go wrong, and how would you fix the prompt?
8. Apply Orwell's advice to cut needless words to the sentence "Do not include any personal data". Show one version that is shorter and one that loses a constraint.
9. Why is re-reading your own prompt a weak way to check its clarity?
10. A board summary request says "keep it short but cover everything". Which maxims conflict, and how would you resolve the conflict for this task?
11. Explain why the stated purpose of an output is a clarity matter, not only a matter of goals.
12. A team's prompts are clear to their authors but give inconsistent results across staff. Which clarity principle is most likely broken, and what evidence would confirm it?
13. Explain what the Zamfirescu-Pereira and colleagues (2023) study suggests about relying on intuition when writing prompts.
14. A colleague says that a prompt is clear because it runs without errors and gives fluent answers. Explain why this is not evidence of clarity.

### Answer Key

1. Clarity is the property that lets a reader with no access to the writer's intentions identify the same task, material and purpose. A model receives only the text, so anything unwritten is absent from its input.
2. A listener can interrupt, propose and confirm an interpretation, use tone and context outside the words, and signal failure in the next exchange. A model reading a prompt rarely has these channels, and its gap-filling can hide the mismatch.
3. Common ground is the mutual knowledge two parties take to be shared and keep updating. Grounding is the joint activity of establishing understanding well enough for the current purpose. In a conversation, the listener's acceptance phase gives feedback; a single prompt gives the model no channel to return that feedback, so the writer must supply the clarification up front.
4. Quantity: give as much information as the exchange needs, and no more. Quality: do not say what you believe false or lack evidence for. Relation: say things that bear on the purpose. Manner: be clear, brief and orderly, and avoid obscurity and ambiguity.
5. For example, quantity: a long background block buries the request, so keep only what the task needs. Relation: company history in a decision summary, so remove it. Quality and manner have their own typical failures, such as unverified facts or several names for one thing.
6. "Professional" can be replaced by properties such as: address the customer by first name; sentences of about twenty words or fewer; no exclamation marks; one apology at most, only where the company is at fault. A reviewer can check each property against the reply.
7. Readers may assume three groups when there is one, or one when there are three, and counts will mix people with contracts. Fix it by defining each term once, deciding whether the terms are the same, and using each term only in its defined sense.
8. A shorter version: "No personal data." A version that loses a constraint: "No data," which no longer says what is excluded.
9. The author knows the purpose and the terms, so gaps are invisible from inside. A stranger, or a set of varied inputs, reveals gaps the author cannot see.
10. Quantity (cover everything) conflicts with quantity (keep it short) and with manner (brevity). For a board summary, the purpose should decide: state the decision and the figures that bear on it, and say what has been left out, rather than trying to cover everything.
11. The purpose tells the reader which details are essential and which can be cut or simplified. Without it, the model must guess at every trade-off. The purpose is a statement about what the output is for, which is part of the request's meaning.
12. Most likely, terms or standards are undefined, so each staff member supplies their own; the purpose or source may also be missing. Evidence would be a comparison of outputs from the same prompt by different staff, with the differing terms identified and their definitions compared.
13. Participants tried prompt variations impulsively and generalised from single results, and expectations from instructing people misled them. Intuition therefore needs a structured method of testing, using readers and inputs the author did not choose.
14. Running without errors and producing fluent answers shows that the model returned something. It does not show that the output matches the intended task, terms or purpose. Clarity is shown when a stranger reads the prompt as intended and results are consistent across inputs.

---

## Glossary

| Term | Meaning |
|---|---|
| Abstract wording | A description naming a quality without a test for it, such as "professional". |
| Acceptance phase | The stage in which a listener signals that they have understood a contribution. |
| Clarity | The property of a prompt that lets a stranger identify its task, material and purpose. |
| Common ground | Mutual knowledge and assumptions that two parties take to be shared. |
| Concrete wording | A description naming an observable property, value or test. |
| Cooperative principle | Grice's principle that contributions should be what the exchange requires. |
| Grounding | The joint activity of establishing understanding for the current purpose. |
| Implicature | Meaning a listener infers beyond the literal words, using assumptions about the speaker. |
| Maxim of manner | The expectation that a speaker is clear, brief and orderly. |
| Maxim of quality | The expectation that a speaker does not say what they believe false or lack evidence for. |
| Maxim of quantity | The expectation that a speaker gives as much information as needed, and no more. |
| Maxim of relation | The expectation that a speaker's contribution is relevant to the exchange. |
| Precision | The property that each term has one stated meaning, used consistently. |
| Presentation phase | The stage in which a speaker offers an utterance for the listener to accept. |
| Purpose | The decision, action or understanding the output is meant to support. |
| Stop word | A word that sounds specific but has no fixed meaning until defined. |
| Term drift | The gradual change of a term's meaning, or switching to near-synonyms, within one text. |
