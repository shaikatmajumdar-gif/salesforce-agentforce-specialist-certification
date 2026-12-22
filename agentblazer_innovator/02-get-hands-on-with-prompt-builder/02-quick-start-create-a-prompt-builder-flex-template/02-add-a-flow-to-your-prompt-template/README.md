# Add a Flow to Your Prompt Template

> [!NOTE]
>
> Section 2 of 2 · Project [Quick Start: Create a Prompt Builder Flex Template](https://trailhead.salesforce.com/content/learn/projects/quick-start-create-prompt-builder-flex-template) · original page: [Add a Flow to Your Prompt Template](https://trailhead.salesforce.com/content/learn/projects/quick-start-create-prompt-builder-flex-template/add-a-flow-to-your-prompt-template)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project for Coral Cloud Resorts. You extend the New Guest Newsletter prompt template by building a Template-Triggered Prompt Flow in Flow Builder. The flow gets all `Experience` records, loops through them, and uses an Add Prompt Instructions element to format each experience's name, location and description. You then activate the flow, insert it into the prompt template in Prompt Builder as a resource, save a new version, preview the result with a reservation and the Family Karaoke Night experience, and activate the template. The newsletter then lists several experiences, such as yoga and karaoke night, instead of just one. The project takes about 15 minutes and runs in a Prompt Builder-Copilot-AI Service Playground org, which expires. Finish the badge while the org is active.

---
---

[↩️ Back to **Quick Start: Create a Prompt Builder Flex Template**](../README.md) · [⬅️ Previous **1️⃣ Build a Flex Prompt Template**](../01-build-a-flex-prompt-template/README.md)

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

### 1. Create a Template-Triggered Prompt Flow

- Open the App Launcher, search for auto, and select Automation. In the Flows panel click New.
- In Search automations, enter prompt and select Template-Triggered Prompt Flow.
- Leave the input type as Manual Inputs.
- The purpose of the flow is to include all the experiences guests can take part in during their stay, because a stay often has more than one event.

### 2. Add a Get Records element

- Click Add element between Start and End, then type Get and select Get Records. It retrieves the experiences and stores them in a collection.
- Label: `Guest Experience`. API Name: `Guest_Experience`. Description: Get all experience data.
- Object: `Experience`.
- Condition Requirements: None - Get All Experience Records. Sort Order: Not Sorted. How Many Records to Store: All records.
- Click Save and name the flow. Flow Label: Get Experience Newsletter Data. Flow API Name: `Get_Experience_Newsletter_Data`. Description: Filter all guest experience data to return to guests.

### 3. Add a Loop element

- After Get Records, click Add element, type Loop and select the Loop element. This lets you look at each item in the collection individually.
- Label: `Loop Experiences`. API Name: `Loop_Experiences`. Description: Loop through the collection of guest experiences.
- Collection Variable: Experiences from Guest Experience. Click Save.

### 4. Add Prompt Instructions and activate

- Template-triggered flows can create prompt instructions. These gather data and text in Flow Builder and pass them to Prompt Builder.
- In the For Each path of the loop, click Add element, type add and select Add Prompt Instructions.
- Label: Send Experience Details to the Prompt Template. API Name: `Send_Experience_Details_to_the_Prompt_Template`. Description: Add all qualifying experience details to the prompt instructions.
- Paste the formatted text into Prompt Instructions, using `Loop_Experiences.Name`, `Loop_Experiences.Location__c` and `Loop_Experiences.Description__c`.
- Click Save, then Activate. The flow must be activated before Prompt Builder can use it.

### 5. Add the flow to the prompt template

- Exit Flow Builder and return to Setup. In Quick Find enter prompt and click Prompt Builder. Select the New Guest Newsletter template. If Prompt Builder is already open in another window, refresh the page.
- Delete the existing experience merge fields: Experience Name: `Input:Experience.Name`, Experience Location: `Input:Experience.Location__c` and Experience Details: `Input:Experience.Description__c`.
- In their place, click Insert Resource and select Flows > Get Experience Newsletter Data. This inserts `Flow:Get_Experience_Newsletter_Data` into the template.
- Click Save As, then Save as a New Version.
- The template still uses reservation merge fields such as `Input:Reservation.External_Guest__r.First_Name__c`, `Input:Reservation.Check_in_Date__c`, `Input:Reservation.Check_out_Date__c` and `Input:Reservation.Room_Type__c`. The flow resource follows the line that introduces the experiences.

### 6. Test and activate the prompt

- In the Reservation field type er and select any reservation.
- In the Experience field type Family and select Family Karaoke Night.
- Click Preview. The output now includes the yoga experience as well as the karaoke night, because the flow supplies all experiences.
- Click Activate to make the template available.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Template-Triggered Prompt Flow | A flow type in Flow Builder that a prompt template calls. It can build prompt instructions and pass data and text to Prompt Builder. |
| Get Records | A flow element that retrieves records from an object and stores them, here as a collection of `Experience` records. |
| Loop element | A flow element that goes through each item of a collection one at a time, using a For Each path. |
| Add Prompt Instructions | A flow element, available in template-triggered flows, that formats data and text and sends it to the prompt template. |
| Insert Resource | A Prompt Builder button that inserts merge fields, flows and other resources into a prompt template. |
| Save as a New Version | A Prompt Builder option, under Save As, that saves changes as a new version of the template. |
| Prompt Builder | The Setup tool where you create, preview and activate prompt templates. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Prompt Instructions text in the flow

```text
(Experience Name: {!Loop_Experiences.Name},
 Experience Location:{!Loop_Experiences.Location__c} ,
 Experience Details: {!Loop_Experiences.Description__c})
```

### Flow resource in the prompt template

```text
Include a bulleted list of the experiences available during the guests stay, including the description and the locations. The experiences are as follows:

Flow:Get_Experience_Newsletter_Data
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can create a Template-Triggered Prompt Flow from Automation in the App Launcher.
- [ ] I can configure Get Records for `Experience` to return all records.
- [ ] I can add a Loop over the `Guest_Experience` collection.
- [ ] I can add Add Prompt Instructions in the For Each path with the Name, Location and Description resources.
- [ ] I know the flow must be saved and activated before Prompt Builder can use it.
- [ ] I can replace the `Input:Experience` merge fields with the flow using Insert Resource.
- [ ] I remember to Save As a New Version, preview with a reservation and Family Karaoke Night, and click Activate.
- [ ] I know the playground org expires, so I should finish the badge while it is active.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which flow type do you create in this project to feed experience data to a prompt template?

- [ ] A. Screen Flow
- [x] **B. Template-Triggered Prompt Flow** ✅
- [ ] C. Record-Triggered Flow
- [ ] D. Scheduled-Triggered Flow

**Answer:** B

> [!TIP]
>
> **Why:** A Template-Triggered Prompt Flow can create prompt instructions and pass data from Flow Builder to Prompt Builder. The other types are not used here.

### Question 2

Why do you add a Loop element after the Get Records element?

- [ ] A. To sort the records alphabetically
- [ ] B. To delete duplicate experiences
- [x] **C. To look at each experience in the collection individually** ✅
- [ ] D. To activate the flow

**Answer:** C

> [!TIP]
>
> **Why:** Get Records stores all experiences in a collection. The loop processes each item so its details can be formatted individually.

### Question 3

Which element, placed in the loop's For Each path, sends formatted experience details to Prompt Builder?

- [x] **A. Add Prompt Instructions** ✅
- [ ] B. Assignment
- [ ] C. Decision
- [ ] D. Create Records

**Answer:** A

> [!TIP]
>
> **Why:** The Add Prompt Instructions element, unique to template-triggered flows, gathers text and data and passes them to the prompt template.

### Question 4

Which Get Records settings does the project use?

- [x] **A. Object `Experience`, None - Get All Experience Records, Not Sorted, All records** ✅
- [ ] B. Object `Reservation`, a filter on the guest, sorted by check-in date, first record only
- [ ] C. Object `Experience`, a filter on the guest, sorted by name, first record only
- [ ] D. Object `Account`, None - Get All Records, Not Sorted, All records

**Answer:** A

> [!TIP]
>
> **Why:** The flow retrieves all `Experience` records, with no conditions, no sort order, and all records stored.

### Question 5

What must you do before the flow can be used in Prompt Builder?

- [ ] A. Delete the loop
- [x] **B. Click Save, then Activate** ✅
- [ ] C. Export it as a package
- [ ] D. Nothing, drafts show automatically

**Answer:** B

> [!TIP]
>
> **Why:** The flow is saved and activated in Flow Builder, which makes it available as a resource in Prompt Builder.

### Question 6

How do you add the flow to the New Guest Newsletter template?

- [ ] A. Type the flow name manually without a resource
- [x] **B. Use Insert Resource and select Flows > Get Experience Newsletter Data** ✅
- [ ] C. Copy the flow XML into the template
- [ ] D. Add it from Setup > Process Automation

**Answer:** B

> [!TIP]
>
> **Why:** After you delete the old `Input:Experience` merge fields, Insert Resource > Flows inserts `Flow:Get_Experience_Newsletter_Data`.

### Question 7

Which text do you delete from the template before inserting the flow?

- [ ] A. The Reservation check-in and check-out lines
- [x] **B. The `Input:Experience.Name`, `Input:Experience.Location__c` and `Input:Experience.Description__c` lines** ✅
- [ ] C. The whole instructions section
- [ ] D. The final call to action

**Answer:** B

> [!TIP]
>
> **Why:** The flow replaces the single-experience merge fields, so only those three lines are removed.

### Question 8

After previewing with Family Karaoke Night selected, what do you expect to see?

- [ ] A. Only the karaoke night
- [ ] B. Only the reservation details
- [ ] C. An error because the experience is already chosen
- [x] **D. Both the yoga experience and the karaoke night** ✅

**Answer:** D

> [!TIP]
>
> **Why:** The flow returns all experience records, so the output includes the yoga experience as well as the karaoke night.

### Question 9

Which steps are required after editing the template to finish the project? Select all that apply.

- [x] **A. Click Save As, then Save as a New Version** ✅
- [x] **B. Preview with a reservation and an experience** ✅
- [x] **C. Click Activate** ✅
- [ ] D. Delete the flow

**Answer:** A, B, C

> [!TIP]
>
> **Why:** You save a new version, test with Preview, then activate the template. Deleting the flow would break the template.

### Question 10

What is the API name of the flow created in this project?

- [ ] A. `Guest_Experience`
- [ ] B. `Loop_Experiences`
- [x] **C. `Get_Experience_Newsletter_Data`** ✅
- [ ] D. `Send_Experience_Details_to_the_Prompt_Template`

**Answer:** C

> [!TIP]
>
> **Why:** `Get_Experience_Newsletter_Data` is the flow API name. The other three are API names of the Get Records, Loop and Add Prompt Instructions elements.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | A |
| 4 | A |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | D |
| 9 | A, B, C |
| 10 | C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Add a Flow to Your Prompt Template](https://trailhead.salesforce.com/content/learn/projects/quick-start-create-prompt-builder-flex-template/add-a-flow-to-your-prompt-template)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Quick Start: Create a Prompt Builder Flex Template**](../README.md) · [⬅️ Previous **1️⃣ Build a Flex Prompt Template**](../01-build-a-flex-prompt-template/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
