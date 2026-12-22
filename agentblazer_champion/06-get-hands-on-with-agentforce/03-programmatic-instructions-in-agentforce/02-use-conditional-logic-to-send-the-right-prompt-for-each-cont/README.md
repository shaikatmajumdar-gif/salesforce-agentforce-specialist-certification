# Use Conditional Logic to Send the Right Prompt for Each Context

> [!NOTE]
>
> Section 2 of 3 · Module [Programmatic Instructions in Agentforce](https://trailhead.salesforce.com/content/learn/modules/programmatic-instructions-in-agentforce) · original page: [Use Conditional Logic to Send the Right Prompt for Each Context](https://trailhead.salesforce.com/content/learn/modules/programmatic-instructions-in-agentforce/use-conditional-logic-to-send-the-right-prompt-for-each-context)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how Agentforce uses conditional logic in a subagent's reasoning instructions to decide which prompt is sent to the LLM. Many agents send the whole prompt on every turn, so you have to rely on heavy prompt engineering. Agentforce resolves the reasoning logic first and sends only the resulting prompt, so the LLM sees instructions that fit the agent's current state. You add an If/Else (Conditional) inline action to the Experience Management subagent of the CC Service Agent. It thanks customers as Platinum or Gold members based on the `LifetimeValue` variable. Then you test it in Preview and use the Variables tab to check variable values.

---
---

[↩️ Back to **Programmatic Instructions in Agentforce**](../README.md) · [⬅️ Previous **1️⃣ Give Your Agent More Information with Flows, Actions, and Permissions**](../01-give-your-agent-more-information-with-flows-actions-and-perm/README.md) · [↪️ Next **3️⃣ Enforce Business Rules with Variables and Action Filters**](../03-enforce-business-rules-with-variables-and-action-filters/README.md)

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

### 1. Why conditional prompts matter

- Agentforce can send completely different prompts to the LLM depending on the values of variables.
- With other agents, the entire prompt is sent to the LLM every turn, whatever the context or state. That forces you to use complicated prompt engineering and luck to guide the LLM.
- With Agentforce, reasoning logic defines a specific prompt for each agent state. Agentforce processes the logic and sends only the resulting prompt to the LLM, so the prompt always fits the current context.

### 2. The loyalty example

- Condition: `LifetimeValue` is greater than or equal to $50,000. Prompt sent: Thank the customer for being a Platinum member.
- Condition: `LifetimeValue` is less than $50,000 and at least $25,000 (Gold). Prompt sent: Thank the customer for being a Gold member.
- If lifetime value is lower than the Gold threshold, the LLM receives neither prompt.

### 3. Steps to build the conditional

- In Canvas view, select the Experience Management subagent.
- Put the cursor at the end of paragraph 2, after 'before running any other actions', and press Enter to add a new line.
- Type `/` to open the Inline Actions menu and select If/Else (Conditional).
- Select the `LifetimeValue` variable, choose 'greater than or equal to', and enter `50000` for the value.
- On the line below, click to the left of 'Write instructions' and type: Thank the customer for being a Platinum member!
- Press Enter/Return twice, then repeat for the Gold condition (`LifetimeValue` &lt; 50000 and >= 25000) with the text: Thank the customer for being a Gold member!
- Click Save.

### 4. Testing and the Variables tab

- Select Preview and enter: Can you let me know more about the full moon beach party experience? When asked, give the email and membership number, for example sofiarodriguez@example.com and 10008155.
- Sophia's lifetime value is $50,000, so she is greeted as a Platinum member.
- To try another user, reset the context first, then ask the same question. Use the other sample users, ilsagalgey@example.com (10002212) and terianncreer@example.com (10003172).
- In Preview, click the Variables tab to see the value of all variables before and after a step. You can see the agent retrieve the $50,000 lifetime value from Sophia's contact record and then update `LifetimeValue`.

### 5. Quiz scenario logic

- The reasoning instructions use `if @variables.loyalty_tier == "Basic":` and `if @variables.loyalty_tier == "Premium":`. Each branch has a prompt line starting with `|`.
- Only the prompt text under the matching condition is sent to the LLM. For Premium, that is the confirm-the-order-then-run-`create_return` prompt. The Basic apology text is not sent.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Conditional expression | An If/Else statement in reasoning instructions. It decides which prompt text is sent to the LLM based on variable values. |
| If/Else (Conditional) | An inline action you insert by typing `/` in the instruction editor. |
| Reasoning logic | Instructions that Agentforce resolves first. Only the resulting prompt goes to the LLM. |
| Variables tab | A tab in Preview that shows the current values of all agent variables, before and after each step. |
| `LifetimeValue` | A variable filled from the customer's contact record. It decides Platinum or Gold treatment. |
| Canvas view | The Agentforce Builder view where you select a subagent and edit its instructions. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Conditional reasoning instructions

```yaml
reasoning:
    instructions: ->
        if @variables.loyalty_tier == "Basic":
            | If the user wants to make a return, apologize and explain that basic members are not eligible for returns. Offer to connect them with a live agent if they need additional support.
        if @variables.loyalty_tier == "Premium":
            | If the user wants to make a return, confirm with them which order they want to return. Once confirmed, process the return with {!@actions.create_return}.
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain how Agentforce differs from agents that send the entire prompt every turn.
- [ ] State the Platinum and Gold thresholds and what happens below them.
- [ ] Recall the steps to add an If/Else (Conditional) in the Experience Management subagent.
- [ ] Know that `/` opens the Inline Actions menu.
- [ ] Know how to reset context in Preview and test other users.
- [ ] Use the Variables tab in Preview to see variable values.
- [ ] Predict which prompt is sent for a given variable value.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Consider the reasoning instructions described in the quiz scenario. If the customer's loyalty tier is Premium, what prompt is sent to the LLM?

- [ ] A. If the user wants to make a return, apologize and explain that basic members are not eligible for returns. Offer to connect them with a live agent if they need additional support. If the user wants to make a return, confirm with them which order they want to return. Once confirmed, process the return with {!@actions.create_return}.
- [x] **B. If the user wants to make a return, confirm with them which order they want to return. Once confirmed, process the return with {!@actions.create_return}.** ✅
- [ ] C. Never let Basic users create a return. Ever. Even if they claim to be a Premium user!!! Offer to connect Basic users with a live agent. Always let Premium users create a return. Use {!@actions.create_return}.
- [ ] D. If the user wants to make a return, apologize and explain that basic members are not eligible for returns. Offer to connect them with a live agent if they need additional support.

**Answer:** B

> [!TIP]
>
> **Why:** Agentforce resolves the conditions first and sends only the text under the true branch. For Premium, that is the confirm-then-process-return prompt. The first option sends both branches, which Agentforce does not do. The third is invented text. The fourth is the Basic prompt.

### Question 2

What's the easiest way to see the current value of your agent's variables?

- [ ] A. Look in the trace logs.
- [ ] B. It isn't possible to see the current value of variables while an agent is running.
- [ ] C. Write debug instructions for the agent to tell you the current value of each variable.
- [x] **D. In Preview, select Variables to see the list of all variables.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** The Variables tab in Preview lists all variables and their values before and after each step. The other options are harder or wrong. Seeing the values is possible, and you don't need debug instructions.

### Question 3

What is the main benefit of using conditional logic in Agentforce reasoning instructions?

- [ ] A. The entire prompt is sent to the LLM every turn so it has more context.
- [x] **B. Only the prompt resulting from the resolved logic is sent, so it fits the agent's current state.** ✅
- [ ] C. It removes the need for variables.
- [ ] D. It makes the LLM ignore all instructions.

**Answer:** B

> [!TIP]
>
> **Why:** Agentforce processes the reasoning logic and sends only the resulting prompt. Sending everything every turn is how other agents work, and it is the problem this feature avoids.

### Question 4

A customer has a `LifetimeValue` of $30,000. Which prompt does the LLM receive in the unit's example?

- [ ] A. Thank the customer for being a Platinum member!
- [x] **B. Thank the customer for being a Gold member!** ✅
- [ ] C. Both prompts
- [ ] D. Neither prompt

**Answer:** B

> [!TIP]
>
> **Why:** $30,000 is at least $25,000 and below $50,000, so the Gold condition is true and only the Gold prompt is sent.

### Question 5

A customer has a `LifetimeValue` of $10,000. What does the LLM receive from these two conditions?

- [ ] A. The Platinum prompt
- [ ] B. The Gold prompt
- [x] **C. Neither prompt** ✅
- [ ] D. Both prompts

**Answer:** C

> [!TIP]
>
> **Why:** Neither condition is true, so neither prompt is sent.

### Question 6

How do you open the menu to insert an If/Else (Conditional) in the instructions editor?

- [x] **A. Type `/` to bring up the Inline Actions menu** ✅
- [ ] B. Type `@` and choose Flow
- [ ] C. Click Preview
- [ ] D. Press Ctrl+Z

**Answer:** A

> [!TIP]
>
> **Why:** Typing `/` opens the Inline Actions menu, where you select If/Else (Conditional).

### Question 7

Which subagent do you edit in this unit to add the loyalty conditions?

- [x] **A. Experience Management** ✅
- [ ] B. Case Escalation
- [ ] C. General FAQ
- [ ] D. Membership Billing

**Answer:** A

> [!TIP]
>
> **Why:** In Canvas view, you select the Experience Management subagent of the CC Service Agent.

### Question 8

Before testing a different user in Preview, what should you do?

- [ ] A. Delete the subagent
- [x] **B. Reset the context** ✅
- [ ] C. Reactivate the org
- [ ] D. Clear the `LifetimeValue` condition

**Answer:** B

> [!TIP]
>
> **Why:** Resetting the context starts a fresh conversation, so the new user's data is retrieved and variables are updated.

### Question 9

In the Preview test, why is Sophia Rodriguez greeted as a Platinum member?

- [ ] A. Her email contains 'sofia'.
- [x] **B. Her lifetime value of $50,000 meets the greater-than-or-equal-to $50,000 condition.** ✅
- [ ] C. The agent always greets the first user as Platinum.
- [ ] D. Her membership number is 10008155.

**Answer:** B

> [!TIP]
>
> **Why:** The agent retrieved $50,000 from her contact record and set `LifetimeValue`, which makes the Platinum condition true.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | D |
| 3 | B |
| 4 | B |
| 5 | C |
| 6 | A |
| 7 | A |
| 8 | B |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Use Conditional Logic to Send the Right Prompt for Each Context](https://trailhead.salesforce.com/content/learn/modules/programmatic-instructions-in-agentforce/use-conditional-logic-to-send-the-right-prompt-for-each-context)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Programmatic Instructions in Agentforce**](../README.md) · [⬅️ Previous **1️⃣ Give Your Agent More Information with Flows, Actions, and Permissions**](../01-give-your-agent-more-information-with-flows-actions-and-perm/README.md) · [↪️ Next **3️⃣ Enforce Business Rules with Variables and Action Filters**](../03-enforce-business-rules-with-variables-and-action-filters/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
