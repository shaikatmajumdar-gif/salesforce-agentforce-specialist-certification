# Build a Service Agent with Agentforce Builder

> [!NOTE]
>
> Section 2 of 5 · Superbadge [Superbadge: Agentforce Service Agents](https://trailhead.salesforce.com/content/learn/superbadges/superbadge-agentforce-service-agents) · original page: [Build a Service Agent with Agentforce Builder](https://trailhead.salesforce.com/content/learn/superbadges/superbadge-agentforce-service-agents/build-a-service-agent-with-agentforce-builder)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on superbadge challenge (about 25 minutes, +500 points). You use the new Agentforce Builder in Agentforce Studio to create a service agent named Luna. You start from the Agentforce Service Agent template, assign the existing user EinsteinServiceAgent User, write a description of Luna's role, delete six subagents you don't need, and then save, commit and activate the agent. Later units continue with this same agent, so it must be configured correctly before you move on. This is not a step-by-step challenge. You need to know what to configure and why.

---
---

[↩️ Back to **Superbadge: Agentforce Service Agents**](../README.md) · [⬅️ Previous **1️⃣ Get Ready for the Superbadge: Agentforce Service Agents**](../01-get-ready-for-the-superbadge-agentforce-service-agents/README.md) · [↪️ Next **3️⃣ Improve FAQ Prompt Templates**](../03-improve-faq-prompt-templates/README.md)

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

### 1. Goal of the challenge

- Create an agent named `Luna` in Agentforce Builder, which is in Agentforce Studio.
- Luna's role is to help customers discover resort experiences and book sessions, particularly during the film festival.
- Superbadges are not step-by-step. They test your skills on a realistic business problem in your own hands-on org.
- You keep working with Luna in the following units, so the configuration must be right before you continue.

### 2. Creating the agent

- Start from the Agentforce Service Agent template. It comes with predefined subagents, which gets you started quickly.
- Assign the existing user `EinsteinServiceAgent User` as the agent's user.
- Set the agent description to summarize Luna's role. Any description is accepted. The sample is: This is Luna, an agent that helps customers discover resort experiences and book sessions seamlessly, particularly during the film festival.

### 3. Simplifying subagents

- Delete the subagents Luna does not need to keep it simple.
- The six to delete are: Service Customer Verification, Case Management, Account Management, Reservation Management, Delivery Issues, and Order Inquiries.
- Any subagents from the template that are not on this list stay in place.

### 4. Saving, committing and activating

- Luna must be saved, committed and active in Agentforce Studio before you check the challenge.
- The checker may not detect the active agent right away, because metadata changes can take a short time to propagate in the org. Wait a moment and check again.
- If the problem continues, deactivate Luna and then reactivate it in Agentforce Studio to refresh its status.

### 5. Resources

- The unit points to the Salesforce Help article Agentforce Service Agents Superbadge: Trailhead Help and Troubleshooting Guide.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce Builder | The tool in Agentforce Studio used to create and configure agents, including their subagents. |
| Agentforce Studio | The workspace where you build, save, commit and activate agents. |
| Agentforce Service Agent template | A starting template for a service agent that includes predefined subagents. |
| Subagent | A predefined area of the agent's capability, such as Case Management. You can delete the ones the agent doesn't need. |
| EinsteinServiceAgent User | The existing user assigned as the agent's user for Luna. |
| Luna | The agent built in this challenge. It helps customers discover resort experiences and book sessions, especially during the film festival. |
| Metadata propagation delay | A short delay before changes to the agent are detected by the challenge checker. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Create the agent named Luna in Agentforce Builder in Agentforce Studio.
- [ ] Select the Agentforce Service Agent template.
- [ ] Assign the existing user EinsteinServiceAgent User.
- [ ] Write a description summarizing Luna's role (resort experiences and session booking during the film festival).
- [ ] Delete the six listed subagents: Service Customer Verification, Case Management, Account Management, Reservation Management, Delivery Issues, Order Inquiries.
- [ ] Save, commit and activate Luna before checking the challenge.
- [ ] If the checker doesn't detect Luna, wait and retry, then deactivate and reactivate if needed.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which template should you select to create Luna?

- [x] **A. Agentforce Service Agent** ✅
- [ ] B. Agentforce Sales Agent
- [ ] C. Blank agent with no template
- [ ] D. Einstein Copilot template

**Answer:** A

> [!TIP]
>
> **Why:** The challenge says to select the Agentforce Service Agent template, which includes predefined subagents.

### Question 2

Which user should be assigned as Luna's agent user?

- [ ] A. Your own admin user
- [x] **B. EinsteinServiceAgent User** ✅
- [ ] C. Automated Process user
- [ ] D. Any new guest user

**Answer:** B

> [!TIP]
>
> **Why:** The challenge says to assign the existing user EinsteinServiceAgent User. You don't create a new user.

### Question 3

Which of the following subagents should be deleted from Luna? (Select all that apply.)

- [x] **A. Case Management** ✅
- [x] **B. Order Inquiries** ✅
- [x] **C. Delivery Issues** ✅
- [x] **D. Service Customer Verification** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** All four are on the delete list. The other two on the list are Account Management and Reservation Management.

### Question 4

How many subagents does the challenge tell you to delete?

- [ ] A. Three
- [ ] B. Four
- [x] **C. Six** ✅
- [ ] D. Eight

**Answer:** C

> [!TIP]
>
> **Why:** The list has six: Service Customer Verification, Case Management, Account Management, Reservation Management, Delivery Issues and Order Inquiries.

### Question 5

What state must Luna be in before you check the challenge?

- [ ] A. Saved only
- [x] **B. Saved, committed and active** ✅
- [ ] C. Deactivated
- [ ] D. Draft with no description

**Answer:** B

> [!TIP]
>
> **Why:** The note says Luna must be saved, committed and active in Agentforce Studio before you check the challenge.

### Question 6

The challenge checker doesn't detect the active agent right after activation. What should you do first?

- [ ] A. Delete Luna and recreate it
- [x] **B. Wait a moment and try again, because metadata changes can take time to propagate** ✅
- [ ] C. Create a new org
- [ ] D. Assign a different user

**Answer:** B

> [!TIP]
>
> **Why:** A brief delay is expected while metadata propagates. Only if the issue persists should you deactivate and reactivate Luna.

### Question 7

If the issue persists after waiting, what is the suggested fix?

- [x] **A. Temporarily deactivate and reactivate Luna in Agentforce Studio** ✅
- [ ] B. Re-enable the template
- [ ] C. Remove the agent description
- [ ] D. Delete all subagents

**Answer:** A

> [!TIP]
>
> **Why:** Deactivating and reactivating Luna refreshes the agent's status.

### Question 8

What must the agent description be?

- [ ] A. Exactly the sample text, or the check fails
- [x] **B. Any description that summarizes Luna's role. The sample text is optional.** ✅
- [ ] C. Left blank
- [ ] D. The name of the user

**Answer:** B

> [!TIP]
>
> **Why:** The challenge says you can enter any description you'd like, or use the sample, as long as it summarizes Luna's role.

### Question 9

Why is it important to configure Luna correctly in this unit?

- [ ] A. The agent is deleted after the challenge
- [x] **B. You continue working with this agent in the following units** ✅
- [ ] C. It is needed to pass the cookie consent
- [ ] D. Only the first unit uses agents

**Answer:** B

> [!TIP]
>
> **Why:** The challenge states that you'll continue working with Luna in the following units.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | A, B, C, D |
| 4 | C |
| 5 | B |
| 6 | B |
| 7 | A |
| 8 | B |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Build a Service Agent with Agentforce Builder](https://trailhead.salesforce.com/content/learn/superbadges/superbadge-agentforce-service-agents/build-a-service-agent-with-agentforce-builder)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Superbadge: Agentforce Service Agents**](../README.md) · [⬅️ Previous **1️⃣ Get Ready for the Superbadge: Agentforce Service Agents**](../01-get-ready-for-the-superbadge-agentforce-service-agents/README.md) · [↪️ Next **3️⃣ Improve FAQ Prompt Templates**](../03-improve-faq-prompt-templates/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
