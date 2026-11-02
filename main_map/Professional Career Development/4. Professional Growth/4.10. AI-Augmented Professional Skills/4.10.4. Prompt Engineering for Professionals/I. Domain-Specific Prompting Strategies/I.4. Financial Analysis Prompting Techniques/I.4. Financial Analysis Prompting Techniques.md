# I.4. Financial Analysis Prompting Techniques

A finance analyst asks an AI model for the current ratio of a company from its balance sheet. The reply is a clean, confident figure of 1.7, with a short explanation. The balance sheet gives 1.5. The model did not look the number up or work it out; it produced the most plausible-looking figure for the question. A colleague who recalculates the ratio from the source catches the error, but only because she knew to check.

Financial work is numerical, dated, defined and accountable. Each figure belongs to a period, a unit, an accounting basis and a source, and a decision often rests on a small difference between two of them. Prompting for financial analysis therefore means specifying those features precisely, keeping calculation separate from explanation, requiring every figure to trace back to its source, and testing the result against identities that must hold. The professional who signs the analysis remains responsible for it.

> **Definition — Financial analysis prompting:** the design of instructions and supplied material for a language model so that its output on financial questions (extracting, calculating, comparing, forecasting or summarising) is traceable to stated inputs, computed by a method that can be checked, and presented with the caveats a competent analyst would require.

**Why it matters**

- Financial figures are meaningful only with their context: currency, scale, period, accounting basis and definition.
- A single wrong input can change a decision, a covenant test, a tax position or a published result.
- Financial documents are long, cross-referenced and full of qualified statements, which invites confident summaries that drop the qualifications.
- Financial outputs are reused in board packs, lender reports, client letters and audit files. An error travels with them.
- The duties of diligence, accuracy and a reasonable basis apply to AI-assisted work exactly as they apply to any other analysis.

---

## Why a Model Should Not Be Trusted With Arithmetic

### What a language model does with a number

- A language model produces text by generating the most probable continuation of the text it has received. It does not hold a ledger, run a formula or check a total unless a separate mechanism does so.
- A number in an answer is therefore a generated token. It may be right, but nothing in the generation process guarantees it.
- Errors gather where a professional most needs accuracy: rounding, sign conventions, long sums, percentages of percentages and ratios that combine several inputs.
- A fluent explanation of a calculation does not show that the calculation was performed correctly. The explanation can be a reasonable-looking account of a method that ends in a wrong result.

> **Watch out:** a worked calculation in the answer is not evidence that the calculation was done. Check the final figure against the inputs, not against the model's narration of its steps.

### Separate calculation from explanation

The reliable pattern gives each part of the work to the component best suited to it.

- **Reading and extraction** of figures from a document can be done by the model, provided each figure is quoted with its location.
- **Calculation** is done by a spreadsheet formula, a short script or a calculator whose method the analyst can inspect.
- **Explanation** of what the numbers mean is drafted by the model, but only from the calculated figures and their stated inputs.

**Figure 1.** Routing each part of a financial task to the component suited to it.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    Q["Financial question<br/>with units, periods and definitions"]
    E["Extraction<br/>model copies figures with locations"]
    C["Calculation<br/>spreadsheet or script with visible formulas"]
    V{"Do the calculated figures<br/>reconcile to the source?"}
    N["Explanation<br/>model drafts commentary from calculated figures"]
    F["Return to the source<br/>and correct the input"]
    R["Human review of figures<br/>and of every interpretation"]

    Q ==> E ==> C ==> V
    V -- "no" --> F
    F -. "re-extract" .-> E
    V -- "yes" --> N ==> R

    class Q core
    class E,C,V key
    class N detail
    class F caution
    class R good
```

This split follows a principle shown in research on program-aided prompting. Gao and colleagues (2023), in *PAL: Program-aided Language Models* (ICML 2023), had a language model translate a word problem into short programme steps, while a Python interpreter carried out the computation. The model handled reading and decomposition; the interpreter handled the arithmetic. In financial work the same split makes every figure traceable to a formula rather than to a model's fluency.

**Study card — Gao and colleagues (2023), *PAL: Program-aided Language Models* (ICML 2023)**

- **Design:** language models were prompted to write intermediate programme steps for reasoning problems, and a Python interpreter executed them. The approach was compared with prompting the same kind of model to reason in natural language.
- **Finding:** delegating computation to an interpreter improved accuracy on arithmetic and symbolic reasoning benchmarks.
- **Significance:** the model's role can be limited to specifying what to compute, and the computation can then be inspected and rerun.
- **Caveat:** the benchmarks were mathematical, not drawn from financial statements. The principle transfers; the size of the benefit in finance must be tested locally.

> **Remember:** if a number will be used, decided upon or published, it should come from a calculation whose formula is written down and can be reproduced.

---

## Supplying the Financial Facts Precisely

A prompt for financial analysis is a specification of the numbers themselves. Each of the following must be stated, or the model will assume it.

### Units, scale and signs

- **Currency:** state it, and say whether figures are reported in a reporting currency or have been converted.
- **Scale:** thousands, millions or billions. A prompt that gives "revenue of 4,200" leaves open whether that means 4,200 pounds or 4.2 million pounds.
- **Sign convention:** whether costs, outflows and adverse variances are positive or negative.
- **Percentages:** whether a figure is a percentage, a fraction or a change in percentage points.

> **Example:** "All figures are in thousands of pounds sterling. Costs are shown as positive numbers. A positive variance is adverse." One sentence like this prevents most of the sign errors seen in practice.

### Periods and dates

- **Period:** the financial year, quarter or month, with its start and end dates.
- **Year-end:** companies have different year-ends. A comparison across companies must align the periods or state the mismatch.
- **Restated figures:** a prior-year figure may have been restated. The prompt should say which version is supplied.
- **Forecast or actual:** a budget, a forecast and an actual result must never be mixed silently in one table.

### Definitions

Financial terms have more than one accepted meaning. The prompt should name the definition in use and, where it matters, write out the formula.

| Measure | Common formula | Where definitions differ |
|---|---|---|
| Current ratio | Current assets ÷ current liabilities | Which balances are classed as current is a matter of the company's own presentation |
| Quick ratio | (Current assets − inventories) ÷ current liabilities | Some analysts also exclude prepayments or other slow-moving items |
| Debt-to-equity | Borrowings (or total liabilities) ÷ total equity | Whether lease liabilities and other provisions are included |
| EBITDA | Operating profit plus depreciation and amortisation | Adjustments for one-off items differ between companies |

> **Key point:** write the formula into the prompt. A ratio named without its formula is a request the model will answer in its own way, and the answer may not match the one the reader expects.

### Accounting basis

- **Framework:** figures may follow IFRS, US GAAP, UK GAAP or a management basis. Results and classifications can differ between them.
- **Audited or unaudited:** an audited annual report, a management account and a draft are different kinds of evidence and should be labelled as such.
- **Alternative measures:** non-statutory measures are management's presentation and need a reconciliation to the statutory figure before they are compared.
- **Currency translation:** the translation method affects comparisons across foreign subsidiaries.

### Source documents

- Supply the exact document, version and date.
- State which statement is authoritative. The income statement, balance sheet and cash-flow statement are the primary sources; a management narrative explains them but does not replace them.
- Where a question concerns a note to the accounts, identify the note by its title or number.

---

## Requiring Traceable Figures

Traceability is what makes a financial claim checkable. Every figure should carry a record of where it came from and how it was derived.

### Three kinds of claim

A financial answer mixes three kinds of claim, and each needs a different standard of proof.

1. **Source figures** are copied from a named place, such as a table, a line item and a page.
2. **Derived figures** are calculated from source figures by a stated formula.
3. **Interpretations** explain what the figures suggest. They require evidence and professional judgement, and they should be stated as views rather than facts.

**Figure 2.** The three kinds of claim in a financial answer, each traceable to the one before it.

![Figure 2. The three kinds of claim in a financial answer, each traceable to the one before it](fig-I4-claim-levels.svg)

A prompt can require this structure directly. It asks for each figure to be returned with its source location, each derived figure with its formula and inputs, and each interpretation under a separate heading. The reader can then see which statements are copied, which are computed and which are opinions.

- **Useful instruction:** "For each figure, give the table and line item it was taken from. If a figure is not stated in the supplied document, write 'not stated' rather than estimating it."
- **Why the last sentence matters:** a model asked for a figure that is absent from the source will often produce a plausible one. Permitting the answer "not stated" removes the pressure to invent.

> **Watch out:** a location reference generated by a model can also be wrong. The page or table number has to be checked against the document, just as the figure does.

### Quoting rather than paraphrasing

- Ask for exact quotation of the sentence that contains a qualified statement, such as "subject to", "may", "is not expected to" or "except as disclosed".
- Paraphrase tends to drop qualifications, and the dropped qualification is often the most important part of a disclosure.
- Quotation is also the fastest way for a reviewer to confirm that the model's summary says what the document says.

---

## Testing Consistency

Some relationships in financial statements must hold. They offer a cheap check on any output that reports several figures together.

### Identities and reconciliations

- **Balance sheet identity:** assets equal liabilities plus equity. If the model reports totals that do not satisfy the identity, at least one input or total is wrong.
- **Subtotals:** current assets plus non-current assets must equal total assets; the components of each subtotal must sum to it.
- **Cash reconciliation:** the change in cash over a period should reconcile to the cash-flow statement's net movement, allowing for any stated effects of exchange rates.
- **Ratios recomputed:** each ratio stated in the answer is recalculated from the inputs stated beside it.
- **Narrative against tables:** any number in the commentary is checked against the table it claims to come from.

The checks above are arithmetic. They do not establish that the inputs are correct or that the accounting treatment is right. A check can pass on figures that are consistently wrong, which is why source-tracing and human review remain necessary.

**Figure 3.** Consistency checks applied to a model's financial output before any reliance on it.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    O["Model output with figures,<br/>ratios and commentary"]
    B{"Does assets equal<br/>liabilities plus equity?"}
    S{"Do components sum<br/>to stated subtotals?"}
    R{"Does every ratio match<br/>its recomputed value?"}
    N{"Does commentary match<br/>the cited table?"}
    X["Reject or query the output;<br/>return to the source document"]
    H["Human review against the source,<br/>the accounting basis and the question"]
    G["Accept for review<br/>with traceable figures"]

    O ==> B
    B -- "no" --> X
    B -- "yes" --> S
    S -- "no" --> X
    S -- "yes" --> R
    R -- "no" --> X
    R -- "yes" --> N
    N -- "no" --> X
    N -- "yes" --> H ==> G

    class O core
    class B,S,R,N key
    class X caution
    class H accent
    class G good
```

> **Key point:** a failed check is a signal to go back to the source, not to ask the model to correct itself. A model asked to fix its own arithmetic often produces a different wrong figure.

---

## A Worked Ratio Example

**Situation (illustrative):** an analyst is asked to compare the liquidity of an invented company, Harbour Tools Ltd, across two year-ends. The source is its audited balance sheet, figures in thousands of pounds sterling.

**Illustrative inputs**

| Balance (£ thousands) | 31 March 2025 | 31 March 2026 |
|---|---|---|
| Current assets | 3,900 | 4,200 |
| of which inventories | 1,100 | 1,500 |
| Current liabilities | 2,300 | 2,800 |
| Borrowings and other debt | 2,900 | 3,600 |
| Total equity | 5,600 | 6,000 |

*Illustrative figures.*

**Calculation**

1. **Current ratio, 2026:** 4,200 ÷ 2,800 = **1.50**.
2. **Quick ratio, 2026:** (4,200 − 1,500) ÷ 2,800 = 2,700 ÷ 2,800 = **0.96**.
3. **Current ratio, 2025:** 3,900 ÷ 2,300 = **1.70**.
4. **Quick ratio, 2025:** (3,900 − 1,100) ÷ 2,300 = 2,800 ÷ 2,300 = **1.22**.
5. **Debt-to-equity, 2026:** 3,600 ÷ 6,000 = **0.60**, using borrowings as defined in the prompt.

**Figure 4.** Current and quick ratios at two year-ends, computed from illustrative balances.

![Figure 4. Current and quick ratios at two year-ends, computed from illustrative balances](fig-I4-ratio-bars.svg)

**Prompt design**

- The prompt supplies the table above, the units, both year-ends and the two formulas.
- It asks the model to return each figure with its source line and to show the calculation in a form that a spreadsheet can reproduce.
- It asks the model to write the commentary only after the figures are fixed and to mark any statement about the cause of the change as an interpretation.

**Model output that should fail review**

- The model reports a 2026 current ratio of 1.7 and says liquidity "held steady".
- The recomputation gives 1.50. The 2025 figure, 1.70, has been carried into the wrong year.
- The commentary's "steady" conclusion is therefore unsupported. The quick ratio fell from 1.22 to 0.96, which the answer did not mention.

> **Watch out:** a mismatched year is the most common error in comparative financial prompts. Ask for every figure to be labelled with its date, and check the labels as well as the values.

**Lesson:** the arithmetic was simple. The errors came from unlabelled years and from a commentary that was not tied to the calculated figures.

---

## Variance Analysis

A variance is the difference between an actual result and a plan, such as a budget, a standard or a prior period. Variance analysis explains how much of the difference came from each cause.

### The standard decomposition

For a cost, with a budget and an actual:

- **Volume variance** = (actual quantity − budget quantity) × budget price.
- **Price variance** = (actual price − budget price) × actual quantity.
- The two add to the total variance. A check of this identity is a simple consistency test for any variance commentary.

> **Formula — Variance check:** total variance = volume variance + price variance. If the parts do not sum to the total, the decomposition is wrong.

**Worked example (illustrative): a component cost**

- **Budget:** 10,000 units at £5.00 = £50,000.
- **Actual:** 9,000 units at £5.40 = £48,600.
- **Volume variance:** (9,000 − 10,000) × £5.00 = **−£5,000**, favourable because fewer units were bought.
- **Price variance:** (£5.40 − £5.00) × 9,000 = **+£3,600**, adverse because the unit cost rose.
- **Total:** −£5,000 + £3,600 = **−£1,400**, which equals £48,600 − £50,000.

**Figure 5.** A variance bridge from budget to actual, decomposed into volume and price effects.

![Figure 5. A variance bridge from budget to actual, decomposed into volume and price effects](fig-I4-variance-bridge.svg)

**Prompt requirements for variance work**

- Define the sign convention and the words "favourable" and "adverse" for each line type, since for a cost a positive variance is adverse and for income it is the reverse.
- Supply the budget and actual quantities and prices separately, not only the totals.
- Ask for the decomposition to be shown with its formulas, and for the parts to be checked against the total before any commentary is written.
- Ask the model not to attribute a cause, such as "a supplier price rise", unless the supplied material states it.

> **Watch out:** a model asked to "explain the variance" will often offer a cause that sounds plausible. The cause is a claim that needs a source. The number is not evidence for it.

---

## Scenario and Forecast Framing

Forecasts and scenarios are not facts, and a prompt should not let them read as facts.

- **State the assumptions explicitly:** growth rates, price changes, interest rates, exchange rates and timing. Each assumption is an input and should be labelled as one.
- **Separate the model from the arithmetic:** the forecast arithmetic should be built in a spreadsheet with its assumptions visible. The model can describe the scenarios and their implications, but should not generate the forecast figures unaided.
- **Ask for sensitivity:** show how the result changes when one assumption changes and the others are held fixed. A single forecast figure conceals the spread.
- **Label every forecast:** a prompt that asks for "the expected revenue for next year" invites a point estimate presented as knowledge. Ask instead for the output to be framed as the result of stated assumptions.
- **Avoid unsourced outlooks:** a model's knowledge has a cut-off date. Current market rates, guidance and events must come from supplied, dated material.

> **Key point:** a forecast prompt is a set of assumptions with a calculation attached. If the assumptions are not written down, the forecast cannot be audited.

---

## Summarising Filings and Management Commentary

Summaries of annual reports, results announcements and management commentary are among the most common financial prompts, and among the most likely to mislead.

### Extraction, calculation and summary are different tasks

| Task | What it asks | Main risk | Appropriate control |
|---|---|---|---|
| Extraction | Copy a stated figure from a named place | Wrong line, wrong year or invented value | Source location for every figure |
| Calculation | Compute a derived figure by a formula | Arithmetic error or a different definition | External recomputation |
| Summary | Describe what a document says | Omitted qualifications and overstated tone | Quotation of qualified statements |

- A summary that contains extracted and calculated figures inherits the risks of both, plus its own.
- Management commentary is written to present the business favourably. A summary that reproduces its tone without its qualifications repeats that presentation.

### Prompt design for a summary

- Ask for the summary to be organised around the statements and the notes, not around the document's own headings.
- Ask for every forward-looking statement to be marked as management's expectation, and to carry its qualifying words.
- Ask for the figures in the summary to be those reported, with alternative performance measures identified and reconciled where the document reconciles them.
- Ask the model to list what the document does not say, such as the absence of a cash-flow comment or an unexplained change in a provision.

**Study card — Islam and colleagues (2023), *FinanceBench* (arXiv preprint 2311.11944, 2023)**

- **Design:** an open-book test of language models on questions about publicly traded companies, using financial documents such as annual and quarterly reports; the questions are drawn from filings and each has an evidence passage.
- **Finding:** the authors reported that the models examined, including a retrieval-based configuration of GPT-4-Turbo, frequently answered incorrectly or refused. They also reported that feeding evidence through a longer context window improves results, but that such methods are unrealistic for enterprise settings because of increased latency.
- **Significance:** answering questions from long financial documents is not reliable by default, even when the document is supplied.
- **Caveat:** the study is a preprint. Its detailed evaluation used a sample of 150 cases from the 10,231 questions in the full set, so its figures describe that sample rather than current models.

**Study card — Chen and colleagues (2021), *FinQA: A Dataset of Numerical Reasoning over Financial Data* (EMNLP 2021)**

- **Design:** question–answer pairs were written by financial experts from financial reports, and each was annotated with a gold reasoning programme that shows the calculation step by step.
- **Finding:** large pretrained language models performed far below expert humans on the financial knowledge and multi-step numerical reasoning required.
- **Significance:** a financial answer should show the steps of its calculation so that each step can be checked, which is the purpose of the gold programmes.
- **Caveat:** the benchmark concerns the questions and reports of its own construction, and results on other documents will vary.

> **Watch out:** a summary that is clear, balanced and well organised can still be wrong on a number. Read the summary as a draft and check each figure against the document. Clarity is a property of the prose, not of the arithmetic.

---

## Professional Duties in Financial Analysis

### Diligence and a reasonable basis

The CFA Institute's Standards of Professional Conduct include Standard V(A), Diligence and Reasonable Basis. It requires members and candidates to exercise diligence, meaning careful, consistent and thorough work, and to have a reasonable and adequate basis, supported by appropriate research and investigation, for any investment analysis, recommendation or action.

- Using a model does not change the duty. The analyst must be able to say what the basis was, and that basis includes the source documents and the checks.
- A reasonable process is one an analyst can explain and repeat.

### Accuracy and faithful presentation

The IASB's Conceptual Framework for Financial Reporting (2018) identifies relevance and faithful representation as the two fundamental qualitative characteristics of useful financial information. Faithful representation means showing the economic substance of a transaction rather than only its legal form, and it depends on neutrality, meaning information that is not slanted toward a desired result.

- A prompt that asks for a "favourable" summary of results asks the model to depart from neutrality. The request should be for an accurate summary, and the favourable or unfavourable reading should be left to the analyst.
- Where a model's selection of facts could tilt a conclusion, the selection is the analyst's responsibility.

### Audit-style evidence

- The International Standard on Auditing 500 (ISA 500) concerns audit evidence: procedures should provide sufficient appropriate evidence on which to base an opinion. The standard is an audit standard, but the principle applies to any analysis that will be relied upon.
- A model's output is not evidence about a company. It is a means of organising evidence the analyst has obtained from the source.

> **In practice:** the analyst decides which figures are evidence, records where each came from, and signs off on the conclusion. The model is a drafting and extraction aid inside that process.

### Confidential and inside information

- Unpublished results, forecasts, deal information and material non-public information must not be placed in a tool whose terms do not permit that use.
- Data-handling rules come before the prompt, as with any other sensitive material.

---

## Case Study (illustrative): Monthly Variance Packs at a Builders' Merchant

- **Situation:** Cairn and Pell Builders' Merchants (illustrative), a regional supplier of building materials with about 300 staff, prepares a monthly variance pack for its branch managers. Its small finance team of four analysts began using an AI model to draft the commentary.
- **Problem:**
  - The commentary described cost variances as favourable when they were adverse, because the sign convention was not stated.
  - A branch's gross margin was quoted from the previous month, which the model had been given alongside the current one without labels.
  - One explanation attributed a cost rise to a supplier price increase, which was not in any source document; the analyst who reviewed it did not check it against the purchasing records.
- **Diagnosis:**
  - The prompts did not specify units, sign conventions, periods or the source of each figure.
  - Calculations were done inside the model's text, not in the team's spreadsheet.
  - Review checked the prose for tone, not the numbers for traceability.
- **Actions:**
  1. Wrote a standard prompt that specified currency, scale, sign convention, period labels and formulas for each measure.
  2. Moved all calculations to a reconciled spreadsheet, so the model received computed figures and was asked only to draft commentary on them.
  3. Required every commentary sentence that stated a cause to cite a source document, or to be marked as the analyst's hypothesis.
  4. Applied the identity and recomputation checks above before any commentary reached a branch manager.
- **Result (illustrative):** after two months, the team reported no sign-convention errors in the packs and fewer rework cycles. Commentary took about the same time to draft, but the checks added a short step each month.
- **Side effects and caveats:** the team found that some managers preferred the earlier, more fluent commentary, and had to be shown the source references to accept the stricter style. The spreadsheet became a single point of failure until it was documented.
- **Lesson:** the improvement came from separating calculation from drafting and from requiring traceable causes, not from better wording.

---

## Open Questions

- **How reliably can models read financial statements from varied layouts?**
  - Extraction accuracy depends on document format, scanning quality and table structure. Few published results cover the range of layouts a professional meets.
- **Which checks catch the errors that matter most?**
  - Identities and recomputation catch arithmetic errors, but a consistent misclassification can pass every check. The reliable coverage of those cases is not known.
- **Should a model ever produce a final figure in a regulated context?**
  - Current practice says the figure comes from a reconciled calculation. How far that expectation will change is not settled.
- **How should disclosure of model use appear in financial reporting?**
  - Professional bodies are still developing guidance. Practice varies between firms and jurisdictions.
- **Can summaries be made faithful to qualifications without becoming as long as the source?**
  - Tests of summary faithfulness for financial disclosure are at an early stage.

---

## Summary

- Language models generate numbers as text; they do not guarantee arithmetic. **Calculation** should be done by a checkable formula, and the model should **explain** rather than **compute**.
- Specify **units, scale, signs, periods, definitions, accounting basis and source status** in every financial prompt. Write the formula for each ratio and measure.
- Require **traceable figures**: each source figure cited by location, each derived figure shown with its formula, and each interpretation marked as a view.
- Test outputs for **identities and reconciliations**, such as assets equal liabilities plus equity, subtotals, ratio recomputation and agreement between commentary and tables.
- Decompose **variances** into volume and price effects and check that the parts sum to the total; never let a cause be asserted without a source.
- Frame **forecasts** as the result of stated assumptions, with sensitivity shown, and keep the forecast arithmetic visible.
- In **summaries**, quote qualified statements and mark management's expectations as such; a clear summary can still contain a wrong number.
- Professional duties of **diligence and a reasonable basis**, **faithful presentation** and **confidentiality** apply in full. The analyst owns the conclusion and the basis for it.

---

## Self-Check

1. Why should a language model not be trusted to perform the arithmetic in a financial answer without a separate calculation?
2. Explain the division of work in which the model extracts and explains, and a spreadsheet calculates. What does this division make traceable?
3. A prompt says "revenue of 4,200". List three things the prompt must additionally state before the figure can be interpreted.
4. Why does writing the formula for a ratio into the prompt matter, given that the current ratio seems to have an obvious definition?
5. Distinguish source figures, derived figures and interpretations. What standard of proof does each need?
6. Why is permitting the answer "not stated" useful in an extraction prompt?
7. A balance sheet output reports total assets that do not equal liabilities plus equity. What does this tell you, and what should happen next?
8. The model's answer shows a correct-looking calculation of a ratio, but the final value differs from the recomputed value. Why is the calculation's narration not evidence?
9. In the worked ratio example, what error did the model make, and which control would have caught it?
10. A variance commentary says a cost rise was caused by "a supplier price increase". Describe what evidence is needed before that statement can appear in the pack.
11. Why does a single forecast figure mislead a reader, and what should a forecast prompt require instead?
12. A summary of management commentary reads as balanced but drops the phrase "subject to the outcome of the review". Explain the risk and how a prompt should prevent it.
13. Apply the CFA Standard V(A) idea of a reasonable basis to an analyst who sends a model-drafted summary to a client without checking it.
14. A colleague wants to paste unpublished results into a general-purpose tool to speed up a board paper. Set out the checks that should come first.

### Answer Key

1. A language model generates the most probable continuation of text, so a number it produces is not guaranteed to be the result of a calculation. Errors gather in rounding, signs, long sums and combined ratios, and a fluent explanation does not show the arithmetic was correct.
2. The model reads figures from a named source and drafts explanation from calculated figures; a spreadsheet or script performs the arithmetic using a visible formula. The division makes each figure traceable either to a source location or to a formula that can be rerun.
3. The currency, the scale (thousands or millions), the period and date, and whether the figure is a source value, a restated value or a forecast. Sign convention and the accounting basis also matter.
4. Ratios have several accepted definitions, for example in the treatment of inventories, leases or borrowings. The formula removes ambiguity and lets the reader check the result against the same definition.
5. Source figures are copied from a named place and need the location. Derived figures are computed by a stated formula and need the formula and inputs. Interpretations need evidence and professional judgement, and are presented as views.
6. Without the option, a model asked for an absent figure tends to produce a plausible one. "Not stated" makes the absence visible and removes the pressure to fabricate.
7. The output has failed an identity check, so at least one input or total is wrong. The next step is to return to the source document and correct the input, not to ask the model to fix its own arithmetic.
8. The narration describes a method but does not show the operation was carried out correctly. Only a check of the final figure against the inputs, by a separate calculation, provides evidence.
9. The model reported the 2025 current ratio figure (1.70) as the 2026 ratio, and its conclusion of "steady" liquidity ignored the fall in the quick ratio. A control that labels every figure with its date, plus recomputation against the stated balances, would catch it.
10. The pack needs a source document or purchasing record that states the supplier price change, with its date and amount, and a comparison that shows the change accounts for the variance. Without these, the statement must be presented as the analyst's hypothesis.
11. A single figure conceals the range of outcomes and presents assumptions as if they were knowledge. The prompt should require the assumptions to be stated, sensitivity to be shown, and the output to be framed as conditional on those assumptions.
12. The qualifying words are the material point of the disclosure; dropping them overstates the certainty of the outcome. The prompt should require exact quotation of qualified statements and marking of management's expectations.
13. The analyst would need to show a reasonable and adequate basis, supported by research and checking. Sending unchecked model-drafted content does not satisfy the duty; the analyst must check the figures and claims against the source, and must be able to explain the process.
14. Check first whether the information is confidential or material non-public and whether the tool's terms allow such use. If not, use an approved tool or a non-sensitive, anonymised version. Then ensure every figure in the paper is traceable to the reconciled source, and that the board paper is reviewed by a responsible person.

---

## Glossary

| Term | Meaning |
|---|---|
| Alternative performance measure | A non-statutory financial measure presented by management, to be reconciled to the statutory figure. |
| Balance sheet identity | The relationship that total assets equal total liabilities plus equity. |
| Current ratio | Current assets divided by current liabilities. |
| Derived figure | A value calculated from source figures by a stated formula. |
| Diligence and reasonable basis | The CFA Standard V(A) requirement to analyse with diligence and an adequate, researched basis. |
| Faithful representation | The IASB quality of showing the economic substance of a transaction, rather than only its legal form. |
| Gold reasoning programme | An annotated step-by-step calculation used to check a financial answer, as in the FinQA dataset. |
| Interpretation | A statement explaining what the figures suggest, requiring evidence and judgement. |
| Quick ratio | Current assets less inventories, divided by current liabilities, in one common definition. |
| Recomputation | Calculating a stated figure again from its inputs to check it. |
| Restated figure | A prior-period amount revised in later reporting. |
| Sign convention | The rule stating whether costs, outflows and adverse variances are positive or negative. |
| Source figure | A value copied from a named place in a document. |
| Variance | The difference between an actual result and a plan, standard or prior period. |
| Volume variance | The effect on cost of a difference in quantity, at budget price. |
| Price variance | The effect on cost of a difference in unit price, at actual quantity. |
