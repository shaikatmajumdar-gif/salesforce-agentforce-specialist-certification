# Get to Know Agentforce Functionality

> [!NOTE]
>
> Section 1 of 1 · Module [Introduction to Agentforce](https://trailhead.salesforce.com/content/learn/modules/introduction-to-agentforce) · original page: [Get to Know Agentforce Functionality](https://trailhead.salesforce.com/content/learn/modules/introduction-to-agentforce/get-to-know-agentforce-functionality)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Agentforce, a proactive, conversational AI solution made up of autonomous agents that sits on the Salesforce Platform. It explains what an autonomous agent is, the five components agents rely on to get work done (data, reasoning, actions, subagents and channels), how an agent handles a request, the kinds of jobs agents can do (preconfigured templates or custom agents), where people interact with agents, and how the Einstein Trust Layer, guardrails, Agent Preview and the Agentforce Testing Center keep agents trustworthy. Estimated time: about 10 minutes.

---
---

[↩️ Back to **Introduction to Agentforce**](../README.md)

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

### 1. What Is Agentforce?

- Agentforce puts helpful AI agents that know your business into everyday workflows to handle jobs for employees and customers.
- Agentforce is a proactive, conversational AI solution made up of autonomous agents that sits on the Salesforce Platform.
- An autonomous agent is an advanced type of AI that can understand and respond to inquiries, then take action, with or without human intervention.
- Given an objective, an agent can generate tasks for itself, anticipate next steps, change course based on user input, and start new tasks within the use cases and guardrails you set up.
- Think of agents as trusted digital teammates.

### 2. How Agentforce Gets Work Done

- Agentforce uses AI, including machine learning (ML) and natural language processing (NLP), to make sense of conversations, questions and requests. Agents follow your instructions and return responses grounded in your secure data.
- Data: agents need information about your company and customers. You choose the information and access controls they can use. They can use structured and unstructured data, such as knowledge articles, CRM data and data connected from external sources.
- Reasoning: the brain of every agent. The reasoning engine lets agents process human intent and take action within the flow of a conversation, calling different subagents and actions as the conversation shifts. Salesforce relies on the Atlas Reasoning Engine.
- Actions: the individual tasks an agent performs when doing a job, such as asking a user for their account number. You can customize standard actions or create new ones using your own business processes, such as an autolaunched flow that starts a product return, a prompt template that generates sales emails, or Apex that calls a weather app. An agent can have one or many actions.
- Subagents: categories or classifications of actions that define the overall job or jobs an agent can perform. Example: an Order Management subagent with actions to find an order, track an order, or process a return or exchange. The natural language instructions in a subagent tell the agent when to start specific actions and act as guardrails.
- Channels: where you deploy agents, such as your Salesforce org, Slack, text messages or email. Agents can also be configured to integrate workflows or handoffs across channels.

### 3. Putting It All Together

- When a user types a question into the agent window, the agent compares the request to the subagents assigned to it and selects the most relevant one.
- Based on the selected subagent, the agent starts related actions, such as identifying a customer, booking a reservation, or searching an indexed knowledge base for a solution.
- An agent can be configured to ask the customer for more information, or to give an error message if it cannot perform a task.

### 4. What Types of Jobs Can Agentforce Perform?

- Agents can serve help articles and installation instructions, track and assign housekeeping requests, summarize top accounts for a meeting, and more.
- You can use preconfigured agent templates or create an agent from scratch.
- Preconfigured templates already include relevant subagents and actions and work with specific clouds or licenses. You can use them as is or customize them. The templates you see in your org are based on your Salesforce licenses.
- Example templates: Agentforce Employee Agent (search data sources, summarize accounts and opportunities, forecast revenue in the flow of work); Agentforce Sales Development Rep (SDR) (keeps leads engaged, fields questions and objections); Slack Employee Help (answers employee questions in Slack by searching Slack channels); Agentforce Service Agent (personalized customer interactions, common answers, a support path for escalation).
- Several popular templates are available in the new Agentforce Builder. More are added regularly, so some tiles may show 'Coming Soon'.
- Custom agents: if no template fits (for example, reviewing travel expenses and routing them to approvers), describe the job in natural language. Agentforce configures a custom agent in seconds, pulling relevant subagents and actions from a library available to you.
- Recommendation: check whether a preconfigured template meets your needs before creating a custom agent.

### 5. Where Do I Interact with Agents?

- Roles with Agentforce building permissions, such as a Salesforce Administrator, can configure agents for the company and customers.
- Employees can use agents in the flow of work in their Salesforce org or the Salesforce mobile app, for example to summarize account details, approve workflows or review cases.
- Agents can be deployed in Slack, for example to help IT with help-desk tickets, help HR assign and track onboarding tasks, or find information across Slack channels.
- Customers can use agents on your website or experience sites to contact support, access help documentation, or schedule appointments and services.
- The job an agent does determines where users engage with it.

### 6. Agents and Trust

- Agentforce is integrated with the Einstein Trust Layer to mitigate generative AI risks and ensure responses are grounded in trusted company data.
- The Trust Layer has a zero-data retention policy, so company and customer information is not released.
- The Trust Layer detects potentially harmful LLM responses and includes event log monitoring for transparency in each user interaction.
- Subagent instructions that define agent behavior act as guardrails to prevent hallucinations and malicious attacks.
- Agent access to records and fields is permissions-based and can be set for different agent types and actions.
- Agent Preview lets you try agents with all types of input to check they respond as expected. The Agentforce Testing Center adds security by generating probable input to further ensure the agent is secure.
- Next recommended module: Introduction to Agentforce Builder.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce | A proactive, conversational AI solution made up of autonomous agents that sits on the Salesforce Platform. |
| Autonomous agent | An advanced type of AI that can understand and respond to inquiries, then take action, with or without human intervention. |
| Atlas Reasoning Engine | The reasoning engine Salesforce relies on to help agents understand intent and call subagents and actions as a conversation shifts. |
| Action | An individual task an agent performs when doing a job, such as an autolaunched flow, a prompt template or Apex. |
| Subagent | A category of actions that defines the overall job an agent can perform. Its natural language instructions tell the agent when to use actions and act as guardrails. |
| Channel | A system where an agent is deployed, such as the Salesforce org, Slack, text messages or email. |
| Preconfigured agent template | A ready-made agent with relevant subagents and actions, tied to specific clouds or licenses, that can be used as is or customized. |
| Custom agent | An agent configured from scratch by describing the job in natural language. |
| Einstein Trust Layer | Security layer that grounds responses in trusted data, has zero-data retention, detects harmful LLM responses and logs events. |
| Agent Preview | A panel where you try out agents with different inputs to check their responses. |
| Agentforce Testing Center | A tool that generates probable input to further ensure an agent is secure. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Define Agentforce and an autonomous agent.
- [ ] List the five components: data, reasoning, actions, subagents, channels.
- [ ] Explain the role of the Atlas Reasoning Engine.
- [ ] Distinguish actions from subagents.
- [ ] Describe how an agent handles a request step by step.
- [ ] Name example preconfigured agent templates and when to build a custom agent.
- [ ] List places users interact with agents.
- [ ] Explain how the Trust Layer, guardrails, permissions, Agent Preview and Testing Center support trust.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What allows Agentforce to call different subagents and actions as a conversation shifts?

- [ ] A. The Trust Layer
- [x] **B. The Atlas Reasoning Engine** ✅
- [ ] C. The channels used in the conversation
- [ ] D. The guardrails that exist

**Answer:** B

> [!TIP]
>
> **Why:** The reasoning engine, which Salesforce provides as the Atlas Reasoning Engine, is the brain that understands intent and calls subagents and actions as the conversation changes. The Trust Layer handles security, channels are where agents are deployed, and guardrails limit behavior.

### Question 2

What are the individual tasks an agent is configured to do?

- [ ] A. Subagents
- [ ] B. The large language model (LLM)
- [x] **C. Actions** ✅
- [ ] D. The agent type

**Answer:** C

> [!TIP]
>
> **Why:** Actions are the individual tasks an agent performs. Subagents are categories of actions that define the overall job.

### Question 3

Which three things do agents need to get work done, among the components described in this unit?

- [x] **A. Data, reasoning and actions** ✅
- [ ] B. Only a Slack license
- [ ] C. Apex triggers, page layouts and reports
- [ ] D. Dashboards, campaigns and queues

**Answer:** A

> [!TIP]
>
> **Why:** Agents rely on data, a reasoning engine and actions, along with subagents and channels. The other options are not agent components.

### Question 4

A subagent called Order Management has actions to find an order, track an order and process a return. What is a subagent?

- [x] **A. A category of actions that defines the overall job an agent can perform** ✅
- [ ] B. A single task like asking for an account number
- [ ] C. A channel such as email
- [ ] D. A log of user interactions

**Answer:** A

> [!TIP]
>
> **Why:** Subagents classify actions into jobs. Individual tasks are actions.

### Question 5

Which of the following can be used to build an action? (Select all that apply.)

- [x] **A. An autolaunched flow** ✅
- [x] **B. A prompt template** ✅
- [x] **C. Apex** ✅
- [ ] D. A Slack emoji

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit lists autolaunched flows, prompt templates and Apex as examples of custom actions. Emoji are not actions.

### Question 6

A user types a question into the agent window. What does the agent do first?

- [x] **A. Compares the request to its assigned subagents and selects the most relevant one** ✅
- [ ] B. Deletes the request
- [ ] C. Runs every action at once
- [ ] D. Sends the request to a human

**Answer:** A

> [!TIP]
>
> **Why:** The agent picks the most relevant subagent, then starts the related actions.

### Question 7

What is the recommended approach before creating a custom agent?

- [x] **A. Check whether a preconfigured agent template meets your needs** ✅
- [ ] B. Always build from scratch
- [ ] C. Wait for a Coming Soon template
- [ ] D. Disable the Trust Layer

**Answer:** A

> [!TIP]
>
> **Why:** The preconfigured templates cover many common use cases and are based on your licenses, so check them first.

### Question 8

Which statements about the Einstein Trust Layer are true? (Select all that apply.)

- [x] **A. It has a zero-data retention policy** ✅
- [x] **B. It detects potentially harmful LLM responses** ✅
- [x] **C. It includes event log monitoring for transparency** ✅
- [ ] D. It lets agents ignore record permissions

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The first three are described benefits. Agent access to records and fields is permissions-based, so the last option is false.

### Question 9

Which tool generates probable input to further ensure your agent is secure?

- [x] **A. Agentforce Testing Center** ✅
- [ ] B. Agent Preview
- [ ] C. Slack Employee Help
- [ ] D. Atlas Reasoning Engine

**Answer:** A

> [!TIP]
>
> **Why:** The Testing Center generates probable input. Agent Preview is where you manually try your own inputs.

### Question 10

Which agent template helps employees get answers to questions by searching Slack channels?

- [x] **A. Slack Employee Help** ✅
- [ ] B. Agentforce Service Agent
- [ ] C. Agentforce Sales Development Rep
- [ ] D. Agentforce Employee Agent

**Answer:** A

> [!TIP]
>
> **Why:** Slack Employee Help surfaces information from Slack channels. The Service Agent serves customers, and the SDR agent works with leads.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | A |
| 4 | A |
| 5 | A, B, C |
| 6 | A |
| 7 | A |
| 8 | A, B, C |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get to Know Agentforce Functionality](https://trailhead.salesforce.com/content/learn/modules/introduction-to-agentforce/get-to-know-agentforce-functionality)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Introduction to Agentforce**](../README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
