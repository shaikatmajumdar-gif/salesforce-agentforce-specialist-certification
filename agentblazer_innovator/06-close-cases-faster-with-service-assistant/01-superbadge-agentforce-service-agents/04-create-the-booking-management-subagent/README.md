# Create the Booking Management Subagent

> [!NOTE]
>
> Section 4 of 5 · Superbadge [Superbadge: Agentforce Service Agents](https://trailhead.salesforce.com/content/learn/superbadges/superbadge-agentforce-service-agents) · original page: [Create the Booking Management Subagent](https://trailhead.salesforce.com/content/learn/superbadges/superbadge-agentforce-service-agents/create-the-booking-management-subagent)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on superbadge challenge (about 25 minutes, worth 500 points). You build a Booking Management subagent for the agent Luna so that it can handle guest booking requests. You create three actions that reference existing flows in the org: Get Booking, Adjust Booking and Cancel Booking. You then add reasoning instructions that guide Luna's behavior, and make sure Luna is saved, committed and active in Agentforce Studio before you check the challenge. The unit isn't step-by-step. The source gives the requirements, and you work out how to build them in Agentforce Builder. The source doesn't give values for the Subagent Name and Description fields, so choose clear ones, such as a name that includes Booking Management.

---
---

[↩️ Back to **Superbadge: Agentforce Service Agents**](../README.md) · [⬅️ Previous **3️⃣ Improve FAQ Prompt Templates**](../03-improve-faq-prompt-templates/README.md) · [↪️ Next **5️⃣ Deploy Agent and Route Conversations**](../05-deploy-agent-and-route-conversations/README.md)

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

### 1. Booking Management subagent

- Create a Booking Management subagent for the agent Luna to handle all booking-related guest requests.
- The subagent needs a Subagent Name and a Description. The source gives no exact values, so use a clear name and a description that covers checking, adjusting and canceling bookings.
- Luna must manage all booking-related interactions efficiently, so the subagent's scope is booking requests.

### 2. Agent actions

- Create three actions in Agentforce Builder and add them to the Booking Management subagent. Each one references an existing flow in the org.
- Get Booking uses the Get Booking flow to retrieve booking information.
- Adjust Booking uses the Adjust Booking flow to modify bookings, for example by changing the number of guests.
- Cancel Booking uses the Cancel Booking flow to handle cancellations.
- Configure the actions to prompt for required inputs, such as the Booking Record Number or the number of guests, and to display outputs correctly. The challenge doesn't validate this input/output mapping, but it is a highly recommended best practice.
- Configure the Cancel Booking action to require Luna to confirm with the user before canceling the booking.

### 3. Reasoning instructions

- Reasoning instructions aren't validated by the challenge, but they are a best practice for consistent behavior.
- Before checking, adjusting or canceling, Luna must verify the guest's Booking Record Number, which always begins with "B-". Luna prompts for it before running Get Booking.
- Get Booking then shares the Experience Name, Number of Guests and Status.
- Luna asks which action the guest wants, such as adding guests or canceling a booking.
- For a party-size change, Luna asks for the new total number of guests and invokes Adjust Booking with both the Booking Record Number and the updated guest count.
- For a cancellation, Luna restates the booking's Experience Name, asks the guest to confirm, and only then invokes Cancel Booking.
- After an adjustment or cancellation, Luna clearly states the outcome using the updated booking details.

### 4. Activation, testing and security

- Make sure Luna is saved, committed and active in Agentforce Studio before checking the challenge.
- If the checker doesn't detect the active agent, metadata changes may still be propagating. Wait a moment and retry. If that fails, deactivate and reactivate Luna to refresh its status.
- Test the subagent with representative booking scenarios before deploying to guests. The challenge doesn't validate this, but it confirms consistent behavior.
- When AI makes record changes, add security measures such as user identity verification. This isn't required here but is encouraged in real-world scenarios (see Maintain Trust with Agentforce Actions).


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Subagent | A topic-like unit of an Agentforce agent that groups the instructions and actions for one area of work, here booking management for Luna. |
| Luna | The Agentforce service agent in this superbadge that talks with guests about their bookings. |
| Agent action | A capability the agent can run, here one that references an existing flow in the org. |
| Booking Record Number | The identifier for a guest's booking. It always begins with "B-" and is required input for the booking actions. |
| Reasoning instructions | Natural-language guidance that shapes how a subagent decides what to ask and which actions to run. |
| Agentforce Builder | The tool used to create subagents and actions and to add them to the agent. |
| Agentforce Studio | The place where Luna must be saved, committed and active before you check the challenge. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Sample reasoning instructions for the subagent

```text
When a guest wants to check, adjust, or cancel a booking, first ask for their Booking Record Number (it always begins with "B-"). Then run Get Booking and share the Experience Name, Number of Guests, and Status. Ask which action the guest wants. To adjust, ask for the new total number of guests and run Adjust Booking with the Booking Record Number and the new guest count. To cancel, restate the Experience Name, ask the guest to confirm, and only then run Cancel Booking. After an adjustment or cancellation, state the outcome using the updated booking details.
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Create the Booking Management subagent for Luna with a name and description.
- [ ] Create the Get Booking, Adjust Booking and Cancel Booking actions from the existing flows.
- [ ] Add all three actions to the subagent.
- [ ] Configure inputs (Booking Record Number, number of guests) and outputs for the actions.
- [ ] Require confirmation on the Cancel Booking action.
- [ ] Add reasoning instructions: verify the "B-" number, ask for the desired action, confirm cancellations, and state the outcome.
- [ ] Test with representative booking scenarios.
- [ ] Save, commit and activate Luna in Agentforce Studio, then check the challenge. If it isn't detected, wait and retry, or deactivate and reactivate Luna.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which three actions should the Booking Management subagent have?

- [x] **A. Get Booking, Adjust Booking, Cancel Booking** ✅
- [ ] B. Create Booking, Update Case, Delete Account
- [ ] C. Get Booking, Create Lead, Cancel Case
- [ ] D. Find Guest, Adjust Booking, Refund Payment

**Answer:** A

> [!TIP]
>
> **Why:** The unit requires Get Booking, Adjust Booking and Cancel Booking, each referencing the existing flow of the same name.

### Question 2

What do the actions in this unit reference?

- [ ] A. Apex classes created from scratch
- [x] **B. Existing flows in the org** ✅
- [ ] C. External REST APIs
- [ ] D. Prompt templates only

**Answer:** B

> [!TIP]
>
> **Why:** The actions reference the existing Get Booking, Adjust Booking and Cancel Booking flows.

### Question 3

How does a Booking Record Number begin?

- [ ] A. BK-
- [x] **B. B-** ✅
- [ ] C. REC-
- [ ] D. 001

**Answer:** B

> [!TIP]
>
> **Why:** The source states that the Booking Record Number always begins with "B-".

### Question 4

Which details should Luna share after running Get Booking?

- [x] **A. Experience Name, Number of Guests, and Status** ✅
- [ ] B. Guest email, payment card and Status
- [ ] C. Only the Booking Record Number
- [ ] D. Experience Name and price only

**Answer:** A

> [!TIP]
>
> **Why:** The reasoning instructions say Luna shares the Experience Name, Number of Guests and Status.

### Question 5

A guest wants to change their party size. What should Luna pass to Adjust Booking?

- [ ] A. Only the new guest count
- [ ] B. Only the Booking Record Number
- [x] **C. The Booking Record Number and the updated total number of guests** ✅
- [ ] D. The Experience Name and the guest's email

**Answer:** C

> [!TIP]
>
> **Why:** Luna asks for the new total number of guests and invokes Adjust Booking with both the Booking Record Number and the updated guest count.

### Question 6

Before running Cancel Booking, what should Luna do?

- [ ] A. Cancel immediately to save time
- [x] **B. Restate the booking's Experience Name and ask the guest to confirm** ✅
- [ ] C. Ask for a credit card number
- [ ] D. Transfer the guest to a human agent

**Answer:** B

> [!TIP]
>
> **Why:** To cancel safely, Luna verifies the guest's intent by restating the Experience Name and asking for confirmation. The Cancel Booking action should also be configured to require confirmation.

### Question 7

Which statements about what the challenge validates are true?

- [ ] A. The reasoning instructions content is validated
- [ ] B. Testing with sample scenarios is validated
- [x] **C. The exact input/output mapping of the actions is not validated, but it is recommended** ✅
- [x] **D. Luna should be saved, committed and active before checking** ✅

**Answer:** C, D

> [!TIP]
>
> **Why:** The reasoning instructions, testing and exact input/output mapping aren't validated, though they are best practices. Luna does need to be saved, committed and active so the checker can see the configuration.

### Question 8

The challenge checker doesn't detect your active Luna agent. What should you do?

- [ ] A. Delete the subagent and recreate it
- [x] **B. Wait briefly for metadata to propagate and retry, then deactivate and reactivate Luna if needed** ✅
- [ ] C. Rename the flows
- [ ] D. Change the org's edition

**Answer:** B

> [!TIP]
>
> **Why:** The source notes that metadata changes can take a moment to propagate. If the issue persists, temporarily deactivate and reactivate Luna to refresh its status.

### Question 9

Which real-world safeguard is encouraged when AI makes record changes?

- [x] **A. User identity verification** ✅
- [ ] B. Removing all confirmations
- [ ] C. Allowing any guest to edit any booking
- [ ] D. Disabling the flows

**Answer:** A

> [!TIP]
>
> **Why:** The note recommends security measures such as user identity verification. It isn't required for the challenge, but it is encouraged in real-world use.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | B |
| 4 | A |
| 5 | C |
| 6 | B |
| 7 | C, D |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create the Booking Management Subagent](https://trailhead.salesforce.com/content/learn/superbadges/superbadge-agentforce-service-agents/create-the-booking-management-subagent)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Superbadge: Agentforce Service Agents**](../README.md) · [⬅️ Previous **3️⃣ Improve FAQ Prompt Templates**](../03-improve-faq-prompt-templates/README.md) · [↪️ Next **5️⃣ Deploy Agent and Route Conversations**](../05-deploy-agent-and-route-conversations/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
