# Use Knowledge in Agentforce for Service

> [!NOTE]
>
> Section 3 of 3 · Module [Agentforce for Service](https://trailhead.salesforce.com/content/learn/modules/agentforce-service-agent-quick-look) · original page: [Use Knowledge in Agentforce for Service](https://trailhead.salesforce.com/content/learn/modules/agentforce-service-agent-quick-look/use-knowledge-in-agentforce-for-service)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how Agentforce for Service uses knowledge to answer customer questions. It shows how an Agentforce Data Library grounds the agent in your data (Knowledge articles, uploaded files, web search, custom retrievers). It then compares this approach with the older Einstein Bots "article answers" approach. Agentforce uses large language models (LLMs) and retrieval augmented generation (RAG), so it can work with unstructured data. It needs no field mapping, no question-variation training and no long build. The unit takes about 5 minutes.

---
---

[↩️ Back to **Agentforce for Service**](../README.md) · [⬅️ Previous **2️⃣ Explore Use Cases for Agentforce for Service**](../02-explore-use-cases-for-agentforce-for-service/README.md)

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

### 1. Grounding Agentforce in your data

- Agentforce can answer questions in real time by retrieving information from your Knowledge base.
- Adding an Agentforce Data Library improves accuracy and builds customer trust in the responses.
- The Data Library supports Knowledge articles (records and fields), uploaded files, web search, and custom retrievers.

### 2. Einstein Bots article answers (the old approach)

- Einstein Bots relied on highly structured data through article answers.
- They needed natural language processing (NLP) training so the bot could understand intent and retrieve information from Knowledge articles.
- Questions had to be mapped manually to specific fields in each article, and question variations had to be created.
- Only published articles with populated fields could be indexed and searched, so answers were limited to the mapped fields.
- The bots could only answer specific, predefined questions and could not go beyond that scope.
- A build could take 30 minutes or more, depending on the size of the Knowledge base.
- It was like talking to someone who could only answer what they were trained for, and only if you phrased it a particular way.

### 3. Unstructured data and LLMs

- Agentforce uses LLMs to process unstructured data, supported by the Agentforce Data Library.
- Unstructured data includes chat transcripts, PDFs, audio and video files, legal documents, and large text files such as books.
- In Salesforce, unstructured data can come from Knowledge articles or PDF attachments added to a data library.
- Unstructured data has no consistent format, but LLMs can process and search it easily.
- You upload an article or PDF to the Data Library. You don't map fields, refresh Knowledge articles, or wait for a build.
- Agentforce doesn't need training on specific questions, because it is built to understand human interactions naturally.

### 4. How RAG grounding works

- The data library uses grounding with retrieval augmented generation (RAG) to index Knowledge articles and attachments. This helps it retrieve the most relevant and up-to-date information.
- When you add a data library in Agentforce, Salesforce automatically builds a RAG-powered solution. It retrieves unstructured and structured data from Knowledge articles and PDFs.
- With the indexed data, Einstein can fact-check responses against specific policies and information, so it is not guessing.
- When a customer asks a question, Agentforce retrieves the relevant information from the data library and replies in a natural, conversational way.

### 5. Setting up a data library

- In Agentforce Builder, you can use an existing Agentforce Data Library or create a new one.
- Data 360 must be activated before you set up a Data Library.
- Then you upload attachments or link existing Knowledge articles, and Agentforce can start using them.

### 6. Summary

- Agentforce for Service aims to make service agents more productive and effective by using AI to manage and interact with unstructured data.
- You add subagents, actions, and instructions to define tasks clearly. These give guidelines on when and how the agent engages customers, and when it doesn't.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce Data Library | A library that grounds Agentforce in your data. It supports Knowledge articles (records and fields), uploaded files, web search, and custom retrievers. |
| Article answers (Einstein Bots) | The older approach. Bots used NLP training and manual mapping of questions to article fields to answer from published Knowledge articles. |
| Unstructured data | Data with no consistent format, such as chat transcripts, PDFs, audio and video files, legal documents and books. |
| Retrieval augmented generation (RAG) | A grounding technique that indexes your data and retrieves relevant, up-to-date information to base the LLM's response on. |
| Grounding | Anchoring an agent's responses in your trusted data so it fact-checks against it rather than guessing. |
| Large language model (LLM) | The AI model Agentforce uses to understand human language and process unstructured data. |
| Data 360 | The Salesforce capability that must be activated before you can set up a Data Library. |
| Agentforce Builder | The tool where you choose an existing Data Library or create a new one for your agent. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can list what a Data Library supports: Knowledge articles, uploaded files, web search, custom retrievers.
- [ ] I can describe why Einstein Bots article answers were limited: structured data, NLP training, manual mapping, published articles only, long builds.
- [ ] I can define unstructured data and give examples.
- [ ] I can explain how RAG grounding indexes data and lets Einstein fact-check responses.
- [ ] I know Data 360 must be activated before setting up a Data Library.
- [ ] I know that in Agentforce Builder you use an existing library or create one, then upload files or link articles.
- [ ] I know subagents, actions, and instructions set the guidelines for engaging customers.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What types of data sources do Agentforce Data Libraries support?

- [ ] A. Knowledge records and fields
- [ ] B. Reports and dashboards
- [ ] C. Uploaded files
- [x] **D. A and C** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Data Libraries support Knowledge articles (records and fields) and uploaded files. They also support web search and custom retrievers. Reports and dashboards are not listed as supported sources, so the answer is A and C.

### Question 2

What’s the primary benefit of integrating the Agentforce Data Library for handling unstructured data?

- [ ] A. It requires manual mapping of fields in Knowledge Articles for data retrieval.
- [x] **B. It allows for the automatic indexing of unstructured and structured data, ensuring fast and accurate responses** ✅
- [ ] C. It can only process structured data, such as spreadsheets and databases.
- [ ] D. It requires extensive training on how to answer specific questions before it can function properly.

**Answer:** B

> [!TIP]
>
> **Why:** Salesforce automatically builds a RAG-powered solution that indexes unstructured and structured data. Manual field mapping, structured-only data and question-specific training describe the old Einstein Bots approach or are simply wrong.

### Question 3

Which technique does the Agentforce Data Library use to retrieve relevant, up-to-date information?

- [ ] A. Manual keyword mapping
- [x] **B. Retrieval augmented generation (RAG)** ✅
- [ ] C. Rule-based decision trees
- [ ] D. Nightly batch exports

**Answer:** B

> [!TIP]
>
> **Why:** The data library uses grounding with RAG to index Knowledge articles and attachments and retrieve the most relevant information.

### Question 4

Which of these is a limitation of Einstein Bots article answers?

- [ ] A. They could answer any question without training
- [x] **B. Only published articles with populated fields could be indexed and searched** ✅
- [ ] C. They needed no mapping of questions to fields
- [ ] D. Builds always finished instantly

**Answer:** B

> [!TIP]
>
> **Why:** Article answers only indexed published articles with populated fields, and answers were limited to mapped fields. They needed manual mapping and builds could take 30 minutes or more.

### Question 5

What must be done before you can set up an Agentforce Data Library?

- [ ] A. Train an NLP intent model
- [x] **B. Activate Data 360** ✅
- [ ] C. Map every Knowledge article field
- [ ] D. Convert all PDFs to articles

**Answer:** B

> [!TIP]
>
> **Why:** Data 360 needs to be activated before setting up a Data Library. No NLP training or field mapping is needed.

### Question 6

Which are examples of unstructured data? (Select all that apply.)

- [x] **A. Chat transcripts** ✅
- [x] **B. PDFs** ✅
- [x] **C. Audio and video files** ✅
- [ ] D. A fixed-schema database table

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Chat transcripts, PDFs, audio and video files, legal documents and books are unstructured. A fixed-schema table is structured.

### Question 7

How do you add Knowledge content to an Agentforce Data Library?

- [x] **A. Upload attachments or link to existing Knowledge articles** ✅
- [ ] B. Write Apex triggers for each article
- [ ] C. Rebuild the bot and wait for the indexing job
- [ ] D. Create a question variation for each field

**Answer:** A

> [!TIP]
>
> **Why:** In Agentforce Builder you can upload attachments or link existing Knowledge articles. There is no field mapping, no variation authoring and no build wait.

### Question 8

Why can Agentforce answer questions it was not specifically trained on?

- [ ] A. It only returns predefined answers
- [x] **B. It uses LLMs that naturally understand human interactions and retrieve grounded data** ✅
- [ ] C. It copies answers from other orgs
- [ ] D. It randomly guesses from general knowledge

**Answer:** B

> [!TIP]
>
> **Why:** LLMs understand natural language, and RAG grounding lets Agentforce fact-check against your indexed data, so it isn't guessing. It needs no per-question training.

### Question 9

What do subagents, actions, and instructions do in Agentforce for Service?

- [x] **A. They define tasks and guidelines for when and how the agent engages with customers, and when not to** ✅
- [ ] B. They replace the Data Library
- [ ] C. They index PDF files
- [ ] D. They activate Data 360

**Answer:** A

> [!TIP]
>
> **Why:** The summary says that adding subagents, actions, and instructions clearly defines tasks and gives guidelines on when and how to engage customers.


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
| 6 | A, B, C |
| 7 | A |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Use Knowledge in Agentforce for Service](https://trailhead.salesforce.com/content/learn/modules/agentforce-service-agent-quick-look/use-knowledge-in-agentforce-for-service)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce for Service**](../README.md) · [⬅️ Previous **2️⃣ Explore Use Cases for Agentforce for Service**](../02-explore-use-cases-for-agentforce-for-service/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
