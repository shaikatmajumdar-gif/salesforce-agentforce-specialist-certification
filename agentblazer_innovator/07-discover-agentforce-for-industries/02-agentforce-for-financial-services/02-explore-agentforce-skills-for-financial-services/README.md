# Explore Agentforce Skills for Financial Services

> [!NOTE]
>
> Section 2 of 3 · Module [Agentforce for Financial Services](https://trailhead.salesforce.com/content/learn/modules/agentforce-for-financial-services-cloud) · original page: [Explore Agentforce Skills for Financial Services](https://trailhead.salesforce.com/content/learn/modules/agentforce-for-financial-services-cloud/explore-agentforce-for-financial-services-skills)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit tours the prebuilt Agentforce templates (skills) that come with Financial Services Cloud. Each template bundles subagents and actions that help employees and clients get work done faster. This unit covers six templates: Banking Service Customer Assistance, Banking Service Employee Assistance, Financial Advisor Assistance, Banking Relationship Assistance, Loan Product Assistance and Collections Assistance. For each one, know who it serves (customer or employee), what it automates, and a few example actions. All templates run within the Financial Services Cloud compliance framework and the Trust Layer, so approvals, disclosures and audit trails are respected. Setup differs by template, and some need other Financial Services Cloud features turned on. Salesforce Help has the details.

---
---

[↩️ Back to **Agentforce for Financial Services**](../README.md) · [⬅️ Previous **1️⃣ Get to Know Agentforce for Financial Services**](../01-get-to-know-agentforce-for-financial-services/README.md) · [↪️ Next **3️⃣ Experience Financial Services Agents**](../03-experience-financial-services-agents/README.md)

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

### 1. Agentforce templates for Financial Services: the big picture

- Each Agentforce skill for Financial Services includes a template with subagents and actions that work together to help your team and clients reach goals in less time.
- Each template needs slightly different setup. A few also require you to turn on other Financial Services Cloud features. See Agentforce for Financial Services in Salesforce Help for turning on and customizing each one.
- All the templates operate within the Financial Services Cloud compliance framework and the Trust Layer. This keeps agent actions in line with required approvals, disclosures and audit trails, giving consistency, transparency and control.
- Some templates, such as Financial Advisor Assistance, also work with the Financial Services managed package. Check Salesforce Help to see which skills are available for the managed package.

### 2. Banking Service Customer Assistance (customer-facing)

- Creates agents that serve banking customers directly across multiple channels.
- The agent securely verifies the customer's identity, then helps the customer create cases and complete tasks themselves.
- Actions help customers review deposits, withdrawals and payments. This includes complex requests such as 'Show me all debits over $500 from the last month.'
- Customers can temporarily lock a card and later reactivate it.
- Customers can report a credit or debit card as lost, stolen, destroyed or captured by an ATM.
- For complex requests, the agent escalates to live service reps and passes along full context.
- Deployment options: the bank's secure web portal, third-party websites and WhatsApp. Configuring Agentforce Voice lets you deploy it over the phone.

### 3. Banking Service Employee Assistance (service rep-facing)

- Offers many of the same benefits as the customer version, but for service reps. It helps them answer common client questions and automates tasks for faster service.
- Subagents include balance inquiries, lost card reports and fee reversals.
- Actions can integrate with core banking systems and use relevant Salesforce and transaction data.
- If a rep asks the agent to stop payment on a customer's check, the agent asks for more details to complete the action.
- Individual actions include get financial accounts, get transactions, get card details and create fee reversal cases.
- Benefit: shorter customer wait times. Reps spend less time on simple but time-consuming tasks and more on complicated issues.

### 4. Financial Advisor Assistance

- Helps high-touch relationship managers automate tedious administrative work before and after client meetings.
- Actions summarize portfolio, goals, financial plans and life events, using Salesforce data and the Financial Services Cloud data model.
- Example: an advisor asks for an analysis of a client's financial plans and goals, and the agent returns a summary of the client's progress.
- Individual actions include create a wealth client summary, create a portfolio performance summary and review current and target asset allocation.
- After a meeting, it can structure and organize notes, including key client details, needs, concerns and next steps for a follow-up meeting.
- Benefit: frees relationship managers to focus on person-to-person relationships.

### 5. Banking Relationship Assistance

- Automates preparation and wrap-up tasks for a client meeting.
- Before a meeting, it extracts information from one or more objects and generates a tearsheet.
- After a meeting, it organizes notes, summarizes takeaways, updates client plans and creates follow-up tasks.
- Example: an agent creates an interaction and tasks after a meeting from the details you provide.
- Individual actions include structure meeting notes, create interaction summaries and create client plan objectives.
- Audience: bankers, advisors and relationship managers, who spend less time on notes and follow-up tasks and more time deepening relationships.

### 6. Loan Product Assistance

- A template for a customer-facing agent that guides potential borrowers through finding loan options such as mortgages, auto loans or personal loans.
- It retrieves loan product categories, details and programs to match them to a client's needs.
- Clients use natural language to get product details and compare products against each other.
- Individual actions retrieve loan product details and estimate the amount for a loan product.
- Benefit: borrowers find loans faster because the first step is automated. Loan officers focus on high-value personal interactions, which improves conversion rates and the borrower experience.

### 7. Collections Assistance

- Helps collections specialists and managers streamline collections and recovery. It automates repetitive tasks while staying compliant with regulations.
- Example: a specialist asks an agent to create talking points for a collections call.
- Actions: create a promise to pay, generate call scripts based on previous interactions, generate payment links, check eligibility for legal cases, and create a legal case.
- Benefit: collect more payments, improve customer experience and reduce manual work.

### 8. Quick comparison: who uses which template

- Customer-facing: Banking Service Customer Assistance and Loan Product Assistance.
- Service reps: Banking Service Employee Assistance.
- Advisors and relationship managers: Financial Advisor Assistance (portfolio, goals and plan summaries, meeting notes) and Banking Relationship Assistance (tearsheet, interaction summaries, client plans, follow-up tasks).
- Collections specialists and managers: Collections Assistance.
- The next unit shows Agentforce in action from two perspectives: a service rep and a client.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce template | A prebuilt skill in Financial Services Cloud that packages subagents and actions for a specific financial services use case. |
| Subagent | A part of a template that handles a specific area of work, such as balance inquiries or lost card reports, using related actions. |
| Trust Layer | The Salesforce framework that, together with Financial Services Cloud compliance, helps agent actions follow required approvals, disclosures and audit trails. |
| Tearsheet | A client summary document that Banking Relationship Assistance generates from one or more objects to prepare for a meeting. |
| Agentforce Voice | A configuration option that lets you deploy Banking Service Customer Assistance to help customers over the phone. |
| Promise to pay | A record of a customer's commitment to pay. Collections Assistance can create one. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can name the six Agentforce templates for Financial Services covered in this unit.
- [ ] I can say whether each template is for customers, service reps, advisors and relationship managers, or collections staff.
- [ ] I can list example actions for Banking Service Customer Assistance (view transactions, lock card, report lost card).
- [ ] I can list example actions for Banking Service Employee Assistance (get financial accounts, get transactions, get card details, create fee reversal cases).
- [ ] I can tell Financial Advisor Assistance (summaries and notes) apart from Banking Relationship Assistance (tearsheet, interaction summaries, follow-up tasks).
- [ ] I can list the Collections Assistance actions, such as promise to pay, call scripts, payment links and legal cases.
- [ ] I know the templates run within the Financial Services Cloud compliance framework and the Trust Layer.
- [ ] I know setup differs per template and Salesforce Help has the details.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which Agentforce template helps relationship managers automate the tasks after a client meeting?

- [ ] A. Banking Service Assistance
- [ ] B. Loan Product Assistance
- [ ] C. Financial Advisor Assistance
- [x] **D. Banking Relationship Assistance** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Banking Relationship Assistance automates meeting wrap-up. It organizes notes, summarizes takeaways, updates client plans and creates follow-up tasks. Banking Service Assistance is for service reps handling everyday requests. Loan Product Assistance guides borrowers to loan products. Financial Advisor Assistance also helps with notes, but it centers on summarizing portfolios, goals and plans, so the dedicated wrap-up template is Banking Relationship Assistance.

### Question 2

Which one of these tasks does the Banking Service Employee Assistance agent handle?

- [ ] A. Automating meeting wrap-ups for financial advisors
- [ ] B. Creating detailed client portfolio analyses for bankers
- [x] **C. Automating common tasks for retail banking service reps** ✅
- [ ] D. Guiding borrowers through loan applications

**Answer:** C

> [!TIP]
>
> **Why:** Banking Service Employee Assistance helps service reps answer common client questions and automates tasks such as balance inquiries, lost card reports and fee reversals. Meeting wrap-ups belong to the relationship and advisor templates, portfolio analyses to Financial Advisor Assistance, and guiding borrowers to Loan Product Assistance.

### Question 3

In Banking Service Customer Assistance, what does the agent do first before helping a customer create cases or complete tasks?

- [x] **A. Securely verifies the customer's identity** ✅
- [ ] B. Generates a tearsheet
- [ ] C. Creates a promise to pay
- [ ] D. Estimates a loan amount

**Answer:** A

> [!TIP]
>
> **Why:** The agent securely verifies the customer's identity first. Tearsheets belong to Banking Relationship Assistance, promises to pay to Collections Assistance and loan estimates to Loan Product Assistance.

### Question 4

Which channels can Banking Service Customer Assistance be deployed on?

- [x] **A. The bank's secure web portal** ✅
- [x] **B. Third-party websites** ✅
- [x] **C. WhatsApp** ✅
- [x] **D. Phone, by configuring Agentforce Voice** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The unit lists all four: the secure web portal, third-party websites, WhatsApp, and the phone through Agentforce Voice.

### Question 5

Which template includes actions to create a promise to pay, generate payment links and create a legal case?

- [x] **A. Collections Assistance** ✅
- [ ] B. Loan Product Assistance
- [ ] C. Banking Service Employee Assistance
- [ ] D. Financial Advisor Assistance

**Answer:** A

> [!TIP]
>
> **Why:** These are Collections Assistance actions, along with generating call scripts based on previous interactions and checking eligibility for legal cases.

### Question 6

A potential borrower wants to compare mortgage and auto loan products in natural language. Which template fits?

- [x] **A. Loan Product Assistance** ✅
- [ ] B. Banking Relationship Assistance
- [ ] C. Collections Assistance
- [ ] D. Banking Service Employee Assistance

**Answer:** A

> [!TIP]
>
> **Why:** Loan Product Assistance is a customer-facing agent. It retrieves loan product categories, details and programs, lets clients compare products and estimates loan amounts.

### Question 7

What do all the Financial Services Agentforce templates in this unit have in common regarding compliance?

- [x] **A. They operate within the Financial Services Cloud compliance framework and the Trust Layer** ✅
- [ ] B. They bypass approvals to save time
- [ ] C. They need no setup
- [ ] D. They only work with the managed package

**Answer:** A

> [!TIP]
>
> **Why:** The templates operate within the Financial Services Cloud compliance framework and the Trust Layer, so approvals, disclosures and audit trails are respected. They do need setup, and some also need other Financial Services Cloud features. Some, such as Financial Advisor Assistance, also work with the managed package, but not exclusively.

### Question 8

An advisor wants a summary of a client's progress toward financial plans and goals before a meeting. Which template is the best fit?

- [x] **A. Financial Advisor Assistance** ✅
- [ ] B. Loan Product Assistance
- [ ] C. Collections Assistance
- [ ] D. Banking Service Customer Assistance

**Answer:** A

> [!TIP]
>
> **Why:** Financial Advisor Assistance summarizes portfolio, goals, financial plans and life events from Salesforce and the Financial Services Cloud data model. It also has actions such as creating a wealth client summary and a portfolio performance summary.

### Question 9

What happens when a customer's request to Banking Service Customer Assistance is too complex for the agent?

- [x] **A. The agent escalates to live service reps and provides full context** ✅
- [ ] B. The agent closes the case
- [ ] C. The agent asks the customer to call back later
- [ ] D. The agent creates a legal case

**Answer:** A

> [!TIP]
>
> **Why:** For complex service requests, the agent escalates the conversation to live service reps and provides them with full context.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | C |
| 3 | A |
| 4 | A, B, C, D |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | A |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Explore Agentforce Skills for Financial Services](https://trailhead.salesforce.com/content/learn/modules/agentforce-for-financial-services-cloud/explore-agentforce-for-financial-services-skills)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce for Financial Services**](../README.md) · [⬅️ Previous **1️⃣ Get to Know Agentforce for Financial Services**](../01-get-to-know-agentforce-for-financial-services/README.md) · [↪️ Next **3️⃣ Experience Financial Services Agents**](../03-experience-financial-services-agents/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
