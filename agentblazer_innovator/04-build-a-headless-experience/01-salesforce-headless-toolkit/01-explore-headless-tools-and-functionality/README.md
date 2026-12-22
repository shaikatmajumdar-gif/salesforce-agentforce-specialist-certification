# Explore Headless Tools and Functionality

> [!NOTE]
>
> Section 1 of 2 · Module [Salesforce Headless Toolkit](https://trailhead.salesforce.com/content/learn/modules/headless-tools-and-functionality) · original page: [Explore Headless Tools and Functionality](https://trailhead.salesforce.com/content/learn/modules/headless-tools-and-functionality/explore-headless-tools-and-functionality)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces the Salesforce headless strategy. Salesforce decouples the platform from any fixed UI or browser, so agents, models, and third-party systems can invoke every layer of it. The Salesforce Headless Toolkit makes this possible through four tools: Model Context Protocol (MCP) servers, APIs, CLI commands, and Skills. They work in IDEs and AI interfaces such as Claude, Cursor, ChatGPT, Agentforce Vibes IDE, and Slack. The unit focuses on MCP. It covers the four types of MCP servers (Salesforce-hosted standard, Salesforce-hosted product, external, and custom). It explains how hosted servers behave: disabled by default, fixed tool sets, per-user authentication, and the Salesforce security model enforced. It ends with the Salesforce Headless 360 MCP Server (Beta) and its four tools: Discover, Describe, Dispatch, and Dispatch (Read-Only).

---
---

[↩️ Back to **Salesforce Headless Toolkit**](../README.md) · [↪️ Next **2️⃣ Learn About Salesforce APIs, CLIs, and Skills**](../02-learn-about-salesforce-apis-clis-and-skills/README.md)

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

### 1. Salesforce Headless Toolkit

- The headless strategy decouples the Salesforce Platform from any fixed UI or browser. It makes every layer of the platform invokable by agents, models, and third-party systems.
- The Headless Toolkit opens Salesforce architecture, along with its security and governance infrastructure, to any third-party agent.
- Customers traditionally reach orgs, data, and metadata through browser interfaces. With headless they can use MCP servers, APIs, CLI commands, and Skills.
- The tools are used in IDEs and AI interfaces such as Claude, Cursor, ChatGPT, Salesforce's Agentforce Vibes IDE, and Slack.
- The next unit covers APIs (the flexible foundation for programmatic integration), scriptable CLIs (development and deployment from the command line), and Skills (repeatable workflows packaged into single commands you run in your AI interface).

### 2. Model Context Protocol (MCP)

- MCP is an open-source standard for connecting AI applications to external systems. It is a universal connector that lets any agent connect, call tools, query data, and take action.
- Instead of building custom API integrations for each AI tool, you configure an MCP server once in Salesforce. Any compatible client (Claude, Cursor, Agentforce Vibes) can then connect using standard OAuth-based authentication.
- Salesforce-hosted standard MCP servers bundle out-of-the-box platform capabilities. They authenticate via the Salesforce org and give external agents access to metadata, data, and functionality. Examples are the Salesforce Headless 360 MCP and the Metadata Grounding MCP Server (GA October 2026).
- Salesforce-hosted product MCP servers are product-specific and come through prebuilt integrations in hosted MCP servers. They have product-specific server URLs. Examples are Tableau Next MCP and MuleSoft MCP.
- External MCP servers are third-party servers. They need manual registration and installation, and they appear as external servers under API Catalog.
- Custom MCP servers are created and curated by administrators. They combine MCP tools from different servers for broader workflows. Grouping the tools a persona needs behind one server URL means a client needs only a single URL. Custom servers can also expose your own tools backed by Apex code, Flows, or APIs, because standard servers cannot be modified.

### 3. Salesforce-hosted MCP server behavior

- Hosted servers are preconfigured by Salesforce and provide a fixed set of tools.
- They are disabled by default. An administrator can enable them, but their tool sets cannot be modified.
- All servers enforce per-user authentication and respect the standard security model. Field-level security, object permissions, and sharing rules apply to every tool call.
- Any compatible AI client (Claude, ChatGPT, Cursor, or a custom agent) can connect to a Salesforce org and act on behalf of authorized users, within the Salesforce security perimeter and governance policies.
- Examples of hosted servers include Salesforce Headless 360 MCP Server (Beta), Data 360 MCP server, and Tableau Next MCP server.

### 4. Salesforce Headless 360 MCP Server (Beta)

- It brings the full breadth of Salesforce to any MCP-aware agent through a single connection (one endpoint) and just four tools. The tools map to how an agent moves through a request.
- Discover finds the actions your agent can take.
- Describe returns the full specification for an action.
- Dispatch runs the chosen action.
- Dispatch (Read-Only) runs read-only actions.
- The four tools keep the agent's tool surface small and stable. The set of available actions grows independently with every release, as a continuously growing library of Salesforce operations.
- At beta launch it offers dozens of operations, mostly admin Setup tasks. More will be added to cover what admins, developers, and business users do.
- Example uses: query, create, and update records; manage users and permission sets; set up named credentials.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Headless strategy | Decoupling the Salesforce Platform from any fixed UI or browser, so every layer can be invoked by agents, models, and third-party systems. |
| Salesforce Headless Toolkit | The set of tools (MCP, APIs, CLIs, Skills) that opens Salesforce architecture, security, and governance to any third-party agent. |
| Model Context Protocol (MCP) | An open-source standard for connecting AI applications to external systems, so agents can connect, call tools, query data, and take action. |
| Salesforce-hosted standard MCP server | A preconfigured Salesforce server bundling out-of-the-box platform capabilities, with a fixed tool set that admins can enable but not modify. |
| Salesforce-hosted product MCP server | A product-specific hosted MCP server with its own URL, such as Tableau Next MCP or MuleSoft MCP. |
| External MCP server | A third-party MCP server that must be manually registered and installed. It appears as an external server under API Catalog. |
| Custom MCP server | An admin-curated server combining tools from different servers, or exposing your own tools backed by Apex, Flows, or APIs, behind a single URL. |
| Headless 360 MCP Server (Beta) | A hosted MCP server that exposes Salesforce through four tools: Discover, Describe, Dispatch, and Dispatch (Read-Only). |
| Discover | Headless 360 tool that finds the actions an agent can take. |
| Describe | Headless 360 tool that returns the full specification for an action. |
| Dispatch | Headless 360 tool that runs the chosen action. |
| Dispatch (Read-Only) | Headless 360 tool that runs read-only actions. |
| Skills | Packaged repeatable workflows that run as single commands in your AI interface. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain what the headless strategy is and why it decouples Salesforce from a fixed UI.
- [ ] I can name the four headless tools: MCP, APIs, CLIs, and Skills.
- [ ] I can define MCP and explain why it is a universal connector.
- [ ] I can distinguish hosted standard, hosted product, external, and custom MCP servers.
- [ ] I know hosted servers are disabled by default, have fixed tool sets, and enforce per-user authentication and the Salesforce security model.
- [ ] I can name and describe Discover, Describe, Dispatch, and Dispatch (Read-Only).
- [ ] I know the Headless 360 MCP Server is in Beta and focuses mostly on admin Setup tasks at launch.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which of the following are the key tools that drive the headless strategy?

- [ ] A. Browser, Mobile SDK, and Lightning Components
- [ ] B. OAuth, SOAP, and REST
- [x] **C. Model Context Protocol (MCP), APIs, CLIs, and Skills** ✅
- [ ] D. Claude, Cursor, and ChatGPT

**Answer:** C

> [!TIP]
>
> **Why:** The headless strategy is driven by MCP, APIs, CLIs, and Skills. Browser, Mobile SDK, and Lightning Components are UI-oriented. OAuth, SOAP, and REST are protocols, not the toolkit. Claude, Cursor, and ChatGPT are clients or IDEs that use the tools, not the tools themselves.

### Question 2

Which statement about Salesforce-hosted MCP servers is true?

- [ ] A. They are enabled by default, and their tool sets can be freely modified.
- [x] **B. They are disabled by default, provide a fixed set of tools, and enforce per-user authentication.** ✅
- [ ] C. They bypass field-level security to give agents full data access.
- [ ] D. They only work with Salesforce Agentforce Vibes IDE.

**Answer:** B

> [!TIP]
>
> **Why:** Hosted servers are disabled by default until an admin enables them. Their tool sets are fixed, and they enforce per-user authentication. Field-level security, object permissions, and sharing rules still apply. Any compatible client (Claude, ChatGPT, Cursor, custom agents) can connect, not only Agentforce Vibes.

### Question 3

Which are the four tools exposed by the Salesforce Headless 360 MCP Server (Beta)?

- [x] **A. Discover, Describe, Dispatch, Dispatch (Read-Only)** ✅
- [ ] B. Query, Create, Update, Delete
- [ ] C. Connect, Authenticate, Execute, Report
- [ ] D. Search, Fetch, Deploy, Retrieve

**Answer:** A

> [!TIP]
>
> **Why:** The server's four tools are Discover, Describe, Dispatch, and Dispatch (Read-Only), which map to how an agent moves through a request.

### Question 4

An administrator wants to expose tools backed by their own Apex code and Flows through a single URL for a specific persona. Which type of MCP server fits?

- [ ] A. Salesforce-hosted standard MCP server
- [ ] B. Salesforce-hosted product MCP server
- [x] **C. Custom MCP server** ✅
- [ ] D. External MCP server

**Answer:** C

> [!TIP]
>
> **Why:** Custom MCP servers let admins combine tools and expose their own tools backed by Apex, Flows, or APIs. Standard hosted servers cannot be modified. Product servers are prebuilt. External servers are third-party.

### Question 5

Which of the following are true about external MCP servers?

- [x] **A. They are third-party servers.** ✅
- [x] **B. They require manual registration and installation.** ✅
- [x] **C. They appear as external servers under API Catalog.** ✅
- [ ] D. They are preconfigured and enabled by Salesforce.

**Answer:** A, B, C

> [!TIP]
>
> **Why:** External MCP servers are third-party, need manual registration and installation, and show under API Catalog. They are not preconfigured and enabled by Salesforce.

### Question 6

What is the main benefit of MCP as described in this unit?

- [ ] A. It replaces the Salesforce security model
- [x] **B. You configure a server once and any compatible client can connect using standard OAuth-based authentication** ✅
- [ ] C. It only works with Slack
- [ ] D. It removes the need for administrators

**Answer:** B

> [!TIP]
>
> **Why:** MCP is a universal connector. It avoids building custom API integrations per AI tool. Security is not replaced, and it works with many clients.

### Question 7

What does the Describe tool in the Headless 360 MCP Server do?

- [ ] A. Runs the chosen action
- [ ] B. Finds the actions the agent can take
- [x] **C. Returns the full specification for an action** ✅
- [ ] D. Runs only read-only actions

**Answer:** C

> [!TIP]
>
> **Why:** Describe returns the full specification for an action. Discover finds actions, Dispatch runs them, and Dispatch (Read-Only) runs read-only actions.

### Question 8

Why does the Headless 360 MCP Server keep the agent's tool surface small and stable?

- [ ] A. It only supports a few operations in total
- [x] **B. The set of actions can grow independently with each release, behind just four tools** ✅
- [ ] C. Admins must add each tool manually
- [ ] D. Tools are removed every release

**Answer:** B

> [!TIP]
>
> **Why:** The four tools stay constant while the library of Salesforce operations grows with every release. At beta launch it already offers dozens of operations, mostly admin Setup tasks.

### Question 9

Which of these are examples of Salesforce-hosted product MCP servers?

- [x] **A. Tableau Next MCP** ✅
- [x] **B. MuleSoft MCP** ✅
- [ ] C. A third-party server registered in API Catalog
- [ ] D. A custom server built by an admin

**Answer:** A, B

> [!TIP]
>
> **Why:** Tableau Next MCP and MuleSoft MCP are product-specific hosted servers with their own URLs. Third-party and custom servers are different categories.

### Question 10

When an external AI agent calls a tool on a Salesforce-hosted MCP server, which security controls apply?

- [ ] A. Only OAuth; data permissions are skipped
- [x] **B. Field-level security, object permissions, and sharing rules** ✅
- [ ] C. None, because the agent is trusted
- [ ] D. Only profile login hours

**Answer:** B

> [!TIP]
>
> **Why:** All servers enforce per-user authentication and the standard security model, so field-level security, object permissions, and sharing rules apply to every tool call.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | B |
| 3 | A |
| 4 | C |
| 5 | A, B, C |
| 6 | B |
| 7 | C |
| 8 | B |
| 9 | A, B |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Explore Headless Tools and Functionality](https://trailhead.salesforce.com/content/learn/modules/headless-tools-and-functionality/explore-headless-tools-and-functionality)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Salesforce Headless Toolkit**](../README.md) · [↪️ Next **2️⃣ Learn About Salesforce APIs, CLIs, and Skills**](../02-learn-about-salesforce-apis-clis-and-skills/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
