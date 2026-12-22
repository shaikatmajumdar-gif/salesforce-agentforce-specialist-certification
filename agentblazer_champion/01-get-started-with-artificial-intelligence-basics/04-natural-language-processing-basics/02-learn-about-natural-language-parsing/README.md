# Learn About Natural Language Parsing

> [!NOTE]
>
> Section 2 of 2 · Module [Natural Language Processing Basics](https://trailhead.salesforce.com/content/learn/modules/natural-language-processing-basics) · original page: [Learn About Natural Language Parsing](https://trailhead.salesforce.com/content/learn/modules/natural-language-processing-basics/learn-about-natural-language-parsing)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces how computers break down and make sense of human language (natural language processing, or NLP). You learn the basic elements of natural language (vocabulary, grammar, syntax, semantics, pragmatics, discourse, phonetics and phonology, morphology). You then learn the parsing techniques that split text into parts and classify them. Syntactic parsing covers segmentation, tokenization, stemming, lemmatization, part of speech tagging and named entity recognition. Semantic analysis covers sentiment, intent and context (discourse) analysis. Language is ambiguous and full of mistakes, so teaching AI assistants and agents to handle it is hard.

---
---

[↩️ Back to **Natural Language Processing Basics**](../README.md) · [⬅️ Previous **1️⃣ Get to Know Natural Language Processing**](../01-get-to-know-natural-language-processing/README.md)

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

### 1. Why natural language is hard

- Understanding natural language means recognizing individual words and also understanding their relationships, context and meaning.
- Human language is full of complexity, nuance, ambiguity and mistakes. Examples are words with several meanings, homophones, misplaced modifiers, misspellings, mispronunciations, fast or mumbled speech, and accents or dialects.
- Ambiguity example: 'We saw six bison on vacation in Yellowstone National Park.' Humans infer that the people were on vacation, not the bison.
- Sound example: 'They swam out to the buoy.' Without context, 'buoy' can be heard as 'boy'.
- Humans adapt to these quirks easily, but training an AI assistant or autonomous agent to handle them is quite difficult.

### 2. Basic elements of natural language

- Vocabulary: the words we use.
- Grammar: the rules governing sentence structure.
- Syntax: how words are combined to form sentences according to grammar.
- Semantics: the meaning of words, phrases and sentences.
- Pragmatics: the context and intent behind cultural or geographic language use.
- Discourse and dialogue: units larger than a single phrase or sentence, including documents and conversations.
- Phonetics and phonology: the sounds we make when we communicate.
- Morphology: how parts of words can be combined or uncombined to make new words.

### 3. What parsing is

- NLP uses algorithms and methods such as large language models (LLMs), statistical models, reasoning engines, machine learning, deep learning and rule-based systems to process and analyze text.
- Parsing is breaking text or speech into smaller parts and classifying them for NLP.
- Syntactic parsing analyzes language to identify the underlying grammatical structure. Semantic parsing derives meaning.
- Language is parsed differently to match the intended outcome. A translation app uses different algorithms or models than an agent or a virtual assistant such as Alexa.

### 4. Syntactic parsing techniques

- Segmentation: divides larger text into smaller, meaningful chunks, usually at sentence-ending punctuation.
- Tokenization: splits sentences into words, parts of words or single characters called tokens. It is fairly easy in English because spaces separate words and long combined words are rare. It is harder in languages such as Thai, Chinese or German, where it relies on vocabulary and morphology knowledge.
- Stemming: reduces words to a root form, or stem. For example, breaking, breaks and unbreakable all reduce to break. It reduces word-form variation but may not give the most accurate stem, depending on context.
- Lemmatization: like stemming, but it takes the part of speech into account to get a more valid root word, called a lemma. For example, the noun 'leaves' gives the lemma 'leaf' and the verb 'leaves' gives the lemma 'leave'. Stemming might give 'leave' for both.
- Part of speech tagging: assigns a grammatical label (noun, adjective, verb and so on) to each word. It helps computers understand sentence syntax.
- Named entity recognition (NER): identifies and classifies named entities such as people, dates, places and organizations. It helps with question answering and information extraction.

### 5. Semantic analysis techniques

- Syntactic steps capture the structure of text but not the soft-skill nuances of human language. Semantic parsing analyzes the grammatical format of sentences and the relationships between words and phrases to find a meaning representation.
- Sentiment analysis: determines whether text (a sentence, post, review or tweet) expresses a positive, negative or neutral sentiment, meaning a feeling or attitude. Example: 'I had to wait a very long time for my haircut.' is negative. Businesses use it to learn how people feel about products and services.
- Intent analysis: works out what someone wants or means. Example: 'I can't log in to my account' shows an intent to get help accessing the account, so the agent might explain how to reset the password. AI assistants use it to understand requests and respond appropriately.
- Context (discourse) analysis: uses the surrounding situation, details, previous conversation or topic to interpret text. Example: 'They had a ball' could mean a fancy dance, sports equipment or a lot of fun.
- Each technique can be powered by different algorithms, depending on the task and the complexity of the analysis. Together they give a more sophisticated and accurate understanding of text and speech.

### 6. Big picture

- Most NLP study to date uses English, but there is a great deal of research in differently structured languages such as Spanish, French, Farsi, Urdu, Chinese and Arabic.
- NLP is evolving rapidly, leading to better language understanding, cross-language capabilities and integration with other AI fields.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Parsing | Breaking down text or speech into smaller parts and classifying them for NLP. |
| Syntactic parsing | Analyzing language to identify its underlying grammatical structure. |
| Semantic parsing | Deriving meaning from language, including relationships between words and phrases. |
| Segmentation | Dividing larger text into smaller meaningful chunks, usually at sentence-ending punctuation. |
| Tokenization | Splitting sentences into tokens: words, parts of words or characters. |
| Token | An individual word, part of a word or single character produced by tokenization. |
| Stemming | Reducing words to a root form (stem), which may not be the most accurate root. |
| Lemmatization | Reducing words to a valid root (lemma) by taking part of speech into account. |
| Part of speech tagging | Labeling each word with its grammatical part of speech. |
| Named entity recognition (NER) | Identifying and classifying named entities such as people, dates, places and organizations. |
| Sentiment analysis | Determining whether text expresses positive, negative or neutral sentiment. |
| Intent analysis | Understanding what a person wants or means by what they say or write. |
| Context (discourse) analysis | Using surrounding information, such as prior conversation or topic, to interpret text. |
| Morphology | How parts of words can be combined or uncombined to make new words. |
| Pragmatics | The context and intent behind cultural or geographic language use. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] List the eight basic elements of natural language and define each.
- [ ] Explain why ambiguity (bison, buoy examples) makes NLP hard.
- [ ] Define parsing, syntactic parsing and semantic parsing.
- [ ] Describe segmentation, tokenization, stemming, lemmatization, part of speech tagging and NER.
- [ ] Explain the difference between stemming and lemmatization.
- [ ] Explain why tokenization is harder in Thai, Chinese or German.
- [ ] Distinguish sentiment, intent and context analysis, with an example of each.
- [ ] Remember that parsing approaches differ by goal, for example a translation app versus a virtual assistant.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which NLP technique uses the part of speech to more accurately find the root of a word?

- [ ] A. Segmentation
- [ ] B. Tokenization
- [ ] C. Stemming
- [x] **D. Lemmatization** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Lemmatization takes the part of speech into account to arrive at a valid root word (lemma). Stemming reduces words to a root without considering part of speech, so it can be less accurate. Segmentation splits text into chunks and tokenization splits sentences into tokens.

### Question 2

What is the term for finding the underlying structure of text in NLP?

- [ ] A. Parts of speech
- [x] **B. Parsing** ✅
- [ ] C. Morphology
- [ ] D. Sentiment

**Answer:** B

> [!TIP]
>
> **Why:** Parsing breaks text or speech into smaller parts and classifies them to find structure and meaning. Parts of speech are labels, morphology is about word formation, and sentiment is a feeling or attitude.

### Question 3

A customer types 'I can't log in to my account' into a support agent. Which analysis recognizes that the person wants help accessing their account?

- [ ] A. Sentiment analysis
- [x] **B. Intent analysis** ✅
- [ ] C. Tokenization
- [ ] D. Named entity recognition

**Answer:** B

> [!TIP]
>
> **Why:** Intent analysis determines what someone wants or means. Sentiment analysis would only classify the feeling as positive, negative or neutral.

### Question 4

Which technique helps decide whether 'They had a ball' refers to a dance, sports equipment or fun?

- [x] **A. Context (discourse) analysis** ✅
- [ ] B. Stemming
- [ ] C. Segmentation
- [ ] D. Part of speech tagging

**Answer:** A

> [!TIP]
>
> **Why:** Context analysis uses the previous conversation or topic to interpret ambiguous statements.

### Question 5

Which of the following are syntactic parsing techniques? (Select all that apply.)

- [x] **A. Tokenization** ✅
- [x] **B. Named entity recognition** ✅
- [ ] C. Sentiment analysis
- [x] **D. Part of speech tagging** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Tokenization, NER and part of speech tagging are syntactic parsing steps. Sentiment analysis is a semantic analysis technique.

### Question 6

Why is tokenization more complicated in languages such as Thai, Chinese or German than in English?

- [ ] A. They have no vocabulary
- [x] **B. It relies heavily on vocabulary and morphology knowledge, because words are not as simply separated by spaces or have long combined words** ✅
- [ ] C. They can't be parsed by computers
- [ ] D. They don't use sentences

**Answer:** B

> [!TIP]
>
> **Why:** English words are mostly separated by spaces and rarely combined into long words. Other languages need vocabulary and morphology knowledge to tokenize accurately.

### Question 7

Which element of natural language describes the meaning of words, phrases and sentences?

- [ ] A. Syntax
- [x] **B. Semantics** ✅
- [ ] C. Phonology
- [ ] D. Morphology

**Answer:** B

> [!TIP]
>
> **Why:** Semantics is meaning. Syntax is how words combine into sentences, phonology covers sounds, and morphology covers word parts.

### Question 8

The review 'I had to wait a very long time for my haircut.' would most likely be classified by sentiment analysis as:

- [ ] A. Positive
- [x] **B. Negative** ✅
- [ ] C. Neutral
- [ ] D. A named entity

**Answer:** B

> [!TIP]
>
> **Why:** The text expresses dissatisfaction with a long wait, so the sentiment is negative.

### Question 9

Stemming reduces breaking, breaks and unbreakable to which root?

- [ ] A. brake
- [x] **B. break** ✅
- [ ] C. broke
- [ ] D. able

**Answer:** B

> [!TIP]
>
> **Why:** The unit's example reduces all of these forms to the stem 'break'.

### Question 10

Which technique identifies people, dates, places and organizations in text?

- [x] **A. Named entity recognition** ✅
- [ ] B. Lemmatization
- [ ] C. Segmentation
- [ ] D. Intent analysis

**Answer:** A

> [!TIP]
>
> **Why:** NER identifies and classifies named entities. It supports tasks such as question answering and information extraction.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | B |
| 3 | B |
| 4 | A |
| 5 | A, B, D |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | B |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Learn About Natural Language Parsing](https://trailhead.salesforce.com/content/learn/modules/natural-language-processing-basics/learn-about-natural-language-parsing)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Natural Language Processing Basics**](../README.md) · [⬅️ Previous **1️⃣ Get to Know Natural Language Processing**](../01-get-to-know-natural-language-processing/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
