# Twitter Sentiment Analysis and Visualization

## 📌 Overview

This project was completed as part of **Task 04** of the **Prodigy InfoTech Data Science Internship**.

The objective of this project is to analyze and visualize sentiment patterns in Twitter data to understand public opinion and attitudes toward different brands and topics.

---

## 🎯 Objective

Analyze and visualize sentiment patterns in social media data to understand public opinion and attitudes toward specific topics or brands.

---

## 📂 Dataset

**Dataset:** Twitter Entity Sentiment Analysis

The dataset contains tweets related to different brands and topics, along with their corresponding sentiment labels.

### Features

- Tweet_ID
- Entity
- Sentiment
- Tweet

### Sentiment Categories

- Positive
- Negative
- Neutral
- Irrelevant

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- WordCloud
- Scikit-learn
- Google Colab

---

## 📊 Data Preprocessing

The following preprocessing steps were performed:

- Removed missing tweet records
- Removed duplicate rows
- Converted text to lowercase
- Removed URLs
- Removed mentions (@username)
- Removed hashtags (#)
- Removed numbers
- Removed punctuation
- Removed extra whitespace

---

## 📈 Exploratory Data Analysis

The following visualizations were created:

- Sentiment Distribution
- Sentiment Percentage Distribution
- Top 10 Most Discussed Entities
- Sentiment Distribution Across Top Entities
- Tweet Length Distribution
- Average Tweet Length by Sentiment
- Positive Word Cloud
- Negative Word Cloud
- Top 20 Most Frequent Words
- Top 10 Entities by Average Tweet Length

---

## 📷 Visualizations

### Sentiment Distribution

![Sentiment Distribution](images/sentiment_distribution.png)

---

### Sentiment Percentage

![Sentiment Percentage](images/sentiment_pie_chart.png)

---

### Top 10 Most Discussed Entities

![Top Entities](images/top_entities.png)

---

### Sentiment Distribution Across Top Entities

![Sentiment by Entity](images/sentiment_by_entity.png)

---

### Tweet Length Distribution

![Tweet Length](images/tweet_length_distribution.png)

---

### Average Tweet Length by Sentiment

![Average Tweet Length](images/average_tweet_length.png)

---

### Positive Word Cloud

![Positive Word Cloud](images/positive_wordcloud.png)

---

### Negative Word Cloud

![Negative Word Cloud](images/negative_wordcloud.png)

---

### Top 20 Most Frequent Words

![Top Words](images/top_words.png)

---

### Top 10 Entities by Average Tweet Length

![Average Entity Length](images/top_entities_avg_length.png)

---

## 📌 Key Insights

- The dataset originally contained **74,682 tweets**, which became **71,656 tweets** after cleaning.
- Negative sentiment was the most common sentiment category.
- Microsoft and several gaming-related entities were among the most frequently discussed topics.
- Most tweets were relatively short, reflecting typical Twitter communication.
- Public sentiment varied across different brands and entities.
- Word clouds highlighted commonly used positive and negative terms.
- Frequently occurring words revealed major discussion topics within the dataset.

---

## 📁 Project Structure


```
PRODIGY_DS_04/
│
├── data/
│   └── twitter_training.csv
│
├── images/
│
├── notebook/
│   └── PRODIGY_DS_04.ipynb
│
├── .gitignore
├── README.md
└── requirements.txt
```

---

## 🚀 How to Run

1. Clone the repository.

```
git clone https://github.com/snehaajangir-oss/PRODIGY_DS_04.git
```

2. Install the required libraries.

```
pip install -r requirements.txt
```

3. Open the notebook in Jupyter Notebook or Google Colab.
   
4. Make sure the dataset path matches your folder structure.
   
6. Run all cells sequentially.

---

## 🙏 Acknowledgement

This project was completed as part of the **Prodigy InfoTech Data Science Internship**.
