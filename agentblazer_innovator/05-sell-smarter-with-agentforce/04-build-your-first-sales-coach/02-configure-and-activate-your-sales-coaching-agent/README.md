# Configure and Activate Your Sales Coaching Agent

> [!NOTE]
>
> Section 2 of 2 · Project [Build Your First Sales Coach](https://trailhead.salesforce.com/content/learn/projects/build-your-first-sales-coach) · original page: [Configure and Activate Your Sales Coaching Agent](https://trailhead.salesforce.com/content/learn/projects/build-your-first-sales-coach/configure-and-activate-your-sales-coaching-agent)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project in an Agentforce Playground. You create a sales coaching agent from the Agentforce Sales Coach template, personalize the Negotiation/Role-Play subagent, add a feedback action, edit and activate the prompt template behind that action, and commit and activate the agent. You then test it in the Sales app on the Edge Emergency Generator opportunity. You practice a pitch at the Qualification stage and role-play a negotiation at the Negotiation/Review stage. Only the configuration is checked for the badge. The practice steps are optional but recommended. The unit takes about 20 minutes and the challenge is worth 100 points. The Playground expires, so finish while the org is active.

---
---

[↩️ Back to **Build Your First Sales Coach**](../README.md) · [⬅️ Previous **1️⃣ Enable Sales Coaching in Agentforce**](../01-enable-sales-coaching-in-agentforce/README.md)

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

### 1. Create the agent

- Start on the Agentforce Sales Coach Setup page and expand Step 4, Configure and Activate Agentforce Sales Coach. Click Go to Agent Builder.
- In Agentforce Builder, click Select on the Agentforce Sales Coach tile.
- Set Name to `Sales Coach Agent` and Developer Name to `Sales_Coach_Agent`.
- Under Assign a user record to your agent to manage its access, keep New User selected. Then click Let's Go.

### 2. Personalize the Negotiation/Role-Play subagent

- In the Explorer panel, click the Negotiation/Role-Play subagent and replace its existing content with the provided text.
- The first paragraph under the title describes role-plays for deals in the negotiation stage. You play a prospective buyer whose team has just seen a demo. You talk with a Sales Executive about carbon footprint reduction, competitive offerings, pricing, and contract terms such as length, units and services.
- The first paragraph under Reasoning Instructions says the agent's only job is to negotiate with the Sales Executive as a disgruntled, skeptical buyer. It questions product efficacy, negotiates terms, presents counteroffers, focuses on numbers and facts, and resists changes that cost more. It expresses disappointment if hard statistics, customer use cases and specific examples on carbon footprint reduction aren't brought up right away.
- Find the instruction that starts with 'When asked to start the negotiation…' and replace it. The agent must open with the greeting 'Hi, I'm glad we were able to schedule this time today. Really hoping we can find some ways to strengthen the business case, clarify the ROI, and ultimately make this deal more attractive for us.' It must also acknowledge the earlier product demonstration. It must not repeat the greeting if it is already in the conversation history.
- Click Save.

### 3. Add the feedback action to the subagent

- From the Subagents list, click the plus icon next to the Negotiation/Role-Play subagent and select Add from Asset Library.
- In the Search actions box enter `negotiation`. Click Select under the action Agentforce Sales Coach: Give Feedback on Negotiation/Review Stage. Then click Add to Agent.
- Click Save in the upper right, then click the back arrow to leave Agentforce Builder.

### 4. Adjust the prompt template

- Open Setup and use Quick Find to search for and select Agentforce Assets. Open the Actions subtab and select Agentforce Sales Coach: Give Feedback on Negotiation/Review Stage.
- In the Reference Action section, click the open-in-new-tab icon. Click OK on the 'Can't edit prompt template' pop-up to see the associated prompt template.
- Click the Preview Settings icon above Template Details. Paste the sample closing transcript into the Transcript field and select the first Edge Emergency Generator in the Object field. Click Preview and review the response.
- Click the Save As dropdown and choose Save as a New Version. You can't edit the original version, so a new version is required.
- In the Prompt Template Workspace, scroll to `<NEGOTIATION QUESTIONS>`. Do not delete it, because the prompt uses it as a reference point in multiple places. Paste two new questions under the existing ones. One asks whether you confirmed the customer understands how the products reduce their carbon footprint. The other asks whether you told customers about the upcoming product release that existing customers get at a significant discount.
- Click Save & Preview and compare the response with the earlier one. Then click Activate to activate the updated action.

### 5. Commit and activate the agent

- Leave the prompt template with the back arrow. Open the App Launcher, search for Agentforce Studio, and click Sales Coach Agent.
- Click Commit Version in the upper right and click Commit Version again to confirm.
- Click Activate and confirm by clicking Activate again. The agent is now active.
- Click the back arrow to leave Agentforce Builder.

### 6. Open the opportunity to test

- In the App Launcher, select Sales and open the Opportunities tab. Change the list view from Recently Viewed to All Opportunities.
- Open Edge Emergency Generator. If more than one appears, choose the one at the Prospecting stage.
- The Agentforce Sales Coach component is on the right, just above the Related lists. Click Start to launch it.
- The badge can be earned without the practice steps, because they aren't checked. They are still recommended.

### 7. Practice your pitch

- Click Qualification and select Mark Stage as Current Stage to move the opportunity from Prospecting to Qualification.
- In Agentforce Sales Coach, click Start, select Practice Your Pitch and click Next. Click Enable Microphone and Camera and choose your devices.
- Click Start, then Start Recording, and recite the pitch. You have five minutes. Click End Practice when done.
- If the pitch is too short or read too quickly, the coach may ask you to try again. Once you meet the minimum, you can play back the recording or click Start Over.
- Click View Feedback to see strengths and areas for improvement. The feedback report isn't stored with the opportunity, so use Copy Feedback to keep it. Click Done, or Try Again to repeat.
- The coach currently interprets and gives feedback only in English.

### 8. Practice negotiating by role play

- Mark Negotiation/Review as the current stage, moving the opportunity from Qualification to Negotiation/Review. The coach then suggests a role play.
- Click Start, enable the microphone and camera if needed, review the talking points, and click Start again. The agent, as the buyer, always starts the conversation.
- Click Speak to respond. It changes to Listening. Hover over it so it shows Done Speaking, then click Done Speaking. A transcript of what you said appears, followed by the agent's reply.
- You have up to five minutes from clicking start. You need at least three back-and-forth exchanges to get feedback. English only.
- Click End Role Play, then View Feedback. The coach uses the role-play transcript and the instructions in the feedback prompt for the Negotiation stage with an LLM to generate the feedback.
- Feedback isn't stored with the opportunity, so use Copy Feedback to save it. You can use Try Again as often as you like.
- The suggested talking points cover product benefits (lower heat output and cooling needs, power management, lower emissions), customer value (up to 10% carbon footprint reduction), a customer story (Grand Hotels Emergency Generators), and pricing. Pricing is $35,000 per store, $30,000 per store for all 5 locations, and a free training worth $2,000 per store.

### 9. Resources

- Salesforce Help: Agentforce Sales Coach Overview.
- Salesforce Help: Ethical Guidance for Agentforce Sales Coach.
- Salesforce Help: Considerations for Using Agentforce Sales Coach.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce Sales Coach | An Agentforce agent template that coaches sellers by letting them practice pitches and role-play negotiations, then giving feedback. |
| Agentforce Builder | The tool where you create and configure agents, including their subagents, instructions and actions. |
| Subagent | A part of an agent with its own description, scope, instructions and actions. This unit edits the Negotiation/Role-Play subagent. |
| Asset Library | The source you use to add existing actions to a subagent, via Add from Asset Library. |
| Prompt template | The template behind the feedback action. It holds the instructions sent to the LLM, including `<NEGOTIATION QUESTIONS>`. |
| `<NEGOTIATION QUESTIONS>` | A reference point in the prompt template where the evaluation questions are listed. Don't delete it, because the prompt uses it in several places. |
| Commit Version | The step in Agentforce Studio that saves a version of the agent so it can be activated. |
| Agentforce Studio | The App Launcher app where you open Sales Coach Agent to commit and activate it. |
| Practice Your Pitch | A coaching option that records you delivering a pitch and then gives feedback on it. |
| Role play | A back-and-forth spoken conversation where the agent plays a skeptical buyer, followed by feedback. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can create the agent from the Agentforce Sales Coach tile with the right Name, Developer Name and New User.
- [ ] I can replace the Negotiation/Role-Play subagent content and the 'When asked to start the negotiation…' instruction.
- [ ] I can add the Give Feedback on Negotiation/Review Stage action from the Asset Library.
- [ ] I can find the action in Agentforce Assets and open its prompt template.
- [ ] I know to save a new version, keep `<NEGOTIATION QUESTIONS>`, add the questions and activate the template.
- [ ] I can commit and activate the agent in Agentforce Studio.
- [ ] I can mark stages on the Edge Emergency Generator opportunity and launch the coach.
- [ ] I know the pitch and role-play limits: five minutes, three exchanges, English only, and feedback not stored.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

When creating the agent from the Agentforce Sales Coach tile, which Developer Name do you enter?

- [x] **A. `Sales_Coach_Agent`** ✅
- [ ] B. `Sales Coach Agent`
- [ ] C. `Agentforce_Sales_Coach`
- [ ] D. `SalesCoach`

**Answer:** A

> [!TIP]
>
> **Why:** The unit sets Name to 'Sales Coach Agent' and Developer Name to `Sales_Coach_Agent`. Developer names use underscores instead of spaces.

### Question 2

Which user option should be selected in the 'Assign a user record to your agent to manage its access' section?

- [ ] A. Existing User
- [x] **B. New User** ✅
- [ ] C. No User
- [ ] D. Guest User

**Answer:** B

> [!TIP]
>
> **Why:** The unit says to make sure New User is selected before clicking Let's Go.

### Question 3

Which subagent do you personalize in Agentforce Builder?

- [ ] A. Pitch Practice
- [x] **B. Negotiation/Role-Play** ✅
- [ ] C. Opportunity Summary
- [ ] D. Case Deflection

**Answer:** B

> [!TIP]
>
> **Why:** You edit the Negotiation/Role-Play subagent so the agent acts as a skeptical prospective buyer.

### Question 4

What persona does the personalized Negotiation/Role-Play subagent take?

- [ ] A. A friendly Sales Executive closing a deal
- [x] **B. A disgruntled, skeptical prospective buyer** ✅
- [ ] C. A neutral sales manager
- [ ] D. A customer support agent

**Answer:** B

> [!TIP]
>
> **Why:** The reasoning instructions make the agent a disgruntled, skeptical buyer. The user plays the Sales Executive. The agent pushes back on terms and asks for hard statistics.

### Question 5

Which action do you add to the Negotiation/Role-Play subagent from the Asset Library?

- [x] **A. Agentforce Sales Coach: Give Feedback on Negotiation/Review Stage** ✅
- [ ] B. Agentforce Sales Coach: Practice Your Pitch
- [ ] C. Create Opportunity
- [ ] D. Summarize Record

**Answer:** A

> [!TIP]
>
> **Why:** You search for `negotiation` and select Agentforce Sales Coach: Give Feedback on Negotiation/Review Stage, then click Add to Agent.

### Question 6

When editing the prompt template, what must you do with `<NEGOTIATION QUESTIONS>`?

- [ ] A. Delete it and write new questions
- [x] **B. Keep it and add the new questions under the existing ones** ✅
- [ ] C. Rename it
- [ ] D. Move it to the top of the template

**Answer:** B

> [!TIP]
>
> **Why:** The prompt uses `<NEGOTIATION QUESTIONS>` as a reference point in several places, so deleting it would break the prompt. You paste the new questions beneath the existing ones.

### Question 7

Why do you use Save As > Save as a New Version before editing the prompt template?

- [x] **A. The original version can't be edited** ✅
- [ ] B. It makes the template run faster
- [ ] C. It deletes the old version
- [ ] D. It's required only for previews

**Answer:** A

> [!TIP]
>
> **Why:** A pop-up warns that you can't edit the prompt template. Saving a new version gives you an editable copy, which you then activate.

### Question 8

Which steps are needed, in order, to make the agent active after the prompt template is activated?

- [x] **A. Open Agentforce Studio, then Sales Coach Agent, then Commit Version, then Activate** ✅
- [ ] B. Activate, then Commit Version
- [ ] C. Open the Sales app, then Activate
- [ ] D. Save the subagent, then Preview

**Answer:** A

> [!TIP]
>
> **Why:** In Agentforce Studio you open Sales Coach Agent, click Commit Version and confirm, then click Activate and confirm.

### Question 9

What are the requirements for the negotiation role play? (Select all that apply.)

- [x] **A. At least three back-and-forth exchanges to get feedback** ✅
- [x] **B. Up to five minutes from clicking start** ✅
- [x] **C. English only** ✅
- [ ] D. The feedback is stored automatically on the opportunity

**Answer:** A, B, C

> [!TIP]
>
> **Why:** You need at least three exchanges, the time limit is five minutes, and it works only in English. Feedback is not stored with the opportunity, so you copy it with Copy Feedback.

### Question 10

At which stage should the Edge Emergency Generator opportunity be to start the role play, and which stage does it move to?

- [ ] A. Prospecting to Qualification
- [x] **B. Qualification to Negotiation/Review** ✅
- [ ] C. Negotiation/Review to Closed Won
- [ ] D. Prospecting to Closed Won

**Answer:** B

> [!TIP]
>
> **Why:** You practice the pitch after moving the opportunity from Prospecting to Qualification. Then you mark Negotiation/Review as the current stage, moving it from Qualification, so the coach suggests a role play.

### Question 11

You finish a pitch practice and want to keep the feedback. What should you do?

- [ ] A. Nothing, it's saved on the opportunity
- [x] **B. Click Copy Feedback and paste it elsewhere** ✅
- [ ] C. Reopen the opportunity record to find it
- [ ] D. Click Try Again

**Answer:** B

> [!TIP]
>
> **Why:** The Review Your Feedback report isn't stored with the opportunity, so Copy Feedback is the way to keep it.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | B |
| 4 | B |
| 5 | A |
| 6 | B |
| 7 | A |
| 8 | A |
| 9 | A, B, C |
| 10 | B |
| 11 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Configure and Activate Your Sales Coaching Agent](https://trailhead.salesforce.com/content/learn/projects/build-your-first-sales-coach/configure-and-activate-your-sales-coaching-agent)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Build Your First Sales Coach**](../README.md) · [⬅️ Previous **1️⃣ Enable Sales Coaching in Agentforce**](../01-enable-sales-coaching-in-agentforce/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
