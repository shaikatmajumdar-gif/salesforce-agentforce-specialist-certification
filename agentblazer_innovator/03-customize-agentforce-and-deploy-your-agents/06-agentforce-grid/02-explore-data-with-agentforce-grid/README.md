# Explore Data with Agentforce Grid

> [!NOTE]
>
> Section 2 of 2 · Module [Agentforce Grid](https://trailhead.salesforce.com/content/learn/modules/agentforce-grid) · original page: [Explore Data with Agentforce Grid](https://trailhead.salesforce.com/content/learn/modules/agentforce-grid/explore-data-with-agentforce-grid)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit walks you through building an Agentforce Grid called Account Summary. You create a grid from scratch, pull in Salesforce Account data, run a Prompt Template on each row to generate an account summary, use AI to convert the HTML output to Markdown, and then use a Record Update column to write the result back to the Account Description field. By the end you can add data to a grid, apply Prompt Templates to transform and analyze it, and configure grid columns to perform bulk record updates. The hands-on challenge is worth 500 points and the unit takes about 25 minutes.

---
---

[↩️ Back to **Agentforce Grid**](../README.md) · [⬅️ Previous **1️⃣ Discover Agentforce Grid**](../01-discover-agentforce-grid/README.md)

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

### 1. Creating the grid

- Open the App Launcher, search for and select Agentforce Grid, click Create Grid, and choose Create from Scratch.
- In this unit the Grid Name is `Account Summary`. The description explains the goal: generate account summaries and populate the Account Description with the information.
- The grid opens in a new tab with Worksheet1. It has ten rows ready for data and an empty first column.

### 2. Adding Salesforce data

- Click Add Column to open the Browse Types side bar. Under Data and Actions, select Salesforce.
- You can rename the column by highlighting its title. Here it is renamed to `Account`.
- Open the One Result Per Row popup and set Max Results to 5.
- Leave Query Mode as Object. For Object Type, select Account.
- The Fields area lists Available Fields and Selected Fields. All fields start in Selected Fields.
- The Filters area lets you filter which accounts are pulled in. Click Save and Run to load the data.
- To isolate a field into its own column, click a cell in the Account column (not the account link). The right pane shows the account's field information. Next to a field such as Id, select + Column. This adds `Account.Id` as a new column.

### 3. Applying a Prompt Template

- Click Add Column and under AI Powered select Prompt Template. Rename the column `Summary`.
- Run For Each Row under the title means the template runs once for every row.
- For Prompt Template, select Account Summary. The Template Variables then update to the variables the template needs. Here the variable is `objectToSummarize`.
- In the variable box, type @ and select the Account column. Click outside the box, then Save and Run.
- Click a Summary cell to see the result in the right pane. It opens in the Output Preview, and the JSON tab shows the raw template output.
- Click + Column next to the `content` field to add the summary content as its own column (`Summary.content`).
- If you get errors, right-click the Summary header and select Update Column. If errors persist, go to Setup, open Einstein Setup, and click Reconnect for Reconnect Agents to Salesforce Services.

### 4. Converting HTML to Markdown with Use AI

- The summary content is HTML. A preview of the HTML is displayed. Convert it to Markdown so it can be saved cleanly to the Account Description field.
- Click Add Column and under AI Powered select Use AI. Rename the column `Markup`.
- For Model, select GPT 5. You may need to refresh the page for it to populate.
- In LLM Instructions, enter a prompt such as: Given an html string convert it to mark down. Here is the html string:
- Place the cursor after the final colon, type @ to open Search columns, and select `Summary.content`.
- Under Response Format, verify Plain Text is selected. Then Save and Run.

### 5. Bulk record updates and verification

- Click Add Column and under Data & Actions select Record Update. Rename it `Update Description`.
- For Object Type select Account. For Object Field select Account Description. For Enter a value, type @ and select `Markup`. Then Save and Run.
- The column updates the Description on every account row in bulk.
- To verify, open Sales from the App Launcher, go to the Accounts tab, open an updated account, and click the Details tab. The Description field shows the summary from Agentforce Grid.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce Grid | A spreadsheet-like workspace where you add data, apply AI such as prompt templates, and run bulk record updates. |
| Worksheet | A tab within a grid. A new grid starts with Worksheet1, which has ten rows ready for data. |
| Column type | The kind of column you add from the Browse Types side bar, such as Salesforce (Data and Actions), Prompt Template or Use AI (AI Powered), or Record Update (Data & Actions). |
| Max Results | A setting in the One Result Per Row popup that limits how many records the Salesforce column returns. It is set to 5 in this unit. |
| Query Mode | A Salesforce column setting for how data is queried. It is left as Object in this unit. |
| Prompt Template column | An AI Powered column that runs a chosen prompt template, here Account Summary, for each row. |
| Template Variables | Inputs a prompt template requires, such as `objectToSummarize`. You fill them by typing @ and choosing a column. |
| Use AI column | An AI Powered column where you choose a model and write LLM Instructions. It is used here to convert HTML to Markdown. |
| Response Format | A Use AI setting that controls the output type. Plain Text is used in this unit. |
| Record Update column | A Data & Actions column that writes a value to a field on a Salesforce record for each row. |
| + Column | A right-pane option that isolates a field, such as Id or content, into its own grid column. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can create a grid from scratch in Agentforce Grid.
- [ ] I can add a Salesforce Account column with Max Results of 5, Object query mode, and Account as the object type.
- [ ] I can isolate a field using + Column in the right pane.
- [ ] I can add a Prompt Template column, choose Account Summary, and map `objectToSummarize` with @.
- [ ] I can use the Output Preview and JSON tab to inspect template output.
- [ ] I can troubleshoot errors using Update Column and Reconnect Agents.
- [ ] I can use a Use AI column with GPT 5 and Plain Text to convert HTML to Markdown.
- [ ] I can add a Record Update column to write the Markdown to Account Description.
- [ ] I can verify the update in Sales on the account Details tab.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which Max Results value does this unit set on the Salesforce Account column?

- [ ] A. 1
- [x] **B. 5** ✅
- [ ] C. 10
- [ ] D. 50

**Answer:** B

> [!TIP]
>
> **Why:** The One Result Per Row popup is used to set Max Results to 5. The grid has ten rows, but only five accounts are returned.

### Question 2

What does the Run For Each Row label under a Prompt Template column title mean?

- [ ] A. The template runs once for the whole grid
- [x] **B. The template runs once for every row** ✅
- [ ] C. The template runs only for the first row
- [ ] D. The template runs only when you open the right pane

**Answer:** B

> [!TIP]
>
> **Why:** Run For Each Row designates that the template executes for each row, so every account gets its own summary.

### Question 3

How do you pass the Account column into the `objectToSummarize` template variable?

- [x] **A. Type @ and select Account** ✅
- [ ] B. Paste the account Id manually
- [ ] C. Drag the column into Filters
- [ ] D. Rename the column to objectToSummarize

**Answer:** A

> [!TIP]
>
> **Why:** Typing @ in the variable box lets you pick a grid column, here Account.

### Question 4

How do you isolate a field such as `content` or Id into its own column?

- [ ] A. Right-click the header and choose Delete
- [x] **B. Select the cell to open the right pane, then click + Column next to the field** ✅
- [ ] C. Edit Fields under Selected Fields
- [ ] D. Use the Filters area

**Answer:** B

> [!TIP]
>
> **Why:** Clicking a cell opens the right pane with field information, and + Column adds that field as a new column.

### Question 5

Why is a Use AI column added after the Summary column?

- [ ] A. To run the account query
- [x] **B. To convert the HTML summary content into Markdown** ✅
- [ ] C. To reconnect agents to Salesforce services
- [ ] D. To filter accounts

**Answer:** B

> [!TIP]
>
> **Why:** The summary content is HTML, so a Use AI column with instructions converts it to Markdown before it is saved to Description.

### Question 6

Which column should be referenced in the LLM Instructions for the Markup column?

- [ ] A. Account.Id
- [ ] B. Account
- [x] **C. Summary.content** ✅
- [ ] D. Update Description

**Answer:** C

> [!TIP]
>
> **Why:** After the instruction text, you type @ and select Summary.content, the HTML to convert.

### Question 7

Which Response Format should be verified for the Markup column?

- [ ] A. JSON
- [x] **B. Plain Text** ✅
- [ ] C. HTML
- [ ] D. Record

**Answer:** B

> [!TIP]
>
> **Why:** The unit says to verify Plain Text is selected.

### Question 8

Which column type writes the Markup value into the Account Description field?

- [ ] A. Prompt Template
- [ ] B. Use AI
- [x] **C. Record Update** ✅
- [ ] D. Salesforce

**Answer:** C

> [!TIP]
>
> **Why:** A Record Update column with Object Type Account and Object Field Account Description is used, with the value set to @Markup.

### Question 9

You see errors in the Summary column. Which steps does the unit suggest? Select all that apply.

- [x] **A. Right-click the Summary header and select Update Column** ✅
- [x] **B. In Setup, open Einstein Setup and click Reconnect for Reconnect Agents to Salesforce Services** ✅
- [ ] C. Delete the grid and start again
- [ ] D. Change Query Mode to SOQL

**Answer:** A, B

> [!TIP]
>
> **Why:** The unit recommends Update Column first, and if errors persist, reconnecting agents in Einstein Setup.

### Question 10

How do you verify the update worked?

- [x] **A. Open Sales, go to Accounts, open an updated account, and check the Description on the Details tab** ✅
- [ ] B. Check the Worksheet1 tab name
- [ ] C. Check Max Results
- [ ] D. Open the Output Preview of the Account column

**Answer:** A

> [!TIP]
>
> **Why:** The updated summary appears in the Description field on the account's Details tab in Sales.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | A |
| 4 | B |
| 5 | B |
| 6 | C |
| 7 | B |
| 8 | C |
| 9 | A, B |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Explore Data with Agentforce Grid](https://trailhead.salesforce.com/content/learn/modules/agentforce-grid/explore-data-with-agentforce-grid)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Grid**](../README.md) · [⬅️ Previous **1️⃣ Discover Agentforce Grid**](../01-discover-agentforce-grid/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
