# Meet the Reasoning Engine

> [!NOTE]
>
> Section 3 of 3 · Module [Agentforce Basics](https://trailhead.salesforce.com/content/learn/modules/einstein-copilot-basics) · original page: [Meet the Reasoning Engine](https://trailhead.salesforce.com/content/learn/modules/einstein-copilot-basics/enable-customize-copilot)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces the reasoning engine behind Agentforce, the Atlas reasoning engine, and explains how it orchestrates subagents and actions when a user sends a message. It walks through the five steps a message follows, from the user's request to the LLM's response or action. It then shows how to reach Agentforce Builder from Agentforce Studio and describes the builder's main features: Explorer, Canvas, Preview, the Canvas/Script toggle, and Agentforce Assistant. The running example is Linda, who builds an agent for Cloud Kicks, a custom sneaker retailer.

---
---

[↩️ Back to **Agentforce Basics**](../README.md) · [⬅️ Previous **2️⃣ Explore Agentforce**](../02-explore-agentforce/README.md)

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

- The reasoning engine is like the conductor of an orchestra. It orchestrates how subagents and actions handle a user's request.
- The reasoning engine behind Agentforce is the Atlas reasoning engine, and it is graph-based. Think of a flowchart with nodes, variables and transitions, so agents follow specific, predictable paths.
- Atlas is unlike strictly prompt-based engines. It separates an agent's big-picture workflow from its conversational skills.
- It uses Agent Script, the language for building agents. Agent Script combines programmatic expressions with natural language instructions.
- The result is hybrid reasoning. It gives the predictability and control that enterprises demand, plus the flexibility and creativity of large language models (LLMs).

### 2. How a message flows through Atlas

- Step 1: A user enters a question or request.
- Step 2: The agent routes to the subagent defined as the starting subagent.
- Step 3: The agent resolves the subagent's reasoning instructions in the order they are written. This part is deterministic: programmatic expressions are resolved before the agent talks to the LLM. If the agent transitions to a different subagent, it redirects the conversation immediately.
- Step 4: The agent builds a prompt from the resolved instructions. The prompt includes agent-level instructions, the recent conversation history, the resolved instructions, and the actions available to the subagent.
- Step 5: The agent sends the prompt to the LLM, which analyzes it and decides the next step. The LLM either responds to the user, which completes the reasoning loop, or calls an action. If it calls an action, the agent fires the action and any after-action logic tied to it.
- The journey restarts when the user replies with a follow-up question or a new topic.

### 3. Getting to Agentforce Builder

- Open the App Launcher, search for and select Agentforce Studio, and click Agents if you don't see the All Agents page.
- Agentforce Studio is the central hub for creating and managing AI agents. It has tools to build, customize, test and monitor them.
- Click New Agent and describe in natural language what the agent should do. Agentforce then creates a new agent in the builder, which gives you a head start.
- The Cloud Kicks example agent answers general questions and handles order management, shipping management and product recommendations. It also locates nearby stores and gives trail recommendations for hikers and runners.

### 4. Main features of Agentforce Builder

- Explorer: view and navigate all the assets and components of the agent in one place. These include settings, subagents and their actions, data sources and connections, and more.
- Canvas: a document-style editor for modifying the agent or viewing its details. You can build in natural language in Canvas view.
- Script view: toggle to it from Canvas to get the scripting language with syntax highlighting and real-time validation.
- Preview: test the agent by entering utterances. For each message you can see a summary of the agent's reasoning and behavior.
- Canvas/Script toggle: switches between the natural-language Canvas and the code-based Script views.
- Agentforce Assistant: a built-in AI assistant that helps you build, debug and refine your agent.
- Next steps: the Quick Start: Assemble Your First Agent with Agentforce badge and the Agentforce implementation guides.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Reasoning engine | The component that orchestrates how subagents and actions handle a user's request, like an orchestra conductor. |
| Atlas reasoning engine | The graph-based reasoning engine that powers Agentforce. It uses hybrid reasoning. |
| Hybrid reasoning | Combining programmatic expressions with natural language instructions, which gives both predictability and LLM flexibility. |
| Agent Script | The language for building agents. It combines programmatic expressions with natural language instructions. |
| Starting subagent | The subagent the agent routes to first when a user message arrives. |
| Deterministic | Resolved by programmatic expressions in written order before the LLM is consulted. |
| Agentforce Studio | The central hub, found through the App Launcher, for creating and managing AI agents. |
| Agentforce Builder | The one-stop tool for creating, customizing and testing agents. Its parts are Explorer, Canvas, Preview, the Canvas/Script toggle and Agentforce Assistant. |
| Explorer | The builder panel for viewing and navigating all of an agent's assets and components. |
| Canvas | The document-style editor for building in natural language. It can be toggled to Script view. |
| Preview | The builder panel for testing the agent with utterances and viewing a summary of its reasoning. |
| Agentforce Assistant | The built-in AI assistant that helps build, debug and refine an agent. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can define the reasoning engine and explain the conductor analogy.
- [ ] I know Atlas is graph-based and uses hybrid reasoning through Agent Script.
- [ ] I can list the five steps a message follows.
- [ ] I know what the prompt sent to the LLM contains.
- [ ] I can explain why step 3 is deterministic.
- [ ] I can navigate App Launcher > Agentforce Studio > Agents > New Agent.
- [ ] I can name the five main Builder features and what each does.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What’s the primary role of the reasoning engine in Agentforce?

- [ ] A. To store user data
- [x] **B. To interpret user requests and select the right subagents and actions** ✅
- [ ] C. To design the user interface
- [ ] D. To manage the agent’s schedule

**Answer:** B

> [!TIP]
>
> **Why:** The reasoning engine is like an orchestra conductor. It orchestrates how subagents and actions handle a user's request. It does not store data, design the UI or manage schedules.

### Question 2

What does the Explorer in Agentforce Builder allow you to do?

- [ ] A. Test and debug your AI agent.
- [ ] B. Switch between Script View and Canvas View.
- [ ] C. Interact with an AI assistant that can help you build your AI agent.
- [x] **D. View and navigate all the assets of your AI agent.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Explorer shows all of the agent's assets and components in one place. Testing is Preview, switching views is the Canvas/Script toggle, and the AI assistant is Agentforce Assistant.

### Question 3

What is the name of the reasoning engine that powers Agentforce?

- [x] **A. Atlas reasoning engine** ✅
- [ ] B. Einstein Trust Layer
- [ ] C. Data Cloud engine
- [ ] D. Flow engine

**Answer:** A

> [!TIP]
>
> **Why:** Agentforce is powered by the graph-based Atlas reasoning engine.

### Question 4

What does hybrid reasoning combine?

- [x] **A. Programmatic expressions and natural language instructions** ✅
- [ ] B. Two different LLMs
- [ ] C. Apex and Flow only
- [ ] D. Manual and automatic testing

**Answer:** A

> [!TIP]
>
> **Why:** Agent Script combines programmatic expressions with natural language instructions. This gives predictability and control plus LLM flexibility.

### Question 5

After a user enters a request, what happens first in the Atlas flow?

- [ ] A. The prompt is sent to the LLM.
- [x] **B. The agent routes to the starting subagent.** ✅
- [ ] C. The LLM calls an action.
- [ ] D. The agent builds the final response.

**Answer:** B

> [!TIP]
>
> **Why:** Step 2 routes the request to the starting subagent. Only after reasoning instructions are resolved and the prompt is built does it go to the LLM.

### Question 6

Which are included in the prompt sent to the LLM? Select all that apply.

- [x] **A. Agent-level instructions** ✅
- [x] **B. Recent conversation history** ✅
- [x] **C. Resolved instructions** ✅
- [x] **D. Actions available to the subagent** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The prompt includes all four: agent-level instructions, recent conversation history, resolved instructions, and the subagent's available actions.

### Question 7

Why is step 3, resolving reasoning instructions, called deterministic?

- [ ] A. The LLM decides the order randomly.
- [x] **B. Programmatic expressions are resolved in written order before the agent talks to the LLM.** ✅
- [ ] C. It only runs after an action fires.
- [ ] D. It ignores subagent transitions.

**Answer:** B

> [!TIP]
>
> **Why:** Instructions are resolved in the order they are written, and programmatic expressions are resolved before the LLM is involved. A transition to another subagent redirects the conversation immediately.

### Question 8

What can the LLM do after analyzing the prompt?

- [ ] A. Only respond to the user
- [ ] B. Only call an action
- [x] **C. Either respond to the user or call an action** ✅
- [ ] D. Edit the agent in Builder

**Answer:** C

> [!TIP]
>
> **Why:** The LLM either responds, which completes the reasoning loop, or executes an action along with any after-action logic.

### Question 9

How do you reach Agentforce Builder to create an agent?

- [ ] A. Setup > Flows
- [x] **B. App Launcher > Agentforce Studio > New Agent** ✅
- [ ] C. Developer Console > New Agent
- [ ] D. AppExchange > Agentforce

**Answer:** B

> [!TIP]
>
> **Why:** Open the App Launcher, select Agentforce Studio, go to Agents if needed, and click New Agent.

### Question 10

Which Builder feature lets you see a summary of the agent's reasoning for each message you test?

- [ ] A. Explorer
- [x] **B. Preview** ✅
- [ ] C. Script view
- [ ] D. Agentforce Assistant

**Answer:** B

> [!TIP]
>
> **Why:** Preview lets you test with utterances and shows a summary of reasoning and behavior per message.

### Question 11

Which Script view capabilities does the unit mention? Select all that apply.

- [x] **A. Syntax highlighting** ✅
- [x] **B. Real-time validation** ✅
- [ ] C. Document-style natural language editing
- [ ] D. Automatic deployment to production

**Answer:** A, B

> [!TIP]
>
> **Why:** Script view offers syntax highlighting and real-time validation. Document-style natural language editing is Canvas view, and automatic deployment isn't mentioned.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | D |
| 3 | A |
| 4 | A |
| 5 | B |
| 6 | A, B, C, D |
| 7 | B |
| 8 | C |
| 9 | B |
| 10 | B |
| 11 | A, B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Meet the Reasoning Engine](https://trailhead.salesforce.com/content/learn/modules/einstein-copilot-basics/enable-customize-copilot)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Basics**](../README.md) · [⬅️ Previous **2️⃣ Explore Agentforce**](../02-explore-agentforce/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
