# Extend Your Data Foundation for Enterprise-Scale Use Cases

> [!NOTE]
>
> Section 2 of 2 · Module [Data Foundation for Headless Functionality](https://trailhead.salesforce.com/content/learn/modules/data-foundation-for-headless-functionality) · original page: [Extend Your Data Foundation for Enterprise-Scale Use Cases](https://trailhead.salesforce.com/content/learn/modules/data-foundation-for-headless-functionality/extend-your-data-foundation-for-enterprise-scale-use-cases)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers the second and third pillars of the headless data foundation. The first pillar, metadata, grounds every agent session but isn't enough on its own, because enterprise data lives in many systems: CRM, data warehouse and analytics tools. Data 360 is the real-time "system of context" that unifies and governs that data. Three cross-cloud Model Context Protocol (MCP) servers (Informatica, MuleSoft and Tableau) extend the foundation to the rest of your stack. The unit ends with a worked example, "Why did this account's usage drop last month, and are they at risk?", that uses all three pillars in one request.

---
---

[↩️ Back to **Data Foundation for Headless Functionality**](../README.md) · [⬅️ Previous **1️⃣ Prepare Your Data for Headless Functionality**](../01-prepare-your-data-for-headless-functionality/README.md)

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

### 1. Why metadata alone isn't enough

- Metadata, built in the previous unit, grounds every agent session.
- Enterprise data is spread across systems: customer records in CRM, transaction history in a data warehouse, analytics in a separate system.
- When an agent must reason across all of it in real time, with governance applied, you also need Data 360 (pillar two) and cross-cloud connectivity (pillar three).

### 2. Data 360: the system of context

- Data 360 is the real-time layer that unifies enterprise data into a single, trusted source of context for agents.
- A tool that calls into Salesforce through a programmatic connection reaches an active source of truth that is current, governed and reconciled. It does not reach a stale snapshot or a siloed table.
- Unifies data: it uses identity resolution and zero-copy federation to bring together structured and unstructured data without moving it. You configure connections and mappings. Data 360 matches and merges records from different systems into one authoritative customer profile.
- Activates in real time: it monitors events and fires triggers automatically, with no batch jobs or manual reports. It delivers context in under 3 minutes, so agents work from current data.
- Grounds AI in governed data: you configure policy-based governance, automated tagging and dynamic masking, and every call respects these rules.
- Encrypts data at rest: Shield Platform Encryption protects Data 360 data at rest. With bring your own key (BYOK), you control the root key that wraps your data encryption keys.
- Data 360 is the center of a broader portfolio that includes partner-managed data quality and master data management (MDM). That portfolio extends into the cross-cloud MCP servers.

### 3. Cross-cloud MCP servers

- Cross-cloud MCP servers connect external systems to the headless environment. Callers get a complete, unified picture without custom integrations for every source.
- Salesforce provides three of them as part of the data foundation: Informatica, MuleSoft and Tableau.
- Informatica MCP Server: connects workflows to Informatica Intelligent Data Management Cloud (IDMC). Admins connect an existing IDMC instance. Callers get Informatica data quality, deduplication, lineage, governance and MDM capabilities, without rebuilding those rules inside Salesforce.
- MuleSoft MCP Server: connects workflows to your existing integrations and APIs, and to agents across the tech stack. Agents can pull data from outside systems with no code changes. Existing integrations stay in place and become accessible to headless workflows.
- Tableau MCP Server: connects the AI ecosystem to trusted analytics and governed semantic layers. Agents reason from Tableau semantic definitions (metrics, calculations, business logic) rather than raw data.
- Together, the three servers mean a headless agent isn't limited to what's inside Salesforce.

### 4. The three pillars in action

- Example request: "Why did this account's usage drop last month, and are they at risk?"
- Step 1, metadata and context grounding: the Salesforce MCP Server runs Discover and Describe calls on the Account and Opportunity objects to identify relevant fields and confirm access permissions.
- Step 2, Data 360: zero-copy federation pulls the unified customer profile. It includes payment history from the data warehouse, support case volume from the CRM and contract data from an external system, all without moving data. Identity resolution matches the records to one customer.
- Step 3, Tableau MCP Server: fetches the governed usage trend metric, using the exact calculation the business runs on.
- If the system detects stale contact data, it calls the Informatica MCP Server to check data quality flags before returning a result.
- Outcome: one request, three pillars, a complete and governed answer.
- Summary takeaway: workflows are only as reliable as the data foundation beneath them. A correct foundation means workflows execute accurately, stay governed and scale safely.
- Next topic: security and trust, in Secure and Trusted Headless Foundation.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Data 360 | The real-time layer that unifies enterprise data into a single, trusted, governed source of context for agents. It is the "system of context" for headless workflows. |
| System of context | The role Data 360 plays: an active, current, governed and reconciled source of truth that agents call, rather than a stale snapshot. |
| Identity resolution | Data 360 capability that matches and merges records from different systems into one authoritative customer profile. |
| Zero-copy federation | Bringing together structured and unstructured data from across the enterprise without moving or copying it. |
| Dynamic masking | A governance control, along with policy-based governance and automated tagging, that protects sensitive data on every call. |
| Shield Platform Encryption | Extends encryption at rest to Data 360 data. |
| Bring your own key (BYOK) | Lets you control the root key that wraps your data encryption keys, keeping key material under your management. |
| Model Context Protocol (MCP) server | A server that exposes a system's data and capabilities to agents and headless workflows through a standard protocol. |
| Informatica MCP Server | Connects workflows to Informatica IDMC for data quality, deduplication, lineage, governance and MDM. |
| MuleSoft MCP Server | Connects workflows to existing integrations and APIs across the tech stack, with no code changes. |
| Tableau MCP Server | Connects the AI ecosystem to trusted analytics and governed semantic layers (metrics, calculations, business logic). |
| IDMC | Informatica Intelligent Data Management Cloud, the platform the Informatica MCP Server connects to. |
| MDM | Master data management, delivered through partner-managed capabilities in the broader Data 360 portfolio. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain why metadata alone isn't enough and name the second and third pillars.
- [ ] I can describe Data 360 as the system of context and list its four roles: unify, activate in real time, govern, and encrypt at rest.
- [ ] I can explain identity resolution and zero-copy federation.
- [ ] I remember that Data 360 delivers context in under 3 minutes without batch jobs.
- [ ] I can match each MCP server (Informatica, MuleSoft, Tableau) to its purpose.
- [ ] I can walk through the usage-drop example across the three pillars.
- [ ] I know the next topic is security and trust (Secure and Trusted Headless Foundation).

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How does Data 360 ensure agents are working from current, accurate data?

- [ ] A. It caches database snapshots every 24 hours.
- [ ] B. It requires manual data exports before each agent session.
- [ ] C. It copies all enterprise data into Salesforce before agents can access it.
- [x] **D. It monitors events and delivers unified, governed context in real time.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Data 360 monitors events, fires triggers automatically and delivers unified, governed context in real time (under 3 minutes). The other options describe stale snapshots, manual exports or data copying. Data 360 avoids all three: it uses zero-copy federation and doesn't rely on batch jobs or manual reports.

### Question 2

What is the role of the MuleSoft MCP server in the data foundation?

- [x] **A. It helps manage and govern integrations and APIs without any code changes.** ✅
- [ ] B. It provides data hygiene and mastering capabilities.
- [ ] C. It connects agents to the Tableau semantic and analytics layer.
- [ ] D. It surfaces org metadata and field definitions to agents.

**Answer:** A

> [!TIP]
>
> **Why:** The MuleSoft MCP Server connects workflows to existing integrations and APIs, so agents can pull data from outside systems with no code changes. Data hygiene and mastering belong to Informatica. The semantic and analytics layer is Tableau. Org metadata and field definitions come from the Salesforce MCP Server (metadata pillar).

### Question 3

Which two Data 360 capabilities let it bring together data from different systems into one authoritative customer profile without moving the data?

- [x] **A. Identity resolution** ✅
- [x] **B. Zero-copy federation** ✅
- [ ] C. Dynamic masking
- [ ] D. Bring your own key

**Answer:** A, B

> [!TIP]
>
> **Why:** Zero-copy federation brings data together without moving it, and identity resolution matches and merges records into one profile. Dynamic masking is a governance control, and BYOK is an encryption key option.

### Question 4

In the usage-drop example, which MCP server is called to fetch the governed usage trend metric using the exact calculation the business runs on?

- [ ] A. Informatica MCP Server
- [ ] B. MuleSoft MCP Server
- [x] **C. Tableau MCP Server** ✅
- [ ] D. Salesforce MCP Server

**Answer:** C

> [!TIP]
>
> **Why:** The Tableau MCP Server exposes governed semantic definitions (metrics, calculations, business logic). Informatica is called for data quality flags, and the Salesforce MCP Server handles the Discover and Describe metadata calls.

### Question 5

An agent detects stale contact data while answering a request. Which server does the workflow call to check data quality flags?

- [x] **A. Informatica MCP Server** ✅
- [ ] B. Tableau MCP Server
- [ ] C. MuleSoft MCP Server
- [ ] D. Data 360 zero-copy federation

**Answer:** A

> [!TIP]
>
> **Why:** The Informatica MCP Server connects to IDMC and provides data quality, deduplication, lineage, governance and MDM capabilities.

### Question 6

Which statement about Shield Platform Encryption and Data 360 is correct?

- [x] **A. It encrypts Data 360 data at rest, and with BYOK you control the root key that wraps your data encryption keys.** ✅
- [ ] B. It replaces dynamic masking and policy-based governance.
- [ ] C. It only applies to data that is copied into Salesforce.
- [ ] D. It lets Salesforce alone manage all key material.

**Answer:** A

> [!TIP]
>
> **Why:** Shield Platform Encryption extends at-rest protection to Data 360 data. BYOK keeps the root key, and so the key material, under your control. It complements governance and masking and doesn't replace them.

### Question 7

What is the first step in the usage-drop example workflow?

- [ ] A. Query Data 360 for the unified profile.
- [x] **B. Run Discover and Describe calls through the Salesforce MCP Server on Account and Opportunity to identify relevant fields and confirm access permissions.** ✅
- [ ] C. Call the Tableau MCP Server for the usage trend.
- [ ] D. Call the Informatica MCP Server to deduplicate contacts.

**Answer:** B

> [!TIP]
>
> **Why:** The workflow starts with metadata and context grounding through the Salesforce MCP Server. Data 360, Tableau and (conditionally) Informatica follow.

### Question 8

Why is metadata alone not enough for enterprise-scale headless use cases?

- [ ] A. Metadata can't be used by agents at all.
- [x] **B. Enterprise data lives across multiple systems, and agents need to reason across it in real time with governance applied.** ✅
- [ ] C. Metadata is only available in Tableau.
- [ ] D. Metadata requires batch jobs to refresh.

**Answer:** B

> [!TIP]
>
> **Why:** Metadata grounds the session, but customer records, transaction history and analytics sit in different systems. Data 360 and the cross-cloud MCP servers cover those.

### Question 9

What does the Tableau MCP Server give agents that raw data does not?

- [ ] A. Deduplication of records
- [x] **B. Trusted semantic definitions such as metrics, calculations and business logic** ✅
- [ ] C. Existing API connectivity with no code changes
- [ ] D. Encryption keys

**Answer:** B

> [!TIP]
>
> **Why:** The Tableau MCP Server lets agents reason from governed semantic layers, so they get a richer and more accurate understanding of the business. Deduplication is Informatica, and API connectivity is MuleSoft.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | A |
| 3 | A, B |
| 4 | C |
| 5 | A |
| 6 | A |
| 7 | B |
| 8 | B |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Extend Your Data Foundation for Enterprise-Scale Use Cases](https://trailhead.salesforce.com/content/learn/modules/data-foundation-for-headless-functionality/extend-your-data-foundation-for-enterprise-scale-use-cases)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data Foundation for Headless Functionality**](../README.md) · [⬅️ Previous **1️⃣ Prepare Your Data for Headless Functionality**](../01-prepare-your-data-for-headless-functionality/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
