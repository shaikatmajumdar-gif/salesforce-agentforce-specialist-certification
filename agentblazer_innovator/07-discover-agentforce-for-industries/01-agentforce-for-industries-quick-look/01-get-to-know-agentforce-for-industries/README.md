# Get to Know Agentforce for Industries

> [!NOTE]
>
> Section 1 of 1 · Module [Agentforce for Industries: Quick Look](https://trailhead.salesforce.com/content/learn/modules/agentforce-for-industries-quick-look) · original page: [Get to Know Agentforce for Industries](https://trailhead.salesforce.com/content/learn/modules/agentforce-for-industries-quick-look/get-to-know-agentforce-for-industries)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Agentforce for Industries. Agentforce is a suite of customizable autonomous AI agents powered by Customer 360, Data 360, and the Salesforce Platform. This unit explains how agents can be used in industry-specific Salesforce Clouds. It also covers the out-of-the-box capabilities Agentforce offers for an Industry Cloud: predefined roles, industry data models, and a library of domain-specific business processes that work as agent actions. It finishes with the basic building blocks of an agent (topics, actions, and instructions) and example use cases in Financial Services, Nonprofit, and Health & Life Sciences. Estimated time: about 10 minutes.

---
---

[↩️ Back to **Agentforce for Industries: Quick Look**](../README.md)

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

### 1. What Agentforce is

- Agentforce is a suite of customizable autonomous agents powered by Customer 360, Data 360, and the Salesforce Platform. It aims to make deploying and getting value from trusted AI easier.
- An agent is a digital assistant, securely grounded in your Salesforce data, that can learn, adapt, and perform tasks without constant human intervention.
- Conversational AI agents integrate with Salesforce to simplify processes, offer personalized interactions, and ensure efficient issue resolution.
- Agentforce is meant for every customer experience in every industry, such as retail, banking, and nonprofit. Salesforce offers more than a dozen industry solutions.
- The unit recommends the trail Get Ready for Agentforce for the basics and for learning to build your own custom agent.

### 2. Business challenges Agentforce can address

- Employees spend too much time on low-value or repetitive tasks.
- You have too many tasks and not enough people to do them.
- You want seamless customer interactions, whether customers contact you or you reach out to them.
- You want to build loyalty and trust among prospects and customers through personalized interactions.
- You can build custom agents for specific business issues. One example is an agent that gives product recommendations grounded in your company's own product catalog.

### 3. Industry-specific customization and out-of-the-box capabilities

- An agent gathers information from your Salesforce data and other sources. It reasons accurately, takes autonomous actions, and hands work off to your employees when it falls outside the agent's guardrails.
- The scope of actions can be customized from simple to complex to fit your business needs.
- Salesforce Industries Clouds have roles already defined. This lets an agent solve domain-specific customer problems.
- Industry data models give strong grounding context, which makes agents more accurate.
- Industry customers have spent about 10 years building a rich library of domain-specific business processes. These can be used as Agentforce actions out of the box.
- For some industry use cases, compliance features improve the Trust Layer. This gives more trust in regulated environments. For example, guardrails can make an agent that summarizes patient care follow privacy rules for personal health information.

### 4. Building blocks and planning a custom agent

- The basic building blocks of Agentforce are topics, actions, and instructions. Together they control when and how an agent functions.
- Salesforce provides a variety of AI prompts, but you are encouraged to extend and customize agents for your specific needs.
- Once comfortable, you can reference your custom business processes in Salesforce or a Salesforce Data 360 connection. Agents can then serve customers 24x7 and improve employee productivity.
- One of the first design decisions is to clarify the agent's use case and business objectives.

### 5. Example industry use cases

- Financial Services, client meeting preparation: gathering and summarizing client data is labor-intensive. An agent automates aggregating and summarizing it, giving prep materials for productive, informed meetings.
- Nonprofit, donor engagement: gift officers spend a lot of time on personalized proposals for high-net-worth donors. An agent gathers data from the Account, Donor Gift Summary, and Contact profile. It then drafts a proposal based on that data and the prompt inputs, which scales gift officer capacity.
- Health & Life Sciences, patient data management: professionals need a complete, current view of medical history, medications, and test results. An agent gathers the full patient profile and summarizes it in natural language without tab navigation. It then stores the summary in a provider-accessible format.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce | A suite of customizable autonomous AI agents powered by Customer 360, Data 360, and the Salesforce Platform. |
| Agent | A digital assistant, securely grounded in your Salesforce data, that can learn, adapt, and perform tasks without constant human intervention. |
| Topics, actions, and instructions | The basic building blocks of Agentforce, used to customize when and how an agent functions. |
| Industry data model | Industry-specific data structures in Salesforce Industries Clouds that give grounding context and so make agents more accurate. |
| Defined roles | Roles already defined in Salesforce Industries Clouds that let an agent solve domain-specific customer problems. |
| Guardrails | Boundaries for an agent. Work outside them is handed off to employees, and they can encode rules such as privacy rules for personal health information. |
| Trust Layer | The trust framework for Agentforce. Compliance features for some industry use cases improve it for regulated environments. |
| Data 360 | Part of what powers Agentforce. A Data 360 connection can be referenced by custom agents. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can define Agentforce and an agent.
- [ ] I can name what powers Agentforce: Customer 360, Data 360, and the Salesforce Platform.
- [ ] I can list common business challenges Agentforce addresses.
- [ ] I can explain why defined roles in Industries Clouds let agents solve domain-specific problems.
- [ ] I can explain how industry data models and out-of-the-box business processes improve agents.
- [ ] I can name the building blocks: topics, actions, and instructions.
- [ ] I can describe guardrails and handoff to employees.
- [ ] I can describe the Financial Services, Nonprofit, and Health & Life Sciences use cases.
- [ ] I know the next step is the Get Ready for Agentforce trail.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What allows Agentforce to solve domain-specific customer problems?

- [ ] A. Agents build themselves
- [ ] B. Certified integration partners
- [ ] C. Mulesoft connectors
- [x] **D. Defined roles in Industries Clouds** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Salesforce Industries Clouds have roles already defined, and this lets an agent solve domain-specific customer problems. Agents do not build themselves, and partners and MuleSoft connectors are not named as the reason.

### Question 2

What are the basic building blocks of Agentforce?

- [ ] A. Intelligent question generators
- [x] **B. Topics, actions, and instructions** ✅
- [ ] C. Trust Layer, Data 360, and Platform
- [ ] D. Copilot and Prompt Builder

**Answer:** B

> [!TIP]
>
> **Why:** Agents are built from topics, actions, and instructions. Trust Layer, Data 360, and Platform relate to what powers or protects Agentforce, not its building blocks.

### Question 3

Which describes an agent in Agentforce?

- [x] **A. A digital assistant grounded in Salesforce data that can perform tasks without constant human intervention** ✅
- [ ] B. A report that refreshes on a schedule
- [ ] C. A human support rep with extra permissions
- [ ] D. A data connector for external systems only

**Answer:** A

> [!TIP]
>
> **Why:** An agent is a digital assistant, securely grounded in your Salesforce data, that can learn, adapt, and perform tasks without constant human intervention.

### Question 4

Which are named as powering Agentforce?

- [x] **A. Customer 360** ✅
- [x] **B. Data 360** ✅
- [x] **C. Salesforce Platform** ✅
- [ ] D. Visualforce

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Agentforce is powered by Customer 360, Data 360, and the Salesforce Platform. Visualforce is not mentioned.

### Question 5

What happens when work falls outside an agent's guardrails?

- [ ] A. The agent guesses and proceeds
- [x] **B. The agent hands off seamlessly to employees** ✅
- [ ] C. The agent deletes the task
- [ ] D. The agent shuts down permanently

**Answer:** B

> [!TIP]
>
> **Why:** Agents reason accurately, take autonomous actions, and hand off seamlessly to employees when work falls outside their guardrails.

### Question 6

Which business challenge is listed as one Agentforce can help with?

- [x] **A. Employees spending too much time on low-value or repetitive tasks** ✅
- [ ] B. Replacing the Salesforce Platform
- [ ] C. Removing all customer contact
- [ ] D. Eliminating the need for data

**Answer:** A

> [!TIP]
>
> **Why:** Repetitive, low-value tasks are a listed challenge. The other options are not.

### Question 7

Why do industry data models matter for agents?

- [x] **A. They give grounding context that makes agents more accurate** ✅
- [ ] B. They replace topics and actions
- [ ] C. They remove the need for guardrails
- [ ] D. They only affect page layouts

**Answer:** A

> [!TIP]
>
> **Why:** Industry data models provide excellent grounding context, which results in more accurate agents.

### Question 8

In the Nonprofit donor engagement use case, which data does the agent gather to craft a proposal?

- [x] **A. Account, Donor Gift Summary, and Contact profile** ✅
- [ ] B. Case, Opportunity, and Campaign
- [ ] C. Lead and Product only
- [ ] D. Only external web data

**Answer:** A

> [!TIP]
>
> **Why:** The agent gathers data from the Account, Donor Gift Summary, and Contact profile, then crafts a proposal based on that data and the prompt inputs.

### Question 9

Which use case summarizes a patient's profile in natural language and stores it in a provider-accessible format?

- [ ] A. Financial Services client meeting preparation
- [ ] B. Nonprofit donor engagement
- [x] **C. Health & Life Sciences patient data management** ✅
- [ ] D. Retail product recommendation

**Answer:** C

> [!TIP]
>
> **Why:** This is the Health & Life Sciences patient data management use case. It avoids navigating tabs to see medical history, medications, and test results.

### Question 10

What is one of the first decisions when designing a custom agent?

- [x] **A. Clarifying the use case and business objectives** ✅
- [ ] B. Choosing the agent's color theme
- [ ] C. Deleting existing business processes
- [ ] D. Disabling the Trust Layer

**Answer:** A

> [!TIP]
>
> **Why:** The unit says one of the first decisions is to clarify the agent's use case and business objectives.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | B |
| 3 | A |
| 4 | A, B, C |
| 5 | B |
| 6 | A |
| 7 | A |
| 8 | A |
| 9 | C |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get to Know Agentforce for Industries](https://trailhead.salesforce.com/content/learn/modules/agentforce-for-industries-quick-look/get-to-know-agentforce-for-industries)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce for Industries: Quick Look**](../README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
