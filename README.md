<div align="center">

<img src="https://img.shields.io/badge/LogiSense-Logistics%20Intelligence%20Platform-0071e3?style=for-the-badge&logo=databricks&logoColor=white" alt="LogiSense" />

<br/><br/>

> **Turn raw logistics data into actionable insights — no SQL required, no data team needed.**

[![Live Demo](https://img.shields.io/badge/🚀%20Live%20Demo-logiisense.netlify.app-0071e3?style=for-the-badge)](https://logiisense.netlify.app/)
[![Made With](https://img.shields.io/badge/Stack-Python%20%7C%20PostgreSQL%20%7C%20HTML-informational?style=flat-square)]()
[![Status](https://img.shields.io/badge/Status-Active-success?style=flat-square)]()
[![License](https://img.shields.io/badge/License-Academic%20Project-lightgrey?style=flat-square)]()

</div>

---

## What is LogiSense?

Logistics companies generate enormous amounts of data every day — shipments, payments, delivery statuses, employee records — but most of it sits unused in spreadsheets and databases. **LogiSense bridges that gap.**

It's a full-stack logistics analytics platform that takes your raw operational data and transforms it into clear, visual business intelligence. Built on a normalized **PostgreSQL relational database** and paired with a **zero-backend browser dashboard**, LogiSense answers the questions that actually matter to logistics businesses: *Which branches are failing deliveries? Who are our at-risk customers? Are we getting paid the right amounts?*

No SQL expertise needed. No server setup. Just upload your data and start exploring.

---

## The Problem It Solves

Most logistics businesses face a common challenge: data exists, but insights don't. Managers can't easily answer questions like:

- Which delivery branch has the highest failure rate?
- Which customers are about to churn?
- Are there shipments where we were under or overpaid?
- Who are our most productive employees?

LogiSense was built to answer all of these — and more — through a purpose-built analytics dashboard backed by real SQL logic.

---

## Features

| Feature | What It Does |
|---|---|
| **Dual Upload Mode** | Upload a single unified 31-column CSV *or* your existing multi-file CSVs — the system auto-detects and joins them |
| **9 Analytics Tabs** | Overview · Delivery · Financial · Customers · Employees · Transport · Data Quality · Alerts · Full Report |
| **SQL Query Viewer** | Every single chart in the dashboard has a visible, expandable SQL query behind it — total transparency |
| **Demo Mode** | Hit "Explore Demo Dashboard" and instantly explore a preloaded dataset — no file upload needed |
| **Dark / Light Mode** | Full theme toggle for comfortable use at any time of day |
| **Export** | Download your findings as a multi-sheet Excel file or a PDF report |
| **No Backend Required** | Fully client-side — runs entirely in the browser, deploy anywhere |

---

## Analytics Modules

LogiSense runs **10 analytical queries**, each mapped to a real business decision:

1. **Comprehensive Shipment Report** — A 360° view of every shipment: who shipped it, who handled it, what it cost, current status, and transit time
2. **Geographic Distribution** — Breaks down domestic vs. international shipment volume and average charges by region
3. **Branch Failure Analysis** — Ranks every branch by failed delivery rate to pinpoint last-mile bottlenecks
4. **Charge Outlier Detection** — Uses IQR-based statistical analysis to flag shipments with anomalous charges
5. **Payment Mismatch Detection** — Identifies shipments where the amount paid doesn't match what was charged, with the exact difference
6. **High-Value Low-Frequency Customers** — Surfaces customers worth targeting for upsell or loyalty programs
7. **Customer Segmentation** — Classifies all customers into VIP / Premium / Regular / New / Inactive using percentile-based logic
8. **Churn Prediction** — Labels every customer as Active, At Risk, Churned, Legacy, or Never Shipped based on activity patterns
9. **Employee Productivity Ranking** — Ranks employees by revenue generated and shipments handled
10. **Data Quality Check** — Detects orphan records, missing fields, and invalid weight or charge entries

---

## Database Schema

Seven normalized tables in a PostgreSQL schema (`project`), designed to avoid redundancy while preserving all relationships:

```
membership ──< customer ──< shipment ──< shipment_status
                                  │
                                  ├──< payment
                                  │
                              employee_shipment >── employee
```

| Table | Key Columns |
|---|---|
| `membership` | m_id, start_date, end_date |
| `customer` | c_id, m_id (FK), c_name, c_type, c_email_id |
| `employee` | e_id, e_name, e_designation, e_branch |
| `shipment` | sh_id, c_id (FK), sh_domain, ser_type, sh_weight, sh_charges |
| `shipment_status` | sh_id (FK), current_status, sent_date, delivery_date |
| `payment` | payment_id, c_id (FK), sh_id (FK), amount, payment_mode |
| `employee_shipment` | employee_e_id (FK), shipment_sh_id (FK) |

---

## Repository Structure

```
LogiSense/
│
├── README.md                             ← you are here
├── requirements.txt                      ← Python dependencies
├── .gitignore
│
├── app/
│   └── logisense.html                    ← single-file deployed web app
│
├── analysis/
│   ├── logistics_analysis.ipynb          ← full pipeline: DDL → ETL → queries → views
│   └── milestone_report.pdf             ← project report (Milestones 3–4–5)
│
└── dataset/
    ├── Customer.csv
    ├── Employee_Details.csv
    ├── employee_manages_shipment.csv
    ├── Membership.csv
    ├── Payment_Details.csv
    ├── Shipment_Details_Corrected.csv
    └── Status.csv
```

---

## Getting Started

### Using the Web App (Recommended)

👉 **[https://logiisense.netlify.app/](https://logiisense.netlify.app/)**

No installation required. Three ways to get started:

**Option 1 — Demo Mode**
Click **Explore Demo Dashboard** on the landing page. A preloaded dataset spins up instantly — explore all 9 tabs without uploading anything.

**Option 2 — New Company**
Download the 31-column CSV template from the app, fill it with your data, and upload. The dashboard builds itself automatically.

**Option 3 — Legacy CSVs**
Already have separate CSV files (Customer, Shipment, Payment, etc.)? Upload them as-is — LogiSense auto-detects the format and joins the tables for you.

Once loaded, use the **SQL Query** toggle under any chart to see the exact query powering it. Export your results as Excel or PDF when you're done.

---

### Running the Analysis Notebook Locally

If you want to run the full database pipeline — DDL creation, data loading, SQL queries, and view generation — locally against your own PostgreSQL instance:

**Prerequisites**

```bash
pip install -r requirements.txt
```

Dependencies: `sqlalchemy`, `psycopg2-binary`, `pandas`

**Setup**

```bash
# 1. Clone the repo
git clone https://github.com/nikitasharma120/LogiSense.git
cd LogiSense

# 2. Open the notebook
jupyter notebook analysis/logistics_analysis.ipynb
```

In Step 2 of the notebook, update your database credentials:

```python
USER     = "your_username"
PASSWORD = "your_password"
HOST     = "your_host"
PORT     = "5432"
DATABASE = "your_database"
```

Run all cells in sequence — the notebook handles DDL creation, CSV loading, all 10 analytical queries, and view creation end-to-end.

---

## Tech Stack

- **Database** — PostgreSQL (normalized relational schema, analytical SQL views)
- **Analysis Pipeline** — Python (Pandas, SQLAlchemy, Jupyter Notebook)
- **Frontend** — Vanilla HTML/CSS/JavaScript (single-file, zero dependencies, zero backend)
- **Deployment** — Netlify (static hosting)

---

## Meet the Team

**THE INSIGHT EXPRESS** — a three-person team that designed the schema, wrote the queries, built the dashboard, and shipped the whole thing.

<br/>

<table align="center">
  <tr>
    <td align="center" width="200">
      <b>Sanjana</b><br/>
      <sub>Enrollment: 202518002</sub>
    </td>
    <td align="center" width="200">
      <b>Srishti</b><br/>
      <sub>Enrollment: 202518003</sub>
    </td>
    <td align="center" width="200">
      <b>Nikita</b><br/>
      <sub>Enrollment: 202518038</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="https://github.com/Sanjana006">
        <img src="https://img.shields.io/badge/GitHub-Sanjana006-181717?style=flat-square&logo=github" />
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/srishti7103">
      <img src="https://img.shields.io/badge/GitHub-srishti7103-181717?style=flat-square&logo=github" />
    </td>
    <td align="center">
      <a href="https://github.com/nikitasharma120">
        <img src="https://img.shields.io/badge/GitHub-nikitasharma120-181717?style=flat-square&logo=github" />
      </a>
    </td>
  </tr>
</table>

<br/>

<div align="center">
  <sub>Built with curiosity, SQL, and a lot of logistics data. 📦</sub>
</div>