# Get Started with Prompts

> [!NOTE]
>
> Section 1 of 5 · Module [Prompt Fundamentals](https://trailhead.salesforce.com/content/learn/modules/prompt-fundamentals) · original page: [Get Started with Prompts](https://trailhead.salesforce.com/content/learn/modules/prompt-fundamentals/get-started-with-prompts)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces prompts, the instructions you give an AI model to get a specific output. It explains why prompts matter in Salesforce, the six components of an effective prompt (role, context, task/goal, instructions, format, constraints), how a prompt's quality affects an AI model's response, and four common Salesforce use cases: case summarization, follow-up email generation, message rewriting, and information extraction. It ends by pointing to the next unit, which covers a five-step framework for writing prompts.

---
---

[↩️ Back to **Prompt Fundamentals**](../README.md) · [↪️ Next **2️⃣ Write Better Prompts**](../02-write-better-prompts/README.md)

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

### 1. What a prompt is

- A prompt is an instruction you give an AI model to get a specific output.
- The unit compares prompting to a recipe. You are the chef, the AI model is the kitchen, and the more precise your instructions, the better the result. You wouldn't just say 'Make something delicious'.
- Example prompts: 'Summarize this customer support case in 2 to 3 sentences.', 'Write a follow-up email to this customer.', 'Extract all action items from this message.'
- Prompts aren't only for technical users. Sales reps, service agents and administrators can all use them. You don't need to know how AI models work internally. You need to ask clearly.
- The clearer and more specific the prompt, the better the response.

### 2. The six components of an effective prompt

- An effective prompt has up to six components. Not every prompt needs all six.
- Role: who the AI should act as. Example: 'You are a customer service manager.'
- Context: background information the AI needs. Example: a support ticket from a frustrated customer who has waited 5 days.
- Task/Goal: what you want the AI to do. Example: write a follow-up email that addresses their concern.
- Instructions: how the AI should complete the task. Example: use a professional but empathetic tone and reference the customer's previous message.
- Format: how the output should be structured. Example: return as plain text, no formatting.
- Constraints: limits or rules to follow. Example: keep the email under 200 words.

### 3. How prompts work with AI models

- The model reads your instructions and generates output based on what it learned from its training data.
- A vague prompt gets a vague response.
- A detailed, specific prompt gets a more targeted response.
- A well-structured prompt that follows the six components gets the best results.
- Prompt quality, not length or technical jargon, drives response quality.

### 4. Prompts in Salesforce

- Case summarization: a prompt summarizes case details so reps can quickly understand what happened before responding, which helps when teams get hundreds of case updates daily.
- Follow-up email generation: a prompt generates professional, personalized emails based on case context, instead of writing each one manually.
- Message rewriting: a prompt rewrites customer messages for different audiences, such as formal for executives or conversational for community forums.
- Information extraction: a prompt pulls key information such as action items, deadlines or customer concerns from unstructured text like long support conversations.
- The next unit teaches a five-step framework for writing prompts well.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Prompt | An instruction you give an AI model to get a specific output. |
| Role | The prompt component that says who the AI should act as. |
| Context | Background information the AI needs to understand the situation. |
| Task/Goal | What you want the AI to do. |
| Instructions | How the AI should complete the task, such as tone or what to reference. |
| Format | How the output should be structured, such as plain text. |
| Constraints | Limits or rules the AI must follow, such as a word limit. |
| Information extraction | Using a prompt to pull key details such as action items or deadlines from unstructured text. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Prompt using all six components

```text
Role: You are a customer service manager
Context: This is a support ticket from a frustrated customer who has been waiting 5 days for a response
Task: Write a follow-up email that addresses their concern and offers a solution
Instructions: Use a professional but empathetic tone. Reference the customer's previous message.
Format: Return as plain text
Constraints: Keep the email under 200 words
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can define a prompt and explain the recipe analogy.
- [ ] I can name and give an example of all six components: Role, Context, Task/Goal, Instructions, Format, Constraints.
- [ ] I know that not every prompt needs all six components.
- [ ] I can explain why clear, specific prompts give better responses than vague ones.
- [ ] I can describe the four Salesforce use cases: case summarization, follow-up email generation, message rewriting and information extraction.
- [ ] I know the next unit covers a five-step framework for writing prompts.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How does the quality of your prompt affect the AI model's response?

- [ ] A. It doesn't; the model's size determines quality.
- [x] **B. A clearer, more specific prompt produces a better response.** ✅
- [ ] C. A longer prompt always produces a more accurate response.
- [ ] D. Using more technical language always produces a better response.

**Answer:** B

> [!TIP]
>
> **Why:** The unit says the clearer and more specific the prompt, the better the response. Length and technical language don't guarantee quality ('always' is wrong), and prompt quality does matter.

### Question 2

Which of the following is one of the six core components of an effective prompt?

- [ ] A. Budget
- [ ] B. Timeline
- [x] **C. Role** ✅
- [ ] D. Approval

**Answer:** C

> [!TIP]
>
> **Why:** The six components are Role, Context, Task/Goal, Instructions, Format and Constraints. Budget, timeline and approval are not among them.

### Question 3

Which component tells the AI who it should act as?

- [x] **A. Role** ✅
- [ ] B. Context
- [ ] C. Format
- [ ] D. Constraints

**Answer:** A

> [!TIP]
>
> **Why:** Role defines the persona, for example 'You are a customer service manager.' Context is background, Format is output structure, and Constraints are limits.

### Question 4

'Keep the email under 200 words' is an example of which component?

- [ ] A. Role
- [x] **B. Constraints** ✅
- [ ] C. Context
- [ ] D. Task/Goal

**Answer:** B

> [!TIP]
>
> **Why:** A word limit is a limit or rule to follow, which is a constraint.

### Question 5

Which statements about the six components are true?

- [ ] A. Every prompt must include all six.
- [x] **B. Not every prompt needs all six.** ✅
- [x] **C. A well-structured prompt following the components gets the best results.** ✅
- [ ] D. Only administrators can write prompts.

**Answer:** B, C

> [!TIP]
>
> **Why:** A prompt has up to six components, and not all are required. Following them gives the best results. Anyone in Salesforce can use prompts, so the other two statements are false.

### Question 6

What does a vague prompt typically produce?

- [ ] A. A highly targeted response
- [x] **B. A vague response** ✅
- [ ] C. An error
- [ ] D. A shorter response that is always accurate

**Answer:** B

> [!TIP]
>
> **Why:** The unit states that a vague prompt gets a vague response, while specific prompts get more targeted responses.

### Question 7

A prompt that pulls action items, deadlines, or customer concerns from long support conversations is an example of which use case?

- [ ] A. Case summarization
- [ ] B. Message rewriting
- [x] **C. Information extraction** ✅
- [ ] D. Follow-up email generation

**Answer:** C

> [!TIP]
>
> **Why:** Pulling key information from unstructured text is information extraction.

### Question 8

Which use case rewrites a customer message to be formal for executives or conversational for community forums?

- [x] **A. Message rewriting** ✅
- [ ] B. Case summarization
- [ ] C. Information extraction
- [ ] D. Follow-up email generation

**Answer:** A

> [!TIP]
>
> **Why:** Message rewriting adapts a message for different audiences.

### Question 9

'This is a support ticket from a frustrated customer who has been waiting 5 days' is which component?

- [ ] A. Instructions
- [ ] B. Format
- [x] **C. Context** ✅
- [ ] D. Role

**Answer:** C

> [!TIP]
>
> **Why:** It supplies background information the AI needs, which is context.

### Question 10

On what does an AI model base the output it generates from your prompt?

- [x] **A. Your instructions and what it learned from its training data** ✅
- [ ] B. Only the length of the prompt
- [ ] C. Only the user's job title
- [ ] D. Random selection

**Answer:** A

> [!TIP]
>
> **Why:** The model reads your instructions and generates output based on what it has learned from its training data.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | A |
| 4 | B |
| 5 | B, C |
| 6 | B |
| 7 | C |
| 8 | A |
| 9 | C |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get Started with Prompts](https://trailhead.salesforce.com/content/learn/modules/prompt-fundamentals/get-started-with-prompts)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Prompt Fundamentals**](../README.md) · [↪️ Next **2️⃣ Write Better Prompts**](../02-write-better-prompts/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
