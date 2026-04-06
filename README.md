# Motor Insurance Claims Analysis (SQL)

## Overview
This project analyzes the behavior of a simulated motor insurance portfolio (2014–2019) using SQL queries on a relational database.

The objective is to evaluate the portfolio's claims performance through key actuarial metrics such as exposure, frequency, severity, and loss ratio, in order to understand the drivers behind the technical result.

---

## Problem
Assess the technical profitability of the portfolio and answer:

- Is the premium sufficient to cover the risk?
- Which coverages show higher claims ratios?
- How does performance evolve over time?
- Are there segments with worse performance?

---

##  What was done
- Relational modeling of policies, coverages, and claims  
- Construction of a simulated database (5 accounting periods)  
- Calculation of key actuarial metrics:
  - Exposure (UER)  
  - Frequency  
  - Severity  
  - Loss Ratio  
  - Technical Result  
- Analysis by period, coverage, and segmentation  
- Data consistency checks  

---

## Key Findings
- The portfolio shows near break-even results with variations across periods  
- Significant differences exist between coverages in terms of volatility  
- Certain segments concentrate higher claims ratios  
- The technical result is mainly driven by the interaction between frequency and severity  

---

## Repository Structure

```text
analisis-siniestralidad-automotor-sql/
├── data/
│   └── CSV files used to build the database
├── sql/
│   └── SQL queries used in the analysis
├── Analisis_Siniestralidad_Automotor_SQL.pdf
└── README.md

## ▶How to run
1. Import the CSV files into a database (MySQL recommended)  
2. Execute the queries in the `sql/` folder  

---

## Full Report
The complete analysis can be found in:  
`Analisis_Siniestralidad_Automotor_SQL.pdf`

---

## Next Step
Python version in progress:  
**Motor Insurance Claims Analysis REBOOT (Python)**

---

## Note
The dataset is simulated and was generated for educational purposes.