# Set Up the Messaging Connection

> [!NOTE]
>
> Section 2 of 5 · Module [Agentforce Deployment for Service Agents](https://trailhead.salesforce.com/content/learn/modules/agentforce-deployment-quick-look) · original page: [Set Up the Messaging Connection](https://trailhead.salesforce.com/content/learn/modules/agentforce-deployment-quick-look/set-up-the-messaging-connection)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers how the Messaging connection gets conversations to an Agentforce Service agent and, when needed, on to a human service rep. Using Northern Trail Outfitters (NTO) and Warren's rollout as the example, it shows how Omni-Channel handles routing with two flows: an inbound flow that sends new conversations to the AI agent, and an outbound flow that escalates conversations to a queue of service reps. You build three prerequisites first: a service channel, a routing configuration and a queue. Then you create the outbound flow, add the Messaging connection in Agentforce Builder, and connect the outbound flow as the escalation flow. You also create the inbound flow, optionally customize connection instructions and response formats, and prepare service reps to receive escalated sessions. The unit ends by pointing to the next unit, which tests the agent on an Experience Cloud site.

---
---

[↩️ Back to **Agentforce Deployment for Service Agents**](../README.md) · [⬅️ Previous **1️⃣ Learn About the Deployment Process**](../01-learn-about-the-deployment-process/README.md) · [↪️ Next **3️⃣ Deploy the Messaging Connection to a Website**](../03-deploy-the-messaging-connection-to-a-website/README.md)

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

### 1. How routing works

- Agentforce uses Omni-Channel to route conversations to and from the agent. The Messaging connection relies on two Omni-Channel flows.
- Inbound flow: when a new conversation starts, it routes the conversation to the AI agent.
- Outbound flow: when the agent needs to escalate, it routes the conversation from the AI agent to a queue of service reps.
- NTO uses an Enhanced Web Chat channel embedded on its website for the service agent.

### 2. Prerequisites: service channel, routing configuration, queue

- Build these three before the flows. The flows depend on them.
- Service channel: links the routing configuration and Omni-Channel flows to the Messaging Session object. In Setup, go to Service Channels. Warren names it `NTO Help Center` and selects `Messaging Session` as the Salesforce object.
- Routing configuration: defines how messaging sessions in the queue are assigned to service reps. Warren's settings: name `Messaging Routing`, routing priority 1, routing model Least Active, capacity type Inherited, percentage of capacity 25.
- Queue: receives a conversation when the inbound flow can't route it to the agent, or when the agent escalates. It assigns the messaging session to a rep based on the routing configuration. Warren's settings: label `Messaging`, routing configuration `Messaging_Routing`, supported object Messaging Session, and himself as the queue member (the service rep).

### 3. How the outbound flow and Escalation subagent work

- Agentforce Service agents use the Escalation subagent plus an outbound Omni-Channel flow to escalate conversations to destinations such as service reps and queues.
- Like any subagent, the Escalation subagent has instructions that say when to act. Example triggers: the customer explicitly asks for a person, sentiment turns negative, or the request is outside what the agent can handle.
- When those conditions are met, the agent triggers the outbound flow.
- The flow checks whether service reps are available in the Messaging queue. If they are, it updates the messaging session and uses the Route Work action to forward the session and conversation history to the queue. The rep picks up where the agent left off, so the customer doesn't have to repeat themselves.
- If no reps are available and escalation fails, the agent resumes the conversation using the Escalation subagent and keeps its pre-escalation context. Escalation is attempted only once per session.

### 4. Create the outbound flow and add the Messaging connection

- Warren builds an outbound Omni-Channel flow, named `Route Messaging Session to Queue` in this scenario, that routes escalated conversations to the messaging queue.
- To add the connection: from the App Launcher open the Agentforce Studio app, then on the Agents tab open your agent. In the Explorer panel click + next to Connections and select Add Connection. Choose the Messaging connection and click Add to Agent.
- The Messaging connection includes behind-the-scenes instructions and adaptive response formats that help the agent reason and respond on Enhanced Web Chat channels.

### 5. Connect the outbound flow to the agent

- In Agentforce Builder, open the Messaging connection's Settings page from the Explorer panel.
- In the Escalation section, select your outbound flow. If it isn't listed, activate the flow and try again.
- Edit the escalation message the agent sends before transferring, so customers know what to expect. Warren uses: One moment while I check if there are any Northern Trail Outfitter reps available.
- Then click Save, Commit Version and Activate. If you don't activate the agent, it won't appear as a routing option in Flow Builder when you build the inbound flow.

### 6. Inbound flow

- The inbound flow uses the Route Work action to route a conversation and its associated records (such as messaging session and email records) to an agent.
- When a customer interacts with an agent on a channel, a messaging session record is created. The inbound flow routes that record from the channel to the agent.
- The flow receives the messaging session record and details from a pre-chat form, checks whether the messaging user is an existing contact, and then uses Route Work to route the session to the agent.
- If routing to the agent isn't possible, the flow sends the messaging session to the Messaging queue instead.
- Warren connects the agent to Messaging using Enhanced Chat v1. If you don't use Enhanced Chat v1, you can connect your agent to a different type of messaging channel.

### 7. Connection instructions and response formats

- Connection instructions guide how the agent reasons and responds on this specific channel. For example, you can tell it to use a particular response format or follow specific messaging guidelines.
- Adaptive response formats customize how the agent structures its responses for the channel.

### 8. Prepare the service team

- Add each rep as a service resource so reps can receive messaging sessions.
- Create at least two presence statuses that reps can set in the service console to show whether they're available.
- Add the Omni-Channel sidebar with messaging sessions to the Service Console interface, and give reps access to it, so they can accept and manage sessions. Also add a custom Messaging Session record page to the Service Console app to help reps monitor and join conversations.
- Next unit: Warren creates an Experience Cloud site to test the agent.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Messaging connection | The connection added to an agent in Agentforce Builder. It includes behind-the-scenes instructions and adaptive response formats for messaging channels such as Enhanced Web Chat. |
| Omni-Channel flow | A flow that uses the Route Work action to route work, such as messaging sessions, to an agent or queue. |
| Inbound flow | An Omni-Channel flow that routes a new conversation to the AI agent. If routing to the agent isn't possible, it sends the session to the Messaging queue. |
| Outbound flow | An Omni-Channel flow that routes an escalated conversation from the AI agent to a queue of service reps. |
| Escalation subagent | The subagent whose instructions decide when to hand a conversation off, and which triggers the outbound flow. |
| Service channel | A Setup record that links the routing configuration and Omni-Channel flows to an object, here Messaging Session. |
| Routing configuration | Defines how work items in a queue are assigned to service reps. It sets priority, routing model and capacity. |
| Queue | Holds messaging sessions that can't go to the agent or that the agent escalates. It assigns them to reps based on the routing configuration. |
| Route Work action | The Flow action that routes a record, such as a messaging session, to an agent or queue. |
| Messaging Session | The record created when a customer interacts with an agent on a messaging channel. |
| Service resource | A record that lets a service rep receive routed work such as messaging sessions. |
| Presence status | A status a rep sets in the service console to show whether they're available to receive work. Create at least two. |
| Connection instructions | Channel-specific guidance for how the agent reasons and responds on a connection. |
| Adaptive response formats | Settings that customize how the agent structures its responses for a channel. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain the difference between the inbound and outbound Omni-Channel flows.
- [ ] List the three prerequisites (service channel, routing configuration, queue) and what each does.
- [ ] Recall the example settings: Messaging Session object, Least Active, Inherited capacity, 25%.
- [ ] Describe when the Escalation subagent triggers the outbound flow and what happens if no reps are available.
- [ ] Remember that escalation is attempted only once per session.
- [ ] Walk through adding the Messaging connection in Agentforce Builder.
- [ ] Remember the order: select the escalation flow, edit the escalation message, Save, Commit Version, Activate.
- [ ] Explain why the agent must be activated before building the inbound flow.
- [ ] Describe what the inbound flow receives and does (pre-chat form, contact check, Route Work, fallback to queue).
- [ ] List the steps to prepare service reps: service resources, at least two presence statuses, Omni-Channel sidebar.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the role of the inbound Omni-Channel flow in a Messaging connection?

- [ ] A. It escalates a conversation from the agent to a human queue.
- [x] **B. It routes a new conversation to the AI agent.** ✅
- [ ] C. It defines how much capacity each service rep has.
- [ ] D. It publishes the chat window to the website.

**Answer:** B

> [!TIP]
>
> **Why:** The inbound flow routes a new conversation to the AI agent, using Route Work. Escalating to a human queue is the outbound flow's job. Capacity is set in the routing configuration. The chat window is published through the channel and website, not the flow.

### Question 2

When does the Escalation subagent trigger a handoff from the AI agent to a service rep?

- [ ] A. Every time a customer starts a conversation
- [ ] B. Only when the agent finishes answering a question
- [x] **C. When its instructions determine the customer needs a service rep, such as a request outside the agent's scope** ✅
- [ ] D. When there’s an error in the subagent’s instructions

**Answer:** C

> [!TIP]
>
> **Why:** Like any subagent, the Escalation subagent acts based on its instructions, for example when the customer asks for a person, sentiment turns negative, or the request is out of scope. It doesn't escalate on every conversation, and errors in its instructions aren't a trigger.

### Question 3

Which object does the service channel link the routing configuration and Omni-Channel flows to?

- [ ] A. Case
- [x] **B. Messaging Session** ✅
- [ ] C. Lead
- [ ] D. Contact

**Answer:** B

> [!TIP]
>
> **Why:** In this unit the service channel (`NTO Help Center`) uses the Salesforce object Messaging Session.

### Question 4

Which settings did Warren use for the routing configuration?

- [x] **A. Priority 1, Least Active routing model, Inherited capacity type, 25% capacity** ✅
- [ ] B. Priority 10, Most Available routing model, Tab-based capacity, 100% capacity
- [ ] C. Priority 1, Round Robin, Inherited capacity type, 50% capacity
- [ ] D. Priority 5, Least Active, Tab-based capacity, 25% capacity

**Answer:** A

> [!TIP]
>
> **Why:** Warren's `Messaging Routing` configuration used routing priority 1, the Least Active model, the Inherited capacity type and 25% capacity.

### Question 5

What happens if the outbound flow finds no service reps available and escalation fails?

- [ ] A. The conversation is closed.
- [x] **B. The agent resumes the conversation using the Escalation subagent and keeps its pre-escalation context.** ✅
- [ ] C. The escalation is retried until a rep is available.
- [ ] D. The customer must start a new session.

**Answer:** B

> [!TIP]
>
> **Why:** The agent resumes the conversation and retains the context from before the escalation attempt. Escalation is attempted only once per session, so it isn't retried indefinitely.

### Question 6

Why might your outbound flow not appear in the Escalation section of the Messaging connection settings?

- [x] **A. The flow isn't activated.** ✅
- [ ] B. The agent has no topics.
- [ ] C. The queue has no members.
- [ ] D. The service channel is unnamed.

**Answer:** A

> [!TIP]
>
> **Why:** If your flow isn't listed, activate the flow and try again.

### Question 7

Why must you activate the agent before building the inbound flow?

- [ ] A. Activation creates the queue automatically.
- [x] **B. An inactive agent won't show up as a routing option in Flow Builder.** ✅
- [ ] C. Activation creates the presence statuses.
- [ ] D. The inbound flow can only run in a sandbox.

**Answer:** B

> [!TIP]
>
> **Why:** If you don't activate the agent, it won't be listed as a routing option in Flow Builder when you build the inbound flow.

### Question 8

Which are required to prepare service reps to handle escalated messaging sessions? Select all that apply.

- [x] **A. Add each rep as a service resource.** ✅
- [x] **B. Create at least two presence statuses.** ✅
- [x] **C. Add the Omni-Channel sidebar with messaging sessions to the Service Console.** ✅
- [ ] D. Give every rep the Escalation subagent.

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Reps need to be service resources to receive sessions, presence statuses to show availability, and the Omni-Channel sidebar to accept and manage sessions. Reps don't get the Escalation subagent, because it belongs to the AI agent.

### Question 9

What does the inbound flow do if it can't route a messaging session to the agent?

- [ ] A. It drops the session.
- [x] **B. It sends the session to the Messaging queue.** ✅
- [ ] C. It emails the customer.
- [ ] D. It restarts the pre-chat form.

**Answer:** B

> [!TIP]
>
> **Why:** If routing to the agent isn't possible, the inbound flow sends the messaging session to the Messaging queue.

### Question 10

What is the purpose of connection instructions on the Messaging connection?

- [x] **A. To guide how the agent reasons and responds on that specific channel** ✅
- [ ] B. To assign reps to the queue
- [ ] C. To set the routing priority
- [ ] D. To create the Experience Cloud site

**Answer:** A

> [!TIP]
>
> **Why:** Connection instructions guide the agent's reasoning and responses on the channel, for example which response format or messaging guidelines to follow.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | A |
| 5 | B |
| 6 | A |
| 7 | B |
| 8 | A, B, C |
| 9 | B |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Set Up the Messaging Connection](https://trailhead.salesforce.com/content/learn/modules/agentforce-deployment-quick-look/set-up-the-messaging-connection)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Deployment for Service Agents**](../README.md) · [⬅️ Previous **1️⃣ Learn About the Deployment Process**](../01-learn-about-the-deployment-process/README.md) · [↪️ Next **3️⃣ Deploy the Messaging Connection to a Website**](../03-deploy-the-messaging-connection-to-a-website/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
