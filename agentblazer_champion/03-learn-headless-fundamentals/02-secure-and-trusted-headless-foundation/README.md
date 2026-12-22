# Secure and Trusted Headless Foundation

> [!NOTE]
>
> Study guide for the Trailhead module [Secure and Trusted Headless Foundation](https://trailhead.salesforce.com/content/learn/modules/secure-and-trusted-headless-foundation) · 3 sections · 31 quiz questions · ~25 mins · +300 Points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Learn Headless Fundamentals**](../README.md) · [⬅️ Previous **1️⃣ Introduction to AIforce**](../01-introduction-to-aiforce/README.md) · [↪️ Next **3️⃣ Actionable Headless Use Cases**](../03-actionable-headless-use-cases/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Build a Secure Headless Experience](01-build-a-secure-headless-experience/README.md) · 10 questions
   - This unit introduces security and governance for headless Salesforce experiences, where users, apps and agents reach Salesforce data and processes outside the traditional Salesforce UI. It explains your role (everyone can be a builder, so everyone asks the right questions, sets up governance and monitoring, and responds to issues). It also covers the four-step approach to governance and monitoring and the "tree" model of visible and unseen security layers. Finally, it covers the first principle, "open access, not open bypass", and the three tools that control what agents can reach through Salesforce Hosted MCP Servers. The unit takes about 10 minutes.
2. [2️⃣ Apply Least-Privilege Controls](02-apply-least-privilege-controls/README.md) · 11 questions
   - This unit covers the principle of least privilege for headless Salesforce experiences, where agents and applications reach Salesforce without the standard UI. A headless surface doesn't bypass Salesforce security, and that protection is strongest when each person, application and agent gets only the access its task needs. You learn how to decide who the user is (identity), how sensitive the data is and which actions are allowed (sensitivity and access), how to match oversight to impact (progressive authority), and how to test that unauthorized requests fail, including what happens to data once it leaves Salesforce.
3. [3️⃣ Monitor and Respond to Headless Activity](03-monitor-and-respond-to-headless-activity/README.md) · 10 questions
   - This unit explains why a secure headless architecture needs both monitoring and incident response, in addition to least privilege. Least privilege reduces risk but doesn't remove it, or remove hallucinations. Monitoring shows you normal activity and flags behavior that needs attention. Incident response gives you a prepared way to contain and investigate problems. You set up both before moving use cases to production. The unit covers agent registration in the Headless Toolkit App, Salesforce monitoring offerings, monitoring a full interaction across systems, documenting your use case, and the five phases of a headless incident response plan: triage, contain, investigate, fix and recover, and learn.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Build a Secure Headless Experience

- [ ] I can explain why headless access needs governance and what the shifted builder role means.
- [ ] I can list the four governance steps: know the task, limit access, monitor, stop issues.
- [ ] I can map the tree analogy: visible surface, Trust Layer trunk and underground foundation roots.
- [ ] I can name at least six unseen foundation elements, such as FLS, RBAC, audit trails and DLP.
- [ ] I can state "open access, not open bypass" and explain it.
- [ ] I know Hosted MCP Servers are disabled by default and must be enabled by an admin.
- [ ] I can name the three access-control tools: read-only servers, named queries and custom Apex actions with `@InvocableMethod`.
- [ ] I can explain the risk of DIY integrations.

### Apply Least-Privilege Controls

- [ ] I can define the principle of least privilege.
- [ ] I can contrast user-context and integration-user designs.
- [ ] I can classify data as low, medium or high impact and decide which actions to allow.
- [ ] I can list the guidelines: read-only first, minimal fields, targeted queries, targeted actions, write access later.
- [ ] I can describe the controls every write action needs.
- [ ] I can match low, moderate and high impact to governance (narrow action, confirmation, human approval).
- [ ] I know irreversible or highly sensitive actions stay unavailable to the agent without strong controls.
- [ ] I know to test with the real end-user identity in a sandbox and to enforce security in custom Apex.
- [ ] I know Salesforce permissions don't govern third-party use of exported data, so I must review vendor policies.

### Monitor and Respond to Headless Activity

- [ ] Explain why least privilege alone isn't enough and why monitoring and incident response are both needed.
- [ ] State the three questions the Headless Toolkit App answers.
- [ ] Compare Event Monitoring, Setup Audit Trail, Field History Tracking, and Field Audit Trail.
- [ ] Explain why Salesforce monitoring ends at the service boundary.
- [ ] List what to document before production: log owners, access, correlation, retention, regulated data.
- [ ] List the external components to gather logs from.
- [ ] Recite the five incident phases in order and the key action of each.
- [ ] Describe gradual recovery and the criteria for closing an incident.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Secure and Trusted Headless Foundation](https://trailhead.salesforce.com/content/learn/modules/secure-and-trusted-headless-foundation)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Learn Headless Fundamentals**](../README.md) · [⬅️ Previous **1️⃣ Introduction to AIforce**](../01-introduction-to-aiforce/README.md) · [↪️ Next **3️⃣ Actionable Headless Use Cases**](../03-actionable-headless-use-cases/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
