# Ad Performance Analysis

This repository contains the code, dataset, and analysis for evaluating ad performance across multiple platforms and creative types for Alpha Innovations. The goal is to identify which ad creatives and channels deliver the highest conversion rates, lowest cost per acquisition (CPA), and best return on ad spend (ROAS), providing actionable recommendations for optimizing ad spend.

## Project Overview

Alpha Innovations aims to optimize its advertising budget by analyzing performance metrics across platforms (Instagram, TikTok, Facebook), ad creative types (Video, Image, Carousel), and audience segments (Gen Z, Millennials, Gen X). The project includes data generation, cleaning, exploratory analysis, A/B testing, and actionable insights for budget allocation.


## Dataset

This project uses a **custom-generated synthetic dataset** created specifically for realistic multi-channel marketing analysis.
The dataset was programmatically built in Python to mimic real-world ad performance data across **Instagram**, **TikTok**, and **Facebook**, targeting three audience segments (**Gen Z**, **Millennials**, **Gen X**) with three ad creative types (**Video**, **Image**, **Carousel**) over the course of **2024**.

**Data generation logic included:**

* **Campaign cycles:**

  * *Campaign 1* (Jan–May)
  * *Summer Campaign* (Jun–Aug)
  * *Back to School* (Sep–Dec)
* **Platform-audience impression ranges** to reflect realistic reach differences
* **CTR & CVR ranges** per creative type (videos outperform images, carousels in mid-range)
* **Spend calculations** using CPM between \$5–15 per 1000 impressions
* **ROAS calibration** to hit target campaign-level ROAS (2.3–5.6)
* **Revenue generation** based on random conversion values between \$50–\$100

**Final dataset columns:**

* `date` – Campaign date
* `campaign_name` – Name of the campaign period
* `platform` – Ad platform (Instagram, TikTok, Facebook)
* `ad_creative_type` – Creative format (Video, Image, Carousel)
* `audience_segment` – Target audience (Gen Z, Millennials, Gen X)
* `impressions` – Number of ad impressions
* `clicks` – Number of clicks
* `conversions` – Number of purchases or sign-ups
* `spend` – Total ad spend in USD
* `revenue` – Total revenue generated
* `CTR` – Click-through rate
* `CVR` – Conversion rate
* `CPA` – Cost per acquisition
* `ROAS` – Return on ad spend

This dataset ensures full control over parameters while keeping the metrics distribution **realistic enough to simulate business decision-making scenarios**.


## Methodology

### 1. **Data Cleaning**

* Remove missing/invalid entries
* Standardize date formats and categories
* Remove extreme outliers

### 2. **Basic Metrics**

* **CTR** = clicks ÷ impressions
* **Conversion Rate** = conversions ÷ clicks
* **CPA** = spend ÷ conversions
* **ROAS** = revenue ÷ spend

### 3. **Exploratory Data Analysis**

* Platform-level performance comparison
* Creative-type effectiveness
* Trend analysis over time

### 4. **A/B Testing**

* Hypothesis example:
  *"Instagram video ads have a higher conversion rate than Instagram image ads"*
* Statistical tests: Chi-square test or z-test for conversion rate differences

### 5. **Recommendations**

* Identify budget reallocation opportunities
* Tailor creative strategy to audience segments


## Tools & Libraries

* **Python**: pandas, numpy, scipy, statsmodels, scikit-learn
* **Visualization**: matplotlib, plotly, seaborn
* **Dashboard** (optional): Streamlit / Tableau / Power BI


## Repository Structure

```
ad-performance-analysis/
│
├── data/
│   └── ad_performance_dataset.csv
│
├── notebooks/
│   └── Ad Performance Analysis.ipynb
│
├── README.md
└── Ad Performance Report.pdf
```






