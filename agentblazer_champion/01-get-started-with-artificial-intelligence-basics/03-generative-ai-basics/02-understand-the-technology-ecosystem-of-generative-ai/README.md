# Understand the Technology Ecosystem of Generative AI

> [!NOTE]
>
> Section 2 of 2 · Module [Generative AI Basics](https://trailhead.salesforce.com/content/learn/modules/generative-ai-basics) · original page: [Understand the Technology Ecosystem of Generative AI](https://trailhead.salesforce.com/content/learn/modules/generative-ai-basics/understand-the-technology-ecosystem-of-generative-ai)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains why generative AI has improved so quickly, what the generative AI technology ecosystem looks like, and which concerns businesses should watch for. Three factors converged to supercharge generative AI: huge amounts of training data, better training through the transformer architecture, and large amounts of parallel computing power. Around these sits a fast-growing tech stack. Some companies specialize in one layer, such as foundational models. Others span several layers, for example by building their own proprietary LLM for their application. The unit closes with five common concerns: hallucinations, data security, plagiarism, spoofing and sustainability. Each has legal or ethical consequences, so businesses should monitor for harm when they use generative AI.

---
---

[↩️ Back to **Generative AI Basics**](../README.md) · [⬅️ Previous **1️⃣ Explore the Capabilities of Generative AI**](../01-explore-the-capabilities-of-generative-ai/README.md)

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

### 1. Three factors behind rapid generative AI progress

- Factor 1, data: the internet's billions of web pages give huge amounts of writing samples for training. Data is only useful if you can make use of it.
- Factor 2, better training and architecture: researchers design neural networks that use sophisticated math to train AI models. In 2017, Google researchers published a paper proposing the transformer architecture for training large language models.
- Factor 3, computing power: training AI models takes a lot of processing power. Processors that can do parallel computing have become much more powerful and abundant in recent years.
- Together, data, architecture and computing created the right conditions to train very capable large language models (LLMs). GPT is one of the biggest LLMs. It is a model that has already been trained and can be used to generate text-related content.

### 2. Transformers and parallel computing

- The transformer architecture can identify important relationships between words, no matter how far apart they are in a block of text. It keeps that connection even after processing lots of words.
- Historically, AI models needed a sequence of calculations run one after another. Transformers rely on many separate, concurrent calculations.
- Parallel computing means one processor does the first calculation while another does the second at the same time. This greatly reduces the time it takes to train a transformer.

### 3. The emerging generative AI ecosystem

- Hundreds of sites let you try generative AI hands-on. Each one is the tip of a technology iceberg, a tech stack that can come from many different sources.
- Some companies specialize in a single segment. For example, a company in the foundational model space may focus on training new and better-performing models to differentiate itself.
- Other companies build solutions that span multiple layers of the tech stack, such as creating their own proprietary LLM for their application.
- Demand for AI is unprecedented. Many businesses are only starting to understand what AI can do for them. This gives them opportunities to make their mark at several levels of the stack.

### 4. Concern: hallucinations

- Generative AI is a form of prediction, and predictions can be wrong. A hallucination is a prediction that diverges from an expected response grounded in facts.
- Causes include incomplete or biased training data, or a model that was not designed well.
- Always verify that AI-generated content is factually correct.

### 5. Concern: data security

- Businesses can share proprietary data at two points in the generative AI lifecycle: when fine-tuning a foundational model, and when using the model to process a request that contains sensitive data.
- Companies offering AI services must show that trust is paramount and that data is always protected.
- Salesforce uses the Einstein Trust Layer to protect customer and company data throughout AI interactions.

### 6. Concern: plagiarism

- LLMs and image-generation models are typically trained on publicly available data, so a model might replicate the phrasing or style of its training data.
- Businesses developing foundational models must add variation into generated content to prevent this.
- They may also need to edit their training data to remove samples at the request of content creators.

### 7. Concern: spoofing

- It is easier than ever to create a believable online profile or business website, complete with AI-generated images.
- Fake users and websites can interact very realistically with real users and with other fake users.
- This makes it hard for businesses to identify bot networks that promote their own bot content.

### 8. Concern: sustainability

- The computing power needed to train and run AI models is immense. It can lead to carbon emissions, water depletion and other environmental impacts. Bigger models have bigger carbon footprints.
- Salesforce's stated approach is to develop efficient AI models, lead with transparency, and decarbonize the power sector through renewable energy and modernized grid infrastructure.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Transformer | An AI architecture proposed in 2017 by Google researchers. It identifies important relationships between words however far apart they are in a text, and it relies on many concurrent calculations. |
| Parallel computing | Running many calculations at the same time on different processors. It greatly reduces the time needed to train a transformer. |
| Large language model (LLM) | A model trained on huge amounts of text data that can generate text-related content. GPT is one of the biggest. |
| Foundational model | A base model, such as an LLM, that can be fine-tuned. It is one layer of the generative AI tech stack. |
| Tech stack | The layers of technology that make a generative AI experience possible. Companies may specialize in one layer or span several. |
| Hallucination | A generative AI prediction that diverges from an expected response grounded in facts. |
| Plagiarism (in generative AI) | A model replicating the phrasing or style of the data it was trained on. |
| Spoofing | Using AI to create believable fake profiles or websites that interact realistically with real users. It makes bot networks hard to identify. |
| Einstein Trust Layer | The Salesforce mechanism that protects customer and company data throughout AI interactions. |
| Fine-tuning | Adapting a foundational model with additional data. It is one of the two points where businesses may share proprietary data. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Name the three factors behind rapid generative AI progress: data, architecture (transformers) and computing power.
- [ ] Explain what the 2017 transformer paper introduced and why it matters.
- [ ] Describe parallel computing and why it speeds up transformer training.
- [ ] Explain what a tech stack is and how companies specialize in a layer or span several.
- [ ] Define hallucination and why AI output must be verified.
- [ ] Name the two points where proprietary data may be shared, and the role of the Einstein Trust Layer.
- [ ] Distinguish plagiarism from spoofing.
- [ ] Summarize the sustainability concern and Salesforce's approach to it.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

New AI model architecture and availability of extensive training data are two factors in the rapid improvement of generative AI. What’s the third?

- [x] **A. Increased parallel computing power** ✅
- [ ] B. AI optimizing AI code
- [ ] C. Larger data storage capacity of servers
- [ ] D. Faster satellite data connections

**Answer:** A

> [!TIP]
>
> **Why:** The three factors are data, architecture and computing power. Transformers rely on concurrent calculations, so more powerful and abundant parallel processors made training large models practical. The other options are not named in the unit.

### Question 2

A generative AI response that looks plausible but is factually incorrect is what type of concern?

- [ ] A. Spoofing
- [ ] B. Plagiarism
- [x] **C. Hallucination** ✅
- [ ] D. Phishing

**Answer:** C

> [!TIP]
>
> **Why:** A hallucination is a prediction that diverges from an expected, fact-grounded response. Spoofing means fake profiles or sites. Plagiarism means replicating training data. Phishing is not one of the concerns covered in this unit.

### Question 3

Which architecture, proposed by Google researchers in 2017, was a game changer for training large language models?

- [x] **A. Transformer** ✅
- [ ] B. Perceptron
- [ ] C. Relational database
- [ ] D. Decision tree

**Answer:** A

> [!TIP]
>
> **Why:** The 2017 Google paper proposed the transformer. It can identify important relationships between words however far apart they are in the text.

### Question 4

Why does the transformer architecture reduce training time?

- [x] **A. It relies on many separate, concurrent calculations that can run in parallel** ✅
- [ ] B. It runs each calculation strictly one after the other
- [ ] C. It removes the need for training data
- [ ] D. It uses only a single processor

**Answer:** A

> [!TIP]
>
> **Why:** Older AI models required sequential calculations. Transformers use concurrent calculations, so different processors can work at the same time (parallel computing), which greatly cuts training time.

### Question 5

At which two points in the generative AI lifecycle can businesses share proprietary data?

- [x] **A. When fine-tuning a foundational model** ✅
- [x] **B. When using the model to process a request containing sensitive data** ✅
- [ ] C. When writing the transformer research paper
- [ ] D. When building the physical data center

**Answer:** A, B

> [!TIP]
>
> **Why:** The unit names fine-tuning a foundational model and using the model to process a request with sensitive data. These are the two points where data security is a concern.

### Question 6

Which Salesforce capability protects customer and company data throughout AI interactions?

- [x] **A. Einstein Trust Layer** ✅
- [ ] B. Parallel Layer
- [ ] C. Transformer Shield
- [ ] D. Hallucination Filter

**Answer:** A

> [!TIP]
>
> **Why:** Salesforce uses the Einstein Trust Layer to protect customer and company data. The other names are not Salesforce features described in this unit.

### Question 7

A model reproduces the phrasing of its training data. Which concern is this, and what can foundational model developers do about it?

- [x] **A. Plagiarism. They can add variation to generated content and remove training samples when creators request it.** ✅
- [ ] B. Spoofing. They can create more fake profiles.
- [ ] C. Sustainability. They can train bigger models.
- [ ] D. Hallucination. They can ignore it because predictions are always right.

**Answer:** A

> [!TIP]
>
> **Why:** Replicating the phrasing or style of training data is plagiarism. The mitigations are adding variation to generated content and editing training data to remove samples at creators' request.

### Question 8

Which concern involves AI-generated fake user profiles or websites that interact realistically with real users and make bot networks hard to identify?

- [x] **A. Spoofing** ✅
- [ ] B. Sustainability
- [ ] C. Plagiarism
- [ ] D. Data security

**Answer:** A

> [!TIP]
>
> **Why:** Spoofing is the use of believable AI-generated fake profiles or websites. It makes bot networks that promote their own bot content hard for businesses to identify.

### Question 9

Which statements about generative AI sustainability are correct?

- [x] **A. Training and running models needs immense computing power, which can mean carbon emissions and water depletion** ✅
- [x] **B. Bigger models have bigger carbon footprints** ✅
- [x] **C. Salesforce's approach includes efficient models, transparency and decarbonizing the power sector** ✅
- [ ] D. AI models have no environmental impact

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit says compute demands cause environmental impacts that grow with model size. Salesforce works on efficient models, transparency, and renewable energy and grid modernization. The claim of no impact is false.

### Question 10

Which statement best describes companies in the generative AI ecosystem?

- [x] **A. Some specialize in one layer, such as foundational models, while others span multiple layers, such as building their own proprietary LLM for their application** ✅
- [ ] B. All companies must build every layer of the stack
- [ ] C. Only one company can operate in the ecosystem
- [ ] D. Companies cannot differentiate on model performance

**Answer:** A

> [!TIP]
>
> **Why:** The unit says companies may focus on one segment, for example training better foundational models, or span multiple layers with their own proprietary LLM.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | C |
| 3 | A |
| 4 | A |
| 5 | A, B |
| 6 | A |
| 7 | A |
| 8 | A |
| 9 | A, B, C |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Understand the Technology Ecosystem of Generative AI](https://trailhead.salesforce.com/content/learn/modules/generative-ai-basics/understand-the-technology-ecosystem-of-generative-ai)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Generative AI Basics**](../README.md) · [⬅️ Previous **1️⃣ Explore the Capabilities of Generative AI**](../01-explore-the-capabilities-of-generative-ai/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
