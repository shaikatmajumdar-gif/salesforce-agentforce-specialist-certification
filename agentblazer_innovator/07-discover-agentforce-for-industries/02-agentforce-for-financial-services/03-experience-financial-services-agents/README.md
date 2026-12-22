# Experience Financial Services Agents

> [!NOTE]
>
> Section 3 of 3 · Module [Agentforce for Financial Services](https://trailhead.salesforce.com/content/learn/modules/agentforce-for-financial-services-cloud) · original page: [Experience Financial Services Agents](https://trailhead.salesforce.com/content/learn/modules/agentforce-for-financial-services-cloud/experience-financial-services-agents)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows Agentforce for Financial Services in action at a fictional large financial services provider, Cumulus Cloud Bank. Cumulus started from the Agentforce templates for Financial Services and saw better productivity and client satisfaction. Staff now spend more time on challenging, relationship-building work. You look at two examples. In the first, a service rep uses an agent built from the Banking Employee Service Assistance template (called Banking Service Assistance in the learning objectives and wrap-up) to reverse an overdraft fee. In the second, a customer uses an agent built from the Loan Product Assistance template to choose a loan product. The unit also mentions the Banking Service Customer Assistance template, which is customer-facing.

---
---

[↩️ Back to **Agentforce for Financial Services**](../README.md) · [⬅️ Previous **2️⃣ Explore Agentforce Skills for Financial Services**](../02-explore-agentforce-skills-for-financial-services/README.md)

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

### 1. Learning objectives

- Describe how service reps use Banking Service Assistance to streamline banking tasks.
- Explain how customers use Loan Product Assistance to select a loan product.
- The unit takes about 5 minutes and builds on earlier units about the benefits of Agentforce for Financial Services and the included templates.

### 2. Cumulus Cloud Bank context

- Cumulus Cloud Bank is a large financial services provider that implemented Agentforce starting from the Agentforce templates for Financial Services.
- Results: improved productivity and client satisfaction, and a team that gets to do more challenging, fulfilling work that builds client relationships.

### 3. Agents and service reps (Banking Employee Service Assistance)

- The problem before Agentforce: reps struggled to resolve issues quickly because of high expectations, complex processes and multiple systems. Even a simple issue was frustrating for customers and reps.
- Example: a client calls to request a fee reversal on an unexpected overdraft fee. The rep used to lose several minutes switching pages and sifting through case history, transaction data and bank policies. The result was delayed resolution and a client waiting on hold.
- With an agent built from the Banking Employee Service Assistance template, the rep simply asks the banking service assistant to reverse the customer's overdraft fee.
- Agentforce understands the context and follows its instructions to dynamically plan a resolution. The agent then takes the relevant actions.
- Actions in the example: get the customer's financial accounts, retrieve fee transactions from the core banking system, and, with the service rep's consent, create a fee reversal case with all the relevant details.
- Each step uses actions in the Agentforce template for Financial Services. These actions are fully integrated with Financial Services Cloud data models and features.
- Outcome: a quick resolution, a happy client, a pleased rep, and reps free to focus on more difficult problems.

### 4. Agents and your customers

- Agents also help clients directly, not only service reps, bankers and wealth managers.
- The Banking Service Customer Assistance template helps customers handle many of the same issues that reps handle with Banking Employee Service Assistance. It deflects many cases before they reach service reps.
- Cumulus also built a customer-facing agent from the Loan Product Assistance template to help clients choose a loan product.
- The borrower opens the loan product assistance agent on Cumulus's website and asks questions in natural language, such as 'What types of loans do you offer?'. The agent returns a list of available loan types.
- For a specific loan product, the borrower can ask about a potential maximum loan amount. The agent asks for the intended monthly payment and repayment period, then gives an estimate.
- The borrower can ask the agent to compare loan types on specific parameters, for example the interest rate.
- Outcome: the borrower knows which loan product to apply for, the estimated loan amount and the expected monthly payment.
- Benefits: loan officers can focus on later, high-touch interactions with applicants. Informed borrowers raise conversion rates and customer satisfaction.

### 5. Wrap up

- Agentforce for Financial Services is a set of prebuilt, role-based AI solutions that automate key tasks for financial institutions while staying in line with regulations.
- The templates covered in the badge are Financial Advisor Assistance, Banking Service Assistance, Loan Product Assistance and Collections Assistance.
- Resources: Salesforce Help and the Salesforce site for Agentforce for Financial Services.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Cumulus Cloud Bank | The fictional large financial services provider used as the example in this unit. |
| Banking Employee Service Assistance template | The template used for the agent that helps Cumulus service reps with tasks such as reversing an overdraft fee. The unit's objectives and wrap-up call this Banking Service Assistance. |
| Banking Service Customer Assistance template | A template for a customer-facing agent that helps customers with many of the same issues reps resolve. It deflects cases before they reach service reps. |
| Loan Product Assistance template | A template for a customer-facing agent that helps potential borrowers learn about, estimate and compare loan products. |
| Fee reversal case | A case the agent creates, with the service rep's consent, containing all the relevant details of an overdraft fee reversal request. |
| Case deflection | Resolving customer issues through a customer-facing agent before they reach service reps. |
| Dynamic planning | Agentforce understands the context, follows its instructions and plans a resolution, then takes the relevant actions. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain how a service rep uses a Banking Service Assistance agent to reverse an overdraft fee.
- [ ] I can list the actions the agent takes: get accounts, retrieve fee transactions from the core banking system, create a fee reversal case with the rep's consent.
- [ ] I can explain how the Banking Service Customer Assistance template deflects cases.
- [ ] I can walk through a borrower's conversation with the Loan Product Assistance agent: list loan types, estimate a loan amount, compare loan types.
- [ ] I know the agent asks for the intended monthly payment and repayment period to estimate a loan amount.
- [ ] I can name the four templates: Financial Advisor Assistance, Banking Service Assistance, Loan Product Assistance, Collections Assistance.
- [ ] I can state the benefits for reps, customers and loan officers.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How do service reps benefit from agents built with the Banking Service Assistance template?

- [ ] A. They spend more time searching through customer data.
- [ ] B. They avoid complex customer cases and handle only basic issues.
- [x] **C. They resolve customer issues quickly, so the reps can focus on complex problems.** ✅
- [ ] D. They increase wait times for customers who call support.

**Answer:** C

> [!TIP]
>
> **Why:** The agent does the searching and the actions, so reps resolve issues quickly and have time for harder problems. The other options describe the old problems or the opposite of what happens.

### Question 2

Which piece of information does a Loan Product Assistance agent provide to potential borrowers?

- [ ] A. A loan officer's email address and phone number
- [ ] B. Comparisons of products provided by different lenders
- [ ] C. Historical data about past borrowers
- [x] **D. Available loan types and loan amount estimates** ✅

**Answer:** D

> [!TIP]
>
> **Why:** The agent lists available loan types and estimates loan amounts. It compares Cumulus's own loan types, not other lenders' products. It doesn't share past borrower data or officer contact details.

### Question 3

In the Cumulus overdraft fee example, when does the agent create the fee reversal case?

- [ ] A. Automatically, without anyone being asked
- [x] **B. With the service rep's consent** ✅
- [ ] C. Only after the customer visits the website
- [ ] D. Only after a loan officer approves it

**Answer:** B

> [!TIP]
>
> **Why:** The agent creates the fee reversal case with all relevant details with the service rep's consent, so a human stays in the loop.

### Question 4

Which actions does the agent take while resolving the overdraft fee request? Select all that apply.

- [x] **A. Gets the customer's financial accounts** ✅
- [x] **B. Retrieves fee transactions from the core banking system** ✅
- [x] **C. Creates a fee reversal case** ✅
- [ ] D. Submits a loan application for the customer

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The agent gets accounts, retrieves fee transactions and creates the case. Submitting a loan application belongs to neither example.

### Question 5

What does the Banking Service Customer Assistance template mainly do?

- [x] **A. Helps customers with many issues reps handle, deflecting cases before they reach reps** ✅
- [ ] B. Replaces loan officers in all interactions
- [ ] C. Only produces reports for bank executives
- [ ] D. Handles collections calls on behalf of the bank

**Answer:** A

> [!TIP]
>
> **Why:** It is customer-facing and deflects many cases before they reach service reps.

### Question 6

A borrower asks the Loan Product Assistance agent about a potential maximum loan amount. What does the agent ask for to give an estimate?

- [ ] A. Social Security number and employer name
- [x] **B. Intended monthly payment and repayment period** ✅
- [ ] C. Credit card number and PIN
- [ ] D. Preferred branch and loan officer

**Answer:** B

> [!TIP]
>
> **Why:** The agent asks for the borrower's intended monthly payment and repayment period and uses them to estimate the loan amount.

### Question 7

How does a borrower interact with the Loan Product Assistance agent?

- [ ] A. By filling out a long paper form
- [x] **B. By asking questions in natural language on the bank's website** ✅
- [ ] C. By calling a loan officer who runs the agent for them
- [ ] D. By using only fixed menu codes

**Answer:** B

> [!TIP]
>
> **Why:** The borrower opens the agent on the bank's website and converses in natural language, for example asking 'What types of loans do you offer?'.

### Question 8

What is a benefit of giving borrowers fully informed answers through the loan agent? Select all that apply.

- [x] **A. Loan officers can focus on later, high-touch interactions with applicants** ✅
- [x] **B. Conversion rates increase** ✅
- [x] **C. Customer satisfaction increases** ✅
- [ ] D. Loan officers are no longer needed at all

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Informed borrowers convert more and are more satisfied, and loan officers focus on later, high-touch work. Loan officers are not eliminated.

### Question 9

Why do the agent's actions work well with the bank's existing data and features?

- [x] **A. They are fully integrated with Financial Services Cloud data models and features** ✅
- [ ] B. They run only outside Salesforce
- [ ] C. They require reps to switch between multiple systems
- [ ] D. They ignore bank policies

**Answer:** A

> [!TIP]
>
> **Why:** The actions in the Agentforce templates for Financial Services are fully integrated with Financial Services Cloud's data models and features.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | D |
| 3 | B |
| 4 | A, B, C |
| 5 | A |
| 6 | B |
| 7 | B |
| 8 | A, B, C |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Experience Financial Services Agents](https://trailhead.salesforce.com/content/learn/modules/agentforce-for-financial-services-cloud/experience-financial-services-agents)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce for Financial Services**](../README.md) · [⬅️ Previous **2️⃣ Explore Agentforce Skills for Financial Services**](../02-explore-agentforce-skills-for-financial-services/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
