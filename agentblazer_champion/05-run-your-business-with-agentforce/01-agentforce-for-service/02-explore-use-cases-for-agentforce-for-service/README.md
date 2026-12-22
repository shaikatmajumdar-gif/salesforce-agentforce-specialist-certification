# Explore Use Cases for Agentforce for Service

> [!NOTE]
>
> Section 2 of 3 · Module [Agentforce for Service](https://trailhead.salesforce.com/content/learn/modules/agentforce-service-agent-quick-look) · original page: [Explore Use Cases for Agentforce for Service](https://trailhead.salesforce.com/content/learn/modules/agentforce-service-agent-quick-look/explore-use-cases-for-agentforce-for-service)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how Agentforce for Service is shaped by three elements: subagents, actions, and instructions. It walks through the standard subagents that ship with Agentforce for Service (Account Management, Case Management, Order Inquiries/Delivery Issues, Reservation Management, Escalation, General FAQs) with example customer asks, instructions and standard actions. It then shows how custom subagents and actions can be built for industries such as healthcare, retail, nonprofit, travel and insurance, so the agent matches a company's brand, tone and unique customer needs. The unit takes about 10 minutes. For hands-on building in Agentforce Builder, the unit points to the Agentforce Basics badge.

---
---

[↩️ Back to **Agentforce for Service**](../README.md) · [⬅️ Previous **1️⃣ Get Started with Agentforce for Service**](../01-get-started-with-agentforce-for-service/README.md) · [↪️ Next **3️⃣ Use Knowledge in Agentforce for Service**](../03-use-knowledge-in-agentforce-for-service/README.md)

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

### 1. What drives Agentforce for Service

- Three elements shape how the agent functions and engages with customers: subagents, actions and instructions. They shape its decision-making and power the learning model.
- A subagent is created first. Actions and instructions are then created and housed under that subagent.
- Both actions and instructions must be linked to a subagent. An action cannot function without a subagent, and a subagent is ineffective without associated actions.
- Success is now defined by personalization and speed, using natural language that understands context and is grounded in reliable, trusted data.

### 2. Standard subagents and actions: purpose

- Standard subagents and actions give agents a framework for completing common public actions/tasks.
- Private tasks need further configuration before the agent can be deployed. Examples are updating personal appointment details, making purchases, and requesting services on a support contract.
- The examples in the unit are intentionally broad starting points. They can and should be tailored to each business.
- Standard actions are built with a Flow or a Prompt Template.

### 3. Standard subagent examples

- Account Management: customers ask for their account number, report a locked account, update account info or reset a password. Example instructions: greet by first and last name, answer with empathy, verify via phone number first and then email. Actions: Get Customer Details, Reset Password.
- Case Management: customers open a support ticket, ask for case status or add new info to a case. Example instructions: never show Case ID to the customer, and show case details in the order Case Number, Subject, Description, Status. Actions: Create a Case Record, Get Cases for Contact, Get Case by Case Number, Update Customer Contact Record.
- Order Inquiries/Delivery Issues: customers ask when an order arrives, change or cancel it, report a missing package, reschedule delivery or expedite an item. Example instructions: escalate a lost package immediately to a live agent, and for scheduling changes confirm a delivery date and look up available time slots. Actions: Get Order by Order Number, Identify Customer by Email, Cancel Order, Get Delivery Time Slots, Finalize New Delivery Time.
- Reservation Management: customers make or modify a reservation. Example instructions: if the customer is unknown, ask for their email and get their contact record before reserving, and confirm the reservation once the customer approves the date. Actions: Finalize Reservation, Get Reservation Time Slots.
- Escalation: customers ask for a human when the agent can't answer or the issue is unresolved. Example instruction: escalate whenever the customer asks for a live agent. Action: Route Conversations to Agentforce for Service.
- General FAQs: return policy, warranty information, how to submit a claim. Example instructions: ask for more detail if the request is too vague, and offer a transfer to a live agent if unable to answer. Action: Answer Questions with Knowledge.

### 4. Custom subagents and actions

- Standard subagents and actions are useful and editable. Custom ones are needed when a more personalized approach is required, with responses that match brand and tone.
- Custom subagents and actions help agents stay focused, complete tasks efficiently, and give guidance based on a company's unique customer needs.
- Custom actions can be built with a Flow, a Prompt Template or Apex.
- The industry examples are only a framework, not a fixed list.

### 5. Custom industry examples

- Healthcare Management: medication summary, change a beneficiary, schedule appointments, find an in-network doctor, covered benefits and costs, doctor notes. Actions: Confirm Patient Identity by Email or Phone Number, Get Appointment Time Slots, Finalize Appointment, Retrieve Patient History Record, Answer In/Out Network with Knowledge.
- Retail Management: pricing adjustments, promotions, inventory lookup, out-of-stock suggestions, upsell/re-sell, warranty claims, order history, personal shopper. Actions: Retrieve Customer Order History, Get Current Product Pricing, Create New Claim Record, Route Conversation to Agentforce Personal Shopping Agent, Access POS Records.
- Nonprofit Sector: donation history, donor summary, charities by type, tax exemption status/codes, recurring donation set-up. Actions: Access Customer Donation Records, Create New Donation, Answer Donation Questions through Knowledge.
- Travel Arrangements: loyalty status, airfare/hotel/car reservations, attraction suggestions, activity booking, cancellation policy, partner/vendor lookup. Actions: Retrieve Customer Records and Verify with Email/Phone, Get Attraction Details, Create Travel Reservation, Personalize Schedule, Retrieve Partner Info with Knowledge.
- Insurance: claim status, file a new claim, policy information, pricing/renewals, policy changes. Actions: Verify Customer Records by Phone Number, Create New Claim, Create Renewal Record, Modify Existing Policy.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Subagent | A unit of agent capability created first. It houses the actions and instructions for a type of customer interaction. |
| Action | A task the agent can perform, such as Get Customer Details. It must be linked to a subagent. Standard actions use a Flow or Prompt Template. Custom actions can also use Apex. |
| Instruction | Natural-language guidance that shapes how the agent behaves within a subagent, for example 'Always ask the customer to verify through their phone number first'. |
| Standard subagent | A prebuilt, editable subagent that gives a framework for common public tasks. Examples are Account Management, Case Management and General FAQs. |
| Custom subagent | A subagent created to fit a company's unique needs, industry, brand and tone. |
| Agentforce Builder | The tool where subagents, actions and instructions are built and configured, covered in the Agentforce Basics badge. |
| Private action/task | A task involving personal data or transactions, such as updating appointment details or making purchases. It needs further configuration before deployment. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Name the three elements that drive Agentforce for Service: subagents, actions and instructions.
- [ ] Explain that a subagent is created first and that actions and instructions must be linked to it.
- [ ] List the six standard subagents and an example action for each.
- [ ] Explain why private tasks need extra configuration before deployment.
- [ ] State when to choose custom over standard subagents and actions.
- [ ] Recall that custom actions can use a Flow, a Prompt Template or Apex.
- [ ] Give one custom example each for healthcare, retail, nonprofit, travel and insurance.
- [ ] Know that standard and custom subagents and actions can be used together.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the main advantage of creating custom subagents and actions for agents?

- [ ] A. They allow agents to perform tasks without needing a subagent.
- [x] **B. They enable agents to precisely operate, complete tasks efficiently, and deliver responses that match the company’s brand and tone.** ✅
- [ ] C. They make standard subagents and actions obsolete.
- [ ] D. They automate the process of answering customer queries without any agent involvement.

**Answer:** B

> [!TIP]
>
> **Why:** Custom subagents and actions keep the agent focused and efficient and align responses with brand and tone. Actions always need a subagent, and standard ones remain useful, so the other options are wrong.

### Question 2

True or false: Agentforce for Service can support both custom and standard subagents or actions simultaneously.

- [x] **A. True** ✅
- [ ] B. False

**Answer:** A

> [!TIP]
>
> **Why:** Standard subagents and actions give a framework for common tasks. Custom ones add industry-specific or branded behavior. The two can be used together.

### Question 3

Which element must be created first?

- [ ] A. An action
- [ ] B. An instruction
- [x] **C. A subagent** ✅
- [ ] D. A Prompt Template

**Answer:** C

> [!TIP]
>
> **Why:** A subagent is created first. Actions and instructions are then housed under it and must be linked to it.

### Question 4

Which standard subagent includes the instruction 'Don't ever show Case ID to a customer'?

- [ ] A. Account Management
- [x] **B. Case Management** ✅
- [ ] C. Escalation
- [ ] D. General FAQs

**Answer:** B

> [!TIP]
>
> **Why:** Case Management is the subagent with that instruction. It also sets the display order: Case Number, Subject, Description, Status.

### Question 5

Which are valid ways to build standard actions? Select all that apply.

- [x] **A. Flow** ✅
- [x] **B. Prompt Template** ✅
- [ ] C. Apex only for standard actions
- [ ] D. Manual spreadsheet

**Answer:** A, B

> [!TIP]
>
> **Why:** Standard actions are a Flow or Prompt Template. Custom actions can additionally use Apex.

### Question 6

Why do private tasks such as making purchases or updating personal appointment details need extra attention?

- [ ] A. They can't be done by agents.
- [x] **B. They require further configuration before the agent can be deployed.** ✅
- [ ] C. They are only possible with custom subagents.
- [ ] D. They don't need a subagent.

**Answer:** B

> [!TIP]
>
> **Why:** The unit says private tasks require further configuration before deployment. Standard subagents cover common public tasks.

### Question 7

A customer says their package is marked delivered but is missing. Per the example Order Inquiries/Delivery Issues instructions, what should the agent do?

- [ ] A. Ask the customer to wait 7 days
- [x] **B. Immediately escalate to a live agent** ✅
- [ ] C. Cancel the order automatically
- [ ] D. Close the conversation

**Answer:** B

> [!TIP]
>
> **Why:** The example instruction is: if a package is lost, immediately escalate it to a live agent.

### Question 8

Which action belongs to the custom Insurance examples?

- [x] **A. Create Renewal Record** ✅
- [ ] B. Get Reservation Time Slots
- [ ] C. Create New Donation
- [ ] D. Get Attraction Details

**Answer:** A

> [!TIP]
>
> **Why:** Create Renewal Record is an Insurance example. The others belong to Reservation Management, Nonprofit and Travel.

### Question 9

Which statements about actions are true? Select all that apply.

- [x] **A. An action can't function without being linked to a subagent.** ✅
- [x] **B. A subagent is ineffective without associated actions.** ✅
- [ ] C. Actions can exist independently of any subagent.
- [x] **D. Instructions must also be linked to a subagent.** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Actions and instructions must be linked to a subagent, and a subagent needs actions to be effective. Actions can't exist independently.

### Question 10

What does the General FAQs standard subagent do if it can't answer a question?

- [ ] A. Guess an answer
- [x] **B. Ask the customer if they want to transfer to a live agent** ✅
- [ ] C. Delete the request
- [ ] D. Create a donation record

**Answer:** B

> [!TIP]
>
> **Why:** The example instruction is to ask if they want to transfer to a live agent. It also asks for clarification when a request is too vague.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | C |
| 4 | B |
| 5 | A, B |
| 6 | B |
| 7 | B |
| 8 | A |
| 9 | A, B, D |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Explore Use Cases for Agentforce for Service](https://trailhead.salesforce.com/content/learn/modules/agentforce-service-agent-quick-look/explore-use-cases-for-agentforce-for-service)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce for Service**](../README.md) · [⬅️ Previous **1️⃣ Get Started with Agentforce for Service**](../01-get-started-with-agentforce-for-service/README.md) · [↪️ Next **3️⃣ Use Knowledge in Agentforce for Service**](../03-use-knowledge-in-agentforce-for-service/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
