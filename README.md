# BingePlay — Streaming Analytics (Advanced SQL)

Advanced SQL & Python analytics project for **BingePlay**, a fictional Indian OTT streaming platform, completed as **Minor Project 6** for the **Unlox Academy (Data Science & Data Analytics Track)**.

## Dataset (`bingeplay` MySQL Database)
* `users` — 3,000 rows
* `subscriptions` — 4,497 rows (Basic ₹199, Premium ₹399, Family ₹699)
* `shows` — 100 rows across 7 languages
* `watch_sessions` — 100,351 rows (includes 2 `NULL` `user_id` rows)
* `ratings` — 5,000 rows

## Key Findings (Q1–Q12)
* **Q1 — Active Monthly Revenue:** `2,340` active subscriptions as of 30 June 2024, generating **₹784,260/month**.
* **Q2 — Signup Momentum:** Grew from 350 (Jan) to **600/month** (tied peak in May & June 2024).
* **Q3 — Device Analytics:** **Mobile** leads volume (50,172 sessions); **Laptop** has the highest completion rate (60.51%).
* **Q4 — Rating Distribution:** **71.34%** of ratings are 4–5 stars.
* **Q5 — Originals vs. Acquired:** Originals average **7.92** IMDb rating vs. **6.63** for acquired titles.
* **Q6 — Binge Day Detection:** **414** binge days in Q2 2024 (outlier: `U02292` on `S080` with 15 sessions).
* **Q7 — Q1 Signups Who Never Watched:** **226** users (queried via `LEFT JOIN` + `IS NULL` to handle the `NULL` trap).
* **Q8 — Over-Paying Users:** **6** active Premium/Family users as of 30 June 2024 who only watched Basic-tier shows.
* **Q9 — Upgrade Success Cohort:** **55** Jan 2024 Basic signups upgraded and remained active (avg **64.96 days** to first upgrade).
* **Q10 — Cliffhanger Comebacks:** **4,279** unique comeback events; top show is **Rayalaseema Raga (`S088`)** with **64**.
* **Q11 — Consecutive-Week Streaks:** **1,675** users with 4+ consecutive active ISO weeks (max: **26 weeks**).
* **Q12 — Churn Signal Detection:** **521** users with a 50%+ drop in `watch_minutes` from May to June 2024.

## Tools Used
* **MySQL** (`bingeplay` schema)
* **Python** (`pandas`, `SQLAlchemy`, `pymysql`)
* **Jupyter Notebook** (`bingeplay_Supriya_MP6.ipynb`)
