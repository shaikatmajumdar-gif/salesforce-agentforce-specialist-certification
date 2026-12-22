# Get to Know Prompt Builder

> [!NOTE]
>
> Section 1 of 4 · Module [Prompt Builder Basics](https://trailhead.salesforce.com/content/learn/modules/prompt-builder-basics) · original page: [Get to Know Prompt Builder](https://trailhead.salesforce.com/content/learn/modules/prompt-builder-basics/get-to-know-prompt-builder)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Prompt Builder, the Salesforce tool for securely building, testing, and fine-tuning reusable prompt templates. It explains why specific, context-rich prompts give better results from large language models (LLMs). It then covers the four prompt template types (Sales Email, Field Generation, Record Summary, and Flex). It ends with how the Einstein Trust Layer protects your data through masking, encryption in transit, and zero retention.

---
---

[↩️ Back to **Prompt Builder Basics**](../README.md) · [↪️ Next **2️⃣ Create and Ground Prompt Templates**](../02-create-and-ground-prompt-templates/README.md)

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

### 1. Effective prompts

- Prompts are how you communicate with the large language models (LLMs) behind generative AI technologies.
- Effective usually means specific to your needs, your goals, and your customers.
- Specificity and context change the output dramatically. In the unit's example, 'Design my game room' gives a generic result. 'Design my game room with a ping pong table. Styled with a neon color scheme.' gives a tailored one.
- The business challenge is that being specific means adding your business data to a prompt, for every customer or product, and keeping that data safe. Prompt Builder and the Einstein Trust Layer address this.

### 2. What Prompt Builder does

- Prompt Builder helps you make effective prompts that safely connect you and your data with LLMs.
- You use it to securely build, test, and fine-tune reusable prompt templates. These templates can power fast, AI-enabled workflows across the business, such as emails, descriptions, and summaries.
- Prompt templates securely access Salesforce data through merge fields, Flow, Data 360, and Apex.

### 3. Prompt template types

- Sales Email: helps your team draft personalized emails for customers, products, and events based on record data.
- Field Generation: brings generative AI-assisted workflows to custom fields within a Salesforce record.
- Record Summary: creates a rich-text summary of a Salesforce record based on the record's data.
- Flex: generates content for business purposes not covered by the other types. It lets you define your own resources, so you can create custom prompt template types.

### 4. Security and the Einstein Trust Layer

- Because AI is coupled with real-time data, security matters even more. Prompt Builder uses the Einstein Trust Layer to avoid sending sensitive information to LLMs.
- When you generate a response, the prompt goes to the Einstein Trust Layer first. The Trust Layer masks sensitive data before sending the prompt to the LLM.
- When prompts go to external models through the shared trust boundary, data is encrypted in transit.
- Under the 'zero retention' standard, your data is never stored outside of Salesforce.

### 5. Related resources

- Trailhead: Generative AI Basics, Prompt Fundamentals, Prompt Builder: Quick Look, and Einstein Trust Layer.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Prompt | The instruction you give to a large language model to communicate what you want. |
| Large language model (LLM) | The model behind generative AI technologies that responds to prompts. |
| Prompt Builder | A Salesforce tool to securely build, test, and fine-tune reusable prompt templates. |
| Prompt template | A reusable prompt that can pull in Salesforce data to power AI-enabled workflows. |
| Sales Email prompt template | Template type that drafts personalized emails based on record data. |
| Field Generation prompt template | Template type that brings generative AI to custom fields on a record. |
| Record Summary prompt template | Template type that creates a rich-text summary of a record from its data. |
| Flex prompt template | Template type for business purposes not covered by other types, where you define your own resources. |
| Einstein Trust Layer | The secure layer that masks sensitive data, encrypts data in transit, and supports zero retention when prompts go to LLMs. |
| Zero retention | The standard under which your data is never stored outside of Salesforce. |
| Merge field | A way for prompt templates to securely reference Salesforce record data. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain why specific, context-rich prompts are more effective.
- [ ] I can describe what Prompt Builder is used for.
- [ ] I can name the four template types (Sales Email, Field Generation, Record Summary, Flex) and what each does.
- [ ] I can list how templates access Salesforce data (merge fields, Flow, Data 360, Apex).
- [ ] I can explain how the Einstein Trust Layer masks data, encrypts in transit, and applies zero retention.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How do specificity and context impact prompt responses?

- [ ] A. They have no effect on prompt responses.
- [ ] B. They lead to predictable and repetitive responses.
- [x] **C. They enhance the output by tailoring it to your requirements.** ✅
- [ ] D. They slow down the response time.

**Answer:** C

> [!TIP]
>
> **Why:** Specific, contextual prompts produce output tailored to your needs, as in the game room example. The other options are not supported by the unit.

### Question 2

Which prompt template type assists in generating personalized emails for customers?

- [ ] A. Image Generation prompt templates.
- [x] **B. Sales Email prompt templates.** ✅
- [ ] C. Chatbot Generation prompt templates.
- [ ] D. Field Generation prompt templates.

**Answer:** B

> [!TIP]
>
> **Why:** Sales Email prompt templates draft personalized emails based on record data. Image Generation and Chatbot Generation are not Prompt Builder template types in this unit. Field Generation targets custom fields.

### Question 3

Which prompt template type creates a rich-text summary of a Salesforce record based on its data?

- [x] **A. Record Summary** ✅
- [ ] B. Sales Email
- [ ] C. Flex
- [ ] D. Field Generation

**Answer:** A

> [!TIP]
>
> **Why:** Record Summary templates create rich-text summaries of a record from its data.

### Question 4

Which template type should you use for a business purpose not covered by other types, where you define your own resources?

- [ ] A. Sales Email
- [x] **B. Flex** ✅
- [ ] C. Record Summary
- [ ] D. Field Generation

**Answer:** B

> [!TIP]
>
> **Why:** Flex prompt templates cover other business purposes and let you define your own resources.

### Question 5

Which are ways prompt templates securely access Salesforce data? (Select all that apply.)

- [x] **A. Merge fields** ✅
- [x] **B. Flow** ✅
- [x] **C. Data 360** ✅
- [x] **D. Apex** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The unit states that templates securely access Salesforce data via merge fields, Flow, Data 360, and Apex.

### Question 6

What does the Einstein Trust Layer do with sensitive data in a prompt before it reaches the LLM?

- [ ] A. It stores it permanently with the LLM provider.
- [x] **B. It masks it.** ✅
- [ ] C. It sends it unchanged to speed up the response.
- [ ] D. It deletes the whole prompt.

**Answer:** B

> [!TIP]
>
> **Why:** The Trust Layer masks sensitive data before sending the prompt to the LLM.

### Question 7

What does the 'zero retention' standard mean?

- [ ] A. Prompts cannot be reused.
- [x] **B. Your data is never stored outside of Salesforce.** ✅
- [ ] C. Responses are deleted after 24 hours in Salesforce.
- [ ] D. No data is ever sent to an LLM.

**Answer:** B

> [!TIP]
>
> **Why:** Zero retention means your data is never stored outside of Salesforce. Data is still sent to LLMs, but it is masked and encrypted in transit.

### Question 8

Which template type brings generative AI-assisted workflows to custom fields within a Salesforce record?

- [x] **A. Field Generation** ✅
- [ ] B. Record Summary
- [ ] C. Sales Email
- [ ] D. Flex

**Answer:** A

> [!TIP]
>
> **Why:** Field Generation templates apply generative AI to custom fields on a record.

### Question 9

Which security measures apply when prompts are sent to external models through the shared trust boundary? (Select all that apply.)

- [x] **A. Data is encrypted in transit.** ✅
- [x] **B. Sensitive information in prompts is masked.** ✅
- [ ] C. Data is stored permanently by the external model.
- [ ] D. Prompts bypass the Einstein Trust Layer.

**Answer:** A, B

> [!TIP]
>
> **Why:** Data is encrypted in transit and sensitive data is masked. Zero retention means data isn't stored outside Salesforce, and prompts go through the Trust Layer.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | B |
| 3 | A |
| 4 | B |
| 5 | A, B, C, D |
| 6 | B |
| 7 | B |
| 8 | A |
| 9 | A, B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get to Know Prompt Builder](https://trailhead.salesforce.com/content/learn/modules/prompt-builder-basics/get-to-know-prompt-builder)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Prompt Builder Basics**](../README.md) · [↪️ Next **2️⃣ Create and Ground Prompt Templates**](../02-create-and-ground-prompt-templates/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
