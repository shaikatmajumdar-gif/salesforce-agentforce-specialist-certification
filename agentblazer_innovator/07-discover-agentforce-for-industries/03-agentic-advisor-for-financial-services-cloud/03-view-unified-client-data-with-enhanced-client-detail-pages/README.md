# View Unified Client Data with Enhanced Client Detail Pages

> [!NOTE]
>
> Section 3 of 5 · Module [Agentic Advisor for Financial Services Cloud](https://trailhead.salesforce.com/content/learn/modules/agentic-advisor-for-agentforce-financial-services) · original page: [View Unified Client Data with Enhanced Client Detail Pages](https://trailhead.salesforce.com/content/learn/modules/agentic-advisor-for-agentforce-financial-services/view-unified-client-data-with-enhanced-client-detail-pages)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how Enhanced Client Detail Pages in Agentic Advisor for Agentforce Financial Services give advisors a single, unified view of an individual client or a household. Pages combine data from Salesforce and Data 360, support both person accounts and household accounts, and are built from components such as Household Snapshot, Client Pulse, Insights and Actions, Financial Portfolio, and Relationships. The running example is advisor Ryan, who sees a Retain alert in Run My Day and uses the client detail page to understand why the client is at risk before scheduling a meeting (the next unit covers Meeting Concierge).

---
---

[↩️ Back to **Agentic Advisor for Financial Services Cloud**](../README.md) · [⬅️ Previous **2️⃣ Prioritize Advisor Work with Run My Day**](../02-prioritize-advisor-work-with-run-my-day/README.md) · [↪️ Next **4️⃣ Simplify Meetings with Meeting Concierge**](../04-simplify-meetings-with-meeting-concierge/README.md)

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

### 1. Why unified client details matter

- Before Enhanced Client Detail Pages, advisors like Ryan switched between the account record, separate financial systems, meeting notes, and email history. This cost time and client context and led to missed opportunities.
- Now all of a client's details appear in one view, so the advisor can understand the client's situation in seconds and walk into interactions prepared.
- This unit follows on from Run My Day: Ryan sees a Retain alert for an at-risk client and opens the client page before acting.

### 2. What Enhanced Client Detail Pages are

- They are unified profile pages for individual clients and for households.
- Each page shows financial health, relationship history, meeting activity, recommended actions, and more.
- They support the Person Account object for individual clients and the Account object for households.
- Individual and household contexts have different pages because they need different information. An individual page centers on one person's accounts and goals. A household page brings together the wider financial picture of everyone in the household.

### 3. Household pages and household management

- Household detail pages use the householding data model to include the correct accounts, members, and financial relationships.
- You can quickly create households from the Account object list view with an included flow.
- You can view or update households from detail pages with other included flows.
- Because the flows come with the product, admins can set up household management without building it from scratch.

### 4. Data sources

- Salesforce supplies accounts, cases, tasks, meeting history, and relationship data from Financial Services Cloud.
- Data 360 supplies financial account data, portfolio performance, and calculated insights from other systems.
- Components assemble both sources into one view, so advisors no longer switch between systems.

### 5. Client detail components

- Most components work on both individual and household pages.
- Household Snapshot shows the household's primary member with their roles and contact info. It works only on household account pages.
- Client Pulse uses the AI Summary page component and a provided prompt template to generate a snapshot of client sentiment and engagement. It surfaces signals hidden in structured data. For a household, it includes details of all household members.
- Insights and Actions suggests next best actions based on client data and goals.
- Financial Portfolio includes real-time financial data from external sources through Data 360. The unit also describes financial performance as reflecting live external data, so the numbers match what the client sees in their own accounts.
- Relationships shows household members and related contacts with an Actionable Relationship Center relationship graph.
- Each component pulls from the unified dataset, so the page tells a comprehensive story rather than a group of disconnected facts.

### 6. Ryan's scenario and what's next

- Ryan opens the account page for the at-risk client and uses the components to see why the client may leave the firm and move their investments.
- Insights and Actions guide where to start, and his experience tells him a client meeting is needed.
- He turns to the Meeting Concierge features in Agentic Advisor to schedule the meeting, covered in the next unit.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Enhanced Client Detail Pages | Unified profile pages for individual clients and households that show financial health, relationship history, meeting activity, and recommended actions in one view. |
| Person Account | The object that Enhanced Client Detail Pages use to support individual clients. |
| Household account | An Account object record that represents a household; household detail pages use it to show the wider financial picture of all members. |
| Householding data model | The data model household pages use to include the correct accounts, members, and financial relationships. |
| Data 360 | Source of financial account data, portfolio performance, and calculated insights from other systems. |
| Household Snapshot | Component showing the household's primary member with roles and contact info; household pages only. |
| Client Pulse | Component using the AI Summary page component and a provided prompt template to generate a snapshot of client sentiment and engagement. |
| Insights and Actions | Component that suggests next best actions based on client data and goals. |
| Financial Portfolio | Component with real-time financial data from external sources via Data 360. |
| Relationships | Component showing household members and related contacts using an Actionable Relationship Center relationship graph. |
| Run My Day | Agentic Advisor feature, covered in the previous unit, that prioritizes client interactions for advisors, for example with a Retain alert. |
| Meeting Concierge | Agentic Advisor features for meetings, covered in the next unit. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Describe how Enhanced Client Detail Pages combine Salesforce and Data 360 data.
- [ ] List what Salesforce supplies versus what Data 360 supplies.
- [ ] Explain that individual pages use Person Account and household pages use the Account object.
- [ ] Explain the difference in focus between an individual page and a household page.
- [ ] Recall that included flows create households from the Account list view and view or update them from detail pages.
- [ ] Name the five components and what each does.
- [ ] Remember that Household Snapshot works only on household pages.
- [ ] Recall that Client Pulse uses the AI Summary component and a provided prompt template.
- [ ] Explain how Ryan uses the page and what he does next.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What sources does an Enhanced Client Detail Page draw from to create a complete client view?

- [ ] A. The advisor’s personal notes, a compliance database, and a third-party analytics tool
- [ ] B. Only Salesforce data, including accounts, cases, and tasks
- [x] **C. Salesforce data such as accounts and meeting history, and Data 360 data, such as financial accounts and portfolio performance** ✅
- [ ] D. A data warehouse managed by the advisory firm’s IT team

**Answer:** C

> [!TIP]
>
> **Why:** Pages combine Salesforce data (accounts, cases, tasks, meeting history, relationships) with Data 360 data (financial accounts, portfolio performance, calculated insights). Salesforce alone would miss external financial data. The other options name sources the unit doesn't mention.

### Question 2

Which Enhanced Client Detail Pages component provides an AI-generated snapshot of client sentiment and engagement?

- [ ] A. Financial Performance
- [ ] B. Household Snapshot
- [ ] C. Insights and Actions
- [x] **D. Client Pulse** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Client Pulse uses the AI Summary page component and a provided prompt template to summarize sentiment and engagement. Household Snapshot shows the primary member and contact info. Insights and Actions suggests next best actions. Financial Performance shows live financial data.

### Question 3

Which objects do Enhanced Client Detail Pages support for individual clients and for households?

- [ ] A. Lead for individuals, Opportunity for households
- [x] **B. Person Account for individuals, Account for households** ✅
- [ ] C. Contact for individuals, Case for households
- [ ] D. Person Account for both

**Answer:** B

> [!TIP]
>
> **Why:** Individual pages support the Person Account object, and household pages support the Account object.

### Question 4

Which component works only on household account pages?

- [ ] A. Client Pulse
- [ ] B. Relationships
- [x] **C. Household Snapshot** ✅
- [ ] D. Insights and Actions

**Answer:** C

> [!TIP]
>
> **Why:** Household Snapshot shows the household's primary member with roles and contact info, so it applies only to household pages. Most other components work on both page types.

### Question 5

Which component suggests next best actions based on client data and goals?

- [x] **A. Insights and Actions** ✅
- [ ] B. Relationships
- [ ] C. Financial Portfolio
- [ ] D. Household Snapshot

**Answer:** A

> [!TIP]
>
> **Why:** Insights and Actions gives next-best-action guidance. Relationships shows a relationship graph, and Financial Portfolio shows external financial data.

### Question 6

Which statements about household management are true? Select all that apply.

- [x] **A. Households can be created from the Account object list view with an included flow** ✅
- [x] **B. Household detail pages use the householding data model** ✅
- [ ] C. Admins must build household management flows from scratch
- [x] **D. Households can be viewed or updated from detail pages with included flows** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Included flows create households from the Account list view and view or update them from detail pages, and household pages use the householding data model. Admins do not need to build these from scratch because the flows come with the product.

### Question 7

What does the Relationships component use to show household members and related contacts?

- [ ] A. A Data 360 calculated insight
- [x] **B. An Actionable Relationship Center relationship graph** ✅
- [ ] C. An AI Summary prompt template
- [ ] D. A Run My Day alert list

**Answer:** B

> [!TIP]
>
> **Why:** The Relationships component uses an Actionable Relationship Center relationship graph. The AI Summary prompt template is used by Client Pulse.

### Question 8

Why do the financial figures on the page match what the client sees in their own accounts?

- [ ] A. Advisors enter figures manually after each call
- [x] **B. Data 360 makes live data from external systems available to the page** ✅
- [ ] C. The figures are copied from meeting notes
- [ ] D. Cases in Salesforce store the balances

**Answer:** B

> [!TIP]
>
> **Why:** Data 360 makes live external system data available, so the financial components reflect real-time figures.

### Question 9

After reviewing the client's page, what does Ryan do next, and which feature set does he turn to?

- [ ] A. Closes the Retain alert, using Run My Day
- [x] **B. Schedules a client meeting, using Meeting Concierge** ✅
- [ ] C. Creates a new household, using a list view flow
- [ ] D. Edits the prompt template, using Client Pulse

**Answer:** B

> [!TIP]
>
> **Why:** Ryan decides a client meeting is needed to build the relationship, and he uses the Meeting Concierge features in Agentic Advisor to schedule it.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | D |
| 3 | B |
| 4 | C |
| 5 | A |
| 6 | A, B, D |
| 7 | B |
| 8 | B |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [View Unified Client Data with Enhanced Client Detail Pages](https://trailhead.salesforce.com/content/learn/modules/agentic-advisor-for-agentforce-financial-services/view-unified-client-data-with-enhanced-client-detail-pages)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentic Advisor for Financial Services Cloud**](../README.md) · [⬅️ Previous **2️⃣ Prioritize Advisor Work with Run My Day**](../02-prioritize-advisor-work-with-run-my-day/README.md) · [↪️ Next **4️⃣ Simplify Meetings with Meeting Concierge**](../04-simplify-meetings-with-meeting-concierge/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
