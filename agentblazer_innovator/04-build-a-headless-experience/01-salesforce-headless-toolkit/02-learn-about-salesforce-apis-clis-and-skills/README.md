# Learn About Salesforce APIs, CLIs, and Skills

> [!NOTE]
>
> Section 2 of 2 · Module [Salesforce Headless Toolkit](https://trailhead.salesforce.com/content/learn/modules/headless-tools-and-functionality) · original page: [Learn About Salesforce APIs, CLIs, and Skills](https://trailhead.salesforce.com/content/learn/modules/headless-tools-and-functionality/learn-about-salesforce-apis-clis-and-skills)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains why Salesforce takes an API-first approach to headless architecture and introduces three of the tools that come from it: APIs, Salesforce CLI, and Skills. It also covers when to use each tool, alongside MCP (Model Context Protocol). Together they make Salesforce accessible to humans, AI agents, and third-party tools without needing a browser or a fixed UI.

---
---

[↩️ Back to **Salesforce Headless Toolkit**](../README.md) · [⬅️ Previous **1️⃣ Explore Headless Tools and Functionality**](../01-explore-headless-tools-and-functionality/README.md)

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

### 1. An API-First Approach

- An API-first approach means Salesforce designs, builds, and exposes robust APIs for its features. Headless architecture is built on it.
- Decoupled architecture: logic and data are isolated from the visual screen design, which gives users more flexibility.
- System of execution: the CRM works as a backend engine for both human and agent interactions.
- Agentic readiness: clean, deterministic endpoints let automated AI agents run tasks without a browser.
- Developer flexibility: teams can build unique, composable front ends on the same underlying capabilities.
- Specialized APIs cover data operations (REST, SOAP, Bulk), metadata (Metadata API), real-time events, and modern patterns (GraphQL, Named Queries). Choose the API type based on your integration pattern and data volume needs.
- The Salesforce developer portal has references with code samples, rate limits, and versioning information.
- Salesforce maintains official Postman collections with preconfigured auth and sample requests. They let you explore and test APIs without writing code.
- APIs are also classified by product. For example, Connect REST API gives programmatic access to Salesforce Search, B2B Commerce, and Experience Cloud.
- Salesforce is prioritizing a complete, usable API surface with every feature, error messages that are independent of the UI so agents can act on them, comprehensive reference documentation, and the ability to plug into any interface.

### 2. Salesforce Command-Line Interface

- Salesforce CLI is the primary command-line interface for working with Salesforce orgs from any terminal or IDE.
- You can use it to create orgs, deploy and retrieve metadata, run Apex, query data, manage authentication, and script CI/CD workflows.
- It is a robust, scriptable tool for developers, architects, and admins to access Salesforce without a browser.
- It is based on oclif, an open-source framework for building command-line interfaces in Node.js.
- You can access it from Agentforce Vibes, Claude, or Cursor.
- The executable is `sf`. It comes bundled with the Salesforce CLI extension.
- Install the latest CLI with `npm install --global @salesforce/cli`.
- Check the version and commands with `sf --version`, `sf --help`, and `sf commands`.
- List connected orgs with `sf org list`. List the metadata types enabled in an org with `sf org list metadata-types --api-version 57.0 --target-org my-dev-org`.

### 3. What Are Skills?

- Skills are specialized capabilities you invoke from an AI assistant such as Claude or Cursor. They are prebuilt workflows with domain expertise that extend what natural language queries can do.
- They are invoked in a standard way, `/skill-name`. They are context aware, use specialized knowledge, and are composable.
- Skills turn common multistep workflows into single commands. For example, `/code-review` finds changed files, analyzes them with security and quality guidance, evaluates test coverage, and generates a report with recommendations.
- Skills can be distributed as individual files in a repository with authenticated access, or grouped together as plugins.
- A skills directory must contain a `SKILL.md` file, which holds the skill name, description, and instructions for an agent. Everything else is optional.
- Optional parts: reference files (supplementary documents), scripts (executable code that automates repetitive tasks, validates outputs, or processes data), and evals (systematic tests of whether an agent triggers, follows, and executes the skill).
- Salesforce curates agent skills for development and implementation workflows in the sf-skills GitHub repository. They are auto-installed and auto-enabled with Agentforce Vibes.
- You can install them in any AI interface, such as Claude or Cursor, with `npx skills add forcedotcom/sf-skills`.
- The library covers Lightning apps, Apex, Flow, and Data 360. The skills are optimized for Agentforce Vibes but work with any AI interface.
- Example: the `platform-sandbox-configure` skill lists sandbox inventory, reports the status of a sandbox, creates a sandbox, and refreshes a sandbox with the latest production data.

### 4. When to Use the Tools

- MCP is a universal, OAuth-based connector with a range of server types that all respect the standard security model. Use MCP servers to let an AI agent act on a Salesforce org securely.
- APIs expose deterministic endpoints that let agents run tasks without a browser. Use them to integrate Salesforce with third-party systems programmatically.
- Scriptable CLIs give developers, architects, and admins access from a terminal or any AI interface. Use them to automate development or deployment tasks through scripts.
- Skills package domain expertise into composable, reusable commands. Use them to give AI agents repeatable workflows with consistent outputs.
- Together, MCP, APIs, CLIs, and Skills make Salesforce an agent-ready platform that is not tied to a fixed UI.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| API-first approach | Salesforce designs, builds, and exposes robust APIs for its features. Headless architecture is built on this approach. |
| Headless architecture | An architecture that decouples the platform's logic and data from any fixed UI, so every layer is accessible to agents, models, and third-party tools. |
| Salesforce CLI | The primary command-line interface for interacting with Salesforce orgs from any terminal or IDE. Its executable is `sf`. |
| oclif | The open-source framework for building command-line interfaces in Node.js that Salesforce CLI is based on. |
| Skill | A prebuilt, composable, context-aware workflow with domain expertise, invoked from an AI assistant as `/skill-name`. |
| SKILL.md | The required file in a skills directory. It contains the skill name, description, and instructions for an agent. |
| Evals | Skill evaluations. These are systematic tests that measure whether an AI agent triggers, follows, and executes a skill's instructions or workflows. |
| MCP (Model Context Protocol) | A universal, OAuth-based connector with server types that respect the standard security model. It lets AI agents act on a Salesforce org securely. |
| Connect REST API | A product-classified API that gives programmatic access to Salesforce Search, B2B Commerce, and Experience Cloud. |
| sf-skills | The GitHub repository (`forcedotcom/sf-skills`) with Salesforce's curated agent skills. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Install Salesforce CLI

```bash
npm install --global @salesforce/cli
```

### Check CLI version and commands

```bash
sf --version
sf --help
sf commands
```

### List orgs and metadata types

```bash
sf org list
sf org list metadata-types --api-version 57.0 --target-org my-dev-org
```

### Install Salesforce agent skills

```bash
npx skills add forcedotcom/sf-skills
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can define an API-first approach and list its four principles.
- [ ] I can name the API types: REST, SOAP, Bulk, Metadata, GraphQL, and Named Queries.
- [ ] I know what Salesforce CLI does and that it is based on oclif.
- [ ] I can recall `npm install --global @salesforce/cli`, `sf --version`, `sf org list`, and the metadata-types command.
- [ ] I know a skill is invoked as `/skill-name` and that `SKILL.md` is the only required file.
- [ ] I can name the optional skill parts: reference files, scripts, and evals.
- [ ] I can install sf-skills with `npx skills add forcedotcom/sf-skills`.
- [ ] I can match MCP, APIs, CLIs, and Skills to their best use cases.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What does an “API-first approach” mean at Salesforce?

- [ ] A. APIs are added only after the UI is fully built.
- [ ] B. All features must be accessed through an API first.
- [ ] C. APIs are reserved for internal Salesforce teams only.
- [x] **D. Salesforce designs, builds, and exposes robust APIs for its features.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** API-first means Salesforce designs, builds, and exposes robust APIs for its features. APIs are not an afterthought added after the UI, and they are not limited to internal teams. The option about accessing features through an API first misstates the idea, because it is about how Salesforce builds features, not a rule for how users access them.

### Question 2

What are Skills in the context of an AI assistant like Claude or Cursor?

- [x] **A. Prebuilt, composable workflows with domain expertise** ✅
- [ ] B. Manual step-by-step instructions the user types out each time
- [ ] C. A type of Salesforce REST API endpoint
- [ ] D. Browser extensions that replace the Salesforce UI

**Answer:** A

> [!TIP]
>
> **Why:** Skills are prebuilt, composable workflows with domain expertise that you invoke as `/skill-name`. They remove the need to type out each step. They are not REST API endpoints or browser extensions.

### Question 3

Which file must every skills directory contain?

- [ ] A. `README.md`
- [x] **B. `SKILL.md`** ✅
- [ ] C. `evals.json`
- [ ] D. `scripts.sh`

**Answer:** B

> [!TIP]
>
> **Why:** A skills directory must contain a `SKILL.md` file with the name, description, and instructions. Reference files, scripts, and evals are optional.

### Question 4

Which framework is Salesforce CLI based on?

- [x] **A. oclif** ✅
- [ ] B. GraphQL
- [ ] C. Postman
- [ ] D. Flow

**Answer:** A

> [!TIP]
>
> **Why:** Salesforce CLI is based on oclif, an open-source framework for building command-line interfaces in Node.js.

### Question 5

Which command installs Salesforce's curated agent skills in any AI interface such as Claude or Cursor?

- [ ] A. `npm install --global @salesforce/cli`
- [ ] B. `sf commands`
- [x] **C. `npx skills add forcedotcom/sf-skills`** ✅
- [ ] D. `sf org list`

**Answer:** C

> [!TIP]
>
> **Why:** `npx skills add forcedotcom/sf-skills` installs the sf-skills collection. The `npm install` command installs the CLI itself. The `sf` commands list commands or orgs.

### Question 6

Which are core principles of an API-first approach? Select all that apply.

- [x] **A. Decoupled architecture** ✅
- [x] **B. System of execution** ✅
- [x] **C. Agentic readiness** ✅
- [ ] D. Mandatory browser-only access

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The principles are decoupled architecture, system of execution, agentic readiness, and developer flexibility. Agents work without a browser, so browser-only access is not a principle.

### Question 7

A team wants to automate deployment tasks through scripts from a terminal. Which tool fits best?

- [x] **A. Salesforce CLI** ✅
- [ ] B. Skills
- [ ] C. Postman collections only
- [ ] D. Connect REST API

**Answer:** A

> [!TIP]
>
> **Why:** Scriptable CLIs automate development or deployment tasks through scripts. Skills give agents repeatable workflows. APIs integrate Salesforce with third-party systems.

### Question 8

Which command lists the Salesforce orgs you are connected to?

- [ ] A. `sf --version`
- [x] **B. `sf org list`** ✅
- [ ] C. `sf commands`
- [ ] D. `sf --help`

**Answer:** B

> [!TIP]
>
> **Why:** `sf org list` lists connected orgs. `sf --version` shows the version, and `sf --help` and `sf commands` show help and supported commands.

### Question 9

Which statements about Skills are true? Select all that apply.

- [x] **A. They are invoked in a standard way such as `/code-review`.** ✅
- [x] **B. They can turn a multistep workflow into a single command.** ✅
- [ ] C. They are distributed only as browser extensions.
- [x] **D. They can be grouped together as plugins.** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Skills are invoked as `/skill-name`, collapse multistep workflows into single commands, and can be distributed as files in a repository or grouped as plugins. They are not distributed as browser extensions.

### Question 10

Which tool is described as a universal, OAuth-based connector that lets an AI agent act on a Salesforce org securely?

- [x] **A. MCP** ✅
- [ ] B. oclif
- [ ] C. Evals
- [ ] D. Named Queries

**Answer:** A

> [!TIP]
>
> **Why:** MCP (Model Context Protocol) is the universal, OAuth-based connector with server types that respect the standard security model.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | A |
| 3 | B |
| 4 | A |
| 5 | C |
| 6 | A, B, C |
| 7 | A |
| 8 | B |
| 9 | A, B, D |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Learn About Salesforce APIs, CLIs, and Skills](https://trailhead.salesforce.com/content/learn/modules/headless-tools-and-functionality/learn-about-salesforce-apis-clis-and-skills)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Salesforce Headless Toolkit**](../README.md) · [⬅️ Previous **1️⃣ Explore Headless Tools and Functionality**](../01-explore-headless-tools-and-functionality/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
