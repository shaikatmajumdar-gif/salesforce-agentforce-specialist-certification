# Improve FAQ Prompt Templates

> [!NOTE]
>
> Section 3 of 5 · Superbadge [Superbadge: Agentforce Service Agents](https://trailhead.salesforce.com/content/learn/superbadges/superbadge-agentforce-service-agents) · original page: [Improve FAQ Prompt Templates](https://trailhead.salesforce.com/content/learn/superbadges/superbadge-agentforce-service-agents/improve-faq-prompt-templates)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a superbadge challenge. You configure the Agentforce agent Luna so it gives accurate, personalized answers to guest questions about Coral Cloud Resorts and the Coral Cloud Film Festival. You work in two stages. First, you update two prompt templates, `Coral Cloud FAQ Answer From Document` and `Coral Cloud FAQ Intent Router`. Each gets specific instructions and a guest question input resource, and then you activate it. Second, you edit the General FAQ subagent in Luna. You replace the existing `Answer Questions with Knowledge` action with a new action named `Answer FAQ From PDF`. That action references the flow-type action `Coral Cloud FAQ`. Finally, you save, commit and activate Luna and check the challenge, which is worth 500 points. It takes about 25 minutes and is not step-by-step, so you need to apply what you already know.

---
---

[↩️ Back to **Superbadge: Agentforce Service Agents**](../README.md) · [⬅️ Previous **2️⃣ Build a Service Agent with Agentforce Builder**](../02-build-a-service-agent-with-agentforce-builder/README.md) · [↪️ Next **4️⃣ Create the Booking Management Subagent**](../04-create-the-booking-management-subagent/README.md)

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

### 1. Goal and structure of the challenge

- Goal: configure agent Luna to deliver personalized, accurate answers about resort and film festival experiences.
- Stage 1: update the prompt templates. Stage 2: put the prompts to work by creating a new action in the existing FAQ subagent.
- The prompt templates already exist in your org with a name and description only. You add the instructions and the retriever or input.
- Flex prompts let the agent retrieve content from an FAQ file with standard resort information, and from an additional PDF about festival events.

### 2. Prompt template: Coral Cloud FAQ Answer From Document

- Paste in the provided prompt text, then insert the input resource for the guest's question after the `Guest question:` label.
- The prompt tells the model to act as a guest-services assistant for Coral Cloud Resorts and to answer ONLY from the attached document, with no outside knowledge or assumptions.
- If the answer isn't in the document, it must respond exactly: "I'm sorry, I don't have that information. Please contact the Coral Cloud front desk or concierge for help."
- It must not mention "the document", "the file" or "the PDF". It answers naturally, and the answer should be concise and friendly.

### 3. Prompt template: Coral Cloud FAQ Intent Router

- This prompt is an intent classifier. It reads the guest's question, determines its purpose, and outputs a label (token). The token lets the flow select the correct decision outcome.
- Replace the placeholder text `[Placeholder for Flow decision outcomes]` in the prompt body with the exact decision outcome names from the flow: `FILM_FESTIVAL`, `RESORT_POLICIES` and `UNCLEAR`.
- Insert the guest question input resource after the `Guest question:` label.
- `FILM_FESTIVAL` covers screenings, films, tickets and passes (including ticket refunds and exchanges), schedules, venues, VIP/gala events, filmmaker Q&A, and festival food or seating.
- `RESORT_POLICIES` covers reservations, modifying or cancelling a reservation, stay refunds, check-in/out, deposits, payment, resort fees, pets, smoking, quiet hours, occupancy, housekeeping, Wi-Fi and general resort rules.
- `UNCLEAR` is for questions that fit neither, are ambiguous, or could match both, such as a vague "what's your cancellation policy?".
- Disambiguation: classify by the SUBJECT, not the wording. "Cancel my ticket" -> `FILM_FESTIVAL`. "Cancel my reservation" -> `RESORT_POLICIES`.
- Output only the token in uppercase, with no punctuation, quotes or explanation.

### 4. Activate the prompt templates

- After updating, activate both prompt templates so the latest configurations are available for use with Luna.

### 5. Update the General FAQ subagent action

- In Luna, review the General FAQ subagent. Replace the existing action `Answer Questions with Knowledge`.
- The new action is named `Answer FAQ From PDF`. It references a flow-type action named `Coral Cloud FAQ`.
- Add a clear description of the action's purpose, configure `userQuestion` as the input, and make the `resultAnswer` output available to show in the conversation.
- The description and input/output configuration are not validated by the checker, but they are best practices that help the action work as intended.
- Save, commit and activate Luna in Agentforce Studio before checking the challenge.
- If the checker doesn't detect the active agent, wait a moment for metadata to propagate and retry. If that fails, deactivate and reactivate Luna to refresh its status.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Luna | The Agentforce agent configured in this challenge to answer guest questions for Coral Cloud Resorts. |
| Flex prompt template | A prompt template that lets the agent retrieve content, such as an FAQ file or PDF, and use it in the prompt. |
| Intent classifier | A prompt that reads a question and returns a single label (token) showing its purpose, so the flow can route it. |
| Token | The uppercase label the router returns: `FILM_FESTIVAL`, `RESORT_POLICIES` or `UNCLEAR`. |
| Flow decision outcome | A named branch in the flow's Decision element. The router's tokens must match these names exactly. |
| `Coral Cloud FAQ` | The flow-type action that the new `Answer FAQ From PDF` action references. |
| `userQuestion` / `resultAnswer` | The input and output of the flow action. The input carries the guest's question, and the output holds the answer shown in the conversation. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Paste the Answer From Document prompt text and insert the guest question input after `Guest question:`.
- [ ] Paste the Intent Router prompt text, replace the placeholder with `FILM_FESTIVAL`, `RESORT_POLICIES` and `UNCLEAR`, and insert the guest question input.
- [ ] Activate both prompt templates.
- [ ] In the General FAQ subagent, remove `Answer Questions with Knowledge`.
- [ ] Create the `Answer FAQ From PDF` action referencing the flow `Coral Cloud FAQ`, with a description, input `userQuestion`, and output `resultAnswer` shown in the conversation.
- [ ] Save, commit and activate Luna, then check the challenge.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the purpose of the Coral Cloud FAQ Intent Router prompt?

- [ ] A. Answer the guest's question from the PDF
- [x] **B. Classify the guest's question and output a single token so the flow picks the right decision outcome** ✅
- [ ] C. Translate the guest's question
- [ ] D. Create a case for the guest

**Answer:** B

> [!TIP]
>
> **Why:** The router is an intent classifier that returns one label. The flow uses that label to choose a decision outcome. The Answer From Document prompt is the one that produces the answer.

### Question 2

Which tokens must replace `[Placeholder for Flow decision outcomes]` in the router prompt?

- [x] **A. FILM_FESTIVAL, RESORT_POLICIES, UNCLEAR** ✅
- [ ] B. film, resort, other
- [ ] C. TICKETS, ROOMS, UNKNOWN
- [ ] D. YES, NO, MAYBE

**Answer:** A

> [!TIP]
>
> **Why:** The exact names of the flow's decision outcomes must be used so the returned token matches a branch: FILM_FESTIVAL, RESORT_POLICIES and UNCLEAR.

### Question 3

A guest asks, "Can I cancel my ticket?" How should the router classify it?

- [ ] A. RESORT_POLICIES
- [x] **B. FILM_FESTIVAL** ✅
- [ ] C. UNCLEAR
- [ ] D. It should explain the refund policy

**Answer:** B

> [!TIP]
>
> **Why:** Classification follows the subject, not the wording. A ticket is a festival item, so it is FILM_FESTIVAL. "Cancel my reservation" would be RESORT_POLICIES.

### Question 4

When should the router return UNCLEAR?

- [ ] A. When the question is about Wi-Fi
- [x] **B. When the question fits neither category, is ambiguous, or could match both** ✅
- [ ] C. Only when the guest question is empty
- [ ] D. For every cancellation question

**Answer:** B

> [!TIP]
>
> **Why:** UNCLEAR covers questions that fit neither category, are ambiguous, or match both. A vague "what's your cancellation policy?" is an example. Cancellation questions that name a ticket or a reservation are not UNCLEAR.

### Question 5

What should the Answer From Document prompt do if the answer is not in the document?

- [ ] A. Use general knowledge
- [ ] B. Guess based on similar content
- [x] **C. Respond exactly with the apology message directing the guest to the front desk or concierge** ✅
- [ ] D. Return UNCLEAR

**Answer:** C

> [!TIP]
>
> **Why:** The prompt restricts the model to the document and gives a fixed fallback message. This prevents hallucinated answers.

### Question 6

Where do you insert the guest question input resource in both prompts?

- [ ] A. At the very top
- [x] **B. After the `Guest question:` label** ✅
- [ ] C. Inside the rules list
- [ ] D. In the template description

**Answer:** B

> [!TIP]
>
> **Why:** The provided text ends with the `Guest question:` label, and the input resource goes right after it.

### Question 7

Which are true about the new action in the General FAQ subagent? Select all that apply.

- [x] **A. It is named `Answer FAQ From PDF`** ✅
- [x] **B. It references the flow action `Coral Cloud FAQ`** ✅
- [x] **C. It replaces `Answer Questions with Knowledge`** ✅
- [ ] D. It uses `resultAnswer` as the input

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The new action replaces the knowledge action and references the flow. `userQuestion` is the input and `resultAnswer` is the output, so the last option is wrong.

### Question 8

Which input and output should be configured on the action?

- [ ] A. Input `resultAnswer`, output `userQuestion`
- [x] **B. Input `userQuestion`, output `resultAnswer` available to show in the conversation** ✅
- [ ] C. No input, output `userQuestion`
- [ ] D. Input and output both `resultAnswer`

**Answer:** B

> [!TIP]
>
> **Why:** The guest's question is passed in as `userQuestion`, and the flow's `resultAnswer` is shown to the guest. These settings aren't validated, but they are best practice.

### Question 9

What should you do before checking the challenge if the checker doesn't detect Luna as active?

- [ ] A. Delete the agent
- [x] **B. Wait for metadata to propagate and retry. If it still fails, deactivate and reactivate Luna** ✅
- [ ] C. Recreate the prompt templates
- [ ] D. Change the org

**Answer:** B

> [!TIP]
>
> **Why:** There can be a brief delay while metadata propagates. Reactivating Luna refreshes its status.

### Question 10

After editing the two prompt templates, what must you do before they are available to Luna?

- [ ] A. Nothing
- [x] **B. Activate both prompt templates** ✅
- [ ] C. Delete the old versions
- [ ] D. Export them as PDF

**Answer:** B

> [!TIP]
>
> **Why:** The prompt templates must be activated so the latest configurations can be used with Luna.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | B |
| 5 | C |
| 6 | B |
| 7 | A, B, C |
| 8 | B |
| 9 | B |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Improve FAQ Prompt Templates](https://trailhead.salesforce.com/content/learn/superbadges/superbadge-agentforce-service-agents/improve-faq-prompt-templates)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Superbadge: Agentforce Service Agents**](../README.md) · [⬅️ Previous **2️⃣ Build a Service Agent with Agentforce Builder**](../02-build-a-service-agent-with-agentforce-builder/README.md) · [↪️ Next **4️⃣ Create the Booking Management Subagent**](../04-create-the-booking-management-subagent/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
