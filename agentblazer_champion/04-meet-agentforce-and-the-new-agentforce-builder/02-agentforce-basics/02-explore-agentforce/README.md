# Explore Agentforce

> [!NOTE]
>
> Section 2 of 3 · Module [Agentforce Basics](https://trailhead.salesforce.com/content/learn/modules/einstein-copilot-basics) · original page: [Explore Agentforce](https://trailhead.salesforce.com/content/learn/modules/einstein-copilot-basics/explore-einstein-copilot)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains what makes Agentforce work. Agentforce has four basic components: the agent, its subagents, its actions, and the reasoning engine. Agents are goal-oriented and autonomous. They do their work through subagents (the different jobs an agent can do) and actions (the tasks a subagent uses to do its job). You learn how standard subagents and actions, which Salesforce provides, differ from custom ones, which you build for your own business. The unit follows Linda at Cloud Kicks as she prepares to set up Agentforce. It ends by introducing the reasoning engine, the fourth building block that orchestrates everything behind the scenes.

---
---

[↩️ Back to **Agentforce Basics**](../README.md) · [⬅️ Previous **1️⃣ Get Started with Agentforce**](../01-get-started-with-agentforce/README.md) · [↪️ Next **3️⃣ Meet the Reasoning Engine**](../03-meet-the-reasoning-engine/README.md)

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

### 1. Learning objectives

- Define what subagents and actions are.
- Explain the difference between standard and custom subagents and actions.
- The unit takes about 10 minutes and ends with a challenge worth 100 points.

### 2. The four components of Agentforce

- Agentforce has four basic components: the agent, its subagents, its actions, and the reasoning engine.
- This unit covers the agent, subagents and actions. The reasoning engine is introduced at the end as the component that orchestrates everything behind the scenes.

### 3. The agent

- Agentforce helps you create, customize, and test AI agents that perform tasks and business interactions. You can currently build and launch agents for employees and customers.
- Agents are goal-oriented and autonomous. They can perform business tasks and make data-driven decisions.
- Agentforce Employee Agent: helps employees across workflows and tasks. It is built into the Salesforce interface.
- Agentforce Sales Coach: gives sales reps personalized coaching for challenging conversations and better performance.
- Agentforce for Service: supports customers by resolving common inquiries autonomously and processing incoming cases.
- Agentforce SDR: handles new or updated leads, sends customized intro emails, responds to replies, and connects qualified leads with sales reps.
- See Agent Types and Considerations for the agent types and default templates for specific clouds and use cases.

### 4. Subagents and actions

- Agents are made up of subagents, which define the different jobs an agent can do.
- Subagents include instructions that tell the agent how to make decisions and what it should and shouldn't do. They set boundaries and context that control agent behavior.
- Subagents contain a set of actions that the agent uses to do its job. For example, an Order Management subagent might include Get Order by Order ID, Get Order by Email Address, Look Up Return Status, and Create Return Label.
- When a user makes a request, the agent picks the right subagent and launches the appropriate actions in it. This focuses the agent on the most relevant tasks and data for the conversation.
- Actions also have instructions that tell the agent what the action does. The names, descriptions, inputs, and outputs of an action determine when and how it is used. Better instructions make an action perform more predictably and make interactions more reliable.

### 5. Standard subagents

- Salesforce provides a library of standard subagents for common use cases. They are predefined and come with commonly used actions. They suit quick implementation and are a good starting point.
- General CRM: handles requests about Salesforce CRM data. It identifies, summarizes, or updates records, drafts or refines emails, aggregates data, and finds Salesforce objects.
- Close Deals: gives sellers recommendations to close deals based on past deals won, conversation signals, and customer sentiment. It also answers product pricing questions and suggests plans.
- Marketing Campaigns: drafts branded briefs and campaigns in Marketing Cloud.
- Some subagents are designed for specific clouds or licenses, so they might need additional permissions or licenses.

### 6. Custom subagents

- Custom subagents tailor an agent to specific business needs. You define the subagent, its actions, and its instructions to match your own processes.
- Example: Cloud Kicks sells custom sneakers and has a complex order fulfillment process. Linda considers a Shipping Management custom subagent. For a question like 'Do you have the blue sneakers in stock? And can I get them next week?', the subagent and its actions guide the agent to check inventory, review shipping options, and confirm the delivery date.

### 7. Standard actions

- Standard actions handle general use cases, from simple queries to complex operations. Salesforce provides a library of them.
- Some are available to all users with Agentforce access. Others require additional licenses for specific clouds or products.
- Some standard actions are system actions. They are critical and can't be removed.
- Query Records: finds and retrieves records based on the request and conditions such as field values.
- Summarize Record: summarizes a single Salesforce CRM record.
- Draft or Revise Email: creates an email draft or revises the latest version of a generated email.
- Answer Questions with Knowledge: answers questions using relevant knowledge articles. It requires a Knowledge license.

### 8. Custom actions

- Create custom actions for business-specific processes and workflows. You don't start from scratch, because they build on Salesforce technologies you already know.
- Custom actions can be built on invocable and REST Apex classes, autolaunched flows, prompt templates, and external services.
- Flows can connect to MuleSoft APIs. Apex and flows can connect to third-party APIs. Apex or flows can also access engagement, website, or third-party data through Data 360.
- The Quick Start: Agent Actions badge gives hands-on practice with agent actions.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agent | A goal-oriented, autonomous AI that performs business tasks and makes data-driven decisions. It is made up of subagents. |
| Subagent | Defines one of the jobs an agent can do. It has instructions, which set boundaries and context, and a set of actions. |
| Action | A task that a subagent's agent uses to do its job. Its instructions, name, description, inputs, and outputs determine when and how it is used. |
| Standard subagent | A predefined subagent from Salesforce for common use cases, such as General CRM, Close Deals, or Marketing Campaigns. |
| Custom subagent | A subagent you define, with your own actions and instructions, for business-specific needs. |
| Standard action | A Salesforce-provided action for general use cases, such as Query Records or Summarize Record. Some require extra licenses. |
| Custom action | An action you build on existing platform features such as invocable Apex, REST Apex, autolaunched flows, prompt templates, and external services. |
| System action | A critical standard action that can't be removed. |
| Reasoning engine | The component of Agentforce that orchestrates everything behind the scenes. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can name the four components of Agentforce.
- [ ] I can define subagents and actions and explain how they work together.
- [ ] I can explain how the agent picks a subagent and actions.
- [ ] I can give examples of standard subagents and standard actions.
- [ ] I can say when to use a custom subagent or custom action.
- [ ] I can list the technologies custom actions are built on.
- [ ] I know that some standard subagents and actions need extra licenses or permissions, and that system actions can't be removed.
- [ ] I know the reasoning engine orchestrates everything behind the scenes.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What’s the primary difference between standard and custom actions in Agentforce?

- [x] **A. Standard actions are built by Salesforce, while custom actions are built by customers to meet specific business needs.** ✅
- [ ] B. Standard actions can only be used with internal agents, while custom actions are for customer-facing agents.
- [ ] C. Standard actions are more complex and require additional licenses, while custom actions are simpler, and do not.
- [ ] D. Standard actions are used for data retrieval, while custom actions are used for data manipulation.

**Answer:** A

> [!TIP]
>
> **Why:** Standard actions come from Salesforce's library. Custom actions are built by you for business-specific processes. The other options are wrong. Neither type is limited to internal or customer-facing agents. Only some standard actions need extra licenses. Both types can retrieve or change data.

### Question 2

Which of these best describes the role of subagents in Agentforce?

- [ ] A. Subagents are predefined scripts that the agent follows without deviation.
- [x] **B. Subagents provide the agent with a set of actions and instructions to perform specific tasks.** ✅
- [ ] C. Subagents are used to store user data and preferences.
- [ ] D. Subagents are a new type of AI model.

**Answer:** B

> [!TIP]
>
> **Why:** A subagent defines a job and contains instructions plus a set of actions. It isn't a rigid script, a data store, or an AI model.

### Question 3

Which are the four basic components of Agentforce?

- [x] **A. Agent, subagents, actions, and reasoning engine** ✅
- [ ] B. Agent, flows, Apex, and prompt templates
- [ ] C. Subagents, topics, permissions, and Data 360
- [ ] D. Agent, channels, licenses, and knowledge

**Answer:** A

> [!TIP]
>
> **Why:** The unit states that Agentforce has four components: the agent, its subagents and actions, and the reasoning engine.

### Question 4

What do the instructions in an action do?

- [x] **A. They tell the agent what the action does, so it can decide when and how to use it.** ✅
- [ ] B. They define which licenses users need.
- [ ] C. They store the history of the conversation.
- [ ] D. They replace the subagent's instructions.

**Answer:** A

> [!TIP]
>
> **Why:** Action instructions, including names, descriptions, inputs, and outputs, determine when and how the action is used. Better instructions make the action more predictable and reliable.

### Question 5

Which technologies can you use as the basis for a custom action?

- [x] **A. Invocable Apex classes** ✅
- [x] **B. REST Apex classes** ✅
- [x] **C. Autolaunched flows** ✅
- [x] **D. Prompt templates** ✅
- [x] **E. External services** ✅

**Answer:** A, B, C, D, E

> [!TIP]
>
> **Why:** Custom actions build on existing platform features. These include invocable and REST Apex classes, autolaunched flows, prompt templates, and external services.

### Question 6

A standard action is a system action. What does that mean?

- [x] **A. It's critical and can't be removed.** ✅
- [ ] B. It requires a Knowledge license.
- [ ] C. It can only be used by administrators.
- [ ] D. It's built by the customer.

**Answer:** A

> [!TIP]
>
> **Why:** Some standard actions are system actions. They are critical and can't be removed.

### Question 7

Cloud Kicks wants an agent to answer questions about stock levels and delivery dates for its custom sneakers. What is the best approach?

- [x] **A. Create a Shipping Management custom subagent with actions that check inventory and shipping options.** ✅
- [ ] B. Use only the Marketing Campaigns standard subagent.
- [ ] C. Remove all system actions.
- [ ] D. Wait for the reasoning engine to be removed.

**Answer:** A

> [!TIP]
>
> **Why:** A custom subagent and its actions suit business-specific processes such as inventory and shipping. Marketing Campaigns drafts campaigns in Marketing Cloud, so it doesn't fit.

### Question 8

Which standard action requires a Knowledge license?

- [x] **A. Answer Questions with Knowledge** ✅
- [ ] B. Query Records
- [ ] C. Summarize Record
- [ ] D. Draft or Revise Email

**Answer:** A

> [!TIP]
>
> **Why:** Answer Questions with Knowledge answers questions from knowledge articles, so it requires a Knowledge license.

### Question 9

When a user makes a request, what does the agent do?

- [x] **A. It picks the right subagent and launches the appropriate actions within it.** ✅
- [ ] B. It runs every action in every subagent.
- [ ] C. It asks an administrator to choose an action.
- [ ] D. It creates a new custom subagent.

**Answer:** A

> [!TIP]
>
> **Why:** The agent selects the relevant subagent and launches its actions. This focuses it on the most relevant tasks and data.

### Question 10

Which standard subagent handles requests about Salesforce CRM data, such as summarizing or updating records and drafting emails?

- [x] **A. General CRM** ✅
- [ ] B. Close Deals
- [ ] C. Marketing Campaigns
- [ ] D. Shipping Management

**Answer:** A

> [!TIP]
>
> **Why:** General CRM handles CRM data requests. Close Deals gives sellers recommendations, Marketing Campaigns drafts campaigns, and Shipping Management is the custom example from the unit.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | A |
| 4 | A |
| 5 | A, B, C, D, E |
| 6 | A |
| 7 | A |
| 8 | A |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Explore Agentforce](https://trailhead.salesforce.com/content/learn/modules/einstein-copilot-basics/explore-einstein-copilot)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Basics**](../README.md) · [⬅️ Previous **1️⃣ Get Started with Agentforce**](../01-get-started-with-agentforce/README.md) · [↪️ Next **3️⃣ Meet the Reasoning Engine**](../03-meet-the-reasoning-engine/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
