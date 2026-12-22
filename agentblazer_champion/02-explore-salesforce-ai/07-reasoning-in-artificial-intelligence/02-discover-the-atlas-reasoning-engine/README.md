# Discover the Atlas Reasoning Engine

> [!NOTE]
>
> Section 2 of 2 · Module [Reasoning in Artificial Intelligence](https://trailhead.salesforce.com/content/learn/modules/reasoning-in-artificial-intelligence) · original page: [Discover the Atlas Reasoning Engine](https://trailhead.salesforce.com/content/learn/modules/reasoning-in-artificial-intelligence/discover-the-atlas-reasoning-engine)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces the Atlas Reasoning Engine, the "brain" behind Agentforce (the agentic layer of the Salesforce Platform). Atlas is built on a proprietary system that simulates how humans think and plan. It uses several techniques, including advanced retrieval augmented generation (RAG), to analyze information and pick the best actions for simple or complex tasks. The unit covers four key concepts Atlas uses (the reason-act-observe loop, subagent classification, richer conversations, visible reasoning) and three capabilities that set it apart (proactive actions, dynamic information retrieval, seamless human handoff). The unit takes about 5 minutes. Its learning objectives are to list 4 key concepts and describe 3 key capabilities of Atlas.

---
---

[↩️ Back to **Reasoning in Artificial Intelligence**](../README.md) · [⬅️ Previous **1️⃣ Get to Know Reasoning Engines**](../01-get-to-know-reasoning-engines/README.md)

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

### 1. Meet Atlas

- The Atlas Reasoning Engine is the brain behind Agentforce, the agentic layer of the Salesforce Platform.
- It is built on a proprietary system designed to simulate how humans think and plan.
- It uses multiple techniques, including advanced retrieval augmented generation (RAG), to analyze information and decide the best actions for simple or complex tasks.
- Agents do more than follow instructions. They think proactively about how to turn instructions into achievable goals.
- Atlas moves AI from reactive to reasoning. It is goal-oriented, so it drives toward successful outcomes even when the path isn't linear.

### 2. Four key concepts Atlas uses

- Reason-act-observe loop (ReAct): Atlas reasons through a step, takes an action, observes the outcome, and repeats until the user's goal is met. If needed, it asks for clarification mid-task, which keeps conversations natural and accurate.
- Subagent classification: every request is mapped to a subagent, which acts as the AI's job description for that moment. Subagents define which actions are valid and which policies apply, which helps Atlas scale safely across thousands of scenarios.
- Richer conversations: unlike earlier bots, Agentforce can respond in natural language, handle follow-up questions, and use past conversational context for a smoother, more human-like interaction.
- Visible reasoning: Atlas shares its 'thoughts', the reasoning behind why it acted a certain way. Admins can review decisions, prevent errors, and build trust. These insights are available in Agentforce Builder.

### 3. Three capabilities that set Atlas apart

- Proactive actions: agents don't wait to be asked. They can trigger actions when CRM data changes, an email arrives, or a meeting is upcoming.
- Dynamic information retrieval: Atlas pulls in the most relevant structured and unstructured data from Salesforce Data 360, web searches, or internal docs. This gives more accurate responses and richer actions.
- Seamless human handoff: if Atlas hits a tough question or a strict business rule, it hands the conversation to a real human so the customer experience doesn't drop.

### 4. Why it matters

- Atlas listens, thinks, decides, and acts with purpose. It retrieves smart data, adapts to changes, involves users when needed, and explains its choices.
- It suits real-world scenarios where follow-ups, clarifications, or exceptions are the norm.
- Humans partnered with AI agents can work faster and smarter at scale.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Atlas Reasoning Engine | The 'brain' behind Agentforce. It simulates how humans think and plan, and it decides the best actions to complete tasks. |
| Agentforce | The agentic layer of the Salesforce Platform, powered by Atlas. |
| ReAct (reason-act-observe loop) | A cycle in which Atlas reasons, acts, observes the outcome, and loops until the user's goal is completed. |
| Subagent | The AI's job description for a given request. It defines the valid actions and applicable policies. |
| Retrieval augmented generation (RAG) | A technique that retrieves relevant information to ground and improve AI responses. Atlas uses an advanced form of it. |
| Visible reasoning | Atlas sharing its 'thoughts', or why it acted a certain way, so admins can review decisions in Agentforce Builder. |
| Proactive actions | Actions agents trigger on their own, for example when CRM data changes, an email arrives, or a meeting is upcoming. |
| Human handoff | Atlas passing a conversation to a real person when it hits a tough question or strict business rule. |
| Salesforce Data 360 | A source from which Atlas retrieves structured and unstructured data, alongside web searches and internal docs. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can describe Atlas as the brain behind Agentforce that simulates how humans think and plan.
- [ ] I can list the 4 key concepts: ReAct, subagent classification, richer conversations, visible reasoning.
- [ ] I can explain the reason-act-observe loop.
- [ ] I can explain what a subagent is and what it defines.
- [ ] I know admins can review Atlas's reasoning in Agentforce Builder.
- [ ] I can describe the 3 capabilities: proactive actions, dynamic information retrieval, seamless human handoff.
- [ ] I can name the data sources Atlas retrieves from: Data 360, web searches, internal docs.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How does Atlas make an AI’s output more transparent?

- [ ] A. By always alerting a human when a prompt is too complex.
- [ ] B. Atlas reports errors identified in user testing immediately to all users.
- [ ] C. Atlas cross-references logic with other integrated reasoning engines to compare results.
- [x] **D. By sharing its “thoughts” and explaining why it came to the outputs shown.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Visible reasoning means Atlas shares its 'thoughts' and the reasoning behind its actions, so admins can review decisions. Human handoff happens for tough questions or strict rules, not for transparency. The source does not describe error broadcasting or cross-referencing other engines.

### Question 2

What does Atlas associate with each request to define the AI’s job and determine which actions make sense to meet the request?

- [ ] A. Prompts
- [ ] B. Reasoning Steps
- [x] **C. Subagents** ✅
- [ ] D. User IDs

**Answer:** C

> [!TIP]
>
> **Why:** Subagent classification maps every request to a subagent, which is the AI's job description. It defines valid actions and applicable policies.

### Question 3

Which of the following are the four key concepts Atlas employs? Select all that apply.

- [x] **A. Reason-act-observe loop (ReAct)** ✅
- [x] **B. Subagent classification** ✅
- [x] **C. Visible reasoning** ✅
- [x] **D. Richer conversations** ✅
- [ ] E. Manual data entry

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The four key concepts are ReAct, subagent classification, richer conversations, and visible reasoning. Manual data entry is not one of them.

### Question 4

What happens in the reason-act-observe loop?

- [ ] A. Atlas answers once and ends the conversation.
- [x] **B. Atlas thinks through a step, takes an action, checks the outcome, and repeats until the goal is met.** ✅
- [ ] C. Atlas only observes data and never acts.
- [ ] D. A human performs every action while Atlas observes.

**Answer:** B

> [!TIP]
>
> **Why:** ReAct is a cycle of reasoning, acting, and observing that repeats until the user's goal is completed. It can include asking for clarification mid-task.

### Question 5

Where can admins access Atlas's reasoning insights?

- [x] **A. Agentforce Builder** ✅
- [ ] B. Email Studio
- [ ] C. Data Loader
- [ ] D. Salesforce Mobile Publisher

**Answer:** A

> [!TIP]
>
> **Why:** The unit states that you can access those insights in Agentforce Builder.

### Question 6

Which capability describes agents triggering actions when CRM data changes, an email arrives, or a meeting is upcoming?

- [ ] A. Seamless human handoff
- [ ] B. Dynamic information retrieval
- [x] **C. Proactive actions** ✅
- [ ] D. Subagent classification

**Answer:** C

> [!TIP]
>
> **Why:** Proactive actions mean agents don't wait to be asked. Handoff passes to a human, and retrieval pulls in data.

### Question 7

From which sources can Atlas dynamically retrieve structured and unstructured data?

- [ ] A. Only Salesforce Data 360
- [x] **B. Salesforce Data 360, web searches, or internal docs** ✅
- [ ] C. Only the user's chat history
- [ ] D. Only external email servers

**Answer:** B

> [!TIP]
>
> **Why:** Dynamic information retrieval pulls relevant data from Salesforce Data 360, web searches, or internal docs.

### Question 8

When does Atlas smoothly hand a conversation to a human?

- [ ] A. Every time a user greets the agent
- [x] **B. When it hits a tough question or a strict business rule** ✅
- [ ] C. Only when the user logs out
- [ ] D. Never. Atlas always handles everything itself.

**Answer:** B

> [!TIP]
>
> **Why:** Seamless human handoff happens on a tough question or strict business rule, so the customer experience doesn't drop.

### Question 9

What do subagents define?

- [x] **A. Which actions are valid and which policies apply** ✅
- [ ] B. The color theme of the chat window
- [ ] C. The user's license type
- [ ] D. The data storage limits

**Answer:** A

> [!TIP]
>
> **Why:** Subagents act as the AI's job description. They define valid actions and applicable policies, which helps Atlas scale safely.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | C |
| 3 | A, B, C, D |
| 4 | B |
| 5 | A |
| 6 | C |
| 7 | B |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Discover the Atlas Reasoning Engine](https://trailhead.salesforce.com/content/learn/modules/reasoning-in-artificial-intelligence/discover-the-atlas-reasoning-engine)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Reasoning in Artificial Intelligence**](../README.md) · [⬅️ Previous **1️⃣ Get to Know Reasoning Engines**](../01-get-to-know-reasoning-engines/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
