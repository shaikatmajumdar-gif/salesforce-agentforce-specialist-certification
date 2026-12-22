# Get Started with Agentforce

> [!NOTE]
>
> Section 1 of 3 · Module [Agentforce Basics](https://trailhead.salesforce.com/content/learn/modules/einstein-copilot-basics) · original page: [Get Started with Agentforce](https://trailhead.salesforce.com/content/learn/modules/einstein-copilot-basics/get-started-with-einstein-copilot)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Agentforce, the Salesforce platform for building and deploying AI agents. It follows Linda Rosenberg, a Salesforce admin at Cloud Kicks, who wants to automate repetitive work and give customers personalized help. You will learn what Agentforce is and what an AI agent can do out of the box. You will also learn its three main characteristics: Trusted, Contextual and Accurate, and Predictable. The unit then shows how a customer service conversation improves when an AI agent handles it.

---
---

[↩️ Back to **Agentforce Basics**](../README.md) · [↪️ Next **2️⃣ Explore Agentforce**](../02-explore-agentforce/README.md)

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

### 1. The Cloud Kicks scenario

- Linda Rosenberg is the Salesforce admin at Cloud Kicks, which sells custom sneakers. She wants to boost employee productivity by automating time-consuming, repetitive tasks, and to give customers more personalized responses.
- In the example without Agentforce, customer Alex waits on hold for a long time. The CSR can't find store locations and can't give running-trail recommendations, so the answers are delayed and incomplete.
- The example shows the challenges of customer service without automation, comprehensive information and real-time data access.
- With Agentforce, the AI agent joins the conversation immediately, with no hold time. It answers each question with specific details and without pauses or vague responses.

### 2. What Agentforce is

- Agentforce is a complete, extensible, and open platform for building and deploying AI agents using your existing workflows, data, and integrations.
- AI agents are goal-oriented AI applications that perform tasks and business interactions.
- Agentforce can make intelligent decisions, initiate and complete a sequence of tasks, handle natural language conversations, and securely provide relevant answers drawn from business data.
- It works on desktop and mobile across a wide range of workflows and interactions.
- You don't need code to set up an AI agent. You enable Agentforce and then create an agent.

### 3. Out-of-the-box agent actions and extensibility

- Summarize Salesforce records, such as opportunities, accounts, and cases.
- Draft or revise emails.
- Find and update Salesforce records.
- Aggregate Salesforce data.
- Answer questions with information from your knowledge base.
- You can extend an agent with your existing Salesforce Platform. For example, an existing flow that makes product recommendations can be added to an agent with a few clicks.

### 4. Characteristic: Trusted

- Trust is Salesforce's #1 value. Agents respect Salesforce standard access controls so they act securely.
- Agentforce integrates with the Einstein Trust Layer, a secure AI architecture built into the Salesforce Platform.
- Data grounding: the Trust Layer grounds and enriches generative prompts with trusted company data.
- Zero-data retention: third-party LLM providers never retain your data.
- AI monitoring: AI interactions are logged, which gives visibility into each user interaction.
- You can also configure guardrails that guide agent behavior and help it comply with business policies and industry regulations. The Trust Layer doesn't replace guardrails. The Trusted Agentic AI badge covers guardrails in more depth.

### 5. Characteristic: Contextual and Accurate

- Without context, AI models tend to give inaccurate, generic, or unhelpful responses.
- Data 360 gives agents dynamic access to the data they need. It connects structured and unstructured data without copying it from existing warehouses. Sources include CRM data, Slack data, knowledge articles, and external data lakes.
- Metadata gives agents the context of your business and the actions available to them. Every field, label, entry, and automation on the platform is tagged with metadata that Agentforce can read. This lets the agent know how to use a flow or what data it needs to pull in.
- Real-time data keeps interactions with employees and customers accurate.

### 6. Characteristic: Predictable

- LLMs are probabilistic, so their output can't be predicted with 100% certainty. Businesses often need agents to follow business rules the same way every time.
- Agentforce gives explicit control over agent behavior.
- Agent Script is the language for building agents in Agentforce. It combines the flexibility of natural language with the reliability of programmatic expressions, so agents can follow a defined, predictable path when needed.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce | A complete, extensible, and open platform for building and deploying AI agents using your existing workflows, data, and integrations. |
| AI agent | A goal-oriented AI application that performs tasks and business interactions. |
| Einstein Trust Layer | A secure AI architecture built into the Salesforce Platform. It provides data grounding, zero-data retention, and AI monitoring. |
| Data grounding | Enriching generative prompts with trusted company data. |
| Zero-data retention | Your data is never retained by third-party LLM providers. |
| Guardrails | Configurable controls that guide an agent's behavior and help it comply with business policies and industry regulations. |
| Data 360 | Gives agents dynamic access to structured and unstructured data, such as CRM data, Slack data, knowledge articles, and external data lakes, without copying data from existing warehouses. |
| Metadata | Tags on every field, label, entry, and automation on the platform. They let agents understand business context and the available actions. |
| Agent Script | The language for building agents in Agentforce. It combines natural language flexibility with programmatic expressions for reliable, predictable behavior. |
| Probabilistic system | A system, such as an LLM, whose output can't be predicted with 100% certainty. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain what Agentforce and an AI agent are.
- [ ] I can list the out-of-the-box actions of an AI agent.
- [ ] I can name the three Agentforce characteristics: Trusted, Contextual and Accurate, Predictable.
- [ ] I can describe the Trust Layer's data grounding, zero-data retention, and AI monitoring.
- [ ] I know guardrails are configured separately from the Trust Layer.
- [ ] I can explain how Data 360 and metadata give agents context.
- [ ] I can explain why LLMs are probabilistic and how Agent Script adds predictability.
- [ ] I can describe how Agentforce improves the Cloud Kicks customer interaction.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is Agentforce?

- [ ] A. A large language model
- [x] **B. A complete, extensible, and open platform for building and deploying AI agents** ✅
- [ ] C. A suite of Einstein bots
- [ ] D. A Lightning web component

**Answer:** B

> [!TIP]
>
> **Why:** Agentforce is a complete, extensible, and open platform for building and deploying AI agents. It isn't an LLM, a suite of Einstein bots, or a Lightning web component.

### Question 2

Which of these is a benefit of Agentforce being integrated with the Trust Layer?

- [x] **A. Third-party LLM providers never retain your data.** ✅
- [ ] B. A human must review every interaction that an AI agent has with an end user.
- [ ] C. AI interactions need to be manually entered in logs.
- [ ] D. You don’t have to set up guardrails for your agent.

**Answer:** A

> [!TIP]
>
> **Why:** The Trust Layer provides zero-data retention, so third-party LLM providers never retain your data. Human review of every interaction isn't required. Interactions are logged automatically by AI monitoring. Guardrails are still configured separately.

### Question 3

Which of the following are out-of-the-box actions an AI agent can take? Select all that apply.

- [x] **A. Summarize records such as opportunities, accounts, and cases** ✅
- [x] **B. Draft or revise emails** ✅
- [x] **C. Answer questions using your knowledge base** ✅
- [ ] D. Rewrite the Salesforce Platform source code

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Out-of-the-box actions include summarizing records, drafting or revising emails, finding and updating records, aggregating data, and answering questions from knowledge. Rewriting platform source code isn't one of them.

### Question 4

Which are the three parts of the Einstein Trust Layer described in this unit?

- [x] **A. Data grounding, zero-data retention, AI monitoring** ✅
- [ ] B. Data grounding, manual review, code generation
- [ ] C. Metadata, Agent Script, flows
- [ ] D. Zero-data retention, guardrails, dashboards

**Answer:** A

> [!TIP]
>
> **Why:** The Trust Layer grounds prompts with trusted data, doesn't let third-party LLM providers retain data, and logs AI interactions for monitoring.

### Question 5

Why is Agent Script important for making agents predictable?

- [x] **A. It combines the flexibility of natural language with the reliability of programmatic expressions** ✅
- [ ] B. It stores data in external data lakes
- [ ] C. It removes the need for the Trust Layer
- [ ] D. It makes LLM output 100% random

**Answer:** A

> [!TIP]
>
> **Why:** LLMs are probabilistic, so output can vary. Agent Script lets agents follow a defined, predictable path when needed by combining natural language with programmatic expressions.

### Question 6

What role does metadata play for Agentforce?

- [ ] A. It encrypts data at rest
- [x] **B. It lets agents understand the business context and know which actions are available, such as how to use a flow** ✅
- [ ] C. It replaces standard access controls
- [ ] D. It copies data from warehouses into Salesforce

**Answer:** B

> [!TIP]
>
> **Why:** Every field, label, entry, and automation is tagged with metadata that Agentforce can read. This tells the agent how to use a flow or what data to pull in.

### Question 7

How does Data 360 help make agents contextual and accurate?

- [ ] A. It requires copying all warehouse data into Salesforce
- [x] **B. It gives agents dynamic access to structured and unstructured data without copying it from existing warehouses** ✅
- [ ] C. It limits agents to CRM data only
- [ ] D. It trains a new LLM for each customer

**Answer:** B

> [!TIP]
>
> **Why:** Data 360 connects agents to CRM data, Slack data, knowledge articles, external data lakes and more, without having to copy data from existing warehouses.

### Question 8

Linda wants an agent to recommend products, and a flow that does this already exists. What is the best approach?

- [ ] A. Rebuild the logic in Apex from scratch
- [x] **B. Add the existing flow to the agent with just a few clicks** ✅
- [ ] C. It isn't possible to reuse flows
- [ ] D. Replace Agentforce with a chatbot

**Answer:** B

> [!TIP]
>
> **Why:** Agentforce is extensible. You can use your existing Salesforce Platform, such as a flow, and add it to an agent with a few clicks.

### Question 9

What must you do to set up an AI agent in Salesforce, according to this unit?

- [ ] A. Write extensive code in Apex
- [x] **B. Enable Agentforce and then create an agent** ✅
- [ ] C. Train your own LLM
- [ ] D. Export all your data to a third-party provider

**Answer:** B

> [!TIP]
>
> **Why:** You don't need to know code. You enable Agentforce and then create an agent.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | A, B, C |
| 4 | A |
| 5 | A |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get Started with Agentforce](https://trailhead.salesforce.com/content/learn/modules/einstein-copilot-basics/get-started-with-einstein-copilot)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Basics**](../README.md) · [↪️ Next **2️⃣ Explore Agentforce**](../02-explore-agentforce/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
