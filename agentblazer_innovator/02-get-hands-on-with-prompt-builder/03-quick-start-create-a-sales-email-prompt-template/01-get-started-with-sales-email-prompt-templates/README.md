# Get Started with Sales Email Prompt Templates

> [!NOTE]
>
> Section 1 of 1 · Project [Quick Start: Create a Sales Email Prompt Template](https://trailhead.salesforce.com/content/learn/projects/quick-start-create-a-sales-email-prompt-template) · original page: [Get Started with Sales Email Prompt Templates](https://trailhead.salesforce.com/content/learn/projects/quick-start-create-a-sales-email-prompt-template/get-started-with-sales-email-prompt-templates)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project. You build a Sales Email prompt template named `Welcome Guest` in Prompt Builder for the fictional Coral Cloud Resorts. A prompt template is a reusable prompt that combines instructions with existing org data. It keeps data secure while it talks to a large language model (LLM). The template creates a request, the LLM generates content, and the LLM sends a response back. You prepare the org by enabling Einstein and Einstein for Sales, and by adding a lookup from Guest Event to External Reservation. Then you write the template, insert merge fields, preview it, and activate it. Finally you use it from a Contact record (Sofia Rodriguez) with Draft with AI to send a welcome email. You do all of this in a special Prompt Builder-Copilot-AI Service Playground that expires, so finish before the expiration date.

---
---

[↩️ Back to **Quick Start: Create a Sales Email Prompt Template**](../README.md)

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

### 1. Learning objectives and concepts

- Create a draft sales email using Prompt Builder.
- Distribute the sales email prompt template so sales users can use it.
- A prompt template is a reusable prompt that keeps data secure while communicating with an LLM. You combine existing data with instructions to build it.
- Flow: the template creates a request, the request goes to an LLM, the LLM generates content, and the response comes back.
- One template can be reused for different products and customers, which saves time for many sales users.

### 2. Playground setup

- The project needs a special, limited-time custom playground (Prompt Builder-Copilot-AI Service Playground) with Einstein AI and sample data. Click Create Playground to get one.
- Note the org expiration date. If it expires before you finish, you lose your work and must start over.
- The org is designed for this badge and may not work for others. It can also be used for Quick Start: Prompt Builder, Quick Start: Agentforce, and Quick Start: Create a Prompt Builder Flex Template.

### 3. Enable Einstein

- In Setup, use Quick Find to open Einstein Setup and make sure the Turn on Einstein toggle is On. It may already be on if you did the Quick Start: Agentforce project.
- Refresh the browser so the new admin settings appear.
- In Setup, open Einstein for Sales and turn on Sales Emails with the toggle.

### 4. Connect Guest Event to External Reservation

- In Object Manager, open Guest Event, then Fields & Relationships, then New.
- Choose Lookup Relationship, click Next, and set Related To to External Reservation. Click Next through the remaining screens and Save, leaving the defaults.
- This lookup lets the email pull in related reservation fields.
- Create a new External Reservation from the External Reservations tab. Set Check-in Date to today, Check-out Date to 5 days later, and Room Type to `Suite`.
- Open the Guest Events tab, then the All Guest Events list view, then GE-00000001. Edit the External Reservation field to select ER-00000004 and Save.

### 5. Create the Welcome Guest template

- In Setup, open Prompt Builder and click New Prompt Template.
- Set Prompt Template Type to Sales Email. Name it `Welcome Guest`, with API Name `Welcome_Guest`.
- Description: This template is used to craft a welcome email for guests, sent once they check in.
- Recipient is Contact. Related Object is Guest Event. Click Next.
- The prompt text sets the role (receptionist at Coral Cloud Resorts), the sender name, phone and email (`{!$Input:Sender.Name}`, `{!$Input:Sender.Phone}`, `{!$Input:Sender.Email}`), the tone (clear, concise, active voice, no filler), and the subject line. It also sets the body format: a title with `{!$Input:Recipient.Name}`, a reservation paragraph, breakfast 6 to 10 AM, wifi `Coral_Cloud_Guests` (password is surname and room number), and a closing that invites inquiries.
- Select the model GPT 4 Omni Mini.
- Writing prompts is a skill that improves with practice.

### 6. Insert merge fields

- Delete the placeholders `Check_in_Date__c`, `Check_out_Date__c` and `Room_Type__c` one at a time. At each cursor position, click +Insert Resource and pick Guest Event > External Reservation > Check-In Date, Check-Out Date, or Room Type.
- The result is a bullet that uses merge fields like `Input:Guest_Event__c.External_Reservation__r.Check_in_Date__c`.
- The template uses merge fields for the contact, the sender (User), and external reservations. Contact and user data live in the Salesforce CRM. Reservations are a related list exposed in the CRM through Data 360 enrichment.
- Click Save.

### 7. Preview and activate

- Click Preview Settings. Set Recipient to Sofia Rodriguez and Related Record to GE-00000001, then click Preview.
- Click View Rendered Response to review the Resolution (the prompt with merge fields filled in) and the Response (the LLM output).
- Click Activate. This step is required so users can use the template in the org.

### 8. Distribute and verify

- Open Contacts and find Sofia Rodriguez. In the Activity section, click the arrow next to Email and select her email address.
- In the email draft, click Draft with AI. In the pre-made instructions box, select the `Welcome Guest` template.
- Select GE-00000001 and click Continue. After Einstein drafts the message, click Done, then Send.
- Click Verify step in the Challenge section to earn the badge (100 points).


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Prompt template | A reusable prompt that combines instructions with existing data and keeps data secure while communicating with an LLM. |
| Prompt Builder | The Setup tool used to create, preview, and activate prompt templates. |
| LLM | Large language model. It receives the request built from the template and returns the generated content as a response. |
| Sales Email template type | A prompt template type used to draft emails for a Contact (recipient) with a chosen related object. |
| Merge field | A placeholder such as `{!$Input:Recipient.Name}` that is replaced with real record data when the prompt resolves. |
| Lookup relationship | A field that links one record to another. Here it links Guest Event to External Reservation. |
| Resolution | The preview view that shows the prompt with merge fields replaced by actual data. |
| Draft with AI | The button in the email composer that lets a user pick an activated prompt template to draft an email with Einstein. |
| Data 360 enrichment | The way reservation data is exposed in the CRM as a related list for use in the template. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain what a prompt template is and the request, LLM, response flow.
- [ ] Get a Prompt Builder-Copilot-AI Service Playground and note its expiration date.
- [ ] Turn on Einstein in Einstein Setup and Sales Emails in Einstein for Sales.
- [ ] Create the Guest Event lookup to External Reservation and link ER-00000004 to GE-00000001.
- [ ] Create the Sales Email template `Welcome Guest` (`Welcome_Guest`) with Contact as recipient and Guest Event as related object.
- [ ] Insert the three External Reservation merge fields: Check-In Date, Check-Out Date, and Room Type.
- [ ] Choose GPT 4 Omni Mini, then save, preview with Sofia Rodriguez and GE-00000001, and activate.
- [ ] Send the email from Sofia's Contact record using Draft with AI.
- [ ] Click Verify step to finish the challenge.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is a prompt template?

- [x] **A. A reusable prompt that combines instructions with existing data and securely communicates with an LLM** ✅
- [ ] B. A Flow that sends emails automatically
- [ ] C. A report type for AI usage
- [ ] D. A page layout for Contacts

**Answer:** A

> [!TIP]
>
> **Why:** A prompt template is a reusable prompt that combines instructions with data and keeps data secure while talking to an LLM. The other options describe unrelated features.

### Question 2

Which Prompt Template Type do you select for this project?

- [ ] A. Field Generation
- [x] **B. Sales Email** ✅
- [ ] C. Record Summary
- [ ] D. Flex

**Answer:** B

> [!TIP]
>
> **Why:** The Welcome Guest template is a Sales Email template, with Contact as the recipient.

### Question 3

Why do you create a lookup from Guest Event to External Reservation?

- [x] **A. To let the template pull reservation fields such as check-in date and room type into the email** ✅
- [ ] B. To enable Einstein
- [ ] C. To make the template active
- [ ] D. To choose the LLM model

**Answer:** A

> [!TIP]
>
> **Why:** The lookup lets the Guest Event related object expose External Reservation fields as merge fields.

### Question 4

Which Related Object is chosen for the Welcome Guest template?

- [ ] A. Contact
- [ ] B. User
- [x] **C. Guest Event** ✅
- [ ] D. External Reservation

**Answer:** C

> [!TIP]
>
> **Why:** Related Object is Guest Event. Contact is the recipient. Reservation fields are reached through the lookup on Guest Event.

### Question 5

Which settings must be enabled before building the template?

- [x] **A. Turn on Einstein in Einstein Setup** ✅
- [x] **B. Turn on Sales Emails in Einstein for Sales** ✅
- [ ] C. Enable Experience Cloud
- [ ] D. Enable Multi-Factor Authentication

**Answer:** A, B

> [!TIP]
>
> **Why:** Einstein must be turned on in Einstein Setup, and Sales Emails must be turned on in Einstein for Sales. Experience Cloud and MFA are not required.

### Question 6

What does the Resolution show in the rendered preview?

- [ ] A. The LLM's final reply only
- [x] **B. The prompt with merge fields replaced by actual record data** ✅
- [ ] C. A list of errors
- [ ] D. The model's token usage

**Answer:** B

> [!TIP]
>
> **Why:** Resolution is the prompt after merge fields are resolved, such as Sofia Rodriguez and the reservation dates. Response is the LLM output.

### Question 7

What must you do so sales users can use the template from the email composer?

- [x] **A. Click Activate on the template** ✅
- [ ] B. Only save it
- [ ] C. Clone it into a Flex template
- [ ] D. Delete the placeholders

**Answer:** A

> [!TIP]
>
> **Why:** Activating the template is required for users to select it in the org. Saving alone does not make it available.

### Question 8

Where do users start to send a drafted welcome email to Sofia Rodriguez?

- [x] **A. Open her Contact record, click the Email arrow in Activity, then Draft with AI** ✅
- [ ] B. Open the Prompt Builder preview and click Send
- [ ] C. Run Einstein Setup
- [ ] D. Open the External Reservation record

**Answer:** A

> [!TIP]
>
> **Why:** On the Contact record, Activity > Email opens the composer, where Draft with AI lets the user pick the Welcome Guest template and the GE-00000001 guest event.

### Question 9

What happens if the playground expires before you finish the badge?

- [ ] A. Nothing; work is kept
- [x] **B. You lose access to your work and must start over** ✅
- [ ] C. It extends automatically
- [ ] D. Points are doubled

**Answer:** B

> [!TIP]
>
> **Why:** The playground is time-limited. If it expires before you complete everything, your work is lost and you must start over.

### Question 10

Which model is selected for the template in this project?

- [x] **A. GPT 4 Omni Mini** ✅
- [ ] B. Claude
- [ ] C. Gemini
- [ ] D. Any model is fine because none is offered

**Answer:** A

> [!TIP]
>
> **Why:** The instructions say to select GPT 4 Omni Mini under Models.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | A |
| 4 | C |
| 5 | A, B |
| 6 | B |
| 7 | A |
| 8 | A |
| 9 | B |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get Started with Sales Email Prompt Templates](https://trailhead.salesforce.com/content/learn/projects/quick-start-create-a-sales-email-prompt-template/get-started-with-sales-email-prompt-templates)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Quick Start: Create a Sales Email Prompt Template**](../README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
