# Customize Sales Cloud Coach

> [!NOTE]
>
> Section 3 of 3 · Module [Agentforce Sales Coach Setup and Customization](https://trailhead.salesforce.com/content/learn/modules/agentforce-for-sales-coaching-setup-and-customization) · original page: [Customize Sales Cloud Coach](https://trailhead.salesforce.com/content/learn/modules/agentforce-for-sales-coaching-setup-and-customization/customize-your-sales-coach-agent)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how to customize Agentforce Sales Coach after you've created it. Sales Coach works out of the box for first pitches, initial customer discovery, negotiations, objections and proposals. You can tailor two things: the Role-Play subagent (Topics and Instructions, edited in Agentforce Builder) and the Feedback prompts (edited in Prompt Builder). The unit walks through a competitor example ("ClearTech") for both. It then covers prompt-writing best practices: section labels, null data, the word "within", and wording that gets the LLM to comply. It also covers a prompt template and how to test prompts, Topics and Instructions. It takes about 15 minutes.

---
---

[↩️ Back to **Agentforce Sales Coach Setup and Customization**](../README.md) · [⬅️ Previous **2️⃣ Enable and Set Up Sales Cloud Coach**](../02-enable-and-set-up-sales-cloud-coach/README.md)

---
---

## 📋 Table of Contents

- [🧠 Key Learnings](#-key-learnings)
- [📖 Glossary](#-glossary)
- [💻 Code Examples](#-code-examples)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [📝 Quiz](#-quiz)
- [🔑 Answer Key](#-answer-key)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🧠 Key Learnings

### 1. What you can customize

- Sales Coach is optimized out of the box for first pitches, initial customer discovery, negotiations, objections and proposals.
- Customization makes sure reps get actionable insights and relevant feedback that fit your team's needs.
- The two out-of-the-box areas you modify are the Role-Play subagent (Topics and Instructions) and the Feedback prompts (prompt templates in Prompt Builder).
- In Role-Play scenarios you only need to update Topics and Instructions.

### 2. Customizing Role-Play (Topics and Instructions)

- Path: gear icon > Setup > Quick Find `Agentforce Agents` > click Agentforce Sales Coach > Open in Builder.
- Click Deactivate (top right). You must deactivate the agent before you can edit it.
- In Topic Details, select the Topic, for example `Agentforce Sales Coach: Opportunity Coaching` for role-playing a buyer on an Opportunity in the Negotiation stage.
- The out-of-the-box Description, Scope and Instructions still apply in this example. You just add one competitor-specific instruction: click Add Instructions, enter the text, click Save, then click Activate.
- The example instruction makes the buyer mention the competitor ClearTech's better pricing and features, check that the seller's product is still the right fit, ask for a feature comparison and push for a better deal.

### 3. Best practices for Topics and Instructions

- Many instructions use conditional (If, Then) or imperative (Never, Instead) structures. Example: 'If the user does not specify a deal stage, ask for the current status of the deal.' Another: 'Never ask the user for an ID. Instead, use the name or ask for the name of the record to use IdentifyRecordByName to get the ID to call other functions.'
- Use specific label names or the exact syntax used within an action, so the LLM understands naming schemes and which function to call.
- An OffTopic subagent exists and cannot be disabled.
- Instructions might need to be repeated across Topics if an Action appears in multiple Topics.
- Instructions belong to the Topic level, not the Action level, even if you write many of them because you tested a specific Action.

### 4. Customizing Feedback prompts

- Path: gear icon > Setup > Quick Find `Prompt Builder` > select the prompt to edit. Many out-of-the-box prompts are provided.
- Click Deactivate (required before editing), then Save As > Save as a New Version.
- Edit the content in the Prompt Template Workspace. The example works in the `Get Negotiation/Review Stage Feedback` prompt.
- The example adds a goal to differentiate the product from competitors, a `COMPETITOR_HANDLING_CHECKLIST` (acknowledge the competitor without dismissing concerns, highlight differentiators, reframe around customer priorities, handle objections confidently and professionally), a Coaching Opportunity and a Coaching Task.
- It grounds the prompt in CRM data with merge fields such as `{!$User.FirstName}`, `{!$Input:Opportunity.Account.Name}`, `{!$Input:Opportunity.StageName}`, `{!$Input:Opportunity.Amount}`, `{!$Input:Opportunity.Probability}`, `{!$Input:Opportunity.NextStep}`, `{!$Input:Opportunity.HasOverdueTask}` and `{!$Input:Transcript}`.
- The required output has sections: Deal Summary (100 words or less), Key Strengths, Areas for Improvement and Next Steps (minimum two, maximum four, as an unordered list).
- The prompt also checks whether a Next Step exists in the system. If none, remind the rep that Next Steps help them manage deals and give managers visibility. If one exists, restate it and evaluate it against the deal stage.
- Style rules in the example: second person ('you', 'your') and no more than 400 words.

### 5. Best practices for customizing prompts

- Determine the section label: it tells the model where to look, keeps it from getting confused, and delimiters help when an instruction is long.
- Required vs. operational fields: be careful with data that might be null. Provide default values or guardrails. For data that may be null, don't tell the LLM to use a specific key. Use terms that cover all relevant information, or a label that includes the data in those sections.
- Use 'within' to contain output length, because it helps the model understand scope or boundaries. Example: 'Generate a persuasive sales pitch for a new product within 50 words, highlighting its key benefits and unique selling points.'
- To get the output you expect: for Role Play, add a Topic Instruction if none handles the issue you see; use 'must' to express obligation; add 'strictly' after 'must' for a stronger command; use an imperative verb followed by a direct object; use you + modal must + imperative verb (naming 'you' stresses that the LLM is being commanded); use 'always' so the LLM provides the information even when some element is missing.

### 6. Prompt template structure

- Objective/Goal: the specific outcome you want the Coach to achieve.
- Grounding Data: all the relevant CRM context.
- Instructions: describe the audience and scenario with evaluation criteria.
- Expected Output: what ideal feedback should look like.
- Guidelines for output style: instructions for clarity and consistency in messaging.
- Task closing: a closing statement for the agent.

### 7. Testing your customizations

- Testing is the final task. It confirms the Topic, Instruction or prompt behaves as you want.
- Prompt testing: Setup > Prompt Builder > select the prompt > above the Template Settings panel click the Preview Settings icon > Test Inputs > paste in a transcript > select an Opportunity > click Preview > review the Response section. Adjust and re-preview as often as needed.
- The sample transcript is a seller (Chris) and buyer (Jamie) discussing ClearTech's pricing and reporting dashboard in the negotiation stage.
- Topics and Instruction testing: Setup > Quick Find `Agentforce Sales Coach` > Open in Builder > select the Topic > enter a test message in the Conversation Preview panel on the right. Example: 'Let's do role play. Customer Account name is Virtuoso. The Sales Executive's name is Samantha. The opportunity stage is: negotiation. Opportunity amount is: $52,000.'
- The middle panel shows which Actions and Instructions were invoked. Adjust or add Instructions until the response is right.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce Sales Coach | An Agentforce agent that helps sales reps practice through role-play and get feedback on their selling conversations. |
| Topic | A subagent area in Agentforce Builder, such as `Agentforce Sales Coach: Opportunity Coaching`, with a Description, Scope and Instructions. |
| Instruction | A directive written at the Topic level (not the Action level) that guides how the LLM behaves. |
| Action | A function the agent can call. Instructions may need repeating across Topics if the Action appears in several. |
| OffTopic subagent | A subagent that handles out-of-scope requests. It cannot be disabled. |
| Agentforce Builder | The tool where you edit the agent's Topics and Instructions and test them in the Conversation Preview panel. The agent must be deactivated to edit it. |
| Prompt Builder | The Setup tool where you edit and test prompt templates, such as the Feedback prompts. |
| Save as a New Version | The option under Save As in Prompt Builder that you use to save edits to a deactivated prompt as a new version. |
| Prompt Template Workspace | The area of Prompt Builder where you edit the prompt content. |
| Test Inputs | A Preview Settings option in Prompt Builder where you enter a transcript to test a prompt. |
| Conversation Preview | The panel on the right in Agentforce Builder where you test Topics and Instructions. |
| Grounding data | Relevant CRM context, supplied through merge fields, that anchors the prompt in real record data. |
| Delimiters | Markers that separate sections of a long prompt so the model knows where to look. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Role-Play instruction added to the Opportunity Coaching Topic

```text
Mention that the competitor “ClearTech” has better pricing and competitive features. Always ensure the product the seller is offering is still the right fit for you. Ask for feature comparison, and try to get a better deal.
```

### Prompt template skeleton for a custom Feedback prompt

```text
Objective/Goal: [What specific outcome do you want your Coach to achieve?]
Grounding Data: [Provide all the relevant CRM context to your Coach.]
Instructions: [Describe the audience and the scenario with evaluation criteria]
Expected Output: [Provide what the ideal feedback from Coach should look like.]
Guidelines for output style: [Provide instructions to ensure clarity and consistency in messaging.]
Task closing: [Provide closing statement for the agent]
```

### Grounding lines from the Negotiation/Review Stage Feedback prompt

```text
You are a Sales Manager coaching Sales Executive {!$User.FirstName}
They are working on a deal with Customer: {!$Input:Opportunity.Account.Name}
The deal is currently in stage {!$Input:Opportunity.StageName}
Industry of the Customer: {!$Input:Opportunity.Account.Industry}
The expected probability percentage the deal closes: {!$Input:Opportunity.Probability}
Here’s the Transcript: {!$Input:Transcript}
```

### Test message for Role-Play Topics in Conversation Preview

```text
Let’s do role play. Customer Account name is Virtuoso. The Sales Executive’s name is Samantha. The opportunity stage is: negotiation. Opportunity amount is: $52,000.
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can name the two things customized in this unit: Role-Play Topics/Instructions and Feedback prompts.
- [ ] I can describe the path to Agentforce Builder and why you must Deactivate before editing, then Activate after saving.
- [ ] I know Instructions are set at the Topic level, not the Action level, and may be repeated across Topics.
- [ ] I know the OffTopic subagent cannot be disabled.
- [ ] I can describe the steps to edit a Feedback prompt: Prompt Builder, Deactivate, Save as a New Version, then edit.
- [ ] I can explain the best practices: section labels and delimiters, null-data handling, 'within', and 'must strictly', 'always' and imperative verbs.
- [ ] I can list the six parts of the prompt template.
- [ ] I know how to test a prompt (Test Inputs, transcript, Preview) and a Topic (Conversation Preview).
- [ ] I can answer both knowledge-check questions: 'within' = True, and Actions as the customization feature.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

True or false: Using the preposition “within” helps the prompt model to understand scope or boundaries.

- [x] **A. True** ✅
- [ ] B. False

**Answer:** A

> [!TIP]
>
> **Why:** True. 'Within' sets boundaries on the output, for example 'within 50 words', which helps contain the length of the model's response.

### Question 2

Which of these is a key feature that’s used to customize Sales Coach?

- [ ] A. Lists
- [x] **B. Actions** ✅
- [ ] C. Terminology
- [ ] D. Performance

**Answer:** B

> [!TIP]
>
> **Why:** Actions are the key feature here. The unit says you adjust Instructions, Actions and Topics to customize the agent. Lists, Terminology and Performance are not customization features it names.

### Question 3

What must you do before you can edit the Agentforce Sales Coach agent in Agentforce Builder?

- [ ] A. Delete the agent
- [x] **B. Deactivate the agent** ✅
- [ ] C. Clone the agent
- [ ] D. Disable the OffTopic subagent

**Answer:** B

> [!TIP]
>
> **Why:** You must click Deactivate to edit the agent, then Activate it again after saving. The OffTopic subagent cannot be disabled, so that option is also wrong.

### Question 4

Where do you customize the Feedback prompt such as Get Negotiation/Review Stage Feedback?

- [x] **A. Prompt Builder** ✅
- [ ] B. Flow Builder
- [ ] C. Quick Find for Agentforce Agents > Topic Details
- [ ] D. Process Builder

**Answer:** A

> [!TIP]
>
> **Why:** Feedback prompts are edited in Prompt Builder. Topic Details in Agentforce Builder is where Role-Play Topics and Instructions are edited.

### Question 5

Which statements about Instructions and Topics are true? (Select all that apply.)

- [x] **A. Instructions are related at the Topic level, not the Action level** ✅
- [ ] B. The OffTopic subagent can be disabled if not needed
- [x] **C. Instructions might need to be repeated across Topics if an Action appears in multiple Topics** ✅
- [x] **D. Exact label names or syntax from an action can help the LLM know which function to call** ✅

**Answer:** A, C, D

> [!TIP]
>
> **Why:** The OffTopic subagent cannot be disabled. The other three statements come directly from the best practices.

### Question 6

Which phrasing follows the unit's guidance for getting a stronger, clearer command from the LLM?

- [ ] A. Maybe try to include pricing
- [x] **B. You must strictly include pricing** ✅
- [ ] C. Pricing could be included
- [ ] D. It would be nice to include pricing

**Answer:** B

> [!TIP]
>
> **Why:** Use you + modal 'must' + an imperative verb, and add 'strictly' after 'must' for a stronger command. The other options are weak or optional.

### Question 7

A prompt uses a field that may be null. What does the unit recommend?

- [ ] A. Instruct the LLM to always use that specific key
- [x] **B. Provide default values or guardrails, and guide the LLM with terms that encompass all relevant information instead of a specific key** ✅
- [ ] C. Remove all grounding data
- [ ] D. Make every field required

**Answer:** B

> [!TIP]
>
> **Why:** Be mindful of null data. Provide defaults or guardrails, and avoid telling the LLM to use a specific key for data that might be missing.

### Question 8

Which are parts of the recommended prompt template? (Select all that apply.)

- [x] **A. Objective/Goal** ✅
- [x] **B. Grounding Data** ✅
- [x] **C. Expected Output** ✅
- [x] **D. Task closing** ✅
- [ ] E. Billing schedule

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The template has Objective/Goal, Grounding Data, Instructions, Expected Output, Guidelines for output style and Task closing. A billing schedule is not part of it.

### Question 9

How do you test a customized Topic or Instruction?

- [x] **A. Enter a test message in the Conversation Preview panel in Agentforce Builder and review the invoked Actions and Instructions** ✅
- [ ] B. Use Test Inputs in Prompt Builder with a transcript
- [ ] C. Wait for reps to give feedback in production
- [ ] D. Run a report on Opportunities

**Answer:** A

> [!TIP]
>
> **Why:** Topics and Instructions are tested in Conversation Preview in Agentforce Builder, where the middle panel shows which Actions and Instructions were invoked. Test Inputs with a transcript is for testing prompts in Prompt Builder.

### Question 10

What is the instruction 'Use “always” to ensure the LLM provides the information' meant to do?

- [ ] A. Limit the output to 50 words
- [x] **B. Make the LLM provide the information even if the output is missing some element you want** ✅
- [ ] C. Disable the OffTopic subagent
- [ ] D. Switch the prompt to second person

**Answer:** B

> [!TIP]
>
> **Why:** 'Always' makes sure the LLM provides the information regardless of whether the output is missing some element you want. 'Within' is what limits length.

### Question 11

In Prompt Builder, what must you do after deactivating a prompt and before editing its content?

- [x] **A. Click Save As and select Save as a New Version** ✅
- [ ] B. Delete the prompt
- [ ] C. Activate the prompt
- [ ] D. Open the prompt in Agentforce Builder

**Answer:** A

> [!TIP]
>
> **Why:** After deactivating the prompt, you use Save As > Save as a New Version, then edit the content in the Prompt Template Workspace.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | B |
| 4 | A |
| 5 | A, C, D |
| 6 | B |
| 7 | B |
| 8 | A, B, C, D |
| 9 | A |
| 10 | B |
| 11 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Customize Sales Cloud Coach](https://trailhead.salesforce.com/content/learn/modules/agentforce-for-sales-coaching-setup-and-customization/customize-your-sales-coach-agent)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Sales Coach Setup and Customization**](../README.md) · [⬅️ Previous **2️⃣ Enable and Set Up Sales Cloud Coach**](../02-enable-and-set-up-sales-cloud-coach/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
