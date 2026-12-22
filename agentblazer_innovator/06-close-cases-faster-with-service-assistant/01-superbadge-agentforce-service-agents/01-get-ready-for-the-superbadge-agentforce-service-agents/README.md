# Get Ready for the Superbadge: Agentforce Service Agents

> [!NOTE]
>
> Section 1 of 5 · Superbadge [Superbadge: Agentforce Service Agents](https://trailhead.salesforce.com/content/learn/superbadges/superbadge-agentforce-service-agents) · original page: [Get Ready for the Superbadge: Agentforce Service Agents](https://trailhead.salesforce.com/content/learn/superbadges/superbadge-agentforce-service-agents/get-ready-for-the-superbadge-agentforce-service-agents)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit prepares you for the Agentforce Service Agents superbadge. A superbadge is a hands-on skills assessment with no step-by-step instructions. This unit covers what a superbadge is, the assessment objectives, the recommended learning, the prework (a special Developer Edition org, setup checks, connecting the org to Trailhead), and the Coral Cloud Resorts use case. In that use case you build a service agent named Luna with the new Agentforce Builder. The unit ends with a +100 point challenge. The estimated time is about 25 minutes.

---
---

[↩️ Back to **Superbadge: Agentforce Service Agents**](../README.md) · [↪️ Next **2️⃣ Build a Service Agent with Agentforce Builder**](../02-build-a-service-agent-with-agentforce-builder/README.md)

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

### 1. Introduction to Superbadges

- A superbadge is a hands-on technical skills assessment. You take business requirements and apply your skills to build a solution without step-by-step guidance.
- Superbadges require a higher level of skill and knowledge than other Trailhead content, and they often take more time.
- The estimated completion time assumes prior experience with the concepts and completion of the recommended learning.
- Recommended learning and Help articles are provided to support you.

### 2. Assessment Objectives

- Use the new Agentforce Builder to create a service agent.
- Update prompt templates in Prompt Builder.
- Build and test custom agent actions.
- Deploy an agent and route conversations.

### 3. Recommended Learning

- New Agentforce Builder: Quick Look. A tour of the new builder that makes it easier to create and test Agentforce agents.
- Quick Start: Assemble a Service Agent with Agentforce Builder. Create a service agent to assist with bookings and recommendations.
- Service Agent Customization with Prompts, Flows, and Actions. Enhance a service agent with flows, subagents, actions, and a custom prompt model.

### 4. Prework and Notes

- Sign up for the free Developer Edition org with special configuration. It contains specific configuration and sample data that the challenges rely on. Follow the instructions in the 'Verify Account' email to log in and finish sign-up.
- Store the org's username and password securely, for example in a password manager.
- If you don't log into the org for 30 days, you may need to reconnect it to Trailhead before you can continue.
- Confirm that Einstein Setup is turned on and that Agentforce for Agentforce Studio is enabled.
- To connect the org: log in to Trailhead, select Connect org on the Choose a hands-on org screen, enter the org's username and password, click Allow on the Allow Access? page, then click Yes! Save it on the Want to connect this org for hands-on challenges? page.
- Before starting, review the Agentforce Service Agents Superbadge: Trailhead Help and Troubleshooting Guide. It also has an accessibility section.

### 5. Use Case: Coral Cloud Resorts

- Coral Cloud Resorts is a seaside resort known for luxurious facilities and great service. An independent film festival will bring many new and returning guests, so inquiries and bookings will increase.
- You are the Salesforce admin. The goal is to meet increased service demand without hiring more staff. You do this by building an autonomous service agent in Agentforce Studio.
- The agent fields questions, handles room reservations, and books resort and film festival experiences.

### 6. Business Requirements

- Set up Luna: configure a new service agent that gives personalized guest assistance during the festival, and create custom variables to support booking tasks.
- Improve FAQ prompt templates: refine them so they retrieve accurate information about the resort and the film festival. Update the FAQ subagent with an action that uses the FAQ prompts. The agent also uses file-based content to answer questions.
- Manage bookings efficiently: equip a new subagent with actions to add or cancel reservations and to provide real-time booking information.
- Deploy Luna and route conversations: update an Omni-Channel flow so that website guest conversations are routed to Luna.

### 7. Challenge

- The unit has a Challenge worth +100 points. You complete it in your own hands-on org by clicking Launch or choosing a different org.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Superbadge | A hands-on technical skills assessment based on business requirements, without step-by-step guidance. |
| Agentforce Builder | The new builder used to create and test Agentforce agents. |
| Prompt Builder | The tool used to create and update prompt templates, such as the FAQ prompts. |
| Luna | The service agent you build for Coral Cloud Resorts to assist guests. |
| Subagent | A part of the agent that handles a specific area of guest service, such as FAQs or bookings. It has its own actions. |
| Omni-Channel flow | A flow updated to route website guest conversations to Luna. |
| Developer Edition org with special configuration | A free org containing the configuration and sample data the superbadge challenges need. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain how a superbadge differs from other Trailhead content.
- [ ] List the four assessment objectives.
- [ ] Name the three recommended learning items.
- [ ] Sign up for and connect the special Developer Edition org, and store the credentials securely.
- [ ] Confirm Einstein Setup and Agentforce for Agentforce Studio are enabled.
- [ ] Remember to reconnect the org if you haven't logged in for 30 days.
- [ ] Describe the Coral Cloud Resorts use case and the Luna agent.
- [ ] Recall the four business requirements: set up Luna, improve FAQ prompts, manage bookings, deploy and route.
- [ ] Review the Trailhead Help and Troubleshooting Guide before starting the challenges.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which statement best describes a superbadge?

- [ ] A. A short quiz with step-by-step instructions
- [x] **B. A hands-on technical skills assessment with business requirements and no step-by-step guidance** ✅
- [ ] C. A video-only course
- [ ] D. A certification exam proctored by Salesforce

**Answer:** B

> [!TIP]
>
> **Why:** Superbadges are hands-on assessments where you apply your skills to business requirements without step-by-step guidance. The other options don't describe them.

### Question 2

Which are assessment objectives of this superbadge? (Select all that apply.)

- [x] **A. Use the new Agentforce Builder to create a service agent** ✅
- [x] **B. Update prompt templates in Prompt Builder** ✅
- [x] **C. Build and test custom agent actions** ✅
- [x] **D. Deploy an agent and route conversations** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** All four are listed as assessment objectives.

### Question 3

What type of org should you use for this superbadge?

- [ ] A. Any existing production org
- [ ] B. A Trailhead Playground that has been used for other badges
- [x] **C. A free Developer Edition org with special configuration and sample data** ✅
- [ ] D. A sandbox

**Answer:** C

> [!TIP]
>
> **Why:** The challenges depend on specific configuration and sample data that only the special Developer Edition org has.

### Question 4

What happens if you don't log into your Developer Edition org for 30 days?

- [ ] A. The org is deleted immediately
- [x] **B. You may be asked to reconnect it to Trailhead before continuing** ✅
- [ ] C. Your points are reset
- [ ] D. Nothing

**Answer:** B

> [!TIP]
>
> **Why:** After 30 days without a login, you may have to reconnect the org to Trailhead.

### Question 5

Which additional configurations should you confirm before starting?

- [x] **A. Einstein Setup is turned on and Agentforce for Agentforce Studio is enabled** ✅
- [ ] B. Experience Cloud is disabled
- [ ] C. Multi-factor authentication is turned off
- [ ] D. Data Cloud is deleted

**Answer:** A

> [!TIP]
>
> **Why:** The prework says to confirm Einstein Setup is on and Agentforce for Agentforce Studio is enabled.

### Question 6

What is the name of the service agent you build for Coral Cloud Resorts?

- [ ] A. Coral
- [x] **B. Luna** ✅
- [ ] C. Festa
- [ ] D. Marina

**Answer:** B

> [!TIP]
>
> **Why:** The use case names the agent Luna.

### Question 7

Which requirement involves an Omni-Channel flow?

- [ ] A. Improve FAQ prompt templates
- [ ] B. Set up Luna custom variables
- [x] **C. Deploy Luna and route website conversations to her** ✅
- [ ] D. Manage bookings with a new subagent

**Answer:** C

> [!TIP]
>
> **Why:** The deployment requirement updates an Omni-Channel flow so website guest conversations are routed to Luna.

### Question 8

Which tasks should the new bookings subagent's actions support? (Select all that apply.)

- [x] **A. Adding reservations** ✅
- [x] **B. Canceling reservations** ✅
- [x] **C. Providing real-time booking information** ✅
- [ ] D. Deleting the Developer Edition org

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The bookings subagent modifies bookings by adding or canceling them and provides real-time booking info. Deleting the org isn't part of it.

### Question 9

Why is Coral Cloud building an Agentforce agent?

- [x] **A. To handle higher inquiry and booking volume during the film festival without hiring additional staff** ✅
- [ ] B. To replace the website
- [ ] C. To migrate data to another CRM
- [ ] D. To remove all FAQ content

**Answer:** A

> [!TIP]
>
> **Why:** The goal is to meet increased service demand during the festival without adding staff.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A, B, C, D |
| 3 | C |
| 4 | B |
| 5 | A |
| 6 | B |
| 7 | C |
| 8 | A, B, C |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get Ready for the Superbadge: Agentforce Service Agents](https://trailhead.salesforce.com/content/learn/superbadges/superbadge-agentforce-service-agents/get-ready-for-the-superbadge-agentforce-service-agents)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Superbadge: Agentforce Service Agents**](../README.md) · [↪️ Next **2️⃣ Build a Service Agent with Agentforce Builder**](../02-build-a-service-agent-with-agentforce-builder/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
