# Agentic Advisor for Financial Services Cloud

> [!NOTE]
>
> Study guide for the Trailhead module [Agentic Advisor for Financial Services Cloud](https://trailhead.salesforce.com/content/learn/modules/agentic-advisor-for-agentforce-financial-services) · 5 sections · 47 quiz questions · ~35 mins · +500 Points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Discover Agentforce for Industries**](../README.md) · [⬅️ Previous **2️⃣ Agentforce for Financial Services**](../02-agentforce-for-financial-services/README.md) · [↪️ Next **4️⃣ Meeting Concierge**](../04-meeting-concierge/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Get Started with the Agentic Advisor Experience Suite](01-get-started-with-the-agentic-advisor-experience-suite/README.md) · 9 questions
   - This unit introduces Agentic Advisor, an AI-driven workspace in Financial Services Cloud for high-touch financial advisors. It explains the problem it solves (advisors spend almost 70% of their time on tasks unrelated to client service), the benefits for advisors, admins and leadership, the four key features (Run My Day, Enhanced Client Detail Pages, Meeting Concierge, Intelligent Referral Management), and how Financial Services Cloud and Data 360 provide the data foundation that links them together.
2. [2️⃣ Prioritize Advisor Work with Run My Day](02-prioritize-advisor-work-with-run-my-day/README.md) · 10 questions
   - This unit introduces Run My Day, a feature of Agentic Advisor in Agentforce Financial Services. It solves a common problem for wealth advisors: starting the day without knowing where to begin, because information is scattered across calendars, lead queues, portfolio risk reports and compliance dashboards. You follow advisor Ryan Dobson of Cumulus Wealth as he uses Run My Day. It pulls signals from Data 360 and Salesforce into one prioritized workspace made of a Calendar and a Top Priorities component. Top Priorities is organized into groups (Grow, Retain, Service, Comply), insights and detail cards with one-click actions. Admins configure all of this in Setup.
3. [3️⃣ View Unified Client Data with Enhanced Client Detail Pages](03-view-unified-client-data-with-enhanced-client-detail-pages/README.md) · 9 questions
   - This unit explains how Enhanced Client Detail Pages in Agentic Advisor for Agentforce Financial Services give advisors a single, unified view of an individual client or a household. Pages combine data from Salesforce and Data 360, support both person accounts and household accounts, and are built from components such as Household Snapshot, Client Pulse, Insights and Actions, Financial Portfolio, and Relationships. The running example is advisor Ryan, who sees a Retain alert in Run My Day and uses the client detail page to understand why the client is at risk before scheduling a meeting (the next unit covers Meeting Concierge).
4. [4️⃣ Simplify Meetings with Meeting Concierge](04-simplify-meetings-with-meeting-concierge/README.md) · 10 questions
   - This unit introduces Meeting Concierge, an Agentforce-powered feature of the Agentic Advisor Experience suite for Financial Services Cloud. It helps wealth advisors plan, conduct, and follow up on client meetings, turning hours of manual work into minutes. You follow advisor Ryan through the three-stage meeting lifecycle (Pre Meeting, In Session, Post Meeting). You also see how Meeting Concierge connects to Run My Day and Enhanced Client Detail Pages. The unit takes about 10 minutes and doesn't go deep into setup. The separate Meeting Concierge badge covers setup.
5. [5️⃣ Grow Business with Referrals](05-grow-business-with-referrals/README.md) · 9 questions
   - This unit covers Intelligent Referral Management in Agentic Advisor for Financial Services Cloud. It explains how referrers create referrals with a dynamic intake form, how the routing engine assigns them to the right specialist or queue, and how specialists review referrals in Run My Day and convert them to opportunities. You follow wealth advisor Ryan, who creates a mortgage referral after a client meeting and also works inbound referrals.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Get Started with the Agentic Advisor Experience Suite

- [ ] Describe Agentic Advisor as an AI-driven, Salesforce-native workspace built on the Financial Services data model.
- [ ] Recall that advisors spend almost 70% of their time on non-client tasks.
- [ ] Name the four key features and what each does.
- [ ] Explain benefits for advisors, admins and leadership.
- [ ] Explain how Data 360, DMO mappings and First Party Connectors form the data foundation.
- [ ] Describe the feedback loop where generated data and insights improve prioritization.

### Prioritize Advisor Work with Run My Day

- [ ] Describe Ryan's problem and how Run My Day addresses it.
- [ ] Name the two Run My Day components: Calendar and Top Priorities.
- [ ] Recall the three Top Priorities levels: groups, insights and detail cards.
- [ ] List the four groups (Grow, Retain, Service, Comply) and an example of each.
- [ ] Recall example one-click actions: Draft Email, Schedule Meeting, Create Task and View Client Record.
- [ ] Explain that admins configure groups, insights, context fields and actions in Setup.
- [ ] Know that Data 360 Calculated Insights feeds the signals.
- [ ] Know that the Calendar links to Meeting Concierge through a readiness indicator.
- [ ] Know that the next unit covers Enhanced Client Detail Pages.

### View Unified Client Data with Enhanced Client Detail Pages

- [ ] Describe how Enhanced Client Detail Pages combine Salesforce and Data 360 data.
- [ ] List what Salesforce supplies versus what Data 360 supplies.
- [ ] Explain that individual pages use Person Account and household pages use the Account object.
- [ ] Explain the difference in focus between an individual page and a household page.
- [ ] Recall that included flows create households from the Account list view and view or update them from detail pages.
- [ ] Name the five components and what each does.
- [ ] Remember that Household Snapshot works only on household pages.
- [ ] Recall that Client Pulse uses the AI Summary component and a provided prompt template.
- [ ] Explain how Ryan uses the page and what he does next.

### Simplify Meetings with Meeting Concierge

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

### Grow Business with Referrals

- [ ] Describe how Intelligent Referral Management captures, routes, and tracks referrals.
- [ ] Name the two parties (referrer and specialist) and the tools each uses.
- [ ] List the types of referrers: internal employees, leadership, and external partners.
- [ ] Explain how referrals differ from leads (the Referral object relates to customers and multiple opportunities).
- [ ] Explain that admins configure the routing engine without custom code.
- [ ] Describe how the dynamic intake form adapts to the selected product and shows a referral number after submission.
- [ ] Know where referral tools appear: Meeting Concierge (Post Meeting stage) and Run My Day (Grow group).
- [ ] Explain what a specialist sees on a referral and what carries over when it is converted to opportunities.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Agentic Advisor for Financial Services Cloud](https://trailhead.salesforce.com/content/learn/modules/agentic-advisor-for-agentforce-financial-services)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Discover Agentforce for Industries**](../README.md) · [⬅️ Previous **2️⃣ Agentforce for Financial Services**](../02-agentforce-for-financial-services/README.md) · [↪️ Next **4️⃣ Meeting Concierge**](../04-meeting-concierge/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
