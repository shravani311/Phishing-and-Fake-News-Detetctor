# Phishing and Fake News Detection System

## Overview
This project is a **web-based system** that detects **phishing URLs** and identifies **fake news articles** using machine learning techniques. It helps users quickly determine the authenticity of websites and news content to enhance online security and awareness.

---

## Features
- **Phishing URL Detection**
  - Uses machine learning models to classify URLs as **safe** or **phishing**.
- **Fake News Detection**
  - Classifies news articles as **real** or **fake** based on textual analysis.
- **Web Interface**
  - User-friendly web application to input URLs or news content for detection.
- **Scalable**
  - Can be extended with more datasets and advanced models for improved accuracy.

---
Usage
Phishing Detection
Enter a URL in the input box.
Click Check URL.
Get classification as Safe or Phishing.
Fake News Detection
Enter news text in the input box.
Click Check News.
Get classification as Real or Fake.

---------

## Technology Stack
- **Backend:** Python, Flask
- **Machine Learning:** Scikit-learn (Logistic Regression, Random Forest, etc.)
- **Frontend:** HTML, CSS, JavaScript
- **Data:** Kaggle datasets for phishing URLs and news articles
- **Model Storage:** Pickle files for trained models

---
Dataset Sources
Phishing URL Dataset – Kaggle
Fake News Dataset – Kaggle

----

## Installation
1. Clone this repository:
```bash
git clone https://github.com/yourusername/phishing-fake-news-detection.git

2. Navigate to the project directory
cd phishing-fake-news-detection

3. Install required packages: pip install <packages>

4. Run the application:
python app.py
