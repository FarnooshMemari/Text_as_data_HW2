# Text as Data – Homework 2  
**Sentiment Analysis and TF-IDF**

This repository contains the code and data for Homework 2 of the *Text as Data* course.  
The assignment compares sentiment analysis using raw word counts versus TF-IDF–weighted words.

## Files

- `Homework2.qmd`  
  Reproducible Quarto document containing all data cleaning, sentiment analysis, TF-IDF computation, and comparison steps.

- `sentiment_comparison_hw2.csv`  
  Final table comparing raw-count sentiment and TF-IDF–weighted sentiment for both texts.

- `texts/`  
  Source text files used in the analysis:
  - `A07594__Circle_of_Commerce.txt`
  - `B14801__Free_Trade.txt`

## Methods

The analysis proceeds in four main stages:
1. Tokenization and text cleaning (lowercasing and stopword removal)
2. Sentiment analysis using raw word counts (Bing sentiment lexicon)
3. TF-IDF computation and TF-IDF–weighted sentiment analysis
4. Comparison of raw versus TF-IDF sentiment results

## Output

The primary output is the CSV file `sentiment_comparison_hw2.csv`, which is submitted separately on Canvas.

---
