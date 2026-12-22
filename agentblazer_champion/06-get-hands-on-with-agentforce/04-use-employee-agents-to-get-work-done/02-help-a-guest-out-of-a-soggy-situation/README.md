# Help a Guest Out of a Soggy Situation

> [!NOTE]
>
> Section 2 of 4 · Module [Use Employee Agents to Get Work Done](https://trailhead.salesforce.com/content/learn/modules/use-employee-agents-to-get-work-done) · original page: [Help a Guest Out of a Soggy Situation](https://trailhead.salesforce.com/content/learn/modules/use-employee-agents-to-get-work-done/help-a-guest-out-of-a-soggy-situation)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit puts you in the role of a Coral Cloud Resort front-desk employee who must resolve an urgent guest problem. Lucy Todd's room has been flooded by an overflowing bathtub in the room above. Using the Guest Agent (an Agentforce employee agent) in the Employee Agent panel, you look up her reservation, check whether the Presidential Suite is available for her remaining 4 nights, move her to it, verify the change on the Reservation record, and generate a confirmation email. You complete the work in your own Agentforce Playground and earn 500 points by passing the Hands On Challenge.

---
---

[↩️ Back to **Use Employee Agents to Get Work Done**](../README.md) · [⬅️ Previous **1️⃣ Welcome to Coral Cloud Resorts**](../01-welcome-to-coral-cloud-resorts/README.md) · [↪️ Next **3️⃣ Solve the Case of the Missing Diaper Bag**](../03-solve-the-case-of-the-missing-diaper-bag/README.md)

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

### 1. Learning objectives and scenario

- After this unit you can use an employee agent to view guest reservations and to upgrade a guest to a new room.
- Scenario: Ruth, head of housekeeping, reports that Ms. Lucy Todd came back from breakfast to a soaking wet floor and water dripping from the bathroom ceiling. Maintenance said the guest in the room above fell asleep while filling his bathtub and it overflowed.
- Ms. Todd needs a new room immediately for the remaining 4 days of her stay, and an upgrade is preferred if possible. You check the Presidential Suite, the fanciest room at the resort.

### 2. Setting up the Guest Agent

- Make sure you are in the Coral Cloud Resort app.
- Refresh your browser so your agents are active, then open the Employee Agent panel.
- Click the arrow next to the agent name to expand the Select Agent menu, which lists the Coral Cloud Employee Agents you can access.
- Guest Agent should be selected already. If not, select Guest Agent and click Select.
- If the agent name keeps pulsing with a spinning loading icon, refresh the browser. If you see the error 'Something went wrong, refresh and try again', check that Einstein is toggled On.
- If you see a message starting 'You're about to use Agentforce...', scroll to the bottom and click Got It.
- If you get an error message when prompting, make sure Guest Agent is the selected agent.

### 3. Viewing the reservation and upgrading the room

- Prompt: 'Show me Lucy Todd's reservation.' The agent returns her reservation details.
- Click her Reservation Record Number, R-00000016, to open the Reservation Details page.
- Prompt: 'Is the Presidential Suite available for the next 4 nights?' The agent says it is available, gives room details, and asks whether to book it.
- Prompt: 'Please move Lucy Todd from her current room to the Presidential Suite.' The agent confirms she was successfully moved.
- To verify, close the Guest Agent panel, open the Reservations tab, and in the Recently Viewed list view click R-00000016. The refreshed record shows the Room Type changed to the Presidential Suite.

### 4. Generating a confirmation email

- Reopen the Employee Agent panel if needed and confirm Guest Agent is still selected.
- Prompt: 'Please generate an email letting Lucy know that her reservation has been upgraded to the Presidential Suite. Include the dates of her reservation in the email.'
- The email may take a minute to populate. Review that it contains the reservation change details.
- Do not send the email in this module. It is a test environment and sending may cause an error, but the error does not prevent you from passing the Hands On Challenge.

### 5. Playground and challenge

- This badge requires a new custom Agentforce Playground with limited life. If the org expires before you finish all units, you lose your work and must start over.
- Click Check Challenge to earn 500 points after completing the steps.
- Estimated time for this unit is about 10 minutes.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Guest Agent | A Coral Cloud employee agent used to view guest reservations, check room availability, move guests to new rooms, and draft emails. |
| Employee Agent panel | The Agentforce conversation window in the Coral Cloud Resort app where you select an agent and type prompts. |
| Select Agent menu | The menu, opened by the arrow next to the agent name, that lists the Coral Cloud Employee Agents you have access to. |
| Reservation Record Number | The identifier of a reservation record; Lucy Todd's is R-00000016. |
| Presidential Suite | The fanciest room at Coral Cloud Resort, used as the upgrade for Ms. Todd. |
| Agentforce Playground | A limited-time Trailhead org used to complete hands-on challenges for Agentforce badges. |
| Einstein toggle | A setting that must be On for the agent to work; check it if you see 'Something went wrong, refresh and try again'. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can describe the flooded-room scenario and why Ms. Todd needs a move.
- [ ] I can open the Employee Agent panel and select Guest Agent.
- [ ] I know the fixes for agent loading problems: refresh the browser and check that Einstein is On.
- [ ] I can prompt the agent to show a reservation and open record R-00000016.
- [ ] I can ask whether the Presidential Suite is available for the next 4 nights and request the move.
- [ ] I can verify the Room Type change from the Reservations tab, Recently Viewed list view.
- [ ] I can prompt the agent to generate a confirmation email that includes reservation dates, and I know not to send it.
- [ ] I know the challenge is worth 500 points and the Playground is time-limited.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Why does Lucy Todd need a new room?

- [ ] A. Her room was double-booked
- [x] **B. Water from an overflowing bathtub in the room above flooded her room** ✅
- [ ] C. Housekeeping found a broken air conditioner
- [ ] D. She requested a view of the beach

**Answer:** B

> [!TIP]
>
> **Why:** Maintenance said the guest upstairs fell asleep while filling his bathtub and it overflowed, causing water to drip into Ms. Todd's room.

### Question 2

Which agent should be selected to complete this unit's tasks?

- [x] **A. Guest Agent** ✅
- [ ] B. Housekeeping Agent
- [ ] C. Service Agent
- [ ] D. Experience Agent

**Answer:** A

> [!TIP]
>
> **Why:** The unit instructs you to select Guest Agent in the Select Agent menu, and to check this if you get an error.

### Question 3

What is Lucy Todd's Reservation Record Number?

- [ ] A. R-00000006
- [x] **B. R-00000016** ✅
- [ ] C. R-00000160
- [ ] D. R-00001600

**Answer:** B

> [!TIP]
>
> **Why:** The agent provides her reservation record number R-00000016.

### Question 4

Which room do you check for availability to upgrade Ms. Todd?

- [ ] A. Ocean View Room
- [ ] B. Garden Bungalow
- [x] **C. Presidential Suite** ✅
- [ ] D. Standard Double

**Answer:** C

> [!TIP]
>
> **Why:** The Presidential Suite is the fanciest room at the resort and is the upgrade you check for the next 4 nights.

### Question 5

You see the error 'Something went wrong, refresh and try again' above the agent chat window. What should you check?

- [x] **A. That Einstein is toggled On** ✅
- [ ] B. That the email was sent
- [ ] C. That the reservation number is correct
- [ ] D. That you are in the Experience app

**Answer:** A

> [!TIP]
>
> **Why:** The unit says to check that Einstein is toggled On. Refreshing the browser also helps.

### Question 6

How do you confirm the room change was applied to the reservation?

- [ ] A. Trust the agent's message only
- [x] **B. Open the Reservations tab, Recently Viewed, click R-00000016, and check Room Type** ✅
- [ ] C. Send the email and wait for a reply
- [ ] D. Delete and recreate the reservation

**Answer:** B

> [!TIP]
>
> **Why:** Opening the refreshed reservation record shows the Room Type changed to the Presidential Suite.

### Question 7

What should you do with the generated confirmation email in this unit?

- [ ] A. Send it, since it is required to pass
- [x] **B. Review it but don't send it, because this is a test environment** ✅
- [ ] C. Delete it immediately
- [ ] D. Forward it to Ruth

**Answer:** B

> [!TIP]
>
> **Why:** You review the email but do not send it. Sending may produce an error, which won't block the challenge.

### Question 8

Which are learning objectives of this unit? (Select all that apply.)

- [x] **A. View guest reservations with an employee agent** ✅
- [x] **B. Upgrade a guest to a new room with an employee agent** ✅
- [ ] C. Build a custom agent topic
- [ ] D. Write Apex triggers

**Answer:** A, B

> [!TIP]
>
> **Why:** The objectives are to view reservations and upgrade a guest's room using an employee agent. Building topics and Apex are not covered.

### Question 9

What happens if your Agentforce Playground expires before you finish all units?

- [ ] A. Nothing, progress is saved
- [x] **B. You lose access to your work and must start over** ✅
- [ ] C. You get extra time automatically
- [ ] D. Only the last unit is reset

**Answer:** B

> [!TIP]
>
> **Why:** If you don't complete all units before the org expires, you lose access to your work and must start over.

### Question 10

How many points does the Hands On Challenge award?

- [ ] A. 100
- [ ] B. 250
- [x] **C. 500** ✅
- [ ] D. 1000

**Answer:** C

> [!TIP]
>
> **Why:** Clicking Check Challenge awards 500 points.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | C |
| 5 | A |
| 6 | B |
| 7 | B |
| 8 | A, B |
| 9 | B |
| 10 | C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Help a Guest Out of a Soggy Situation](https://trailhead.salesforce.com/content/learn/modules/use-employee-agents-to-get-work-done/help-a-guest-out-of-a-soggy-situation)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Use Employee Agents to Get Work Done**](../README.md) · [⬅️ Previous **1️⃣ Welcome to Coral Cloud Resorts**](../01-welcome-to-coral-cloud-resorts/README.md) · [↪️ Next **3️⃣ Solve the Case of the Missing Diaper Bag**](../03-solve-the-case-of-the-missing-diaper-bag/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
