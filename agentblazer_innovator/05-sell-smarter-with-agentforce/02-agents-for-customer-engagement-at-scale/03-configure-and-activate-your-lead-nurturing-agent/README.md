# Configure and Activate Your Lead Nurturing Agent

> [!NOTE]
>
> Section 3 of 3 · Module [Agents for Customer Engagement at Scale](https://trailhead.salesforce.com/content/learn/modules/agentforce-sdr-setup-and-customization) · original page: [Configure and Activate Your Lead Nurturing Agent](https://trailhead.salesforce.com/content/learn/modules/agentforce-sdr-setup-and-customization/configure-and-activate-your-sdr-agent)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit walks you through the guided setup in Salesforce Go for building, testing, and activating a Lead Nurturing agent (Engagement template) for the fictional company Welo. You start the setup from Engagement Agent setup, enter the agent's key details, configure email messaging, preview the agent's responses to a lead, set qualification settings, and finally review and activate the agent. The unit takes about 30 minutes and is completed in your own Agentforce Playground, which expires, so finish while the org is active. Learning objectives: build a new agent and test the agent's responses.

---
---

[↩️ Back to **Agents for Customer Engagement at Scale**](../README.md) · [⬅️ Previous **2️⃣ Turn On Your New Lead Nurturing Agent**](../02-turn-on-your-new-lead-nurturing-agent/README.md)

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

### 1. Build a New Sales Agent

- The guided setup experience of Salesforce Go streamlines creating, testing, and activating your agent.
- In the Engagement Agent setup area, next to Build and Manage Agent, click Go. This step opens in the new Agentforce Studio feature.
- In the guided setup, click Get Started, choose the Engagement template, then click Continue.

### 2. Getting Started (agent key details)

- Agent Name: Lead Nurturing.
- Company Name: Welo.
- Company Description: Welo is a premier provider of IT solutions and services, specializing in cutting-edge hardware and comprehensive services for managing data centers.
- Click Save and Continue to move on.

### 3. Configure the Email Settings

- The agent sends an initial outreach email to each prospect and follows up with timely nudges if there is no reply.
- In Email Settings you set the core messaging: a primary value proposition, proof points (Key Achievements), nudge settings, and message tone.
- Primary Value Proposition: describes Welo as offering top-tier IT solutions and services for managing data centers, with a commitment to excellence and innovation.
- Key Achievements: a 95% customer satisfaction rate, a retail CRM project that gave a 30% increase in sales and 25% better retention, and a healthcare patient management system that cut administrative costs by 20% and raised patient satisfaction scores by 15%.
- Leave the nudge and additional settings as they are.
- In the Preview Email section, click the Select a Lead field, choose Sandra Eberhard, and click Try it out. The response is grounded in the lead's account name and the information you provided.
- Then click Continue.

### 4. Test Agent Responses

- This step configures how the agent responds to customer replies and queries.
- You can optionally create a data library and add data sources. If you created a Data Library in setup, select it from the dropdown here.
- In the Preview Agent section, select the lead Andy Young, click Try It Out, review the response, then click Continue.
- A file data source can hold company return policies and product data so the agent can answer refund or product-related queries.
- Content files added as data sources may take up to 24 hours to appear in agent responses.

### 5. Set Qualification Settings

- Qualification Settings evaluate potential customers and their level of interest, so you can prioritize those with the highest potential and manage outreach and follow-ups.
- Toggle Qualification Status on.
- Enter a Customer Profile describing the target: financial services industry (high demand for secure, scalable infrastructure) and prospects who have shown buying intent, such as engaging with demos or requesting pricing.
- In Additional Data to Capture, search for and select Industry and Rating.
- Click Continue.

### 6. Review and Activate the Agent

- The final step is to review all configurations and test how the agent handles initial outreach, sends nudges, and responds to customer queries, using the Preview Email section.
- When satisfied, click Activate Agent to launch it.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Engagement template | The agent template chosen in the guided setup to build the Lead Nurturing agent. |
| Primary Value Proposition | The core message in Email Settings describing what the company offers and why it matters to prospects. |
| Key Achievements | Proof points (such as satisfaction rates and customer results) that the agent uses in its outreach emails. |
| Nudge | A timely follow-up email the agent sends when a prospect hasn't replied. |
| Data Library | A collection of data sources the agent uses to ground answers to customer queries. |
| Qualification Status | A toggle in Qualification Settings that enables the agent to evaluate leads and their interest level. |
| Customer Profile | A description of the ideal customer that guides the agent's qualification of prospects. |
| Additional Data to Capture | Fields (here Industry and Rating) the agent collects about leads during qualification. |
| Activate Agent | The final action in the guided setup that launches the agent. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Start setup from Engagement Agent setup: Build and Manage Agent > Go > Get Started > Engagement template > Continue.
- [ ] Agent name Lead Nurturing, company Welo, then Save and Continue.
- [ ] Email Settings: value proposition, key achievements, leave nudges, preview with Sandra Eberhard.
- [ ] Test Agent Responses: optional data library, preview with Andy Young.
- [ ] Content file data sources can take up to 24 hours to appear.
- [ ] Qualification Settings: toggle Qualification Status, add Customer Profile, capture Industry and Rating.
- [ ] Review everything, then click Activate Agent.
- [ ] Remember the Agentforce Playground expires, so finish while it is active.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which template do you choose in the guided setup to build the Lead Nurturing agent?

- [ ] A. Service
- [x] **B. Engagement** ✅
- [ ] C. Commerce
- [ ] D. Custom blank agent

**Answer:** B

> [!TIP]
>
> **Why:** The unit instructs you to click the Engagement template and then Continue.

### Question 2

Which are the Getting Started values entered for the agent?

- [x] **A. Agent Name: Lead Nurturing** ✅
- [x] **B. Company Name: Welo** ✅
- [ ] C. Agent Name: SDR Bot
- [ ] D. Company Name: Acme

**Answer:** A, B

> [!TIP]
>
> **Why:** The agent name is Lead Nurturing and the company name is Welo. The other options are not used in the unit.

### Question 3

What does the Preview Email section let you do during Email Settings?

- [ ] A. Send real emails to all leads
- [x] **B. Select a lead such as Sandra Eberhard and try out the initial outreach email grounded in the lead's account name and your inputs** ✅
- [ ] C. Edit the lead's account record
- [ ] D. Activate the agent

**Answer:** B

> [!TIP]
>
> **Why:** Preview shows a response for a selected lead before you move on; it does not send live emails or activate the agent.

### Question 4

Which lead is used in the Preview Agent section when testing agent responses to replies and queries?

- [ ] A. Sandra Eberhard
- [x] **B. Andy Young** ✅
- [ ] C. Welo Admin
- [ ] D. No lead can be selected

**Answer:** B

> [!TIP]
>
> **Why:** Sandra Eberhard is used for the email preview; Andy Young is used in the Preview Agent step.

### Question 5

How long may it take for Content files added as data sources to appear in agent responses?

- [ ] A. Immediately
- [ ] B. Up to 1 hour
- [x] **C. Up to 24 hours** ✅
- [ ] D. Up to 7 days

**Answer:** C

> [!TIP]
>
> **Why:** The unit notes content files may take up to 24 hours to appear.

### Question 6

Which fields are selected under Additional Data to Capture in Qualification Settings?

- [x] **A. Industry** ✅
- [x] **B. Rating** ✅
- [ ] C. Annual Revenue
- [ ] D. Lead Source

**Answer:** A, B

> [!TIP]
>
> **Why:** The unit has you search for and select Industry and Rating.

### Question 7

What does the agent do in the Email Settings step by default regarding follow-ups?

- [ ] A. Sends only one email and never follows up
- [x] **B. Sends an initial outreach email and follows up with nudges if there is no reply** ✅
- [ ] C. Calls the prospect
- [ ] D. Waits for the prospect to email first

**Answer:** B

> [!TIP]
>
> **Why:** The agent sends initial outreach and timely nudges when there's no reply; you leave nudge settings as they are.

### Question 8

What is the purpose of the Qualification Settings step?

- [x] **A. To evaluate potential customers and their level of interest so you can prioritize and manage outreach and follow-ups** ✅
- [ ] B. To delete leads
- [ ] C. To change the company name
- [ ] D. To build the data library

**Answer:** A

> [!TIP]
>
> **Why:** Qualification Settings help evaluate leads and prioritize those with the highest potential.

### Question 9

What is the final action to launch the agent after reviewing configurations?

- [ ] A. Click Save and Continue
- [ ] B. Click Try it out
- [x] **C. Click Activate Agent** ✅
- [ ] D. Click Get Started

**Answer:** C

> [!TIP]
>
> **Why:** After reviewing and testing, you click Activate Agent. The other buttons are used in earlier steps.

### Question 10

What should you do with the nudge and additional settings in Email Settings?

- [ ] A. Disable them
- [x] **B. Leave them as they are** ✅
- [ ] C. Set them to maximum
- [ ] D. Delete them

**Answer:** B

> [!TIP]
>
> **Why:** The unit says to leave nudge and additional settings as they are.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A, B |
| 3 | B |
| 4 | B |
| 5 | C |
| 6 | A, B |
| 7 | B |
| 8 | A |
| 9 | C |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Configure and Activate Your Lead Nurturing Agent](https://trailhead.salesforce.com/content/learn/modules/agentforce-sdr-setup-and-customization/configure-and-activate-your-sdr-agent)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agents for Customer Engagement at Scale**](../README.md) · [⬅️ Previous **2️⃣ Turn On Your New Lead Nurturing Agent**](../02-turn-on-your-new-lead-nurturing-agent/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
