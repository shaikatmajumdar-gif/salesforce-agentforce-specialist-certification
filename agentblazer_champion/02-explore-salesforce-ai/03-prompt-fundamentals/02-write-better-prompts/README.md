# Write Better Prompts

> [!NOTE]
>
> Section 2 of 5 · Module [Prompt Fundamentals](https://trailhead.salesforce.com/content/learn/modules/prompt-fundamentals) · original page: [Write Better Prompts](https://trailhead.salesforce.com/content/learn/modules/prompt-fundamentals/write-better-prompts)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit teaches you how to write prompts that give consistent, reliable results. You learn how to fence off input data with triple quotes (""") so the model treats it as data and not as extra instructions. You also learn five best practices: be specific, use the reference-once principle, use consistent formatting, test and iterate, and document your prompts. A complete example for Tranquil Trails Resort shows a well-structured prompt with Role, Context, Task, Instructions, Format, Constraints and a data block. The main point is that a well-structured prompt produces a repeatable output, which is what makes prompts useful in business.

---
---

[↩️ Back to **Prompt Fundamentals**](../README.md) · [⬅️ Previous **1️⃣ Get Started with Prompts**](../01-get-started-with-prompts/README.md) · [↪️ Next **3️⃣ Explore Prompt Design Patterns**](../03-explore-prompt-design-patterns/README.md)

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

### 1. Organizing complex prompts with triple quotes

- When a prompt mixes instructions with information, the model can treat that information as extra instructions.
- Triple quotes (""") act as a fence around data. Everything outside the fence is what you want the model to do. Everything inside is the information to work with.
- Triple quotes are different from regular quotation marks. Regular quotes mark spoken words. Triple quotes mark a block of input data, such as a case record, an email thread or merge field values.
- Triple quotes don't quote the customer. They tell the model that the block is data to use, not instructions to follow.
- Fencing the data keeps a customer's words from being treated as extra commands. It also makes the prompt easier to scan and update.
- In the refund example, the 'before' prompt mixes the customer's words with instructions. The 'after' prompt separates them into a role, a Task, an Instructions list and a Case Details block fenced in triple quotes.

### 2. Five best practices for better prompts

- Be specific. Instead of 'Write a good email', say 'Write a professional email apologizing for a 3-week refund delay, explaining the refund process, and promising resolution within 5 business days.'
- Use the reference-once principle. Repeating the same data in a single prompt can lead to unexpected or inconsistent results. This matters most in Prompt Builder, where multiple merge fields may reference overlapping data.
- Use consistent formatting. Format prompts the same way every time so they are easier to reuse and update.
- Test and iterate. Always test with real data. If the output isn't what you expected, refine the prompt and try again.
- Document your prompts. Keep notes on what works and what doesn't so you build better prompts faster.

### 3. Real-world example: Tranquil Trails Resort

- The prompt is organized into labeled parts: Role (guest services manager), Context (luxury mountain resort known for hiking, spa services and farm-to-table dining), Task (a thank-you email after checkout), Instructions, Format and Constraints.
- Instructions include thanking the guest, mentioning specific activities, referencing something personal from their comment, including a special offer, keeping a warm tone and closing with an invitation to return.
- Format asks for a professional email with a subject line and body text only (no HTML).
- Constraints keep the email under 200 words and make it feel personal, not generic.
- The guest data (name, stay, room, activities, comment) sits inside triple quotes, separate from the instructions.
- A well-structured prompt produces a repeatable output, not just a better one.
- The next unit covers four design patterns for the most common prompting tasks.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Triple quotes (""") | A fence placed around input data in a prompt. It tells the model the block is data to use, not instructions to follow. |
| Reference-once principle | Avoid repeating the same data multiple times in a single prompt, because repetition can cause unexpected or inconsistent results. |
| Merge field | A placeholder in Prompt Builder that inserts record data into a prompt. Several merge fields may reference overlapping data. |
| Prompt Builder | The Salesforce tool for creating prompts that use merge fields to bring in data. |
| Consistent formatting | Structuring prompts the same way every time so they are easy to reuse and update. |
| Test and iterate | Test a prompt with real data and refine it until the output matches what you expect. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Refund email prompt fenced with triple quotes

```
You are a customer service representative.
Task: Write a response email to this customer
Instructions:
- Start with a sincere apology
- Explain our refund process
- Provide a specific timeline for resolution
- Keep the response under 100 words
- Use a professional but empathetic tone
Case Details:
"""
Case Number: 00012345
Issue: Refund delay
Wait time: 3 weeks
Customer message:
I've been waiting 3 weeks for my refund. I'm very frustrated.
"""
```

### Tranquil Trails structured prompt

```
Role: You are a guest services manager for Tranquil Trails Resort
Context: Tranquil Trails is a luxury mountain resort known for hiking, spa services, and farm-to-table dining. This guest has just completed their stay.
Task: Write a thank-you email to send after a guest checks out
Instructions:
- Thank them for their stay
- Mention specific activities they enjoyed
- Reference something personal from their comment
- Include a special offer for their next visit
- Keep a warm, personal tone
- Close with an invitation to return
Format:
- Professional email format
- Subject line included
- Body text only (no HTML)
Constraints:
- Keep the email under 200 words
- Make it feel personal, not generic
"""
Guest Details:
- Name: Sarah Martinez
- Stayed: 3 nights (March 10-13)
- Room: Mountain View Suite
- Activities: Spa treatments, guided hiking tour, farm-to-table dinner
- Comment: "Best vacation ever. Can't wait to come back!"
"""
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain why triple quotes separate instructions from data.
- [ ] I can tell triple quotes apart from regular quotation marks.
- [ ] I can name the five best practices.
- [ ] I can explain the reference-once principle and why it matters in Prompt Builder.
- [ ] I can name the parts of the Tranquil Trails prompt: Role, Context, Task, Instructions, Format, Constraints and data.
- [ ] I know a well-structured prompt gives repeatable output.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the primary purpose of using triple quotes (""") in a prompt?

- [x] **A. To clearly separate instructions from data** ✅
- [ ] B. To make the prompt look more professional
- [ ] C. To increase the word count of the prompt
- [ ] D. To indicate the end of the prompt

**Answer:** A

> [!TIP]
>
> **Why:** Triple quotes fence off input data so the model treats it as information to use, not as instructions. The other options describe effects that aren't the purpose.

### Question 2

According to the reference-once principle, what should you avoid doing in prompts?

- [ ] A. Using technical terminology
- [ ] B. Providing too much context
- [ ] C. Using bullet points in instructions
- [x] **D. Repeating the same data multiple times in a single prompt** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Repeating the same data in one prompt can cause unexpected or inconsistent results, especially with overlapping merge fields in Prompt Builder. Terminology, context and bullets are not what the principle addresses.

### Question 3

Which of these is NOT one of the five best practices in this unit?

- [ ] A. Be specific
- [ ] B. Test and iterate
- [x] **C. Use as many merge fields as possible** ✅
- [ ] D. Document your prompts

**Answer:** C

> [!TIP]
>
> **Why:** The five practices are: be specific, use the reference-once principle, use consistent formatting, test and iterate, and document your prompts. Adding many merge fields can cause overlapping data, which goes against reference-once.

### Question 4

Why can mixing customer text directly into instructions be a problem?

- [x] **A. The model may treat the customer text as extra instructions** ✅
- [ ] B. The model refuses to read quotation marks
- [ ] C. The prompt becomes too short
- [ ] D. Merge fields stop working

**Answer:** A

> [!TIP]
>
> **Why:** Without a fence, the model can treat information as additional commands. Triple quotes mark the text as data.

### Question 5

Which is the most specific version of a prompt request?

- [ ] A. Write a good email
- [ ] B. Write an email about a refund
- [x] **C. Write a professional email apologizing for a 3-week refund delay, explaining the refund process, and promising resolution within 5 business days** ✅
- [ ] D. Write a long email to the customer

**Answer:** C

> [!TIP]
>
> **Why:** It states the tone, purpose, content and timeline. The others are vague.

### Question 6

In the Tranquil Trails prompt, what is placed inside the triple quotes?

- [ ] A. The Role and Context
- [x] **B. The guest details** ✅
- [ ] C. The Constraints
- [ ] D. The Format requirements

**Answer:** B

> [!TIP]
>
> **Why:** The guest's name, stay, room, activities and comment are data, so they are fenced in triple quotes. Role, Context, Format and Constraints are instructions outside the fence.

### Question 7

Which practices help make prompts reusable and easier to update? (Select all that apply.)

- [x] **A. Use consistent formatting** ✅
- [x] **B. Document your prompts** ✅
- [ ] C. Change the structure every time
- [x] **D. Use triple quotes to separate data** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Consistent formatting, documentation and a fenced data block make prompts easy to scan, reuse and update. Changing the structure each time does the opposite.

### Question 8

What should you do if a prompt's output isn't what you expected?

- [ ] A. Accept it
- [x] **B. Refine the prompt and test again with real data** ✅
- [ ] C. Repeat the same data several times in the prompt
- [ ] D. Remove all instructions

**Answer:** B

> [!TIP]
>
> **Why:** Test and iterate: refine the prompt and try again. Repeating data breaks the reference-once principle.

### Question 9

How do triple quotes differ from regular quotation marks?

- [ ] A. Triple quotes mark spoken words; regular quotes mark data blocks
- [x] **B. Triple quotes mark a block of input data; regular quotes mark spoken words** ✅
- [ ] C. They are identical
- [ ] D. Triple quotes end the prompt

**Answer:** B

> [!TIP]
>
> **Why:** Regular quotes mark spoken words. Triple quotes mark a block of input data such as a case record, email thread or merge field values.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | D |
| 3 | C |
| 4 | A |
| 5 | C |
| 6 | B |
| 7 | A, B, D |
| 8 | B |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Write Better Prompts](https://trailhead.salesforce.com/content/learn/modules/prompt-fundamentals/write-better-prompts)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Prompt Fundamentals**](../README.md) · [⬅️ Previous **1️⃣ Get Started with Prompts**](../01-get-started-with-prompts/README.md) · [↪️ Next **3️⃣ Explore Prompt Design Patterns**](../03-explore-prompt-design-patterns/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
