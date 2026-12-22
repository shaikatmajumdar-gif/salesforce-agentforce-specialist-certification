# Get to Know Natural Language Processing

> [!NOTE]
>
> Section 1 of 2 · Module [Natural Language Processing Basics](https://trailhead.salesforce.com/content/learn/modules/natural-language-processing-basics) · original page: [Get to Know Natural Language Processing](https://trailhead.salesforce.com/content/learn/modules/natural-language-processing-basics/get-to-know-natural-language-processing)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces natural language processing (NLP), a field of AI that combines computer science and linguistics so apps, AI assistants and autonomous agents can understand, interpret and generate human language. It covers everyday uses of NLP, a brief history from the 1950s to today's neural networks and deep learning, the difference between structured and unstructured data, and how natural language understanding (NLU) and natural language generation (NLG) relate to NLP. The badge assumes you know terms like neural networks and deep learning from the Artificial Intelligence Fundamentals and Generative AI Basics badges.

---
---

[↩️ Back to **Natural Language Processing Basics**](../README.md) · [↪️ Next **2️⃣ Learn About Natural Language Parsing**](../02-learn-about-natural-language-parsing/README.md)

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

### 1. What NLP is and where you see it

- NLP is a field of AI that combines computer science and linguistics. It lets apps and AI assistants understand, interpret and generate human language in ways that are meaningful and useful to humans.
- NLP helps with tasks such as understanding the meaning of sentences, recognizing important details in text, translating languages, answering questions, summarizing text and generating human-like responses.
- Everyday examples: ChatGPT generating or summarizing text and answering questions; email and document apps suggesting the next words or phrases; virtual assistants like Siri handling requests such as a recurring reminder; autonomous agents booking a vacation; customer service agents; translation apps; spam detection; and online news preferences.

### 2. A very brief history of NLP

- 1950s: Roots of NLP. Researchers started using computers to understand and generate human language. The Turing Test, developed by Alan Turing, measures a machine's ability to answer any question in a way that is indistinguishable from a human. Early machine translation systems were sentence- and phrase-based. They didn't progress far because they relied on very specific patterns such as predefined phrases or sentences.
- 1960s: Rule-based systems let users ask a computer to complete tasks or have conversations.
- 1970s and 1980s: More sophisticated knowledge-based approaches used linguistic rules, rule-based reasoning and domain knowledge for tasks like executing commands and diagnosing medical conditions.
- 1990s and early 2000s: Statistical approaches (learning from data) were popular. They led to advances in speech recognition, machine translation and machine algorithms. The World Wide Web arrived in 1993 and made vast amounts of text data available for NLP research.
- Since about 2009: Neural networks and deep learning have dominated NLP research and development. Translation and natural language generation, including ChatGPT, have vastly improved and keep evolving rapidly.

### 3. Natural language, structured and unstructured data

- Natural language is the way humans communicate with each other using words and sentences. We use it when we converse, read, write and listen, and to convey information, express ideas, ask questions, tell stories and engage on social media.
- Structured data is well-defined and organized, like a spreadsheet or database. Its content and format are determined by the algorithms of the end application, and it usually needs extra data entry or parsing. Output from it, such as search results or descriptions, tends to be formulaic and limited to specific uses.
- Example of structured data: a shelter dog record with fields such as Name: Tala, Age: 5, Sex: Female, Breed: Husky, Weight: 65 lbs, Good with cats: Yes, Location: Troutdale.
- Natural language is unstructured. Humans can usually derive meaning from it, but AI needs tools like retrieval-augmented generation (RAG) to connect a business's data or knowledge base to large language models (LLMs). This improves the context and accuracy of text, speech and generated outcomes.
- The same dog information written as a paragraph (unstructured) gives more contextually and conversationally rich output across many use cases.
- The badge focuses on NLP in English, although NLP models exist for many human languages.

### 4. NLU versus NLG

- Today's NLP matured with two subfields: natural language understanding (NLU) and natural language generation (NLG).
- NLU processes data from unstructured to structured. It uses many techniques to interpret written or spoken language and understand the meaning and context behind it. The techniques are covered in the next unit of the badge.
- NLG processes data the reverse way, from structured to unstructured. It develops algorithms and models that convert structured data or information into meaningful, contextually appropriate, natural-like text or speech. It also includes generating code in a programming language, such as a Python function for sorting strings.
- In the past, NLU and NLG used explicit linguistic structured representations like parse trees. Most modern apps and assistants use deep learning or neural networks to perform tasks end-to-end. For example, a neural machine translation system can translate Chinese directly into English without creating an intermediate structure.
- Neural networks recognize patterns, words and phrases. This makes language processing exponentially faster and more contextually accurate.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Natural language processing (NLP) | A field of AI that combines computer science and linguistics so apps and AI assistants can understand, interpret and generate human language. |
| Natural language | The way humans communicate with each other using words and sentences, in conversation, reading, writing and listening. |
| Structured data | Well-defined, organized information, like a spreadsheet or database, whose format is determined by the algorithms of the end application. |
| Unstructured data | Data without a predefined format, such as natural language text and speech. Humans can usually derive meaning from it, but AI needs extra tools. |
| Natural language understanding (NLU) | An NLP subfield that processes data from unstructured to structured by interpreting written or spoken language to find its meaning and context. |
| Natural language generation (NLG) | An NLP subfield that processes data from structured to unstructured, producing human-like text or speech (and code) from structured data or information. |
| Turing Test | A test developed by Alan Turing that measures a machine's ability to answer any question in a way that is indistinguishable from a human. |
| Retrieval-augmented generation (RAG) | A technique that connects a business's data or knowledge base to LLMs to improve the context and accuracy of text, speech and generated outcomes. |
| Neural machine translation | Translation using neural networks that converts a sentence directly from one language to another without creating an intermediate structure. |
| Statistical approaches | NLP methods that learn from data. They were popular in the 1990s and early 2000s. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can define NLP as a field of AI combining computer science and linguistics.
- [ ] I can give several everyday examples of NLP, such as spam detection, translation apps, virtual assistants and next-word suggestions.
- [ ] I can outline the NLP timeline: 1950s Turing Test and early translation, 1960s rule-based, 1970s and 80s knowledge-based, 1990s and early 2000s statistical, and about 2009 onward neural networks and deep learning.
- [ ] I can explain structured versus unstructured data with the shelter dog example.
- [ ] I can explain why AI needs RAG to work with unstructured natural language and business data.
- [ ] I can differentiate NLU (unstructured to structured) from NLG (structured to unstructured, including code generation).
- [ ] I can explain how neural networks made NLP faster and more contextually accurate, and give the neural machine translation example.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is natural language?

- [ ] A. The root of all languages.
- [x] **B. The ways humans communicate.** ✅
- [ ] C. How computers speak to each other.
- [ ] D. The language of plants.

**Answer:** B

> [!TIP]
>
> **Why:** Natural language is the way humans communicate with each other using words and sentences, for example when they converse, read, write and listen. It isn't the root of all languages, computer-to-computer communication, or plant language.

### Question 2

In what ways have neural networks impacted NLP?

- [ ] A. NLP has become faster.
- [ ] B. NLP has become more contextually accurate.
- [ ] C. NLP is no longer important.
- [x] **D. A and B** ✅
- [ ] E. A and C

**Answer:** D

> [!TIP]
>
> **Why:** Neural networks recognize patterns, words and phrases, which makes language processing exponentially faster and more contextually accurate. NLP is still critical, so C is wrong, and that rules out 'A and C'.

### Question 3

Which describes natural language understanding (NLU)?

- [ ] A. Converting structured data into human-like text
- [x] **B. Processing data from unstructured to structured to interpret meaning and context** ✅
- [ ] C. Storing data in a spreadsheet
- [ ] D. Generating Python code

**Answer:** B

> [!TIP]
>
> **Why:** NLU goes from unstructured to structured by interpreting written or spoken language. Converting structured data into text and generating code are NLG tasks. A spreadsheet is a structured data store, not NLU.

### Question 4

Which of these are examples of natural language generation (NLG)? Select all that apply.

- [x] **A. Producing a conversational description of a shelter dog from database fields** ✅
- [x] **B. Generating a Python function for sorting strings** ✅
- [ ] C. Parsing a customer email to pull out structured details
- [x] **D. Producing human-like text or speech from structured information** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** NLG converts structured data or information into natural-like text, speech or code. Parsing an email into structured details goes from unstructured to structured, which is NLU.

### Question 5

Which period is associated with statistical approaches to NLP, and what made lots of text data available?

- [ ] A. 1950s; the Turing Test
- [ ] B. 1960s; rule-based systems
- [x] **C. 1990s and early 2000s; the World Wide Web in 1993** ✅
- [ ] D. Since 2009; deep learning

**Answer:** C

> [!TIP]
>
> **Why:** Statistical approaches (learning from data) were popular in the 1990s and early 2000s. The World Wide Web, introduced in 1993, made vast amounts of text data available for NLP research.

### Question 6

What does the Turing Test measure?

- [ ] A. How quickly a computer can translate text
- [x] **B. A machine's ability to answer any question in a way that is indistinguishable from a human** ✅
- [ ] C. How much structured data a database can hold
- [ ] D. The accuracy of spam detection

**Answer:** B

> [!TIP]
>
> **Why:** Alan Turing developed the test to measure a machine's ability to answer questions so that it can't be told apart from a human.

### Question 7

Why did the earliest machine translation systems of the 1950s not progress very far?

- [x] **A. They relied on very specific language patterns like predefined phrases or sentences** ✅
- [ ] B. They used deep learning that was too slow
- [ ] C. They had no access to computers
- [ ] D. They were designed only for spoken language

**Answer:** A

> [!TIP]
>
> **Why:** The first systems were sentence- and phrase-based experiments that depended on predefined phrases or sentences. Deep learning didn't dominate until about 2009.

### Question 8

Which statement about structured data is correct?

- [ ] A. It is how humans naturally speak
- [x] **B. It is well-defined and organized, like a database, and tends to give formulaic output** ✅
- [ ] C. It cannot be used by computers
- [ ] D. It always needs RAG to be understood

**Answer:** B

> [!TIP]
>
> **Why:** Structured data is organized like a spreadsheet or database, and its output is formulaic and limited. Natural language is the unstructured form, and it's the one that needs tools like RAG.

### Question 9

What role does retrieval-augmented generation (RAG) play according to this unit?

- [ ] A. It replaces neural networks
- [x] **B. It connects a business's data or knowledge base to LLMs to improve the context and accuracy of outputs** ✅
- [ ] C. It is the first rule-based system from the 1960s
- [ ] D. It converts speech into spreadsheets only

**Answer:** B

> [!TIP]
>
> **Why:** The unit says AI needs tools like RAG to connect business data or a knowledge base to LLMs, which makes unstructured language output more contextual and accurate.

### Question 10

What is true of a neural machine translation system?

- [ ] A. It must first build a parse tree as an intermediate structure
- [x] **B. It can translate a sentence directly from one language to another without an explicit intermediate structure** ✅
- [ ] C. It only works with structured data
- [ ] D. It was the first NLP approach, in the 1950s

**Answer:** B

> [!TIP]
>
> **Why:** Modern neural systems work end-to-end, for example Chinese directly into English. Earlier NLU and NLG relied on explicit structures like parse trees.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | D |
| 3 | B |
| 4 | A, B, D |
| 5 | C |
| 6 | B |
| 7 | A |
| 8 | B |
| 9 | B |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get to Know Natural Language Processing](https://trailhead.salesforce.com/content/learn/modules/natural-language-processing-basics/get-to-know-natural-language-processing)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Natural Language Processing Basics**](../README.md) · [↪️ Next **2️⃣ Learn About Natural Language Parsing**](../02-learn-about-natural-language-parsing/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
