# Create and Ground Prompt Templates

> [!NOTE]
>
> Section 2 of 4 · Module [Prompt Builder Basics](https://trailhead.salesforce.com/content/learn/modules/prompt-builder-basics) · original page: [Create and Ground Prompt Templates](https://trailhead.salesforce.com/content/learn/modules/prompt-builder-basics/create-and-ground-prompt-templates)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how a Salesforce admin, Linda Rosenberg at Cloud Kicks, uses Prompt Builder to create a Sales Email prompt template and ground it with CRM data. You start with a hard-coded prompt for one sender and one recipient. You then make it reusable by adding merge fields (Sender and Recipient resources). Finally, you add an Apex class that supplies logic, here finding a local event close to a contact. Grounding means making a prompt specific by giving it context and data. Resources (merge fields, Apex, Flow) let Prompt Builder access Salesforce data securely.

---
---

[↩️ Back to **Prompt Builder Basics**](../README.md) · [⬅️ Previous **1️⃣ Get to Know Prompt Builder**](../01-get-to-know-prompt-builder/README.md) · [↪️ Next **3️⃣ Build a Field Generation Prompt Template**](../03-build-a-field-generation-prompt-template/README.md)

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

### 1. What grounding is and why it matters

- Grounding provides context and specificity to a prompt so the generated response is relevant. A specific template is a grounded template.
- A hard-coded prompt (one named sender, one named recipient) is fine for one-time use. A prompt template must work for any sender and recipient, so it needs CRM data pulled in automatically.
- Merge fields, Apex, and Flow are the resources that let Prompt Builder securely access Salesforce data to ground a prompt.

### 2. Prerequisites and the Prompt Builder Explore page

- To create a sales email prompt template, your org needs the Einstein for Sales, Einstein for Platform, or Einstein for Service add-on, and you must enable Einstein for Sales in Setup.
- Open Prompt Builder from Setup. The first page is the Explore page. It has guidance on Prompt Builder features and access to walkthroughs and examples. It lists all existing prompt templates with their type, category, and status, and lets you edit and delete templates.
- You create a template from the Explore page with the New Prompt Template button.
- Have a clear goal before you set up a template. Think about who the customers are and what the sales team wants them to see.

### 3. Template type setup for the sales email

- Prompt Template Type: Sales Email.
- Prompt Template Name: Invite Customer to Local Product Event.
- API Name: Invite_Customer_to_Local_Product_Event.
- Template Description: Email customer to invite to local product event.
- Recipient: Contact. The email may go to any Cloud Kicks contact.
- Related Object: Account.

### 4. Drafting and adding merge fields

- You draft and ground the prompt in the Prompt Template Workspace. The first draft names the sender, the recipient, their titles and company, the event, a word limit (no more than 70 words), the benefits of attending, and an offer to chat further at the event or online.
- In the workspace, use the Resources picklist to choose a resource type. For sales email templates the options include Current Organization, Sender, and Recipient.
- Selecting Sender and Recipient lets you pick fields such as title, name, and company. These replace hard-coded values with merge fields.
- The merge field syntax is {!$Input:Sender.Title}, {!$Input:Sender.Name}, {!$Input:Sender.CompanyName}, {!$Input:Recipient.Name}, {!$Input:Recipient.Title}, and {!$Input:Recipient.MailingCity}. The {!$Resource} syntax in the module makes it easy to copy and paste text into the workspace.
- Merge fields alone are not enough for the event name and date. 'Floating on Clouds' is a nationwide event with local events by city, so the template needs logic to find the right local event. Options include Apex or Template-Triggered Prompt Flows.

### 5. Adding Apex to a prompt template

- Use Apex when you want data from a SOQL query or an external API, well-formatted JSON, or programmatic data filtering.
- Linda creates an Apex class named `ContactEvents` in the Developer Console. It finds events close to a given contact and returns the event name, subject, location, and start time.
- The class has a method annotated with `InvocableMethod`. The method must accept `List<Request>`, where the inputs defined in the `Request` class match the inputs within the prompt. The method must also be labeled with the `CapabilityType` that matches the template type.
- After the class exists, Apex appears as a resource in the Prompt Template Workspace. Add it with Resources, then Apex.
- The updated prompt removes the hard-coded event and adds: Add the following event information to the email: {!$Apex:ContactEvents.Prompt}. The Apex class now returns an event close to the specified contact.

### 6. Further resources

- Salesforce Help: Ground with Apex Merge Fields.
- Salesforce Help: Set Up Sales Emails.
- Trailhead: Prompt Fundamentals.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Grounding | Providing context and specificity, such as CRM data, to a prompt so responses are relevant and accurate. |
| Prompt Builder | The Setup tool for creating, editing, and managing prompt templates. |
| Explore page | The first page in Prompt Builder. It has guidance, walkthroughs, examples, and a list of existing templates with type, category, and status. |
| Prompt Template Workspace | The area where you draft and ground a prompt and add resources. |
| Merge field | A placeholder such as {!$Input:Recipient.Name} that is replaced with Salesforce record data. |
| Resources picklist | The workspace picklist for choosing what to insert into a prompt. For sales email it includes Current Organization, Sender, Recipient, and Apex. |
| Recipient | The object (here Contact) that the email is sent to. |
| Related Object | An additional object the template relates to (here Account). |
| InvocableMethod | An Apex annotation. In prompt templates, it marks the method that accepts `List<Request>` and supplies data to the prompt. |
| CapabilityType | The label on the invocable method that must match the prompt template type. |
| Template-Triggered Prompt Flow | A Flow-based way to add logic and data to a prompt template, as an alternative to Apex. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Prompt template grounded with merge fields and Apex

```text
You’re a {!$Input:Sender.Title} and your name is {!$Input:Sender.Name} from {!$Input:Sender.CompanyName}. Your prospect is {!$Input:Recipient.Name}, a {!$Input:Recipient.Title}. They are based in {!$Input:Recipient.MailingCity}.

In the email, invite the prospect to attend an event for customers of Cloud Kicks new and old to network and preview upcoming products, in no more than 70 words. Explain to the prospect the possible benefits of attending the event and mention that you would be happy to chat with them further at the event or online if they need more information.

Add the following event information to the email: {!$Apex:ContactEvents.Prompt}.
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can define grounding as giving a prompt context and specificity.
- [ ] I know the add-ons needed (Einstein for Sales, Platform, or Service) and that Einstein for Sales must be enabled in Setup.
- [ ] I can describe what the Prompt Builder Explore page shows and how to start a new template.
- [ ] I can list the template type setup values for the sales email example, including Recipient: Contact and Related Object: Account.
- [ ] I know the Resources picklist options for sales email: Current Organization, Sender, Recipient, and Apex.
- [ ] I can read merge field syntax such as {!$Input:Recipient.MailingCity}.
- [ ] I know when to use Apex (SOQL, external API, JSON, filtering) and the requirements for the invocable method.
- [ ] I can insert Apex output with {!$Apex:ContactEvents.Prompt}.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

True or false: Grounding is a technique used to provide context and specificity to prompt responses.

- [x] **A. True** ✅
- [ ] B. False

**Answer:** A

> [!TIP]
>
> **Why:** Grounding makes a prompt specific by supplying context and CRM data, so it is true.

### Question 2

In a sales email prompt template, which resource provides merge fields like Name, Title, and MailingCity to personalize the email for each customer?

- [ ] A. Sender
- [ ] B. Grounding
- [x] **C. Recipient** ✅
- [ ] D. ChatGPT-4 Prompt

**Answer:** C

> [!TIP]
>
> **Why:** Recipient exposes fields of the person receiving the email, such as Name, Title, and MailingCity. Sender covers the person sending the email. Grounding is a technique, not a resource. ChatGPT-4 Prompt is not a resource.

### Question 3

Which add-on is needed to create a sales email prompt template? Select all that apply.

- [x] **A. Einstein for Sales** ✅
- [x] **B. Einstein for Platform** ✅
- [x] **C. Einstein for Service** ✅
- [ ] D. Marketing Cloud Account Engagement

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The org needs Einstein for Sales, Einstein for Platform, or Einstein for Service. You must also enable Einstein for Sales in Setup. Account Engagement is not listed.

### Question 4

Why did Linda replace the names in her first draft with merge fields?

- [ ] A. To make the prompt shorter than 70 words
- [x] **B. So the template works for any sender and recipient instead of one hard-coded pair** ✅
- [ ] C. So the template can be deleted from the Explore page
- [ ] D. Because merge fields send the email automatically

**Answer:** B

> [!TIP]
>
> **Why:** A hard-coded prompt only fits one sender and recipient. Merge fields pull in CRM data so the template is reusable.

### Question 5

Which Recipient and Related Object did Linda choose for the template?

- [ ] A. Recipient: Account; Related Object: Contact
- [ ] B. Recipient: Lead; Related Object: Opportunity
- [x] **C. Recipient: Contact; Related Object: Account** ✅
- [ ] D. Recipient: User; Related Object: Case

**Answer:** C

> [!TIP]
>
> **Why:** The email may go to any Cloud Kicks contact, so Contact is the recipient and Account is the related object.

### Question 6

Why were merge fields not enough for the event name and date?

- [ ] A. Merge fields cannot reference the Sender
- [x] **B. The event is local to each customer's city, so the template needs logic to find the right event** ✅
- [ ] C. Merge fields only work in Flow
- [ ] D. Prompt Builder does not allow dates

**Answer:** B

> [!TIP]
>
> **Why:** Floating on Clouds is a nationwide event with local events by city. Choosing the right one needs logic such as Apex or a Template-Triggered Prompt Flow.

### Question 7

Which requirements apply to the Apex class used in a prompt template? Select all that apply.

- [x] **A. It has a method annotated with `InvocableMethod`** ✅
- [x] **B. The method accepts `List<Request>` with inputs matching the prompt inputs** ✅
- [x] **C. The method is labeled with the `CapabilityType` matching the template type** ✅
- [ ] D. It must be written as a Lightning web component

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The invocable method must accept `List<Request>` matching the prompt inputs and carry the `CapabilityType` for the template type. An LWC is not involved.

### Question 8

Which scenarios suit Apex in a prompt template? Select all that apply.

- [x] **A. Using data from a SOQL query** ✅
- [x] **B. Using data from an external API** ✅
- [x] **C. Generating well-formatted JSON or programmatic data filtering** ✅
- [ ] D. Choosing the template's API Name

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Apex suits SOQL data, external API data, JSON formatting, and programmatic filtering. The API Name is set in the template type setup.

### Question 9

What syntax inserts the output of the `ContactEvents` Apex class into the prompt?

- [ ] A. {!$Input:ContactEvents}
- [x] **B. {!$Apex:ContactEvents.Prompt}** ✅
- [ ] C. {!$Flow:ContactEvents}
- [ ] D. {!Recipient.ContactEvents}

**Answer:** B

> [!TIP]
>
> **Why:** Apex resources use the `{!$Apex:ClassName.Prompt}` form, so it is `{!$Apex:ContactEvents.Prompt}`. `$Input` is used for Sender and Recipient fields.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | C |
| 3 | A, B, C |
| 4 | B |
| 5 | C |
| 6 | B |
| 7 | A, B, C |
| 8 | A, B, C |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create and Ground Prompt Templates](https://trailhead.salesforce.com/content/learn/modules/prompt-builder-basics/create-and-ground-prompt-templates)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Prompt Builder Basics**](../README.md) · [⬅️ Previous **1️⃣ Get to Know Prompt Builder**](../01-get-to-know-prompt-builder/README.md) · [↪️ Next **3️⃣ Build a Field Generation Prompt Template**](../03-build-a-field-generation-prompt-template/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
