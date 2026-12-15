![Apex Pet Health: an automated pipeline on Google Cloud turns three raw CSV files from a vet clinic into a Looker Studio dashboard. The banner shows the real dashboard with patient visits, medication costs and top diagnoses.](docs/hero-banner.png)

# Apex Pet Health: a fully automated, end-to-end analytics pipeline on Google Cloud

A veterinary clinic purchased €2.1M in medications but prescribed only €1.3M, which ties up substantial capital. I found this significant *inventory issue* with an end-to-end analytics pipeline that I designed and deployed on the **Google Cloud Platform** (GCP).

The project is an Analytics Engineering solution focused on optimizing the clinic's patient management and financial health. The core challenge was to move from manual, inefficient data handling to real-time insights and full automation. The result is a **production-ready ETL pipeline**.

## Findings for the clinic

The analysis and visualization in Looker Studio gave executive leadership three more findings:

- Hypertrophic Cardiomyopathy and Hip Dysplasia are the top diagnoses. Cancer treatments, however, lead in average medication cost per visit (€125), which informs pricing and inventory needs.
- The dashboard shows a *strong decrease in patient visits*. This triggered immediate recommendations to investigate and intervene.
- The clinic treats mainly cats, dogs and hamsters, so there is upside potential. It should investigate diversifying.

![Dashboard](Images/apex_dashboard.png)[Link](https://lookerstudio.google.com/s/k1Ack_vEUV8) to online dashboard

## What I built

The project shows that I can build end-to-end data products, manage cloud-native resources and communicate data insights to drive core business decisions. Its main technical parts:

- A 100% automated ETL pipeline on GCP, replacing the manual, local setups. It uses Data Transfer from Cloud Storage into BigQuery, and scheduled pipelines.
- SQL regular expressions (RegEx) that clean and standardize messy source fields, such as owner names and phone numbers, for high data quality.
- Two distinct BigQuery data models, each optimized for the performance of one business domain: medication inventory and costs, and patient diagnosis trends.

The stack:

| Area | Tool | Used for |
|---|---|---|
| Cloud platform | Google Cloud Platform (GCP) | Automation, Service Accounts, Data Transfer |
| Data warehouse | BigQuery | High-speed storage, cleaning, transformation and direct BI connection |
| Visualization | Looker Studio | Interactive KPI dashboards and data storytelling |
| Foundational tech | SQL, Python, PostgreSQL, Git | |

## Three pipeline architectures compared

I went beyond the requirements to learn the pros and cons of different approaches. I compared three pipeline architectures for efficiency and readiness, from least to most automated:

| Architecture | Setup | Automation |
|---|---|---|
| 1. Local/Manual | Pure PostgreSQL setup for all tasks | 100% manual and inefficient |
| 2. Pythonic | Local storage, Python cleaning and modeling, BigQuery ingestion via API | Partially automated |
| 3. Google Cloud (final delivery) | GCP services: Storage, Data Transfer, BigQuery Pipeline functions | Fully automated end-to-end, highly efficient and production-ready |

> **Key takeaway**: GCP tools integrate well with each other, so you can automate the whole data delivery process and make it ready for enterprise use.

## Looking under the hood

This part is for technical readers.

### The data

The data comes in three CSV files. They need cleaning and transformation into two different data models. Each model suits one of two sets of business questions, answered with dashboards in Looker Studio.

| `patients.csv` | `visits.csv`           | `invoices.csv`      |  
|------------------|---------------------------|----------------------|
| <a href="Images/table_patients.png"><img src="Images/table_patients.png" width="80"/></a> | <a href="Images/table_visits.png"><img src="Images/table_visits.png" width="80"/></a> | <a href="Images/table_invoices.png"><img src="Images/table_invoices.png" width="80"/></a> |

### Two data models

Best practice is to start from the business questions and dashboard requirements, then work backwards to a suitable data model.

The business questions addressed `two domains`:

- costs of medication and inventory data (in/out)
- patient diagnosis, prescribed meds, breed and type

So I opted for `two data models` as well. This allows smooth transformation and aggregation, and good performance in the final visualization with Looker Studio.

### Cleaning requirements

An initial quality check showed minor [anomalies](Images/GCP_05_data_anomalies.jpg) that are easy to clean:

* ``Name fields`` with every kind of trouble: prefix, suffix, mixed upper and lower case, first name and last name all in one cell
* ``Inconsistencies`` in upper and lower case in string columns
* ``Missing values`` (real NA and '') and white space
* Inconsistent categorical data (e.g. 'Unknown' and 'No breed')
* ``Phone numbers`` with ``non-numeric characters`` like '-+,()'

**Regular Expressions** clean the name field and phone numbers fast and efficiently. *SQL example*:
```
-- Extract prefix (title)
  REGEXP_EXTRACT(owner_name, r'(?i)\b(Dr|Mr|Mrs|Ms|Prof)\.?\b') AS extracted_prefix,
  -- Extract suffix
  REGEXP_EXTRACT(owner_name, r'(?i)\b(Jr|Sr|II|III|IV|PhD|MD|DDS|Esq)\.?\b') AS extracted_suffix,
  -- clean name field, trim and correct upper lower case
  INITCAP(
    TRIM(
      REGEXP_REPLACE(
        REGEXP_REPLACE(
          REGEXP_REPLACE(
            owner_name,
            r'(?i)\b(Dr|Mr|Mrs|Ms|Prof)\.?\b', ''),
          r'(?i)\b(Jr|Sr|II|III|IV|PhD|MD|DDS|Esq)\.?\b',''),
        r'\.', '')))  -- Remove leftover periods
  AS owner_name_clean,
```

### Pipeline and automation

| Step | Solution           | Comments      |  
|------------------|---------------------------|----------------------|
| Data upload | [Google Cloud storage bucket](Images/GCP_01_cloud_storage.jpg) with access rights for customer | Use a personal account or a service account for machine-to-machine communication. |
| Data ingestion | Scheduled [Google Data Transfer](Images/GCP_04_automated_datatransfer_check.jpg) into prepared BigQuery datasets and tables. Data gets mirrored for a full update. | Chance for improvement: use Google Cloud Functions to detect new files and start the workflow automatically |
| ETL pipeline | Separate scripts for cleaning and transformation on three [data layers](Images/gcp_07_tables_ready.jpg) (stage, integration, consumer). Automation via the [BigQuery Pipeline](Images/gcp_08_pipeline_scheduler.jpg) functionality | Manual script for [quality check](Images/gcp_09_quality_control.jpg). Chance for improvement: automation with DBT |
| Visualization | [Looker Studio](https://lookerstudio.google.com/s/k1Ack_vEUV8) directly connected to BigQuery with data refresh every 12 hours | Chance for improvement: use Google Groups for better access control | 

### Repo structure
```
├── Code/
│ `Option 1: PostgreSQL`
│   ├── var1_postgresql/ 
│   │   ├── apex_health_consumer_ddl.sql
│   │   ├── apex_health_quality_control.sql
│   │   └── apex_health_stage_ddl.sql
│ `Option 2: Pythonic`
│   ├── var2_python_pipeline/ 
│   │   └── apex_health_integration_cleaning.ipynb
│ `Option 3: Google Cloud`
│   └── var3_gcp/
│       ├── apex_consumer_layer_scripts.sql
│       ├── apex_health_business_questions.sql
│       ├── apex_integration_layer_scripts.sql
│       └── apex_quality_control.sql
│ `Customer deliverables`
├── Deliverables/
│   ├── Looker Studio Report.url
│   ├── step1.sql - for cleaning and aggregation
│   ├── step2.sql - for answering business questions
│   └── video.url
│ `Defaults`
├── docs/
├── Images/
├── .gitattributes
├── .gitignore
├── Healthtail.code-workspace
├── LICENSE
├── README-ICHOTOLOT.md
└── README.md
```
