# D2C Customer RFM Segmentation & Retention Strategy

## Project Overview

This project performs customer segmentation for a Direct-to-Consumer (D2C) business using:

- RFM Analysis
- Customer behavioral analytics
- Support interaction metrics
- Retention strategy recommendation

The project combines transactional, behavioral, and customer support data to identify high-value customers, churn risks, and engagement patterns.

---

## Objectives

- Build RFM-based customer segments
- Integrate non-RFM behavioral signals
- Identify churn-prone customers
- Recommend retention strategies
- Support business decision-making

---

## Datasets Used

- customers.csv
- orders.csv
- support_tickets.csv
- web_events_snapshot.csv
- churn_labels.csv
- intervention_history.csv
- rfm_modeling_snapshot.csv

---

## Features Engineered

### RFM Features
- Recency
- Frequency
- Monetary Value

### Behavioral Features
- Sessions
- Product views
- Cart additions
- Wishlist additions
- Campaign clicks

### Support Features
- Ticket counts
- Sentiment scores
- Resolution time
- Reopened tickets

### Commerce Features
- Return rate
- Discount usage
- Average rating

---

## Customer Segments

- Champions
- Loyal Customers
- At Risk High Value
- Dormant Customers
- Discount Sensitive
- High Engagement Low Conversion
- Unhappy Customers
- New Customers
- Regular Customers

---

## Visualizations

The notebook includes:
- Segment distribution analysis
- Monetary comparison by segment

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Output Files

- segments.csv
- retention_strategy.md
- manual_review_cases.md

---

## Business Impact

This solution helps businesses:
- Improve customer retention
- Increase repeat purchases
- Detect churn risk early
- Personalize customer engagement
- Improve marketing efficiency