# Enable and Set Up Sales Cloud Coach

> [!NOTE]
>
> Section 2 of 3 · Module [Agentforce Sales Coach Setup and Customization](https://trailhead.salesforce.com/content/learn/modules/agentforce-for-sales-coaching-setup-and-customization) · original page: [Enable and Set Up Sales Cloud Coach](https://trailhead.salesforce.com/content/learn/modules/agentforce-for-sales-coaching-setup-and-customization/enable-and-set-up-sales-coach)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit walks through enabling and setting up Agentforce Sales Coach, an agent that gives sales reps personalized coaching on the opportunity they are working on. You use the Agentforce Sales Coach Setup wizard to enable supporting features (including Data Cloud), create a dedicated agent user, assign permission sets, add the Sales Coach component to the Opportunity record page, and then create and configure the agent in Agentforce Builder. The steps need Agentforce permissions. Agentforce isn't available in a standard Trailhead Playground, so you use a special playground or an org that has it.

---
---

[↩️ Back to **Agentforce Sales Coach Setup and Customization**](../README.md) · [⬅️ Previous **1️⃣ Get to Know Sales Cloud Coach**](../01-get-to-know-sales-cloud-coach/README.md) · [↪️ Next **3️⃣ Customize Sales Cloud Coach**](../03-customize-sales-cloud-coach/README.md)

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

### 1. Enable Sales Coach and supporting features

- Open Setup (gear icon), type `Sales Coach` in Quick Find, and click Agentforce Sales Coach to open the Agentforce Sales Coach Setup wizard.
- The wizard lists the required supporting features and shows which are enabled. Click Enable All to turn on the missing ones.
- Data Cloud is also used for Agentforce sales coaching. On the Data Cloud Setup page, confirm the Your Home Org Details section (Home Org ID, Home Org Instance, and other columns) appears. Then close the page.
- Return to the Agentforce Sales Coach Setup page and refresh the browser.
- In Step 1: Enable Agentforce Sales Coach, click the toggle to activate Agentforce Sales Coach. Click Got It in the popup. A confirmation shows that Sales Coach is active.

### 2. Create the Sales Coach agent user (Step 2)

- Expand Step 2: Create a User for Agentforce Sales Coach and click Go to User Setup. A new tab opens for creating the user.
- Use First Name `Sales Coach` and Last Name `Agent`. Alias and Nickname auto-populate. Enter your email address and set Company to `Acme`.
- The Username must be unique. The format is `scoach` + your initials + today's date + your favorite color + `@thsc.com`.
- Set User License to `Einstein Agent` and Profile to `Einstein Agent User`, then click Save.
- Back in Step 2, click Go to Permission Sets, then Add Assignments. Select the Sales Coach Agent checkbox, click Assign, then click Done. This assigns the Agentforce Sales Coach permission set to the Sales Coach Agent user.

### 3. Grant users access (Step 3)

- Expand Step 3: Grant Access to Agentforce Sales Coach.
- Next to Assign Users to Manage Agentforce Sales Coach, click Go to Permission Sets. Add Assignments, check your name, then Assign and Done. This gives you the Manage Agentforce Sales Coach permission set, so you can configure the agent.
- Next to Assign Users to Access Agentforce Sales Coach, click Go to Permission Sets. Add Assignments, check your name, then Assign and Done. This gives you the Use Agentforce Sales Coach permission set, so you can use it.

### 4. Add Sales Coach to Opportunity pages

- The Opportunity record page is the primary interface where you engage with Sales Coach once it is active and configured.
- In Step 1, click Go to App Builder. Lightning App Builder opens in a new tab so you can edit the Opportunity Record page.
- Drag Agentforce Sales Coach to just above the Related Lists section.
- Click Save, then Activate, then Assign as Org Default. Leave Desktop as the default, click Next, then Save. Close the tab and refresh the Setup page.

### 5. Configure and activate the agent (Step 4)

- Expand Step 4 Configure and Activate Agentforce Sales Coach and click Go to Agent Builder.
- In Agentforce Builder, select Agentforce Sales Coach and click Next.
- In Review Topics, make sure all available topics are added, then click Next.
- Enter Name `Sales Coach Agent`, API Name `Sales_Coach_Agent`, a description, a role (a digital Sales Coach Agent giving reps personalized coaching on their opportunity), and a company description for Acme (a B2B provider of energy-efficient IT hardware and networking equipment).
- Set Agent User to Sales Coach Agent. Check Keep a record of conversations with Enhanced Event Logs to review agent behavior. Then click Next.
- In Select Language and Tone, keep the defaults and click Next. In Select Data, leave it blank and click Create. Keep the tab open for the next unit.
- You can upload more resources later by clicking the book icon in the left-hand menu bar.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce Sales Coach | An Agentforce agent that gives sales reps personalized coaching for the opportunity they are working on. |
| Agentforce Sales Coach Setup wizard | The Setup page that lists required supporting features and walks you through enabling, user creation, access, and agent configuration. |
| Einstein Agent User | The profile (with the Einstein Agent user license) used for the Sales Coach Agent user. |
| Manage Agentforce Sales Coach | The permission set that lets a user configure Sales Coach. |
| Use Agentforce Sales Coach | The permission set that lets a user access and use Sales Coach. |
| Lightning App Builder | The tool used to edit the Opportunity Record page and add the Agentforce Sales Coach component. |
| Agentforce Builder | The tool where you create the Sales Coach agent, set its name, role, company, agent user, language, and data. |
| Enhanced Event Logs | An option that keeps a record of agent conversations so you can review agent behavior. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Open the setup wizard via Quick Find `Sales Coach` and click Enable All.
- [ ] Confirm Data Cloud is set up (Your Home Org Details visible), then refresh and toggle Sales Coach on.
- [ ] Create the Sales Coach Agent user (Einstein Agent license, Einstein Agent User profile, unique username).
- [ ] Assign the Sales Coach Agent permission set to the agent user.
- [ ] Assign yourself the Manage and Use Agentforce Sales Coach permission sets.
- [ ] Add Sales Coach to the Opportunity record page, then Save, Activate, and Assign as Org Default.
- [ ] Create the agent in Agentforce Builder: review topics, set name, API name, role, company, agent user, and Enhanced Event Logs.
- [ ] Keep the default language and tone, leave Select Data blank, and click Create.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Where does Agentforce Sales Coach exist within your Salesforce org?

- [ ] A. Lead Record Page
- [ ] B. Sales Record Page
- [ ] C. App Builder Page
- [x] **D. Opportunity Record Page** ✅

**Answer:** D

> [!TIP]
>
> **Why:** You add the Agentforce Sales Coach component to the Opportunity record page in Lightning App Builder. That page is where you engage with the coach. App Builder is only the tool used to edit the page.

### Question 2

True or false: Your Agentforce Sales Coach operates as a user in Salesforce.

- [x] **A. True** ✅
- [ ] B. False

**Answer:** A

> [!TIP]
>
> **Why:** True. You create a Sales Coach Agent user (Einstein Agent license, Einstein Agent User profile) and assign it the Agentforce Sales Coach permission set. You then select it as the Agent User when building the agent.

### Question 3

Which user license and profile do you use for the Sales Coach Agent user?

- [ ] A. Salesforce / Standard User
- [x] **B. Einstein Agent / Einstein Agent User** ✅
- [ ] C. Platform / Minimum Access
- [ ] D. Salesforce / System Administrator

**Answer:** B

> [!TIP]
>
> **Why:** The agent user is created with the Einstein Agent license and the Einstein Agent User profile.

### Question 4

Which permission set lets you configure Agentforce Sales Coach?

- [ ] A. Use Agentforce Sales Coach
- [ ] B. Sales Coach Agent
- [x] **C. Manage Agentforce Sales Coach** ✅
- [ ] D. Einstein Agent User

**Answer:** C

> [!TIP]
>
> **Why:** Manage Agentforce Sales Coach is assigned in Step 3 to users who configure the coach. Use Agentforce Sales Coach only grants usage. The Sales Coach Agent permission set goes to the agent user.

### Question 5

Which actions are part of adding Sales Coach to the Opportunity page? Select all that apply.

- [x] **A. Drag Agentforce Sales Coach above the Related Lists section** ✅
- [x] **B. Click Save, then Activate** ✅
- [x] **C. Assign as Org Default** ✅
- [ ] D. Add it to the Lead page layout

**Answer:** A, B, C

> [!TIP]
>
> **Why:** In App Builder you place the component above Related Lists, save, activate, and assign it as the org default for Desktop. Nothing in this unit involves the Lead page.

### Question 6

What should you do in the Select Data section when creating the agent in this unit?

- [ ] A. Upload a knowledge article
- [ ] B. Connect a Data Cloud DMO
- [x] **C. Leave it blank and click Create** ✅
- [ ] D. Select all objects

**Answer:** C

> [!TIP]
>
> **Why:** In this setup you leave Select Data blank and click Create. You can add resources later with the book icon.

### Question 7

What does the Enable All button in the Agentforce Sales Coach Setup wizard do?

- [ ] A. Assigns all permission sets to you
- [x] **B. Enables the required supporting features** ✅
- [ ] C. Activates the agent in Agentforce Builder
- [ ] D. Adds the component to Opportunity pages

**Answer:** B

> [!TIP]
>
> **Why:** The wizard shows required supporting features and their status, and Enable All turns on the ones that aren't yet enabled. The other tasks are separate steps.

### Question 8

Which permission set is assigned to the Sales Coach Agent user?

- [ ] A. Manage Agentforce Sales Coach
- [ ] B. Use Agentforce Sales Coach
- [x] **C. Sales Coach Agent** ✅
- [ ] D. Data Cloud Admin

**Answer:** C

> [!TIP]
>
> **Why:** In Step 2 you select the Sales Coach Agent checkbox when assigning permission sets. This gives the agent user the Agentforce Sales Coach permission set. The Manage and Use permission sets are for human users in Step 3.

### Question 9

Which settings are used when creating the agent in Agentforce Builder? Select all that apply.

- [x] **A. API Name `Sales_Coach_Agent`** ✅
- [x] **B. Agent User set to Sales Coach Agent** ✅
- [x] **C. Enhanced Event Logs checkbox selected** ✅
- [ ] D. Language and tone changed to custom values

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit sets the API name, the agent user, and enables Enhanced Event Logs. Language and tone are left at the defaults.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | A |
| 3 | B |
| 4 | C |
| 5 | A, B, C |
| 6 | C |
| 7 | B |
| 8 | C |
| 9 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Enable and Set Up Sales Cloud Coach](https://trailhead.salesforce.com/content/learn/modules/agentforce-for-sales-coaching-setup-and-customization/enable-and-set-up-sales-coach)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Sales Coach Setup and Customization**](../README.md) · [⬅️ Previous **1️⃣ Get to Know Sales Cloud Coach**](../01-get-to-know-sales-cloud-coach/README.md) · [↪️ Next **3️⃣ Customize Sales Cloud Coach**](../03-customize-sales-cloud-coach/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
