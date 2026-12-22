# Connect Care Across Healthcare Systems

> [!NOTE]
>
> Section 3 of 5 · Module [Actionable Headless Use Cases](https://trailhead.salesforce.com/content/learn/modules/headless-360-use-cases-in-action) · original page: [Connect Care Across Healthcare Systems](https://trailhead.salesforce.com/content/learn/modules/headless-360-use-cases-in-action/connect-care-across-healthcare-systems)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how headless capabilities let Agentforce Health act as a unified, governed back-end intelligence layer for care coordination. Instead of care teams, home health aides and patients toggling between disconnected tablets, EHR portals and scheduling tools (the "toggle tax"), any authorized app or AI agent can reach the same patient data, care plans, coverage and provider information through standard APIs and Salesforce-Hosted MCP Servers. You learn the roles of Data 360 and Agentforce Health, the purpose-built Agentforce Health MCP tools, and how the Headless Experience Layer (HXL) lets you define a UI widget once and render it on many surfaces. The unit takes about 10 minutes.

---
---

[↩️ Back to **Actionable Headless Use Cases**](../README.md) · [⬅️ Previous **2️⃣ Build Your Storefront**](../02-build-your-storefront/README.md) · [↪️ Next **4️⃣ Deliver Financial Intelligence to Advisors**](../04-deliver-financial-intelligence-to-advisors/README.md)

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

### 1. Break the toggle tax

- The toggle tax is the operational friction of switching between disconnected interfaces such as clinical tablets, EHR portals and scheduling tools. Care teams lose context, focus and time.
- It creates a context gap across the care continuum. Admins spend weeks on complex, manual Agentforce Health setup. Home health aides lack real-time context because custom mobile apps are not securely connected to the clinical source of truth. Patients struggle with provider search and scheduling across disconnected systems.
- IT teams keep rebuilding brittle point-to-point integrations because the data is scattered across surfaces that do not talk to each other.
- Headless functionality brings these surfaces together into one smooth experience.

### 2. Unify the back-end system

- Salesforce becomes the unified intelligence layer underneath, whatever surface clinicians or patients use.
- Data 360 acts as the System of Context. It unifies external EHR data with CRM data without moving or duplicating the data.
- Agentforce Health acts as the System of Record. Patient data, care plan assignments, member coverage details and provider information live in the unified profile.
- Surfaces connect through standard APIs and Salesforce-Hosted MCP Servers.
- Connections through Salesforce-Hosted MCP Servers inherit role-based permissions, sharing rules and audit trails at the protocol level. This supports your regulatory compliance posture.
- Every read or write by a third-party app or AI agent operates within the same governance framework as other Salesforce surfaces.

### 3. Agentforce Health MCP tools

- Agentforce Health provides purpose-built MCP tools. They expose clinical and administrative capabilities as API endpoints that any authorized AI agent or custom surface can call.
- Agentforce Health Setup: developers and admins use coding agents to automate org configuration and set up clinical data models without manual UI clicks.
- Integrated Care Management: pulls a full clinical snapshot (care plan status, recent visits, open tasks) into a care coordinator's custom tablet app in real time.
- Home Health: field aides log visit notes, review unified profiles and update statuses from custom mobile apps, writing data securely back to Salesforce.
- Provider Search: returns in-network specialists to patient-facing portals without brittle integrations.
- Intelligent Appointment Management: AI agents verify coverage and schedule single-resource, multi-resource and recurring appointments in custom portals or authorized messaging surfaces.
- Each call is secure, governed and logged. Calls run through Salesforce-Hosted MCP Servers and the Einstein Trust Layer, so the same business logic and HIPAA-aligned compliance rules apply on every surface.

### 4. Deliver care anywhere with HXL

- The Headless Experience Layer (HXL) lets organizations define an interactive widget once, such as an appointment booking flow or a patient summary card.
- The widget can be rendered in a custom patient mobile app, a clinician's tablet or a care team's web portal.
- This separates business logic and data from the screen. The experience stays consistent everywhere, and developers do not rewrite code for each device.

### 5. Maximize clinical intelligence across every surface

- When Agentforce Health moves to the background it becomes more accessible. The clinical data model, care plan templates and production-tested workflows remain, but are no longer locked behind one interface.
- Every authorized surface inherits the Agentforce Health HIPAA-ready compliance engine, native governance and clinical intelligence. Examples are a third-party patient portal, a home health aide's mobile app and a care coordinator's custom tablet. None of them needs to open Salesforce.
- The less visible Salesforce is, the more places its intelligence can go.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Toggle tax | The inefficiency and lost context caused by switching between disconnected systems such as tablets, EHR portals and scheduling tools. |
| Headless | A setup where Salesforce capabilities and data are exposed through APIs and MCP servers, so any surface can use them without the Salesforce UI. |
| System of Context | The role of Data 360. It unifies external EHR data with CRM data without moving or duplicating it. |
| System of Record | The role of Agentforce Health. It holds patient data, care plan assignments, member coverage and provider information in a unified profile. |
| Salesforce-Hosted MCP Server | A Salesforce-hosted server through which apps and AI agents call tools. It carries role-based permissions, sharing rules and audit trails. |
| Agentforce Health MCP tools | Purpose-built tools that expose clinical and administrative capabilities as API endpoints for authorized agents or custom surfaces. |
| Headless Experience Layer (HXL) | A layer for defining an interactive widget once and rendering it across mobile apps, tablets and web portals. |
| Einstein Trust Layer | Together with Salesforce-Hosted MCP Servers, it applies the same business logic and HIPAA-aligned compliance rules to headless calls. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can describe the toggle tax and its effect on admins, aides and patients.
- [ ] I can explain that Data 360 is the System of Context and Agentforce Health is the System of Record.
- [ ] I can explain how Salesforce-Hosted MCP Servers provide permissions, sharing rules and audit trails.
- [ ] I can list the five Agentforce Health MCP tool use cases and what each does.
- [ ] I can explain what HXL does and why it avoids rewriting UI for each device.
- [ ] I can explain why a less visible Salesforce lets its intelligence reach more places.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

A health system adds a new mobile app for home health aides. The app needs to retrieve patient summaries and log visit notes in real time. The vendor who built it has no Salesforce expertise. How can the app connect to Agentforce Health data without rebuilding the integration from scratch?

- [ ] A. The vendor must rebuild the app using Salesforce Lightning components.
- [x] **B. The app connects to Agentforce Health through APIs and MCP tools, reading and updating records securely.** ✅
- [ ] C. The vendor must obtain a Salesforce certification before accessing Agentforce Health data.
- [ ] D. Patient data must be exported weekly and loaded into the mobile app separately.

**Answer:** B

> [!TIP]
>
> **Why:** Headless Agentforce Health exposes capabilities through standard APIs and MCP tools, so any authorized custom app can read and write securely. Lightning components, certification and weekly exports are not required, and an export would not give real-time access.

### Question 2

A care coordinator uses a clinical tablet app to check patient visit notes and update care plan status. They never open Salesforce—but all updates flow into Agentforce Health in real time. What role does Salesforce Agentforce Health play in this setup?

- [ ] A. It serves as the front-end interface the care coordinator interacts with on their tablet.
- [ ] B. It is replaced by the clinical tablet app entirely.
- [x] **C. It acts as the back-end system of record, receiving and storing care data through APIs without appearing in the UI.** ✅
- [ ] D. It monitors the tablet for HIPAA compliance only.

**Answer:** C

> [!TIP]
>
> **Why:** In a headless setup Agentforce Health is the System of Record in the background. The tablet app is the front end, and Agentforce Health is not replaced. It does more than monitor compliance.

### Question 3

In a headless care setup, which role does Data 360 play?

- [ ] A. System of Record
- [x] **B. System of Context** ✅
- [ ] C. Front-end rendering layer
- [ ] D. Appointment scheduler

**Answer:** B

> [!TIP]
>
> **Why:** Data 360 is the System of Context. It unifies external EHR data with CRM data without moving or duplicating it. Agentforce Health is the System of Record.

### Question 4

Which governance features do connections through Salesforce-Hosted MCP Servers inherit at the protocol level? Select all that apply.

- [x] **A. Role-based permissions** ✅
- [x] **B. Sharing rules** ✅
- [x] **C. Audit trails** ✅
- [ ] D. Automatic removal of all access controls for third-party apps

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Salesforce-Hosted MCP Servers carry role-based permissions, sharing rules and audit trails. Third-party apps and agents operate within the same governance framework, so access controls are not removed.

### Question 5

Which Agentforce Health MCP tool use case returns in-network specialists to patient-facing portals?

- [ ] A. Home Health
- [x] **B. Provider Search** ✅
- [ ] C. Integrated Care Management
- [ ] D. Agentforce Health Setup

**Answer:** B

> [!TIP]
>
> **Why:** Provider Search returns in-network specialists for patient portals without brittle integrations. Home Health is for field aides, and Integrated Care Management is for the clinical snapshot.

### Question 6

What does the Headless Experience Layer (HXL) let organizations do?

- [x] **A. Define a widget once and render it across mobile apps, tablets and web portals** ✅
- [ ] B. Migrate EHR data into Salesforce permanently
- [ ] C. Replace the Einstein Trust Layer
- [ ] D. Rebuild the UI separately for every device

**Answer:** A

> [!TIP]
>
> **Why:** HXL separates business logic and data from the screen. You define an interactive widget once and render it on many surfaces, without rewriting code per device.

### Question 7

Which tasks do Intelligent Appointment Management tools support? Select all that apply.

- [x] **A. Verifying coverage** ✅
- [x] **B. Scheduling single-resource appointments** ✅
- [x] **C. Scheduling multi-resource and recurring appointments** ✅
- [ ] D. Configuring the org's clinical data models

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Intelligent Appointment Management lets AI agents verify coverage and schedule single-resource, multi-resource and recurring appointments. Configuring clinical data models belongs to Agentforce Health Setup.

### Question 8

What does 'toggle tax' describe in this unit?

- [ ] A. A licensing fee for each Salesforce surface
- [x] **B. The lost time and context from switching between disconnected care systems** ✅
- [ ] C. A feature that toggles HIPAA compliance on and off
- [ ] D. The cost of storing duplicated EHR data

**Answer:** B

> [!TIP]
>
> **Why:** The toggle tax is the friction of moving between disconnected tablets, EHR portals and scheduling tools, which costs care teams context, focus and time.

### Question 9

A care coordinator's custom tablet app needs a snapshot of care plan status, recent visits and open tasks in real time. Which use case provides this?

- [x] **A. Integrated Care Management** ✅
- [ ] B. Provider Search
- [ ] C. Agentforce Health Setup
- [ ] D. Home Health

**Answer:** A

> [!TIP]
>
> **Why:** Integrated Care Management pulls the full clinical snapshot into a care coordinator's custom tablet app. Home Health is for field aides logging visit notes.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | A, B, C |
| 5 | B |
| 6 | A |
| 7 | A, B, C |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Connect Care Across Healthcare Systems](https://trailhead.salesforce.com/content/learn/modules/headless-360-use-cases-in-action/connect-care-across-healthcare-systems)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Actionable Headless Use Cases**](../README.md) · [⬅️ Previous **2️⃣ Build Your Storefront**](../02-build-your-storefront/README.md) · [↪️ Next **4️⃣ Deliver Financial Intelligence to Advisors**](../04-deliver-financial-intelligence-to-advisors/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
