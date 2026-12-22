# Explore the Agent

> [!NOTE]
>
> Section 3 of 3 · Module [Headless Use Case: Use a Conversation to Build an Agent](https://trailhead.salesforce.com/content/learn/modules/headless-360-use-a-conversation-to-build-an-agent) · original page: [Explore the Agent](https://trailhead.salesforce.com/content/learn/modules/headless-360-use-a-conversation-to-build-an-agent/activate-the-agent)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit walks you through checking and testing the Agentforce agent that a coding agent built for you from natural-language prompts in a Headless 360 Playground. You open Agentforce Studio, find the deployed agent (`bookings_help_agent`, or a similarly named one), review its subagents and actions, and then use Preview in the Builder to run a restaurant booking conversation as a guest. The unit ends with ideas for taking the work further with prompt engineering. It takes about 10 minutes and is part of a beta experience, so what you see may vary.

---
---

[↩️ Back to **Headless Use Case: Use a Conversation to Build an Agent**](../README.md) · [⬅️ Previous **2️⃣ Build an Agent Through Conversation**](../02-build-an-agent-through-conversation/README.md)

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

### 1. Learning objectives and setup

- Navigate Agentforce Studio to review deployed agents and their underlying subagents.
- Preview the new agent and its subagents.
- This badge needs a new custom Headless 360 Playground. Time is limited. If the org expires before you finish all units, you lose your work and must start over.
- The badge is a beta version of the Trailhead headless builder experience, so your experience may vary. Complete it in English.
- If Agentforce Studio shows an error message, select Take me there. You can ignore content security policy error messages when you test the agent.

### 2. Check the new agent

- Select Launch to open your environment in a new tab.
- Open the App Launcher, then search for and select Agentforce Studio.
- Select `bookings_help_agent`. Your agent's name may differ slightly but should be similar.
- Select Subagents to review the subagents the coding agent added, including Finalize Reservation and Get Reservation Time Slots.
- Expand the Guest Complaints subagent to see its Create Case action.
- The `reservation_management` subagent gets reservations for the contact and displays the details. It can also create a reservation.

### 3. Preview the new agent

- In the Builder, select Preview.
- In the chat box labeled Describe your task or ask a question, enter: What times do you have for the fine dining restaurant tomorrow? You may need to ask more than once.
- The agent returns available times. Then enter: Will you book the latest one for me?
- The agent asks for a name, email, or phone number. Enter: My name is Sofia Rodriguez. My email is sofia@example.com.
- The agent might ask for the number of guests. Enter 2.
- The agent shows the final details and asks you to confirm. Enter Yes.

### 4. Level up

- The same prompts used to build this agent work for other agents. Modify them for the type of agent you want.
- You can also add to existing agents with the same prompt tools.
- Suggested resources: Salesforce Prompt Engineering: Your Fast Crash Course, Salesforce What Is Prompt Engineering?, Trailhead Prompt Engineering Techniques, and Trailhead Prompt Fundamentals.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce Studio | The area, opened from the App Launcher, where you review deployed agents and their subagents. |
| `bookings_help_agent` | The agent built for you in this badge. Your agent's name may be slightly different. |
| Subagent | A part of an agent that handles a specific job, such as Finalize Reservation, Get Reservation Time Slots, Guest Complaints, or `reservation_management`. |
| Create Case action | An action in the Guest Complaints subagent. |
| Preview | A Builder feature for chatting with the agent to test how it behaves. |
| Headless 360 Playground | A time-limited custom org used for this beta badge. It expires if you don't finish. |
| Prompt engineering | Writing and refining prompts to build or extend agents, as covered in the Level Up resources. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Launch the playground and open Agentforce Studio from the App Launcher.
- [ ] Select `bookings_help_agent` and review its subagents.
- [ ] Name the subagents Finalize Reservation, Get Reservation Time Slots and Guest Complaints, and the Create Case action.
- [ ] Explain what `reservation_management` does.
- [ ] Run the Preview conversation: ask for times, book the latest, give name and email, answer 2 guests, confirm Yes.
- [ ] Remember to use English, to ignore content security policy errors, and to finish before the playground expires.
- [ ] Know that the same prompts can build or extend other agents.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Where do you go in the launched environment to review the deployed agent?

- [ ] A. Setup > Flows
- [x] **B. App Launcher > Agentforce Studio** ✅
- [ ] C. Developer Console
- [ ] D. Service Console > Cases

**Answer:** B

> [!TIP]
>
> **Why:** You open the App Launcher, search for Agentforce Studio, and select it. The other locations are not the steps given in this unit.

### Question 2

Which agent do you select in Agentforce Studio?

- [x] **A. `bookings_help_agent` (or a similarly named one)** ✅
- [ ] B. `case_router_agent`
- [ ] C. `guest_survey_bot`
- [ ] D. Einstein Copilot

**Answer:** A

> [!TIP]
>
> **Why:** The unit tells you to select `bookings_help_agent`, noting that your agent's name may differ slightly.

### Question 3

Which subagents does the unit say the coding agent added?

- [x] **A. Finalize Reservation** ✅
- [x] **B. Get Reservation Time Slots** ✅
- [x] **C. Guest Complaints** ✅
- [ ] D. Delete Account

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Finalize Reservation, Get Reservation Time Slots and Guest Complaints are named in the unit. Delete Account is not.

### Question 4

Which action appears when you expand the Guest Complaints subagent?

- [x] **A. Create Case** ✅
- [ ] B. Create Reservation
- [ ] C. Send Survey
- [ ] D. Get Contact

**Answer:** A

> [!TIP]
>
> **Why:** Expanding Guest Complaints shows the Create Case action.

### Question 5

What does the `reservation_management` subagent do?

- [x] **A. Gets reservations for the contact and displays details, and can create a reservation** ✅
- [ ] B. Only handles complaints
- [ ] C. Deploys the agent to production
- [ ] D. Deletes old reservations

**Answer:** A

> [!TIP]
>
> **Why:** It retrieves and shows the contact's reservations, and it can also create one.

### Question 6

What is the first message you enter in Preview?

- [x] **A. What times do you have for the fine dining restaurant tomorrow?** ✅
- [ ] B. Cancel my reservation
- [ ] C. Create a case
- [ ] D. Show me all contacts

**Answer:** A

> [!TIP]
>
> **Why:** The test starts by asking for the fine dining restaurant's available times for tomorrow.

### Question 7

What does the agent ask for after you request to book the latest time?

- [x] **A. A name, email, or phone number** ✅
- [ ] B. A credit card number
- [ ] C. A Salesforce admin password
- [ ] D. A case number

**Answer:** A

> [!TIP]
>
> **Why:** The agent needs to identify the guest, so it asks for a name, email, or phone number. It may then ask for the number of guests, and you answer 2.

### Question 8

How do you finish the booking in Preview?

- [x] **A. Enter Yes when the agent asks you to confirm the final info** ✅
- [ ] B. Close the tab
- [ ] C. Select Deploy again
- [ ] D. Enter Cancel

**Answer:** A

> [!TIP]
>
> **Why:** The agent summarizes the booking details and asks for confirmation. You enter Yes.

### Question 9

What should you do about content security policy error messages while testing?

- [x] **A. Ignore them** ✅
- [ ] B. Reinstall the agent
- [ ] C. Delete the playground
- [ ] D. Switch language to French

**Answer:** A

> [!TIP]
>
> **Why:** The unit says you can ignore content security policy errors. If Agentforce Studio itself shows an error, select Take me there. You should also use English.

### Question 10

What happens if your Headless 360 Playground expires before you finish all units?

- [x] **A. You lose your work and must start over** ✅
- [ ] B. Nothing, it renews automatically
- [ ] C. You keep the work in production
- [ ] D. You get extra points

**Answer:** A

> [!TIP]
>
> **Why:** The playground is time-limited. If it expires before you complete the units, you lose access to your work and must start over.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | A, B, C |
| 4 | A |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | A |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Explore the Agent](https://trailhead.salesforce.com/content/learn/modules/headless-360-use-a-conversation-to-build-an-agent/activate-the-agent)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Headless Use Case: Use a Conversation to Build an Agent**](../README.md) · [⬅️ Previous **2️⃣ Build an Agent Through Conversation**](../02-build-an-agent-through-conversation/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
