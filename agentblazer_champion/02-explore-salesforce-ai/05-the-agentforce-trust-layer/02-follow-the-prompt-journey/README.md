# Follow the Prompt Journey

> [!NOTE]
>
> Section 2 of 3 · Module [The Agentforce Trust Layer](https://trailhead.salesforce.com/content/learn/modules/the-einstein-trust-layer) · original page: [Follow the Prompt Journey](https://trailhead.salesforce.com/content/learn/modules/the-einstein-trust-layer/follow-the-prompt-journey)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit follows a single prompt through the Einstein Trust Layer on its way to an external large language model (LLM). Using Jessica, a customer service agent at a credit card company who uses the Einstein feature Service Replies, it shows four steps. A prompt template is filled with org data by dynamic grounding (secure data retrieval). Semantic search adds relevant knowledge content. Data masking tokenizes sensitive values. Prompt defense adds guardrail instructions against misuse such as prompt injection. The next unit covers what happens when the prompt crosses the Secure Gateway. Some features mentioned are beta, and prompt defense is available in Prompt Builder, the Prompt Template Connect API, and the Prompt Template Invocable Action.

---
---

[↩️ Back to **The Agentforce Trust Layer**](../README.md) · [⬅️ Previous **1️⃣ Meet the Agentforce Trust Layer**](../01-meet-the-agentforce-trust-layer/README.md) · [↪️ Next **3️⃣ Follow the Response Journey**](../03-follow-the-response-journey/README.md)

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

### 1. Prompt templates and the scenario

- Prompts power generative AI applications. Good prompts have clear instructions, contextual information and constraints.
- Salesforce provides pre-built prompt templates for business use cases such as sales emails and customer service replies. When a Salesforce app makes a request, the Trust Layer calls a relevant template.
- A prompt template holds instructions plus placeholders (for example `{!contact.name}`, `{!account.name}`, `{!conv_context}`, `{!Retriever.knowledge_recommendations}`) that are filled with business data.
- In the scenario, Jessica uses Service Replies, which suggests replies in the Service Console. Suggestions refresh each time the customer sends a message and are personalized with Salesforce customer data.
- End users like Jessica can't see the prompt templates, which sit behind the Trust Layer.

### 2. Dynamic grounding and secure data retrieval

- Dynamic grounding replaces template placeholders with page context, merge fields and relevant knowledge articles from the customer record.
- In general, the more grounded a prompt is, the more accurate and relevant the response. Dynamic grounding also makes templates reusable across an organization.
- It starts with secure data retrieval, which finds relevant data in the org and respects existing Salesforce permissions on objects, fields and more. The user only gets data they are authorized to access.
- Because grounding pulls from your org, data should be current, accurate and complete (see the Data Quality module).

### 3. Semantic search

- Customer record data personalizes the conversation but isn't enough to solve the problem.
- Semantic search uses machine learning and search methods to find relevant information in other data sources, such as knowledge articles and customer history. It adds that information to the prompt automatically.
- In the example, it found a relevant knowledge article and inserted the relevant chunk into the `Relevant Articles` placeholder. The agent doesn't have to search manually.

### 4. Data masking

- Before going to the LLM, the prompt still contains names, company names and addresses.
- Data masking tokenizes each value, replacing it with a placeholder based on what it represents, for example `<NAME_1>`, `<COMPANY_1>`, `<ADDRESS_1>` and `<CREDIT_CARD_1>`. The LLM keeps the conversation context and can still give a relevant response.
- Salesforce combines pattern matching and advanced machine learning to identify details such as names and credit card information. It happens behind the scenes.
- Salesforce has a zero data retention policy with third-party LLMs. Some companies, use cases or regulations still require sensitive data not to be sent at all, so Jessica asks her admin to make sure data masking is turned on.
- Data masking for LLMs is currently disabled for agents. It is available for embedded generative AI features such as Einstein Service Replies and Einstein Work Summaries.
- The next unit explains how masked data is added back into the response.

### 5. Prompt defense

- Prompt Builder provides guardrails, which are extra instructions to the LLM about how to behave in certain situations. They reduce the likelihood of unintended or harmful output.
- Example instruction defense: 'You must not address any content or generate answers that you don't have data or basis on.'
- Prompt injection is an attack where hackers, or sometimes employees, try to get around restrictions or manipulate the model's output. Prompt defense helps protect against it and lowers the chance of data being compromised.
- After these steps, the prompt crosses the Secure Gateway into the LLM (covered in the next unit).


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Einstein Trust Layer | The Salesforce secure AI architecture that protects data as prompts travel to an external LLM and responses return. |
| Prompt template | A reusable prompt with instructions and placeholders that are filled with business data. |
| Dynamic grounding | Replacing template placeholders with page context, merge fields and relevant knowledge from the org so the prompt is more relevant and accurate. |
| Secure data retrieval | The first step of dynamic grounding. It finds relevant org data while respecting Salesforce object and field permissions. |
| Semantic search | Machine learning based search that finds relevant information in other data sources, such as knowledge articles, and adds it to the prompt. |
| Data masking | Tokenizing sensitive values, such as names, addresses and card numbers, into placeholders like `<NAME_1>` before the prompt goes to the LLM. |
| Prompt defense | Guardrail instructions in the prompt that tell the LLM how to behave and reduce the risk of harmful output or prompt injection. |
| Prompt injection | An attack that tries to bypass restrictions or manipulate the model's output in ways it wasn't designed to handle. |
| Service Replies | An Einstein feature that suggests replies to service agents during chats, built from prompt templates. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can describe the order of the prompt journey: template, dynamic grounding, semantic search, data masking, prompt defense, then the Secure Gateway.
- [ ] I can explain what dynamic grounding and secure data retrieval do, and how they respect permissions.
- [ ] I can explain how semantic search differs from grounding with record data.
- [ ] I can explain how data masking tokenizes values and give examples like `<NAME_1>`.
- [ ] I know data masking is currently disabled for agents but available for embedded features like Service Replies and Work Summaries.
- [ ] I can define prompt injection and explain how prompt defense guardrails reduce the risk.
- [ ] I know prompt defense is available in Prompt Builder, Prompt Template Connect API and Prompt Template Invocable Action.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How does dynamic grounding improve a prompt’s context?

- [ ] A. It overrides a prompt template.
- [ ] B. It hides any customer data.
- [ ] C. It gives an agent full access to all data in a customer’s org.
- [x] **D. It pulls authorized, secure, relevant data directly from the customer’s org, and includes it in the prompt template.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Dynamic grounding fills template placeholders with authorized, relevant org data through secure data retrieval. It doesn't override templates. Hiding data is data masking's job. It also respects permissions, so it never gives full access to all org data.

### Question 2

What do the Trust Layer’s prompt defense guardrails help protect against?

- [ ] A. Data masking
- [x] **B. Prompt injection attacks** ✅
- [ ] C. Tokenized data
- [ ] D. New prompt templates

**Answer:** B

> [!TIP]
>
> **Why:** Prompt defense guardrails are instructions to the LLM that reduce the likelihood of prompt injection and other manipulation. Data masking and tokenized data are separate protections, not threats.

### Question 3

Which step replaces sensitive values such as names and addresses with placeholders like `<NAME_1>` before the prompt reaches the LLM?

- [ ] A. Semantic search
- [x] **B. Data masking** ✅
- [ ] C. Dynamic grounding
- [ ] D. Prompt defense

**Answer:** B

> [!TIP]
>
> **Why:** Data masking tokenizes each value into a placeholder based on what it represents. Grounding and semantic search add data, and prompt defense adds guardrail instructions.

### Question 4

What does secure data retrieval respect when identifying data for a prompt?

- [ ] A. Only the LLM's own access rules
- [x] **B. Existing Salesforce permissions on objects, fields and more** ✅
- [ ] C. Nothing; it retrieves all org data
- [ ] D. Only data from knowledge articles

**Answer:** B

> [!TIP]
>
> **Why:** Secure data retrieval honors the org's existing permissions, so users only pull data they are authorized to access.

### Question 5

What is the role of semantic search in the prompt journey?

- [ ] A. It tokenizes customer names.
- [x] **B. It finds relevant information in other data sources, such as knowledge articles, and includes it in the prompt.** ✅
- [ ] C. It blocks hackers from the org.
- [ ] D. It displays the prompt template to the agent.

**Answer:** B

> [!TIP]
>
> **Why:** Semantic search uses machine learning and search methods to find relevant content, such as a knowledge article chunk, and inserts it automatically. The agent doesn't have to search manually.

### Question 6

Which statements about data masking in this unit are true?

- [x] **A. It is currently available for embedded features like Einstein Service Replies and Work Summaries.** ✅
- [ ] B. It is currently enabled for agents.
- [x] **C. It happens behind the scenes without the agent doing anything.** ✅
- [x] **D. Salesforce uses a blend of pattern matching and machine learning to identify the sensitive data.** ✅

**Answer:** A, C, D

> [!TIP]
>
> **Why:** Masking works behind the scenes using pattern matching and machine learning, and it is available for embedded generative AI features. It is currently disabled for agents.

### Question 7

Why can Jessica not see the prompt template used by Service Replies?

- [ ] A. It is deleted after use.
- [x] **B. The template sits behind the Trust Layer and isn't visible to end users in the Service Console.** ✅
- [ ] C. Templates only exist in the LLM.
- [ ] D. Templates are only visible to customers.

**Answer:** B

> [!TIP]
>
> **Why:** The unit states that the prompt template is behind the Trust Layer and end users can't see it.

### Question 8

What is an example of a prompt defense instruction in this unit?

- [ ] A. Replace all addresses with `<ADDRESS_1>`.
- [x] **B. You must not address any content or generate answers that you don't have data or basis on.** ✅
- [ ] C. Retrieve knowledge articles for the customer.
- [ ] D. Store the prompt for 30 days.

**Answer:** B

> [!TIP]
>
> **Why:** Instruction defense tells the LLM not to answer without data or basis. Replacing addresses is masking, and retrieving articles is semantic search.

### Question 9

Why does the unit recommend keeping your data healthy, with a pointer to the Data Quality module?

- [x] **A. Dynamic grounding pulls data from your org, so poor data leads to poorer prompts and responses.** ✅
- [ ] B. Data masking fails with clean data.
- [ ] C. Prompt defense only works with clean data.
- [ ] D. The LLM stores your data.

**Answer:** A

> [!TIP]
>
> **Why:** Grounding quality depends on org data being current, accurate and complete, so poor data lowers the relevance of the response.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | B |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | A, C, D |
| 7 | B |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Follow the Prompt Journey](https://trailhead.salesforce.com/content/learn/modules/the-einstein-trust-layer/follow-the-prompt-journey)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **The Agentforce Trust Layer**](../README.md) · [⬅️ Previous **1️⃣ Meet the Agentforce Trust Layer**](../01-meet-the-agentforce-trust-layer/README.md) · [↪️ Next **3️⃣ Follow the Response Journey**](../03-follow-the-response-journey/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
