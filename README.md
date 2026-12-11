# Semiconductor Supply Chain Analysis (2019–2024)

## About the Project

For this project, I explored international trade data for electronic integrated circuits (HS 8542) to get a better understanding of global semiconductor supply chains.

The main focus was to look at where countries source their semiconductor imports from, how much they rely on a small number of suppliers, and how supplier concentration changes over time.

I worked with the data using SQL and DBeaver, then brought the processed datasets into Power BI to build an interactive dashboard and explore the findings.

## Tools Used

- **DBeaver & SQL** – Used to work with, clean and prepare the trade data.
- **Microsoft Power BI** – Used to build the data model, create DAX measures and develop the dashboard.

## What's Inside the Dashboard?

The dashboard is divided into four pages:

1. **Global Overview** – A general look at supplier concentration and the key figures across the selected economies.
2. **Supplier Dependency & Risk** – Compares countries based on supplier concentration and their reliance on their three largest suppliers.
3. **Supplier Analysis** – Looks at the leading suppliers for each selected country and their respective import shares.
4. **Data & Methodology** – Explains the dataset, preparation process, calculations and limitations of the analysis.

## Dashboard Preview

### 1. Global Overview

![Global Overview](screenshots/global-overview.png)

### 2. Supplier Dependency & Risk

![Supplier Dependency & Risk](screenshots/supplier-dependency-risk.png)

### 3. Supplier Analysis

![Supplier Analysis](screenshots/supplier-analysis.png)

### 4. Data & Methodology

![Data & Methodology](screenshots/data-methodology.png)

## Dataset Overview

- **Product:** Electronic Integrated Circuits (HS 8542)
- **Period:** 2019–2024
- **Reporting economies:** 12
- **Country-year observations:** 71
- **Trade flow:** Imports

## What I Analysed

A few of the main measures used in this project were:

- **Herfindahl-Hirschman Index (HHI):** Used to measure how concentrated a country's semiconductor imports are among its suppliers.
- **Top 3 Supplier Dependency:** Shows the combined share of imports coming from a country's three largest suppliers.
- **Supplier Rankings:** Used to identify the leading foreign suppliers based on import value.

## Data Source

The trade data was obtained from the **UN Comtrade database**.

## Limitations

There are a few limitations worth keeping in mind when looking at the results:

- Data availability is not consistent across all economies and years.
- Vietnam has no available observation for 2024 in the dataset used.
- HHI indicates supplier concentration, but does not necessarily mean that a country is experiencing supply-chain disruption.
- The findings are limited by the coverage and reporting quality of the available trade data.

## Repository Contents

- `Semiconductor_Supply_Chain_Analysis.pbix` – The Power BI dashboard.
- `screenshots/` – Images of all four dashboard pages.
- `README.md` – Project overview and documentation.

## A Note

This project was part of my learning journey in data analytics. It gave me the opportunity to work with real-world trade data, practise SQL, understand data modelling and DAX, and bring everything together in Power BI.
