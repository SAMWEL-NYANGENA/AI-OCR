# AI OCR Automation for Invoices and Receipts (n8n Case Study)

This repository demonstrates a production-ready OCR automation workflow that extracts structured data from invoices and receipts and logs it directly into Google Sheets.

The goal of this project was to eliminate manual data entry, reduce processing time, and create analytics-ready financial data with minimal human involvement.

---

## Problem Statement

Manual invoice and receipt processing is slow, error-prone, and expensive.

Common issues include:
- Time wasted copying data from PDFs and images
- Inconsistent formats across vendors
- OCR tools that return unstructured text
- Manual cleanup before data can be used for reporting

The requirement was a system that:
- Works with real-world, messy documents
- Produces clean, structured data
- Requires no custom templates per vendor
- Scales without increasing operational overhead

---

## Solution Overview

An automated OCR pipeline built using n8n and AI vision models.

The workflow monitors a Google Drive folder for new uploads, extracts data from invoices and receipts using AI, converts the output into strict structured JSON, and logs the results into Google Sheets for immediate use.

The entire process runs without human intervention after setup.

---

## Visual Output

### Structured Data Logged to Google Sheets

The screenshot below shows the final output of the automation. Each invoice line item is logged as a structured row, with invoice-level metadata duplicated across rows for easy analysis and reporting.

![Structured OCR output in Google Sheets](ocr.png)

---

## How the Workflow Works

### 1. Automated Document Ingestion
- Watches a designated Google Drive folder
- Triggers automatically when a new file is uploaded

### 2. Intelligent File Routing
- Images are processed using AI vision OCR
- PDFs are processed using text extraction
- No manual sorting required

### 3. AI-Based Data Extraction
- Raw text is extracted from the document
- A large language model converts the text into strict JSON
- Missing fields are handled safely
- Dates and numeric values are normalized

### 4. Line Item Normalization
- Each invoice line item is split into its own row
- Invoice metadata is attached to each row
- Output is analytics-ready

### 5. Data Logging and Notification
- Data is appended to Google Sheets
- A summary email is sent after processing

---

## Extracted Data Model

Each document is normalized into the following structure:

- invoice_number  
- date (YYYY-MM-DD)  
- customer_name  
- customer_address  
- tax_amount  
- line_items:
  - description  
  - unit_price  
  - quantity  
  - line_total  

This structure enables downstream analytics, reporting, and system integrations.

---

## Results and Impact

### Time Savings
- Manual processing time per invoice: 3–5 minutes
- Automated processing time: under 10 seconds
- Time reduction: over 95 percent

### Accuracy Improvements
- Eliminates copy-paste errors
- Normalized dates and numeric values
- Consistent schema across all vendors

### Scalability
- Handles increasing document volume without additional labor
- No per-vendor templates required
- Suitable for batch processing

---

## Return on Investment

For a small finance or operations team processing 500 invoices per month:

- Manual effort saved: approximately 25–40 hours monthly
- Reduced human error and rework
- Faster access to structured financial data
- Immediate usability for reporting and analysis

The automation pays for itself quickly by freeing up human time for higher-value work.

---

## Technology Stack

- n8n for workflow orchestration
- OpenAI vision models for OCR and data extraction
- Google Drive for document ingestion
- Google Sheets for structured data storage
- Gmail for notifications

---

## Setup Summary

1. Import the workflow JSON into n8n  
2. Configure credentials:
   - OpenAI API
   - Google Drive
   - Google Sheets
   - Gmail (optional)
3. Set the Google Drive folder ID
4. Select the destination Google Sheet
5. Activate the workflow

Once active, uploading a document triggers the full pipeline automatically.

---

## Use Cases

- Invoice and receipt processing
- Expense management automation
- Finance and accounting workflows
- Document digitization pipelines
- Data extraction for analytics and dashboards

---

## Extensibility

This workflow can be extended to:
- Push data to databases such as Postgres or Supabase
- Integrate with accounting or ERP systems
- Auto-categorize expenses
- Export structured data as CSV or PDF
- Trigger Slack or WhatsApp alerts

---

## Author

Samwel  
Automation, AI, Data Engineering

This project demonstrates how AI-powered automation can replace repetitive operational work with reliable, scalable systems.
