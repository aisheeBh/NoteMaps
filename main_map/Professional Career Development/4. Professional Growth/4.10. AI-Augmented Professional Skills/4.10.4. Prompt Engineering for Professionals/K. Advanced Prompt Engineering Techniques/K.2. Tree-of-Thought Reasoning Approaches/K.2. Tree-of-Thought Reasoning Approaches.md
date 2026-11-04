# K.2. Tree-of-Thought Reasoning Approaches

A product team must choose the order in which three features will launch. Each order carries different dependencies, risks and costs, and an early choice rules out several later ones. A single chain of reasoning commits to one order at the first step and then builds on it. A tree-of-thought approach asks the model to propose several possible next moves, to judge each one, and to continue only with the most promising, returning to earlier choices when a branch fails.

> **Definition — Tree of thoughts:** a prompting and problem-solving approach in which a language model explores several intermediate reasoning paths as a branching search, evaluating partial solutions and choosing which to extend.

**Why it matters**

- Many professional problems are not solved by one correct sequence of steps. They require comparing alternatives before committing to any of them.
- A left-to-right chain cannot easily reconsider an early decision once it has been written, so a poor first move can dominate the rest of the answer.
- Search-style prompting makes the alternatives visible, which helps a reviewer see what was considered and why it was rejected.
- The approach is costly. Knowing when the extra exploration is worth its price is part of the skill.

---

## Why a Single Chain Can Commit Too Early

A standard language model generates its output token by token, from left to right. Each token follows from what has already been written, so the model has no native way to step back, compare two openings and return to the better one. The Tree of Thoughts authors described this limitation directly: left-to-right generation constrains performance on tasks that need exploration, lookahead or backtracking.

> **Definition — Thought:** a coherent unit of intermediate text, such as a partial plan, a partial calculation or a candidate next step, that the model can generate, judge and extend.

> **Key point:** the difficulty is not that a single chain is wrong. It is that a single chain cannot test its own alternatives while it is being written.

### The contrast in shape

**Figure 1.** A single chain of steps compared with a branching search over the same problem.

![Figure 1. A single chain of steps compared with a branching search over the same problem](fig-K2-chain-vs-tree.svg)

- **A chain** has one path, and every step inherits the commitments of the steps before it.
  - A flaw discovered late can only be repaired by starting again.
- **A tree** holds several partial paths at once.
  - Weak branches are abandoned early, and strong branches are extended.

---

## How Tree-of-Thought Search Works

Tree-of-thought prompting can be understood as a loop with four operations. The model generates candidate thoughts, evaluates them, keeps some and discards others, and then extends the kept ones until a solution is reached or the budget is spent.

**Figure 2.** The loop that drives a tree-of-thought search, from candidate generation to solution or backtracking.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000
    classDef accent  fill:#FFE6A8,stroke:#7A5200,stroke-width:2px,stroke-dasharray:8 4,color:#000000

    S["Current partial state"]
    G["Generate several<br/>candidate next thoughts"]
    E["Evaluate each candidate<br/>as a partial solution"]
    K{"Promising enough<br/>to extend?"}
    X["Discard the candidate<br/>and backtrack"]
    F{"Complete solution<br/>reached?"}
    D["Return the solution<br/>with its reasoning path"]

    S ==> G
    G ==> E
    E ==> K
    K -- "no" --> X
    X -.-> G
    K == "yes" ==> F
    F -- "no" --> S
    F == "yes" ==> D

    class S core
    class G,E key
    class K,F accent
    class X caution
    class D good
```

### Generating candidates

- **Several options at each step** — the model is asked for a small number of distinct next thoughts, not one.
  - Diversity matters. Five near-identical candidates explore almost nothing.
- **Breadth and depth** — how many candidates are kept at each level, and how far down the tree the search goes, are design choices.
  - Classical search methods, such as breadth-first and depth-first search, supply the vocabulary for these choices.

### Evaluating candidates

- **Self-evaluation** — the same model, or a second prompt, rates each partial path.
  - The rating might be a label such as "sure, likely or impossible", or a score.
- **Evaluation is the weakest link.** If the rating is unreliable, the search keeps the wrong branches and discards the right ones.
  - A rating should be checked against an independent test wherever one exists, such as an arithmetic check or a source document.

> **Watch out:** asking a model to judge and correct its own answers does not reliably improve reasoning. Huang and colleagues (2024) found that, without external feedback, large language models generally did not improve their reasoning through self-correction, and accuracy sometimes fell. Tree search therefore needs an external check at least at its final step.

### Keeping, expanding and backtracking

- **Pruning** — branches judged unpromising are removed from further exploration.
  - Pruning controls cost, but it is only as good as the evaluation behind it.
- **Expansion** — kept branches generate new candidates, and the cycle repeats.
- **Backtracking** — when a branch reaches a dead end, the search returns to an earlier state and tries another option.
  - A dead end is a partial path from which no complete solution can be reached.

> **Definition — Dead end:** a partial path that cannot be extended to a complete solution, so further effort along it is wasted.

---

## Worked Example (illustrative): A Game of 24

The Game of 24 is an arithmetic puzzle. The player is given four numbers and must combine them, each used once, with addition, subtraction, multiplication and division to reach exactly 24. It is a useful test of search because most first moves are dead ends, and the solver cannot tell this without looking ahead.

Take the numbers 3, 3, 8 and 8. Three possible first moves branch from the start. Two lead to states with no route to 24, and one leads to a solution.

**Figure 3.** A partial search tree for the numbers 3, 3, 8 and 8, showing two dead ends and one solution path. Other continuations are omitted.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    R["Start with 3, 3, 8 and 8"]
    A["Add the two 3s to get 6<br/>leaves 6, 8 and 8"]
    B["Divide 8 by 3 to get 8/3<br/>leaves 3, 8 and 8/3"]
    C["Subtract 8 from 8 to get 0<br/>leaves 3, 3 and 0"]
    A1["No route to 24<br/>from 6, 8 and 8"]
    C1["No route to 24<br/>from 3, 3 and 0"]
    B1["Subtract 8/3 from 3 to get 1/3<br/>leaves 8 and 1/3"]
    B2["Divide 8 by 1/3<br/>gives 24"]

    R ==> A
    R ==> B
    R ==> C
    A ==> A1
    C ==> C1
    B ==> B1
    B1 ==> B2

    class R core
    class A,B,C key
    class B1 detail
    class B2 good
    class A1,C1 caution
```

- **Branch A** adds the two 3s. The remaining numbers, 6, 8 and 8, cannot be combined into 24 by any sequence of the four operations.
- **Branch C** subtracts an 8 from the other 8. The remaining numbers, 3, 3 and 0, cannot reach 24 either.
- **Branch B** divides 8 by 3. The state 3, 8 and 8/3 looks unpromising at first glance, but subtracting 8/3 from 3 gives 1/3, and dividing 8 by 1/3 gives 24.

The solution is therefore 8 ÷ (3 − 8/3) = 24. A reader who tried only the first move, the common habit of a single chain, would never see it without backtracking.

> **Example:** the tree shows why evaluation matters. Branch B looks less promising than the others before its last two steps, so a weak evaluator might have discarded it and missed the only solution among those shown.

> **Remember:** a search finds a solution only if the branches that lead to it survive evaluation. Pruning is a bet on the evaluator.

---

## Evidence From Tree-of-Thought Experiments

**Study card — Yao and colleagues (2023), "Tree of Thoughts: Deliberate Problem Solving with Large Language Models" (NeurIPS 2023)**

- **Design:** the method was tested on three tasks that require planning or search: the Game of 24, creative writing and mini crosswords.
- **Main result:** the authors reported that tree-of-thought prompting significantly improved problem solving on all three tasks.
- **Headline figure:** on the Game of 24, GPT-4 with chain-of-thought prompting solved 4% of tasks, while Tree of Thoughts reached a 74% success rate.
- **Conclusion:** exploration with evaluation and backtracking can help where a single left-to-right chain fails, but the result was shown on tasks chosen to require search.

**Figure 4.** Reported Game of 24 success rates for chain-of-thought prompting and Tree of Thoughts with GPT-4.

![Figure 4. Reported Game of 24 success rates for chain-of-thought prompting and Tree of Thoughts with GPT-4](fig-K2-game-of-24-success.svg)

> **Watch out:** the Game of 24 result is a large contrast on a task designed around search. It does not predict a similar gain on a report, a budget or a policy question, where the options are harder to score.

### Structures beyond the tree

**Study card — Besta and colleagues (2024), "Graph of Thoughts: Solving Elaborate Problems with Large Language Models" (AAAI 2024)**

- **Design:** reasoning was represented as a graph, in which individual thoughts are vertices and their dependencies are edges.
- **Main idea:** because thoughts are a graph rather than a tree, separate lines of reasoning can be merged, distilled or refined through feedback loops.
- **Reported result:** on a sorting task, the authors reported a 62% improvement in quality over Tree of Thoughts, with a cost reduction of more than 31%.
- **Conclusion:** a tree is one possible structure for search. Richer structures can reuse partial work, at the price of more complex control.

---

## Choosing Between a Chain and a Tree

The two approaches differ in what they can revisit and what they cost. The comparison below assumes that both are asked to solve the same problem with the same underlying model.

| | Single chain of steps | Tree-of-thought search |
|---|---|---|
| Structure | One path, written in order | Several partial paths explored and compared |
| Revisiting earlier choices | Only by starting again | Built into the search through backtracking |
| Requests needed | One | Many, for candidates and evaluations |
| Best fit | Problems with one natural procedure | Problems where early choices strongly shape later options |
| Main failure mode | A flawed early commitment is carried forward | Poor evaluation prunes the right branch or keeps wrong ones |

Some tasks need neither. A question with a single recognised answer, or a request to draft a standard document, rarely benefits from search.

**Figure 5.** A decision path for choosing between a single chain of steps and a search over alternatives.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, Helvetica, sans-serif','fontSize':'15px','primaryColor':'#FFFFFF','primaryTextColor':'#111111','primaryBorderColor':'#222222','lineColor':'#333333','secondaryColor':'#F2F2F2','tertiaryColor':'#FFFFFF','clusterBkg':'#FAFAFA','clusterBorder':'#555555','edgeLabelBackground':'#FFFFFF','titleColor':'#111111'}}}%%
flowchart TD
    classDef core    fill:#1F3B5C,stroke:#000000,stroke-width:3px,color:#FFFFFF
    classDef key     fill:#BCD5EE,stroke:#1F3B5C,stroke-width:2px,color:#000000
    classDef detail  fill:#FFFFFF,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef good    fill:#D3ECD3,stroke:#1E5E24,stroke-width:3px,color:#000000
    classDef caution fill:#F6CACA,stroke:#8B0000,stroke-width:2.5px,stroke-dasharray:3 3,color:#000000

    Q0["Problem to be solved"]
    Q1{"Do early choices strongly<br/>shape the later options?"}
    Q2{"Can partial routes be judged<br/>before they are finished?"}
    C1["Use a single chain<br/>of steps with a checkable format"]
    C2["Ask for a few complete<br/>alternatives and compare them"]
    T1["Use tree-style search with<br/>a fixed branch and depth limit"]
    W1["Ratings are unreliable:<br/>check the final answer externally"]

    Q0 ==> Q1
    Q1 -- "no" --> C1
    Q1 == "yes" ==> Q2
    Q2 -- "no" --> C2
    Q2 == "yes" ==> T1
    T1 -.-> W1

    class Q0 core
    class Q1,Q2 key
    class C1 detail
    class C2 key
    class T1 good
    class W1 caution
```

> **Watch out:** a tree of candidate options can look rigorous while most of its branches are generated, not tested. Ask whether each branch was checked against something outside the model.

---

## Professional Practice: Search Over Plans

### Case study (illustrative): Sequencing a product launch

- **Situation:** a product team must launch three features, a billing change, a reporting dashboard and a mobile app. Each has different dependencies, and the billing change needs a contract with an outside provider that has not yet been signed.
- **Problem:** the team asked for a plan in a single pass. The reply recommended launching the billing change first, without mentioning the contract.
- **Diagnosis and actions:**
  1. The team asked the model to propose three launch orders, each with its dependencies stated.
  2. For each order, the model was asked to list the risks and to rate the order from one to five against three criteria: revenue, dependency risk and reversibility.
  3. Orders that depended on an unsigned contract were marked as blocked and not extended further.
  4. The two remaining orders were expanded into detailed plans with milestones.
  5. A product manager checked the dependency claims against the project register and the contract status.
- **Result:** the dashboard-first order survived review, because it had no external dependency. The billing-first order was removed once the contract status was checked.
- **Side effects and caveats:**
  - The model's ratings were confident but inconsistent. The same order was rated differently on two runs, so the team averaged several runs and discussed outliers.
  - The search took several times as many requests as a single plan, and the team set a fixed limit on branches.
  - Dependency facts came from people, not from the model. The model structured the options but did not establish the facts.
- **Lesson:** the value of the search lay in exposing the blocked option and making the criteria explicit. The verdict still depended on checks outside the model.

---

## Cost, Budget and Control

- **Calls multiply.** Each branch needs generation and evaluation, so cost grows with the number of candidates and levels.
  - Set a branch limit and a depth limit before starting, and record the budget used.
- **Evaluation consumes cost too.** Rating a candidate is itself a model call, and noisy ratings may need repeating.
- **Structure aids review.** A tree with labelled branches and recorded ratings is easier for a colleague to audit than a single long reply.
- **Keep the evaluation criteria fixed.** Changing the criteria between branches makes the comparison meaningless.

---

## Open Questions

- **How good must an evaluator be for search to help?**
  - The evidence suggests that search is only as reliable as its ratings, but the relationship between rating quality and final accuracy is not well measured across tasks.
- **Can ratings from the same model be trusted?**
  - Self-evaluation has shown limits, and the Huang and colleagues findings make external checks necessary in many settings.
- **When does a richer structure beat a simpler one?**
  - Graph-based approaches report gains on specific tasks, but their advantage on everyday professional questions is unclear.
- **How should the benefit be weighed against cost?**
  - Search can multiply the cost of a request by a large factor. The point at which the extra quality is worth that price depends on the stakes, and no general rule has been established.

---

## Summary

- **Tree of thoughts** explores several partial reasoning paths, rather than committing to one left-to-right chain.
- Its loop consists of **generating candidates, evaluating them, pruning and expanding**, with **backtracking** from dead ends.
- A **dead end** is a partial path that cannot reach a complete solution, and recognising dead ends is the main point of the search.
- In the Game of 24 study, GPT-4 with chain-of-thought prompting solved 4% of tasks, while Tree of Thoughts reached 74%.
- The search is only as good as its **evaluation**, and self-evaluation by a model has shown clear limits without external feedback.
- **Graph-based** structures allow partial work to be merged and refined, at the price of more complex control.
- Tree search is **costly**, so it fits problems where early choices strongly shape later options.
- Every branch should be **checked** against something outside the model wherever a check exists.

---

## Self-Check

1. Why can a left-to-right chain of reasoning struggle with a problem that needs an early choice to be reconsidered?
2. What are the four operations in the loop of a tree-of-thought search?
3. What is a dead end in the Game of 24 example, and how was the branch with 8 divided by 3 different?
4. Why does the quality of the evaluation step determine whether a search finds a solution?
5. What did Huang and colleagues find about asking a model to correct its own reasoning without external feedback?
6. What were the three tasks used to test tree-of-thought prompting, and what was the headline Game of 24 result?
7. Why should the Game of 24 contrast not be used to predict a similar gain on a policy question?
8. How does a graph-based structure differ from a tree, and what does merging thoughts allow?
9. In the product launch case study, why was the billing-first order removed, and what checked that decision?
10. Name two factors that make a tree-of-thought approach expensive, and one design choice that controls the cost.
11. Why might the same task produce different ratings for the same branch on two runs, and what did the team do about it?
12. Under what conditions would a single chain of steps be a better choice than a search over alternatives?

### Answer Key

1. Each token is generated from what precedes it, so an early choice shapes everything that follows, and a left-to-right chain cannot test alternatives while writing. Reconsidering the early choice requires starting again.
2. The loop generates several candidate thoughts, evaluates each as a partial solution, prunes or keeps each branch, and extends kept branches. A dead end triggers backtracking to an earlier state.
3. A dead end is a partial path from which no complete solution can be reached. Branch A and branch C each leave numbers that cannot reach 24. Branch B keeps a state, 3, 8 and 8/3, from which subtracting 8/3 from 3 gives 1/3 and dividing 8 by 1/3 gives 24.
4. Pruning removes branches based on their ratings. If the ratings are wrong, the search may discard the branch that leads to a solution or keep branches that cannot succeed.
5. They reported that, without external feedback, models generally did not improve their reasoning through self-correction, and that accuracy sometimes dropped after revision.
6. The tasks were the Game of 24, creative writing and mini crosswords. On the Game of 24, GPT-4 with chain-of-thought prompting solved 4% of tasks, and Tree of Thoughts reached 74%.
7. The Game of 24 is a task designed around search, with a clear success criterion. A policy question has options that are harder to score, so the same contrast cannot be assumed.
8. A tree has one parent for each thought. A graph allows a thought to depend on several others, so partial results can be merged, distilled or refined through feedback loops.
9. The option depended on a contract that had not been signed. Its removal was checked by the product manager against the project register and the contract status, which are sources outside the model.
10. Each branch needs generation and evaluation calls, so cost grows with the number of candidates and levels. A branch limit and a depth limit control cost.
11. Ratings from a model can vary between runs. The team averaged several runs and discussed outliers, which reduced the influence of any single rating.
12. A single chain is better when the problem has one natural procedure, when early choices do not strongly shape later options, or when the cost of many requests is not justified by the stakes.

---

## Glossary

| Term | Meaning |
|---|---|
| Tree of thoughts | A search over several partial reasoning paths, with evaluation and backtracking. |
| Thought | A coherent unit of intermediate text that can be generated, judged and extended. |
| Branch | One partial path within a search tree. |
| Pruning | Removing branches judged unpromising from further exploration. |
| Backtracking | Returning to an earlier state after a branch fails, to try another option. |
| Dead end | A partial path from which no complete solution can be reached. |
| Self-evaluation | A model rating its own partial solutions or answers. |
| Graph of thoughts | A structure in which thoughts are vertices and their dependencies are edges. |
| Game of 24 | An arithmetic puzzle in which four numbers must be combined to reach 24. |
| Search budget | The limit on branches, depth and calls set before a search begins. |
