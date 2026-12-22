# Test and Improve Prompts

> [!NOTE]
>
> Section 5 of 5 · Module [Prompt Fundamentals](https://trailhead.salesforce.com/content/learn/modules/prompt-fundamentals) · original page: [Test and Improve Prompts](https://trailhead.salesforce.com/content/learn/modules/prompt-fundamentals/test-and-improve-prompts)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit teaches you how to test and improve prompts in Salesforce Prompt Builder. You rarely get a prompt right on the first try, so you follow a repeatable seven-step iteration cycle: write, test, evaluate, identify issues, refine, re-test and deploy. The unit walks through an email example that improves over three versions. It covers Salesforce field-size limits that affect prompt design. It explains how to monitor prompts after go-live, how to fix five common prompt problems, and what to check before deploying to production. Deployment is the starting line for continuous improvement, not the finish line.

---
---

[↩️ Back to **Prompt Fundamentals**](../README.md) · [⬅️ Previous **4️⃣ Learn Why Model Fit Matters**](../04-learn-why-model-fit-matters/README.md)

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

### 1. The Seven-Step Iteration Cycle

- Prompt iteration is like refining a recipe. You rarely nail it on the first attempt, and that is expected.
- Step 1, Write: create your initial prompt using the six components.
- Step 2, Test: run it with sample data and real scenarios.
- Step 3, Evaluate: measure the results against your success criteria.
- Step 4, Identify Issues: identify what worked and what didn't.
- Step 5, Refine: adjust your prompt based on what you learned.
- Step 6, Re-test: run the refined prompt with the same sample data, so you can compare like with like.
- Step 7, Deploy: once it works well, put it in production.
- Work through the steps in order, but loop back when needed. Iteration is not a sign that something went wrong.

### 2. Email Generation Example: From Initial to Final

- Version 1 gave only the customer name, issue and status (`Write a follow-up email to a customer`). The result was generic and impersonal.
- Version 2 named Sarah, listed items to include (apology, explanation, fix) and set the tone as professional and empathetic. The result was better but still missing details about the actual resolution.
- Version 3 used the full structure: Role (customer service manager), Context (2-year customer, $150 overcharge from a system error, full refund and $50 loyalty credit), Task, delimited data, Instructions, Tone, Format (email with subject line) and Constraints (body under 200 words).
- Final result: the email felt personal and specific, and showed genuine effort to repair the relationship.
- Lesson: each round of testing showed what was missing, and adding specific context and instructions fixed it.

### 3. Salesforce Platform Constraints

- The target field type affects how you design your prompt. A 500-word summary won't fit in a standard text field.
- Text Field: 255 characters. Use it for short responses, summaries and single-line outputs. It can't hold long-form content.
- Long Text Area: 131,072 characters (about 20,000 words). Use it for full emails, detailed descriptions and multi-paragraph content.
- Rich Text Area: 131,072 characters. It supports bold, italics, bullet points and numbered lists. Use it for formatted emails, guides and structured content.
- Deployment tip: design the prompt with the target field in mind. For a Text Field, your constraint should keep output under 255 characters.

### 4. Monitoring and Continuous Improvement

- Deployment is the starting line, not the finish line.
- Prompt Builder has built-in tools to preview prompts with real data inputs, track token usage, monitor response time, and compare results across different models or versions.
- Check early and often, like tasting a dish while you cook.
- Signals that a prompt needs attention: inconsistent outputs across similar inputs, generic responses that miss the point, truncated outputs, noticeably slow response times, and user feedback that the output isn't useful.
- If you notice issues, return to refine the prompt and repeat the cycle.

### 5. Common Prompt Problems and How to Fix Them

- Too vague (generic, unhelpful output): add more specifics to your Task and Instructions.
- Too long (slow or truncated responses): break it into smaller, focused prompts.
- Conflicting instructions (inconsistent outputs): review for contradictions and simplify.
- Wrong field type (output gets cut off): match your prompt output to your target field size.
- Repeating data (unexpected or inconsistent results): apply the reference-once principle.

### 6. Deployment Checklist

- Tested with at least 20 representative examples.
- Success criteria clearly defined and met.
- Model selected and tested, not assumed.
- Prompt follows the six-component structure.
- Field size constraints verified.
- Edge cases identified and handled.
- Documentation written for the prompt.
- Success metrics defined for monitoring.
- Plan in place for collecting user feedback.
- Monitoring and refinement schedule set.
- After deployment, make continuous improvement a regular part of your process. The best prompts evolve with real-world usage.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Iteration cycle | The repeatable seven-step process (write, test, evaluate, identify issues, refine, re-test, deploy) for improving a prompt. |
| Success criteria | The standard you measure prompt results against during evaluation and before deployment. |
| Text Field | A Salesforce field with a 255-character limit, suited to short outputs. |
| Long Text Area | A Salesforce field holding up to 131,072 characters (about 20,000 words), suited to full emails and multi-paragraph content. |
| Rich Text Area | A field with a 131,072-character limit that supports formatting such as bold, italics, bullets and numbered lists. |
| Reference-once principle | The fix for repeating data in a prompt: refer to each piece of data only once. |
| Edge cases | Unusual inputs that must be identified and handled before deployment. |
| Prompt Builder monitoring tools | Built-in tools to preview prompts with real data, track token usage, monitor response time, and compare models or versions. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Final email prompt (Version 3)

```
Role: You are a customer service manager
Context: Sarah is a 2-year customer who experienced a billing error. We discovered we overcharged her $150 due to a system error on her third billing cycle. We've issued a full refund and applied a $50 loyalty credit.
Task: Write a follow-up email thanking her for her patience and restoring confidence
"""
Customer: Sarah
Issue: Billing error ($150 overcharge)
Our action: Full refund issued, $50 loyalty credit applied
Customer's response so far: Frustrated but cooperative
"""
Instructions:
- Start with a sincere apology
- Explain the root cause (system error on our part, not her mistake)
- Confirm the refund and loyalty credit
- Thank her for giving us a chance to fix it
- Mention one way we're improving our billing system
- Include a discount code for her next purchase (15% off)
Tone: Warm, professional, genuinely apologetic
Format: Email with subject line
Constraints: Keep body under 200 words
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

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

## 📝 Quiz

### Question 1

What is the recommended fix when your prompt produces generic, unhelpful output?

- [ ] A. Switch to a newer AI model.
- [ ] B. Increase the character limit.
- [ ] C. Remove all constraints from the prompt.
- [x] **D. Add more specifics to your task and instructions.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** A vague prompt gives generic output, so you add specifics to the Task and Instructions. Switching models, raising limits or removing constraints doesn't give the model the detail it lacks.

### Question 2

In the seven-step iteration cycle, what should you do immediately after testing your prompt?

- [x] **A. Evaluate the results against your success criteria.** ✅
- [ ] B. Deploy it to production.
- [ ] C. Write a new prompt from scratch.
- [ ] D. Share it with stakeholders for approval.

**Answer:** A

> [!TIP]
>
> **Why:** The order is Write, Test, Evaluate, Identify Issues, Refine, Re-test, Deploy. Evaluation against success criteria comes right after testing. Deployment comes last.

### Question 3

Which step comes directly after Refine in the seven-step cycle?

- [ ] A. Evaluate
- [x] **B. Re-test** ✅
- [ ] C. Deploy
- [ ] D. Write

**Answer:** B

> [!TIP]
>
> **Why:** After refining you re-test the refined prompt with the same sample data. You deploy only once it is working well.

### Question 4

What is the character limit of a standard Text Field, and what does that imply for prompt design?

- [x] **A. 255 characters, so keep output short, under 255 characters** ✅
- [ ] B. 131,072 characters, so any output fits
- [ ] C. 255 words, so keep output to a paragraph
- [ ] D. 50 characters, so use one-word outputs

**Answer:** A

> [!TIP]
>
> **Why:** A Text Field holds 255 characters. If you deploy there, your prompt's constraint should keep output under 255 characters.

### Question 5

Which field types allow up to 131,072 characters?

- [ ] A. Text Field
- [x] **B. Long Text Area** ✅
- [x] **C. Rich Text Area** ✅
- [ ] D. None of them

**Answer:** B, C

> [!TIP]
>
> **Why:** Long Text Area and Rich Text Area both allow 131,072 characters (about 20,000 words). Text Field allows only 255.

### Question 6

You want to deploy a prompt that generates a formatted email with bullet points and bold text. Which target field is the best fit?

- [ ] A. Text Field
- [x] **B. Rich Text Area** ✅
- [ ] C. A field with a 255-character limit
- [ ] D. None, because formatting isn't supported

**Answer:** B

> [!TIP]
>
> **Why:** Rich Text Area supports bold, italics, bullet points and numbered lists, and it has plenty of space. Text Field is too small.

### Question 7

A prompt's output keeps getting cut off in the target field. Which is the likely problem and fix?

- [x] **A. Wrong field type; match prompt output to the target field size** ✅
- [ ] B. Conflicting instructions; add more instructions
- [ ] C. Too vague; add a longer role
- [ ] D. Repeating data; add the data again

**Answer:** A

> [!TIP]
>
> **Why:** Cut-off output is the symptom of a wrong field type. The fix is to match the prompt output to the target field size. Truncation can also come from a prompt that is too long, which you fix by splitting it into smaller, focused prompts.

### Question 8

Which are signals that a deployed prompt needs attention?

- [x] **A. Outputs that are inconsistent across similar inputs** ✅
- [x] **B. Noticeably slow response times** ✅
- [x] **C. User feedback that the output isn't useful** ✅
- [ ] D. Outputs that match your success criteria every time

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Inconsistency, slow responses, truncation, generic output and negative user feedback all signal a problem. Consistently meeting success criteria is the goal, not a problem.

### Question 9

A prompt gives inconsistent outputs because it says both 'be very brief' and 'explain in full detail'. What is the fix?

- [ ] A. Break it into smaller prompts only
- [x] **B. Review for contradictions and simplify** ✅
- [ ] C. Switch to a Rich Text Area
- [ ] D. Apply the reference-once principle

**Answer:** B

> [!TIP]
>
> **Why:** Conflicting instructions cause inconsistent output. You review for contradictions and simplify. Reference-once applies to repeating data.

### Question 10

According to the deployment checklist, how many representative examples should a prompt be tested with before deployment?

- [ ] A. At least 5
- [ ] B. At least 10
- [x] **C. At least 20** ✅
- [ ] D. At least 100

**Answer:** C

> [!TIP]
>
> **Why:** The checklist says to test with at least 20 representative examples.

### Question 11

In the email example, what did Version 3 add that moved it beyond Version 2's result of 'better, but still missing details about the actual resolution'?

- [ ] A. A shorter prompt with fewer details
- [x] **B. Full role, context with the specific resolution details, delimited data, instructions, format and constraints** ✅
- [ ] C. Only a different tone
- [ ] D. A switch to another model

**Answer:** B

> [!TIP]
>
> **Why:** Version 3 used the full structure and gave specifics about the $150 overcharge, the refund and the $50 credit. It also set format and word limit, which made the email personal and specific.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | A |
| 3 | B |
| 4 | A |
| 5 | B, C |
| 6 | B |
| 7 | A |
| 8 | A, B, C |
| 9 | B |
| 10 | C |
| 11 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Test and Improve Prompts](https://trailhead.salesforce.com/content/learn/modules/prompt-fundamentals/test-and-improve-prompts)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Prompt Fundamentals**](../README.md) · [⬅️ Previous **4️⃣ Learn Why Model Fit Matters**](../04-learn-why-model-fit-matters/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
