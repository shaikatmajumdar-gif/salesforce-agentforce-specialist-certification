# Build Your Storefront

> [!NOTE]
>
> Section 2 of 5 · Module [Actionable Headless Use Cases](https://trailhead.salesforce.com/content/learn/modules/headless-360-use-cases-in-action) · original page: [Build Your Storefront](https://trailhead.salesforce.com/content/learn/modules/headless-360-use-cases-in-action/build-your-storefront)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains why general-purpose AI coding tools struggle with B2C Commerce development and how the Agentic B2C Developer Toolkit fixes that. The toolkit has four components: the Command Line Interface (CLI), Agent Skills, the Model Context Protocol (MCP) Server, and the Visual Studio (VS) Code Extension. Together they let a coding agent generate accurate B2C Commerce code, deploy it, and diagnose problems, while the developer reviews and approves the work. The unit also shows how developers, operators, and merchandisers use the toolkit in different scenarios.

---
---

[↩️ Back to **Actionable Headless Use Cases**](../README.md) · [⬅️ Previous **1️⃣ Sell Smarter with Headless**](../01-sell-smarter-with-headless/README.md) · [↪️ Next **3️⃣ Connect Care Across Healthcare Systems**](../03-connect-care-across-healthcare-systems/README.md)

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

### 1. The problem with general-purpose AI coding tools

- General-purpose AI coding assistants understand programming languages but don't always understand the B2C Commerce platform.
- The code they generate can look correct but use the wrong APIs, miss platform-specific patterns, or ignore best practices.
- The result is extra reviews, debugging, and rewrites, so time is lost instead of saved.
- The Agentic B2C Developer Toolkit gives coding agents the B2C Commerce knowledge they need, which reduces rework.

### 2. The four toolkit components

- The toolkit is one unified toolchain. It works across every B2C storefront and every layer of the stack: frontend, backend, and operations.
- CLI: the foundation of the toolkit. It gives a consistent set of commands to deploy cartridges, run jobs, and manage sandboxes from the terminal. It replaces outdated scripts that break.
- Agent Skills: preconfigured playbooks that teach coding agents how B2C Commerce works and which CLI commands to run. They work with Claude Code, Cursor, Codex, GitHub Copilot, Agentforce Vibes, and Windsurf.
- MCP Server: a focused set of MCP tools that complement the CLI for agent-driven workflows. It lets the agent act in the B2C Commerce environment, for example by deploying code, debugging it live, and inspecting what is happening.
- VS Code Extension: keeps the developer in one place. They can review, debug, and approve the agent's code without switching between the IDE, Business Manager, and the terminal.
- Each component works independently, but the real advantage comes when they work together.

### 3. How the components work together

- Agent Skills tell the agent how B2C Commerce works.
- The MCP Server gives the agent the tools to act.
- The CLI deploys and records the result.
- The VS Code Extension is where the developer reviews, adjusts, and approves.
- Example: to build a new Storefront Next storefront, the developer describes what they need. The agent uses Agent Skills to understand the relevant APIs and writes the Storefront Next code. It then uses the MCP Server and CLI to deploy bundles to a Managed Runtime environment for testing. The developer reviews in VS Code, debugs, and approves.
- The result is a full development loop where the agent does the challenging tasks and the developer stays in control.

### 4. The toolkit in action by role

- Operators triaging production issues: when order failures hit production, an agent connected to the MCP Server can query the right APIs, surface diagnostics, and identify the root cause without manual log digging or navigating Business Manager. The CLI handles remediation, such as redeploying a cartridge, rolling back a job, or triggering a pipeline fix with a single command.
- Developers investigating site problems: with Agent Skills, a developer can ask the agent to run a bot investigation or performance diagnostic from the terminal or IDE. They don't need to switch between monitoring tools.
- Merchandisers getting site analytics: they can request reporting from a connected AI assistant, such as promotion summaries and top-selling product reports. They don't need to pull reports manually from Business Manager.
- All scenarios use the same toolkit, viewed through a different role.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentic B2C Developer Toolkit | A unified toolchain of CLI, Agent Skills, MCP Server, and VS Code Extension that lets coding agents build, deploy, and operate B2C Commerce. |
| Command Line Interface (CLI) | The foundation of the toolkit. It provides consistent commands to deploy cartridges, run jobs, and manage sandboxes from the terminal. |
| Agent Skills | Preconfigured playbooks that teach coding agents how B2C Commerce works and which CLI commands to run. |
| Model Context Protocol (MCP) Server | A focused set of MCP tools that lets a coding agent act in the B2C Commerce environment: deploy code, debug live, and inspect behavior. |
| Visual Studio (VS) Code Extension | An extension that keeps developers in their IDE to review, debug, and approve agent-generated code. |
| Storefront Next | A modern storefront approach for B2C Commerce. The unit's example has an agent build one and deploy bundles to Managed Runtime. |
| Managed Runtime | The environment where the agent deploys storefront bundles for testing in the example. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain why general-purpose AI coding tools cause rework on B2C Commerce.
- [ ] Name the four toolkit components and what each does.
- [ ] State the division of roles: Skills = knowledge, MCP Server = action, CLI = deploy and record, VS Code = review and approve.
- [ ] Describe the Storefront Next example from prompt to deployment to Managed Runtime.
- [ ] Give one use case each for operators, developers, and merchandisers.
- [ ] List the coding tools that Agent Skills work with.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

A developer is using a coding agent to build a new feature. The agent suggests code but needs a way to actually deploy it to a sandbox and inspect the logs without the developer leaving their IDE. Which component of the toolkit provides these agent-driven action capabilities?

- [x] **A. Model Context Protocol Server** ✅
- [ ] B. Business Manager UI
- [ ] C. Trailhead Academy
- [ ] D. Cartridge Metadata Files

**Answer:** A

> [!TIP]
>
> **Why:** The MCP Server gives the coding agent tools to act in the B2C Commerce environment, such as deploying code, debugging live, and inspecting what's happening. Business Manager UI would force the developer out of the IDE. Trailhead Academy and cartridge metadata files are not toolkit components.

### Question 2

A developer needs to quickly add a Quick Reorder feature to a headless storefront. They use a coding agent to handle the high-effort tasks while they debug and approve. How does the agent know which B2C Commerce logic and commands to apply for this specific task?

- [ ] A. It scrapes the Salesforce Business Manager UI in real time to find the settings.
- [ ] B. It requires the developer to manually input every line of platform documentation.
- [ ] C. It only uses public GitHub repositories to learn about the project.
- [x] **D. It uses Agent Skills, which are preconfigured playbooks that teach the agent platform rules.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Agent Skills are preconfigured playbooks that teach agents how B2C Commerce works and which CLI commands to run. The other options describe approaches the toolkit is designed to avoid.

### Question 3

Why do general-purpose AI coding tools often produce rework for B2C Commerce development?

- [ ] A. They can't generate code in any programming language.
- [x] **B. They understand programming languages but don't always understand the B2C Commerce platform.** ✅
- [ ] C. They can only run inside Business Manager.
- [ ] D. They require a sandbox for every prompt.

**Answer:** B

> [!TIP]
>
> **Why:** The code can look correct but use the wrong APIs or miss platform patterns and best practices. This causes extra reviews, debugging, and rewrites.

### Question 4

Which component is the foundation of the toolkit, used to deploy cartridges, run jobs, and manage sandboxes from the terminal?

- [ ] A. VS Code Extension
- [ ] B. Agent Skills
- [x] **C. Command Line Interface (CLI)** ✅
- [ ] D. Storefront Next

**Answer:** C

> [!TIP]
>
> **Why:** The CLI is the foundation. It gives a consistent set of commands and replaces outdated scripts that break.

### Question 5

Which statements about how the toolkit components work together are correct? (Select all that apply.)

- [x] **A. Agent Skills tell the agent how B2C Commerce works.** ✅
- [x] **B. The MCP Server gives the agent tools to act.** ✅
- [x] **C. The VS Code Extension is where the developer reviews, adjusts, and approves work.** ✅
- [ ] D. The CLI is used only to review code visually.

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Skills provide knowledge, the MCP Server provides action, and VS Code is the review point. The CLI deploys and records results. It isn't a visual review tool.

### Question 6

What is the main benefit of the VS Code Extension?

- [ ] A. It replaces the need for Agent Skills.
- [x] **B. It keeps developers in one place so they can review, debug, and approve agent code without constantly switching between IDE, Business Manager, and terminal.** ✅
- [ ] C. It generates Storefront Next code on its own.
- [ ] D. It hosts the Managed Runtime environment.

**Answer:** B

> [!TIP]
>
> **Why:** The extension reduces context switching and keeps the developer in the flow of work while staying in control of the agent's output.

### Question 7

In the Storefront Next example, where does the agent deploy bundles for testing?

- [ ] A. Directly to production Business Manager
- [x] **B. A Managed Runtime environment** ✅
- [ ] C. A local spreadsheet
- [ ] D. A Trailhead Playground only

**Answer:** B

> [!TIP]
>
> **Why:** The agent uses the MCP Server and CLI to deploy bundles to a Managed Runtime environment for testing, and the developer reviews in VS Code.

### Question 8

Order failures are hitting production. Which approach does the unit describe for an operator?

- [ ] A. Manually read logs in Business Manager, then rewrite the cartridge.
- [x] **B. An agent connected to the MCP Server queries APIs and surfaces diagnostics, and the CLI handles remediation such as redeploying a cartridge or rolling back a job.** ✅
- [ ] C. Wait for a developer to write a new Agent Skill.
- [ ] D. Disable the storefront until the issue is resolved.

**Answer:** B

> [!TIP]
>
> **Why:** The MCP Server supports diagnosis from the operator's existing workspace. The CLI performs remediation with single commands.

### Question 9

A merchandiser wants a promotion summary and a top-selling products report without pulling reports manually from Business Manager. What does the unit suggest?

- [x] **A. Request the reports from a connected AI assistant that uses the toolkit.** ✅
- [ ] B. Ask a developer to write a new cartridge.
- [ ] C. Export data to a spreadsheet each week.
- [ ] D. Use the CLI to manage a sandbox.

**Answer:** A

> [!TIP]
>
> **Why:** Merchandisers can request reporting and analytics directly from a connected AI assistant and get immediate insights.

### Question 10

Which tools do Agent Skills work with, according to the unit? (Select all that apply.)

- [x] **A. Claude Code** ✅
- [x] **B. Cursor** ✅
- [x] **C. GitHub Copilot** ✅
- [x] **D. Windsurf** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** Agent Skills work with the tools teams already use, including Claude Code, Cursor, Codex, GitHub Copilot, Agentforce Vibes, and Windsurf.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | D |
| 3 | B |
| 4 | C |
| 5 | A, B, C |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | A |
| 10 | A, B, C, D |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Build Your Storefront](https://trailhead.salesforce.com/content/learn/modules/headless-360-use-cases-in-action/build-your-storefront)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Actionable Headless Use Cases**](../README.md) · [⬅️ Previous **1️⃣ Sell Smarter with Headless**](../01-sell-smarter-with-headless/README.md) · [↪️ Next **3️⃣ Connect Care Across Healthcare Systems**](../03-connect-care-across-healthcare-systems/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
