# 📖 Data Dictionary — Sentiment Analysis Dataset

**File:** `sentiment_analysis.csv`
**Rows:** 499 | **Columns:** 7

---

| Column          | Data Type | Unique Values | Description |
|-----------------|-----------|---------------|-------------|
| `Year`          | Integer   | 2010–2023     | Year the tweet/post was published |
| `Month`         | Integer   | 1–12          | Month of publication |
| `Day`           | Integer   | 1–31          | Day of publication |
| `Time of Tweet` | String    | morning, noon, night | Categorical time bucket of the post |
| `text`          | String    | Free text     | Raw content of the social media post |
| `sentiment`     | String    | positive, neutral, negative | Labelled sentiment of the post |
| `Platform`      | String    | Twitter, Facebook, Instagram | Social media platform where post was published |

---

## Notes

- `Time of Tweet` values were trimmed of whitespace during cleaning (raw values had leading/trailing spaces)
- `Platform` values were similarly trimmed (e.g. `" Twitter  "` → `"Twitter"`)
- A derived `date` column was constructed from `Year`, `Month`, `Day` during analysis
- A derived `text_len` column (character count of `text`) was added during EDA
- No missing values exist in any column
