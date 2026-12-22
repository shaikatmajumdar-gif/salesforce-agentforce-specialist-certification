# Build an Agent Through Conversation

> [!NOTE]
>
> Section 2 of 3 · Module [Headless Use Case: Use a Conversation to Build an Agent](https://trailhead.salesforce.com/content/learn/modules/headless-360-use-a-conversation-to-build-an-agent) · original page: [Build an Agent Through Conversation](https://trailhead.salesforce.com/content/learn/modules/headless-360-use-a-conversation-to-build-an-agent/build-an-agent-through-conversation)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on exercise in which you build and deploy a customer service agent in Agentforce using only natural language, with no clicks-based configuration. You work in a headless building workspace (a Builder IDE) in your own Headless 360 Playground. A coding agent, which uses Claude models scoped to Salesforce, generates the agent script and configuration for you. You chat with it, refine the design, and tell it to deploy. The result is a deployed 'Bookings Help Agent' for a hospitality company, with two subagents and their actions. The experience is in beta, so results can vary and AI-generated content may contain errors. The badge must be completed in English.

---
---

[↩️ Back to **Headless Use Case: Use a Conversation to Build an Agent**](../README.md) · [⬅️ Previous **1️⃣ Discover Headless Conversations**](../01-discover-headless-conversations/README.md) · [↪️ Next **3️⃣ Explore the Agent**](../03-explore-the-agent/README.md)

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

### 1. Learning objectives and context

- Build a functional service agent using only natural language.
- Use headless functionality to configure or adjust an agent.
- Use a Builder IDE to create, iterate on, and deploy an agent.
- The unit is a beta experience of the Trailhead headless builder, so your experience might vary. Complete it in English (change the language in the footer in Unit 1).
- The badge requires a new custom Headless 360 Playground (also described as a custom Agentforce Playground). The playground is only active for a limited time. If it expires before you finish, you lose your work and must start over.

### 2. How conversational building works

- Traditionally you had to learn the tools and languages needed for an app and its environment. Now an AI coding agent generates the code, queries, and configuration files for you from plain-language conversation.
- What you type in the chat box is a prompt. The agent reasons over it, responds, and may ask clarifying questions.
- The back-and-forth can build on an existing system or create a whole new one from scratch.
- This is not a simulation. The agent uses real tools (Claude models) scoped to a focused environment (Salesforce), similar to working within a single Claude Code project.
- Conversations differ each time. If the agent doesn't respond after a few moments, re-enter your prompt.
- Check back to the unit instructions even when the agent asks clarifying questions.

### 3. What you can do headlessly

- Automate workflows without the UI.
- Integrate with external systems via APIs.
- Run agent-driven processes for Agentforce Sales and Agentforce Service.

### 4. Steps to build the Bookings Help Agent

- Step 1: In the chat box labeled 'Describe the help agent you want to build', enter: What kind of service agents can you build? The agent will likely ask about your industry.
- Step 2: Assume the hospitality industry, where customers ask questions, manage reservations, and submit issues from a help site. Enter: What kind of service agents are good to build for a hospitality company?
- Step 3: Give the build prompt: agent named 'Bookings Help Agent' with API name 'bookings_help_agent'; subagent Reservation Agent named 'Reservation Management' with actions 'FinalizeReservation' and 'GetReservationTimeSlots'; subagent Guest Complaint Agent named 'Guest Complaints' with action 'CreateCase'.
- You provide the name and API name explicitly because the agent is referenced later in the badge. If you don't give a name, the agent creates one for you.
- Step 4: If asked about personality, answer 'warm' and 'gracious'. If not asked, move on.
- The coding agent builds the agent and lets you view the agent script. If the script isn't what you want, ask the agent to make changes (iterate).
- Step 5: Enter 'Deploy it.' to deploy to your environment.
- Step 6: Select the 'View in Agents list' link to see the agent. The link can take a while to become active. The next unit opens the agent in your playground, and there is always more than one way to work with agents.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Prompt | The natural-language text you enter in the chat box. The agent reasons over it and responds. |
| Coding agent | An AI agent (using Claude models, scoped to Salesforce) that generates code, queries, and configuration files from conversation. |
| Headless building workspace | The environment in which you build and configure Agentforce agents through conversation rather than the UI. |
| Builder IDE | A development environment used to create, iterate on, and deploy an agent. |
| Subagent | A part of the service agent that handles a focus area and owns specific actions, such as Reservation Management or Guest Complaints. |
| Agent API name | The identifier for the agent. In this unit it is `bookings_help_agent`. |
| Agent script | The generated definition of the agent that you can review and ask the agent to change before deployment. |
| Headless 360 Playground | A time-limited custom playground org required for this badge. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can state the three learning objectives.
- [ ] I know a prompt is the natural-language input to the coding agent.
- [ ] I can recall the agent name 'Bookings Help Agent' and API name `bookings_help_agent`.
- [ ] I can name both subagents and their actions: Reservation Management (`FinalizeReservation`, `GetReservationTimeSlots`) and Guest Complaints (`CreateCase`).
- [ ] I know the personality is 'warm' and 'gracious'.
- [ ] I know to ask the agent for changes if the script is wrong, then enter 'Deploy it.'.
- [ ] I know the 'View in Agents list' link can be slow to activate.
- [ ] I know the playground is time-limited and the experience is in beta and should be done in English.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is a prompt in this unit?

- [ ] A. A pop-up warning that the playground is about to expire
- [x] **B. The natural-language text you enter in the chat box for the agent to reason about** ✅
- [ ] C. A configuration file generated by the agent
- [ ] D. A deployment button in the Agents list

**Answer:** B

> [!TIP]
>
> **Why:** A prompt is the plain-language input you type to the coding agent. The other options describe unrelated things.

### Question 2

Which are learning objectives of this unit? (Select all that apply.)

- [x] **A. Build a functional service agent using only natural language** ✅
- [x] **B. Use headless functionality to configure or adjust an agent** ✅
- [x] **C. Use a Builder IDE to create, iterate on, and deploy an agent** ✅
- [ ] D. Write Apex triggers manually for case routing

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The first three are the stated objectives. Manual Apex coding is not, because the coding agent generates the code.

### Question 3

What is the API name given to the agent in this exercise?

- [ ] A. Bookings Help Agent
- [x] **B. bookings_help_agent** ✅
- [ ] C. reservation_management
- [ ] D. guest_complaints

**Answer:** B

> [!TIP]
>
> **Why:** The prompt sets the agent API name to 'bookings_help_agent'. 'Bookings Help Agent' is the display name.

### Question 4

Which actions belong to the Reservation Management subagent?

- [ ] A. CreateCase
- [x] **B. FinalizeReservation and GetReservationTimeSlots** ✅
- [ ] C. GetReservationTimeSlots and CreateCase
- [ ] D. FinalizeReservation and CreateCase

**Answer:** B

> [!TIP]
>
> **Why:** Reservation Management gets FinalizeReservation and GetReservationTimeSlots. CreateCase belongs to Guest Complaints.

### Question 5

What should you do if the generated agent script isn't set up the way you want?

- [ ] A. Delete the playground and start over
- [x] **B. Ask the agent to make changes** ✅
- [ ] C. Deploy anyway and fix it in the next badge
- [ ] D. Switch to a different language

**Answer:** B

> [!TIP]
>
> **Why:** The conversation is iterative, so you can ask the coding agent to modify the script before deploying.

### Question 6

What personality traits do you give the agent if it asks?

- [ ] A. Formal and brief
- [x] **B. Warm and gracious** ✅
- [ ] C. Playful and sarcastic
- [ ] D. Neutral and technical

**Answer:** B

> [!TIP]
>
> **Why:** The unit says to answer 'warm' and 'gracious'.

### Question 7

Which statement about the coding agent is accurate?

- [ ] A. It is a simulation with scripted answers
- [x] **B. It uses real tools (Claude models) scoped to a focused environment (Salesforce)** ✅
- [ ] C. It can only answer questions and cannot generate configuration
- [ ] D. It works identically every time

**Answer:** B

> [!TIP]
>
> **Why:** The unit says this isn't a simulation. Conversations differ each time, and the agent generates code, queries, and configuration.

### Question 8

What happens if you don't finish the badge before your Headless 360 Playground expires?

- [ ] A. Your work is kept indefinitely
- [x] **B. You lose access to your work and must start over** ✅
- [ ] C. The agent is automatically deployed to production
- [ ] D. Only the last unit is reset

**Answer:** B

> [!TIP]
>
> **Why:** The playground is time-limited. If it expires before you complete all units, you lose your work and must start over.

### Question 9

Which are things you can do headlessly with Salesforce according to the unit? (Select all that apply.)

- [x] **A. Automate workflows without the UI** ✅
- [x] **B. Integrate with external systems via APIs** ✅
- [x] **C. Run agent-driven processes for Agentforce Sales and Service** ✅
- [ ] D. Only view reports in read-only mode

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The first three are listed capabilities. Read-only reports are not.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A, B, C |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Build an Agent Through Conversation](https://trailhead.salesforce.com/content/learn/modules/headless-360-use-a-conversation-to-build-an-agent/build-an-agent-through-conversation)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Headless Use Case: Use a Conversation to Build an Agent**](../README.md) · [⬅️ Previous **1️⃣ Discover Headless Conversations**](../01-discover-headless-conversations/README.md) · [↪️ Next **3️⃣ Explore the Agent**](../03-explore-the-agent/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
