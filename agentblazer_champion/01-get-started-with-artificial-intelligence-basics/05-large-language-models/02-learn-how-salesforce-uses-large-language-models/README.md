# Learn How Salesforce Uses Large Language Models

> [!NOTE]
>
> Section 2 of 2 · Module [Large Language Models](https://trailhead.salesforce.com/content/learn/modules/large-language-models) · original page: [Learn How Salesforce Uses Large Language Models](https://trailhead.salesforce.com/content/learn/modules/large-language-models/learn-how-salesforce-uses-large-language-models)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how Salesforce uses large language models (LLMs) in a trusted way. It covers the Einstein Trust Layer, how Agentforce agents use LLMs, how to choose the right model for a use case, and the three ways to access LLMs: Salesforce-managed models, Salesforce-hosted third-party models, and Bring Your Own LLM (BYOLLM). It takes about 5 minutes to read.

---
---

[↩️ Back to **Large Language Models**](../README.md) · [⬅️ Previous **1️⃣ Learn the Basics of Large Language Models**](../01-learn-the-basics-of-large-language-models/README.md)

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

### 1. Leading with Trust

- Trust is Salesforce's number one value, so LLMs are used in a secure and trusted way.
- The Einstein Trust Layer keeps generative AI secure. It uses data and privacy controls built into the Salesforce end-user experience.
- These controls let Einstein use retrieval augmented generation (RAG) to ground responses in your customer and company data without adding security risks.
- In its simplest form, the Trust Layer is a sequence of gateways and retrieval mechanisms that work together to enable trusted and open generative AI.

### 2. Trusted Salesforce Agents

- Agentforce agents use leading LLMs through the Einstein Trust Layer.
- They use RAG to build secure prompts with Salesforce data and Data 360 data.
- Agents do more than suggest. They can complete tasks independently, such as handling customer inquiries, troubleshooting issues, and making sales recommendations without human intervention.
- The Trust Layer secures the data and supports confident responses.

### 3. Choose the Best Large Language Model

- All Agentforce reasoning engine calls use OpenAI GPT-4o as the default model. In some cases they use Azure OpenAI GPT-4o. You can choose other models that fit your business needs.
- Using the right model for the right task helps you start with generative AI faster and get the results you expect.
- Salesforce provides deployment capabilities for many LLMs. It also helps companies meet their data privacy, security, residency, and compliance goals.
- Businesses often use different LLMs for specific use cases, such as coding, sentiment analysis, or content generation. You may therefore need more than one LLM.
- When you choose a model, consider its capabilities, cost, response quality, and speed.
- Geo-aware models automatically route LLM requests to a nearby data center. The data center is chosen based on where Data 360 is provisioned for your org. This gives you greater control over data residency and reduces latency.

### 4. Use Salesforce-Managed LLMs

- Salesforce-managed LLMs are a quick way to start with generative AI.
- You can customize your AI implementation with different Salesforce-managed models by using the Models API or Prompt Builder.
- Salesforce enables a variety of models by default, which speeds up configuration.
- The current list of models is in the Large Language Model Support help documentation.

### 5. Use Salesforce Hosted Third-Party LLMs

- You can host models inside Salesforce. Einstein is designed to host LLMs from Amazon, Anthropic, Cohere, and others entirely within the Salesforce infrastructure.
- Einstein helps keep customer prompts and responses inside the Salesforce infrastructure.
- Salesforce and OpenAI have a shared trust partnership to securely deliver content through the Einstein Trust Layer.

### 6. Bring Your Own Large Language Model (BYOLLM)

- If you already invest in your own LLM, you can connect it to Salesforce and use it in custom Prompt Builder templates.
- You can benefit from Einstein even if you trained domain-specific models outside Salesforce and store data on your own infrastructure.
- A prompt run through a connected external LLM works the same as one run through an internally connected LLM. The request goes through the LLM Gateway and the Einstein Trust Layer before content is shared with users.
- BYOLLM options are changing quickly, so check the resources for updates.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Large Language Model (LLM) | An AI model that understands and generates human-like text. Salesforce lets you use several kinds of LLMs for generative AI. |
| Einstein Trust Layer | A sequence of gateways and retrieval mechanisms with data and privacy controls that keep generative AI secure in Salesforce. |
| Retrieval Augmented Generation (RAG) | A technique that grounds LLM responses in your customer and company data. |
| Agentforce agent | An AI agent that uses LLMs through the Einstein Trust Layer and can complete tasks independently. |
| Geo-aware model | A model that routes LLM requests to a nearby data center based on where Data 360 is provisioned. This gives more control over data residency and lower latency. |
| Salesforce-managed LLM | A model Salesforce manages and enables by default. You can use it through the Models API or Prompt Builder. |
| Salesforce hosted third-party LLM | A model from a provider such as Amazon, Anthropic, or Cohere that is hosted entirely within the Salesforce infrastructure. |
| BYOLLM | Bring Your Own Large Language Model. You connect your own LLM to Salesforce for use in custom Prompt Builder templates. |
| LLM Gateway | The route that requests from a connected external LLM take, along with the Einstein Trust Layer, before content reaches users. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain the role of the Einstein Trust Layer and RAG.
- [ ] Describe what Agentforce agents can do and how they use LLMs.
- [ ] Name the default model for Agentforce reasoning engine calls.
- [ ] List the factors for choosing a model: capabilities, cost, response quality, and speed.
- [ ] Explain what a geo-aware model does and its benefits.
- [ ] Distinguish Salesforce-managed, Salesforce-hosted third-party, and BYOLLM options.
- [ ] Remember that BYOLLM requests still go through the LLM Gateway and Trust Layer.
- [ ] Remember that you may need more than one LLM.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

True or false? You may need to use more than one LLM to meet your organization's use cases.

- [x] **A. True** ✅
- [ ] B. False

**Answer:** A

> [!TIP]
>
> **Why:** Businesses often use different LLMs for specific use cases, such as coding, sentiment analysis, or content generation. So you may need more than one.

### Question 2

What is a benefit of using a geo-aware model?

- [ ] A. Reduced control over data residency.
- [ ] B. Greater latency.
- [x] **C. Greater control over data residency.** ✅
- [ ] D. It skips the Einstein Trust Layer.

**Answer:** C

> [!TIP]
>
> **Why:** Geo-aware models route requests to a nearby data center based on where Data 360 is provisioned. This gives greater control over data residency and reduces latency. Latency is reduced, not increased. The Trust Layer is not skipped.

### Question 3

What is the key to Salesforce using LLMs in a secure and trusted way?

- [x] **A. The Einstein Trust Layer** ✅
- [ ] B. Only using third-party models
- [ ] C. Disabling RAG
- [ ] D. Storing all prompts outside Salesforce

**Answer:** A

> [!TIP]
>
> **Why:** The Einstein Trust Layer uses data and privacy controls and gateways to keep generative AI secure. RAG is used, not disabled.

### Question 4

What does RAG do in the Einstein Trust Layer context?

- [x] **A. Grounds responses with your customer and company data** ✅
- [ ] B. Trains a new LLM from scratch
- [ ] C. Removes the need for prompts
- [ ] D. Replaces the LLM Gateway

**Answer:** A

> [!TIP]
>
> **Why:** Retrieval augmented generation grounds responses in your customer and company data without introducing security risks.

### Question 5

Which model is the default for Agentforce reasoning engine calls?

- [x] **A. OpenAI GPT-4o (and in some cases Azure OpenAI GPT-4o)** ✅
- [ ] B. Anthropic only
- [ ] C. Cohere only
- [ ] D. A customer-provided BYOLLM

**Answer:** A

> [!TIP]
>
> **Why:** Agentforce reasoning engine calls default to OpenAI GPT-4o, and in some cases Azure OpenAI GPT-4o. You can choose other models.

### Question 6

Which factors should you keep in mind when choosing a model for a use case? Select all that apply.

- [x] **A. Model capabilities** ✅
- [x] **B. Cost** ✅
- [x] **C. Response quality** ✅
- [x] **D. Speed** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The unit lists capabilities, cost, response quality, and speed as the factors to consider.

### Question 7

Which tools can you use to customize your AI implementation with Salesforce-managed models?

- [x] **A. Models API** ✅
- [x] **B. Prompt Builder** ✅
- [ ] C. Flow Debugger
- [ ] D. Data Loader

**Answer:** A, B

> [!TIP]
>
> **Why:** You can use the Models API or Prompt Builder to work with Salesforce-managed models. The other two are not mentioned for this purpose.

### Question 8

Which providers' LLMs is Einstein designed to host entirely within the Salesforce infrastructure?

- [x] **A. Amazon, Anthropic, Cohere, and others** ✅
- [ ] B. Only OpenAI
- [ ] C. Only models you train yourself
- [ ] D. None; all models must be external

**Answer:** A

> [!TIP]
>
> **Why:** Einstein is designed to host LLMs from Amazon, Anthropic, Cohere, and others inside Salesforce. OpenAI has a separate shared trust partnership.

### Question 9

You have trained your own domain-specific LLM and store data on your own infrastructure. How do you use it with Salesforce?

- [x] **A. Connect it with BYOLLM and use it in custom Prompt Builder templates** ✅
- [ ] B. It cannot be used with Salesforce
- [ ] C. Replace the Einstein Trust Layer with it
- [ ] D. Host it inside the Trust Layer

**Answer:** A

> [!TIP]
>
> **Why:** BYOLLM lets you connect your own model for use in custom Prompt Builder templates. Requests still go through the LLM Gateway and the Einstein Trust Layer.

### Question 10

When you run a prompt through a connected external LLM, what happens before content is shared with users?

- [x] **A. The request is routed through the LLM Gateway and the Einstein Trust Layer** ✅
- [ ] B. It bypasses Salesforce entirely
- [ ] C. It is stored only in the external model
- [ ] D. It is manually approved by Salesforce staff

**Answer:** A

> [!TIP]
>
> **Why:** An external LLM works just like an internally connected one and routes through the LLM Gateway and Trust Layer.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | C |
| 3 | A |
| 4 | A |
| 5 | A |
| 6 | A, B, C, D |
| 7 | A, B |
| 8 | A |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Learn How Salesforce Uses Large Language Models](https://trailhead.salesforce.com/content/learn/modules/large-language-models/learn-how-salesforce-uses-large-language-models)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Large Language Models**](../README.md) · [⬅️ Previous **1️⃣ Learn the Basics of Large Language Models**](../01-learn-the-basics-of-large-language-models/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
