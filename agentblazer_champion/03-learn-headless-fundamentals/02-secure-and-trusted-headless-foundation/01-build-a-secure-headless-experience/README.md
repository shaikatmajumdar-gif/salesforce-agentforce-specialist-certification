# Build a Secure Headless Experience

> [!NOTE]
>
> Section 1 of 3 · Module [Secure and Trusted Headless Foundation](https://trailhead.salesforce.com/content/learn/modules/secure-and-trusted-headless-foundation) · original page: [Build a Secure Headless Experience](https://trailhead.salesforce.com/content/learn/modules/secure-and-trusted-headless-foundation/build-a-secure-headless-experience)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces security and governance for headless Salesforce experiences, where users, apps and agents reach Salesforce data and processes outside the traditional Salesforce UI. It explains your role (everyone can be a builder, so everyone asks the right questions, sets up governance and monitoring, and responds to issues). It also covers the four-step approach to governance and monitoring and the "tree" model of visible and unseen security layers. Finally, it covers the first principle, "open access, not open bypass", and the three tools that control what agents can reach through Salesforce Hosted MCP Servers. The unit takes about 10 minutes.

---
---

[↩️ Back to **Secure and Trusted Headless Foundation**](../README.md) · [↪️ Next **2️⃣ Apply Least-Privilege Controls**](../02-apply-least-privilege-controls/README.md)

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

### 1. Why headless needs governance

- Headless capabilities expand access to Salesforce data and processes beyond the traditional Salesforce interface, creating new places where users, apps and agents can request access.
- Admins don't need to become security engineers. The usual access questions still apply: Who needs access, at what level, and what can they do?
- The badge covers AI security and governance in headless experiences, how to determine access, how to monitor activity, and how to create a response plan.

### 2. Your role in headless security

- In headless, traditional roles have shifted and any user can choose to be a builder, including people who identify as admins.
- Admin builders don't have to code or investigate every part themselves. All users need to ask the right questions, establish governance and monitoring processes, and address issues when they occur.
- Understanding the mechanics and tools behind a secure, trusted headless experience helps in both personal and professional use cases.

### 3. Governance and monitoring

- Governance and monitoring for headless use cases is the set of rules and tools used to manage, track and secure disconnected front-end apps and back-end services.
- Governance sets policies for data access and who accesses it, whether a human or an agent. Monitoring observes processes to catch and fix issues quickly.
- Know the task: understand the use case, owner, users, data and actions.
- Limit access: grant only the access the use case or task needs.
- Monitor: watch the task, know what's normal, and identify which critical steps require review.
- Stop issues: know how to stop a task, who to contact, and how access can be cut off if needed.

### 4. Grow a strong tree: seen and unseen layers

- The tree analogy: a tree can look healthy, but weak roots mean it can't withstand strong wind. Headless architecture needs attention to all layers, not just what is visible.
- Visible surface (limbs and leaves): user-facing touchpoints such as Slack, conversational chat interfaces and visible user actions.
- Trust Layer (trunk): the Einstein Trust Layer is the central pillar, mediating traffic, enforcing data masking, and supporting secure execution between hidden policies and surface-level requests.
- Underground foundation (roots): back-end security controls such as role-based policies, access rules and fundamental user permissions.
- The unseen roots include identity and authentication, access controls and permissions, field-level security (FLS), role-based access control (RBAC), compliance and audit trails, data lineage and traceability, real-time monitoring, network security (encryption in transit, network isolation) and data loss prevention.
- When these elements are missing, failures compound and can appear unexpectedly, for example an agent sharing or deleting data it shouldn't.
- With a DIY integration connecting external AI tools to Salesforce data, you can build beautiful trees, but you must also create the security and governance controls yourself. If even one root is missing or shallow, there is risk.
- The Salesforce Platform provides these capabilities for traditional and headless deployments, based on two principles about access and controls. This unit covers the first.

### 5. Principle 1: Open access, not open bypass

- A headless call, from Claude Code or any external agent, inherits the exact same governance as a traditional Salesforce call. The connection or surface changes, but the security model and credential checks are identical.
- Salesforce Hosted MCP Servers are disabled by default. Admins explicitly enable the servers agents can access, so nothing is exposed until an admin deliberately opens it.
- When an agent calls a Hosted MCP Server to retrieve a customer record, it goes through the same identity verification, field-level security checks and governance enforcement as a user clicking a button in the UI.
- Read-only servers expose data without allowing write operations, limiting the blast radius of any agent error.
- Named queries are parameterized query expressions scoped to what the agent needs.
- Custom Apex actions expose only specific operations, defined with `@InvocableMethod`, for precise control over what agents can do.
- The next unit moves to actionable security: the principle of least privilege and scoping permissions for headless agents.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Headless experience | Access to Salesforce data and processes from front-end apps, services or agents outside the traditional Salesforce interface. |
| Governance | Policies for data access and who (human or agent) accesses it. |
| Monitoring | Observing processes to catch and fix issues quickly. |
| Einstein Trust Layer | The trunk of the tree model. It mediates traffic, enforces data masking and supports secure execution between hidden policies and surface requests. |
| Field-level security (FLS) | Controls which specific fields within a record are visible. |
| Role-based access control (RBAC) | Controls what actions a role can perform. |
| Open access, not open bypass | Principle that headless calls inherit the same governance and credential checks as traditional Salesforce calls. |
| Salesforce Hosted MCP Server | A Salesforce-hosted server that agents call to access Salesforce. It is disabled by default and must be explicitly enabled by an admin. |
| Read-only server | An MCP server that exposes data without write operations, limiting the blast radius of agent errors. |
| Named query | A parameterized query expression scoped to what the agent needs. |
| Custom Apex action | An operation exposed to agents via `@InvocableMethod`, giving precise control over what agents can do. |
| DIY integration | A do-it-yourself integration connecting external AI tools to Salesforce data, where you must build the security and governance controls yourself. |
| Data lineage | The ability to track where data originated. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain why headless access needs governance and what the shifted builder role means.
- [ ] I can list the four governance steps: know the task, limit access, monitor, stop issues.
- [ ] I can map the tree analogy: visible surface, Trust Layer trunk and underground foundation roots.
- [ ] I can name at least six unseen foundation elements, such as FLS, RBAC, audit trails and DLP.
- [ ] I can state "open access, not open bypass" and explain it.
- [ ] I know Hosted MCP Servers are disabled by default and must be enabled by an admin.
- [ ] I can name the three access-control tools: read-only servers, named queries and custom Apex actions with `@InvocableMethod`.
- [ ] I can explain the risk of DIY integrations.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which component represents an unseen foundation that secures a headless architecture in Salesforce?

- [ ] A. Slack and conversational chat interfaces
- [x] **B. Field-level security and role-based access controls** ✅
- [ ] C. User-facing action buttons
- [ ] D. External model provider prompt logs

**Answer:** B

> [!TIP]
>
> **Why:** FLS and RBAC are part of the underground foundation (roots) of access controls and permissions. Slack, chat interfaces and action buttons are the visible surface. Prompt logs from an external provider are not described as part of the foundation.

### Question 2

What does the "open access, not open bypass" principle mean for headless calls to Salesforce?

- [ ] A. External agents bypass security checks to reduce API latency.
- [ ] B. Admins must grant full system administrator permissions to external AI tools.
- [x] **C. A headless call inherits the exact same governance and security checks as a traditional user call.** ✅
- [ ] D. Hosted MCP Servers are automatically enabled for all connected apps.

**Answer:** C

> [!TIP]
>
> **Why:** Headless calls get the same identity verification, FLS checks and governance as UI calls. Nothing is bypassed, no blanket admin permissions are needed, and Hosted MCP Servers are disabled by default.

### Question 3

What is the default state of Salesforce Hosted MCP Servers?

- [ ] A. Enabled for all users
- [x] **B. Disabled until an admin explicitly enables them** ✅
- [ ] C. Enabled for read-only access
- [ ] D. Enabled only for Slack

**Answer:** B

> [!TIP]
>
> **Why:** They are disabled by default, and nothing is exposed until an admin makes a deliberate decision to open it.

### Question 4

In the tree analogy, what does the Einstein Trust Layer represent?

- [ ] A. Roots
- [ ] B. Limbs and leaves
- [x] **C. Trunk** ✅
- [ ] D. Soil

**Answer:** C

> [!TIP]
>
> **Why:** The Einstein Trust Layer is the trunk, the central pillar that mediates traffic and enforces data masking. The roots are back-end security controls, and the limbs and leaves are the visible surface.

### Question 5

Which are tools for controlling what agents can access through Hosted MCP servers?

- [x] **A. Read-only servers** ✅
- [x] **B. Named queries** ✅
- [x] **C. Custom Apex actions using `@InvocableMethod`** ✅
- [ ] D. Unrestricted API tokens

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The three tools are read-only servers, named queries and custom Apex actions. Unrestricted tokens would contradict the governance approach.

### Question 6

Which step of the governance approach covers knowing how to stop a task, who to contact, and how access can be cut off?

- [ ] A. Know the task
- [ ] B. Limit access
- [ ] C. Monitor
- [x] **D. Stop issues** ✅

**Answer:** D

> [!TIP]
>
> **Why:** The Stop issues step covers how to stop a task, who to contact and how to revoke access. Monitoring is about watching for what is normal and identifying critical steps.

### Question 7

Why does a read-only MCP server help security?

- [ ] A. It encrypts all data
- [x] **B. It limits the blast radius of an agent error by disallowing write operations** ✅
- [ ] C. It removes the need for field-level security
- [ ] D. It disables identity checks

**Answer:** B

> [!TIP]
>
> **Why:** By exposing data without write operations, a read-only server limits the damage an agent mistake can cause. It doesn't replace FLS or identity checks.

### Question 8

Which statement about your role in headless security is accurate?

- [ ] A. Only developers need to think about security
- [ ] B. Admins must personally investigate every part of a headless experience
- [x] **C. All users should ask the right questions, establish governance and monitoring, and address issues** ✅
- [ ] D. Security is entirely handled by the external AI tool

**Answer:** C

> [!TIP]
>
> **Why:** Any user can be a builder in headless. Admin builders don't need to code or investigate everything, but everyone asks the right questions, sets up governance and monitoring, and responds to issues.

### Question 9

Which of these are part of the unseen underground foundation?

- [x] **A. Identity and authentication** ✅
- [x] **B. Compliance and audit trails** ✅
- [x] **C. Data loss prevention** ✅
- [ ] D. Conversational chat interface

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Identity, audit trails and data loss prevention are unseen roots. The chat interface is part of the visible surface.

### Question 10

What is the main risk of a DIY integration connecting external AI tools to Salesforce data?

- [ ] A. It can't display a user interface
- [x] **B. You must build the security and governance controls yourself, and a missing or shallow control can cause failures such as an agent sharing or deleting data it shouldn't** ✅
- [ ] C. It always uses Hosted MCP Servers
- [ ] D. It prevents any monitoring

**Answer:** B

> [!TIP]
>
> **Why:** A DIY integration can look good on the surface, but you are responsible for building the roots. Missing controls compound into unexpected failures.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | C |
| 5 | A, B, C |
| 6 | D |
| 7 | B |
| 8 | C |
| 9 | A, B, C |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Build a Secure Headless Experience](https://trailhead.salesforce.com/content/learn/modules/secure-and-trusted-headless-foundation/build-a-secure-headless-experience)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Secure and Trusted Headless Foundation**](../README.md) · [↪️ Next **2️⃣ Apply Least-Privilege Controls**](../02-apply-least-privilege-controls/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
