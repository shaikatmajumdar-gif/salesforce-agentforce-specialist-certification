# Superbadge: Agentforce Service Agents

> [!NOTE]
>
> Study guide for the Trailhead superbadge [Superbadge: Agentforce Service Agents](https://trailhead.salesforce.com/content/learn/superbadges/superbadge-agentforce-service-agents) · 5 sections · 45 quiz questions · ~2 hrs 5 mins · +2,600 Points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Close Cases Faster with Service Assistant**](../README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Get Ready for the Superbadge: Agentforce Service Agents](01-get-ready-for-the-superbadge-agentforce-service-agents/README.md) · 9 questions
   - This unit prepares you for the Agentforce Service Agents superbadge. A superbadge is a hands-on skills assessment with no step-by-step instructions. This unit covers what a superbadge is, the assessment objectives, the recommended learning, the prework (a special Developer Edition org, setup checks, connecting the org to Trailhead), and the Coral Cloud Resorts use case. In that use case you build a service agent named Luna with the new Agentforce Builder. The unit ends with a +100 point challenge. The estimated time is about 25 minutes.
2. [2️⃣ Build a Service Agent with Agentforce Builder](02-build-a-service-agent-with-agentforce-builder/README.md) · 9 questions
   - This unit is a hands-on superbadge challenge (about 25 minutes, +500 points). You use the new Agentforce Builder in Agentforce Studio to create a service agent named Luna. You start from the Agentforce Service Agent template, assign the existing user EinsteinServiceAgent User, write a description of Luna's role, delete six subagents you don't need, and then save, commit and activate the agent. Later units continue with this same agent, so it must be configured correctly before you move on. This is not a step-by-step challenge. You need to know what to configure and why.
3. [3️⃣ Improve FAQ Prompt Templates](03-improve-faq-prompt-templates/README.md) · 10 questions
   - This unit is a superbadge challenge. You configure the Agentforce agent Luna so it gives accurate, personalized answers to guest questions about Coral Cloud Resorts and the Coral Cloud Film Festival. You work in two stages. First, you update two prompt templates, `Coral Cloud FAQ Answer From Document` and `Coral Cloud FAQ Intent Router`. Each gets specific instructions and a guest question input resource, and then you activate it. Second, you edit the General FAQ subagent in Luna. You replace the existing `Answer Questions with Knowledge` action with a new action named `Answer FAQ From PDF`. That action references the flow-type action `Coral Cloud FAQ`. Finally, you save, commit and activate Luna and check the challenge, which is worth 500 points. It takes about 25 minutes and is not step-by-step, so you need to apply what you already know.
4. [4️⃣ Create the Booking Management Subagent](04-create-the-booking-management-subagent/README.md) · 9 questions
   - This unit is a hands-on superbadge challenge (about 25 minutes, worth 500 points). You build a Booking Management subagent for the agent Luna so that it can handle guest booking requests. You create three actions that reference existing flows in the org: Get Booking, Adjust Booking and Cancel Booking. You then add reasoning instructions that guide Luna's behavior, and make sure Luna is saved, committed and active in Agentforce Studio before you check the challenge. The unit isn't step-by-step. The source gives the requirements, and you work out how to build them in Agentforce Builder. The source doesn't give values for the Subagent Name and Description fields, so choose clear ones, such as a name that includes Booking Management.
5. [5️⃣ Deploy Agent and Route Conversations](05-deploy-agent-and-route-conversations/README.md) · 8 questions
   - This unit is the final stage of the Agentforce Service Agents superbadge for Coral Cloud Resorts. The goal is to make the service agent Luna available to guests on the website. You confirm Luna is activated in Agentforce Studio. Then you update the existing inbound Omni-Channel flow, `Route to ESA`, so conversations from the coral-cloud site go to Luna, and you activate the flow. The unit also covers best practices: an escalation flow with a guest message before routing, and publishing the site and the embedded service before testing. This is a hands-on challenge worth 500 points, and the org is checked for the latest activated flow configuration.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Get Ready for the Superbadge: Agentforce Service Agents

- [ ] Explain how a superbadge differs from other Trailhead content.
- [ ] List the four assessment objectives.
- [ ] Name the three recommended learning items.
- [ ] Sign up for and connect the special Developer Edition org, and store the credentials securely.
- [ ] Confirm Einstein Setup and Agentforce for Agentforce Studio are enabled.
- [ ] Remember to reconnect the org if you haven't logged in for 30 days.
- [ ] Describe the Coral Cloud Resorts use case and the Luna agent.
- [ ] Recall the four business requirements: set up Luna, improve FAQ prompts, manage bookings, deploy and route.
- [ ] Review the Trailhead Help and Troubleshooting Guide before starting the challenges.

### Build a Service Agent with Agentforce Builder

- [ ] Create the agent named Luna in Agentforce Builder in Agentforce Studio.
- [ ] Select the Agentforce Service Agent template.
- [ ] Assign the existing user EinsteinServiceAgent User.
- [ ] Write a description summarizing Luna's role (resort experiences and session booking during the film festival).
- [ ] Delete the six listed subagents: Service Customer Verification, Case Management, Account Management, Reservation Management, Delivery Issues, Order Inquiries.
- [ ] Save, commit and activate Luna before checking the challenge.
- [ ] If the checker doesn't detect Luna, wait and retry, then deactivate and reactivate if needed.

### Improve FAQ Prompt Templates

- [ ] Paste the Answer From Document prompt text and insert the guest question input after `Guest question:`.
- [ ] Paste the Intent Router prompt text, replace the placeholder with `FILM_FESTIVAL`, `RESORT_POLICIES` and `UNCLEAR`, and insert the guest question input.
- [ ] Activate both prompt templates.
- [ ] In the General FAQ subagent, remove `Answer Questions with Knowledge`.
- [ ] Create the `Answer FAQ From PDF` action referencing the flow `Coral Cloud FAQ`, with a description, input `userQuestion`, and output `resultAnswer` shown in the conversation.
- [ ] Save, commit and activate Luna, then check the challenge.

### Create the Booking Management Subagent

- [ ] Create the Booking Management subagent for Luna with a name and description.
- [ ] Create the Get Booking, Adjust Booking and Cancel Booking actions from the existing flows.
- [ ] Add all three actions to the subagent.
- [ ] Configure inputs (Booking Record Number, number of guests) and outputs for the actions.
- [ ] Require confirmation on the Cancel Booking action.
- [ ] Add reasoning instructions: verify the "B-" number, ask for the desired action, confirm cancellations, and state the outcome.
- [ ] Test with representative booking scenarios.
- [ ] Save, commit and activate Luna in Agentforce Studio, then check the challenge. If it isn't detected, wait and retry, or deactivate and reactivate Luna.

### Deploy Agent and Route Conversations

- [ ] Confirm Luna is activated in Agentforce Studio.
- [ ] Update the existing `Route to ESA` flow rather than creating a new one.
- [ ] Route conversations from the coral-cloud site to the agent named Luna.
- [ ] Activate the updated flow before checking the challenge.
- [ ] Remember that escalation flows such as `ESA - Route to Queue` are optional and not checked.
- [ ] Include an escalation message to the guest before routing to a representative.
- [ ] Publish the site and the `ESA Web Deployment` embedded service before adding the Embedded Messaging component and testing.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Superbadge: Agentforce Service Agents](https://trailhead.salesforce.com/content/learn/superbadges/superbadge-agentforce-service-agents)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Close Cases Faster with Service Assistant**](../README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
