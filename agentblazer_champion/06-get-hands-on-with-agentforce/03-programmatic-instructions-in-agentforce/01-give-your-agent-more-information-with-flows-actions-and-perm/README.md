# Give Your Agent More Information with Flows, Actions, and Permissions

> [!NOTE]
>
> Section 1 of 3 · Module [Programmatic Instructions in Agentforce](https://trailhead.salesforce.com/content/learn/modules/programmatic-instructions-in-agentforce) · original page: [Give Your Agent More Information with Flows, Actions, and Permissions](https://trailhead.salesforce.com/content/learn/modules/programmatic-instructions-in-agentforce/give-your-agent-more-information-with-flows-actions-and-permissions)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit extends the CC Service Agent from the Quick Start so it can issue resort credits only to eligible loyalty members. It introduces Agentforce determinism: variables, conditional "if" statements and action filtering let your rules and data set the agent's path, while the LLM handles conversation and reasoning inside that path. You work through five steps. First, update the `Get_Customer_Details` flow to return the custom Contact field `Lifetime_Value__c`. Second, give the agent user read access to that field. Third, create a `LifetimeValue` agent variable. Fourth, populate the variable from the flow output in Script view. Fifth, add a routing instruction to the Agent Router subagent. The unit has no hands-on challenge. You can follow along in the Trailhead Playground you used for the Quick Start. It takes about 5 minutes.

---
---

[↩️ Back to **Programmatic Instructions in Agentforce**](../README.md) · [↪️ Next **2️⃣ Use Conditional Logic to Send the Right Prompt for Each Context**](../02-use-conditional-logic-to-send-the-right-prompt-for-each-cont/README.md)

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

### 1. Agentforce determinism

- Coral Cloud Resorts wants the agent to issue resort credits to eligible loyalty members. Credits cost money, so the agent must strictly follow business rules.
- Agentforce lets you program in the Canvas. You can use variables, conditional `if` statements and action filtering to enforce specific behavior.
- With determinism, your rules and data drive the agent's path. The LLM handles conversation and reasoning within that path.
- The Quick Start: Assemble a Service Agent with Agentforce Builder is a prerequisite. This unit enhances the CC Service Agent built there.

### 2. Step 1: Update the Get Customer Details flow

- Coral Cloud stores a customer's lifetime value in the custom Contact field `Lifetime_Value__c`. It uses this value to sort customers into Platinum and Gold tiers.
- The order of work is: update the flow to return the value, grant the agent permission to see the field, then create an agent variable to store it.
- In Setup, open Flows and select the Get Customer Details flow. Click Deactivate to enable editing.
- Double-click the Get Contact by Email and Member Number element. Click Add Field and select `Lifetime_Value__c`.
- Choose Save as New Version, keep the defaults and Save. Confirm the banner shows Get Customer Details - V2, then click Activate.
- Any agent that uses this flow now uses the new version. To preserve the original behavior for existing agents, you can save the modified flow as a new flow instead.

### 3. Step 2: Grant the agent user field-level permission

- Users do not automatically get access to an object's custom fields. The agent user needs explicit field access.
- In Setup, open Users and click the EinsteinServiceAgent User username. Open Permission Set Assignments and select Service Agent Permissions.
- Under Apps, select Object Settings. Select Contacts and click Edit. Grant read access to `Lifetime_Value__c` and click Save.
- The unit text sometimes writes the field as `LifetimeValue__c`. The Contact field itself is `Lifetime_Value__c`.

### 4. Step 3: Create the LifetimeValue variable

- Any subagent can read and set agent variables. Variables are global in Agentforce, not specific to a subagent.
- In App Launcher, open Agentforce Studio and click CC Service Agent. It opens in Canvas view. Select New Version to create an editable version.
- In the Explorer panel, expand and select Variables. Click New, then Create Custom Variable.
- Name and API Name: `LifetimeValue`. Data Type: Number. Description: The value of Lifetime_Value__c from the Contact record. Default value: 0. Click Create.

### 5. Step 4: Populate the variable in Script view

- Select the Experience Management subagent in the Explorer panel and switch to Script view.
- Find the `Get_Customer_Details` reasoning action by searching for `Get_Customer_Details: @actions.Get_Customer_Details`.
- After the line with `memberNumber = ...`, paste `set @variables.LifetimeValue = @outputs.contact.data.Lifetime_Value__c`. Indent it to match the two instruction lines above it.
- Click Save and switch back to Canvas view. The agent now stores the customer's lifetime value whenever it fetches the customer record.

### 6. Step 5: Help the agent find the right subagent

- When a customer replies with an email address, the agent should understand that the customer is being verified, not just chatting.
- Select the Agent Router subagent and switch to Script view. After the line `Select the best tool to call based on conversation history and user's intent.`, add the instruction: If the customer is providing their email and membership number, run `{!@actions.go_to_Experience_Management}`.
- This instruction helps the agent route correctly. Then switch back to Canvas.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce determinism | Using variables, conditional statements and action filtering so business rules and data drive the agent's path, while the LLM handles conversation and reasoning within that path. |
| Get Customer Details flow | The flow the CC Service Agent uses to look up a customer's Contact record by email and member number. |
| `Lifetime_Value__c` | A custom Contact field holding a customer's lifetime value. Coral Cloud uses it to sort customers into Platinum and Gold tiers. |
| EinsteinServiceAgent User | The agent user whose permissions, here through the Service Agent Permissions permission set, determine which data the agent can see. |
| Agent variable | A global value that any subagent can read and set. The example is `LifetimeValue`, a Number with a default of 0. |
| Script view | The Agentforce Builder view where you edit an agent's instructions and actions as script, for example to set variables. |
| Agent Router subagent | The subagent that routes a conversation to the right subagent based on conversation history and the user's intent. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Store lifetime value in the variable

```
Get_Customer_Details: @actions.Get_Customer_Details
    ...
    memberNumber = ...
    set @variables.LifetimeValue = @outputs.contact.data.Lifetime_Value__c
```

### Routing instruction for the Agent Router subagent

```
Select the best tool to call based on conversation history and user's intent.
If the customer is providing their email and membership number, run {!@actions.go_to_Experience_Management}.
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain Agentforce determinism and name its tools: variables, conditional if statements and action filtering.
- [ ] List the steps to add `Lifetime_Value__c` to the Get Customer Details flow: deactivate, add field, save as new version, activate.
- [ ] Know that saving the flow as a new flow preserves the original for other agents.
- [ ] Grant the EinsteinServiceAgent User read access to the custom field through the Service Agent Permissions permission set.
- [ ] Create the `LifetimeValue` Number variable with a default of 0, and remember that variables are global.
- [ ] Recall the `set @variables.LifetimeValue = @outputs.contact.data.Lifetime_Value__c` line and where it goes.
- [ ] Recall the Agent Router instruction for email and membership number.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How can you update the Get Customer Details flow to return a customer's birthdate?

- [ ] A. In the Get Contact by Email and Member Number element, click Add Field, then select Date.
- [x] **B. In the Get Contact by Email and Member Number element, click Add Field, then select Birthdate.** ✅
- [ ] C. Create a new element that returns an Account. Then, click Add Field and select Birthdate.
- [ ] D. Hard-code a birthdate so everyone is treated equally.

**Answer:** B

> [!TIP]
>
> **Why:** You add fields to the existing Get Contact by Email and Member Number element with Add Field, and you select the actual Contact field, Birthdate. `Date` is a data type, not a field. An Account element is the wrong object. Hard-coding a value would return wrong data.

### Question 2

You've added a new field, Preferred_Name__c, to your Contact object. You want to update your agent to ensure customers are always greeted by their preferred name. How do you ensure your agent can access the new field?

- [ ] A. No extra steps required! Your agent user already has read access to the entire Contact object.
- [x] **B. Grant your agent user read access to Preferred_Name__c on the Contact object.** ✅
- [ ] C. Create a variable to store the output of Preferred_Name__c.
- [ ] D. Give your agent user read access to the CustomerNames object.

**Answer:** B

> [!TIP]
>
> **Why:** Users, including the agent user, do not automatically get access to custom fields. You must grant field-level read access. A variable only stores a value after the agent can already see it. No CustomerNames object is involved.

### Question 3

Which Contact field holds the customer's lifetime value that Coral Cloud uses to sort customers into Platinum and Gold tiers?

- [x] **A. `Lifetime_Value__c`** ✅
- [ ] B. `Tier__c`
- [ ] C. `MemberNumber__c`
- [ ] D. `Credits__c`

**Answer:** A

> [!TIP]
>
> **Why:** The unit uses the custom Contact field `Lifetime_Value__c`. The other fields are not mentioned.

### Question 4

Before editing the Get Customer Details flow, what must you do?

- [ ] A. Delete the flow
- [x] **B. Click Deactivate to enable editing** ✅
- [ ] C. Create a new agent version
- [ ] D. Assign a new permission set

**Answer:** B

> [!TIP]
>
> **Why:** An active flow can't be edited, so you click Deactivate first. After you save a new version, you activate it.

### Question 5

What happens to other agents that use the Get Customer Details flow once you activate V2?

- [ ] A. They keep using V1 automatically
- [ ] B. They stop working
- [x] **C. They now use the new version** ✅
- [ ] D. They are unaffected until they are republished

**Answer:** C

> [!TIP]
>
> **Why:** Any agent that uses the flow now uses the new version. To preserve the original behavior for existing agents, save the modified flow as a new flow.

### Question 6

Where do you grant the agent user read access to `Lifetime_Value__c`?

- [x] **A. In the Service Agent Permissions permission set assigned to the EinsteinServiceAgent User, under Object Settings > Contacts** ✅
- [ ] B. In the flow's Get Records element
- [ ] C. In the Agent Router subagent
- [ ] D. In the variable's description

**Answer:** A

> [!TIP]
>
> **Why:** You open the agent user, go to Permission Set Assignments, select Service Agent Permissions, then use Object Settings > Contacts > Edit to grant read access to the field.

### Question 7

Which statements about the `LifetimeValue` agent variable are true?

- [x] **A. It is global, so any subagent can read and set it** ✅
- [ ] B. It is specific to the Experience Management subagent
- [x] **C. Its data type is Number with a default value of 0** ✅
- [ ] D. It is created through Setup > Flows

**Answer:** A, C

> [!TIP]
>
> **Why:** Agentforce variables are global, not subagent-specific. `LifetimeValue` is a Number with default 0. You create it in the Agentforce Studio Canvas under Variables, not in Flows.

### Question 8

Which line populates the variable from the flow output?

- [x] **A. `set @variables.LifetimeValue = @outputs.contact.data.Lifetime_Value__c`** ✅
- [ ] B. `set @outputs.contact = @variables.LifetimeValue`
- [ ] C. `run @actions.LifetimeValue`
- [ ] D. `memberNumber = @variables.LifetimeValue`

**Answer:** A

> [!TIP]
>
> **Why:** In Script view, under the `Get_Customer_Details` reasoning action, you set the variable from the action's output. The other options reverse the assignment or don't set the variable.

### Question 9

Why add an instruction to the Agent Router subagent about email and membership number?

- [ ] A. To grant field permissions
- [x] **B. To make the agent understand the customer is being verified and route to `go_to_Experience_Management`** ✅
- [ ] C. To deactivate the flow
- [ ] D. To store the lifetime value

**Answer:** B

> [!TIP]
>
> **Why:** The instruction tells the router that when the customer supplies their email and membership number, it should run `{!@actions.go_to_Experience_Management}` instead of treating the reply as casual chat.

### Question 10

In Agentforce determinism, what is the division of responsibility?

- [ ] A. The LLM decides the business rules and data decides the wording
- [x] **B. Your rules and data drive the agent's path, and the LLM handles conversation and reasoning within that path** ✅
- [ ] C. Only the LLM controls actions
- [ ] D. Variables are disabled

**Answer:** B

> [!TIP]
>
> **Why:** Determinism uses variables, conditionals and action filtering to enforce rules. The LLM still handles conversation and reasoning inside that path.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | A |
| 4 | B |
| 5 | C |
| 6 | A |
| 7 | A, C |
| 8 | A |
| 9 | B |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Give Your Agent More Information with Flows, Actions, and Permissions](https://trailhead.salesforce.com/content/learn/modules/programmatic-instructions-in-agentforce/give-your-agent-more-information-with-flows-actions-and-permissions)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Programmatic Instructions in Agentforce**](../README.md) · [↪️ Next **2️⃣ Use Conditional Logic to Send the Right Prompt for Each Context**](../02-use-conditional-logic-to-send-the-right-prompt-for-each-cont/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
