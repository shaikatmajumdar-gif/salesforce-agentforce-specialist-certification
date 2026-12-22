# Programmatic Instructions in Agentforce

> [!NOTE]
>
> Study guide for the Trailhead module [Programmatic Instructions in Agentforce](https://trailhead.salesforce.com/content/learn/modules/programmatic-instructions-in-agentforce) · 3 sections · 28 quiz questions · ~25 mins · +300 Points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Get Hands On with Agentforce**](../README.md) · [⬅️ Previous **2️⃣ Quick Start: Assemble a Service Agent with Agentforce Builder**](../02-quick-start-assemble-a-service-agent-with-agentforce-builder/README.md) · [↪️ Next **4️⃣ Use Employee Agents to Get Work Done**](../04-use-employee-agents-to-get-work-done/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Give Your Agent More Information with Flows, Actions, and Permissions](01-give-your-agent-more-information-with-flows-actions-and-perm/README.md) · 10 questions
   - This unit extends the CC Service Agent from the Quick Start so it can issue resort credits only to eligible loyalty members. It introduces Agentforce determinism: variables, conditional "if" statements and action filtering let your rules and data set the agent's path, while the LLM handles conversation and reasoning inside that path. You work through five steps. First, update the `Get_Customer_Details` flow to return the custom Contact field `Lifetime_Value__c`. Second, give the agent user read access to that field. Third, create a `LifetimeValue` agent variable. Fourth, populate the variable from the flow output in Script view. Fifth, add a routing instruction to the Agent Router subagent. The unit has no hands-on challenge. You can follow along in the Trailhead Playground you used for the Quick Start. It takes about 5 minutes.
2. [2️⃣ Use Conditional Logic to Send the Right Prompt for Each Context](02-use-conditional-logic-to-send-the-right-prompt-for-each-cont/README.md) · 9 questions
   - This unit shows how Agentforce uses conditional logic in a subagent's reasoning instructions to decide which prompt is sent to the LLM. Many agents send the whole prompt on every turn, so you have to rely on heavy prompt engineering. Agentforce resolves the reasoning logic first and sends only the resulting prompt, so the LLM sees instructions that fit the agent's current state. You add an If/Else (Conditional) inline action to the Experience Management subagent of the CC Service Agent. It thanks customers as Platinum or Gold members based on the `LifetimeValue` variable. Then you test it in Preview and use the Variables tab to check variable values.
3. [3️⃣ Enforce Business Rules with Variables and Action Filters](03-enforce-business-rules-with-variables-and-action-filters/README.md) · 9 questions
   - This unit shows how to make an Agentforce agent reward loyal customers while following business rules deterministically. You build an `IssueResortCredit` action backed by a flow. You give the agent user access to the `Credit__c` object. You add loyalty-specific instructions: a $500 credit for Platinum customers and a $250 credit for Gold customers. You then test the result with the sample customer Sofia. Prompt instructions alone are not deterministic, so a persuasive customer could get extra credits. To prevent that, you create a Boolean variable, `isCreditIssued`, with a default of False. You add an action filter (Available when) so the LLM can see `IssueResortCredit` only when `isCreditIssued == False` and `LifetimeValue >= 25000`. A follow-up action then sets `isCreditIssued` to True after the credit is issued. The unit takes about 10 minutes.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Give Your Agent More Information with Flows, Actions, and Permissions

- [ ] Explain Agentforce determinism and name its tools: variables, conditional if statements and action filtering.
- [ ] List the steps to add `Lifetime_Value__c` to the Get Customer Details flow: deactivate, add field, save as new version, activate.
- [ ] Know that saving the flow as a new flow preserves the original for other agents.
- [ ] Grant the EinsteinServiceAgent User read access to the custom field through the Service Agent Permissions permission set.
- [ ] Create the `LifetimeValue` Number variable with a default of 0, and remember that variables are global.
- [ ] Recall the `set @variables.LifetimeValue = @outputs.contact.data.Lifetime_Value__c` line and where it goes.
- [ ] Recall the Agent Router instruction for email and membership number.

### Use Conditional Logic to Send the Right Prompt for Each Context

- [ ] Explain how Agentforce differs from agents that send the entire prompt every turn.
- [ ] State the Platinum and Gold thresholds and what happens below them.
- [ ] Recall the steps to add an If/Else (Conditional) in the Experience Management subagent.
- [ ] Know that `/` opens the Inline Actions menu.
- [ ] Know how to reset context in Preview and test other users.
- [ ] Use the Variables tab in Preview to see variable values.
- [ ] Predict which prompt is sent for a given variable value.

### Enforce Business Rules with Variables and Action Filters

- [ ] I can list the steps to create the `IssueResortCredit` flow action and the inputs and outputs to check.
- [ ] I know the agent user needs Read and Create on `Credit__c`, plus edit access to the Amount and Contact fields.
- [ ] I know the credit amounts: $500 for Platinum (>= $50,000) and $250 for Gold ($25,000 to $50,000).
- [ ] I can explain why prompt instructions are not deterministic and how action filtering fixes this.
- [ ] I can create the `isCreditIssued` Boolean variable with a default of False and explain why the default is set explicitly.
- [ ] I can build the filter `isCreditIssued == False` and `LifetimeValue >= 25000`.
- [ ] I can add the follow-up action that sets `isCreditIssued` to True.
- [ ] I know the variable resets each session and what a production-grade alternative would be.
- [ ] I can read an available when clause with `and` and say when the action is sent to the LLM.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Programmatic Instructions in Agentforce](https://trailhead.salesforce.com/content/learn/modules/programmatic-instructions-in-agentforce)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Get Hands On with Agentforce**](../README.md) · [⬅️ Previous **2️⃣ Quick Start: Assemble a Service Agent with Agentforce Builder**](../02-quick-start-assemble-a-service-agent-with-agentforce-builder/README.md) · [↪️ Next **4️⃣ Use Employee Agents to Get Work Done**](../04-use-employee-agents-to-get-work-done/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
