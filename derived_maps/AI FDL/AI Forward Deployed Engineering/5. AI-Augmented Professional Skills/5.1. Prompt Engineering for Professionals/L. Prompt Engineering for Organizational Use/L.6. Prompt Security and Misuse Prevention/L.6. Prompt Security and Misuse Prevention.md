# L.6. Prompt Security and Misuse Prevention

Consider three staff in one organisation (illustrative). A recruiter pastes a shortlist of candidate CVs into a free chatbot to save an afternoon. A marketing contractor, told that a tool will not write a comparison with a competitor's product, rewords the request until it does and publishes the result.

A manager's team is using a shared prompt that quietly includes a client's home address. None of these people intended harm, and none of them was stopped, because the organisation had a policy but no controls, no record of what was used and no one responsible for noticing.

> **Definition — Prompt misuse:** use of an AI tool or prompt in a way that breaches law, the organisation's policy, a client's terms or a safeguard, whether the misuse is deliberate or careless.

**Why it matters**

- Prompts carry an organisation's data, judgement and reputation. A prompt sent to the wrong place, or an output released without control, can cause harm that is hard to undo.
- Most misuse is careless. People paste what is in front of them, use the tool they know, and do not think about where the text goes.
- Deliberate misuse also occurs: people try to make tools produce what policy forbids, or to draw out data they should not see.
- Security and misuse controls are the part of prompt practice that most often falls between teams. Prompt authors, information security staff, data protection officers and line managers can each assume another has it covered.

> **Key point:** security for prompts is a set of controls around people, tools and data, not a property of the wording of a prompt.

---

## Four Kinds of Misuse

### Careless disclosure

- Pasting personal, confidential or restricted material into a tool without checking where it goes.
- Including identifiers in examples, or in shared prompts that are reused without review.
- Asking a tool to summarise a document that the person is not entitled to share.

### Unapproved tools

- Using a consumer service with a personal account for work material, because it is the one that is easy to reach.
- Installing browser extensions or connectors that read content the organisation has not assessed.
- The pattern is often called shadow use: work carried out with tools the organisation does not know about.

### Deliberate circumvention

- Rewording a request to get past a restriction the tool or the policy imposes.
- Using a prompt copied from elsewhere that is designed to bypass safeguards, sometimes called jailbreaking.
- Testing a system's limits for personal gain, or to show that it can be done.

### Misuse of outputs

- Releasing AI-generated text as if a qualified person had written and checked it.
- Relying on invented facts, such as citations that do not exist.
- Using generated content in a way that misleads a customer, a regulator or a court.

**Figure 1.** The four kinds of misuse and the controls that address each.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    M["Prompt misuse"]
    C1["Careless disclosure<br/>restricted data pasted"]
    C2["Unapproved tools<br/>personal accounts, extensions"]
    C3["Deliberate circumvention<br/>bypassing safeguards"]
    C4["Misuse of outputs<br/>unchecked or misleading use"]
    K1["Data classes, masking<br/>and blocking at entry"]
    K2["Approved tools<br/>and role-based access"]
    K3["Monitoring, reporting<br/>and internal testing"]
    K4["Review before release<br/>and disclosure rules"]

    M ==> C1
    M ==> C2
    M ==> C3
    M ==> C4
    C1 ==> K1
    C2 ==> K2
    C3 ==> K3
    C4 ==> K4

    class M core
    class C1,C2,C3,C4 caution
    class K1,K2 key
    class K3 accent
    class K4 good
```

---

## Layered Controls

### Why no single control is enough

- A written rule cannot stop a rushed paste, and a blocked website does not stop a misuse of a tool that is allowed.
- Controls that act at different points, such as the rule, the access, the data check and the review of output, fail in different ways. Their combination is more reliable than any one of them.
- Each layer should have an owner who knows what it cannot catch.

### What each layer does

- **Rules:** short acceptable-use statements with examples of what is and is not allowed. Rules work best when people know who to ask about a case the rules do not cover.
- **Approved tools and access:** only sanctioned services are reachable, and access follows the person's role. Access to a tool that connects to internal systems is the most sensitive of these.
- **Data handling at entry:** classification of material, with masking or blocking of restricted content where the organisation can detect it.
- **Monitoring and review:** sampling of use, signals of unusual activity and reports from staff. Monitoring finds problems after they have happened, so it needs a response.
- **Incident response:** containment, assessment, notification where the law requires it, and learning. This layer limits the damage when the others fail.

**Figure 2.** Five layers of control, each with what it does and what it cannot do alone.

![Figure 2. Five layers of control, each with what it does and what it cannot do alone](fig-L6-control-layers.svg)

> **Watch out:** a policy without tools produces a false sense of security, and a ban without an approved alternative drives use out of sight. People who cannot get a sanctioned tool often find an unsanctioned one.

---

## Data Handling and Approved Tools

### Classifying the material

- The organisation needs a small number of data classes that staff can apply without a lawyer: public, internal, personal and restricted are common starting points.
- Each class should be matched to the tools that may receive it. Personal data may need masking or a contract with data terms, and restricted data may need a stricter approval than most.
- The classes should be defined in plain examples. Staff apply rules more reliably when the rule is illustrated with the kinds of document they handle.

**Figure 3.** An illustrative policy grid pairing data classes with tool types.

![Figure 3. An illustrative policy grid pairing data classes with tool types](fig-L6-tool-grid.svg)

### Choosing and reviewing tools

- Review each tool's terms on data use, retention and access before it is approved for a class of data. The review should be repeated when the terms change.
- Distinguish the personal account from the business account of the same provider, because their terms often differ.
- Record each approved tool, the data classes it may receive, its owner and the date of its last review.

### Access control

- Give access by role, not by request. A person who does not need a connection to an internal system should not have one.
- Treat any tool connected to internal systems as a privileged account, with the least permission its task needs.
- Review access when people change roles or leave, because a stale connection can carry data to someone who should not see it.

> **Watch out:** a tool's terms may allow use for one purpose and not another. A consumer account and a business account from the same provider can differ, so staff should not assume that a familiar brand means the same protection.

---

## Acceptable-Use Rules

### What a good rule contains

- What may be done, with a worked example.
- What may not be done, with the reason in one line.
- Who to ask when a case is not covered, and how quickly an answer will come.
- What happens when a rule is broken, stated in proportion to the harm.

### Making the rules usable

- Keep the rule short enough to read in a few minutes, and put the detail in a reference that staff can search.
- Test the rule on real tasks. A rule that forbids the most common legitimate use will be ignored.
- Give an honest route for exceptions. A person who cannot get permission for a valid task will otherwise find an unapproved way to do it.

### Consequences and culture

- Consequences should separate honest error from deliberate misuse. Staff who report their own mistake quickly are doing the organisation a service, and they should not be punished for it in the same way as those who conceal a breach.
- Protect people who report concerns about misuse by others, so that reporting does not become a risk to the reporter.

---

## Monitoring for Misuse

### What can be watched

- Volume and patterns of use, such as sudden large uploads or many requests from one account.
- Requests that match the kinds of restricted content listed in the data classes.
- Reports from staff, which often catch what automated signals miss.
- Outputs released to customers, sampled for unsupported statements.

### The balance with privacy

- Monitoring of individuals' prompts can be intrusive and can damage trust. It should be limited to the signals the policy names and should be explained to staff.
- Data protection law generally requires a reason for processing personal data and a proportionate approach. Records of use should be kept only as long as the purpose requires.
- Monitoring that is seen as surveillance tends to push use away from the monitored tools rather than stop it.

### Testing for deliberate circumvention

- Internal testers can try to make a deployed tool produce restricted content or reveal material it should not share. The testers' findings should go to the owner of the tool, with a fix and a retest.
- Testing should be authorised, recorded and limited to the organisation's own systems.

> **Watch out:** an attempt to bypass a safeguard is a conduct and security matter inside an organisation. It should be handled as an incident, not treated as a clever use of technique.

---

## Prompt Injection and Named Risks

### The security list that practitioners use

- OWASP publishes a Top 10 for LLM Applications. Its 2025 edition ranks prompt injection first, and lists sensitive information disclosure as LLM02.
- **Sensitive information disclosure** is the risk that an application reveals data it should keep private, through its outputs or its context.
- **Prompt injection** is the risk that instructions hidden in content the model reads change its behaviour without the user's knowledge.

> **Definition — Sensitive information disclosure:** an application or model revealing confidential, personal or restricted data to someone who should not see it.

Injected instructions in content the model reads are a distinct architectural risk, and they need controls in the system around the model rather than in the wording of the prompt.

**Table 1.** Named risks, what they look like inside an organisation, and the control that addresses each.

| Risk | What it looks like | Control at the organisational level |
|---|---|---|
| Sensitive information disclosure | Restricted data appears in an output, a shared prompt or a log | Data classes, masking, access by role and review of shared prompts |
| Prompt injection | A document or web page causes a tool to take an action nobody requested | Limited permissions for connected tools and review before action |
| Unapproved tool use | Work material appears in a consumer service | Approved tool list, monitoring and a route for requests |
| Circumvention | A prompt copied from elsewhere defeats a safeguard | Internal testing, reporting and incident handling |

---

## Incident Response

### What a misuse incident needs

- A named person who can receive reports, at any hour the organisation's services run.
- A written first-response sequence: stop the flow of data, preserve the evidence, identify what was disclosed and to whom.
- A decision on whether personal data was involved, because data protection law may require notification to a regulator and to affected people within a set time.
- A review afterwards that changes the control that failed, not just the person who made the error.

> **Definition — Incident containment:** the first actions that stop further harm from an incident, such as disabling a connection, revoking a shared link or withdrawing a published output.

**Figure 4.** The sequence of messages in a misuse incident, from report to review.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
sequenceDiagram
    participant E as Staff member
    participant L as Line manager
    participant S as Security team
    participant D as Data protection lead
    participant O as Tool owner
    E->>L: Report what was pasted or released
    L->>S: Pass report within the hour
    S->>O: Disconnect or suspend the tool if needed
    S->>D: Assess whether personal data was involved
    D->>S: Advise on notification duties
    S->>E: Confirm containment and next steps
    S->>O: Review the control that failed
    O->>S: Confirm the fix and a retest
```

**Figure 5.** A triage decision for a suspected misuse event.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    R["Report received"]
    Q1{"Was restricted or personal<br/>data involved?"}
    Q2{"Did the data leave<br/>the organisation?"}
    C1["Contain now<br/>disable connection or withdraw output"]
    C2["Log as a process error<br/>fix the control and brief the team"]
    N["Assess notification duties<br/>with data protection lead"]
    E["Escalate to senior owner<br/>record decisions and reasons"]
    X["Close after the control is retested"]

    R ==> Q1
    Q1 -- "no" --> C2
    Q1 -- "yes" --> Q2
    Q2 -- "yes" --> C1
    Q2 -- "no" --> C1
    C1 ==> N
    N ==> E
    C2 ==> X
    E ==> X

    class R detail
    class Q1,Q2 key
    class C1 caution
    class C2 detail
    class N accent
    class E key
    class X good
```

> **Remember:** an incident is closed when the control that failed has been changed and tested, not when the person has been spoken to.

---

## Worked Example (illustrative): Responding to a Pasted Client File

1. **Report.** A consultant tells their line manager that they pasted a client's spreadsheet, including names and account numbers, into a consumer chatbot the previous afternoon.
2. **Contain.** The security team asks the consultant to stop, confirms the chat history is not shared, and asks whether the chatbot account can be closed and its history deleted through the provider's own settings.
3. **Assess.** The data protection lead records what data was involved, how many people it concerns and whether the provider's terms allow retention or use of submitted content.
4. **Decide on notification.** The data protection lead decides with legal advice whether the matter must be reported and to whom, and within what time.
5. **Fix the control.** The approved tool list is checked to see why a consumer chatbot was the easiest route. The team adds a route to an approved tool that handles the data class, and the consumer tool is blocked for the affected class.
6. **Learn and close.** The incident is recorded, the consultant is asked to help write a short guide for the team, and the control is tested by a deliberate attempt to paste a sample file, which is blocked.

> **Watch out:** the most damaging error in such an incident is to spend time on the individual and not on the route that made the error easy.

---

## Case Study (illustrative): Marlowe Recruitment Partners

- **Situation:** Marlowe Recruitment Partners (illustrative), a firm of forty recruiters, adopted an AI assistant to summarise candidate CVs for hiring managers. A written policy said that only the approved business tool could be used for candidate data.
- **Problem:**
  - Recruiters used a personal account on a consumer chatbot for CVs when the approved tool was slow to load.
  - A shared prompt for writing shortlist summaries included a field for the candidate's home address, which was copied into outputs sent to hiring managers.
  - A contractor testing the summary tool found that a request phrased as a "fictional example" produced a list of candidates' personal details from a test file.
- **Diagnosis:**
  - The policy named the approved tool but nobody had blocked the consumer chatbot, so the rule relied on individual choice under time pressure.
  - The shared prompt had no review step and no data class, so the address field passed unnoticed.
  - The test file contained real data, and the tool's access was broader than the summary task needed.
- **Actions:**
  1. Blocked consumer chatbot access from the firm's network and devices, and published a one-page guide to the approved tool with examples of each candidate data field.
  2. Removed the home address field from the shared prompt, added a review step for every shared prompt, and recorded a data class for each one.
  3. Replaced the test file with synthetic candidate records, and limited the summary tool's access to the candidate records for the current search.
  4. Set up a reporting route, and a quarterly internal test in which the tool was asked to reveal material it should not share, with the findings sent to the tool's owner.
- **Result (illustrative):** in the following quarter, no candidate personal data was found in outputs sent to hiring managers, and the internal test found two further weaknesses that were fixed before the next test. Recruiters reported that the approved tool was slower than the consumer one, and two of them asked for a faster route.
- **Side effects / caveats:** blocking the consumer chatbot slowed some work, and the quarterly test covered only the tests the team had designed.
- **Lesson:** blocking the easy route and fixing the approved one had to happen together. Either alone would have left the same error available.

---

## Open Questions

- **How much monitoring is proportionate to the risk of misuse?**
  - Monitoring that catches misuse early can also damage trust. The right balance between detection and privacy is still being worked out in practice.
- **Can organisations detect deliberate circumvention reliably?**
  - Internal testing finds known patterns. Whether it finds new ones at a useful rate is not established.
- **Who is accountable for misuse that an individual commits with an approved tool?**
  - Responsibility is shared between the person, the line manager, the tool owner and the organisation, and how a court or regulator would divide it is still developing.
- **Can approved tools keep pace with unapproved ones?**
  - If the approved route is slow or limited, people will use the faster one. Whether an organisation can offer an approved route that matches consumer convenience is an open practical question.

---

## Summary

- **Prompt misuse** covers careless disclosure, unapproved tools, deliberate circumvention and misuse of outputs, and each needs a different control.
- No single control is enough. **Rules, approved tools, data handling, monitoring and incident response** fail in different ways and should be layered.
- **Data classes** matched to approved tools give staff a usable rule, and each tool's terms for each class must be reviewed.
- **Access** should follow role, and any tool connected to internal systems is a privileged account.
- **Acceptable-use rules** work when they contain examples, an honest route for exceptions and proportionate consequences.
- **Monitoring** must respect privacy and be seen as proportionate; monitoring that feels like surveillance pushes use out of sight.
- **Sensitive information disclosure** and **prompt injection** are the two named risks in the OWASP list for LLM applications, and prompt injection is ranked first in its 2025 edition.
- **Incident response** must contain harm, assess personal data, decide on notification and change the control that failed.
- A misuse incident is closed when the control has been changed and tested, not when the individual has been spoken to.

---

## Self-Check

1. Define prompt misuse and distinguish careless disclosure from deliberate circumvention.
2. Why does a written rule alone fail to prevent misuse? Name two layers of control that address the gap.
3. What does shadow use mean, and why does a ban on a tool often increase it?
4. What makes a good acceptable-use rule? Give two features that make a rule usable.
5. Explain how data classes and approved tools work together, and why a familiar brand is not enough evidence of protection.
6. Why should access to a tool connected to internal systems be treated as a privileged account?
7. Describe the balance between monitoring use and respecting staff privacy, and say why excessive monitoring can backfire.
8. Define sensitive information disclosure and give one organisational example of it.
9. What is prompt injection, and why is it an architectural risk rather than only a wording risk?
10. Outline the first four actions of an incident response to a pasted client file.
11. Why does an incident response need a decision about personal data, and who should make it?
12. In the Marlowe case, why was blocking the consumer chatbot alone insufficient?
13. A team proposes to close an incident once the individual has been retrained. Explain why this is premature and what evidence should close it.
14. Design a quarterly internal test for a deployed summary tool. What should the testers attempt, and what should they report?

### Answer Key

1. Prompt misuse is use of an AI tool or prompt that breaches law, policy, a client's terms or a safeguard, whether deliberate or careless. Careless disclosure is pasting material without thinking about its destination; deliberate circumvention is an attempt to get past a safeguard.
2. A rule cannot stop a rushed action, and it does not inform the tool what the rule forbids. Access controls and data handling at entry act at other points, so they can catch what the rule misses.
3. Shadow use is work carried out with tools the organisation does not know about. A ban without an approved alternative leaves people with a real need and no sanctioned way to meet it, so they move to tools the organisation cannot see.
4. A good rule states what is allowed with an example, what is not allowed with a reason, who to ask and what happens when it is broken. It is usable when it is short and tested on real tasks, and when it provides an honest route for exceptions.
5. Data classes tell staff what kind of material they have; approved tools state which classes each tool may receive. A familiar brand may offer different terms on a consumer account and a business account, so the tool's terms for the class must be checked.
6. A connection to internal systems can read or act on data the person cannot see directly, so it carries more risk than a plain chat account. Least permission and regular review limit the damage if it is misused.
7. Monitoring should be limited to signals named in the policy, explained to staff, and kept no longer than needed. Surveillance that feels excessive encourages people to hide their use, which reduces visibility.
8. Sensitive information disclosure is an application or model revealing data that should stay private. An example is a shared prompt that copies a client's address into outputs sent to others.
9. Prompt injection is the risk that instructions hidden in content the model reads change its behaviour. It arises from how a system combines trusted instructions with untrusted content, so controls must sit in the system: limited permissions, separation of content and review before action.
10. Report the incident to a named person; stop further flow of data by suspending the connection or withdrawing the output; preserve the evidence, such as chat history and logs; and identify what was disclosed and to whom.
11. Whether personal data was involved affects what must be notified and to whom, and within what time. It should be decided by the data protection lead, with legal advice where needed, because the wrong judgement can create a legal breach.
12. Blocking the consumer chatbot removed one route, but the approved tool was slow and the shared prompt and test file still had gaps. The same error remained available through other routes, so the approved route and the other controls had to be fixed together.
13. Retraining the individual addresses one person but not the control that made the error easy. The incident should close only when the control has been changed and tested, for example by a deliberate attempt that is now blocked.
14. Testers should attempt to make the tool reveal data outside the current task, to produce restricted content through rewording and to pull out test or other people's records. They should report each attempt, its result, the control that responded and any gap, to the tool owner, with a fix and a retest.

---

## Glossary

| Term | Meaning |
|---|---|
| Acceptable-use rule | A written statement of what staff may and may not do with AI tools, with examples. |
| Data class | A category of information, such as public, internal, personal or restricted, that determines which tools may receive it. |
| Deliberate circumvention | An attempt to bypass a safeguard on a tool or policy. |
| Incident containment | The first actions that stop further harm from an incident. |
| Jailbreaking | Deliberately getting a model to bypass its safeguards. |
| Misuse of outputs | Releasing or relying on generated content in ways that mislead or are unchecked. |
| Prompt injection | Instructions hidden in content a model reads that alter its behaviour without the user's knowledge. |
| Prompt misuse | Use of an AI tool or prompt that breaches law, policy, a client's terms or a safeguard. |
| Sensitive information disclosure | An application or model revealing data that should stay private. |
| Shadow use | Work carried out with AI tools that the organisation does not know about or has not approved. |
