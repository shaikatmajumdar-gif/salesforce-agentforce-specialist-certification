# Create a Prompt Template for an Engagement Email

> [!NOTE]
>
> Section 4 of 4 · Superbadge [Superbadge: Prompt Builder Templates](https://trailhead.salesforce.com/content/learn/superbadges/superbadge_prompt_builder_templates_sbu) · original page: [Create a Prompt Template for an Engagement Email](https://trailhead.salesforce.com/content/learn/superbadges/superbadge_prompt_builder_templates_sbu/superbadge_prompt_builder_sbu_3)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on superbadge challenge. Tranquil Trails wants wellness coaches to quickly create personalized engagement emails that encourage clients toward their wellness goals. You build a Flex-style prompt template in Prompt Builder named Program Recommendation Email that compares a client's fitness interests (Goals) with available programs, supplied by an existing Apex class. You then make sure wellness coach Victoria Bryant can use the Draft with AI feature in the native email activity, and you test it by drafting and sending an email to Robinette Bullman. The challenge is not step-by-step, so you need to apply what you already know about Prompt Builder, resources, merge fields and Apex invocable actions. The unit takes about 25 minutes and is worth 500 points.

---
---

[↩️ Back to **Superbadge: Prompt Builder Templates**](../README.md) · [⬅️ Previous **3️⃣ Build an AI-Generated Summary of Related Records**](../03-build-an-ai-generated-summary-of-related-records/README.md)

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

### 1. Business scenario and goal

- Tranquil Trails wants wellness coaches to easily create engaging, personalized emails that keep clients working toward wellness goals.
- The system compares client information (interests) with available programs to suggest activities and offerings aligned with client interests.
- This saves coaches from manually sorting through interest and program records.

### 2. Template setup requirements

- Create a prompt template named Program Recommendation Email with API name `Program_Recommendation_Email`; the description can be any text reflecting the template's purpose.
- The template is for personalized email drafts for common sales scenarios (a sales email template type).
- Specify the Contact object for the Recipient.
- Do not configure a Related Object.
- The template references the client's interests and preferences (related Fitness records of the contact) to generate a personalized email.

### 3. Apex class resource

- An Apex class already exists in the org: Program_Recommendation, with API name `Prompt_Program_Recommendation_Invocable`.
- It uses just a few lines of code to dynamically generate personalized program suggestions based on a client's fitness interests.
- In the prompt, the Programs section inserts the output of this Apex class (an Apex resource), so the model receives the current active programs as a JSON object tagged :Programs.

### 4. Prompt instructions content

- The prompt opens by setting the persona: a wellness specialist from Tranquil Trails who is the sender, using the sender's full name, writing to an individual client using the recipient's full name. Insert these as merge fields for the sender (User) and recipient (Contact) names.
- Instruction rules: do not add information not provided; avoid well-wish phrases like 'I hope this email finds you well'; use clear, concise, active voice without filler.
- Email must include: a subject line designed to increase open rate related to the body; salutation with only the recipient's first name; singular voice ('I', not 'we'); a check-in follow-up that encourages progress; enthusiasm via intensifiers with limited exclamation points; casual tone with contractions and addressing the recipient directly, without discourse markers.
- Two reference sets: :Goals (the recipient's interests, inserted as the related list of all Fitness records for the contact) and :Programs (the current active programs from the Apex class).
- The email should identify a maximum of two programs of key interest, based on Goals and available Programs.
- Use the provided instructions exactly in the Prompt Template Workspace, including the full names where specified.

### 5. Testing and enabling Draft with AI

- Preview the response in Prompt Builder to confirm the model runs as expected and the template is ready for use.
- Make sure wellness coach Victoria Bryant can select the Draft with AI feature in the native email activity (for example, through the necessary permissions and email composer setup).
- Test as a user would by sending an email to Robinette Bullman using the Program Recommendation Email template; you do not need to log in as Victoria.
- The results can be shared with marketing and sales teams to show Prompt Builder's time savings.

### 6. Challenge logistics

- Superbadges are not step-by-step challenges; they require higher skill and more time.
- You complete the challenge in your own hands-on org via Launch.
- Challenge worth +500 points; resource: Salesforce Help, Prompt Builder Templates Superbadge: Trailhead Challenge Help.
- Redesigned superbadges include a Get Ready for Superbadge unit; earlier progress is honored but the badge may look incomplete until it is done.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Prompt Builder | Salesforce tool for creating, testing and managing prompt templates that ground generative AI in CRM data. |
| Prompt template | A reusable set of instructions with merge fields and resources sent to a large language model to generate a response. |
| Sales email template | A prompt template type used to draft personalized emails to a recipient, available through Draft with AI in the email composer. |
| Recipient object | The object (here Contact) whose record supplies data for the template when drafting an email. |
| Related Object | An optional additional object for context; not configured in this challenge. |
| Apex resource (invocable) | An Apex class exposed as an invocable action that a prompt template calls to inject dynamic data, here `Prompt_Program_Recommendation_Invocable`. |
| Draft with AI | Feature in the native email activity composer that lets users generate an email draft from a prompt template. |
| Grounding | Supplying relevant CRM data (such as Fitness records and programs) in the prompt so output is accurate and specific. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Prompt template workspace text (structure)

```text
You are a wellness specialist from a company called Tranquil Trails and the sender of this email, {!$User.FirstName} {!$User.LastName}. You are writing an email to an individual client, {!$Input:Recipient.Name}.
Instructions: """
Follow these instructions precisely. Don't add any information not provided.
...
### Goals
{!$Input:Recipient.Fitness__r}  (related list of Fitness records)
### Programs
{!$Apex:Program_Recommendation}
"""

Note: merge field syntax above is illustrative. Insert the resources using the Insert Resource picker so the exact API names are correct.
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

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

## 📝 Quiz

### Question 1

What name and API name must the prompt template have?

- [x] **A. Program Recommendation Email / `Program_Recommendation_Email`** ✅
- [ ] B. Program Recommendation / `Prompt_Program_Recommendation_Invocable`
- [ ] C. Engagement Email / `Engagement_Email`
- [ ] D. Program Recommendation Email / `Program_Recommendation`

**Answer:** A

> [!TIP]
>
> **Why:** The challenge specifies the name Program Recommendation Email with API name `Program_Recommendation_Email`. `Prompt_Program_Recommendation_Invocable` is the Apex class API name.

### Question 2

Which object should be set as the Recipient, and how should Related Object be handled?

- [x] **A. Contact as Recipient; no Related Object** ✅
- [ ] B. Account as Recipient; Contact as Related Object
- [ ] C. Lead as Recipient; no Related Object
- [ ] D. Contact as Recipient; Fitness as Related Object

**Answer:** A

> [!TIP]
>
> **Why:** The Recipient is Contact and you must not configure a Related Object. Fitness records are brought in as a related list of the contact.

### Question 3

What does the Apex class Program_Recommendation provide to the prompt?

- [ ] A. The list of the recipient's Fitness records
- [ ] B. The sender's full name
- [x] **C. Current active programs as JSON, tagged :Programs** ✅
- [ ] D. The email subject line

**Answer:** C

> [!TIP]
>
> **Why:** The Apex class dynamically generates program suggestions and supplies active programs as a JSON object used in the Programs section.

### Question 4

Which data populates the Goals section of the prompt?

- [ ] A. The Apex class output
- [x] **B. The related list of all Fitness records for the contact** ✅
- [ ] C. The sender's User record
- [ ] D. The Account's Opportunities

**Answer:** B

> [!TIP]
>
> **Why:** The Goals section inserts the related list of all Fitness records for this contact, representing the client's interests.

### Question 5

Which of these are requirements in the email instructions? (Select all that apply.)

- [x] **A. Salutation contains only the recipient's first name** ✅
- [ ] B. Refer to the sender as 'we'
- [x] **C. Mention at most two programs** ✅
- [x] **D. Avoid well-wish phrases like 'I hope this email finds you well'** ✅

**Answer:** A, C, D

> [!TIP]
>
> **Why:** The instructions require first-name-only salutation, a maximum of two programs and no well-wishes. The sender must be referred to in the singular ('I'), not 'we'.

### Question 6

How should you test the template as a user would?

- [ ] A. Log in as Victoria and email any lead
- [x] **B. Send an email to Robinette Bullman using the Program Recommendation Email template via Draft with AI** ✅
- [ ] C. Run an Apex test only
- [ ] D. Schedule a flow

**Answer:** B

> [!TIP]
>
> **Why:** The challenge says to send an email to Robinette Bullman using the template; you do not need to log in as Victoria, but she must be able to select Draft with AI.

### Question 7

What tone does the prompt require?

- [ ] A. Formal with discourse markers
- [x] **B. Casual with contractions, enthusiastic via intensifiers, limited exclamation points** ✅
- [ ] C. Neutral with many exclamation points
- [ ] D. Apologetic and lengthy

**Answer:** B

> [!TIP]
>
> **Why:** The prompt asks for a casual tone using contractions, enthusiasm through intensifiers, limited exclamation points, and no discourse markers.

### Question 8

What is the business benefit of this template?

- [ ] A. It replaces the need for client records
- [x] **B. It saves coaches time sorting interest and program records manually and drafting individual emails** ✅
- [ ] C. It automatically deletes outdated programs
- [ ] D. It translates client records into other languages

**Answer:** B

> [!TIP]
>
> **Why:** The scenario states coaches save time by not manually sifting through interests and programs; translation was a prior template in the superbadge.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | A |
| 3 | C |
| 4 | B |
| 5 | A, C, D |
| 6 | B |
| 7 | B |
| 8 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create a Prompt Template for an Engagement Email](https://trailhead.salesforce.com/content/learn/superbadges/superbadge_prompt_builder_templates_sbu/superbadge_prompt_builder_sbu_3)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Superbadge: Prompt Builder Templates**](../README.md) · [⬅️ Previous **3️⃣ Build an AI-Generated Summary of Related Records**](../03-build-an-ai-generated-summary-of-related-records/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
