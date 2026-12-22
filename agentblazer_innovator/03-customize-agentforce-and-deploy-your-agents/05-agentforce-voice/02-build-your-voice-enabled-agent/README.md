# Build Your Voice-Enabled Agent

> [!NOTE]
>
> Section 2 of 3 · Module [Agentforce Voice](https://trailhead.salesforce.com/content/learn/modules/agentforce-voice-quick-look) · original page: [Build Your Voice-Enabled Agent](https://trailhead.salesforce.com/content/learn/modules/agentforce-voice-quick-look/build-your-voice-enabled-agent)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how to build the first half of an inbound voice setup in Agentforce. You create an Agentforce Service Agent in Agentforce Studio, add a telephony connection, choose and tune a voice persona in Voice Settings, then save, commit a version and activate the agent. The next unit builds the flow that routes calls to this agent. Setup takes about 5 minutes to read, and the unit ends with a challenge worth 100 points.

---
---

[↩️ Back to **Agentforce Voice**](../README.md) · [⬅️ Previous **1️⃣ Meet Agentforce Voice**](../01-meet-agentforce-voice/README.md) · [↪️ Next **3️⃣ Manage Inbound Call Routing**](../03-manage-inbound-call-routing/README.md)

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

### 1. Big picture: two-step voice setup

- Handling inbound calls with Agentforce takes two steps. Step 1 is to create an Agentforce agent configured to receive and respond to voice calls. Step 2 is to build a flow that connects the agent to telephony routing.
- This unit covers step 1. The next unit covers the flow, which decides how calls reach the agent, how customer context is captured, and when to hand off to a human representative.
- Agentforce must be enabled in your org before you can create agents.

### 2. Create the agent

- From the App Launcher, search for Agent and open the Agentforce Studio app. On the Agents tab, select New Agent.
- Select the Agentforce Service Agent template. Under Agent Details, select or create an Agent's User Record.
- Name the agent Inbound Voice Service Agent, then select Let's Go.
- In Settings > Agent Details, enter a description. In Settings > System, enter the Agent level instructions, which here say the agent represents Ursa Major Solar and helps customers with support questions.
- Under Language Settings, set the default language to a language supported for voice.
- In the Subagents section, review and customize the agent's subagents and actions, then select Save.

### 3. Add the telephony connection

- In the Explorer panel, under Connections, select Add Connection.
- In the Add Connections window, select Telephony, then select Add to Agent.
- A success banner confirms the connection and prompts you to go to Voice Settings to customize and preview the voice.

### 4. Customize the voice persona

- A persona is the voice the agent uses to speak with customers. A voice that fits your brand makes calls feel more natural and trustworthy, improves clarity, and reduces caller frustration.
- Open Voice Settings in the Explorer panel, under Agent Definition Settings.
- Under Basic, pick a persona from the dropdown. Each option shows a description and parameters such as gender, primary language, style, age and accent. Select Play to preview it.
- Under Advanced, adjust speed (slower or faster delivery), similarity (how close the voice stays to the base style) and stability (how much variation versus monotone delivery).
- Also under Advanced, you can define a pronunciation dictionary to specify exactly how the agent says key words or phrases.
- Key-term prompting improves recognition of critical terms such as brand names or internal jargon. Use it carefully, and only if the agent isn't recognizing certain terms.
- Test and preview settings before deploying to production.

### 5. Save, commit and activate

- After tuning the voice, select Save, then Commit Version.
- Activate the agent. You must commit a version and activate the agent before you can configure inbound routing.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce Studio | The app, found via the App Launcher, where you create and manage Agentforce agents. |
| Agentforce Service Agent template | The template to select when creating an agent that handles customer service interactions, including inbound calls. |
| Telephony connection | A connection added in the Explorer panel under Connections that lets the agent receive routed calls. |
| Persona | The voice the agent uses to speak with customers, chosen in Voice Settings. |
| Speed, similarity, stability | Advanced voice sliders: speed sets delivery pace, similarity sets closeness to the base voice style, and stability sets how much the voice varies versus staying monotone. |
| Pronunciation dictionary | An Advanced voice setting that defines exactly how the agent should say key words or phrases. |
| Key-term prompting | A feature that improves recognition of critical terms such as brand names or jargon. Use it only if needed. |
| Commit Version | The step after saving that creates a version of the agent. It is required before activation and inbound routing. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Agentforce is enabled in the org before you create the agent.
- [ ] Create the agent in Agentforce Studio with the Agentforce Service Agent template and an Agent's User Record.
- [ ] Add a description and agent-level instructions, and set a default language supported for voice.
- [ ] Add the Telephony connection under Connections in the Explorer panel.
- [ ] Pick a persona under Basic and preview it with Play.
- [ ] Tune speed, similarity and stability under Advanced.
- [ ] Use a pronunciation dictionary for pronunciation, and key-term prompting only for recognition problems.
- [ ] Save, Commit Version and Activate before configuring inbound routing.
- [ ] The next unit builds the routing flow.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which specific template should you select when creating a new agent intended to handle inbound customer service calls?

- [x] **A. Agentforce Service Agent** ✅
- [ ] B. Agentforce Sales Agent
- [ ] C. Telephony Routing Agent
- [ ] D. Empty Agent Shell

**Answer:** A

> [!TIP]
>
> **Why:** The unit says to select the Agentforce Service Agent template. The other options are not the template used in this setup.

### Question 2

What tool can be used to ensure the agent correctly pronounces unique company terminology?

- [ ] A. Key-term prompting
- [ ] B. Similarity slider
- [ ] C. Stability slider
- [x] **D. Pronunciation dictionary** ✅

**Answer:** D

> [!TIP]
>
> **Why:** A pronunciation dictionary specifies how the agent says key words or phrases. Key-term prompting improves recognition of terms, not pronunciation. The similarity and stability sliders control voice character and variation.

### Question 3

Which step must be completed before you can configure inbound routing?

- [ ] A. Add a second persona
- [x] **B. Commit the agent version and activate the agent** ✅
- [ ] C. Enable key-term prompting
- [ ] D. Delete the default subagents

**Answer:** B

> [!TIP]
>
> **Why:** The unit states you must commit the version and activate the agent before configuring inbound routing.

### Question 4

Where do you add the telephony connection to the agent?

- [x] **A. In the Explorer panel under Connections, using Add Connection** ✅
- [ ] B. In Voice Settings under Advanced
- [ ] C. In the Agent Details description field
- [ ] D. In the Language Settings section

**Answer:** A

> [!TIP]
>
> **Why:** You use Add Connection under Connections in the Explorer panel, select Telephony, then select Add to Agent.

### Question 5

Which Voice Settings sliders can you adjust under Advanced? (Select all that apply.)

- [x] **A. Speed** ✅
- [x] **B. Similarity** ✅
- [x] **C. Stability** ✅
- [ ] D. Accent

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Advanced offers speed, similarity and stability. Accent is a persona parameter you review under Basic, not an Advanced slider.

### Question 6

When should you use key-term prompting?

- [ ] A. Always, for every agent
- [x] **B. Only if the agent isn't recognizing certain terms such as brand names or jargon, and then carefully** ✅
- [ ] C. To change the agent's gender
- [ ] D. To set the default language

**Answer:** B

> [!TIP]
>
> **Why:** Key-term prompting improves recognition of critical terms but should be used only carefully and only when the agent fails to recognize certain terms.

### Question 7

What does the default language setting for the voice agent need to be?

- [ ] A. Any language in the org
- [x] **B. A language supported for voice** ✅
- [ ] C. English only
- [ ] D. Whatever the persona's accent is

**Answer:** B

> [!TIP]
>
> **Why:** Under Language Settings you set the default language to one that is supported for voice.

### Question 8

What is the purpose of the flow built in the next unit?

- [ ] A. To choose the voice persona
- [x] **B. To connect the agent to telephony routing, capture customer context and decide when to transfer to a human** ✅
- [ ] C. To create the Agent's User Record
- [ ] D. To enable Agentforce in the org

**Answer:** B

> [!TIP]
>
> **Why:** The flow determines how calls pass to the agent, how context is captured, and when a conversation moves to a human representative.

### Question 9

In the Basic section of Voice Settings, how do you hear what a persona sounds like?

- [x] **A. Select Play** ✅
- [ ] B. Commit the version
- [ ] C. Add a pronunciation dictionary
- [ ] D. Move the stability slider

**Answer:** A

> [!TIP]
>
> **Why:** Each persona has a description and parameters, and you select Play to preview the voice.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | D |
| 3 | B |
| 4 | A |
| 5 | A, B, C |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Build Your Voice-Enabled Agent](https://trailhead.salesforce.com/content/learn/modules/agentforce-voice-quick-look/build-your-voice-enabled-agent)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Voice**](../README.md) · [⬅️ Previous **1️⃣ Meet Agentforce Voice**](../01-meet-agentforce-voice/README.md) · [↪️ Next **3️⃣ Manage Inbound Call Routing**](../03-manage-inbound-call-routing/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
