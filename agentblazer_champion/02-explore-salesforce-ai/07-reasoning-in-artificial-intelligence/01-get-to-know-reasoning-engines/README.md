# Get to Know Reasoning Engines

> [!NOTE]
>
> Section 1 of 2 · Module [Reasoning in Artificial Intelligence](https://trailhead.salesforce.com/content/learn/modules/reasoning-in-artificial-intelligence) · original page: [Get to Know Reasoning Engines](https://trailhead.salesforce.com/content/learn/modules/reasoning-in-artificial-intelligence/get-to-know-reasoning-engines)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces reasoning engines: a type of AI that gathers information, follows logical rules, and makes decisions much as people do when solving problems. You learn the three types of reasoning these engines use (deduction, induction, abduction), four popular reasoning strategies that guide large language models (Chain-of-Thought, ReAct, Tree of Thoughts, Reasoning via Planning), and how Agentforce uses LLM reasoning to turn a plain-language request into a plan of allowed actions and a result. It closes with examples of reasoning in action and points to Atlas, the Salesforce reasoning engine, as the next topic.

---
---

[↩️ Back to **Reasoning in Artificial Intelligence**](../README.md) · [↪️ Next **2️⃣ Discover the Atlas Reasoning Engine**](../02-discover-the-atlas-reasoning-engine/README.md)

---
---

## 📋 Table of Contents

- [🧠 Key Learnings](#-key-learnings)
- [📖 Glossary](#-glossary)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [📝 Quiz](#-quiz)
- [🔑 Answer Key](#-answer-key)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🧠 Key Learnings

### 1. What a reasoning engine is

- A reasoning engine is a type of AI that gathers information, follows logical rules, and makes decisions, just like people do when solving problems.
- Reasoning lets AI agents make complex decisions, deliver insights, and respond to the context of the moment, going beyond just chatting.
- Its reasoning helps AI quickly solve problems that normally need a thinking human's perspective and awareness of context, enabling new ways of working at scale.

### 2. Three types of reasoning

- Deduction: starts with a general rule and applies it to a specific case. Example: all fruits have seeds, a mango is a fruit, so a mango has seeds.
- Induction: looks at patterns in past experience to make a general prediction. Example: the last five meetings started late, so the next one probably will too.
- Abduction: takes the best guess based on limited clues. Example: lights are off and no one answers the door, so they are probably not home.

### 3. How LLMs learn to reason: reasoning strategies

- Large language models (LLMs) became mainstream in late 2022. Researchers have since experimented with making them think and plan like humans.
- The key tool is prompts: carefully written instructions that guide the LLM's response. When a prompt helps an LLM lay out a logical plan to solve a problem, it is called a reasoning strategy.
- Chain-of-Thought (CoT): teaches the LLM to 'show its work' by breaking a tough problem into a series of smaller steps. Good for math word problems, common-sense reasoning, and logic tasks. Engineers can trace each step to see where things went wrong.
- Reasoning and Acting (ReAct): combines reasoning with functional actions. It interacts, checks information, and refines answers step by step with user feedback instead of relying only on what the LLM knows. This leads to fewer hallucinations (wrong answers) and more trustworthy results.
- Tree of Thoughts (ToT): explores many possible paths at each step, like brainstorming several options before choosing the best. Powerful for complex challenges such as math puzzles, creative writing, or strategic decision-making.
- Reasoning via Planning (RAP): helps the LLM simulate future outcomes, predict how actions will play out, explore alternatives, and refine its plan as it goes, like a human strategist. Shines at long-term planning, logical inference, and multi-step problem-solving.
- Quick memory aid: CoT = break into steps; ReAct = interact with feedback; ToT = explore multiple options; RAP = simulate future states.

### 4. How Agentforce deploys LLM reasoning

- Agentforce is Salesforce's agentic layer. It lets employees and customers chat with agents in plain language, and behind the scenes uses LLMs to understand, respond, and plan complex tasks like a reasoning engine.
- Step 1: a user types a request, for example 'Build a webpage.'
- Step 2: Agentforce sends the input to a secure LLM using a carefully designed prompt, which translates the input into a defined need the AI understands.
- Step 3: once intent is clear, another prompt asks the LLM to create a plan to get it done.
- Step 4: the LLM returns a step-by-step plan built only from actions an agent is allowed to use, ensuring safe and trusted behavior.
- Step 5: the agent follows the steps, uses the actions in the right order, and delivers the result to the user.
- This reduces users' mental effort: they say what they need, and Agentforce handles the how.

### 5. Reasoning in action

- Agentforce turns LLMs into real-time reasoning engines that make sense of complex scenarios, plan next steps, and take appropriate action.
- Sales examples: scan the CRM, spot promising leads, and tee them up for reps.
- Deals on the downswing: flag at-risk opportunities, summarize account histories, and give managers quick insights.
- Overbilling issue: pull the right records, surface troubleshooting steps, and help resolve it quickly.
- Closing the quarter: assess customer sentiment, predict deal trajectory, and recommend what to do today.
- Agentforce acts like a semi-autonomous teammate, using LLM-powered logic and natural language.
- Next topic after this unit: Atlas, the Salesforce reasoning engine.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Reasoning engine | A type of AI that gathers information, follows logical rules, and makes decisions as people do when solving problems. |
| Deduction | Reasoning that starts with a general rule and applies it to a specific case. |
| Induction | Reasoning that uses patterns in past experience to make a general prediction. |
| Abduction | Reasoning that makes the best guess from limited clues. |
| Large language model (LLM) | An AI model that understands and generates language; became mainstream in late 2022. |
| Prompt | Carefully written instructions that guide an LLM's response. |
| Reasoning strategy | A prompt approach that helps an LLM lay out a logical plan to solve a problem. |
| Chain-of-Thought (CoT) | Strategy that breaks a hard problem into smaller steps so the LLM 'shows its work'. |
| Reasoning and Acting (ReAct) | Strategy combining reasoning with actions, checking information and refining answers with feedback to reduce hallucinations. |
| Tree of Thoughts (ToT) | Strategy that explores many possible paths at each step before choosing the best. |
| Reasoning via Planning (RAP) | Strategy that simulates future outcomes and refines a plan as it goes. |
| Hallucination | A wrong answer produced by an AI model. |
| Agentforce | Salesforce's agentic layer that uses LLMs to understand requests, plan tasks, and take actions through agents. |
| Atlas | The Salesforce reasoning engine, covered in the next topic. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can define a reasoning engine.
- [ ] I can name and give an example of deduction, induction, and abduction.
- [ ] I can explain what a prompt and a reasoning strategy are.
- [ ] I can describe CoT, ReAct, ToT, and RAP and when each helps.
- [ ] I can walk through the five steps of how Agentforce handles a request.
- [ ] I know the plan uses only actions an agent is allowed to use.
- [ ] I can give examples of Agentforce reasoning in sales and service scenarios.
- [ ] I know Atlas is the Salesforce reasoning engine covered next.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How does the process of ReAct improve an AI’s output?

- [ ] A. It gives the AI a hypothetical job or role that can help narrow the scope of its answers.
- [x] **B. It reduces "hallucinations" by interacting and using feedback to check its answers.** ✅
- [ ] C. It reduces the time for an AI to answer complex reasoning questions.
- [ ] D. It simulates future states that might be relevant to an AI’s prompt response.

**Answer:** B

> [!TIP]
>
> **Why:** ReAct combines reasoning with actions: it interacts, checks information, and refines answers with feedback, leading to fewer hallucinations. Assigning a role is not ReAct, speed is not its stated benefit, and simulating future states describes RAP.

### Question 2

What does a reasoning engine do to get the best responses from a user’s input?

- [x] **A. The agent translates the input into a detailed prompt, uses that prompt to create executable steps, and then follows those steps.** ✅
- [ ] B. The agent compares the input with average user inputs that contain the same keywords.
- [ ] C. It evaluates the input for potential optimizations and suggests alternative request phrasing.
- [ ] D. Agents hand off the request to multiple sub-agents, and synthesize a response from the best outputs of each one.

**Answer:** A

> [!TIP]
>
> **Why:** In Agentforce, the input goes to an LLM via a prompt that defines the need, another prompt creates a step-by-step plan from allowed actions, and the agent follows it. Keyword comparison, rephrasing suggestions, and sub-agent synthesis are not described.

### Question 3

Which type of reasoning is shown by: 'The last five meetings started late, so the next one will probably start late too'?

- [ ] A. Deduction
- [x] **B. Induction** ✅
- [ ] C. Abduction
- [ ] D. Planning

**Answer:** B

> [!TIP]
>
> **Why:** Induction uses patterns in past experience to make a general prediction. Deduction applies a general rule to a specific case; abduction makes a best guess from limited clues.

### Question 4

Which type of reasoning is shown by: 'The lights are off and no one answers the door, so they're probably not home'?

- [ ] A. Deduction
- [ ] B. Induction
- [x] **C. Abduction** ✅
- [ ] D. Chain-of-Thought

**Answer:** C

> [!TIP]
>
> **Why:** Abduction is the best guess based on limited clues. Chain-of-Thought is an LLM strategy, not one of the three reasoning types.

### Question 5

Which strategy breaks a tough problem into a series of smaller steps and lets engineers trace each step to find errors?

- [x] **A. Chain-of-Thought (CoT)** ✅
- [ ] B. Tree of Thoughts (ToT)
- [ ] C. Reasoning via Planning (RAP)
- [ ] D. ReAct

**Answer:** A

> [!TIP]
>
> **Why:** CoT teaches the LLM to 'show its work' step by step, so each step can be traced. ToT explores multiple paths, RAP simulates future outcomes, and ReAct interacts with feedback.

### Question 6

Which strategy explores many possible paths at each step, like brainstorming options before choosing the best?

- [ ] A. Chain-of-Thought (CoT)
- [x] **B. Tree of Thoughts (ToT)** ✅
- [ ] C. Reasoning via Planning (RAP)
- [ ] D. ReAct

**Answer:** B

> [!TIP]
>
> **Why:** Tree of Thoughts evaluates multiple paths rather than a single plan, which suits math puzzles, creative writing, and strategic decisions.

### Question 7

Which strategy helps an LLM simulate future outcomes and refine its plan, making it well suited to long-term, multi-step planning?

- [x] **A. Reasoning via Planning (RAP)** ✅
- [ ] B. Chain-of-Thought (CoT)
- [ ] C. Tree of Thoughts (ToT)
- [ ] D. Deduction

**Answer:** A

> [!TIP]
>
> **Why:** RAP predicts how actions will play out and explores alternatives like a human strategist. Deduction is a type of reasoning, not an LLM strategy.

### Question 8

In Agentforce, what limits the actions that appear in the plan the LLM creates?

- [x] **A. Only actions that an agent is allowed to use** ✅
- [ ] B. Any action the LLM can imagine
- [ ] C. Only actions the user lists in the request
- [ ] D. Only actions from previous conversations

**Answer:** A

> [!TIP]
>
> **Why:** The plan is built only from actions an agent is allowed to use, ensuring safe and trusted behavior.

### Question 9

Which are the three types of reasoning reasoning engines typically use? (Select all that apply.)

- [x] **A. Deduction** ✅
- [x] **B. Induction** ✅
- [x] **C. Abduction** ✅
- [ ] D. Reduction

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Reasoning engines typically use deduction, induction, and abduction. Reduction is not one of them.

### Question 10

What is a reasoning strategy?

- [x] **A. A prompt that helps an LLM lay out a logical plan to solve a problem** ✅
- [ ] B. A hardware upgrade that speeds up an LLM
- [ ] C. A Salesforce report type
- [ ] D. A rule that blocks an LLM from answering

**Answer:** A

> [!TIP]
>
> **Why:** Prompts are carefully written instructions guiding an LLM's response; when they lay out a logical plan, that is a reasoning strategy.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | C |
| 5 | A |
| 6 | B |
| 7 | A |
| 8 | A |
| 9 | A, B, C |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get to Know Reasoning Engines](https://trailhead.salesforce.com/content/learn/modules/reasoning-in-artificial-intelligence/get-to-know-reasoning-engines)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Reasoning in Artificial Intelligence**](../README.md) · [↪️ Next **2️⃣ Discover the Atlas Reasoning Engine**](../02-discover-the-atlas-reasoning-engine/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
