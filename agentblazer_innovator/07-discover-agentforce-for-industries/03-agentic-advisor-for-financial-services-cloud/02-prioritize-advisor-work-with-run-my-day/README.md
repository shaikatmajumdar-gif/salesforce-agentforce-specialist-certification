# Prioritize Advisor Work with Run My Day

> [!NOTE]
>
> Section 2 of 5 · Module [Agentic Advisor for Financial Services Cloud](https://trailhead.salesforce.com/content/learn/modules/agentic-advisor-for-agentforce-financial-services) · original page: [Prioritize Advisor Work with Run My Day](https://trailhead.salesforce.com/content/learn/modules/agentic-advisor-for-agentforce-financial-services/prioritize-advisor-work-with-run-my-day)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Run My Day, a feature of Agentic Advisor in Agentforce Financial Services. It solves a common problem for wealth advisors: starting the day without knowing where to begin, because information is scattered across calendars, lead queues, portfolio risk reports and compliance dashboards. You follow advisor Ryan Dobson of Cumulus Wealth as he uses Run My Day. It pulls signals from Data 360 and Salesforce into one prioritized workspace made of a Calendar and a Top Priorities component. Top Priorities is organized into groups (Grow, Retain, Service, Comply), insights and detail cards with one-click actions. Admins configure all of this in Setup.

---
---

[↩️ Back to **Agentic Advisor for Financial Services Cloud**](../README.md) · [⬅️ Previous **1️⃣ Get Started with the Agentic Advisor Experience Suite**](../01-get-started-with-the-agentic-advisor-experience-suite/README.md) · [↪️ Next **3️⃣ View Unified Client Data with Enhanced Client Detail Pages**](../03-view-unified-client-data-with-enhanced-client-detail-pages/README.md)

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

### 1. The advisor problem Run My Day solves

- Ryan Dobson is a financial advisor at Cumulus Wealth, a division of Cumulus Cloud Bank. He manages more than 100 clients, open service cases, compliance deadlines and referral opportunities.
- Before Run My Day his information was scattered across his calendar, the CRM lead queue, portfolio risk reports and a compliance dashboard. He spent the first hour of his day without accomplishing anything. He was never confident he had prioritized the right clients, and some clients had left because they felt ignored.
- Run My Day moves the advisor from fragmented, reactive prioritization to proactive, high-touch service.
- Ryan opens the Agentic Advisor app from the App Launcher and browses Run My Day. Insights and actions are waiting with no manual aggregation. The single view pulls signals from across his book of business into one prioritized workspace and surfaces clients at the right moment with context and clear next actions.

### 2. How Run My Day works

- Run My Day aggregates data and signals from Data 360 and Salesforce into a list of priorities for advisors.
- Data 360 Calculated Insights build metrics from unified data. They process household data, financial accounts, portfolio signals and event history to find clients' needs.
- Run My Day has two key components: the Calendar and Top Priorities.
- The Calendar shows the advisor's daily schedule. Its events link directly to Meeting Concierge meeting prep tools.
- Top Priorities shows ranked priorities organized into category groups, with insights and detail cards.

### 3. Three levels of Top Priorities

- Groups collect individual priorities into business needs: Retain, Service, Grow and Comply.
- Insights collect data signals and prioritized insights within each group. Examples in Retain are clients not contacted recently and upcoming client birthdays.
- Details are individual priority cards that explain the client's situation. They include context fields and one-click actions such as Draft Email, Schedule Meeting, Create Task and View Client Record.
- This drill-down goes from business need (group) to signal (insight) to individual priority (detail card).

### 4. Configuration by admins

- Salesforce admins configure Run My Day components in Setup.
- They decide which groups appear, which insights fire, what context shows on detail cards, and which actions are available.
- Each group is a distinct configuration workstream.
- Ryan's setup is just one example. A company can customize its groups, insights and details to fit its business.

### 5. Prioritized Meetings (Calendar)

- Ryan first reviews his calendar to prepare for the day's meetings.
- Each meeting detail card has a readiness indicator linked to Meeting Concierge, which helps him prepare quickly for each client conversation. Meeting Concierge is covered in a later unit.

### 6. Top Priorities groups in action

- Grow: includes referral leads from Intelligent Referral Management and proactive opportunity signals such as life events. Cards carry AI-generated summaries that help the advisor prioritize outreach. Referrals are covered in the final unit of the badge.
- Retain: shows at-risk clients surfaced by urgency signals. Insights include clients at risk of attrition, clients not contacted recently, and recent large withdrawals. Cards show assets under management and the signals driving the flag. Ryan uses the Draft Email one-click action, Agentforce generates the email, and he reviews and edits it before sending.
- Service: includes open cases, follow-ups and pending tasks that need advisor action. Cards are ranked by urgency and proximity to upcoming meetings. Ryan finds a pending beneficiary change and contacts the client to close the case.
- Comply: collects time-sensitive and regulatory obligations, such as expiring Know Your Customer details and required minimum distributions not yet processed. Actions include Create Task and View Client Record.

### 7. What's next

- After Run My Day, Ryan wants the full client picture. That comes from Enhanced Client Detail Pages, covered in the next unit.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Run My Day | An Agentic Advisor workspace that aggregates signals from Data 360 and Salesforce into a prioritized view for advisors, made up of a Calendar and Top Priorities. |
| Top Priorities | A Run My Day component that shows ranked priorities organized into groups, insights and detail cards. |
| Group | The top level of Top Priorities. It collects priorities into a business need: Retain, Service, Grow or Comply. |
| Insight | A level within a group that collects data signals and prioritized insights, for example clients not contacted recently. |
| Detail card | An individual priority card that explains a client's situation, with context fields and one-click actions. |
| Data 360 Calculated Insights | A tool that builds metrics from unified data. It processes household data, financial accounts, portfolio signals and event history to find client needs. |
| Meeting Concierge | Meeting prep tools linked from Calendar events and meeting cards through a readiness indicator. |
| Intelligent Referral Management | The source of referral leads shown in the Grow group. |
| Agentic Advisor app | The app an advisor opens from the App Launcher to reach Run My Day. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Describe Ryan's problem and how Run My Day addresses it.
- [ ] Name the two Run My Day components: Calendar and Top Priorities.
- [ ] Recall the three Top Priorities levels: groups, insights and detail cards.
- [ ] List the four groups (Grow, Retain, Service, Comply) and an example of each.
- [ ] Recall example one-click actions: Draft Email, Schedule Meeting, Create Task and View Client Record.
- [ ] Explain that admins configure groups, insights, context fields and actions in Setup.
- [ ] Know that Data 360 Calculated Insights feeds the signals.
- [ ] Know that the Calendar links to Meeting Concierge through a readiness indicator.
- [ ] Know that the next unit covers Enhanced Client Detail Pages.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How does Run My Day help advisors work more effectively and prioritize the best actions to take?

- [ ] A. It sends automated daily emails to clients highlighting portfolio performance and recommended next steps.
- [ ] B. It replaces advisors’ client conversations with AI-generated outreach.
- [x] **C. It aggregates signals from across an advisor’s book of business into a single workspace, eliminating the need to toggle between siloed systems.** ✅
- [ ] D. It syncs an advisor’s calendar with their clients’ custodian portals.

**Answer:** C

> [!TIP]
>
> **Why:** Run My Day pulls signals from across the book of business into one prioritized workspace, so advisors don't have to switch between calendars, lead queues, risk reports and dashboards. It doesn't email clients automatically. It doesn't replace conversations, because the advisor reviews and edits drafts. It doesn't sync with custodian portals.

### Question 2

How does the Top Priorities component organize an advisor’s daily work?

- [ ] A. Into a flat list of tasks sorted alphabetically by client name
- [x] **B. Into groups, insights, and detail cards that drill down from business need to individual priority** ✅
- [ ] C. Into a standard queue list
- [ ] D. Into a ranked list of clients sorted by assets under management

**Answer:** B

> [!TIP]
>
> **Why:** Top Priorities uses three levels: groups (business needs), insights (data signals within a group) and detail cards (individual priorities). It is not a flat alphabetical list, a standard queue or a list sorted only by assets under management.

### Question 3

Which two components make up Run My Day?

- [x] **A. Calendar and Top Priorities** ✅
- [ ] B. Lead Queue and Compliance Dashboard
- [ ] C. Meeting Concierge and Referral Manager
- [ ] D. Groups and Reports

**Answer:** A

> [!TIP]
>
> **Why:** Run My Day gathers insights into the Calendar and Top Priorities. Meeting Concierge is linked from the Calendar but is not a Run My Day component.

### Question 4

Which are the category groups in the Ryan Dobson example of Top Priorities?

- [x] **A. Retain** ✅
- [x] **B. Service** ✅
- [x] **C. Grow** ✅
- [x] **D. Comply** ✅
- [ ] E. Onboard

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The unit describes Retain, Service, Grow and Comply. Onboard is not mentioned.

### Question 5

Which group would show clients at risk of attrition and recent large withdrawals?

- [ ] A. Grow
- [x] **B. Retain** ✅
- [ ] C. Comply
- [ ] D. Service

**Answer:** B

> [!TIP]
>
> **Why:** Retain surfaces at-risk clients, with insights such as attrition risk, clients not contacted recently and recent large withdrawals. Grow covers referrals and opportunities, Comply covers regulatory obligations, and Service covers cases and tasks.

### Question 6

Who decides which groups appear, which insights fire, what context shows on detail cards and which actions are available?

- [ ] A. Each advisor at runtime
- [x] **B. Salesforce admins in Setup** ✅
- [ ] C. Clients through a portal
- [ ] D. Data 360 automatically with no configuration

**Answer:** B

> [!TIP]
>
> **Why:** Admins configure the Run My Day components in Setup. Each group is a distinct configuration workstream.

### Question 7

What does Data 360 Calculated Insights do for Run My Day?

- [ ] A. Sends emails to clients
- [x] **B. Builds metrics from unified data, such as household data, accounts, portfolio signals and event history, to find client needs** ✅
- [ ] C. Schedules meetings on the advisor's calendar
- [ ] D. Replaces the Calendar component

**Answer:** B

> [!TIP]
>
> **Why:** Calculated Insights builds metrics from unified data to identify client needs, and those metrics feed the priorities.

### Question 8

In the Service group, how are cards ranked?

- [ ] A. Alphabetically
- [x] **B. By urgency and proximity to upcoming meetings** ✅
- [ ] C. By client birthday
- [ ] D. Randomly

**Answer:** B

> [!TIP]
>
> **Why:** Service cards about open cases, follow-ups and pending tasks are ranked by urgency and proximity to upcoming meetings.

### Question 9

Ryan uses the Draft Email one-click action on a client not recently contacted. What happens next?

- [ ] A. The email is sent immediately without review
- [x] **B. Agentforce generates the email, and Ryan reviews and edits it before sending** ✅
- [ ] C. Ryan must write the email from scratch
- [ ] D. A task is created and no email is drafted

**Answer:** B

> [!TIP]
>
> **Why:** Agentforce generates the draft and the advisor stays in control, reviewing and editing before sending.

### Question 10

Which items are examples of Comply group content?

- [x] **A. Expiring Know Your Customer details** ✅
- [x] **B. Required minimum distributions not yet processed** ✅
- [ ] C. Referral leads from Intelligent Referral Management
- [ ] D. Upcoming client birthdays

**Answer:** A, B

> [!TIP]
>
> **Why:** Comply collects time-sensitive and regulatory obligations such as expiring KYC details and unprocessed RMDs. Referral leads belong to Grow and birthdays to Retain.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | B |
| 3 | A |
| 4 | A, B, C, D |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | B |
| 10 | A, B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Prioritize Advisor Work with Run My Day](https://trailhead.salesforce.com/content/learn/modules/agentic-advisor-for-agentforce-financial-services/prioritize-advisor-work-with-run-my-day)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentic Advisor for Financial Services Cloud**](../README.md) · [⬅️ Previous **1️⃣ Get Started with the Agentic Advisor Experience Suite**](../01-get-started-with-the-agentic-advisor-experience-suite/README.md) · [↪️ Next **3️⃣ View Unified Client Data with Enhanced Client Detail Pages**](../03-view-unified-client-data-with-enhanced-client-detail-pages/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
