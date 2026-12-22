# Discover Headless Conversations

> [!NOTE]
>
> Section 1 of 3 · Module [Headless Use Case: Use a Conversation to Build an Agent](https://trailhead.salesforce.com/content/learn/modules/headless-360-use-a-conversation-to-build-an-agent) · original page: [Discover Headless Conversations](https://trailhead.salesforce.com/content/learn/modules/headless-360-use-a-conversation-to-build-an-agent/discover-headless-conversations)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces headless Salesforce. Headless means you can use the Salesforce backend (business logic, data, workflows, permissions and governance) without logging in to the Salesforce org or using its UI. Humans and agents can reach Salesforce from the tools and surfaces they already use, such as Slack, Teams, WhatsApp, ChatGPT, Claude Code and Cursor. Agents reach it through APIs, MCP tools and CLI commands. The unit covers what headless means, the four value pillars, the tools developers can use, and how to create the custom Headless 360 Playground with Agentforce that the hands-on work needs. The Salesforce UI is not going away. Headless adds flexibility, speed and scalability. The badge is in beta, should be completed in English, and must be finished before the playground org expires.

---
---

[↩️ Back to **Headless Use Case: Use a Conversation to Build an Agent**](../README.md) · [↪️ Next **2️⃣ Build an Agent Through Conversation**](../02-build-an-agent-through-conversation/README.md)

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

### 1. What headless means

- Headless is a system that separates the backend logic (the body) from the frontend presentation layer (the head).
- In Salesforce terms, headless is the ability to use everything Salesforce offers without directly logging in to the Salesforce org.
- Developers interact with the Salesforce backend using the tools they already use. Everyone else interacts on the surfaces they usually work in.
- Salesforce meets you and agents where you already are, instead of asking you to come to Salesforce.
- The surface changes but the platform doesn't. Humans and agents need the same data, workflows and trust layer.

### 2. Why agents need headless access

- Traditionally a human logged in, opened a console, clicked into a case and updated it by hand.
- In the agentic enterprise, agents also do the work. They don't use a browser or click through UIs. They call APIs, Model Context Protocol (MCP) tools and run command line interface (CLI) commands.
- The capabilities agents need most are exposed as an API, MCP tool or CLI command so humans and agents can build, act and deliver experiences on any surface.
- Agents don't just get access to data. They inherit security and governance: permissions, compliance rules and approval chains travel with the platform wherever it's accessed.
- Agents can orchestrate your apps, workflows and business logic and inherit all of it without rebuilding it.

### 3. Flexibility, speed and scalability: the four value pillars

- Headless doesn't replace what exists. The Salesforce UI isn't going away and you can keep using Salesforce as it is.
- Examples: agents surface Salesforce data in Slack. Developers build Salesforce-powered experiences from Cursor or Claude Code. A custom portal can be powered by Salesforce in any UI framework.
- Adoption: bringing workflows to where users already live removes the friction of getting them to log in to Salesforce.
- Reach: frontline workers, field teams and external partners who never had Salesforce access can join Salesforce-powered workflows through Slack or Teams.
- Speed: less app switching improves daily productivity.
- AI agent strategy: agents get real business data, governed workflows and accountability, which helps them move from pilot to production.

### 4. Tools and building blocks for headless

- Developers using Claude Code, Cursor or Windsurf can connect to Salesforce APIs and MCP servers natively, without learning a new IDE or platform from scratch.
- The unit cites 30+ prebuilt coding skills and 60+ MCP tools available today, with more coming.
- The Headless Experience Layer (HXL) takes your business logic and renders it natively in surfaces such as Slack, Microsoft Teams, WhatsApp, ChatGPT and Voice.
- Headless capabilities use three things: MCP tools and coding skills that give your coding agent full access to the platform, a new experience layer for rich native interactions on every surface, and tools to control how agents behave in production, before and after launch.
- Coding agents are AI agents that create code. You can ask them in everyday conversational language to write Salesforce code.
- Coding agents need context, workflows, trust and an engagement layer. A coding agent on a raw database doesn't know about escalations, renewals, SLA breaches or relationships.
- Data 360 is exposed as an API, MCP tool and CLI command, so a coding agent can reach that business context from anywhere without a UI.
- Agentforce agents inherit security and governance.

### 5. Playground setup and logistics

- The hands-on work needs a custom Headless 360 Playground that contains Agentforce. Select Create Playground, and the new org is automatically attached to your Trailhead account.
- Note the org's expiration date and finish the badge before then. If you don't complete all units before it expires, you lose your work and must start over.
- The next unit uses the Trailhead headless IDE to build an agent through a conversation with an agent.
- The badge is in beta, so the experience may vary. Complete it in English.
- The unit takes about 10 minutes and has a +500 point challenge.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Headless | Separating backend logic (the body) from the frontend presentation layer (the head). For Salesforce, it means using the platform without logging in to the org. |
| MCP (Model Context Protocol) | A protocol through which agents call tools. Salesforce exposes capabilities as MCP tools. |
| CLI | Command line interface. Agents and developers can run Salesforce capabilities as CLI commands. |
| Headless Experience Layer (HXL) | A layer that takes your business logic and renders it natively on surfaces such as Slack, Teams, WhatsApp, ChatGPT and Voice. |
| Coding agent | An AI agent that creates code. You can direct it in conversational language to build Salesforce interactions and automations. |
| Agentic enterprise | An enterprise where agents span every system and workflow, work moves autonomously, and customer needs are anticipated. |
| Data 360 | Salesforce data capability exposed as an API, MCP tool and CLI command so coding agents can reach business context from anywhere. |
| Headless 360 Playground | A custom Trailhead org with Agentforce, required for this badge. It expires, so finish before then. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Define headless as separating the backend (body) from the frontend (head)
- [ ] Explain that agents use APIs, MCP tools and CLI commands instead of UIs
- [ ] State that the Salesforce UI isn't going away
- [ ] Name the four pillars: Adoption, Reach, Speed, AI agent strategy
- [ ] Describe the HXL and the surfaces it supports
- [ ] Name the developer tools: Claude Code, Cursor, Windsurf
- [ ] Explain that agents inherit security and governance
- [ ] Explain why coding agents need context, with Data 360 exposed as API, MCP tool and CLI command
- [ ] Remember to create the Headless 360 Playground with Agentforce and finish before it expires

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What does headless mean in the context of the Salesforce Platform?

- [ ] A. Removing the Salesforce UI entirely
- [x] **B. Using Salesforce's capabilities without having to directly log in to the Salesforce org** ✅
- [ ] C. Running Salesforce without any data
- [ ] D. Using Salesforce only through the mobile app

**Answer:** B

> [!TIP]
>
> **Why:** Headless separates the backend (body) from the presentation layer (head), so you can use Salesforce from other surfaces and tools. The UI isn't removed.

### Question 2

Which are ways agents interact with Salesforce headlessly?

- [x] **A. APIs** ✅
- [x] **B. MCP tools** ✅
- [x] **C. CLI commands** ✅
- [ ] D. Clicking through the browser UI

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Agents call APIs and MCP tools and run CLI commands. They don't navigate a browser or click through UIs.

### Question 3

Is the Salesforce UI going away with headless?

- [ ] A. Yes, it is replaced
- [ ] B. Yes, but only for developers
- [x] **C. No, headless adds flexibility, speed and scalability without removing anything** ✅
- [ ] D. No, but it can't be used with agents

**Answer:** C

> [!TIP]
>
> **Why:** The unit states the UI isn't going away and you can keep using Salesforce as it is.

### Question 4

Which are the four core value pillars of headless interactions?

- [x] **A. Adoption, Reach, Speed, AI agent strategy** ✅
- [ ] B. Cost, Reach, Design, Security
- [ ] C. Adoption, Licensing, Speed, Storage
- [ ] D. Reach, Speed, Branding, Analytics

**Answer:** A

> [!TIP]
>
> **Why:** The four pillars are Adoption, Reach, Speed and AI agent strategy.

### Question 5

Which pillar covers frontline workers, field teams or partners joining Salesforce workflows through Slack or Teams?

- [ ] A. Adoption
- [x] **B. Reach** ✅
- [ ] C. Speed
- [ ] D. AI agent strategy

**Answer:** B

> [!TIP]
>
> **Why:** Reach is about people who never traditionally had Salesforce access. Adoption is about getting existing users to engage.

### Question 6

What does the Headless Experience Layer (HXL) do?

- [ ] A. Stores Salesforce data off-platform
- [x] **B. Renders your business logic natively on surfaces such as Slack, Teams, WhatsApp and Voice** ✅
- [ ] C. Replaces Apex
- [ ] D. Trains LLMs

**Answer:** B

> [!TIP]
>
> **Why:** HXL takes business logic and renders it natively wherever you're working, so you don't need to open the Salesforce UI.

### Question 7

Which tools can developers use to build Salesforce-powered agents and apps headlessly?

- [x] **A. Claude Code** ✅
- [x] **B. Cursor** ✅
- [x] **C. Windsurf** ✅
- [ ] D. Only the Salesforce Setup menu

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit names Claude Code, Cursor and Windsurf. They connect natively to Salesforce APIs and MCP servers.

### Question 8

What do agents inherit when they access Salesforce headlessly?

- [ ] A. Only read access to data
- [x] **B. Security and governance: permissions, compliance rules and approval chains** ✅
- [ ] C. Nothing, so you must rebuild governance
- [ ] D. Only UI themes

**Answer:** B

> [!TIP]
>
> **Why:** Agents inherit the permissions, compliance rules and approval chains that travel with the platform.

### Question 9

Why isn't a coding agent connected to a raw database enough?

- [ ] A. Databases can't be queried
- [x] **B. It lacks business context such as escalations, renewals, SLA breaches and relationships** ✅
- [ ] C. LLMs can't write code
- [ ] D. It needs a browser

**Answer:** B

> [!TIP]
>
> **Why:** Coding agents need context, workflows, trust and an engagement layer. That context lives in Salesforce and is reached through Data 360 exposed as an API, MCP tool and CLI command.

### Question 10

What do you need to complete the hands-on work in this badge?

- [ ] A. A Developer Edition org with no Agentforce
- [x] **B. A custom Headless 360 Playground that contains Agentforce, finished before it expires** ✅
- [ ] C. A sandbox from a production org
- [ ] D. Only a browser extension

**Answer:** B

> [!TIP]
>
> **Why:** You create a custom playground with Agentforce. If it expires before you finish, you lose your work and must start over.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A, B, C |
| 3 | C |
| 4 | A |
| 5 | B |
| 6 | B |
| 7 | A, B, C |
| 8 | B |
| 9 | B |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Discover Headless Conversations](https://trailhead.salesforce.com/content/learn/modules/headless-360-use-a-conversation-to-build-an-agent/discover-headless-conversations)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Headless Use Case: Use a Conversation to Build an Agent**](../README.md) · [↪️ Next **2️⃣ Build an Agent Through Conversation**](../02-build-an-agent-through-conversation/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
