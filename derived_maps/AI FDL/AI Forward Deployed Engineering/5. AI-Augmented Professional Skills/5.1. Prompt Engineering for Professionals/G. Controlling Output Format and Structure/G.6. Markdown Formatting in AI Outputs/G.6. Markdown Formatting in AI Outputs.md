# G.6. Markdown Formatting in AI Outputs

**Illustrative scenario.** A support lead asks an AI assistant for a short incident summary to paste into the company's ticketing tool. The reply looks tidy in the chat window, with bold phrases and a bulleted list. In the ticket, the reader sees hash signs, asterisks and hyphens scattered across every line. A colleague who copies the same text into a wiki page finds the list collapsed into one paragraph. The words were right; the symbols were written for a renderer that was not there.

> **Definition — Markdown:** a set of plain-text conventions in which symbols such as hash signs, asterisks and hyphens mark structure and emphasis, so that a separate program can display them as formatting.

> **Definition — Renderer:** the software that reads markup and displays it as formatting, such as a chat window, a wiki page or a web browser.

**Why it matters**

- Markdown is text first. The same reply is clean or broken depending on whether a renderer sits between it and the reader.
- Model output is often produced for a chat window but read somewhere else: a ticket, an email, a document, a log or another program.
- Every markup symbol is an instruction to a renderer. Where no renderer exists, the instruction is shown as a symbol and becomes noise.
- Heavy markup can look organised while saying less. Three heading levels, bold on every line and deep nesting can crowd out the content.
- A downstream tool may search for a heading or a list marker. A symbol that differs from the one the tool expects is a silent failure.

---

## Markup Is an Instruction to a Renderer

### The symbols and what they request

- **Headings** — one to six hash signs at the start of a line request a heading of that depth.
- **Emphasis** — asterisks or underscores around a word request bold or italic display.
- **Bullet items** — a hyphen, asterisk or plus sign at the start of a line requests a bulleted item.
- **Numbered items** — a digit followed by a full stop requests a numbered item.
- **Code** — three backticks on their own line open and close a block shown without interpretation; single backticks request inline code.
- **Quotations** — a greater-than sign at the start of a line requests a block quotation.
- **Links and images** — square brackets followed by round brackets request a link or an embedded image.

> **Key point:** the symbol is a request. Only a renderer can carry it out, and only if the destination has one.

### The specification behind the symbols

- **CommonMark** is a specification that defines how the core Markdown syntax should be parsed, so that different programs agree on common cases. The version referred to here is 0.31.2, dated 28 January 2024.
- Agreement on the core does not extend to every feature. Constructs beyond the basic symbols depend on the particular renderer, so the destination must be checked rather than assumed.
- **Watch out:** a reply that is valid Markdown in one tool may display as plain symbols in another. Validity is a property of the reader's software as well as of the text.

---

## Matching Markup to the Destination

Formatting is a property of the place where the text will be read. The same reply can be correct in one destination and damaged in another.

**Figure 1.** The same reply in three destinations, and what each one does with its markup (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    R["Reply with markup symbols<br/>hash signs, asterisks, hyphens"]
    D{"Where will the reply appear?"}
    C["Chat window with a renderer"]
    T["Ticket or form field<br/>with no renderer"]
    E["Email body pasted<br/>from another tool"]
    F["Formatted display<br/>headings, bold and lists"]
    S["Symbols shown as typed<br/>hash signs and asterisks visible"]
    M["Structure merged<br/>lines and lists run together"]

    R ==> D
    D -- "renders" --> C
    D -- "no renderer" --> T
    D -- "paste or dialect" --> E
    C ==> F
    T --> S
    E --> M

    class R core
    class D key
    class C,F good
    class T,S,E,M caution
```

### Destinations compared

| Destination | Does it render markup? | If it does not | What to request |
|---|---|---|---|
| Chat window in an AI tool | Often, for common symbols | Symbols appear in any copied text | Light markup; plain sentences for anything that will be copied |
| Ticket or form field | Often not | Hash signs and asterisks are stored in the record | Plain text with labelled lines and no symbols |
| Email body | Depends on the mail client and on how text is pasted | Symbols show, or lines run together | Plain paragraphs and one simple list level |
| Wiki or documentation page | Often, but dialects differ | Headings or tables may break | Only the symbols the wiki is known to support |
| Input to a program | Not a renderer; a parser reads it | Stray symbols break parsing | A format agreed with the program's parser |

- **Check, do not assume.** "Often" describes common practice; the destination's own behaviour is the only reliable test.
- **Test with the real destination.** Paste a sample into the ticket field or the mail client before adopting a prompt for a recurring task.

---

## Choosing the Markup to Request

### Headings for navigation

- Use headings when the reader will scan the output or return to one section of it.
- Keep the hierarchy continuous: a level-two heading sits under the title, a level-three heading under a level-two heading.
- In an output of a few hundred words, two heading levels usually suffice.

### Emphasis used sparingly

- Bold a few key terms, a decision or a deadline, not whole sentences.
- *e.g.* "**Decision:** move the release to Thursday" carries the point; a paragraph in bold does not.
- **Watch out:** when every line is bold, the eye has no anchor and the reader cannot find the important line.

### Lists for parallel items

- A bulleted list suits items that are parallel and have no order.
- A numbered list suits steps that must happen in sequence, and items that will be referred to by number.
- Keep nesting to one extra level. Deeper indentation is one of the most common points of breakage, because renderers differ in how they read indentation.

### Code blocks for literal text

- Use a code block for commands, identifiers, file names and any text that must be copied exactly.
- Keep the closing fence. An opening fence without a closing one makes the rest of the reply appear as code.
- **Watch out:** a model that places ordinary prose inside a code block hides it from the reader, who sees it in a monospaced box.

### Tables only for genuine comparisons

- A table is justified when several items are compared across the same attributes.
- Tables are the most fragile form in a renderer-dependent destination: one malformed row can turn the whole grid into text.
- Where a table is needed, state the destination's support for tables in the prompt.

| Element | Use it for | Risk where no renderer exists | Safer request |
|---|---|---|---|
| Heading | Navigating sections | Hash signs appear as text | Labelled line such as "Impact:" |
| Bold | One key term or decision | Asterisks appear around words | Capitalised label or plain colon |
| Bullet list | Parallel items | Hyphens run into the sentence | One item per line, each starting with a hyphen and a space |
| Numbered list | Ordered steps | Digits and full stops run together | Step numbers written as words, such as "Step one" |
| Code block | Exact text or commands | Fence lines appear and the block is lost | Indented or quoted text, with the destination's rule stated |
| Table | Comparison across attributes | Pipes and dashes appear as text | A short list per item instead of a grid |

---

## Failure Modes

### Stray symbols

- Hash signs at the start of lines, asterisks around words, backticks around ordinary phrases.
- **Cause:** the prompt did not name the destination, so the model used chat conventions by default.

### Structure lost

- Lists collapsed into one paragraph, because the lines were not separated by blank lines.
- Many renderers join consecutive lines that lack a blank line, so the structure disappears.

### Broken nesting and skipped levels

- A level-three heading directly under a level-one heading, which leaves the level-two section missing.
- Sub-items indented by two spaces in one renderer and four in another, so the nesting appears in one and vanishes in the other.

### Unclosed code blocks

- An opening fence with no closing fence hides everything that follows it.
- **Remember:** fence lines must come in pairs. An odd count of fence lines is a sign of a broken reply.

### Over-formatting

- Three heading levels, bold text on every line and nested bullets in a three-sentence answer.
- The layout looks professional while the reader must work harder to find the point.

**Figure 2.** Anatomy of a markup-bearing reply, shown as the raw text returned before any renderer (schematic).

![Figure 2. Anatomy of a markup-bearing reply, shown as the raw text returned before any renderer (schematic)](fig-G6-raw-anatomy.svg)

**Figure 3.** Families of markup failure and their usual causes.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
mindmap
  root["Markup failures"]
    shown["Symbols shown as text"]
      cause1["Destination not named"]
    lost["Structure lost"]
      cause2["Missing blank lines"]
    nest["Nesting breaks"]
      cause3["Indentation read differently"]
    code["Code block runs on"]
      cause4["Closing fence missing"]
    over["Over-formatting"]
      cause5["Bold and headings on every line"]
```

**Figure 4.** Heading hierarchy with a continuous sequence of levels and with a skipped level (schematic).

![Figure 4. Heading hierarchy with a continuous sequence of levels and with a skipped level (schematic)](fig-G6-heading-hierarchy.svg)

---

## Prompting for Markup

### State the destination first

- Name the place where the text will appear, and what that place does with symbols.
- *e.g.* "The reply will be pasted into a ticket field that shows plain text. Use no markup symbols. Put each label on its own line, followed by a colon."

### Name the symbols allowed

- List the permitted forms: "Use hyphens for bullets, at most one bold term, and no headings."
- A short permitted list is easier to follow than a general request for "clean formatting".

### Give one example of the target shape

- A single sample shows the spacing, line breaks and labels exactly, which words alone often fail to convey.
- The sample also sets style and length, so use a sample that is typical of what is wanted.

### Verify rather than trust

- Count the fence lines and check that the count is even.
- Search the output for symbols when the destination is plain text.
- Count the headings and check the order of levels where the destination depends on them.

**Figure 5.** Choosing the markup to request for a piece of content (schematic).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    S["Content to format"]
    Q1{"Will a renderer<br/>display the markup?"}
    Q2{"Is it literal text<br/>or code?"}
    Q3{"Are the items ordered<br/>steps or parallel?"}
    Q4{"Is it a comparison<br/>across shared attributes?"}
    P["Plain labelled lines<br/>with no symbols"]
    C["Code block<br/>with the exact text"]
    N["Numbered steps"]
    B["Bullet list"]
    T["Table, only where the<br/>renderer is known to show it"]

    S ==> Q1
    Q1 -- "no" --> P
    Q1 -- "yes" --> Q2
    Q2 -- "yes" --> C
    Q2 -- "no" --> Q3
    Q3 -- "ordered" --> N
    Q3 -- "parallel" --> Q4
    Q4 -- "yes" --> T
    Q4 -- "no" --> B

    class S core
    class Q1,Q2,Q3,Q4 key
    class P,N,B detail
    class C good
    class T caution
```

**Figure 6.** One short answer as raw text and as displayed text (schematic).

![Figure 6. One short answer as raw text and as displayed text (schematic)](fig-G6-raw-versus-rendered.svg)

---

## Study Evidence on Format Demands

**Study card — Tam, Wu, Tsai, Lin, Lee and Chen (2024), "Let Me Speak Freely? A Study on the Impact of Format Restrictions on Performance of Large Language Models" (EMNLP 2024 Industry Track)**

- **Question:** does requiring a specific output format change how well a model reasons?
- **Results:**
  - a significant decline in reasoning ability under format restrictions;
  - stricter format constraints generally caused greater performance loss on reasoning tasks.
- **Conclusion:** a format demand is not free when the task needs reasoning, so its cost must be weighed against its benefit.
- **Caveat:** the finding is qualitative; the size of the effect on a particular task has to be measured.

> **Watch out:** asking for heavy markup in a reasoning task can cost accuracy as well as tidiness. Keep format demands to what the destination needs.

### Case study (illustrative): release notes for two destinations

- **Situation:** a product team used one prompt to produce release notes for an internal wiki and for a short customer email.
- **Problem:** the wiki page looked good, but the customer email arrived with hash signs and asterisks. When the wiki text was pasted into the email, its lists collapsed.
- **Diagnosis:**
  - the prompt asked for "well-formatted notes with headings and bullets" without naming the destinations;
  - the model used wiki conventions for both destinations;
  - nobody checked the output in the mail client before the prompt was reused.
- **Actions:**
  1. The team split the prompt into two variants, one for each destination.
  2. The email variant asked for plain paragraphs, labelled lines and no symbols.
  3. The wiki variant named the few symbols the wiki supported.
  4. A pre-send check searched the email drafts for symbols and counted fence lines.
- **Result (illustrative figures):** on a test set of twenty drafts, the email variant produced no stray symbols after the change, and the wiki variant's lists survived pasting in the wiki's own editor.
- **Side effects:** the email variant lost some visual hierarchy, so the team placed a short plain label at the start of each section.
- **Lesson:** formatting is a property of the destination, so the destination belongs in the prompt.

### Worked example (illustrative): one answer for three destinations

1. **Start with plain content.** The answer is three facts: the change, its effect and the next step.
2. **Adapt for the chat window.** A short bold lead word and a bulleted list of the three facts.
3. **Adapt for the ticket field.** Three labelled lines, such as "Change:", "Effect:" and "Next step:", with no symbols.
4. **Adapt for the email.** Three short paragraphs, each opening with the label written as words.
5. **Check each version in its destination.** Paste it, look at it and search for symbols that should not be there.

> **In practice:** keep one plain master answer, and generate or adapt the markup for each destination from it. A master copy avoids re-prompting for the same facts.

> **Remember:** the reader sees the rendered result, not the symbols. Judge the output where it will be read.

---

## Open Questions

- **How far do markup dialects agree across chat tools, wikis and mail clients?**
  - Behaviour differs by product and version, and no single rule covers all of them.
- **Does heavy formatting help readers of long outputs?**
  - Evidence on comprehension at different markup densities is limited, so the trade-off is judged case by case.
- **Does a format demand reduce reasoning quality in every task?**
  - Tam and colleagues report qualitative declines under format restrictions; the size and generality of the effect across tasks is not settled.

---

## Summary

- **Markdown** is a set of plain-text symbols that a **renderer** may turn into formatting.
- Each symbol is a request. Where no renderer exists, the request appears as text.
- **CommonMark** (version 0.31.2) standardises the core syntax; features beyond it depend on the reader's software.
- Name the **destination** in the prompt, because the destination decides whether markup helps or harms.
- Use headings for navigation, bold for a few key terms, lists for parallel or ordered items and code blocks for exact text.
- Tables are fragile in renderer-dependent destinations; use them only for genuine comparisons.
- The common failures are stray symbols, lost structure, broken nesting, unclosed code blocks and over-formatting.
- Tam and colleagues found that format restrictions can reduce reasoning performance, so a format demand has a cost.
- Verify the output in its destination, count fence lines, and keep one plain master answer for adaptation.

---

## Self-Check

1. What does a renderer do with a hash sign at the start of a line, and what does the reader see when there is no renderer?
2. Why is Markdown described as text first?
3. What does CommonMark standardise, and why should a writer still check the destination?
4. A ticket field stores text without displaying it. Which symbols should a prompt for that field forbid, and what should it ask for instead?
5. Why does a missing blank line between two list items sometimes destroy the list?
6. What is the risk of an odd number of fence lines in a reply?
7. Describe the skipped-heading-level failure and explain why it matters to a reader who navigates by headings.
8. Explain the difference between a bold lead word and bold on every line, and say which one helps a reader.
9. A prompt asks for "a table comparing four vendors" for a plain-text email. What is the risk, and what would you request instead?
10. The Tam and colleagues study found that stricter format constraints generally reduced reasoning performance. How should that change the way you specify a format for a reasoning task?
11. A team reuses one prompt for a wiki and a customer email, and the email arrives with symbols. Diagnose the cause and propose a fix.
12. Design a short check that a team could run on every draft before it is sent to a ticket field.

### Answer Key

1. The renderer displays a level-one or level-two heading in larger, emphasised type. Without a renderer, the reader sees the hash signs as typed characters.
2. The symbols are ordinary characters in a text file. Their formatting effect appears only when a program reads them and displays them, so the same text can look different in different places.
3. CommonMark defines how the core syntax is parsed so that programs agree on common cases. Features beyond the core vary between software, so a writer must test the actual destination rather than assume the standard applies everywhere.
4. The prompt should forbid hash signs, asterisks, backticks, pipe-and-dash grids and any other symbols that could be stored as text. It should ask for labelled lines such as "Impact:" written in plain text.
5. Many renderers join consecutive lines that lack a separating blank line, so the list items run together into one paragraph. The fix is a blank line between the paragraph and the list, and between list items where the destination requires it.
6. Each code block needs an opening and a closing fence. An odd count means one fence is missing, so everything after the opening fence is likely to display as code.
7. A level-three heading placed directly under a level-one heading skips the level-two section. A reader who navigates by headings loses the parent structure, and a parser that expects a continuous sequence may misread the document.
8. A bold lead word marks the one term a reader needs to find. Bold on every line removes the distinction, so no line stands out and the reader must read everything.
9. A grid is likely to show as pipes and dashes in an email, which is unreadable. The request should ask for a short list per vendor, with the same attributes named in the same order.
10. The writer should avoid demanding more format than the destination needs for a reasoning task, and should test whether the format changes the answer. Where a structure is needed, the writer can separate free reasoning from the fixed output, and measure both.
11. The cause is that one prompt named no destination, so the model used wiki conventions for both. The fix is two prompt variants, one per destination, with the email variant asking for plain paragraphs and no symbols, and a pre-send search for symbols.
12. A sound check would search the draft for hash signs, asterisks, backticks and pipe characters, count fence lines and confirm that the output contains no symbols where plain text is required. Each failure returns the draft for regeneration, and a sample is pasted into the real field before the prompt is reused.

---

## Glossary

| Term | Meaning |
|---|---|
| Code fence | Three backticks on their own line, which open and close a block of literal text. |
| CommonMark | A specification defining how the core Markdown syntax should be parsed; version 0.31.2 is the one referred to. |
| Destination | The place where a reply will be read, such as a chat window, ticket field, email or program. |
| Format restriction | A requirement that an output take a specified form, which can affect the content it carries. |
| Heading level | The depth of a heading, marked by the number of hash signs at the start of its line. |
| Markdown | Plain-text conventions in which symbols mark structure and emphasis for a renderer. |
| Markup | Symbols inserted into text to request structure or formatting. |
| Plain text | Text without markup, displayed exactly as typed. |
| Renderer | Software that reads markup and displays it as formatting. |
| Stray symbol | A markup symbol that appears as visible text because no renderer acted on it. |
