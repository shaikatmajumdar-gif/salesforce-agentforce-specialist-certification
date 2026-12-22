# Sell Smarter with Headless

> [!NOTE]
>
> Section 1 of 5 · Module [Actionable Headless Use Cases](https://trailhead.salesforce.com/content/learn/modules/headless-360-use-cases-in-action) · original page: [Sell Smarter with Headless](https://trailhead.salesforce.com/content/learn/modules/headless-360-use-cases-in-action/sell-smarter-with-headless-360)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how Salesforce data reaches sellers without them opening a browser. Using a headless approach, an AI assistant such as Slackbot can answer deal questions and take actions by calling Salesforce through APIs and Model Context Protocol (MCP) endpoints. Two MCP Servers work together: the Slack MCP Server supplies conversational context, and the Salesforce-Hosted MCP Server exposes Agentforce Sales data and logic through tools such as Opportunity Summary, Account Health, Activity Logging and Pipeline Summary. Momentum, built on Einstein Activity Capture and Einstein Conversation Insights, grounds the answers in real seller activity. The unit assumes you have completed Introduction to Salesforce Headless 360.

---
---

[↩️ Back to **Actionable Headless Use Cases**](../README.md) · [↪️ Next **2️⃣ Build Your Storefront**](../02-build-your-storefront/README.md)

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

### 1. The problem: scattered information

- Before a customer call, a rep often switches between Salesforce, email and messaging channels to piece together the latest deal status.
- The information exists in Salesforce, but finding it takes time. The goal is to let reps ask a question in a messaging app and get the answer without leaving the conversation.

### 2. Headless functionality for sales

- Headless means Salesforce data and business logic are available anywhere, not just in the Salesforce UI.
- In a traditional setup, a rep logs in, navigates to a record and reads it. In a headless setup, Salesforce works in the background and powers AI tools, custom apps and third-party surfaces through APIs and MCP endpoints.
- Example: a rep asks Slackbot, 'What are my top deals closing this quarter?' and gets a Salesforce answer without logging in to Salesforce. Salesforce still does the work, but it is invisible.

### 3. Two MCP Servers: conversation versus data

- You need to separate where the conversation happens from where the data lives.
- The Slack MCP Server connects the AI assistant to the team's conversational data (messages, channels, canvases). This gives the agent context about what the rep is working on and who they are talking to.
- The Salesforce-Hosted MCP Server securely exposes Agentforce Sales data, workflows and business logic as API endpoints that the AI assistant can call directly, with no Salesforce UI involved.
- Flow: the assistant understands the chat context through the Slack MCP Server, then calls the Salesforce-Hosted MCP Server to get live data from Agentforce Sales. The answer comes back in the conversation.
- Each call runs through Salesforce trusted business logic and data guardrails. Neither the rep nor the assistant needs to log in to Salesforce.

### 4. Agentforce Sales MCP tools

- Opportunity Summary: pulls deal stage, amount, close date and next steps for any opportunity.
- Account Health: surfaces account status, open cases, recent activity and renewal signals.
- Activity Logging: lets a rep log a call note or update a deal stage directly from Slack, and it writes back to Salesforce in real time.
- Pipeline Summary: gives a rep or manager a snapshot of deals by stage, risk and close date without running a report.

### 5. Grounding the agent in real seller activity

- A sales agent is only as good as the data grounding it. Headless capabilities use Momentum built on Einstein Activity Capture and Einstein Conversation Insights.
- Email and Calendar Sync: automatically syncs emails and calendar events from the seller's inbox (such as Gmail or Outlook) into Salesforce with no manual logging. Each item is associated with the right opportunity or account.
- Call Intelligence: analyzes call recordings and surfaces key moments such as competitor mentions, pricing objections, next steps and action items. These insights feed directly into the opportunity record.
- Together they ensure that when a rep asks 'What did we discuss on the last call?', the answer reflects what actually happened and not just what was manually logged.

### 6. Wrap-up

- Headless capability surfaces Agentforce Sales intelligence in tools sellers already use, such as Slack, to keep them in flow.
- The Slack MCP Server provides context and Salesforce-Hosted MCP Servers provide trusted data. The result is live Salesforce-powered insight without opening a browser.
- Resources: Salesforce Developers on Salesforce Hosted MCP Servers, and the Salesforce Developer Guide on MCP Solutions for Developers.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Headless | An approach that makes Salesforce data and business logic available anywhere, through APIs and MCP endpoints, not just inside the Salesforce UI. |
| Model Context Protocol (MCP) | A protocol through which AI assistants call tools and data endpoints, such as those exposed by Salesforce and Slack. |
| Slack MCP Server | The MCP Server that gives the AI assistant conversational context: messages, channels and canvases. |
| Salesforce-Hosted MCP Server | The MCP Server that securely exposes Agentforce Sales data, workflows and business logic as API endpoints the assistant can call without the Salesforce UI. |
| Opportunity Summary | MCP tool that returns deal stage, amount, close date and next steps for an opportunity. |
| Account Health | MCP tool that returns account status, open cases, recent activity and renewal signals. |
| Activity Logging | MCP tool that lets a rep log a call note or update a deal stage from Slack, writing back to Salesforce in real time. |
| Pipeline Summary | MCP tool that gives a snapshot of deals by stage, risk and close date without running a report. |
| Momentum | The capability, built on Einstein Activity Capture and Einstein Conversation Insights, that grounds the agent in real seller activity. |
| Email and Calendar Sync | Automatically syncs emails and calendar events from Gmail or Outlook into Salesforce and associates them with the right opportunity or account. |
| Call Intelligence | Analyzes call recordings to surface competitor mentions, pricing objections, next steps and action items, feeding them into the opportunity record. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain what headless means for sellers: Salesforce works invisibly via APIs and MCP endpoints.
- [ ] I can describe the difference between the Slack MCP Server (context) and the Salesforce-Hosted MCP Server (data and logic).
- [ ] I can name the four Agentforce Sales MCP tools and what each does.
- [ ] I can say which tool to use for open cases and renewal signals (Account Health).
- [ ] I can explain how Momentum, Einstein Activity Capture and Einstein Conversation Insights ground the agent.
- [ ] I can distinguish Email and Calendar Sync from Call Intelligence.
- [ ] I know that calls run through Salesforce trusted business logic and data guardrails.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

A sales rep asks a question to an AI assistant in Slack, “What's the status of our top renewal this quarter?” The assistant returns the deal stage, renewal amount, and open case count all from Salesforce within seconds. What Salesforce capability made this response possible?

- [ ] A. A Lightning web component embedded inside the Slack message
- [ ] B. A manual data export from Salesforce synced to Slack every week
- [ ] C. A scheduled Salesforce report emailed to the rep each morning
- [x] **D. The Salesforce-Hosted MCP Server, which exposes sales data as API endpoints that the AI assistant can call in real time** ✅

**Answer:** D

> [!TIP]
>
> **Why:** The Salesforce-Hosted MCP Server exposes Agentforce Sales data as API endpoints the assistant calls live. The other options are weekly, scheduled or UI-embedded approaches that are not real-time headless access.

### Question 2

A sales rep needs to quickly check an account's open cases and renewal signals without leaving their messaging app. Which Agentforce Sales MCP tool should the AI assistant call to retrieve this data?

- [ ] A. Opportunity Summary
- [x] **B. Account Health** ✅
- [ ] C. Pipeline Summary
- [ ] D. Activity Logging

**Answer:** B

> [!TIP]
>
> **Why:** Account Health surfaces account status, open cases, recent activity and renewal signals. Opportunity Summary covers deal details, Pipeline Summary covers deals by stage, risk and close date, and Activity Logging writes updates back.

### Question 3

What role does the Slack MCP Server play?

- [ ] A. It stores opportunity records
- [x] **B. It gives the assistant conversational context such as messages, channels and canvases** ✅
- [ ] C. It analyzes call recordings
- [ ] D. It syncs Outlook calendars

**Answer:** B

> [!TIP]
>
> **Why:** The Slack MCP Server provides conversation context. Data comes from the Salesforce-Hosted MCP Server, and call analysis comes from Call Intelligence.

### Question 4

Which tool lets a rep log a call note or update a deal stage directly from Slack, writing back to Salesforce in real time?

- [x] **A. Activity Logging** ✅
- [ ] B. Pipeline Summary
- [ ] C. Account Health
- [ ] D. Opportunity Summary

**Answer:** A

> [!TIP]
>
> **Why:** Activity Logging is the write-back tool. The others are used to read deal, pipeline or account information.

### Question 5

A sales manager wants a snapshot of deals by stage, risk and close date without running a report. Which tool fits?

- [ ] A. Opportunity Summary
- [ ] B. Account Health
- [x] **C. Pipeline Summary** ✅
- [ ] D. Call Intelligence

**Answer:** C

> [!TIP]
>
> **Why:** Pipeline Summary gives deals by stage, risk and close date. Opportunity Summary focuses on one opportunity, and Call Intelligence analyzes recordings.

### Question 6

Which are true of the headless sales setup described in this unit? Select all that apply.

- [x] **A. The rep does not need to log in to Salesforce to get the answer** ✅
- [x] **B. Calls run through Salesforce trusted business logic and data guardrails** ✅
- [ ] C. The assistant reads only data that reps logged manually
- [x] **D. Salesforce powers AI tools, custom apps and third-party surfaces through APIs and MCP endpoints** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Headless means the rep gets Salesforce-powered answers without logging in, with guardrails applied. Data is not limited to manual logging because Momentum syncs email, calendar and call insights automatically.

### Question 7

Which capability analyzes call recordings and surfaces competitor mentions, pricing objections, next steps and action items?

- [ ] A. Email and Calendar Sync
- [x] **B. Call Intelligence** ✅
- [ ] C. Account Health
- [ ] D. Slack MCP Server

**Answer:** B

> [!TIP]
>
> **Why:** Call Intelligence, part of Momentum via Einstein Conversation Insights, analyzes call recordings and feeds insights into the opportunity record.

### Question 8

What does Email and Calendar Sync do?

- [ ] A. Requires reps to manually log each email
- [x] **B. Automatically syncs emails and calendar events from Gmail or Outlook into Salesforce and associates them with the right opportunity or account** ✅
- [ ] C. Replaces the Salesforce-Hosted MCP Server
- [ ] D. Generates pipeline reports

**Answer:** B

> [!TIP]
>
> **Why:** It is automatic (via Einstein Activity Capture), so the agent's answers reflect real activity without manual logging.

### Question 9

Why does the unit stress grounding the sales agent with Momentum?

- [x] **A. So the agent's answers reflect what actually happened, not just what was manually logged** ✅
- [ ] B. So reps must open Salesforce before asking questions
- [ ] C. So Slack channels are archived
- [ ] D. So MCP endpoints are disabled

**Answer:** A

> [!TIP]
>
> **Why:** A sales agent is only as good as its grounding data. Momentum captures real seller activity so answers such as 'What did we discuss on the last call?' are accurate.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | B |
| 3 | B |
| 4 | A |
| 5 | C |
| 6 | A, B, D |
| 7 | B |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Sell Smarter with Headless](https://trailhead.salesforce.com/content/learn/modules/headless-360-use-cases-in-action/sell-smarter-with-headless-360)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Actionable Headless Use Cases**](../README.md) · [↪️ Next **2️⃣ Build Your Storefront**](../02-build-your-storefront/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
