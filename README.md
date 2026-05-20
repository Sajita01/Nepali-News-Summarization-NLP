# Nepali News Summarization — NLP System

> Minor Academic Project | Tribhuvan University
> Himalaya College of Engineering | 2024

## Project Overview
An automatic text summarization system for Nepali-language 
news articles using Natural Language Processing (NLP) techniques.
This project addresses the challenge of low-resource language 
processing for Nepali — a language with limited NLP datasets 
and tools compared to English.

The system extracts the most important sentences from Nepali 
news articles and presents a concise, readable summary — 
saving readers time while preserving key information.

---

## Problem Statement
Nepali is a low-resource language with limited NLP support.
Most summarization tools work only for English. Nepali news 
readers face information overload with no automated tools 
to quickly summarize articles in their native language.

This project builds a summarization pipeline specifically 
designed for Nepali text — handling Devanagari script, 
tokenization challenges, and limited training data.

---

## Features
- Automatic extractive summarization of Nepali news articles
- Devanagari script text preprocessing and cleaning
- TF-IDF and TextRank based sentence scoring
- Transformer-based approach using Hugging Face models
- Web interface to input articles and view summaries instantly
- Handles low-resource language challenges

---

## Tech Stack

| Area | Technologies |
|---|---|
| Language | Python |
| NLP | NLTK, Hugging Face Transformers |
| Summarization | TF-IDF, TextRank, Transformer models |
| Web Framework | Flask |
| Dataset | Nepali Corpus datasets |
| Script | Devanagari |

---

## How It Works

### Step 1 — Text Preprocessing
- Raw Nepali news article is taken as input
- Devanagari text is cleaned and normalized
- Sentence tokenization handles Nepali punctuation (। ॥)
- Stop words and noise are removed

### Step 2 — Extractive Summarization
**TF-IDF Method:**
- Term Frequency-Inverse Document Frequency scores 
  each word across all sentences
- Sentences with highest scoring words are selected
- Top N sentences form the summary

**TextRank Method:**
- Builds a sentence similarity graph
- Applies PageRank algorithm on sentences
- Most central/important sentences are extracted

### Step 3 — Transformer-based Approach
- Fine-tuned Hugging Face transformer model on 
  curated Nepali corpus dataset
- Handles sequence-to-sequence summarization
- Explores abstractive summarization for Nepali

### Step 4 — Web Interface
- Flask web app allows users to paste any Nepali article
- System returns a clean summary instantly
- Simple and accessible UI

---

## Key Challenges Solved
- **Low-resource language:** Limited Nepali NLP datasets 
  available — curated and preprocessed custom dataset
- **Devanagari tokenization:** Standard tokenizers fail 
  on Nepali script — built custom preprocessing pipeline
- **No existing Nepali summarizer:** Built from scratch 
  with multiple approaches and compared results

---
## How to Run
```bash
# Clone the repository
git clone https://github.com/Sajita01/Nepali-News-Summarization

# Install dependencies
pip install -r requirements.txt

# Run the Flask web app
python web_app/app.py

# Open browser
http://localhost:5000
```

---

## Results
- Successfully summarizes Nepali news articles
- Extractive methods (TF-IDF, TextRank) produce 
  coherent and relevant summaries
- Transformer approach shows promising results 
  for abstractive summarization
- System handles multiple news categories: 
  politics, sports, technology, entertainment

---

## Future Improvements
- Fine-tune larger multilingual models (mBERT, XLM-R) 
  on bigger Nepali corpus
- Add abstractive summarization with better coverage
- Support for other Nepali dialects and regional variations
- Mobile app for on-the-go news summarization
- Extend to other low-resource South Asian languages

---

## Author
**Sajita Khadka**
- GitHub: [Sajita01](https://github.com/Sajita01)
- LinkedIn: [Sajita Khadka](https://www.linkedin.com/in/sajita-khadka-758ab52b3/)
- Email: sajitakhadka48@gmail.com

**Institution:** Himalaya College of Engineering (HCOE),  
Tribhuvan University, Lalitpur, Nepal
