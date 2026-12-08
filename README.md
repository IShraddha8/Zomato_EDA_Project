<h1 align="center">Zomato Restaurant Data – Exploratory Data Analysis</h1>

<p align="center">
A Python EDA of 148 Zomato restaurant records covering ratings, votes, pricing, online ordering and table booking.<br>
<b>Python · Pandas · NumPy · Matplotlib · Seaborn · Jupyter</b>
</p>

<p align="center">
<a href="zomato_EDA_project.ipynb">Notebook</a> ·
<a href="Zomato_EDA_Project_Report.pdf">PDF Report</a> ·
<a href="zomato_data.csv">Dataset</a>
</p>

---

## Table of Contents
1. [Project Introduction](#1-project-introduction)
2. [Problem Statement](#2-problem-statement)
3. [Objectives](#3-objectives)
4. [Tools and Technologies](#4-tools-and-technologies)
5. [Dataset Overview](#5-dataset-overview)
6. [Data Cleaning and Preprocessing](#6-data-cleaning-and-preprocessing)
7. [Exploratory Data Analysis](#7-exploratory-data-analysis)
8. [Summary of Key Findings](#8-summary-of-key-findings)
9. [Business Insights](#9-business-insights)
10. [Project Structure](#10-project-structure)
11. [Installation](#11-installation)
12. [How to Run the Notebook](#12-how-to-run-the-notebook)
13. [Conclusion and Limitations](#13-conclusion-and-limitations)

---

## 1. Project Introduction

Online food platforms collect ratings, votes, prices and service options for every restaurant. This project analyses a Zomato dataset of **148 restaurant records** to understand how restaurant types differ in popularity, rating and cost, and how online ordering and table booking relate to customer ratings. The work covers data cleaning, eleven analysis questions with visualisations, and a written report.

## 2. Problem Statement

Which restaurant types attract the most customer attention, how are ratings distributed, what do customers typically pay, and are service options such as online ordering linked to better ratings?

## 3. Objectives

- Inspect the dataset structure and quality (data types, missing values, duplicates).
- Clean the data: standardise column names and convert ratings to numbers.
- Compare restaurant types by record count, votes, average rating and average cost for two.
- Study the relationship between ratings and votes.
- Compare ratings by online-ordering availability and check the result within each restaurant type.
- Summarise business insights and state the limitations of the analysis.

## 4. Tools and Technologies

| Tool | Use |
|---|---|
| Python 3 | Core language |
| Pandas, NumPy | Loading, cleaning, grouping, pivot tables, statistics |
| Matplotlib, Seaborn | Charts |
| Jupyter Notebook | Reproducible analysis |
| GitHub Actions | Runs the notebook automatically on every push and pull request |

## 5. Dataset Overview

`zomato_data.csv` – **148 rows × 7 columns**, one row per restaurant listing.

| Original column | Cleaned name | Description |
|---|---|---|
| `Restaurant Name` | `restaurant_name` | Name of the restaurant |
| `Online_Order` | `online_order` | Online ordering available (Yes / No) |
| `Book_Table` | `book_table` | Table booking available (Yes / No) |
| `Rate` | `rating` | Rating out of 5 (stored as text such as `4.1/5`) |
| `Votes` | `votes` | Number of customer votes (0 to 4,884) |
| `Approx_Cost(For Two People)` | `approx_cost` | Approximate cost for two, 100 to 950 (currency not stated in the file) |
| `Listed_In(Type)` | `listed_type` | Dining, Cafes, Buffet or Other |

## 6. Data Cleaning and Preprocessing

1. **Column names** standardised to `snake_case`.
2. **Ratings** converted from text (`"4.1/5"`) to the number `4.1`.
3. **Category labels** tidied (`other` → `Other`).
4. **Missing values:** none in any column.
5. **Duplicates:** no fully duplicated rows. Three restaurants (San Churro Cafe, Onesta, CAFE NOVA) are listed under two different types. They were kept as valid records, but their votes are counted twice in totals by type.

---

## 7. Exploratory Data Analysis

All numbers below were computed from `zomato_data.csv` by the notebook.

### Q1. Votes by restaurant type
Shows total votes per type (left) and average votes per restaurant record (right), so that the number of restaurants in each type is taken into account.

<p align="center"><img src="charts/01_votes_by_type.png" width="860" alt="Total votes and average votes by restaurant type"></p>

**Finding:** Dining has the most votes (**20,363**), then Other (9,367), Cafes (6,434) and Buffet (3,028).
**Interpretation:** Dining leads in total only because it has the most records. Per restaurant, Other averages about 1,171 votes versus about 185 for Dining.

### Q2. Table booking availability
Shows the share of records that offer table booking.

<p align="center"><img src="charts/02_table_booking.png" width="420" alt="Table booking availability donut chart"></p>

**Finding:** Only **8 records (5.4%)** offer table booking; 140 (94.6%) do not.
**Interpretation:** Table booking is a rare feature in this sample.

### Q3. Top five records by votes
Ranks the five records with the most votes.

<p align="center"><img src="charts/03_top5_by_votes.png" width="640" alt="Top five records by votes"></p>

**Finding:** Empire Restaurant leads with **4,884** votes, followed by Meghana Foods (4,401) and Onesta (2,556).
**Interpretation:** Onesta appears twice because it is listed under both Cafes and Other. Counting it once, Szechuan Dragon (1,647) would take fifth place.

### Q4. Rating versus votes
Each point is one restaurant record; the correlation is shown in the title.

<p align="center"><img src="charts/04_rating_vs_votes.png" width="640" alt="Scatter plot of rating versus votes"></p>

**Finding:** Pearson **r = 0.49** (moderate positive); the rank-based Spearman correlation is 0.65.
**Interpretation:** Higher-rated restaurants tend to have more votes, but a few very popular restaurants drive much of the pattern. This is an association, not proof of cause.

### Q5. Average rating by restaurant type

<p align="center"><img src="charts/05_avg_rating_by_type.png" width="560" alt="Average rating by restaurant type"></p>

**Finding:** Other **3.91**, Buffet 3.84, Cafes 3.77, Dining 3.57.
**Interpretation:** Dining, the largest group, has the lowest average rating. Other and Buffet have only 8 and 7 records, so their averages are less reliable.

### Q6. Most common restaurant type
Counts restaurant records (listings), not customer orders.

<p align="center"><img src="charts/06_restaurant_count_by_type.png" width="560" alt="Number of records by restaurant type"></p>

**Finding:** Dining makes up **110 of 148 records (74.3%)**, followed by Cafes (23), Other (8) and Buffet (7).
**Interpretation:** The dataset is dominated by Dining, so overall averages mostly reflect Dining restaurants.

### Q7. Rating distribution

<p align="center"><img src="charts/07_rating_distribution.png" width="640" alt="Histogram of ratings"></p>

**Finding:** Mean **3.63**, median 3.7, mode 3.8; ratings range from 2.6 to 4.6. 72 of 148 records (49%) are rated between 3.5 and 4.0.
**Interpretation:** Ratings cluster in the middle-to-upper range, with few very low or very high scores.

### Q8. Average cost for two by type
The dashed line marks the overall mean cost.

<p align="center"><img src="charts/08_avg_cost_by_type.png" width="560" alt="Average cost for two by restaurant type"></p>

**Finding:** Buffet **671.43**, Other 668.75, Cafes 545.65, Dining 357.27 (overall mean 418).
**Interpretation:** Buffet and Other are the premium segment; Dining is the most affordable.

### Q9. Rating by online-ordering availability

<p align="center"><img src="charts/09_rating_by_online_order.png" width="480" alt="Box plot of rating by online ordering"></p>

**Finding:** Records with online ordering average **3.86** (median 3.9, n = 58) versus **3.49** (median 3.4, n = 90) without it. Within every restaurant type, online-ordering records also have a higher average rating (+0.25 to +0.48).
**Interpretation:** The gap is not just a restaurant-type effect, but this is an association only; several groups are small.

### Q10. Online ordering by restaurant type
Record counts for each type and online-ordering status.

<p align="center"><img src="charts/10_online_order_heatmap.png" width="520" alt="Heatmap of online ordering by restaurant type"></p>

**Finding:** Dining has **77 records without** online ordering and 33 with it (70% without). Cafes (15 of 23), Buffet (4 of 7) and Other (6 of 8) are more often online.
**Interpretation:** Dining is the only type where offline-only restaurants are the majority.

### Q11. Most common cost for two
Distribution of the listed cost for two (from the original notebook).

<p align="center"><img src="charts/11_cost_distribution.png" width="760" alt="Distribution of approximate cost for two"></p>

**Finding:** A cost of **300** is most common (23 records, about 16%), followed by 200 and 150 (16 each). Mean 418, median 400.
**Interpretation:** 300 is the most frequent value, not a majority of restaurants.

---

## 8. Summary of Key Findings

| Type | Records | Total votes | Avg votes | Avg rating | Avg cost for two | Online ordering |
|---|---:|---:|---:|---:|---:|---:|
| Dining | 110 | 20,363 | 185 | 3.57 | 357 | 30% |
| Cafes | 23 | 6,434 | 280 | 3.77 | 546 | 65% |
| Buffet | 7 | 3,028 | 433 | 3.84 | 671 | 57% |
| Other | 8 | 9,367 | 1,171 | 3.91 | 669 | 75% |
| **All** | **148** | **39,192** | **265** | **3.63** | **418** | **39%** |

## 9. Business Insights

- **Dining dominates the listings** (74.3% of records and 20,363 of 39,192 votes) but has the lowest average rating (3.57) and low votes per record (185).
- **Online ordering is the clearest opportunity for Dining:** 70% of Dining records lack it, while online-ordering records are rated higher in every type (3.86 vs 3.49 overall).
- **Table booking is rare** (5.4% of records), which may point to an under-used feature.
- **Popularity and quality go together:** ratings and votes correlate moderately (r = 0.49), and the most-voted restaurants are rated 4.1 to 4.6.
- **Pricing tiers:** Buffet and Other are about 670 for two, Dining about 357; the most common listed cost is 300.

## 10. Project Structure

```
.
├── README.md
├── zomato_data.csv
├── zomato_EDA_project.ipynb
├── Zomato_EDA_Project_Report.pdf
├── requirements.txt
├── .gitignore
├── charts/                  # 11 PNG charts generated by the notebook
└── .github/
    └── workflows/
        └── validate.yml     # runs the notebook on every push / pull request
```

## 11. Installation

```bash
git clone https://github.com/IShraddha8/Zomato_EDA_Project.git
cd Zomato_EDA_Project

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## 12. How to Run the Notebook

```bash
jupyter notebook zomato_EDA_project.ipynb
```

Choose **Kernel → Restart & Run All**. The notebook reads `zomato_data.csv` from the same folder and writes all 11 charts to `charts/`. To run it from the command line:

```bash
jupyter nbconvert --to notebook --execute zomato_EDA_project.ipynb --output executed.ipynb
```

The full written report is in [`Zomato_EDA_Project_Report.pdf`](Zomato_EDA_Project_Report.pdf).

## 13. Conclusion and Limitations

Dining is the largest category and collects the most votes in total, while Buffet and Other are the most expensive and have the highest average ratings. Table booking is rare, and restaurants with online ordering are rated higher than those without, both overall and within each type. Increasing online-ordering coverage among Dining restaurants is the clearest opportunity in the data.

**Limitations:** the sample is small (Buffet has 7 records, Other 8); three restaurants appear under two types, so their votes are double counted; there is no date, city or cuisine information; the cost currency is not stated; and all relationships are associations, not proof of cause and effect.
