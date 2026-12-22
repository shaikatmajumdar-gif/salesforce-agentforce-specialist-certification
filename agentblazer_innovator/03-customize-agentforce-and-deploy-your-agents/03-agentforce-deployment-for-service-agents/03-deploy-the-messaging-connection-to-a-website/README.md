# Deploy the Messaging Connection to a Website

> [!NOTE]
>
> Section 3 of 5 · Module [Agentforce Deployment for Service Agents](https://trailhead.salesforce.com/content/learn/modules/agentforce-deployment-quick-look) · original page: [Deploy the Messaging Connection to a Website](https://trailhead.salesforce.com/content/learn/modules/agentforce-deployment-quick-look/deploy-the-messaging-connection-to-a-website)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how Warren, an admin at Northern Trail Outfitters (NTO), puts the messaging-connected service agent on the company's Help Center website. He builds four pieces. First is an Enhanced Web Chat channel. Second is a pre-chat form. Third is an embedded service deployment. Fourth is an Experience Cloud site to host the chat window. He then adds the site's domain to the CORS allowlist and tests the agent on the site. The test covers escalation to a case and handoff to a live rep through Omni-Channel.

---
---

[↩️ Back to **Agentforce Deployment for Service Agents**](../README.md) · [⬅️ Previous **2️⃣ Set Up the Messaging Connection**](../02-set-up-the-messaging-connection/README.md) · [↪️ Next **4️⃣ Set Up the Voice Connection**](../04-set-up-the-voice-connection/README.md)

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

### 1. Goal and the four pieces

- Goal: give customers a chat window on NTO's Help Center site. When a customer clicks it, the inbound Omni-Channel flow from the previous unit connects them to the agent.
- The four pieces are an Enhanced Web Chat channel, a pre-chat form, an embedded service deployment, and an Experience Cloud site to host it.
- Learning objectives: create an Enhanced Web Chat channel and pre-chat form, publish an embedded service deployment, create and publish an Experience Cloud site with embedded messaging, and configure the CORS allowlist.

### 2. Create an Enhanced Web Chat channel

- Go to Setup, then Messaging Settings, click New Channel, click Start, and choose the Enhanced Chat channel type.
- Channel name: `Help Center Chat`. Deployment type: Web. Domain: the Experience Cloud Sites Domain, copied from the Domains Setup page.
- Routing type: Omni-Flow. Flow definition: the `Route Messaging Session to Agent` Omni-Channel flow. Fallback queue: Messaging. Agree to the terms and Save. Keep the window open while the channel is built.
- In the Customer Inactivity section, select Automatically mark conversations inactive after a period of customer inactivity, then save.
- Reopen the channel from Messaging Settings. In the Messaging Settings section, select Identify preferred language of messaging users.
- Add parameter mappings to flow variables: First Name to `firstName`, Last Name to `lastName`, Email to `email`.

### 3. Pre-chat form and embedded service deployment

- Creating the messaging channel automatically creates an embedded service deployment, here `Help_Center_Chat`. It helps manage the user experience of the channel.
- A pre-chat form collects details such as name and email before the conversation starts. The agent then has context. Parameter mappings link the fields to Salesforce fields, so a returning customer's information can match an existing record.
- Setup steps: Quick Find `Embedded`, then Embedded Service Deployments, then open `Help_Center_Chat`. Click Edit Pre-Chat on the Pre-Chat tile and select Activate the pre-chat feature.
- Add the First Name, Last Name, and Email fields as visible pre-chat fields. Mark Email and Last Name as required, then Save.
- Click Publish on the deployment page. To test, click Test Messaging on the Test Messaging tile, click the chat button, enter an existing contact's details, and click Start Conversation. The agent should join and respond.

### 4. Create the Experience Cloud site

- The site lets you test full agent functionality, such as escalation and case management.
- Go to Setup, then All Sites, click New, select the Help Center template, and click Get Started.
- Name: `NTO Help Center`. URL: `help`.

### 5. Customize, publish, and configure CORS

- In Experience Builder, open the Components tab. If the Embedded Messaging component isn't on the page yet, drag it onto the template footer. Then Publish.
- In Setup, go to Digital Experiences, then Settings, and note the default domain name in the Domain Name section.
- In Setup, open CORS. If the default domain isn't in the Allowed Origin List, click New, enter the domain URL with `https://` at the start, and Save.
- If you skip the CORS step, the chat window won't load at all, and no obvious error message explains why. CORS is how Salesforce knows it can trust calls coming from the site's domain.

### 6. Test the agent on the website

- On the All Sites Setup page, open the site by clicking its URL. Click the chat button, enter an existing contact's details, and click Start Conversation.
- Ask to be transferred to a human while no reps are online. The agent should say no reps are available and offer to create a case. Confirm the case exists in Salesforce afterward.
- End the chat and start a new one. In the Service Console app, open the Omni-Channel sidebar and set your status to Online.
- Ask for a human again. Accept the chat request in the Omni-Channel sidebar and open the messaging session record. Send a message and confirm it appears in the site's chat window.
- Note areas to improve, such as customizing the escalation experience or the Service Console app. The next channel in the series is phone.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Enhanced Web Chat | A channel type for a personalized messaging experience on a website. It is created in Messaging Settings as the Enhanced Chat channel type with Web deployment. |
| Embedded service deployment | A deployment created automatically with the messaging channel. It manages the user experience of the channel, including the pre-chat form, publishing, and testing. |
| Pre-chat form | A form that collects details such as name and email before a conversation starts. It gives the agent context and can match a returning customer to an existing record through parameter mappings. |
| Omni-Flow routing | A routing type in which an Omni-Channel flow, here `Route Messaging Session to Agent`, decides where to send the messaging session. |
| Fallback queue | The queue, here Messaging, used when the routing flow can't route the session. |
| Experience Cloud site | The website, built here from the Help Center template, that hosts the Embedded Messaging component. |
| Embedded Messaging component | The component dragged into the site in Experience Builder (onto the template footer). It displays the chat button and window. |
| CORS allowlist | The Allowed Origin List in Setup. It lists domains Salesforce trusts to make calls to it. The site's `https://` domain must be on it for the chat window to load. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] List the four pieces needed to put the agent on a website.
- [ ] Recall the channel settings: Enhanced Chat, Web, Omni-Flow, the `Route Messaging Session to Agent` flow, and the Messaging fallback queue.
- [ ] Recall the parameter mappings to `firstName`, `lastName`, and `email`.
- [ ] Explain what a pre-chat form does and which fields are required.
- [ ] Describe how to publish and test the `Help_Center_Chat` deployment.
- [ ] Create the Experience Cloud site from the Help Center template with the URL `help`.
- [ ] Add the Embedded Messaging component to the footer and publish.
- [ ] Add the site's default domain with `https://` to the CORS allowlist, and know what happens if you skip it.
- [ ] Walk through the escalation tests, with and without an Online Omni-Channel agent.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What does a pre-chat form let you do?

- [ ] A. Route escalations from the AI agent to a service rep queue.
- [ ] B. Add the chat window to a website.
- [ ] C. Add a website domain to the CORS allowlist.
- [x] **D. Collect customer details to try locating an existing Salesforce record before the conversation starts.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** A pre-chat form collects details such as name and email before the conversation starts, and parameter mappings help match an existing record. Routing is handled by the Omni-Channel flow, the chat window is added with the Embedded Messaging component, and CORS is configured separately in Setup.

### Question 2

Why is it necessary to add the Experience Cloud site's domain to the CORS allowlist?

- [ ] A. To route escalated conversations to a queue of service reps
- [ ] B. To collect customer details before a conversation begins
- [x] **C. So Salesforce trusts the site's domain to call it** ✅
- [ ] D. To provision a phone number for the messaging channel

**Answer:** C

> [!TIP]
>
> **Why:** CORS tells Salesforce it can trust calls from the site's domain. Without it the chat window won't load and no clear error appears. The other options describe routing, pre-chat forms, and phone setup, which are unrelated to CORS.

### Question 3

Which routing type and flow does the Help Center Chat channel use?

- [ ] A. Queue routing with the Messaging queue only
- [x] **B. Omni-Flow with the `Route Messaging Session to Agent` flow** ✅
- [ ] C. Skills-based routing with no flow
- [ ] D. Omni-Flow with the pre-chat flow

**Answer:** B

> [!TIP]
>
> **Why:** The channel uses the Omni-Flow routing type with the `Route Messaging Session to Agent` Omni-Channel flow. The Messaging queue is only the fallback queue.

### Question 4

Which fields are marked as required in the pre-chat form?

- [ ] A. First Name and Last Name
- [ ] B. First Name and Email
- [x] **C. Email and Last Name** ✅
- [ ] D. All three fields

**Answer:** C

> [!TIP]
>
> **Why:** Warren adds First Name, Last Name, and Email, and marks Email and Last Name as required.

### Question 5

Where is the CORS allowed origin entered, and in what format?

- [x] **A. Setup, CORS, as the default domain with `https://` at the start** ✅
- [ ] B. Experience Builder, as a bare domain without a protocol
- [ ] C. Messaging Settings, as the domain with `http://`
- [ ] D. Embedded Service Deployments, with no domain

**Answer:** A

> [!TIP]
>
> **Why:** In Setup, open CORS and select New. Enter the site's default domain name with `https://` at the start, then Save.

### Question 6

Where in the Experience Cloud template does Warren drag the Embedded Messaging component?

- [ ] A. The header
- [x] **B. The template footer** ✅
- [ ] C. A new page
- [ ] D. The Setup menu

**Answer:** B

> [!TIP]
>
> **Why:** In Experience Builder, he drags the Embedded Messaging component from the Components panel onto the template footer, then publishes.

### Question 7

What should the agent do when you ask for a human while no service reps are online?

- [ ] A. End the chat immediately
- [x] **B. Say no reps are available and offer to create a case** ✅
- [ ] C. Route you to the fallback queue silently
- [ ] D. Ask you to call by phone

**Answer:** B

> [!TIP]
>
> **Why:** In the test, the agent says no service reps are available and offers to create a case. Afterward you confirm the case exists in Salesforce.

### Question 8

To test a live handoff to a human, what must you do in the Service Console?

- [x] **A. Set your Omni-Channel status to Online and accept the chat request** ✅
- [ ] B. Publish the Help Center template again
- [ ] C. Add the domain to CORS
- [ ] D. Reactivate the pre-chat form

**Answer:** A

> [!TIP]
>
> **Why:** With Omni-Channel status Online, the escalated request appears in the sidebar. Accept it, open the messaging session record, and send a message to confirm it reaches the site's chat window.

### Question 9

Which steps are part of creating the Enhanced Web Chat channel? Select all that apply.

- [x] **A. Selecting Web as the deployment type** ✅
- [x] **B. Pasting the Experience Cloud Sites Domain from the Domains Setup page** ✅
- [ ] C. Choosing the Help Center template
- [x] **D. Mapping First Name, Last Name, and Email to flow variables** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** The channel setup includes Web deployment, the Experience Cloud Sites domain, and parameter mappings to `firstName`, `lastName`, and `email`. The Help Center template is used later when creating the site.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | C |
| 3 | B |
| 4 | C |
| 5 | A |
| 6 | B |
| 7 | B |
| 8 | A |
| 9 | A, B, D |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Deploy the Messaging Connection to a Website](https://trailhead.salesforce.com/content/learn/modules/agentforce-deployment-quick-look/deploy-the-messaging-connection-to-a-website)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Deployment for Service Agents**](../README.md) · [⬅️ Previous **2️⃣ Set Up the Messaging Connection**](../02-set-up-the-messaging-connection/README.md) · [↪️ Next **4️⃣ Set Up the Voice Connection**](../04-set-up-the-voice-connection/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
