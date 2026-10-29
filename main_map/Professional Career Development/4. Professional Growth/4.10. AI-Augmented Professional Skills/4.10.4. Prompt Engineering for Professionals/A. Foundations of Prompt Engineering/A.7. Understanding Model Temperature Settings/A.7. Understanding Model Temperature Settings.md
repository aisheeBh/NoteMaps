# A.7. Understanding Model Temperature Settings

A marketing executive uses the same prompt to generate product descriptions and to extract prices from supplier sheets. The descriptions vary pleasingly from one run to the next; the extracted prices also vary, and one run invents a discount that is not in the sheet. The prompt is the same in both cases. What differs is the task, and the setting that controls how much the model varies its choice of words is one the executive has never looked at.

> **Definition — Temperature:** a setting that controls how strongly the model's next-token probabilities are concentrated on the most likely options. Lower values concentrate the choice; higher values spread it.

> **Definition — Top-p (nucleus sampling):** a setting that restricts the choice of the next token to the smallest set of tokens whose probabilities add up to a chosen threshold.

**Why it matters**

- The setting changes how much outputs vary between runs, which affects both the usefulness and the risk of a prompt.
- Different tasks need different amounts of variation. Extraction needs little; idea generation can use more.
- Many people never adjust the setting, so their results reflect whatever default the tool applies, which they may not know.
- The setting does not make an output correct. It changes which continuations are chosen, not whether they are supported by the material.

---

## What the Setting Does

### From scores to probabilities

- At each step, the model produces a score for every possible next token. These scores are converted into probabilities.
- Temperature rescales the scores before the conversion. A low temperature makes the most likely token much more probable than the rest; a high temperature narrows the gap, so less likely tokens are chosen more often.
- The effect is strongest at the points in an output where several continuations are almost equally plausible.

> **Key point:** temperature does not change what the model knows. It changes how the model chooses among what it already considers plausible.

### Choosing among the most likely tokens

- Top-p limits the choice to a set of likely tokens. The set is the smallest group whose probabilities add up to the threshold.
- A low threshold restricts the choice to a few options; a high threshold allows more.
- Many tools expose temperature, top-p or both. Because each reshapes the same kind of variation, changing both at once makes their separate effects hard to read.

**Figure 1.** How a temperature setting reshapes the probabilities of candidate next tokens (schematic).

![Figure 1. How a temperature setting reshapes the probabilities of candidate next tokens (schematic)](fig-A7-temperature-reshaping.svg)

### The pipeline in order

**Figure 2.** The order in which scores, temperature, top-p and sampling act on each token.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    S["Model scores every<br/>possible next token"]
    T["Temperature rescales<br/>the scores"]
    P["Scores become<br/>probabilities"]
    N["Top-p keeps the<br/>likely group"]
    C["One token is sampled<br/>from the group"]
    A["Token appended<br/>and the loop repeats"]

    S ==> T ==> P ==> N ==> C ==> A

    class S detail
    class T accent
    class P key
    class N accent
    class C core
    class A good
```

---

## What the Setting Does Not Do

- **It does not make output deterministic.** A low setting reduces variation but does not guarantee identical output.
- **It does not add knowledge.** A model at any setting can produce a confident, wrong answer.
- **It does not repair a weak prompt.** Changing the setting cannot fix an undefined category or a missing exit.
- **Its range and defaults are not universal.** The permitted range, the default and whether the setting is exposed at all differ between providers and models, and they can change over time.

**Study card — Atil and colleagues (2024), "Non-Determinism of 'Deterministic' LLM Settings" (arXiv 2024)**

- **Design:** five language models were configured to be deterministic, and each was run on eight common tasks over ten runs, with the variation in answers measured.
- **Finding:** accuracy varied across runs by up to 15 per cent for naturally occurring runs. None of the models gave fully repeatable accuracy across all tasks, let alone identical output strings.
- **Significance:** a deterministic-looking setting does not remove variation. Repeated testing is needed to know how much a prompt varies.
- **Caveat:** the 15 per cent figure is an upper bound on the variation reported, not a typical value. The study's measures and versions should be read with care.

> **Watch out:** a setting labelled deterministic is not a guarantee of identical results. Judge reliability by the spread across repeated runs, not by a single run.

---

## Choosing a Setting by Task

A beginner can choose a starting point by the kind of output the task requires.

**Table 1.** Starting points for the setting by kind of task, with the reason for each. Settings are relative, because ranges differ between tools.

| Kind of task | Starting point | Reason |
|---|---|---|
| Extraction of values from a source | Low | One correct answer; variation is a risk |
| Classification into fixed categories | Low | Consistency across inputs matters most |
| Summarising a document faithfully | Low to moderate | Faithfulness matters; some phrasing variety is harmless |
| Drafting standard business text | Moderate | Some variety is acceptable; tone must stay controlled |
| Brainstorming options | Higher | Variety is the purpose, and each option is then judged |
| Creative drafting with review | Higher | Variety is valued, and the output is treated as a draft |

> **Key point:** the more an output must be exactly right and repeatable, the lower the setting should be; the more an output is a draft to be selected from, the higher it can be.

**Figure 3.** The choice of starting setting by the cost of variation and the value of variety (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    Q1{"Is there one correct answer<br/>the output must match?"}
    Q2{"Is the output used directly<br/>by a downstream step?"}
    Q3{"Is variety the purpose<br/>of the output?"}
    LO["Start low<br/>and measure spread"]
    MO["Start moderate<br/>and review each output"]
    HI["Start higher<br/>and select among drafts"]
    RS["Repeat runs on the test set<br/>before any setting is adopted"]

    Q1 -- "yes" --> LO
    Q1 -- "no" --> Q2
    Q2 -- "yes" --> LO
    Q2 -- "no" --> Q3
    Q3 -- "no" --> MO
    Q3 -- "yes" --> HI
    LO ==> RS
    MO ==> RS
    HI ==> RS

    class Q1,Q2,Q3 key
    class LO caution
    class MO detail
    class HI accent
    class RS good
```

---

## Measuring the Effect

The way to learn a setting is to measure it. A simple procedure is enough for a beginner.

1. Fix a test set of at least ten inputs, including typical and awkward cases.
2. Choose two or three settings, such as a low, a moderate and a higher value.
3. Run each setting several times on each input, keeping every other part of the prompt the same.
4. Score each output against the written standard, and record the spread of scores for each setting.
5. Choose the setting with the best combination of accuracy and consistency for the task, and record the choice with the prompt version.

**Figure 4.** Spread of scores on one test input across three settings (illustrative figures).

![Figure 4. Spread of scores on one test input across three settings (illustrative figures)](fig-A7-spread-by-setting.svg)

**Worked example (illustrative): choosing a setting for price extraction**

- **Situation:** a procurement analyst extracts unit prices from supplier sheets into a fixed table.
- **Test:** three settings, each run five times on twenty sheets, including sheets with discounts and missing prices.
- **Scoring:** each extracted price is checked against the sheet; invented values count as errors.
- **Result (illustrative):** the low setting produced the same table on repeat runs and no invented prices; the higher setting produced occasional invented discounts.
- **Decision:** the low setting, with the instruction to write *not stated* for any missing price, recorded as version 2 of the prompt.

> **Remember:** a setting is chosen by measuring the spread on a test set, not by a single impression.

---

## Case Study (illustrative): Two Settings in One Team

- **Situation:** a regional consultancy used one prompt template for two purposes: drafting proposal sections and pulling figures from client reports.
- **Problem:** figures in the proposals varied between runs, and one proposal quoted a growth rate that appeared in no report. The team also found the proposal drafts repetitive when generated at the same setting.
- **Diagnosis:**
  - a single template and a single setting were used for two tasks with opposite needs;
  - the figure extraction was never tested for repeatability;
  - the team judged the proposal drafts on a single run each.
- **Actions:**
  1. Split the template into two prompts, one for extraction and one for drafting.
  2. Set the extraction prompt to the low setting and required *not stated* for any absent figure.
  3. Set the drafting prompt higher, with a reviewer checking every figure against its report.
  4. Tested each setting on a fixed set of reports and proposals over several runs.
- **Result (illustrative):** the extraction prompt gave the same figures across runs on the test reports, and the drafts varied in phrasing while the figures stayed linked to their sources.
- **Side effects / caveats:** splitting the prompts doubled the number of prompts to maintain, and the reviewer step took time.
- **Lesson:** one setting cannot suit both precise extraction and varied drafting. Separate tasks need separate settings, tested separately.

**Figure 5.** How the consultancy split one template into two tested prompts.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    M["One template for two tasks<br/>at one setting"]
    F1["Invented growth rate<br/>and unstable figures"]
    SP{"Split the template<br/>by task"}
    EX["Extraction prompt<br/>low setting, not stated allowed"]
    DR["Drafting prompt<br/>higher setting, reviewer checks figures"]
    TE["Each prompt tested<br/>on its own set over several runs"]
    OK["Two recorded versions<br/>with their settings"]

    M ==> F1 ==> SP
    SP ==> EX
    SP ==> DR
    EX ==> TE
    DR ==> TE
    TE ==> OK

    class M,F1 caution
    class SP key
    class EX accent
    class DR detail
    class TE key
    class OK good
```

---

## A Worked Calculation (Illustrative)

The effect of temperature can be followed through a small calculation. Suppose that, at one step, a model has four candidate tokens with illustrative scores of 2.0, 1.0, 0.5 and 0.0. Each probability is found by taking the exponential of a score, divided by its temperature, and dividing by the sum of all such values.

- **At temperature 1:** the exponentials are approximately 7.39, 2.72, 1.65 and 1.00, giving probabilities of about 0.58, 0.21, 0.13 and 0.08.
- **At temperature 0.5:** each score is divided by 0.5, so the exponentials are approximately 54.6, 7.39, 2.72 and 1.00, giving probabilities of about 0.83, 0.11, 0.04 and 0.02.
- **At temperature 2:** each score is divided by 2, so the exponentials are approximately 2.72, 1.65, 1.28 and 1.00, giving probabilities of about 0.41, 0.25, 0.19 and 0.15.

The leading token holds about 0.83 of the probability at the low setting and about 0.41 at the high one. Nothing about the candidates has changed; only the shape of the distribution has.

> **Formula — Temperature scaling:** probability of token i equals exp(score of i ÷ T) divided by the sum over all tokens j of exp(score of j ÷ T), where T is the temperature. A smaller T widens the gaps between probabilities; a larger T narrows them.

Top-p then acts on the distribution. At temperature 1, the probabilities in descending order are about 0.58, 0.21, 0.13 and 0.08. A top-p threshold of 0.9 keeps the smallest group whose total reaches 0.9. The first three tokens sum to about 0.92, so the fourth is excluded.

At temperature 0.5, the same threshold keeps only the first two tokens, because 0.83 plus 0.11 already exceeds 0.9. The two settings therefore interact: a low temperature shrinks the group that top-p can admit.

> **Watch out:** these numbers are illustrative. A real model chooses among very many candidate tokens, and its scores are produced by training, not by the author. The calculation shows the mechanism, not the behaviour of a particular model.

## Choosing Settings When Tools Differ

- **Read the tool's own description.** Ranges, defaults and the meaning of each value are set by the tool, and an ordinary-sounding number can mean something different elsewhere.
- **Do not transfer a setting by number.** A value that gave stable extraction in one tool may give different spread in another, so the measurement is repeated in the new tool.
- **Record the setting with the output.** A result without its setting cannot be compared with a later one.
- **Expect change.** Providers can alter defaults or retire settings, so a setting chosen once is a current decision, not a permanent one.

## Open Questions

- **How much of the variation between runs can be controlled by settings alone?**
  - Atil and colleagues show that settings do not remove variation in every case; the causes of residual variation are not fully understood.
- **Will exposed settings remain stable across model versions?**
  - Ranges, defaults and availability change. A setting tuned on one version may behave differently on another.
- **How should variety be measured for creative tasks?**
  - Consistency is easy to score; the value of variety is harder to define and to test.

---

## Summary

- **Temperature** rescales a model's next-token scores, so that lower values concentrate the choice on the most likely tokens and higher values spread it.
- **Top-p** restricts the choice to a group of likely tokens whose probabilities add up to a threshold.
- The setting changes variation between runs; it does not add knowledge or repair a weak prompt.
- Ranges and defaults differ between tools and change over time, so a setting must be understood in its own context.
- Atil and colleagues (2024) found accuracy variation of up to 15 per cent across runs of models configured to be deterministic, so repeated testing is needed.
- Use low settings for extraction and classification, moderate settings for faithful drafting and higher settings where variety is the purpose.
- Learn a setting by measuring the spread on a fixed test set, and record the choice with the prompt version.

---

## Self-Check

1. Define temperature and top-p in plain language. How do they differ?
2. Explain why a lower temperature concentrates the choice on the most likely tokens.
3. Why does a setting not add knowledge to a model?
4. What did Atil and colleagues (2024) report about models configured to be deterministic? Why is the 15 per cent figure an upper bound?
5. List three situations where a low setting is appropriate and say why.
6. Why might a brainstorming task use a higher setting, and what must happen to the outputs afterwards?
7. In the consultancy case study, why was one setting unsuitable for two tasks?
8. Describe a five-step procedure for measuring the effect of a setting on one task.
9. A tool offers only a single creativity slider with no stated range. What questions would you ask before using it for extraction?
10. Why is judging a setting by one run misleading?
11. In the worked example, which result decided the setting, and why was *not stated* part of the decision?
12. A colleague proposes adjusting both temperature and top-p at once to fine-tune output. What is the risk, and what would you suggest instead?

### Answer Key

1. Temperature rescales the model's scores so that the choice of the next token is more or less concentrated on the most likely options. Top-p limits the choice to the smallest group of likely tokens whose probabilities add up to a threshold. Temperature reshapes all probabilities; top-p trims the set of options.
2. Lowering the temperature makes the scores more separated after conversion, so the most likely token becomes much more probable than the others, and it is chosen more often.
3. The setting changes how choices are made among tokens the model already considers plausible. It does not add facts or verify claims.
4. Five models configured to be deterministic, tested on eight tasks over ten runs, showed accuracy variation of up to 15 per cent, and none gave fully repeatable accuracy across all tasks. The figure is a maximum observed in that study, not a typical or guaranteed value.
5. Extraction of prices from a source, classification into fixed categories and faithful summarising. In each, one correct answer or consistent categorisation matters, so variation is a risk.
6. Brainstorming values variety, so a higher setting produces a wider range of options. The outputs must then be selected and checked, because variety brings more weak options too.
7. Extraction needs repeatability and drafting benefits from variety, so one setting cannot serve both. The team needed separate prompts with separate settings, each tested on its own.
8. Fix a test set; choose two or three settings; run each several times on each input; score against the standard; choose the setting with the best combination of accuracy and consistency, and record it.
9. Ask what the range is and what the default is, how it maps to the setting's behaviour, whether a low value gives repeatable output on a test set, and whether the tool records its settings with each run.
10. A single run may happen to be correct or incorrect, and it reveals nothing about the spread. Judging by spread across several runs shows whether the setting is reliable.
11. The low setting produced the same table on repeat runs and invented no prices, whereas the higher setting produced occasional invented discounts. *Not stated* was part of the decision because a missing price would otherwise be filled with plausible invention.
12. Adjusting both changes the same kind of variation twice and makes the effect hard to attribute. Adjust one at a time, measure the spread, and record the setting with the prompt version.

---

## Glossary

| Term | Meaning |
|---|---|
| Deterministic setting | A configuration intended to produce the same output for the same input, which does not guarantee identical results. |
| Probability distribution | The set of probabilities assigned to all possible next tokens at one step. |
| Sampling | Choosing a token at random according to its probability, within the limits set by the settings. |
| Spread | The range of scores or outputs across repeated runs of one prompt and setting. |
| Temperature | A setting that controls how concentrated the choice of the next token is. |
| Top-p | A sampling setting that restricts choices to the smallest group of likely tokens whose probabilities reach a threshold. |
| Variation | Differences in output between runs of the same prompt. |
