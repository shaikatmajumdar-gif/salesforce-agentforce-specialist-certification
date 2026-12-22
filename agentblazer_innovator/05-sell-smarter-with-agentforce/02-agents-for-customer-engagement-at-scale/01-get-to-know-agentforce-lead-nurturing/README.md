# Get to Know Agentforce Lead Nurturing

> [!NOTE]
>
> Section 1 of 3 · Module [Agents for Customer Engagement at Scale](https://trailhead.salesforce.com/content/learn/modules/agentforce-sdr-setup-and-customization) · original page: [Get to Know Agentforce Lead Nurturing](https://trailhead.salesforce.com/content/learn/modules/agentforce-sdr-setup-and-customization/get-to-know-agentforce-sdr)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Agentforce Lead Nurturing (the Engagement agent for sales). It explains how Agentforce engages leads, contacts, and person accounts across the customer lifecycle, describes the prebuilt building blocks (subagents, actions, instructions, prompts, prompt templates, Prompt Builder), outlines the six-step setup journey, and walks through the first step: turning on Agentforce for Sales using Salesforce Go in Setup. You complete the hands-on work in your own Agentforce Playground, which has a limited lifetime, so finish the badge before the org expires.

---
---

[↩️ Back to **Agents for Customer Engagement at Scale**](../README.md) · [↪️ Next **2️⃣ Turn On Your New Lead Nurturing Agent**](../02-turn-on-your-new-lead-nurturing-agent/README.md)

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

### 1. Engage customers with Agentforce

- Agentforce is built on the trusted Salesforce AI platform and helps sales teams scale by engaging leads, contacts, and person accounts across every channel.
- It can act as the first point of contact for inbound leads, conduct personalized outreach, answer customer questions, and book meetings on sellers' behalf.
- Beyond new business, it supports the whole lifecycle: onboarding, renewals, and reengagement of stale opportunities.
- While the agent works in the background, sellers focus on targeted accounts and relationships to close deals faster.
- Sellers can track agent activity and effectiveness through the Control Center and the dedicated Agent Analytics dashboard.

### 2. Prebuilt features for engaging leads

- Agentforce comes with prebuilt, out-of-the-box subagents, instructions, actions, and prompt templates to engage leads.
- Subagents group actions into functional jobs to be done, limiting the agent to relevant actions for the topic at hand.
- Actions are the specific tasks a subagent's agent can complete. To customize an action, include natural language instructions that guide which actions to take or what clarifying questions to ask.
- Instructions describe what an action does and when to use it in a conversation.
- A prompt is a natural language query telling the large language model (LLM) what you want. It can be a question, statement, response, or detailed set of instructions.
- A prompt template is a reusable prompt.
- Prompt Builder is the tool to create and manage prompts that integrate generative AI into workflows, particularly within CRM.

### 3. Setup journey overview

- Salesforce Go is a step-by-step coach that shows what's happening, what to do next, and how, all in one place. It makes most steps quick, with a few clicks.
- Step 1: Turn on Agentforce, the platform your agents run on. Required before you can build, customize, test, and launch agents.
- Step 2: Enable the Engagement agent. It automates outreach, helps qualify prospects, and builds pipeline, and works with Einstein Activity Capture, Salesforce Inbox, and Data 360. Enabling it makes sure those features are turned on.
- Step 3: Assign user access and permissions so the right people can create, edit, and manage the agent.
- Step 4: Set up the agent user. The agent runs as a Salesforce user, giving it secure access to data and the ability to complete tasks regular users may not have permission to do.
- Step 5: Configure a Data 360 data library so the agent has a trusted source of business information for accurate, personalized answers.
- Step 6: Build, test, and activate the agent in Sales Agent Configuration, a guided process for customizing, testing, and launching AI agents.

### 4. Turning on Agentforce with Salesforce Go

- From the App Launcher select Salesforce Go to open its home page in Setup. If already in Setup, use Quick Find to search for Salesforce Go.
- In the Search features textbox, enter and select Agentforce for Sales.
- On the Agentforce for Sales page, click Turn On in the Turn On Agentforce card, then click Turn On again to confirm.
- Salesforce then activates the features and configurations Agentforce needs behind the scenes, and you are ready to set up the Engagement agent.
- This badge requires a new custom Agentforce Playground with limited time. If it expires before you finish, you lose your work and must start over.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce | Salesforce platform for AI agents that engage leads, contacts, and person accounts across channels and the customer lifecycle. |
| Engagement agent | The Agentforce sales agent that automates outreach, helps qualify prospects, and builds pipeline. |
| Salesforce Go | A step-by-step coaching experience in Setup that guides you through what to do next and how to do it. |
| Subagent | A grouping of actions into a functional job to be done, limiting the agent to relevant actions for the topic. |
| Action | A specific task an agent can complete within a subagent; customized with natural language instructions. |
| Instructions | Natural language text describing what an action does and when to use it in a conversation. |
| Prompt | A natural language query telling the LLM what you want to do. |
| Prompt Template | A reusable prompt. |
| Prompt Builder | Tool for creating and managing prompts that integrate generative AI into workflows, particularly in CRM. |
| Agent user | The Salesforce user the agent runs as, giving it secure access to data and the ability to complete tasks. |
| Data 360 data library | A trusted source of business information that helps the agent give accurate, personalized responses. |
| Sales Agent Configuration | Guided process for building, testing, and activating the sales agent. |
| Control Center and Agent Analytics | Places where sellers track agent activity and effectiveness. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can describe how Agentforce engages leads, contacts, and person accounts across the lifecycle.
- [ ] I can define subagents, actions, instructions, prompts, prompt templates, and Prompt Builder.
- [ ] I can list the six setup steps in order.
- [ ] I can explain why the agent runs as a Salesforce user.
- [ ] I can explain the role of a Data 360 data library.
- [ ] I can turn on Agentforce for Sales via Salesforce Go.
- [ ] I know where sellers track agent performance: Control Center and Agent Analytics.
- [ ] I remember the Agentforce Playground has limited time.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which of the following can Agentforce do for a sales team?

- [ ] A. Act as first point of contact for inbound leads
- [ ] B. Conduct personalized outreach
- [ ] C. Book meetings on sellers' behalf
- [x] **D. All of the above** ✅

**Answer:** D

> [!TIP]
>
> **Why:** The unit lists all of these: first contact for inbound leads, personalized outreach, answering questions, and booking meetings.

### Question 2

What is the purpose of a subagent?

- [ ] A. To store customer data
- [x] **B. To group actions into functional jobs to be done, limiting the agent to relevant actions** ✅
- [ ] C. To replace the agent user
- [ ] D. To track analytics

**Answer:** B

> [!TIP]
>
> **Why:** Subagents group actions by job to be done so the agent uses only actions relevant to the topic at hand.

### Question 3

What is a prompt template?

- [x] **A. A reusable prompt** ✅
- [ ] B. A one-time chat message
- [ ] C. A permission set
- [ ] D. A Data 360 object

**Answer:** A

> [!TIP]
>
> **Why:** A prompt template is a reusable prompt; a prompt is the natural language query to the LLM.

### Question 4

Which tool creates and manages prompts that integrate generative AI into CRM workflows?

- [x] **A. Prompt Builder** ✅
- [ ] B. Control Center
- [ ] C. Salesforce Inbox
- [ ] D. Agent Analytics

**Answer:** A

> [!TIP]
>
> **Why:** Prompt Builder is the tool for creating and managing prompts. Control Center and Agent Analytics track agent activity.

### Question 5

Which is the first step in the setup journey?

- [ ] A. Configure a Data 360 data library
- [x] **B. Turn on Agentforce** ✅
- [ ] C. Activate the agent
- [ ] D. Assign permissions

**Answer:** B

> [!TIP]
>
> **Why:** Turning on Agentforce is first because it is required before you can build, customize, test, and launch agents.

### Question 6

Why does the agent run as a Salesforce agent user?

- [x] **A. To give it secure access to data and let it complete tasks regular users may not have permission to do** ✅
- [ ] B. To avoid using Data 360
- [ ] C. To replace Salesforce Go
- [ ] D. To make it visible in the Control Center

**Answer:** A

> [!TIP]
>
> **Why:** The agent user gives the agent secure access to data and the ability to perform tasks regular users may lack permission for.

### Question 7

Where do you build, test, and activate the agent?

- [ ] A. Prompt Builder
- [x] **B. Sales Agent Configuration** ✅
- [ ] C. Quick Find
- [ ] D. Einstein Activity Capture

**Answer:** B

> [!TIP]
>
> **Why:** Sales Agent Configuration is the guided process for customizing, testing, and launching AI agents.

### Question 8

Which are the correct steps to turn on Agentforce in Salesforce Go? (Select all that apply.)

- [x] **A. Open Salesforce Go in Setup** ✅
- [x] **B. Search for and select Agentforce for Sales** ✅
- [x] **C. Click Turn On in the Turn On Agentforce card** ✅
- [ ] D. Create an agent user first

**Answer:** A, B, C

> [!TIP]
>
> **Why:** You open Salesforce Go, search Agentforce for Sales, and click Turn On (then confirm). Creating the agent user is a later step.

### Question 9

What is the role of a Data 360 data library?

- [x] **A. Provides a trusted source of business information for accurate, personalized answers** ✅
- [ ] B. Assigns permissions
- [ ] C. Tracks agent analytics
- [ ] D. Turns on Agentforce

**Answer:** A

> [!TIP]
>
> **Why:** The data library grounds the agent in trusted business information.

### Question 10

Where can sellers track agent activity and effectiveness?

- [x] **A. Control Center and Agent Analytics dashboard** ✅
- [ ] B. Prompt Builder
- [ ] C. Quick Find
- [ ] D. Data library

**Answer:** A

> [!TIP]
>
> **Why:** The unit names Control Center and the dedicated Agent Analytics dashboard for tracking agent activity and effectiveness.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | B |
| 3 | A |
| 4 | A |
| 5 | B |
| 6 | A |
| 7 | B |
| 8 | A, B, C |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get to Know Agentforce Lead Nurturing](https://trailhead.salesforce.com/content/learn/modules/agentforce-sdr-setup-and-customization/get-to-know-agentforce-sdr)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agents for Customer Engagement at Scale**](../README.md) · [↪️ Next **2️⃣ Turn On Your New Lead Nurturing Agent**](../02-turn-on-your-new-lead-nurturing-agent/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
