<div align="center">

#  LogiSense
### Logistics Intelligence Platform

**Turn raw logistics data into actionable insights — no SQL, no setup.**

[![Live Demo](https://img.shields.io/badge/🚀%20Live%20Demo-logiisense.netlify.app-0071e3?style=for-the-badge)](https://logiisense.netlify.app/)

[![Made With](https://img.shields.io/badge/Made%20With-Python%20%7C%20PostgreSQL%20%7C%20HTML-informational?style=flat-square)](https://logiisense.netlify.app/)
[![Status](https://img.shields.io/badge/Status-Active-success?style=flat-square)]()


</div>

---

## 🧭 Overview

**LogiSense** is a full-stack logistics analytics system built for the DS-604 (Database Management Systems) course at DA-IICT. It combines a normalized **PostgreSQL relational database** with a **browser-based interactive dashboard** that requires zero backend — just upload your data and explore.

The platform answers real logistics business questions: delivery failures by region, payment mismatches, customer churn risk, employee productivity, charge outliers, and more — all driven by analytical SQL queries and visualized in an interactive UI.

> **Built for companies who want to understand their logistics data fast, without needing a data team.**

---

##  Features

| Feature | Description |
|---|---|
| **Dual Upload Mode** | Upload a single 31-column unified CSV *or* your legacy multi-CSV files — auto-detected and joined |
|  **9 Analytics Tabs** | Overview, Delivery, Financial, Customers, Employees, Transport, Data Quality, Alerts, Full Report |
| **SQL Query Viewer** | Every chart is backed by a visible, expandable SQL query |
| **Demo Mode** | Explore a pre-loaded dataset instantly — no file needed |
| **Dark / Light Mode** | Full theme toggle |
| **Export** | Download results as multi-sheet Excel or PDF |
| **No Backend** | Fully client-side — deploy anywhere, runs in browser |

---

##  Analytics Modules

The platform runs **10 analytical queries** mapped to business decisions:

1. **Comprehensive Shipment Report** — 360° view: customer, handler, charges, status, transit days
2. **Geographic Distribution** — Domestic vs. International volume and average charges
3. **Branch Failure Analysis** — Branches ranked by failed delivery rate (last-mile bottlenecks)
4. **Charge Outlier Detection** — IQR-based flagging of anomalous shipment charges
5. **Payment Mismatch Detection** — Overpaid / underpaid shipments with exact difference
6. **High-Value Low-Frequency Customers** — Upsell and loyalty targeting
7. **Customer Segmentation** — VIP / Premium / Regular / New / Inactive (percentile-based)
8. **Churn Prediction** — Activity labels: Active, At Risk, Churned, Legacy, Never Shipped
9. **Employee Productivity Ranking** — Revenue and shipment rank per employee
10. **Data Quality Check** — Orphan detection, missing fields, invalid weights/charges

---

##  Repository Structure

```
LogiSense/
│
├── README.md                             ← you are here
├── requirements.txt                      ← Python dependencies
├── .gitignore
│
├── app/
│   └── logisense.html                    ← deployed single-file web app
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

##  Database Schema

7 normalized tables in a PostgreSQL schema (`project`):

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

##  Running the Notebook Locally

### Prerequisites

```bash
pip install -r requirements.txt
```

### Requirements

```
sqlalchemy
psycopg2-binary
pandas
```

### Setup

1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/LogiSense.git
cd LogiSense
```

2. Open the notebook
```bash
jupyter notebook analysis/logistics_analysis.ipynb
```

3. Update the database credentials in Step 2 of the notebook:
```python
USER     = "your_username"
PASSWORD = "your_password"
HOST     = "your_host"
PORT     = "5432"
DATABASE = "your_database"
```

4. Run all cells — DDL creation, CSV loading, all 10 queries, and view creation execute in sequence.

---

##  Using the Web App

👉 **[https://logiisense.netlify.app/](https://logiisense.netlify.app/)**

**Option 1 — Demo (no upload needed)**
Click **Explore Demo Dashboard** on the landing page to instantly load sample data.

**Option 2 — New Company**
Download the 31-column CSV template → fill with your data → upload.

**Option 3 — Legacy CSVs**
Upload your existing CSV files (Customer, Shipment, Payment, etc.) — LogiSense auto-detects and joins them.

Once loaded, explore all 9 dashboard tabs. Click **SQL Query** under any chart to see the exact query behind it. Export results as Excel or PDF.

---

##  Team

**THE INSIGHT EXPRESS** 

| Name | Enrollment |
|---|---|
| Sanjana | 202518002 |
| Srishti | 202518003 |
| Nikita | 202518038 |

---

