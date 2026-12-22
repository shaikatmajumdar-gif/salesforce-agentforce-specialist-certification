# Know Data Ethics, Privacy, and Practical Implementation

> [!NOTE]
>
> Section 4 of 4 · Module [Data Fundamentals for AI](https://trailhead.salesforce.com/content/learn/modules/data-fundamentals-for-ai) · original page: [Know Data Ethics, Privacy, and Practical Implementation](https://trailhead.salesforce.com/content/learn/modules/data-fundamentals-for-ai/know-data-ethics-privacy-and-practical-implementation)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains why ethics matters when data is collected and analyzed for AI. It covers the main ethical issues: privacy violations, data breaches and bias. It then covers ways to protect privacy and confidentiality: encryption, anonymization and access controls. It lists strategies for reducing bias and promoting fairness. It introduces four legal and regulatory frameworks: CCPA, HIPAA, GDPR and the EU AI Act. It also covers best practices for data lifecycle management. Finally, it shows how the Einstein Trust Layer puts these principles into practice in Salesforce generative AI.

---
---

[↩️ Back to **Data Fundamentals for AI**](../README.md) · [⬅️ Previous **3️⃣ Discover AI Techniques and Applications**](../03-discover-ai-techniques-and-applications/README.md)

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

### 1. Ethical issues in data collection and analysis

- Data collection and analysis are critical to AI and machine learning, but they raise ethical concerns about how data is collected, analyzed and used.
- Privacy violations: collecting and analyzing personal information without consent, or using it for purposes other than those it was collected for.
- Data breaches: unauthorized access to or release of sensitive data, which can cause financial or reputational harm to individuals or organizations.
- Bias: systematic errors or inaccuracies in data, algorithms or decision-making processes that can cause unfair or discriminatory outcomes. Bias can be introduced at any stage of the data lifecycle, from collection to algorithmic decision-making.

### 2. Ensuring data privacy, consent and confidentiality

- Encryption: protects sensitive data so that only authorized users can access it.
- Anonymization: removes personally identifiable information so data can't be linked back to specific individuals.
- Access controls: limit access to sensitive data to authorized users and make sure data is used only for its intended purpose.
- Privacy and confidentiality matter across the whole data lifecycle, not only at collection.

### 3. Addressing bias and promoting fairness

- Diversify data sources so data is representative of the target population and biases in one source are balanced by others.
- Improve data quality: make data accurate, complete and representative, and find and correct errors or biases.
- Conduct bias audits: regularly review data and algorithms for patterns that indicate bias, and take corrective action.
- Incorporate fairness metrics: measure the impact of decisions on different groups and make sure decisions are fair.
- Promote transparency: make data and algorithms available where appropriate, explain how decisions are made, and gather stakeholder feedback.

### 4. Legal and regulatory frameworks

- CCPA (California Consumer Privacy Act): applies to companies that do business in California and collect personal data of California residents.
- HIPAA (Health Insurance Portability and Accountability Act): applies to healthcare organizations and governs the use and disclosure of protected health information in the United States.
- GDPR (General Data Protection Regulation): applies to all organizations that process the personal data of European Union residents.
- EU AI Act: comprehensive AI regulation that bans systems with unacceptable risk and sets specific legal requirements for high-risk applications.
- Government agencies enforce these laws. They investigate complaints and data breaches, conduct audits and inspections, impose fines and penalties for noncompliance, and give guidance to organizations.

### 5. Best practices for data lifecycle management

- Implement data governance policies and procedures for responsible and ethical collection and use.
- Conduct regular audits and assessments to find weaknesses or vulnerabilities in the data lifecycle.
- Ensure data is accurate, complete and representative of the target population.
- Store data securely and grant access only to authorized users.
- Use data only for its intended purpose and share it only responsibly and ethically.
- Put appropriate safeguards in place to protect data.
- Have data retention policies and securely delete data once it is no longer needed.

### 6. The Einstein Trust Layer

- The Einstein Trust Layer is a secure AI architecture built into the Salesforce platform.
- It is a set of agreements, security technology, and data and privacy controls that keep your company safe while you explore generative AI.
- It includes masking sensitive data and merging relevant record data with prompts for more accurate results.
- It lets you use innovations like agents and generative features without risking your reputation.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Bias | Systematic errors or inaccuracies in data, algorithms or decision-making that can cause unfair or discriminatory outcomes. |
| Encryption | Protecting sensitive data so only authorized users can access it. |
| Anonymization | Removing personally identifiable information so data can't be linked back to individuals. |
| Access controls | Limits on who can access sensitive data, ensuring it is used only for its intended purpose. |
| Bias audit | A regular review of data and algorithms to identify and correct bias. |
| Fairness metrics | Measures of how decisions affect different groups of people, used to keep decisions fair. |
| CCPA | California Consumer Privacy Act; applies to companies doing business in California that collect personal data of California residents. |
| HIPAA | Health Insurance Portability and Accountability Act; governs use and disclosure of protected health information in the US. |
| GDPR | General Data Protection Regulation; applies to organizations that process personal data of EU residents. |
| EU AI Act | EU regulation that bans AI systems with unacceptable risk and sets legal requirements for high-risk applications. |
| Einstein Trust Layer | Secure AI architecture built into the Salesforce platform, with agreements, security technology, and data and privacy controls for generative AI. |
| Data retention policy | A policy defining how long data is kept so it can be securely deleted when no longer needed. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Name the three ethical issues: privacy violations, data breaches and bias.
- [ ] Explain encryption, anonymization and access controls.
- [ ] List the five bias and fairness strategies.
- [ ] Match CCPA, HIPAA, GDPR and EU AI Act to their scope.
- [ ] Recall the data lifecycle best practices, including retention and secure deletion.
- [ ] Describe the Einstein Trust Layer and what it provides.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

True or false: Ensuring data privacy and confidentiality is only important at the data collection stage.

- [ ] A. True
- [x] **B. False** ✅

**Answer:** B

> [!TIP]
>
> **Why:** False. Privacy and confidentiality must be protected throughout the data lifecycle, including storage, use, sharing and deletion.

### Question 2

What is GDPR?

- [ ] A. A data protection law in the United States
- [x] **B. A data protection law that protects European Union residents’ data** ✅
- [ ] C. A data protection law in Australia
- [ ] D. A data protection law protecting health data in the US

**Answer:** B

> [!TIP]
>
> **Why:** GDPR applies to all organizations that process the personal data of EU residents. The US health data law is HIPAA, and the US state law is CCPA.

### Question 3

Which strategy removes personally identifiable information so data can't be linked back to individuals?

- [ ] A. Encryption
- [x] **B. Anonymization** ✅
- [ ] C. Access controls
- [ ] D. Bias audit

**Answer:** B

> [!TIP]
>
> **Why:** Anonymization removes PII. Encryption restricts readability to authorized users, and access controls limit who can reach the data.

### Question 4

Which are strategies for addressing bias and promoting fairness? (Select all that apply.)

- [x] **A. Diversifying data sources** ✅
- [x] **B. Conducting bias audits** ✅
- [x] **C. Incorporating fairness metrics** ✅
- [ ] D. Keeping algorithms secret from all stakeholders

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit lists diversifying data sources, improving data quality, bias audits, fairness metrics and transparency. Keeping algorithms secret contradicts promoting transparency.

### Question 5

Which regulation governs the use and disclosure of protected health information in the United States?

- [ ] A. CCPA
- [x] **B. HIPAA** ✅
- [ ] C. GDPR
- [ ] D. EU AI Act

**Answer:** B

> [!TIP]
>
> **Why:** HIPAA applies to healthcare organizations and protected health information. CCPA covers California residents' personal data, GDPR covers EU residents, and the EU AI Act regulates AI systems.

### Question 6

What does the EU AI Act do?

- [ ] A. Governs only healthcare data in the US
- [x] **B. Bans AI systems with unacceptable risk and sets legal requirements for high-risk applications** ✅
- [ ] C. Applies only to California businesses
- [ ] D. Replaces the Einstein Trust Layer

**Answer:** B

> [!TIP]
>
> **Why:** The EU AI Act is comprehensive AI regulation that bans unacceptable-risk systems and sets requirements for high-risk applications.

### Question 7

Which is a data lifecycle best practice?

- [ ] A. Keep all data indefinitely
- [ ] B. Use data for any purpose once collected
- [x] **C. Have retention policies and securely delete data no longer needed** ✅
- [ ] D. Grant broad access to all employees

**Answer:** C

> [!TIP]
>
> **Why:** Retention policies and secure deletion are recommended. Data should be used only for its intended purpose and accessed only by authorized users.

### Question 8

What is the Einstein Trust Layer?

- [x] **A. A secure AI architecture built into the Salesforce platform with agreements, security technology, and data and privacy controls** ✅
- [ ] B. A third-party encryption tool sold separately
- [ ] C. A law protecting California residents
- [ ] D. A bias audit report template

**Answer:** A

> [!TIP]
>
> **Why:** The Einstein Trust Layer is Salesforce's built-in secure AI architecture, which includes masking sensitive data and merging record data with prompts.

### Question 9

Using personal information for a purpose other than the one it was collected for is an example of which ethical issue?

- [x] **A. Privacy violation** ✅
- [ ] B. Data breach
- [ ] C. Anonymization
- [ ] D. Fairness metric

**Answer:** A

> [!TIP]
>
> **Why:** Collecting personal information without consent, or using it for other purposes, is a privacy violation. A data breach is unauthorized access to or release of data.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | B |
| 4 | A, B, C |
| 5 | B |
| 6 | B |
| 7 | C |
| 8 | A |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Know Data Ethics, Privacy, and Practical Implementation](https://trailhead.salesforce.com/content/learn/modules/data-fundamentals-for-ai/know-data-ethics-privacy-and-practical-implementation)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data Fundamentals for AI**](../README.md) · [⬅️ Previous **3️⃣ Discover AI Techniques and Applications**](../03-discover-ai-techniques-and-applications/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
