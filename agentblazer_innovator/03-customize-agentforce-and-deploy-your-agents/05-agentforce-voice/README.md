# Agentforce Voice

> [!NOTE]
>
> Study guide for the Trailhead module [Agentforce Voice](https://trailhead.salesforce.com/content/learn/modules/agentforce-voice-quick-look) · 3 sections · 27 quiz questions · ~15 mins · +300 Points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Customize Agentforce and Deploy Your Agents**](../README.md) · [⬅️ Previous **4️⃣ Casey, Your Help Agent**](../04-casey-your-help-agent/README.md) · [↪️ Next **6️⃣ Agentforce Grid**](../06-agentforce-grid/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Meet Agentforce Voice](01-meet-agentforce-voice/README.md) · 9 questions
   - This unit introduces Agentforce Voice, a conversational AI capability that lets customers speak with AI service agents and hear spoken replies in real time. It explains how a voice interaction works (speech to text, understanding, text to speech), the two telephony architectures (Salesforce Voice native telephony and partner telephony integration), how voice-enabled agents fit into a call workflow, the built-in guardrails for safe spoken delivery, and the zero data retention policies Salesforce has with its AI partners. It takes about 5 minutes to read.
2. [2️⃣ Build Your Voice-Enabled Agent](02-build-your-voice-enabled-agent/README.md) · 9 questions
   - This unit shows how to build the first half of an inbound voice setup in Agentforce. You create an Agentforce Service Agent in Agentforce Studio, add a telephony connection, choose and tune a voice persona in Voice Settings, then save, commit a version and activate the agent. The next unit builds the flow that routes calls to this agent. Setup takes about 5 minutes to read, and the unit ends with a challenge worth 100 points.
3. [3️⃣ Manage Inbound Call Routing](03-manage-inbound-call-routing/README.md) · 9 questions
   - This unit shows how to route inbound voice calls to an Agentforce voice agent. You build an Omni-Channel flow that uses the Route Work component to hand a voice call to your Agentforce Service Agent (with a fallback queue as a safety net). You then connect that flow to your voice channel under Communication Channels so every incoming call enters the flow. The unit takes about 5 minutes and ends with a challenge worth 100 points.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Meet Agentforce Voice

- [ ] I can describe what Agentforce Voice does and the speech to text, understand, text to speech flow.
- [ ] I can name the two telephony options and their key benefits.
- [ ] I can explain how native telephony preserves context and simplifies setup.
- [ ] I know PSTN and SIP are used with partner telephony.
- [ ] I can distinguish AI-first frontline from IVR transition.
- [ ] I can list the three guardrail areas: spoken delivery, concise responses, content safety.
- [ ] I can explain zero data retention and name OpenAI, Deepgram, and ElevenLabs.
- [ ] I know Enhanced Chat v2 also supports voice and text/voice switching.

### Build Your Voice-Enabled Agent

- [ ] Agentforce is enabled in the org before you create the agent.
- [ ] Create the agent in Agentforce Studio with the Agentforce Service Agent template and an Agent's User Record.
- [ ] Add a description and agent-level instructions, and set a default language supported for voice.
- [ ] Add the Telephony connection under Connections in the Explorer panel.
- [ ] Pick a persona under Basic and preview it with Play.
- [ ] Tune speed, similarity and stability under Advanced.
- [ ] Use a pronunciation dictionary for pronunciation, and key-term prompting only for recognition problems.
- [ ] Save, Commit Version and Activate before configuring inbound routing.
- [ ] The next unit builds the routing flow.

### Manage Inbound Call Routing

- [ ] Explain why Omni-Channel flows are called the routing brain for Salesforce Voice.
- [ ] Create the `recordId` Text variable that is available for input.
- [ ] Configure Route Work with Single record, the Phone service channel, an Agentforce Service Agent, and a fallback queue.
- [ ] Save and Activate the flow.
- [ ] Connect the flow in Setup > Communication Channels > voice channel > Omni-Channel Routing > Edit, and add a fallback queue.
- [ ] Know that you can use an existing voice channel or create a new one.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Agentforce Voice](https://trailhead.salesforce.com/content/learn/modules/agentforce-voice-quick-look)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Customize Agentforce and Deploy Your Agents**](../README.md) · [⬅️ Previous **4️⃣ Casey, Your Help Agent**](../04-casey-your-help-agent/README.md) · [↪️ Next **6️⃣ Agentforce Grid**](../06-agentforce-grid/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
