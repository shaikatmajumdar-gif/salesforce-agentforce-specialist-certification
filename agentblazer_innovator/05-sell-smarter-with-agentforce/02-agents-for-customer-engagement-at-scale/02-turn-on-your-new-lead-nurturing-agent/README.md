# Turn On Your New Lead Nurturing Agent

> [!NOTE]
>
> Section 2 of 3 · Module [Agents for Customer Engagement at Scale](https://trailhead.salesforce.com/content/learn/modules/agentforce-sdr-setup-and-customization) · original page: [Turn On Your New Lead Nurturing Agent](https://trailhead.salesforce.com/content/learn/modules/agentforce-sdr-setup-and-customization/turn-on-your-new-sdr-agent)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit walks you through turning on the Engagement agent (the lead nurturing agent) in your Agentforce Playground using the Salesforce Go guided setup. You enable the Engagement agent template, assign permission sets to users and managers, configure Einstein Activity Capture (EAC), create the agent's user record and connect its email and calendar, and upload a company FAQ to an Agentforce Data Library so the agent is grounded in organization-specific knowledge. After these steps you are ready to build the agent in Agentforce Builder. The unit takes about 30 minutes and ends with a challenge worth 500 points.

---
---

[↩️ Back to **Agents for Customer Engagement at Scale**](../README.md) · [⬅️ Previous **1️⃣ Get to Know Agentforce Lead Nurturing**](../01-get-to-know-agentforce-lead-nurturing/README.md) · [↪️ Next **3️⃣ Configure and Activate Your Lead Nurturing Agent**](../03-configure-and-activate-your-lead-nurturing-agent/README.md)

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

### 1. Enable Engagement

- On the Agentforce for Sales page, under Start with an Agent Template, toggle on Engagement, then click Turn On in the dialog box. Enabling can take a few moments.
- Once enabled, the card shows the setup steps in sequence with links, so you can finish setup without jumping between sections. This is the streamlined setup experience powered by Salesforce Go.
- Salesforce Go guided setup turns on all the required supporting features at once instead of one by one. Features that were already enabled show a check mark.
- Turning on Agentforce Engagement lets you create an agent user record, assign its permissions, and configure the agent in Agentforce Builder.

### 2. Manage Access for Managers and Users

- In the Engagement setup area, click Manage next to Manage Access for Managers and Users.
- On the Use Engagement Agent tab, change the Recently Viewed dropdown to All Users, check the box next to OrgFarm EPIC (your user in this exercise), click Assign, then click Done.
- Enabling Agentforce automatically gives the admin permission to configure the agent. To give this permission to other users, use the Configure Engagement Agent tab, search for and select users, and click Assign.

### 3. Configure Einstein Activity Capture

- Click Go To Setup next to Configure Einstein Activity Capture (EAC), then click Start Set Up.
- Choose Google as the email provider, then select User Level. Name the connection Welo Connection.
- Review Sync Settings and Advanced Settings, clicking Next each time.
- Move OrgFarm EPIC from the Available list to the Selected list using the arrow, click Next, then click Finish.
- Close that tab and refresh the Salesforce Go Agentforce for Sales page. It may need more than one refresh to show the update.

### 4. Manage the Agent's User Record and Email

- The agent user works as a Salesforce user with all the permissions needed to do tasks securely.
- Click Manage next to Manage Agent's User Record and Email. In the Agent's User Record dropdown, select + New User (refresh the page if you can't select it). Enter First Name Sales and Last Name Agent, then click Create. Necessary configurations are applied automatically.
- If you select an existing user instead, setup walks you through a quick check that the record has the right permissions.
- Click Next. A pop-up window guides you through setting up Inbox and Einstein Activity Capture: click Connect Account, check the box confirming you read the terms, click Next, connect your Google account (or choose the appropriate email account), and connect your email and calendar to Salesforce.
- Afterward you return to the setup experience and see confirmation that one agent user was added.

### 5. Configure Data for Your Agent

- Data gives the agent the context it needs to answer questions and complete tasks. Without a knowledge source, the agent relies on general AI training.
- Uploading the Welo Company FAQ to an Agentforce Data Library grounds the agent in organization-specific knowledge, so it responds accurately and on-brand in lead conversations.
- Steps: download the Welo Company FAQ, click Go to Setup next to Configure Data for Your Agent, click Add Data, select Upload Files, name it Welo Customer Policies Library (API Name is auto-generated, description blank), click Upload Files, select the Welo Company FAQ file, and click Save.
- Leave the page open until the status says Uploaded, then close the tab.
- This badge needs a new custom Agentforce Playground with limited life. If the org expires before you finish, you lose your work and must start over.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Engagement agent | The agent template (lead nurturing agent) that you turn on from the Agentforce for Sales page under Start with an Agent Template. |
| Salesforce Go | The guided setup experience that turns on required supporting features together and lists setup steps in sequence. |
| Einstein Activity Capture (EAC) | A feature that syncs email and calendar activity with Salesforce; it is configured here with Google at User Level, with a connection named Welo Connection. |
| Agent's user record | The Salesforce user the agent runs as, with the permissions it needs to perform tasks securely. Created here as Sales Agent. |
| Agentforce Data Library | A library of uploaded organization-specific data, such as the Welo Company FAQ, used to ground the agent. |
| Grounding | Giving the agent organization-specific knowledge so it does not rely only on general AI training. |
| Agentforce Builder | The tool where you configure and build the agent after setup is complete. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can enable Engagement on the Agentforce for Sales page and explain Salesforce Go guided setup.
- [ ] I know how to assign Use Engagement Agent and Configure Engagement Agent permissions.
- [ ] I can list the Einstein Activity Capture setup choices (Google, User Level, Welo Connection).
- [ ] I can create the Sales Agent user and connect its email and calendar.
- [ ] I can explain why a data library grounds the agent and how to upload the Welo Company FAQ.
- [ ] I remember the Playground org has limited life and must be finished before it expires.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Where do you toggle on the Engagement agent template?

- [ ] A. Setup > Users
- [x] **B. On the Agentforce for Sales page, under Start with an Agent Template** ✅
- [ ] C. In Agentforce Builder
- [ ] D. In Einstein Activity Capture settings

**Answer:** B

> [!TIP]
>
> **Why:** You toggle on Engagement on the Agentforce for Sales page under Start with an Agent Template, then click Turn On in the dialog box.

### Question 2

What does the Salesforce Go guided setup do when you enable Engagement?

- [ ] A. It builds the agent's topics automatically
- [x] **B. It turns on all required supporting features at once and shows setup steps in sequence** ✅
- [ ] C. It deletes existing users
- [ ] D. It only enables Einstein Activity Capture

**Answer:** B

> [!TIP]
>
> **Why:** Salesforce Go turns on the required supporting features together, shows steps in sequence, and checks features that were already enabled.

### Question 3

Which tab do you use to let sales users work with the Engagement agent?

- [ ] A. Configure Engagement Agent
- [x] **B. Use Engagement Agent** ✅
- [ ] C. Data Library
- [ ] D. Sync Settings

**Answer:** B

> [!TIP]
>
> **Why:** The Use Engagement Agent tab assigns access to use the agent. Configure Engagement Agent is for granting configuration permission.

### Question 4

How do you grant other users permission to configure the agent?

- [ ] A. They get it automatically when Agentforce is enabled
- [x] **B. Open the Configure Engagement Agent tab, select the users, and click Assign** ✅
- [ ] C. Create a new agent user
- [ ] D. Upload them to the data library

**Answer:** B

> [!TIP]
>
> **Why:** Only the admin gets configure permission automatically; others are assigned on the Configure Engagement Agent tab.

### Question 5

Which options are used when configuring Einstein Activity Capture in this unit?

- [x] **A. Google email** ✅
- [x] **B. User Level** ✅
- [x] **C. Connection name Welo Connection** ✅
- [ ] D. Microsoft Exchange at org level

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The setup uses Google, User Level, and the name Welo Connection. Microsoft Exchange at org level isn't used.

### Question 6

What names are used for the new agent user?

- [x] **A. First Name Sales, Last Name Agent** ✅
- [ ] B. First Name Welo, Last Name Bot
- [ ] C. First Name Agent, Last Name Sales
- [ ] D. First Name OrgFarm, Last Name EPIC

**Answer:** A

> [!TIP]
>
> **Why:** You select + New User and enter First Name Sales and Last Name Agent, then click Create.

### Question 7

What happens if you select an existing user as the agent's user record?

- [ ] A. Nothing; it is used as is
- [x] **B. The setup walks you through a quick check that the record has the right permissions** ✅
- [ ] C. The user is deleted
- [ ] D. A new user is created automatically

**Answer:** B

> [!TIP]
>
> **Why:** For an existing user, setup checks that the record has the proper permissions so the agent has what it needs.

### Question 8

Why upload the Welo Company FAQ to an Agentforce Data Library?

- [ ] A. To grant permission sets
- [x] **B. To ground the agent in organization-specific knowledge so it responds accurately and on-brand** ✅
- [ ] C. To connect Google email
- [ ] D. To create the agent user

**Answer:** B

> [!TIP]
>
> **Why:** Without a knowledge source the agent relies on general AI training; the FAQ grounds it in company-specific knowledge.

### Question 9

What should you do after clicking Save when uploading the FAQ file?

- [ ] A. Close the tab right away
- [x] **B. Leave the page open until the status says Uploaded** ✅
- [ ] C. Delete the library
- [ ] D. Refresh the page every few seconds

**Answer:** B

> [!TIP]
>
> **Why:** Keep the page open until the status shows Uploaded, then you can close the tab.

### Question 10

What name is given to the data library in this unit?

- [x] **A. Welo Customer Policies Library** ✅
- [ ] B. Welo Company FAQ Library
- [ ] C. Sales Agent Library
- [ ] D. OrgFarm Knowledge

**Answer:** A

> [!TIP]
>
> **Why:** The library is named Welo Customer Policies Library; the API name is auto-generated and the description is left blank.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | B |
| 4 | B |
| 5 | A, B, C |
| 6 | A |
| 7 | B |
| 8 | B |
| 9 | B |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Turn On Your New Lead Nurturing Agent](https://trailhead.salesforce.com/content/learn/modules/agentforce-sdr-setup-and-customization/turn-on-your-new-sdr-agent)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agents for Customer Engagement at Scale**](../README.md) · [⬅️ Previous **1️⃣ Get to Know Agentforce Lead Nurturing**](../01-get-to-know-agentforce-lead-nurturing/README.md) · [↪️ Next **3️⃣ Configure and Activate Your Lead Nurturing Agent**](../03-configure-and-activate-your-lead-nurturing-agent/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
