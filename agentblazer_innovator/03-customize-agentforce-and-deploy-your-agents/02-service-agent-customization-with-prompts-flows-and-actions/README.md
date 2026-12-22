# Service Agent Customization with Prompts, Flows, and Actions

> [!NOTE]
>
> Study guide for the Trailhead project [Service Agent Customization with Prompts, Flows, and Actions](https://trailhead.salesforce.com/content/learn/projects/customize-a-service-agent-with-prompts-flows-and-actions) · 2 sections · 19 quiz questions · ~30 mins · +200 Points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Customize Agentforce and Deploy Your Agents**](../README.md) · [⬅️ Previous **1️⃣ Quick Start: Agent Actions**](../01-quick-start-agent-actions/README.md) · [↪️ Next **3️⃣ Agentforce Deployment for Service Agents**](../03-agentforce-deployment-for-service-agents/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Get Agent-Ready](01-get-agent-ready/README.md) · 9 questions
   - This unit prepares Coral Cloud Resorts' service agent in a custom Agentforce Playground. Support cases are rising because of demand for beach resort activities, so the company is using Agentforce for Service. You set up the playground, update the EinsteinServiceAgent user, improve the Generate Personalized Schedule prompt template in Prompt Builder with merge resources, and create a custom model named Business Writing with Temperature 0.3 in the AI Models editor. You then test and activate the template. The unit takes about 15 minutes and ends with a +100 point challenge.
2. [2️⃣ Update a Flow, Agent Action, and Subagent](02-update-a-flow-agent-action-and-subagent/README.md) · 10 questions
   - This unit is a hands-on project for the Coral Cloud Resorts service agent. You update the `Get Experience Details` flow so it returns the experience price. You then update the matching agent action's output instructions and import a preconfigured agent with Agent Script. After that, you add instructions to the `Customer Experience Support` subagent with the AI assistant in Agentforce Builder. Finally, you commit, activate and test the agent in Simulate Mode. The core idea: subagents contain actions, actions can use flows (or prompt templates), and all of them can be edited after creation. The unit takes about 15 minutes and needs a new custom Agentforce Playground.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Get Agent-Ready

- [ ] Create and launch the custom Agentforce Playground and note the expiration date.
- [ ] Update EinsteinServiceAgent: Company `Coral Cloud Resorts`, Profile `Einstein Agent User`.
- [ ] Add Current User First Name, Last Name and Company Name resources to the Generate Personalized Schedule prompt.
- [ ] Reword the 'Present the list of' line to start with 'Always introduce yourself with your full name, then present'.
- [ ] Add the Contact > Record Snapshot resource and the casual-style instruction.
- [ ] Preview with Sofia Rodriguez in English.
- [ ] Select OpenAI GPT 4 Omni Mini under Standard and compare the response.
- [ ] In the AI Models editor, use Create model, Temperature 0.3, name `Business Writing`.
- [ ] Explain how temperature affects randomness.
- [ ] Set Model Type to Custom, choose Business Writing, preview, then Activate.

### Update a Flow, Agent Action, and Subagent

- [ ] Explain how subagents, actions and flows relate.
- [ ] Add `Price__c` to the `Get Experience by Name` element and update the `Assign Experience Record` description.
- [ ] Save the flow as a new version and activate it.
- [ ] Update the `experienceRecord` output instructions in Agentforce Assets > Actions.
- [ ] Import the agent using New from Script, then assign `EinsteinServiceAgent User`.
- [ ] Use the AI assistant to add two instructions to `Customer Experience Support`.
- [ ] Save, Commit Version and Activate the agent.
- [ ] Test in Simulate Mode and know what each test prompt shows.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Service Agent Customization with Prompts, Flows, and Actions](https://trailhead.salesforce.com/content/learn/projects/customize-a-service-agent-with-prompts-flows-and-actions)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Customize Agentforce and Deploy Your Agents**](../README.md) · [⬅️ Previous **1️⃣ Quick Start: Agent Actions**](../01-quick-start-agent-actions/README.md) · [↪️ Next **3️⃣ Agentforce Deployment for Service Agents**](../03-agentforce-deployment-for-service-agents/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
