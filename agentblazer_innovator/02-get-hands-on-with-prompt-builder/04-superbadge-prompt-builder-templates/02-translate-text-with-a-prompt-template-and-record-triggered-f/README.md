# Translate Text with a Prompt Template and Record-Triggered Flow

> [!NOTE]
>
> Section 2 of 4 · Superbadge [Superbadge: Prompt Builder Templates](https://trailhead.salesforce.com/content/learn/superbadges/superbadge_prompt_builder_templates_sbu) · original page: [Translate Text with a Prompt Template and Record-Triggered Flow](https://trailhead.salesforce.com/content/learn/superbadges/superbadge_prompt_builder_templates_sbu/superbadge_prompt_builder_sbu_1)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on superbadge challenge. Tranquil Trails collects Goals and Interests survey submissions in a custom object called Fitness. The `Survey Input` field holds comments in many languages. Program managers who only speak English need those comments translated automatically. You build a flex prompt template named Translate Survey Input (API name `Translate_Survey_Input`) that takes three inputs: Account, Contact and Fitness. Then you update the partially built record-triggered flow Translate Fitness Survey Input. The flow calls the template through an Action element and writes the AI response into the `Translated Survey Input` field with an Update Records element. Finally, you test with a Fitness record for Latisha Bryce, an Italian client. The challenge is worth 500 points and takes about 25 minutes. It is not step-by-step, so you need to know the concepts well.

---
---

[↩️ Back to **Superbadge: Prompt Builder Templates**](../README.md) · [⬅️ Previous **1️⃣ Get Ready for the Superbadge: Prompt Builder Templates**](../01-get-ready-for-the-superbadge-prompt-builder-templates/README.md) · [↪️ Next **3️⃣ Build an AI-Generated Summary of Related Records**](../03-build-an-ai-generated-summary-of-related-records/README.md)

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

### 1. Business scenario

- Clients complete a Goals and Interests survey in a client portal. They complete the first one before working with a coach, and can submit several over time.
- Each submission creates a new record in the custom object Fitness. The field Survey Input captures comments in many languages.
- Coaches speak the client's language, but some managers only speak English. They need to read the comments in English.
- The goal is to translate the survey comments into English automatically and store the result in the field Translated Survey Input.

### 2. Creating the prompt template

- Create a new prompt template that can work with multiple objects (a flex-style template with several inputs). Name it Translate Survey Input, with API name `Translate_Survey_Input`, and add a description.
- Define three inputs from the source objects: Account with API name `Account`, Contact with API name `Contact`, and Fitness with API name `Fitness`.
- Use the provided prompt text. Replace the bracketed [Survey Input field] with the appropriate resource, which is the Survey Input field of the Fitness input. Remove all placeholder text.
- The prompt sets the persona as a wellness specialist from Tranquil Trails. It tells the model to translate non-English content into English without copying the original language, to add no information that wasn't provided, not to explain what it is doing, and to keep the output under 255 characters.
- The 255-character limit matches what the target field can hold. Experiment with different models and pick one that keeps the response within the number of characters the field can accommodate. The specific model is not checked.
- Test the template before using it. The recommended preview in the Prompt Template Workspace uses Kyrstin Strong's account and contact records and the Fitness record Interest-0906. This preview is not checked.

### 3. Building the flow

- The existing flow Translate Fitness Survey Input is a record-triggered flow. It already has a Start element and two Get Records elements, Get Account and Get Contact.
- Add a new Action element immediately after the two Get Records elements. It calls the Translate Survey Input prompt template. Label it Translate Survey Input with API name `Translate_Survey_Input`. Any description works.
- Do not manually assign variables for the response. Let the system store the action's response automatically.
- Set the action inputs: Account = `{!Get_Account}` (Account from Get Account), Contact = `{!Get_Contact}` (Contact from Get Contact), Fitness = `{!$Record}` (Triggering Fitness__c).
- Then add an Update Records element labeled Update Translated Survey Input. It updates the record that started the flow, which is the triggering Fitness record. It sets the field Translated Survey Input to the prompt response output of the prior Translate Survey Input action.
- The flow must run whenever a new survey record is created, so the trigger is on record creation of Fitness.

### 4. Testing and known issue

- Test by manually creating a Fitness record from Latisha Bryce's contact record. Latisha is an Italian client.
- Use Survey Input = Ho sempre desiderato correre una maratona and Interest Type = Running. Other details are optional.
- After saving, check that Translated Survey Input contains an English translation of her wish to run a marathon.
- Known issue: a recent change to prompt templates can cause an error when a prompt template is used to update a record in a record-triggered flow. If saving the Fitness record errors, configure the flow to run asynchronously as a workaround. The steps are in the Salesforce Help article Prompt Builder Templates Superbadge: Trailhead Challenge Help.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Prompt Builder | The Salesforce tool for creating, testing and managing prompt templates that send instructions and grounded data to a large language model. |
| Flex prompt template | A prompt template that accepts several inputs, such as multiple objects, so the prompt can draw on data from more than one record type. |
| Fitness | The custom object (`Fitness__c`) at Tranquil Trails that stores each Goals and Interests survey submission. |
| Survey Input | The field on Fitness that holds client comments in any language. |
| Translated Survey Input | The field on Fitness that the flow updates with the AI-generated English translation. |
| Record-triggered flow | A flow that starts automatically when a record is created or updated. Here it starts when a Fitness record is created. |
| `{!$Record}` | The global variable that represents the record that triggered the flow. It is used as the Fitness input. |
| Asynchronous path | A flow configuration that runs actions after the triggering transaction commits. It is the workaround for the prompt-template-in-flow update error. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Prompt text used in the template

```text
You are a wellness specialist from a company called Tranquil Trails. Review the content in {!$Input:Fitness.Survey_Input__c}. If the content is in a language other than English, translate the text into English, following the instructions below.
Instructions:
"""
Follow these instructions precisely. Don't add any information not provided.
- If the content in the Survey Input field is not in English, translate it into English without copying the text in the original language.
- Do not explain what you are doing in this situation—simply translate the text.
- Strictly limit the characters returned to fewer than 255.
"""
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can describe the Tranquil Trails scenario and why English translation is needed.
- [ ] I know the template name, API name and three inputs with their API names.
- [ ] I can explain the key prompt instructions, including the under-255-character limit.
- [ ] I know that the model is not checked but the prompt should be tested.
- [ ] I can describe the flow: Start, Get Account, Get Contact, Translate Survey Input action, Update Translated Survey Input.
- [ ] I remember the three action input values: `{!Get_Account}`, `{!Get_Contact}`, `{!$Record}`.
- [ ] I know not to assign variables manually for the action response.
- [ ] I know the test data for Latisha Bryce and the async workaround for the known error.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Why does the Translate Survey Input template need to be a template that works with multiple objects?

- [x] **A. Managers want the translation to incorporate resources from Fitness, Account and Contact** ✅
- [ ] B. Prompt templates always require three objects
- [ ] C. Flows can only call templates with three inputs
- [ ] D. The Survey Input field lives on three objects

**Answer:** A

> [!TIP]
>
> **Why:** The business requirement is that the translated text can use resources from Fitness, Account and Contact, so the template has three inputs. The other statements are false.

### Question 2

Which are the correct input API names for the template?

- [x] **A. `Account`, `Contact`, `Fitness`** ✅
- [ ] B. `Account__c`, `Contact__c`, `Fitness__c`
- [ ] C. `Client`, `Coach`, `Survey`
- [ ] D. `Record` only

**Answer:** A

> [!TIP]
>
> **Why:** The challenge specifies the API names Account, Contact and Fitness for the three inputs.

### Question 3

What is the API name of the prompt template and of the flow action?

- [x] **A. `Translate_Survey_Input` for both** ✅
- [ ] B. `Translate_Fitness_Survey_Input` for both
- [ ] C. `Translate_Survey_Input` for the template and `Update_Translated_Survey_Input` for the action
- [ ] D. They are auto-generated and cannot be set

**Answer:** A

> [!TIP]
>
> **Why:** The template is named Translate Survey Input with API name `Translate_Survey_Input`. The action is also labeled Translate Survey Input with API name `Translate_Survey_Input`.

### Question 4

Why does the prompt limit the response to fewer than 255 characters?

- [x] **A. The response must fit in the field that stores it** ✅
- [ ] B. Prompt Builder cannot return more than 255 characters
- [ ] C. Flows truncate all text at 255 characters
- [ ] D. Italian text is always under 255 characters

**Answer:** A

> [!TIP]
>
> **Why:** Translated text is written to a field with limited length, so the model and prompt must keep output within what the field can hold. You should test models to find one that obeys this.

### Question 5

Where in the flow do you add the Translate Survey Input action?

- [x] **A. Immediately after the two Get Records elements** ✅
- [ ] B. Before the Start element
- [ ] C. After the Update Records element
- [ ] D. Inside a separate subflow

**Answer:** A

> [!TIP]
>
> **Why:** The action needs Get Account and Get Contact output as inputs, so it comes right after the two Get Records elements. The Update Records element then follows it.

### Question 6

Which values are set for the action inputs?

- [x] **A. Account = `{!Get_Account}`, Contact = `{!Get_Contact}`, Fitness = `{!$Record}`** ✅
- [ ] B. Account = `{!$Record}`, Contact = `{!Get_Contact}`, Fitness = `{!Get_Account}`
- [ ] C. All three = `{!$Record}`
- [ ] D. Account and Contact only, with Fitness omitted

**Answer:** A

> [!TIP]
>
> **Why:** Account and Contact come from the Get Records elements, and Fitness is the triggering record, `{!$Record}`.

### Question 7

How should the prompt response from the action be stored?

- [x] **A. Let the system store it automatically, without manually assigning variables** ✅
- [ ] B. Create a text variable and assign it with an Assignment element
- [ ] C. Store it in a record collection variable
- [ ] D. Use a formula resource

**Answer:** A

> [!TIP]
>
> **Why:** The instructions say not to assign variables manually, and to let the system store the action's response. The Update Records element then uses that output.

### Question 8

What should the Update Translated Survey Input element do?

- [x] **A. Update the triggering Fitness record, setting Translated Survey Input to the prompt response** ✅
- [ ] B. Create a new Fitness record
- [ ] C. Update the Contact record with the translation
- [ ] D. Delete the original Survey Input

**Answer:** A

> [!TIP]
>
> **Why:** The element updates the record that started the flow (the Fitness record) and maps the prompt response from the prior action to the Translated Survey Input field.

### Question 9

Saving the test Fitness record for Latisha Bryce throws an error related to the prompt template in the flow. What is the recommended workaround?

- [x] **A. Configure the flow to run asynchronously** ✅
- [ ] B. Delete the prompt template
- [ ] C. Change the object to Contact
- [ ] D. Remove the Update Records element

**Answer:** A

> [!TIP]
>
> **Why:** A recent change can cause an error when a prompt template updates a record in a record-triggered flow. Running the flow asynchronously avoids it.

### Question 10

Which of these are true about the test record for Latisha Bryce?

- [x] **A. Survey Input is Ho sempre desiderato correre una maratona** ✅
- [x] **B. Interest Type is Running** ✅
- [x] **C. It is created manually from her contact record** ✅
- [ ] D. The expected result is the original Italian text copied into Translated Survey Input

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The test record uses the Italian survey input and Interest Type Running, and is created from Latisha's contact record. The expected result is an English translation, not a copy of the Italian text.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | A |
| 3 | A |
| 4 | A |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | A |
| 9 | A |
| 10 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Translate Text with a Prompt Template and Record-Triggered Flow](https://trailhead.salesforce.com/content/learn/superbadges/superbadge_prompt_builder_templates_sbu/superbadge_prompt_builder_sbu_1)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Superbadge: Prompt Builder Templates**](../README.md) · [⬅️ Previous **1️⃣ Get Ready for the Superbadge: Prompt Builder Templates**](../01-get-ready-for-the-superbadge-prompt-builder-templates/README.md) · [↪️ Next **3️⃣ Build an AI-Generated Summary of Related Records**](../03-build-an-ai-generated-summary-of-related-records/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
