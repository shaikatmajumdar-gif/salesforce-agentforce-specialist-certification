# Prompt Builder Basics

> [!NOTE]
>
> Study guide for the Trailhead module [Prompt Builder Basics](https://trailhead.salesforce.com/content/learn/modules/prompt-builder-basics) · 4 sections · 38 quiz questions · ~45 mins · +400 Points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Explore Salesforce AI**](../README.md) · [⬅️ Previous **3️⃣ Prompt Fundamentals**](../03-prompt-fundamentals/README.md) · [↪️ Next **5️⃣ The Agentforce Trust Layer**](../05-the-agentforce-trust-layer/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Get to Know Prompt Builder](01-get-to-know-prompt-builder/README.md) · 9 questions
   - This unit introduces Prompt Builder, the Salesforce tool for securely building, testing, and fine-tuning reusable prompt templates. It explains why specific, context-rich prompts give better results from large language models (LLMs). It then covers the four prompt template types (Sales Email, Field Generation, Record Summary, and Flex). It ends with how the Einstein Trust Layer protects your data through masking, encryption in transit, and zero retention.
2. [2️⃣ Create and Ground Prompt Templates](02-create-and-ground-prompt-templates/README.md) · 9 questions
   - This unit shows how a Salesforce admin, Linda Rosenberg at Cloud Kicks, uses Prompt Builder to create a Sales Email prompt template and ground it with CRM data. You start with a hard-coded prompt for one sender and one recipient. You then make it reusable by adding merge fields (Sender and Recipient resources). Finally, you add an Apex class that supplies logic, here finding a local event close to a contact. Grounding means making a prompt specific by giving it context and data. Resources (merge fields, Apex, Flow) let Prompt Builder access Salesforce data securely.
3. [3️⃣ Build a Field Generation Prompt Template](03-build-a-field-generation-prompt-template/README.md) · 10 questions
   - This unit shows how to use Prompt Builder to create a field generation prompt template, which returns an LLM-generated response to a specific field on a record. You follow Linda, an admin at Cloud Kicks. She builds a `Case Comments Summary` template and connects it to a Case AI Summary field in Lightning App Builder (LAB), so an Einstein button generates a case summary. She then adds a Template-Triggered Prompt Flow to feed real-time case comment data into the prompt. Finally, she builds a Flex prompt template for cases that Field Generation can't handle, because Flex lets you define your own inputs, up to five.
4. [4️⃣ Review, Revise, and Save Prompt Templates](04-review-revise-and-save-prompt-templates/README.md) · 10 questions
   - This unit explains how to test, review, revise and save a prompt template in Prompt Builder. Using the example of Linda, a Salesforce admin at Cloud Kicks who drafts a Flex prompt template for a sales email, it covers the Prompt Template Workspace sections (Prompt, Resolved Prompt, Response), how to read a resolved prompt and a generated response, seven considerations for guarding against inaccurate, toxic or biased output, and how to save a new version or new template and activate it. It ends with the reminder that users must act as the "human in the loop" and review responses before using them.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Get to Know Prompt Builder

- [ ] I can explain why specific, context-rich prompts are more effective.
- [ ] I can describe what Prompt Builder is used for.
- [ ] I can name the four template types (Sales Email, Field Generation, Record Summary, Flex) and what each does.
- [ ] I can list how templates access Salesforce data (merge fields, Flow, Data 360, Apex).
- [ ] I can explain how the Einstein Trust Layer masks data, encrypts in transit, and applies zero retention.

### Create and Ground Prompt Templates

- [ ] I can define grounding as giving a prompt context and specificity.
- [ ] I know the add-ons needed (Einstein for Sales, Platform, or Service) and that Einstein for Sales must be enabled in Setup.
- [ ] I can describe what the Prompt Builder Explore page shows and how to start a new template.
- [ ] I can list the template type setup values for the sales email example, including Recipient: Contact and Related Object: Account.
- [ ] I know the Resources picklist options for sales email: Current Organization, Sender, Recipient, and Apex.
- [ ] I can read merge field syntax such as {!$Input:Recipient.MailingCity}.
- [ ] I know when to use Apex (SOQL, external API, JSON, filtering) and the requirements for the invocable method.
- [ ] I can insert Apex output with {!$Apex:ContactEvents.Prompt}.

### Build a Field Generation Prompt Template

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

### Review, Revise, and Save Prompt Templates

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

## 🔗 Source

- [Prompt Builder Basics](https://trailhead.salesforce.com/content/learn/modules/prompt-builder-basics)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Explore Salesforce AI**](../README.md) · [⬅️ Previous **3️⃣ Prompt Fundamentals**](../03-prompt-fundamentals/README.md) · [↪️ Next **5️⃣ The Agentforce Trust Layer**](../05-the-agentforce-trust-layer/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
