# Superbadge: Prompt Builder Templates

> [!NOTE]
>
> Study guide for the Trailhead superbadge [Superbadge: Prompt Builder Templates](https://trailhead.salesforce.com/content/learn/superbadges/superbadge_prompt_builder_templates_sbu) · 4 sections · 30 quiz questions · ~1 hr 40 mins · +2,600 Points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Get Hands On With Prompt Builder**](../README.md) · [⬅️ Previous **3️⃣ Quick Start: Create a Sales Email Prompt Template**](../03-quick-start-create-a-sales-email-prompt-template/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Get Ready for the Superbadge: Prompt Builder Templates](01-get-ready-for-the-superbadge-prompt-builder-templates/README.md) · 10 questions
   - This unit prepares you for the Prompt Builder Templates superbadge. A superbadge is a hands-on skills assessment: you get business requirements and build the solution without step-by-step instructions. The unit explains what the superbadge assesses (configuring Flex, Field Generation, and Sales Email prompt templates, adjusting a flow to use a prompt template, and sending an email from an email prompt template). It lists the recommended prework and explains how to set up the special Developer Edition org. It also introduces the Tranquil Trails Wellness Co. use case. The estimated time is about 25 minutes, and the challenge is worth 500 points.
2. [2️⃣ Translate Text with a Prompt Template and Record-Triggered Flow](02-translate-text-with-a-prompt-template-and-record-triggered-f/README.md) · 10 questions
   - This unit is a hands-on superbadge challenge. Tranquil Trails collects Goals and Interests survey submissions in a custom object called Fitness. The `Survey Input` field holds comments in many languages. Program managers who only speak English need those comments translated automatically. You build a flex prompt template named Translate Survey Input (API name `Translate_Survey_Input`) that takes three inputs: Account, Contact and Fitness. Then you update the partially built record-triggered flow Translate Fitness Survey Input. The flow calls the template through an Action element and writes the AI response into the `Translated Survey Input` field with an Update Records element. Finally, you test with a Fitness record for Latisha Bryce, an Italian client. The challenge is worth 500 points and takes about 25 minutes. It is not step-by-step, so you need to know the concepts well.
3. [3️⃣ Build an AI-Generated Summary of Related Records](03-build-an-ai-generated-summary-of-related-records/README.md) · 2 questions
   - In this unit you build a Prompt Builder field generation feature for Tranquil Trails. Each client survey submission creates a Fitness record related to a Contact, so one client can have many Fitness records. Wellness coaches want a single AI-generated overview of all of a client's Fitness records, stored in a field on the Contact. You create a rich text field `Interest_Summary__c` on Contact. You then build a prompt template named `Summarize_Client_Goals` that can populate that field, using the related list of Fitness records and the contact's first name as dynamic resources. Next you preview the response and make the prompt runnable from the field by updating the Contact Lightning Record Page in the Tranquil Trails app. Finally you test it on Robinette Bullman's Contact record. This is a hands-on superbadge challenge (about 25 minutes, 500 points) with no step-by-step instructions, so you need to know where each feature lives.
4. [4️⃣ Create a Prompt Template for an Engagement Email](04-create-a-prompt-template-for-an-engagement-email/README.md) · 8 questions
   - This unit is a hands-on superbadge challenge. Tranquil Trails wants wellness coaches to quickly create personalized engagement emails that encourage clients toward their wellness goals. You build a Flex-style prompt template in Prompt Builder named Program Recommendation Email that compares a client's fitness interests (Goals) with available programs, supplied by an existing Apex class. You then make sure wellness coach Victoria Bryant can use the Draft with AI feature in the native email activity, and you test it by drafting and sending an email to Robinette Bullman. The challenge is not step-by-step, so you need to apply what you already know about Prompt Builder, resources, merge fields and Apex invocable actions. The unit takes about 25 minutes and is worth 500 points.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Get Ready for the Superbadge: Prompt Builder Templates

- [ ] I can name the three prompt template types configured in this superbadge.
- [ ] I can list the three assessment objectives.
- [ ] I know the three recommended learning items.
- [ ] I know I need the special Developer Edition org and how to connect it to Trailhead.
- [ ] I remember the language must be English in My Personal Information settings.
- [ ] I know the special org has no Data 360, so some features are unavailable.
- [ ] I can describe the Tranquil Trails use case.
- [ ] I know to review the Challenge Help article first.
- [ ] I know the challenge is worth 500 points and takes about 25 minutes.

### Translate Text with a Prompt Template and Record-Triggered Flow

- [ ] I can describe the Tranquil Trails scenario and why English translation is needed.
- [ ] I know the template name, API name and three inputs with their API names.
- [ ] I can explain the key prompt instructions, including the under-255-character limit.
- [ ] I know that the model is not checked but the prompt should be tested.
- [ ] I can describe the flow: Start, Get Account, Get Contact, Translate Survey Input action, Update Translated Survey Input.
- [ ] I remember the three action input values: `{!Get_Account}`, `{!Get_Contact}`, `{!$Record}`.
- [ ] I know not to assign variables manually for the action response.
- [ ] I know the test data for Latisha Bryce and the async workaround for the known error.

### Build an AI-Generated Summary of Related Records

- [ ] Created rich text field `Interest Summary` (`Interest_Summary__c`) on Contact
- [ ] Created prompt template `Summarize Client Goals` (`Summarize_Client_Goals`) as a field generation template for Contact and the Interest Summary field
- [ ] Pasted the marketing prompt text and removed all placeholder text
- [ ] Replaced the Fitness records bracket with the related list resource
- [ ] Replaced the first name bracket with the Contact first name merge field
- [ ] Previewed the template and checked format, tone, emoji bullets and sentence limit
- [ ] Updated the Contact Lightning Record Page for the Tranquil Trails app so the prompt can run from the field
- [ ] Generated and saved the summary on Robinette Bullman's Contact record

### Create a Prompt Template for an Engagement Email

- [ ] Template name Program Recommendation Email and API name `Program_Recommendation_Email`.
- [ ] Recipient object is Contact; no Related Object.
- [ ] Goals = related list of Fitness records for the contact.
- [ ] Programs = output of Apex class `Prompt_Program_Recommendation_Invocable`.
- [ ] Prompt text entered with full sender and recipient names as merge fields.
- [ ] Maximum two programs recommended; singular voice; first-name salutation; no well-wishes.
- [ ] Preview the response before relying on the template.
- [ ] Victoria Bryant can use Draft with AI in the native email activity.
- [ ] Test email sent to Robinette Bullman using the template.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Superbadge: Prompt Builder Templates](https://trailhead.salesforce.com/content/learn/superbadges/superbadge_prompt_builder_templates_sbu)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Get Hands On With Prompt Builder**](../README.md) · [⬅️ Previous **3️⃣ Quick Start: Create a Sales Email Prompt Template**](../03-quick-start-create-a-sales-email-prompt-template/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
