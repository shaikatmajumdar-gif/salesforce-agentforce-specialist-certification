# Discover the Headless Solution

> [!NOTE]
>
> Section 4 of 4 · Module [Introduction to AIforce](https://trailhead.salesforce.com/content/learn/modules/salesforce-headless-360-quick-look) · original page: [Discover the Headless Solution](https://trailhead.salesforce.com/content/learn/modules/salesforce-headless-360-quick-look/discover-the-headless-solution)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Salesforce headless capabilities (called AIforce in the source). AIforce is not a new product. It is an architectural shift that opens the Salesforce Platform to any agent, any IDE and any surface. It is a managed service built on an open standard, and the Salesforce Trust Layer enforces security on every action. The unit covers three headless capabilities (any coding agent or IDE, any UI framework, any surface), how external coding agents like Claude Code fit in, the agent development lifecycle (ADLC), cross-cloud MCPs, the role of Data 360, and why headless complements Salesforce apps and Lightning UI instead of replacing them.

---
---

[↩️ Back to **Introduction to AIforce**](../README.md) · [⬅️ Previous **3️⃣ Review the Challenges Headless Addresses**](../03-review-the-challenges-headless-addresses/README.md)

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

### 1. Managed service versus do-it-yourself kit

- AIforce is an architectural shift, not a new product. It opens the Salesforce Platform to any agent, any IDE and any surface.
- It is a managed service built on an open standard. The Salesforce Trust Layer automatically enforces security on every action.
- This managed, governed approach is the differentiator compared with a do-it-yourself AI approach.

### 2. Three things you need to know

- Build with any coding agent or IDE: the Trust Layer backs more than 60 MCP tools and more than 30 preconfigured ADLC Skills.
- Build with any UI framework: Salesforce Multi-Framework lets teams build agents and apps with standard frameworks such as React inside a secure, governed environment.
- Deploy on any surface: the Headless Experience Layer (HXL) separates logic and data from the screen. You define intent once and render it natively everywhere.
- Example: a travel platform like Engine builds its rebooking logic once. The same agent appears natively in Slack for internal support teams and as a high-fidelity web component for travelers.

### 3. How coding agents like Claude Code fit in

- Platform-hosted MCP servers and open-source ADLC Skills make the platform legible to external tools. Claude Code can then connect natively to Salesforce APIs, data and logic.
- Developers can build, test and observe Agentforce agents from their preferred IDE without logging into Salesforce.
- Every action is governed by the Trust Layer. Metadata-based access controls such as field-level security (FLS) and sharing rules are strictly enforced.
- Developers do not have to choose between coding their own agents with Claude Code and using Agentforce. Agentforce Labs and open-source skills give them enterprise safety, best practices and lifecycle management out of the box.
- Headless experiences are model-agnostic. The LLM Gateway securely connects to third-party models such as Anthropic's Claude, Google's Gemini or OpenAI's GPT-5, so there is no model lock-in. Agentforce Vibes 2.0 uses Claude Sonnet 4.5 as its default model.

### 4. The agent development lifecycle

- Design: define agent behavior, topics and guardrails in natural language.
- Build: use ADLC Skills and MCP servers from any IDE (Vibes, Claude Code, Cursor and so on).
- Test and evaluate: validate behavior with pre-built test skills.
- Deploy: push to any surface (Slack, Teams, mobile, custom portal) in one click via HXL.
- Observe: monitor performance, audit decisions and optimize continuously.
- Agentforce Labs is a live, experimental environment with no setup, no gating and no waiting.

### 5. Power your agents with MCPs

- Salesforce-hosted and independent MCPs connect agents securely to the whole enterprise ecosystem and expose it as reusable AI tools.
- Headless 360 MCP (Beta): a single connection to use Salesforce with any MCP-aware agent.
- Tableau MCP: exposes Tableau's governed knowledge engine to any agent.
- Informatica MCP: exposes data management capabilities as AI tools and reusable services.
- Data 360 MCP: extends Salesforce data governance to headless. It gives a unified customer profile, event monitoring and segmentation.
- MuleSoft MCP: builds, deploys, manages and governs integrations, agents, APIs and MCPs.
- Slack MCP: gives access to Slack messages, channels and Canvases so agents can answer questions and act.
- Agentforce Commerce MCPs: more than 60 prebuilt tools for product catalogs, localized pricing, inventory and secure cart checkout.

### 6. Headless and your data infrastructure

- Pointing an AI model directly at raw database tables leads to inconsistent workflows, AI making judgment calls that business rules should make, and lost governance.
- The right approach keeps business logic inside the Salesforce domain, with Data 360 as the harmonized, governed, real-time layer that gives a single trusted profile.
- Data 360 unifies data using identity resolution, zero-copy federation and 270+ connectors, for structured and unstructured data, without moving it.
- Data 360 activates in real time. It monitors events and fires triggers, with context delivered in under 3 minutes.
- Data 360 provides governed, grounded AI through policy-based governance, automated tagging, dynamic masking and agentic grounding.

### 7. Better together: Salesforce apps and headless

- Headless is an 'and', not an 'or'. Lightning Experience and the standard UI are not going away.
- Work has outgrown the browser. Headless experiences reach Slack, WhatsApp, voice and AI tools.
- Developers can keep using Lightning Web Components or use React through Salesforce Multi-Framework. They can add React components to existing Lightning App Builder pages.
- Agents accessing Salesforce headlessly still rely on the identity, access, security, data, governance and workflows set up in your core apps.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| AIforce | The architectural shift (not a new product) that opens the Salesforce Platform to any agent, IDE and surface as a managed service on an open standard. |
| Salesforce Trust Layer | The layer that automatically enforces security and governance on every action, including FLS and sharing rules. |
| MCP | Model Context Protocol, the open standard through which agents connect to tools and data. Salesforce offers more than 60 MCP tools. |
| ADLC Skills | Open-source, preconfigured skills (more than 30) that support the agent development lifecycle. |
| Salesforce Multi-Framework | Lets teams build agents and apps with standard frameworks such as React inside a governed environment. |
| Headless Experience Layer (HXL) | The layer that separates logic and data from the screen, so intent is defined once and rendered natively on any surface. |
| Agentforce Labs | A live experimental environment with no setup, gating or waiting, for building headless agents right away. |
| LLM Gateway | Securely connects to third-party models such as Claude, Gemini and GPT-5 without model lock-in. |
| Data 360 | The harmonized, governed, real-time layer that unifies customer data into a single trusted profile. |
| Agentforce Vibes 2.0 | A coding environment that uses Claude Sonnet 4.5 as its default model. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain that AIforce is an architectural shift and managed service, not a new product.
- [ ] Name the three headless capabilities: any coding agent or IDE, any UI framework, any surface.
- [ ] Recall the numbers: more than 60 MCP tools, more than 30 ADLC Skills, 270+ Data 360 connectors, context in under 3 minutes.
- [ ] Describe how Claude Code connects through MCP and skills while the Trust Layer enforces FLS and sharing rules.
- [ ] List the five ADLC phases.
- [ ] Match each MCP (Headless 360, Tableau, Informatica, Data 360, MuleSoft, Slack, Commerce) to its purpose.
- [ ] Explain why business logic should stay in Salesforce with Data 360 instead of raw tables.
- [ ] Explain that headless is an 'and', not an 'or', with Lightning.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What’s the key advantage of Salesforce headless functionality compared to a do-it-yourself AI approach?

- [ ] A. It allows developers to create custom models from scratch.
- [ ] B. It requires all development to happen inside Salesforce tools.
- [ ] C. It limits integrations to Salesforce applications and services.
- [x] **D. It provides managed services with built-in governance and security.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Headless is a managed service on an open standard, with the Trust Layer enforcing security on every action. It does not require Salesforce-only tools, limit integrations, or focus on building custom models.

### Question 2

What’s the primary purpose of cross-cloud MCPs within headless experiences?

- [ ] A. To replace enterprise applications with Salesforce-native alternatives.
- [ ] B. To provide real-time monitoring of AI model performance metrics.
- [x] **C. To connect AI agents with trusted enterprise systems and services.** ✅
- [ ] D. To standardize user interfaces across every supported deployment surface.

**Answer:** C

> [!TIP]
>
> **Why:** MCPs expose the broader enterprise stack (Tableau, Informatica, MuleSoft, Slack and others) as reusable AI tools that agents can securely use. They don't replace apps, and UI rendering is the job of HXL.

### Question 3

Which capability lets businesses define intent once and render it natively on Slack, web and other surfaces?

- [x] **A. Headless Experience Layer (HXL)** ✅
- [ ] B. LLM Gateway
- [ ] C. Tableau MCP
- [ ] D. Agentforce Labs

**Answer:** A

> [!TIP]
>
> **Why:** HXL separates logic and data from the screen so one definition can render natively everywhere. The LLM Gateway connects models, and Labs is an experimental environment.

### Question 4

When Claude Code connects to Salesforce through MCP servers, what happens to access controls such as FLS and sharing rules?

- [ ] A. They are bypassed for developer productivity.
- [x] **B. They are strictly enforced through the Salesforce Trust Layer.** ✅
- [ ] C. They apply only to Lightning Experience users.
- [ ] D. They must be rebuilt in the IDE.

**Answer:** B

> [!TIP]
>
> **Why:** Every action is governed by the Trust Layer, and metadata-based access controls remain strictly enforced.

### Question 5

Which are phases of the agent development lifecycle described in this unit? Select all that apply.

- [x] **A. Design** ✅
- [x] **B. Build** ✅
- [x] **C. Test and evaluate** ✅
- [x] **D. Deploy** ✅
- [x] **E. Observe** ✅

**Answer:** A, B, C, D, E

> [!TIP]
>
> **Why:** The lifecycle runs end to end through design, build, test and evaluate, deploy, and observe.

### Question 6

What does the LLM Gateway provide?

- [x] **A. A way to connect securely to third-party models without model lock-in** ✅
- [ ] B. A replacement for Lightning Experience
- [ ] C. A batch-processing engine for Data 360
- [ ] D. A React component library

**Answer:** A

> [!TIP]
>
> **Why:** The LLM Gateway lets headless experiences use models such as Claude, Gemini or GPT-5 securely, so they stay model-agnostic.

### Question 7

Why is pointing an AI model directly at raw database tables a problem?

- [ ] A. It makes data too fresh
- [x] **B. It causes inconsistent processes, lets AI make judgment calls that business rules should make, and loses governance** ✅
- [ ] C. It forces use of Lightning Web Components
- [ ] D. It disables the Trust Layer in Slack only

**Answer:** B

> [!TIP]
>
> **Why:** The source says users end up spinning their own versions of workflows, and governance disappears. Business logic should stay inside the Salesforce domain, with Data 360 as the trusted layer.

### Question 8

Which describe how Data 360 powers agents? Select all that apply.

- [x] **A. It unifies data using identity resolution, zero-copy federation and 270+ connectors** ✅
- [x] **B. It activates in real time by monitoring events and firing triggers** ✅
- [x] **C. It provides governed, grounded AI with policy-based governance and dynamic masking** ✅
- [ ] D. It requires moving all data into one database before use

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Data 360 unifies, activates and governs data without moving it. The last option contradicts the zero-copy approach.

### Question 9

How does headless relate to traditional Salesforce apps and Lightning UI?

- [ ] A. Headless replaces Lightning UI entirely
- [x] **B. Headless is an 'and', not an 'or'. Lightning Experience can be used as-is and extended to new surfaces** ✅
- [ ] C. Headless only works with Lightning Web Components
- [ ] D. Headless requires abandoning existing apps

**Answer:** B

> [!TIP]
>
> **Why:** The standard UI isn't going away. Headless extends apps beyond the browser, and developers can use LWCs or React through Multi-Framework.

### Question 10

Which MCP provides more than 60 prebuilt tools for localized pricing, inventory and cart checkout?

- [x] **A. Agentforce Commerce MCPs** ✅
- [ ] B. Slack MCP
- [ ] C. Informatica MCP
- [ ] D. MuleSoft MCP

**Answer:** A

> [!TIP]
>
> **Why:** Agentforce Commerce MCPs expose product catalogs and commerce actions so agents can act as a point of sale.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | C |
| 3 | A |
| 4 | B |
| 5 | A, B, C, D, E |
| 6 | A |
| 7 | B |
| 8 | A, B, C |
| 9 | B |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Discover the Headless Solution](https://trailhead.salesforce.com/content/learn/modules/salesforce-headless-360-quick-look/discover-the-headless-solution)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Introduction to AIforce**](../README.md) · [⬅️ Previous **3️⃣ Review the Challenges Headless Addresses**](../03-review-the-challenges-headless-addresses/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
