# Solve the Case of the Missing Diaper Bag

> [!NOTE]
>
> Section 3 of 4 · Module [Use Employee Agents to Get Work Done](https://trailhead.salesforce.com/content/learn/modules/use-employee-agents-to-get-work-done) · original page: [Solve the Case of the Missing Diaper Bag](https://trailhead.salesforce.com/content/learn/modules/use-employee-agents-to-get-work-done/solve-the-case-of-the-missing-diaper-bag)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a short, hands-on scenario set at Coral Cloud Resorts. A guest has left her diaper bag in a beach cabana. You use the Customer Service employee agent in the Employee Agent panel to create a case to find the bag. You then reassign the case to the Housekeeping team and escalate it. The unit takes about 10 minutes and ends with a hands-on challenge (+500 points) in your own Agentforce Playground. The skills are choosing the right employee agent, creating a record with a natural-language prompt, and updating a record (owner and status) through the agent conversation.

---
---

[↩️ Back to **Use Employee Agents to Get Work Done**](../README.md) · [⬅️ Previous **2️⃣ Help a Guest Out of a Soggy Situation**](../02-help-a-guest-out-of-a-soggy-situation/README.md) · [↪️ Next **4️⃣ Navigate Guest Experience Bookings**](../04-navigate-guest-experience-bookings/README.md)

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

### 1. Learning objectives

- Use an agent to create a case to find the missing diaper bag.
- Use an agent to reassign a case to the proper team.

### 2. The scenario

- A guest left her diaper bag in a beach cabana. A new family now occupies the cabana and hasn't seen it. The need is urgent.
- The front desk has diapers and supplies for the guest until the bag is found.
- Housekeeping cleans the beach cabanas between guests, so they are the right team to look for the bag.
- Other staff already use employee agents. The pool attendant used one to create a maintenance case for sunglasses and to assign a housekeeping case to restock towels. The Beach Bootcamp coach uses the Guest Agent to book drop-in guests into sessions.
- This unit uses the Customer Service employee agent to create a high-status case.

### 3. Create the case

- In the Coral Cloud Resorts app, expand the Employee Agent panel if it isn't visible.
- Click the arrow next to Guest Agent to open the Select Agent menu. Choose the Customer Service Agent, then click Select. Confirm the correct agent is selected.
- In the Agentforce panel, enter the prompt: `Create a case to find the lost blue and white striped diaper bag.`
- The agent replies that the case was created. If case details aren't shown, ask the agent to show you the case.

### 4. Assign the case to Housekeeping and escalate

- Assignment Rules are not set up in this org, so the Case Owner is initially you. You must reassign the case manually.
- Click the case number in the agent response (00001068) to open the Case Feed.
- In the agent conversation window, enter: `Reassign the case to Housekeeping.`
- Because the case needs immediate attention, enter: `Change the Status to Escalated.`
- If the agent has trouble changing the status, prompt it again.
- If the Case Owner or Status field on the Case Feed doesn't update automatically, click the case number again in the Agentforce panel to refresh the Case object.

### 5. Challenge and environment

- The unit is completed in your own Agentforce Playground. The badge requires a new custom Agentforce Playground.
- The playground has a limited lifetime. If you don't finish all units before the org expires, you lose your work and must start over.
- The challenge is worth +500 points.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Employee agent | An Agentforce agent that helps employees get work done inside Salesforce, for example by creating or updating records from prompts. |
| Customer Service Agent | The employee agent selected in this unit to create and update the case. |
| Guest Agent | The employee agent selected by default in the panel. Staff use it for tasks such as booking drop-in guests into sessions. Switch away from it for this unit. |
| Employee Agent panel | The panel in the Coral Cloud Resorts app where you select an agent and chat with it. |
| Case Owner | The user or team responsible for a case. Here it starts as you because Assignment Rules aren't set up, and you reassign it to Housekeeping. |
| Assignment Rules | Rules that automatically assign cases to owners. They are not configured in this org. |
| Case Feed | The view of a case, opened by clicking the case number in the agent response. You continue the agent conversation from there. |
| Escalated | The case Status value you set so the case gets immediate attention. |
| Agentforce Playground | A temporary org used to complete hands-on challenges for this badge. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can select the Customer Service Agent from the Select Agent menu in the Employee Agent panel.
- [ ] I can recall the prompt that creates the case for the lost blue and white striped diaper bag.
- [ ] I know why the Case Owner is initially me (no Assignment Rules).
- [ ] I can open the Case Feed by clicking the case number (00001068).
- [ ] I can reassign the case to Housekeeping with an agent prompt.
- [ ] I can escalate the case by changing its Status to Escalated.
- [ ] I know how to refresh the case if the Owner or Status doesn't update.
- [ ] I know the playground expires, so I should finish the challenge while the org is active.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which agent do you select to create the case for the missing diaper bag?

- [ ] A. Guest Agent
- [x] **B. Customer Service Agent** ✅
- [ ] C. Housekeeping Agent
- [ ] D. Maintenance Agent

**Answer:** B

> [!TIP]
>
> **Why:** The unit has you open the Select Agent menu and choose the Customer Service Agent. The Guest Agent is the default and is used for tasks like booking guests into sessions.

### Question 2

Why do you have to reassign the case to Housekeeping yourself?

- [ ] A. Housekeeping cannot own cases
- [x] **B. Assignment Rules are not set up in this org, so the owner defaults to you** ✅
- [ ] C. The agent cannot create cases
- [ ] D. Cases can only be assigned by administrators

**Answer:** B

> [!TIP]
>
> **Why:** Without Assignment Rules, the Case Owner is the creating user (you), so you reassign the case through the agent.

### Question 3

What is the case number used in this unit?

- [x] **A. 00001068** ✅
- [ ] B. 00000001
- [ ] C. 00010680
- [ ] D. 00001086

**Answer:** A

> [!TIP]
>
> **Why:** The agent response shows case number 00001068. Clicking it opens the Case Feed.

### Question 4

How do you open the Case Feed from the agent response?

- [ ] A. Search for Cases in the App Launcher
- [x] **B. Click the case number in the agent response** ✅
- [ ] C. Ask Housekeeping to send a link
- [ ] D. Refresh the browser

**Answer:** B

> [!TIP]
>
> **Why:** The unit says to click the case number, 00001068, in the agent response.

### Question 5

Which prompt reassigns the case?

- [ ] A. Close the case.
- [x] **B. Reassign the case to Housekeeping.** ✅
- [ ] C. Delete the case.
- [ ] D. Create a case for Housekeeping.

**Answer:** B

> [!TIP]
>
> **Why:** The prompt used is 'Reassign the case to Housekeeping.' It updates the existing case rather than creating a new one.

### Question 6

Why does the unit tell you to change the Status to Escalated?

- [ ] A. Because the case was created in error
- [x] **B. Because the case needs immediate attention to get the response it needs** ✅
- [ ] C. Because escalating assigns the owner automatically
- [ ] D. Because the agent requires it

**Answer:** B

> [!TIP]
>
> **Why:** The diaper bag is urgent, so the case is escalated for faster attention. Escalating does not assign an owner.

### Question 7

The Case Owner or Status on the Case Feed hasn't updated after the agent says it succeeded. What should you do?

- [ ] A. Create a new case
- [x] **B. Click the case number again in the Agentforce panel to refresh the Case object** ✅
- [ ] C. Log out and delete the org
- [ ] D. Nothing; it can't be fixed

**Answer:** B

> [!TIP]
>
> **Why:** Clicking the case number again refreshes the Case object so the changes show. If the status change fails, you can also prompt the agent again.

### Question 8

What should you do if the agent says the case was created but doesn't show the case information?

- [x] **A. Ask the agent to show you the case** ✅
- [ ] B. Restart the playground
- [ ] C. Switch to the Guest Agent
- [ ] D. Create a second case

**Answer:** A

> [!TIP]
>
> **Why:** The unit's note says to ask the agent to show you the case.

### Question 9

Which statements about the Agentforce Playground for this badge are true? Select all that apply.

- [x] **A. It's temporary and expires** ✅
- [x] **B. If the org expires before you finish, you lose your work and must start over** ✅
- [ ] C. It is permanent and never expires
- [x] **D. The badge requires a new custom playground** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** The playground has limited time, and unfinished work is lost on expiry. The badge requires a new custom playground. It is not permanent.

### Question 10

Why is Housekeeping the right team for this case?

- [ ] A. They restock towels only
- [x] **B. They clean beach cabanas between guests, where the bag was left** ✅
- [ ] C. They run the Beach Bootcamp
- [ ] D. They manage the front desk

**Answer:** B

> [!TIP]
>
> **Why:** The housekeeping team cleans the cabanas between guests, so they are likely to find and turn in the bag.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | A |
| 4 | B |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | A |
| 9 | A, B, D |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Solve the Case of the Missing Diaper Bag](https://trailhead.salesforce.com/content/learn/modules/use-employee-agents-to-get-work-done/solve-the-case-of-the-missing-diaper-bag)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Use Employee Agents to Get Work Done**](../README.md) · [⬅️ Previous **2️⃣ Help a Guest Out of a Soggy Situation**](../02-help-a-guest-out-of-a-soggy-situation/README.md) · [↪️ Next **4️⃣ Navigate Guest Experience Bookings**](../04-navigate-guest-experience-bookings/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
