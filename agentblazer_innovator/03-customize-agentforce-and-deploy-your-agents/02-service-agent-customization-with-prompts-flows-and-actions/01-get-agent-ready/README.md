# Get Agent-Ready

> [!NOTE]
>
> Section 1 of 2 · Project [Service Agent Customization with Prompts, Flows, and Actions](https://trailhead.salesforce.com/content/learn/projects/customize-a-service-agent-with-prompts-flows-and-actions) · original page: [Get Agent-Ready](https://trailhead.salesforce.com/content/learn/projects/customize-a-service-agent-with-prompts-flows-and-actions/get-agent-ready)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit prepares Coral Cloud Resorts' service agent in a custom Agentforce Playground. Support cases are rising because of demand for beach resort activities, so the company is using Agentforce for Service. You set up the playground, update the EinsteinServiceAgent user, improve the Generate Personalized Schedule prompt template in Prompt Builder with merge resources, and create a custom model named Business Writing with Temperature 0.3 in the AI Models editor. You then test and activate the template. The unit takes about 15 minutes and ends with a +100 point challenge.

---
---

[↩️ Back to **Service Agent Customization with Prompts, Flows, and Actions**](../README.md) · [↪️ Next **2️⃣ Update a Flow, Agent Action, and Subagent**](../02-update-a-flow-agent-action-and-subagent/README.md)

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

### 1. Learning objectives and scenario

- The badge covers four things: improving a prompt template, using the AI Models editor to configure the agent model, updating a flow for an agent to use, and customizing subagents and actions for a service agent. This unit covers the first two, plus the setup they need.
- Scenario: Coral Cloud Resorts is seeing more support cases, especially in peak holiday seasons. Response times are longer and customer satisfaction is lower. Seasonal reps cost money and take time to ramp up, so the company is using Agentforce for Service.
- The badge needs a new custom Agentforce Playground. The org expires, and if you don't finish before then you lose your work and must start over. Note the expiration date.

### 2. Set up the playground and update user details

- Click Create Playground, then Yes, Create Playground. The org attaches to your Trailhead account automatically. Click Launch to open it.
- In Setup, search Quick Find for Users and choose Edit next to the EinsteinServiceAgent User.
- Set Company to `Coral Cloud Resorts` and Profile to `Einstein Agent User`. Leave everything else as is and click Save.
- The Company value matters later, because the prompt template inserts it with the Current User > Company Name resource.

### 3. Improve the Generate Personalized Schedule prompt template

- Open Setup > Prompt Builder and select the Generate Personalized Schedule prompt.
- Enter the text: Your name is . You work in the guest success team at . Then use + Insert Resource to add Current User > First Name, a space, Current User > Last Name, and Current User > Company Name in the right places. The result reads: Your name is User.FirstName User.LastName. You work in the guest success team at User.CompanyName.
- Change the line starting 'Present the list of' to start with 'Always introduce yourself with your full name, then present the list of resort activities happening today that match the guest's interests.'
- Below the line 'Tell the guest to reach out if they'd like to book any of these activities.', add a blank line and the text 'Information about the guest is here:'. Then add a space and insert Contact > Record Snapshot (the list is not alphabetical). This produces `RecordSnapshot:myContact`.
- On the next line add: 'Use this information about the guest. Use a casual style of writing.' The `Apex: PersonalizeGuestExperiences` resource that lists activities stays in the template.
- To test, open Preview Settings, search for and select the contact Sofia Rodriguez, and click Save & Preview. Review the Response. You can toggle Response Languages, but set it back to English afterward.

### 4. Update the prompt template model

- Leadership wants more predictable agent responses. The prompt template model controls tone/style, point of view, ethical considerations and similar aspects of the response. You edit models in the AI Models editor.
- In Prompt Builder, open Template Settings > Properties > Model. Confirm Model Type is Standard and select OpenAI GPT 4 Omni Mini. Make sure Sofia Rodriguez is the contact and the language is English, then Save & Preview. The response differs slightly from before.
- Open the model's Details, then click the Manage Model icon beside the model name. In the AI Models editor click Edit. In the Model Configuration side panel, choose the Create model radio button.
- Set Temperature to 0.3 and leave other settings alone. Temperature controls randomness. Lower values (closer to 0) make output more deterministic, focused, predictable and repetitive. Higher values (closer to 1) make output more random, creative and diverse.
- You can try the sample prompt 'Write a 200-word article about how surfing got started. Include specific facts, people, and dates.' and click Generate. This only shows writing style. The model is saved, not the sample prompt. Set the temperature back to 0.3 before saving.
- Click Save and name the model `Business Writing`. Use the description 'This model will be less creative, and therefore should hallucinate less.' Click Create Model, then Close.

### 5. Test the model and activate

- Reopen Prompt Builder and the Generate Personalized Schedule prompt. In Template Settings > Model, change Model Type to Custom and make sure Business Writing is selected. Click Save.
- In Preview Settings select Sofia Rodriguez and click Preview. The response should now sound more business-like.
- Click Activate, then use the back arrow to return to Setup.
- The next unit combines the improved prompt, the new model and the agent enablement to enhance the actions the agent can run.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce for Service | Agentforce capability that Coral Cloud Resorts uses to handle growing customer support volume with an AI service agent. |
| Prompt Builder | Setup tool for creating and editing prompt templates, previewing responses, and activating them. |
| Prompt template | Reusable set of instructions and merge resources sent to an LLM. Here it is Generate Personalized Schedule. |
| Insert Resource | Prompt Builder button that adds dynamic data, such as Current User fields or a Contact Record Snapshot, to a template. |
| Record Snapshot | Resource that supplies a record's information, such as `RecordSnapshot:myContact`, to the prompt. |
| AI Models editor | Tool for viewing and creating model configurations, for example changing Temperature. |
| Temperature | LLM setting for randomness. Lower values give more deterministic output, and higher values give more creative output. |
| Model Type (Standard vs Custom) | Standard uses a provided model. Custom lets you select a model you created, such as Business Writing. |
| Einstein Agent User | Profile assigned to the EinsteinServiceAgent user in this unit. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Create and launch the custom Agentforce Playground and note the expiration date.
- [ ] Update EinsteinServiceAgent: Company `Coral Cloud Resorts`, Profile `Einstein Agent User`.
- [ ] Add Current User First Name, Last Name and Company Name resources to the Generate Personalized Schedule prompt.
- [ ] Reword the 'Present the list of' line to start with 'Always introduce yourself with your full name, then present'.
- [ ] Add the Contact > Record Snapshot resource and the casual-style instruction.
- [ ] Preview with Sofia Rodriguez in English.
- [ ] Select OpenAI GPT 4 Omni Mini under Standard and compare the response.
- [ ] In the AI Models editor, use Create model, Temperature 0.3, name `Business Writing`.
- [ ] Explain how temperature affects randomness.
- [ ] Set Model Type to Custom, choose Business Writing, preview, then Activate.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which two changes do you make to the EinsteinServiceAgent user?

- [x] **A. Company to Coral Cloud Resorts** ✅
- [x] **B. Profile to Einstein Agent User** ✅
- [ ] C. Role to System Administrator
- [ ] D. Email to the agent's address

**Answer:** A, B

> [!TIP]
>
> **Why:** The unit sets Company to Coral Cloud Resorts and Profile to Einstein Agent User. Everything else stays as is. No role or email change is made.

### Question 2

Which resource do you insert to give the prompt the guest's information?

- [ ] A. Current User > Company Name
- [x] **B. Contact > Record Snapshot** ✅
- [ ] C. Current User > Last Name
- [ ] D. Apex: PersonalizeGuestExperiences

**Answer:** B

> [!TIP]
>
> **Why:** Contact > Record Snapshot adds `RecordSnapshot:myContact`, which holds the guest's data. The Current User resources supply the agent's name and company.

### Question 3

What does lowering Temperature to 0.3 do?

- [ ] A. Makes output more random and creative
- [x] **B. Makes output more deterministic and predictable** ✅
- [ ] C. Changes the language of the response
- [ ] D. Deactivates the prompt template

**Answer:** B

> [!TIP]
>
> **Why:** Lower temperature, closer to 0, gives more focused, predictable and repetitive output. That is why Business Writing is expected to hallucinate less.

### Question 4

Which prompt template is improved in this unit?

- [x] **A. Generate Personalized Schedule** ✅
- [ ] B. Summarize Case
- [ ] C. Draft Email Reply
- [ ] D. Create Knowledge Article

**Answer:** A

> [!TIP]
>
> **Why:** The unit edits the existing Generate Personalized Schedule template in Prompt Builder.

### Question 5

In the AI Models editor, which option do you choose so your changes become a new model rather than altering the existing one?

- [x] **A. Create model radio button** ✅
- [ ] B. Delete model
- [ ] C. Activate
- [ ] D. Replace

**Answer:** A

> [!TIP]
>
> **Why:** After you click Edit, the Model Configuration side panel has a Create model radio button. You then set Temperature, name the model Business Writing and click Create Model.

### Question 6

After creating Business Writing, what must you do in Prompt Builder so the template uses it?

- [ ] A. Keep Model Type as Standard
- [x] **B. Set Model Type to Custom and select Business Writing** ✅
- [ ] C. Delete the GPT 4 Omni Mini model
- [ ] D. Change the contact to Sofia Rodriguez

**Answer:** B

> [!TIP]
>
> **Why:** Custom models appear only when Model Type is Custom. Then select Business Writing, save, preview and activate.

### Question 7

Which contact is used to preview the prompt template?

- [x] **A. Sofia Rodriguez** ✅
- [ ] B. Maria Garcia
- [ ] C. Lauren Bailey
- [ ] D. Tim Barr

**Answer:** A

> [!TIP]
>
> **Why:** The Contact box in Preview Settings is set to Sofia Rodriguez.

### Question 8

What happens to the sample prompt about surfing when you click Save in the model editor?

- [ ] A. It is saved as part of the model
- [x] **B. It is not saved. Only the model is saved** ✅
- [ ] C. It replaces the template text
- [ ] D. It is added to the agent's actions

**Answer:** B

> [!TIP]
>
> **Why:** The surfing article only demonstrates the writing style at different temperatures. The model, not the sample prompt, is saved.

### Question 9

Why does the unit warn you about the playground's expiration date?

- [x] **A. The org is removed after it expires, and you lose your work and must start over** ✅
- [ ] B. Prompt templates stop working after 30 minutes
- [ ] C. Trailhead locks your account
- [ ] D. The org is converted to production

**Answer:** A

> [!TIP]
>
> **Why:** The playground has limited time. If the badge isn't finished before expiration, you lose access to your work and must start over.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A, B |
| 2 | B |
| 3 | B |
| 4 | A |
| 5 | A |
| 6 | B |
| 7 | A |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get Agent-Ready](https://trailhead.salesforce.com/content/learn/projects/customize-a-service-agent-with-prompts-flows-and-actions/get-agent-ready)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Service Agent Customization with Prompts, Flows, and Actions**](../README.md) · [↪️ Next **2️⃣ Update a Flow, Agent Action, and Subagent**](../02-update-a-flow-agent-action-and-subagent/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
