# Prepare Your Data for Headless Functionality

> [!NOTE]
>
> Section 1 of 2 · Module [Data Foundation for Headless Functionality](https://trailhead.salesforce.com/content/learn/modules/data-foundation-for-headless-functionality) · original page: [Prepare Your Data for Headless Functionality](https://trailhead.salesforce.com/content/learn/modules/data-foundation-for-headless-functionality/prepare-your-data-for-headless-functionality)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains why your Salesforce data and metadata must be ready before AI-native tools (Agentforce Vibes, Cursor, Claude) connect to your org headlessly, meaning without the browser UI. Programmatic callers have no page layouts, tooltips or on-screen help, so they depend on schema metadata: object and field labels, descriptions, picklist values and relationships. The unit defines a data foundation as five capabilities: master data management, data quality, data integration and federation, governance, and data catalog. It covers the first of three pillars, Metadata and Context Grounding. The other two are Data 360 and Cross-Cloud MCPs. It then shows how agents read metadata with the Discover and Describe tools, gives a metadata audit checklist, and explains UI-independent error handling. It ends with a pre-go-live checklist and the security model: MCP transactions run as the authenticated user and respect FLS, CRUD and sharing.

---
---

[↩️ Back to **Data Foundation for Headless Functionality**](../README.md) · [↪️ Next **2️⃣ Extend Your Data Foundation for Enterprise-Scale Use Cases**](../02-extend-your-data-foundation-for-enterprise-scale-use-cases/README.md)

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

### 1. Why the data foundation matters for headless tools

- AI-native tools can explore your org, run routine tasks, automate workflows and troubleshoot without the browser UI. Connecting them takes minimal effort, but a strong foundation takes real work.
- The work is familiar admin work: clean metadata, clear permissions and deliberate configuration. You don't need to be a developer.
- In the browser, page layouts, field labels and tooltips explain things like a picklist value `STAT_3`. Programmatic callers have no visual layer, so they rely on available schema metadata (object descriptions, field labels, picklist values).
- Without clear descriptions, labels and explicit picklist values, tools can't resolve field definitions or infer business context.
- Headless capabilities make your business context (data, workflows, governance) available across supported surfaces while respecting your configured security and governance controls.

### 2. What is a data foundation?

- Without a governed foundation, an AI model pointed at raw database tables causes problems. Every user builds their own version of the same workflow, processes become inconsistent, the AI makes judgment calls your business rules should make, and governance disappears.
- The right approach is to keep business logic inside the Salesforce domain, with data that is governed, unified and ready for agents.
- Master data management (MDM) gives each entity one authoritative record. Data 360 does native identity resolution across customer profiles. The Informatica MCP Server extends mastering and deduplication beyond Salesforce.
- Data quality means completeness, accuracy and freshness. The Informatica MCP Server delivers data quality, lineage and hygiene checks from IDMC.
- Data integration and federation connect disparate systems. Data 360 uses zero-copy federation (querying data in place, without copying it into Salesforce) against data warehouses and hyperscalers such as AWS, Azure and Google Cloud. The MuleSoft MCP Server exposes existing enterprise APIs and integrations as MCP tools.
- Governance defines who sees what. The platform enforces FLS, sharing rules and RBAC, and Data 360 adds automated tagging and dynamic masking. Governance never happens automatically. A service without configured governance has ungoverned access and can expose sensitive fields unredacted.
- Data catalog is a structured index that lets callers discover and read business assets before acting. The Salesforce MCP server (built on MCP, an open standard for how AI tools communicate with external platforms) provides it through its Discover and Describe tools.
- The three pillars of the data foundation are Metadata and Context Grounding, Data 360, and Cross-Cloud MCPs. This unit covers the first.

### 3. Metadata as the grounding layer and how agents read it

- Every object and field carries metadata: labels, descriptions, help text and relationship definitions. For example, Account has a label, a description and fields like Industry and Annual Revenue, each with its own label and description.
- Through the Salesforce MCP Server, Salesforce surfaces the available schema metadata (labels, descriptions, data types, picklist values, relationships). Tools use it to find relevant objects and fields for summarizing records, finding related data and drafting responses.
- Clear metadata improves interpretation, but it does not replace validation rules, automation, permissions and application logic.
- Discover returns the list of objects in the org with their API names, labels and descriptions. It tells the agent what the org contains and which objects are relevant.
- Describe returns the details of one object: each field's API name, label, data type, description, picklist values and relationships. The agent uses it to map a user request to the right fields.
- Both tools return only the schema metadata available to the authenticated user, reflecting your labels, descriptions, fields, picklist values, relationships and access permissions. They don't expose every business rule implemented in validation rules, flows or Apex.

### 4. Metadata quality and the audit checklist

- Well-maintained metadata: the object description reads 'Tracks active service contracts for enterprise accounts, including renewal dates and SLA tiers', and the field label is Contract Renewal Date with a clear description. Neglected metadata: a blank description, so the agent sees only the API name, and a label like `CRD_Auto`.
- If a description is blank, the server returns the developer API name and nothing else. A search for revenue may never connect to a field named `Opp_Rev_Adj_Q3` without a descriptive label.
- Audit high-traffic objects first, then work outward. The checklist covers object labels (clear, business-friendly), object descriptions (detailed, on every custom object), field labels (meaningful, not developer shorthand), field descriptions (especially custom fields and picklists), help text (accurate and current, because stale help text misleads agents) and picklist values (explicit names, not abbreviations or legacy codes).
- Example picklist fix: use 'Pending — Legacy Contract Review' instead of `PND_LGCY_2`.
- With incomplete metadata an agent may infer the meaning, ask for clarification or fail. Unsupported inference can cause silent errors.
- Reliable actions also depend on permissions, validation, automation, error handling and application logic.

### 5. UI-independent error handling

- In a browser, users read a red error banner and fix their input. Programmatic tools and agents need structured, deterministic error messages.
- Custom Apex, flows and validation rules should return clear, explicit error strings, not generic system exceptions.
- Errors should carry actionable detail so external agents can process them programmatically, recover gracefully and retry without failing the workflow.

### 6. Before you go live and security

- Before connecting your first external tool or agent, register your third-party agent with the Headless Toolkit App.
- Integration user and permissions: review the permission sets and role hierarchy assigned to the integration user, and apply FLS to mask or hide sensitive fields for every profile connected to programmatic tools.
- Metadata: audit object labels and descriptions on high-traffic custom objects, review field labels, descriptions and help text, and replace abbreviations and legacy codes in picklist values.
- Error handling: confirm that Apex, flows and validation rules return explicit error strings.
- A programmatic tool gets no shortcut around the security model. It inherits the same FLS, object permissions and sharing rules as every user.
- Every MCP Server transaction runs as the authenticated user, scoped through an External Client App with the `mcp_api` scope. CRUD, FLS, sharing rules, profile permissions and permission sets all apply, and all actions are logged and attributed to that user in the audit trail.
- The next unit covers how Data 360 and cross-cloud MCPs extend the foundation.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Data foundation | A governed, unified base of data and metadata, built from five capabilities, that lets agents and tools act reliably and safely. |
| Headless functionality | Using Salesforce data, workflows and governance through tools and agents outside the browser UI. |
| Master data management (MDM) | Assigning one authoritative record to each entity. Data 360 identity resolution and the Informatica MCP Server support it. |
| Identity resolution | Matching records across systems to a single authoritative profile, handled natively by Data 360. |
| Zero-copy federation | Querying data in place, for example in warehouses or hyperscalers, without copying it into Salesforce. |
| Hyperscalers | Large cloud platforms such as AWS, Azure and Google Cloud. |
| Model Context Protocol (MCP) | An open standard that defines how AI tools communicate with external platforms. |
| Salesforce MCP Server | The server through which tools connect to the org and read schema metadata. It exposes Discover and Describe. |
| Discover | Metadata tool that lists the objects in the org with their API names, labels and descriptions. |
| Describe | Metadata tool that returns a specific object's fields with API names, labels, data types, descriptions, picklist values and relationships. |
| Data catalog | A structured index that helps callers discover and read business assets before running actions. |
| Field-level security (FLS) | Controls which fields a profile or permission set can see or edit. It must be configured explicitly for integration users. |
| Headless Toolkit App | The app where you register a third-party agent before connecting it. |
| External Client App | The app construct that scopes MCP Server access using the `mcp_api` scope. |
| Integration user | The user whose permission sets and role hierarchy govern what a connected programmatic tool can access. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain what happens when AI points at raw tables without a governed data foundation.
- [ ] I can name the five capabilities of a data foundation and the tool or product tied to each.
- [ ] I can name the three pillars and say which one this unit covers.
- [ ] I can describe the difference between Discover and Describe.
- [ ] I can explain why blank descriptions and labels like `CRD_Auto` hurt agents.
- [ ] I can list the six metadata audit items.
- [ ] I can explain why error handling must be UI-independent.
- [ ] I know that I must register the agent in the Headless Toolkit App before connecting.
- [ ] I can explain that MCP transactions run as the authenticated user via an External Client App with the `mcp_api` scope.
- [ ] I know that metadata does not replace validation rules, automation or permissions, and that governance must be configured explicitly.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What happens when an AI model points directly at raw database tables without a governed data foundation?

- [ ] A. The model runs faster with fewer API calls.
- [ ] B. The model automatically applies Salesforce sharing rules.
- [x] **C. Processes become inconsistent and governance disappears.** ✅
- [ ] D. FLS is enforced by default.

**Answer:** C

> [!TIP]
>
> **Why:** Without a governed foundation, every user builds their own version of a workflow, the AI makes judgment calls your business rules should make, and governance is lost. Sharing rules and FLS are not applied automatically in that case, and speed is not the issue.

### Question 2

What administrative step must you complete in Salesforce Setup before an external tool or agent can connect to the Salesforce Hosted MCP Server?

- [ ] A. Install a managed package from the AppExchange.
- [x] **B. Complete steps to register an agent in the Headless Toolkit App.** ✅
- [ ] C. Grant full System Administrator permissions to all external callers.
- [ ] D. Convert all custom Apex code into REST web services manually.

**Answer:** B

> [!TIP]
>
> **Why:** You must register your third-party agent with the Headless Toolkit App before connecting it. Granting full admin rights would undermine governance, and the other two steps aren't required.

### Question 3

Which tool returns every field's API name, label, data type, description, picklist values and relationships for one specific object?

- [ ] A. Discover
- [x] **B. Describe** ✅
- [ ] C. Zero-copy federation
- [ ] D. Identity resolution

**Answer:** B

> [!TIP]
>
> **Why:** Describe returns the details of a specific object. Discover only lists the objects with their API names, labels and descriptions.

### Question 4

Which are among the five capabilities of a strong data foundation?

- [x] **A. Master data management** ✅
- [x] **B. Governance** ✅
- [x] **C. Data catalog** ✅
- [ ] D. Page layout customization
- [x] **E. Data quality** ✅

**Answer:** A, B, C, E

> [!TIP]
>
> **Why:** The five capabilities are MDM, data quality, data integration and federation, governance and data catalog. Page layout customization is not one of them.

### Question 5

A field has the API name `Opp_Rev_Adj_Q3` and a blank description. What does the MCP metadata layer return for it?

- [ ] A. An AI-generated description
- [x] **B. Only the developer API name** ✅
- [ ] C. The help text from the page layout
- [ ] D. The validation rules on the field

**Answer:** B

> [!TIP]
>
> **Why:** The metadata layer only surfaces what the org contains. With no label or description, the caller gets just the API name, so it may not link the field to the concept of revenue.

### Question 6

Which picklist value is best for programmatic callers?

- [ ] A. `PND_LGCY_2`
- [ ] B. `STAT_3`
- [x] **C. Pending — Legacy Contract Review** ✅
- [ ] D. P2

**Answer:** C

> [!TIP]
>
> **Why:** Callers choose picklist values by their explicit names, so abbreviations and legacy codes should be replaced with clear, descriptive values.

### Question 7

Why should custom Apex, flows and validation rules return explicit error strings?

- [x] **A. Because programmatic tools can't read a red UI banner and need structured, actionable errors to recover and retry.** ✅
- [ ] B. Because generic system exceptions are faster to process.
- [ ] C. Because explicit errors replace the need for FLS.
- [ ] D. Because MCP servers only work with Apex.

**Answer:** A

> [!TIP]
>
> **Why:** Agents rely on structured, deterministic error messages. Explicit, actionable errors let them recover gracefully and retry, whereas generic exceptions cause failures.

### Question 8

How does an MCP Server transaction treat Salesforce security?

- [ ] A. It bypasses FLS to read all fields.
- [ ] B. It runs as a system user with no audit trail.
- [x] **C. It runs as the authenticated user, scoped through an External Client App with the `mcp_api` scope, and CRUD, FLS and sharing apply.** ✅
- [ ] D. Only profile permissions apply, not permission sets.

**Answer:** C

> [!TIP]
>
> **Why:** Transactions run as the authenticated user. CRUD, FLS, sharing rules, profile permissions and permission sets all apply, and actions are logged against that user.

### Question 9

Which statement about governance in a headless setup is correct?

- [ ] A. It is applied automatically to any service that connects.
- [x] **B. You must explicitly configure it, or a service may expose sensitive fields unredacted.** ✅
- [ ] C. Only Data 360 can enforce governance.
- [ ] D. Governance is not needed if metadata is clean.

**Answer:** B

> [!TIP]
>
> **Why:** Governance never happens automatically. A service without configured governance has ungoverned access. The platform enforces FLS, sharing and RBAC, and Data 360 adds tagging and masking. Clean metadata does not replace governance.

### Question 10

Which are valid items on the pre-launch metadata audit?

- [x] **A. Object descriptions on custom objects** ✅
- [x] **B. Field labels that aren't developer shorthand** ✅
- [x] **C. Accurate, up-to-date help text** ✅
- [ ] D. Removing all picklist fields from the org

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The audit covers object labels and descriptions, field labels and descriptions, help text and picklist values. Stale help text actively misleads agents. You don't remove picklists. You give their values clear names.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | B |
| 3 | B |
| 4 | A, B, C, E |
| 5 | B |
| 6 | C |
| 7 | A |
| 8 | C |
| 9 | B |
| 10 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Prepare Your Data for Headless Functionality](https://trailhead.salesforce.com/content/learn/modules/data-foundation-for-headless-functionality/prepare-your-data-for-headless-functionality)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data Foundation for Headless Functionality**](../README.md) · [↪️ Next **2️⃣ Extend Your Data Foundation for Enterprise-Scale Use Cases**](../02-extend-your-data-foundation-for-enterprise-scale-use-cases/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
