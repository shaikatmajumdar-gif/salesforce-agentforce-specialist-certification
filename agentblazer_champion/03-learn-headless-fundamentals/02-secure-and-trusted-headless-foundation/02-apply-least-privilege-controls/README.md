# Apply Least-Privilege Controls

> [!NOTE]
>
> Section 2 of 3 · Module [Secure and Trusted Headless Foundation](https://trailhead.salesforce.com/content/learn/modules/secure-and-trusted-headless-foundation) · original page: [Apply Least-Privilege Controls](https://trailhead.salesforce.com/content/learn/modules/secure-and-trusted-headless-foundation/apply-least-privilege-controls)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers the principle of least privilege for headless Salesforce experiences, where agents and applications reach Salesforce without the standard UI. A headless surface doesn't bypass Salesforce security, and that protection is strongest when each person, application and agent gets only the access its task needs. You learn how to decide who the user is (identity), how sensitive the data is and which actions are allowed (sensitivity and access), how to match oversight to impact (progressive authority), and how to test that unauthorized requests fail, including what happens to data once it leaves Salesforce.

---
---

[↩️ Back to **Secure and Trusted Headless Foundation**](../README.md) · [⬅️ Previous **1️⃣ Build a Secure Headless Experience**](../01-build-a-secure-headless-experience/README.md) · [↪️ Next **3️⃣ Monitor and Respond to Headless Activity**](../03-monitor-and-respond-to-headless-activity/README.md)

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

### 1. Principle of least privilege

- Least privilege gives each person, application and agent only the access needed for its task, and no more.
- A safe design starts with the question: What is the minimum useful permission or access this user needs?
- The unit compares reviewing access to pruning a tree: it makes the headless architecture stronger.

### 2. Identity: determine the who

- Ask who the end user is: a person or another system.
- In the 2001: A Space Odyssey example, HAL restricts actions and access based on Dave's identity (I'm sorry, Dave, I'm afraid I can't do that).
- User-context design preserves and honors the end user's own Salesforce access. Two service reps asking an internal agent the same question can get different results because their record access differs.
- Integration-user design uses the permissions assigned to a dedicated account. For example, when one internal agent must communicate with another agent, an integration user permission set can limit what one agent can do over the other.

### 3. Sensitivity and access

- Classify data by impact level: low (green), medium (yellow) and high (red).
- Decide which actions each user can complete: view, create or delete.
- Expose only the capabilities the use case requires, not full access. Example: a bank exposes a read-only operation for its service agent that returns only case status and priority. Excluding payment fields from the approved capability enforces least privilege at the API layer, so the agent can't access sensitive data even if it receives malicious instructions.
- Start with read-only access when the use case doesn't require changes.
- Return only the objects, fields and records required for the task.
- Use targeted, specific queries rather than broad or open-ended requests.
- Choose a clear, targeted action rather than broad editing permissions.
- Add write access only after the read-only design is tested and approved.

### 4. Oversight and guardrails

- Use data sensitivity, identity and access to determine governance controls, then build meaningful friction into consequential actions.
- Every write action must define the authorized requester, the specific records and fields that can change, and valid input values.
- The design must also specify the business conditions, whether confirmation or approval is required, how to prevent duplicate requests, and how to log, monitor and reverse the action when possible.
- Progressive authority: match the level of friction to the potential impact of the action.
- Low impact: permit a narrow, reversible action with validated inputs (for example, a read-only account balance check).
- Moderate impact: show the proposed change and require user confirmation (for example, the assistant suggests a resolution for a disputed charge, but a human representative reviews and approves).
- High impact: route through a human approval or established business process (for example, a significant credit limit increase triggers a formal approval flow with supervisor authorization).
- For irreversible or highly sensitive actions, keep the action unavailable to the agent unless an approved design includes strong authorization, independent verification and recovery controls.

### 5. Test and iterate

- Testing least privilege means confirming that unauthorized requests properly fail.
- Run tests in a test or sandbox environment using representative user permissions, and document the results so you can retest.
- Always test with the actual end user's identity, not your admin account.
- Make sure custom Apex explicitly enforces security controls (or request help).
- Salesforce permissions govern data only inside the system; they don't control how external third-party tools use data after it leaves.
- Assess the full data lifecycle, including external models and vendors (such as ChatGPT): send only the minimum necessary data and understand the vendor's policies.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Principle of least privilege | Giving each person, application and agent only the access needed for its task, and no more. |
| User-context design | A design that preserves and honors the end user's own Salesforce access, so results vary by the user's record access. |
| Integration-user design | A design that uses the permissions assigned to a dedicated account, for example for agent-to-agent communication. |
| Progressive authority | Matching the level of friction and oversight to the potential impact of an action. |
| Data impact levels | Classification of data as low-impact (green), medium-impact (yellow) or high-impact (red). |
| Read-only operation | A capability that returns data without changing it; the recommended starting point when the use case doesn't require changes. |
| Meaningful friction | Confirmation, approval or other controls added to consequential actions in proportion to their impact. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can define the principle of least privilege.
- [ ] I can contrast user-context and integration-user designs.
- [ ] I can classify data as low, medium or high impact and decide which actions to allow.
- [ ] I can list the guidelines: read-only first, minimal fields, targeted queries, targeted actions, write access later.
- [ ] I can describe the controls every write action needs.
- [ ] I can match low, moderate and high impact to governance (narrow action, confirmation, human approval).
- [ ] I know irreversible or highly sensitive actions stay unavailable to the agent without strong controls.
- [ ] I know to test with the real end-user identity in a sandbox and to enforce security in custom Apex.
- [ ] I know Salesforce permissions don't govern third-party use of exported data, so I must review vendor policies.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

A bank creates a case assistant agent to help customers manage their account. The admin wants to follow the principle of least privilege. Which design best follows least privilege?

- [ ] A. Give the assistant a System Administrator integration user so future features don't require permission changes.
- [ ] B. Expose a general query and update tool, but tell the agent in its prompt not to use payment fields.
- [x] **C. Use an approved identity and expose a read-only operation that returns only the required case fields and respects record access.** ✅
- [ ] D. Export all case data to the external application and filter the response in the user interface.

**Answer:** C

> [!TIP]
>
> **Why:** Least privilege means an approved identity, read-only access, only the needed fields and respect for record access. A System Administrator user is far too broad. A prompt instruction is not an enforced control, and a general query/update tool is broad. Exporting all data and filtering in the UI exposes data that was never needed.

### Question 2

Salesforce returns an authorized case summary to a third-party AI application. Which statement is correct?

- [x] **A. The customer must also review the third party’s retention, logging, access, and model policies.** ✅
- [ ] B. Salesforce field-level security controls every later copy stored by the third party.
- [ ] C. OAuth prevents the third party from caching an authorized response.
- [ ] D. Headless responses never leave the Salesforce trust boundary.

**Answer:** A

> [!TIP]
>
> **Why:** Salesforce permissions govern data only within the system. Once data goes to an external vendor, you must assess the vendor's policies. The other options wrongly claim that Salesforce controls or the trust boundary still apply after the hand-off.

### Question 3

Which question should a least-privilege design start with?

- [ ] A. What is the most powerful permission set available?
- [x] **B. What is the minimum useful permission or access this user needs?** ✅
- [ ] C. How can we avoid future permission changes?
- [ ] D. Which users are administrators?

**Answer:** B

> [!TIP]
>
> **Why:** The unit says a safe design starts by asking what minimum useful access the user needs.

### Question 4

Two service reps ask the same internal agent the same question and get different results because their record access differs. Which design is this?

- [ ] A. Integration-user design
- [x] **B. User-context design** ✅
- [ ] C. Admin-context design
- [ ] D. Open-access design

**Answer:** B

> [!TIP]
>
> **Why:** User-context design honors the end user's own Salesforce access, so results differ by user. An integration-user design uses a dedicated account's permissions.

### Question 5

When is an integration-user design with a permission set appropriate, according to the unit?

- [x] **A. When one internal agent must communicate with another agent and you want to limit what it can do** ✅
- [ ] B. When you want every human user to see all records
- [ ] C. When you want to bypass sharing rules for convenience
- [ ] D. When testing as an admin

**Answer:** A

> [!TIP]
>
> **Why:** The unit gives agent-to-agent communication as the example where an integration user permission set limits what one agent can do over another.

### Question 6

Which are recommended guidelines for determining access and actions? (Select all that apply.)

- [x] **A. Start with read-only access when changes aren't required.** ✅
- [x] **B. Return only the objects, fields and records required.** ✅
- [ ] C. Use broad, open-ended queries so the agent is flexible.
- [x] **D. Add write access only after the read-only design is tested and approved.** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Read-only first, minimal data and delayed write access are recommended. Broad, open-ended queries go against the guidance to use targeted, specific queries.

### Question 7

A customer asks to significantly increase their credit limit through an assistant. Which governance fits under progressive authority?

- [ ] A. Let the agent do it automatically with validated inputs.
- [ ] B. Show the change and ask the user to confirm.
- [x] **C. Route through a human approval or established business process, such as supervisor authorization.** ✅
- [ ] D. Block logging so it is faster.

**Answer:** C

> [!TIP]
>
> **Why:** A credit limit increase is high impact, so it needs a formal approval flow. Automatic action fits low impact, and confirmation alone fits moderate impact.

### Question 8

Which is a moderate-impact scenario with the matching governance?

- [ ] A. Checking an account balance: no extra controls beyond read-only access
- [x] **B. Disputing an unknown card charge: the assistant suggests a resolution and a human representative approves the final action** ✅
- [ ] C. Increasing a credit limit: supervisor approval flow
- [ ] D. Deleting all records: allow the agent to do it

**Answer:** B

> [!TIP]
>
> **Why:** Moderate-impact actions show the proposed change and require confirmation or review by a human. The balance check is low impact and the credit limit increase is high impact.

### Question 9

What should a write action definition include? (Select all that apply.)

- [x] **A. The authorized requester** ✅
- [x] **B. The specific records and fields that can change and valid input values** ✅
- [x] **C. How to prevent duplicate requests and how to log, monitor and reverse the action** ✅
- [ ] D. Unlimited access to all fields for flexibility

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Write actions must define the requester, scope, inputs, business conditions, confirmation or approval, duplicate prevention, and logging, monitoring and reversal. Unlimited field access contradicts least privilege.

### Question 10

How should least-privilege access be tested?

- [ ] A. With your admin account in production
- [x] **B. In a sandbox or test environment using the actual end user's identity or representative permissions, confirming unauthorized requests fail** ✅
- [ ] C. Only by reading the permission set configuration
- [ ] D. Only after launch

**Answer:** B

> [!TIP]
>
> **Why:** Testing means confirming unauthorized requests fail, using representative end-user permissions rather than admin, in a test or sandbox environment, with documented results.

### Question 11

For irreversible or highly sensitive actions, what is the best default?

- [ ] A. Make the action available to the agent with a prompt warning
- [x] **B. Keep the action unavailable to the agent unless an approved design has strong authorization, independent verification and recovery controls** ✅
- [ ] C. Allow it only on weekends
- [ ] D. Give the agent an admin user

**Answer:** B

> [!TIP]
>
> **Why:** The unit says such actions should stay unavailable to the agent unless an approved design includes strong authorization, independent verification and recovery controls.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | A |
| 3 | B |
| 4 | B |
| 5 | A |
| 6 | A, B, D |
| 7 | C |
| 8 | B |
| 9 | A, B, C |
| 10 | B |
| 11 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Apply Least-Privilege Controls](https://trailhead.salesforce.com/content/learn/modules/secure-and-trusted-headless-foundation/apply-least-privilege-controls)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Secure and Trusted Headless Foundation**](../README.md) · [⬅️ Previous **1️⃣ Build a Secure Headless Experience**](../01-build-a-secure-headless-experience/README.md) · [↪️ Next **3️⃣ Monitor and Respond to Headless Activity**](../03-monitor-and-respond-to-headless-activity/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
