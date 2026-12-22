# Grow Business with Referrals

> [!NOTE]
>
> Section 5 of 5 · Module [Agentic Advisor for Financial Services Cloud](https://trailhead.salesforce.com/content/learn/modules/agentic-advisor-for-agentforce-financial-services) · original page: [Grow Business with Referrals](https://trailhead.salesforce.com/content/learn/modules/agentic-advisor-for-agentforce-financial-services/grow-business-with-referrals)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers Intelligent Referral Management in Agentic Advisor for Financial Services Cloud. It explains how referrers create referrals with a dynamic intake form, how the routing engine assigns them to the right specialist or queue, and how specialists review referrals in Run My Day and convert them to opportunities. You follow wealth advisor Ryan, who creates a mortgage referral after a client meeting and also works inbound referrals.

---
---

[↩️ Back to **Agentic Advisor for Financial Services Cloud**](../README.md) · [⬅️ Previous **4️⃣ Simplify Meetings with Meeting Concierge**](../04-simplify-meetings-with-meeting-concierge/README.md)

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

### 1. Why referrals need management

- Advisors often find opportunities during client meetings. One example is a client who needs funding for a company they own, which could lead to business for another bank vertical.
- Agentic Advisor tracks these opportunities in Referral records.
- Referrals grow revenue in wealth management and financial services, but they are often lost in daily work. There is usually no simple, automated way to create a referral, route it to the right person, and track follow-through. There is also often no efficient way to manage incoming referrals.
- Intelligent Referral Management in Agentic Advisor closes these gaps.

### 2. How Intelligent Referral Management works

- Two parties are involved: the referrer (referral source), who creates the referral, and the specialist, who follows up on it.
- Referrers use a dynamic intake form. When a referrer selects a product, only the relevant fields appear.
- Specialists receive a list of referrals with context from Salesforce and other data sources.
- Referrers can be internal employees, such as bank branch employees who earn referral incentives. They can be management and leadership who create high-priority referrals for VIPs. They can also be external partners and centers of influence, such as attorneys, accountants, and real estate agents.
- Referrals are not the same as leads. Leads are for new customers and follow a linear process that converts one lead to one opportunity. Intelligent Referral Management uses the standard Referral object, which relates to customers and to multiple opportunities.
- Admins configure a routing engine, with no custom code, to assign referrals to the best user or queue.
- As specialists work a referral, the system maintains incentive attribution for the referrer.
- Example: Ryan creates a referral for an existing wealth client who wants insurance. The system links it to the client's account. An insurance specialist creates an opportunity from it. The opportunity relates to the referral record and keeps Ryan's incentive attribution accurate.
- The tools appear in two places. In Meeting Concierge, Agentforce analyzes meeting notes and client context and flags referral opportunities in the Post Meeting stage. In Run My Day, prioritized referrals appear in the Grow group.

### 3. Creating a referral with the intake form

- Ryan's client mentioned buying a vacation home and needing a mortgage. Home loans are outside his expertise, but Cumulus has a home loan division.
- Meeting Concierge analyzed the notes and prioritized a smart action to create a referral during post-meeting follow-up.
- Selecting the action starts the dynamic intake form. When Ryan picks a product such as a mortgage, the form shows only the relevant fields and steps. It also shows his progress toward completion.
- After submission, the form shows a referral number.
- The referral routes to a colleague who works with home loans, based on rules that Salesforce admins configure in setup.
- The referrer tracks progress through status updates on the referral record. For example, Ryan can see when the specialist contacts the client or schedules a meeting.

### 4. Converting referrals and following up

- Ryan also receives inbound referrals from retail bankers, other financial services team members, bank partners, and clients' attorneys and accountants. He explores them in the Grow group on Run My Day.
- Opening a referral shows the referrer's notes, enriched data from Data 360, and Agentforce-generated talking points for the first call.
- Agentforce can draft a personalized first email that the advisor reviews and sends in one click.
- The advisor converts the referral to one or more opportunities. The referral's data, activities, and referrer attribution carry over to the new opportunities.

### 5. Wrap up

- The Agentic Advisor flow in this badge runs in four steps. Run My Day surfaced an at-risk client. Client Detail Pages gave a complete client view. Meeting Concierge supported the meeting. Intelligent Referral Management captured and followed up on referrals.
- Data created along the way strengthens the foundation for Agentic Advisor features. That data is aggregated from the Financial Services data model and Data 360.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Intelligent Referral Management | The Agentic Advisor capability for capturing, routing, tracking, and converting referrals. |
| Referral object | The standard object used for referrals. It relates to customers and to multiple opportunities, unlike a lead. |
| Referrer | The person or source who creates a referral, such as an employee, a leader, or an external partner. |
| Specialist | The person who follows up on a referral and converts it to opportunities. |
| Referral intake form | A dynamic form that shows only the fields and steps relevant to the selected product, and shows progress. |
| Routing engine | An admin-configured, no-code engine that assigns referrals to the best user or queue. |
| Incentive attribution | Information that credits the referrer and carries over to opportunities created from the referral. |
| Grow group | The group in Run My Day where prioritized referrals appear. |
| Center of influence | An external referral source, such as a client's attorney, accountant, or real estate agent. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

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

## 📝 Quiz

### Question 1

How does Intelligent Referral Management help wealth advisors keep referral opportunities from getting lost?

- [ ] A. It stores referrals in a personal spreadsheet for each advisor.
- [x] **B. It captures referrals, routes them to the correct specialist, and tracks follow-through.** ✅
- [ ] C. It replaces client meetings with automated emails.
- [ ] D. It sends an AI-generated email about each referral.

**Answer:** B

> [!TIP]
>
> **Why:** It captures referrals, routes them to the right specialist, and tracks follow-through. Spreadsheets are the kind of manual approach it replaces. It does not replace meetings. AI-drafted emails are only one optional feature and do not prevent loss.

### Question 2

How is a referral assigned to the correct user or queue?

- [ ] A. Advisors message colleagues to find a taker.
- [ ] B. The referral stays unassigned until a specialist claims it.
- [x] **C. A routing engine assigns it based on rules admins configure.** ✅
- [ ] D. The form assigns every referral to a single queue.

**Answer:** C

> [!TIP]
>
> **Why:** Admins configure a routing engine with no custom code. It assigns referrals to the best user or queue. The other options describe manual or fixed assignment, which the feature avoids.

### Question 3

Where do prioritized referrals appear for a specialist in Agentic Advisor?

- [x] **A. In the Grow group on Run My Day** ✅
- [ ] B. In the Post Meeting stage only
- [ ] C. In the Lead list view
- [ ] D. In Setup

**Answer:** A

> [!TIP]
>
> **Why:** Prioritized referrals appear in the Grow group on Run My Day. Meeting Concierge flags referral opportunities in the Post Meeting stage for the referrer, not the specialist's list.

### Question 4

Which statements correctly distinguish referrals from leads?

- [x] **A. Leads are designed for new customers and convert one lead to one opportunity.** ✅
- [x] **B. Referrals use the standard Referral object, which relates to customers and multiple opportunities.** ✅
- [ ] C. Referrals are just another type of lead.
- [ ] D. Referrals can only be created by external partners.

**Answer:** A, B

> [!TIP]
>
> **Why:** Leads follow a linear single-lead-to-single-opportunity process for new customers. Referrals use the Referral object, which relates to customers and multiple opportunities. Referrals are not leads, and referrers include internal employees, leaders, and external partners.

### Question 5

What happens in the referral intake form when a referrer selects a product such as a mortgage?

- [ ] A. The form closes and an email is sent.
- [x] **B. The form shows only the relevant fields and steps.** ✅
- [ ] C. All possible fields for every product are shown.
- [ ] D. The referral is converted automatically.

**Answer:** B

> [!TIP]
>
> **Why:** The intake form is dynamic. It adapts to the selected product and shows only the relevant fields and steps.

### Question 6

How does Ryan know his referral is progressing?

- [x] **A. He follows status updates on the referral record.** ✅
- [ ] B. He must call the specialist each week.
- [ ] C. He receives no visibility after submitting.
- [ ] D. He re-submits the form.

**Answer:** A

> [!TIP]
>
> **Why:** Referrers can follow status updates on the referral record. These show, for example, when the specialist contacts the client or schedules a meeting.

### Question 7

Which items can a specialist review when opening an inbound referral?

- [x] **A. The referrer's notes** ✅
- [x] **B. Enriched data from Data 360** ✅
- [x] **C. Agentforce-generated talking points for the first call** ✅
- [ ] D. The referrer's incentive payout calculation

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The specialist sees the referrer's notes, Data 360 enriched data, and Agentforce talking points. Agentforce can also draft a first email. The source does not mention a payout calculation.

### Question 8

What carries over when a referral is converted to opportunities?

- [ ] A. Only the client name
- [ ] B. Nothing; the advisor re-enters data
- [x] **C. The referral's data, activities, and referrer attribution** ✅
- [ ] D. Only the talking points

**Answer:** C

> [!TIP]
>
> **Why:** On conversion, the referral's data, activities, and referrer attribution carry over to the new opportunities. This keeps incentive attribution accurate.

### Question 9

Where does Agentforce flag a referral opportunity from meeting notes?

- [x] **A. In Meeting Concierge, in the Post Meeting stage** ✅
- [ ] B. In the Client Detail Page header only
- [ ] C. In an admin report
- [ ] D. In a lead queue

**Answer:** A

> [!TIP]
>
> **Why:** In Meeting Concierge, Agentforce analyzes meeting notes and client context and flags referral opportunities in the Post Meeting stage. It prioritizes a smart action to create a referral.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | A |
| 4 | A, B |
| 5 | B |
| 6 | A |
| 7 | A, B, C |
| 8 | C |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Grow Business with Referrals](https://trailhead.salesforce.com/content/learn/modules/agentic-advisor-for-agentforce-financial-services/grow-business-with-referrals)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentic Advisor for Financial Services Cloud**](../README.md) · [⬅️ Previous **4️⃣ Simplify Meetings with Meeting Concierge**](../04-simplify-meetings-with-meeting-concierge/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
