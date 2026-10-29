# C.10. Adapting Templates for Different Domains

An IT operations team has a well-tested template that turns a service outage into a short incident summary: what happened, the severity, the root cause, the workaround and the actions. The facilities manager at a hospital wants the same structure for maintenance incidents, such as a failed boiler or a lift out of service.

The team copies the template, changes the nouns and sends it. The first summaries describe a boiler fault as a "severity two incident with a workaround in place", which is accurate in the IT sense and misleading to a clinical site manager, who reads severity as a clinical grade and "workaround" as something that may affect patient care.

Templates are built within a domain, and their assumptions about vocabulary, evidence, risk and audience travel with them. Adapting a template well means identifying those assumptions, changing what must change, and testing the result with people who know the new domain.

> **Definition — Domain adaptation of a template:** the process of changing a tested template's domain-specific parts, such as its vocabulary, criteria, sources, risk level, data classification, audience and examples, while keeping its tested structure, and then re-testing the adapted version with inputs from the new domain and reviewing it with people who know that domain.

**Why it matters**

- A template's wording can carry meanings that the new domain does not share, and those meanings can change the reader's interpretation without any visible error.
- Criteria that define a good output in one field may be absent or wrong in another.
- The consequences of a wrong output vary by domain, so the amount of checking must vary with them.
- Organisations often want to reuse templates to save effort, and adaptation is where that saving can be undone by avoidable errors.

---

## What Is Domain-Specific

Most templates contain a small core that transfers and a larger layer that does not. Identifying the layer is the first task.

### Vocabulary

- **Shared words with different meanings** — "severity", "material", "fault", "exposure", "stable" and "failure" each have distinct meanings in different fields.
  - *e.g.* "material" in construction refers to physical substances; in accounting it can mean an amount large enough to influence a decision.
- **Specialist terms** — terms the template uses that the new domain may not have, or may define differently.
- **Abbreviations** — codes and acronyms that carry different meanings between organisations and fields.

### Criteria

- **What counts as evidence** — a test result in software, a measurement in engineering, a signed statement in a clinical record, a quoted clause in a contract.
- **What counts as complete** — the fields a domain treats as required, such as a patient identifier or a permit number.
- **What must never be claimed** — statements the domain reserves to qualified people, such as a diagnosis or a legal conclusion.

### Evidence base and data

- **Authoritative sources** — the documents, standards and records that the domain treats as the basis for judgement.
- **Data classification** — whether the material contains personal, confidential or regulated data, and the rules that apply to it.
- **Retention and sharing** — where outputs may be stored and who may receive them.

### Risk and audience

- **Consequence of error** — the harm a wrong output could cause, which sets how much checking is needed.
- **Audience** — who reads the output, what they already know, and what they will do with it.
- **Format conventions** — the structures a domain expects, such as a board paper, a clinical handover, a site diary or a claim form.

> **Key point:** the fixed structure of a template is often transferable, while the vocabulary, criteria, sources and risk settings are not. Adaptation changes the second group and tests the first.

---

## Terms That Change Meaning

A term map helps the adapting team see where meanings diverge before the template is used.

**Figure 1.** A term map for the incident-summary template, showing how the same word carries different meanings across the two domains.

![Figure 1. A term map for the incident-summary template, showing how the same word carries different meanings across the two domains](fig-C10-term-map.svg)

- **Severity** — in IT, an operational impact level for a service; in a clinical or estates setting, a grade that may affect care or safety. A summary using the IT scale would understate a clinical risk.
- **Workaround** — in IT, a temporary way of restoring service; in a building, a temporary measure that may leave a hazard in place. A workaround in a lift may mean something quite different from one in a network.
- **Root cause** — in IT, a technical cause identified by an investigation; in estates, a cause that may include wear, design or procedure, and whose investigation may need a specialist engineer.

> **Watch out:** the most dangerous adaptation errors are not the ones that produce nonsense, but the ones that produce a fluent, plausible summary in which a term has quietly changed meaning. A reviewer from the old domain will not notice them.

---

## Forking or Parameterising

Once the differences are known, the team must decide whether to keep one template with domain modules or to create a separate template for each domain.

- **One core with domain modules.** The shared structure, format and safety rules are kept in one core, and each domain supplies its vocabulary, criteria, sources and risk settings as a module.
  - *Advantage:* improvements to the core benefit every domain.
  - *Risk:* a change to the core may alter a domain's behaviour without its experts noticing.
- **Separate templates.** Each domain has its own template, derived from the original.
  - *Advantage:* each domain can change its template freely.
  - *Risk:* the versions drift apart, and a fix in one template is not carried to the others.

**Figure 2.** The layers of a template with domain modules, and where each change belongs.

![Figure 2. The layers of a template with domain modules, and where each change belongs](fig-C10-core-modules.svg)

**Figure 3.** The decision on whether an adaptation should be a module of a shared core or a separate template.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    S["Adaptation needed"]
    Q1{"Is the structure the same<br/>for both domains?"}
    Q2{"Do the two domains share<br/>a risk level and audience?"}
    M["Domain module<br/>on a shared core"]
    F["Separate template<br/>derived and tested on its own"]
    G["Governance<br/>one owner per module"]

    S ==> Q1
    Q1 -- "yes" --> Q2
    Q1 -- "no" --> F
    Q2 -- "yes" --> M ==> G
    Q2 -- "no" --> F

    class S core
    class Q1,Q2 key
    class M accent
    class F detail
    class G good
```

---

## The Adaptation Procedure

The following steps apply whichever structure is chosen.

1. **Map the domain.** Write down the vocabulary, criteria, sources, risk level, audience and format conventions of the new domain, with a named domain expert for each.
2. **Mark the assumptions.** Read the existing template line by line and mark every phrase that assumes the old domain.
3. **Decide the risk settings.** Set the level of checking the new domain requires, and the consequence threshold above which a person must review the output.
4. **Adapt the vocabulary.** Replace terms, define each one in the template where a misreading is possible, and remove the old domain's examples.
5. **Adapt the criteria and forbidden claims.** Ask the domain expert which statements the template must never make, and write them as fixed rules.
6. **Build a domain test set.** Collect inputs from the new domain, including edge cases and the terms most likely to be misread.
7. **Review with the experts.** The domain expert reads the outputs against the criteria and records each divergence from practice.
8. **Version and record.** The adapted template receives its own version, owner and test record, and the core version it derives from is noted.

> **Remember:** a domain expert can judge whether an output is right in their field, but they may not notice that a template's structure is weak. The structural review is the adapting team's job; the domain review is the expert's.

**Figure 4.** The review and sign-off sequence for an adapted template.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','actorBkg':'#FFFFFF','actorBorder':'#222222','actorTextColor':'#111111','signalColor':'#333333','signalTextColor':'#111111','noteBkgColor':'#F2F2F2','noteBorderColor':'#555555','titleColor':'#111111'}}}%%
sequenceDiagram
    participant T as Adapting team
    participant E as Domain expert
    participant O as Template owner
    T->>E: Draft adaptation and domain test set
    E-->>T: Divergences from practice and forbidden claims
    T->>T: Revise vocabulary, criteria and risk settings
    T->>E: Re-run the test set and review outputs
    E-->>T: Approved for the domain
    T->>O: Version, record and derivation note
    O-->>T: Published to the domain library
```

---

## Worked Example (illustrative): Moving an Incident Summary to Estates

- **Situation:** the IT operations template has five fields: summary, severity, root cause, workaround and actions. It works well for service outages.
- **Mapping.** The adapting team and the estates manager identify that "severity" must be replaced by a risk-to-occupants grade, "root cause" may need a specialist engineer's sign-off, and "workaround" must state whether a hazard remains.
- **Added fields.** Two fields are added: a statement of any immediate safety measures, and a line naming who must confirm that the area is safe. These fields have no counterpart in the IT template.
- **Forbidden claims.** The estates expert adds three rules: the template must not state that an asset is safe to use unless a qualified engineer has confirmed it; must not classify a hazard without the agreed grading; and must not give a cause as final until the investigation is complete.
- **Test set.** Twelve inputs from estates records, including a lift entrapment, a water leak near electrical equipment, a boiler fault with no workaround and an incident with conflicting reports.
- **Result (illustrative):** the first test run produced one summary that called a leak "contained" when the engineer's note said only that it had been reduced. The template was changed to quote the engineer's wording and to forbid the word "contained" without a confirmation.

> **Key point:** the change that mattered most was not a new field but a forbidden claim. The old template had no reason to restrict the word "contained", and the new domain required it.

**Figure 5.** The route by which the estates test failure became a rule in the adapted template.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart LR
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    F["Test output says a leak<br/>is contained"]
    N["Engineer's note says<br/>the leak was reduced"]
    R["Rule added: quote the engineer's<br/>wording for every hazard"]
    B["Rule added: the word contained<br/>is forbidden without confirmation"]
    T["Test set re-run<br/>with the leak case first"]
    A["Estates expert approves<br/>the new version"]

    F ==> N ==> R ==> T
    N ==> B ==> T
    T ==> A

    class F caution
    class N detail
    class R,B key
    class T detail
    class A good
```

---

## Case Study (illustrative): A Contract-Clause Review Across Three Countries

- **Situation:** a multinational company uses a template to review customer contract clauses and to summarise where they depart from the company's standard position. The template was built by a central legal operations team and used in one country. The company wished to use it in three more countries.
- **Problem:** the template's criteria were written in terms of the company's standard, but it sometimes described a clause as "compliant" or "non-compliant", which is a legal conclusion. Local lawyers said that the template could not make such statements without their review.
- **Actions:**
  1. Each country's legal team appointed a reviewer who defined the sources to be used, the conclusions the template must not draw, and the terms with local meanings.
  2. The template was changed so that it identified departures from the company standard and quoted the clause, but did not state legal effect. The conclusion was reserved to a named lawyer.
  3. Each country's test set was built from real clauses, and the reviewers checked the outputs against their own reading.
  4. The core template was kept under one owner, with a country module for each jurisdiction, so that a change to the core was reviewed by all reviewers before release.
- **Result (illustrative):** after adaptation, the template flagged departures and quoted the relevant text in every test case, and it made no legal conclusion. Reviewers reported that they spent less time on first reads and the same time on the decision.
- **Side effects:** one country's module needed a field for a local approval process that the other countries did not have. The team added it as a module field rather than a core change, which protected the other countries from an unwanted requirement.
- **Lesson:** the domain adaptation was successful because the conduct rule was set by the people accountable for the domain, and because the template's shared core could be changed only through review.

> **Watch out:** a template that describes a legal, clinical or safety conclusion may appear helpful while exceeding the authority of anyone who reads it. Forbidden claims must be set by the domain's accountable people, not by the template author.

---

## Language, Register and Local Conventions

Adapting a template across languages or cultures involves more than translation.

- **Register** — the formality and directness expected in a domain or a region.
- **Units and formats** — dates, currencies, measurements and reference numbers.
- **Terms of art** — words that are standard in one country's practice and unfamiliar in another.
- **Structure of reasoning** — some domains expect a conclusion first, others expect the evidence first, and the template must reflect the expectation.

> **In practice:** a translated template that keeps the original reasoning order may be correct and still feel wrong to its readers. The domain reviewer should read for both accuracy and expectation.

---

## Open Questions

- **How far can one core serve many domains before its assumptions become a hidden constraint?**
  - Shared structures reduce effort, but each shared assumption is a potential source of error when a new domain is added.
- **Who should own the mapping between domain terms?**
  - The answer is often unclear when terms are shared across departments. A glossary with a named owner is a common response.
- **How should a template be tested in a domain where examples are scarce or sensitive?**
  - Synthetic examples can be useful, but they may not carry the subtle cases that matter most, and their creation may need specialist review.

---

## Summary

- **Domain adaptation** changes a tested template's vocabulary, criteria, sources, risk settings, audience and format conventions, and then re-tests it in the new domain.
- Shared words can carry **different meanings**, so a term map should be built before adaptation.
- The adaptation may be a **module on a shared core** or a **separate template**, and each has its risks.
- The procedure maps the domain, marks assumptions, sets risk levels, adapts terms and criteria, builds a domain test set and obtains expert review.
- **Forbidden claims**, set by the domain's accountable people, are often the most important part of an adaptation.
- Language and register require attention in addition to translation.

---

## Self-Check

1. Define domain adaptation and explain why it includes re-testing.
2. Name four kinds of domain-specific content in a template and give an example of each.
3. Why can a fluent output hide a changed meaning?
4. Compare a shared core with domain modules and separate templates, naming one advantage and one risk of each.
5. In the incident example, why was "severity" unsuitable without change?
6. What is a forbidden claim, and who should set it?
7. Why did the contract-clause adaptation reserve legal conclusions to lawyers?
8. Describe the difference between the structural review and the domain review.
9. Why should the adapted template record the core version it derives from?
10. A translated template keeps the original order of reasoning and is accurate. Why might reviewers still reject it?
11. Explain how the consequence of error should influence the amount of checking in a new domain.
12. A colleague proposes copying a template and changing only the nouns, to save time. What would you say?

### Answer Key

1. Domain adaptation changes the domain-specific parts of a tested template and keeps its tested structure. Re-testing is necessary because the changes can alter behaviour in ways the original tests did not cover.
2. Vocabulary (for example, a term with a different meaning), criteria (for example, what counts as evidence), sources (for example, which records are authoritative), risk and audience (for example, the consequence of error or the readers).
3. A changed meaning produces a plausible sentence that reads correctly to someone who has not noticed the shift. The reviewer may be from the old domain and so will not see the error.
4. A shared core with modules keeps improvements in one place, but a change to the core may alter a domain without notice. Separate templates allow free change in each domain, but they drift apart and fixes are not carried across.
5. In IT, severity is an operational impact level; in an estates setting it may be a grade that affects occupants' safety. The IT scale would understate or misdescribe the risk, so the field needed a domain-specific definition.
6. A forbidden claim is a statement the template must never make, such as declaring an asset safe without a qualified confirmation. It should be set by the accountable people in the domain, because they bear the consequence of the claim.
7. The company's standard was used to describe clauses as compliant or non-compliant, which is a legal conclusion. Local lawyers were accountable for such conclusions, so the template was changed to identify and quote departures and to leave legal effect to them.
8. The structural review checks whether the template's logic and format work as intended. The domain review checks whether the outputs are right in the field. The adapting team does the first; the expert does the second.
9. The derivation note allows a later reviewer to see which core changes may apply to the adapted version and to decide whether to bring them across.
10. Reviewers may expect a different order of reasoning, such as a conclusion first, and the output may therefore seem wrong for its readers even though its content is accurate.
11. A higher consequence of error calls for more checking, including review by a person, before an output is used. The consequence must be assessed for the new domain, not assumed from the old one.
12. Changing only the nouns leaves the old domain's criteria, sources, risk settings and forbidden claims in place. It is likely to produce fluent outputs that are wrong in the new domain, which costs more to correct than a proper adaptation.

---

## Glossary

| Term | Meaning |
|---|---|
| Core template | The shared structure and rules of a template that do not change between domains |
| Domain module | A set of domain-specific vocabulary, criteria, sources and settings added to a core template |
| Domain expert | A person accountable for judgement in a particular field |
| Forbidden claim | A statement a template must never make in a given domain |
| Term map | A record of shared words and their meanings in different domains |
| Terms of art | Words that are standard in a particular profession or region |
