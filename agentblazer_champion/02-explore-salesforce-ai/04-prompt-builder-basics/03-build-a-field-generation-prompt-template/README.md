# Build a Field Generation Prompt Template

> [!NOTE]
>
> Section 3 of 4 · Module [Prompt Builder Basics](https://trailhead.salesforce.com/content/learn/modules/prompt-builder-basics) · original page: [Build a Field Generation Prompt Template](https://trailhead.salesforce.com/content/learn/modules/prompt-builder-basics/build-a-field-generation-prompt-template)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how to use Prompt Builder to create a field generation prompt template, which returns an LLM-generated response to a specific field on a record. You follow Linda, an admin at Cloud Kicks. She builds a `Case Comments Summary` template and connects it to a Case AI Summary field in Lightning App Builder (LAB), so an Einstein button generates a case summary. She then adds a Template-Triggered Prompt Flow to feed real-time case comment data into the prompt. Finally, she builds a Flex prompt template for cases that Field Generation can't handle, because Flex lets you define your own inputs, up to five.

---
---

[↩️ Back to **Prompt Builder Basics**](../README.md) · [⬅️ Previous **2️⃣ Create and Ground Prompt Templates**](../02-create-and-ground-prompt-templates/README.md) · [↪️ Next **4️⃣ Review, Revise, and Save Prompt Templates**](../04-review-revise-and-save-prompt-templates/README.md)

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

### 1. What a field generation prompt template is

- A field generation prompt template is a type of prompt template that returns a generated LLM response to a specific field on a record.
- These templates have a direct relationship to record fields. An Einstein button on the field, set up in Lightning App Builder (LAB), triggers the assigned template and returns the response to that field.
- Two things are needed: a field generation prompt template built in Prompt Builder, and a field added to a component and configured in LAB.
- In the example, a support agent clicks the Einstein button on a case summary field to get a summary of the related case comment history.

### 2. Creating the field generation prompt template

- In Prompt Builder, create a new prompt template and choose the Prompt Template Type `Field Generation`.
- The setup in the example: Prompt Template Name `Case Comments Summary`, API Name `Case_Comments_Summary`, Template Description `Summary of case details.`, Object `Case`, Object Field `Case_AI_Summary__c`.
- Required inputs for a field generation template include the template name and the object. The object field links the template to the field. A recipient object belongs to Sales Email templates, not field generation.
- Next you write the prompt in the Template Workspace. The example starts with: You are a support representative who is tasked with creating a short summary of a case that happened between a customer and a company support rep.
- Click Save and Activate so the template is available in LAB.

### 3. Configuring the field in Lightning App Builder

- Start from an existing Lightning Record page or create a new one.
- Drag a Record Detail component or a Field Section component onto the page.
- With a Field Section component, drag a form field onto it.
- With a Record Detail component, you must first migrate to Dynamic Forms. Select Upgrade in the right-hand panel and follow the upgrade wizard. This lets you configure fields as individual components.
- Supported field types are writable text, text area, text area (long) and text area (rich). Read-only fields are not compatible with field generation prompts.
- In the Einstein Generative AI section of the Field Properties panel, select the Field Generation prompt template to assign to the form field.
- Save and activate the record page.

### 4. Adding a flow to a prompt template

- Flow Builder lets admins add complex logic to prompt templates without code, using a Template-Triggered Prompt Flow. This flow type runs only from a prompt template.
- To create one, search `template` in the Search Automations box and select Template-triggered Prompt Flow.
- Start panel settings in the example: Select Input Type `Automatic Inputs`, Prompt Template Type `Field Generation Template Capability` (this matches the template's type), Object `Case`.
- Get Records element, labeled `Get Case Comments`: Object Case Comment, Field `ParentId`, Operator Equals, Value from Prompt Template Input > Case > Case ID, and store All records in a collection.
- Decision element, labeled `Comments Found?`: the `Yes` outcome checks that the Case Comments collection Is Empty = False. The default outcome is labeled `No`. This splits the flow into a comments-found path and a no-comments path.
- The Add Prompt Instructions element can't take the whole collection. It needs only the comment text and must receive data one record at a time, so a Loop element is added on the Yes path.
- Loop element, labeled `Loop Comments`: collection variable is Case Comments from Get Case Comments, and Direction is First item to last item.
- Add Prompt Instructions element on the Yes path, labeled `Send Comments to Prompt`: the instructions text is `Summarize the case's comments using` followed by the resource Current Item from Loop Loop_Comments > `CommentBody`. This element works like a direct channel from the flow to the prompt, and its instructions are merged into the prompt that ran the flow.
- On the No path, a second Add Prompt Instructions element, labeled `No Comments for Prompt`, says: The case has no comments to summarize.
- After the flow is saved and activated, it's immediately available in Prompt Builder for any Field Generation template whose object is Case.
- In the Template Workspace, Flows appears as a Resources category. Selecting the flow `Get Case Summary` inserts the merge field `{!$Flow:Get_Case_Summary.Prompt}` into the template.

### 5. Building a Flex prompt template

- Use a Flex template when the use case doesn't fit templates such as Sales Email or Field Generation.
- Flex template inputs aren't predefined. You choose them while creating the template, and you can add up to five inputs.
- Defined inputs appear in the resource picker, and the prompt references them with merge fields.
- Example: a template named `Product Details` (API Name `Product_Details`, Prompt Template Type Flex) with three inputs: `Account_Info` (Account), `Asset_Info` (Asset) and `Contact_Info` (Contact).
- Field Generation didn't fit because it couldn't offer the needed number (three) and types (account, asset, contact) of inputs.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Field generation prompt template | A prompt template type that returns an LLM-generated response to a specific field on a record. |
| Prompt Builder | The Salesforce tool used to create, edit and activate prompt templates. |
| Lightning App Builder (LAB) | The tool used to configure Lightning record pages, including assigning a prompt template to a field so an Einstein button appears. |
| Einstein button | The button on a configured field that triggers the assigned prompt template and returns the response to that field. |
| Dynamic Forms | A feature that lets you configure record fields as individual components. A Record Detail component must be upgraded to it before you can assign a field generation template. |
| Template-Triggered Prompt Flow | A Flow Builder flow type that runs only from a prompt template and adds complex logic without code. |
| Add Prompt Instructions element | A flow element that merges its prompt instructions directly into the prompt that ran the flow. |
| Loop element | A flow element that processes each record in a collection one at a time until all are done. |
| Flex prompt template | A prompt template type whose inputs you define yourself (up to five) when creating it. |
| Merge field | A placeholder such as `{!$Input:Account_Info.Name}` or `{!$Flow:Get_Case_Summary.Prompt}` that inserts data into a prompt template. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Field generation prompt text with flow merge field

```
You are a support representative who is tasked with creating a short summary of a case that happened between a customer and a company support rep.

"""
Case Data: {!$Flow:Get_Case_Summary.Prompt}
"""
```

### Flex prompt template using input merge fields

```
Write a detailed product description using this information:

The Account Name is {!$Input:Account_Info.Name}

The Product Info is {!$Input:Asset_Info.Description}

The Contact Info is {!$Input:Contact_Info.Name}
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can define a field generation prompt template and say what triggers it (the Einstein button set up in LAB).
- [ ] I can list the setup values for a field generation template: type, name, API name, description, object and object field.
- [ ] I know that I must Save and Activate the template before it appears in LAB.
- [ ] I know the supported field types and that read-only fields aren't compatible.
- [ ] I know a Record Detail component must be upgraded to Dynamic Forms, while a Field Section component takes a form field directly.
- [ ] I can find the Einstein Generative AI section in the Field Properties panel and assign the template there.
- [ ] I can describe the flow: Get Records, Decision, Loop, Add Prompt Instructions on both paths.
- [ ] I know the flow type is Template-Triggered Prompt Flow and that it runs only from a prompt template.
- [ ] I know the flow appears under Flows in the Resources list and inserts `{!$Flow:Get_Case_Summary.Prompt}`.
- [ ] I can explain when to use a Flex template and that it allows up to five inputs.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is required to create a field generation prompt template using Prompt Builder?

- [ ] A. Template Name
- [ ] B. Recipient Object
- [ ] C. Object
- [ ] D. A and B
- [x] **E. A and C** ✅

**Answer:** E

> [!TIP]
>
> **Why:** A field generation template needs a Template Name and an Object (for example Case), plus an object field to link it to. Recipient Object is used by Sales Email templates, so any answer including B is wrong.

### Question 2

What type of flow do you use with a field generation prompt template?

- [ ] A. Generated Field Flow
- [x] **B. Template-Triggered Prompt Flow** ✅
- [ ] C. Field Prompt Template Flow
- [ ] D. Flow Prompt Template Capability

**Answer:** B

> [!TIP]
>
> **Why:** Template-Triggered Prompt Flow is the flow type that runs only from a prompt template. The other names aren't flow types. 'Field Generation Template Capability' is the Prompt Template Type setting in the Start panel, not the flow type.

### Question 3

Which field types can be assigned a field generation prompt template in LAB?

- [ ] A. Read-only formula fields
- [x] **B. Writable text, text area, text area (long) and text area (rich) fields** ✅
- [ ] C. Only read-only text fields
- [ ] D. Only lookup fields

**Answer:** B

> [!TIP]
>
> **Why:** Field generation supports writable text, text area, long text area and rich text area fields. Read-only fields aren't compatible, because the generated response has to be written into the field.

### Question 4

Linda's record page uses a Record Detail component. What must she do before she can configure individual fields with a field generation template?

- [ ] A. Delete the component and use a Flow component
- [x] **B. Upgrade the component to Dynamic Forms using the upgrade wizard** ✅
- [ ] C. Convert the page to an app page
- [ ] D. Nothing, because Record Detail supports Einstein buttons directly

**Answer:** B

> [!TIP]
>
> **Why:** A Record Detail component must be migrated to Dynamic Forms with Upgrade in the right-hand panel. Then fields can be configured as individual components with the Einstein Generative AI property.

### Question 5

Why does the flow use a Loop element before the Add Prompt Instructions element?

- [x] **A. Add Prompt Instructions must receive data one record at a time, and only the comment text is needed from each record** ✅
- [ ] B. Loops make the flow run faster than a Get Records element
- [ ] C. Decision elements can't be used without a loop
- [ ] D. Loops convert the flow into a Flex template

**Answer:** A

> [!TIP]
>
> **Why:** The Get Records collection holds full Case Comment records. The Loop processes one record at a time so `CommentBody` can be passed into Add Prompt Instructions.

### Question 6

What does the `Comments Found?` Decision element do in Linda's flow?

- [ ] A. It deletes empty comments
- [x] **B. It splits the flow into a path for when comments exist and a path for when none are found** ✅
- [ ] C. It activates the prompt template
- [ ] D. It selects the Case object for the prompt

**Answer:** B

> [!TIP]
>
> **Why:** The Yes outcome checks that the collection is not empty, and the default No outcome handles cases with no comments. The No path tells the prompt there are no comments to summarize.

### Question 7

After activating the flow, how does Linda add it to her prompt template?

- [ ] A. She types the flow's API name into the Object field
- [x] **B. She selects Flows in the Resources list and picks the flow, which inserts a merge field like `{!$Flow:Get_Case_Summary.Prompt}`** ✅
- [ ] C. She assigns it in the Einstein Generative AI section of LAB
- [ ] D. She creates an Apex class instead

**Answer:** B

> [!TIP]
>
> **Why:** Active flows appear as a Flows resource category in the Template Workspace. Selecting one inserts its merge field into the prompt.

### Question 8

Why does Linda choose a Flex prompt template for the product description?

- [ ] A. Flex templates can't use merge fields
- [x] **B. She needs three inputs of specific types (account, asset, contact) that Field Generation doesn't offer** ✅
- [ ] C. Flex templates are the only type that can be activated
- [ ] D. Flex templates always include a recipient object

**Answer:** B

> [!TIP]
>
> **Why:** Flex template inputs are chosen at creation, up to five, so she can define Account, Asset and Contact inputs. Field Generation inputs are predefined by its object.

### Question 9

What is the maximum number of inputs you can add to a Flex prompt template?

- [ ] A. Three
- [x] **B. Five** ✅
- [ ] C. Ten
- [ ] D. Unlimited

**Answer:** B

> [!TIP]
>
> **Why:** Prompt Builder allows up to five inputs on a Flex template, and each is referenced in the prompt with a merge field.

### Question 10

Which statements about the flow's Start panel for the Case Comments Summary example are correct?

- [x] **A. Select Input Type is Automatic Inputs** ✅
- [x] **B. Prompt Template Type is Field Generation Template Capability, matching the template** ✅
- [x] **C. Object is Case** ✅
- [ ] D. Object is Account

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The flow is set to Automatic Inputs, a Field Generation Template Capability that matches the template type, and the Case object. Account is used only in the Flex example.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | E |
| 2 | B |
| 3 | B |
| 4 | B |
| 5 | A |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | B |
| 10 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Build a Field Generation Prompt Template](https://trailhead.salesforce.com/content/learn/modules/prompt-builder-basics/build-a-field-generation-prompt-template)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Prompt Builder Basics**](../README.md) · [⬅️ Previous **2️⃣ Create and Ground Prompt Templates**](../02-create-and-ground-prompt-templates/README.md) · [↪️ Next **4️⃣ Review, Revise, and Save Prompt Templates**](../04-review-revise-and-save-prompt-templates/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
