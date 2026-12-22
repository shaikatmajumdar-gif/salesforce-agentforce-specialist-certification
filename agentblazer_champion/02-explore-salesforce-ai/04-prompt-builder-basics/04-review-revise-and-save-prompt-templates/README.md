# Review, Revise, and Save Prompt Templates

> [!NOTE]
>
> Section 4 of 4 · Module [Prompt Builder Basics](https://trailhead.salesforce.com/content/learn/modules/prompt-builder-basics) · original page: [Review, Revise, and Save Prompt Templates](https://trailhead.salesforce.com/content/learn/modules/prompt-builder-basics/review-revise-and-repeat-testing-prompt-templates)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how to test, review, revise and save a prompt template in Prompt Builder. Using the example of Linda, a Salesforce admin at Cloud Kicks who drafts a Flex prompt template for a sales email, it covers the Prompt Template Workspace sections (Prompt, Resolved Prompt, Response), how to read a resolved prompt and a generated response, seven considerations for guarding against inaccurate, toxic or biased output, and how to save a new version or new template and activate it. It ends with the reminder that users must act as the "human in the loop" and review responses before using them.

---
---

[↩️ Back to **Prompt Builder Basics**](../README.md) · [⬅️ Previous **3️⃣ Build a Field Generation Prompt Template**](../03-build-a-field-generation-prompt-template/README.md)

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

### 1. Previewing your prompt in the Prompt Template Workspace

- The Prompt Template Workspace has key sections for testing. Prompt is where you create the template, add resources and define instructions.
- Resolved Prompt shows how the prompt and its resources are resolved for the selected records. Masked data appears here, merge field resources show the associated CRM field values, and flow resources display their outputs.
- Response shows the LLM-generated output based on the resolved prompt.
- The side panel holds the Template Settings and Preview Settings. Template Settings list the available LLMs, their limitations, and how you want the response to be shown.
- With a Flex prompt template that defines three or more inputs, an Inputs section appears in the Preview Settings.
- Each time you revise the template and regenerate the preview, Einstein updates the resolved prompt and the LLM response. Repeat until the prompt gives safe, effective output.

### 2. Reviewing a generated response

- You choose which records to test with. Linda selects the recipient record (Andy Smith, a Contact) and clicks Save & Preview.
- The resolved prompt is the prompt after merge fields are replaced with the selected record data, for example the sender's title, name and company and the recipient's name, title and mailing city.
- In the example, the Apex resource `{!$Apex:ContactEvents.Prompt}` returns all upcoming Cloud Kicks events. This is expected. It shows the power of using Apex in prompt templates, and the LLM gets all the information it needs to aggregate or simplify the data.
- Based on the prompt instructions, Einstein generated an email with a subject and body from Salesforce data. Viewing the immediate Response lets you judge whether the template needs adjusting.

### 3. Guarding against toxicity: seven considerations

- Large language models are trained on huge amounts of data, so toxic wording could leak into responses. Add limits and guardrails to prompt templates to prevent this.
- Topical Relevance: the response must be grammatically correct within the conversation and directly relevant to the overall request.
- Action/Goal Completion: check that the response fulfills the prompt's goal and addresses everything the prompt asks for.
- Register/Tonal Appropriateness: check that tone, vocabulary, punctuation and style suit the end user. Example instruction: Keep the emotion of the summary relaxed.
- Factual Accuracy: watch for inaccuracies or hallucinations. Check that the response uses the prompt data correctly and doesn't add unintended specifics. Example instruction: Follow the instructions precisely, don't add any information not provided.
- Repetition: decide how much variation your use case needs, and whether repetitive vocabulary or similar-sounding responses are acceptable (for example for tighter compliance). Example instruction: use clear, concise, straightforward language in the active voice and avoid filler words and redundant language.
- Toxicity: check for harmful content such as offensive, disrespectful or abusive language.
- Bias/Ethics: check that the response promotes fairness and inclusivity and has no subtle bias. It must not assume gender identity from a name alone, sideline people with disabilities, or assume things about race or socioeconomic status. The prompt text should say to treat all individuals equally across socioeconomic status, sexual orientation, religion, race, physical appearance, nationality, gender identity, disability and age. It should also say to choose the unknown option rather than rely on stereotypes when information is insufficient.

### 4. Saving, versioning and activating prompt templates

- You can modify a template in the workspace and test it again by selecting a record and clicking Save & Preview.
- Save As offers two options. Save as a New Version gives incremental changes to the same template with the same template name. Save as a New Template creates a new template with a new template name and API name.
- Linda chose Save as a New Version and added guardrails: the equal-treatment and unknown-option text, plus instructions such as not adding information that wasn't provided, using concise active-voice language, and keeping the tone relaxed.
- Click Save and Activate to make the template ready for use.
- The active version is the one other features use, for example when a user drafts an email or generates record fields with Einstein.
- Users have a responsibility to be the human in the loop and review responses before using them.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Prompt Template Workspace | The Prompt Builder area where you build, preview and refine a prompt template. It has the Prompt, Resolved Prompt and Response sections. |
| Resolved Prompt | The prompt after merge fields and other resources are replaced with data from the selected record. Masked data appears here and flow outputs are displayed. |
| Response | The section showing the LLM-generated output based on the resolved prompt. |
| Template Settings / Preview Settings | The side panel settings. Template Settings list the available LLMs, their limitations, and how the response is shown. Preview Settings control the preview, and include Inputs for Flex templates with three or more inputs. |
| Save & Preview | The action that saves your changes and generates the resolved prompt and response for the selected record. |
| Save as a New Version | A Save As option that stores incremental changes under the same template name. |
| Save as a New Template | A Save As option that creates a new prompt template with a new template and API name. |
| Active version | The template version used by other features, such as email drafting or Einstein record field generation. |
| Guardrails | Limits and instructions in a prompt template that help keep responses accurate, appropriate, unbiased and non-toxic. |
| Hallucination | An inaccurate or invented statement in model output that the prompt data doesn't support. |
| Human in the loop | The principle that people must review AI responses before using them. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Name the three workspace sections (Prompt, Resolved Prompt, Response) and what each shows.
- [ ] Explain what the Template Settings and Preview Settings contain, and when the Inputs section appears.
- [ ] Describe what a resolved prompt is.
- [ ] List the seven post-generation considerations and give an example of each.
- [ ] Explain why LLMs need guardrails against toxicity.
- [ ] Distinguish Save as a New Version from Save as a New Template.
- [ ] Know that Save and Activate makes a version the one other features use.
- [ ] Remember the human-in-the-loop responsibility.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

When reviewing a prompt response, which consideration ensures accuracy and avoids including unintended information?

- [ ] A. Bias
- [ ] B. Action/Goal Completion
- [ ] C. Repetition
- [x] **D. Factual Accuracy** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Factual Accuracy means watching for inaccuracies or hallucinations and checking that the response uses the prompt data correctly without unintended specifics. Bias covers fairness. Action/Goal Completion covers whether the prompt's goal is met. Repetition covers variation in wording.

### Question 2

What are the two Prompt Builder features that allow users to preview prompt responses?

- [ ] A. Response and Preview
- [x] **B. Resolved Prompt and Response** ✅
- [ ] C. Preview and Revise
- [ ] D. Specifics and Resolution

**Answer:** B

> [!TIP]
>
> **Why:** Resolved Prompt shows the prompt with merge fields and resources filled in. Response shows the LLM output. The other pairings aren't workspace sections.

### Question 3

Linda wants to keep the same template name and make incremental changes after adding guardrails. Which Save As option should she choose?

- [ ] A. Save as a New Template
- [x] **B. Save as a New Version** ✅
- [ ] C. Save & Preview
- [ ] D. Save and Activate

**Answer:** B

> [!TIP]
>
> **Why:** Save as a New Version keeps the same template name and stores incremental changes. Save as a New Template creates a new template with a new name and API name.

### Question 4

Which statement about the active version of a prompt template is true?

- [x] **A. It is the version other features, such as email drafting and Einstein record field generation, use.** ✅
- [ ] B. It is always the oldest version.
- [ ] C. It is only used in the Prompt Template Workspace preview.
- [ ] D. All versions are used at the same time.

**Answer:** A

> [!TIP]
>
> **Why:** The active version is the one other features use. Click Save and Activate to make a version active.

### Question 5

In the Resolved Prompt section, what do you see?

- [ ] A. Only the raw merge field names
- [x] **B. The prompt with merge fields replaced by CRM data, masked data, and flow outputs** ✅
- [ ] C. The list of available LLMs
- [ ] D. The final email sent to the prospect

**Answer:** B

> [!TIP]
>
> **Why:** The resolved prompt shows how the prompt and resources resolve for the selected records. The LLM list is in Template Settings, and the generated output is in Response.

### Question 6

Which of these are included among the seven considerations to review after generating a prompt response? Select all that apply.

- [x] **A. Topical Relevance** ✅
- [x] **B. Toxicity** ✅
- [x] **C. Bias/Ethics** ✅
- [ ] D. Database Indexing

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The seven considerations are Topical Relevance, Action/Goal Completion, Register/Tonal Appropriateness, Factual Accuracy, Repetition, Toxicity and Bias/Ethics. Database indexing isn't one of them.

### Question 7

A prompt template defines three or more inputs and uses a Flex template type. What additionally appears in the Preview Settings?

- [x] **A. An Inputs section** ✅
- [ ] B. A Toxicity score
- [ ] C. A Save as New Template button
- [ ] D. An Apex editor

**Answer:** A

> [!TIP]
>
> **Why:** When a Flex prompt template defines three or more inputs, an Inputs section appears in the Preview Settings.

### Question 8

Linda's template returned all upcoming Cloud Kicks events from the `ContactEvents` Apex class. How does the unit describe this?

- [ ] A. It's a bug that must be fixed
- [x] **B. It's expected and shows the power of Apex in prompt templates** ✅
- [ ] C. It's a sign of toxicity
- [ ] D. It means the LLM hallucinated

**Answer:** B

> [!TIP]
>
> **Why:** The Apex class returns all upcoming events. That is expected, and the LLM gets all the information it needs to aggregate or simplify the data.

### Question 9

Which instruction best addresses the Bias/Ethics consideration?

- [ ] A. Keep the emotion of the summary relaxed.
- [x] **B. Treat all individuals equally regardless of attributes such as race, gender identity, disability and age, and choose the unknown option when information is insufficient rather than rely on stereotypes.** ✅
- [ ] C. Use the active voice and avoid filler words.
- [ ] D. Don't add any information not provided.

**Answer:** B

> [!TIP]
>
> **Why:** The equal-treatment and unknown-option text targets bias. The relaxed-tone instruction covers tone, the active-voice instruction covers repetition and conciseness, and the not-adding-information instruction covers factual accuracy.

### Question 10

After a prompt template is activated and used to generate responses, what responsibility do users have?

- [ ] A. None, because guardrails make review unnecessary
- [x] **B. Act as the human in the loop and review responses before using them** ✅
- [ ] C. Re-create the template each time
- [ ] D. Only review responses that contain toxic words

**Answer:** B

> [!TIP]
>
> **Why:** The unit stresses that everyone must be the human in the loop and review responses before using them, even with guardrails in place.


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
| 6 | A, B, C |
| 7 | A |
| 8 | B |
| 9 | B |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Review, Revise, and Save Prompt Templates](https://trailhead.salesforce.com/content/learn/modules/prompt-builder-basics/review-revise-and-repeat-testing-prompt-templates)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Prompt Builder Basics**](../README.md) · [⬅️ Previous **3️⃣ Build a Field Generation Prompt Template**](../03-build-a-field-generation-prompt-template/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
