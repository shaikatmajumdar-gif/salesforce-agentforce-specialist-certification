# Configure Meeting Concierge

> [!NOTE]
>
> Section 3 of 3 · Module [Meeting Concierge](https://trailhead.salesforce.com/content/learn/modules/meeting-concierge) · original page: [Configure Meeting Concierge](https://trailhead.salesforce.com/content/learn/modules/meeting-concierge/configure-meeting-concierge)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how admins set up Meeting Concierge so advisors get a useful Agentforce-powered meeting experience. Admins build and publish meeting playbook definitions in the low-code Playbook Builder, which has three steps: Define, Configure, and Assign & Activate. They can start from scratch or clone a template, such as Periodic Review or Sales Prospecting in Agentforce for Financial Services. Admins also clone and activate the Create Meeting from Event template flow. It automatically creates meeting playbooks from calendar events that include a client attendee. The basic steps for turning on Meeting Concierge aren't covered here. They're in Set Up Meeting Concierge in Salesforce Help.

---
---

[↩️ Back to **Meeting Concierge**](../README.md) · [⬅️ Previous **2️⃣ Use Meeting Concierge for a Client Meeting**](../02-use-meeting-concierge-for-a-client-meeting/README.md)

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

### 1. Why admin setup matters

- Before users can simplify meeting prep and follow-up, admins create and publish meeting playbook definitions, configure AI prompts and action plans, and assign playbooks to user profiles.
- These decisions shape which meeting types appear, how content is generated, and which actions are available at each stage.
- Turning on Meeting Concierge is not covered in this unit. See Set Up Meeting Concierge in Salesforce Help.

### 2. Playbook Builder: the three steps

- The Playbook Builder is a guided, low-code tool. It defines the AI prompts, Agentforce actions, and stages standard to each type of meeting.
- The steps are Define, Configure, and Assign & Activate.

### 3. Define step

- Admins set the playbook name and description.
- Admins review the included meeting stages. There are always three predefined stages: Pre-Meeting Preparation, In-Meeting Facilitation, and Post-Meeting Follow-Up.

### 4. Configure step

- Admins customize the components, prompt templates, action plan templates, and Agentforce actions for each stage.
- The Prompt Template Selector and Action Plans Selector assign company-approved templates to components.
- A visual editor shows how each stage appears to users.
- Admins can remove some stage components, but others are required.

### 5. Assign & Activate step

- Admins publish the playbook and grant access to specific permission sets.
- With the right permission sets, users see only the meeting experiences that apply to their role.
- Admins can access all playbook definitions regardless of the permission sets selected.
- Users can't create a meeting playbook from a definition until an admin fully configures and activates it.

### 6. Starting from a template

- Admins can build a definition from scratch or customize a template included with Meeting Concierge.
- Agentforce for Financial Services includes Periodic Review, for annual and quarterly client meetings, with preloaded review-focused prompt templates and action plans.
- It also includes Sales Prospecting, for new business meetings, with preloaded prospect-focused prompts and actions.
- Admins can clone and customize these templates to fit their organization's needs and workflows.

### 7. Connecting meetings to user calendars

- Meeting Concierge includes a template flow, Create Meeting from Event. It spares users from manually creating a meeting playbook for each client interaction.
- When a new event includes a client attendee, the flow identifies the client's associated household record. It then selects the appropriate meeting playbook definition and creates a meeting playbook record automatically.
- The new meeting playbook appears on the Meeting Concierge home page.
- Admins clone and activate the template flow, then customize the clone. They can adjust event categories, household association logic, and how meeting types map to meeting playbook definitions.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Meeting Concierge | An Agentforce feature that simplifies the meeting lifecycle: pre-meeting preparation, in-meeting facilitation, and post-meeting follow-up. |
| Playbook Builder | The guided, low-code tool admins use to create meeting playbook definitions in three steps: Define, Configure, and Assign & Activate. |
| Meeting playbook definition | The admin-built configuration for a type of meeting. It holds the AI prompts, Agentforce actions, and stages that meeting playbooks are created from. |
| Meeting playbook | The record a user works from for a specific meeting. It's created from a meeting playbook definition, manually or by flow. |
| Prompt Template Selector | A Configure-step tool for assigning company-approved prompt templates to stage components. |
| Action Plans Selector | A Configure-step tool for assigning company-approved action plan templates to stage components. |
| Periodic Review | An Agentforce for Financial Services definition template for annual and quarterly client meetings. |
| Sales Prospecting | An Agentforce for Financial Services definition template for new business meetings. |
| Create Meeting from Event | A template flow that automatically creates a meeting playbook when a new calendar event includes a client attendee. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Name the three Playbook Builder steps and what is done in each.
- [ ] List the three predefined meeting stages.
- [ ] Explain that the Prompt Template Selector and Action Plans Selector assign company-approved templates.
- [ ] Explain why users can't use a definition until it's fully configured and activated.
- [ ] Describe the Periodic Review and Sales Prospecting templates.
- [ ] Describe what triggers the Create Meeting from Event flow and what it does.
- [ ] Remember that admins clone, activate, and customize the template flow.
- [ ] Remember that admins see all playbook definitions regardless of permission sets.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What do admins define in the Configure step of the Playbook Builder?

- [ ] A. The playbook name and description
- [x] **B. The prompt templates, action plan templates, and Agentforce actions for each component in each stage** ✅
- [ ] C. The permission sets that can access the meeting playbook definition
- [ ] D. The flow that creates meeting playbooks from details in calendar events

**Answer:** B

> [!TIP]
>
> **Why:** The Configure step is where admins customize components and assign prompt templates, action plan templates, and Agentforce actions for each stage. Name and description belong to Define. Permission sets belong to Assign & Activate. The calendar flow is set up separately from the Playbook Builder.

### Question 2

What triggers the Create Meeting from Event flow to create a meeting playbook?

- [ ] A. A user launches a meeting session from the Meeting Concierge home page.
- [ ] B. An admin publishes a new meeting playbook definition.
- [x] **C. A new calendar event is created with a client attendee.** ✅
- [ ] D. A client record is updated with a new life event.

**Answer:** C

> [!TIP]
>
> **Why:** The flow runs when a new event includes a client attendee. It then finds the household, selects a definition, and creates the meeting playbook. The other options aren't triggers.

### Question 3

Which are the three steps of the Playbook Builder, in order?

- [x] **A. Define, Configure, Assign & Activate** ✅
- [ ] B. Configure, Define, Publish
- [ ] C. Create, Test, Deploy
- [ ] D. Define, Assign, Configure

**Answer:** A

> [!TIP]
>
> **Why:** The Playbook Builder walks through Define, Configure, and then Assign & Activate.

### Question 4

Which stages are always predefined in a meeting playbook definition?

- [x] **A. Pre-Meeting Preparation, In-Meeting Facilitation, and Post-Meeting Follow-Up** ✅
- [ ] B. Prospecting, Review, and Closing
- [ ] C. Define, Configure, and Activate
- [ ] D. Scheduling, Meeting, and Billing

**Answer:** A

> [!TIP]
>
> **Why:** The Define step shows three predefined stages that follow the meeting lifecycle. Define, Configure, and Activate are Playbook Builder steps, not stages.

### Question 5

Which tasks are done in the Assign & Activate step? (Select all that apply.)

- [x] **A. Publishing the playbook** ✅
- [x] **B. Granting access to specific permission sets** ✅
- [ ] C. Assigning prompt templates to components
- [ ] D. Reviewing the predefined stages

**Answer:** A, B

> [!TIP]
>
> **Why:** Assign & Activate is for publishing and granting permission set access. Assigning prompt templates happens in Configure, and reviewing stages happens in Define.

### Question 6

A user can't create a meeting playbook from a definition. What is a likely reason?

- [x] **A. The definition hasn't been fully configured and activated by an admin.** ✅
- [ ] B. The user has too many permission sets.
- [ ] C. The definition is based on a template.
- [ ] D. The Create Meeting from Event flow was cloned.

**Answer:** A

> [!TIP]
>
> **Why:** Users can't create a meeting playbook from a definition until an admin fully configures and activates it. Using a template or cloning the flow doesn't prevent this.

### Question 7

Which meeting playbook definition template supports annual and quarterly client meetings?

- [ ] A. Sales Prospecting
- [x] **B. Periodic Review** ✅
- [ ] C. Create Meeting from Event
- [ ] D. Post-Meeting Follow-Up

**Answer:** B

> [!TIP]
>
> **Why:** Periodic Review is for annual and quarterly client meetings. Sales Prospecting is for new business meetings. Create Meeting from Event is a flow, and Post-Meeting Follow-Up is a stage.

### Question 8

What should an admin do to start using calendar-based automatic meeting playbook creation?

- [x] **A. Clone and activate the Create Meeting from Event template flow, then customize it** ✅
- [ ] B. Ask each user to build a meeting playbook manually
- [ ] C. Remove the Pre-Meeting Preparation stage
- [ ] D. Grant all users admin access to every definition

**Answer:** A

> [!TIP]
>
> **Why:** Admins clone and activate the template flow, then customize event categories, household association logic, and meeting type mapping.

### Question 9

What does the Create Meeting from Event flow do after it sees a new event with a client attendee? (Select all that apply.)

- [x] **A. Identifies the client's associated household record** ✅
- [x] **B. Selects the appropriate meeting playbook definition** ✅
- [x] **C. Creates a meeting playbook record** ✅
- [ ] D. Deletes the calendar event

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The flow finds the household, selects a definition, and creates the meeting playbook, which appears on the Meeting Concierge home page. It doesn't delete events.

### Question 10

Which statement about stage components in the Configure step is true?

- [x] **A. Admins can remove some components, but others are required.** ✅
- [ ] B. Admins can remove any component.
- [ ] C. Components can't be changed.
- [ ] D. Only users can remove components.

**Answer:** A

> [!TIP]
>
> **Why:** The Configure step lets admins remove some components, but others are required. A visual editor shows how each stage appears to users.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | A |
| 4 | A |
| 5 | A, B |
| 6 | A |
| 7 | B |
| 8 | A |
| 9 | A, B, C |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Configure Meeting Concierge](https://trailhead.salesforce.com/content/learn/modules/meeting-concierge/configure-meeting-concierge)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Meeting Concierge**](../README.md) · [⬅️ Previous **2️⃣ Use Meeting Concierge for a Client Meeting**](../02-use-meeting-concierge-for-a-client-meeting/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
