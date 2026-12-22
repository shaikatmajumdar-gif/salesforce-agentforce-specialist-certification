# Get Started with Meeting Concierge

> [!NOTE]
>
> Section 1 of 3 · Module [Meeting Concierge](https://trailhead.salesforce.com/content/learn/modules/meeting-concierge) · original page: [Get Started with Meeting Concierge](https://trailhead.salesforce.com/content/learn/modules/meeting-concierge/get-started-with-meeting-concierge)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Meeting Concierge, an Agentforce-powered Salesforce feature that supports the whole meeting lifecycle for client-facing professionals such as financial advisors. It explains the problems it solves (scattered prep, divided attention in meetings, inconsistent follow-up), the two groups of objects behind it (setup objects and run-time objects), and the Meeting Concierge home page where meeting workflows start.

---
---

[↩️ Back to **Meeting Concierge**](../README.md) · [↪️ Next **2️⃣ Use Meeting Concierge for a Client Meeting**](../02-use-meeting-concierge-for-a-client-meeting/README.md)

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

### 1. Modern Meeting Management

- Client-facing professionals, such as financial advisors, depend on meetings, but each good meeting needs tedious research and administrative work.
- Before a meeting, people compile scattered information from multiple systems by hand, so the quality of preparation becomes inconsistent when meetings are frequent.
- During a meeting, divided attention is the challenge: taking detailed notes while staying engaged with the client can cause nuanced concerns and decisions to be abbreviated or lost.
- After a meeting, people turn raw notes into follow-up tasks, emails, and Salesforce record updates. Quality and timeliness often depend on individual habits rather than a consistent process.
- Meeting Concierge eases these pressures by embedding Agentforce AI into the entire meeting lifecycle: pre-meeting preparation, in-meeting facilitation, and post-meeting follow-through.

### 2. Your Meeting Agent

- Meeting Concierge is an Agentforce-powered Salesforce feature that transforms the full meeting lifecycle, turning hours of manual work into minutes.
- Before the meeting: you prepare with context assembled automatically from existing client financial and relationship data.
- During the meeting: you capture structured meeting notes while staying fully present in the client discussion.
- After the meeting: you follow through with AI-generated post-meeting summaries and complete next steps.
- The result is a repeatable, AI-assisted workflow. Less time goes to administration and more to conversations that move relationships forward and grow revenue.

### 3. Key Objects: Setup Objects

- There are two groups of objects: setup objects and run-time objects.
- Setup objects define each repeatable meeting type. Admins configure them in a low-code setup flow.
- `Meeting Playbook Definition`: a reusable template for a meeting type, defining its stages, prompts, and actions.
- `Meeting Playbook Definition Stage`: defines each pre-meeting, in-session, and post-meeting stage and connects it to prompts, actions, and action plan templates. There is one record per stage per meeting playbook definition.
- `Meeting Playbook Definition Stage Capability`: defines the associated AI prompt templates and actions that power content generation and actions at each stage.
- `Meeting Playbook Definition Permission Set`: connects a meeting playbook definition to the permission sets that can use it.

### 4. Key Objects: Run-Time Objects

- Run-time objects store the work your team does as they prepare for, conduct, and follow up on meetings. Your team uses them every time they work with Meeting Concierge.
- `Meeting Playbook`: tracks each client or account meeting, using capabilities specified in a meeting playbook definition.
- `Meeting Playbook Stage`: stores information about each stage of a meeting, such as associated action plans. There is one record per stage per meeting playbook.
- `Meeting Playbook Stage Text`: stores the AI-generated and user-edited content for each stage.
- `Meeting Playbook Stage Capability`: tracks which actions are running or have run.
- `Meeting Playbook Stage Content Document`: relates a playbook stage to an uploaded document and stores that document's AI-generated summary.

### 5. Meeting Concierge Home

- The Meeting Concierge home page is where you start meeting workflows.
- From it you can find past and upcoming meetings.
- From it you can also open a meeting playbook to prepare, conduct, or follow up on a meeting.
- For any individual meeting, you work through the entire lifecycle from a single meeting playbook record.
- The next unit follows a financial advisor using Meeting Concierge for a client meeting, from preparation through follow-up.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Meeting Concierge | An Agentforce-powered Salesforce feature that supports the full meeting lifecycle: pre-meeting preparation, in-meeting facilitation, and post-meeting follow-through. |
| Setup objects | Objects that define each repeatable meeting type. Admins configure them in a low-code setup flow. |
| Run-time objects | Objects that store the work a team does as they prepare for, conduct, and follow up on meetings. |
| Meeting Playbook Definition | A reusable template for a meeting type, defining its stages, prompts, and actions. |
| Meeting Playbook Definition Stage | Defines a pre-meeting, in-session, or post-meeting stage and links it to prompts, actions, and action plan templates. One record per stage per definition. |
| Meeting Playbook Definition Stage Capability | Defines the AI prompt templates and actions that power content generation and actions at each stage. |
| Meeting Playbook Definition Permission Set | Connects a meeting playbook definition to the permission sets that can use it. |
| Meeting Playbook | A run-time record that tracks a client or account meeting using capabilities from a meeting playbook definition. |
| Meeting Playbook Stage | Stores information about a meeting stage, such as associated action plans. One record per stage per meeting playbook. |
| Meeting Playbook Stage Text | Stores the AI-generated and user-edited content for each stage. |
| Meeting Playbook Stage Capability | Tracks which actions are running or have run. |
| Meeting Playbook Stage Content Document | Relates a playbook stage to an uploaded document and stores that document's AI-generated summary. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain how Meeting Concierge uses Agentforce before, during, and after a meeting.
- [ ] I can name the challenges of manual meeting prep, note-taking, and follow-up.
- [ ] I can tell setup objects from run-time objects.
- [ ] I can state the role of each of the four setup objects.
- [ ] I can state the role of each of the five run-time objects.
- [ ] I know that one meeting playbook record covers every stage of a meeting.
- [ ] I can describe what you can do from the Meeting Concierge home page.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which object is a reusable blueprint that defines the stages, prompts, and actions for a meeting type?

- [ ] A. Meeting Playbook Stage
- [x] **B. Meeting Playbook Definition** ✅
- [ ] C. Meeting Playbook Stage Text
- [ ] D. Meeting Playbook

**Answer:** B

> [!TIP]
>
> **Why:** Meeting Playbook Definition is the reusable template for a meeting type. Meeting Playbook is the run-time record for a specific meeting. Meeting Playbook Stage and Stage Text are run-time objects that store stage information and content.

### Question 2

Where does a user complete their preparation, facilitation, and follow-up work?

- [ ] A. In separate apps for each stage of the meeting
- [ ] B. In a meeting playbook definition record
- [x] **C. Within a single meeting playbook that contains every stage** ✅
- [ ] D. In an Agentforce chat window

**Answer:** C

> [!TIP]
>
> **Why:** For each meeting, users work through the whole lifecycle from a single meeting playbook record. The definition is an admin setup template, and the stages are not split across separate apps.

### Question 3

Which object stores the AI-generated and user-edited content for each stage?

- [x] **A. Meeting Playbook Stage Text** ✅
- [ ] B. Meeting Playbook Definition Stage Capability
- [ ] C. Meeting Playbook Stage Capability
- [ ] D. Meeting Playbook Definition Permission Set

**Answer:** A

> [!TIP]
>
> **Why:** Meeting Playbook Stage Text holds the AI-generated and user-edited content. The capability objects define or track actions, and the permission set object controls access.

### Question 4

Which of the following are setup objects? Select all that apply.

- [x] **A. Meeting Playbook Definition Stage** ✅
- [ ] B. Meeting Playbook Stage Content Document
- [x] **C. Meeting Playbook Definition Permission Set** ✅
- [ ] D. Meeting Playbook Stage Capability

**Answer:** A, C

> [!TIP]
>
> **Why:** Setup objects have 'Definition' in their names. Meeting Playbook Stage Content Document and Meeting Playbook Stage Capability are run-time objects.

### Question 5

What does the Meeting Playbook Definition Permission Set object do?

- [ ] A. Stores AI summaries of uploaded documents
- [x] **B. Connects a meeting playbook definition to the permission sets that can use it** ✅
- [ ] C. Tracks which actions are running
- [ ] D. Defines the AI prompt templates for each stage

**Answer:** B

> [!TIP]
>
> **Why:** It links a playbook definition to the permission sets allowed to use it. Document summaries belong to Stage Content Document, running actions to Stage Capability, and prompt templates to Definition Stage Capability.

### Question 6

Which object relates a playbook stage to an uploaded document and stores that document's AI-generated summary?

- [ ] A. Meeting Playbook Stage Text
- [x] **B. Meeting Playbook Stage Content Document** ✅
- [ ] C. Meeting Playbook Definition Stage
- [ ] D. Meeting Playbook

**Answer:** B

> [!TIP]
>
> **Why:** Meeting Playbook Stage Content Document connects a stage to an uploaded document and stores its AI-generated summary.

### Question 7

Which three parts of the meeting lifecycle does Meeting Concierge support?

- [x] **A. Pre-meeting preparation, in-meeting facilitation, post-meeting follow-through** ✅
- [ ] B. Lead capture, opportunity management, contract renewal
- [ ] C. Scheduling, billing, reporting
- [ ] D. Onboarding, training, certification

**Answer:** A

> [!TIP]
>
> **Why:** Meeting Concierge embeds Agentforce AI into the entire meeting lifecycle: before, during, and after the meeting.

### Question 8

What can you do from the Meeting Concierge home page? Select all that apply.

- [x] **A. Find past and upcoming meetings** ✅
- [x] **B. Open a meeting playbook to prepare, conduct, or follow up on a meeting** ✅
- [ ] C. Edit the Apex code for meeting prompts
- [ ] D. Configure the low-code setup flow for permission sets

**Answer:** A, B

> [!TIP]
>
> **Why:** Home is where you find meetings and open a meeting playbook. Configuring meeting types is done by admins in the low-code setup flow using setup objects.

### Question 9

How many records exist for the Meeting Playbook Stage object?

- [ ] A. One per meeting playbook definition
- [x] **B. One per stage per meeting playbook** ✅
- [ ] C. One per user
- [ ] D. One per uploaded document

**Answer:** B

> [!TIP]
>
> **Why:** Meeting Playbook Stage has one record per stage per meeting playbook. The setup counterpart, Meeting Playbook Definition Stage, has one record per stage per definition.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | A |
| 4 | A, C |
| 5 | B |
| 6 | B |
| 7 | A |
| 8 | A, B |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get Started with Meeting Concierge](https://trailhead.salesforce.com/content/learn/modules/meeting-concierge/get-started-with-meeting-concierge)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Meeting Concierge**](../README.md) · [↪️ Next **2️⃣ Use Meeting Concierge for a Client Meeting**](../02-use-meeting-concierge-for-a-client-meeting/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
