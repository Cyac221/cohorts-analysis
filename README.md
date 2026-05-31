# Cohort Retention Analysis

Customer retention analysis using cohort methodology on real e-commerce transaction data. Identifies when and why customers stop returning — and where the business should act.

---

## The Problem

Acquiring a customer is only half the job. The real question is: **do they come back?**

This project analyzes retention patterns across monthly cohorts to understand how customer behavior evolves over time — and pinpoint exactly where the business is losing people.

---

## Key Visual

![Cohort Retention Heatmap](img/cohort_heatmap.png)

---

## Dataset

[Online Retail Dataset — UCI / Kaggle](https://www.kaggle.com/datasets/vijayuv/onlineretail)

~500k real transactions from a UK-based e-commerce store (Dec 2010 – Dec 2011).

---

## Methodology

Each customer is assigned to a **cohort** based on their first purchase month. The analysis then tracks what percentage of each cohort returns in subsequent months.

| Term | Definition |
|---|---|
| **Cohort Month** | Month of the customer's first purchase |
| **Cohort Index** | Months elapsed since first purchase (0, 1, 2...) |
| **Retention Rate** | % of cohort still active at each index |

---

## Pipeline

```
Load & Clean Data → Create CohortMonth + OrderMonth → 
Calculate CohortIndex → Build Cohort Table → 
Normalize to % → Heatmap Visualization → Business Conclusions
```

### 1. Data Cleaning
- Removed rows with missing `CustomerID`
- Removed cancelled transactions (`Quantity <= 0`)
- Removed rows with `UnitPrice = 0`
- Converted `InvoiceDate` to datetime, `CustomerID` to int

### 2. Feature Engineering
- **`CohortMonth`** — first purchase month per customer via `groupby + transform(min)`
- **`OrderMonth`** — month of each transaction via `.dt.to_period('M')`
- **`CohortIndex`** — months since first purchase (`OrderMonth - CohortMonth`)

### 3. Cohort Table
Grouped by `CohortMonth` + `CohortIndex`, counting unique customers per cell. Pivoted into a matrix and normalized by dividing each row by its Month 0 value.

---

## Business Conclusions

**1. Month 1 is the critical bottleneck**
Between 60% and 85% of new customers never return after their first purchase. This is the biggest retention gap — and the highest-leverage point for intervention.
> **Action:** Post-purchase onboarding campaign, second-purchase discount.

**2. Retention stabilizes after Month 2**
Customers who survive the first two months tend to stay. Retention holds consistently between 20–35%.
> **Action:** Identify what these loyal customers have in common and replicate it in acquisition.

**3. Clear seasonal spike in Month 11**
The Dec 2010 cohort jumps from ~37% to 50% in Month 11 — customers who came back the following December. Strong evidence of holiday-driven repurchase behavior.
> **Action:** Launch reactivation campaigns in November to capitalize on this pattern every year.

**4. Dec 2010 cohort is the benchmark**
The only cohort with a full 12-month history. Use it as the reference model to project how newer cohorts will behave as they mature.

**5. Recent cohorts are inconclusive**
2011-10, 2011-11, and 2011-12 have fewer than 3 months of data. Drawing conclusions from them would be premature and misleading.

---

## How to Run

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd <your-repo-folder>
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv

# Mac/Linux
source venv/bin/activate

# Windows
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Download the dataset

Download `OnlineRetail.csv` from [Kaggle](https://www.kaggle.com/datasets/vijayuv/onlineretail) and place it in `data/src/`.

### 5. Run the notebook

```bash
jupyter notebook cohort_analysis.ipynb
```

The heatmap image will be saved automatically to `img/cohort_heatmap.png`.

---

## Requirements

```
pandas
numpy
seaborn
matplotlib
jupyter
```

---

## Key Results

- **13 monthly cohorts** analyzed (Dec 2010 – Dec 2011)
- **60–85% of customers lost after Month 1** — the primary retention problem
- **50% retention spike in Month 11** — strong seasonal signal
- **Dec 2010 cohort** serves as full 12-month benchmark

---

## Tech Stack

- Python 3.x
- pandas, numpy
- seaborn, matplotlib
- Jupyter Notebook