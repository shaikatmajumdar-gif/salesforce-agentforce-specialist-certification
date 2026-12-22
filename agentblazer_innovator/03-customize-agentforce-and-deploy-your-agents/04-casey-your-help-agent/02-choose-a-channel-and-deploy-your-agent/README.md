# Choose a Channel and Deploy Your Agent

> [!NOTE]
>
> Section 2 of 2 · Module [Casey, Your Help Agent](https://trailhead.salesforce.com/content/learn/modules/agentforce-help-agent) · original page: [Choose a Channel and Deploy Your Agent](https://trailhead.salesforce.com/content/learn/modules/agentforce-help-agent/choose-a-channel-and-deploy-your-agent)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers how to choose a deployment channel for a Coral Cloud Resorts Agentforce Help Agent, create a sample Help Portal, test the agent's answers, add the agent to an existing Experience Site, and manage or extend your agents afterward. The guided setup offers five channels (Web Chat, Help Portal, WhatsApp, SMS, Voice), and you can combine them. In the practice org you deploy to the Help Portal (site name `CCHelpPortal`) and to the `coral-cloud` Experience Site using the Embedded Messaging component. Voice is not enabled in the practice org.

---
---

[↩️ Back to **Casey, Your Help Agent**](../README.md) · [⬅️ Previous **1️⃣ Create and Ground Your Help Agent**](../01-create-and-ground-your-help-agent/README.md)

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

### 1. Choosing a channel

- The guided setup lists five channels: Web Chat, Help Portal, WhatsApp, SMS, and Voice. The practice org does not have Voice enabled.
- You aren't limited to one channel. On the Add to Channels screen you can pick any combination, for example Help Portal and Voice together.
- Web Chat is the fastest path if you already have an external help site. Salesforce generates an asynchronous JavaScript snippet mapped to your site and agent.
- For Web Chat you must enter the domain of the site (for example, yourcompany.com) before copying the snippet. The snippet is authorized to run only on that domain, so on an unauthorized domain the agent won't activate. This is a security requirement.
- Help Portal is for orgs with no help site, or for a purpose-built AI-first experience. It is an Agentforce Customer Service Portal that comes as a sample portal with a prompt bar and conversation interface.
- The Help Portal is a starter, not a fully customized production-ready site. You can extend it later in Experience Builder with suggested themes, personalizations, branded components, and multiple workflow-driven agents.
- Voice deploys the agent as a voice AI agent. Setup covers greetings, voice tone, a default phone number, and an escalation path including handoff to human agents. It integrates with Agentforce Contact Center and Salesforce telephony partners. The AI Integration for Agentforce Contact Center badge covers it in more depth.
- The Help Agent can also be deployed to Salesforce Experience Sites and to third-party channels such as WhatsApp. Third-party channels need manual setup outside the guided setup. See the Provide Conversation Support with Messaging documentation.

### 2. Creating the Help Portal

- Click Manage under Help Portal, enter `CCHelpPortal` as the Site Name, optionally adjust the colors, and click Create and Deploy.
- Creating the sample portal can take a few minutes.
- Wait until the Help Portal status is Ready in the Your Agent section and the URL is listed. Then click Continue.

### 3. Testing the agent in the Help Portal

- On the next screen, review the Next steps and Agent details sections. In the Channels section, click the `CCHelpPortal` URL to open the portal in a new tab.
- Sample questions from the grounded PDF: When is check-out? Are pets allowed? How much does it cost to cancel my reservation within 7 days?
- Press Enter after each question. The input screen switches to conversation mode automatically, so you don't need to re-enter the question.
- The agent cites its sources by default. Click Sources under an answer to see a link to the PDF.
- Test the boundaries by asking something not covered by the grounded knowledge. A well-grounded agent should politely decline or offer to route you to a service rep. It should not hallucinate.
- To start a new chat, click the + next to New chat and click OK.

### 4. Adding the agent to an Experience Site

- Coral Cloud Resorts has an existing Experience Site (`coral-cloud`). Publish it first so it is ready for the Help Agent.
- In Setup, search All Sites in Quick Find and click Builder next to the coral-cloud site. Click Publish, confirm, and click Got It.
- Open the Components widget, search for Embedded Messaging, and drag it onto the page (for example, over the Book an Experience of a Lifetime section). Placement is up to you.
- In the component menu, use the Embedded Web Deployment dropdown to select the Help Agent deployment.
- Publish again and confirm. Then use the Experience Builder menu and View coral-cloud to open the live site. Publishing can take a few minutes.
- Click the Ask Me Anything button in the lower-right corner to chat with the agent. The agent is now live in two channels: Help Portal and Experience Site.

### 5. Managing and extending agents

- From the Help Agent tab, click Manage Agents at the bottom to see all your Help Agents, their version numbers, and their status (Draft, Active, or Inactive).
- From this view you can create additional agents, manage versions, and open any agent in the full Agentforce Agent Builder.
- Each time you edit and redeploy an agent, a new version is created so you can track changes.
- In Agent Builder you can add custom actions, topics, and integrations beyond the guided setup.
- The Help Agent is an Agentforce Agent. It runs alongside your other agents and can be extended with the same tools (actions, flows, Apex).
- Remember to add escalation to a human service rep. See the help article Understanding Escalations from Help Agent to Service Rep.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Web Chat channel | Channel for an existing external help site. Salesforce generates an asynchronous JavaScript snippet that is restricted to the domain you enter. |
| Help Portal | A sample Agentforce Customer Service Portal with a prompt bar and conversation interface. It is a starter site that you can extend in Experience Builder. |
| Voice channel | Deploys the agent as a voice AI agent, with greetings, voice tone, a default phone number, and an escalation path. It uses Agentforce Contact Center. |
| Embedded Messaging component | An Experience Builder component that you add to an Experience Site and link to the Help Agent's Embedded Web Deployment. |
| Manage Agents | View listing your Help Agents with their versions and statuses (Draft, Active, Inactive). From it you can create agents or open them in Agent Builder. |
| Grounding | Basing the agent's answers on your own knowledge, such as the uploaded PDF. A grounded agent cites sources and declines questions it can't answer instead of hallucinating. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Name the five channels in guided setup and note that Voice isn't enabled in the practice org.
- [ ] Explain why Web Chat requires a domain.
- [ ] Describe the Help Portal as a starter Agentforce Customer Service Portal.
- [ ] Recall the site name `CCHelpPortal` and wait for the Ready status.
- [ ] Test the agent with PDF questions, check Sources, and test out-of-scope questions.
- [ ] List the steps to add Embedded Messaging to the `coral-cloud` site.
- [ ] Explain what Manage Agents offers (versions, statuses, Agent Builder).
- [ ] Remember to add escalation to a human service rep.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which channels are available in the Help Agent guided setup?

- [x] **A. Web Chat, Help Portal, WhatsApp, SMS, and Voice** ✅
- [ ] B. Only Web Chat and Help Portal
- [ ] C. Only Help Portal and Voice
- [ ] D. Email, Web Chat, and Fax

**Answer:** A

> [!TIP]
>
> **Why:** All five channels (Web Chat, Help Portal, WhatsApp, SMS, Voice) appear in the guided setup. Voice is not enabled in the practice org, though.

### Question 2

Can you deploy one Help Agent to more than one channel?

- [ ] A. No, only one channel per agent
- [x] **B. Yes, any combination from the Add to Channels screen** ✅
- [ ] C. Only if the channels are both voice channels
- [ ] D. Only after creating a new agent for each channel

**Answer:** B

> [!TIP]
>
> **Why:** You can add the agent to any combination of channels, for example Help Portal and Voice together.

### Question 3

Why do you enter a domain when setting up Web Chat?

- [ ] A. To name the agent
- [x] **B. To authorize the generated JavaScript to run only on that domain** ✅
- [ ] C. To pick the portal colors
- [ ] D. To enable Voice

**Answer:** B

> [!TIP]
>
> **Why:** The domain is a security requirement. If the snippet is copied to an unauthorized domain, the agent won't activate.

### Question 4

Which channel is the fastest path for an organization that already has an external help site?

- [ ] A. Voice
- [ ] B. Help Portal
- [x] **C. Web Chat** ✅
- [ ] D. Experience Site only

**Answer:** C

> [!TIP]
>
> **Why:** Web Chat generates an asynchronous JavaScript snippet that you add to your existing site.

### Question 5

Which statements about the sample Help Portal are true?

- [x] **A. It is an Agentforce Customer Service Portal** ✅
- [ ] B. It is a fully customized production-ready site
- [x] **C. It can be extended later through Experience Builder** ✅
- [x] **D. It includes a prompt bar and conversation interface** ✅

**Answer:** A, C, D

> [!TIP]
>
> **Why:** It is a starter portal with a prompt bar and conversation interface that you can extend in Experience Builder. It is not production-ready.

### Question 6

What should you do after clicking Create and Deploy for the Help Portal?

- [ ] A. Click Continue immediately
- [x] **B. Wait for the status to be Ready and the URL to be listed** ✅
- [ ] C. Delete the site
- [ ] D. Publish the coral-cloud site

**Answer:** B

> [!TIP]
>
> **Why:** Creation can take a few minutes. Wait until the status is Ready and the URL appears in the Your Agent section, then click Continue.

### Question 7

You ask the Help Agent a question that isn't covered by its grounded knowledge. What should a well-grounded agent do?

- [ ] A. Invent a plausible answer
- [x] **B. Politely decline or offer to route you to a service rep** ✅
- [ ] C. Crash
- [ ] D. Cite a random source

**Answer:** B

> [!TIP]
>
> **Why:** A well-grounded agent shouldn't hallucinate. It should decline or offer escalation.

### Question 8

How can you see the sources behind an answer in the Help Portal?

- [x] **A. Click Sources under the answer to see a link to the PDF** ✅
- [ ] B. Open Setup and search All Sites
- [ ] C. Sources are never shown
- [ ] D. Re-ask the question in Voice

**Answer:** A

> [!TIP]
>
> **Why:** The agent cites sources by default. Clicking Sources expands a link to the PDF.

### Question 9

What are the steps to add the Help Agent to the coral-cloud Experience Site?

- [x] **A. Publish the site, add the Embedded Messaging component, select the Help Agent Embedded Web Deployment, and publish again** ✅
- [ ] B. Only copy a JavaScript snippet
- [ ] C. Create a new Voice number
- [ ] D. Use Manage Agents to drag the agent onto the site

**Answer:** A

> [!TIP]
>
> **Why:** You publish the site, drag Embedded Messaging onto a page, choose the Help Agent deployment in the Embedded Web Deployment dropdown, and publish again.

### Question 10

What does the Manage Agents view show and allow?

- [x] **A. Agent versions and status (Draft, Active, Inactive)** ✅
- [x] **B. Creating additional agents** ✅
- [x] **C. Opening an agent in Agent Builder** ✅
- [ ] D. Only deleting the Experience Site

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Manage Agents lists agents with versions and statuses, lets you create more agents, and opens an agent in Agent Builder. It is not for deleting the Experience Site.

### Question 11

How are channels such as WhatsApp handled?

- [x] **A. They need manual setup outside the guided setup** ✅
- [ ] B. They are configured automatically by Create and Deploy
- [ ] C. They are unsupported
- [ ] D. They only work on the Help Portal

**Answer:** A

> [!TIP]
>
> **Why:** Third-party communication channels like WhatsApp need manual setup. See the Provide Conversation Support with Messaging documentation.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | B |
| 4 | C |
| 5 | A, C, D |
| 6 | B |
| 7 | B |
| 8 | A |
| 9 | A |
| 10 | A, B, C |
| 11 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Choose a Channel and Deploy Your Agent](https://trailhead.salesforce.com/content/learn/modules/agentforce-help-agent/choose-a-channel-and-deploy-your-agent)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Casey, Your Help Agent**](../README.md) · [⬅️ Previous **1️⃣ Create and Ground Your Help Agent**](../01-create-and-ground-your-help-agent/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
