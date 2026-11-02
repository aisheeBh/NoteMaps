# H.10. Building a Prompt Improvement Workflow

A customer-support team has used the same summary prompt for three months. On Monday two reports arrive: the summaries sometimes omit refund amounts, and sometimes quote policy numbers that do not exist. Nobody knows who owns the prompt, which report matters more, or how anyone would know that a new wording has not broken something else. A workflow is the set of agreed steps that answers those questions before the next report arrives.

> **Definition — Prompt improvement workflow:** the standing process that takes in reports of prompt failures and requests for change, sorts them by consequence and frequency, turns the accepted ones into tested prompt versions, releases them in controlled steps and records every outcome, so that improvement continues without depending on one person's memory.

**Why it matters**

- A prompt that is edited in place, with no record, cannot be explained. When a complaint arrives, nobody knows which wording produced the output or whether it still exists.
- Ad hoc fixes tend to repair the case that was reported and damage a case that was never looked at. A workflow makes that second kind of damage visible.
- Reports arrive from many directions, at different speeds and with different quality. Without a single intake, the loudest or most senior report gets attention, and the most frequent failure can go unrecorded for months.
- A workflow turns improvement from a favour into a capacity. A team that can release a tested change, and reverse it within the hour, can afford to act on evidence rather than on anxiety.

> **Key point:** the workflow is not the development method. The method decides how a single change is drafted and tested. The workflow decides which changes are worth making, in what order, under whose authority, how they reach users and how they are withdrawn when they fail.

---

## The Vocabulary of the Workflow

Four records carry the workflow. Each has a distinct job, and most failed workflows confuse two of them.

- **Failure log** — the record of observed failures and their suspected causes. Each entry describes what went wrong, with a reference to the input that caused it, the prompt version in use and the suspected location of the fault.
- **Change log** — the record of what changed in a prompt version and why, together with the test results before and after the change.
- **Backlog** — the ordered list of accepted change requests that have not yet been started.
- **Decision record** — a short entry that states a decision, the evidence on which it rests, the alternatives that were rejected and the person who approved it.

> **Definition — Prompt version:** one fixed wording of a prompt together with the model, the settings and the surrounding configuration it was tested with.

> **Definition — Test set:** a fixed set of inputs used to compare prompt versions, kept stable so that results can be compared across time.

> **Definition — Regression set:** the subset of the test set made of past failures and cases that must keep working. Every new version runs against it before release.

> **Definition — Last known good version:** the most recent prompt version whose test results were acceptable and whose live behaviour was acceptable for a defined period.

---

## Intake: One Front Door for Feedback

Intake is the point at which a signal becomes a record. Its purpose is that every signal arrives in the same shape, so that it can be compared with every other.

**Sources of signal**

- **Users** — thumbs-down ratings, free-text comments, support tickets that mention the tool.
- **Reviewers** — people who check outputs as part of their normal work and notice a pattern.
- **Sampling** — the routine review of a random selection of live outputs, described in the monitoring section below.
- **Automated checks** — failed format, length or forbidden-term tests on live output.
- **Incidents** — a decision, communication or action that was taken on the strength of a wrong output.
- **External change** — a notice from the model provider, or a change in the data the prompt receives, such as a new document template.

**Minimum fields for each intake record**

- **The input,** or a pointer to it. Where the input contains personal or confidential material, the record holds a redacted or synthetic copy that keeps the structure of the input.
- **The output that was judged wrong,** copied exactly.
- **The expected behaviour,** in the reporter's own words, and what the reporter wanted instead.
- **The prompt version, model and settings** in use when the output was produced. Without these the report cannot be reproduced.
- **The date, the reporter and the reporter's use of the output.** Whether the output was sent to a customer, filed or only read changes its severity.
- **Any action already taken,** such as an output that was corrected by hand.

> **Watch out:** the reporter's description is a hypothesis, not a diagnosis. "The summary is wrong" is an opinion. The intake should ask for the input and the output, and should not accept a report that cannot be checked.

> **In practice:** many teams place a short form or template in front of the intake channel. Its fields are the minimum above. A report that cannot fill the input field is returned to the reporter with one question, not held in an inbox.

**Duplicates**

- Several reports of one failure should become one failure-log entry with a count, not several competing tickets.
- Duplicates are matched on the failing behaviour, not on the wording of the complaint. Two people may describe the same missing refund figure in very different terms.

---

## Triage by Severity and Frequency

Triage decides how urgently each entry is handled and which route it takes. It answers two questions: how bad is the failure when it happens, and how often does it happen.

**Severity** is the consequence of the failure for the person who relies on the output.

- **Harm to a person** — a wrong medical, legal or safety-related statement, or the exposure of personal data.
- **Consequential error** — a wrong figure, clause or instruction that a decision or a customer communication would rely on.
- **Degraded service** — an output that is usable but misleading, incomplete or hard to act on.
- **Cosmetic** — a format or tone problem that does not change the substance.

**Frequency** is how often the failure occurs among the inputs the prompt receives. It is estimated from the failure log, the sampled monitoring data and the count of duplicate reports. It is an estimate, and it should carry the basis on which it was made.

> **Formula (illustrative):** priority band = the severity band first; within a band, rank by estimated weekly occurrences. Any severity-one item is handled regardless of frequency.

**Worked example (illustrative): three entries in one week**

| Entry | Severity | Estimated weekly occurrences | Triage outcome |
|---|---|---|---|
| Exposure of a customer identifier in the summary | One: exposure of personal data | About 1 | Handled at once; the prompt is taken out of use until the cause is found |
| Refund amount omitted in long invoices | Two: consequential error | About 12 | Next change request; reproduced within two days |
| Bullet points in an unexpected order | Four: cosmetic | About 40 | Backlog, batched with other formatting items |

The rare exposure outranks the frequent cosmetic issue, which is the intended result. The refund error sits between them because its consequence is real and its frequency is high enough to matter.

**Table 1.** Triage bands, what they mean and the response each one should receive.

| Band | Typical consequence | Response | Who decides |
|---|---|---|---|
| One | Harm, legal exposure or personal-data exposure | Immediate containment, then rollback or withdrawal | Owner, with a named risk contact |
| Two | Consequential error that a decision or communication would rely on | Reproduce within days; change request in the next cycle | Owner |
| Three | Degraded or misleading output, usable with effort | Backlog, ordered by frequency | Owner, on the weekly review |
| Four | Cosmetic or stylistic | Backlog, batched; may be closed if no one is affected | Owner or author |

**Figure 1.** Triage bands crossed with frequency, showing the response each combination receives.

![Figure 1. Triage bands crossed with frequency, showing the response each combination receives](fig-H10-triage-matrix.svg)

> **Watch out:** frequency is biased by who reports. A small group of heavy users can dominate the intake, and a failure that nobody notices because people have stopped using the tool for that task will look rare. Compare intake counts with sampled monitoring before ranking.

> **Remember:** triage is a decision about order, not a verdict on the prompt. An entry can be low priority today and become urgent when the input mix changes.

**Figure 2.** The path a reported failure takes from intake to release, with the rollback route for a released version that fails.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    IN["Intake<br/>one form, one failure log"]
    TR{"Triage<br/>severity band and frequency"}
    RP["Reproduce with<br/>a fixed input"]
    DG["Diagnose the<br/>location of the fault"]
    CR["Change request<br/>one component, expected effect"]
    RT["Test on the test set<br/>and the regression set"]
    SR{"Passes agreed<br/>tolerance?"}
    RL["Staged release<br/>with the version logged"]
    MO["Post-release monitoring<br/>sampled outputs"]
    RB["Roll back to the<br/>last known good version"]
    BL["Backlog<br/>ordered for review"]

    IN ==> TR
    TR -- "band one" --> RP
    TR -- "bands two and three" --> BL
    TR -- "band four" --> BL
    BL -. "reviewed weekly" .-> RP
    RP ==> DG ==> CR ==> RT ==> SR
    SR -- "yes" --> RL ==> MO
    SR -- "no" --> CR
    MO -- "failure confirmed" --> RB
    RB -. "failure logged" .-> IN

    class IN,TR core
    class RP,DG,CR,RT key
    class SR detail
    class RL,MO good
    class RB caution
    class BL accent
```

---

## Reproducing a Reported Failure

A failure that cannot be reproduced cannot be fixed with any confidence. Reproduction turns the reporter's account into an observation that anyone on the team can repeat.

**Steps**

1. **Copy the exact input** from the intake record. If it contains personal or confidential material, use a synthetic input that keeps the same structure, length, position of the decisive fact and format.
2. **Record the conditions** of the run: prompt version, model name and version, every setting, the date and any tool or retrieved material included.
3. **Run it several times** with the same conditions. Settings that are meant to make output repeatable still produce some variation between runs, so one run is not enough to say whether the failure occurs.
4. **Store the outputs verbatim,** not as summaries, so that a later reviewer can see exactly what was produced.
5. **Classify the result:**
   - *Reproduced consistently* — the failure appears in most runs.
   - *Reproduced intermittently* — it appears in some runs; the rate itself is a finding.
   - *Not reproduced* — check what differs from the original run before concluding the report was wrong.

**Common reasons a failure disappears**

- The model provider has changed the model behind the same name.
- The original input was truncated, reformatted or shortened when it was copied.
- Retrieved material or a tool result differed from the original run.
- The prompt version in the record was not the version actually deployed.

> **Watch out:** a report that cannot be reproduced is not closed by default. Keep it in the failure log with its conditions, because a second report of the same kind may reveal the missing condition.

**Worked example (illustrative): the missing refund figure**

- **Report:** "The summary left out the refund amount on a long invoice."
- **Fixed input:** a synthetic invoice of about thirty line items, with the refund in a table at the end.
- **Conditions:** prompt version 2.3, the same model and settings as production, five runs for each of two positions of the refund line.
- **Result (illustrative):** with the refund at the end, the refund was missing in three of ten runs. With the refund near the top, it was missing in none.
- **Conclusion:** the failure is reproducible and depends on the position of the fact in a long input. It is a consequential error, so the entry moves to a change request.

> **Remember:** the reproduction is a test case in its own right. Add it to the regression set once the failure is understood, so that the fix can be checked against it.

---

## Diagnosing Before Changing

Diagnosis names the part of the prompt or its environment that is most likely responsible. It is the step most often skipped, because a visible failure invites an immediate edit.

- **Diagnose by location.** The likely places are the instruction, the context, the input formatting, the examples, the output format, the constraints and the model or settings.
- **Write the suspected cause into the failure log** before proposing a change. The suspected cause is then tested, not assumed.
- **Check the environment first.** A changed model, a changed document template or a changed retrieved passage may explain a failure without any prompt edit.
- **Avoid patch accumulation.** A prompt that grows a new rule for every reported failure becomes contradictory and slow. Diagnosis asks whether an existing component is unclear, not whether a new sentence can be added.

**Table 2.** Common symptoms, the places to look first and the test that separates the explanations.

| Symptom | Places to look first | Separating test |
|---|---|---|
| Fact missing from long input | Position of the fact; length of input; output format | Move the fact to the start and to the end, and compare |
| Output format breaks downstream | Output specification; examples that show a different format | Run the same input with the format restated at the point of use |
| Sudden change with no prompt edit | Model version; retrieved material; template changes | Run the old prompt version on the new environment, and the new version on the old environment |
| Correct in testing, wrong in production | Test set does not match live inputs; sampling | Compare the input mix of the test set with a sample of live inputs |
| Behaviour differs across staff | Different settings, different prompt copies | Compare the stored prompt and settings used by each person |

> **Key point:** a diagnosis is confirmed when the test that separates the explanations changes the result in the predicted direction. A plausible story is not a diagnosis.

---

## The Change Request

A change request is the unit of work that the workflow schedules. It binds one proposed change to one or more failure-log entries and states how the change will be judged.

**Fields of a change request**

- **Failure references** — the entries the change is meant to address.
- **Suspected cause** — the diagnosis, with the test that supports it.
- **Proposed change** — ideally one component, stated exactly, with the old and new wording side by side.
- **Expected effect** — which reproduced cases should improve, and by how much, stated before testing.
- **Risk to other cases** — which parts of the regression set could be affected and why.
- **Test plan** — the sets to be run and the pass rule.
- **Rollback note** — the version to return to if the change fails.
- **Requester, owner and reviewer** — the people named in the roles section below.

> **Watch out:** a change request that bundles several edits makes results uninterpretable. If two components must change together, record that as the reason, and test the combination as its own version.

Writing the expected effect before testing is the most useful discipline in the request. It prevents the common pattern in which any result is later described as an improvement.

---

## Testing Against the Regression Set

Testing answers one question: does the new version fix what was reported without losing what already worked?

**Composition of the regression set**

- **Past failures** — every failure that was fixed before. These must stay fixed.
- **Typical cases** — a sample that represents the ordinary input mix.
- **Edge cases** — long, short, unusual, contradictory or incomplete inputs.
- **A held-out subset** — cases that were never used while drafting the change. Without it, the new version is tuned to the cases the author has already seen.

**Pass rule.** Before the test runs, the team writes the rule. For example: the reproduced failure must pass in at least nine of ten runs; no regression-set case that passed before may fail in more than two of ten runs; the held-out subset must not fall in pass rate. These numbers are illustrative. The principle is that the rule is fixed first.

**Recording.** Each run stores the version, the input identifier, the output and the pass or fail result. The change log then carries a before-and-after table, not a single summary score.

> **Watch out:** adding each newly fixed case to the regression set and then testing only against the set is a slow form of overfitting. Keep the held-out subset out of drafting, and report its result separately.

> **In practice:** a test run that takes an hour is often the difference between a team that tests every change and a team that tests when it remembers. Keep the set small enough to run on every change, and run a larger set less often.

---

## Staged Release

A tested version still meets live inputs that the test set did not contain. A staged release limits how many users meet it before the evidence is sufficient.

- **Stage one: shadow or internal use.** The new version runs beside the current one, or is used by the owner and reviewers. Its outputs are compared, not sent to customers.
- **Stage two: limited cohort.** A small share of real requests, or one team, uses the new version. Outputs are sampled and reviewed against the exit criteria.
- **Stage three: full release.** The new version becomes the default. The previous version stays available for return.

Each stage has entry and exit criteria written in advance. The exit criteria name the sample size, the review method and the threshold. Moving forward is a decision, and it is recorded as one.

> **Key point:** version pinning matters. If the application selects the prompt by name, and the name always points to the newest text, there is no way to return to the previous version without editing production. Each version needs a stable identifier, and the application should refer to that identifier.

**Watch out:** the release must include the model and settings. A prompt released with a changed temperature, or a different model alias, is a different version, even though its text is unchanged.

---

## Rollback to the Last Known Good Version

Rollback is the return to the last known good version when a released version fails. It is a planned operation with triggers, not an improvised reaction.

**Triggers to agree in advance**

- A severity-one report, or any confirmed case of personal-data exposure.
- A confirmed rise in a sampled failure rate above the threshold set in the release plan.
- A regression-set failure found on live samples.
- A change in model or settings by the provider, followed by a failure in testing.

**Rules for rollback**

- **The last known good version is a status, not a file.** A version earns the label only after it has run in live use for the agreed period and its sampled results met the criteria.
- **Rollback is a release.** It is logged, communicated to the owner and the users affected, and tested in the same way as any other version.
- **The failed version is kept.** It is needed for diagnosis, and removing it destroys the evidence.
- **Roll back the whole configuration.** The model, settings, retrieved sources and output parser must return to the state that was known to work.

> **Watch out:** a rollback that restores the prompt text but not the model alias, or that leaves a changed document template in place, reproduces the failure under a different name. The rollback checklist should name each part of the configuration.

**Figure 3.** The versions of one prompt over time, with the last known good version marked and a failed release returned to it.

![Figure 3. The versions of one prompt over time, with the last known good version marked and a failed release returned to it](fig-H10-version-lineage.svg)

**Figure 4.** Deciding whether a live failure should trigger rollback, containment or a change request.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000
    classDef muted   fill:#E6E6E6,stroke:#666666,stroke-width:1px,stroke-dasharray:2 4,color:#222222

    F["Live failure reported<br/>or sampled"]
    P{"Personal data or<br/>a consequential error?"}
    C{"Does the failure follow<br/>the new version?"}
    K["Contain now<br/>withdraw the output path"]
    RB["Roll back to the<br/>last known good version"]
    CM["Confirm the cause<br/>in the configuration"]
    CR["Open a change request<br/>for the next cycle"]
    NO["Log as a failure<br/>and keep watching"]

    F ==> P
    P -- "yes" --> K ==> RB
    P -- "no" --> C
    C -- "yes" --> RB
    C -- "no" --> CM
    CM -- "environment cause" --> CR
    CM -- "prompt cause" --> CR
    CM -- "not confirmed" --> NO

    class F key
    class P,C key
    class K caution
    class RB good
    class CM detail
    class CR accent
    class NO muted
```

---

## Post-Release Monitoring

Monitoring checks that a released version continues to behave as tested, in the conditions it now meets. It is the source of many of the workflow's new entries.

- **Sampled review.** A fixed share of live outputs is reviewed against the criteria each week. The sample is random, so that the review does not show only the cases people chose to look at.
- **Automated checks.** Format, length, required fields and forbidden terms are checked on every output, which is cheap and catches many regressions.
- **Linking feedback to versions.** Every user report carries the version identifier, so that a rise in complaints can be traced to a release.
- **Watching the inputs.** New products, document layouts, languages or customer segments change the input mix. A prompt tested on last year's inputs may face different ones now.
- **Watching the provider.** Model changes can alter behaviour without any change to the prompt. A change notice, or a failing check after an unexplained shift in output, starts a reproduction.

> **Watch out:** a monitoring dashboard that nobody reads is not monitoring. Each metric needs a named reviewer and a threshold that produces an action.

**Worked example (illustrative): a watch period after release**

- The release plan sets a two-week watch period, a sample of 50 outputs per week, and a threshold of three failed reviews in any week as the trigger for a closer look.
- In week one, two failures are found, both on invoices in a new layout. The team adds the layout to the test set rather than rolling back, because the failures are explained and bounded.
- In week two, a third failure of a different kind appears. The rule now requires a diagnosis within two days.

---

## Cadence of Review

A workflow needs a rhythm. Without one, intake accumulates, the backlog goes stale and the team reacts only to the most recent complaint.

**Figure 5.** Activities of the workflow arranged by how often each one should happen.

![Figure 5. Activities of the workflow arranged by how often each one should happen](fig-H10-review-cadence.svg)

- **Continuous.** Intake is read every working day. Band-one items are handled at once.
- **Weekly.** A short triage meeting orders the backlog, assigns reproduction work, reviews the sample, and decides which change requests start.
- **Monthly.** The failure log is reviewed for patterns: repeated failure locations, input types that generate most failures, and entries that have remained open too long. Stale regression cases are retired or updated.
- **Quarterly.** The workflow itself is reviewed. Are triage decisions being followed? Is the time from report to release reasonable? Has the test set kept up with the input mix? Has the provider changed a model?

> **Key point:** the cadence should match the rate of change of the inputs and the models, not the convenience of the calendar. A prompt used for a fast-moving product line needs shorter cycles than one used for a stable form.

> **Watch out:** a weekly meeting that produces no decision records is a status report. Every item leaves the meeting with a decision: start, defer, close or escalate.

---

## Backlog and Decision Records

The backlog holds accepted work that is not yet in progress. Its size is a warning sign, because an ever-growing backlog means the workflow is accepting more signals than it can act on.

**Rules that keep the backlog useful**

- **Order by triage band, then frequency, then age.** Age prevents old items from disappearing under new ones.
- **Limit work in progress.** Illustratively, one active change request per prompt at a time. Parallel edits to the same prompt produce versions that cannot be compared.
- **Close with a reason.** An item closed as not reproduced, duplicated, deferred or superseded keeps its reason in the record.
- **Review deferred items on a date.** Deferral without a date becomes permanent.

**Decision records** are the memory of the workflow. Each contains the decision, the evidence, the alternatives, the approver and the conditions under which the decision should be reopened. A decision to accept a small loss of accuracy for a large gain in format consistency, for instance, should say so, and should name the test that would show the trade has turned against the team.

**Table 3.** The three main records, what each answers and where each is kept.

| Record | Question it answers | Typical content | Kept by |
|---|---|---|---|
| Failure log | What went wrong, where and how often? | Input reference, output, version, suspected cause, count | Owner, updated by intake and triage |
| Change log | What changed, and did the result improve? | Versions, change made, before and after results, release date | Author, checked by reviewer |
| Decision record | Why was this decided, and by whom? | Decision, evidence, alternatives, approver, reopen conditions | Owner |

> **Remember:** the change log says what happened to the prompt. The decision record says why the team chose it. Both are needed, because a later reader can reverse a change safely only if they know the reason for it.

---

## Who Does What

Workflows fail most often in the handoffs between people. Naming each role, and what it must not decide, removes much of the ambiguity.

**Figure 6.** Handoffs between the people who take part in an improvement cycle.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    RQ["Requester<br/>reports the failure or need"]
    OW["Owner<br/>accountable; sets priority"]
    AU["Author<br/>drafts the change request and version"]
    RV["Reviewer<br/>second person; checks the change"]
    TS["Tester<br/>runs the sets and records results"]
    RO["Release operator<br/>applies or withdraws the version"]

    RQ ==> OW
    OW ==> AU
    AU ==> RV
    RV -- "approved" --> TS
    RV -. "returned with reasons" .-> AU
    TS ==> OW
    OW -- "release decision" --> RO
    RO -. "outcome logged" .-> OW

    class RQ detail
    class OW core
    class AU key
    class RV accent
    class TS key
    class RO good
```

- **Requester** — the person who reports a failure or asks for a change. Supplies the input, the output and the expected behaviour, and is told the outcome.
- **Owner** — accountable for the prompt, its failure log, its backlog and its release decisions. Sets priority within the triage rules. Does not normally write the change.
- **Author** — drafts the change request and the new version, and writes the expected effect before testing. Does not judge their own result alone.
- **Reviewer** — a second person who checks the diagnosis, the change and the pass rule before testing starts. Can return a change with reasons.
- **Tester** — runs the test set and the regression set, records every result and reports them without interpretation. Where practical, is not the author.
- **Release operator** — applies a release or a rollback, using the version identifier, and confirms the configuration matches the record.

**Table 4.** The roles, what each is responsible for and the decision each must not take alone.

| Role | Responsible for | Must not decide alone |
|---|---|---|
| Requester | Accurate report with input and output | Priority, or that a change is needed |
| Owner | Priority, backlog, release decision | Its own change without review |
| Author | Diagnosis, change, expected effect | That the test passed |
| Reviewer | Challenge to the diagnosis and change | The release |
| Tester | Results, recorded faithfully | Interpretation of a marginal result |
| Release operator | Correct configuration in use | Whether a version is safe to keep |

> **Watch out:** a small team often lets one person play every role. That is acceptable for low-band items, but a severity-one change needs a second person to review it, even if the first person is senior.

---

## Putting the Workflow to Work

### Case study (illustrative): A claims summary workflow in an insurance team

- **Situation:** an insurance claims team of about fifteen people used a prompt to summarise claim files for adjusters. Summaries were read before decisions were made. The prompt was edited by whoever noticed a problem, and the team had no record of which version was in use on a given day.
- **Problem:**
  - Two adjusters reported that summaries occasionally listed a coverage limit that did not match the policy schedule.
  - A third report, from a team lead, said that a summary had been sent to a claimant with a wrong excess amount.
  - Nobody could say which prompt text had produced those summaries.
- **Diagnosis:**
  - The failure log did not exist; reports arrived by email and in conversation.
  - The prompt had been edited four times in six weeks without version numbers.
  - The excess-amount failure was severity one, because it reached a customer.
- **Actions:**
  1. Created one intake form with the minimum fields. Input copies were redacted by replacing names and identifiers with synthetic values of the same format.
  2. Triaged the excess-amount report as band one. The prompt was taken out of customer-facing use the same day, and summaries were checked by hand until a fix was tested.
  3. Reproduced the failure with a synthetic file. The cause was a second instruction that asked for the "amount payable", which the model sometimes read as the excess.
  4. Wrote a change request that separated the two terms, added a worked example, and stated the expected effect on five reproduced cases.
  5. Built a regression set of forty files, including the past failures and a held-out set of twelve files not used in drafting.
  6. Released in two stages: a shadow run for one week, then a single team for a fortnight, with ten sampled outputs per day reviewed by a second adjuster.
  7. Recorded the previous version as the last known good version and kept it available for return.
- **Result (illustrative):** the excess-amount error did not recur in the held-out set or in the sampled outputs. Reviewers reported fewer clarification requests from adjusters after the change.
- **Side effects / caveats:**
  - Hand-checking every summary during the containment period slowed claims work for two days.
  - The second-person review added time to each change; the team accepted this for band-one and band-two items only.
  - Results came from a small sample, so the team treated them as a first signal rather than proof.
- **Lesson:** the most valuable step was naming the severity band before anyone edited the prompt. Once the consequence was clear, the containment, the reproduction and the review all followed from it.

---

## Open Questions

- **How should frequency be estimated when most failures are never reported?**
  - Sampled review helps, but the sample is small for rare failures, and users who notice problems are not a random group.
- **How much review is enough for a change that looks trivial?**
  - Small wording changes can alter outputs in unexpected ways, yet mandatory review of every change slows the workflow. No agreed threshold exists.
- **When should a team retire a prompt rather than keep improving it?**
  - Repeated patches can make a prompt contradictory. The point at which rewriting from a fresh specification is cheaper has not been studied well for prompts.
- **How should rollback work when the model provider changes a model without notice?**
  - A prompt cannot be returned to a model that no longer exists. Pinning model versions helps only where the provider offers them for long enough.

---

## Summary

- A **prompt improvement workflow** turns reports into tested, released and reversible changes, with every step recorded.
- **Intake** uses one form, with input, output, version, settings, date and use of the output. The reporter's description is a hypothesis until the input is checked.
- **Triage** ranks by **severity band first**, then by frequency, with band-one items handled at once whatever their frequency.
- **Reproduction** uses a fixed input, several runs and verbatim storage. A failure that cannot be reproduced stays in the failure log.
- **Diagnosis** names the location of the fault and is tested before any change is written.
- A **change request** states the expected effect and the pass rule before testing begins.
- The **regression set** holds past failures, typical and edge cases, and a held-out subset that drafting never sees.
- **Staged release** uses version identifiers, exit criteria and a previous version kept for return.
- **Rollback** is triggered by rules set in advance, applies to the whole configuration, and keeps the failed version for diagnosis.
- **Cadence** runs daily for intake and band-one items, weekly for triage, monthly for patterns and quarterly for the workflow itself.
- The **failure log**, **change log** and **decision record** answer different questions; all three are needed.
- Named **roles** (requester, owner, author, reviewer, tester, release operator) keep the handoffs clear, and the owner decides priority.

---

## Self-Check

1. Name the four records of the workflow and state the question each answers.
2. What is the difference between a prompt version and a test set?
3. List the minimum fields an intake record needs, and explain why the prompt version and settings are among them.
4. Why is the reporter's description of a failure treated as a hypothesis rather than a diagnosis?
5. Explain how severity and frequency combine in triage. Why should a rare band-one item outrank a frequent cosmetic one?
6. Describe the steps of reproducing a failure with a fixed input, and say what a result of "reproduced intermittently" tells you.
7. Why does a failure sometimes disappear when the same prompt is run again a week later?
8. What is the danger of adding a new rule to a prompt for every reported failure?
9. What must be written down before a change is tested, and why?
10. Describe the held-out subset of a regression set and explain what it protects against.
11. In a staged release, what is an exit criterion, and why should it be written before the stage begins?
12. A team rolls back a prompt after a failure, but the failure continues. Name three parts of the configuration that may still be wrong.
13. Design a cadence for a prompt that serves a fast-changing product line. Justify the weekly and monthly steps.
14. A senior colleague wants to approve a change alone because it is small. Explain the case for a second reviewer, and say when you would accept the colleague's approval without one.

### Answer Key

1. The failure log records what went wrong, where and how often. The change log records what changed and whether it helped. The backlog holds accepted, unstarted work. The decision record records why a decision was made, by whom, and under what conditions it should be reopened.
2. A prompt version is one fixed wording together with its model, settings and configuration. A test set is a fixed collection of inputs used to compare versions. Versions are what is compared; the test set is what they are compared on.
3. The input or a redacted copy, the output judged wrong, the expected behaviour, the prompt version, model and settings, the date, the reporter, and how the output was used. The version and settings matter because without them the failure cannot be reproduced, and a later version may already have changed the behaviour.
4. People describe failures from their own purpose, often in general terms. A claim that the summary is wrong may refer to a missing figure, an invented clause or a tone problem. Only the input and output can show which, so the intake asks for them before accepting the report as a diagnosis.
5. Severity states the consequence and frequency states how often it occurs. Triage ranks severity band first because a single exposure of personal data can cause harm that many cosmetic errors do not. Frequency orders items within a band, and cosmetic items are batched because they do not change what the reader relies on.
6. Copy the input, or a synthetic version with the same structure; record the conditions; run several times; store outputs verbatim; classify as consistent, intermittent or not reproduced. Intermittent reproduction means the failure has a rate, and the rate is evidence about its cause and about how a fix should be judged.
7. The model behind the name may have been changed by the provider, the stored input may have been altered when copied, a retrieved passage may differ, or the version deployed may not have been the version recorded. Each must be checked before the report is closed.
8. The prompt accumulates contradictory and overlapping rules, becomes slower and harder to interpret, and tends to fix the reported case while damaging others. The diagnosis should ask whether an existing component is unclear.
9. The suspected cause, the single proposed change, the expected effect on named failures, the risk to other cases, the pass rule and the rollback version. Writing the expected effect and pass rule first prevents any result from being described as an improvement after the fact.
10. The held-out subset is a set of cases never used while drafting the change. It protects against tuning a version to cases the author has already seen, which makes results look better than they will be on new inputs.
11. An exit criterion is the condition that must be met before moving to the next stage, such as a sample size, a review method and a failure threshold. Writing it first prevents the team from moving forward because the stage has simply run long enough, and makes the decision recordable.
12. The model alias or provider setting, the settings such as temperature, the retrieved sources or the document template, and the output parser. Any of these may still produce the failure after the prompt text has been restored.
13. A fast-changing product line produces new input types quickly, so the test set and sampled review need frequent refreshes. A weekly triage keeps the backlog moving and stops intake from accumulating; a monthly review finds patterns that single reports hide and retires stale test cases. The exact intervals are a judgement and should follow the rate of change.
14. A small change can alter outputs in unexpected ways, and a single reviewer shares the author's assumptions. A second person checks the diagnosis and the pass rule, not just the text. A senior approval can be accepted without a second review only for a band-four item with no consequence and a test result already recorded, and even then the approval should be logged.

---

## Glossary

| Term | Meaning |
|---|---|
| Backlog | Ordered list of accepted change requests not yet started. |
| Change log | Record of what changed in a prompt version, why, and the results before and after. |
| Change request | A proposed change bound to failure entries, with its expected effect and pass rule. |
| Decision record | Short entry stating a decision, its evidence, alternatives, approver and reopen conditions. |
| Failure log | Record of observed failures, their inputs, versions and suspected causes. |
| Held-out subset | Test cases never used while drafting a change, kept to judge it fairly. |
| Intake | The single point where feedback and reports enter the workflow in a common form. |
| Last known good version | Most recent prompt version whose tests and live behaviour were acceptable for a defined period. |
| Prompt improvement workflow | The standing process for intake, triage, testing, release, rollback and review of prompt changes. |
| Prompt version | One fixed wording of a prompt together with its model, settings and configuration. |
| Regression set | Past failures and must-keep cases that every new version must pass. |
| Rollback | Return to the last known good version, including the whole configuration, after a failed release. |
| Severity band | A grade of the consequence of a failure, used to decide urgency and route. |
| Staged release | Release in defined stages, each with entry and exit criteria. |
| Test set | Fixed inputs used to compare prompt versions over time. |
| Triage | Classifying reported items by severity and frequency and deciding their route and priority. |
