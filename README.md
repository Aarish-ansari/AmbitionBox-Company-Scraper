# 🏢 AmbitionBox Indian Companies Scraper & Dataset

A robust Python web-scraping project designed to extract detailed profiles, employee ratings, and career insights of **~10,000+ top companies in India** listed on AmbitionBox.

## 📌 Project Overview
Scraping modern corporate directories involves navigating heavy bot-protections (`403 Forbidden` blocks). This repository demonstrates how to build a **fault-tolerant, stealthy web scraper** using Python that extracts structured data while respecting server load limits.

The project outputs a clean, analysis-ready CSV dataset (`indian_companies.csv`).

---

## 📊 Dataset Schema (Extracted Features)

The generated dataset contains **7 core data points** for every company:

| Feature | Description | Data Type | Example |
| :--- | :--- | :--- | :--- |
| **Name** | Official registered company name | `String` | *TCS* |
| **Type of Company** | Ownership / Sector classification | `String` | *Public / Foreign MNC* |
| **Rating** | Overall employee satisfaction score | `Float` | *3.8* |
| **Reviews** | Total volume of employee reviews | `String` | *74.5k* |
| **HQ** | Headquarters location | `String` | *Mumbai* |
| **Salaries** | Number of disclosed salary slips | `String` | *512k* |
| **Jobs** | Active job openings on platform | `String` | *1.2k* |

---

## 🛠️ Tech Stack & Concepts Used

* **Language:** Python 3
* **HTML Parsing:** `BeautifulSoup4` (bs4)
* **HTTP Networking:** `Requests`
* **Data Manipulation:** `Pandas`
* **Text Extraction:** Regular Expressions (`re`)

### Key Engineering Highlights in Code:
1. **Anti-Bot Evasion:** Configured modern desktop `User-Agent` headers to bypass automated firewall blocks.
2. **Polite Scraping (Rate Limiting):** Implemented `time.sleep(random.uniform())` to randomize request intervals and prevent IP blacklisting.
3. **Fault Tolerance:** Wrapped DOM selectors in `try-except` blocks so missing data (e.g., unlisted HQs) results in safe `None` values rather than script crashes.
4. **Memory Optimization:** Aggregated page data inside standard Python lists and compiled the DataFrame *once* at the end, avoiding the expensive $O(N^2)$ memory trap of inside-the-loop `pd.concat()`.

---

## 🚀 How to Run Locally

1. Clone this repository:
   ```bash
   git clone [https://github.com/Aarish-ansari/AmbitionBox-Company-Scraper.git](https://github.com/Aarish-ansari/AmbitionBox-Company-Scraper.git)
   
