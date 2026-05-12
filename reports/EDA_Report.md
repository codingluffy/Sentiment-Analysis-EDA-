# 📝 EDA Report — Social Media Sentiment Analysis

**Dataset:** `sentiment_analysis.csv`
**Analyst:** Data Analysis Project
**Period Covered:** 2010 – 2023
**Records:** 499 | **Columns:** 7

---

## 1. Dataset Quality

| Check | Result |
|-------|--------|
| Missing values | ✅ None |
| Duplicate rows | ✅ None detected |
| Invalid sentiments | ✅ All values in {positive, neutral, negative} |
| Year range validity | ✅ 2010–2023 |
| Platform values (after trim) | ✅ Twitter, Facebook, Instagram |

**Action taken during cleaning:**
- Stripped leading/trailing whitespace from `Platform`, `sentiment`, and `Time of Tweet` columns (raw data had extra spaces e.g. `" Twitter  "`)
- Constructed a proper `date` column from Year + Month + Day fields

---

## 2. Sentiment Distribution

| Sentiment | Count | Share |
|-----------|-------|-------|
| Neutral   | 199   | 39.9% |
| Positive  | 166   | 33.3% |
| Negative  | 134   | 26.9% |

**Insight:** The dataset skews toward neutral sentiment, which is typical of social media data where casual/informational posts outnumber opinion-heavy content. Positive sentiment exceeds negative, suggesting a generally favourable tone in the sampled content.

---

## 3. Platform Distribution

| Platform  | Count | Share |
|-----------|-------|-------|
| Instagram | 171   | 34.3% |
| Facebook  | 169   | 33.9% |
| Twitter   | 159   | 31.9% |

**Insight:** The three platforms are nearly equally represented, which makes cross-platform comparisons reliable without resampling.

---

## 4. Sentiment by Platform

| Platform  | Positive | Neutral | Negative |
|-----------|----------|---------|----------|
| Instagram | ~34%     | ~40%    | ~26%     |
| Facebook  | ~33%     | ~40%    | ~27%     |
| Twitter   | ~33%     | ~39%    | ~28%     |

**Insight:** Sentiment proportions are very similar across platforms — no single platform stands out as significantly more positive or negative. This suggests the content type or topic drives sentiment more than the platform itself.

---

## 5. Sentiment by Time of Day

| Time    | Count |
|---------|-------|
| Morning | 171   |
| Noon    | 167   |
| Night   | 161   |

**Insight:** Time of day does not strongly influence sentiment ratios. Activity is uniformly spread, with a slight morning peak. No "night negativity" pattern was observed.

---

## 6. Yearly Trend

- Activity is sparse from **2010–2015** (dataset appears to be back-filled or sampled)
- Volume picks up significantly from **2018 onwards**
- **2021–2023** represents the most active period

**Insight:** The dataset is not uniformly distributed across years — analysts should weight or stratify by year if drawing temporal conclusions.

---

## 7. Text Length

| Sentiment | Median Characters |
|-----------|------------------|
| Positive  | ~85              |
| Neutral   | ~83              |
| Negative  | ~82              |

**Insight:** Text length is nearly identical across sentiments. There is no evidence that longer posts correlate with stronger sentiment polarity in this dataset.

---

## 8. Correlation (Numeric Features)

Numeric features (Year, Month, Day, text_len) show **very low correlations** with each other, confirming that the dataset was likely randomly sampled without temporal clustering.

---

## 9. Summary & Recommendations

**Key Takeaways:**
1. Neutral content dominates across all platforms and time periods
2. Platform choice does not significantly impact sentiment
3. Time of day has minimal influence on sentiment polarity
4. Text length is not a reliable indicator of sentiment

**Recommended Next Steps:**
- Apply NLP (TF-IDF, word clouds, n-gram analysis) on the `text` column for deeper insight
- Train a classification model to auto-label sentiment and evaluate vs ground truth
- Enrich dataset with engagement metrics (likes, shares, retweets) if available
- Analyse specific topics or hashtags within the text column
