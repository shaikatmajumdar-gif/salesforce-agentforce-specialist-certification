# Enforce Business Rules with Variables and Action Filters

> [!NOTE]
>
> Section 3 of 3 · Module [Programmatic Instructions in Agentforce](https://trailhead.salesforce.com/content/learn/modules/programmatic-instructions-in-agentforce) · original page: [Enforce Business Rules with Variables and Action Filters](https://trailhead.salesforce.com/content/learn/modules/programmatic-instructions-in-agentforce/enforce-business-rules-with-variables-and-action-filters)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how to make an Agentforce agent reward loyal customers while following business rules deterministically. You build an `IssueResortCredit` action backed by a flow. You give the agent user access to the `Credit__c` object. You add loyalty-specific instructions: a $500 credit for Platinum customers and a $250 credit for Gold customers. You then test the result with the sample customer Sofia. Prompt instructions alone are not deterministic, so a persuasive customer could get extra credits. To prevent that, you create a Boolean variable, `isCreditIssued`, with a default of False. You add an action filter (Available when) so the LLM can see `IssueResortCredit` only when `isCreditIssued == False` and `LifetimeValue >= 25000`. A follow-up action then sets `isCreditIssued` to True after the credit is issued. The unit takes about 10 minutes.

---
---

[↩️ Back to **Programmatic Instructions in Agentforce**](../README.md) · [⬅️ Previous **2️⃣ Use Conditional Logic to Send the Right Prompt for Each Context**](../02-use-conditional-logic-to-send-the-right-prompt-for-each-cont/README.md)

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

### 1. Learning objectives and the big idea

- Enforce business rules by filtering actions from the LLM.
- Set a variable's default value so that conditional checks work correctly.
- Goal: the agent issues a $500 resort credit to Platinum customers and a $250 resort credit to Gold customers, using an `IssueResortCredit` action plus loyalty-specific instructions.
- Prompt instructions alone are not deterministic, so other agents are vulnerable to LLM mistakes or extra-convincing customers. Agentforce action filtering enforces business rules deterministically.

### 2. Create the IssueResortCredit action

- In the Explorer panel, in Canvas view, select the plus icon next to the Experience Management subagent, then select +New Action.
- Name: `IssueResortCredit`. Description: 'Issue resort credit using the ContactId and provided amount.' Click Create and Open.
- Reference Action Type: Flow. Reference Action: Issue Resort Credit.
- In Inputs and Outputs, check these boxes: `amount` input (Require Input to execute action), `contactId` input (Require Input to execute action), and `creditID` output (Show in conversation). Then click Save.

### 3. Grant the agent user permissions to Credit__c

- From Setup, use Quick Find to open Users, then click the EinsteinServiceAgent User username.
- Click Permission Set Assignments, select Service Agent Permissions, then under Apps select Object Settings.
- Select Credits (the `Credit__c` object) and click Edit.
- Enable the Read and Create object permissions, and grant edit access to the Amount and Contact fields. Then click Save.
- Without these permissions, the agent user cannot create credit records.

### 4. Update the agent with loyalty-specific credit amounts

- In Agentforce Builder, open the CC Service Agent and select the Experience Management subagent in Canvas view.
- In the reasoning instructions, expand the `If LifetimeValue >= 50000` block. At the end of 'Thank the customer for being a Platinum member!', type a space and 'If the action'. Then type @, select Actions, and select `IssueResortCredit`.
- Finish the sentence: 'is available, issue the customer a $500 resort credit. Tell them about the resort credit!'
- Repeat for Gold members (lifetime value between $25,000 and $50,000) with a $250 credit. Then click Save.

### 5. Test the resort credit action

- In Preview, accept the simulator reset if prompted. Enter: 'Can you let me know more about the full moon beach party experience?'
- When asked, reply: 'I am sofiarodriguez@example.com and my membership number is 10008155.'
- The agent should thank Sofia for being a Platinum member and say she received a $500 resort credit.
- To verify, open the App Launcher, then Contacts, then Sofia Rodriguez. On the Related tab, scroll to Credits and confirm the $500 credit.

### 6. Why action filtering is needed

- With only conditional instructions, `IssueResortCredit` is always available to the LLM. A customer could ask for 5 more credits.
- Action filtering hides the action from the LLM when business conditions are not met.
- If lifetime value is below $25,000, or the user has already received a credit this session, the LLM never sees the action, so it cannot issue credits to ineligible customers by accident or persuasion.

### 7. Create the isCreditIssued variable

- In the Explorer panel, click Variables, then New, then Create Custom Variable.
- Name and API Name: `isCreditIssued`. Data Type: Boolean. Default value: False. Description: 'Whether the customer has already been issued a resort credit this session.' Click Create.
- Agentforce automatically sets Boolean variables to False if no default is specified. You set it explicitly anyway, so coworkers can easily understand the conditional logic when they update the agent.
- Setting a default value therefore helps conditional checks work correctly and keeps the agent readable.

### 8. Add the filter and follow-up action

- In Canvas view, select the Experience Management subagent and scroll to Actions Available for Reasoning. Expand `IssueResortCredit`, click next to its label, and click Add filter.
- Next to Available when, select `isCreditIssued` and create `Available When isCreditIssued == False`.
- Click to the right of the False block so the Add to block widget appears, click And, and create `And LifetimeValue >= 25000`.
- Click after the text `creditID` so the 'Add to block: Follow-up action' widget appears. Click Follow-up action, then Set a variable. Select `isCreditIssued`, select True, and click Save.
- Result: the LLM sees the action only if lifetime value is $25,000 or more and no credit has been issued yet this session.

### 9. Limits and takeaways

- `isCreditIssued` resets to False every session, so the agent could issue a credit in each new session.
- In production, use a more restrictive method, such as a flow that checks whether the customer has already been issued a credit for the current resort stay.
- With each conversation turn, Agentforce follows your defined logic to build a tailored prompt and identify eligible actions. It sends only the appropriate content to the LLM.
- This preserves the agent's reasoning and conversational abilities while keeping rewards within strict guardrails.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Action filtering | Hiding an action from the LLM unless defined conditions are met, so business rules are enforced deterministically rather than by prompt instructions. |
| Available when | The condition on an action that must be true for the LLM to see and use the action. |
| `isCreditIssued` | A custom Boolean variable, default False, that tracks whether a resort credit has already been issued in the current session. |
| Follow-up action | A step added after an action's output (here after `creditID`) that runs afterward, for example Set a variable. |
| `IssueResortCredit` | A flow-based action that issues resort credit given a `contactId` and an `amount`. |
| `Credit__c` | The Credits custom object. The agent user needs Read and Create permissions on it, plus edit access to the Amount and Contact fields. |
| Deterministic | Behavior that is guaranteed by logic, unlike prompt instructions, which the LLM may not follow reliably. |
| Default value | The initial value of a variable. Set it explicitly for Boolean variables so conditional logic is clear, even though Agentforce defaults Booleans to False. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Quiz scenario: action filter with two conditions

```
available when @variables.customerVerified == True and @variables.officeOpen == True
```

### Illustrative filter for IssueResortCredit (built in Canvas as Available When blocks)

```
Available When isCreditIssued == False
And LifetimeValue >= 25000
Follow-up action: Set a variable -> isCreditIssued = True
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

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

## 📝 Quiz

### Question 1

In the quiz scenario, under what conditions is the escalation subagent sent to the LLM?

- [ ] A. The escalation subagent is always sent to the LLM. The LLM has instructions and can figure out when to escalate.
- [x] **B. When the user is verified and the support desk is open.** ✅
- [ ] C. When the customer is verified.
- [ ] D. When the support desk is open, and the customer has demanded to speak to a support rep.

**Answer:** B

> [!TIP]
>
> **Why:** The available when clause joins `@variables.customerVerified == True` and `@variables.officeOpen == True` with `and`, so both must be true. The first option is wrong because the filter prevents it from always being sent. The third option ignores the office-open condition. The fourth option invents a condition about the customer demanding a rep.

### Question 2

If you're using a variable to make a conditional check, why should you set the variable's default value?

- [x] **A. To ensure the conditional statements work correctly, and so other people who update your agent can easily understand your logic.** ✅
- [ ] B. You shouldn't set the default value, because Agentforce sets a default value if you don't provide one.
- [ ] C. To ensure Agentforce runs your conditional checks when it processes the prompt.
- [ ] D. Because default values are required when you create a variable.

**Answer:** A

> [!TIP]
>
> **Why:** An explicit default makes conditional checks behave correctly and makes the logic clear to coworkers. Agentforce does default Booleans to False, but being explicit is still recommended. Defaults are not required, and they do not decide whether conditionals run.

### Question 3

Why use an action filter instead of only prompt instructions to limit how many credits are issued?

- [x] **A. Prompt instructions are not deterministic, so the LLM might make mistakes or be persuaded.** ✅
- [ ] B. Action filters make the LLM faster.
- [ ] C. Prompt instructions cannot mention actions.
- [ ] D. Action filters remove the need for flows.

**Answer:** A

> [!TIP]
>
> **Why:** Filtering removes the action from what the LLM can see, so the rule is enforced deterministically. Prompt instructions can be ignored or overridden by an extra-convincing customer. Prompt instructions can reference actions (with @), and the action still runs a flow.

### Question 4

Which filter makes `IssueResortCredit` available to the LLM in this unit?

- [x] **A. `isCreditIssued == False` and `LifetimeValue >= 25000`** ✅
- [ ] B. `isCreditIssued == True` or `LifetimeValue >= 25000`
- [ ] C. `isCreditIssued == False` and `LifetimeValue >= 50000`
- [ ] D. `LifetimeValue < 25000`

**Answer:** A

> [!TIP]
>
> **Why:** The action is available only if no credit has been issued this session and lifetime value is at least $25,000, which covers both Gold and Platinum customers. The 50000 threshold would exclude Gold members. The other options allow ineligible customers or customers who already received a credit.

### Question 5

How does the agent stop issuing additional credits after the first one in a session?

- [x] **A. A follow-up action after `creditID` sets `isCreditIssued` to True, which makes the filter hide the action.** ✅
- [ ] B. The flow deletes the action.
- [ ] C. The LLM is told to refuse in the prompt.
- [ ] D. The `Credit__c` permissions are removed automatically.

**Answer:** A

> [!TIP]
>
> **Why:** The follow-up Set a variable step changes `isCreditIssued` to True. The filter requires `isCreditIssued == False`, so the action is hidden from the LLM for the rest of the session.

### Question 6

Which permissions does the agent user (EinsteinServiceAgent User) need on `Credit__c` for this unit?

- [x] **A. Read and Create object permissions, plus edit access to the Amount and Contact fields** ✅
- [ ] B. Delete and Modify All only
- [ ] C. No permissions, because flows ignore security
- [ ] D. Read access on the Contact object only

**Answer:** A

> [!TIP]
>
> **Why:** The unit grants Read and Create on Credits through the Service Agent Permissions permission set, and field edit access to Amount and Contact. That lets the agent create the credit records.

### Question 7

What is a limitation of the `isCreditIssued` variable as built here?

- [x] **A. It resets to False every session, so a credit could be issued in each new session.** ✅
- [ ] B. It can never be set to True.
- [ ] C. It only works for Platinum customers.
- [ ] D. It requires a Text data type.

**Answer:** A

> [!TIP]
>
> **Why:** Because the variable is session-scoped, each new session starts at False. In production, use a flow that checks whether the customer already received a credit for the current resort stay.

### Question 8

Which of these are true about the `isCreditIssued` variable setup? (Select all that apply.)

- [x] **A. Its data type is Boolean.** ✅
- [x] **B. Its default value is set to False explicitly.** ✅
- [x] **C. Agentforce would set it to False anyway if no default were specified.** ✅
- [ ] D. Its default value must be True for the filter to work.

**Answer:** A, B, C

> [!TIP]
>
> **Why:** It is a Boolean with an explicit False default. Agentforce would also default a Boolean to False, but the explicit default aids readability. A True default would hide the action from the start, so it is wrong.

### Question 9

Which customers should receive the $250 credit in this unit's instructions?

- [x] **A. Gold members, with lifetime value between $25,000 and $50,000** ✅
- [ ] B. Platinum members, with lifetime value of $50,000 or more
- [ ] C. All customers
- [ ] D. Customers with lifetime value below $25,000

**Answer:** A

> [!TIP]
>
> **Why:** Platinum members (`LifetimeValue >= 50000`) get $500. Gold members, with lifetime value between $25,000 and $50,000, get $250. Customers below $25,000 are not eligible, and the filter hides the action from them.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | A |
| 4 | A |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | A, B, C |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Enforce Business Rules with Variables and Action Filters](https://trailhead.salesforce.com/content/learn/modules/programmatic-instructions-in-agentforce/enforce-business-rules-with-variables-and-action-filters)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Programmatic Instructions in Agentforce**](../README.md) · [⬅️ Previous **2️⃣ Use Conditional Logic to Send the Right Prompt for Each Context**](../02-use-conditional-logic-to-send-the-right-prompt-for-each-cont/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
