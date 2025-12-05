# 📝 Customer Complaint NLP Analysis (Python, NLTK, Matplotlib)

A complete NLP-based data analysis project exploring 50,000+ synthetic consumer complaints.  
This project demonstrates end-to-end text preprocessing, sentiment analysis, bigram extraction, and visualization to uncover customer pain points and dissatisfaction drivers in financial services.

---

## 📌 Project Overview

The goal of this project is to analyze consumer complaint text and identify:

- Common issues customers report  
- Sentiment patterns across products, companies, and states  
- Frequent keywords and bigrams revealing root causes of dissatisfaction  
- Monthly complaint trends  

The dataset contains **50,000 synthetic complaints** modeled on real consumer finance data, making the project realistic and portfolio-ready.

---

## 🧰 Tech Stack

- **Python**
- **Pandas & NumPy**
- **NLTK (stopwords, tokenization, lemmatization)**
- **VADER Sentiment Analysis**
- **Matplotlib & Seaborn**
- **WordCloud**

---

## 📂 Project Structure

Customer-Support-NLP/
│── data/
│ └── consumer_complaints_synthetic_50k.csv
│
│
│── notebooks/
│ └── complaints_nlp_analysis.ipynb
│
│── visuals/
│ ├── complaints_wordcloud.png
│ ├── sentiment_by_product.png
│ └── ...
│
└── README.md


---

## 🧹 NLP Pipeline

### 1. Text Cleaning  
- Lowercasing  
- Removing punctuation & numbers  
- Tokenization  
- Stopword removal  
- Lemmatization  

### 2. Sentiment Analysis  
Using **VADER**, each complaint receives a:  
- sentiment score  
- sentiment label (Negative / Neutral / Positive)

### 3. Feature Engineering  
- Month extracted for trend analysis  
- Bigrams generated using CountVectorizer  

---

## 📊 Key Visualizations

### ✔ Number of Complaints Over Time  
Shows stable monthly complaint volumes with periodic spikes.

### ✔ Complaints by Product  
All major financial products (credit card, loan, mortgage, etc.) show consistently high complaint volume.

### ✔ Sentiment Distribution  
Majority of complaints are **negative**, as expected in customer grievance data.

### ✔ Sentiment by Product  
Negative sentiment dominates across all product categories.

### ✔ Word Cloud  
Highlights common complaint themes like “facing issue,” “reported dispute,” “charged incorrectly,” and “extremely dissatisfied.”

### ✔ Top 20 Words & Bigrams  
Identifies phrases such as “reported dispute,” “problem remains,” and “charged incorrectly,” revealing recurring problem types.

### ✔ Sentiment by Issue  
Billing disputes show the highest negative sentiment among all issue categories.

### ✔ Sentiment by Company  
All major companies show predominantly negative sentiment, with minor variation in neutral responses.

### ✔ Complaints by State  
Complaint volume is evenly distributed across major states.

---

## 📈 Key Insights

- Customer grievances are consistently high across all financial products.  
- Billing disputes and incorrect charges are the strongest drivers of negative sentiment.  
- Most complaints remain unresolved or persist over time, as reflected in common keywords.  
- Complaint volume is steady across months, suggesting continuous operational issues.  
- Negative sentiment dominates in every company and product category.  
- Issues like *incorrect charge*, *identity theft*, and *account closure* appear frequently in bigrams.

---



