# AI-Powered Customer Support Ticket Intelligence Dashboard

## Overview
Analyzes 8,469 customer support tickets using NLP sentiment analysis 
and rule-based escalation scoring to help support teams prioritize 
high-risk tickets before they escalate.

## Features
- Sentiment analysis using pretrained DistilBERT model (HuggingFace)
- Escalation risk scoring (High/Medium/Low) based on sentiment, 
  priority, and resolution status
- SQL-based data storage and querying
- Interactive Power BI dashboard

## Key Insights
- 7,093 tickets (83%) showed negative sentiment
- 3,560 tickets flagged as High Risk for escalation
- 5,700 tickets remain unresolved

## Tech Stack
Python (Pandas, Transformers/HuggingFace) | SQLite | Power BI

## Business Impact
Enables support teams to proactively identify frustrated customers 
and prioritize response, reducing churn risk.
