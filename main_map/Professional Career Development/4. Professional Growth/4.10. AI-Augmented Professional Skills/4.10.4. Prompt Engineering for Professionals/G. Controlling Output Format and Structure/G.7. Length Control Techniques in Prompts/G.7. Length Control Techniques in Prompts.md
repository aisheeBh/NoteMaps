# G.7. Length Control Techniques in Prompts

**Illustrative scenario.** A product team asks an AI assistant for a short summary of a supplier contract for a procurement committee. The reply runs to nine paragraphs, buries the penalty clause in the fifth, and the committee reads only the first page. A week later another colleague asks for "a brief update" and receives one line that omits the renewal date. Both requests were about length, and neither could be checked, because neither named anything that could be counted.

> **Definition — Countable bound:** a limit on an output stated in a unit that a reader can count without making a judgement, such as words, sentences, items, paragraphs or minutes of spoken delivery.

**Why it matters**

- Readers have fixed limits: a committee has a page, a form field has a maximum length, a presenter has a slot of a few minutes.
- Length is the first property a reader notices and the easiest to misjudge. A long answer looks thorough even when it is not.
- A fixed length is a budget. Every sentence spent on one part is a sentence not spent on another.
- A length error is cheap to catch when the bound is countable and expensive when it is not, because nobody can say whether the output broke the rule.

---

## Units That Can Be Counted

### Five units and what each one controls

The unit chosen decides what the bound actually limits. Each unit is easy to state, but each measures something different.

| Unit | What it controls well | Where it misleads | Typical use |
|---|---|---|---|
| Words | Overall size of a text and the load it places on a reader | Counting rules differ: hyphenated terms, numbers, headings and bullet markers may or may not count | Summaries, abstracts, messages |
| Sentences | Rhythm, and the length of individual thoughts | Sentence boundaries shift with abbreviations, lists and bullet fragments | Briefings, plain-language text, captions |
| Items | How many points a reader must scan | One item can hold a paragraph while another holds three words | Recommendations, risks, open questions |
| Paragraphs | Shape of connected prose | Paragraph lengths vary widely unless each one is also bounded | Reports, memos, letters |
| Minutes of speech | The slot in a meeting, recording or programme | Depends on the speaker's pace, pauses and language | Scripts, talks, voice output |

- **Words** are the default because every word counter agrees on the simple case.
  - Agreement breaks down at the edges, so the counting rule should be stated when the limit matters.
- **Sentences** protect readability, but a bound of twelve sentences can be met with twelve very long sentences.
- **Items** suit lists. They say nothing about how much each item holds unless each item also has a limit.
- **Paragraphs** suit argument. "Three paragraphs" is countable; "well-structured paragraphs" is not.
- **Minutes of speech** are converted into words through a rate, and the rate should be measured on the speaker who will deliver the text rather than taken from a general average.

### Choosing the unit the reader will check

- Ask who will check the output and how. A person with a stopwatch, a field with a character limit and a committee with a page limit need different units.
- Name the counting rule when it matters. State whether headings, bullet markers, citations, tables and code count toward the total.
- Say what the bound applies to: "the summary", "each bullet", or "the whole reply, including the caveat".
- Use one unit per requirement. "120 words and five bullets" creates two constraints that can conflict, because five bullets of 30 words each exceed the total.

**Figure 1.** Deciding which countable bound to write for an output (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S["Output needs a length bound"]
    Q1{"Is the reader's need<br/>set by a fixed unit?"}
    R["Ask what the reader needs,<br/>then choose a unit"]
    Q2{"Which unit does<br/>the reader count?"}
    W["Words or characters"]
    I["Items or bullets"]
    P["Paragraphs or sentences"]
    M["Minutes of<br/>spoken delivery"]
    C["Count the result<br/>with a counter"]
    X["A bound nobody can count<br/>cannot be tested"]

    S ==> Q1
    Q1 -- "yes" --> Q2
    Q1 -- "no" --> R
    R ==> Q2
    Q2 --> W
    Q2 --> I
    Q2 --> P
    Q2 --> M
    W ==> C
    I ==> C
    P ==> C
    M ==> C
    Q1 -.-> X

    class S core
    class Q1,Q2 key
    class R,W,I,P,M detail
    class C good
    class X caution
```

---

## Why Length Is Hard to Control

### The model stops where the text looks finished

- A model writes text by continuing it, one token at a time. It does not measure its output as a writer measures a draft.
- Its stopping point is where the text reads as complete, which is not the same as where a count is reached.
- A length instruction therefore competes with the natural continuation of the text, and the competition is often won by the continuation.
- The pull can be stronger when the source is long, so a long input may call forth a long reply unless a bound is written down.

### Vague words carry no number

- "Brief", "short", "concise" and "quick" each mean a different length to each reader.
- "Detailed", "thorough" and "comprehensive" can lengthen output, so their use should be checked rather than assumed harmless.
- A better pattern is a count with a scope: "under 120 words", "no more than four bullets, each under 25 words", or "two paragraphs, the first under 60 words".

> **Watch out:** a number alone does not control density. "Under 120 words" can be met by a string of fragments that a reader cannot follow. Pair the count with the content that must appear, such as "the decision, the cost and the deadline, each in one sentence".

---

## Length Bias in Training and Judging

### Preference training can reward length

**Study card — Singhal, Goyal, Xu and Durrett (2023), "A Long Way to Go: Investigating Length Correlations in RLHF" (arXiv 2310.03716; COLM 2024)**

- **Design:** reward models trained on helpfulness preference data were examined for how their reward related to response length.
- **Results:**
  - length correlated strongly with reward;
  - improvements in reward were largely driven by increasing length;
  - a reward based purely on length reproduced most of the RLHF improvements over supervised fine-tuned models.
- **Conclusion:** a learned preference signal can encode "longer is better" even when nobody intended that rule.

> **Definition — Reward model:** a model trained to score candidate responses so that a preferred response receives a higher score than a rejected one.

- **Implication for the writer:** a model tuned with such signals may carry a tendency toward length. This is a plausible contributor, not a measured fact about any particular product, so the only safe response is to bound length explicitly and test the result.

### Automatic judges favour longer outputs

**Study card — Dubois, Galambosi, Liang and Hashimoto (2024), "Length-Controlled AlpacaEval: A Simple Way to Debias Automatic Evaluators" (arXiv 2404.04475)**

- **Finding:** automatic LLM-based evaluators favour longer outputs.
- **Title of the study:** a simple way to debias automatic evaluators; the study reports that evaluators favour longer outputs..
- **Significance:** an evaluation that compares two drafts with a model judge can be decided by length before quality is considered.

> **Watch out:** when a model judge asks "which answer is better?", the longer draft often wins even when the shorter one is more accurate or more useful. Test this directly: take the winning draft, trim it to the same content in fewer words, and see whether the verdict changes.

### What length bias does to a comparison

**Worked example (illustrative): comparing two prompt variants for weekly customer updates**

*Illustrative figures.* Prompt B wins most head-to-head comparisons. Before concluding that B is better, the team measures the word counts.

1. **Record the lengths.** Prompt A averages about 140 words; prompt B averages about 320 words.
2. **Separate length from quality.** Ask reviewers to rate only the updates that fall within a shared bound of 150 words.
3. **Compare on the same bound.** Within the bound, the two prompts score similarly on accuracy and tone.
4. **Conclude.** The apparent advantage of B came from length, not from a better specification.

> **Remember:** compare prompt variants only when their length is comparable, or when the bound is part of the test.

### Case study (illustrative): support replies that grew

- **Situation:** a support team generated draft replies to customer emails and used a model judge to choose between two prompt variants.
- **Problem:** the variant that won most tests produced replies about twice as long, and agents spent more time trimming them.
- **Diagnosis:**
  - the prompt asked for "a complete, helpful reply", which reviewers did not define;
  - the judge preferred the longer drafts in a side-by-side test;
  - nobody had counted the words.
- **Actions:**
  1. The prompt was rewritten to specify a limit of 120 words, a greeting, one answer and one next step.
  2. A word counter was added to the test set, excluding the signature block.
  3. The model judge was used only for accuracy, with each pair presented in both orders.
- **Result (illustrative):** the replies fell within the bound on the test set, and agents reported less trimming. The variant that won the old comparison lost the new one on accuracy.
- **Side effects:** a few complex complaints needed more than 120 words to answer, and agents sometimes sent a second message. The team added a rule for escalation.
- **Lesson:** a length preference inside a judge can select for length. Count, bound and test the bound before choosing a winner.

---

## Budgets for Each Part of an Output

### Allocating a total among parts

- Start with the total that the reader will accept, then divide it before writing.
- Assign each part a share: the answer, the reasons, the caveat and the next step.
- Reserve a fixed slot for any part that must not be dropped, such as a date, a legal caveat or an owner's name.
- Leave headroom below each cap. Models can overshoot limits on some inputs, so a budget set exactly at the limit may fail.
- Bound each item as well as the total. A limit of "120 words across three reasons" lets one reason take most of the space, while "each reason under 40 words" keeps them balanced.

**Figure 2.** A 300-word answer divided into four budgeted parts (schematic; budgets are illustrative, not measured).

![Figure 2. A 300-word answer divided into four budgeted parts (schematic; budgets are illustrative, not measured)](fig-G7-part-budget.svg)

> **Key point:** a budget protects the parts that a long answer would otherwise crowd out. The part most often lost is the caveat, which is why it needs a reserved slot.

### Trimming a draft versus regenerating it

- **Trimming** keeps the content of an output that is slightly over the bound. It is faster, but it can break a sentence or remove the one caveat the reader needed.
- **Regenerating** with the same bound often produces a different output with a different length. An overrun can move rather than disappear.
- **A targeted trim** is more reliable than a general one: "remove the least important of the three reasons, keep the caveat, and stay under 300 words."

**Figure 3.** Drafting, counting and trimming an output against a countable bound (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant W as Writer
    participant M as Model
    participant C as Counter
    participant R as Reader
    W->>M: Request with bound and counting rule
    M-->>W: Draft
    W->>C: Count body text, excluding headings
    C-->>W: Count and parts present
    alt Within bound and caveat present
        W->>R: Accept and send
    else Over bound
        W->>M: Targeted trim, keep the caveat
        M-->>W: Revised draft
        W->>C: Count again
    end
```

---

## Counting with a Tool, Not by Eye

### Why the eye is unreliable

- Judging length by eye is unreliable, particularly for text longer than a paragraph.
- Two readers who do not share a counting rule will disagree about the same output.
- A counter fixes the rule once, applies it to every output, and records the result for later comparison.

### Verifiable instructions

**Study card — Zhou, Lu, Mishra, Brahma, Basu, Luan, Zhou and Hou (2023), "Instruction-Following Evaluation for Large Language Models" (IFEval; arXiv 2311.07911)**

- **Design:** about 500 prompts containing 25 types of verifiable instructions, each of which can be checked automatically.
- **Method:** because each instruction is checkable by a program, compliance can be graded without a model judge.
- **Significance:** a length requirement written as a count can likewise be graded by a program. That avoids judge bias for the requirement, and the same rule can be reused across a whole test set.

> **Watch out:** a counter counts exactly what it has been told to count. If the reader's rule excludes headings and the script includes them, the script will report failures that are not failures, or pass outputs that are too long for the reader.

**Worked example (illustrative): a counting rule for a board briefing**

1. **Define the body.** The count covers the summary paragraph and the bullets, excluding the title, the date line and the signature.
2. **Choose the tool and the rule.** Use one counter, set to count words in the body, with hyphenated terms counted as one word.
3. **Run the same rule on every output.** Count all drafts in a test set of ten briefings, including short inputs and long ones.
4. **Record the result.** Store the count, the rule and the model settings alongside each output.
5. **Check the boundary cases.** Briefings near the bound are read by a person, because a counter cannot judge whether the caveat was dropped.

**Figure 4.** Reward score and useful information as length increases in a preference-trained model (schematic; not plotted from a single dataset).

![Figure 4. Reward score and useful information as length increases in a preference-trained model (schematic; not plotted from a single dataset)](fig-G7-length-reward.svg)

**Figure 5.** The length-control toolkit and the question each technique answers.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
mindmap
  root["Length control"]
    units["Which unit will be counted"]
      words["Words with a counting rule"]
      items["Items with a limit each"]
    budgets["How the total is shared"]
      parts["Budget for each part"]
      slots["Reserved slot for the caveat"]
    counting["Who counts and how"]
      tool["A counter with one rule"]
      record["Count stored with the output"]
    judging["Is the judge biased"]
      swap["Swap the drafts and compare"]
      trim["Trim the winner and compare again"]
```

---

## Open Questions

- **How far does length bias persist in newer training methods?**
  - The studies cited examined earlier systems; the size of the effect in current models is not settled.
- **Can length control in judges remove other biases?**
  - Adjusting for length addresses one bias. Whether it also reduces the influence of answer position and writing style is less clear.
- **How should minutes of speech be converted into words reliably?**
  - Pace, pauses, translation and the speaker's delivery all vary, and no single conversion suits every case.
- **Should a length bound ever be left out?**
  - Some tasks, such as open exploration, need depth more than brevity. Deciding when a bound would harm the answer remains a judgement.

---

## Summary

- A **countable bound** names a unit the reader can count: words, sentences, items, paragraphs or minutes of speech.
- Each unit controls something and misleads about something else. State the counting rule and what the bound applies to.
- Models stop where text looks complete, and long inputs can call forth long replies, so length must be bounded explicitly.
- Vague words such as "brief" and "thorough" have no fixed meaning; replace them with counts and scope.
- **Preference training** can reward length: reward models correlated strongly with length in the studies cited.
- **Automatic judges** favour longer outputs, so comparisons can be decided by length before quality is considered.
- Compare prompt variants only at comparable length, or with the bound built into the test.
- Allocate a total among parts, bound each item, keep headroom and reserve a slot for anything that must not be cut.
- Trim with a targeted instruction; regenerating with the same bound may move the overrun.
- Count with a tool and one stated rule, and record the count with the output.
- IFEval-style verifiable instructions show that a count can be checked by code, which avoids judge bias for that requirement.

---

## Self-Check

1. Why is "keep it short" a weak length instruction, and what would make it countable?
2. Compare words, sentences and items as units. Which would you choose for a set of five risks, and why?
3. A requirement says "120 words and five bullets". Explain why these two constraints can conflict.
4. Why can a long source produce a long reply, and what does this imply for the bound?
5. Describe the Singhal and colleagues finding on length and reward, and say why it matters to a prompt writer.
6. What did Dubois and colleagues find about automatic judges, and how would you test a judge for length preference?
7. A prompt variant wins a comparison and its outputs are twice as long. What should you check before accepting the result?
8. Allocate 240 words across an answer, a set of reasons, a caveat and a next step. Justify your split.
9. Why should a caveat sometimes receive a reserved slot rather than a share of a general total?
10. Compare trimming a draft with regenerating it under the same bound. When would you prefer each?
11. A counter reports 140 words, but the reader's rule excludes headings and the output has 30 words of heading. What should be reported, and what should be checked?
12. A team wants a model judge to decide whether a briefing is too long. Propose a safer design that combines a counter and a judge.

### Answer Key

1. "Short" has no fixed meaning, so each reader and each output interprets it differently. A countable version names a unit and a limit, for example "under 120 words in the body, excluding headings".
2. Words measure overall size but are sensitive to the counting rule. Sentences measure rhythm but depend on punctuation and lists. Items suit a set of five risks because a reader scans them. Items alone do not limit how long each risk is, so pair the count with a limit per item.
3. Five bullets of 30 words each total 150 words, so the total of 120 cannot be met with five bullets of that size. A writer must either lower the bullet limit or change the total.
4. The continuation of a long source often reads as complete only after much of the source has been covered. Without a bound the model follows that pattern, so the bound must be written explicitly and tested on long inputs.
5. Singhal and colleagues found that reward models correlated strongly with length, that much of the reward gain was tied to longer responses, and that a length-only reward reproduced most of the gains. For a prompt writer, this suggests that a model tuned this way may lean toward length, so explicit bounds are necessary.
6. Automatic judges that are language models favour longer outputs. To test a judge, take a winning draft, trim it to the same content in fewer words, and see whether the verdict changes; also check both presentation orders.
7. Check whether the two prompts were compared at comparable lengths. Re-run the comparison within a shared bound, and look for quality differences that persist at equal length.
8. One reasonable split is 80 words for the answer, 100 for the reasons, 30 for the caveat and 30 for the next step. The caveat and next step are kept short and the reasons receive the most space because they carry the argument. Any split is acceptable if each part is justified and the total is counted.
9. A caveat is the part most likely to be dropped when a long answer crowds out other content. A reserved slot guarantees that it appears even when the other parts grow.
10. Trimming keeps the content and is faster, but it can break sentences or remove a needed caveat. Regenerating can move the overrun to a different part. Trim with a targeted instruction when the draft is close to the bound; regenerate when the structure itself is wrong.
11. Report the body count of 110 words under the reader's rule, and also record the full count with the rule. Check that the headings are not part of the reader's measure and that the body still meets the bound.
12. Use a counter for the length requirement, which is a verifiable instruction, and reserve the judge for content that a counter cannot check, such as whether the decision is clear. Run the judge with swapped orders and spot-check its verdicts against human reviewers.

---

## Glossary

| Term | Meaning |
|---|---|
| Counting rule | The stated definition of what a counter includes, such as whether headings or hyphenated words count. |
| Countable bound | A limit stated in a unit that a reader can count without judgement. |
| Length bias | A tendency of a model, a training signal or a judge to favour longer outputs. |
| Length-controlled comparison | A comparison in which outputs are matched for length, or the verdict is adjusted for length. |
| Minutes of speech | A unit for spoken output, converted into words through a rate measured on the speaker. |
| Reserved slot | A fixed place in an output for a part that must not be dropped, such as a caveat. |
| Reward model | A model trained to score responses according to preference data. |
| Token | A unit of text, often part of a word, that a model reads and produces. |
| Verifiable instruction | An instruction whose compliance can be checked by a program, such as a word count. |
| Word budget | The number of words allowed for a whole output or for one part of it. |
