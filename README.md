# Day 08 — Consumer Sentiment Analysis

## Problem statement
What are customers actually saying in their reviews — and what are
the top complaint themes driving negative sentiment?

## Dataset
- Amazon Fine Food Reviews (Kaggle)
- 568,454 reviews sampled to 50,000 · Oct 1999–Oct 2012

## What was built
- VADER sentiment scoring on 50,000 reviews
- Sentiment distribution and time trend analysis
- Word clouds for positive and negative reviews
- Top complaint keyword frequency analysis
- VADER validation against star ratings

## Key findings
- Majority of reviews are positive — consistent with Amazon fine food category
- Top complaints: taste/smell quality, expired products, packaging damage
- Expired product complaints are the highest-priority actionable fix
- VADER scores correlate correctly with star ratings — model validated

## Business recommendations
1. Investigate taste/smell complaints by product category
2. Implement freshness date monitoring — expired products are an immediate fix
3. Review packaging standards with suppliers

## Tools
Python · NLTK · VADER · WordCloud · Matplotlib · Seaborn · VS Code
