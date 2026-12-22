# Meet Agentforce Voice

> [!NOTE]
>
> Section 1 of 3 · Module [Agentforce Voice](https://trailhead.salesforce.com/content/learn/modules/agentforce-voice-quick-look) · original page: [Meet Agentforce Voice](https://trailhead.salesforce.com/content/learn/modules/agentforce-voice-quick-look/meet-agentforce-voice)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Agentforce Voice, a conversational AI capability that lets customers speak with AI service agents and hear spoken replies in real time. It explains how a voice interaction works (speech to text, understanding, text to speech), the two telephony architectures (Salesforce Voice native telephony and partner telephony integration), how voice-enabled agents fit into a call workflow, the built-in guardrails for safe spoken delivery, and the zero data retention policies Salesforce has with its AI partners. It takes about 5 minutes to read.

---
---

[↩️ Back to **Agentforce Voice**](../README.md) · [↪️ Next **2️⃣ Build Your Voice-Enabled Agent**](../02-build-your-voice-enabled-agent/README.md)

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

- Agentforce Voice is a conversational AI capability that enables natural, voice-based interactions between customers and your service agents.
- It understands customer intent from spoken input and generates spoken responses.
- Features include real-time call transcription and AI-driven recommendations.
- It can connect with telephony systems to deliver intelligent, conversational customer experiences.

### 2. How a voice interaction works

- Step 1: when a customer calls, Agentforce Voice converts the caller's speech into text.
- Step 2: it works out what the customer needs and prepares a response.
- Step 3: the response is turned back into natural-sounding audio, so the customer hears a smooth, real-time conversation.
- Voice is not limited to phone calls: Enhanced Chat v2, the modern Salesforce messaging channel for websites and mobile apps, also supports voice.
- With Enhanced Chat v2 you can switch between text and voice in the same conversation.

### 3. Option 1: Salesforce Voice (native telephony)

- Salesforce Voice manages the entire voice communication lifecycle, from procurement to post-call analysis.
- It offers deep customization, tight integration, and full use of Agentforce capabilities, including Agentforce Voice.
- Simpler setup: removes dependencies on external SIP trunking or PSTN transfer configurations.
- Better user experience: enables seamless handoffs between agents and customer representatives.
- Context preservation: maintains full call transcripts and session context across the whole interaction, including transfers.

### 4. Option 2: Partner telephony providers

- You can integrate Salesforce CRM, AI capabilities, and Agentforce Voice with an existing telephony provider.
- This gives flexibility and lets you keep your current telephony setup.
- It supports standard technologies: PSTN for traditional phone calls and SIP for internet-based calling, used to connect calls between Salesforce and your provider.
- It requires compatibility with PSTN or SIP to connect calls between Salesforce and the provider.

### 5. Integrating agents into the workflow

- Both telephony solutions support voice-enabled agents, depending on your business use case.
- AI-first frontline: the voice-enabled agent is the primary point of contact, understands intent, and tries to resolve issues from the start of the call.
- IVR transition: you keep a standard IVR structure (such as 'Press 1 for Order Status') and introduce voice-enabled agents at specific points in the call flow.

### 6. Guardrails for safe conversation

- Optimized spoken delivery: the agent pauses naturally for clarity, for example when reading out an address.
- Concise responses: word limits keep responses focused.
- Content safety: guardrails prevent offensive language and protect your company's sensitive information.

### 7. Zero data retention

- Salesforce has zero data retention policies with partners including OpenAI, Deepgram, and ElevenLabs.
- These providers do not store your data or use it to train their models, which helps keep information secure.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce Voice | A conversational AI capability for natural, voice-based interactions between customers and service agents, including real-time transcription and AI-driven recommendations. |
| Salesforce Voice | Salesforce's native telephony option, which manages the whole voice lifecycle from procurement to post-call analysis. |
| Partner telephony | Integrating Salesforce CRM, AI, and Agentforce Voice with your existing telephony provider. |
| PSTN | Public Switched Telephone Network, the traditional phone network. |
| SIP | Session Initiation Protocol, used for internet-based calling; SIP trunking can connect calls to a provider. |
| IVR | Interactive voice response, a menu-driven call structure such as 'Press 1 for Order Status'. |
| Enhanced Chat v2 | The modern Salesforce messaging channel for websites and mobile apps, which also supports voice and switching between text and voice. |
| Zero data retention | Policy under which partners (OpenAI, Deepgram, ElevenLabs) do not store your data or use it to train their models. |
| Guardrails | Built-in instructions and protections that keep spoken responses safe, clear, concise, and helpful. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can describe what Agentforce Voice does and the speech to text, understand, text to speech flow.
- [ ] I can name the two telephony options and their key benefits.
- [ ] I can explain how native telephony preserves context and simplifies setup.
- [ ] I know PSTN and SIP are used with partner telephony.
- [ ] I can distinguish AI-first frontline from IVR transition.
- [ ] I can list the three guardrail areas: spoken delivery, concise responses, content safety.
- [ ] I can explain zero data retention and name OpenAI, Deepgram, and ElevenLabs.
- [ ] I know Enhanced Chat v2 also supports voice and text/voice switching.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What’s the primary function of Agentforce Voice?

- [ ] A. To manage customer billing
- [x] **B. To enable AI agents to understand and speak with customers** ✅
- [ ] C. To create marketing campaigns
- [ ] D. To schedule appointments

**Answer:** B

> [!TIP]
>
> **Why:** Agentforce Voice is a conversational AI capability for voice-based interactions: it understands spoken input and produces spoken responses. Billing, marketing campaigns, and scheduling are not its primary function.

### Question 2

When comparing telephony options, what’s a primary advantage of Salesforce Voice (Native Telephony) regarding context preservation?

- [ ] A. Data is split between multiple systems for redundancy.
- [ ] B. Transcripts are only created once a customer representative joins the call.
- [x] **C. A complete, single record is maintained, including the full conversation transcript from beginning to end.** ✅
- [ ] D. Context is intentionally cleared during handoffs to protect privacy.

**Answer:** C

> [!TIP]
>
> **Why:** Native telephony maintains full call transcripts and session context across the whole interaction, including transfers. The other options contradict this: context is preserved, not split, delayed, or cleared.

### Question 3

What is the order of steps when a customer calls and Agentforce Voice handles the call?

- [ ] A. Text to speech, understand intent, speech to text
- [x] **B. Speech to text, understand need and prepare response, text to speech** ✅
- [ ] C. Understand intent, text to speech, speech to text
- [ ] D. Speech to text, text to speech, understand intent

**Answer:** B

> [!TIP]
>
> **Why:** Speech is first converted to text, the need is understood and a response prepared, and the response is then converted to natural-sounding audio.

### Question 4

Which are telephony options for Agentforce Voice? (Select all that apply.)

- [x] **A. Salesforce Voice (native telephony)** ✅
- [x] **B. Integration with partner telephony providers** ✅
- [ ] C. Email-to-case only
- [ ] D. Enhanced Chat v2 replacing all telephony

**Answer:** A, B

> [!TIP]
>
> **Why:** The unit describes two approaches: native Salesforce Voice and partner telephony integration.

### Question 5

Which benefit is specific to Salesforce Voice native telephony?

- [x] **A. It removes dependencies on external SIP trunking or PSTN transfer configurations.** ✅
- [ ] B. It requires PSTN or SIP compatibility with the provider.
- [ ] C. It lets you keep your current telephony setup.
- [ ] D. It prevents the use of voice-enabled agents.

**Answer:** A

> [!TIP]
>
> **Why:** Native telephony simplifies setup by removing SIP trunking and PSTN transfer dependencies. The PSTN/SIP requirement and keeping your existing setup describe the partner option.

### Question 6

Which describes the 'IVR transition' approach?

- [ ] A. The voice-enabled agent is always the first contact and no menus exist.
- [x] **B. You keep a standard IVR such as 'Press 1 for Order Status' and add voice-enabled agents at specific points in the call flow.** ✅
- [ ] C. You replace phone calls with email.
- [ ] D. You disable guardrails at IVR steps.

**Answer:** B

> [!TIP]
>
> **Why:** IVR transition keeps the existing IVR structure and introduces voice agents at chosen points. The AI-first frontline approach is the one where the agent is the primary contact.

### Question 7

Which of these are built-in guardrail behaviors of Agentforce Voice? (Select all that apply.)

- [x] **A. Pausing naturally, such as when reading out an address** ✅
- [x] **B. Word limits for concise responses** ✅
- [x] **C. Preventing offensive language and protecting sensitive company information** ✅
- [ ] D. Storing all caller audio to retrain models

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Optimized spoken delivery, concise responses, and content safety are guardrails. Retraining on stored data conflicts with zero data retention.

### Question 8

What does zero data retention with partners like OpenAI, Deepgram, and ElevenLabs mean?

- [ ] A. Partners store data for 30 days for review.
- [x] **B. Partners do not store your data or use it to train their models.** ✅
- [ ] C. Salesforce deletes the call transcripts immediately.
- [ ] D. Only OpenAI is covered.

**Answer:** B

> [!TIP]
>
> **Why:** Salesforce has zero data retention policies with these partners, so they neither store your data nor train on it.

### Question 9

Besides telephone calls, where else does Agentforce Voice work?

- [x] **A. Enhanced Chat v2, where you can switch between text and voice in the same conversation** ✅
- [ ] B. Only in IVR menus
- [ ] C. Only in Salesforce Voice native telephony
- [ ] D. Only in email

**Answer:** A

> [!TIP]
>
> **Why:** Enhanced Chat v2, the modern messaging channel for websites and mobile apps, also supports voice and text/voice switching.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | A, B |
| 5 | A |
| 6 | B |
| 7 | A, B, C |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Meet Agentforce Voice](https://trailhead.salesforce.com/content/learn/modules/agentforce-voice-quick-look/meet-agentforce-voice)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Voice**](../README.md) · [↪️ Next **2️⃣ Build Your Voice-Enabled Agent**](../02-build-your-voice-enabled-agent/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
