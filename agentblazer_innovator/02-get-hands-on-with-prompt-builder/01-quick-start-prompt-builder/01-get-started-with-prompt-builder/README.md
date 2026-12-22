# Get Started with Prompt Builder

> [!NOTE]
>
> Section 1 of 1 · Project [Quick Start: Prompt Builder](https://trailhead.salesforce.com/content/learn/projects/quick-start-prompt-builder) · original page: [Get Started with Prompt Builder](https://trailhead.salesforce.com/content/learn/projects/quick-start-prompt-builder/get-started-with-prompt-builder)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project that walks you through building a Field Generation prompt template in Prompt Builder. You use it to summarize Case details into a custom `Quick Summary` text field. You set up an Agentforce-enabled playground, turn on Agentforce Studio, and create the template. Then you replace placeholders with merge fields, preview the template against a sample case, and activate it. Finally, you upgrade the Case record page to Dynamic Forms and link the field to the template. The goal is to give support agents a roughly 100-word (single short paragraph) case summary so they get up to speed quickly and can spot cases that need special attention. The unit takes about 20 minutes and ends with a +100 point challenge.

---
---

[↩️ Back to **Quick Start: Prompt Builder**](../README.md)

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

### 1. Learning objectives and core concepts

- You create and test a prompt template that includes merge fields.
- You associate a prompt template with a text field for field generation.
- Prompt Builder lets you combine existing data with well-crafted instructions to create prompt templates.
- A prompt is the message sent to a large language model (LLM) to generate content. A prompt template is a reusable prompt with placeholders for specifics such as customers, products and cases.
- Each time a template is used, it merges real data into the placeholders. This creates a unique, personalized prompt and so a personalized response.
- Reusability makes prompt templates a key part of a scalable AI implementation.
- The scenario is customer support cases: summarize case details in about 100 words so agents get up to speed quickly and special-attention cases are easier to find.

### 2. Set up the org and enable Agentforce Studio

- The badge needs a special, limited-time custom playground (Prompt Builder-Copilot-AI Service Playground) with Einstein AI and sample data. Click Create Playground and it is attached to your Trailhead account automatically.
- Note the org expiration date. If the org expires before you finish, you lose your work and must start over.
- The playground is built for this badge's challenges and may not work for other badges. It can also be used for Quick Start: Agentforce, Quick Start: Create a Prompt Builder Flex Template and Quick Start: Create a Sales Email Prompt Template.
- To enable Agentforce Studio, go to Setup, search Salesforce Go in Quick Find, search for Agentforce Studio in the features box, then click Get Started, Turn On and Confirm.
- Wait until the Turn On button changes to On, then refresh the browser.

### 3. Create the Field Generation prompt template

- Open Agentforce Studio, click Prompt Templates (this opens Prompt Builder in Setup), then click New Prompt Template.
- Settings: Prompt Template Type is `Field Generation`. Name is `Quick Summary`, and pressing Tab fills the API Name `Quick_Summary`. Description is `A short summary of case details`. Object is `Case`, and Object Field is `Quick Summary`.
- The `Quick Summary` field was already created by Team Trailhead and added to the page layout. It is an ordinary text field until you tie a template to it.
- The prompt includes the overall goal, size limits and guardrails. The provided text is: Summarize the concatenation of the contents of the comment bodies of COMMENTS along with the text from SUBJECT, the case priority which is PRIORITY, and the case type which is TYPE. Keep the response to a single short paragraph.
- Paste it into the Prompt | Insert Resource field and click Save.
- In the Models list, make sure OpenAI GPT 4 Omni Mini is selected.

### 4. Replace placeholders with merge fields

- Place the cursor before each all-caps placeholder, click Insert Resource, choose Case, and pick the matching field. Then delete the placeholder text and keep only the merge field.
- Replacements: PRIORITY becomes `Input:Case.Priority`. COMMENTS becomes `RelatedList:Case.CaseComments`. SUBJECT becomes `Input:Case.Subject`. TYPE becomes `Input:Case.Type`.
- Merge fields appear as colored text. CaseComments is a related list, which has a different color.
- Click Save after replacing them. This grounds the prompt in real record data.

### 5. Preview and activate

- Click Preview, expand Inputs, and in Related Record select case `00001002`. Then click Preview.
- The LLM's reply appears in the Generated Response field.
- Responses can differ from the examples. LLMs can answer the same prompt in more than one way.
- Click Activate so the template can be used on the page. Verify it is activated before leaving Prompt Builder.

### 6. Enable Dynamic Forms and use the template

- Open Cases, view All Open Cases, open case `00001002`, then use the gear menu and click Edit Page.
- Click the record Details component. In the properties pane click Upgrade Now to move to Dynamic Forms. If the button is missing, click in the center of the Details panel.
- Click Next, select the Case Layout page layout, and click Finish.
- Click the Quick Summary field in Case Information and set Prompt Template to `Quick Summary`.
- Save and Activate the page. Choose Assign as Org Default, click Next, select Desktop and phone as the form factor, then Next and Save.
- A field with a prompt template shows a small star next to the pencil edit icon.
- On the case, click the Quick Summary field and then the generate icon at the right of the field. The Einstein overlay opens and starts a conversation using your template to suggest a summary.
- Users can review the suggestion and continue the conversation to refine it. Click Use to place it in the field, close the overlay with X, then click Save. The text can still be tweaked after it is placed.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Prompt Builder | The Salesforce tool for creating prompt templates that combine instructions with your data to generate content from an LLM. |
| Prompt | The message sent to a large language model to generate content. |
| Prompt template | A reusable prompt with placeholders (merge fields) that are filled with record data each time it is used. |
| Field Generation | A prompt template type that generates content to populate a specific field on an object, such as `Quick Summary` on Case. |
| Merge field | A placeholder inserted via Insert Resource that is replaced with real data, e.g. `Input:Case.Priority`. |
| Related list merge field | A merge field that pulls in child records, such as `RelatedList:Case.CaseComments`. |
| Dynamic Forms | A Lightning App Builder feature that lets you place individual fields on the record page. It is needed here to attach a prompt template to a field. |
| Einstein overlay | The panel that opens from a field with a prompt template, showing the generated suggestion. Users can refine it or click Use. |
| Agentforce Studio | The area in Setup where you manage Agentforce features, including Prompt Templates. It must be turned on via Salesforce Go. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain what a prompt, a prompt template and a merge field are.
- [ ] Know why a playground with Agentforce and sample data is required, and that it expires.
- [ ] Enable Agentforce Studio via Salesforce Go in Setup.
- [ ] Create a Field Generation template named Quick Summary on Case and the Quick Summary field.
- [ ] Recall the guardrails in the prompt: the goal, a single short paragraph and the data to summarize.
- [ ] Replace PRIORITY, COMMENTS, SUBJECT and TYPE with the correct merge fields.
- [ ] Preview with case 00001002, then activate the template.
- [ ] Upgrade the Case record page to Dynamic Forms and set the field's Prompt Template.
- [ ] Assign the page as org default for Desktop and phone.
- [ ] Use the Einstein overlay, click Use, close it and Save the record.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is a prompt template?

- [x] **A. A reusable prompt with placeholders that merge in record data each time it is used** ✅
- [ ] B. A one-off message that cannot include data
- [ ] C. A custom object that stores LLM responses
- [ ] D. A page layout for Cases

**Answer:** A

> [!TIP]
>
> **Why:** Prompt templates contain placeholders for details such as customers or cases. They merge data to build a personalized prompt every time, which makes them reusable and scalable. The other options do not describe this.

### Question 2

Which Prompt Template Type do you select to populate the Quick Summary text field on Case?

- [ ] A. Sales Email
- [x] **B. Field Generation** ✅
- [ ] C. Flex
- [ ] D. Record Summary

**Answer:** B

> [!TIP]
>
> **Why:** Field Generation templates are associated with an object field to generate its content. Sales Email and Flex are different template types used in other projects.

### Question 3

Which merge field replaces the COMMENTS placeholder in the prompt?

- [ ] A. Input:Case.Comments
- [x] **B. RelatedList:Case.CaseComments** ✅
- [ ] C. Input:Case.Subject
- [ ] D. Case.Description

**Answer:** B

> [!TIP]
>
> **Why:** Case comments are a related list, so you insert Case > CaseComments, which becomes `RelatedList:Case.CaseComments`.

### Question 4

Which tasks are required to make the template usable by support agents on the Case record page? (Select all that apply.)

- [x] **A. Activate the prompt template** ✅
- [x] **B. Upgrade the record Details component to Dynamic Forms** ✅
- [x] **C. Set the Quick Summary field's Prompt Template to Quick Summary** ✅
- [ ] D. Delete the Quick Summary field

**Answer:** A, B, C

> [!TIP]
>
> **Why:** You activate the template, upgrade to Dynamic Forms so you can configure the field, and assign the template to the field. Deleting the field would remove the target for the generated text.

### Question 5

Why might your generated case summary differ from the one in the project?

- [ ] A. You chose the wrong model
- [x] **B. LLMs can respond to the same prompt in more than one way** ✅
- [ ] C. The template was not saved
- [ ] D. Merge fields do not work in preview

**Answer:** B

> [!TIP]
>
> **Why:** The project states it is normal for LLMs to produce different responses to the same prompt.

### Question 6

Which model does the project say to make sure is selected in the Models list?

- [x] **A. OpenAI GPT 4 Omni Mini** ✅
- [ ] B. Anthropic Claude
- [ ] C. Gemini Pro
- [ ] D. No model selection is possible

**Answer:** A

> [!TIP]
>
> **Why:** The project directs you to confirm OpenAI GPT 4 Omni Mini is selected. It produces good results for this task.

### Question 7

Which sample record do you use to preview the template?

- [x] **A. Case 00001002** ✅
- [ ] B. Account 00001002
- [ ] C. Any lead
- [ ] D. No record is needed

**Answer:** A

> [!TIP]
>
> **Why:** In Inputs, you choose case 00001002 as the Related Record so the merge fields have real data.

### Question 8

How can you tell a field is connected to a prompt template after the page is set up?

- [ ] A. The field label turns red
- [x] **B. The edit button shows a small star next to the pencil** ✅
- [ ] C. The field becomes read-only
- [ ] D. A banner appears on the page

**Answer:** B

> [!TIP]
>
> **Why:** The project notes that the edit button has a little star next to the pencil when the field uses Einstein generative AI.

### Question 9

After the Einstein overlay suggests a summary, what can the user do?

- [ ] A. Only accept it without changes
- [x] **B. Review it, continue the conversation to refine it, click Use, and edit it afterward** ✅
- [ ] C. Nothing until an admin approves it
- [ ] D. Send it directly to the customer

**Answer:** B

> [!TIP]
>
> **Why:** The conversational overlay lets users refine the suggestion. Clicking Use places it in the field, and it can still be tweaked before saving.

### Question 10

What happens if your custom playground expires before you finish the badge?

- [ ] A. The org is extended automatically
- [x] **B. You lose access to your work and must start over** ✅
- [ ] C. Only the challenge is skipped
- [ ] D. Your points are kept and you can continue

**Answer:** B

> [!TIP]
>
> **Why:** The badge warns that if you don't complete all units before the org expires, you lose access to your work and must start over.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | B |
| 4 | A, B, C |
| 5 | B |
| 6 | A |
| 7 | A |
| 8 | B |
| 9 | B |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get Started with Prompt Builder](https://trailhead.salesforce.com/content/learn/projects/quick-start-prompt-builder/get-started-with-prompt-builder)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Quick Start: Prompt Builder**](../README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
