# Customer-Segmentation-and-Retention-Analysis

I am building this project to get properly good at SQL on a real, messy transaction file, and to answer a question that every retail business asks: which customers are worth the most, and where do we lose them?

Status: in progress. I update this file as I finish each part.

## The question

Which customer groups bring the most revenue, how many customers come back after their first purchase, and what should the business do differently for each group?

## The data

The Online Retail II dataset from the UCI Machine Learning Repository: [add the link here]. It contains transactions from a UK online retailer, with invoice number, product, quantity, price, invoice date, customer ID and country. I loaded [number] rows into [database name].

## Plan and progress

1. Clean the data in SQL: remove cancelled invoices, missing customer IDs and bad prices (not started)
2. Check the cleaning with a few sanity queries (not started)
3. Build recency, frequency and monetary value per customer using CTEs and window functions (not started)
4. Score customers and name the segments (not started)
5. Build a monthly cohort retention table (not started)
6. Write what the business should do for each segment (not started)
7. Optional, only if time allows: show the results in a Power BI dashboard. Otherwise I will use result tables and a few Python charts (not started)

## What I found

To be filled in with my own results as I finish each step.

- Rows before cleaning: [number]
- Rows after cleaning: [number], and what I removed: [numbers per reason]
- Number of customers: [number]
- Segment sizes and revenue share: [fill in from my results]
- Retention after month 1, 3 and 6: [fill in from my results]

## Limits

To be filled in. Things I already know to check: the data covers one UK retailer over a limited period, customers without an ID are removed, and the date I use as "today" for recency is my own choice, which I will state here.

## Repository contents

- data: how to download the dataset (the file itself is too large to store here)
- sql: the queries, numbered in the order I wrote them
- notebooks: any Python checks
- dashboard: the Power BI file, if I build it
- images: charts and screenshots used in this README

## Author

Vanshdeep Sharma, ECE student at UIET, Panjab University (batch of 2027).
<br> GitHub: https://github.com/VanshdeepSharma2005
