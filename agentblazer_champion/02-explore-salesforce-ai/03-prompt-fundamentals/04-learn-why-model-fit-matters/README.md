# Learn Why Model Fit Matters

> [!NOTE]
>
> Section 4 of 5 · Module [Prompt Fundamentals](https://trailhead.salesforce.com/content/learn/modules/prompt-fundamentals) · original page: [Learn Why Model Fit Matters](https://trailhead.salesforce.com/content/learn/modules/prompt-fundamentals/learn-why-model-fit-matters)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains why choosing the right model in Prompt Builder is a data-driven decision. The newest or most powerful model is not automatically the best one. What counts is how well a model performs on your specific task. The unit covers four model selection principles, a translation example in which an older model beat a newer one, task-by-task testing guidelines, and a six-step testing methodology. The aim is to base model choice on measured results, not on assumptions, reputation or release date.

---
---

[↩️ Back to **Prompt Fundamentals**](../README.md) · [⬅️ Previous **3️⃣ Explore Prompt Design Patterns**](../03-explore-prompt-design-patterns/README.md) · [↪️ Next **5️⃣ Test and Improve Prompts**](../05-test-and-improve-prompts/README.md)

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

### 1. Why model fit matters

- In Prompt Builder you can choose which model powers your prompt, so you have to decide which one to use.
- The newest or most powerful model isn't always right for your task. What matters is how well a model performs on your specific use case, so you need to test and verify.
- Analogy: a convection oven is great for roasting but can dry out a delicate sponge cake. The right tool depends on what you're making, and testing is the only way to know for sure.

### 2. Four model selection principles

- Principle 1, Task specificity: different models excel at different tasks. A model great at summarization might not be best for creative writing, so test your specific use case.
- Principle 2, Performance, not release date: newer doesn't mean better. Measure actual results on your task.
- Principle 3, Cost vs. accuracy trade-off: more powerful models often cost more. A faster, cheaper model sometimes gives good-enough results, so test to find your balance.
- Principle 4, Consistency and reliability: production use needs consistent results. Test a model multiple times to confirm it reliably produces the quality you need.

### 3. Translation comparison example

- Task: translate customer support conversations from English to Spanish for Spanish-speaking team members.
- Model A (older, widely used) scored 95% accuracy on 100 test translations. Model B (newer release) scored 87% on the same 100.
- Model A outperformed Model B by 8 percentage points. The team chose Model A because it delivered superior results for their specific need, not because it was newer.

### 4. Model selection guidelines by task type

- Text summarization: test multiple models and measure the accuracy of key points retained.
- Customer email generation: test for tone consistency and personalization accuracy.
- Data extraction: test precision (correct answers) vs. recall (all answers found).
- Content rewriting: test for style consistency and instruction adherence.
- Multi-language tasks: always test language-specific models. Don't assume general models work equally well in every language.

### 5. Testing methodology

- 1. Define success criteria: what does good look like? Identify 2 to 3 measurable criteria.
- 2. Create test data: prepare 10 to 20 representative examples that match real-world usage.
- 3. Test each model: run your prompt against each candidate model using the test data.
- 4. Measure results: score each output against your success criteria.
- 5. Analyze the data: which model won on your criteria, and was the difference significant?
- 6. Choose based on data: pick the model that performed best on your actual use case, not on reputation or release date.
- Summary: define what good looks like, test with real data, and let the results guide your decision.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Model fit | How well a model performs on your specific task and use case. |
| Task specificity | The principle that different models excel at different tasks, so you test your own use case. |
| Cost vs. accuracy trade-off | More powerful models often cost more, and a cheaper, faster model may give good-enough results. Test to find the balance. |
| Precision | In data extraction, how many of the returned answers are correct. |
| Recall | In data extraction, whether all the answers that should be found were found. |
| Success criteria | 2 to 3 measurable definitions of what good output looks like for your task. |
| Test data | 10 to 20 representative examples that match real-world usage. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain why the newest or most powerful model isn't always the best choice.
- [ ] I can name and describe the four model selection principles.
- [ ] I can recount the translation example: Model A 95% vs. Model B 87% on 100 translations.
- [ ] I can match each task type to what should be tested.
- [ ] I can list the six steps of the testing methodology.
- [ ] I remember the numbers: 2 to 3 success criteria and 10 to 20 test examples.
- [ ] I can explain precision vs. recall.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the most important factor when selecting an AI model for your use case?

- [ ] A. The release date of the model
- [ ] B. The number of parameters in the model
- [ ] C. The popularity of the model
- [x] **D. How well it performs on your specific task** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Model fit depends on measured performance on your own task. Release date, size and popularity don't guarantee good results for your use case.

### Question 2

According to the cost vs. accuracy trade-off principle, what should you consider when choosing your model?

- [ ] A. Always choose the most expensive model
- [x] **B. Test to find the balance between cost and quality for your needs** ✅
- [ ] C. Always choose the cheapest model
- [ ] D. Avoid testing to save time and resources

**Answer:** B

> [!TIP]
>
> **Why:** The principle says more powerful models often cost more, but a cheaper model can be good enough. Only testing shows the right balance. Always picking the most expensive or the cheapest model, or skipping tests, ignores this.

### Question 3

In the translation example, what were the results for Model A (older) and Model B (newer)?

- [ ] A. A 87%, B 95%
- [x] **B. A 95%, B 87%** ✅
- [ ] C. Both 95%
- [ ] D. A 90%, B 90%

**Answer:** B

> [!TIP]
>
> **Why:** Model A scored 95% and Model B scored 87% on 100 test translations, so the older model won by 8 percentage points.

### Question 4

Which principle is shown by the older Model A beating the newer Model B?

- [x] **A. Performance, not release date** ✅
- [ ] B. Always choose the cheapest model
- [ ] C. Newer models are always more accurate
- [ ] D. Consistency requires a single test

**Answer:** A

> [!TIP]
>
> **Why:** The example shows that newer doesn't mean better. Measured performance should drive the choice.

### Question 5

How many representative examples does the testing methodology recommend for test data?

- [ ] A. 1 to 2
- [x] **B. 10 to 20** ✅
- [ ] C. 100 to 200
- [ ] D. 1,000 or more

**Answer:** B

> [!TIP]
>
> **Why:** The methodology recommends 10 to 20 representative examples that match real-world usage.

### Question 6

How many measurable success criteria should you identify?

- [ ] A. 1
- [x] **B. 2 to 3** ✅
- [ ] C. 10 to 12
- [ ] D. None, since judging quality is subjective

**Answer:** B

> [!TIP]
>
> **Why:** The first step of the methodology is to define 2 to 3 measurable criteria for what good looks like.

### Question 7

For a data extraction task, what should you test?

- [ ] A. Tone consistency
- [x] **B. Precision vs. recall** ✅
- [ ] C. Style consistency
- [ ] D. Language-specific models

**Answer:** B

> [!TIP]
>
> **Why:** Data extraction is evaluated by precision (correct answers) vs. recall (all answers found). Tone applies to email generation, and style applies to rewriting.

### Question 8

Which principle tells you to run a model multiple times before production use?

- [ ] A. Task specificity
- [ ] B. Performance, not release date
- [ ] C. Cost vs. accuracy trade-off
- [x] **D. Consistency and reliability** ✅

**Answer:** D

> [!TIP]
>
> **Why:** For production you need consistent results, so you test a model several times to confirm it reliably produces the quality you need.

### Question 9

Which are steps in the testing methodology? Select all that apply.

- [x] **A. Define success criteria** ✅
- [ ] B. Choose the model with the best reputation
- [x] **C. Measure results against criteria** ✅
- [x] **D. Create representative test data** ✅

**Answer:** A, C, D

> [!TIP]
>
> **Why:** The steps are to define criteria, create test data, test each model, measure, analyze and choose based on data. Choosing on reputation is explicitly discouraged.

### Question 10

For multi-language tasks, what is the recommended approach?

- [ ] A. Assume general models work equally well in all languages
- [x] **B. Always test language-specific models** ✅
- [ ] C. Use the newest model
- [ ] D. Skip testing if the model is popular

**Answer:** B

> [!TIP]
>
> **Why:** The guidance is to always test language-specific models and not assume general models perform equally across languages.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | B |
| 3 | B |
| 4 | A |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | D |
| 9 | A, C, D |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Learn Why Model Fit Matters](https://trailhead.salesforce.com/content/learn/modules/prompt-fundamentals/learn-why-model-fit-matters)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Prompt Fundamentals**](../README.md) · [⬅️ Previous **3️⃣ Explore Prompt Design Patterns**](../03-explore-prompt-design-patterns/README.md) · [↪️ Next **5️⃣ Test and Improve Prompts**](../05-test-and-improve-prompts/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
