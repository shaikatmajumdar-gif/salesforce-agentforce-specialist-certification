# Review the Challenges Headless Addresses

> [!NOTE]
>
> Section 3 of 4 · Module [Introduction to AIforce](https://trailhead.salesforce.com/content/learn/modules/salesforce-headless-360-quick-look) · original page: [Review the Challenges Headless Addresses](https://trailhead.salesforce.com/content/learn/modules/salesforce-headless-360-quick-look/review-the-challenges-headless-360-addresses)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains the five core challenges that stop enterprises from moving agentic AI from pilot to production, and why headless capabilities are needed to address them. The challenges are the Context Gap, the Do-It-Yourself Trap, Infrastructure Lag, AI Governance, and the Developer Tension. The unit is conceptual. It sets up the next unit, which maps each challenge to a headless solution. The source text refers to the product as "AIforce" in places, so treat that as the unit's wording for the headless approach.

---
---

[↩️ Back to **Introduction to AIforce**](../README.md) · [⬅️ Previous **2️⃣ Speak the Language**](../02-speak-the-language/README.md) · [↪️ Next **4️⃣ Discover the Headless Solution**](../04-discover-the-headless-solution/README.md)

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

### 1. Learning objectives

- Describe the key challenges organizations face when adopting agentic AI.
- Explain the do-it-yourself trap and why custom integrations often fail.
- Recognize the tension between developer preferences and enterprise governance.

### 2. The Context Gap

- AI agents lack access to trusted, unified organization data.
- A raw database only stores data. Salesforce is how a business runs, because it houses the workflows, automation, security, and compliance that make data meaningful.
- In headless experiences, context is also in conversations, decisions, and institutional knowledge spread across the enterprise and every tool in the ecosystem, not only in Salesforce or Slack.
- This deep context lets agents act effectively on behalf of users.
- Diagnostic question: when an agent hits a critical decision point, where does it find that logic? If there is no centralized answer, you have a context gap.

### 3. The Do-It-Yourself Trap

- To bridge the context gap, organizations are often forced to build custom integration glue and proprietary gateways to connect agents to their own systems.
- Many organizations have tried to build their own headless connections, but these efforts frequently fail because building it yourself is rarely simple.
- DIY integrations are brittle and hard to maintain. Time spent maintaining them is time not spent building better user experiences.

### 4. Infrastructure Lag

- Agentic AI needs a secure way to connect an agent's decisions to real execution.
- Enterprises often run successful AI pilots in sandboxes but can't get IT or compliance to approve production rollout.
- The cause is not that the AI doesn't work. There is no governed, auditable path from agent decision to real business action.
- The gap between 'it works in the demo' and 'it's ready for production' is infrastructure lag.

### 5. Artificial Intelligence Governance

- Without guardrails, trust controls, and auditability, agents can't be deployed at enterprise scale.
- Organizations that build their own agent infrastructure start from scratch. They must manually build user access, permissions, and data governance.
- The headless approach carries the Salesforce Platform's proven security model through any access portal. Every permission, compliance rule, and audit trail travels with the platform automatically.
- Agents don't bypass existing controls. They operate within them.

### 6. The Developer Tension

- Developers want to build anywhere, using favorite coding agents such as Cursor, Windsurf, or Claude Code.
- Salesforce has traditionally offered a powerful, centralized platform, but modern architectures need flexibility across any interface or ecosystem.
- Headless capabilities resolve the tension by opening up the full platform and making it legible to external coding agents, while still enforcing enterprise trust and security.
- These challenges are the hurdles organizations face in enterprise AI evaluations today, and each has a direct headless solution, covered in the next unit.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Context Gap | The problem that AI agents lack access to trusted, unified organization data, workflows, and the logic behind decisions. |
| Do-It-Yourself (DIY) Trap | The pattern of building custom integration glue and proprietary gateways to connect agents to systems, which tends to be brittle and to fail. |
| Infrastructure Lag | The gap between a working AI pilot and a production-ready deployment, caused by having no governed, auditable path from agent decision to business action. |
| AI Governance | Guardrails, trust controls, and auditability that let agents be deployed at enterprise scale. |
| Developer Tension | The conflict between developers wanting to build anywhere with their preferred coding agents and the enterprise need for centralized trust and security. |
| Headless | Access to the full platform's capabilities through any interface or ecosystem, including external coding agents, while enforcing enterprise trust and security. |
| Coding agents | Developer tools such as Cursor, Windsurf, and Claude Code that developers prefer to build with. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can name the five core challenges: Context Gap, DIY Trap, Infrastructure Lag, AI Governance, Developer Tension.
- [ ] I can explain why a raw database is not the same as Salesforce context.
- [ ] I can explain why DIY integrations are brittle and often fail.
- [ ] I can describe infrastructure lag using the sandbox-pilot example.
- [ ] I can state that agents operate within existing controls and don't bypass them.
- [ ] I can explain how headless resolves the tension between developer freedom and enterprise security.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What’s the Context Gap that AI agents face?

- [ ] A. Agents cannot access the internet.
- [x] **B. Agents lack access to trusted, unified customer data and workflows.** ✅
- [ ] C. Agents are too expensive to run.
- [ ] D. Agents do not understand different languages.

**Answer:** B

> [!TIP]
>
> **Why:** The Context Gap is about agents lacking trusted, unified organization data and the workflows and logic around it. Internet access, cost, and language are not what the unit describes.

### Question 2

Why do custom integrations connecting external agents to Salesforce frequently fail?

- [ ] A. Salesforce does not have APIs.
- [x] **B. Building and maintaining custom integration glue is brittle and complex.** ✅
- [ ] C. External agents are not allowed to connect to databases.
- [ ] D. Developers prefer using standard Salesforce tools.

**Answer:** B

> [!TIP]
>
> **Why:** The unit says DIY integrations are brittle and rarely simple to build and maintain. The other options are not claims made in the unit.

### Question 3

Which scenario best describes infrastructure lag?

- [x] **A. An AI pilot works in a sandbox, but IT and compliance won't approve production because there's no governed, auditable path to real action.** ✅
- [ ] B. Developers can't choose their coding agent.
- [ ] C. An agent can't find where decision logic lives.
- [ ] D. An organization builds its own gateway.

**Answer:** A

> [!TIP]
>
> **Why:** Infrastructure lag is the gap between 'it works in the demo' and production readiness. The second option describes developer tension, the third the context gap, and the fourth the DIY trap.

### Question 4

Which challenge is defined by developers wanting to use tools like Cursor, Windsurf, or Claude Code?

- [ ] A. Context Gap
- [x] **B. Developer Tension** ✅
- [ ] C. Infrastructure Lag
- [ ] D. Do-It-Yourself Trap

**Answer:** B

> [!TIP]
>
> **Why:** Developers want to build anywhere with their favorite coding agents, which creates tension with centralized, governed platforms.

### Question 5

According to the unit, how do agents behave under the headless approach's security model?

- [ ] A. They bypass existing controls for speed.
- [x] **B. They operate within existing permissions, compliance rules, and audit trails.** ✅
- [ ] C. They use separate permissions defined by each developer.
- [ ] D. They only work in sandboxes.

**Answer:** B

> [!TIP]
>
> **Why:** The Salesforce security model travels with the platform through any access portal. Agents don't bypass controls; they operate within them.

### Question 6

Which are consequences of building your own agent infrastructure? Select all that apply.

- [x] **A. Starting from scratch on governance** ✅
- [x] **B. Manually building user access and permissions** ✅
- [ ] C. Automatically inheriting platform audit trails
- [x] **D. Maintaining brittle integrations** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** DIY means building access, permissions, and governance manually and maintaining brittle glue. Automatically inheriting audit trails is the benefit of the platform's security model, not of DIY.

### Question 7

Where does context for agents in headless experiences live, according to the unit?

- [ ] A. Only in Salesforce
- [ ] B. Only in Slack
- [x] **C. Across Salesforce, Slack, conversations, decisions, and institutional knowledge in every tool in the ecosystem** ✅
- [ ] D. Only in a raw database

**Answer:** C

> [!TIP]
>
> **Why:** Context is spread across the enterprise and the tools in its ecosystem, not only in Salesforce or Slack. A raw database only stores data.

### Question 8

How do headless capabilities resolve the developer tension?

- [ ] A. By limiting developers to Salesforce's built-in UI
- [ ] B. By removing security controls for external agents
- [x] **C. By opening up the full platform to external coding agents while enforcing enterprise trust and security** ✅
- [ ] D. By replacing coding agents with a single tool

**Answer:** C

> [!TIP]
>
> **Why:** Headless makes the platform legible to external coding agents while keeping trust and security enforced.

### Question 9

Why does the DIY approach distract from business value?

- [ ] A. It costs nothing to maintain.
- [x] **B. Time goes to maintaining brittle integrations instead of building better user experiences.** ✅
- [ ] C. It removes the need for governance.
- [ ] D. It only works with Slack.

**Answer:** B

> [!TIP]
>
> **Why:** The unit says you don't want to spend time maintaining brittle DIY integrations when you could build better user experiences.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | A |
| 4 | B |
| 5 | B |
| 6 | A, B, D |
| 7 | C |
| 8 | C |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Review the Challenges Headless Addresses](https://trailhead.salesforce.com/content/learn/modules/salesforce-headless-360-quick-look/review-the-challenges-headless-360-addresses)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Introduction to AIforce**](../README.md) · [⬅️ Previous **2️⃣ Speak the Language**](../02-speak-the-language/README.md) · [↪️ Next **4️⃣ Discover the Headless Solution**](../04-discover-the-headless-solution/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
