# Understand Data and Its Significance

> [!NOTE]
>
> Section 2 of 4 · Module [Data Fundamentals for AI](https://trailhead.salesforce.com/content/learn/modules/data-fundamentals-for-ai) · original page: [Understand Data and Its Significance](https://trailhead.salesforce.com/content/learn/modules/data-fundamentals-for-ai/understand-data-and-its-significance)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces the basics of data for AI. It covers how data is classified (structured, unstructured, semi-structured), the formats data comes in (tabular, text, image, geospatial, time-series), and the quantitative vs. qualitative split. It also covers where data comes from (internal, external, public), how it is collected, labeled and cleaned, and why data quality matters for AI training, bias, generalization, trust and governance. Poor, incomplete, outdated or erroneous data leads to inaccurate or biased decisions and AI results.

---
---

[↩️ Back to **Data Fundamentals for AI**](../README.md) · [⬅️ Previous **1️⃣ Learn About Data and AI**](../01-learn-about-data-and-ai/README.md) · [↪️ Next **3️⃣ Discover AI Techniques and Applications**](../03-discover-ai-techniques-and-applications/README.md)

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

### 1. Data classification

- Data falls into three main categories: structured, unstructured and semi-structured.
- Structured data has a well-defined format and is easily searchable and analyzable. Examples are spreadsheets and databases.
- Unstructured data has no specific format. It includes text, documents, images, audio recordings and videos. It is harder to analyze but gives valuable insight into customer behavior and market trends. Examples are social media posts, customer reviews, and emails or Slack posts.
- Semi-structured data mixes structured and unstructured elements, with some defined structure. Examples are XML and JSON files.

### 2. Data formats

- Tabular data is structured data in rows and columns, like a spreadsheet.
- Text data is unstructured data in text documents, such as emails or reports.
- Image data is visual information such as brand logos, charts and infographics.
- Geospatial data covers geographic coordinates and shapes such as country maps, and describes the Earth's surface.
- Time-series data holds information over a period of time, such as daily stock prices over the past year.
- Audio and video are also data formats named in the learning objectives, and they count as unstructured data.

### 3. Types of data: quantitative vs. qualitative

- Quantitative data is numerical and can be measured and analyzed statistically. Examples are sales figures, customer counts by location and website traffic.
- Qualitative data is non-numerical, such as text, images and videos. It is often harder to analyze but gives insight into preferences and opinions. Examples are customer reviews, social media posts and survey responses.
- Both types matter in data analytics. Categorizing data helps organizations choose the right analysis approach.

### 4. Data sources

- Internal sources are generated within the organization, such as sales data and customer data.
- External sources come from outside the organization, such as market research and social media data.
- Public datasets are freely available for analysis and research.

### 5. Collection, labeling and cleaning

- Data collection is gathering data from various sources.
- Data labeling assigns tags or labels, such as age groups or product categories, so data is easier to search and analyze.
- Data cleaning removes or corrects errors and inconsistencies to improve quality and accuracy. It includes removing duplicates, correcting spelling errors and filling in missing data.
- Collection techniques are surveys (a set of questions to a group, online or in person), interviews (one-on-one, more detailed but time-consuming), observation (watching and listening to people or events) and web scraping (software tools that collect data from websites, such as on competitors, trends and reviews).
- Exploratory data analysis (EDA) is usually the first step in a data project. It aims to learn general patterns and key characteristics of the data.

### 6. Importance of data quality in AI

- Good data is current, accurate, complete and representative of the population being studied. Incomplete, outdated or erroneous data leads to inaccurate or biased results and poor decisions.
- Training and performance: the quality of training data directly affects model performance and the reliability of predictions.
- Accuracy and bias: biased or inaccurate data produces biased outcomes that can reinforce inequality, so quality supports fairness.
- Generalization and robustness: diverse, relevant data helps models handle new, unfamiliar situations.
- Trust and transparency: quality assurance and transparent data practices build confidence and accountability.
- Data governance and compliance: data must meet privacy, security and legal standards.
- High data quality needs a robust data lifecycle that focuses on diversity, representativeness and bias. The lifecycle stages are collection, storage, processing, analysis, sharing, retention and disposal. Quality matters at every stage.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Structured data | Data with a well-defined format that is easy to search and analyze, such as spreadsheets and databases. |
| Unstructured data | Data with no specific format, such as text, documents, images, audio and video. |
| Semi-structured data | Data with some defined structure plus unstructured elements, such as XML or JSON. |
| Tabular data | Structured data organized in rows and columns. |
| Geospatial data | Data on geographic coordinates and shapes, such as maps. |
| Time-series data | Data that captures information over a period of time, such as daily stock prices. |
| Quantitative data | Numerical data that can be measured and analyzed statistically. |
| Qualitative data | Non-numerical data such as text, images and videos that shows opinions and preferences. |
| Data labeling | Assigning tags or labels to data so it is easier to search and analyze. |
| Data cleaning | Removing or correcting errors and inconsistencies in data to improve quality and accuracy. |
| Web scraping | Using software tools to collect data from websites. |
| Exploratory data analysis (EDA) | Usually the first step in a data project, used to learn general patterns and key characteristics of the data. |
| Data lifecycle | The stages of data: collection, storage, processing, analysis, sharing, retention and disposal. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can name and describe structured, unstructured and semi-structured data with examples.
- [ ] I can list the data formats: tabular, text, image, geospatial, time-series (plus audio and video).
- [ ] I can distinguish quantitative from qualitative data.
- [ ] I can tell internal, external and public data sources apart.
- [ ] I can define data collection, labeling and cleaning.
- [ ] I can describe surveys, interviews, observation and web scraping.
- [ ] I know EDA is usually the first step in a data project.
- [ ] I can explain how data quality affects AI training, bias, generalization, trust and compliance.
- [ ] I can list the data lifecycle stages.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What are the three main classifications of data?

- [ ] A. Numerical, categorical, and time-series
- [x] **B. Structured, unstructured, and semi-structured** ✅
- [ ] C. Quantitative, qualitative, and mixed
- [ ] D. Tabular, image, and text

**Answer:** B

> [!TIP]
>
> **Why:** Data is classified as structured, unstructured or semi-structured. Quantitative/qualitative is a classification by type, and tabular, image, text and time-series are formats.

### Question 2

True or false: Data cleaning is the process of removing or correcting errors and inconsistencies in the data to improve its quality and accuracy.

- [x] **A. True** ✅
- [ ] B. False

**Answer:** A

> [!TIP]
>
> **Why:** This is the definition of data cleaning. It includes removing duplicates, correcting spelling errors and filling in missing data.

### Question 3

Which of the following is an example of semi-structured data?

- [ ] A. A spreadsheet
- [x] **B. A JSON file** ✅
- [ ] C. A video recording
- [ ] D. A relational database table

**Answer:** B

> [!TIP]
>
> **Why:** JSON and XML files have some defined structure but can contain unstructured elements. Spreadsheets and database tables are structured, and video is unstructured.

### Question 4

Which are examples of quantitative data?

- [x] **A. Sales figures** ✅
- [x] **B. Website traffic** ✅
- [ ] C. Customer reviews
- [ ] D. Survey comments

**Answer:** A, B

> [!TIP]
>
> **Why:** Sales figures and website traffic are numerical and can be analyzed statistically. Reviews and survey comments are non-numerical, so they are qualitative.

### Question 5

Which data format holds information over a period of time, such as daily stock prices over the past year?

- [ ] A. Geospatial data
- [ ] B. Tabular data
- [x] **C. Time-series data** ✅
- [ ] D. Image data

**Answer:** C

> [!TIP]
>
> **Why:** Time-series data captures information across time. Geospatial data is about geographic location and shape.

### Question 6

A company uses its own sales data and customer records for analysis. What kind of data source is this?

- [ ] A. External
- [ ] B. Public dataset
- [x] **C. Internal** ✅
- [ ] D. Web scraped

**Answer:** C

> [!TIP]
>
> **Why:** Internal sources are generated within the organization, such as sales and customer data. External data comes from outside, such as market research.

### Question 7

Which collection technique uses software tools to gather data on competitors, market trends and customer reviews from websites?

- [ ] A. Surveys
- [ ] B. Interviews
- [ ] C. Observation
- [x] **D. Web scraping** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Web scraping collects data from websites with software tools. Surveys use question sets, interviews are one-on-one, and observation means watching and listening.

### Question 8

Why can biased or inaccurate training data be a problem for AI?

- [ ] A. It makes models run faster
- [x] **B. It can lead to biased outcomes that reinforce inequalities** ✅
- [ ] C. It removes the need for data governance
- [ ] D. It only affects data storage costs

**Answer:** B

> [!TIP]
>
> **Why:** Biased or inaccurate data leads to biased outcomes and can perpetuate unfair practices. Data quality supports fairness.

### Question 9

Which is usually the first step in a data project, aimed at learning general patterns and key characteristics of the data?

- [ ] A. Data disposal
- [x] **B. Exploratory data analysis (EDA)** ✅
- [ ] C. Model deployment
- [ ] D. Data sharing

**Answer:** B

> [!TIP]
>
> **Why:** EDA is usually the first step. It helps you understand patterns and characteristics before further work.

### Question 10

Which are stages of the data lifecycle?

- [x] **A. Collection** ✅
- [x] **B. Retention and disposal** ✅
- [x] **C. Sharing** ✅
- [ ] D. Monetization

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The lifecycle is collection, storage, processing, analysis, sharing, retention and disposal. Monetization is not listed.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | A, B |
| 5 | C |
| 6 | C |
| 7 | D |
| 8 | B |
| 9 | B |
| 10 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Understand Data and Its Significance](https://trailhead.salesforce.com/content/learn/modules/data-fundamentals-for-ai/understand-data-and-its-significance)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data Fundamentals for AI**](../README.md) · [⬅️ Previous **1️⃣ Learn About Data and AI**](../01-learn-about-data-and-ai/README.md) · [↪️ Next **3️⃣ Discover AI Techniques and Applications**](../03-discover-ai-techniques-and-applications/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
