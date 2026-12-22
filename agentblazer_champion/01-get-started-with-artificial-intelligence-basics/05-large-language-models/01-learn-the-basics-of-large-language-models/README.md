# Learn the Basics of Large Language Models

> [!NOTE]
>
> Section 1 of 2 · Module [Large Language Models](https://trailhead.salesforce.com/content/learn/modules/large-language-models) · original page: [Learn the Basics of Large Language Models](https://trailhead.salesforce.com/content/learn/modules/large-language-models/learn-the-basics-of-large-language-models)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces large language models (LLMs): advanced computer models that understand and generate humanlike text after being trained on vast amounts of text. It explains how LLMs work by predicting one token at a time, what parameters are and why size matters, how training works, how fine-tuning specializes a pre-trained model, and how model versions differ. It also stresses that LLMs are tools with limitations, not infallible sources of truth. The unit takes about 10 minutes. Natural Language Processing Basics is a recommended prerequisite badge.

---
---

[↩️ Back to **Large Language Models**](../README.md) · [↪️ Next **2️⃣ Learn How Salesforce Uses Large Language Models**](../02-learn-how-salesforce-uses-large-language-models/README.md)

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

### 1. What a large language model is

- An LLM is an advanced computer model designed to understand and generate humanlike text.
- It is trained on vast amounts of text to learn patterns, language structures, and relationships between words and sentences.
- An LLM does not 'contain' books like a library. It processes patterns and draws connections from the data it was trained on.
- It does not truly 'understand' like people do, but it is very good at remembering and connecting information.
- LLMs rely on natural language processing (NLP) and machine learning.

### 2. How LLMs work

- LLMs such as ChatGPT, Gemini, or Claude predict one token (for example, a word or character) at a time, building a sequence from start to finish.
- Given a request, the model predicts the next token, then the next, and so on.
- Predictions are based on patterns seen during training, which is pattern recognition over vast amounts of text.
- 'Large' refers to the size and complexity of the model. LLMs need significant computational resources, such as powerful servers with multiple processors and a lot of memory.
- LLMs typically contain billions of parameters. Parameters are the factors the model learns during training, and they build its understanding of language.
- More parameters give the model more capacity to capture intricate patterns, which improves its ability to produce humanlike text.
- Examples from the unit: GPT-3 has around 175 billion parameters, and GPT-4 is estimated at 1.76 trillion.
- Challenges of size include the computational resources needed for training, environmental impact, and potential biases.
- LLMs can help with writing, providing information, creative suggestions, and conversation. Users should treat them as a tool, not an infallible source of truth.

### 3. LLM training

- Training is like teaching a robot to understand and use human language.
- Steps in the analogy: gather books and articles; practice reading by guessing the next word; check answers against the actual text and give feedback; repeat the guess-and-check many times; test on unseen sentences to see whether the model is learning or just memorizing; specialize with extra material (for example, medical books); graduate and let it help with language tasks.
- Training mixes reading practice, quizzes, and special lessons until the model becomes a language expert.

### 4. Fine-tuning

- Fine-tuning is further training a pre-trained model on a new dataset that is smaller and more specific than the original training dataset.
- Analogy: a robot trained on the world's biggest cookbook is given a detailed Italian cookbook to specialize in Italian dishes.
- Transfer learning: a pre-trained model transfers the general knowledge it learned to specific tasks using relatively small datasets.
- Efficiency: training from scratch needs a lot of data and compute, while fine-tuning starts from a model that already knows a lot, so it needs less data and time.
- Better performance: models fine-tuned on specific tasks often outperform models trained from scratch on those tasks.

### 5. Model versions

- Across versions the underlying architecture may stay similar, but the scale, training data, or certain parameters change.
- Each new version aims to fix weaknesses of the previous one, handle a broader range of tasks, or reduce biases and errors.
- The unit's examples: Version 1 (GPT-1, BERT-base) is the first draft; Version 2 (GPT-2) is often bigger with more parameters and more diverse data; Version 3 (listed as GPT-4) is much larger and more capable but needs more resources.
- Fine-tuned versions are specialized for specific tasks after the main versions are released.
- Other iterations: BERT has variations such as RoBERTa and DistilBERT. Claude has variations such as Haiku, Sonnet, and Opus, which optimize different levels of performance, capabilities, and reasoning.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Large language model (LLM) | An advanced computer model trained on vast amounts of text to understand and generate humanlike text. |
| Token | A unit of text, such as a word or character, that an LLM predicts one at a time. |
| Parameters | The factors a model learns during training, which build its understanding of language. LLMs typically have billions of them. |
| Training | The process of teaching a model language by repeatedly predicting the next word, checking against the real text, and improving. |
| Fine-tuning | Further training a pre-trained model on a smaller, more specific dataset to specialize it. |
| Transfer learning | Applying the general knowledge a pre-trained model has learned to specific tasks with relatively small datasets. |
| GPT | Generative pre-trained transformer, a family of OpenAI models such as GPT-3 and GPT-4. |
| Model version | A release of a model that keeps a similar architecture but may change in scale, training data, or parameters to improve on the previous one. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can define an LLM and explain that it predicts one token at a time.
- [ ] I can explain what parameters are and why more parameters improve humanlike text generation.
- [ ] I can name the challenges of large models: compute, environmental impact, and potential biases.
- [ ] I can describe the training steps in the robot analogy.
- [ ] I can define fine-tuning and list its three benefits: transfer learning, efficiency, and better performance.
- [ ] I can explain what changes between model versions and give examples such as BERT variants and Claude's Haiku, Sonnet, and Opus.
- [ ] I remember that LLMs are tools, not infallible sources of truth.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What are the variables that the model learns during its training process?

- [ ] A. Versions
- [ ] B. Placeholders
- [ ] C. Books
- [x] **D. Parameters** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Parameters are the factors a model learns during training, and they build its understanding of language. Versions are releases of a model, and books are just part of the training data. Placeholders are not a concept in this unit.

### Question 2

Which is a benefit of increasing parameters used in large language models?

- [ ] A. To reduce the computing resources required for training the model
- [x] **B. To improve the model’s ability to generate human-like text** ✅
- [ ] C. To allow less complexity in the model
- [ ] D. To increase biases and errors in the model

**Answer:** B

> [!TIP]
>
> **Why:** More parameters give the model more capacity to capture intricate patterns, which improves its ability to produce humanlike text. More parameters actually need more compute and add complexity. Increased bias is a challenge, not a benefit.

### Question 3

At their core, how do LLMs generate text?

- [ ] A. By looking up complete answers stored in a database of books
- [x] **B. By predicting one token at a time, building a sequence** ✅
- [ ] C. By translating text into another language first
- [ ] D. By asking a human to confirm each word

**Answer:** B

> [!TIP]
>
> **Why:** LLMs predict the next token, then the next, and so on. They do not store whole books like a library.

### Question 4

What is fine-tuning?

- [ ] A. Training a model from scratch on the largest possible dataset
- [x] **B. Further training a pre-trained model on a smaller, more specific dataset** ✅
- [ ] C. Deleting parameters to make a model smaller
- [ ] D. Testing a model on unseen sentences

**Answer:** B

> [!TIP]
>
> **Why:** Fine-tuning takes a pre-trained model and trains it further on a smaller, more specific dataset, like the Italian cookbook for the cooking robot.

### Question 5

Which are reasons fine-tuning is important? Select all that apply.

- [x] **A. Transfer learning of general knowledge to specific tasks** ✅
- [x] **B. Efficiency, since less data and time are needed than training from scratch** ✅
- [x] **C. Better performance on specific tasks than models trained from scratch** ✅
- [ ] D. It removes the need for any pre-training

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit lists transfer learning, efficiency, and better performance. Fine-tuning starts from a pre-trained model, so it does not remove the need for pre-training.

### Question 6

Why does the training process occasionally test the model with sentences it hasn't seen before?

- [x] **A. To see whether it is really learning or just memorizing** ✅
- [ ] B. To increase its parameter count
- [ ] C. To reduce its size
- [ ] D. To teach it a new language

**Answer:** A

> [!TIP]
>
> **Why:** Unseen sentences reveal whether the model generalizes or has only memorized the training text.

### Question 7

Which statement about LLMs is accurate?

- [ ] A. They truly understand text exactly like humans do
- [ ] B. They are infallible sources of truth
- [x] **C. They are tools with limitations, and their size brings challenges such as compute needs, environmental impact, and potential biases** ✅
- [ ] D. They contain complete copies of the books they were trained on

**Answer:** C

> [!TIP]
>
> **Why:** The unit says users should treat LLMs as tools, not infallible sources of truth. They do not understand like people and do not store books like a library.

### Question 8

What typically changes between versions of an LLM?

- [ ] A. Only the name of the model
- [x] **B. The scale, training data, or certain parameters, aiming to improve weaknesses or reduce biases and errors** ✅
- [ ] C. The model stops using parameters
- [ ] D. The model can no longer be fine-tuned

**Answer:** B

> [!TIP]
>
> **Why:** The architecture may stay similar while scale, training data, or parameters change, in order to improve on the previous version.

### Question 9

Which are examples of model variations mentioned in the unit? Select all that apply.

- [x] **A. RoBERTa and DistilBERT as BERT variations** ✅
- [x] **B. Haiku, Sonnet, and Opus as Claude variations** ✅
- [x] **C. GPT-3 with around 175 billion parameters** ✅
- [ ] D. Italian cookbook as a Claude variation

**Answer:** A, B, C

> [!TIP]
>
> **Why:** BERT has RoBERTa and DistilBERT, Claude has Haiku, Sonnet, and Opus, and GPT-3 is cited with around 175 billion parameters. The Italian cookbook is just the fine-tuning analogy.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | B |
| 3 | B |
| 4 | B |
| 5 | A, B, C |
| 6 | A |
| 7 | C |
| 8 | B |
| 9 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Learn the Basics of Large Language Models](https://trailhead.salesforce.com/content/learn/modules/large-language-models/learn-the-basics-of-large-language-models)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Large Language Models**](../README.md) · [↪️ Next **2️⃣ Learn How Salesforce Uses Large Language Models**](../02-learn-how-salesforce-uses-large-language-models/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
