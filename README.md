# Subscription Cancellation Risk Analysis

A data analytics project that finds **which subscription customers are likely to cancel**, **why they leave**, and **how much monthly revenue is at stake**. Data was cleaned and explored with Python (Pandas), then turned into a 4-page Power BI dashboard.

**Team:** Hayatuzzaman, Sadre, Pavani
**Tools:** Python (Pandas), Power BI, DAX

---

## Why this project?

Apps like Hotstar, Netflix and Prime Video earn money from monthly subscription fees. When a customer cancels, the company loses that fee every month. Keeping existing customers is as important as getting new ones.

## Business Questions

- Why do customers cancel?
- Which customers are at risk?
- How can a company reduce cancellations?

## Project Objectives

1. Identify cancellation patterns
2. Analyse customer behaviour
3. Find high-risk customers
4. Support business decisions

---

## Dataset

- **2,030** raw records, **2,000** after cleaning (30 duplicates removed)
- **11 columns**, plus a new `Cancelled` column (1 = cancelled, 0 = active)

| Column | Description |
|---|---|
| Customer_ID | Unique customer ID |
| Subscription_Plan | Basic, Standard or Premium |
| Monthly_Fee | Fee paid each month |
| Tenure_Months | How long the customer has stayed |
| Usage_Hours | Hours of use |
| Login_Frequency | Number of logins |
| Support_Tickets | Number of support tickets raised |
| Payment_Method | How the customer pays (e.g. UPI) |
| Auto_Renewal | Whether auto-renewal is on |
| Customer_Satisfaction | Score out of 10 |
| Cancellation_Status | Yes / No (target) |

---

## Workflow

```
Raw Data (2,030) -> Cleaning (2,000) -> EDA with Pandas -> Power BI Dashboard (4 pages) -> Retention Actions
```

### 1. Data Cleaning (Python / Pandas)

- Checked missing values and duplicate rows
- Removed 30 duplicate records (2,030 to 2,000)
- Cleaned text columns (removed extra spaces, fixed `Auto_Renewal` text)
- Filled missing `Usage_Hours` and `Customer_Satisfaction` with the **median**
- Converted number columns to whole numbers
- Created the `Cancelled` column (1/0) for analysis and Power BI
- Saved the clean file for Power BI

### 2. Exploratory Data Analysis (Pandas)

- Which plan has the highest cancellation rate?
- Do unhappy customers cancel more?
- Does low usage mean more cancellations?
- Do many support tickets increase cancellations?
- How much monthly revenue is lost?

### 3. Power BI Dashboard

| Page | What it shows |
|---|---|
| **1. Overview** | KPI cards, risk level bars, cancellation rate by plan, cancelled vs active donut |
| **2. Risk Analysis** | Rate by plan, tenure group, support tickets, satisfaction score, usage vs logins scatter plot |
| **3. Customer Segmentation** | Segments: Loyal, At-Risk, High-Value, Regular, New, with average fee and risk score |
| **4. Revenue Protection** | Lost revenue, predicted lost revenue, revenue at risk, and a retention action for each customer |

---

## Screenshots

![Overview](images/page1-overview.png)
![Risk Analysis](images/page2-risk-analysis.png)
![Customer Segmentation](images/page3-customer-segmentation.png)
![Revenue Protection](images/page4-revenue-protection.png)

---

## Key Results

- **664 of 2,000** customers cancelled, a **33.2%** cancellation rate.
- **At-Risk customers leave the most:** the At-Risk segment has 499 customers and a cancellation rate of **0.59**, while Loyal customers are only **0.23**.
- **Basic plan loses the most customers:** Basic 0.39, Premium 0.31, Standard 0.26 (UPI customers filter).
- **Customers leave early:** among high-risk customers who left, 161 of 292 left in their first 12 months.
- **Even "okay" customers leave:** most customers who cancelled gave a middle satisfaction score of 4 to 6 out of 10.
- **Money at stake:** 207 high-risk customers have not left yet, and about 61K in monthly fees is at risk (At-Risk filter).

> Note: some dashboard numbers depend on the slicer or filter selected (for example UPI, High risk or At-Risk). The filter is mentioned wherever it applies.

---

## Business Recommendations

1. **Offer discounts to at-risk customers** using Loyalty Discount for the At-Risk segment.
2. **Improve customer support** with early follow-up for customers with many tickets.
3. **Provide personalised offers** by matching each customer to a retention action.
4. **Improve customer retention** with win-back campaigns and auto-renewal offers.

---

## DAX Measures Used

```DAX
Total Subscribers = COUNTROWS(Customers)

Cancelled Subscribers =
CALCULATE([Total Subscribers], Customers[Cancelled] = 1)

Active Subscribers =
[Total Subscribers] - [Cancelled Subscribers]

Cancellation Rate =
DIVIDE([Cancelled Subscribers], [Total Subscribers])

Lost Revenue =
CALCULATE(SUM(Customers[Monthly_Fee]), Customers[Cancelled] = 1)

High Risk Customers =
CALCULATE([Total Subscribers],
    Customers[Cancelled] = 0, Customers[Risk_Level] = "High")

Revenue at Risk = SUM(Customers[Revenue_At_Risk])

Predicted Lost Revenue = SUM(Customers[Expected_Loss])
```

---

## Repository Structure

```
Subscription-Cancellation-Risk-Analysis/
├── data/            # raw and cleaned dataset (.csv)
├── notebooks/       # Python / Pandas cleaning and EDA
├── powerbi/         # Power BI dashboard (.pbix)
├── images/          # dashboard screenshots
├── presentation/    # final presentation (PDF)
└── README.md
```

## How to Run

1. Clone this repository.
2. Install the libraries: `pip install pandas numpy matplotlib seaborn`
3. Open the notebook in `notebooks/` and run the cells to clean the data and run the EDA.
4. Open the `.pbix` file in `powerbi/` with Power BI Desktop to explore the dashboard.

## Future Scope

- Predict cancellation using machine learning
- Track whether retention actions actually work

## Presentation

The full project presentation is in the `presentation/` folder.
