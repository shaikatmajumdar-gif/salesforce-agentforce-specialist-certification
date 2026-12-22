# Get Ready for the Superbadge: Prompt Builder Templates

> [!NOTE]
>
> Section 1 of 4 · Superbadge [Superbadge: Prompt Builder Templates](https://trailhead.salesforce.com/content/learn/superbadges/superbadge_prompt_builder_templates_sbu) · original page: [Get Ready for the Superbadge: Prompt Builder Templates](https://trailhead.salesforce.com/content/learn/superbadges/superbadge_prompt_builder_templates_sbu/superbadge_prompt_builder_get_ready)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit prepares you for the Prompt Builder Templates superbadge. A superbadge is a hands-on skills assessment: you get business requirements and build the solution without step-by-step instructions. The unit explains what the superbadge assesses (configuring Flex, Field Generation, and Sales Email prompt templates, adjusting a flow to use a prompt template, and sending an email from an email prompt template). It lists the recommended prework and explains how to set up the special Developer Edition org. It also introduces the Tranquil Trails Wellness Co. use case. The estimated time is about 25 minutes, and the challenge is worth 500 points.

---
---

[↩️ Back to **Superbadge: Prompt Builder Templates**](../README.md) · [↪️ Next **2️⃣ Translate Text with a Prompt Template and Record-Triggered Flow**](../02-translate-text-with-a-prompt-template-and-record-triggered-f/README.md)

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

### 1. Introduction to Superbadges

- A superbadge is a hands-on technical skills assessment. You take business requirements and apply your skills without step-by-step guidance.
- Superbadges need a higher level of skill and knowledge than regular modules and often take more time.
- The estimated completion time assumes you already have experience with the concepts and have finished the recommended learning.
- Trailhead provides recommended learning and Help articles to support you.

### 2. Assessment Objectives

- Use the Prompt Template Workspace to configure Flex, Field Generation, and Sales Email prompt template types.
- Adjust an existing flow so that it incorporates a prompt template.
- Send an email using an email prompt template.

### 3. Recommended Learning

- Prompt Builder Basics: how to create prompt templates and use them in your orgs.
- Quick Start: Create a Sales Email Prompt Template: generate personalized, targeted emails at scale.
- Quick Start: Create a Prompt Builder Flex Template: integrate a flow and a Flex prompt template to generate a custom newsletter.

### 4. Org setup and prework

- You need a special Developer Edition org with specific configuration and sample data built for this superbadge's challenges. A regular Developer Edition org is not enough.
- Sign up for the org, then follow the instructions in the 'Verify Account' email to log in and finish sign-up.
- Store the username and password somewhere secure, such as a password manager. If you don't log into the org for 30 days, you may need to reconnect it to Trailhead.
- To connect the org, log in to Trailhead and select Connect org on the Choose a hands-on org screen. Enter the org's credentials. Click Allow on the Allow Access? page. Click 'Yes! Save it' on the 'Want to connect this org for hands-on challenges?' page.
- The special org does not have Data 360 provisioned, so not all Prompt Builder features are available in it.
- The custom Tranquil Trails app is available for navigation convenience, but using it is optional.
- The challenges rely on translation abilities that are not available in all LLMs and do not support all languages. If the language in My Personal Information settings is not English, the challenges will not pass.
- Before you start, review the Prompt Builder Templates Superbadge: Trailhead Challenge Help article. It includes an accessibility section.

### 5. Use case: Tranquil Trails Wellness Co.

- Tranquil Trails is a global wellness provider. It connects clients with personal wellness coaches who guide and encourage them toward their fitness goals.
- The company wants AI-driven features that help coaches engage with clients and personalize interactions at scale.
- You play a Salesforce Administrator who uses the Agentforce Platform to meet these goals.
- The focus is collecting client feedback about goals and recent activities. That feedback is used to give clients personalized suggestions and to keep coaches aware of their clients' evolving needs and objectives.

### 6. Challenge

- The hands-on challenge is worth 500 points.
- Launch it from the unit page in your connected special Developer Edition org.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Superbadge | A hands-on technical skills assessment in which you apply skills to complex, real-world business requirements without step-by-step guidance. |
| Prompt Template Workspace | The Prompt Builder workspace where you configure prompt templates such as Flex, Field Generation, and Sales Email. |
| Flex prompt template | A prompt template type that can be integrated with a flow, for example to generate a custom newsletter. |
| Field Generation prompt template | A prompt template type, configured in this superbadge, that generates content for a field. |
| Sales Email prompt template | A prompt template type used to generate personalized, targeted emails at scale. |
| Tranquil Trails Wellness Co. | The fictional wellness company in the superbadge use case, whose coaches support clients' fitness goals. |
| Data 360 | A Salesforce capability that is not provisioned in the special superbadge org, so some Prompt Builder features are unavailable. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can name the three prompt template types configured in this superbadge.
- [ ] I can list the three assessment objectives.
- [ ] I know the three recommended learning items.
- [ ] I know I need the special Developer Edition org and how to connect it to Trailhead.
- [ ] I remember the language must be English in My Personal Information settings.
- [ ] I know the special org has no Data 360, so some features are unavailable.
- [ ] I can describe the Tranquil Trails use case.
- [ ] I know to review the Challenge Help article first.
- [ ] I know the challenge is worth 500 points and takes about 25 minutes.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which prompt template types do you configure in the Prompt Template Workspace in this superbadge?

- [x] **A. Flex, Field Generation, and Sales Email** ✅
- [ ] B. Record Summary, Case Reply, and Flex
- [ ] C. Sales Email, Service Reply, and Apex
- [ ] D. Field Generation, Lightning Email, and Flow

**Answer:** A

> [!TIP]
>
> **Why:** The assessment objectives name Flex, Field Generation, and Sales Email prompt template types. The other options contain types that aren't listed.

### Question 2

Which of the following are assessment objectives of this superbadge? (Select all that apply.)

- [x] **A. Adjust an existing flow to incorporate a prompt template** ✅
- [x] **B. Send an email using an email prompt template** ✅
- [ ] C. Build a custom Lightning web component from scratch
- [ ] D. Provision Data 360

**Answer:** A, B

> [!TIP]
>
> **Why:** The objectives are to configure prompt templates, adjust an existing flow to use a prompt template, and send an email from an email prompt template. LWC development and Data 360 provisioning are not objectives. The special org doesn't have Data 360.

### Question 3

What kind of org do you need for this superbadge?

- [ ] A. Any production org
- [x] **B. A special Developer Edition org with specific configuration and sample data** ✅
- [ ] C. A Trailhead Playground created from the Playground list
- [ ] D. A sandbox copy of your company's org

**Answer:** B

> [!TIP]
>
> **Why:** The challenges need the special Developer Edition org, which has configuration and sample data designed for them.

### Question 4

What happens if the language in My Personal Information settings is not English?

- [ ] A. Nothing; the challenges are language-agnostic
- [x] **B. The challenges will not pass** ✅
- [ ] C. The org is automatically reset
- [ ] D. Only the email challenge is skipped

**Answer:** B

> [!TIP]
>
> **Why:** The challenges use translation abilities that not all LLMs support. The language must be English or the challenges won't pass.

### Question 5

What may happen if you don't log into your special Developer Edition org for 30 days?

- [ ] A. The org is deleted immediately and the badge is revoked
- [x] **B. You may be asked to reconnect it to Trailhead** ✅
- [ ] C. Your Prompt Builder access is permanently disabled
- [ ] D. You earn fewer points

**Answer:** B

> [!TIP]
>
> **Why:** The unit says you may be asked to reconnect the org to Trailhead before you continue hands-on work.

### Question 6

Which statement about the special org is true?

- [ ] A. It has Data 360 provisioned
- [x] **B. It does not have Data 360 provisioned, so some Prompt Builder features are unavailable** ✅
- [ ] C. It can't be used with the custom Tranquil Trails app
- [ ] D. It requires you to use the Tranquil Trails app to pass

**Answer:** B

> [!TIP]
>
> **Why:** Data 360 is not provisioned. The Tranquil Trails app is optional and only there for navigation convenience.

### Question 7

Which recommended learning content shows how to integrate a flow with a Flex prompt template to generate a custom newsletter?

- [x] **A. Quick Start: Create a Prompt Builder Flex Template** ✅
- [ ] B. Quick Start: Create a Sales Email Prompt Template
- [ ] C. Prompt Builder Basics
- [ ] D. Superbadge Help article

**Answer:** A

> [!TIP]
>
> **Why:** The Flex template Quick Start covers integrating a flow and a Flex prompt template to generate a custom newsletter.

### Question 8

How is a superbadge different from other Trailhead learning?

- [ ] A. It gives detailed step-by-step instructions
- [x] **B. It is a hands-on assessment based on business requirements, without step-by-step guidance** ✅
- [ ] C. It is only multiple-choice
- [ ] D. It needs no hands-on org

**Answer:** B

> [!TIP]
>
> **Why:** Superbadges test your ability to apply skills to real-world requirements without step-by-step guidance.

### Question 9

In the use case, what does Tranquil Trails want to achieve with its AI features?

- [ ] A. Replace all coaches with AI
- [x] **B. Help coaches engage clients with more personalized interactions at scale, using client feedback** ✅
- [ ] C. Migrate data to another CRM
- [ ] D. Eliminate email communication

**Answer:** B

> [!TIP]
>
> **Why:** The company wants to help coaches personalize interactions at scale. Client feedback on goals and recent activities drives personalized suggestions and keeps coaches aware of clients' evolving needs.

### Question 10

What should you review before starting the challenges?

- [x] **A. The Prompt Builder Templates Superbadge: Trailhead Challenge Help article** ✅
- [ ] B. Only the cookie policy
- [ ] C. Your org's Apex logs
- [ ] D. The Data 360 setup guide

**Answer:** A

> [!TIP]
>
> **Why:** The unit says to review this Help article, which lists resources and includes an accessibility section.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | A, B |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | B |
| 7 | A |
| 8 | B |
| 9 | B |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get Ready for the Superbadge: Prompt Builder Templates](https://trailhead.salesforce.com/content/learn/superbadges/superbadge_prompt_builder_templates_sbu/superbadge_prompt_builder_get_ready)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Superbadge: Prompt Builder Templates**](../README.md) · [↪️ Next **2️⃣ Translate Text with a Prompt Template and Record-Triggered Flow**](../02-translate-text-with-a-prompt-template-and-record-triggered-f/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
