# Set Up Field Service Headlessly

> [!NOTE]
>
> Section 5 of 5 · Module [Actionable Headless Use Cases](https://trailhead.salesforce.com/content/learn/modules/headless-360-use-cases-in-action) · original page: [Set Up Field Service Headlessly](https://trailhead.salesforce.com/content/learn/modules/headless-360-use-cases-in-action/set-up-field-service-headlessly)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how headless Agentforce Field Service and Operations setup lets you go from a conversation with an AI assistant to a configured org without using setup menus. You learn the three tiers of headless skills (Orchestration, Configuration and Feature), how the design conversation starts from your company website URL and ends in an implementation plan, how Slack renders that plan as live list views, and what the approved plan builds on desktop and mobile. The same skills also work in tools such as Gemini, Claude and Slackbot.

---
---

[↩️ Back to **Actionable Headless Use Cases**](../README.md) · [⬅️ Previous **4️⃣ Deliver Financial Intelligence to Advisors**](../04-deliver-financial-intelligence-to-advisors/README.md)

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

### 1. Why Field Service setup is hard

- Configuring Agentforce Field Service and Operations from scratch takes real effort: you map service territories, define work types, build scheduling policies and configure the skills technicians need to be dispatched to the right job.
- Adding a new service line means revisiting every dependency, so more configuration decisions mean more time in setup menus and a longer wait before a technician opens the mobile app.
- The gap is between information you already have (such as your company website describing what you do, who you serve and how you operate) and a configured Field Service org.

### 2. What headless Field Service setup is

- Headless setup takes you from a conversation to a configured org without using a single setup menu.
- It is powered by a suite of headless skills: purpose-built capabilities that guide you through configuring a Field Service org by chatting with an AI assistant.
- You describe your business, the AI asks follow-up questions, builds an understanding of your operations and produces a structured implementation plan. You review, refine and approve it, and the app is configured on desktop and mobile.
- The same skills work in tools such as Gemini, Claude and Slackbot. You need a supported AI assistant and access to the skills, not one specific tool.

### 3. The tiered skills architecture

- Orchestration Skills: where the process begins. They gather initial grounding data from your company site and formulate recommendations for your setup.
- Configuration Skills: once the plan is approved, they handle the core infrastructure.
- Feature Skills: the granular build layer, which executes the specific setup in two areas.
- Foundational Setup (Feature Skills) creates service territories, operating hours, work types, skill requirements and scheduling policies.
- Mobile App Configuration (Feature Skills) sets up the technician's mobile experience, including custom branding, pre-work briefs and data capture flows such as voice-to-form.
- Together the skill layers give you a customized Field Service org in one conversation.

### 4. The design conversation and implementation plan

- The setup starts with a single input: your company's website URL.
- The Orchestration Skills read your site and identify context such as what you do, what kinds of service you provide and how operations are structured, then use it to start a discovery conversation.
- The assistant asks focused follow-up questions to fill gaps, such as territory structure, technician skill requirements and scheduling priorities.
- The resulting implementation plan covers work types matched to your service lines, proposed service territories and operating hours, scheduling policies tailored to your business rules, and the technician skills and service resources your org needs.
- Nothing in the plan is final until you say so: you review each section, push back and ask the assistant to refine.

### 5. Rendering in Slack

- In Slack, dynamic UI components render directly in the conversation: proposed territories, work types and scheduling policies appear as live list views alongside the assistant's response.
- You can scan, compare and act on structured data without leaving the conversation.
- The headless skills drive the logic and Slack handles the rendering, so the experience feels like a product rather than a chatbot exchange.
- Because the same skills run in Gemini and Claude, the team is not locked into one tool and can use the AI assistant they already work in.

### 6. Going live on desktop and mobile

- Once you approve the plan, the skills configure your org. You skip manual follow-up steps and do not switch between setup menus; the configuration you approved is the one that is built.
- The result is a field service environment ready from day one on desktop and mobile.
- On mobile, technicians find custom branding already applied and sample service appointments pre-loaded.
- A pre-work brief surfaces job context before arriving on site, work plans guide multi-step jobs, and data capture forms let technicians log notes, readings or photos in the field.
- The unit frames this as turning a weeks-long configuration process into a single guided conversation, with a working, branded, populated experience the same day you start.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Headless skills | Purpose-built capabilities that guide you through configuring a Field Service org by conversing with an AI assistant instead of using setup menus. |
| Orchestration Skills | The first skill tier; gathers grounding data from your company site and formulates setup recommendations. |
| Configuration Skills | The skill tier that handles core infrastructure once the plan is approved. |
| Feature Skills | The granular build layer that executes Foundational Setup and Mobile App Configuration. |
| Foundational Setup | Feature Skills area that creates service territories, operating hours, work types, skill requirements and scheduling policies. |
| Mobile App Configuration | Feature Skills area that sets up custom branding, pre-work briefs and data capture flows such as voice-to-form for technicians. |
| Implementation plan | Structured output of the design conversation covering work types, territories, operating hours, scheduling policies, technician skills and service resources; not final until you approve it. |
| Pre-work brief | Mobile feature that surfaces job context to a technician before they arrive on site. |
| Dynamic UI components in Slack | Live list views of proposed territories, work types and scheduling policies rendered in the Slack conversation. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain how headless skills turn a conversation into a configured Field Service org.
- [ ] Name the three skill tiers (Orchestration, Configuration, Feature) and what each does.
- [ ] List what Foundational Setup and Mobile App Configuration build.
- [ ] Recall that the design conversation starts with the company website URL.
- [ ] List what the implementation plan includes and that nothing is final until you approve it.
- [ ] Describe how Slack renders the plan as live list views and that the skills also work in Gemini and Claude.
- [ ] Describe what technicians see on mobile after go-live.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

A project manager needs to configure a new Field Service org but has limited experience with setup menus. How does using headless skills simplify the implementation process?

- [ ] A. By generating a manual for them to follow on paper
- [x] **B. By converting a natural language conversation about their business into a configured org** ✅
- [ ] C. By using a command line interface for every step
- [ ] D. By automatically installing all packages from the AgentExchange Knowledge base via browser

**Answer:** B

> [!TIP]
>
> **Why:** Headless skills let you describe your business to an AI assistant, which produces a plan that, once approved, configures the org. It is not a paper manual, a command line process or a package installation.

### Question 2

A Field Service implementation team wants to configure a new org. Before asking any follow-up questions, the AI assistant visits the company website, reads the service descriptions, and uses that context to make initial setup recommendations. Which category of skills is doing this work?

- [x] **A. Orchestration Skills** ✅
- [ ] B. Configuration Skills
- [ ] C. Feature Skills
- [ ] D. Deployment Skills

**Answer:** A

> [!TIP]
>
> **Why:** Orchestration Skills gather the initial grounding data from the company site and formulate recommendations. Configuration Skills act after approval, Feature Skills do the granular build, and Deployment Skills is not a tier in this unit.

### Question 3

What single input starts the headless setup design conversation?

- [ ] A. A CSV of work types
- [x] **B. The company's website URL** ✅
- [ ] C. A list of technicians
- [ ] D. An existing scheduling policy

**Answer:** B

> [!TIP]
>
> **Why:** The setup starts with your company's website URL, which the Orchestration Skills read for context.

### Question 4

Which items does the Foundational Setup in the Feature Skills layer create? Select all that apply.

- [x] **A. Service territories** ✅
- [x] **B. Operating hours** ✅
- [ ] C. Custom branding for the mobile app
- [x] **D. Scheduling policies** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Foundational Setup creates service territories, operating hours, work types, skill requirements and scheduling policies. Custom branding belongs to Mobile App Configuration.

### Question 5

Which skill layer handles the core infrastructure once the plan is approved?

- [ ] A. Orchestration Skills
- [x] **B. Configuration Skills** ✅
- [ ] C. Slack skills
- [ ] D. Discovery Skills

**Answer:** B

> [!TIP]
>
> **Why:** Configuration Skills handle the core infrastructure after approval. Orchestration comes first, and the other names are not tiers in the unit.

### Question 6

How does Slack enhance the design conversation?

- [ ] A. It replaces the headless skills with its own logic
- [x] **B. It renders proposed territories, work types and scheduling policies as live list views in the conversation** ✅
- [ ] C. It only sends email summaries of the plan
- [ ] D. It is required, since the skills don't work elsewhere

**Answer:** B

> [!TIP]
>
> **Why:** The headless skills drive the logic and Slack renders dynamic UI components as live list views. The same skills also work in Gemini and Claude, so Slack isn't required.

### Question 7

When is the implementation plan considered final?

- [ ] A. As soon as the assistant generates it
- [ ] B. After the assistant reads the website
- [x] **C. Only when you review, refine if needed, and approve it** ✅
- [ ] D. After technicians test the mobile app

**Answer:** C

> [!TIP]
>
> **Why:** Nothing in the plan is final until you say so; you review each section, push back and refine before approving.

### Question 8

Which are things technicians find on the mobile app after the plan is approved and the org is configured? Select all that apply.

- [x] **A. Custom branding already applied** ✅
- [x] **B. Sample service appointments pre-loaded** ✅
- [x] **C. Pre-work briefs with job context** ✅
- [ ] D. A requirement to finish setup in manual menus first

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The mobile app arrives branded, with sample appointments, pre-work briefs, work plans and data capture forms. No manual follow-up setup steps are needed.

### Question 9

Which statement about tool support is correct?

- [ ] A. The skills work only in Slack
- [x] **B. The skills work in tools such as Gemini, Claude and Slackbot, given a supported AI assistant and access to the skills** ✅
- [ ] C. The skills require a specific proprietary desktop client
- [ ] D. The skills only work through the Setup menu

**Answer:** B

> [!TIP]
>
> **Why:** The experience is not tied to one tool; you need a supported AI assistant and access to the skills.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | A, B, D |
| 5 | B |
| 6 | B |
| 7 | C |
| 8 | A, B, C |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Set Up Field Service Headlessly](https://trailhead.salesforce.com/content/learn/modules/headless-360-use-cases-in-action/set-up-field-service-headlessly)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Actionable Headless Use Cases**](../README.md) · [⬅️ Previous **4️⃣ Deliver Financial Intelligence to Advisors**](../04-deliver-financial-intelligence-to-advisors/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
