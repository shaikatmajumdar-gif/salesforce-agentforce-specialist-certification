# Get to Know Sales Cloud Coach

> [!NOTE]
>
> Section 1 of 3 · Module [Agentforce Sales Coach Setup and Customization](https://trailhead.salesforce.com/content/learn/modules/agentforce-for-sales-coaching-setup-and-customization) · original page: [Get to Know Sales Cloud Coach](https://trailhead.salesforce.com/content/learn/modules/agentforce-for-sales-coaching-setup-and-customization/get-to-know-agentforce-sales-coach)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Agentforce Sales Coach, a Salesforce solution that gives sellers deal-specific, personalized, on-demand coaching on their messaging and customer communication. It explains the value for reps and managers, then walks through what comes out of the box (subagents, actions, instructions, prompts, prompt templates, and Prompt Builder) and the features required to set it up (Agentforce, Einstein Generative AI, Agentforce Studio, Data 360). Time estimate is about 5 minutes, and the unit ends with a quiz challenge worth 100 points.

---
---

[↩️ Back to **Agentforce Sales Coach Setup and Customization**](../README.md) · [↪️ Next **2️⃣ Enable and Set Up Sales Cloud Coach**](../02-enable-and-set-up-sales-cloud-coach/README.md)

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

### 1. Value of Agentforce Sales Coach

- Sales teams face constant change: reps leave, inexperienced reps struggle with negotiations, and managers lack time to review every deal or give 1:1 coaching.
- Agentforce Sales Coach gives deal-specific, personalized feedback to sellers on their messaging and customer communication.
- Autonomous, on-demand coaching: reps get guidance anytime without needing a live coach.
- Pitch practice before meetings: sellers rehearse and get tailored, actionable feedback based on the deal and its current stage.
- AI-driven role-play scenarios: reps practice tough conversations with a simulated customer or buyer.
- Personalized feedback on role-plays: insights are specific to the rep's deal.
- Managers benefit because the coach can process all the data and is available anytime, with knowledge of every opportunity, so managers can scale.
- At its simplest, it helps reps work through questions and objections before they get on the phone.

### 2. Out-of-the-box components

- Agentforce Sales Coach ships with prebuilt subagents, actions, and prompt templates so you can start quickly.
- Subagents group actions into functional jobs to be done, limiting the agent to only the actions relevant to the subagent at hand.
- Actions are the specific set of things an agent can do within a subagent. You can customize them with natural language instructions that guide which actions to take or which clarifying questions to ask.
- Instructions describe what an action does and when to use it in a conversation.
- A prompt is a natural language query telling the large language model (LLM) what you want. It can be a question, statement, response, or detailed set of instructions.
- A prompt template is used to create prompts. It has placeholders for details about customers, products, and more, and merges data each time it is used to produce a personalized prompt and response. Templates are reusable and key to scalable AI.
- Prompt Builder is the tool used to create and manage prompts that integrate generative AI into workflows, particularly in CRM.

### 3. Prebuilt subagents

- There are currently three prebuilt subagents: Agentforce Sales Coach: Opportunity Coaching; Agentforce Sales Coach: Negotiation/Review Role-Play; and Agentforce Sales Coach: Proposal Quote Role-Play.
- The Negotiation/Review Role-Play and Proposal Quote Role-Play subagents let the coach simulate a customer in role-play scenarios. They are preconfigured with a description, scope, and instructions informed by best practices.
- The Opportunity Coaching subagent gives the rep feedback after a role-play or pitch practice. It has preconfigured description and scope, plus actions that give feedback based on best practices for five opportunity stages: Qualification, Needs Analysis, Discovery, Proposal/Pricing, and Negotiation/Review.
- Each supported stage has a prompt template that gives the LLM stage-specific criteria. In Prompt Builder you can review each template's criteria to see what CRM data the coach can access and what stage-specific questions it expects the rep to answer.

### 4. Prompts drive feedback

- During role-play, Topics (subagents) and Instructions tell the agent what to do, but the actual feedback is driven by the prompt.
- The prompt holds the grounding data, evaluation criteria, and feedback format.
- Feedback depends first on the opportunity stage. Each stage's prompt template has stage-specific questions, and responses are analyzed with cross-references to CRM data if available. This makes feedback specific, relevant, and easy to understand.

### 5. Required features

- Agentforce: used to configure and manage agents.
- Einstein Generative AI: powers prompt templates and guides the LLM to generate feedback for the rep.
- Agentforce Studio: used to configure subagents and actions, power the agent, and equip it to role-play and generate feedback.
- Data 360: hosts files and supports retrieval-augmented generation (RAG).

### 6. Resources

- Salesforce Help articles: Agentforce Sales Coach Overview, Considerations, Generative AI Considerations, and Ethical Guidance for Agentforce Sales Coach.
- The next step after this unit is learning how to set up the coach.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce Sales Coach | A Salesforce solution giving sellers autonomous, on-demand, deal-specific coaching, pitch practice, and AI-driven role-play with personalized feedback. |
| Subagent | A grouping of actions into a functional job to be done, limiting the agent to relevant actions. |
| Action | A specific task an agent can complete within a subagent; customizable with natural language instructions. |
| Instructions | Text describing what an action does and when to use it in a conversation. |
| Prompt | A natural language query telling the LLM what to do; contains grounding data, evaluation criteria, and feedback format. |
| Prompt template | A reusable template with placeholders that merges data to create personalized prompts. |
| Prompt Builder | The tool for creating and managing prompts that integrate generative AI into workflows, especially in CRM. |
| Agentforce Studio | Used to configure subagents and actions and equip the agent to role-play and generate feedback. |
| Data 360 | Hosts files and supports retrieval-augmented generation (RAG). |
| Einstein Generative AI | Powers prompt templates and guides the LLM to generate feedback for reps. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain how Sales Coach helps both reps and managers.
- [ ] List the four coaching capabilities: on-demand coaching, pitch practice, AI role-play, personalized role-play feedback.
- [ ] Name the three prebuilt subagents and what each does.
- [ ] List the five supported opportunity stages.
- [ ] Define subagent, action, instructions, prompt, prompt template, and Prompt Builder.
- [ ] Explain that the prompt drives feedback (grounding data, criteria, format).
- [ ] Name the four required features and the role of each.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How does Agentforce Sales Coach help a sales rep prepare for meetings with prospects?

- [ ] A. It helps them schedule time with their manager to get guidance.
- [x] **B. It allows reps to practice pitches before they meet with prospective buyers.** ✅
- [ ] C. It searches the web for little-known facts about potential customers so they’re prepared for small talk.
- [ ] D. It helps them with coverage when they’re short-staffed.

**Answer:** B

> [!TIP]
>
> **Why:** Sales Coach offers pitch practice and role-play with tailored feedback before meetings. It doesn't schedule manager time, search the web for small talk, or provide staffing coverage.

### Question 2

What are three out-of-the-box features of Agentforce Sales Coach?

- [ ] A. Agentforce Studio, Einstein Generative AI, and prompts
- [x] **B. Subagents, actions, and prompts** ✅
- [ ] C. Prompts, prompt templates, and roles
- [ ] D. Actions, prompts, and Einstein Generative AI

**Answer:** B

> [!TIP]
>
> **Why:** Sales Coach comes with prebuilt subagents, actions, and prompt templates/prompts. Agentforce Studio and Einstein Generative AI are required features to set up, not out-of-the-box components, and roles aren't a feature.

### Question 3

Which are prebuilt subagents for Agentforce Sales Coach? (Select all that apply.)

- [x] **A. Opportunity Coaching** ✅
- [x] **B. Negotiation/Review Role-Play** ✅
- [x] **C. Proposal Quote Role-Play** ✅
- [ ] D. Lead Scoring

**Answer:** A, B, C

> [!TIP]
>
> **Why:** There are three prebuilt subagents: Opportunity Coaching, Negotiation/Review Role-Play, and Proposal Quote Role-Play. Lead Scoring is not one of them.

### Question 4

Which opportunity stages does the Opportunity Coaching subagent give feedback on?

- [ ] A. Prospecting, Closed Won, Closed Lost
- [x] **B. Qualification, Needs Analysis, Discovery, Proposal/Pricing, Negotiation/Review** ✅
- [ ] C. Qualification, Discovery, Onboarding, Renewal
- [ ] D. Only Negotiation/Review

**Answer:** B

> [!TIP]
>
> **Why:** The subagent covers five stages: Qualification, Needs Analysis, Discovery, Proposal/Pricing, and Negotiation/Review.

### Question 5

What actually drives the feedback the agent generates for a rep?

- [x] **A. The prompt, which holds grounding data, evaluation criteria, and feedback format** ✅
- [ ] B. Only the subagent's description
- [ ] C. The manager's calendar
- [ ] D. Data 360 file names

**Answer:** A

> [!TIP]
>
> **Why:** Topics and instructions direct the agent's behavior in role-play, but feedback is driven by the prompt, which contains the grounding data, evaluation criteria, and format.

### Question 6

Which required feature hosts files and supports retrieval-augmented generation (RAG)?

- [ ] A. Agentforce Studio
- [x] **B. Data 360** ✅
- [ ] C. Einstein Generative AI
- [ ] D. Prompt Builder

**Answer:** B

> [!TIP]
>
> **Why:** Data 360 hosts files and supports RAG. Agentforce Studio configures subagents and actions; Einstein Generative AI powers prompt templates.

### Question 7

What is the purpose of a subagent?

- [ ] A. To store CRM data
- [x] **B. To group actions into functional jobs, limiting the agent to relevant actions** ✅
- [ ] C. To replace prompt templates
- [ ] D. To host files for RAG

**Answer:** B

> [!TIP]
>
> **Why:** Subagents group actions into jobs to be done so the agent only uses actions relevant to the task at hand.

### Question 8

Why are prompt templates considered key to scalable AI implementation?

- [x] **A. They are reusable and merge specific data into placeholders to create personalized prompts** ✅
- [ ] B. They remove the need for an LLM
- [ ] C. They only work for one customer
- [ ] D. They replace CRM data

**Answer:** A

> [!TIP]
>
> **Why:** Templates contain placeholders for customer, product, and other details and merge data each time, so one template yields many personalized prompts.

### Question 9

Which tool lets you review a stage's prompt template criteria to see what CRM data the coach can access?

- [x] **A. Prompt Builder** ✅
- [ ] B. Data 360
- [ ] C. Flow Builder
- [ ] D. Report Builder

**Answer:** A

> [!TIP]
>
> **Why:** In Prompt Builder you can review each stage's prompt template criteria, including accessible CRM data and the stage-specific questions expected of the rep.

### Question 10

How do the role-play subagents help reps?

- [x] **A. They simulate a customer in role-play scenarios** ✅
- [ ] B. They approve discounts
- [ ] C. They schedule meetings
- [ ] D. They write quotes automatically

**Answer:** A

> [!TIP]
>
> **Why:** The Negotiation/Review and Proposal Quote Role-Play subagents let the coach simulate a customer so reps can practice.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | A, B, C |
| 4 | B |
| 5 | A |
| 6 | B |
| 7 | B |
| 8 | A |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get to Know Sales Cloud Coach](https://trailhead.salesforce.com/content/learn/modules/agentforce-for-sales-coaching-setup-and-customization/get-to-know-agentforce-sales-coach)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Sales Coach Setup and Customization**](../README.md) · [↪️ Next **2️⃣ Enable and Set Up Sales Cloud Coach**](../02-enable-and-set-up-sales-cloud-coach/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
