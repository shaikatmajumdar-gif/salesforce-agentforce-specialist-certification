# Actionable Headless Use Cases

> [!NOTE]
>
> Study guide for the Trailhead module [Actionable Headless Use Cases](https://trailhead.salesforce.com/content/learn/modules/headless-360-use-cases-in-action) · 5 sections · 47 quiz questions · ~50 mins · +500 Points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Learn Headless Fundamentals**](../README.md) · [⬅️ Previous **2️⃣ Secure and Trusted Headless Foundation**](../02-secure-and-trusted-headless-foundation/README.md) · [↪️ Next **4️⃣ Sales Cloud in Claude: Quick Look**](../04-sales-cloud-in-claude-quick-look/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Sell Smarter with Headless](01-sell-smarter-with-headless/README.md) · 9 questions
   - This unit shows how Salesforce data reaches sellers without them opening a browser. Using a headless approach, an AI assistant such as Slackbot can answer deal questions and take actions by calling Salesforce through APIs and Model Context Protocol (MCP) endpoints. Two MCP Servers work together: the Slack MCP Server supplies conversational context, and the Salesforce-Hosted MCP Server exposes Agentforce Sales data and logic through tools such as Opportunity Summary, Account Health, Activity Logging and Pipeline Summary. Momentum, built on Einstein Activity Capture and Einstein Conversation Insights, grounds the answers in real seller activity. The unit assumes you have completed Introduction to Salesforce Headless 360.
2. [2️⃣ Build Your Storefront](02-build-your-storefront/README.md) · 10 questions
   - This unit explains why general-purpose AI coding tools struggle with B2C Commerce development and how the Agentic B2C Developer Toolkit fixes that. The toolkit has four components: the Command Line Interface (CLI), Agent Skills, the Model Context Protocol (MCP) Server, and the Visual Studio (VS) Code Extension. Together they let a coding agent generate accurate B2C Commerce code, deploy it, and diagnose problems, while the developer reviews and approves the work. The unit also shows how developers, operators, and merchandisers use the toolkit in different scenarios.
3. [3️⃣ Connect Care Across Healthcare Systems](03-connect-care-across-healthcare-systems/README.md) · 9 questions
   - This unit explains how headless capabilities let Agentforce Health act as a unified, governed back-end intelligence layer for care coordination. Instead of care teams, home health aides and patients toggling between disconnected tablets, EHR portals and scheduling tools (the "toggle tax"), any authorized app or AI agent can reach the same patient data, care plans, coverage and provider information through standard APIs and Salesforce-Hosted MCP Servers. You learn the roles of Data 360 and Agentforce Health, the purpose-built Agentforce Health MCP tools, and how the Headless Experience Layer (HXL) lets you define a UI widget once and render it on many surfaces. The unit takes about 10 minutes.
4. [4️⃣ Deliver Financial Intelligence to Advisors](04-deliver-financial-intelligence-to-advisors/README.md) · 10 questions
   - This unit explains how headless use cases bring Agentforce Financial Services intelligence to wealth advisors in the tools they already use (a Slack assistant, a Teams panel, or a custom portal). Salesforce-Hosted MCP Servers expose Agentforce Financial Services data and actions as API endpoints. Tools are organized into journey-level recipes for five advisor journeys: Run My Day, Meeting Prep, Live Meeting, Post-Meeting Follow-Up and Client 360. The MuleSoft MCP Bridge and the Tableau MCP extend the same advisor surface to external systems and analytics. The result is less time gathering data and more time on client conversations.
5. [5️⃣ Set Up Field Service Headlessly](05-set-up-field-service-headlessly/README.md) · 9 questions
   - This unit explains how headless Agentforce Field Service and Operations setup lets you go from a conversation with an AI assistant to a configured org without using setup menus. You learn the three tiers of headless skills (Orchestration, Configuration and Feature), how the design conversation starts from your company website URL and ends in an implementation plan, how Slack renders that plan as live list views, and what the approved plan builds on desktop and mobile. The same skills also work in tools such as Gemini, Claude and Slackbot.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Sell Smarter with Headless

- [ ] I can explain what headless means for sellers: Salesforce works invisibly via APIs and MCP endpoints.
- [ ] I can describe the difference between the Slack MCP Server (context) and the Salesforce-Hosted MCP Server (data and logic).
- [ ] I can name the four Agentforce Sales MCP tools and what each does.
- [ ] I can say which tool to use for open cases and renewal signals (Account Health).
- [ ] I can explain how Momentum, Einstein Activity Capture and Einstein Conversation Insights ground the agent.
- [ ] I can distinguish Email and Calendar Sync from Call Intelligence.
- [ ] I know that calls run through Salesforce trusted business logic and data guardrails.

### Build Your Storefront

- [ ] Explain why general-purpose AI coding tools cause rework on B2C Commerce.
- [ ] Name the four toolkit components and what each does.
- [ ] State the division of roles: Skills = knowledge, MCP Server = action, CLI = deploy and record, VS Code = review and approve.
- [ ] Describe the Storefront Next example from prompt to deployment to Managed Runtime.
- [ ] Give one use case each for operators, developers, and merchandisers.
- [ ] List the coding tools that Agent Skills work with.

### Connect Care Across Healthcare Systems

- [ ] I can describe the toggle tax and its effect on admins, aides and patients.
- [ ] I can explain that Data 360 is the System of Context and Agentforce Health is the System of Record.
- [ ] I can explain how Salesforce-Hosted MCP Servers provide permissions, sharing rules and audit trails.
- [ ] I can list the five Agentforce Health MCP tool use cases and what each does.
- [ ] I can explain what HXL does and why it avoids rewriting UI for each device.
- [ ] I can explain why a less visible Salesforce lets its intelligence reach more places.

### Deliver Financial Intelligence to Advisors

- [ ] Explain what a Salesforce-Hosted MCP Server exposes and who calls it.
- [ ] Name the five advisor journeys and what each returns.
- [ ] Describe what journey-level recipes are and why they help.
- [ ] State the role of the Einstein Trust Layer in MCP calls.
- [ ] Remember that nothing is saved in Post-Meeting Follow-Up until the advisor confirms.
- [ ] Distinguish the MuleSoft MCP Bridge (legacy and external APIs, trades) from the Tableau MCP (governed analytics).
- [ ] Summarize the benefit: one surface, multiple sources, no toggling, secure and auditable.

### Set Up Field Service Headlessly

- [ ] Explain how headless skills turn a conversation into a configured Field Service org.
- [ ] Name the three skill tiers (Orchestration, Configuration, Feature) and what each does.
- [ ] List what Foundational Setup and Mobile App Configuration build.
- [ ] Recall that the design conversation starts with the company website URL.
- [ ] List what the implementation plan includes and that nothing is final until you approve it.
- [ ] Describe how Slack renders the plan as live list views and that the skills also work in Gemini and Claude.
- [ ] Describe what technicians see on mobile after go-live.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Actionable Headless Use Cases](https://trailhead.salesforce.com/content/learn/modules/headless-360-use-cases-in-action)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Learn Headless Fundamentals**](../README.md) · [⬅️ Previous **2️⃣ Secure and Trusted Headless Foundation**](../02-secure-and-trusted-headless-foundation/README.md) · [↪️ Next **4️⃣ Sales Cloud in Claude: Quick Look**](../04-sales-cloud-in-claude-quick-look/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
