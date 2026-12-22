# Create and Ground Your Help Agent

> [!NOTE]
>
> Section 1 of 2 · Module [Casey, Your Help Agent](https://trailhead.salesforce.com/content/learn/modules/agentforce-help-agent) · original page: [Create and Ground Your Help Agent](https://trailhead.salesforce.com/content/learn/modules/agentforce-help-agent/create-and-ground-your-help-agent)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows you how to create a Help Agent with the guided setup in Salesforce Go and ground it on knowledge. You get a Help Agent playground, turn on Help Agent, name the agent and set its language, greeting and instructions, then choose a grounding source. In the walkthrough you upload the Coral Cloud Resorts FAQ PDF. The guided setup is a simpler alternative to the full Agentforce Builder. It provisions the licenses, data library, routing and chat components in the background. Afterward you move on to choosing a channel, testing and activating the agent in the next unit.

---
---

[↩️ Back to **Casey, Your Help Agent**](../README.md) · [↪️ Next **2️⃣ Choose a Channel and Deploy Your Agent**](../02-choose-a-channel-and-deploy-your-agent/README.md)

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

### 1. Why use a Help Agent

- The Help Agent guided setup lets you set up a customized AI-powered agent in a few clicks. Doing the same on a website used to take developers and complex integrations, and days or weeks.
- You can embed the agent on an existing site, portal or voice channel to give customers immediate 24/7 self-service support.
- Benefits: it deflects routine cases, frees service reps for complex issues, and gets more value from existing help documentation.

### 2. Get the playground and enable Help Agent

- This badge needs a new custom Agentforce Help Agent Playground, a Developer Edition org that contains Help Agent and sample data. Click Create Playground, then Yes, Create Playground. The org is attached to your Trailhead account automatically.
- Note the org expiration date and finish before it. If the org expires, you lose your work and must start over.
- Click Launch to open the playground. If the Assign Org Responsibilities pop-up appears, click Remind me in 1 week.
- To enable the feature, open Salesforce Go and search for `Help Agent` in the Search features in your org... box. Select it, click Get Started, click Turn On, then click Turn On again in the popup.
- If you see the error that Help Agent Analytics couldn't be installed because Agentforce Session Tracing isn't enabled, you can proceed. Session Tracing isn't needed for this badge.

### 3. What the guided setup provisions for you

- Prerequisites and licensing: it handles Data 360 enablement and Agentforce enablement. It also assigns the licenses needed, such as Community or Contact Center as a Service.
- Knowledge storage: it generates a default Agentforce Data Library (ADL) for your uploaded files.
- Conversation handoff: it configures Omni-Channel routing and an Omni-Channel flow, so the agent can escalate complex conversations to service reps and customers never hit a dead end.
- Website chat: it provisions Enhanced Chat and Messaging for In-App and Web, the visual chat interface that lives on your website or portal.

### 4. Define the agent's identity

- In Salesforce Go, click Go next to Build a Help Agent in the Build and Manage Your Agents section, then click Get Started.
- Ensure Agent Name is `Help Agent` and Language is English.
- Provide a welcome greeting that lets the agent introduce itself. You can keep the default or change it. Review the Agent Instructions and adjust them if you want. Then click Continue.
- Salesforce automatically creates a dedicated agent user for the agent. The agent runs as this user, so it respects the org's sharing model and can only see or interact with data that user is authorized to access.
- There is nothing to configure for the agent user in the guided setup. To review or change its access later, manage it like any other user in Setup under Users.

### 5. Ground your AI

- There are two grounding options: Salesforce Knowledge and Upload Files.
- Salesforce Knowledge: if Knowledge is enabled with published articles, your data categories are listed. Articles with no data category appear under Uncategorized. All categories are selected by default, so deselect any you don't want the agent to use.
- Upload Files: drag and drop public-facing documents. This suits small and medium businesses with no formal knowledge base. Accepted types are PDF, Microsoft Word (DOCX) and HTML, up to about 300 pages total.
- Uploading files grounds the agent only. It doesn't publish the documents to your public website. The agent uses the content to answer customers, so upload public-facing information only. Never upload internal compliance documents, sensitive architecture diagrams, or files with personally identifiable information.
- Each Help Agent supports a single grounding source. To switch sources, for example from Knowledge to uploaded files, return to the Give Your Agent Context page and select a different one.
- After you create, ground and deploy the agent, you can use Data 360 to ground it on additional third-party content.

### 6. Upload the Coral Cloud Resorts FAQ

- Download `CoralCloudResortsFAQs.pdf` and keep its default file name. The upload creates an Agentforce Data Library entry named Help Agent Data Library.
- On the Give Your Agent Context page, click Upload Files, then click Upload Files again to open the file selector. Pick the PDF and click Open/Add.
- Wait until the file status in the Your Agent section shows Ready, which can take a few minutes. If you click Continue before it's Ready, you can't continue in the next unit.
- Click Continue. When the Add to Channels page appears, stay on it, because the next unit picks up from there.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Help Agent | A customizable AI agent you set up with guided setup in Salesforce Go. It gives customers 24/7 self-service support on a site, portal or voice channel. |
| Salesforce Go | The place in Setup where you search for and turn on Help Agent and start the guided setup. |
| Agentforce Data Library (ADL) | The library of grounding content. Guided setup generates a default one, named Help Agent Data Library, for uploaded files. |
| Grounding | Giving the AI agent a trusted source of knowledge to base its answers on, such as Salesforce Knowledge or uploaded files. |
| Agent user | A dedicated user that Salesforce creates automatically for the agent. The agent runs as this user and is limited by the sharing model and that user's access. |
| Omni-Channel routing and flow | Configuration created by the setup so the agent can hand complex conversations to human service reps. |
| Enhanced Chat and Messaging for In-App and Web | The chat interface provisioned by setup that appears on your website or portal. |
| Uncategorized | The area in the Knowledge grounding option that lists published articles without a data category. |
| Data 360 | Enabled by the setup. It can later be used to ground the agent on additional third-party content. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can create the Help Agent playground and note its expiration date.
- [ ] I can enable Help Agent from Salesforce Go (Get Started, then Turn On).
- [ ] I know what guided setup provisions: licenses, Data 360 and Agentforce enablement, ADL, Omni-Channel routing and flow, and Enhanced Chat and Messaging.
- [ ] I can set the agent name, language, greeting and instructions.
- [ ] I can explain the dedicated agent user and how it respects the sharing model.
- [ ] I can compare the Salesforce Knowledge and Upload Files grounding options, including file types and the ~300 page limit.
- [ ] I know each Help Agent supports a single grounding source and that I can switch it later.
- [ ] I know to wait for the Ready status before clicking Continue, then stay on the Add to Channels page.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which two grounding sources can you choose for a Help Agent in the guided setup?

- [x] **A. Salesforce Knowledge** ✅
- [x] **B. Uploaded files** ✅
- [ ] C. Live web search
- [ ] D. Chatter feeds

**Answer:** A, B

> [!TIP]
>
> **Why:** The guided setup offers Salesforce Knowledge and Upload Files. Live web search and Chatter feeds aren't offered as grounding options.

### Question 2

How many grounding sources does each Help Agent currently support?

- [x] **A. One** ✅
- [ ] B. Two
- [ ] C. Up to five
- [ ] D. Unlimited

**Answer:** A

> [!TIP]
>
> **Why:** Each Help Agent supports a single grounding source. You can change it later on the Give Your Agent Context page, and you can extend grounding with Data 360 after deployment.

### Question 3

What should you do after uploading the PDF and before clicking Continue?

- [ ] A. Publish the PDF to your public website
- [x] **B. Wait for the file status to show Ready** ✅
- [ ] C. Create the agent user manually
- [ ] D. Enable Agentforce Session Tracing

**Answer:** B

> [!TIP]
>
> **Why:** If you click Continue before the status is Ready, you can't continue in the next unit. Uploading doesn't publish the file, the agent user is created automatically, and Session Tracing isn't required.

### Question 4

Which file types can you upload as grounding documents?

- [x] **A. PDF, DOCX and HTML** ✅
- [ ] B. PDF, XLSX and PNG
- [ ] C. TXT, CSV and MP4
- [ ] D. Only PDF

**Answer:** A

> [!TIP]
>
> **Why:** Accepted file types are PDF, Microsoft Word (DOCX) and HTML, with a capacity of about 300 pages total.

### Question 5

Why does the agent only see certain Salesforce data?

- [ ] A. It uses the admin's credentials
- [x] **B. It runs as a dedicated agent user that respects the sharing model** ✅
- [ ] C. It can see all data but is told to hide some
- [ ] D. It has no access to any Salesforce data

**Answer:** B

> [!TIP]
>
> **Why:** Salesforce creates a dedicated agent user automatically. The agent operates as that user, so it respects the org's sharing model and can only access data that user is authorized to see.

### Question 6

Which items does the Help Agent guided setup provision in the background?

- [x] **A. A default Agentforce Data Library** ✅
- [x] **B. Omni-Channel routing and an Omni-Channel flow** ✅
- [x] **C. Enhanced Chat and Messaging for In-App and Web** ✅
- [ ] D. A custom Apex trigger for every article

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The setup provisions the ADL, the Omni-Channel handoff setup and the website chat components. It also handles licensing and Data 360 and Agentforce enablement. It doesn't create Apex triggers.

### Question 7

You see the error that Help Agent Analytics couldn't be installed because Agentforce Session Tracing isn't enabled. What should you do?

- [ ] A. Stop and recreate the org
- [x] **B. Proceed, because Session Tracing isn't needed for this badge** ✅
- [ ] C. Delete the agent
- [ ] D. Upload the files twice

**Answer:** B

> [!TIP]
>
> **Why:** The unit says it is okay to proceed, because Session Tracing isn't necessary for this badge.

### Question 8

What is true about uploading documents for grounding?

- [ ] A. They are published on your public website
- [x] **B. They only ground the agent, so upload only public-facing information** ✅
- [ ] C. They can include internal compliance documents
- [ ] D. They can include PII if encrypted

**Answer:** B

> [!TIP]
>
> **Why:** Uploading doesn't publish documents, but the agent uses them to answer customers. Upload public-facing content only, and never internal compliance documents, sensitive architecture diagrams or PII.

### Question 9

In the Salesforce Knowledge grounding option, where do articles with no data category appear, and which categories are selected by default?

- [x] **A. Under Uncategorized; all categories are selected** ✅
- [ ] B. Under Archived; none are selected
- [ ] C. They are excluded; only the first category is selected
- [ ] D. Under Public; all are deselected

**Answer:** A

> [!TIP]
>
> **Why:** Articles without a data category appear under Uncategorized. All data categories are selected by default, and you deselect any you don't want the agent to use.

### Question 10

Which of these is a business benefit of a Help Agent?

- [x] **A. It deflects routine cases and frees reps for complex issues** ✅
- [ ] B. It removes the need for any help documentation
- [ ] C. It replaces Omni-Channel entirely
- [ ] D. It publishes your documents to customers

**Answer:** A

> [!TIP]
>
> **Why:** A Help Agent provides 24/7 self-service, deflecting routine cases and freeing reps for complex issues. It builds on existing documentation and uses Omni-Channel for escalation.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A, B |
| 2 | A |
| 3 | B |
| 4 | A |
| 5 | B |
| 6 | A, B, C |
| 7 | B |
| 8 | B |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create and Ground Your Help Agent](https://trailhead.salesforce.com/content/learn/modules/agentforce-help-agent/create-and-ground-your-help-agent)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Casey, Your Help Agent**](../README.md) · [↪️ Next **2️⃣ Choose a Channel and Deploy Your Agent**](../02-choose-a-channel-and-deploy-your-agent/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
