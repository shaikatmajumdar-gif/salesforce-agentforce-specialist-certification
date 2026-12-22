# Simplify Meetings with Meeting Concierge

> [!NOTE]
>
> Section 4 of 5 · Module [Agentic Advisor for Financial Services Cloud](https://trailhead.salesforce.com/content/learn/modules/agentic-advisor-for-agentforce-financial-services) · original page: [Simplify Meetings with Meeting Concierge](https://trailhead.salesforce.com/content/learn/modules/agentic-advisor-for-agentforce-financial-services/simplify-meetings-with-meeting-concierge)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Meeting Concierge, an Agentforce-powered feature of the Agentic Advisor Experience suite for Financial Services Cloud. It helps wealth advisors plan, conduct, and follow up on client meetings, turning hours of manual work into minutes. You follow advisor Ryan through the three-stage meeting lifecycle (Pre Meeting, In Session, Post Meeting). You also see how Meeting Concierge connects to Run My Day and Enhanced Client Detail Pages. The unit takes about 10 minutes and doesn't go deep into setup. The separate Meeting Concierge badge covers setup.

---
---

[↩️ Back to **Agentic Advisor for Financial Services Cloud**](../README.md) · [⬅️ Previous **3️⃣ View Unified Client Data with Enhanced Client Detail Pages**](../03-view-unified-client-data-with-enhanced-client-detail-pages/README.md) · [↪️ Next **5️⃣ Grow Business with Referrals**](../05-grow-business-with-referrals/README.md)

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

### 1. Why Meeting Concierge exists

- Advisors do their best work when interacting with clients, but meeting admin is a burden. Ryan's prep used to take at least an hour: pulling financial data, reviewing portfolio performance in a custodian portal, sorting old emails, and typing an agenda.
- Meeting Concierge helps advisors plan, conduct, and follow up on meetings.
- It builds on Run My Day (a prioritized list of work) and Enhanced Client Detail Pages (aggregated client and household information).

### 2. Meeting Concierge basics

- It uses Agentforce to transform the meeting lifecycle, turning hours of manual work into minutes. It gives firms a repeatable, AI-assisted workflow for meeting prep, note taking, and follow-up.
- Advisors open it through a dedicated homepage or by selecting a meeting on the Run My Day page.
- Each meeting has its own meeting playbook record. With simple admin configuration, the system automatically creates it when a client meeting appears on the advisor's calendar (in Ryan's case, a flow created it), so no manual record creation is needed.
- Meeting playbooks are generated from role- and task-specific meeting playbook definitions. Admins configure these definitions with prompts, action plans, and Agentforce actions for each meeting type.
- Setup uses included templates and a low-code playbook builder. It guides admins through configuring meeting stages and assigning the definition to specific permission sets.
- Each playbook has three stages (tabs): Pre Meeting, In Session, and Post Meeting.

### 3. Pre-Meeting preparation (Pre Meeting tab)

- Agentforce generates a Client Summary covering financial health, goals, portfolio performance, past interactions, and life events. It assembles the summary from Salesforce and Data 360 data in seconds.
- Agentforce also generates a Meeting Preparation Brief with a suggested agenda.
- To change the Client Summary or Brief, the advisor selects Edit and makes changes, or describes the changes to Agentforce, which revises the output.
- The advisor works through preparation tasks defined by the admin in an Action Plan.
- The advisor can upload relevant documents and choose for Agentforce to summarize them and add the new information to the pre-meeting summaries.
- When ready, the advisor clicks Generate Meeting Discussion Guide. Agentforce creates a summary and agenda to follow during the meeting.

### 4. In-Meeting facilitation (In Session tab)

- The advisor uses the AI-generated Meeting Discussion Guide to stay focused on the agenda and critical client decisions. It can be edited before the meeting, manually or by asking Agentforce to revise it.
- The advisor can capture audio with the client's consent, type notes into the meeting session, upload reference documents, and upload handwritten notes.
- Written notes, audio summaries, and uploaded materials are captured in the meeting playbook.
- Meeting Concierge does not store full audio recordings or transcripts. It retains only AI-generated summaries of audio discussions, so firms stay within compliance rules.
- Selecting Generate Meeting Follow-Up moves to the Post Meeting tab and generates follow-up notes.

### 5. Post-Meeting follow-up (Post Meeting tab)

- Agentforce combines meeting notes with the client's Salesforce and Data 360 data to generate a structured follow-up summary covering topics discussed, decisions made, and next steps.
- The advisor reviews, refines, and saves the Meeting Follow-Up Summary. It becomes part of Salesforce records only after the advisor accepts and saves it, so the advisor stays in control of the firm's single source of truth.
- Post-meeting Agentforce actions include drafting a follow-up email, updating financial goals, creating follow-up tasks, updating household members, and creating referrals. Agentforce ranks the actions relevant to the meeting summary.
- The advisor also works through a list of meeting follow-up tasks so nothing slips through the cracks.
- Next unit: Intelligent Referral Management.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Meeting Concierge | An Agentforce-powered tool that helps advisors plan, conduct, and follow up on meetings through an AI-assisted workflow. |
| Meeting playbook | A record created for each meeting that organizes the advisor's work into Pre Meeting, In Session, and Post Meeting stages. |
| Meeting playbook definition | A role- and task-specific configuration, built by admins, with prompts, action plans, and Agentforce actions for a meeting type. Meeting playbooks are generated from it. |
| Client Summary | An AI-generated pre-meeting summary of the client's financial health, goals, portfolio performance, past interactions, and life events. |
| Meeting Preparation Brief | An Agentforce-generated brief with a suggested agenda, produced in the Pre Meeting stage. |
| Meeting Discussion Guide | An AI-generated summary and agenda used during the meeting on the In Session tab. It's created with Generate Meeting Discussion Guide. |
| Meeting Follow-Up Summary | A structured post-meeting summary of topics, decisions, and next steps. It becomes a Salesforce record only after the advisor saves it. |
| Action Plan | A set of tasks defined by the admin, such as meeting preparation tasks, that the advisor works through. |
| Data 360 | The data source, along with Salesforce data, that Agentforce uses to generate summaries. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can describe Meeting Concierge and how it reduces advisors' admin burden.
- [ ] I can name the three playbook stages: Pre Meeting, In Session, Post Meeting.
- [ ] I know how a meeting playbook is created and who defines meeting playbook definitions.
- [ ] I can list what the Client Summary covers and where its data comes from.
- [ ] I know how to edit AI-generated summaries, briefs, and guides: Edit, or ask Agentforce.
- [ ] I know what Generate Meeting Discussion Guide and Generate Meeting Follow-Up do.
- [ ] I remember that audio recordings and transcripts aren't stored, only AI summaries.
- [ ] I know the follow-up summary is saved to records only after the advisor accepts it.
- [ ] I can list the post-meeting Agentforce actions.
- [ ] I can explain how Meeting Concierge connects to Run My Day and Client Detail Pages.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How does Meeting Concierge reduce administrative burdens for wealth advisors?

- [ ] A. It cancels low-priority meetings automatically to free up an advisor’s schedule.
- [ ] B. It replaces client meetings with AI-generated video summaries sent directly to clients.
- [x] **C. It transforms meeting prep, notetaking, and follow-up from hours of manual work into minutes with AI-assisted workflows.** ✅
- [ ] D. It pulls meeting notes from custodian portals and files them automatically in Salesforce.

**Answer:** C

> [!TIP]
>
> **Why:** Meeting Concierge uses Agentforce to create a repeatable AI-assisted workflow for prep, note taking, and follow-up, turning hours into minutes. It doesn't cancel meetings, replace client meetings, or pull notes from custodian portals.

### Question 2

How can a financial advisor change AI-generated summaries and briefs in Meeting Concierge?

- [ ] A. Submit a revision request to the compliance team, who reviews and approves AI-generated content before it’s saved.
- [x] **B. Select Edit and then type changes directly, or describe the desired changes to Agentforce, which revises the output.** ✅
- [ ] C. Delete the AI-generated summary and manually retype the content in the meeting playbook.
- [ ] D. Adjust the meeting playbook definition in Setup to regenerate the summary with updated parameters.

**Answer:** B

> [!TIP]
>
> **Why:** Advisors can select Edit and change content, or tell Agentforce what to change. They don't need compliance approval, retyping, or admin changes to the definition.

### Question 3

What are the three stages (tabs) of a meeting playbook?

- [ ] A. Plan, Execute, Review
- [x] **B. Pre Meeting, In Session, Post Meeting** ✅
- [ ] C. Prepare, Meet, Close
- [ ] D. Client Summary, Discussion Guide, Follow-Up

**Answer:** B

> [!TIP]
>
> **Why:** Each meeting playbook has Pre Meeting, In Session, and Post Meeting tabs. The other options are not the stage names; the last one lists generated outputs.

### Question 4

How is a meeting playbook record typically created for a client meeting?

- [ ] A. The advisor manually creates it for each meeting.
- [x] **B. The system automatically creates it when a client meeting appears on the advisor’s calendar, with simple admin configuration.** ✅
- [ ] C. The client creates it through a portal.
- [ ] D. An admin creates it by hand after each meeting.

**Answer:** B

> [!TIP]
>
> **Why:** With admin configuration, playbooks are created automatically (for Ryan, via a flow) when a client meeting event is created, so no manual record creation is needed.

### Question 5

Which does Meeting Concierge retain from audio captured during a meeting?

- [ ] A. Full audio recordings only
- [ ] B. Full transcripts only
- [ ] C. Both recordings and transcripts
- [x] **D. Only AI-generated summaries of the audio discussions** ✅

**Answer:** D

> [!TIP]
>
> **Why:** It doesn't store full audio or transcripts. It keeps only AI-generated summaries, which helps firms stay within compliance rules.

### Question 6

When does the Meeting Follow-Up Summary become part of Salesforce records?

- [ ] A. Immediately when Agentforce generates it
- [x] **B. Only after the advisor reviews, accepts, and saves it** ✅
- [ ] C. After an admin approves it
- [ ] D. At the end of each day automatically

**Answer:** B

> [!TIP]
>
> **Why:** The advisor stays in control: the generated summary becomes a record only after they accept and save it.

### Question 7

Which are post-meeting Agentforce actions mentioned in this unit? (Select all that apply.)

- [x] **A. Drafting a follow-up email** ✅
- [x] **B. Updating financial goals** ✅
- [x] **C. Creating referrals** ✅
- [ ] D. Cancelling the client’s account

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Post-meeting actions include drafting follow-up emails, updating financial goals, creating follow-up tasks, updating household members, and creating referrals. Cancelling accounts isn't one of them.

### Question 8

Who configures meeting playbook definitions, and what do they include?

- [ ] A. Advisors, who add client notes
- [x] **B. Salesforce admins, who configure prompts, action plans, and Agentforce actions for each meeting type** ✅
- [ ] C. Clients, who set the agenda
- [ ] D. Compliance officers, who store audio transcripts

**Answer:** B

> [!TIP]
>
> **Why:** Admins configure role- and task-specific meeting playbook definitions with prompts, action plans, and Agentforce actions, using templates and a low-code playbook builder.

### Question 9

Which button does the advisor click in the Pre Meeting stage when ready to meet the client?

- [ ] A. Generate Meeting Follow-Up
- [x] **B. Generate Meeting Discussion Guide** ✅
- [ ] C. Save Follow-Up Summary
- [ ] D. Edit Client Summary

**Answer:** B

> [!TIP]
>
> **Why:** Generate Meeting Discussion Guide creates the summary and agenda used during the meeting. Generate Meeting Follow-Up is used at the end of the meeting to move to Post Meeting.

### Question 10

Which data sources does Agentforce use to assemble the Client Summary?

- [x] **A. Salesforce and Data 360 data** ✅
- [ ] B. Only emails from the advisor's inbox
- [ ] C. Only custodian portal data
- [ ] D. Only uploaded documents

**Answer:** A

> [!TIP]
>
> **Why:** The Client Summary is assembled from Salesforce and Data 360 data in seconds. Uploaded documents can be summarized and added, but they aren't the only source.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | B |
| 3 | B |
| 4 | B |
| 5 | D |
| 6 | B |
| 7 | A, B, C |
| 8 | B |
| 9 | B |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Simplify Meetings with Meeting Concierge](https://trailhead.salesforce.com/content/learn/modules/agentic-advisor-for-agentforce-financial-services/simplify-meetings-with-meeting-concierge)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentic Advisor for Financial Services Cloud**](../README.md) · [⬅️ Previous **3️⃣ View Unified Client Data with Enhanced Client Detail Pages**](../03-view-unified-client-data-with-enhanced-client-detail-pages/README.md) · [↪️ Next **5️⃣ Grow Business with Referrals**](../05-grow-business-with-referrals/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
