# Learn About the Deployment Process

> [!NOTE]
>
> Section 1 of 5 · Module [Agentforce Deployment for Service Agents](https://trailhead.salesforce.com/content/learn/modules/agentforce-deployment-quick-look) · original page: [Learn About the Deployment Process](https://trailhead.salesforce.com/content/learn/modules/agentforce-deployment-quick-look/learn-about-the-deployment-process)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces the deploy stage of the agent development lifecycle, using Northern Trail Outfitters (NTO) and IT systems specialist Warren Mehta as the example. You learn what deployment means (connecting a tested agent to the channels where customers actually are), what a deployment strategy contains (rollout plan, change management and governance), what channels and connections are, and which connections are available for Agentforce Service Agents and Employee Agents. The unit assumes you are a Service Cloud and Agentforce administrator with Omni-Channel enabled. Don't follow the steps in a Trailhead Playground, and note that Agentforce Voice isn't available there.

---
---

[↩️ Back to **Agentforce Deployment for Service Agents**](../README.md) · [↪️ Next **2️⃣ Set Up the Messaging Connection**](../02-set-up-the-messaging-connection/README.md)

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

### 1. The agent development lifecycle

- Plan: define the goals and audience for the agent and align it with business needs.
- Build: configure the agent's subagents, actions, and instructions in Agentforce Builder.
- Test: evaluate the agent against real scenarios and refine its behavior.
- Deploy: connect the agent to the channels where users interact with it.
- Observe: monitor and track performance and improve the agent over time.
- NTO has finished planning, building, and testing; this badge focuses on deployment.

### 2. What deployment means and the process

- A built agent lives inside Salesforce, but customers don't. Deployment connects the agent to a channel (website chat window, phone line, help center) so people can start a conversation.
- The process in brief: (1) create your deployment strategy, (2) configure the agent's connections in your sandbox environment, (3) complete end-to-end testing, (4) deploy the agent to your staging or production environment.

### 3. Deployment strategy

- A deployment strategy is a roadmap for maximizing the chances of the AI agent's success and minimizing disruption. It helps you anticipate challenges, manage stakeholder expectations, and gather critical feedback for continuous improvement.
- Create it before any configuration begins, ideally while planning and prototyping the agent. A service agent talks directly to customers, so a rushed launch risks real consequences and damage.
- Rollout plan: the logistics of deployment. Start with a pilot program, a small controlled group of users such as one team or department. This tests the agent in a real-world scenario without companywide disruption. After refining performance, roll out gradually to other users.
- Change management and governance: robust change management reduces risk and supports adoption. Factors include AI maturity and organizational readiness, process redesign and workflow integration, ethical AI governance, a comprehensive training plan with resources and documentation, an effective communication strategy, executive sponsorship and user evangelism, a culture of AI experimentation, continuous learning and transparency, feedback and collaboration channels, and incentive and recognition programs for AI adoption.

### 4. Channels and connections

- A channel is a messaging platform, app, or interface where your agent meets users, such as web chat or a phone line.
- Deploying an agent to a channel creates a connection. A connection bundles adaptive response formats (images, buttons, links) suited to the channel, Omni-Channel flows that route conversations to and from the agent, and context about how to reason and respond appropriately for one or more channels.
- One agent can have multiple connections. The agent stays the same, so you can reuse it across channels and configure the experience per channel without rebuilding it. This helps scale agent development and reduce repetitive setup.

### 5. Where to deploy

- Service Agent connections: Telephony, Enhanced Chat v2, Messaging, Service Email, and Marketing Email.
- Employee Agent connections: Salesforce Lightning Experience, Salesforce Mobile, Slack, and Enhanced Web Chat.
- NTO's first iteration deploys its service agent to telephony and enhanced chat channels.
- Next step: configure the channels in the sandbox environment. The next unit sets up the messaging connection and routes conversations to the agent.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Deployment | The work of connecting an agent to a channel so the people it serves can start a conversation. |
| Deployment strategy | A roadmap that maximizes the chances of an AI agent's success and minimizes disruption, including a rollout plan and change management and governance. |
| Rollout plan | The logistics of deployment; best started with a pilot program before wider release. |
| Pilot program | A small, controlled group of users, such as a team or department, used to test the agent in a real-world scenario. |
| Channel | A messaging platform, app, or interface where an agent meets users, such as web chat or a phone line. |
| Connection | What is created when you deploy an agent to a channel; it bundles adaptive response formats, Omni-Channel flows, and channel context. |
| Agentforce Service Agent | A customer-facing agent; available connections are Telephony, Enhanced Chat v2, Messaging, Service Email, and Marketing Email. |
| Agentforce Employee Agent | An agent for employees; available connections are Salesforce Lightning Experience, Salesforce Mobile, Slack, and Enhanced Web Chat. |
| Agent development lifecycle | Plan, Build, Test, Deploy, Observe. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] List the five lifecycle stages and say what Deploy does.
- [ ] Explain what deployment means and list the four process steps in order.
- [ ] Define a deployment strategy and name its components.
- [ ] Explain why to start with a pilot program.
- [ ] Name several change management factors for AI projects.
- [ ] Distinguish a channel from a connection and say what a connection bundles.
- [ ] Recall the connections for Service Agents and Employee Agents.
- [ ] Remember that configuration happens first in a sandbox and that you shouldn't follow along in a Trailhead Playground.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

In the agent development lifecycle, what is the primary goal of the deploy stage?

- [ ] A. Define the goals, jobs-to-be-done, and audience for the agent.
- [ ] B. Configure the agent's subagents and actions.
- [x] **C. Connect the agent to the channels where users interact with it.** ✅
- [ ] D. Track the agent's performance after launch.

**Answer:** C

> [!TIP]
>
> **Why:** Deploy connects the agent to the channels where users interact with it. The first option describes Plan, the second Build, and the fourth Observe.

### Question 2

When defining a deployment strategy for your agent, which components should you include?

- [x] **A. A rollout plan, change management, and governance** ✅
- [ ] B. Subagents, actions, and instructions
- [ ] C. Audit trails and trace logs
- [ ] D. A feasibility study and customer journey map

**Answer:** A

> [!TIP]
>
> **Why:** The unit's deployment strategy components are a rollout plan and change management and governance. Subagents, actions, and instructions belong to the Build stage.

### Question 3

What is a pilot program in a rollout plan?

- [ ] A. A companywide launch on day one
- [x] **B. A small, controlled group of users, such as one team, who test the agent in a real-world scenario** ✅
- [ ] C. A sandbox-only test with no users
- [ ] D. A training course for administrators

**Answer:** B

> [!TIP]
>
> **Why:** A pilot uses a small controlled group to test the agent without risking companywide disruption, before gradual wider rollout.

### Question 4

Which are the correct steps of the deployment process, in order?

- [x] **A. Create strategy, configure connections in sandbox, end-to-end testing, deploy to staging or production** ✅
- [ ] B. Configure connections, create strategy, deploy, test
- [ ] C. Deploy to production, test, create strategy
- [ ] D. End-to-end testing, build the agent, create strategy

**Answer:** A

> [!TIP]
>
> **Why:** Strategy comes first, then sandbox configuration, end-to-end testing, and finally deploying to staging or production.

### Question 5

What does a connection bundle?

- [x] **A. Adaptive response formats, Omni-Channel flows, and channel context** ✅
- [ ] B. Only the agent's subagents
- [ ] C. Only the phone number
- [ ] D. Only audit trails

**Answer:** A

> [!TIP]
>
> **Why:** A connection bundles adaptive response formats (images, buttons, links), Omni-Channel flows that route conversations, and context for reasoning and responding on one or more channels.

### Question 6

Which are available connections for an Agentforce Service Agent?

- [x] **A. Telephony** ✅
- [x] **B. Messaging** ✅
- [x] **C. Service Email** ✅
- [ ] D. Slack

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Service Agent connections are Telephony, Enhanced Chat v2, Messaging, Service Email, and Marketing Email. Slack is an Employee Agent connection.

### Question 7

Which are available connections for an Agentforce Employee Agent?

- [x] **A. Salesforce Lightning Experience** ✅
- [x] **B. Salesforce Mobile** ✅
- [x] **C. Slack** ✅
- [ ] D. Marketing Email

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Employee Agent connections are Lightning Experience, Salesforce Mobile, Slack, and Enhanced Web Chat. Marketing Email is a Service Agent connection.

### Question 8

Why can NTO reuse one agent across a website and a phone line?

- [ ] A. Each channel requires a fully new agent
- [x] **B. One agent can have multiple connections, each configured per channel without rebuilding the agent** ✅
- [ ] C. Only one connection is allowed per agent
- [ ] D. Channels share a single connection

**Answer:** B

> [!TIP]
>
> **Why:** The agent stays the same while each connection tailors the experience for its channel, which reduces repetitive setup.

### Question 9

When should the deployment strategy ideally be created?

- [ ] A. After going live
- [ ] B. Only after the first customer complaints
- [x] **C. As you plan and prototype the agent, before any configuration begins** ✅
- [ ] D. After end-to-end testing

**Answer:** C

> [!TIP]
>
> **Why:** A service agent talks directly to customers, so a strategy should exist before configuration, ideally during planning and prototyping.

### Question 10

Which is part of change management for AI projects as described in this unit?

- [ ] A. Ethical AI governance
- [ ] B. Comprehensive training plan and documentation
- [ ] C. Executive sponsorship and user evangelism
- [x] **D. All of the above** ✅

**Answer:** D

> [!TIP]
>
> **Why:** All are listed factors, along with communication strategy, feedback channels, and incentive programs.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | A |
| 3 | B |
| 4 | A |
| 5 | A |
| 6 | A, B, C |
| 7 | A, B, C |
| 8 | B |
| 9 | C |
| 10 | D |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Learn About the Deployment Process](https://trailhead.salesforce.com/content/learn/modules/agentforce-deployment-quick-look/learn-about-the-deployment-process)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Deployment for Service Agents**](../README.md) · [↪️ Next **2️⃣ Set Up the Messaging Connection**](../02-set-up-the-messaging-connection/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
