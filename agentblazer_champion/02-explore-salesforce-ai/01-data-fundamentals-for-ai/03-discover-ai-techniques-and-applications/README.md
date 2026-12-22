# Discover AI Techniques and Applications

> [!NOTE]
>
> Section 3 of 4 · Module [Data Fundamentals for AI](https://trailhead.salesforce.com/content/learn/modules/data-fundamentals-for-ai) · original page: [Discover AI Techniques and Applications](https://trailhead.salesforce.com/content/learn/modules/data-fundamentals-for-ai/discover-ai-techniques-and-applications)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces the main AI technologies (machine learning, deep learning, natural language processing, large language models, computer vision and robotics) and the three types of machine learning. It explains how machine learning differs from traditional programming, why data quality matters, and the limits of ML (overfitting, underfitting, bias). It compares predictive AI with generative AI, including the limits of ChatGPT. It ends with the stages of the data lifecycle for AI. The main message is that AI is only as good as the data behind it.

---
---

[↩️ Back to **Data Fundamentals for AI**](../README.md) · [⬅️ Previous **2️⃣ Understand Data and Its Significance**](../02-understand-data-and-its-significance/README.md) · [↪️ Next **4️⃣ Know Data Ethics, Privacy, and Practical Implementation**](../04-know-data-ethics-privacy-and-practical-implementation/README.md)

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

### 1. Artificial Intelligence Technologies

- Artificial intelligence (AI) is the broad field of making machines learn and think like humans. Many technologies fall under it.
- Machine learning uses mathematical algorithms to get insights from data and make predictions.
- Deep learning uses neural networks to find associations between inputs and outputs. It becomes more effective and efficient as the amount of data grows.
- Natural language processing (NLP) lets machines take human language as input and act on it.
- Large language models (LLMs) are advanced computer models designed to understand and generate humanlike text.
- Computer vision lets machines interpret visual information.
- Robotics lets machines perform physical tasks.

### 2. Types of Machine Learning

- Supervised learning: the model learns from labeled data and finds patterns. It then predicts or classifies new, unseen data.
- Unsupervised learning: the model learns from unlabeled data. It finds similarities, groups similar data points and uncovers hidden patterns without predefined outputs.
- Reinforcement learning: an agent learns by trial and error. It takes actions to maximize rewards from an environment. It is often used in robotics, game playing and autonomous systems.
- AutoML and no-code AI tools automate building an entire ML pipeline with minimal human intervention. The unit names OneNine AI and Salesforce AI as examples.

### 3. The Role of Machine Learning

- Machine learning is a subset of AI. It uses statistical algorithms so computers can learn from data without being explicitly programmed.
- In traditional programming, the programmer must understand the problem and the solution and write the rules. In machine learning, the algorithm learns from the data and generates its own rules or model.
- Data is the fuel of ML. The quality and quantity of training data strongly affect accuracy. Data should be relevant, accurate, complete and unbiased.
- To ensure data quality, clean and preprocess the data. Remove noise (unwanted or meaningless information), missing values and outliers.

### 4. Limitations of Machine Learning

- Overfitting: the model is too complex and fits the training data too closely, so it generalizes poorly.
- Underfitting: the model is too simple and misses the underlying patterns in the data.
- Bias: the model is trained on data that is not representative of the real-world population.
- Other limits: data quality and quantity, lack of transparency in complex models, difficulty generalizing to new situations, challenges with missing data, and potentially biased predictions.

### 5. Predictive vs Generative AI

- Predictive AI uses ML algorithms to make predictions or decisions from data inputs. Examples are fraud detection, medical diagnosis and customer churn prediction.
- Generative AI creates new content, such as images, video, text, art, music or creative writing, based on a given input.
- The two are not mutually exclusive. For example, a chatbot can use predictive AI to understand the user's input and generative AI to produce a humanlike response.
- Predictive AI limits: depends on the quality and quantity of labeled data, may struggle outside the data it was trained on, and may need significant compute.
- Generative AI limits: can produce biased or inappropriate content, may struggle with context or coherence, and may not suit applications needing accuracy and precision.

### 6. Limitations of ChatGPT

- ChatGPT is a generative AI tool that uses large language models to generate humanlike responses to text. It trains on large amounts of text and learns to predict the next word from the previous words.
- It may generate biased or inappropriate responses that reflect its training data. For example, offensive training data can lead to offensive output.
- It may struggle to understand the context of user input or to produce coherent responses.
- It is only as good as its training data. Incomplete, biased or flawed data leads to inaccurate or unhelpful output.

### 7. Data Lifecycle for AI

- The data lifecycle covers the stages data goes through from collection to deletion. For AI it includes data collection, preprocessing, training, evaluation and deployment.
- It is iterative and ongoing. Models must be continuously updated and refined with new data and feedback.
- Stages listed in the unit: data collection (sensors, surveys, online sources), storage (securely), processing (extract insights and patterns), use (decisions, policy), sharing (with other organizations or individuals), retention (how long data is kept), and disposal (securely delete digital data or destroy physical media).
- The lifecycle helps make sure data is collected, stored and used responsibly and ethically.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Artificial intelligence | The broad field of making machines learn and think like humans. |
| Machine learning | A subset of AI that uses statistical algorithms to learn from data without being explicitly programmed. |
| Deep learning | ML that uses neural networks to find associations between inputs and outputs. It improves as data grows. |
| Natural language processing | Technology that lets machines take human language as input and act on it. |
| Large language model | An advanced computer model designed to understand and generate humanlike text. |
| Computer vision | Technology that lets machines interpret visual information. |
| Supervised learning | Learning from labeled data to predict or classify new data. |
| Unsupervised learning | Learning from unlabeled data to find patterns, groups and hidden structure. |
| Reinforcement learning | An agent learns by trial and error to maximize rewards from an environment. |
| Overfitting | A model that is too complex and fits training data too closely, so it generalizes poorly. |
| Underfitting | A model that is too simple and misses the underlying patterns in the data. |
| Bias | A result of training on data that doesn't represent the real-world population. |
| Predictive AI | AI that uses ML to make predictions or decisions from data. |
| Generative AI | AI that creates new content, such as text, images or video, from a given input. |
| Data lifecycle | The stages data goes through from collection to disposal. |
| Noise | Unwanted or meaningless information in data. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] List the AI technologies: ML, deep learning, NLP, LLMs, computer vision and robotics.
- [ ] Distinguish supervised, unsupervised and reinforcement learning.
- [ ] Explain how ML differs from traditional programming.
- [ ] Define overfitting, underfitting and bias.
- [ ] Compare predictive and generative AI, with examples of each.
- [ ] State the limitations of ChatGPT.
- [ ] Recall the seven data lifecycle stages in order.
- [ ] Explain why data quality (relevant, accurate, complete, unbiased) matters.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What’s the main difference between machine learning and traditional programming?

- [x] **A. Machine learning uses algorithms to learn from data and make predictions, while traditional programming follows a predefined set of rules.** ✅
- [ ] B. Machine learning requires less computational power compared to traditional programming.
- [ ] C. Machine learning and traditional programming are essentially the same, just different terminologies used in the field.
- [ ] D. Machine learning does not require any data, while traditional programming relies heavily on data.

**Answer:** A

> [!TIP]
>
> **Why:** In ML the algorithm learns from data and generates its own rules or model. In traditional programming the programmer writes the rules. The other options are wrong: ML does not need less compute, the two are not the same, and ML depends heavily on data.

### Question 2

True or false: ChatGPT is a generative AI tool capable of producing text that closely resembles human language.

- [x] **A. True** ✅
- [ ] B. False

**Answer:** A

> [!TIP]
>
> **Why:** ChatGPT uses large language models to generate humanlike responses to text inputs, so it is a generative AI tool.

### Question 3

Which type of machine learning learns from labeled data?

- [x] **A. Supervised learning** ✅
- [ ] B. Unsupervised learning
- [ ] C. Reinforcement learning
- [ ] D. Data disposal

**Answer:** A

> [!TIP]
>
> **Why:** Supervised learning uses labeled data. Unsupervised learning uses unlabeled data, and reinforcement learning uses rewards. Data disposal is a data lifecycle stage, not a learning type.

### Question 4

A model fits its training data too closely and performs poorly on new data. What is this called?

- [ ] A. Underfitting
- [x] **B. Overfitting** ✅
- [ ] C. Reinforcement
- [ ] D. Noise removal

**Answer:** B

> [!TIP]
>
> **Why:** Overfitting happens when a model is too complex and fits the training data too closely, which hurts generalization. Underfitting is the opposite: the model is too simple.

### Question 5

Which are examples of predictive AI use cases?

- [x] **A. Fraud detection** ✅
- [x] **B. Medical diagnosis** ✅
- [x] **C. Customer churn prediction** ✅
- [ ] D. Generating new music

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Fraud detection, medical diagnosis and customer churn prediction are predictive use cases. Creating new music is a generative AI use case.

### Question 6

Which are known limitations of ChatGPT?

- [x] **A. It may generate biased or inappropriate responses** ✅
- [x] **B. It may struggle with context or coherence** ✅
- [x] **C. It is only as good as its training data** ✅
- [ ] D. It never depends on training data

**Answer:** A, B, C

> [!TIP]
>
> **Why:** ChatGPT reflects biases and flaws in its training data and can struggle with context. It always depends on its training data, so the last option is false.

### Question 7

Which choice lists the data lifecycle stages from the unit?

- [x] **A. Collection, storage, processing, use, sharing, retention, disposal** ✅
- [ ] B. Collection, deletion, storage, hiding, use
- [ ] C. Training, testing, rewards, disposal
- [ ] D. Sharing, collection, programming, encryption

**Answer:** A

> [!TIP]
>
> **Why:** The unit lists seven stages: data collection, storage, processing, use, sharing, retention and disposal.

### Question 8

A chatbot uses AI to understand a user's input and then writes a humanlike reply. Which approach does this describe?

- [ ] A. Predictive AI only
- [ ] B. Generative AI only
- [x] **C. Both predictive and generative AI** ✅
- [ ] D. Neither

**Answer:** C

> [!TIP]
>
> **Why:** Predictive and generative AI are not mutually exclusive. Predictive AI can interpret the input, and generative AI can create the response.

### Question 9

Bias in a machine learning model occurs when:

- [ ] A. The model is too simple
- [x] **B. The model is trained on data not representative of the real-world population** ✅
- [ ] C. The model has too much data
- [ ] D. The model uses reinforcement learning

**Answer:** B

> [!TIP]
>
> **Why:** Bias comes from training data that isn't representative of the real-world population. Being too simple describes underfitting.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | A |
| 3 | A |
| 4 | B |
| 5 | A, B, C |
| 6 | A, B, C |
| 7 | A |
| 8 | C |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Discover AI Techniques and Applications](https://trailhead.salesforce.com/content/learn/modules/data-fundamentals-for-ai/discover-ai-techniques-and-applications)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data Fundamentals for AI**](../README.md) · [⬅️ Previous **2️⃣ Understand Data and Its Significance**](../02-understand-data-and-its-significance/README.md) · [↪️ Next **4️⃣ Know Data Ethics, Privacy, and Practical Implementation**](../04-know-data-ethics-privacy-and-practical-implementation/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
