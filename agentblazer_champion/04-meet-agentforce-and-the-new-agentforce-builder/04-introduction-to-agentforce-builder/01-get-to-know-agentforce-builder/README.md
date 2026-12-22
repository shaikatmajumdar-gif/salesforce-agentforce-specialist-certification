# Get to Know Agentforce Builder

> [!NOTE]
>
> Section 1 of 1 · Module [Introduction to Agentforce Builder](https://trailhead.salesforce.com/content/learn/modules/introduction-to-agent-builder) · original page: [Get to Know Agentforce Builder](https://trailhead.salesforce.com/content/learn/modules/introduction-to-agent-builder/get-to-know-agent-builder)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Agentforce Builder, the step-by-step interface in Agentforce Studio where admins and users with Agentforce permissions create, customize, test, and deploy AI agents to places like Slack, your CRM, or your website. You will tour Agentforce Studio (Build and Observe panes), walk through creating a new agent from a template or description, see the tools for customizing and previewing an agent (Explorer palette, Canvas, Script view, Preview, Settings, Asset Library), learn how versions are saved and committed, and learn how Agentforce Observability (Analytics and Optimization) helps you improve an agent after release. Earning the Introduction to Agentforce and Autonomous Agents badges first is recommended.

---
---

[↩️ Back to **Introduction to Agentforce Builder**](../README.md)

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

### 1. What Agentforce Builder is for

- Agentforce lets you assemble a workforce of AI agents that help customers and employees, for example prospecting help for sales reps, handling customer service requests, and sales role-play feedback.
- If you are a Salesforce admin or have Agentforce permissions, you can build agents.
- Agentforce Builder is a step-by-step guided interface that helps you create and deploy agents to places like Slack, your CRM, or your website.
- You can also customize, preview, and fine-tune agents in Agentforce Builder.

### 2. Agentforce Studio

- Find Agentforce Studio in the App Launcher.
- The Build pane lets you access the agents you created, launch Agentforce Test Suites, create or modify prompt templates, add or update data your agent can access (data libraries, retrievers, search indexes), and choose which AI models your agents use.
- The Observe pane has tools to monitor agent performance through agent analytics, and to review agent insights and session data from customer or employee interactions.
- In the Agents panel you see a clickable list of all your agents and a New Agent button that opens Agentforce Builder to create a new agent.

### 3. Building a new agent

- Clicking New Agent starts a guided process.
- Step 'What do you want your agent to do?': choose from many preconfigured agent templates, or type the agent's purpose if no template fits.
- Using a preconfigured template is best practice because common subagents, actions, and variables are already included for that type of agent.
- The template you choose or the description you write defines the subagents and actions associated with your agent.
- Step 'Name your agent': choose a descriptive name.
- After naming the agent and clicking Let's Go, relevant subagents and actions are automatically associated and the agent becomes functional.

### 4. Customizing and testing your agent

- Explorer palette: add or edit subagents, actions, variables, data sources, and more.
- Canvas panel: modify the agent with the natural language editor, add logic with quick actions, or use the picker to add resources like subagents, actions, and variables.
- Preview mode: test your agent and view behind-the-scenes conversation details showing which subagents, actions, instructions, and reasoning were used to answer your preview queries; refine until it is right.
- Canvas and Script views: switch between the natural language Canvas and the code-based Script view; changes in one show up in the other.
- Conversation Preview pane: interact with the agent using real-world scenarios it was designed for, or not designed for, to see how it performs.
- Save stores the current draft. Commit creates a version you can activate to make it available to users. A committed version cannot be modified, but you can create a draft and modify that.
- Settings menu: edit the agent's name and description, set the languages it responds in, write instructions guiding how it interacts with users, and customize welcome and error messages to match your business's voice and tone.
- Asset Library: add or update subagents and actions by adding existing ones or creating new ones.

### 5. Agentforce Observability

- Use the Observe pane in Agentforce Studio to see how a released agent performs and what to improve.
- Agentforce Analytics captures every event and interaction within a session and logs them as individual events that you can query to optimize your agent.
- Agentforce Optimization digs into conversations for insights on issues like unresolved interactions and knowledge gaps; capabilities include intents, quality scores, session analysis, and trend identification.
- Some Observability tools require Data 360 licenses.
- Use what you learn to return to Agentforce Builder and refine the agent.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce Builder | The guided, step-by-step interface for creating, customizing, previewing, and deploying Agentforce agents. |
| Agentforce Studio | The area, found in the App Launcher, containing the Build and Observe panes and the Agents panel. |
| Build pane | Studio area for accessing agents, Agentforce Test Suites, prompt templates, data libraries, retrievers, search indexes, and AI model choices. |
| Observe pane | Studio area with tools to monitor agent performance through analytics, insights, and session data. |
| Agent template | A preconfigured agent type that already includes common subagents, actions, and variables; the best practice starting point. |
| Explorer palette | Tool for adding or editing subagents, actions, variables, data sources, and more. |
| Canvas | Natural language editing view for modifying the agent, with quick actions and a picker for resources. |
| Script view | Code-based view of the agent that stays in sync with Canvas view. |
| Preview mode / Conversation Preview | Where you test the agent and see behind-the-scenes details of the subagents, actions, instructions, and reasoning it used. |
| Commit | Creates a version of the agent that can be activated; a committed version cannot be edited, but you can create and modify a draft. |
| Asset Library | Place to add existing or create new subagents and actions. |
| Agentforce Analytics | Observability tool logging every session event and interaction as individual, queryable events. |
| Agentforce Optimization | Observability tool for conversation insights such as intents, quality scores, session analysis, and trends, revealing unresolved interactions and knowledge gaps. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can describe how Agentforce Builder's guided setup helps create agents.
- [ ] I can explain what the Build and Observe panes of Agentforce Studio are for.
- [ ] I know why preconfigured templates are best practice and what defines an agent's subagents and actions.
- [ ] I can list the customization tools: Explorer palette, Canvas, Script view, Preview, Settings, and Asset Library.
- [ ] I understand save versus commit, and that committed versions can't be modified.
- [ ] I can distinguish Agentforce Analytics from Agentforce Optimization.
- [ ] I remember that some Observability tools require Data 360 licenses.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What influences the subagents and actions that are associated with your agent?

- [ ] A. The variables you set
- [x] **B. The template you choose or the description of the agent you write** ✅
- [ ] C. Data sources
- [ ] D. The language settings your agent interacts in

**Answer:** B

> [!TIP]
>
> **Why:** The template you choose or the purpose description you type defines the subagents and actions associated with the agent. Variables, data sources, and language settings are customizations you make afterward.

### Question 2

Where can you test your agent’s performance?

- [ ] A. In the Language settings panel
- [ ] B. In a predefined template
- [x] **C. In Preview mode** ✅
- [ ] D. In the Agent Router

**Answer:** C

> [!TIP]
>
> **Why:** Preview mode (the Conversation Preview pane) lets you try the agent and see which subagents, actions, instructions, and reasoning it used. Language settings and templates are for configuration, and the Agent Router is not part of this unit's testing tools.

### Question 3

Why is using a preconfigured agent template considered best practice?

- [ ] A. It removes the need to name the agent
- [x] **B. Common subagents, actions, and variables for that job are already included** ✅
- [ ] C. It skips the need to preview the agent
- [ ] D. It automatically activates the agent for users

**Answer:** B

> [!TIP]
>
> **Why:** Templates come with common subagents, actions, and variables for the job. You still name, test, commit, and activate the agent.

### Question 4

Which Agentforce Studio pane would you use to view agent analytics and session data?

- [ ] A. Build pane
- [x] **B. Observe pane** ✅
- [ ] C. Agents panel only
- [ ] D. Settings menu

**Answer:** B

> [!TIP]
>
> **Why:** The Observe pane holds the monitoring tools: analytics, insights, and session data. The Build pane is for creating and managing agents, prompt templates, data, and models.

### Question 5

Which tasks can you do in the Build pane of Agentforce Studio? (Select all that apply.)

- [x] **A. Launch Agentforce Test Suites** ✅
- [x] **B. Create or modify prompt templates** ✅
- [x] **C. Choose which AI models your agents use** ✅
- [ ] D. Review quality scores of conversations in session analysis

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The Build pane covers test suites, prompt templates, data (libraries, retrievers, search indexes), and AI model choice. Reviewing conversation insights belongs to Observability (the Observe pane).

### Question 6

What is true about a committed version of an agent?

- [ ] A. It can be edited directly at any time
- [x] **B. It can be activated, but cannot be modified; you create a draft to make changes** ✅
- [ ] C. It is automatically deleted when you save a draft
- [ ] D. It can only be used in Slack

**Answer:** B

> [!TIP]
>
> **Why:** Committing creates a version you can activate for users. Committed versions can't be modified, but you can create a draft and modify it.

### Question 7

How do the Canvas and Script views relate?

- [ ] A. They are independent; changes in one don't affect the other
- [x] **B. Changes in Canvas view show up in Script view, and vice versa** ✅
- [ ] C. Script view is read-only
- [ ] D. Canvas view is only available after activation

**Answer:** B

> [!TIP]
>
> **Why:** Canvas is natural language and Script is code-based, and the two stay in sync both ways.

### Question 8

Where can you customize an agent's welcome and error messages and set the languages it responds in?

- [x] **A. Settings menu** ✅
- [ ] B. Explorer palette
- [ ] C. Asset Library
- [ ] D. Observe pane

**Answer:** A

> [!TIP]
>
> **Why:** The Settings menu is where you edit name, description, languages, instructions, and welcome and error messages. The Explorer palette and Asset Library handle subagents, actions, variables, and data sources.

### Question 9

Which Observability capability logs every event and interaction in a session as individual events you can query?

- [x] **A. Agentforce Analytics** ✅
- [ ] B. Agentforce Optimization
- [ ] C. Asset Library
- [ ] D. Conversation Preview

**Answer:** A

> [!TIP]
>
> **Why:** Agentforce Analytics captures and logs each event. Agentforce Optimization instead provides insights like intents, quality scores, session analysis, and trends to find unresolved interactions and knowledge gaps.

### Question 10

What happens after you name your agent and click Let’s Go?

- [ ] A. Nothing until you manually add each subagent
- [x] **B. Relevant subagents and actions are automatically associated and the agent becomes functional** ✅
- [ ] C. The agent is automatically released to all users
- [ ] D. The agent is converted to Script view only

**Answer:** B

> [!TIP]
>
> **Why:** Based on your template or description, relevant subagents and actions are associated automatically, and the agent becomes functional so you can try it and customize it further. It isn't released to users until you commit and activate it.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | B |
| 5 | A, B, C |
| 6 | B |
| 7 | B |
| 8 | A |
| 9 | A |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get to Know Agentforce Builder](https://trailhead.salesforce.com/content/learn/modules/introduction-to-agent-builder/get-to-know-agent-builder)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Introduction to Agentforce Builder**](../README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
