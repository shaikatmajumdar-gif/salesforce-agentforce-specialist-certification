# Build with Agentforce Builder

> [!NOTE]
>
> Section 2 of 2 · Module [Quick Start: Assemble a Service Agent with Agentforce Builder](https://trailhead.salesforce.com/content/learn/modules/quick-start-assemble-a-service-agent-with-agentforce-builder) · original page: [Build with Agentforce Builder](https://trailhead.salesforce.com/content/learn/modules/quick-start-assemble-a-service-agent-with-agentforce-builder/build-with-agentforce-builder)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> Build with Agentforce Builder (module) has 1 unit(s): Build with Agentforce Builder. Agentforce Service Agent: CC Service Agent

---
---

[↩️ Back to **Quick Start: Assemble a Service Agent with Agentforce Builder**](../README.md) · [⬅️ Previous **1️⃣ Learn About Agentforce Builder**](../01-learn-about-agentforce-builder/README.md)

---
---

## 📋 Table of Contents

- [🧠 Key Learnings](#-key-learnings)
- [📖 Glossary](#-glossary)
- [💻 Code Examples](#-code-examples)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [📝 Quiz](#-quiz)
- [🔑 Answer Key](#-answer-key)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🧠 Key Learnings

### 1. Build with Agentforce Builder

- The first step in creating a new service agent for Coral Cloud Resorts that can book activities for clients, is supplying some basic information—like what you want the agent to do, agent name, and what kind of access should this agent have.
- Enter CC Service Agent as the agent’s Name.
- For example: “Update the name of this agent to Coral Cloud Service Agent” or “Create a new subagent named Case Management.” The AI assistant might ask clarifying questions to ensure accuracy.
- Note: If you accidentally clicked Create, rather than Create and Open, expand the Experience Management subagent and click the Get Experience Details action to open this action in the editor view.
- Agentforce Service Agent: CC Service Agent


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Settings | Includes Agent Details such as the name, role, description, language, and other configuration settings. |
| Subagents | Contains the Agent Router (a core component that determines which subagent an agent should use based on user input and conversation history) and the list of associated subagents. |
| Variables | Houses a list of values that can help you control how your agent performs. |
| Connections | Contains information on agent connections and channels. |
| Data | Includes a list of sources that this agent can use for knowledge retrieval. |
| Get Sessions | Allows the agent to get individual sessions for each experience. |
| Add an additional instruction | 4.If asked to book, use the appropriate action. |
| Reminder | sofiarodriguez@example.com and my membership number is 10008155. |
| Trailhead | New Agentforce Builder: Quick Look |
| Salesforce Help | Create Agents in Record Time with Agentforce Implementation Guide |
| Website | Salesforce AI Use Case Library |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Build with Agentforce Builder - example 1

```
1.If a customer would like more information on Activities or Experiences, you should run the “appropriate action” and then summarize the results with improved readability. Always ensure you know the customer before running this action.
2.If the customer is not known, you must always ask for their email address and their membership number to get their Contact record by running {!@actions.Get_Customer_Details} before running any other actions.
3.If asked to get sessions for the experience use {!@actions.Get_Sessions}. Ask for the Date of the sessions if not provided. Use the Id of the Experience__c from {!@actions.Get_Experience_Details}. Do not use the experience name, this must be an ID.
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain the key ideas of Build with Agentforce Builder.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Fill in the blank: Did this _____ help you with this unit?

- [ ] A. panel
- [ ] B. create
- [x] **C. audio** ✅
- [ ] D. instruction

**Answer:** C

> [!TIP]
>
> **Why:** The badge text states: “Did this audio help you with this unit?”

### Question 2

Fill in the blank: Create and Customize a _____

- [ ] A. publish
- [ ] B. experience
- [x] **C. subagent** ✅
- [ ] D. panel

**Answer:** C

> [!TIP]
>
> **Why:** The badge text states: “Create and Customize a Subagent”

### Question 3

Fill in the blank: Add Actions to the _____

- [ ] A. create
- [ ] B. agentforce
- [x] **C. subagent** ✅
- [ ] D. customer

**Answer:** C

> [!TIP]
>
> **Why:** The badge text states: “Add Actions to the Subagent”

### Question 4

Fill in the blank: Add Reasoning Instructions to the _____

- [ ] A. assistant
- [x] **B. subagent** ✅
- [ ] C. subagents
- [ ] D. cookies

**Answer:** B

> [!TIP]
>
> **Why:** The badge text states: “Add Reasoning Instructions to the Subagent”

### Question 5

Fill in the blank: Update the _____ Reasoning Instructions

- [ ] A. agentforce
- [ ] B. builder
- [ ] C. cloud
- [x] **D. subagent** ✅

**Answer:** D

> [!TIP]
>
> **Why:** The badge text states: “Update the Subagent Reasoning Instructions”

### Question 6

Fill in the blank: Add the _____force Agent to the Coral Cloud Site

- [ ] A. input
- [ ] B. create
- [x] **C. agent** ✅
- [ ] D. instructions

**Answer:** C

> [!TIP]
>
> **Why:** The badge text states: “Add the Agentforce Agent to the Coral Cloud Site”

### Question 7

Fill in the blank: You have limited time to complete this badge and any other badge requiring a _____ Builder Playground.

- [x] **A. agentforce** ✅
- [ ] B. instruction
- [ ] C. cloud
- [ ] D. publish

**Answer:** A

> [!TIP]
>
> **Why:** The badge text states: “You have limited time to complete this badge and any other badge requiring a Agentforce Builder Playground.”

### Question 8

Fill in the blank: If you don't _____ all units before your org expires, you lose access to your work and must start over.

- [ ] A. search
- [ ] B. service
- [ ] C. cloud
- [x] **D. complete** ✅

**Answer:** D

> [!TIP]
>
> **Why:** The badge text states: “If you don't complete all units before your org expires, you lose access to your work and must start over.”


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | C |
| 3 | C |
| 4 | B |
| 5 | D |
| 6 | C |
| 7 | A |
| 8 | D |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Build with Agentforce Builder](https://trailhead.salesforce.com/content/learn/modules/quick-start-assemble-a-service-agent-with-agentforce-builder/build-with-agentforce-builder)
- Generated by: Offline extractive summariser

> [!NOTE]
>
> Quiz answers were chosen offline by comparing each option with the badge text (Trailhead does not publish them); verify against the module or re-run with a Claude backend for authoritative explanations.

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Quick Start: Assemble a Service Agent with Agentforce Builder**](../README.md) · [⬅️ Previous **1️⃣ Learn About Agentforce Builder**](../01-learn-about-agentforce-builder/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
