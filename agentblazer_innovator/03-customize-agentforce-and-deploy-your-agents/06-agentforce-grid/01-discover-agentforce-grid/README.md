# Discover Agentforce Grid

> [!NOTE]
>
> Section 1 of 2 · Module [Agentforce Grid](https://trailhead.salesforce.com/content/learn/modules/agentforce-grid) · original page: [Discover Agentforce Grid](https://trailhead.salesforce.com/content/learn/modules/agentforce-grid/discover-agentforce-grid)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Agentforce Grid, a spreadsheet-like workspace inside Salesforce where you combine CRM or Data 360 data with AI prompts, agents, actions, formulas and evaluations. It explains the benefits (no export and copy-paste, chained AI workflows, batch runs at scale, built-in security), the roles that use it, and how to prepare your hands-on environment: sign up for a special Developer Edition org with Agentforce, connect it to Trailhead, turn on Agentforce Studio in Salesforce Go, and confirm you have the Manage Agentforce Grids system permission.

---
---

[↩️ Back to **Agentforce Grid**](../README.md) · [↪️ Next **2️⃣ Explore Data with Agentforce Grid**](../02-explore-data-with-agentforce-grid/README.md)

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

### 1. What Agentforce Grid is and why it matters

- Agentforce Grid gives you a single, intuitive interface to orchestrate AI tools and data, so you avoid juggling multiple AI tools across platforms.
- It is a workspace where you find patterns in data like in a spreadsheet, alongside AI-generated content from your org.
- With it you can analyze opportunities and accounts in a single view, update record fields automatically from AI-generated values, build end-to-end automations without complex custom tools, and visualize data in new ways.
- It is described as a new type of spreadsheet that brings together data, AI, agents, prompt templates, formulas, evaluations and invocable actions.

### 2. What you build in Agentforce Grid

- You build AI workflows where every column builds on the last, moving from raw data to insight to action.
- You can pull in any data from Salesforce CRM or Data 360, then run AI prompts or actions at scale, simultaneously, across hundreds of rows.
- You can chain prompts, agents and actions together, linking enrichment, analysis and automation into end-to-end workflows inside Salesforce.
- The recommended approach is to prototype fast on a single row, validate, iterate, and then scale across thousands of records on demand.
- You can run AI in batch: execute multi-turn tests, mine transcripts and scale workflows across hundreds of rows.

### 3. Ending the spreadsheet shuffle

- The old pattern is exporting records to CSV, running AI prompts in a separate browser tab, and copying and pasting results back into Salesforce (the 'copy-paste tax').
- Because everything happens natively in Salesforce, there is no need to export data or hop between tools.
- For admins, this means fewer requests for bulk data extracts and manual updates, because end users can safely do these tasks themselves in the Grid.

### 4. Security

- Agentforce Grid lives entirely within Salesforce, so existing data governance is respected.
- It strictly enforces object-level security (OLS) and field-level security (FLS) for the running user.
- If a user cannot view or edit an object or field in the org, they cannot access or update it in Agentforce Grid either.

### 5. Who builds in Agentforce Grid

- Support lead: turn thousands of transcripts into actionable FAQ articles.
- RevOps manager: bulk-update stale opportunities without nagging account executives.
- Demand gen manager: draft 1:1 outreach based on member goals.
- Marketing ops manager: score and route high-value leads without manual CSVs.
- SDR manager: extract 10K insights into ready-made meeting briefs.
- Channel manager: move from 12-week manual cycles to biweekly nudges.
- Product ops lead: convert chat failure logs into Jira-ready roadmaps.
- Salesforce admin: test new AI models against real data before launch.

### 6. Setting up the hands-on org

- You need a special free Developer Edition org with Agentforce that contains Agentforce Grid and sample data. It is designed for this badge and may not work for others.
- In the sign-up form, select United States for Country; orgs created on other instances may have errors.
- Enter an active email, and a unique username that looks like an email address (it need not be a valid email account, e.g. yourname@example.com).
- Click Sign me up, open the activation email, click Verify Account, then set your password and challenge question. Save credentials securely.
- To connect to Trailhead: log in to Trailhead, in the Challenge section click the org name then Connect Org, enter the Developer Edition credentials, click Allow on Allow Access?, then click Yes! Save it.
- Optionally but recommended, rename the org to Agentforce Grid Org via Manage Orgs, then Rename, so you do not use it for other badges. Then select it and click Launch.

### 7. Verifying readiness and permissions

- In Setup, use Quick Find to open Salesforce Go, then search features for Agentforce Studio.
- If it shows Completed, you are ready. If it shows Set Up, select Set Up, click Get Started, then click Turn On and Turn On again.
- To access the Grid you need the Manage Agentforce Grids system permission. This org already assigns it to you.
- Click Check Challenge to earn 500 points. In the next unit you enter the Grid and build your first Account Summary.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce Grid | A spreadsheet-like workspace in Salesforce that combines data, AI prompts, agents, formulas, evaluations and invocable actions to build and run AI workflows at scale. |
| Data 360 | A data source, alongside Salesforce CRM, from which Agentforce Grid can pull data. |
| Object-level security (OLS) | Controls which objects a user can access; enforced by Agentforce Grid for the running user. |
| Field-level security (FLS) | Controls which fields a user can view or edit; enforced by Agentforce Grid for the running user. |
| Manage Agentforce Grids | The system permission required to access Agentforce Grid. |
| Salesforce Go | The Setup page where you search for features such as Agentforce Studio and turn them on. |
| Copy-paste tax | The slow process of exporting data, running AI elsewhere and pasting results back into Salesforce, which Grid eliminates. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain how Agentforce Grid removes the export/copy-paste loop
- [ ] Describe how columns compound from data to insight to action
- [ ] State that OLS and FLS are enforced for the running user
- [ ] List example roles and use cases
- [ ] Recall sign-up steps, including selecting United States
- [ ] Connect and rename the org as Agentforce Grid Org
- [ ] Verify Agentforce Studio in Salesforce Go and turn it on if needed
- [ ] Remember the Manage Agentforce Grids permission

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the main problem Agentforce Grid addresses?

- [ ] A. Lack of any AI tools
- [x] **B. Managing multiple AI tools across platforms slows you down** ✅
- [ ] C. Salesforce cannot store records
- [ ] D. Users cannot create reports

**Answer:** B

> [!TIP]
>
> **Why:** Grid provides a single interface to orchestrate AI tools and data, removing the slowdown from juggling multiple tools. The other options are not stated problems.

### Question 2

Which system permission is required to access Agentforce Grid?

- [ ] A. Modify All Data
- [x] **B. Manage Agentforce Grids** ✅
- [ ] C. Customize Application
- [ ] D. View Setup

**Answer:** B

> [!TIP]
>
> **Why:** The Manage Agentforce Grids system permission is needed; the Trailhead org already assigns it.

### Question 3

Which are true about security in Agentforce Grid? Select all that apply.

- [x] **A. It enforces object-level security for the running user** ✅
- [x] **B. It enforces field-level security for the running user** ✅
- [ ] C. It bypasses sharing so bulk updates always work
- [ ] D. Users can edit fields they lack access to if using Grid

**Answer:** A, B

> [!TIP]
>
> **Why:** Grid enforces OLS and FLS for the running user, so users cannot access or update what they lack permission for.

### Question 4

Which country should you select when signing up for the Developer Edition org?

- [ ] A. Any country
- [ ] B. Canada
- [x] **C. United States** ✅
- [ ] D. United Kingdom

**Answer:** C

> [!TIP]
>
> **Why:** Orgs created on other instances may experience errors, so select United States.

### Question 5

Where in Setup do you verify Agentforce Studio is turned on?

- [x] **A. Salesforce Go** ✅
- [ ] B. Object Manager
- [ ] C. Flow Builder
- [ ] D. Permission Sets

**Answer:** A

> [!TIP]
>
> **Why:** Open Salesforce Go from Quick Find and search for Agentforce Studio; Completed means ready, Set Up means you must turn it on.

### Question 6

What is the recommended approach to building a workflow in Grid?

- [ ] A. Run on all records immediately
- [x] **B. Prototype on a single row, validate, then scale to thousands of records** ✅
- [ ] C. Export to CSV first
- [ ] D. Build only outside Salesforce

**Answer:** B

> [!TIP]
>
> **Why:** The unit recommends designing on one row, validating, then scaling up on demand.

### Question 7

What does the 'copy-paste tax' refer to?

- [ ] A. A licensing fee
- [x] **B. Exporting data to CSV, running AI elsewhere and pasting results back into Salesforce** ✅
- [ ] C. A Setup permission
- [ ] D. A formula type

**Answer:** B

> [!TIP]
>
> **Why:** It is the cumbersome manual loop Grid removes by working natively inside Salesforce.

### Question 8

Which role is matched with the correct Grid use case?

- [x] **A. RevOps manager: bulk-update stale opportunities without nagging AEs** ✅
- [ ] B. Support lead: score and route leads
- [ ] C. Salesforce admin: draft 1:1 outreach
- [ ] D. Channel manager: convert chat logs into Jira roadmaps

**Answer:** A

> [!TIP]
>
> **Why:** RevOps managers bulk-update stale opportunities. Lead scoring is marketing ops, outreach is demand gen, Jira roadmaps are product ops.

### Question 9

Which data sources can Agentforce Grid pull from?

- [ ] A. Only uploaded CSV files
- [x] **B. Salesforce CRM or Data 360** ✅
- [ ] C. Only external spreadsheets
- [ ] D. Only Slack

**Answer:** B

> [!TIP]
>
> **Why:** Grid pulls in any data from Salesforce CRM or Data 360.

### Question 10

Is the special Developer Edition org suitable for all other Trailhead badges?

- [ ] A. Yes, always
- [x] **B. No, it is designed for this badge and may not work for others** ✅
- [ ] C. Only for Admin badges
- [ ] D. Only if renamed

**Answer:** B

> [!TIP]
>
> **Why:** The org is designed for this badge's challenges; renaming it is just a reminder not to use it elsewhere.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | A, B |
| 4 | C |
| 5 | A |
| 6 | B |
| 7 | B |
| 8 | A |
| 9 | B |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Discover Agentforce Grid](https://trailhead.salesforce.com/content/learn/modules/agentforce-grid/discover-agentforce-grid)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Grid**](../README.md) · [↪️ Next **2️⃣ Explore Data with Agentforce Grid**](../02-explore-data-with-agentforce-grid/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
