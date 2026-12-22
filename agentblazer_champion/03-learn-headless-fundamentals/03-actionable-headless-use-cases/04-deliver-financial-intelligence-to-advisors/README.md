# Deliver Financial Intelligence to Advisors

> [!NOTE]
>
> Section 4 of 5 · Module [Actionable Headless Use Cases](https://trailhead.salesforce.com/content/learn/modules/headless-360-use-cases-in-action) · original page: [Deliver Financial Intelligence to Advisors](https://trailhead.salesforce.com/content/learn/modules/headless-360-use-cases-in-action/deliver-financial-intelligence-to-advisors)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how headless use cases bring Agentforce Financial Services intelligence to wealth advisors in the tools they already use (a Slack assistant, a Teams panel, or a custom portal). Salesforce-Hosted MCP Servers expose Agentforce Financial Services data and actions as API endpoints. Tools are organized into journey-level recipes for five advisor journeys: Run My Day, Meeting Prep, Live Meeting, Post-Meeting Follow-Up and Client 360. The MuleSoft MCP Bridge and the Tableau MCP extend the same advisor surface to external systems and analytics. The result is less time gathering data and more time on client conversations.

---
---

[↩️ Back to **Actionable Headless Use Cases**](../README.md) · [⬅️ Previous **3️⃣ Connect Care Across Healthcare Systems**](../03-connect-care-across-healthcare-systems/README.md) · [↪️ Next **5️⃣ Set Up Field Service Headlessly**](../05-set-up-field-service-headlessly/README.md)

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

### 1. The advisor problem

- A wealth advisor manages multiple client households and spends the day preparing for meetings, reviewing client information, capturing notes, coordinating with colleagues and following up.
- Account balances, life events, meeting notes and planning documents sit in different systems, so advisors spend time searching instead of preparing.
- Hard-to-reach information delays follow-up tasks and leaves CRM records incomplete.
- Headless use cases let advisors work with client information without switching between applications.

### 2. Bringing intelligence to the advisor's surface

- In a headless setup, advisors don't log into Agentforce Financial Services. Salesforce-Hosted MCP Servers deliver insights to the tools they already use.
- An advisor tool can pull a consolidated view of a client's financial accounts and surface milestones such as a new dependent, a home purchase or an upcoming retirement.
- It can retrieve notes and outcomes from previous interactions logged in Agentforce Financial Services. It can also pull a household-level view of assets, liabilities and financial goals.
- A Salesforce-Hosted MCP Server exposes Agentforce Financial Services data and actions as API endpoints. Tools such as a Slack assistant, a Teams panel or a custom portal call them to retrieve or update data without opening Salesforce.
- MCP tool calls are organized into journey-level recipes. A single request maps to a pre-built sequence of actions, so the advisor's tool doesn't have to stitch separate API calls together.
- Calls pass through the Einstein Trust Layer. It enforces the advisor's permissions, field-level security and financial compliance guardrails at the protocol level.

### 3. The five advisor journeys

- Run My Day: a prioritized, ranked list of meetings, overdue commitments and client alerts at the start of the day.
- Meeting Prep: a structured prep package with agenda items, talking points, open commitments from the last meeting and recent changes to the client's financial situation.
- Live Meeting: transcription and notes capture run in the background, with a real-time running summary of decisions, concerns and key moments, so the advisor can search without breaking flow.
- Post-Meeting Follow-Up: the advisor reviews a generated interaction summary and follow-up tasks. Nothing is written back to Agentforce Financial Services until the advisor confirms it.
- Client 360: a full relationship snapshot covering financial accounts, life events, portfolio performance and open action items, available in a meeting, in the field or between calls.

### 4. Connecting across systems with MuleSoft and Tableau

- Client intelligence is spread across systems, for example account data in a legacy trading system, portfolio performance in Tableau and compliance notes in a third-party system of record. Traditionally each needs separate logins and copy-paste, which adds a context-switching tax.
- The MuleSoft MCP Bridge turns existing managed APIs, such as those for legacy trading systems, into agent-ready tools. Agents can pull outside data or execute trades with no code changes required.
- The Tableau MCP exposes Tableau's governed semantic layer and analytical engine, so agents can pull trusted portfolio performance analytics.
- The advisor's tool orchestrates it all: one surface, multiple sources, no toggling.
- Because it runs through governed MCP endpoints, every call is secure, auditable and compliant, which meets financial services regulatory requirements.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Headless | A setup where users get Salesforce data and actions in their own tools through APIs and MCP, instead of logging into the Salesforce UI. |
| Salesforce-Hosted MCP Server | A server that exposes Agentforce Financial Services data and actions as API endpoints that advisor tools can call. |
| MCP tool | A callable capability exposed over the Model Context Protocol that an agent or tool can use to retrieve or update data. |
| Journey-level recipe | A pre-built sequence of MCP tool calls that maps one request to a coherent output for an advisor journey. |
| Einstein Trust Layer | The layer that MCP tool calls pass through, enforcing permissions, field-level security and compliance guardrails. |
| Run My Day | A journey that returns a ranked list of meetings, overdue commitments and client alerts. |
| Meeting Prep | A journey that returns a structured prep package for a client call. |
| Live Meeting | A journey that runs background transcription and notes capture, with a real-time running summary. |
| Post-Meeting Follow-Up | A journey in which the advisor reviews a generated summary and tasks. Nothing is saved until confirmed. |
| Client 360 | A journey that returns a full relationship snapshot: accounts, life events, portfolio performance and open action items. |
| MuleSoft MCP Bridge | Transforms existing managed APIs, such as legacy trading system APIs, into agent-ready tools with no code changes. |
| Tableau MCP | Exposes Tableau's governed semantic layer and analytical engine so agents can pull trusted portfolio performance analytics. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain what a Salesforce-Hosted MCP Server exposes and who calls it.
- [ ] Name the five advisor journeys and what each returns.
- [ ] Describe what journey-level recipes are and why they help.
- [ ] State the role of the Einstein Trust Layer in MCP calls.
- [ ] Remember that nothing is saved in Post-Meeting Follow-Up until the advisor confirms.
- [ ] Distinguish the MuleSoft MCP Bridge (legacy and external APIs, trades) from the Tableau MCP (governed analytics).
- [ ] Summarize the benefit: one surface, multiple sources, no toggling, secure and auditable.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

A financial advisor's proprietary tool needs to show a client’s consolidated financial accounts and recent life events before a meeting—without the advisor logging in to Agentforce Financial Services. Which headless capability makes this possible?

- [ ] A. A scheduled Salesforce report emailed to the advisor each morning
- [ ] B. An embedded Salesforce Lightning component inside the advisor tool
- [ ] C. A manual data export from Agentforce Financial Services refreshed weekly
- [x] **D. Agentforce Financial Services MCP tools exposed as API endpoints the advisor’s tool can call in real time** ✅

**Answer:** D

> [!TIP]
>
> **Why:** A Salesforce-Hosted MCP Server exposes Agentforce Financial Services data and actions as API endpoints, so the advisor's own tool can call them in real time. Scheduled reports and weekly exports are stale and manual. A Lightning component embeds Salesforce UI rather than delivering headless, real-time intelligence.

### Question 2

A wealth advisor is preparing for a client meeting. In the past, they had to log into three systems to review account balances, life events, and recent meeting notes. Now, all of that information is waiting for them in their own dashboard before they even start their day. What is the main benefit of using Agentforce Financial Services MCP tools in this scenario?

- [ ] A. It replaces the need for client meetings entirely.
- [x] **B. It surfaces live intelligence directly in the advisor's workflow, so they don’t have to search for data across multiple apps.** ✅
- [ ] C. It automatically executes trades without the advisor's approval.
- [ ] D. It requires the client to log into Salesforce to verify their data.

**Answer:** B

> [!TIP]
>
> **Why:** The benefit is that intelligence appears in the advisor's own workflow, which removes the manual search across systems. The tools don't replace meetings, don't trade without approval, and don't require client logins.

### Question 3

Which component exposes Agentforce Financial Services data and actions as API endpoints for tools like a Slack assistant or Teams panel?

- [ ] A. Tableau MCP
- [x] **B. Salesforce-Hosted MCP Server** ✅
- [ ] C. MuleSoft MCP Bridge
- [ ] D. A weekly data export

**Answer:** B

> [!TIP]
>
> **Why:** The Salesforce-Hosted MCP Server exposes Agentforce Financial Services data and actions as endpoints. Tableau MCP and the MuleSoft MCP Bridge connect analytics and external systems.

### Question 4

What are journey-level recipes?

- [ ] A. Page layouts for advisor records
- [x] **B. Pre-built sequences of MCP tool calls that a single request maps to** ✅
- [ ] C. Reports scheduled for each advisor
- [ ] D. Permission sets for compliance teams

**Answer:** B

> [!TIP]
>
> **Why:** MCP tool calls are organized into journey-level recipes, so one request triggers a pre-built sequence of actions. The advisor's tool doesn't have to stitch separate API calls together.

### Question 5

How are advisor permissions, field-level security and compliance guardrails enforced when MCP tools are called?

- [ ] A. The advisor re-enters credentials for each call
- [x] **B. Calls pass through the Einstein Trust Layer, which enforces them at the protocol level** ✅
- [ ] C. Each advisor tool must code its own checks
- [ ] D. They aren't enforced for headless access

**Answer:** B

> [!TIP]
>
> **Why:** The tools pass through the Einstein Trust Layer, which automatically enforces the advisor's permissions, field-level security and compliance guardrails at the protocol level.

### Question 6

Which journey returns a ranked list of meetings, overdue commitments and client alerts?

- [x] **A. Run My Day** ✅
- [ ] B. Live Meeting
- [ ] C. Client 360
- [ ] D. Post-Meeting Follow-Up

**Answer:** A

> [!TIP]
>
> **Why:** Run My Day gives the advisor a prioritized view of what needs attention at the start of the day. Client 360 is a relationship snapshot, and the other two cover the meeting and what follows it.

### Question 7

In the Post-Meeting Follow-Up journey, when is information written back to Agentforce Financial Services?

- [ ] A. Immediately as the meeting ends
- [x] **B. Only after the advisor reviews the generated summary and tasks and confirms** ✅
- [ ] C. Automatically every night
- [ ] D. Only after the client approves

**Answer:** B

> [!TIP]
>
> **Why:** The advisor reviews the generated interaction summary and follow-up tasks first. Nothing saves until the advisor confirms.

### Question 8

An advisor needs account data from a legacy trading system, and wants to execute trades from the advisor tool without code changes to the existing managed APIs. Which capability fits?

- [x] **A. MuleSoft MCP Bridge** ✅
- [ ] B. Tableau MCP
- [ ] C. Run My Day journey
- [ ] D. A manual CSV import

**Answer:** A

> [!TIP]
>
> **Why:** The MuleSoft MCP Bridge transforms existing managed APIs, such as those for legacy trading systems, into agent-ready tools. Agents can then pull outside data or execute trades with no code changes. Tableau MCP is for governed analytics.

### Question 9

Which statements about the Tableau MCP are true? (Select all that apply.)

- [x] **A. It exposes Tableau's governed semantic layer and analytical engine** ✅
- [x] **B. It lets agents pull trusted portfolio performance analytics into the advisor surface** ✅
- [ ] C. It replaces the Einstein Trust Layer
- [ ] D. It requires advisors to log into Tableau separately

**Answer:** A, B

> [!TIP]
>
> **Why:** Tableau MCP exposes the governed semantic layer and analytical engine, so portfolio performance analytics appear on the same advisor surface. It doesn't replace the Trust Layer, and it avoids separate logins.

### Question 10

Which journey covers background transcription and notes capture with a real-time running summary?

- [ ] A. Meeting Prep
- [x] **B. Live Meeting** ✅
- [ ] C. Client 360
- [ ] D. Run My Day

**Answer:** B

> [!TIP]
>
> **Why:** Live Meeting lets the advisor start transcription and notes capture in the background and see decisions, concerns and key moments summarized in real time. Meeting Prep happens before the call.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | B |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | A |
| 7 | B |
| 8 | A |
| 9 | A, B |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Deliver Financial Intelligence to Advisors](https://trailhead.salesforce.com/content/learn/modules/headless-360-use-cases-in-action/deliver-financial-intelligence-to-advisors)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Actionable Headless Use Cases**](../README.md) · [⬅️ Previous **3️⃣ Connect Care Across Healthcare Systems**](../03-connect-care-across-healthcare-systems/README.md) · [↪️ Next **5️⃣ Set Up Field Service Headlessly**](../05-set-up-field-service-headlessly/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
