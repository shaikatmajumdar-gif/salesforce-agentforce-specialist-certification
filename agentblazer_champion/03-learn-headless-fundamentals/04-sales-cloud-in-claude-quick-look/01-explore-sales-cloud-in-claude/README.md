# Explore Sales Cloud in Claude

> [!NOTE]
>
> Section 1 of 1 · Module [Sales Cloud in Claude: Quick Look](https://trailhead.salesforce.com/content/learn/modules/salesforce-in-claude-quick-look) · original page: [Explore Sales Cloud in Claude](https://trailhead.salesforce.com/content/learn/modules/salesforce-in-claude-quick-look/explore-salesforce-cowork)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Sales Cloud in Claude, the Salesforce sales experience built on Claude Cowork, an agentic workspace in the Claude desktop app. It explains how the Headless 360 for Sales plugin and the Headless 360 Model Context Protocol (MCP) server connect Claude to live Salesforce CRM data and to Gmail, Google Calendar, Google Drive and Slack, all under your existing user permissions. It covers the four stable MCP tools (Discover, Describe, Dispatch, Dispatch Read Only) and the five prebuilt seller skills (account-tiering, pipeline-review, call-prep, call-follow-up, account-plan). It also covers the human-in-the-loop pattern, where Claude drafts work and you review and confirm it before it syncs to Salesforce. The unit takes about 10 minutes.

---
---

[↩️ Back to **Sales Cloud in Claude: Quick Look**](../README.md)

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

### 1. Claude Cowork and where Sales Cloud in Claude fits

- Claude Cowork is an agentic workspace in the Claude desktop app. It can take on an entire job instead of answering one prompt at a time: it gathers information from connected tools, reasons across sources, creates a plan and completes a series of actions.
- You set the goal and stay in control while Claude handles the steps in between.
- Sales Cloud in Claude connects Claude Cowork with trusted Salesforce context. Reps can use it to research an account, review an opportunity, assess account context or build a close plan, which saves the time spent piecing together information across records and tools.
- Claude is a conversational teammate in a simple chat interface for answering questions and developing ideas.
- Claude Cowork is an agentic workspace for everyday business work. It completes multistep tasks, such as searching email, drafting reports and pulling data from files, and returns finished work.
- Claude Code is a developer-focused agent for building, debugging and maintaining software.
- Sales Cloud in Claude is the Salesforce sales experience built on these agentic capabilities, grounded in CRM context and seller workflows.

### 2. How it works: Headless 360 plugin and MCP server

- Sales Cloud in Claude uses the Headless 360 for Sales plugin, powered by the Headless 360 Model Context Protocol (MCP) server. The server gives you and your AI agents secure, real-time access to the Salesforce data ecosystem.
- Once configured, the plugin bridges Claude Cowork with Salesforce CRM, Gmail, Google Calendar, Google Drive and Slack.
- You authorize each workspace first to activate the integration. Prebuilt skills are packaged prompts that automatically know what data to pull and what actions to take. They call on Gmail, Google Calendar or Google Drive.
- Opening Claude Cowork automatically loads the plugin. You don't need to open Salesforce in a separate tab, because the MCP server brings Salesforce to where your work is happening.
- Data flows through your existing user permissions, so Claude reasons over live CRM context without extra logins.
- The MCP server connects probabilistic AI with deterministic truth. It grounds the model's reasoning in live customer data, metadata, workflows, business logic and permissions.
- To stay fast, the server presents four stable tools instead of exposing thousands of individual CRM features.

### 3. The four MCP tools

- Discover: runs a semantic search across a vector index of skills to find the correct candidate action.
- Describe: inspects the technical contract, parameters and ordered steps of a skill.
- Dispatch: invokes the skill, routes to the endpoint and enforces user access guards.
- Dispatch Read Only: processes read-only actions safely.

### 4. Five prebuilt seller skills

- account-tiering: reviews accounts, opportunities, synced call transcripts and emails to tier your book automatically. It replaces manually cross-referencing records against your ideal customer profile (ICP) and gives an instant snapshot of high-value opportunities.
- pipeline-review: gives a clean, stage-by-stage visual of coverage, aging and at-risk deals in one workspace. It surfaces hidden gaps and replaces moving between individual records and pipeline views.
- call-prep: gives you an automated brief before each meeting. It rolls up attendee roles, stakeholder sentiment, account history and suggested discovery questions.
- call-follow-up: turns call transcripts into polished, ready-to-send follow-up emails. It also drafts a structured summary for your internal Slack channels.
- account-plan: builds a complete, formal close plan grounded in live CRM records and web research. It presents a drafted artifact for you to review and confirm before it syncs to Salesforce. This is the approval-gated, human-in-the-loop control.

### 5. Value and ROI

- Sales Cloud in Claude combines Anthropic's frontier reasoning with 27 years of deterministic Salesforce logic.
- It shifts sales execution from manual tab-switching and spreadsheet searching to desktop automation. You call skills in natural language, and sellers get back selling time.
- The skills cover the revenue cycle from first prospect to closed deal, recommend data-backed next steps and execute multistep workflows in Claude Cowork.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Claude Cowork | An agentic workspace in the Claude desktop app that completes multistep jobs: it gathers information from connected tools, plans and acts, while you stay in control. |
| Sales Cloud in Claude | The Salesforce sales experience built on Claude's agentic capabilities, grounded in CRM context and seller workflows. |
| Claude Code | A developer-focused agent for building, debugging and maintaining software. |
| Headless 360 for Sales plugin | The plugin, powered by the Headless 360 MCP server, that bridges Claude Cowork with Salesforce CRM, Gmail, Google Calendar, Google Drive and Slack. |
| Headless 360 MCP server | A Model Context Protocol server that gives users and AI agents secure, real-time access to Salesforce data under existing user permissions. It grounds AI reasoning in deterministic business context. |
| Skill | A packaged prompt that automatically knows what data to pull and what actions to take. |
| Discover | MCP tool that runs a semantic search across a vector index of skills to find the right candidate action. |
| Describe | MCP tool that inspects a skill's technical contract, parameters and ordered steps. |
| Dispatch | MCP tool that invokes the skill, routes to the endpoint and enforces user access guards. |
| Dispatch Read Only | MCP tool that safely processes read-only actions. |
| Human-in-the-loop | A control pattern where Claude drafts an artifact (such as a close plan) and the user reviews and confirms it before it syncs to Salesforce. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain what Claude Cowork is and how it differs from Claude and Claude Code.
- [ ] I can describe how Sales Cloud in Claude uses the Headless 360 for Sales plugin and MCP server.
- [ ] I can list the connected surfaces: Salesforce CRM, Gmail, Google Calendar, Google Drive and Slack.
- [ ] I can name the four MCP tools and what each does.
- [ ] I can match each of the five skills to its purpose.
- [ ] I can explain how deterministic CRM context grounds AI reasoning.
- [ ] I can explain why no extra logins are needed (existing user permissions).
- [ ] I can describe the approval-gated, human-in-the-loop step in the account-plan skill.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

A sales manager finds that weekly pipeline reviews are slowed down because reps must jump between individual opportunity records and pipeline views to check deal age, track close dates, and flag stalled deals. What solution does Sales Cloud in Claude provide for this issue?

- [ ] A. It generates an Excel spreadsheet attachment to email out to the team every Friday.
- [ ] B. It sends an automated SMS alert to the prospect every time a close date changes.
- [ ] C. It automatically closes out any opportunity that has been open for more than 30 days.
- [x] **D. It presents a clean, stage-by-stage visual of coverage, deal aging, and at-risk opportunities directly within one workspace.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** The pipeline-review skill gives a stage-by-stage visual of coverage, aging and at-risk deals in one workspace. The other options describe actions the unit never mentions, and auto-closing deals would remove human control.

### Question 2

You’re prepping for a customer briefing and want to ask Claude about an account’s recent activity without switching to Salesforce. What lets this happen without extra logins?

- [ ] A. A separate Salesforce browser tab
- [x] **B. The Headless 360 MCP server, using your existing user permissions** ✅
- [ ] C. A manual data export
- [ ] D. A new Salesforce login just for Claude

**Answer:** B

> [!TIP]
>
> **Why:** The Headless 360 MCP server brings Salesforce into Claude Cowork, and data flows through your existing user permissions, so no extra logins are needed. A separate tab, a manual export and a new login are all the manual or extra-step approaches the integration avoids.

### Question 3

Which MCP tool runs a semantic search across a vector index of skills to find the correct candidate action?

- [x] **A. Discover** ✅
- [ ] B. Describe
- [ ] C. Dispatch
- [ ] D. Dispatch Read Only

**Answer:** A

> [!TIP]
>
> **Why:** Discover performs the semantic search over the skills vector index. Describe inspects a skill's contract, and the Dispatch tools invoke skills.

### Question 4

Which tool invokes a skill, routes to the endpoint, and enforces user access guards?

- [ ] A. Discover
- [ ] B. Describe
- [x] **C. Dispatch** ✅
- [ ] D. Dispatch Read Only

**Answer:** C

> [!TIP]
>
> **Why:** Dispatch invokes the skill and enforces user access guards. Dispatch Read Only only handles read-only actions safely.

### Question 5

Which skill produces a formal close plan grounded in live CRM records and web research, then asks you to review and confirm before it syncs to Salesforce?

- [ ] A. account-tiering
- [ ] B. call-prep
- [ ] C. call-follow-up
- [x] **D. account-plan** ✅

**Answer:** D

> [!TIP]
>
> **Why:** account-plan drafts the artifact for review and confirmation before syncing. This is the approval-gated, human-in-the-loop control.

### Question 6

Which statements correctly describe the Headless 360 MCP server? Select all that apply.

- [x] **A. It connects probabilistic AI with deterministic truth.** ✅
- [ ] B. It exposes thousands of individual CRM features directly to the workspace.
- [x] **C. It presents four stable tools to the workspace.** ✅
- [x] **D. It grounds reasoning in live customer data, metadata, workflows, business logic and permissions.** ✅

**Answer:** A, C, D

> [!TIP]
>
> **Why:** The server presents four stable tools instead of exposing thousands of CRM features, so the second option is wrong. The other three are stated in the unit.

### Question 7

Which Anthropic experience is described as an agentic workspace that completes multistep business tasks, such as searching email and drafting reports, from a goal you give it?

- [ ] A. Claude
- [x] **B. Claude Cowork** ✅
- [ ] C. Claude Code
- [ ] D. Salesforce CRM

**Answer:** B

> [!TIP]
>
> **Why:** Claude Cowork is the agentic workspace. Claude is a chat teammate, and Claude Code is a developer agent.

### Question 8

Before a customer meeting, you want a brief with attendee roles, stakeholder sentiment, account history and suggested discovery questions. Which skill do you use?

- [ ] A. pipeline-review
- [x] **B. call-prep** ✅
- [ ] C. account-plan
- [ ] D. call-follow-up

**Answer:** B

> [!TIP]
>
> **Why:** call-prep rolls up that context into an automated brief. call-follow-up works after the call.

### Question 9

After a call, which skill turns the transcript into a ready-to-send follow-up email and drafts a structured summary for internal Slack channels?

- [x] **A. call-follow-up** ✅
- [ ] B. account-tiering
- [ ] C. call-prep
- [ ] D. pipeline-review

**Answer:** A

> [!TIP]
>
> **Why:** call-follow-up handles post-call emails and Slack summaries. account-tiering tiers accounts against your ICP.

### Question 10

Which surfaces does the Headless 360 for Sales plugin bridge with Claude Cowork? Select all that apply.

- [x] **A. Salesforce CRM** ✅
- [x] **B. Slack** ✅
- [x] **C. Google Drive** ✅
- [ ] D. Microsoft Excel desktop

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit lists Salesforce CRM, Gmail, Google Calendar, Google Drive and Slack. Microsoft Excel is not listed.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | B |
| 3 | A |
| 4 | C |
| 5 | D |
| 6 | A, C, D |
| 7 | B |
| 8 | B |
| 9 | A |
| 10 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Explore Sales Cloud in Claude](https://trailhead.salesforce.com/content/learn/modules/salesforce-in-claude-quick-look/explore-salesforce-cowork)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Sales Cloud in Claude: Quick Look**](../README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
