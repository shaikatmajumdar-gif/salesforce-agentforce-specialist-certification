# Build an AI-Generated Summary of Related Records

> [!NOTE]
>
> Section 3 of 4 · Superbadge [Superbadge: Prompt Builder Templates](https://trailhead.salesforce.com/content/learn/superbadges/superbadge_prompt_builder_templates_sbu) · original page: [Build an AI-Generated Summary of Related Records](https://trailhead.salesforce.com/content/learn/superbadges/superbadge_prompt_builder_templates_sbu/superbadge_prompt_builder_sbu_2)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> In this unit you build a Prompt Builder field generation feature for Tranquil Trails. Each client survey submission creates a Fitness record related to a Contact, so one client can have many Fitness records. Wellness coaches want a single AI-generated overview of all of a client's Fitness records, stored in a field on the Contact. You create a rich text field `Interest_Summary__c` on Contact. You then build a prompt template named `Summarize_Client_Goals` that can populate that field, using the related list of Fitness records and the contact's first name as dynamic resources. Next you preview the response and make the prompt runnable from the field by updating the Contact Lightning Record Page in the Tranquil Trails app. Finally you test it on Robinette Bullman's Contact record. This is a hands-on superbadge challenge (about 25 minutes, 500 points) with no step-by-step instructions, so you need to know where each feature lives.

---
---

[↩️ Back to **Superbadge: Prompt Builder Templates**](../README.md) · [⬅️ Previous **2️⃣ Translate Text with a Prompt Template and Record-Triggered Flow**](../02-translate-text-with-a-prompt-template-and-record-triggered-f/README.md) · [↪️ Next **4️⃣ Create a Prompt Template for an Engagement Email**](../04-create-a-prompt-template-for-an-engagement-email/README.md)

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

### 1. Business scenario and goal

- Tranquil Trails marketing wants personalized profile insights for clients based on client surveys.
- Each survey submission creates a new Fitness record related to the client's Contact record, so a Contact can have several related Fitness records.
- Coaches should not have to review every record. They want an overview of all Fitness submissions generated directly in a field on the Contact record.

### 2. Create the custom field

- Create a custom field on the Contact object with data type Rich Text (Rich Text Area).
- Field label: `Interest Summary`. API name: `Interest_Summary__c`. The description can be anything.
- This field stores the AI-generated content, so the prompt template must be connected to it.
- Make sure the field is visible to the relevant users (field-level security) and can be placed on the Contact page layout or record page.

### 3. Create the prompt template

- Use Prompt Builder to create a new prompt template of the field generation type, which generates content for a specific field on an object.
- Prompt template name: `Summarize Client Goals`. API name: `Summarize_Client_Goals`.
- Set the object to Contact and the field to `Interest Summary` (`Interest_Summary__c`) so the template can be connected to that field.
- Any available LLM model is acceptable for this challenge.
- Paste the marketing team's prompt text into the template workspace and remove all placeholder text.

### 4. Replace bracketed text with dynamic resources

- `[Related list of all Fitness records]` becomes a related list resource. Insert the Fitness related list from the Contact record's related lists, so the model sees all of the client's Fitness records.
- `[Input the contact's first name]` becomes a merge field for the Contact's first name (the Contact `First Name` field from the Contact input).
- Use the resource picker (Insert Resource) rather than typing merge fields by hand, so the references are valid.
- Remove every bracketed placeholder. Leaving any in place would send literal bracket text to the model.

### 5. What the prompt instructs the model to do

- Role: a wellness coach at Tranquil Trails reviewing a client's fitness records.
- Summarize the client's fitness interests based solely on the provided Fitness records. Do not add information that is not present, and omit missing data without commentary.
- Call the Contact 'client' throughout and use the client's first name in the opening sentence.
- Style: clear, direct, active voice. Friendly, informal, informative tone. No filler or redundancy.
- Structure: one brief introductory sentence, several bullet points on key interests, patterns or observations (each bullet a different emoji), and one brief closing sentence. The whole response is at most seven sentences.
- Stress interpretation: if a stress level is present, 1–6 means stress balance may need improvement, and 7–10 means strong stress balance.

### 6. Preview and make the prompt usable

- Preview the template, resolving it against a real Contact record, to confirm the model runs as expected and the resolved prompt includes the Fitness data and the first name.
- Check that the output follows the rules: an intro sentence, emoji bullets, a closing sentence, at most seven sentences, and 'client' wording.
- Save the template, and activate it if needed so it is available to users in the org.
- Update the Contact Lightning Record Page for the Tranquil Trails app in Lightning App Builder so users can run the prompt from the `Interest Summary` field. Put the field on the page and connect the prompt template to it. This generally requires the record page to use Dynamic Forms so the field can be configured on the page.
- Save and activate the page for the Tranquil Trails app.

### 7. Test on Robinette Bullman

- Open the Contact record for Robinette Bullman in the Tranquil Trails app.
- Use the prompt action on the `Interest Summary` field to generate the overview from her related Fitness records.
- Review the generated text, apply it to the field, and save so the `Interest Summary` field holds the AI-generated overview. The challenge checks this result.
- The superbadge is worth 500 points and is completed in your own hands-on org.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Prompt Builder | The Salesforce tool for creating, testing, and managing prompt templates that use dynamic Salesforce data to ground LLM responses. |
| Field generation prompt template | A prompt template type that generates content for a specific field on an object, so users can run it from that field on a record page. |
| Related list resource | A dynamic resource that inserts the records in a related list (here, the Contact's Fitness records) into the prompt. |
| Merge field | A placeholder in a prompt template that is replaced with real record data (for example, the Contact's first name) when the prompt resolves. |
| `Interest_Summary__c` | The rich text custom field on Contact that stores the AI-generated overview of a client's Fitness records. |
| `Summarize_Client_Goals` | The API name of the prompt template that generates the client interest summary. |
| Grounding | Supplying the model with relevant Salesforce data and instructions (such as 'based solely on the Fitness records') so responses are accurate and relevant. |
| Lightning Record Page | A page built in Lightning App Builder that controls how a record is displayed. Here the Contact page for the Tranquil Trails app is updated so the prompt can run from the field. |
| Preview | A Prompt Builder feature that resolves the template for a chosen record and shows the resolved prompt and the model's response before release. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Created rich text field `Interest Summary` (`Interest_Summary__c`) on Contact
- [ ] Created prompt template `Summarize Client Goals` (`Summarize_Client_Goals`) as a field generation template for Contact and the Interest Summary field
- [ ] Pasted the marketing prompt text and removed all placeholder text
- [ ] Replaced the Fitness records bracket with the related list resource
- [ ] Replaced the first name bracket with the Contact first name merge field
- [ ] Previewed the template and checked format, tone, emoji bullets and sentence limit
- [ ] Updated the Contact Lightning Record Page for the Tranquil Trails app so the prompt can run from the field
- [ ] Generated and saved the summary on Robinette Bullman's Contact record

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which data type and API name should the custom field that stores the AI-generated overview have?

- [ ] A. Text (255), `Interest_Summary__c`
- [x] **B. Rich Text, `Interest_Summary__c`** ✅
- [ ] C. Rich Text, `InterestSummary`
- [ ] D. Formula (Text), `Interest_Summary__c`

**Answer:** B

> [!TIP]
>
> **Why:** The challenge requires a rich text custom field on Contact with label Interest Summary and API name `Interest_Summary__c`. A formula field cannot be populated by a prompt, and the API name must carry the `__c` suffix and underscore.

### Question 2

What type of prompt template should you build so the output can be written into a specific field on the Contact?

- [x] **A. Sales email** ✅
- [ ] B. Field generation
- [ ] C. Record summary
- [ ] D. Flex

**Answer:** A

> [!TIP]
>
> **Why:** PLACEHOLDER


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Build an AI-Generated Summary of Related Records](https://trailhead.salesforce.com/content/learn/superbadges/superbadge_prompt_builder_templates_sbu/superbadge_prompt_builder_sbu_2)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Superbadge: Prompt Builder Templates**](../README.md) · [⬅️ Previous **2️⃣ Translate Text with a Prompt Template and Record-Triggered Flow**](../02-translate-text-with-a-prompt-template-and-record-triggered-f/README.md) · [↪️ Next **4️⃣ Create a Prompt Template for an Engagement Email**](../04-create-a-prompt-template-for-an-engagement-email/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
