# Set Up the Voice Connection

> [!NOTE]
>
> Section 4 of 5 · Module [Agentforce Deployment for Service Agents](https://trailhead.salesforce.com/content/learn/modules/agentforce-deployment-quick-look) · original page: [Set Up the Voice Connection](https://trailhead.salesforce.com/content/learn/modules/agentforce-deployment-quick-look/set-up-the-voice-connection)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how Warren at Northern Trail Outfitters (NTO) extends the service agent from messaging to phone calls with Agentforce Voice. Agentforce Voice enables natural, voice-based conversational AI. It converts speech to text, identifies caller intent, generates a response, and converts the response back into audio. NTO uses a traditional PSTN telephony setup, so the process has three parts: (1) add a telephony connection to the agent and customize its voice persona, (2) build inbound and outbound Omni-Channel flows to route calls to and from the agent, and (3) configure the PSTN voice channel with a Live phone number. Together these let NTO handle calls 24/7.

---
---

[↩️ Back to **Agentforce Deployment for Service Agents**](../README.md) · [⬅️ Previous **3️⃣ Deploy the Messaging Connection to a Website**](../03-deploy-the-messaging-connection-to-a-website/README.md) · [↪️ Next **5️⃣ Deploy the Agent to Production**](../05-deploy-the-agent-to-production/README.md)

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

### 1. What Agentforce Voice is

- Agentforce Voice enables natural, voice-based conversational AI between customers and service agents.
- Features include real-time transcription, AI recommendations, and seamless telephony integration.
- How it works: it converts speech to text, identifies caller intent, generates a response, and converts that response back into audio.
- It supports two main approaches to integrating voice with your telephony setup: Salesforce Voice (native telephony) and partner telephony providers (through SIP, PSTN, and dynamic routing).
- NTO has a traditional PSTN telephony setup.

### 2. Warren's three-step process

- Step 1: Set up the voice connection for the service agent and customize the agent's voice persona.
- Step 2: Build the inbound and outbound Omni-Channel flows that route calls to and from the agent.
- Step 3: Configure the PSTN channel for the agent.

### 3. Add a voice connection

- From the App Launcher, enter Agent and select the Agentforce Studio app.
- On the Agents tab, click the name of the agent to edit.
- In the Explorer panel, click + next to Connections, then select Add Connection.
- In the Add Connections window, select Telephony, then click Add to Agent.

### 4. Customize the voice persona

- In the Explorer panel, under Agent Definition Settings, select Voice Settings.
- Under Basic, open the persona dropdown. Review each persona's description and parameters (gender, primary language, style, age, accent) and click Play to preview it.
- Under Advanced, fine-tune the persona by adjusting speed, similarity, and stability. Speed slows or speeds up delivery. Similarity sets how close the voice stays to the base style. Stability controls how much variation or monotone delivery there is.
- Optionally define a pronunciation dictionary to control exactly how the agent says certain words or phrases.
- Optionally add key terms to improve recognition of critical terms such as brand names or internal jargon. Use this sparingly, only if the agent doesn't recognize certain terms. Test and preview before deploying to production.
- When satisfied, click Save, then Commit Version, then activate the agent. You must commit the version and activate before you can configure inbound routing.

### 5. Route calls with Omni-Channel flows

- Like messaging, Agentforce Voice uses Omni-Channel flows to route calls.
- An inbound flow sends an incoming call to the voice agent.
- An outbound flow escalates the call to a service rep when needed.
- The pattern is similar to the messaging flows from the previous unit. The voice-specific steps are in Salesforce Help: Configure Call Routing and Call Escalation.
- Once the flows exist, Warren connects them to the voice agent in Agentforce Builder.

### 6. Configure the PSTN voice channel

- The page has two tabs: PSTN and SIP / Dynamic Routing. Use the PSTN tab for PSTN.
- To procure a number, click New Number in the Voice Channels with Agents section. Select the country and number type and click Next. Enter an area code, select a number, click Next, then Finish.
- The number is queued for provisioning and you get a confirmation email when it's ready. If it doesn't appear in the Phone Numbers tab, refresh the page.
- To check status, click the down arrow next to the number and select Refresh Status. The number is ready when its status is Live.
- Click New Channel and enter the name and developer name. Select Phone number as the communication protocol and choose the number.
- Only Live numbers appear in the dropdown, and each number can be associated with only one channel.
- Under Call Routing, select the inbound Omni-Channel flow that routes calls to the AI agent. Click Save, open the channel details, and click Activate.
- To verify, call the inbound number in your telephony system. If it's wired correctly, the call transfers to the Agentforce agent. Then test thoroughly for accurate, reliable responses.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce Voice | Voice-based conversational AI between customers and service agents, with real-time transcription, AI recommendations, and telephony integration. |
| PSTN | Public Switched Telephone Network, the traditional telephony protocol NTO uses. |
| SIP / Dynamic Routing | The alternative partner telephony options, configured on their own tab of the voice channel page. |
| Salesforce Voice | Native telephony approach for Agentforce Voice. |
| Voice persona | The voice the agent speaks with, defined by gender, primary language, style, age, and accent. |
| Similarity and stability | Advanced voice settings. Similarity is how close the voice stays to the base style. Stability is how much variation versus monotone delivery it has. |
| Pronunciation dictionary | Optional setting that defines how the agent says specific words or phrases. |
| Key terms | Optional setting that improves recognition of critical terms such as brand names or jargon. Use sparingly. |
| Inbound Omni-Channel flow | Flow that sends an incoming call to the voice agent. |
| Outbound Omni-Channel flow | Flow that escalates the call to a service rep when needed. |
| Live status | Status showing a provisioned phone number is ready to use. Only Live numbers can be selected for a channel. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain what Agentforce Voice does and its speech-to-text, intent, response, text-to-audio flow.
- [ ] I can name the two integration approaches: Salesforce Voice and partner telephony (SIP, PSTN, dynamic routing).
- [ ] I can list Warren's three steps: connection and persona, Omni-Channel flows, PSTN channel.
- [ ] I can add a Telephony connection in Agentforce Studio.
- [ ] I know the Basic and Advanced voice settings and the optional pronunciation dictionary and key terms.
- [ ] I remember to Save, Commit Version, and activate before configuring inbound routing.
- [ ] I can distinguish the inbound flow (to the agent) from the outbound flow (escalation to a rep).
- [ ] I can procure a number, wait for Live status, and create and activate a channel with the inbound flow.
- [ ] I know each number can be used for only one channel and only Live numbers are listed.
- [ ] I know to test by calling the inbound number and to test the agent's responses thoroughly.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What does Agentforce Voice do?

- [x] **A. Enables voice-based conversational AI for service agents** ✅
- [ ] B. Publishes an embedded chat window on an Experience Cloud site
- [ ] C. Routes inbound email to a case queue for service reps
- [ ] D. Packages agent metadata for deployment to a production org

**Answer:** A

> [!TIP]
>
> **Why:** Agentforce Voice provides natural voice-based conversational AI, converting speech to text, identifying intent, generating a response, and converting it back to audio. The other options describe chat embedding, email routing, and deployment, which aren't voice features.

### Question 2

When configuring a PSTN voice channel, which phone numbers can you associate with it?

- [ ] A. Any number you search for, whether or not it's provisioned
- [ ] B. A single number shared across several channels for load balancing
- [x] **C. Only numbers with a Live status, and each number can be used for one channel** ✅
- [ ] D. Only numbers already assigned to a service rep

**Answer:** C

> [!TIP]
>
> **Why:** Only Live numbers appear in the dropdown, and each number can be associated with only one channel. Unprovisioned numbers aren't offered, numbers can't be shared across channels, and assignment to a rep isn't a requirement.

### Question 3

Which two things must you do before you can configure inbound routing for the voice agent?

- [x] **A. Commit the agent version** ✅
- [x] **B. Activate the agent** ✅
- [ ] C. Delete the messaging connection
- [ ] D. Define a pronunciation dictionary

**Answer:** A, B

> [!TIP]
>
> **Why:** You need to commit the version of the agent and activate it before configuring inbound routing. A pronunciation dictionary is optional, and the messaging connection doesn't need to be removed.

### Question 4

Which Advanced voice settings can you adjust to fine-tune a persona?

- [x] **A. Speed, similarity, and stability** ✅
- [ ] B. Gender, age, and accent
- [ ] C. Queue, skill, and capacity
- [ ] D. Country, area code, and number type

**Answer:** A

> [!TIP]
>
> **Why:** Under Advanced you adjust speed, similarity, and stability. Gender, age, and accent are persona parameters you review under Basic. Country and area code are used when procuring a number.

### Question 5

What is the purpose of the outbound Omni-Channel flow for voice?

- [ ] A. It sends an incoming call to the voice agent
- [x] **B. It escalates the call to a service rep when needed** ✅
- [ ] C. It provisions a phone number
- [ ] D. It commits the agent version

**Answer:** B

> [!TIP]
>
> **Why:** The inbound flow routes calls to the agent, and the outbound flow escalates the call to a service rep when needed.

### Question 6

How do you know a newly procured phone number is ready to attach to a channel?

- [ ] A. You receive an SMS from the agent
- [x] **B. Its status is Live** ✅
- [ ] C. It appears on the SIP / Dynamic Routing tab
- [ ] D. The channel has been activated

**Answer:** B

> [!TIP]
>
> **Why:** A number is queued for provisioning and is ready when its status is Live. You can use Refresh Status to check. Only Live numbers can be selected.

### Question 7

Which communication protocol do you select when creating the PSTN channel for the agent?

- [x] **A. Phone number** ✅
- [ ] B. Embedded chat
- [ ] C. Email
- [ ] D. Web callback

**Answer:** A

> [!TIP]
>
> **Why:** When creating the new channel, you select Phone number as the communication protocol and then choose the Live number.

### Question 8

How should the key terms setting be used?

- [ ] A. Always add every product name to it
- [x] **B. Use it sparingly, only if the agent doesn't recognize certain terms, and test before production** ✅
- [ ] C. Use it instead of selecting a persona
- [ ] D. Use it to choose the inbound flow

**Answer:** B

> [!TIP]
>
> **Why:** Key terms improve recognition of critical terms like brand names or jargon, but should be used sparingly and tested and previewed before deploying to production.

### Question 9

Where do you add the Telephony connection to the service agent?

- [x] **A. In Agentforce Studio, on the agent's Explorer panel, via + next to Connections > Add Connection** ✅
- [ ] B. In Setup under Email Services
- [ ] C. In the Phone Numbers tab
- [ ] D. In the Omni-Channel flow's Start element

**Answer:** A

> [!TIP]
>
> **Why:** In Agentforce Studio, open the agent, click + next to Connections in the Explorer panel, choose Add Connection, select Telephony, and click Add to Agent.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | C |
| 3 | A, B |
| 4 | A |
| 5 | B |
| 6 | B |
| 7 | A |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Set Up the Voice Connection](https://trailhead.salesforce.com/content/learn/modules/agentforce-deployment-quick-look/set-up-the-voice-connection)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Deployment for Service Agents**](../README.md) · [⬅️ Previous **3️⃣ Deploy the Messaging Connection to a Website**](../03-deploy-the-messaging-connection-to-a-website/README.md) · [↪️ Next **5️⃣ Deploy the Agent to Production**](../05-deploy-the-agent-to-production/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
