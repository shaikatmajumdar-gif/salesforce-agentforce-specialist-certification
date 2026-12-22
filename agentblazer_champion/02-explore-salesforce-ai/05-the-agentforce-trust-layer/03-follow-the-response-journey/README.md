# Follow the Response Journey

> [!NOTE]
>
> Section 3 of 3 · Module [The Agentforce Trust Layer](https://trailhead.salesforce.com/content/learn/modules/the-einstein-trust-layer) · original page: [Follow the Response Journey](https://trailhead.salesforce.com/content/learn/modules/the-einstein-trust-layer/follow-the-response-journey)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit follows what happens after a prompt leaves Salesforce: how the external LLM (OpenAI in the example) generates a response, why zero data retention keeps customer data from being stored by the LLM provider, and how the Einstein Trust Layer checks the response for toxic language, demasks data, supports feedback and records an audit trail. The running example is Jessica, a service agent using Service Replies to answer a customer. Note: the source says some Trust Layer features in this module are beta, so purchase decisions should be based on generally available features.

---
---

[↩️ Back to **The Agentforce Trust Layer**](../README.md) · [⬅️ Previous **2️⃣ Follow the Prompt Journey**](../02-follow-the-prompt-journey/README.md)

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

### 1. Quick review of the prompt journey

- A prompt template (for example from Service Replies) is pulled in automatically for the case.
- Merge fields in the template are populated with trusted, secure data from the org.
- Relevant knowledge articles and details from other objects are retrieved to add context (grounding).
- Personally identifiable information (PII) is masked.
- Extra security guardrails are applied to the prompt.
- The prompt then passes through the Secure LLM Gateway to the external LLM.

### 2. The Secure LLM Gateway

- The prompt leaves the Salesforce Trust Boundary through the Secure LLM Gateway to a connected LLM. In the example the connected LLM is OpenAI.
- The LLM uses the prompt to generate a relevant, high-quality response.
- The prompt may interact with the Trust Layer differently when the LLM lives inside the Salesforce Trust Boundary, such as Salesforce-developed in-house LLMs.

### 3. Zero data retention

- Without a robust trust layer, a consumer-facing LLM tool could store the prompt, the customer data in it and the response for model training.
- For external API-based LLM partners, Salesforce requires an agreement called zero data retention: no customer data, including prompt text and generated responses, is stored outside of Salesforce.
- LLM providers such as OpenAI normally keep prompts and responses for a time to monitor for abuse, such as prompt injection attacks. Under zero data retention, Salesforce handles that content and abuse moderation instead.
- The model forgets the prompt and the responses as soon as the response is sent back to Salesforce.
- Users like Jessica don't need to worry about LLM providers retaining and using their customers' data.

### 4. Toxic language detection

- As the response returns into the Salesforce Trust Boundary, the Trust Layer uses machine learning models to identify and flag toxic content in prompts and responses.
- The five categories are violence, sexual, profanity, hate and physical.
- The scores from all detected categories combine into an overall toxicity score from 0 to 1, where 1 is the most toxic.
- The score for the initial response is returned with the response to the calling application (here, Service Replies).
- It matters because it protects users and their customers from toxic output, and because Salesforce handles moderation itself.

### 5. Data demasking and sources

- The returned response still contains placeholders such as `<NAME_1>` and `<COMPANY_1>`.
- The Trust Layer demasks them using the same tokenized data saved when the data was originally masked, so the response is personal and relevant.
- Once demasked, the response is shown to the user.
- Knowledge Article Creation adds credibility by including a Source link to the contributing knowledge articles.

### 6. Feedback framework

- The user can accept the response as is, edit it before sending, or ignore it.
- The user can give a thumbs up or thumbs down and, if it wasn't helpful, say why.
- This feedback is collected and can later be securely used to improve the quality of prompts.

### 7. Audit trail

- Because the Trust Layer handles toxicity scoring and moderation internally, it tracks every step of the prompt-to-response journey.
- The audit trail is timestamped metadata. It includes the prompt, the original unfiltered response, toxic language scores and feedback collected.
- It adds accountability so users can be sure customer data is protected.
- Every Salesforce generative AI solution goes through the same Trust Layer journey.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Zero data retention | An agreement with external LLM partners that no customer data, including prompt text and generated responses, is stored outside Salesforce. The LLM forgets the prompt and response once the response is returned. |
| Secure LLM Gateway | The path through which a prompt leaves the Salesforce Trust Boundary to reach connected LLMs. |
| Salesforce Trust Boundary | The protected environment inside which Salesforce data is handled. Prompts leave it for external LLMs and responses return into it. |
| Toxic language detection | Machine learning models that identify and flag toxic content in prompts and responses across violence, sexual, profanity, hate and physical categories. |
| Toxicity score | An overall score from 0 to 1 combining detected categories. 1 is the most toxic. |
| Data demasking | Replacing masked placeholders in the response with the original data, using the tokenized data saved during masking. |
| Feedback framework | Lets users accept, edit or ignore a response and give thumbs up or down with a reason. The feedback can securely help improve prompts. |
| Audit trail | Timestamped metadata of the whole interaction: the prompt, the original unfiltered response, toxicity scores and feedback. |
| Prompt injection attack | An attack that tries to manipulate an LLM via malicious prompt instructions. Under zero data retention, Salesforce handles abuse moderation instead of the LLM provider. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can describe the steps of the prompt journey before the LLM.
- [ ] I can explain what the Secure LLM Gateway does.
- [ ] I can define zero data retention and why Salesforce handles moderation.
- [ ] I can name the five toxicity categories and the 0 to 1 score.
- [ ] I can explain how demasking works.
- [ ] I can list the feedback options and what the audit trail contains.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What does zero data retention mean?

- [ ] A. The person who receives the response manually deletes the prompt and all its data.
- [ ] B. The response remains masked.
- [ ] C. The prompt remains masked.
- [x] **D. The prompt, its responses, and all related data are forgotten by the LLM.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Under zero data retention the external LLM does not store the prompt, the response or related data, and forgets them once the response is returned to Salesforce. Nothing is deleted manually, and masking is a separate feature.

### Question 2

How is a response scanned for toxic language?

- [ ] A. The end user reviews the response.
- [ ] B. The response is sent to a panel of reviewers.
- [x] **C. The machine learning models are used to identify toxic content.** ✅
- [ ] D. A third-party LLM checks and stores the response.

**Answer:** C

> [!TIP]
>
> **Why:** The Trust Layer uses machine learning models to detect and flag toxic content. It doesn't rely on manual review, and a third-party LLM storing the response would violate zero data retention.

### Question 3

Which of the following are categories used in toxic language detection?

- [x] **A. Violence** ✅
- [x] **B. Profanity** ✅
- [x] **C. Hate** ✅
- [ ] D. Sarcasm
- [x] **E. Physical** ✅

**Answer:** A, B, C, E

> [!TIP]
>
> **Why:** The five categories are violence, sexual, profanity, hate and physical. Sarcasm isn't one of them.

### Question 4

What does an overall toxicity score of 1 indicate?

- [ ] A. The response is the least toxic
- [x] **B. The response is the most toxic** ✅
- [ ] C. The response has been demasked
- [ ] D. The response was ignored by the user

**Answer:** B

> [!TIP]
>
> **Why:** The overall score ranges from 0 to 1, with 1 being the most toxic.

### Question 5

Why does the Trust Layer demask data in the response?

- [x] **A. To make the response personal and relevant before the user sees it** ✅
- [ ] B. To send PII to the LLM for training
- [ ] C. To increase the toxicity score
- [ ] D. To remove the source links

**Answer:** A

> [!TIP]
>
> **Why:** The LLM response contains placeholders like `<NAME_1>`. The Trust Layer uses the tokenized data saved at masking time to restore the real values, so the response is personal.

### Question 6

Why does Salesforce handle content and abuse moderation itself under zero data retention?

- [ ] A. LLM providers can't generate responses
- [x] **B. LLM providers aren't allowed to retain prompts and responses, which they would otherwise keep to monitor for abuse** ✅
- [ ] C. Users must moderate every response manually
- [ ] D. Toxicity scores are only valid inside OpenAI

**Answer:** B

> [!TIP]
>
> **Why:** OpenAI would normally keep prompts and responses for a time to monitor abuse. Zero data retention prevents that, so Salesforce does the moderation.

### Question 7

What can a user do with a generated response before sending it?

- [x] **A. Accept it as is** ✅
- [x] **B. Edit it** ✅
- [x] **C. Ignore it** ✅
- [ ] D. Only accept it, with no other choice

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The user can accept, edit or ignore the response, and can also give thumbs up or down feedback.

### Question 8

Which items are included in the audit trail?

- [x] **A. The prompt** ✅
- [x] **B. The original unfiltered response** ✅
- [x] **C. Toxic language scores** ✅
- [x] **D. Feedback collected** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The audit trail is timestamped metadata covering the prompt, the original unfiltered response, toxicity scores and feedback.

### Question 9

What is the purpose of the Source link shown under a response?

- [ ] A. It lets the LLM retain the response
- [x] **B. It adds credibility by linking to the contributing knowledge articles** ✅
- [ ] C. It shows the toxicity score
- [ ] D. It unmasks PII

**Answer:** B

> [!TIP]
>
> **Why:** Knowledge Article Creation adds credibility to responses by including links to helpful source articles.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | C |
| 3 | A, B, C, E |
| 4 | B |
| 5 | A |
| 6 | B |
| 7 | A, B, C |
| 8 | A, B, C, D |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Follow the Response Journey](https://trailhead.salesforce.com/content/learn/modules/the-einstein-trust-layer/follow-the-response-journey)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **The Agentforce Trust Layer**](../README.md) · [⬅️ Previous **2️⃣ Follow the Prompt Journey**](../02-follow-the-prompt-journey/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
