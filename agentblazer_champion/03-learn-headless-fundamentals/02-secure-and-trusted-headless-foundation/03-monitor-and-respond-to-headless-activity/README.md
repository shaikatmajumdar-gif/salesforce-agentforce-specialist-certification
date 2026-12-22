# Monitor and Respond to Headless Activity

> [!NOTE]
>
> Section 3 of 3 · Module [Secure and Trusted Headless Foundation](https://trailhead.salesforce.com/content/learn/modules/secure-and-trusted-headless-foundation) · original page: [Monitor and Respond to Headless Activity](https://trailhead.salesforce.com/content/learn/modules/secure-and-trusted-headless-foundation/monitor-and-respond-to-headless-activity)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains why a secure headless architecture needs both monitoring and incident response, in addition to least privilege. Least privilege reduces risk but doesn't remove it, or remove hallucinations. Monitoring shows you normal activity and flags behavior that needs attention. Incident response gives you a prepared way to contain and investigate problems. You set up both before moving use cases to production. The unit covers agent registration in the Headless Toolkit App, Salesforce monitoring offerings, monitoring a full interaction across systems, documenting your use case, and the five phases of a headless incident response plan: triage, contain, investigate, fix and recover, and learn.

---
---

[↩️ Back to **Secure and Trusted Headless Foundation**](../README.md) · [⬅️ Previous **2️⃣ Apply Least-Privilege Controls**](../02-apply-least-privilege-controls/README.md)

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

### 1. Trust Requires Visibility

- Least privilege limits what a headless agent can access and do, but it doesn't eliminate risk or hallucinations.
- Monitoring helps you understand normal activity and detect behavior that requires attention.
- Incident response gives your organization a prepared way to contain and investigate activity.
- Establish both processes before moving use cases to production.
- Tree metaphor: monitoring is the tree health check. Incident management is knowing your insurance coverage and having a tree service's phone number ready for storm damage.

### 2. Agent Registration

- The Headless Toolkit App is a central place in Salesforce to manage third-party agents.
- Registering a third-party agent begins the monitoring and evaluation process.
- It gives IT, security, and business leaders one app to answer three questions about every agent that connects to the org: Who is this agent? What is it allowed to do? What has it done?

### 3. Salesforce Monitoring Offerings

- Availability of monitoring tools depends on edition, license, settings, and retention policies.
- Event Monitoring captures operational data such as logins and API calls to track activity and troubleshoot performance. It includes Event Log Files, Real-Time Monitoring to block threats, and integrations with CRM Analytics, Splunk, and Datadog.
- Setup Audit Trail tracks configuration changes made in Setup (who changed what and when). It doesn't log individual agent data operations.
- Field History Tracking is free for all customers. It retains field history for up to 18 months, and up to 24 months via the API.
- Field Audit Trail (standalone or via Salesforce Shield) tracks more fields with custom retention policies of up to 10 years.
- Neither Field History Tracking nor Field Audit Trail records prompts or complete interaction sequences.
- The trail Secure Your Apps with Salesforce Shield covers all monitoring offerings.

### 4. Monitor the Complete Interaction

- Salesforce monitoring ends at the Salesforce service boundary.
- A headless interaction can cross several systems before it changes or retrieves a Salesforce record. Example: a rep sends a request in Microsoft Teams, a custom app sends an OAuth-authorized request, an agent selects a tool, the tool invokes a Salesforce operation, and the result returns through the external app.
- No single log source necessarily describes the entire path.
- Investigators need enough context to connect events across boundaries and external systems.

### 5. Document Your Use Case

- Before production, document which system owns each log, who can access it, how records are correlated, how long they're retained, and whether prompts or results contain regulated data.
- A baseline of normal activity helps teams spot potential misuse, configuration issues, or compromised access.
- Consider all operations, including external applications and provider logs.
- Gather information about: the third-party application or user surface; customer-managed middleware or an API gateway; the agent runtime and tool router; the external model provider; and customer-managed application logs and traces.

### 6. Prepare in Advance: Incident Response Phases

- Create a response plan for each production headless capability and add it to your organization's incident-response process.
- Triage: work out whether it's normal activity, a setting error, or a security issue. Gather key facts such as when it started, which application is involved, and what data might be affected. Don't wait for perfect information if sensitive data is at risk.
- Contain: take the most direct action to stop the risk immediately, such as disabling a tool, removing access, or turning off a user account. Record who approved the action and what was disabled.
- Investigate: gather facts and save key evidence right away, before logs are deleted. Build a simple timeline and share sensitive findings only with the right people.
- Fix and Recover: fix the issue before restoring service. This can mean correcting overbroad permissions or application policies, correcting affected records through an approved process, and retesting. Restore gradually, starting with the smallest validated capability, monitoring closely, and expanding only when controls are verified.
- Learn: document what happened without assigning blame. Identify the control that should have prevented, detected, or limited the incident. Track each corrective action to an owner and a completion date.
- An incident is closed when the agreed improvements are verified, not when service returns.

### 7. Trust Your Foundation

- Tree metaphor: roots are identity, permissions, and role-based access controls. The trunk is the Einstein Trust Layer, which mediates every request. The canopy is the user-facing surface, where 'open access, not open bypass' means every surface honors the same protection.
- Admin builders apply guardrails such as least privilege, and reserve human approvals for high-impact tasks.
- Least privilege plus continuous monitoring plus a prepared incident response plan gives visibility and operational control across Salesforce and external systems.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Headless Toolkit App | A central Salesforce app for managing third-party agents. It answers who an agent is, what it's allowed to do, and what it has done. |
| Event Monitoring | Captures operational data such as logins and API calls. Includes Event Log Files, Real-Time Monitoring, and integrations with CRM Analytics, Splunk, and Datadog. |
| Setup Audit Trail | Tracks configuration changes made in Setup. It doesn't log individual agent data operations. |
| Field History Tracking | Free feature that retains field history for up to 18 months (24 months via the API). |
| Field Audit Trail | Tracks more fields with custom retention of up to 10 years, available standalone or via Salesforce Shield. |
| Service boundary | The point where Salesforce monitoring ends. Activity in external apps, middleware, and model providers needs its own logs. |
| Triage | The first incident phase: determine whether activity is normal, a setting error, or a security issue. |
| Containment | Taking the most direct action to stop the risk immediately, such as disabling a tool or removing access. |
| Baseline | The documented picture of normal activity, used to spot misuse, misconfiguration, or compromised access. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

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

## 📝 Quiz

### Question 1

A team confirms that an integration credential might be compromised and unauthorized activity is continuing. What should the team do first?

- [ ] A. Wait until every affected record is identified before taking action.
- [ ] B. Delete all logs so the credential can't be discovered in them.
- [x] **C. Follow the response plan to contain the affected access path and preserve evidence.** ✅
- [ ] D. Increase the integration user’s permissions so requests stop failing.

**Answer:** C

> [!TIP]
>
> **Why:** When risk is ongoing, follow the response plan to contain the access path and preserve evidence. Waiting for perfect information is discouraged when sensitive data is at risk. Deleting logs destroys evidence. Increasing permissions violates least privilege.

### Question 2

Why is Salesforce monitoring alone insufficient to investigate an issue that occurs during a headless AI interaction?

- [x] **A. Salesforce monitoring ends at the Salesforce service boundary and doesn’t extend to third-party apps or external AI providers.** ✅
- [ ] B. Event monitoring tracks setup configuration changes, but it can’t log API operations or user logins.
- [ ] C. Real-time event monitoring is available for internal and external apps that connect to Salesforce, but is disabled by headless interactions.
- [ ] D. Headless calls bypass Salesforce logging mechanisms entirely to reduce integration latency.

**Answer:** A

> [!TIP]
>
> **Why:** Salesforce monitoring stops at the service boundary, while the interaction can cross external apps, middleware, and model providers. Event Monitoring does capture logins and API calls, and headless calls don't bypass logging.

### Question 3

Which three questions does the Headless Toolkit App help answer about every agent that connects to your org?

- [x] **A. Who is this agent? What is it allowed to do? What has it done?** ✅
- [ ] B. Who built this agent? How much does it cost? Which model does it use?
- [ ] C. When was it created? Where is it hosted? Why was it approved?
- [ ] D. Who is this agent? What is its latency? How many tokens did it use?

**Answer:** A

> [!TIP]
>
> **Why:** The Headless Toolkit App covers identity, permitted actions, and activity history.

### Question 4

Which tool tracks configuration changes made in Setup but does not log individual agent data operations?

- [x] **A. Setup Audit Trail** ✅
- [ ] B. Event Log Files
- [ ] C. Field Audit Trail
- [ ] D. Real-Time Monitoring

**Answer:** A

> [!TIP]
>
> **Why:** Setup Audit Trail shows who changed Setup settings and when. It doesn't log individual agent data operations.

### Question 5

Which statements about Field History Tracking and Field Audit Trail are true? (Select all that apply.)

- [x] **A. Field History Tracking is free for all customers.** ✅
- [x] **B. Field Audit Trail can retain data for up to 10 years with custom retention policies.** ✅
- [ ] C. Both record prompts and complete interaction sequences.
- [x] **D. Field History Tracking retains data for up to 18 months, or 24 months via the API.** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Field History Tracking is free with 18 months (24 via API) retention. Field Audit Trail extends retention to up to 10 years. Neither records prompts or complete interaction sequences.

### Question 6

Which item should be documented before moving a headless use case to production?

- [x] **A. Which system owns each log, who can access it, how records are correlated, retention, and whether prompts or results contain regulated data** ✅
- [ ] B. Only the name of the external model provider
- [ ] C. Only the Salesforce profiles assigned to the integration user
- [ ] D. The marketing plan for the new agent

**Answer:** A

> [!TIP]
>
> **Why:** Documenting log ownership, access, correlation, retention, and regulated data lets teams investigate across system boundaries.

### Question 7

What is the correct order of the five headless incident response phases?

- [x] **A. Triage, Contain, Investigate, Fix and Recover, Learn** ✅
- [ ] B. Contain, Triage, Learn, Investigate, Fix and Recover
- [ ] C. Investigate, Triage, Contain, Learn, Fix and Recover
- [ ] D. Triage, Investigate, Learn, Contain, Fix and Recover

**Answer:** A

> [!TIP]
>
> **Why:** The phases are Triage, Contain, Investigate, Fix and Recover, then Learn.

### Question 8

How should service be restored after a headless incident?

- [ ] A. Restore everything at once to minimize downtime.
- [x] **B. Fix the issue first, then restore gradually, starting with the smallest validated capability and monitoring closely.** ✅
- [ ] C. Restore service first, then fix the issue in the background.
- [ ] D. Keep the capability off permanently.

**Answer:** B

> [!TIP]
>
> **Why:** Fix before restoring. Begin with the smallest validated capability, monitor closely, and expand only when controls are verified.

### Question 9

When is a headless incident considered fully closed?

- [ ] A. When service is restored
- [x] **B. When the agreed improvements are verified** ✅
- [ ] C. When the responsible person is identified
- [ ] D. When logs are deleted

**Answer:** B

> [!TIP]
>
> **Why:** The Learn phase says an incident closes when the agreed improvements are verified, not when service returns. The review also avoids assigning blame.

### Question 10

During the Investigate phase, what should the team do?

- [x] **A. Save key evidence right away before logs are deleted and build a simple timeline.** ✅
- [ ] B. Wait for the logs to expire so sensitive data is removed.
- [ ] C. Share all findings broadly with every employee.
- [ ] D. Skip evidence collection once access is removed.

**Answer:** A

> [!TIP]
>
> **Why:** Investigation means gathering facts, preserving evidence before logs are deleted, building a timeline, and sharing sensitive findings only with the right team members.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | A |
| 3 | A |
| 4 | A |
| 5 | A, B, D |
| 6 | A |
| 7 | A |
| 8 | B |
| 9 | B |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Monitor and Respond to Headless Activity](https://trailhead.salesforce.com/content/learn/modules/secure-and-trusted-headless-foundation/monitor-and-respond-to-headless-activity)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Secure and Trusted Headless Foundation**](../README.md) · [⬅️ Previous **2️⃣ Apply Least-Privilege Controls**](../02-apply-least-privilege-controls/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
