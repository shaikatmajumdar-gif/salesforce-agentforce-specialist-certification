# Bring Headless to Your Favorite AI Partner

> [!NOTE]
>
> Section 2 of 2 · Module [Agentic Sales Cycle Powered by Headless](https://trailhead.salesforce.com/content/learn/modules/agentic-sales-cycle-powered-by-headless-360) · original page: [Bring Headless to Your Favorite AI Partner](https://trailhead.salesforce.com/content/learn/modules/agentic-sales-cycle-powered-by-headless-360/bring-headless-to-your-favorite-ai-partner)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how headless Salesforce reaches users through AI partner surfaces, such as Claude, ChatGPT, Microsoft Copilot, Gemini and Slack. Instead of building a custom UI or switching tools, a rep like Jordan Kim works with Salesforce data and intelligence inside the AI tools she already uses. The unit covers three things. First, what AI partner surfaces are and why sales teams use them. Second, how security is kept in place: Model Context Protocol (MCP) acts as the secure bridge, and the partner sees only what the user is authorized to see. Third, how prebuilt skills, which are reusable prompt templates such as Daily Briefing, Deal Review, Call Prep, Lead Triage and Account Context, turn AI capabilities into concrete workflows. All of this is powered by AIforce, the Salesforce orchestration layer that brings together secure data access and prebuilt expertise.

---
---

[↩️ Back to **Agentic Sales Cycle Powered by Headless**](../README.md) · [⬅️ Previous **1️⃣ Get Started with Headless for Sales**](../01-get-started-with-headless-for-sales/README.md)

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

### 1. The gap headless leaves open

- Headless architecture decouples Salesforce data and logic from the traditional UI, so they can be reached from anywhere.
- Users like Jordan Kim don't want to build a custom interface or learn a new tool. They want Salesforce intelligence in the apps and AI tools they already use.
- AI partner surfaces fill that gap.

### 2. AI partner surfaces

- AI partner surfaces are third-party applications and AI tools where Salesforce has built ready-to-use experiences powered by headless functionality.
- Examples are Claude, ChatGPT, Microsoft Copilot, Gemini and others. These are conversational AI platforms where users already spend time.
- Instead of the user going to Salesforce, the partner brings Salesforce to the user.
- Once connected to your org, a partner becomes an extension of your workspace. You can ask about your pipeline, get deal recommendations, update records and prepare for calls without switching tabs.
- The access is powered by AIforce, the Salesforce orchestration layer that combines secure data access and prebuilt expertise.
- Sales reps in Slack get Salesforce answers without leaving Slack. Teams in ChatGPT access Salesforce data in the flow of conversation. Developers in Claude Code build tools that tap Salesforce intelligence.

### 3. Data security in partner surfaces

- Model Context Protocol (MCP) is the secure bridge between your org and AI partners.
- Authentication: only you authenticate, and your login credentials prove your identity to Salesforce.
- Permissions: the partner sees only what you're authorized to see. If you can't access a record in Salesforce, the AI partner can't either.
- Data governance: all requests flow through Salesforce permission and sharing rules, so the partner acts as a secure extension of your role.
- An AI agent in Claude can't see accounts you don't have access to. It also can't update records in a way that violates your org's validation rules.
- This is why AIforce partners are enterprise-ready: you don't give up security for convenience.

### 4. Prebuilt skills

- Skills are prebuilt, reusable prompt templates that turn abstract AI capabilities into concrete workflows.
- To get them, connect to an AI partner and install the Salesforce plugin.
- Daily Briefing: morning rundown of meetings, context, deals closing soon and unread email.
- Deal Review: health score, risks, gaps and next actions for opportunities.
- Call Prep: pre-call brief with attendees, history and critical questions.
- Lead Triage: scores and routes inbound leads.
- Account Context: a 360 view across Salesforce, email, docs and Slack.
- You can invoke a skill such as Call Prep rather than writing a long prompt. The skill knows what data to pull and how to structure it.
- You don't need to know every skill. The AI partner reviews your prompt and matches the relevant skill automatically.
- Salesforce maintains the skills and updates them when products change. They are built on Salesforce sales-process expertise and institutional knowledge.
- The surface changes, but the data and governance stay the same. Your Salesforce org remains the single source of truth.

### 5. Claude preview

- Jordan opens Claude and invokes the Daily Briefing skill. Claude returns upcoming meetings with context, deals closing soon and important unread emails.
- The full list of skills in Claude is in the Salesforce Help article Skills Reference for Salesforce in Claude: Sales (Beta).


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| AI partner surface | A third-party application or AI tool (for example Claude, ChatGPT, Microsoft Copilot or Gemini) where Salesforce has built ready-to-use experiences powered by headless functionality. |
| AIforce | The Salesforce orchestration layer that brings together secure data access and prebuilt expertise for AI partners. |
| Model Context Protocol (MCP) | The secure bridge between your Salesforce org and AI partners. |
| Skill | A prebuilt, reusable prompt template that turns AI capabilities into a concrete workflow, such as Call Prep. |
| Headless architecture | An architecture that decouples Salesforce data and logic from the traditional UI so they are accessible anywhere. |
| Daily Briefing | A skill that gives a morning rundown of meetings, context, deals closing soon and unread email. |
| Deal Review | A skill that gives the health score, risks, gaps and next actions for opportunities. |
| Call Prep | A skill that produces a pre-call brief with attendees, history and critical questions. |
| Lead Triage | A skill that scores and routes inbound leads. |
| Account Context | A skill that gives a 360 view across Salesforce, email, docs and Slack. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can define AI partner surfaces and name examples (Claude, ChatGPT, Microsoft Copilot, Gemini).
- [ ] I can explain why sales teams use them: Salesforce comes to where they already work.
- [ ] I can explain what AIforce is.
- [ ] I can describe MCP and its three trust elements: authentication, permissions and data governance.
- [ ] I know that partners respect permission and sharing rules and validation rules.
- [ ] I can describe what skills are and list Daily Briefing, Deal Review, Call Prep, Lead Triage and Account Context.
- [ ] I know that the AI partner matches skills to prompts automatically and that Salesforce maintains the skills.
- [ ] I know the Daily Briefing example with Jordan in Claude.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How does Salesforce ensure data governance when you connect it to an AI partner surface?

- [x] **A. It routes all requests through existing Salesforce permission, sharing, and validation rules so the partner acts as an extension of the user's role.** ✅
- [ ] B. It creates a separate, encrypted copy of the Salesforce database inside the third-party AI platform.
- [ ] C. It requires an administrator to manually approve every individual record request made inside the conversational AI tool.
- [ ] D. It restricts the AI partner to read-only access so users cannot update records from external surfaces.

**Answer:** A

> [!TIP]
>
> **Why:** Requests flow through Salesforce permission and sharing rules, and validation rules still apply, so the partner acts as an extension of the user's role. The source describes no separate copy of the data, no manual admin approval of each request, and no read-only restriction. The unit says agents can update records, but only in ways that respect validation rules.

### Question 2

How do prebuilt skills streamline workflows for users inside an AI Partner Surface?

- [ ] A. They automatically build custom user interfaces inside the partner tool for every new sales opportunity.
- [ ] B. They require users to memorize exact command syntax before the AI partner pulls data from Salesforce.
- [x] **C. They provide reusable prompt templates that match user prompts automatically, pull the right data, and structure it into executable workflows.** ✅
- [ ] D. They transfer ownership of Salesforce data governance to the third-party AI provider for faster processing.

**Answer:** C

> [!TIP]
>
> **Why:** Skills are reusable prompt templates. The AI partner matches your prompt to the right skill, which knows what data to pull and how to structure it. Skills don't build UIs, users don't need to memorize syntax, and governance stays with Salesforce.

### Question 3

What is the secure bridge between a Salesforce org and AI partners?

- [x] **A. Model Context Protocol (MCP)** ✅
- [ ] B. A custom Visualforce page
- [ ] C. A nightly data export
- [ ] D. Email forwarding rules

**Answer:** A

> [!TIP]
>
> **Why:** Salesforce uses Model Context Protocol (MCP) as the secure bridge between your org and AI partners. The other options are not mentioned.

### Question 4

Which are examples of AI partner surfaces named in this unit?

- [x] **A. Claude** ✅
- [x] **B. ChatGPT** ✅
- [x] **C. Microsoft Copilot** ✅
- [x] **D. Gemini** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The unit lists Claude, ChatGPT, Microsoft Copilot, Gemini and others as AI partner surfaces.

### Question 5

You can't access a particular account in Salesforce. What happens when you ask an AI partner connected to your org about it?

- [ ] A. The partner can see it because it has its own admin access.
- [x] **B. The partner can't see it either, because it sees only what you're authorized to see.** ✅
- [ ] C. The partner sees it but can't edit it.
- [ ] D. The partner asks an administrator to share the account.

**Answer:** B

> [!TIP]
>
> **Why:** The permissions model means the partner sees only what you're authorized to see. If you can't access a record, neither can the AI partner.

### Question 6

Which skill would a rep invoke to get a pre-call brief with attendees, history and critical questions?

- [ ] A. Daily Briefing
- [ ] B. Lead Triage
- [x] **C. Call Prep** ✅
- [ ] D. Deal Review

**Answer:** C

> [!TIP]
>
> **Why:** Call Prep produces the pre-call brief. Daily Briefing is a morning rundown, Lead Triage scores and routes leads, and Deal Review covers the health, risks and next actions of opportunities.

### Question 7

Which skill scores and routes inbound leads?

- [x] **A. Lead Triage** ✅
- [ ] B. Account Context
- [ ] C. Deal Review
- [ ] D. Daily Briefing

**Answer:** A

> [!TIP]
>
> **Why:** Lead Triage scores and routes inbound leads. Account Context gives a 360 view across Salesforce, email, docs and Slack.

### Question 8

What is the role of AIforce in partner surfaces?

- [ ] A. It is a replacement for the Salesforce database.
- [x] **B. It is the orchestration layer that brings together secure data access and prebuilt expertise.** ✅
- [ ] C. It is a UI builder for custom apps.
- [ ] D. It is a third-party AI model.

**Answer:** B

> [!TIP]
>
> **Why:** AIforce is the Salesforce orchestration layer that powers access to Salesforce through AI partners by combining secure data access and prebuilt expertise.

### Question 9

Do users need to know every available skill in order to benefit from them?

- [ ] A. Yes, they must name the exact skill each time.
- [x] **B. No, the AI partner reviews the prompt and matches the associated skill automatically.** ✅
- [ ] C. Yes, an admin must assign each skill per prompt.
- [ ] D. No, because skills only run on a schedule.

**Answer:** B

> [!TIP]
>
> **Why:** The AI partner reviews your prompt and automatically matches the associated skill, so you don't need to know them all.

### Question 10

Which statements about Salesforce data in partner surfaces are true?

- [x] **A. The surface changes but the data and governance stay the same.** ✅
- [x] **B. The Salesforce org remains the single source of truth.** ✅
- [ ] C. Validation rules are bypassed to speed up updates.
- [x] **D. Only you authenticate, using your own login credentials.** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** The data and governance stay constant, the org remains the single source of truth, and the user authenticates. Validation rules are not bypassed: an agent can't update records in ways that violate them.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | C |
| 3 | A |
| 4 | A, B, C, D |
| 5 | B |
| 6 | C |
| 7 | A |
| 8 | B |
| 9 | B |
| 10 | A, B, D |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Bring Headless to Your Favorite AI Partner](https://trailhead.salesforce.com/content/learn/modules/agentic-sales-cycle-powered-by-headless-360/bring-headless-to-your-favorite-ai-partner)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentic Sales Cycle Powered by Headless**](../README.md) · [⬅️ Previous **1️⃣ Get Started with Headless for Sales**](../01-get-started-with-headless-for-sales/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
