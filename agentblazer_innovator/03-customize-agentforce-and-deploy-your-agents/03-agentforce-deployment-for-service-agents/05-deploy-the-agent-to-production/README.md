# Deploy the Agent to Production

> [!NOTE]
>
> Section 5 of 5 · Module [Agentforce Deployment for Service Agents](https://trailhead.salesforce.com/content/learn/modules/agentforce-deployment-quick-look) · original page: [Deploy the Agent to Production](https://trailhead.salesforce.com/content/learn/modules/agentforce-deployment-quick-look/deploy-an-ai-agent-with-agentforce)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers the last step of building the Northern Trail Outfitters (NTO) service agent: proving it works and moving it from a sandbox to a staging or production org. It lists the prerequisites (a built and tested agent, a dedicated agent user, and channel readiness). It then walks through the deployment steps, which use Salesforce CLI to retrieve and deploy metadata. It ends with the checks to run after deployment. Monitoring and improvement come next, in the Agent Analytics and Monitoring badge.

---
---

[↩️ Back to **Agentforce Deployment for Service Agents**](../README.md) · [⬅️ Previous **4️⃣ Set Up the Voice Connection**](../04-set-up-the-voice-connection/README.md)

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

### 1. Validate your agent

- Finish configuring the deployment in your sandbox, then test that the agent performs as expected in each channel.
- If you use adaptive response formats, check how they look in a test channel.
- For more on the testing process, see the Agentforce Testing Tools and Strategies badge and the Resources (Test Your Agent, Agentforce Testing Center).

### 2. Prerequisites before you deploy

- A built and tested agent. Deployment assumes the agent already works.
- An agent user. A service agent runs as a dedicated agent user, which is a Salesforce integration user. Its profile and permissions govern what the agent can access on customer channels.
- Channel readiness. Each channel has its own prerequisites. For example, a website needs a place to embed the chat.

### 3. Steps to deploy to staging or production

- Retrieve the latest metadata from your sandbox using Salesforce CLI and generate a package file for the agent. Include custom Apex, flows, and prompt templates used by agent actions. Also include any permission sets assigned to the agent user.
- In the target org, verify you have the necessary licenses for your agent.
- Verify that Einstein, Agentforce, and Data 360 are enabled in the target org.
- Create the agent user in the target org.
- If you use Enhanced Chat, Embedded Service Deployments, or Omni-Channel Flows, deploy that functionality to the target org.
- Deploy the Agentforce metadata to the target org using Salesforce CLI.
- Verify that the agent is active.
- Add the deployed permission sets to the agent user.
- Make sure all deployed flows have the correct version active.
- If the agent uses Embedded Service Deployments, publish the web deployment in the target org.

### 4. Post-deployment checks

- Check that all subagents, instructions, variables, and filters look right.
- Verify that all permissions were deployed or updated appropriately.
- Confirm the agent is responding to user requests.
- Next stage in the lifecycle: monitoring and improvement, covered in the Agent Analytics and Monitoring badge.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agent user | A dedicated Salesforce integration user that a service agent runs as. Its profile and permissions govern what the agent can access on customer channels. |
| Salesforce CLI | The tool used to retrieve the agent's metadata from the sandbox, generate a package file, and deploy the metadata to the target org. |
| Target org | The staging or production org that the agent is deployed to. |
| Embedded Service Deployment | A web deployment option for a channel. If the agent uses one, it must be deployed to the target org and the web deployment published there. |
| Adaptive response formats | Rich response formats for agent replies. Validate how they look in a test channel before deploying. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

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

## 📝 Quiz

### Question 1

Which of these is a prerequisite before deploying a service agent to a production org?

- [ ] A. A pilot program of at least 100 customers
- [x] **B. A dedicated agent user with the right profile and permissions** ✅
- [ ] C. A published release note for the agent
- [ ] D. A pronunciation dictionary defined for the agent's voice persona

**Answer:** B

> [!TIP]
>
> **Why:** The agent runs as a dedicated agent user, and its profile and permissions govern what it can access. The other options are not listed prerequisites.

### Question 2

What do you use to retrieve the agent's metadata from the sandbox and deploy it to the target org?

- [ ] A. The Components tab in Experience Builder
- [ ] B. The Omni-Channel sidebar in the Service Console
- [ ] C. The pre-chat form parameter mappings
- [x] **D. Salesforce CLI** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Salesforce CLI retrieves the metadata, generates the package file, and deploys the Agentforce metadata. The other options are not deployment tools.

### Question 3

Which items should be included in the package file generated from the sandbox? Select all that apply.

- [x] **A. Custom Apex used by agent actions** ✅
- [x] **B. Flows** ✅
- [x] **C. Prompt templates** ✅
- [x] **D. Permission sets assigned to the agent user** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The package should include custom Apex, flows, and prompt templates for agent actions, plus any permission sets assigned to the agent user.

### Question 4

Which must be enabled in the target org before deploying?

- [x] **A. Einstein, Agentforce, and Data 360** ✅
- [ ] B. Only Agentforce
- [ ] C. Only Data 360
- [ ] D. Sandbox refresh

**Answer:** A

> [!TIP]
>
> **Why:** You must verify that Einstein, Agentforce, and Data 360 are all enabled in the target org.

### Question 5

After deploying the metadata, what do you do with the deployed permission sets?

- [ ] A. Delete them
- [x] **B. Add them to the agent user** ✅
- [ ] C. Assign them to all customers
- [ ] D. Nothing, they apply automatically

**Answer:** B

> [!TIP]
>
> **Why:** The deployed permission sets must be added to the agent user so the agent has the access it needs.

### Question 6

Your agent uses Embedded Service Deployments. What is the final step in the target org?

- [x] **A. Publish the web deployment** ✅
- [ ] B. Rebuild the sandbox
- [ ] C. Create a new agent in the sandbox
- [ ] D. Disable the agent

**Answer:** A

> [!TIP]
>
> **Why:** If the agent uses Embedded Service Deployments, publish the web deployment in the target org.

### Question 7

Which is true about the agent user in the target org?

- [ ] A. It is copied automatically by the CLI deployment
- [x] **B. It must be created in the target org** ✅
- [ ] C. It is not needed in production
- [ ] D. It must be a customer

**Answer:** B

> [!TIP]
>
> **Why:** The steps include creating the agent user in the target org, and then adding the deployed permission sets to it.

### Question 8

Which checks does Warren run after deploying? Select all that apply.

- [x] **A. Subagents, instructions, variables, and filters look right** ✅
- [x] **B. Permissions were deployed or updated appropriately** ✅
- [x] **C. The agent responds to user requests** ✅
- [ ] D. The sandbox has been deleted

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The post-deployment checks cover the agent configuration, the permissions, and whether the agent responds. Deleting the sandbox is not part of the process.

### Question 9

Before deploying, how should you validate the agent in the sandbox?

- [x] **A. Test that it performs as expected in each channel** ✅
- [ ] B. Test only in one channel
- [ ] C. Skip testing if the agent was built correctly
- [ ] D. Test only after deploying to production

**Answer:** A

> [!TIP]
>
> **Why:** Test the agent in each channel, and validate adaptive response formats in a test channel, before you deploy.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | D |
| 3 | A, B, C, D |
| 4 | A |
| 5 | B |
| 6 | A |
| 7 | B |
| 8 | A, B, C |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Deploy the Agent to Production](https://trailhead.salesforce.com/content/learn/modules/agentforce-deployment-quick-look/deploy-an-ai-agent-with-agentforce)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Deployment for Service Agents**](../README.md) · [⬅️ Previous **4️⃣ Set Up the Voice Connection**](../04-set-up-the-voice-connection/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
