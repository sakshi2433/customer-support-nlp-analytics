# Customer Support NLP Analytics

NLP-based analysis of 50,000+ consumer complaints sourced from the CFPB (Consumer Financial Protection Bureau) dataset. Surfaces complaint trends, sentiment patterns, and high-frequency issues by product and company — the kind of analysis a real customer support or product team would use.

---

## What this project does

- Cleans and preprocesses raw complaint text at scale (50k+ rows)
- Extracts key themes using tokenization, lemmatization, and bigram analysis
- Scores sentiment per complaint using VADER (valence-aware sentiment)
- Visualises complaint volume, sentiment, and top issues by product and company
- Produces reusable analysis scripts designed for any complaint dataset

---

## Key findings

- Mortgage and credit card products had the highest complaint volumes
- Sentiment scores were significantly more negative for debt collection complaints vs. other categories
- Bigram analysis revealed recurring phrase patterns (e.g. "credit report", "payment received") that map cleanly to product failure modes
- Several companies had disproportionately high complaint counts relative to their market share

---

## NLP pipeline

```
Raw text
   ↓ Lowercasing + punctuation removal
   ↓ Tokenization (NLTK word_tokenize)
   ↓ Stopword removal
   ↓ Lemmatization (WordNetLemmatizer)
   ↓ Bigram extraction (NLTK BigramCollocationFinder)
   ↓ Sentiment scoring (VADER SentimentIntensityAnalyzer)
   ↓ Aggregation + visualisation
```

---

## Project structure

```
customer-support-nlp-analytics/
├── notebooks/
│   └── complaint_analysis.ipynb   # Full analysis walkthrough
├── src/
│   ├── preprocessing.py           # Text cleaning pipeline
│   ├── sentiment.py               # VADER scoring module
│   └── visualisation.py           # Reusable plotting functions
├── data/
│   └── README.md                  # Dataset source and download instructions
├── outputs/
│   └── plots/                     # Generated visualisations
└── README.md
```

---

## How to run

```bash
# Clone and install dependencies
git clone https://github.com/sakshi2433/customer-support-nlp-analytics
cd customer-support-nlp-analytics
pip install -r requirements.txt

# Download NLTK data (first run only)
python -c "import nltk; nltk.download('punkt'); nltk.download('stopwords'); nltk.download('wordnet'); nltk.download('vader_lexicon')"

# Run the analysis notebook
jupyter notebook notebooks/complaint_analysis.ipynb
```

---

## Dataset

Consumer complaint data from the [CFPB Consumer Complaint Database](https://www.consumerfinance.gov/data-research/consumer-complaints/) — a public dataset with 3M+ real complaints across financial products.

---

## Tech stack

![Python](https://img.shields.io/badge/Python-3670A0?style=flat&logo=python&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-NLP-green?style=flat)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualisation-orange?style=flat)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)

---

> **Author:** Sakshi · [GitHub](https://github.com/sakshi2433) · [Email](mailto:sakshi240905@gmail.com)
