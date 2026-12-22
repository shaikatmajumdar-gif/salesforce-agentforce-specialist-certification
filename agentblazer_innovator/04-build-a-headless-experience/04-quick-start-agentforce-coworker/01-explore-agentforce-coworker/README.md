# Explore Agentforce Coworker

> [!NOTE]
>
> Section 1 of 1 · Module [Quick Start: Agentforce Coworker](https://trailhead.salesforce.com/content/learn/modules/quick-start-agentforce-coworker) · original page: [Explore Agentforce Coworker](https://trailhead.salesforce.com/content/learn/modules/quick-start-agentforce-coworker/explore-agentforce-coworker)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Agentforce Coworker, an autonomous AI teammate built into the Salesforce global search bar. It is also available in Salesforce Lightning, Salesforce Mobile and standalone Agentforce Coworker apps. You learn what problem it solves and its key capabilities (Search, Ask, Act, Build, Resume). You also learn which data sources it connects to by default and which ones are optional. You then enable it in a Trailhead playground: assign the Agentforce Coworker Admin permission set, turn it on in Setup, and grant users access. Finally, you try it in a Pronto account-manager scenario. You ask reasoned questions, follow up with context, route a request to a specialized agent, and enable the Act toggle so it can update records after you confirm.

---
---

[↩️ Back to **Quick Start: Agentforce Coworker**](../README.md)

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

### 1. The problem and what Agentforce Coworker is

- Teams switch between Salesforce, email and many other tools, copying data and hunting for answers. This is a tooling problem, not a people problem.
- Traditional keyword search returns a list of records. It cannot reason across data, answer follow-ups or take action.
- Agentforce Coworker is an autonomous AI teammate built into the Salesforce global search bar. It is accessible in Salesforce Lightning, Salesforce Mobile and the standalone Agentforce Coworker apps.
- It is designed headless-first: it is not tied to one UI and operates via APIs. It can also run inside other Salesforce apps behind the scenes.
- It works immediately with CRM data, with no implementation or professional services. It can be enabled in Setup in a few steps.
- Users search, ask and act in natural language from the search bar and the Ask button.
- Unlike Einstein Search, which only returns keyword-matched records, Agentforce Coworker reasons across data to give answers and acts by routing requests to specialized AI agents.

### 2. Key capabilities

- Search: searches Salesforce CRM data for ranked results plus a short AI-generated answer. If admins enable external sources such as Google Drive, users can sign in with their own accounts to search them too.
- Ask: holds a multiturn conversation, keeps context, and returns a synthesized answer with suggested next steps.
- Act: routes the request to the right AI agent. If admins enable it, users can also create or update records, within their existing permissions.
- Build: creates templated, reusable Skills from successful conversations. Skills combine instructions, context, agents and tools into shareable workflows.
- Resume: returns to prior interactions via the History panel so you can pick up where you left off.

### 3. Data sources and security

- Salesforce CRM data (Accounts, Opportunities, Contacts, Cases and custom objects) works out of the box with no setup.
- Optional sources, connected by admins in Setup: Slack (messages and channels), Data 360 objects (data model objects you ingested), Google Drive (files), Gmail (email messages) and Google Calendar (events).
- Google Workspace sources use federated search. External systems are queried in real time at query time, with no data ingestion or indexing. The exception is data already ingested by Data 360.
- For external sources like Google Workspace, each user signs in with their own account, so results reflect their individual access.
- Agentforce Coworker never bypasses the security model. Sharing rules, profiles, permission sets and Data 360 policies all apply.
- Admins can turn off or remove an additional data source at any time, which stops Coworker searching it for the whole org.

### 4. Setting up Agentforce Coworker

- Create a custom Trailhead Agentforce Coworker Playground (Create Playground, then Yes, Create Playground, then Launch). Note the expiration date, because you lose your work if the org expires before you finish.
- In Setup, go to Users, open your user, and under Permission Set Assignments choose Edit Assignments. Add the Agentforce Coworker Admin permission set and Save.
- In Setup Quick Find, search Agentforce Coworker and open Setup. Set the Turn on Agentforce Coworker toggle to On, then click Turn On in the disclaimer window. This can take a minute or two.
- The Manage Data section offers Add Existing Data and Connect External Data.
- Access is controlled through the Permission Set Group for Agentforce Coworker. In Manage Users, click Manage next to Manage Access to Agentforce Coworker, check the user, click Assign, then Done.

### 5. Using it: context, orchestration and updating records

- In the Sales app, click Ask next to the global search bar. A question such as asking about the Charity Night campaign results for Harvest Table Kitchen returns a reasoned answer with inline citations that link to the records.
- Follow-up questions keep context, so you do not repeat the account name. If the output is not a table, ask it to put the info into a table. Generative AI presentation varies.
- Agentforce Coworker is the front door to specialized agents (analytics, sales coaching, customer service, account management and more). It routes requests to enabled agents and surfaces their responses in one place. An example is asking an agent for a customer sentiment score.
- By default it does not update records directly. Asking for an update returns a message saying it cannot edit records.
- To enable updates: in Setup, open Agentforce Coworker, and in Manage Data check Add Existing Data. In the Salesforce row, turn the Act toggle On. It can then edit or update up to 15 records in one command. Refresh the browser afterward.
- Updates require you to click Confirm. Records are created or modified with the current user's permissions, which are checked only when the user confirms. If permissions are insufficient, the create or update fails.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce Coworker | An autonomous AI teammate built into the Salesforce global search bar that searches, answers questions and acts by routing to specialized agents. |
| Headless-first | A design approach in which Coworker is not tied to any single UI. It operates via APIs and meets users in the surfaces where they work. |
| Federated search | Search that pulls information from external systems at query time, with no data ingestion or indexing. Google Drive, Gmail and Google Calendar use it. |
| Skills | Templated, reusable workflows created with the Build capability. They combine instructions, context, agents and tools. |
| History panel | The place where users return to prior Coworker interactions (Resume capability). |
| Agentforce Coworker Admin | The permission set you assign to your user so you can configure Agentforce Coworker. |
| Act toggle | A setting in the Manage Data section (Salesforce row) that lets Coworker create or update records, up to 15 per command. |
| Data 360 objects | Data model objects (DMOs) ingested into Data 360 that admins can optionally connect as a Coworker data source. |
| Agent orchestration | Coworker acting as the front door that routes requests to the right specialized AI agent and returns the response in one place. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain what Agentforce Coworker is and where it is accessible.
- [ ] I can contrast Agentforce Coworker with Einstein Search.
- [ ] I can name the five capabilities: Search, Ask, Act, Build, Resume.
- [ ] I can list default versus optional data sources.
- [ ] I understand federated search and per-user Google sign-in.
- [ ] I know the setup steps: permission set, turn on in Setup, grant access via Manage Users.
- [ ] I know how to enable Act and that it is limited to 15 records per command.
- [ ] I know permissions are checked on Confirm and that the security model is never bypassed.
- [ ] I understand that Coworker routes requests to specialized agents.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What best distinguishes Agentforce Coworker from Einstein Search?

- [ ] A. Coworker only returns keyword-matched records
- [x] **B. Coworker reasons across data to give answers and can act by routing to AI agents** ✅
- [ ] C. Coworker requires a custom implementation project
- [ ] D. Coworker works only in the standalone app

**Answer:** B

> [!TIP]
>
> **Why:** Einstein Search returns only keyword-matched records. Coworker understands the question, synthesizes answers and acts by routing to specialized agents. It needs no implementation and is also available in Lightning, Mobile and the global search bar.

### Question 2

Which data source is available out of the box with no setup?

- [ ] A. Slack
- [ ] B. Google Drive
- [x] **C. Salesforce CRM data** ✅
- [ ] D. Gmail

**Answer:** C

> [!TIP]
>
> **Why:** Salesforce CRM data (Accounts, Opportunities, Contacts, Cases, custom objects) works out of the box. Slack, Data 360 and Google sources are optional and set up by admins.

### Question 3

Which are optional data sources an admin can connect? (Select all that apply.)

- [x] **A. Slack** ✅
- [x] **B. Data 360 objects** ✅
- [x] **C. Google Calendar** ✅
- [ ] D. Salesforce Accounts

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Slack, Data 360 and Google Workspace sources (Drive, Gmail, Calendar) are optional. Accounts are part of the default CRM data.

### Question 4

How does Coworker search Google Drive, Gmail and Google Calendar?

- [ ] A. By ingesting and indexing all the data into Salesforce first
- [x] **B. By federated search at query time using each user's own Google account** ✅
- [ ] C. By using one shared admin account for all users
- [ ] D. By exporting files nightly

**Answer:** B

> [!TIP]
>
> **Why:** Google Workspace uses federated search. It queries the external systems in real time with no ingestion, and each user signs in with their own account, so results reflect their individual access.

### Question 5

Which permission set do you assign to your user so you can configure Agentforce Coworker?

- [x] **A. Agentforce Coworker Admin** ✅
- [ ] B. Sales Cloud User
- [ ] C. System Integration
- [ ] D. Einstein Search Admin

**Answer:** A

> [!TIP]
>
> **Why:** The unit has you add Agentforce Coworker Admin from Available to Enabled Permission Sets on your user.

### Question 6

Which Coworker capability creates reusable, shareable workflows from successful conversations?

- [ ] A. Search
- [ ] B. Resume
- [x] **C. Build** ✅
- [ ] D. Ask

**Answer:** C

> [!TIP]
>
> **Why:** Build creates templated Skills that combine instructions, context, agents and tools. Resume returns to prior interactions through the History panel, and Ask holds multiturn conversations.

### Question 7

By default, what happens when you ask Coworker to update a contact's phone number?

- [ ] A. It updates it immediately
- [x] **B. It says it can't directly edit records** ✅
- [ ] C. It deletes the contact
- [ ] D. It asks Slack to do it

**Answer:** B

> [!TIP]
>
> **Why:** Updating records is not enabled by default. An admin must turn the Act toggle on in the Salesforce row of Manage Data.

### Question 8

After Act is enabled, how many records can Coworker create or update in a single command?

- [ ] A. 1
- [ ] B. 5
- [x] **C. 15** ✅
- [ ] D. 200

**Answer:** C

> [!TIP]
>
> **Why:** The unit states Coworker can edit or update up to 15 records in a single command.

### Question 9

When are the user's permissions checked for a create or update action?

- [ ] A. When the user types the prompt
- [ ] B. When the admin enables Act
- [x] **C. Only when the user clicks Confirm; insufficient permissions make the action fail** ✅
- [ ] D. Never, because Coworker uses admin permissions

**Answer:** C

> [!TIP]
>
> **Why:** Coworker uses the current user's permissions but checks them only when the user confirms. It never bypasses the security model.

### Question 10

Which statements about security are true? (Select all that apply.)

- [x] **A. Sharing rules and profiles still apply** ✅
- [x] **B. Admins can turn off an added data source for the whole org** ✅
- [ ] C. Coworker ignores permission sets for external data
- [x] **D. Data 360 policies apply** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Coworker never bypasses the security model: sharing rules, profiles, permission sets and Data 360 policies apply. Admins can disable or remove a source at any time.

### Question 11

After you ask about the Charity Night campaign, you type 'Compare it vs all the other promotions for this account'. Why does this work?

- [x] **A. Coworker keeps conversation context, so you don't need to repeat the account** ✅
- [ ] B. It reruns a keyword search
- [ ] C. The account is saved as a Skill
- [ ] D. The History panel auto-fills it

**Answer:** A

> [!TIP]
>
> **Why:** The Ask capability is multiturn and keeps context, so follow-ups don't need the account name repeated.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | A, B, C |
| 4 | B |
| 5 | A |
| 6 | C |
| 7 | B |
| 8 | C |
| 9 | C |
| 10 | A, B, D |
| 11 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Explore Agentforce Coworker](https://trailhead.salesforce.com/content/learn/modules/quick-start-agentforce-coworker/explore-agentforce-coworker)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Quick Start: Agentforce Coworker**](../README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
