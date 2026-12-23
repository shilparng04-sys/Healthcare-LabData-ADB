# Healthcare Data Engineering Project: Databricks

> **Note:** This is a portfolio project built to showcase data engineering skills. All data is fictional.

This repository is the **Databricks part** of a larger project orchestrated by Azure Data Factory.

**See the whole project:** [Healthcare-LabData-ADF](https://github.com/shilparng04-sys/Healthcare-LabData-ADF), with the architecture diagram, pipelines and dashboard screenshots.

## Project overview

An end-to-end, metadata-driven pipeline for a healthcare network. Azure Data Factory ingests data from a PostgresDB database and CSV files into Azure Data Lake Storage. Databricks then processes it through a medallion architecture:

| Layer | What happens |
|---|---|
| Landing | Data Factory copies source data into timestamped folders |
| Bronze | Data is appended to tables, with landing and insert timestamps |
| Silver | Each batch is loaded using a full overwrite, append or merge |
| Gold | Reporting tables are rebuilt from Silver |

The Gold tables cover a 360-degree patient view, daily hospital summaries and monthly lab test trends. They support the **Lab Testing Insights** dashboard and the **Lab Data Insights** Genie agent.

Azure SQL Database stores the pipeline configuration, watermarks and audit log, and Azure Key Vault holds the secrets.

## What's in this repository

| Item | Purpose |
|---|---|
| `Landing_to_Bronze.ipynb` | Loads landing files into Bronze tables |
| `Bronze_to_Silver.ipynb` | Loads Bronze batches into Silver tables |
| `Gold/` | Notebooks that build the Gold tables |
| `Prepare calendar table.ipynb` | Builds the calendar dimension |
| `Lab Testing Insights.lvdash.json` | Dashboard definition |
| `sttm_silver_to_gold.xlsx` | Source-to-target mapping for Silver to Gold |

The Genie agent's configuration file is not included in this repository.
