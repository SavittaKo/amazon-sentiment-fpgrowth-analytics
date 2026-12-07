# Automated Deep Sentiment Analysis and Visualization of Customer Satisfaction on The Amazon Platform

Developed an automated data pipeline using Python, PySpark, and Databricks to collect, clean, and transform Amazon customer reviews. Applied sentiment analysis and association rule mining to extract customer insights and developed interactive Power BI dashboards to present the results and support data-driven decision-making.

-----------------------

## Project Architecture & Workflow

The data pipeline follows the "Medallion Architecture" to ensure scalability, data quality, and structured analytical readiness:

1. Bronze Layer (Data Ingestion)
Raw Amazon product and review data are collected through APIs and other raw data sources, then ingested into Databricks for further processing.

2. Silver Layer (Data Cleaning & Sentiment Scoring)
The collected data are cleaned and prepared through text preprocessing, including tokenization, stopword removal, and normalization. The VADER (Valence Aware Dictionary and sEntiment Reasoner) lexicon model is then used to analyze the sentiment of each review and classify it as Positive, Neutral, or Negative.

3. Gold Layer (Association Rule Mining & Aggregation)
The FP-Growth algorithm is applied to identify frequent itemsets and keyword combinations with high Lift values. The results are evaluated using Support, Confidence, and Lift, then stored in curated analytical tables for BI reporting.

4. Business Intelligence (Dashboard)
The final results are presented through a four-page interactive Power BI dashboard, covering overall customer sentiment, product pain point analysis, selling point discovery, and review authenticity checks.

## Repository Structure

1. Databricks: Databricks notebooks (.ipynb) organized by Medallion layers
2. Databricks_output_datasets: Processed datasets (sentiment scores & FP-Growth rules) for BI
3. PowerBI_dashboard: Power BI dashboard screenshots
4. README.md: Project overview, methodology, key insights, and dashboard preview

## Scope & Data Sampling

Three product categories were selected using a Fact-Based Quota Sampling Framework to evaluate how well the sentiment analysis and association rule mining methods perform across different types of consumer decision-making:

1. Kitchen & Dining (Air Fryer): Reviews mainly focus on practical use, ease of cleaning, and overall product performance in daily life.
2. Electronics (Wireless Headphones): Reviews cover both technical and lifestyle aspects, including sound quality, battery life, and wearing comfort.
3. Beauty & Personal Care (Face Serum): Reviews are more subjective and often involve personal skin conditions, ingredient effectiveness, and trust in the product.

## Key Insights & Findings

1. Kitchen & Dining (Air Fryer): Convenience and ease of maintenance are the main factors mentioned in positive reviews. High-Lift association rules, such as {clean, easy, air}, show that ease of cleaning is an important selling point.
2. Electronics (Wireless Headphones): This category received the highest average positive sentiment, with a VADER Compound Score of approximately 0.86. Positive feedback mainly relates to sound quality, battery life, and wearing comfort.
3. Beauty & Personal Care (Face Serum): Ingredient-related keywords, such as "vitamin", showed a high Lift value of 25.57. The error analysis also revealed a limitation of the VADER lexicon model. Certain words describing existing skin conditions, such as "acne" and "damaged", may be classified as negative even when they appear in reviews describing positive treatment results.

## Power BI Dashboard Preview

- Page 1: Overview
(PowerBI_dashboard/01_overview.png)

- Page 2: Product Pain Points
(PowerBI_dashboard/02_product_pain_points.png)

- Page 3: Key Selling Points & Strengths
(PowerBI_dashboard/03_selling_points.png)

- Page 4: Review Credibility & Reliability Check
(PowerBI_dashboard/04_review_credibility.png)

## Tech Stack

- Data Engineering & Processing: Python, PySpark, SQL, Databricks (Medallion Architecture)
- NLP & Data Mining: VADER Sentiment Analysis, FP-Growth Algorithm
- Data Visualization: Microsoft Power BI
