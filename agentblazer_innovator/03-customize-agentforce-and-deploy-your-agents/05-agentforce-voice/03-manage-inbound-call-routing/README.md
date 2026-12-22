# Manage Inbound Call Routing

> [!NOTE]
>
> Section 3 of 3 · Module [Agentforce Voice](https://trailhead.salesforce.com/content/learn/modules/agentforce-voice-quick-look) · original page: [Manage Inbound Call Routing](https://trailhead.salesforce.com/content/learn/modules/agentforce-voice-quick-look/manage-inbound-call-routing-agenforce-voice)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how to route inbound voice calls to an Agentforce voice agent. You build an Omni-Channel flow that uses the Route Work component to hand a voice call to your Agentforce Service Agent (with a fallback queue as a safety net). You then connect that flow to your voice channel under Communication Channels so every incoming call enters the flow. The unit takes about 5 minutes and ends with a challenge worth 100 points.

---
---

[↩️ Back to **Agentforce Voice**](../README.md) · [⬅️ Previous **2️⃣ Build Your Voice-Enabled Agent**](../02-build-your-voice-enabled-agent/README.md)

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

### 1. Role of Omni-Channel flows in voice routing

- Omni-Channel flows are the routing brain for Salesforce Voice. When an inbound call arrives, the platform uses the associated Omni-Channel inbound flow to decide which agent handles it, then transfers the call.
- The flow connects the telephony event to the AI agent, passes the right context through, and orchestrates how the call moves through your system.
- This unit assumes the Agentforce voice agent (here named Inbound Voice Service Agent) is already created and customized.

### 2. Create the Omni-Channel flow and input variable

- Path: gear icon, then Setup, then search Flows in Quick Find, then New Flow. In the New Automation window in Flow Builder, select Omni-Channel Flow.
- Create a resource to store the voice call record ID: toolbox icon, then New Resource.
- Resource Type is Variable, API Name is `recordId`, Data Type is Text, and Available for input is selected. Then select Done.

### 3. Configure the Route Work component

- Select the plus icon and add the Route Work component. It hands the current work item (such as an inbound call) to Omni-Channel so it can be queued and pushed in real time to the agent.
- Label: Inbound Voice Routing Flow. API Name: `Inbound_Voice_Routing_Flow`.
- How Many Work Records to Route: Single. Record ID Variable: the `recordId` variable you created.
- Service Channel: Phone. Route to: Agentforce Service Agent. Agentforce Service Agent: Inbound Voice Service Agent (the agent you created earlier).
- Fallback Queue: select Queue, then pick a Fallback Queue ID such as Default Queue Salesforce, or another queue you want as a safety net when the primary routing target can't accept the work.
- Flow Label: Voice Call Handling Flow. Flow API Name: `Voice_Call_Handling_Flow`.
- Select Save, then Activate. The flow must be activated before it can be used.

### 4. Connect the flow to the voice channel

- From Setup, search for and select Communication Channels.
- Open your voice channel from the All Channels tab.
- In the Omni-Channel Routing section, select Edit.
- In the Flow Definition field, search for and select the flow you created.
- Add a Fallback Queue, then select Save.
- After this, calls to the channel are routed to the flow. AI agents handle customer queries, and service reps can take over when a handoff is needed.
- You can connect the flow to an existing voice channel or create a new one. To procure a new number and create a voice channel, see Procure a Phone Number to Transfer Calls Using PSTN.

### 5. Wrap-up

- The three pieces are the AI-powered agent for real-time voice interactions, the telephony connection that brings calls in, and the routing logic that sends each call to the right destination.
- This foundation can later be extended with more channels and agents, richer agent knowledge, and scaling for demand.
- Resources: Salesforce Help articles Create an Omni-Channel Flow and Procure a Phone Number to Transfer Calls Using PSTN.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Omni-Channel flow | A flow type in Flow Builder that routes work items, such as inbound voice calls, through Omni-Channel to the right agent or queue. |
| Route Work component | A flow element that hands the current work item to Omni-Channel so it can be queued and pushed in real time to the target agent. |
| `recordId` variable | A Text input variable (Available for input) that stores the voice call record ID passed into the Omni-Channel flow. |
| Service Channel | The Omni-Channel channel the work belongs to. For voice routing this is Phone. |
| Fallback Queue | A queue that acts as a safety net when the primary routing target can't accept the work. |
| Communication Channels | The Setup page where you open your voice channel and edit its Omni-Channel Routing to point to your flow. |
| Agentforce Service Agent | The AI agent, here Inbound Voice Service Agent, that the Route Work component routes calls to. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain why Omni-Channel flows are called the routing brain for Salesforce Voice.
- [ ] Create the `recordId` Text variable that is available for input.
- [ ] Configure Route Work with Single record, the Phone service channel, an Agentforce Service Agent, and a fallback queue.
- [ ] Save and Activate the flow.
- [ ] Connect the flow in Setup > Communication Channels > voice channel > Omni-Channel Routing > Edit, and add a fallback queue.
- [ ] Know that you can use an existing voice channel or create a new one.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

When creating a new Omni-Channel flow to route voice calls, which specific resource must be created to store the voice call record ID?

- [ ] A. A formula resource named Call_ID with a Number output
- [x] **B. A variable with the API Name recordId and Data Type “Text”** ✅
- [ ] C. A constant value representing the Service Channel ID
- [ ] D. A collection variable to store multiple call IDs

**Answer:** B

> [!TIP]
>
> **Why:** The unit has you create a Variable resource with API Name `recordId`, Data Type Text, and Available for input selected. A formula, a constant, or a collection variable doesn't fit, because a single call record ID is passed in as text.

### Question 2

A customer is implementing an Inbound Voice Routing flow but notices that calls are not being directed to the Agentforce service agent. What’s a common prerequisite in the Setup menu that must be completed before the flow can be linked to a phone number?

- [ ] A. A Screen Pop action must be added to the flow before it can be activated.
- [ ] B. The flow must be converted into a Record-Triggered Flow to detect new VoiceCall records.
- [ ] C. The recordId variable must be changed from Text to Record data type.
- [x] **D. The flow must be mapped within the specific Voice Channel settings under Communication Channels.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** The flow is connected to calls by editing the voice channel's Omni-Channel Routing section under Communication Channels and selecting the flow in the Flow Definition field. The other options contradict the unit: it's an Omni-Channel flow, and `recordId` is Text.

### Question 3

Which flow type do you select in the New Automation window to build the inbound voice routing flow?

- [ ] A. Screen Flow
- [x] **B. Omni-Channel Flow** ✅
- [ ] C. Record-Triggered Flow
- [ ] D. Autolaunched Flow

**Answer:** B

> [!TIP]
>
> **Why:** The unit says to select Omni-Channel Flow in the New Automation popup in Flow Builder.

### Question 4

What does the Route Work component do?

- [x] **A. It hands the current work item to Omni-Channel so it can be queued and pushed in real time to the agent.** ✅
- [ ] B. It creates a new phone number for the voice channel.
- [ ] C. It displays a screen to the customer.
- [ ] D. It trains the Agentforce agent on knowledge articles.

**Answer:** A

> [!TIP]
>
> **Why:** Route Work passes the work item, such as an inbound call, to Omni-Channel for queueing and real-time push to the target agent. It doesn't procure numbers, show screens, or train agents.

### Question 5

Which Service Channel is selected in the Route Work component for inbound voice calls?

- [ ] A. Messaging
- [ ] B. Chat
- [x] **C. Phone** ✅
- [ ] D. Email

**Answer:** C

> [!TIP]
>
> **Why:** The unit sets Service Channel to Phone for voice call routing.

### Question 6

What is the purpose of the Fallback Queue?

- [ ] A. To store the call recording
- [x] **B. To act as a safety net when the primary routing target can't accept the work** ✅
- [ ] C. To replace the Agentforce Service Agent permanently
- [ ] D. To hold the recordId variable

**Answer:** B

> [!TIP]
>
> **Why:** A fallback queue, such as Default Queue Salesforce, receives the work when the primary target, here the agent, can't accept it.

### Question 7

After saving the Omni-Channel flow, what must you do before it can be used for routing?

- [x] **A. Activate it** ✅
- [ ] B. Export it as metadata
- [ ] C. Convert it to an Apex class
- [ ] D. Delete the recordId variable

**Answer:** A

> [!TIP]
>
> **Why:** The unit instructs you to select Save, then Activate.

### Question 8

Where do you attach the flow to your voice channel?

- [x] **A. Setup > Communication Channels > your voice channel > Edit Omni-Channel Routing > Flow Definition** ✅
- [ ] B. Setup > Flows > Settings > Voice
- [ ] C. Setup > Queues > Fallback Queue
- [ ] D. Flow Builder > Route Work > Channel ID

**Answer:** A

> [!TIP]
>
> **Why:** Open your voice channel from the All Channels tab in Communication Channels, edit Omni-Channel Routing, select the flow in Flow Definition, add a fallback queue, and save.

### Question 9

Which settings are correct for the `recordId` variable? Select all that apply.

- [x] **A. Resource Type: Variable** ✅
- [x] **B. Data Type: Text** ✅
- [x] **C. Available for input: Selected** ✅
- [ ] D. Data Type: Number

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The variable is a Text variable that is available for input. Number is not used.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | D |
| 3 | B |
| 4 | A |
| 5 | C |
| 6 | B |
| 7 | A |
| 8 | A |
| 9 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Manage Inbound Call Routing](https://trailhead.salesforce.com/content/learn/modules/agentforce-voice-quick-look/manage-inbound-call-routing-agenforce-voice)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Voice**](../README.md) · [⬅️ Previous **2️⃣ Build Your Voice-Enabled Agent**](../02-build-your-voice-enabled-agent/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
