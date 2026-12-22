# Explore Prompt Design Patterns

> [!NOTE]
>
> Section 3 of 5 · Module [Prompt Fundamentals](https://trailhead.salesforce.com/content/learn/modules/prompt-fundamentals) · original page: [Explore Prompt Design Patterns](https://trailhead.salesforce.com/content/learn/modules/prompt-fundamentals/explore-prompt-design-patterns)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces prompt design patterns: reusable templates for a specific type of task, much like design patterns in software development. There are four core patterns: Summarization, Content Generation, Transformation and Extraction. The unit explains the purpose, when to use, example use cases and an example prompt for each. It closes with a drag-and-drop scenario challenge where you match a business scenario to the best pattern. Most business use cases are a variation of one of these four. The next unit covers choosing the right model to power a prompt.

---
---

[↩️ Back to **Prompt Fundamentals**](../README.md) · [⬅️ Previous **2️⃣ Write Better Prompts**](../02-write-better-prompts/README.md) · [↪️ Next **4️⃣ Learn Why Model Fit Matters**](../04-learn-why-model-fit-matters/README.md)

---
---

## 📋 Table of Contents

- [🧠 Key Learnings](#-key-learnings)
- [📖 Glossary](#-glossary)
- [💻 Code Examples](#-code-examples)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [📝 Quiz](#-quiz)
- [🔑 Answer Key](#-answer-key)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🧠 Key Learnings

### 1. What a prompt design pattern is

- A prompt design pattern is a reusable template for a specific type of task. It solves common problems in predictable ways.
- The unit compares this to a baker's go-to techniques (layering, folding, proofing). Each technique suits a different job.
- The four core patterns are Summarization, Content Generation, Transformation and Extraction.
- Recipe analogy: Summarization condenses a recipe to key steps. Content generation creates a new recipe from ingredients on hand. Transformation adapts a recipe for a dietary restriction or different cuisine. Extraction pulls just the ingredient list from a recipe card.

### 2. Pattern 1: Summarization

- Purpose: condense a large amount of information into a shorter, digestible format.
- Use it when you have too much text and need the key points quickly.
- Use cases: summarize a long case history into 2 to 3 sentences, pull key findings from a research document, create a brief from a lengthy email thread, condense meeting notes into action items.
- Example prompt: summarize a customer support case in 2-3 sentences, including the problem, resolution and customer response, in clear, straightforward language.

### 3. Pattern 2: Content Generation

- Purpose: create new content from scratch based on provided parameters.
- Use it when you need to generate original content quickly.
- Use cases: generate follow-up emails automatically, create product descriptions, write social media posts, draft responses to common questions.
- Example prompt: write a follow-up email to a customer (John Smith, Advanced Analytics Suite, 14 days since purchase, Financial Services). It should be friendly and non-pushy, offer help getting started, include one key benefit and a getting-started link, stay under 150 words, and be formatted as an email with a subject line.

### 4. Pattern 3: Transformation

- Purpose: change existing content for a different audience, tone or purpose.
- Use it when you have content that needs to be adapted.
- Use cases: rewrite technical documentation for a general audience, change a formal tone to conversational, adapt content for different platforms (social media vs. blog), localize content for different regions.
- Example prompt: turn the error `NullPointerException in AuthenticationManager.validate() at line 247` into a user-friendly message. Remove jargon, explain what went wrong simply, suggest a next step and keep a helpful, not alarming tone.

### 5. Pattern 4: Extraction

- Purpose: pull specific information from unstructured text.
- Use it when you need to find particular data points in lots of text.
- Use cases: extract action items from meeting notes, pull customer contact information from emails, identify key requirements from a long proposal, list all mentioned deadlines from a document.
- Example prompt: extract action items and deadlines from a meeting transcript. List each item with the responsible person and deadline if mentioned, use bullet points, and write 'No deadline specified' when there is none.

### 6. Choosing the right pattern

- Ask what the task does to the content. Shorten it: Summarization. Create something new: Content Generation. Rework existing content for a new audience, tone or format: Transformation. Pick out specific data points: Extraction.
- Summarization and Extraction both start from existing text. Summarization gives a shorter overview of everything important. Extraction returns only specific items, such as names, dates or action items.
- Transformation and Content Generation differ in the starting point. Transformation adapts existing content, while Content Generation creates new content from parameters.
- Example prompts share a structure: a Task line, the input data in triple quotes, Instructions as a bullet list, and sometimes a Format line.
- The practice challenge is a drag-and-drop exercise. Each scenario has exactly one right pattern.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Prompt design pattern | A reusable template for a specific type of task that solves common prompting problems in predictable ways. |
| Summarization | Pattern that condenses a large amount of information into a shorter, digestible format. |
| Content Generation | Pattern that creates new content from scratch based on provided parameters. |
| Transformation | Pattern that changes existing content for a different audience, tone or purpose. |
| Extraction | Pattern that pulls specific information from unstructured text. |
| Unstructured text | Free-form text, such as emails, transcripts or documents, from which Extraction pulls out specific data points. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Summarization prompt

```
Task: Summarize this customer support case
"""
Case Details:
Customer complained about billing issue. We investigated and found an error in our system from their third billing cycle. The charge was $250 when it should have been $150. We've issued a refund and applied an additional $50 credit. Customer responded positively.
"""
Instructions:
- Provide a 2-3 sentence summary
- Include the problem, resolution, and customer response
- Use clear, straightforward language
- Focus on what matters most
```

### Content Generation prompt

```
Task: Generate a follow-up email to a customer who purchased but hasn't used the product yet
"""
Customer: John Smith
Product: Advanced Analytics Suite
Days since purchase: 14
Customer's industry: Financial Services
"""
Instructions:
- Write a friendly, non-pushy email
- Offer to help them get started
- Include one key benefit of the product
- Add a link to a getting-started guide
- Keep it under 150 words
Format: Email with subject line
```

### Transformation prompt

```
Task: Transform this technical error message into a user-friendly message
"""
Original error: "NullPointerException in AuthenticationManager.validate() at line 247"
"""
Instructions:
- Remove technical jargon
- Explain what went wrong in simple terms
- Suggest what the user should do next
- Keep a helpful, not alarming tone
- Make it something a non-technical person would understand
```

### Extraction prompt

```
Task: Extract all action items and deadlines from this meeting transcript
"""
Meeting Transcript:
Sarah mentioned we need to finalize the budget by March 30. John said he'd handle the vendor calls. We also discussed launching the new feature—target date is April 15. Maria will coordinate with design by March 22.
"""
Instructions:
- List each action item
- Include the responsible person if mentioned
- Include the deadline if mentioned
- Use a simple bullet-point format
- If no deadline is mentioned, note "No deadline specified"
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can name the four core prompt design patterns.
- [ ] I can define a prompt design pattern as a reusable template for a specific type of task.
- [ ] I can state the purpose and when to use each pattern.
- [ ] I can tell Summarization apart from Extraction.
- [ ] I can tell Transformation apart from Content Generation.
- [ ] I can recall at least two example use cases for each pattern.
- [ ] I can match a business scenario to the best pattern.
- [ ] I know the next unit covers choosing the right model to power a prompt.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which prompt design pattern would you use to condense a lengthy email thread into key points?

- [ ] A. Transformation
- [ ] B. Content Generation
- [x] **C. Summarization** ✅
- [ ] D. Extraction

**Answer:** C

> [!TIP]
>
> **Why:** Summarization condenses a large amount of information into a shorter, digestible format. Creating a brief from a lengthy email thread is a listed use case. Transformation changes tone or audience, Content Generation creates new content, and Extraction pulls out specific data points.

### Question 2

Your marketing team needs to create 10 different social media posts about a new product based on a single product description. Which pattern should you use?

- [ ] A. Extraction
- [ ] B. Transformation
- [x] **C. Content Generation** ✅
- [ ] D. Summarization

**Answer:** C

> [!TIP]
>
> **Why:** Writing new social media posts from provided parameters is Content Generation. Nothing is being shortened, pulled out or adapted from existing posts.

### Question 3

What is a prompt design pattern?

- [x] **A. A reusable template for a specific type of task** ✅
- [ ] B. A specific Salesforce model that must be selected
- [ ] C. A security setting for prompts
- [ ] D. A one-time prompt that can't be reused

**Answer:** A

> [!TIP]
>
> **Why:** A prompt design pattern is a reusable template that solves common problems in predictable ways, like software design patterns.

### Question 4

You need to pull every deadline mentioned in a long project proposal. Which pattern fits best?

- [x] **A. Extraction** ✅
- [ ] B. Summarization
- [ ] C. Content Generation
- [ ] D. Transformation

**Answer:** A

> [!TIP]
>
> **Why:** Extraction pulls specific information, such as deadlines, from unstructured text. Summarization would give a general shorter version instead of a precise list.

### Question 5

A support team wants to rewrite a technical error message so non-technical users understand it. Which pattern applies?

- [ ] A. Content Generation
- [x] **B. Transformation** ✅
- [ ] C. Extraction
- [ ] D. Summarization

**Answer:** B

> [!TIP]
>
> **Why:** Transformation changes existing content for a different audience, tone or purpose. The error message already exists and is being adapted.

### Question 6

Which are valid use cases of the Transformation pattern? Select all that apply.

- [x] **A. Changing a formal tone to conversational** ✅
- [x] **B. Localizing content for different regions** ✅
- [ ] C. Generating a new product description from scratch
- [x] **D. Adapting content from a blog to social media** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Tone changes, localization and platform adaptation all rework existing content. Creating a description from scratch is Content Generation.

### Question 7

Which instruction in the example Extraction prompt handles missing data?

- [ ] A. Use a simple bullet-point format
- [x] **B. Note "No deadline specified" if no deadline is mentioned** ✅
- [ ] C. Keep it under 150 words
- [ ] D. Include one key benefit

**Answer:** B

> [!TIP]
>
> **Why:** The extraction example tells the model to write "No deadline specified" when a deadline is absent. The other options come from other patterns' examples or are unrelated formatting.

### Question 8

You must turn a long case history into 2 to 3 sentences for a manager. Why is this Summarization rather than Extraction?

- [ ] A. It creates entirely new content from parameters
- [x] **B. It condenses the overall information rather than pulling specific data points** ✅
- [ ] C. It changes the tone of the text
- [ ] D. It localizes the text

**Answer:** B

> [!TIP]
>
> **Why:** Summarization shortens the whole body of information into key points. Extraction returns only particular data points, such as names or dates.

### Question 9

Which scenario is Content Generation?

- [x] **A. Drafting a follow-up email to a customer who hasn't used their purchase, from customer details** ✅
- [ ] B. Listing all contact details from an email
- [ ] C. Shortening meeting notes into action items
- [ ] D. Rewriting documentation for a general audience

**Answer:** A

> [!TIP]
>
> **Why:** Drafting a follow-up email from provided parameters creates new content, which is Content Generation. The other options extract, summarize or transform existing text.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | C |
| 3 | A |
| 4 | A |
| 5 | B |
| 6 | A, B, D |
| 7 | B |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Explore Prompt Design Patterns](https://trailhead.salesforce.com/content/learn/modules/prompt-fundamentals/explore-prompt-design-patterns)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Prompt Fundamentals**](../README.md) · [⬅️ Previous **2️⃣ Write Better Prompts**](../02-write-better-prompts/README.md) · [↪️ Next **4️⃣ Learn Why Model Fit Matters**](../04-learn-why-model-fit-matters/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
