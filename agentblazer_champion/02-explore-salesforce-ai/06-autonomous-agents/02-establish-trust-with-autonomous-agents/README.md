# Establish Trust with Autonomous Agents

> [!NOTE]
>
> Section 2 of 3 · Module [Autonomous Agents](https://trailhead.salesforce.com/content/learn/modules/autonomous-agents) · original page: [Establish Trust with Autonomous Agents](https://trailhead.salesforce.com/content/learn/modules/autonomous-agents/establish-trust-with-autonomous-agents)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains why safety and trust matter when you use autonomous agents in your business, and introduces seven guardrails that keep agents safe and trusted. It uses a healthcare example: an agent that schedules appointments or follows up on prescriptions must protect personal health information (PHI), comply with HIPAA, check symptoms against up-to-date medical guidelines, and say clearly that it is not a replacement for a doctor. The seven guardrails are: define clear boundaries, implement robust security measures, monitor and audit, integrate human oversight, ensure transparency, test thoroughly, and continuously learn and improve (in a controlled way).

---
---

[↩️ Back to **Autonomous Agents**](../README.md) · [⬅️ Previous **1️⃣ Get to Know Autonomous Agents**](../01-get-to-know-autonomous-agents/README.md) · [↪️ Next **3️⃣ Transform Your Business with Autonomous Agents**](../03-transform-your-business-with-autonomous-agents/README.md)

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

### 1. Why safety is the number one priority

- Autonomous agents bring great benefits, but they must operate safely and keep customer trust.
- Healthcare is the example: demand for medical services and patient support is rising, and timely support improves patient outcomes and satisfaction.
- An agent that schedules appointments or follows up on prescriptions must keep personal health information (PHI) confidential and comply with HIPAA.
- If an agent recommends that a patient see a doctor based on symptoms, it must cross-check against up-to-date medical guidelines to assess severity and urgency accurately.
- The agent must clearly communicate its limitations. Patients need to understand that it is not a replacement for a doctor's consultation.
- Trust and safety ensure the agent provides accurate, secure and reliable assistance. The guardrails apply in any industry.

### 2. Seven guardrails: boundaries, security, monitoring

- Define clear boundaries: set what agents can and can't do. For example, limit financial transactions above a certain amount, or block access to sensitive personal information without explicit permission. This prevents misuse and keeps agents within safe and ethical limits.
- Implement robust security measures: use encryption, secure data storage, access controls and regular security audits. Comply with data protection regulations such as GDPR or CCPA to maintain customer trust and avoid legal issues.
- Monitor and audit: regularly monitor agent performance and audit agent actions. This catches errors or inappropriate behavior early, lets you make adjustments, and lets you gather user feedback to keep improving.

### 3. Seven guardrails: oversight, transparency, testing, learning

- Integrate human oversight: agents handle many tasks independently, but complex or sensitive interactions need humans. Create clear guidelines for when and how human representatives step in. This is a safety net.
- Ensure transparency: tell customers how your organization uses autonomous agents. Tell them when they are interacting with an agent, and offer the option to speak with a human. This builds trust and supports compliance with bot disclosure regulations.
- Test thoroughly: before deployment, test with a variety of scenarios and edge cases so agents handle unexpected situations gracefully. Testing catches bugs and confirms the agents perform as expected.
- Continuous learning and improvement: agents should keep learning, but the learning must be controlled and monitored so they don't develop harmful behaviors. Use reinforcement learning with clear positive and negative feedback to guide their development.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Autonomous agent | An AI agent that handles tasks independently, such as scheduling appointments or following up on prescriptions, and so needs safety guardrails. |
| Guardrail | A precaution or control that keeps an autonomous agent safe, trusted and within defined limits. |
| PHI | Personal health information, which a healthcare agent must keep confidential. |
| HIPAA | The healthcare regulation that an agent handling patient data must comply with. |
| GDPR / CCPA | Data protection regulations that agents handling customer data should comply with. |
| Human oversight | Having human representatives step in on complex or sensitive interactions, following clear guidelines. |
| Transparency | Telling customers how and when autonomous agents are used, and offering a human option. |
| Reinforcement learning | Learning guided by clear positive and negative feedback, used to steer an agent's development in a controlled way. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain why safety and trust matter, using the healthcare example (PHI, HIPAA, medical guidelines, stated limitations).
- [ ] I can list all seven guardrails: clear boundaries, robust security, monitor and audit, human oversight, transparency, thorough testing, continuous learning and improvement.
- [ ] I can give an example of a clear boundary, such as a financial transaction limit.
- [ ] I know that security covers encryption, secure storage, access controls, audits, and GDPR/CCPA compliance.
- [ ] I know transparency means disclosing agent use and offering a human option.
- [ ] I know learning must be controlled and monitored, using reinforcement learning with positive and negative feedback.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which of the following is an important guardrail to consider when building and integrating autonomous agents?

- [ ] A. After successfully testing your agent, keep it from evolving any further.
- [x] **B. Provide human oversight for more complex or sensitive interactions.** ✅
- [ ] C. Limit your agent's ability to communicate directly with customers.
- [ ] D. Never allow your agent to handle financial transactions.

**Answer:** B

> [!TIP]
>
> **Why:** Human oversight for complex or sensitive interactions is one of the seven guardrails. Agents should keep learning in a controlled, monitored way, so freezing them is wrong. The unit does not say to limit customer communication. It suggests limiting financial transactions above a certain amount, not banning them.

### Question 2

When you deploy an autonomous agent to interact with customers, it’s important to be transparent about what?

- [x] **A. How and when customers are interacting with an autonomous agent** ✅
- [ ] B. The agent’s name
- [ ] C. The large language model the agent uses
- [ ] D. The agent’s testing mechanism

**Answer:** A

> [!TIP]
>
> **Why:** Transparency means telling customers how your organization uses agents and when they are talking to one, and offering a human option. The other options are not named in the unit.

### Question 3

Why must a healthcare scheduling agent clearly communicate its limitations?

- [x] **A. So patients understand it is not a replacement for a doctor's consultation** ✅
- [ ] B. So it can avoid HIPAA compliance
- [ ] C. So it can skip cross-checking medical guidelines
- [ ] D. So it can store PHI without access controls

**Answer:** A

> [!TIP]
>
> **Why:** The unit says the agent must make clear that it isn't a replacement for a doctor. It must still comply with HIPAA, check medical guidelines and protect PHI.

### Question 4

Which measures belong to the 'robust security measures' guardrail? Select all that apply.

- [x] **A. Encryption** ✅
- [x] **B. Access controls** ✅
- [x] **C. Regular security audits** ✅
- [ ] D. Allowing unrestricted access to personal data

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Encryption, secure storage, access controls and regular security audits protect customer data. Unrestricted access to personal data goes against the boundaries and security guardrails.

### Question 5

What is the purpose of the 'monitor and audit' guardrail?

- [x] **A. To catch errors or inappropriate behavior early and make adjustments** ✅
- [ ] B. To replace all testing before deployment
- [ ] C. To stop the agent from ever learning
- [ ] D. To hide agent actions from customers

**Answer:** A

> [!TIP]
>
> **Why:** Regular monitoring and auditing find problems early, allow adjustments, and gather user feedback for continuous improvement. It does not replace testing, stop learning, or hide anything.

### Question 6

Which is an example of defining clear boundaries?

- [x] **A. Limiting an agent's ability to make financial transactions above a certain amount** ✅
- [ ] B. Encrypting stored customer data
- [ ] C. Running the agent through edge-case scenarios
- [ ] D. Giving customers the option to talk to a human

**Answer:** A

> [!TIP]
>
> **Why:** Boundaries set what an agent can and can't do, such as transaction limits or no access to sensitive personal information without explicit permission. The other options are security, testing and transparency.

### Question 7

How should testing be done before deploying an autonomous agent?

- [x] **A. With a variety of scenarios and edge cases** ✅
- [ ] B. With only the most common happy-path scenario
- [ ] C. Only after the agent is live
- [ ] D. Testing is unnecessary if the agent uses encryption

**Answer:** A

> [!TIP]
>
> **Why:** Thorough testing uses varied scenarios and edge cases so the agent handles unexpected situations gracefully and bugs are caught before deployment.

### Question 8

What does the unit say about continuous learning for autonomous agents?

- [x] **A. It should be controlled and monitored, using reinforcement learning with clear positive and negative feedback** ✅
- [ ] B. It should be unrestricted so agents improve fastest
- [ ] C. It should be disabled once the agent passes testing
- [ ] D. It should rely only on customers' PHI

**Answer:** A

> [!TIP]
>
> **Why:** Agents should keep improving, but under control and monitoring so they don't develop harmful behaviors. Reinforcement learning with clear positive and negative feedback guides them.

### Question 9

Which regulations does the unit name for data protection, and which for healthcare?

- [x] **A. GDPR and CCPA for data protection; HIPAA for healthcare** ✅
- [ ] B. HIPAA for data protection; GDPR for healthcare
- [ ] C. Only CCPA applies to both
- [ ] D. None are mentioned

**Answer:** A

> [!TIP]
>
> **Why:** The unit names GDPR and CCPA as data protection regulations and HIPAA for protecting PHI in healthcare.

### Question 10

A customer is talking to an autonomous agent. Which transparency practices apply? Select all that apply.

- [x] **A. Inform them they are interacting with an agent** ✅
- [x] **B. Provide an option to speak with a human representative** ✅
- [ ] C. Hide the agent's use to avoid discomfort
- [x] **D. Support compliance with bot disclosure regulations** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Transparency means disclosing agent use and offering a human option. It builds trust and supports compliance with bot disclosure rules. Hiding the use of an agent contradicts this.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | A |
| 4 | A, B, C |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | A |
| 9 | A |
| 10 | A, B, D |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Establish Trust with Autonomous Agents](https://trailhead.salesforce.com/content/learn/modules/autonomous-agents/establish-trust-with-autonomous-agents)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Autonomous Agents**](../README.md) · [⬅️ Previous **1️⃣ Get to Know Autonomous Agents**](../01-get-to-know-autonomous-agents/README.md) · [↪️ Next **3️⃣ Transform Your Business with Autonomous Agents**](../03-transform-your-business-with-autonomous-agents/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
