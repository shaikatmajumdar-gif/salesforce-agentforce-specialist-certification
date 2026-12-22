# Use Meeting Concierge for a Client Meeting

> [!NOTE]
>
> Section 2 of 3 · Module [Meeting Concierge](https://trailhead.salesforce.com/content/learn/modules/meeting-concierge) · original page: [Use Meeting Concierge for a Client Meeting](https://trailhead.salesforce.com/content/learn/modules/meeting-concierge/use-meeting-concierge-for-a-client-meeting)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit follows Ryan Dobson, a financial advisor at Cumulus Wealth, through a full client meeting using Meeting Concierge and Agentforce Financial Services. Before, Ryan spent hours pulling client data, checking a custodian portal, reading emails and texts, taking handwritten notes and turning them into follow-ups. With Meeting Concierge, the work splits into three stages inside a meeting playbook record: pre-meeting preparation (Pre Meeting tab), in-meeting facilitation (In Session tab) and post-meeting follow-up (Post Meeting tab). At each stage Agentforce generates AI content that the user can review and edit, and checklists keep tasks trackable. By the end you should be able to describe the pre-meeting tools, explain how to capture notes and stay on task in a meeting, and describe how to generate summaries, post-meeting actions and complete follow-up checklists.

---
---

[↩️ Back to **Meeting Concierge**](../README.md) · [⬅️ Previous **1️⃣ Get Started with Meeting Concierge**](../01-get-started-with-meeting-concierge/README.md) · [↪️ Next **3️⃣ Configure Meeting Concierge**](../03-configure-meeting-concierge/README.md)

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

### 1. Meeting playbook and the three stages

- A flow automatically creates the meeting playbook record when the user has a meeting with the client on their calendar. The next unit covers the flow.
- The user opens the Meeting Concierge home page and selects the upcoming meeting playbook record.
- The playbook has three tabs that match the stages: Pre Meeting, In Session and Post Meeting.
- Agentforce builds content from household data and related records in seconds instead of hours.

### 2. Pre-meeting preparation (Pre Meeting tab)

- The AI-generated Client Summary covers financial health, relationship health, goal progress, portfolio performance, past interactions and life events. The admin can configure the prompt to include information from other objects.
- The Meeting Preparation Brief summarizes recent changes and suggests a meeting agenda.
- If the user uploads a document to the pre-meeting step, they can ask Agentforce to summarize it. Agentforce adds the new information to the pre-meeting summaries, and the Meeting Preparation Brief regenerates with the new client details.
- The user does not have to accept the generated brief as is. They select Edit, then either type changes manually or enter a description of the change and let Agentforce revise it. They then save their work.
- The Meeting Preparation Tasks checklist is powered by the Action Plans feature, which the admin configures. Each checklist item maps to a task record in Salesforce, so preparation is trackable and reportable across the team. Users can add more tasks.
- After closing the open tasks, the user clicks Generate Meeting Discussion Guide to have Agentforce create a summary and agenda for the meeting.

### 3. In-meeting facilitation (In Session tab)

- The AI-generated Meeting Discussion Guide on the In Session tab keeps the advisor focused on the agenda and critical client decisions. As with the preparation brief, it can be edited manually or by asking Agentforce to revise it.
- The user types notes directly into the meeting session, uploads reference documents, and can upload handwritten notes from the session.
- The meeting playbook captures the full context: written notes, audio summaries and uploaded materials.
- Meeting Concierge does not store full audio recordings or transcripts. It keeps only AI-generated summaries of the audio discussions.
- At the end of the meeting the user clicks Generate Meeting Follow-Up. This moves them to the Post Meeting tab and generates follow-up notes.

### 4. Post-meeting follow-up (Post Meeting tab)

- The Meeting Follow-Up Summary is generated from notes, audio summaries, other in-meeting content and the rest of the client's information. It is structured around topics discussed, decisions made and next steps.
- The user can edit the summary manually or give Agentforce written instructions to refine it.
- The summary becomes part of Salesforce records only after the user reviews, accepts and saves it. This keeps the user in control of what goes into the firm's single source of truth.
- Post-meeting Agentforce actions appear based on the meeting content, so only the most applicable actions show in the playbook.
- Create Email drafts a personalized client email summarizing key discussion points and next steps.
- Suggest Action Items creates a prioritized task list for the user and team, for example a task to schedule a follow-up meeting about a client need that came up.
- Update Life Event or Goals uses meeting notes to add or update a life event or financial goal. For example, a new child can lead to a suggested life event and a college savings goal.
- The Meeting Follow-Up Tasks checklist makes sure no task is forgotten, which builds client confidence and can increase assets under management.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Meeting Concierge | A feature of Agentforce Financial Services that uses AI to help client-facing professionals prepare for, run and follow up on client meetings. |
| Meeting playbook record | The record, created automatically by a flow from a calendar event, that holds the Pre Meeting, In Session and Post Meeting content for one meeting. |
| Client Summary | An AI-generated summary of the client's financial health, relationship health, goal progress, portfolio performance, past interactions and life events. |
| Meeting Preparation Brief | An AI-generated summary of recent changes with a suggested meeting agenda. It regenerates when a summarized document is added. |
| Meeting Preparation Tasks | A checklist powered by Action Plans. Each item maps to a Salesforce task record. |
| Meeting Discussion Guide | An AI-generated summary and agenda used on the In Session tab to stay on the agenda and focus on critical decisions. |
| Meeting Follow-Up Summary | A structured AI-generated summary of topics discussed, decisions made and next steps. It is saved to Salesforce records only after a user reviews and saves it. |
| Create Email | A post-meeting Agentforce action that drafts a personalized client email. |
| Suggest Action Items | A post-meeting Agentforce action that creates a prioritized task list from the meeting content. |
| Update Life Event or Goals | A post-meeting Agentforce action that adds or updates a life event or financial goal from meeting notes. |
| Meeting Follow-Up Tasks | The post-meeting checklist that makes sure no follow-up task is forgotten. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Name the three playbook tabs and what each stage does: Pre Meeting, In Session, Post Meeting.
- [ ] List what the Client Summary covers.
- [ ] Explain what the Meeting Preparation Brief contains and how uploading a document changes it.
- [ ] Describe two ways to edit AI-generated content: manually, or by instructing Agentforce.
- [ ] Explain that Action Plans power the checklists and that each item maps to a task record.
- [ ] Know which button moves you between stages: Generate Meeting Discussion Guide and Generate Meeting Follow-Up.
- [ ] Remember that only AI-generated summaries of audio are kept, with no recordings or transcripts.
- [ ] Remember that the Follow-Up Summary is saved to records only after the user reviews and saves it.
- [ ] Be able to describe Create Email, Suggest Action Items and Update Life Event or Goals.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

When a user uploads a new document to the Pre Meeting tab, what can Meeting Concierge do with it?

- [ ] A. Store the file on the client’s account record.
- [x] **B. Summarize the document and add details to the Meeting Preparation Brief.** ✅
- [ ] C. Convert the document into an Agentforce action.
- [ ] D. Flag the document for admin review so it can be included in summaries.

**Answer:** B

> [!TIP]
>
> **Why:** Agentforce can summarize an uploaded document and add the new information to the pre-meeting summaries, so the Meeting Preparation Brief regenerates with the new client details. The unit does not describe storing it on the account, turning it into an action, or admin review.

### Question 2

After a meeting, Agentforce generates a Meeting Follow-Up Summary. When is this summary saved as part of Salesforce records?

- [ ] A. When the meeting ends
- [ ] B. When its related task is marked complete
- [x] **C. When a user reviews and saves it** ✅
- [ ] D. When an admin publishes it to the meeting playbook definition

**Answer:** C

> [!TIP]
>
> **Why:** The summary becomes part of Salesforce records only after the user reviews, accepts and saves it. This keeps the user in control of what is tracked.

### Question 3

Which tab holds the Meeting Discussion Guide used during the client conversation?

- [ ] A. Pre Meeting
- [x] **B. In Session** ✅
- [ ] C. Post Meeting
- [ ] D. Home

**Answer:** B

> [!TIP]
>
> **Why:** The Meeting Discussion Guide is on the In Session tab. Pre Meeting holds the Client Summary and Preparation Brief, and Post Meeting holds the follow-up summary and actions.

### Question 4

What does Meeting Concierge retain from audio discussions during a meeting?

- [ ] A. Full audio recordings
- [ ] B. Full transcripts
- [x] **C. Only AI-generated summaries** ✅
- [ ] D. Nothing at all

**Answer:** C

> [!TIP]
>
> **Why:** Meeting Concierge does not store full recordings or transcripts. It keeps only AI-generated summaries of the audio discussions.

### Question 5

Which topics does the AI-generated Client Summary cover? Select all that apply.

- [x] **A. Goal progress** ✅
- [x] **B. Portfolio performance** ✅
- [x] **C. Life events** ✅
- [ ] D. Admin prompt configuration history

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The Client Summary covers financial health, relationship health, goal progress, portfolio performance, past interactions and life events. Admin prompt configuration history is not part of it.

### Question 6

What powers the Meeting Preparation Tasks checklist, and how do its items relate to Salesforce data?

- [ ] A. Flow Orchestration. Each item is a case.
- [x] **B. Action Plans. Each item maps to a task record.** ✅
- [ ] C. Einstein Activity Capture. Each item is an event.
- [ ] D. Prompt Builder. Each item is a note.

**Answer:** B

> [!TIP]
>
> **Why:** The Action Plans feature, configured by the admin, powers the checklist. Each item maps to a task record, which keeps preparation trackable and reportable across the team.

### Question 7

A client mentions during the meeting that they are expecting a new child. Which post-meeting action can suggest a new life event and a college savings goal?

- [ ] A. Create Email
- [ ] B. Suggest Action Items
- [x] **C. Update Life Event or Goals** ✅
- [ ] D. Generate Meeting Discussion Guide

**Answer:** C

> [!TIP]
>
> **Why:** Update Life Event or Goals uses meeting notes to add or update life events and financial goals. Create Email drafts a client email, and Suggest Action Items creates a prioritized task list.

### Question 8

The advisor doesn't like part of the generated Meeting Preparation Brief. What can he do?

- [ ] A. Nothing, because AI output is locked
- [x] **B. Select Edit and type changes manually** ✅
- [x] **C. Select Edit and describe the change so Agentforce revises it** ✅
- [ ] D. Ask the admin to regenerate it from the playbook definition

**Answer:** B, C

> [!TIP]
>
> **Why:** Users can select Edit and either type changes manually or enter a description of the change for Agentforce to apply. No admin involvement is needed.

### Question 9

How does a meeting playbook record get created for an upcoming client meeting?

- [ ] A. The advisor creates it manually each time.
- [x] **B. A flow creates it automatically from the meeting on the advisor's calendar.** ✅
- [ ] C. Agentforce creates it when the Follow-Up Summary is saved.
- [ ] D. The custodian portal sends it.

**Answer:** B

> [!TIP]
>
> **Why:** A flow automatically creates the playbook record because the meeting is on the advisor's calendar. The next unit covers this flow.

### Question 10

What happens when the advisor clicks Generate Meeting Follow-Up at the end of the meeting?

- [x] **A. The advisor moves to the Post Meeting tab and follow-up notes are generated.** ✅
- [ ] B. The meeting playbook definition is deleted.
- [ ] C. The Meeting Preparation Brief is regenerated.
- [ ] D. All checklist tasks are closed automatically.

**Answer:** A

> [!TIP]
>
> **Why:** Clicking Generate Meeting Follow-Up moves the user to the Post Meeting tab and generates the follow-up notes. It does not close tasks or touch the definition.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | C |
| 5 | A, B, C |
| 6 | B |
| 7 | C |
| 8 | B, C |
| 9 | B |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Use Meeting Concierge for a Client Meeting](https://trailhead.salesforce.com/content/learn/modules/meeting-concierge/use-meeting-concierge-for-a-client-meeting)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Meeting Concierge**](../README.md) · [⬅️ Previous **1️⃣ Get Started with Meeting Concierge**](../01-get-started-with-meeting-concierge/README.md) · [↪️ Next **3️⃣ Configure Meeting Concierge**](../03-configure-meeting-concierge/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
