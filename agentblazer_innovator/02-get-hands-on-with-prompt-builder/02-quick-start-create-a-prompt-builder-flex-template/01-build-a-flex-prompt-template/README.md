# Build a Flex Prompt Template

> [!NOTE]
>
> Section 1 of 2 · Project [Quick Start: Create a Prompt Builder Flex Template](https://trailhead.salesforce.com/content/learn/projects/quick-start-create-prompt-builder-flex-template) · original page: [Build a Flex Prompt Template](https://trailhead.salesforce.com/content/learn/projects/quick-start-create-prompt-builder-flex-template/build-a-flex-prompt-template)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit walks you through building a Flex prompt template in Prompt Builder for a Coral Cloud Resorts "New Guest Newsletter". You set up a custom playground with Einstein AI, turn on Einstein, create two test Experience records, create a Flex template with two object inputs (Reservation and Experience), paste in a starter prompt, replace placeholder text with merge fields, choose a model, save, and test with Preview. The preview only shows one event, which sets up the next step: using a flow to bring in more experiences. Flex templates have no predefined entry points, so you can use any object and apply the result wherever you want, such as PDFs, social posts, newsletters, emails, or record fields, via Apex, Flow, REST API, or Agentforce.

---
---

[↩️ Back to **Quick Start: Create a Prompt Builder Flex Template**](../README.md) · [↪️ Next **2️⃣ Add a Flow to Your Prompt Template**](../02-add-a-flow-to-your-prompt-template/README.md)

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

### 1. What a Flex prompt template is

- Flex templates automate text creation for PDFs, social media posts, newsletters, emails, record fields, and more using Einstein generative AI and an LLM.
- Unlike Sales Email or Field Generation templates, Flex templates have no predefined entry points. You can select any object in your org and apply the finished prompt wherever you want.
- Flex templates work with Apex, Flow, REST API, and Agentforce.
- API names matter because they are used when the template is called from Apex or Flow.
- Learning objectives: create a Flex template in Prompt Builder, and create a Template-Triggered Prompt Flow to use in a Flex template (the flow part comes after this unit's steps).

### 2. Playground and Einstein setup

- The project needs a special, limited-time custom Prompt Builder-Copilot-AI Service playground that contains Einstein AI and sample data. Click Create Playground and note the expiration date.
- If the org expires before you finish, you lose your work and must start over.
- In Setup, search Einstein Setup and make sure the Turn on Einstein toggle is On. Then refresh the browser to reveal the new admin settings.
- Recommended prerequisites: Prompt Fundamentals, Prompt Builder Basics, Flow Builder Basics.

### 3. Adding Experience test data

- Open App Launcher, search Experience, open Experiences, click New.
- Record 1: Family Karaoke Night, Activity Level Low, Capacity 50, Default Start Time 6:00 PM, Duration 2, Location Melody Lounge, Type Family & Kids' Activities. Click Save & New.
- Record 2: Sunrise Yoga, Activity Level Medium, Capacity 35, Default Start Time 7:00 AM, Duration 1, Location Cocoa Shore, Type Fitness & Exercise. Click Save.
- Each record also gets a Description (provided in the project text).

### 4. Creating the Flex template

- In Setup, Quick Find prompt, then open Prompt Builder and click New Prompt Template.
- Prompt Template Type: Flex. Name: New Guest Newsletter. API Name: New_Guest_Newsletter. Description: Newsletter for incoming resort guests.
- Input 1: Name Reservation, API Name Reservation, Source Type Object, Object External Reservation.
- Input 2: Name Experience, API Name Experience, Source Type Object, Object Experience.
- Click Next to open the Prompt workspace.

### 5. Writing the prompt and adding merge fields

- The starter prompt casts the model as the Director of Fun at Coral Cloud Resorts writing a welcome newsletter. It limits the newsletter to three paragraphs, lists reservation details, asks for a bulleted list of experiences, requires clear active-voice conversational language, forbids negative traits, and ends with a call to action to visit the website.
- Merge fields are the text in curly braces. Delete each placeholder and use Insert Resource to replace it.
- {the new guest} becomes Reservation > External Guest > First Name. {Check-in Date} becomes Reservation > Check-in Date. {Check-out Date} becomes Reservation > Check-out Date. {Room Type} becomes Reservation > Room Type.
- {Experience Name} becomes Experience > Experience Name. {Experience Location} becomes Experience > Location. {Experience Details} becomes Experience > Description.
- Prompt Builder can pull data from CRM, Data 360, or external sources (via Data 360) using the Resource picklist.
- Under Models, select OpenAI GPT 4 Omni Mini, then click Save.
- Resolved merge fields look like Input:Reservation.External_Guest__r.First_Name__c, Input:Reservation.Check_in_Date__c, Input:Experience.Name, Input:Experience.Location__c, and Input:Experience.Description__c.

### 6. Testing with Preview

- Click Preview to open Preview Settings and choose test records for both Reservation and Experience.
- In Reservation type er and select any reservation. In Experience type Sun and select Sunrise Yoga. Click Preview.
- The Generated Response shows how the data personalizes the newsletter.
- Limitation: only one Experience record is passed in, so the newsletter covers one event. A flow is used next to add more experiences and to handle larger data sets.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Flex prompt template | A Prompt Builder template type with no predefined entry points. You choose any objects as inputs and use the result anywhere (Apex, Flow, REST API, Agentforce). |
| Prompt Builder | The Setup tool for creating, testing, and managing prompt templates that use Einstein generative AI. |
| Merge field | A placeholder in a prompt that is replaced with record data, added through Insert Resource. |
| Insert Resource | The Prompt Builder control for picking an input's fields (for example Reservation > Room Type) to insert as merge fields. |
| Preview | Prompt Builder feature that lets you choose test records and see the generated response before use. |
| Template-Triggered Prompt Flow | A flow used with a Flex template to ground it with extra data, such as additional experiences. |
| Custom playground | A limited-time org with Einstein AI and sample data needed for this project. |
| API Name | The unique identifier of the template (for example New_Guest_Newsletter), used when invoking it from Apex or Flow. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Starter prompt with placeholders

```text
You're the Director of Fun at Coral Cloud Resorts writing a newsletter to welcome {the new guest} and inform them of upcoming activities during their stay.
Instructions:
Introduce the resort in a newsletter no longer than three paragraphs.
Check In: {Check-in Date}
Check Out: {Check-out Date}
Room Selection: {Room Type}
Experience Name: {Experience Name}
Experience Location: {Experience Location}
Experience Details: {Experience Details}
End with a call to action for readers to look at our website for these offers.
Now create the newsletter.
```

### Resolved merge fields

```text
Input:Reservation.External_Guest__r.First_Name__c
Input:Reservation.Check_in_Date__c
Input:Reservation.Check_out_Date__c
Input:Reservation.Room_Type__c
Input:Experience.Name
Input:Experience.Location__c
Input:Experience.Description__c
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain how Flex templates differ from Sales Email and Field Generation templates.
- [ ] Recall the two template inputs and their objects: Reservation (External Reservation) and Experience (Experience).
- [ ] Know the template name, API name New_Guest_Newsletter, and type Flex.
- [ ] Be able to replace each placeholder with the right Insert Resource field.
- [ ] Remember to select OpenAI GPT 4 Omni Mini and click Save.
- [ ] Describe how to use Preview with test records and why a single Experience record limits the newsletter.
- [ ] Know that a Template-Triggered Prompt Flow is used next to add more experiences.
- [ ] Remember that the playground is limited-time and that Einstein must be turned on in Einstein Setup.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What best distinguishes a Flex prompt template from Sales Email or Field Generation templates?

- [x] **A. Flex templates have no predefined entry points and can use any object** ✅
- [ ] B. Flex templates can only be used for email
- [ ] C. Flex templates cannot use merge fields
- [ ] D. Flex templates only work with Apex

**Answer:** A

> [!TIP]
>
> **Why:** Flex templates are not tied to a predefined entry point, so you can pick any object and apply the result wherever needed. They support many outputs, merge fields, and Apex, Flow, REST API, and Agentforce.

### Question 2

Which objects are the two inputs of the New Guest Newsletter template?

- [ ] A. Account and Contact
- [x] **B. External Reservation and Experience** ✅
- [ ] C. Lead and Opportunity
- [ ] D. Case and Experience

**Answer:** B

> [!TIP]
>
> **Why:** The Reservation input uses the External Reservation object and the Experience input uses the Experience object.

### Question 3

Why should you choose API names carefully when creating a Flex template?

- [ ] A. They are shown to guests in the newsletter
- [ ] B. They determine the LLM that is used
- [x] **C. They are used in templates that use Apex or Flow** ✅
- [ ] D. They control the preview data

**Answer:** C

> [!TIP]
>
> **Why:** The project states API names are used when the template is called from Apex or Flow.

### Question 4

How do you replace {Check-in Date} in the prompt with a merge field?

- [ ] A. Type Check-in Date inside double braces
- [x] **B. Delete the placeholder, click Insert Resource, and select Reservation > Check-in Date** ✅
- [ ] C. Change the Template Description
- [ ] D. Select a different model

**Answer:** B

> [!TIP]
>
> **Why:** Merge fields are added by deleting the placeholder text and using Insert Resource to select the field from the input.

### Question 5

Which model does the project have you select?

- [x] **A. OpenAI GPT 4 Omni Mini** ✅
- [ ] B. Anthropic Claude
- [ ] C. Gemini Pro
- [ ] D. No model selection is possible

**Answer:** A

> [!TIP]
>
> **Why:** Under Models you select OpenAI GPT 4 Omni Mini and then click Save.

### Question 6

What must be set before the new Prompt Builder admin settings appear?

- [x] **A. Turn on Einstein in Einstein Setup, then refresh the browser** ✅
- [ ] B. Create a Sales Email template
- [ ] C. Deploy a flow
- [ ] D. Install a managed package

**Answer:** A

> [!TIP]
>
> **Why:** You set the Turn on Einstein toggle to On in Einstein Setup and refresh the browser to reveal the new settings.

### Question 7

After previewing with Sunrise Yoga, what limitation do you notice?

- [ ] A. The guest's name is missing
- [x] **B. The newsletter covers only one event, though the resort has several** ✅
- [ ] C. The model can't be changed
- [ ] D. Preview doesn't support Reservation data

**Answer:** B

> [!TIP]
>
> **Why:** Only one Experience record is selected for preview, so only one event is covered. A flow is introduced to add more experiences.

### Question 8

Which are true about the custom playground for this project? (Select all that apply.)

- [x] **A. It is limited-time and has an expiration date** ✅
- [x] **B. If it expires before you finish, you lose your work** ✅
- [ ] C. It works for every Trailhead badge
- [x] **D. It contains Einstein AI and sample data** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** The playground is limited-time, contains Einstein AI and sample data, and losing it means starting over. It is designed for this badge and may not work for others.

### Question 9

Which Experience record values are correct for Sunrise Yoga?

- [ ] A. Low, 50, 6:00 PM, Melody Lounge
- [x] **B. Medium, 35, 7:00 AM, Cocoa Shore** ✅
- [ ] C. High, 20, 8:00 AM, Melody Lounge
- [ ] D. Medium, 50, 7:00 AM, Cocoa Shore

**Answer:** B

> [!TIP]
>
> **Why:** Sunrise Yoga: Activity Level Medium, Capacity 35, Default Start Time 7:00 AM, Duration 1, Location Cocoa Shore, Type Fitness & Exercise. Option 0 describes Karaoke Night.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | C |
| 4 | B |
| 5 | A |
| 6 | A |
| 7 | B |
| 8 | A, B, D |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Build a Flex Prompt Template](https://trailhead.salesforce.com/content/learn/projects/quick-start-create-prompt-builder-flex-template/build-a-flex-prompt-template)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Quick Start: Create a Prompt Builder Flex Template**](../README.md) · [↪️ Next **2️⃣ Add a Flow to Your Prompt Template**](../02-add-a-flow-to-your-prompt-template/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
