# Agentforce Deployment for Service Agents

> [!NOTE]
>
> Study guide for the Trailhead module [Agentforce Deployment for Service Agents](https://trailhead.salesforce.com/content/learn/modules/agentforce-deployment-quick-look) · 5 sections · 47 quiz questions · ~1 hr 10 mins · +500 Points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Customize Agentforce and Deploy Your Agents**](../README.md) · [⬅️ Previous **2️⃣ Service Agent Customization with Prompts, Flows, and Actions**](../02-service-agent-customization-with-prompts-flows-and-actions/README.md) · [↪️ Next **4️⃣ Casey, Your Help Agent**](../04-casey-your-help-agent/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Learn About the Deployment Process](01-learn-about-the-deployment-process/README.md) · 10 questions
   - This unit introduces the deploy stage of the agent development lifecycle, using Northern Trail Outfitters (NTO) and IT systems specialist Warren Mehta as the example. You learn what deployment means (connecting a tested agent to the channels where customers actually are), what a deployment strategy contains (rollout plan, change management and governance), what channels and connections are, and which connections are available for Agentforce Service Agents and Employee Agents. The unit assumes you are a Service Cloud and Agentforce administrator with Omni-Channel enabled. Don't follow the steps in a Trailhead Playground, and note that Agentforce Voice isn't available there.
2. [2️⃣ Set Up the Messaging Connection](02-set-up-the-messaging-connection/README.md) · 10 questions
   - This unit covers how the Messaging connection gets conversations to an Agentforce Service agent and, when needed, on to a human service rep. Using Northern Trail Outfitters (NTO) and Warren's rollout as the example, it shows how Omni-Channel handles routing with two flows: an inbound flow that sends new conversations to the AI agent, and an outbound flow that escalates conversations to a queue of service reps. You build three prerequisites first: a service channel, a routing configuration and a queue. Then you create the outbound flow, add the Messaging connection in Agentforce Builder, and connect the outbound flow as the escalation flow. You also create the inbound flow, optionally customize connection instructions and response formats, and prepare service reps to receive escalated sessions. The unit ends by pointing to the next unit, which tests the agent on an Experience Cloud site.
3. [3️⃣ Deploy the Messaging Connection to a Website](03-deploy-the-messaging-connection-to-a-website/README.md) · 9 questions
   - This unit shows how Warren, an admin at Northern Trail Outfitters (NTO), puts the messaging-connected service agent on the company's Help Center website. He builds four pieces. First is an Enhanced Web Chat channel. Second is a pre-chat form. Third is an embedded service deployment. Fourth is an Experience Cloud site to host the chat window. He then adds the site's domain to the CORS allowlist and tests the agent on the site. The test covers escalation to a case and handoff to a live rep through Omni-Channel.
4. [4️⃣ Set Up the Voice Connection](04-set-up-the-voice-connection/README.md) · 9 questions
   - This unit shows how Warren at Northern Trail Outfitters (NTO) extends the service agent from messaging to phone calls with Agentforce Voice. Agentforce Voice enables natural, voice-based conversational AI. It converts speech to text, identifies caller intent, generates a response, and converts the response back into audio. NTO uses a traditional PSTN telephony setup, so the process has three parts: (1) add a telephony connection to the agent and customize its voice persona, (2) build inbound and outbound Omni-Channel flows to route calls to and from the agent, and (3) configure the PSTN voice channel with a Live phone number. Together these let NTO handle calls 24/7.
5. [5️⃣ Deploy the Agent to Production](05-deploy-the-agent-to-production/README.md) · 9 questions
   - This unit covers the last step of building the Northern Trail Outfitters (NTO) service agent: proving it works and moving it from a sandbox to a staging or production org. It lists the prerequisites (a built and tested agent, a dedicated agent user, and channel readiness). It then walks through the deployment steps, which use Salesforce CLI to retrieve and deploy metadata. It ends with the checks to run after deployment. Monitoring and improvement come next, in the Agent Analytics and Monitoring badge.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Learn About the Deployment Process

- [ ] List the five lifecycle stages and say what Deploy does.
- [ ] Explain what deployment means and list the four process steps in order.
- [ ] Define a deployment strategy and name its components.
- [ ] Explain why to start with a pilot program.
- [ ] Name several change management factors for AI projects.
- [ ] Distinguish a channel from a connection and say what a connection bundles.
- [ ] Recall the connections for Service Agents and Employee Agents.
- [ ] Remember that configuration happens first in a sandbox and that you shouldn't follow along in a Trailhead Playground.

### Set Up the Messaging Connection

- [ ] Explain the difference between the inbound and outbound Omni-Channel flows.
- [ ] List the three prerequisites (service channel, routing configuration, queue) and what each does.
- [ ] Recall the example settings: Messaging Session object, Least Active, Inherited capacity, 25%.
- [ ] Describe when the Escalation subagent triggers the outbound flow and what happens if no reps are available.
- [ ] Remember that escalation is attempted only once per session.
- [ ] Walk through adding the Messaging connection in Agentforce Builder.
- [ ] Remember the order: select the escalation flow, edit the escalation message, Save, Commit Version, Activate.
- [ ] Explain why the agent must be activated before building the inbound flow.
- [ ] Describe what the inbound flow receives and does (pre-chat form, contact check, Route Work, fallback to queue).
- [ ] List the steps to prepare service reps: service resources, at least two presence statuses, Omni-Channel sidebar.

### Deploy the Messaging Connection to a Website

- [ ] List the four pieces needed to put the agent on a website.
- [ ] Recall the channel settings: Enhanced Chat, Web, Omni-Flow, the `Route Messaging Session to Agent` flow, and the Messaging fallback queue.
- [ ] Recall the parameter mappings to `firstName`, `lastName`, and `email`.
- [ ] Explain what a pre-chat form does and which fields are required.
- [ ] Describe how to publish and test the `Help_Center_Chat` deployment.
- [ ] Create the Experience Cloud site from the Help Center template with the URL `help`.
- [ ] Add the Embedded Messaging component to the footer and publish.
- [ ] Add the site's default domain with `https://` to the CORS allowlist, and know what happens if you skip it.
- [ ] Walk through the escalation tests, with and without an Online Omni-Channel agent.

### Set Up the Voice Connection

- [ ] I can explain what Agentforce Voice does and its speech-to-text, intent, response, text-to-audio flow.
- [ ] I can name the two integration approaches: Salesforce Voice and partner telephony (SIP, PSTN, dynamic routing).
- [ ] I can list Warren's three steps: connection and persona, Omni-Channel flows, PSTN channel.
- [ ] I can add a Telephony connection in Agentforce Studio.
- [ ] I know the Basic and Advanced voice settings and the optional pronunciation dictionary and key terms.
- [ ] I remember to Save, Commit Version, and activate before configuring inbound routing.
- [ ] I can distinguish the inbound flow (to the agent) from the outbound flow (escalation to a rep).
- [ ] I can procure a number, wait for Live status, and create and activate a channel with the inbound flow.
- [ ] I know each number can be used for only one channel and only Live numbers are listed.
- [ ] I know to test by calling the inbound number and to test the agent's responses thoroughly.

### Deploy the Agent to Production

- [ ] List the three prerequisites: a built and tested agent, an agent user, and channel readiness.
- [ ] Explain what the agent user is and why its permissions matter.
- [ ] Remember that Salesforce CLI retrieves and deploys the metadata.
- [ ] List what goes in the package: Apex, flows, prompt templates, and permission sets.
- [ ] Verify the licenses and that Einstein, Agentforce, and Data 360 are enabled in the target org.
- [ ] Create the agent user in the target org, then add the deployed permission sets to it.
- [ ] Verify the agent is active and the correct flow versions are active.
- [ ] Publish the web deployment if you use Embedded Service Deployments.
- [ ] Run the post-deployment checks on subagents, instructions, variables, filters, and permissions.
- [ ] Know that the Agent Analytics and Monitoring badge comes next.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Agentforce Deployment for Service Agents](https://trailhead.salesforce.com/content/learn/modules/agentforce-deployment-quick-look)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Customize Agentforce and Deploy Your Agents**](../README.md) · [⬅️ Previous **2️⃣ Service Agent Customization with Prompts, Flows, and Actions**](../02-service-agent-customization-with-prompts-flows-and-actions/README.md) · [↪️ Next **4️⃣ Casey, Your Help Agent**](../04-casey-your-help-agent/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
