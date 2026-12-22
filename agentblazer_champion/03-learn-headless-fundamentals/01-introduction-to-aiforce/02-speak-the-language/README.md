# Speak the Language

> [!NOTE]
>
> Section 2 of 4 · Module [Introduction to AIforce](https://trailhead.salesforce.com/content/learn/modules/salesforce-headless-360-quick-look) · original page: [Speak the Language](https://trailhead.salesforce.com/content/learn/modules/salesforce-headless-360-quick-look/speak-the-language-of-headless-360)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces the vocabulary of Salesforce headless. Headless means the Salesforce backend (data, logic, APIs) is decoupled from any fixed UI, so it can be used from custom apps, chat tools, IDEs or AI agents. The unit defines HXL, APIs, MCP, the Metadata Catalog, platform-hosted MCP servers, the Salesforce CLI, IDEs, ADLC Skills, deterministic vs probabilistic logic, agent skills, A2A and orchestration. It ends with the four Salesforce layers: Data 360, Customer 360, Agentforce and Slack. It takes about 10 minutes.

---
---

[↩️ Back to **Introduction to AIforce**](../README.md) · [⬅️ Previous **1️⃣ Discover What Headless Means for Your Organization**](../01-discover-what-headless-means-for-your-organization/README.md) · [↪️ Next **3️⃣ Review the Challenges Headless Addresses**](../03-review-the-challenges-headless-addresses/README.md)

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

### 1. Headless and the Headless Experience Layer

- Headless means decoupling the Salesforce backend intelligence (data, logic and APIs) from any fixed UI or screen. Salesforce is no longer tied to a single front door such as Lightning Experience.
- The backend can be used from a custom app, a chat tool, a developer IDE or an AI agent, without the standard Salesforce interface.
- The Headless Experience Layer (HXL) separates business logic from the screen it appears on. You define your intent once in Salesforce and HXL renders it natively on surfaces such as Slack, WhatsApp or a custom portal. The slogan is: one definition, any surface.

### 2. APIs, MCP and platform-hosted MCP servers

- APIs are the connectors that let external apps, agents and tools request data, trigger workflows or take action without opening the Salesforce UI. The key shift is that any app or agent can call Salesforce directly, not just Salesforce-native tools.
- MCP (Model Context Protocol) is the open standard that lets any AI agent call Salesforce tools. It works like a universal plug, so agents do not need custom one-off integrations.
- Platform-hosted MCP servers are Salesforce-managed servers that expose your Salesforce APIs, data and logic as tools for AI agents. You write no integration code and stand up no servers. All Salesforce trust controls are enforced automatically on every call.
- Because Salesforce runs the infrastructure, setup takes days rather than the months of a custom integration project.

### 3. Salesforce Metadata Catalog

- The Metadata Catalog is a structured index of everything in your org: objects, fields, relationships, workflows and permissions. It is expressed in a form AI agents can read.
- Agents consult it to learn what exists, what they may touch and what the rules are before acting. This grounds agents instead of letting them guess at the data model.
- It is the org's table of contents for AI.

### 4. Developer tooling: CLI, IDEs and ADLC Skills

- The Salesforce CLI lets you create, deploy and manage Salesforce components from a terminal without a browser. Its capabilities are expanding to support agentic development workflows.
- An IDE is where developers write, test and deploy code. Examples are Agentforce Vibes IDE, VS Code, Cursor and Windsurf. Developers can stay in their preferred IDE and connect to Salesforce through MCP servers and ADLC Skills.
- ADLC (Agent Development Lifecycle) Skills are open-source skills that let coding agents such as Claude Code or Cursor build, test and observe Agentforce agents from any IDE.
- The three core ADLC skills are Develop (build Agentforce agents from any IDE), Test (validate agent behavior without leaving your tools) and Observe (monitor and optimize agent performance).
- No Salesforce login is required. Developers get enterprise safety and Salesforce frameworks built in without specialized platform expertise.

### 5. Agent concepts: deterministic vs probabilistic, skills, A2A, orchestration

- Deterministic logic follows a defined, predictable path, and the same input always gives the same output. The analogy is a calculator: 2+2 always equals 4.
- Probabilistic logic uses AI reasoning, handles ambiguity and variation, and can give different outputs depending on context. The analogy is a weather report, such as a 95% chance of rain.
- Headless supports both. ADLC Skills help developers build agents that combine deterministic reliability with probabilistic flexibility.
- Agent skills are the specific tasks an agent is trained to perform, such as looking up orders, processing refunds, sending emails or pulling reports. The analogy is a multi-tool pocket knife, where the agent picks the right tool for the job. Do not confuse these with ADLC Skills, which are the developer tooling.
- A2A (agent to agent) means one agent hands work directly to another automatically, with no human intermediary, creating one seamless workflow.
- Orchestration coordinates multiple agents and systems to complete a complex task, like a conductor leading an orchestra. Salesforce provides built-in cross-product orchestration across Agentforce Service, Agentforce Sales, Data 360 and external systems, without custom glue code.

### 6. The Salesforce layers

- Developers build on infrastructure already running in the enterprise, with data, workflows, permissions and the engagement layer in place.
- System of context is Data 360. It holds all trusted business data, unified, real-time and ready for agents to act on.
- System of work is Customer 360. It holds decades of business logic and workflows across sales, service and other functions, now orchestrated by agents.
- System of agency is Agentforce. You use it to build, deploy and manage agents at scale across every channel.
- System of engagement is Slack. It is where humans and agents come together to get work done.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Headless | Decoupling Salesforce backend intelligence (data, logic, APIs) from any fixed UI or screen so it is accessible from anywhere. |
| HXL (Headless Experience Layer) | Layer that separates business logic from the screen. You define intent once and it renders natively on surfaces like Slack, WhatsApp or a custom portal. |
| API | Connector that lets external apps, agents and tools request data, trigger workflows or take action in Salesforce without its UI. |
| MCP (Model Context Protocol) | Open standard that lets any AI agent connect to Salesforce, call tools, query data and take action. It works like a universal plug. |
| Salesforce Metadata Catalog | Structured, agent-readable index of an org's objects, fields, relationships, workflows and permissions. It grounds AI agents. |
| Platform-hosted MCP server | Salesforce-managed server that exposes Salesforce APIs, data and logic as tools for agents, with no integration code or servers to build and with trust controls enforced automatically. |
| Salesforce CLI | Command-line tool for creating, deploying and managing Salesforce components from a terminal. |
| IDE | Integrated development environment, such as Agentforce Vibes IDE, VS Code, Cursor or Windsurf, where developers write, test and deploy code. |
| ADLC Skills | Open-source skills (Develop, Test, Observe) that let coding agents build, test and observe Agentforce agents from any IDE, with no Salesforce login required. |
| Deterministic | Predictable logic where the same input always produces the same output. |
| Probabilistic | AI-reasoning-based logic that handles ambiguity, so outputs can vary with context. |
| Skills (agent) | Specific tasks an agent is trained to perform, such as looking up orders or processing refunds. |
| A2A (agent to agent) | One agent handing off work directly to another without a human intermediary. |
| Orchestration | Coordinating multiple agents and systems, in the right order and at the right time, to complete a complex task. |
| System of context | Data 360: unified, real-time trusted business data. |
| System of work | Customer 360: business logic and workflows orchestrated by agents. |
| System of agency | Agentforce: build, deploy and manage agents at scale. |
| System of engagement | Slack: where humans and agents work together. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can define headless in one sentence.
- [ ] I can explain what HXL does (one definition, any surface).
- [ ] I can describe MCP as the open standard or universal plug for agents.
- [ ] I can explain why platform-hosted MCP servers need no integration code and how they enforce trust.
- [ ] I can state the Metadata Catalog's role in grounding AI agents.
- [ ] I can name the three ADLC Skills (Develop, Test, Observe) and say that no Salesforce login is needed.
- [ ] I can tell deterministic from probabilistic logic and give the analogy for each.
- [ ] I can tell agent skills from ADLC Skills.
- [ ] I can define A2A and orchestration.
- [ ] I can name the four layers and their products: Data 360 (context), Customer 360 (work), Agentforce (agency), Slack (engagement).

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What does headless mean in the context of Salesforce?

- [ ] A. Building integrations without using APIs
- [ ] B. Running an AI model that does not require customer data
- [ ] C. Replacing the Salesforce Platform with third-party tools
- [x] **D. Decoupling backend intelligence from any fixed UI or screen** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Headless means the Salesforce backend (data, logic, APIs) is decoupled from any fixed UI, so it can be used from anywhere. APIs are still central to it. It does not mean avoiding customer data or replacing the platform.

### Question 2

What do ADLC (Agent Development Lifecycle) Skills enable developers to do?

- [ ] A. Allow business users to design custom mobile apps.
- [ ] B. Require developers to log in to Salesforce to write code.
- [x] **C. Enable coding agents to build and test agents directly from an IDE.** ✅
- [ ] D. Replace the need for the Salesforce Trust Layer.

**Answer:** C

> [!TIP]
>
> **Why:** ADLC Skills let coding agents such as Claude Code or Cursor build, test and observe Agentforce agents from any IDE. They need no Salesforce login, they are not aimed at business users, and they do not replace trust controls.

### Question 3

What is the role of the Salesforce Metadata Catalog?

- [ ] A. It hosts MCP servers for Salesforce
- [x] **B. It is a structured, agent-readable index of org objects, fields, relationships, workflows and permissions that grounds AI agents** ✅
- [ ] C. It renders UI on Slack and WhatsApp
- [ ] D. It stores unified customer data in real time

**Answer:** B

> [!TIP]
>
> **Why:** The catalog is the org's table of contents for AI. Agents use it to know what exists and what they may touch. Hosting MCP servers, rendering UI (HXL) and unifying data (Data 360) are different things.

### Question 4

Which are the three core ADLC Skills?

- [x] **A. Develop** ✅
- [x] **B. Test** ✅
- [x] **C. Observe** ✅
- [ ] D. Orchestrate

**Answer:** A, B, C

> [!TIP]
>
> **Why:** ADLC has Develop, Test and Observe. Orchestration is a separate concept: coordinating multiple agents and systems.

### Question 5

Which statement about platform-hosted MCP servers is true?

- [ ] A. You must write integration code and run your own servers
- [x] **B. Salesforce manages the infrastructure and enforces trust controls on every call** ✅
- [ ] C. They only work for Salesforce-native tools
- [ ] D. They take months to set up

**Answer:** B

> [!TIP]
>
> **Why:** They are Salesforce-managed, need no integration code or servers, and enforce trust controls automatically. This is what turns a months-long project into days.

### Question 6

An agent always returns the same output for the same input, like a calculator. What type of logic is this?

- [ ] A. Probabilistic
- [x] **B. Deterministic** ✅
- [ ] C. Orchestrated
- [ ] D. A2A

**Answer:** B

> [!TIP]
>
> **Why:** Deterministic logic follows a defined, predictable path. Probabilistic logic uses AI reasoning, and its outputs can vary with context.

### Question 7

What does A2A describe?

- [x] **A. An agent handing work directly to another agent without a human intermediary** ✅
- [ ] B. A developer approving an agent's output
- [ ] C. An API connecting Slack to Data 360
- [ ] D. A way to test agents in an IDE

**Answer:** A

> [!TIP]
>
> **Why:** A2A means agent to agent: automatic handoff between agents, creating one seamless workflow.

### Question 8

Match the layer to its product: which product is the system of context?

- [ ] A. Slack
- [ ] B. Agentforce
- [x] **C. Data 360** ✅
- [ ] D. Customer 360

**Answer:** C

> [!TIP]
>
> **Why:** Data 360 is the system of context (unified, trusted, real-time data). Customer 360 is the system of work, Agentforce is the system of agency and Slack is the system of engagement.

### Question 9

What does the Headless Experience Layer (HXL) do?

- [x] **A. Lets you define intent once and render it natively across surfaces such as Slack, WhatsApp or a custom portal** ✅
- [ ] B. Lets agents call Salesforce through a universal plug
- [ ] C. Indexes org metadata for agents
- [ ] D. Deploys components from a terminal

**Answer:** A

> [!TIP]
>
> **Why:** HXL separates business logic from the screen: one definition, any surface. The universal plug is MCP, the index is the Metadata Catalog and terminal deployment is the CLI.

### Question 10

Which tools are named as IDEs developers can use to connect to Salesforce through MCP servers and ADLC Skills?

- [x] **A. Agentforce Vibes IDE** ✅
- [x] **B. VS Code** ✅
- [x] **C. Cursor** ✅
- [x] **D. Windsurf** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The unit lists all four as examples of IDEs. Developers can stay in their preferred tool.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | C |
| 3 | B |
| 4 | A, B, C |
| 5 | B |
| 6 | B |
| 7 | A |
| 8 | C |
| 9 | A |
| 10 | A, B, C, D |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Speak the Language](https://trailhead.salesforce.com/content/learn/modules/salesforce-headless-360-quick-look/speak-the-language-of-headless-360)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Introduction to AIforce**](../README.md) · [⬅️ Previous **1️⃣ Discover What Headless Means for Your Organization**](../01-discover-what-headless-means-for-your-organization/README.md) · [↪️ Next **3️⃣ Review the Challenges Headless Addresses**](../03-review-the-challenges-headless-addresses/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
