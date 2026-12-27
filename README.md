# FY 2026–2027 Loan Data Analysis (Excel Dashboard)

An end-to-end Excel data analysis and MIS dashboard project analyzing **1,000 personal loan/OD/BT 
applications** across **10 major Indian banks and NBFCs** for FY 2026–2027. The workbook tracks disbursal performance, end-to-end turnaround time (TAT), SLA compliance, workflow bottlenecks, and rejection/hold trends.

---

## Key Metrics Snapshot

| KPI Metric | Value |
| :--- | :--- |
| **Total Applications** | 1,000 |
| **Total Disbursed** | 592 |
| **Disbursal Rate** | 59.2% |
| **Total Disbursed Value** | ₹53.13 Cr (₹53,13,30,000) |
| **Avg End-to-End TAT** | 5.22 Working Days |
| **Within SLA (≤ 5 Days)** | 356 Files |
| **SLA Compliance Rate** | 60.1% |

---

## Workbook Structure

The `FY_2026-2027_LOAN_DATA.xlsx` file contains four sheets:

1. **`Dashboard`** – Executive overview featuring KPI summary cards and interactive visuals for quick decision-making.
2. **`Summary Tables`** – Structured aggregations covering KPI metrics, Bank/NBFC performance, workflow stage TAT, application status breakdown, monthly trends, and rejection/hold reasons.
3. **`Cleaned Data`** – 1,000 standardized records enriched with calculated columns:
   - `Login to Doc TAT`
   - `Doc to Sanction TAT`
   - `Sanction to Disb TAT`
   - `Total E2E TAT`
   - `SLA Status` (`Within SLA` / `Not Disbursed` / Breached)
   - `Login Month`
   - `Sanction Ratio Pct`
4. **`Raw Data`** – Original uncleaned dataset (1,012 rows × 17 columns) retained for auditability and traceability.

---

## Key Insights

### 1. Application Status Breakdown
* **Disbursed:** 592 (59.2%)
* **Rejected:** 174 (17.4%)
* **Dropped:** 131 (13.1%)
* **Sanctioned – Pending:** 103 (10.3%)

### 2. Fastest vs. Slowest Lenders (by Avg E2E TAT)
* **Fastest:** SMFG India Credit (**4.54 days**, 28 files), Bajaj Finserv (**4.83 days**, 63 files), HDFC Bank (**4.88 days**, 89 files)
* **Highest Volume:** HDFC Bank (**89 files**), ICICI Bank (**85 files**), Kotak Mahindra Bank (**75 files**)
* **Slowest:** Tata Capital (**5.78 days**, 49 files), Axis Bank (**5.71 days**, 69 files)

### 3. Workflow Stage Bottlenecks (Avg Working Days)
* **Login to Doc:** 2.07 days *(largest bottleneck)*
* **Doc to Sanction:** 1.67 days
* **Sanction to Disbursal:** 1.50 days

### 4. Top Rejection & Hold Reasons
1. **Low CIBIL Score** – 115 cases
2. **NACH Mandate Pending** – 68 cases
3. **Incomplete KYC** – 53 cases
4. **Mismatched Income Docs** – 51 cases
5. **Took Offer from Competitor** – 41 cases
6. **Customer Reviewing Offer** – 37 cases

### 5. Monthly Peak
* **Highest Login & Disbursal Month:** September 2026 (**109 logins**, **69 disbursed**), followed by June 2026 (**98 logins**, **59 disbursed**) and August 2026 (**95 logins**, **58 disbursed**).

---

## Tools & Skills Used
* **Microsoft Excel:** Data cleaning, calculated TAT/SLA metrics, summary tables, KPI tracking, and dashboard design.
* **Domain Focus:** Retail lending / DSA operations, MIS reporting, SLA monitoring, and funnel analysis.

---

## Author
**Eklavaya Pandey**  
GitHub: [@eklavayapandey](https://github.com/eklavayapandey)
