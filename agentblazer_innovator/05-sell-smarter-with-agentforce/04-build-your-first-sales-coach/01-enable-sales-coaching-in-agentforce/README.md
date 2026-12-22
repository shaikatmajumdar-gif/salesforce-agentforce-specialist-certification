# Enable Sales Coaching in Agentforce

> [!NOTE]
>
> Section 1 of 2 · Project [Build Your First Sales Coach](https://trailhead.salesforce.com/content/learn/projects/build-your-first-sales-coach) · original page: [Enable Sales Coaching in Agentforce](https://trailhead.salesforce.com/content/learn/projects/build-your-first-sales-coach/enable-sales-coaching-in-agentforce)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit walks you through the first of two steps for getting the Sales Coach agent running in Agentforce: enabling Agentforce Sales Coach through Setup. Sales coaching works like a personal trainer inside Salesforce. It helps reps build skills to close deals and strengthen customer relationships, and it adapts as they improve. You work in a custom Agentforce Playground. You turn the feature on, create a dedicated agent user, assign permission sets, and add the Agentforce Sales Coach component to the Opportunity record page. The second step, which is configuring and activating the agent in Agent Builder, comes after this unit.

---
---

[↩️ Back to **Build Your First Sales Coach**](../README.md) · [↪️ Next **2️⃣ Configure and Activate Your Sales Coaching Agent**](../02-configure-and-activate-your-sales-coaching-agent/README.md)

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

### 1. What sales coaching in Agentforce does

- Sales coaching in Agentforce acts like a personal trainer in Salesforce. It helps you build skills to close more deals and strengthen customer relationships.
- It adapts to your needs. As you master the basics, it introduces more advanced techniques and strategies.
- You practice sales pitches and get AI-powered feedback from the Agentforce Sales Coach component on the Opportunity record page.

### 2. Two-step enablement process

- Step one is to turn on Sales Coaching in Agentforce. This activates Agentforce's capabilities and the supporting services that make the Sales Coach agent available.
- Step two is to configure and activate the agent with Agent Builder, tailoring it to your business and sales processes.
- This unit covers only the first step, done in Setup.

### 3. Starting the Agentforce Sales Coach setup

- You need a new custom Agentforce Playground with Agentforce sales coaching. The org expires, and if you don't finish before it does, you lose your work and must start over.
- From the playground home page, click the gear icon (Setup), type Sales Coach in Quick Find, and click Agentforce Sales Coach.
- The Setup wizard lists the required supporting features and shows which ones are enabled.
- Data Cloud is also used by Agentforce Sales Coach. It is already enabled in your custom Playground.
- In Step 1: Enable Agentforce Sales Coach, click the toggle, click Got It in the popup, and check the confirmation that Sales Coach is active.
- You can't add the component to Opportunity pages yet because you don't have the right permissions. Skip that part and return to it after Step 3.

### 4. Create the Sales Coaching user (Step 2)

- The sales coaching agent operates as a user in Salesforce. It needs reporting, record keeping, and management permissions like any other user.
- In Step 2: Create a User for Agentforce Sales Coach, click Go to User Setup.
- Use First Name Sales Coach and Last Name Agent. Alias and Nickname auto-populate. Use your own email and Company Acme.
- Set User License to Einstein Agent and Profile to Einstein Agent User.
- The username must be unique and follows this pattern: scoach + your initials + today's date + your favorite color + @thsc.com.
- Click Save, then return to the Setup tab and click Go to Permission Sets.
- In the Agentforce Sales Coach permission set, click Add Assignments, select the Agent, Sales Coach user, click Assign, then Done.

### 5. Grant users access (Step 3)

- Step 3: Grant Access to Agentforce Sales Coach has two permission set assignments, and you assign both to yourself (the OrgFarm EPIC user).
- Assign Users to Manage Agentforce Sales Coach: use the Manage Agentforce Sales Coach permission set. This lets you configure the agent.
- Assign Users to Access Agentforce Sales Coach: use the Use Agentforce Sales Coach permission set. This lets you use the agent.
- For each one, click Add Assignments, check the user, click Assign, then Done.

### 6. Add Sales Coach to Opportunity pages

- Return to Step 1: Enable Agentforce Sales Coach and click Go to App Builder. Lightning App Builder opens in a new tab to edit the Opportunity Record page.
- Drag Agentforce Sales Coach to just above the Related Lists section.
- Click Save, then Activate, then Assign as Org Default. Leave Desktop as the default, click Next, then Save.
- Close the tab and refresh the Setup page.
- The Opportunity page is where you interact with the Sales Coach once it's running. The last step, building and customizing the agent, comes next.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce Sales Coach | An Agentforce agent that helps sales reps practice pitches and get AI-powered feedback, adapting to their skill level. |
| Agent Builder | The tool used in the second step to configure and activate the Sales Coach agent for your business and sales processes. |
| Einstein Agent license / Einstein Agent User profile | The user license and profile assigned to the Sales Coach Agent user. |
| Agentforce Sales Coach permission set | The permission set assigned to the Sales Coach Agent user so the agent has the permissions it needs. |
| Manage Agentforce Sales Coach permission set | The permission set that lets a user configure Agentforce Sales Coach. |
| Use Agentforce Sales Coach permission set | The permission set that lets a user use Agentforce Sales Coach. |
| Lightning App Builder | The tool where you edit the Opportunity Record page and add the Agentforce Sales Coach component. |
| Data Cloud | A supporting service used by Agentforce Sales Coach. It is pre-enabled in the custom Playground. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain what sales coaching in Agentforce does and how it adapts to the learner.
- [ ] Name the two main steps to enable the Sales Coach agent.
- [ ] Find Agentforce Sales Coach in Setup through Quick Find and toggle it on.
- [ ] Create the Sales Coach Agent user with the Einstein Agent license and the Einstein Agent User profile.
- [ ] Remember the unique username pattern ending in @thsc.com.
- [ ] Assign the Agentforce Sales Coach permission set to the agent user.
- [ ] Assign Manage Agentforce Sales Coach and Use Agentforce Sales Coach to your own user.
- [ ] Add Agentforce Sales Coach above Related Lists on the Opportunity record page, then Save, Activate, and Assign as Org Default (Desktop).
- [ ] Know that configuring and activating the agent in Agent Builder is the next step.
- [ ] Remember that the Playground org expires, so finish before then.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How many main steps are there to enable the Sales Coach agent, and what are they?

- [x] **A. Two: turn on Sales Coaching in Agentforce, then configure and activate the agent in Agent Builder** ✅
- [ ] B. One: toggle the feature on in Setup
- [ ] C. Three: create a user, assign permission sets, add to Opportunity page
- [ ] D. Two: create a Data Cloud instance, then deploy the agent

**Answer:** A

> [!TIP]
>
> **Why:** The process has two steps: enable Sales Coaching through Setup, then configure and activate the agent with Agent Builder. This unit covers only the first. Option 3 lists sub-tasks within enabling, not the two main steps.

### Question 2

Which user license and profile do you give the Sales Coach Agent user?

- [ ] A. Salesforce license, System Administrator profile
- [x] **B. Einstein Agent license, Einstein Agent User profile** ✅
- [ ] C. Platform license, Standard Platform User profile
- [ ] D. Identity license, Minimum Access profile

**Answer:** B

> [!TIP]
>
> **Why:** The agent user is created with the Einstein Agent user license and the Einstein Agent User profile.

### Question 3

Which permission set do you assign to the Sales Coach Agent user?

- [ ] A. Manage Agentforce Sales Coach
- [ ] B. Use Agentforce Sales Coach
- [x] **C. Agentforce Sales Coach (labeled Agent, Sales Coach in the assignment list)** ✅
- [ ] D. Data Cloud Admin

**Answer:** C

> [!TIP]
>
> **Why:** The Agentforce Sales Coach permission set is assigned to the agent user by selecting the Agent, Sales Coach user. The Manage and Use permission sets are for human users.

### Question 4

Which permission sets do you assign to yourself so you can configure and use Agentforce Sales Coach?

- [x] **A. Manage Agentforce Sales Coach** ✅
- [x] **B. Use Agentforce Sales Coach** ✅
- [ ] C. Einstein Agent User
- [ ] D. Agentforce Sales Coach (agent user permission set)

**Answer:** A, B

> [!TIP]
>
> **Why:** Step 3 has you assign both Manage Agentforce Sales Coach (configure) and Use Agentforce Sales Coach (use) to your own user.

### Question 5

Why do you skip adding Sales Coach to the Opportunity page right after toggling it on?

- [ ] A. The Opportunity page doesn't support Lightning components
- [x] **B. You don't have the right permissions yet, so you come back after granting access** ✅
- [ ] C. Data Cloud must be disabled first
- [ ] D. The agent must be activated in Agent Builder first

**Answer:** B

> [!TIP]
>
> **Why:** Right after enabling, you lack the permissions needed to edit the page. You grant yourself the permission sets in Step 3 and then return to Step 1 to use Go to App Builder.

### Question 6

Where do you place the Agentforce Sales Coach component on the Opportunity record page?

- [ ] A. At the very top of the page
- [x] **B. Just above the Related Lists section** ✅
- [ ] C. In the footer
- [ ] D. Inside the Highlights Panel

**Answer:** B

> [!TIP]
>
> **Why:** You drag the Agentforce Sales Coach component to just above the Related Lists section in Lightning App Builder.

### Question 7

After saving the Opportunity page in App Builder, what must you do to make it take effect?

- [x] **A. Click Activate and Assign as Org Default, leaving Desktop selected, then Next and Save** ✅
- [ ] B. Only click Save
- [ ] C. Export the page as a package
- [ ] D. Assign it to the Einstein Agent User profile only

**Answer:** A

> [!TIP]
>
> **Why:** After Save, you click Activate, then Assign as Org Default, keep Desktop as the form factor, click Next, and Save.

### Question 8

Which statements about the Sales Coach agent user and Data Cloud are true?

- [x] **A. The agent operates as a user in Salesforce and needs permissions like any other user** ✅
- [x] **B. Data Cloud is already enabled for you in the custom Playground** ✅
- [ ] C. The username can be any value, even a duplicate
- [ ] D. The agent user needs no permission sets

**Answer:** A, B

> [!TIP]
>
> **Why:** The agent runs as a user and needs permissions. Data Cloud is pre-enabled in the Playground. Usernames must be unique, and the agent user does need the Agentforce Sales Coach permission set.

### Question 9

How do you reach the Setup wizard for sales coaching?

- [x] **A. Gear icon, then Quick Find for Sales Coach, then Agentforce Sales Coach** ✅
- [ ] B. App Launcher, then Agent Builder
- [ ] C. Setup, then Users, then Profiles
- [ ] D. Lightning App Builder, then Opportunity

**Answer:** A

> [!TIP]
>
> **Why:** You click the gear icon, type Sales Coach in Quick Find, and select Agentforce Sales Coach to open the wizard.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | C |
| 4 | A, B |
| 5 | B |
| 6 | B |
| 7 | A |
| 8 | A, B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Enable Sales Coaching in Agentforce](https://trailhead.salesforce.com/content/learn/projects/build-your-first-sales-coach/enable-sales-coaching-in-agentforce)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Build Your First Sales Coach**](../README.md) · [↪️ Next **2️⃣ Configure and Activate Your Sales Coaching Agent**](../02-configure-and-activate-your-sales-coaching-agent/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
