# Learn About Agentforce Builder

> [!NOTE]
>
> Section 1 of 2 · Module [Quick Start: Assemble a Service Agent with Agentforce Builder](https://trailhead.salesforce.com/content/learn/modules/quick-start-assemble-a-service-agent-with-agentforce-builder) · original page: [Learn About Agentforce Builder](https://trailhead.salesforce.com/content/learn/modules/quick-start-assemble-a-service-agent-with-agentforce-builder/learn-about-agentforce-builder)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Agentforce Builder through the Coral Cloud Resorts scenario. Coral Cloud has a busy season coming and needs to scale its customer service quickly, so it uses Agentforce Builder to create a service agent that answers activity questions, checks availability and books activities. The unit covers the badge's learning objectives and the four strengths of Agentforce Builder: natural language, portability, flexibility and real-time visibility. It then walks through the setup you do first: creating an Agentforce Builder Playground, turning on Agentforce Studio, and publishing the Experience Cloud site where the agent will be deployed. It takes about 10 minutes and ends with a +500 point challenge.

---
---

[↩️ Back to **Quick Start: Assemble a Service Agent with Agentforce Builder**](../README.md) · [↪️ Next **2️⃣ Build with Agentforce Builder**](../02-build-with-agentforce-builder/README.md)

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

### 1. Learning objectives of the badge

- Use Agentforce Builder to create a service agent.
- Create a custom subagent for the service agent.
- Build custom actions with flows.
- Update an existing deployment flow.
- Add a service agent to an Experience Cloud site.

### 2. Coral Cloud Resorts scenario

- Coral Cloud Resorts is known for destination activities and top-notch customer service.
- Its customer service agents are busy recommending and booking activities, and the busy season means it needs to scale service assistance quickly.
- A service agent built with Agentforce Builder helps answer on-site activity questions, check availability, make bookings and more, accurately and securely.

### 3. What makes Agentforce Builder special

- Natural language: describe what you want an agent to do, and AI helps generate subagents, instructions and actions. It can also help add guardrails and logic for more control, so agents stay flexible and predictable.
- Portability: build text-first, without buried settings or scattered text boxes. Agents are written in clear natural language in the Canvas view, so they are easy to copy, paste, reuse and share across teams or environments.
- Flexibility: chat with the integrated assistant, build in natural language on the Canvas view with expandable blocks, or toggle to the scripting view, which has syntax highlighting and real-time validation.
- Agent Script is the new language for building and powering agents in Agentforce Builder. It combines the flexibility of natural language with the reliability of programmatic expressions.
- Real-time visibility: send a message in the Preview panel to see how the agent responds before going live. You get a detailed interaction summary, an AI-generated overview and visibility into key events. Hover over a step to see metadata and drill into where things went right or wrong.

### 4. Get a playground

- This badge needs a new custom Agentforce Builder Playground that contains Agentforce Studio and sample data.
- Click Create Playground, then Yes, Create Playground. The org is attached to your Trailhead account automatically.
- Note the org's expiration date and finish the badge before then. If the org expires before you complete all units, you lose your work and must start over.
- Click Launch to open the playground.

### 5. Enable Agentforce Studio

- Open Setup from the gear menu. It opens in a new tab.
- In Quick Find, search for and select Salesforce Go.
- In the Search features box, enter and select Agentforce Studio.
- Click Get Started, then Turn On, then Turn On again in the confirmation window.

### 6. Publish the Experience Cloud site

- The agent is deployed through Coral Cloud's Experience Cloud site, so the site must be published first.
- In Setup Quick Find, search for and select All Sites.
- Click Builder next to the coral-cloud site, and click OK if a popup appears.
- Click Publish in the upper right, click Publish in the confirmation window, then click Got It.
- You can close the Experience Site browser tab afterwards.

### 7. Resources

- Salesforce Help: Agent Script.
- Salesforce Help: Build Enterprise-Ready Agents with the New Agentforce Builder.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce Builder | The tool used to create and customize agents using natural language, Canvas view, a scripting view and a Preview panel. |
| Agent Script | The new language for building and powering agents in Agentforce Builder. It combines natural-language flexibility with the reliability of programmatic expressions. |
| Canvas view | The view in Agentforce Builder where you write agents in clear natural language using expandable blocks. |
| Preview panel | The panel where you send messages to test an agent before going live and see an interaction summary, AI-generated overview and key events. |
| Agentforce Builder Playground | A custom Trailhead org that contains Agentforce Studio and sample data. It expires, so you must finish the badge before then. |
| Agentforce Studio | The org feature you turn on through Salesforce Go in Setup to start building agents. |
| Experience Cloud site (coral-cloud) | The site through which the service agent is deployed. It must be published before deployment. |
| Guardrails | Controls and logic that keep agents predictable. Agentforce Builder can help you add them. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can list the badge's five learning objectives.
- [ ] I can explain the Coral Cloud Resorts scenario.
- [ ] I can name the four strengths of Agentforce Builder and describe each.
- [ ] I know Agent Script is the language for Agentforce Builder agents.
- [ ] I know how to create and launch the playground and why its expiration date matters.
- [ ] I can enable Agentforce Studio through Salesforce Go in Setup.
- [ ] I can publish the coral-cloud Experience Cloud site from All Sites.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which language is used to build and power agents in Agentforce Builder?

- [ ] A. Apex
- [x] **B. Agent Script** ✅
- [ ] C. Visualforce
- [ ] D. SOQL

**Answer:** B

> [!TIP]
>
> **Why:** Agent Script is the new language for Agentforce Builder. It combines natural-language flexibility with programmatic reliability. The other options are not the agent-building language.

### Question 2

Which of the following are highlighted strengths of Agentforce Builder? Select all that apply.

- [x] **A. Natural language** ✅
- [x] **B. Portability** ✅
- [x] **C. Flexibility** ✅
- [x] **D. Real-time visibility** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The unit lists natural language, portability, flexibility and real-time visibility.

### Question 3

Where do you enable Agentforce Studio in Setup?

- [x] **A. Salesforce Go** ✅
- [ ] B. All Sites
- [ ] C. Flow Builder
- [ ] D. Users

**Answer:** A

> [!TIP]
>
> **Why:** Search for Salesforce Go in Quick Find, then search for Agentforce Studio and turn it on. All Sites is used for publishing the Experience Cloud site.

### Question 4

Which site do you publish to prepare for deploying the agent?

- [x] **A. coral-cloud** ✅
- [ ] B. trailhead-site
- [ ] C. agent-portal
- [ ] D. service-console

**Answer:** A

> [!TIP]
>
> **Why:** The coral-cloud Experience Cloud site is opened with Builder from All Sites and then published.

### Question 5

What happens if your playground expires before you finish all units of the badge?

- [ ] A. You get an automatic extension
- [x] **B. You lose access to your work and must start over** ✅
- [ ] C. Your work moves to a new org
- [ ] D. Nothing, because the data is kept

**Answer:** B

> [!TIP]
>
> **Why:** Expiry means you lose access to your work and must start over, so note the expiration date.

### Question 6

Which feature lets you test an agent's responses before going live and see key events and metadata?

- [x] **A. Preview panel** ✅
- [ ] B. Experience Builder
- [ ] C. Setup Audit Trail
- [ ] D. Data Loader

**Answer:** A

> [!TIP]
>
> **Why:** Real-time visibility comes from the Preview panel, which shows an interaction summary, an AI-generated overview and key events.

### Question 7

Which benefit describes writing agents text-first in the Canvas view so they are easy to copy, paste and reuse across teams?

- [x] **A. Portability** ✅
- [ ] B. Real-time visibility
- [ ] C. Scalability
- [ ] D. Encryption

**Answer:** A

> [!TIP]
>
> **Why:** Portability means text-first agents that can be shared across teams or environments.

### Question 8

Which ways can you create and edit agents in Agentforce Builder? Select all that apply.

- [x] **A. Chat with the integrated assistant** ✅
- [x] **B. Build in natural language on the Canvas view** ✅
- [x] **C. Toggle to the script view with syntax highlighting and real-time validation** ✅
- [ ] D. Only through Apex code

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Flexibility means several ways to build: assistant chat, Canvas view and script view. Apex-only is not accurate.

### Question 9

What is the first publishing step after clicking Builder next to the coral-cloud site in All Sites?

- [x] **A. Click OK if a popup appears, then click Publish in the upper right** ✅
- [ ] B. Delete the site
- [ ] C. Click Turn On
- [ ] D. Create a new playground

**Answer:** A

> [!TIP]
>
> **Why:** After opening Builder, dismiss any popup with OK, click Publish, confirm Publish, then click Got It.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A, B, C, D |
| 3 | A |
| 4 | A |
| 5 | B |
| 6 | A |
| 7 | A |
| 8 | A, B, C |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Learn About Agentforce Builder](https://trailhead.salesforce.com/content/learn/modules/quick-start-assemble-a-service-agent-with-agentforce-builder/learn-about-agentforce-builder)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Quick Start: Assemble a Service Agent with Agentforce Builder**](../README.md) · [↪️ Next **2️⃣ Build with Agentforce Builder**](../02-build-with-agentforce-builder/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
