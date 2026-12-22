# Update a Flow, Agent Action, and Subagent

> [!NOTE]
>
> Section 2 of 2 · Project [Service Agent Customization with Prompts, Flows, and Actions](https://trailhead.salesforce.com/content/learn/projects/customize-a-service-agent-with-prompts-flows-and-actions) · original page: [Update a Flow, Agent Action, and Subagent](https://trailhead.salesforce.com/content/learn/projects/customize-a-service-agent-with-prompts-flows-and-actions/update-a-flow-agent-action-and-topic)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project for the Coral Cloud Resorts service agent. You update the `Get Experience Details` flow so it returns the experience price. You then update the matching agent action's output instructions and import a preconfigured agent with Agent Script. After that, you add instructions to the `Customer Experience Support` subagent with the AI assistant in Agentforce Builder. Finally, you commit, activate and test the agent in Simulate Mode. The core idea: subagents contain actions, actions can use flows (or prompt templates), and all of them can be edited after creation. The unit takes about 15 minutes and needs a new custom Agentforce Playground.

---
---

[↩️ Back to **Service Agent Customization with Prompts, Flows, and Actions**](../README.md) · [⬅️ Previous **1️⃣ Get Agent-Ready**](../01-get-agent-ready/README.md)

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

### 1. How subagents, actions and flows relate

- Subagents are categories of actions related to particular jobs to be done. The actions dictate what the agent does.
- Subagents contain actions, and actions can be based on flows, prompt templates and more.
- Subagents, actions and flows can be edited or updated after they are created and connected.
- An agent triggers a flow when it needs to retrieve information.

### 2. Update the Get Experience Details flow

- In Setup, use Quick Find to open Flows, then select the `Get Experience Details` flow.
- Click the `Get Experience by Name` element, scroll to the bottom of the right panel and click Add Field. Enter `price` and select `Price__c`. This makes the flow return the price, which it did not before.
- Click the `Assign Experience Record` element. Close the AI assistant window with the x if it blocks the click.
- Change its Description to: Assign an Experience__c record for presentation back to the user with details about the requested experience.
- Click Save As New Version, then Save in the dialog, then Activate. Then use the back arrow in Flow Builder to return to Setup.

### 3. Update the corresponding agent action

- In Setup Quick Find, open Agentforce Assets and go to the Actions tab. Select the `Get Experience Details` action.
- Under Output, click the pencil icon next to the instructions for the `experienceRecord` output variable. Enter the same text as the flow description and click Save.
- The description must be updated by hand because the flow's descriptions are pulled in as input and output instructions automatically only when a new action is created. This action already existed.

### 4. Import an agent with Agent Script

- Agentforce Builder is portable, so agents can be shared across teams or environments and built on without starting from scratch.
- In the App Launcher open Agentforce Studio. Click the down arrow next to New Agent, choose New from Script, and paste the provided script.
- Click Create Agent, then open Service Agent Coral Cloud if needed and click Save.
- In the section for assigning a user record to the agent, choose Select User, search for and select `EinsteinServiceAgent User`, then click Save.
- The script defines the agent `Service_Agent_Coral_Cloud`, with linked variables such as `EndUserId`, `RoutableId`, `ContactId` and `EndUserLanguage`, and mutable variables `VerifiedCustomerId` and `converted_date`.
- The start subagent is `agent_router`. It transitions to the `escalation`, `off_topic`, `ambiguous_question` and `Customer_Experience_Support` subagents.
- `Customer_Experience_Support` has the actions `Get_Sessions`, `Create_Booking`, `Get_Customer_Details`, `Get_Experience_Details` and `Generate_Personalized_Schedule`. The first four are flows and the last is a prompt template (`generatePromptResponse://`).

### 5. Update the subagent instructions

- Agentforce Builder has a built-in AI assistant that helps assemble an agent using natural language.
- Ask the assistant in the Agentforce pane to add two instructions to the `Customer Experience Support` subagent. First: if asked about an experience Name, Description, Activity Level, Type or Price, call `Get_Experience_Details`. Second: if asked to recommend experiences, use `Generate_Personalized_Schedule`, passing the contact record from `Get_Customer_Details` into the Contact input.
- Click Accept All, then Save, then Commit Version (confirm), then Activate (confirm).
- Naming which action to use for which request is a guardrail. The AI can still interpret whether a request is about a resort experience.

### 6. Test the updates

- Open the Preview tab. Switch the Live Test Mode drop down to Simulate Mode and click Switch. Live Test Mode works with live data. Simulate Mode does not affect live data.
- Prompt: Tell me more about the Guided Nature Walk. The response now includes the price because of the flow change.
- Ask to book 2 people for the Guided Nature Walk tomorrow and pick one of the times offered. Then identify yourself with: I am sofiarodriguez@example.com and my membership number is 10008155.
- Ask for a personalized schedule for today. It uses Sofia's known interests and is formatted per the prompt template model adjusted earlier.
- The Interaction Details panel shows exactly what the agent is executing, so you can see how it builds a plan and runs actions.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Subagent | A category of actions related to a particular job to be done. It holds the instructions and actions the agent uses for that job. It was formerly called a topic. |
| Agent action | A task an agent can perform, based on a flow, prompt template or other resource. |
| Flow | An automation the agent can trigger to retrieve or process information, such as `Get Experience Details`. |
| Agentforce Assets | The Setup page where you manage agent assets such as actions. |
| Agentforce Studio | The App Launcher app where you create agents, including from a script. |
| Agent Script | A script format used to define and import an agent's configuration, subagents, variables and actions. |
| Simulate Mode | A Preview mode that does not affect live data. Live Test Mode works with live data. |
| Interaction Details panel | A panel in Preview that shows what the agent is executing for each interaction. |
| Commit Version | The step that commits the agent's changes as a version before it is activated. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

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

## 📝 Quiz

### Question 1

Why was the `Price__c` field added to the `Get Experience by Name` element in the flow?

- [x] **A. So the agent response can include the experience price** ✅
- [ ] B. So the flow runs faster
- [ ] C. So bookings are created automatically
- [ ] D. So the agent can escalate to a human

**Answer:** A

> [!TIP]
>
> **Why:** The flow originally returned experience details but not the price. Adding `Price__c` makes the price part of the returned record, so the agent's response now includes it.

### Question 2

After editing the flow, what must you do before the changes take effect?

- [ ] A. Delete the old flow
- [x] **B. Click Save As New Version and then Activate** ✅
- [ ] C. Restart the Playground
- [ ] D. Nothing, changes apply instantly

**Answer:** B

> [!TIP]
>
> **Why:** The unit saves the change as a new version and then activates it.

### Question 3

Why do you manually update the `experienceRecord` output instructions in the agent action?

- [x] **A. Action descriptions only auto-populate from the flow when an action is newly created** ✅
- [ ] B. Flows never provide descriptions
- [ ] C. Agent actions cannot be edited
- [ ] D. Setup requires it for every flow

**Answer:** A

> [!TIP]
>
> **Why:** Descriptions are pulled in automatically only when a new action is created. This action already existed, so the text had to be updated by hand.

### Question 4

Where do you edit an existing agent action's output instructions?

- [x] **A. Agentforce Assets > Actions tab** ✅
- [ ] B. Flow Builder only
- [ ] C. Preview tab
- [ ] D. Object Manager

**Answer:** A

> [!TIP]
>
> **Why:** Setup > Agentforce Assets > Actions tab lets you select the action and edit its output instructions with the pencil icon.

### Question 5

Which option imports the preconfigured Coral Cloud agent?

- [x] **A. Agentforce Studio > New Agent dropdown > New from Script** ✅
- [ ] B. Setup > Flows > Import
- [ ] C. Preview > Switch
- [ ] D. Agentforce Assets > Actions > New

**Answer:** A

> [!TIP]
>
> **Why:** In Agentforce Studio, the down arrow next to New Agent offers New from Script, where you paste the Agent Script.

### Question 6

Which user is assigned to the imported agent?

- [x] **A. EinsteinServiceAgent User** ✅
- [ ] B. Admin User
- [ ] C. Sofia Rodriguez
- [ ] D. Integration User

**Answer:** A

> [!TIP]
>
> **Why:** After saving, you select the `EinsteinServiceAgent User` in the section for assigning a user record to the agent.

### Question 7

Which action is based on a prompt template rather than a flow in the imported script?

- [x] **A. `Generate_Personalized_Schedule`** ✅
- [ ] B. `Get_Sessions`
- [ ] C. `Create_Booking`
- [ ] D. `Get_Customer_Details`

**Answer:** A

> [!TIP]
>
> **Why:** `Generate_Personalized_Schedule` has the target `generatePromptResponse://`, which marks a prompt template. The others use `flow://` targets.

### Question 8

Which are correct statements about the two instructions added to the `Customer Experience Support` subagent? (Select all that apply.)

- [x] **A. Questions about an experience's Name, Description, Activity Level, Type or Price call `Get_Experience_Details`** ✅
- [x] **B. Recommendation requests use `Generate_Personalized_Schedule` with the contact from `Get_Customer_Details`** ✅
- [ ] C. All requests are escalated to a human
- [x] **D. They act as guardrails by naming which action to use** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** The added instructions map request types to specific actions, which guides the agent. Escalation is a separate subagent and is not part of these instructions.

### Question 9

What is the correct order to publish the subagent changes?

- [x] **A. Accept All, Save, Commit Version, Activate** ✅
- [ ] B. Activate, Save, Commit Version
- [ ] C. Commit Version, Accept All, Save
- [ ] D. Save, Preview, Delete

**Answer:** A

> [!TIP]
>
> **Why:** You accept the assistant's changes, save, commit the version (confirming), then activate (confirming).

### Question 10

What is the difference between Live Test Mode and Simulate Mode?

- [x] **A. Live Test Mode works with live data. Simulate Mode does not affect live data.** ✅
- [ ] B. They are identical
- [ ] C. Simulate Mode changes live data
- [ ] D. Live Test Mode needs no agent

**Answer:** A

> [!TIP]
>
> **Why:** Simulate Mode is used in the unit so that testing, such as booking, does not affect live data.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | A |
| 4 | A |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | A, B, D |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Update a Flow, Agent Action, and Subagent](https://trailhead.salesforce.com/content/learn/projects/customize-a-service-agent-with-prompts-flows-and-actions/update-a-flow-agent-action-and-topic)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Service Agent Customization with Prompts, Flows, and Actions**](../README.md) · [⬅️ Previous **1️⃣ Get Agent-Ready**](../01-get-agent-ready/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
