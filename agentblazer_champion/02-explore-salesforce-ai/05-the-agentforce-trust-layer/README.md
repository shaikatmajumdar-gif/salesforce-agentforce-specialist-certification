# The Agentforce Trust Layer

> [!NOTE]
>
> Study guide for the Trailhead module [The Agentforce Trust Layer](https://trailhead.salesforce.com/content/learn/modules/the-einstein-trust-layer) · 3 sections · 27 quiz questions · ~30 mins · +300 Points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Explore Salesforce AI**](../README.md) · [⬅️ Previous **4️⃣ Prompt Builder Basics**](../04-prompt-builder-basics/README.md) · [↪️ Next **6️⃣ Autonomous Agents**](../06-autonomous-agents/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Meet the Agentforce Trust Layer](01-meet-the-agentforce-trust-layer/README.md) · 9 questions
   - This unit introduces the Einstein Trust Layer (referred to in the unit title as the Agentforce Trust Layer). It explains why Trust, Salesforce's #1 value, matters for generative AI. It covers the concerns people have about data security, privacy and accuracy. It then describes the Trust Layer as a set of gateways and retrieval mechanisms that sit between large language models (LLMs) and your employees and customers, so you can use generative AI without compromising data security and privacy. The next units go deeper into the prompt and response journeys.
2. [2️⃣ Follow the Prompt Journey](02-follow-the-prompt-journey/README.md) · 9 questions
   - This unit follows a single prompt through the Einstein Trust Layer on its way to an external large language model (LLM). Using Jessica, a customer service agent at a credit card company who uses the Einstein feature Service Replies, it shows four steps. A prompt template is filled with org data by dynamic grounding (secure data retrieval). Semantic search adds relevant knowledge content. Data masking tokenizes sensitive values. Prompt defense adds guardrail instructions against misuse such as prompt injection. The next unit covers what happens when the prompt crosses the Secure Gateway. Some features mentioned are beta, and prompt defense is available in Prompt Builder, the Prompt Template Connect API, and the Prompt Template Invocable Action.
3. [3️⃣ Follow the Response Journey](03-follow-the-response-journey/README.md) · 9 questions
   - This unit follows what happens after a prompt leaves Salesforce: how the external LLM (OpenAI in the example) generates a response, why zero data retention keeps customer data from being stored by the LLM provider, and how the Einstein Trust Layer checks the response for toxic language, demasks data, supports feedback and records an audit trail. The running example is Jessica, a service agent using Service Replies to answer a customer. Note: the source says some Trust Layer features in this module are beta, so purchase decisions should be based on generally available features.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Meet the Agentforce Trust Layer

- [ ] I can state that Trust is Salesforce's #1 value.
- [ ] I can list the main trust concerns about generative AI.
- [ ] I can explain why the Trust Layer was created: data security and privacy controls.
- [ ] I can name its features: secure data retrieval, dynamic grounding, data masking, zero data retention, toxic language detection and audit trail.
- [ ] I know where it sits: between LLMs and employees and customers.
- [ ] I know data masking is disabled for agents but available for embedded features.
- [ ] I remember the 2016 Einstein launch and the 2018 LLM investment.

### Follow the Prompt Journey

- [ ] I can describe the order of the prompt journey: template, dynamic grounding, semantic search, data masking, prompt defense, then the Secure Gateway.
- [ ] I can explain what dynamic grounding and secure data retrieval do, and how they respect permissions.
- [ ] I can explain how semantic search differs from grounding with record data.
- [ ] I can explain how data masking tokenizes values and give examples like `<NAME_1>`.
- [ ] I know data masking is currently disabled for agents but available for embedded features like Service Replies and Work Summaries.
- [ ] I can define prompt injection and explain how prompt defense guardrails reduce the risk.
- [ ] I know prompt defense is available in Prompt Builder, Prompt Template Connect API and Prompt Template Invocable Action.

### Follow the Response Journey

- [ ] I can describe the steps of the prompt journey before the LLM.
- [ ] I can explain what the Secure LLM Gateway does.
- [ ] I can define zero data retention and why Salesforce handles moderation.
- [ ] I can name the five toxicity categories and the 0 to 1 score.
- [ ] I can explain how demasking works.
- [ ] I can list the feedback options and what the audit trail contains.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [The Agentforce Trust Layer](https://trailhead.salesforce.com/content/learn/modules/the-einstein-trust-layer)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Explore Salesforce AI**](../README.md) · [⬅️ Previous **4️⃣ Prompt Builder Basics**](../04-prompt-builder-basics/README.md) · [↪️ Next **6️⃣ Autonomous Agents**](../06-autonomous-agents/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
