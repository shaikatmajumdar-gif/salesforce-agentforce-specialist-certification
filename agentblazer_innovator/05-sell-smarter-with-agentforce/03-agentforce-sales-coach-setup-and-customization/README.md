# Agentforce Sales Coach Setup and Customization

> [!NOTE]
>
> Study guide for the Trailhead module [Agentforce Sales Coach Setup and Customization](https://trailhead.salesforce.com/content/learn/modules/agentforce-for-sales-coaching-setup-and-customization) · 3 sections · 30 quiz questions · ~30 mins · +300 Points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Sell Smarter with Agentforce**](../README.md) · [⬅️ Previous **2️⃣ Agents for Customer Engagement at Scale**](../02-agents-for-customer-engagement-at-scale/README.md) · [↪️ Next **4️⃣ Build Your First Sales Coach**](../04-build-your-first-sales-coach/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Get to Know Sales Cloud Coach](01-get-to-know-sales-cloud-coach/README.md) · 10 questions
   - This unit introduces Agentforce Sales Coach, a Salesforce solution that gives sellers deal-specific, personalized, on-demand coaching on their messaging and customer communication. It explains the value for reps and managers, then walks through what comes out of the box (subagents, actions, instructions, prompts, prompt templates, and Prompt Builder) and the features required to set it up (Agentforce, Einstein Generative AI, Agentforce Studio, Data 360). Time estimate is about 5 minutes, and the unit ends with a quiz challenge worth 100 points.
2. [2️⃣ Enable and Set Up Sales Cloud Coach](02-enable-and-set-up-sales-cloud-coach/README.md) · 9 questions
   - This unit walks through enabling and setting up Agentforce Sales Coach, an agent that gives sales reps personalized coaching on the opportunity they are working on. You use the Agentforce Sales Coach Setup wizard to enable supporting features (including Data Cloud), create a dedicated agent user, assign permission sets, add the Sales Coach component to the Opportunity record page, and then create and configure the agent in Agentforce Builder. The steps need Agentforce permissions. Agentforce isn't available in a standard Trailhead Playground, so you use a special playground or an org that has it.
3. [3️⃣ Customize Sales Cloud Coach](03-customize-sales-cloud-coach/README.md) · 11 questions
   - This unit shows how to customize Agentforce Sales Coach after you've created it. Sales Coach works out of the box for first pitches, initial customer discovery, negotiations, objections and proposals. You can tailor two things: the Role-Play subagent (Topics and Instructions, edited in Agentforce Builder) and the Feedback prompts (edited in Prompt Builder). The unit walks through a competitor example ("ClearTech") for both. It then covers prompt-writing best practices: section labels, null data, the word "within", and wording that gets the LLM to comply. It also covers a prompt template and how to test prompts, Topics and Instructions. It takes about 15 minutes.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Get to Know Sales Cloud Coach

- [ ] Explain how Sales Coach helps both reps and managers.
- [ ] List the four coaching capabilities: on-demand coaching, pitch practice, AI role-play, personalized role-play feedback.
- [ ] Name the three prebuilt subagents and what each does.
- [ ] List the five supported opportunity stages.
- [ ] Define subagent, action, instructions, prompt, prompt template, and Prompt Builder.
- [ ] Explain that the prompt drives feedback (grounding data, criteria, format).
- [ ] Name the four required features and the role of each.

### Enable and Set Up Sales Cloud Coach

- [ ] Open the setup wizard via Quick Find `Sales Coach` and click Enable All.
- [ ] Confirm Data Cloud is set up (Your Home Org Details visible), then refresh and toggle Sales Coach on.
- [ ] Create the Sales Coach Agent user (Einstein Agent license, Einstein Agent User profile, unique username).
- [ ] Assign the Sales Coach Agent permission set to the agent user.
- [ ] Assign yourself the Manage and Use Agentforce Sales Coach permission sets.
- [ ] Add Sales Coach to the Opportunity record page, then Save, Activate, and Assign as Org Default.
- [ ] Create the agent in Agentforce Builder: review topics, set name, API name, role, company, agent user, and Enhanced Event Logs.
- [ ] Keep the default language and tone, leave Select Data blank, and click Create.

### Customize Sales Cloud Coach

- [ ] I can name the two things customized in this unit: Role-Play Topics/Instructions and Feedback prompts.
- [ ] I can describe the path to Agentforce Builder and why you must Deactivate before editing, then Activate after saving.
- [ ] I know Instructions are set at the Topic level, not the Action level, and may be repeated across Topics.
- [ ] I know the OffTopic subagent cannot be disabled.
- [ ] I can describe the steps to edit a Feedback prompt: Prompt Builder, Deactivate, Save as a New Version, then edit.
- [ ] I can explain the best practices: section labels and delimiters, null-data handling, 'within', and 'must strictly', 'always' and imperative verbs.
- [ ] I can list the six parts of the prompt template.
- [ ] I know how to test a prompt (Test Inputs, transcript, Preview) and a Topic (Conversation Preview).
- [ ] I can answer both knowledge-check questions: 'within' = True, and Actions as the customization feature.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Agentforce Sales Coach Setup and Customization](https://trailhead.salesforce.com/content/learn/modules/agentforce-for-sales-coaching-setup-and-customization)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Sell Smarter with Agentforce**](../README.md) · [⬅️ Previous **2️⃣ Agents for Customer Engagement at Scale**](../02-agents-for-customer-engagement-at-scale/README.md) · [↪️ Next **4️⃣ Build Your First Sales Coach**](../04-build-your-first-sales-coach/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
