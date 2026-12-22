# Prompt Fundamentals

> [!NOTE]
>
> Study guide for the Trailhead module [Prompt Fundamentals](https://trailhead.salesforce.com/content/learn/modules/prompt-fundamentals) · 5 sections · 49 quiz questions · ~30 mins · +500 Points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Explore Salesforce AI**](../README.md) · [⬅️ Previous **2️⃣ Data + AI + CRM: Quick Look**](../02-data-ai-crm-quick-look/README.md) · [↪️ Next **4️⃣ Prompt Builder Basics**](../04-prompt-builder-basics/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Get Started with Prompts](01-get-started-with-prompts/README.md) · 10 questions
   - This unit introduces prompts, the instructions you give an AI model to get a specific output. It explains why prompts matter in Salesforce, the six components of an effective prompt (role, context, task/goal, instructions, format, constraints), how a prompt's quality affects an AI model's response, and four common Salesforce use cases: case summarization, follow-up email generation, message rewriting, and information extraction. It ends by pointing to the next unit, which covers a five-step framework for writing prompts.
2. [2️⃣ Write Better Prompts](02-write-better-prompts/README.md) · 9 questions
   - This unit teaches you how to write prompts that give consistent, reliable results. You learn how to fence off input data with triple quotes (""") so the model treats it as data and not as extra instructions. You also learn five best practices: be specific, use the reference-once principle, use consistent formatting, test and iterate, and document your prompts. A complete example for Tranquil Trails Resort shows a well-structured prompt with Role, Context, Task, Instructions, Format, Constraints and a data block. The main point is that a well-structured prompt produces a repeatable output, which is what makes prompts useful in business.
3. [3️⃣ Explore Prompt Design Patterns](03-explore-prompt-design-patterns/README.md) · 9 questions
   - This unit introduces prompt design patterns: reusable templates for a specific type of task, much like design patterns in software development. There are four core patterns: Summarization, Content Generation, Transformation and Extraction. The unit explains the purpose, when to use, example use cases and an example prompt for each. It closes with a drag-and-drop scenario challenge where you match a business scenario to the best pattern. Most business use cases are a variation of one of these four. The next unit covers choosing the right model to power a prompt.
4. [4️⃣ Learn Why Model Fit Matters](04-learn-why-model-fit-matters/README.md) · 10 questions
   - This unit explains why choosing the right model in Prompt Builder is a data-driven decision. The newest or most powerful model is not automatically the best one. What counts is how well a model performs on your specific task. The unit covers four model selection principles, a translation example in which an older model beat a newer one, task-by-task testing guidelines, and a six-step testing methodology. The aim is to base model choice on measured results, not on assumptions, reputation or release date.
5. [5️⃣ Test and Improve Prompts](05-test-and-improve-prompts/README.md) · 11 questions
   - This unit teaches you how to test and improve prompts in Salesforce Prompt Builder. You rarely get a prompt right on the first try, so you follow a repeatable seven-step iteration cycle: write, test, evaluate, identify issues, refine, re-test and deploy. The unit walks through an email example that improves over three versions. It covers Salesforce field-size limits that affect prompt design. It explains how to monitor prompts after go-live, how to fix five common prompt problems, and what to check before deploying to production. Deployment is the starting line for continuous improvement, not the finish line.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Get Started with Prompts

- [ ] I can define a prompt and explain the recipe analogy.
- [ ] I can name and give an example of all six components: Role, Context, Task/Goal, Instructions, Format, Constraints.
- [ ] I know that not every prompt needs all six components.
- [ ] I can explain why clear, specific prompts give better responses than vague ones.
- [ ] I can describe the four Salesforce use cases: case summarization, follow-up email generation, message rewriting and information extraction.
- [ ] I know the next unit covers a five-step framework for writing prompts.

### Write Better Prompts

- [ ] I can explain why triple quotes separate instructions from data.
- [ ] I can tell triple quotes apart from regular quotation marks.
- [ ] I can name the five best practices.
- [ ] I can explain the reference-once principle and why it matters in Prompt Builder.
- [ ] I can name the parts of the Tranquil Trails prompt: Role, Context, Task, Instructions, Format, Constraints and data.
- [ ] I know a well-structured prompt gives repeatable output.

### Explore Prompt Design Patterns

- [ ] I can name the four core prompt design patterns.
- [ ] I can define a prompt design pattern as a reusable template for a specific type of task.
- [ ] I can state the purpose and when to use each pattern.
- [ ] I can tell Summarization apart from Extraction.
- [ ] I can tell Transformation apart from Content Generation.
- [ ] I can recall at least two example use cases for each pattern.
- [ ] I can match a business scenario to the best pattern.
- [ ] I know the next unit covers choosing the right model to power a prompt.

### Learn Why Model Fit Matters

- [ ] I can explain why the newest or most powerful model isn't always the best choice.
- [ ] I can name and describe the four model selection principles.
- [ ] I can recount the translation example: Model A 95% vs. Model B 87% on 100 translations.
- [ ] I can match each task type to what should be tested.
- [ ] I can list the six steps of the testing methodology.
- [ ] I remember the numbers: 2 to 3 success criteria and 10 to 20 test examples.
- [ ] I can explain precision vs. recall.

### Test and Improve Prompts

- [ ] I can list the seven steps of the iteration cycle in order.
- [ ] I know that re-testing uses the same sample data.
- [ ] I can describe how the email prompt improved from Version 1 to Version 3.
- [ ] I know the limits: Text Field 255 characters; Long Text Area and Rich Text Area 131,072 characters.
- [ ] I know Rich Text Area supports formatting.
- [ ] I can name the monitoring tools in Prompt Builder.
- [ ] I can list the signals that a prompt needs attention.
- [ ] I can match each common problem (too vague, too long, conflicting instructions, wrong field type, repeating data) to its fix.
- [ ] I can recall the deployment checklist, including at least 20 test examples.
- [ ] I understand that deployment is the start of continuous improvement.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Prompt Fundamentals](https://trailhead.salesforce.com/content/learn/modules/prompt-fundamentals)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Explore Salesforce AI**](../README.md) · [⬅️ Previous **2️⃣ Data + AI + CRM: Quick Look**](../02-data-ai-crm-quick-look/README.md) · [↪️ Next **4️⃣ Prompt Builder Basics**](../04-prompt-builder-basics/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
