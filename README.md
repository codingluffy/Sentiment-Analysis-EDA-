# 📊 Social Media Sentiment Analysis — Exploratory Data Analysis

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.x-150458?logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-0.12+-4c72b0)
![License](https://img.shields.io/badge/License-MIT-green)

> A complete exploratory data analysis of social media sentiment across Twitter, Facebook, and Instagram — covering 499 records from 2010 to 2023.

---

## 📁 Project Structure

```
sentiment-analysis-eda/
│
├── data/
│   └── sentiment_analysis.csv       # Raw dataset
│
├── notebooks/
│   └── sentiment_analysis_eda.ipynb # Main EDA notebook (14 sections)
│
├── reports/
│   ├── EDA_Report.md                # Written findings & insights
│   └── data_dictionary.md           # Column descriptions
│
└── README.md
```

---

## 📋 Dataset Overview

| Attribute        | Details                                      |
|------------------|----------------------------------------------|
| **Records**      | 499 rows                                     |
| **Columns**      | 7                                            |
| **Period**       | 2010 – 2023                                  |
| **Platforms**    | Twitter, Facebook, Instagram                 |
| **Sentiments**   | Positive, Neutral, Negative                  |
| **Missing Data** | None                                         |

### Columns

| Column          | Type   | Description                          |
|-----------------|--------|--------------------------------------|
| `Year`          | int    | Year of the tweet                    |
| `Month`         | int    | Month of the tweet                   |
| `Day`           | int    | Day of the tweet                     |
| `Time of Tweet` | str    | Time bucket: morning / noon / night  |
| `text`          | str    | Tweet content                        |
| `sentiment`     | str    | Sentiment label: positive/neutral/negative |
| `Platform`      | str    | Social media platform                |

---

## 🔍 Analysis Sections (Notebook)

| # | Section | Description |
|---|---------|-------------|
| 1 | Setup & Imports | Libraries, color palette, style config |
| 2 | Load & Clean | Whitespace normalisation, date column |
| 3 | Basic Info | dtypes, shape, describe() |
| 4 | Missing Values | Table + bar chart |
| 5 | Sentiment Distribution | Bar + pie chart |
| 6 | Platform Distribution | Horizontal bar chart |
| 7 | Sentiment by Platform | Absolute & normalised stacked bars |
| 8 | Sentiment by Time of Day | Grouped & stacked bars |
| 9 | Yearly Trend | Multi-line chart 2010–2023 |
| 10 | Monthly Pattern | Seasonal line chart |
| 11 | Heatmap | Platform × Sentiment count matrix |
| 12 | Text Length Analysis | Histogram + boxplot |
| 13 | Correlation Matrix | Numeric features heatmap |
| 14 | Summary Statistics | Printed breakdown |

---

## 💡 Key Findings

- **Neutral** is the dominant sentiment (39.9%), followed by Positive (33.3%) and Negative (26.9%)
- **Instagram** generates the highest volume of tweets (34.3%)
- Sentiment distribution is **broadly consistent** across time of day (morning / noon / night)
- **2021–2023** saw the highest activity period in the dataset
- Text length does not vary significantly across sentiment categories

---

## 🚀 How to Run

```bash
# 1. Clone the repo
git clone https://github.com/<your-username>/sentiment-analysis-eda.git
cd sentiment-analysis-eda

# 2. Install dependencies
pip install pandas matplotlib seaborn notebook

# 3. Launch Jupyter
jupyter notebook notebooks/sentiment_analysis_eda.ipynb
```

---

## 🛠 Tech Stack

- **Python 3.10+**
- **Pandas** — data manipulation
- **Matplotlib / Seaborn** — visualisation
- **Jupyter Notebook** — interactive analysis

---

## 📄 License

This project is licensed under the MIT License.
