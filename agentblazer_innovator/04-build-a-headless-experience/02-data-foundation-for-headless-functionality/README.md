# Data Foundation for Headless Functionality

> [!NOTE]
>
> Study guide for the Trailhead module [Data Foundation for Headless Functionality](https://trailhead.salesforce.com/content/learn/modules/data-foundation-for-headless-functionality) · 2 sections · 19 quiz questions · ~10 mins · +200 Points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Build a Headless Experience**](../README.md) · [⬅️ Previous **1️⃣ Salesforce Headless Toolkit**](../01-salesforce-headless-toolkit/README.md) · [↪️ Next **3️⃣ Headless Use Case: Use a Conversation to Build an Agent**](../03-headless-use-case-use-a-conversation-to-build-an-agent/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Prepare Your Data for Headless Functionality](01-prepare-your-data-for-headless-functionality/README.md) · 10 questions
   - This unit explains why your Salesforce data and metadata must be ready before AI-native tools (Agentforce Vibes, Cursor, Claude) connect to your org headlessly, meaning without the browser UI. Programmatic callers have no page layouts, tooltips or on-screen help, so they depend on schema metadata: object and field labels, descriptions, picklist values and relationships. The unit defines a data foundation as five capabilities: master data management, data quality, data integration and federation, governance, and data catalog. It covers the first of three pillars, Metadata and Context Grounding. The other two are Data 360 and Cross-Cloud MCPs. It then shows how agents read metadata with the Discover and Describe tools, gives a metadata audit checklist, and explains UI-independent error handling. It ends with a pre-go-live checklist and the security model: MCP transactions run as the authenticated user and respect FLS, CRUD and sharing.
2. [2️⃣ Extend Your Data Foundation for Enterprise-Scale Use Cases](02-extend-your-data-foundation-for-enterprise-scale-use-cases/README.md) · 9 questions
   - This unit covers the second and third pillars of the headless data foundation. The first pillar, metadata, grounds every agent session but isn't enough on its own, because enterprise data lives in many systems: CRM, data warehouse and analytics tools. Data 360 is the real-time "system of context" that unifies and governs that data. Three cross-cloud Model Context Protocol (MCP) servers (Informatica, MuleSoft and Tableau) extend the foundation to the rest of your stack. The unit ends with a worked example, "Why did this account's usage drop last month, and are they at risk?", that uses all three pillars in one request.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Prepare Your Data for Headless Functionality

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

### Extend Your Data Foundation for Enterprise-Scale Use Cases

- [ ] I can explain why metadata alone isn't enough and name the second and third pillars.
- [ ] I can describe Data 360 as the system of context and list its four roles: unify, activate in real time, govern, and encrypt at rest.
- [ ] I can explain identity resolution and zero-copy federation.
- [ ] I remember that Data 360 delivers context in under 3 minutes without batch jobs.
- [ ] I can match each MCP server (Informatica, MuleSoft, Tableau) to its purpose.
- [ ] I can walk through the usage-drop example across the three pillars.
- [ ] I know the next topic is security and trust (Secure and Trusted Headless Foundation).


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Data Foundation for Headless Functionality](https://trailhead.salesforce.com/content/learn/modules/data-foundation-for-headless-functionality)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Build a Headless Experience**](../README.md) · [⬅️ Previous **1️⃣ Salesforce Headless Toolkit**](../01-salesforce-headless-toolkit/README.md) · [↪️ Next **3️⃣ Headless Use Case: Use a Conversation to Build an Agent**](../03-headless-use-case-use-a-conversation-to-build-an-agent/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
