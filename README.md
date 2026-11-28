# Introduction to Data Science (CSIE35450)

Coursework from **CSIE35450 Introduction to Data Science** at National Dong Hwa University (NDHU). It covers web scraping with Requests, BeautifulSoup and Selenium, data processing with NumPy and pandas, visualization with Matplotlib, and basic classification with scikit-learn.

The highlight is the **final project**, which scrapes and analyzes live Twitch streams.

---

## Final project: Twitch stream analysis

📁 [`final-project-twitch-analysis/`](final-project-twitch-analysis/)

I scraped the top 30 live streams in each of five popular Twitch categories (150 streams in total) with Selenium. For each stream I collected the title, creator, viewer count, stream language and links. Then I cleaned and analyzed the data and trained classifiers to predict a stream's category.

| Notebook | What it does |
|---|---|
| [`01-scrape-twitch-streams.ipynb`](final-project-twitch-analysis/01-scrape-twitch-streams.ipynb) | Selenium scraper for 5 categories. Cleans viewer counts (e.g. "1.9K viewers" → 1900) and saves one CSV per category. |
| [`02-analysis-and-classification.ipynb`](final-project-twitch-analysis/02-analysis-and-classification.ipynb) | Merges the datasets, detects each title's language (English, Korean, Japanese or Chinese) with Unicode ranges, and compares Decision Tree, Naive Bayes and SVM classifiers. |

<img src="final-project-twitch-analysis/charts/viewers-by-category.png" width="420" alt="Total viewers across the top 30 streams in each category">

**Findings (single snapshot):**
- **GTA V drew the most viewers** across its top 30 streams (about 74K), followed by League of Legends (about 56K), Valorant (about 49K) and Just Chatting (about 44K). Apex Legends was far behind (about 13K).
- **Most streams were in English or Chinese**, with only a few in Japanese or Korean.

**What I'd improve:**
- The classifiers used the row ID as a feature. Rows were stacked category by category, so the ID gives away the answer, and the 93% Decision Tree accuracy is inflated. A fair version would drop the ID and use features like viewer count, language and title text.
- One snapshot can't capture viewing patterns. Scraping at regular intervals over several days would.
- Twitch changes its page class names often, so the XPath selectors need updating before the scraper will run again.

---

## Midterm

📁 [`midterm/`](midterm/)

| Task | What it does |
|---|---|
| [`q1-grade-calculator`](midterm/q1-grade-calculator/) | Computes weighted midterm and final grades from quiz, exam and attendance scores with pandas. |
| [`q2-taiwan-population`](midterm/q2-taiwan-population/) | Groups Taiwan's population by age group (youth, young adults, adults, elderly) using National Development Council projections for 2013–2023. |
| [`q3-city-population-crawler`](midterm/q3-city-population-crawler/) | Scrapes city populations with Selenium and plots the largest and smallest cities. |
| [`q4-satellite-image-crawler`](midterm/q4-satellite-image-crawler/) | Finds and downloads the day's satellite image from Taiwan's Central Weather Administration website. |

---

## Homework

📁 [`homework/`](homework/)

| Assignment | Topic |
|---|---|
| [`hw05-1-ndhu-activities-scraper`](homework/hw05-1-ndhu-activities-scraper.ipynb) | Scrapes NDHU campus activity listings with Requests and BeautifulSoup. |
| [`hw05-2-huggingface-models-scraper`](homework/hw05-2-huggingface-models-scraper.ipynb) | Scrapes model names and update times from the Hugging Face models page. |
| [`hw09-selenium-weather-scraper`](homework/hw09-selenium-weather-scraper.ipynb) | Collects daily high and low temperatures for Taiwan's counties with Selenium. |
| [`hw10-numpy-data-processing`](homework/hw10-numpy-data-processing.ipynb) | Data generation, imputation, standardization and masking with NumPy. |
| [`hw11-pandas-groupby-analysis`](homework/hw11-pandas-groupby-analysis.ipynb) | Grouping and aggregating high school graduate enrollment statistics with pandas. |

---

## Tools used

Python · Requests · BeautifulSoup · Selenium · NumPy · pandas · Matplotlib · scikit-learn · Jupyter

## How to run

```bash
pip install -r requirements.txt
jupyter notebook
```

The Selenium notebooks expect a `chromedriver.exe` in the same folder as the notebook. Download the version that matches your Chrome from [Chrome for Testing](https://googlechromelabs.github.io/chrome-for-testing/). The scrapers depend on the live websites, so some selectors may have changed since this was written.
