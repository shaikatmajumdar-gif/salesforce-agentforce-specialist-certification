# Transform Your Business with Autonomous Agents

> [!NOTE]
>
> Section 3 of 3 · Module [Autonomous Agents](https://trailhead.salesforce.com/content/learn/modules/autonomous-agents) · original page: [Transform Your Business with Autonomous Agents](https://trailhead.salesforce.com/content/learn/modules/autonomous-agents/transform-your-business-with-autonomous-agents)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how autonomous agents can transform business operations, introduces Agentforce (Salesforce's conversational AI platform for building and deploying agents), and gives a four-step beginner's roadmap for implementing agents: plan, build, test, and launch. Autonomous agents are always on, can chat with customers across channels, and handle routine work so people can focus on tasks that need a personal touch. Agentforce is built into the Salesforce interface. It is protected by the Einstein Trust Layer, uses LLMs plus granular actions, and is grounded in Salesforce data and unified data from Data 360.

---
---

[↩️ Back to **Autonomous Agents**](../README.md) · [⬅️ Previous **2️⃣ Establish Trust with Autonomous Agents**](../02-establish-trust-with-autonomous-agents/README.md)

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

### 1. How autonomous agents help your business

- Autonomous agents are always on and can talk to customers across all channels. They resolve issues quickly by sticking to the facts.
- They can handle many tasks across industries because they manage complex challenges and consider previous patterns and insights to refine their solutions.
- Customer support: they handle queries from simple FAQs to more complex issues that need no human oversight. This frees human representatives for trickier issues that need a personal touch.
- Order management: they process orders, track shipments, handle returns, and send automated updates.
- Lead generation: they engage potential customers, gather contact information, and qualify leads.
- Personalized recommendations: they analyze customer data to suggest products or services, which improves the experience and boosts sales.
- Scheduling and reservations: they manage appointments, reservations, and bookings, which reduces staff workload.
- Feedback collection: they collect and analyze customer feedback to help identify improvements and support data-driven decisions.
- Internal processes: they streamline HR inquiries, IT support, and employee onboarding.
- By delegating tedious, time-consuming tasks to agents, employees can focus on customers.

### 2. Meet Agentforce

- Agentforce is Salesforce's advanced conversational AI. It boosts productivity and lightens workload by handling routine tasks and helping with complex ones. It operates independently within the parameters you set.
- Agents can be deployed across customer channels, including your company's support channels, and for employees inside Salesforce. Agentforce is integrated into the Salesforce interface, so you can set up and launch agents within your workflow.
- Trusted and secure: the Einstein Trust Layer uses a secure gateway and zero-retention agreements to protect company data. It also includes toxicity detection and audit trail logging so responses are safe and compliant.
- Powerful and versatile: Agentforce uses Salesforce applications across sales, service, commerce, marketing, and industries. It combines the language and reasoning of large language models (LLMs) with granular actions to handle many tasks and personalize at scale.
- Grounded in unified data: Agentforce is grounded in Salesforce data and unified data from Data 360, so agents have up-to-date, relevant information for accurate outcomes.

### 3. Beginner's roadmap: four best practices

- Plan your strategy (Think Big, Start Smart): define the goals and scope of your agents and pinpoint where they have the biggest impact. Example: a retail company sees many inquiries about order tracking and returns. It automates them with an agent that handles text interactions on its website and mobile app and pulls order data from the CRM for real-time updates.
- Build your agent (Design with Flair): design and configure agents for specific tasks and interactions. Example: the retail team creates a topic called Order Management with the actions Check Order Status, Initiate Return, and Provide Tracking Information. The agent uses natural language processing (NLP) to understand inquiries.
- Test your agent (Put It to the Test): test thoroughly and resolve issues before deploying. Simulate common inquiries and edge cases, and collect user feedback, for example through a survey. In the example, the agent struggled with return requests, so the manager adjusted the instructions for the Initiate Return action.
- Launch your agent (Go Live and Celebrate): after deploying, monitor performance. The example team saw a significant reduction in the time to resolve order tracking and return requests. They shared the success with leadership and stakeholders to build confidence and encourage further investment.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Autonomous agent | An AI agent that handles tasks and situations independently, within set parameters, to help with customer and employee work. |
| Agentforce | Salesforce's conversational AI platform for building and deploying autonomous agents. It is integrated into the Salesforce interface. |
| Einstein Trust Layer | The Agentforce security layer. It uses a secure gateway and zero-retention agreements, and it includes toxicity detection and audit trail logging. |
| Data 360 | The source of unified data that, along with Salesforce data, grounds Agentforce agents. |
| Topic | A category of work for an agent that contains actions, such as Order Management in the retail example. |
| Action | A specific task an agent can perform, such as Check Order Status, Initiate Return, or Provide Tracking Information. |
| Large language model (LLM) | The AI model whose language and reasoning capabilities Agentforce combines with granular actions. |
| Natural language processing (NLP) | The technology that lets agents understand and respond to customer inquiries in everyday language. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can name common use cases for autonomous agents, such as support, orders, leads, recommendations, scheduling, feedback, and internal processes.
- [ ] I can explain why agents free human representatives for complex issues.
- [ ] I can describe Agentforce and say it is integrated into the Salesforce interface.
- [ ] I can explain what the Einstein Trust Layer does: secure gateway, zero retention, toxicity detection, and audit trail logging.
- [ ] I can say what grounds Agentforce: Salesforce data and unified data from Data 360.
- [ ] I can list the four best practices: plan, build, test, and launch.
- [ ] I can recall the retail example: the Order Management topic and its three actions.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is a key benefit of using autonomous agents in customer support?

- [ ] A. They can send customers all of the company’s FAQs.
- [x] **B. Human representatives can focus on more complex issues.** ✅
- [ ] C. They can handle all customer issues without any human intervention.
- [ ] D. They can create new products and services for customers.

**Answer:** B

> [!TIP]
>
> **Why:** Agents handle routine queries, which frees human representatives for trickier issues that need a personal touch. Agents do not handle every issue without humans, and they do not create products.

### Question 2

What ensures that Agentforce protects your company’s data and detects toxicity?

- [ ] A. Data 360
- [x] **B. Einstein Trust Layer** ✅
- [ ] C. External APIs
- [ ] D. External human audits

**Answer:** B

> [!TIP]
>
> **Why:** The Einstein Trust Layer provides a secure gateway, zero-retention agreements, toxicity detection, and audit trail logging. Data 360 supplies unified data for grounding, not protection.

### Question 3

Which is NOT a feature of the Einstein Trust Layer described in this unit?

- [ ] A. Secure gateway
- [ ] B. Zero-retention agreements
- [ ] C. Toxicity detection
- [x] **D. Automatic product creation** ✅

**Answer:** D

> [!TIP]
>
> **Why:** The Trust Layer includes a secure gateway, zero-retention agreements, toxicity detection, and audit trail logging. It does not create products.

### Question 4

Which data sources ground Agentforce so its outcomes are accurate and relevant?

- [x] **A. Salesforce data and unified data from Data 360** ✅
- [ ] B. Only public internet data
- [ ] C. Only data typed by users in chat
- [ ] D. Only external audit reports

**Answer:** A

> [!TIP]
>
> **Why:** Agentforce is grounded in Salesforce data and unified data from Data 360, so agents have up-to-date information.

### Question 5

In the retail example, which step involves simulating common inquiries and edge cases and collecting survey feedback?

- [ ] A. Plan your strategy
- [ ] B. Build your agent
- [x] **C. Test your agent** ✅
- [ ] D. Launch your agent

**Answer:** C

> [!TIP]
>
> **Why:** The testing phase simulates common inquiries and edge cases and collects user feedback. The team then fine-tunes the agent, for example by adjusting the Initiate Return instructions.

### Question 6

Which are the four best practices for implementing autonomous agents in this unit?

- [x] **A. Plan, build, test, launch** ✅
- [ ] B. Buy, install, hide, forget
- [ ] C. Test, launch, retire, rebuild
- [ ] D. Build, launch, test, plan, in any order without goals

**Answer:** A

> [!TIP]
>
> **Why:** The roadmap is to plan your strategy, build your agent, test your agent, and launch your agent. Define goals before building, and test before deploying.

### Question 7

In the retail example, what is Order Management?

- [x] **A. A topic with actions such as Check Order Status, Initiate Return, and Provide Tracking Information** ✅
- [ ] B. A Data 360 object
- [ ] C. A toxicity detection setting
- [ ] D. A survey tool

**Answer:** A

> [!TIP]
>
> **Why:** The team created a topic named Order Management that contains the actions Check Order Status, Initiate Return, and Provide Tracking Information.

### Question 8

Which are use cases for autonomous agents named in this unit? (Select all that apply.)

- [x] **A. Lead generation** ✅
- [x] **B. Scheduling and reservations** ✅
- [x] **C. Feedback collection** ✅
- [ ] D. Replacing all human employees

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Lead generation, scheduling and reservations, and feedback collection are listed use cases. The unit says agents free employees for important work. It does not say they replace all humans.

### Question 9

What does Agentforce combine to handle a wide range of tasks and personalize experiences at scale?

- [x] **A. LLM language and reasoning capabilities with granular actions** ✅
- [ ] B. Spreadsheets with email templates
- [ ] C. Only fixed rule-based scripts
- [ ] D. Human audits with manual routing

**Answer:** A

> [!TIP]
>
> **Why:** Agentforce combines the language and reasoning of large language models with granular actions.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | D |
| 4 | A |
| 5 | C |
| 6 | A |
| 7 | A |
| 8 | A, B, C |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Transform Your Business with Autonomous Agents](https://trailhead.salesforce.com/content/learn/modules/autonomous-agents/transform-your-business-with-autonomous-agents)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Autonomous Agents**](../README.md) · [⬅️ Previous **2️⃣ Establish Trust with Autonomous Agents**](../02-establish-trust-with-autonomous-agents/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
