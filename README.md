# Cognifyz Technologies – Data Analytics Internship Project
## Restaurant Data Analysis

## Project Overview
This project focuses on analysing a real-world restaurant dataset provided as part of the **Cognifyz Technologies (Cognifyz IT Solution Pvt. Ltd.) Data Analysis Internship**. Using Python, the project covers data cleaning, exploratory data analysis (EDA), and data visualisations to uncover actionable business insights across cuisines, cities, pricing, customer ratings, geographical clusters, restaurant chains, and service availability.

---

## Dataset & Data Cleaning
- **Raw Dataset:** 9,551 records and 21 columns (`Dataset.csv`).
- **Cleaning Steps:**
  - Removed 9 rows with missing values in the `Cuisines` column.
  - Verified that there were 0 duplicate records.
  - Standardised column names by replacing spaces with underscores (`_`).
- **Final Cleaned Dataset:** 9,542 restaurants (`Cleaned_Dataset.csv`), used consistently across all levels.

---

## Tools & Technologies Used
- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
- **Environment:** Jupyter Notebook

---

## Project Structure & Key Findings

### Level 1 – Fundamental Analysis
1. **Task 1: Top Cuisines**
   - **North Indian** is the most commonly served cuisine (3,960 restaurants — **41.50%**), followed by **Chinese** (2,735 — **28.66%**) and **Fast Food** (1,986 — **20.81%**).
2. **Task 2: City Analysis**
   - **New Delhi** has the highest concentration of restaurants (5,473), followed by Gurgaon (1,118) and Noida (1,080).
   - **Inner City** leads in average rating (**4.90**), followed by Quezon City (4.80) and Makati City (4.65). New Delhi averages 2.44, showing that a higher number of restaurants does not guarantee higher ratings.
3. **Task 3: Price Range Distribution**
   - Budget-friendly dining dominates the dataset: **Price Range 1** (46.51%) and **Price Range 2** (32.62%) together make up nearly **79%** of all restaurants.
   - Price Range 3 accounts for 14.72%, while Price Range 4 represents only 6.14%.
4. **Task 4: Online Delivery**
   - Only **25.69%** (2,451) of restaurants offer online delivery, while 74.31% (7,091) do not.
   - Restaurants providing online delivery achieve a higher average rating (**3.25**) compared to those without it (**2.46**).

### Level 2 – Intermediate Analysis
1. **Task 1: Restaurant Ratings**
   - The most common rating range is **3–4** (4,381 restaurants).
   - A notable **2,148 restaurants** have a 0.0 rating (unrated).
   - The average number of customer votes per restaurant is **156.77**.
2. **Task 2: Cuisine Combination**
   - As a standalone category, **North Indian** is the most frequent (936 restaurants).
   - Among multi-cuisine combinations, **Chinese & North Indian** (616) and **Mughlai & North Indian** (394) are the most popular.
   - The highest-rated combinations (4.90) each consist of only a single niche restaurant, indicating that larger sample sizes are needed for reliable rating comparisons.
3. **Task 3: Geographic Analysis**
   - All 9,542 restaurants contain complete latitude and longitude data.
   - Scatter plots reveal distinct geographical clusters rather than uniform distribution, with heavy concentration in major hubs like New Delhi.
4. **Task 4: Restaurant Chains**
   - **Cafe Coffee Day** has the highest number of outlets (83, average rating 3.00, 2,428 votes), followed by **Domino's Pizza** (79 outlets, 2.93 rating) and **Subway** (63 outlets, 3.00 rating).
   - **Barbeque Nation** (26 outlets) stands out for performance with a **4.35** average rating and **28,142** total votes.

### Level 3 – Advanced Analysis
1. **Task 1: Restaurant Reviews (Feedback Analysis)**
   - **Neutral (Average):** 39.13% (3,734 restaurants)
   - **Positive (Good, Very Good, Excellent):** 36.41% (3,474 restaurants)
   - **Unknown (Not rated):** 22.51% (2,148 restaurants)
   - **Negative (Poor):** 1.95% (186 restaurants)
   - Average numeric ratings align cleanly with feedback labels: Excellent (4.66), Very Good (4.17), Good (3.68), Average (3.05), Poor (2.30), and Not rated (0.00).
2. **Task 2: Votes Analysis**
   - **Toit (Bangalore)** holds the highest number of votes (**10,934** votes, 4.8 rating), followed by **Truffles (Bangalore)** (9,667 votes, 4.7 rating) and **Hauz Khas Social (New Delhi)** (7,931 votes, 4.3 rating).
   - Votes and aggregate ratings share a **weak positive correlation (0.313)**, suggesting that more votes slightly favour higher ratings, though not universally.
3. **Task 3: Price Range vs. Online Delivery and Table Booking**
   - **Online Delivery** is most prevalent in mid-range dining — **Price Range 2 (41.31%)** and **Price Range 3 (29.25%)** — and lowest in Price Range 4 (9.04%).
   - **Table Booking** is heavily concentrated in upscale dining — **Price Range 4 (46.76%)** and **Price Range 3 (45.84%)** — and virtually absent in Price Range 1 (0.02%).

---
