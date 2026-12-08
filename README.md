# Customer Review Analysis Using NLP

An end-to-end NLP and Business Intelligence pipeline that scrapes live Google Play Store reviews for Swiggy (`in.swiggy.android`), scores customer sentiment, extracts top complaint themes, pinpoints regressions across app releases, and visualizes insights in an interactive 4-page dashboard.

---

## 🎯 Project Goal
Transform thousands of unstructured Play Store reviews into actionable product and operations insights by answering:
1. What are the primary drivers of 1-star and negative reviews?
2. How do customer sentiment and star ratings trend over time?
3. Which specific app versions (`4.12x`) caused spikes in customer complaints?

---

## 🛠️ Tech Stack
* **Data Collection:** `google-play-scraper`, `pandas`
* **NLP & Modeling:** `spaCy` (`en_core_web_sm`), `vaderSentiment` / Hugging Face `transformers`, `scikit-learn` (TF-IDF + NMF Topic Modeling), `wordcloud`
* **Visualization & BI:** `matplotlib`, `seaborn`, Power BI / Tableau

---

## 📂 Pipeline Architecture
1. **Phase 1 — Live Scraping:** Pulled 5,000+ recent reviews (`content`, `score`, `at`, `appVersion`, `thumbsUpCount`, `replyContent`).
2. **Phase 2 — Exploratory Data Analysis (EDA):** Analyzed star rating skew, monthly rating trends, word-count vs. rating correlation, and Hinglish / short-review proportions.
3. **Phase 3 — NLP Text Cleaning:** Lowercased text, removed URLs/symbols, preserved negation words (`not`, `no`, `never`), removed domain stopwords, and lemmatized via `spaCy`.
4. **Phase 4 — Sentiment Scoring & Audit:** Scored raw text polarity (`positive`, `neutral`, `negative`), validated accuracy on a 200-review stratified hand-labeled sample, and flagged star-vs-text mismatches.
5. **Phase 5 — Complaint Discovery:** Extracted top nouns, bigrams, word clouds, and 5 core complaint themes across negative reviews.
6. **Phase 6 — Version & Trend Analysis:** Tracked negative sentiment share across chronological releases (`>= 30` reviews per version), flagging regressions in `4.122.0` (29.27% negative) and `4.123.1` (32.26% negative).

---

## 📊 Key Findings at a Glance
* **Top Complaint Drivers:** Customer support bottlenecks, order cancellations & delayed refunds, and late deliveries.
* **Release Regression:** Negative review share increased from **27.35%** on version `4.121.2` to **29.27%** on `4.122.0` (`n = 2,901`), with early signals reaching **32.26%** on `4.123.1`.
* **Review Length Effect:** 5-star reviews cluster at 1–2 words, while negative reviews carry detailed multi-sentence operational feedback.
