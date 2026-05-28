# Data Quality Monitoring Dashboard

This project is a beginner-friendly Streamlit dashboard for checking the quality of customer CSV data. It uses Python, Pandas, and Streamlit to help users quickly spot common data problems before using a dataset for reports, marketing campaigns, CRM cleanup, or business analysis.

## Business Problem

Customer data often contains missing values, duplicate records, invalid contact details, and inconsistent dates. These issues can lead to bad reporting, failed customer outreach, and poor business decisions. This dashboard gives a quick overview of data quality so teams can decide what needs to be cleaned first.

## Features

- Upload a CSV file from the Streamlit sidebar.
- Automatically loads `data/sample_customer_data.csv` when no file is uploaded.
- Shows basic dataset information:
  - total rows
  - total columns
  - duplicate rows
  - missing values count
  - data quality score
- Runs validation checks for:
  - missing values by column
  - duplicate rows
  - invalid email format when an email column exists
  - invalid phone number format when a phone column exists
  - invalid or missing dates when a date column exists
- Displays Streamlit built-in charts with distinct colors for easier issue identification.
- Includes a redesigned command-center layout with tabs, score panel, issue filters, and cleanup playbook cards.
- Provides simple recommendations based on the issues found.

## Project Structure

```text
.
|-- app.py
|-- data/
|   `-- sample_customer_data.csv
|-- .streamlit/
|   `-- config.toml
|-- DEPLOYMENT.md
|-- Procfile
|-- render.yaml
|-- requirements.txt
`-- README.md
```

## How to Run

1. Create and activate a virtual environment.

```bash
python -m venv .venv
.venv\Scripts\activate
```

2. Install the required packages.

```bash
pip install -r requirements.txt
```

3. Start the Streamlit app.

```bash
streamlit run app.py
```

4. Open the local URL shown in the terminal, usually:

```text
http://localhost:8501
```

## Notes

The sample CSV intentionally includes 1,000 rows with many realistic data quality issues so the dashboard has examples to detect immediately. You can replace it by uploading your own CSV file in the sidebar.

## Deploy Online

See [DEPLOYMENT.md](DEPLOYMENT.md) for Streamlit Community Cloud and Render deployment steps.
