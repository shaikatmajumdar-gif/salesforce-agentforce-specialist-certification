# Get Started with Headless for Sales

> [!NOTE]
>
> Section 1 of 2 · Module [Agentic Sales Cycle Powered by Headless](https://trailhead.salesforce.com/content/learn/modules/agentic-sales-cycle-powered-by-headless-360) · original page: [Get Started with Headless for Sales](https://trailhead.salesforce.com/content/learn/modules/agentic-sales-cycle-powered-by-headless-360/get-started-with-headless-360-for-sales)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces headless functionality for Sales. Sales reps work across Slack, Teams, email, mobile apps and conversational AI tools, while Salesforce sits in a separate browser tab and needs manual updates. Headless functionality decouples the platform (your org's data, business logic and governance) from the interface, so reps can use Salesforce intelligence where they already work. The unit explains the sales productivity problem, defines headless, covers the four pillars (Metadata, Model Context Protocol and API, Skills, Headless Experience Layer) and lists the surfaces where headless works. It takes about 5 minutes.

---
---

[↩️ Back to **Agentic Sales Cycle Powered by Headless**](../README.md) · [↪️ Next **2️⃣ Bring Headless to Your Favorite AI Partner**](../02-bring-headless-to-your-favorite-ai-partner/README.md)

---
---

## 📋 Table of Contents

- [🧠 Key Learnings](#-key-learnings)
- [📖 Glossary](#-glossary)
- [💻 Code Examples](#-code-examples)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [📝 Quiz](#-quiz)
- [🔑 Answer Key](#-answer-key)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🧠 Key Learnings

### 1. The sales productivity problem

- Example: Jordan Kim, an account executive at Ursa Major Solar, works in Slack, a notebook app and a spreadsheet before she logs in to Salesforce at 10:00 AM to manually update 12 opportunity records.
- Modern reps work in Slack, Microsoft Teams, email, mobile apps and conversational AI tools, but Salesforce, the system of record, is in a separate browser tab.
- Context switching and manual data entry can lead to outdated pipeline data, missed opportunities, and more time on admin work than selling.
- Sales teams need Salesforce intelligence and data where they already work. They need AI agents that can read opportunity data, suggest next actions, build strategic plans and update records without making reps leave their flow.

### 2. What is headless?

- Headless functionality is the Salesforce ability to deliver your data and business logic to any surface without requiring the traditional Salesforce UI.
- It decouples the platform (your org with its data and intelligence) from the interface (where you interact with the data).
- Reps can use Salesforce in Slack, Claude, Teams, mobile apps or custom-built interfaces. The platform stays the same while the experience goes everywhere.
- Business logic, data and governance stay centralized in Salesforce. Only how and where you access them changes.
- Example: a rep uses Slackbot to launch a built-in skill that shows at-risk deals, reviews suggestions (powered by Sales Cloud and grounded in the org's metadata), and approves sharing them with a manager, all inside Slack. You don't rebuild Salesforce or duplicate business rules.

### 3. Pillar 1: Metadata

- Metadata is how Salesforce understands your sales process. It includes object schemas, field definitions, picklist values, validation rules, workflows, flows, custom configurations and the sales path.
- When an agent connects to your org, metadata tells it what an opportunity looks like, which stages a deal moves through, what is required before a stage changes, and what happens when it does.
- Example: before moving an opportunity from Proposal to Negotiation, the agent checks whether Negotiation is the next stage and whether a validation rule requires Amount and Close Date.
- Metadata also carries logic you don't often see, such as a Negotiation stage deal rolling up into the Commit forecast category.
- Agents rely on metadata instead of assuming a one-size-fits-all process.

### 4. Pillar 2: Model Context Protocol (MCP) and API

- MCP and the Salesforce API are the secure bridges that let agents and external applications access Salesforce data.
- MCP provides more than 60 tools that let AI agents query records, update fields, retrieve reports and execute actions, while respecting the org's permissions and sharing rules.
- Example: an agent in Slack runs a SOQL query to pull the rep's open opportunities. An approved stage change goes through the REST API record endpoint, the same API a Lightning page uses.

### 5. Pillar 3: Skills

- Skills are prebuilt, reusable prompt templates that make AI agent capabilities discoverable and executable with a single click.
- They work as shortcuts for common sales actions. For example, you call a skill titled View Top Opportunities instead of typing 'Show me my top 10 deals'.
- Salesforce provides prebuilt skills that turn abstract AI capabilities into concrete workflows across sales use cases.

### 6. Pillar 4: Headless Experience Layer (HXL)

- HXL is the rendering engine that displays Salesforce data and workflows in any interface. It is the visual layer and adapts to wherever you are.
- One widget renders natively across surfaces. The same 'review pipeline suggestions' widget appears in Slackbot, Claude, ChatGPT and Agentforce without rebuilding the logic.

### 7. Where headless works

- Development environments: developers and admins build and automate with conversational AI in tools such as Claude Code, Cursor and IDE extensions.
- Team collaboration: reps pull AI suggestions and act on opportunities in Slack and Microsoft Teams.
- Conversational AI: reps retrieve data and run workflows through natural language in tools such as ChatGPT and Gemini.
- Mobile apps: field reps access pipeline intelligence and update records on the go.
- Custom applications: companies build bespoke interfaces for specialized workflows.
- The next unit focuses on Slack and a day in the life of a rep using agentic workflows.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Headless functionality | The Salesforce ability to deliver data and business logic to any surface without requiring the traditional Salesforce UI, by decoupling the platform from the interface. |
| Metadata | The description of your sales process (object schemas, fields, picklists, validation rules, flows, sales path and more) that lets agents understand how your org works. |
| Model Context Protocol (MCP) | A secure bridge, with more than 60 tools, that lets AI agents query records, update fields, retrieve reports and execute actions while respecting permissions and sharing rules. |
| Skills | Prebuilt, reusable prompt templates that make agent capabilities discoverable and executable with one click, such as View Top Opportunities. |
| Headless Experience Layer (HXL) | The rendering engine that displays Salesforce data and workflows natively in any interface, so one widget works across Slackbot, Claude, ChatGPT and Agentforce. |
| System of record | Salesforce, where the authoritative sales data lives. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Pipeline query an agent might run

```soql
SELECT Name, Amount, StageName, CloseDate FROM Opportunity WHERE OwnerID = :me AND IsClosed = false
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain how context switching and manual updates hurt sales productivity.
- [ ] I can define headless as decoupling the platform from the interface.
- [ ] I can name the four pillars: Metadata, MCP and API, Skills, Headless Experience Layer.
- [ ] I can say what each pillar does, using an example.
- [ ] I know MCP provides more than 60 tools and respects permissions and sharing rules.
- [ ] I can list the surfaces where headless works: development environments, team collaboration, conversational AI, mobile apps and custom applications.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How does headless experience specifically address the sales productivity challenge of context switching?

- [ ] A. It duplicates business logic into every third-party application.
- [ ] B. It requires reps to verify all external updates within the core Salesforce Ul.
- [x] **C. It brings Salesforce data and Al intelligence directly into tools like Slack and Teams.** ✅
- [ ] D. It limits sales reps to use only mobile applications for record updates.

**Answer:** C

> [!TIP]
>
> **Why:** Headless delivers Salesforce data and intelligence to the tools reps already use, such as Slack and Teams. Logic stays centralized rather than duplicated, reps aren't forced back into the Salesforce UI, and mobile is only one of many surfaces.

### Question 2

Which headless pillar ensures an AI agent understands specific sales processes, such as the required order of opportunity stages?

- [ ] A. Skills
- [ ] B. Model Context Protocol
- [ ] C. Headless Experience Layer
- [x] **D. Metadata** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Metadata describes your sales process, including stages, validation rules and the sales path. Skills are prompt templates, MCP is the access bridge, and HXL renders the interface.

### Question 3

What does headless mean in the context of Salesforce?

- [ ] A. Removing all data from Salesforce
- [x] **B. Decoupling the platform (data and logic) from the interface** ✅
- [ ] C. Running Salesforce without any security
- [ ] D. Replacing the org with a third-party CRM

**Answer:** B

> [!TIP]
>
> **Why:** Headless decouples the platform from the interface. Data, logic and governance stay in Salesforce and only the place of access changes.

### Question 4

Which pillar is a rendering engine that lets the same widget appear in Slackbot, Claude, ChatGPT and Agentforce?

- [x] **A. Headless Experience Layer** ✅
- [ ] B. Metadata
- [ ] C. Skills
- [ ] D. Salesforce API

**Answer:** A

> [!TIP]
>
> **Why:** HXL is the visual layer that renders Salesforce data and workflows natively across surfaces without rebuilding logic.

### Question 5

What are Skills?

- [ ] A. Certifications for sales reps
- [x] **B. Prebuilt, reusable prompt templates that run common actions with one click** ✅
- [ ] C. Validation rules on opportunities
- [ ] D. Custom object schemas

**Answer:** B

> [!TIP]
>
> **Why:** Skills are prebuilt, reusable prompt templates, such as View Top Opportunities, that make agent capabilities discoverable and executable with a single click.

### Question 6

Which statements about MCP and the Salesforce API are true?

- [x] **A. MCP provides more than 60 tools for agents to query and update records** ✅
- [ ] B. Agents bypass org permissions and sharing rules
- [x] **C. They are secure bridges for agents and external applications to access Salesforce data** ✅
- [ ] D. They are only used for visual rendering

**Answer:** A, C

> [!TIP]
>
> **Why:** MCP offers more than 60 tools and acts with the API as a secure bridge. It respects permissions and sharing rules, and rendering is the job of HXL.

### Question 7

Before an agent moves an opportunity from Proposal to Negotiation, what does it use metadata to check?

- [x] **A. Whether Negotiation is the next valid stage and whether validation rules block the change** ✅
- [ ] B. The rep's calendar availability
- [ ] C. Which Slack channel to use
- [ ] D. The color theme of the Lightning page

**Answer:** A

> [!TIP]
>
> **Why:** Metadata includes stage definitions and validation rules, so the agent can confirm the move is valid, for example that Amount and Close Date are filled in.

### Question 8

Which are surfaces where headless Salesforce intelligence can be accessed?

- [x] **A. Slack and Microsoft Teams** ✅
- [x] **B. ChatGPT and Gemini** ✅
- [x] **C. Mobile apps and custom applications** ✅
- [ ] D. Only the Salesforce browser UI

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Headless works across collaboration tools, conversational AI, mobile apps, development environments and custom apps, so it is not limited to the Salesforce browser UI.

### Question 9

What stays centralized in Salesforce when you use a headless experience?

- [x] **A. Business logic, data and governance** ✅
- [ ] B. Only the user interface
- [ ] C. Nothing; everything is copied to each tool
- [ ] D. Only mobile configuration

**Answer:** A

> [!TIP]
>
> **Why:** The platform keeps your data, business logic and governance. Only the interface and where you access it change.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | D |
| 3 | B |
| 4 | A |
| 5 | B |
| 6 | A, C |
| 7 | A |
| 8 | A, B, C |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get Started with Headless for Sales](https://trailhead.salesforce.com/content/learn/modules/agentic-sales-cycle-powered-by-headless-360/get-started-with-headless-360-for-sales)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentic Sales Cycle Powered by Headless**](../README.md) · [↪️ Next **2️⃣ Bring Headless to Your Favorite AI Partner**](../02-bring-headless-to-your-favorite-ai-partner/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
