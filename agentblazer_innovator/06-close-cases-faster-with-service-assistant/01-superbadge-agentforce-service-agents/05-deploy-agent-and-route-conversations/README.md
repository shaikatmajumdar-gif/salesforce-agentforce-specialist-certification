# Deploy Agent and Route Conversations

> [!NOTE]
>
> Section 5 of 5 · Superbadge [Superbadge: Agentforce Service Agents](https://trailhead.salesforce.com/content/learn/superbadges/superbadge-agentforce-service-agents) · original page: [Deploy Agent and Route Conversations](https://trailhead.salesforce.com/content/learn/superbadges/superbadge-agentforce-service-agents/deploy-agent-and-route-conversations)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is the final stage of the Agentforce Service Agents superbadge for Coral Cloud Resorts. The goal is to make the service agent Luna available to guests on the website. You confirm Luna is activated in Agentforce Studio. Then you update the existing inbound Omni-Channel flow, `Route to ESA`, so conversations from the coral-cloud site go to Luna, and you activate the flow. The unit also covers best practices: an escalation flow with a guest message before routing, and publishing the site and the embedded service before testing. This is a hands-on challenge worth 500 points, and the org is checked for the latest activated flow configuration.

---
---

[↩️ Back to **Superbadge: Agentforce Service Agents**](../README.md) · [⬅️ Previous **4️⃣ Create the Booking Management Subagent**](../04-create-the-booking-management-subagent/README.md)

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

### 1. Scenario and goal

- Coral Cloud Resorts needs its new agent, Luna, to talk with guests through the website.
- Deployment typically includes adding the Messaging service channel to the Experience Cloud site, making sure the necessary flows are set up, and activating all required components.
- In this challenge you update the existing inbound Omni-Channel flow so guest conversations on the website are routed to Luna.

### 2. Configure the inbound Omni-Channel flow (graded)

- First confirm that Luna is activated in Agentforce Studio.
- Update the existing inbound Omni-Channel flow named `Route to ESA`. Do not build a new one.
- Configure it so conversations from the coral-cloud site are routed to the service agent named Luna.
- Activate the updated `Route to ESA` flow before you click Check the Challenge. Validation uses the latest activated configuration, so an unsaved or inactive version will fail.

### 3. Additional best practices (not checked)

- You may create another flow to escalate complex queries and transfer conversations to a service representative. The challenge does not check this.
- An example is an outbound Omni-Channel flow, `ESA - Route to Queue`, that routes escalations to a Messaging queue.
- Best practice: include an escalation message to the guest before the routing occurs.
- Before you add the Embedded Messaging component to the coral-cloud Experience Cloud site, publish the site and the `ESA Web Deployment` embedded service. This isn't checked, but it is critical before you test the agent on the site.

### 4. What the superbadge covered overall

- You configured agent Luna in Agentforce Builder and created personalized FAQ responses with prompt templates.
- You developed a Booking Management subagent to handle separate booking tasks accurately and efficiently.
- You configured routing and escalation flows so guests get seamless service from Luna.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Luna | The Agentforce Service agent for Coral Cloud Resorts that interacts with guests on the website. |
| `Route to ESA` | The existing inbound Omni-Channel flow you update so coral-cloud site conversations go to Luna. |
| `ESA - Route to Queue` | An example outbound Omni-Channel flow that routes escalated conversations to a Messaging queue. |
| Omni-Channel flow | A flow that routes incoming messaging conversations to a destination such as an agent or queue. |
| `ESA Web Deployment` | The embedded service deployment that must be published before you add the Embedded Messaging component to the site. |
| Embedded Messaging component | The component added to the coral-cloud Experience Cloud site so guests can chat with the agent. |
| Agentforce Studio | The place where you confirm that Luna is activated. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Confirm Luna is activated in Agentforce Studio.
- [ ] Update the existing `Route to ESA` flow rather than creating a new one.
- [ ] Route conversations from the coral-cloud site to the agent named Luna.
- [ ] Activate the updated flow before checking the challenge.
- [ ] Remember that escalation flows such as `ESA - Route to Queue` are optional and not checked.
- [ ] Include an escalation message to the guest before routing to a representative.
- [ ] Publish the site and the `ESA Web Deployment` embedded service before adding the Embedded Messaging component and testing.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which existing flow must you update so guest conversations from the coral-cloud site are routed to Luna?

- [ ] A. `ESA - Route to Queue`
- [x] **B. `Route to ESA`** ✅
- [ ] C. A new record-triggered flow
- [ ] D. An Apex trigger

**Answer:** B

> [!TIP]
>
> **Why:** The challenge asks you to update the existing inbound Omni-Channel flow `Route to ESA`. `ESA - Route to Queue` is the outbound escalation flow to a Messaging queue, which isn't checked.

### Question 2

What should you confirm before configuring the routing flow?

- [x] **A. Luna is activated in Agentforce Studio** ✅
- [ ] B. The org has Analytics Playground
- [ ] C. All FAQ prompt templates are deleted
- [ ] D. The Booking Management subagent is deactivated

**Answer:** A

> [!TIP]
>
> **Why:** The unit starts by confirming that Luna is activated in Agentforce Studio so conversations can be routed to her.

### Question 3

Why must you activate the updated `Route to ESA` flow before checking the challenge?

- [ ] A. Activation makes the flow editable
- [x] **B. It ensures the latest configuration is available for validation** ✅
- [ ] C. Activation publishes the Experience Cloud site
- [ ] D. It creates the Messaging queue

**Answer:** B

> [!TIP]
>
> **Why:** Validation checks the active configuration. Saving without activating leaves the old version live. Activating the flow doesn't publish the site or create a queue.

### Question 4

Which are best practices or notes from this unit? Select all that apply.

- [x] **A. Include an escalation message to the guest before routing to a representative** ✅
- [x] **B. Publish the site and the `ESA Web Deployment` embedded service before adding the Embedded Messaging component** ✅
- [ ] C. Skip publishing because the challenge doesn't check it
- [x] **D. Use an outbound Omni-Channel flow to route escalations to a Messaging queue** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Escalation messaging, publishing the site and embedded service first, and an outbound flow to a Messaging queue are all recommended. Although the challenge doesn't check publishing, the unit calls it critical before testing, so skipping it is wrong.

### Question 5

Which part of this unit is validated by the challenge?

- [ ] A. The escalation flow to a Messaging queue
- [ ] B. Publishing the Experience Cloud site
- [x] **C. The updated, activated `Route to ESA` flow routing coral-cloud conversations to Luna** ✅
- [ ] D. The Embedded Messaging component placement

**Answer:** C

> [!TIP]
>
> **Why:** Only the updated and activated `Route to ESA` flow is checked. The escalation flow, site publishing and component placement are best practices that aren't checked.

### Question 6

What is the purpose of the outbound Omni-Channel flow `ESA - Route to Queue` as described in the unit?

- [x] **A. Routing escalations to a Messaging queue so a service representative can take over** ✅
- [ ] B. Creating FAQ prompt templates
- [ ] C. Activating Luna
- [ ] D. Publishing the site

**Answer:** A

> [!TIP]
>
> **Why:** It is the example flow used to escalate complex queries and transfer conversations to a human, by routing to a Messaging queue.

### Question 7

When should you publish the coral-cloud site and the `ESA Web Deployment` embedded service?

- [ ] A. After testing the agent on the site
- [x] **B. Before adding the Embedded Messaging component to the site and testing the agent** ✅
- [ ] C. Never; it happens automatically
- [ ] D. Only after deleting the flow

**Answer:** B

> [!TIP]
>
> **Why:** The note says to publish both before adding the Embedded Messaging component, so that testing the agent on the site works.

### Question 8

Which tasks did the superbadge as a whole have you complete? Select all that apply.

- [x] **A. Configure Luna in Agentforce Builder** ✅
- [x] **B. Create personalized FAQ responses using prompt templates** ✅
- [x] **C. Develop a Booking Management subagent** ✅
- [ ] D. Migrate the org to a new Salesforce edition

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The wrap-up lists configuring Luna, FAQ prompt templates, the Booking Management subagent, and routing and escalation flows. An edition migration isn't part of it.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | A, B, D |
| 5 | C |
| 6 | A |
| 7 | B |
| 8 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Deploy Agent and Route Conversations](https://trailhead.salesforce.com/content/learn/superbadges/superbadge-agentforce-service-agents/deploy-agent-and-route-conversations)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Superbadge: Agentforce Service Agents**](../README.md) · [⬅️ Previous **4️⃣ Create the Booking Management Subagent**](../04-create-the-booking-management-subagent/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
