# Headless Use Case: Use a Conversation to Build an Agent

> [!NOTE]
>
> Study guide for the Trailhead module [Headless Use Case: Use a Conversation to Build an Agent](https://trailhead.salesforce.com/content/learn/modules/headless-360-use-a-conversation-to-build-an-agent) · 3 sections · 29 quiz questions · ~30 mins · +1,500 Points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Build a Headless Experience**](../README.md) · [⬅️ Previous **2️⃣ Data Foundation for Headless Functionality**](../02-data-foundation-for-headless-functionality/README.md) · [↪️ Next **4️⃣ Quick Start: Agentforce Coworker**](../04-quick-start-agentforce-coworker/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Discover Headless Conversations](01-discover-headless-conversations/README.md) · 10 questions
   - This unit introduces headless Salesforce. Headless means you can use the Salesforce backend (business logic, data, workflows, permissions and governance) without logging in to the Salesforce org or using its UI. Humans and agents can reach Salesforce from the tools and surfaces they already use, such as Slack, Teams, WhatsApp, ChatGPT, Claude Code and Cursor. Agents reach it through APIs, MCP tools and CLI commands. The unit covers what headless means, the four value pillars, the tools developers can use, and how to create the custom Headless 360 Playground with Agentforce that the hands-on work needs. The Salesforce UI is not going away. Headless adds flexibility, speed and scalability. The badge is in beta, should be completed in English, and must be finished before the playground org expires.
2. [2️⃣ Build an Agent Through Conversation](02-build-an-agent-through-conversation/README.md) · 9 questions
   - This unit is a hands-on exercise in which you build and deploy a customer service agent in Agentforce using only natural language, with no clicks-based configuration. You work in a headless building workspace (a Builder IDE) in your own Headless 360 Playground. A coding agent, which uses Claude models scoped to Salesforce, generates the agent script and configuration for you. You chat with it, refine the design, and tell it to deploy. The result is a deployed 'Bookings Help Agent' for a hospitality company, with two subagents and their actions. The experience is in beta, so results can vary and AI-generated content may contain errors. The badge must be completed in English.
3. [3️⃣ Explore the Agent](03-explore-the-agent/README.md) · 10 questions
   - This unit walks you through checking and testing the Agentforce agent that a coding agent built for you from natural-language prompts in a Headless 360 Playground. You open Agentforce Studio, find the deployed agent (`bookings_help_agent`, or a similarly named one), review its subagents and actions, and then use Preview in the Builder to run a restaurant booking conversation as a guest. The unit ends with ideas for taking the work further with prompt engineering. It takes about 10 minutes and is part of a beta experience, so what you see may vary.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Discover Headless Conversations

- [ ] Define headless as separating the backend (body) from the frontend (head)
- [ ] Explain that agents use APIs, MCP tools and CLI commands instead of UIs
- [ ] State that the Salesforce UI isn't going away
- [ ] Name the four pillars: Adoption, Reach, Speed, AI agent strategy
- [ ] Describe the HXL and the surfaces it supports
- [ ] Name the developer tools: Claude Code, Cursor, Windsurf
- [ ] Explain that agents inherit security and governance
- [ ] Explain why coding agents need context, with Data 360 exposed as API, MCP tool and CLI command
- [ ] Remember to create the Headless 360 Playground with Agentforce and finish before it expires

### Build an Agent Through Conversation

- [ ] I can state the three learning objectives.
- [ ] I know a prompt is the natural-language input to the coding agent.
- [ ] I can recall the agent name 'Bookings Help Agent' and API name `bookings_help_agent`.
- [ ] I can name both subagents and their actions: Reservation Management (`FinalizeReservation`, `GetReservationTimeSlots`) and Guest Complaints (`CreateCase`).
- [ ] I know the personality is 'warm' and 'gracious'.
- [ ] I know to ask the agent for changes if the script is wrong, then enter 'Deploy it.'.
- [ ] I know the 'View in Agents list' link can be slow to activate.
- [ ] I know the playground is time-limited and the experience is in beta and should be done in English.

### Explore the Agent

- [ ] Launch the playground and open Agentforce Studio from the App Launcher.
- [ ] Select `bookings_help_agent` and review its subagents.
- [ ] Name the subagents Finalize Reservation, Get Reservation Time Slots and Guest Complaints, and the Create Case action.
- [ ] Explain what `reservation_management` does.
- [ ] Run the Preview conversation: ask for times, book the latest, give name and email, answer 2 guests, confirm Yes.
- [ ] Remember to use English, to ignore content security policy errors, and to finish before the playground expires.
- [ ] Know that the same prompts can build or extend other agents.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Headless Use Case: Use a Conversation to Build an Agent](https://trailhead.salesforce.com/content/learn/modules/headless-360-use-a-conversation-to-build-an-agent)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Build a Headless Experience**](../README.md) · [⬅️ Previous **2️⃣ Data Foundation for Headless Functionality**](../02-data-foundation-for-headless-functionality/README.md) · [↪️ Next **4️⃣ Quick Start: Agentforce Coworker**](../04-quick-start-agentforce-coworker/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
