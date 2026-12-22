# Get Started with Agentforce for Service

> [!NOTE]
>
> Section 1 of 3 · Module [Agentforce for Service](https://trailhead.salesforce.com/content/learn/modules/agentforce-service-agent-quick-look) · original page: [Get Started with Agentforce for Service](https://trailhead.salesforce.com/content/learn/modules/agentforce-service-agent-quick-look/get-started-with-agentforce-service-agent)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Agentforce for Service, a conversational AI agent that supports customer service teams. It uses generative AI to work 24/7 across self-service portals and messaging channels, handling tasks, making decisions and giving natural, on-brand responses. The unit covers its key benefits, how it differs from Einstein Bots, the types of Agentforce agents, and the starting point for setup. After this unit you can describe Agentforce for Service and explain how it differs from other bots.

---
---

[↩️ Back to **Agentforce for Service**](../README.md) · [↪️ Next **2️⃣ Explore Use Cases for Agentforce for Service**](../02-explore-use-cases-for-agentforce-for-service/README.md)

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

### 1. What Agentforce for Service is

- Agentforce for Service is a trusted conversational AI agent that supports customer service teams and automates customer service.
- Unlike traditional chatbots that rely on rigid, declarative dialogs, these autonomous agents use generative AI to handle tasks, make decisions and give natural responses aligned with the brand.
- It operates 24/7 across self-service portals and messaging channels.
- It is grounded in trusted business data and the knowledge base, so it gives relevant, context-aware information that meets business or customer service goals.
- It automates common tasks, which frees service teams to do more strategic, high-value work and build customer relationships.

### 2. Key benefits

- Responds 24/7: answers questions, deflects cases and meets service goals on channels at any time of day.
- Replies naturally: generative AI crafts conversational responses that understand context and match a brand's voice.
- Adds clarity: you instruct AI agents to ask business-specific questions to gather and share more accurate information.
- Handoffs to humans: the AI can transfer or escalate conversations to live agents who solve more complex issues.
- Deploys quickly: it uses service-specific templates and existing workflows. You don't write dialogs, define intents, maintain conversation trees or train LLMs.
- Grounded in trusted data: it uses Knowledge articles, similar cases and CRM data. All LLM calls from Agentforce for Service go through the Einstein Trust Layer, which keeps customer data safe.

### 3. Agentforce for Service vs Einstein Bots

- Setup: Agentforce for Service sets up quickly with prebuilt subagents and actions, and is powered by generative AI and LLMs for flexible, human-like conversation. Einstein Bots require manually training natural language models (NLMs) to understand customer language and design dialogs.
- Maintenance: with Agentforce you update a handful of out-of-the-box subagents, actions and instructions, or quickly create custom ones. You improve performance by adding and iterating on natural language instructions. Einstein Bots need high maintenance to keep dialogs and intents current and to train new ones as requests grow.
- Context and exception handling: Agentforce understands human language, answers follow-up questions and unplanned exceptions, and has context of the entire conversation. Einstein Bots can't understand human language the same way, respond only to the most recent question and have no context of the whole conversation.
- Einstein Bots may still be ideal in a regulated industry that needs explainable processes with extra governance, or when you need to maintain highly specific, deterministic conversation flows using dialogs and intents.

### 4. Types of Agentforce agents

- Agentforce agents work across sales, service, marketing and commerce.
- Service Agent: customizable AI agent that resolves customer cases autonomously across channels 24/7 with natural, tailored responses.
- Help Agent: 24/7 AI-powered support across help portals, web chat and voice channels, with rapid deployment and automatic setup. It is the fastest path to AI-powered customer service. It is built on the Agentforce Service agent template and can be deployed to multiple channels in minutes.
- Service Planner: helps service reps resolve cases faster with concise case summaries and detailed, step-by-step resolution guidance.
- SDR: helps sellers automate pipeline 24/7 by qualifying inbound leads and booking meetings.
- Sales Coach: gives each seller a dedicated AI coach through on-demand, realistic role-plays and personalized feedback.
- Employee Agent: customizable to the specific needs of your company and employees to make them more productive.
- All Agentforce agents share the same building blocks on the Agentforce Platform, such as the Trust Layer and Prompt Builder.

### 5. Setup and resources

- To start setup, go to Setup, enter New Agent in the Quick Find box, select it, then choose the type of agent to create.
- Related Trailhead resources: Agentforce: Quick Look, AI Solutions for Service: Quick Look, and Agentforce Help Agent.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce for Service | A conversational AI agent that uses generative AI to autonomously support customers 24/7 across self-service portals and messaging channels. |
| Einstein Bots | Traditional bots that rely on dialogs and intents and on manually trained natural language models. They respond only to the most recent question. |
| Einstein Trust Layer | The layer that all LLM calls from Agentforce for Service pass through to keep customer data safe. |
| Subagent | A prebuilt, out-of-the-box capability (with actions and instructions) in Agentforce for Service that you can update or customize. |
| Help Agent | An agent built on the Agentforce Service agent template. It is the fastest path to AI-powered customer service and deploys to multiple channels in minutes. |
| Service Planner | An agent that helps service reps resolve cases faster with case summaries and step-by-step guidance. |
| Grounding | Basing AI responses on trusted sources such as Knowledge articles, similar cases and CRM data. |
| Declarative dialog | A rigid, predefined conversation flow used by traditional chatbots. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can describe Agentforce for Service as a generative-AI agent that works 24/7 across portals and messaging channels.
- [ ] I can list the six key benefits.
- [ ] I can contrast Agentforce for Service with Einstein Bots on setup, maintenance and context handling.
- [ ] I know when Einstein Bots may still be the better choice.
- [ ] I can name the agent types (Service Agent, Help Agent, Service Planner, SDR, Sales Coach, Employee Agent) and what each does.
- [ ] I know the shared building blocks, the Trust Layer and Prompt Builder.
- [ ] I know where setup starts: Setup, then New Agent in Quick Find.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

True or false: Agentforce for Service relies solely on declarative dialogs to operate autonomously on customer channels.

- [ ] A. True
- [x] **B. False** ✅

**Answer:** B

> [!TIP]
>
> **Why:** False. Agentforce for Service uses generative AI and LLMs, not rigid declarative dialogs, which are what traditional chatbots rely on.

### Question 2

Which of these best describes how autonomous agents differ from traditional bots?

- [ ] A. They use natural language models from trusted sources like cases.
- [ ] B. They require dialog, intent, and language training.
- [x] **C. They make decisions and use generative AI to create responses that understand context.** ✅
- [ ] D. They only respond to the most recent customer question.

**Answer:** C

> [!TIP]
>
> **Why:** Autonomous agents make decisions and use generative AI to craft context-aware responses. Requiring dialog and intent training and answering only the latest question describe traditional bots such as Einstein Bots. The first option is a distractor, because the agents are grounded in trusted data but don't rely on manually trained NLMs.

### Question 3

Through which layer do all LLM calls from Agentforce for Service pass to keep customer data safe?

- [x] **A. Einstein Trust Layer** ✅
- [ ] B. Prompt Builder
- [ ] C. Dialog Designer
- [ ] D. Knowledge Layer

**Answer:** A

> [!TIP]
>
> **Why:** All LLM calls go through the Einstein Trust Layer. Prompt Builder is a shared building block, not the data-protection layer.

### Question 4

Which are benefits of Agentforce for Service? (Select all that apply.)

- [x] **A. Responds 24/7** ✅
- [x] **B. Handoffs to human agents** ✅
- [ ] C. Requires writing conversation trees
- [x] **D. Grounded in trusted data like Knowledge articles and CRM data** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Agentforce responds 24/7, hands off to live agents and is grounded in trusted data. It does not require conversation trees; that is a traditional bot trait.

### Question 5

When might Einstein Bots be preferable to Agentforce for Service?

- [ ] A. When you want no governance
- [x] **B. In a regulated industry needing explainable processes with extra governance, or highly specific deterministic flows** ✅
- [ ] C. When you need context of the entire conversation
- [ ] D. When you want to avoid dialogs and intents

**Answer:** B

> [!TIP]
>
> **Why:** Einstein Bots suit regulated industries and deterministic flows built with dialogs and intents. Whole-conversation context and avoiding dialogs are strengths of Agentforce.

### Question 6

Which agent type is the fastest path to AI-powered customer service and is built on the Agentforce Service agent template?

- [ ] A. SDR
- [ ] B. Sales Coach
- [x] **C. Help Agent** ✅
- [ ] D. Service Planner

**Answer:** C

> [!TIP]
>
> **Why:** Help Agent is built on the Service agent template and can be deployed to multiple channels in minutes. SDR and Sales Coach are sales agents, and Service Planner helps reps resolve cases.

### Question 7

Which agent qualifies inbound leads and books meetings for sellers?

- [x] **A. SDR** ✅
- [ ] B. Employee Agent
- [ ] C. Help Agent
- [ ] D. Service Planner

**Answer:** A

> [!TIP]
>
> **Why:** The SDR agent helps sellers automate pipeline 24/7 by qualifying inbound leads and booking meetings.

### Question 8

How do you begin creating an Agentforce for Service agent?

- [x] **A. From Setup, search for New Agent in Quick Find, then choose the agent type** ✅
- [ ] B. Train a natural language model with intents
- [ ] C. Build a conversation tree in Dialog Designer
- [ ] D. Install a managed package and write Apex

**Answer:** A

> [!TIP]
>
> **Why:** Go to Setup, search for and select New Agent in Quick Find, then choose the type of agent. Training NLMs and building conversation trees are Einstein Bots tasks.

### Question 9

Which statement about maintenance is correct?

- [ ] A. Agentforce needs high maintenance of dialogs and intents
- [ ] B. Einstein Bots are improved by adding and iterating on natural language instructions
- [x] **C. Agentforce is improved by updating subagents, actions and natural language instructions** ✅
- [ ] D. Both need identical maintenance

**Answer:** C

> [!TIP]
>
> **Why:** With Agentforce you update out-of-the-box subagents, actions and instructions. High dialog and intent maintenance is a trait of Einstein Bots.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | A |
| 4 | A, B, D |
| 5 | B |
| 6 | C |
| 7 | A |
| 8 | A |
| 9 | C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get Started with Agentforce for Service](https://trailhead.salesforce.com/content/learn/modules/agentforce-service-agent-quick-look/get-started-with-agentforce-service-agent)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce for Service**](../README.md) · [↪️ Next **2️⃣ Explore Use Cases for Agentforce for Service**](../02-explore-use-cases-for-agentforce-for-service/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
