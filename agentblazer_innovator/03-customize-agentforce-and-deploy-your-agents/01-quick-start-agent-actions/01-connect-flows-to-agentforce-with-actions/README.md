# Connect Flows to Agentforce with Actions

> [!NOTE]
>
> Section 1 of 1 · Project [Quick Start: Agent Actions](https://trailhead.salesforce.com/content/learn/projects/quick-start-einstein-copilot) · original page: [Connect Flows to Agentforce with Actions](https://trailhead.salesforce.com/content/learn/projects/quick-start-einstein-copilot/connect-your-flows-to-einstein-copilot)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how to extend an Agentforce agent with a custom agent action that runs an existing Flow. You sign up for an Agentforce-enabled Developer Edition org, turn on Agentforce Studio, and add the standard General CRM subagent to the Order Agent. You test standard actions in Live Test Mode in Agentforce Builder. Then you create a custom action called Initiate Return that references the Initiate Return flow, commit and activate the agent, and use it from the Sales app to set an order's Return Status to Initiated. The action and input/output descriptions are part of the prompt sent to the LLM, so they must be clear and complete.

---
---

[↩️ Back to **Quick Start: Agent Actions**](../README.md)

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

### 1. Learning objectives and core concepts

- Test agent actions with sample data in Agentforce Builder.
- Create a custom agent action that uses a Flow for automation.
- Agentforce is a team of autonomous agents built into the Salesforce Platform. Users interact with it in everyday language, for example to get hot leads, summarize a case or draft an email.
- Actions are the jobs an agent performs. An example is Query Records, which finds and retrieves Salesforce records based on the user's request and conditions.
- Standard actions come premade with Agentforce. Custom actions extend the agent with your own processes, such as a flow.
- Actions are grouped under subagents. A subagent can hold any number of related actions, for example actions for managing an order. Builder includes many standard subagents.

### 2. Set up the org

- You need a special Agentforce-enabled Developer Edition org. Sign up with an active email address and a unique username that looks like an email address but need not be a real email account.
- After signing up, click Verify Account in the activation email, set your password and challenge question, and save your credentials.
- Connect the org to Trailhead from the Challenge section: click the org name, click Connect Org, log in, click Allow, then click Yes! Save it.
- Enable Agentforce Studio: in Setup, search Salesforce Go in Quick Find, search for Agentforce Studio, then click Get Started, Turn On and Confirm. Refresh the browser once it shows On.
- Check that two orders for Edge Communications exist: open Orders and choose the All Orders list view. They are used later.

### 3. Add a standard subagent

- Open Agentforce Studio, select Agents, then click Order Agent in the Agent Name column.
- In the Explorer pane, hover over Subagents, click the add icon, choose Add from Asset Library, search for General CRM, click Select on its tile, click Add to Agent, then click Save.
- General CRM is added at the bottom of the Subagents list. Its description and instructions are shown in the center pane.
- General CRM comes prepopulated with standard actions. Expand it in the Explorer to see them.

### 4. Test in Live Test Mode

- Live Test Mode lets you try the agent and see how it plans its response using real data.
- Sample prompt: Tell me about the orders for the account Edge Communications. If asked to pick a record, select Edge Communications and click Submit.
- The Interaction Summary pane shows the process the agent followed. Here it used two actions: first it identified the correct account, then it identified the correct records.
- Agentforce keeps conversation context. Asking What is the oldest order? is understood to mean orders for Edge Communications.
- Responses come from an LLM, so results can differ from the screenshots. If the agent has trouble, click Refresh in the Conversation Preview window.

### 5. Create the custom action

- Select the General CRM subagent, add an action, and click New Action.
- Action Name: Initiate Return. Description: Initiate Return for requests to return or refund orders or products in an order.
- Reference Action Type: Flow. Reference Action: Initiate Return, the existing flow. Click Create and Open.
- Input description: Populate this input variable with an Order recordId. Check Require Input to execute action.
- Output description: This output indicates the status of the return request, whether it has been initiated, processed, or completed. Check Show in conversation.
- Under Additional Settings, check Show Loading text for this action and enter Initiating your return or refund. Then click Save.
- The descriptions are part of the prompt sent to the LLM, so make them clear and complete. The Prompt Fundamentals badge covers prompt writing.
- Click Commit Version (twice, including the popup), then click Activate (and Activate in the popup).

### 6. Try it out in the Sales app

- Exit Agentforce Builder and open the Sales app. Open the Order Agent conversation window from the Home tab.
- Ask: What is the order with the most recent order start date? Please provide a clickable link to the order. It should show order 00000101. If no link appears, open order 00000101 from the Edge Communications account manually.
- With the order open, type Start a return for this order. The agent matches the request to the Initiate Return action because of its description, runs the flow and reports the status.
- On the order's Details tab, scroll to the bottom. Return Status is now Initiated.
- Existing automation can become part of the agent's conversation without new code. Click Verify step to earn 100 points.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce | A team of autonomous AI agents built into the Salesforce Platform that helps users with business tasks through conversational language. |
| Action | A job an agent performs, such as Query Records. Actions are the building blocks of an agent. |
| Standard action | A premade action that comes with Agentforce. |
| Custom action | An action you create, for example one that references a flow, to run your own process. |
| Subagent | A category that groups related actions, such as those for managing an order. |
| General CRM | A standard subagent from the Asset Library that comes with many standard actions. It is used here to hold the custom action. |
| Live Test Mode | A pane in Agentforce Builder for chatting with your agent and watching how it plans and acts using real data. |
| Interaction Summary | A pane that shows the steps and actions the agent took to answer a request. |
| Reference Action Type | The setting that says what a custom action runs, such as Flow. The Reference Action is the specific flow. |
| Show in conversation | An output option that displays the output value in the conversation. |
| Commit Version | The step that saves the agent's current version so that it can be activated. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain what actions and subagents are.
- [ ] Describe how to sign up for and connect the Agentforce-enabled Developer Edition org.
- [ ] Enable Agentforce Studio through Salesforce Go in Setup.
- [ ] Add the General CRM subagent to Order Agent from the Asset Library.
- [ ] Use Live Test Mode and the Interaction Summary.
- [ ] Create the Initiate Return custom action with Reference Action Type Flow.
- [ ] Write the input and output descriptions and set the required-input, show-in-conversation and loading text options.
- [ ] Commit Version, then Activate.
- [ ] Test the agent in the Sales app and check that Return Status is Initiated on order 00000101.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the role of an action in Agentforce?

- [x] **A. A job the agent performs, such as retrieving records** ✅
- [ ] B. A user profile permission
- [ ] C. A type of Salesforce object
- [ ] D. A report format

**Answer:** A

> [!TIP]
>
> **Why:** Actions are the jobs an agent performs, for example Query Records. The other options are unrelated to agent actions.

### Question 2

Which subagent is added to Order Agent in this unit?

- [x] **A. General CRM** ✅
- [ ] B. Case Management
- [ ] C. Order Returns
- [ ] D. Sales Coach

**Answer:** A

> [!TIP]
>
> **Why:** General CRM is selected from the Asset Library and added to the agent. It already contains standard actions.

### Question 3

Which Reference Action Type is chosen for the Initiate Return custom action?

- [ ] A. Apex
- [x] **B. Flow** ✅
- [ ] C. Prompt Template
- [ ] D. Invocable Method

**Answer:** B

> [!TIP]
>
> **Why:** The action references the existing Initiate Return flow, so the type is Flow.

### Question 4

Why do the action and input/output descriptions matter?

- [ ] A. They are only documentation for admins
- [x] **B. They are part of the prompt sent to the LLM, so they affect whether the agent picks and uses the action** ✅
- [ ] C. They set the flow's API name
- [ ] D. They control who can see the Sales app

**Answer:** B

> [!TIP]
>
> **Why:** The descriptions are part of the prompt sent to the LLM. Clear descriptions help the agent identify the action and populate its inputs.

### Question 5

What should the input of the Initiate Return action be populated with?

- [ ] A. An Account name
- [x] **B. An Order recordId** ✅
- [ ] C. A Contact email
- [ ] D. A Case number

**Answer:** B

> [!TIP]
>
> **Why:** The input description says to populate the variable with an Order recordId. It is also marked Require Input to execute action.

### Question 6

Which steps must you complete after saving the custom action so it can be used in the Sales app?

- [x] **A. Commit Version and Activate** ✅
- [ ] B. Deploy a change set only
- [ ] C. Create a permission set only
- [ ] D. Restart the org

**Answer:** A

> [!TIP]
>
> **Why:** You click Commit Version and then Activate, each confirmed in a popup.

### Question 7

After the return is started for order 00000101, what is the Return Status field value?

- [x] **A. Initiated** ✅
- [ ] B. Completed
- [ ] C. Rejected
- [ ] D. Blank

**Answer:** A

> [!TIP]
>
> **Why:** The Initiate Return flow updates Return Status to Initiated, visible on the Details tab of the order.

### Question 8

Which are true about Live Test Mode? Select all that apply.

- [x] **A. It shows how the agent plans its response using real data** ✅
- [x] **B. The Interaction Summary shows the actions the agent used** ✅
- [x] **C. The agent can use earlier conversation context in follow-up questions** ✅
- [ ] D. LLM responses are always identical to the screenshots

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Live Test Mode shows planning and actions, and the agent keeps context, as when asking What is the oldest order?. Because an LLM is used, results can vary.

### Question 9

Which Setup path enables Agentforce Studio in the new org?

- [x] **A. Quick Find: Salesforce Go, then search for Agentforce Studio and Turn On** ✅
- [ ] B. Quick Find: Flows, then Activate
- [ ] C. Object Manager, then Orders
- [ ] D. Profiles, then System Administrator

**Answer:** A

> [!TIP]
>
> **Why:** Search Salesforce Go in Setup, find Agentforce Studio, click Get Started, Turn On and Confirm.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | A |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | A |
| 7 | A |
| 8 | A, B, C |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Connect Flows to Agentforce with Actions](https://trailhead.salesforce.com/content/learn/projects/quick-start-einstein-copilot/connect-your-flows-to-einstein-copilot)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Quick Start: Agent Actions**](../README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
