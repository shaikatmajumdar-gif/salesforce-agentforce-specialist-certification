# Explore the New Agent Builder

> [!NOTE]
>
> Section 1 of 1 · Module [New Agentforce Builder: Quick Look](https://trailhead.salesforce.com/content/learn/modules/new-agentforce-builder-quick-look) · original page: [Explore the New Agent Builder](https://trailhead.salesforce.com/content/learn/modules/new-agentforce-builder-quick-look/explore-the-new-agentforce-builder)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces the new Agentforce Builder, the reimagined tool for creating and configuring AI agents in Agentforce Studio. It explains what is different from the legacy builder (more determinism, Agent Script, built-in Agentforce assistance, a flatter file-based interface, and powerful previews). It then covers how to open the builder, create an agent, the main parts of the builder layout, customizing assets in Canvas or Script view, testing with Simulate and Live Test, and saving, committing and activating agent versions.

---
---

[↩️ Back to **New Agentforce Builder: Quick Look**](../README.md)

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

### 1. What is new in the Agentforce Builder

- The new builder was reimagined from the ground up to help you create agents that are more predictable and reliable. It adds to the legacy builder, which offered a no-code/low-code interface.
- More determinism: the Atlas reasoning engine was upgraded with a graph-based, more structured approach. Previously all agent behavior was subject to interpretation by a large language model (LLM). Now the agent can follow a defined, predictable path when needed.
- Programmatic control: Agent Script is the new language. It combines natural-language flexibility with the reliability of programmatic expressions. You build in natural language in Canvas view, or toggle to Script view for the scripting language with syntax highlighting and real-time validation.
- Built-in assistance: Agentforce is embedded in the UI. You tell it what you want the agent to do and it converts your request into Agent Script. You can create, test, troubleshoot and refine with its help.
- Improved UI: navigation is simpler, flatter and more transparent, with a file-based explorer. This makes it easier to copy, paste and reuse an agent's metadata.
- Powerful previews: you can simulate and test conversations and get detailed tracing and debugging, including interaction summaries and the steps the agent performed.

### 2. Accessing the builder and creating an agent

- The new builder lives in Agentforce Studio, the central hub for creating, customizing, testing, managing and monitoring AI agents.
- To get there: open the App Launcher, search for and select Agentforce Studio, and if you don't see the All Agents page, click Agents.
- From the Agents page you can open an existing agent or click New Agent to create one.
- When creating an agent, describe what it should do: its role, the type of company it works for, the tasks it should complete, and any other critical information. Submit the prompt to start creating the agent.
- Agentforce may ask follow-up questions. Answer them to flesh out the agent, or click Skip Ahead to start from scratch and fill in all details yourself.
- Once it has enough information, Agentforce creates the agent and adds agent details, subagents and more.

### 3. Layout of the new builder

- Explorer (1): view and navigate all elements and assets of the agent, including subagents and their actions, in one place.
- Canvas (2): a document-style editor used to modify the agent or view its details.
- Preview (3): test the agent by entering utterances. For each message you can see a summary of the agent's reasoning and behavior.
- Canvas/Script (4): switch between the natural-language Canvas and the code-based Script views.
- Agentforce Assistant (5): ask or direct the assistant to help you build and debug the agent.
- Save (6): saves the current version of the agent.
- Commit Version (7): saves a snapshot of the current version's metadata and locks it so you can activate the agent or create a new draft from that version.

### 4. Customizing your agent: Canvas and Script views

- Use the Explorer panel to select existing assets to modify or to create new ones.
- Customizations include: editing agent settings (name, description, system messages, languages); creating, editing and removing subagents and instructions; creating, editing and removing actions; and creating and managing variables.
- Assets open in Canvas view by default. Canvas is a low-code view that summarizes Agent Script into easily understandable blocks.
- Canvas offers inline actions as shortcuts for adding deterministic logic such as if/else conditionals, and a resource picker for subagents, actions and variables.
- Switch to Script view for pro-code control using the scripting language.
- Configuration and edits are consistent across both views. When you edit in Canvas with natural language, the builder writes Agent Script in the background so the views stay in sync.

### 5. Testing your agent

- Click Preview to open the Preview panel, which has two modes: Simulate and Live Test.
- Simulate mode is a risk-free space that validates the agent's configuration without checking permissions, running actions or affecting your data.
- Live Test mode runs actions and makes changes in your org so you see how the agent performs when active.
- Interaction details for current and past messages give a high-level overview of the agent's reasoning, with AI-generated explanations.
- Use trace to dig into the steps the agent performed, and ask Agentforce to help explain behavior at any step.
- You can track the values of all agent variables throughout the conversation, review the time elapsed for each sub-process to reduce latency, and chat with Agentforce to update the agent based on preview findings.

### 6. Saving, committing and versioning

- The lifecycle starts with an editable draft. Click Save to save changes; the draft can be edited repeatedly but is not live.
- When satisfied, click Commit Version to save a final snapshot.
- After committing, you can activate the version to make the agent live for customers or employees.
- Only one version can be live at a time. Activating a new version automatically switches off the old one.
- To change a committed agent, save it as a new draft to start over.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce Builder | The tool for creating, customizing, testing and versioning AI agents; the new version is more deterministic and uses Agent Script. |
| Agentforce Studio | The central hub, found via the App Launcher, for creating and managing AI agents; the new builder's home. |
| Atlas reasoning engine | The agent reasoning engine, upgraded with a graph-based, more structured approach so agents can follow defined paths. |
| Agent Script | The language for building agents in the new builder, combining natural language flexibility with programmatic expressions. |
| Canvas view | The default low-code, document-style editor that summarizes Agent Script into understandable blocks. |
| Script view | The code-based view of Agent Script with syntax highlighting and real-time validation. |
| Explorer | Panel showing all of an agent's elements and assets, including subagents and their actions. |
| Agentforce Assistant | Built-in conversational helper that builds and debugs the agent and converts requests into Agent Script. |
| Simulate mode | Preview mode that tests configuration without checking permissions, running actions or affecting data. |
| Live Test mode | Preview mode that runs actions and changes data in your org. |
| Trace | Preview feature that shows the steps the agent performed, variable values and time per sub-process. |
| Commit Version | Saves a locked snapshot of the agent's metadata, which can then be activated or used as the basis for a new draft. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can name the five highlights of the new builder: determinism, programmatic control, built-in assistance, improved UI, powerful previews.
- [ ] I can describe how to reach Agentforce Studio and create a new agent.
- [ ] I can identify the seven main components of the builder layout and their purposes.
- [ ] I can explain the difference between Canvas and Script views and that they stay in sync.
- [ ] I can distinguish Simulate from Live Test.
- [ ] I can describe the lifecycle: draft, Save, Commit Version, activate, new draft, and that only one version is live.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What’s the new location for managing Agentforce agents?

- [ ] A. Service Cloud
- [ ] B. Data 360
- [x] **C. Agentforce Studio** ✅
- [ ] D. Prompt Builder

**Answer:** C

> [!TIP]
>
> **Why:** Agentforce Studio, opened from the App Launcher, is the central hub for creating and managing agents and is the new home of the Agentforce Builder. The other options are not where agents are managed.

### Question 2

Which of these is the correct definition of the Canvas view?

- [ ] A. A scripting language with syntax highlighting and real-time validation.
- [x] **B. A document-style editor for building agents.** ✅
- [ ] C. A file explorer where you can access all of an agent’s assets in one place.
- [ ] D. A mode for previewing and testing agent conversations.

**Answer:** B

> [!TIP]
>
> **Why:** Canvas is the document-style editor for modifying an agent. The first option describes Script view, the third describes Explorer, and the fourth describes Preview.

### Question 3

What does Commit Version do?

- [ ] A. Makes the agent live immediately and deactivates nothing
- [x] **B. Saves a snapshot of the current version's metadata and locks it** ✅
- [ ] C. Starts a Live Test conversation
- [ ] D. Deletes the draft

**Answer:** B

> [!TIP]
>
> **Why:** Commit Version saves a locked snapshot. You can then activate it or create a new draft from it. Activation is a separate step.

### Question 4

Which preview mode validates configuration without checking permissions, running actions or affecting data?

- [ ] A. Live Test
- [x] **B. Simulate** ✅
- [ ] C. Trace
- [ ] D. Script

**Answer:** B

> [!TIP]
>
> **Why:** Simulate is the risk-free mode. Live Test runs actions and changes data in your org. Trace is a debugging tool, not a mode.

### Question 5

How many versions of an agent can be live at once?

- [x] **A. One** ✅
- [ ] B. Two
- [ ] C. Any number of committed versions
- [ ] D. One per subagent

**Answer:** A

> [!TIP]
>
> **Why:** Only one version can be live. Activating a new one automatically switches off the old one.

### Question 6

Which are improvements in the new Agentforce Builder compared with relying only on LLM interpretation? (Select all that apply.)

- [x] **A. A graph-based Atlas reasoning engine for more determinism** ✅
- [x] **B. Agent Script for programmatic control** ✅
- [x] **C. A file-based explorer** ✅
- [ ] D. Removal of the ability to preview conversations

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The new builder adds a more structured reasoning engine, Agent Script and a file-based explorer. Previews are enhanced with tracing, not removed.

### Question 7

You edit an agent in Canvas view using natural language. What happens to the Script view?

- [ ] A. It becomes out of date until you refresh
- [x] **B. The builder writes Agent Script in the background so both views stay in sync** ✅
- [ ] C. Script view is disabled
- [ ] D. Your edits are lost

**Answer:** B

> [!TIP]
>
> **Why:** Configuration and edits are consistent across both views because the builder generates Agent Script behind the scenes.

### Question 8

What should you do if you need to change an agent version that has already been committed?

- [ ] A. Edit the committed version directly
- [x] **B. Save it as a new draft** ✅
- [ ] C. Delete the agent and recreate it
- [ ] D. Switch to Simulate mode

**Answer:** B

> [!TIP]
>
> **Why:** A committed version is locked, so you save it as a new draft to continue editing.

### Question 9

When creating a new agent, what does Skip Ahead do?

- [ ] A. Skips testing
- [x] **B. Lets you start from scratch and fill in all details yourself instead of answering follow-up questions** ✅
- [ ] C. Commits the version automatically
- [ ] D. Activates the agent

**Answer:** B

> [!TIP]
>
> **Why:** Skip Ahead bypasses Agentforce's follow-up questions so you fill in the agent details yourself.

### Question 10

Which Preview features help you troubleshoot and reduce latency? (Select all that apply.)

- [x] **A. Trace of the steps the agent performed** ✅
- [x] **B. Tracking of variable values through the conversation** ✅
- [x] **C. Time elapsed for each sub-process** ✅
- [ ] D. Automatic activation of the agent

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Preview provides trace, variable tracking and per-sub-process timing. It does not activate agents.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | B |
| 3 | B |
| 4 | B |
| 5 | A |
| 6 | A, B, C |
| 7 | B |
| 8 | B |
| 9 | B |
| 10 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Explore the New Agent Builder](https://trailhead.salesforce.com/content/learn/modules/new-agentforce-builder-quick-look/explore-the-new-agentforce-builder)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **New Agentforce Builder: Quick Look**](../README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
