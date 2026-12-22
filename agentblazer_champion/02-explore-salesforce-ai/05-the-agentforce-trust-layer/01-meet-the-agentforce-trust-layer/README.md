# Meet the Agentforce Trust Layer

> [!NOTE]
>
> Section 1 of 3 · Module [The Agentforce Trust Layer](https://trailhead.salesforce.com/content/learn/modules/the-einstein-trust-layer) · original page: [Meet the Agentforce Trust Layer](https://trailhead.salesforce.com/content/learn/modules/the-einstein-trust-layer/meet-the-einstein-trust-layer)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces the Einstein Trust Layer (referred to in the unit title as the Agentforce Trust Layer). It explains why Trust, Salesforce's #1 value, matters for generative AI. It covers the concerns people have about data security, privacy and accuracy. It then describes the Trust Layer as a set of gateways and retrieval mechanisms that sit between large language models (LLMs) and your employees and customers, so you can use generative AI without compromising data security and privacy. The next units go deeper into the prompt and response journeys.

---
---

[↩️ Back to **The Agentforce Trust Layer**](../README.md) · [↪️ Next **2️⃣ Follow the Prompt Journey**](../02-follow-the-prompt-journey/README.md)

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

### 1. Learning objectives and prerequisites

- After this unit you can discuss Trust as the #1 Salesforce value, describe trust concerns related to generative AI, and explain why Salesforce created the Einstein Trust Layer.
- Recommended background badges: Generative AI Basics, Natural Language Processing Basics, Large Language Models, and Prompt Fundamentals.
- The Agentforce (Einstein Generative AI) Glossary of Terms covers terms such as LLMs, prompts, grounding, hallucinations and toxic language.
- The module includes some beta features of the Einstein Trust Layer. Customers should base purchase decisions on generally available features only.

### 2. Generative AI, Salesforce, and Trust

- Companies are excited about generative AI for productivity gains. Salesforce research says employees estimate it will save them an average of 5 hours per week, which is about a month per year for full-time employees.
- Common concerns: keeping your data and your customers' data safe, knowing what data AI providers collect and how it is used, avoiding accidentally handing over personal or company data to train AI models, and verifying that responses are accurate, unbiased and trustworthy.
- Salesforce launched the Einstein platform in 2016 with predictive AI. In 2018 it started investing in large language models.
- Because Trust is the #1 value, Salesforce believes it must be responsible, accountable, transparent, empowering and inclusive, not just technologically capable. The Trust Layer carries that value into its generative AI tools.

### 3. What the Einstein Trust Layer is

- It elevates the security of generative AI through data and privacy controls that are seamlessly integrated into the end-user experience.
- It lets Einstein deliver AI that is securely grounded in your customer and company data without introducing potential security risks.
- In its simplest form, it is a sequence of gateways and retrieval mechanisms that together enable trusted and open generative AI.
- Its toolbox includes secure data retrieval, dynamic grounding, data masking and zero data retention, so you don't have to worry about where your data might end up.
- Toxic language detection scans prompts and responses for accuracy and to make sure they are appropriate.
- An audit trail tracks a prompt through each step of its journey, for additional accountability.
- It sits between an LLM and your employees and customers. This supports an open model ecosystem with secure access to many LLMs, inside and outside Salesforce.
- It is meant to cover all business use cases, including sales emails, work summaries and service replies in a contact center.

### 4. Data masking availability

- Data masking for LLMs is currently disabled for agents.
- For embedded generative AI features, such as Einstein Service Replies and Einstein Work Summaries, data masking is available. You configure it in Einstein Trust Layer setup.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Einstein Trust Layer | A sequence of gateways and retrieval mechanisms with data and privacy controls that lets customers use generative AI securely, between the LLM and users. |
| Trust | Salesforce's #1 value, which it carries into its generative AI tools. |
| Large language model (LLM) | An AI model that understands and generates human-like language. The Trust Layer sits between LLMs and your users. |
| Grounding | Supplying a prompt with relevant customer and company data so responses are based on your context. |
| Data masking | A Trust Layer feature that protects sensitive data in prompts sent to an LLM. It is currently disabled for agents but available for embedded generative AI features. |
| Zero data retention | A Trust Layer feature so that data sent to external LLMs is not stored by the provider. |
| Toxic language detection | A feature that scans prompts and responses to make sure they are appropriate. |
| Audit trail | A record that tracks a prompt through each step of its journey, for accountability. |
| Hallucination | An AI-generated response that sounds plausible but is inaccurate or made up. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can state that Trust is Salesforce's #1 value.
- [ ] I can list the main trust concerns about generative AI.
- [ ] I can explain why the Trust Layer was created: data security and privacy controls.
- [ ] I can name its features: secure data retrieval, dynamic grounding, data masking, zero data retention, toxic language detection and audit trail.
- [ ] I know where it sits: between LLMs and employees and customers.
- [ ] I know data masking is disabled for agents but available for embedded features.
- [ ] I remember the 2016 Einstein launch and the 2018 LLM investment.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Why did Salesforce create the Einstein Trust Layer?

- [ ] A. To help your company make its own LLM
- [x] **B. To provide data security and privacy controls** ✅
- [ ] C. To help you build prompts
- [ ] D. To help you access all data in your org

**Answer:** B

> [!TIP]
>
> **Why:** The Trust Layer provides data and privacy controls so customers can use generative AI without compromising data security. It is not for building LLMs or prompts, and it doesn't grant broader data access.

### Question 2

What is the #1 Salesforce value?

- [ ] A. CRM
- [ ] B. Happiness
- [x] **C. Trust** ✅
- [ ] D. AI

**Answer:** C

> [!TIP]
>
> **Why:** Trust is Salesforce's #1 value, and the Trust Layer carries it into generative AI.

### Question 3

Where does the Einstein Trust Layer sit?

- [x] **A. Between an LLM and your employees and customers** ✅
- [ ] B. Only inside the LLM provider's systems
- [ ] C. Between your org and the AppExchange
- [ ] D. Inside the end user's browser

**Answer:** A

> [!TIP]
>
> **Why:** It sits between the LLM and the people using generative AI, to keep data safe.

### Question 4

Which are features in the Trust Layer toolbox? Select all that apply.

- [x] **A. Secure data retrieval** ✅
- [x] **B. Dynamic grounding** ✅
- [x] **C. Zero data retention** ✅
- [ ] D. Automatic LLM training on your data

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Secure data retrieval, dynamic grounding, data masking and zero data retention are all part of the toolbox. Training models on your data is the kind of risk the Trust Layer aims to avoid.

### Question 5

Which feature tracks a prompt through each step of its journey for accountability?

- [x] **A. Audit trail** ✅
- [ ] B. Toxic language detection
- [ ] C. Data masking
- [ ] D. Dynamic grounding

**Answer:** A

> [!TIP]
>
> **Why:** The audit trail records the prompt's journey. Toxic language detection scans for appropriateness, and the others protect or supply data.

### Question 6

Which statement about data masking is accurate according to this unit?

- [ ] A. It is enabled for agents but not embedded features
- [x] **B. It is currently disabled for agents but available for embedded features like Einstein Service Replies and Work Summaries** ✅
- [ ] C. It is disabled for all features
- [ ] D. It cannot be configured

**Answer:** B

> [!TIP]
>
> **Why:** Data masking for LLMs is disabled for agents, but available and configurable in Einstein Trust Layer setup for embedded generative AI features.

### Question 7

Which are trust concerns people have about generative AI? Select all that apply.

- [x] **A. Keeping their data and customers' data safe** ✅
- [x] **B. Accidentally handing over data to train AI models** ✅
- [x] **C. Verifying that responses are accurate and unbiased** ✅
- [ ] D. Whether the AI is fun to use

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit lists data safety, data used for training, and accuracy and bias of responses as concerns. Enjoyment is not a trust concern.

### Question 8

In what year did Salesforce launch the Einstein platform with predictive AI?

- [ ] A. 2012
- [x] **B. 2016** ✅
- [ ] C. 2018
- [ ] D. 2023

**Answer:** B

> [!TIP]
>
> **Why:** Einstein launched in 2016. In 2018 Salesforce started investing in LLMs.

### Question 9

What does toxic language detection do?

- [x] **A. Scans prompts and responses to make sure they are appropriate** ✅
- [ ] B. Deletes the LLM's stored data
- [ ] C. Trains the LLM on company data
- [ ] D. Translates prompts

**Answer:** A

> [!TIP]
>
> **Why:** Toxic language detection scans both prompts and responses for appropriateness.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | A |
| 4 | A, B, C |
| 5 | A |
| 6 | B |
| 7 | A, B, C |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Meet the Agentforce Trust Layer](https://trailhead.salesforce.com/content/learn/modules/the-einstein-trust-layer/meet-the-einstein-trust-layer)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **The Agentforce Trust Layer**](../README.md) · [↪️ Next **2️⃣ Follow the Prompt Journey**](../02-follow-the-prompt-journey/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
