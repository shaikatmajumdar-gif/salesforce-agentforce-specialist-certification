# Quick Start: Create a Prompt Builder Flex Template

> [!NOTE]
>
> Study guide for the Trailhead project [Quick Start: Create a Prompt Builder Flex Template](https://trailhead.salesforce.com/content/learn/projects/quick-start-create-prompt-builder-flex-template) · 2 sections · 19 quiz questions · ~30 mins · +200 Points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Get Hands On With Prompt Builder**](../README.md) · [⬅️ Previous **1️⃣ Quick Start: Prompt Builder**](../01-quick-start-prompt-builder/README.md) · [↪️ Next **3️⃣ Quick Start: Create a Sales Email Prompt Template**](../03-quick-start-create-a-sales-email-prompt-template/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Build a Flex Prompt Template](01-build-a-flex-prompt-template/README.md) · 9 questions
   - This unit walks you through building a Flex prompt template in Prompt Builder for a Coral Cloud Resorts "New Guest Newsletter". You set up a custom playground with Einstein AI, turn on Einstein, create two test Experience records, create a Flex template with two object inputs (Reservation and Experience), paste in a starter prompt, replace placeholder text with merge fields, choose a model, save, and test with Preview. The preview only shows one event, which sets up the next step: using a flow to bring in more experiences. Flex templates have no predefined entry points, so you can use any object and apply the result wherever you want, such as PDFs, social posts, newsletters, emails, or record fields, via Apex, Flow, REST API, or Agentforce.
2. [2️⃣ Add a Flow to Your Prompt Template](02-add-a-flow-to-your-prompt-template/README.md) · 10 questions
   - This unit is a hands-on project for Coral Cloud Resorts. You extend the New Guest Newsletter prompt template by building a Template-Triggered Prompt Flow in Flow Builder. The flow gets all `Experience` records, loops through them, and uses an Add Prompt Instructions element to format each experience's name, location and description. You then activate the flow, insert it into the prompt template in Prompt Builder as a resource, save a new version, preview the result with a reservation and the Family Karaoke Night experience, and activate the template. The newsletter then lists several experiences, such as yoga and karaoke night, instead of just one. The project takes about 15 minutes and runs in a Prompt Builder-Copilot-AI Service Playground org, which expires. Finish the badge while the org is active.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Build a Flex Prompt Template

- [ ] Explain how Flex templates differ from Sales Email and Field Generation templates.
- [ ] Recall the two template inputs and their objects: Reservation (External Reservation) and Experience (Experience).
- [ ] Know the template name, API name New_Guest_Newsletter, and type Flex.
- [ ] Be able to replace each placeholder with the right Insert Resource field.
- [ ] Remember to select OpenAI GPT 4 Omni Mini and click Save.
- [ ] Describe how to use Preview with test records and why a single Experience record limits the newsletter.
- [ ] Know that a Template-Triggered Prompt Flow is used next to add more experiences.
- [ ] Remember that the playground is limited-time and that Einstein must be turned on in Einstein Setup.

### Add a Flow to Your Prompt Template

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

## 🔗 Source

- [Quick Start: Create a Prompt Builder Flex Template](https://trailhead.salesforce.com/content/learn/projects/quick-start-create-prompt-builder-flex-template)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Get Hands On With Prompt Builder**](../README.md) · [⬅️ Previous **1️⃣ Quick Start: Prompt Builder**](../01-quick-start-prompt-builder/README.md) · [↪️ Next **3️⃣ Quick Start: Create a Sales Email Prompt Template**](../03-quick-start-create-a-sales-email-prompt-template/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
