#  Bank Customer Sentiment Analysis

## Overview

Bank Customer Sentiment Analysis is a Natural Language Processing (NLP) project that evaluates customer feedback and identifies the sentiment expressed in each review. The project automatically classifies feedback as Positive, Negative, or Neutral and helps uncover common customer concerns through text analysis.

In addition to sentiment classification, the project generates a Word Cloud from negative reviews, allowing businesses to quickly identify recurring issues and areas that may require attention.

---

## Project Objective

Customer feedback contains valuable information about customer satisfaction and service quality. Manually reviewing hundreds of comments can be time-consuming and inefficient.

This project aims to:

* Analyze customer feedback automatically.
* Classify reviews based on sentiment.
* Measure overall customer satisfaction.
* Identify negative customer experiences.
* Discover common complaints using Word Cloud visualization.

---

## Dataset Information

The dataset contains customer feedback statements collected from banking customers.

Key fields include:

* Customer Feedback
* Predicted Sentiment

The final output dataset contains sentiment labels generated through NLP analysis.

---

## Project Workflow

### 1. Data Loading

* Import banking customer feedback data.
* Inspect and understand the dataset.

### 2. Sentiment Analysis

Using TextBlob, each customer review is analyzed and classified into:

* Positive
* Negative
* Neutral

based on the sentiment polarity score.

### 3. Sentiment Distribution Analysis

* Calculate sentiment counts.
* Visualize sentiment percentages using a pie chart.

### 4. Negative Review Analysis

* Filter customer reviews with negative sentiment.
* Analyze common issues reported by customers.

### 5. Word Cloud Generation

* Merge all negative reviews.
* Generate a Word Cloud to identify frequently mentioned concerns and complaints.

### 6. Export Results

* Save the final dataset with sentiment labels into an Excel file for future analysis.

---

## Technologies Used

* Python
* Pandas
* NumPy
* TextBlob
* Matplotlib
* WordCloud
* Jupyter Notebook

---

## Key Insights

* Automatically classifies customer sentiment from textual feedback.
* Measures overall customer satisfaction levels.
* Identifies negative customer experiences quickly.
* Highlights recurring issues through Word Cloud visualization.
* Converts unstructured customer feedback into actionable insights.

---

## Sample Outputs

Include screenshots of:

* Sentiment Distribution Pie Chart
* Negative Reviews Dataset
* Negative Review Word Cloud
* Final Output Dataset

---

## Skills Demonstrated

* Natural Language Processing (NLP)
* Sentiment Analysis
* Text Analytics
* Data Cleaning
* Data Visualization
* Customer Experience Analysis
* Business Insight Generation

---

## Business Value

This project helps banks understand customer opinions at scale by automatically analyzing feedback. The insights can be used to improve customer service, address common complaints, enhance customer satisfaction, and support better decision-making.

---

## Author

Developed as a Data Analytics and NLP project to demonstrate sentiment analysis, text mining, customer feedback analysis, and business insight generation using Python.
