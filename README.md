# Pyro Internship Assignment — SS7 & OTA Delivery Analysis

**Name:** Chaitanya Krishna Sree (`23PT1A0532`)  
**Course:** IV Year B.Tech CSE, Avanthi's Scientific Technological & Research Academy  

## Overview

This repository contains my submission for the Pyro Telecom Signalling & OTA Data Analysis assignment. It includes written answers and sequence diagrams for SS7/SIGTRAN and SMS call flows, MySQL 8 queries for OTA delivery log analysis, and a Python script for computing time-slot distributions and TBCD encoding/decoding.

## Files Included

* **`Pyro_Assignment_Chaitanya.pdf` / `Pyro_Assignment_Chaitanya.docx`** — Complete answers for Parts A–E, including SS7 stack notes, MT-SMS and SIM first-attach sequence diagrams, SQL output tables, edge-case explanations, and architectural analysis.
* **`ota_analysis.sql`** — MySQL 8 table setup, sample data inserts, and queries (Q8–Q11) for per-TIMSI delivery times, slot distributions, and undelivered records.
* **`ota.py`** — Python script (Q13–Q14) that parses `ota_report_sample.csv`, prints delivery metrics and slot breakdowns, saves `ota_slots.png`, and tests `encode_tbcd` / `decode_tbcd`.
* **`ota_report_sample.csv`** — Sample OTA delivery dataset used in both the SQL and Python parts.
* **`ota_slots.png`** — Bar chart showing the percentage of delivered TIMSIs across each time slot.

## How to Run

### Python Script (`ota.py`)
```bash
pip install pandas matplotlib
python ota.py
```


### SQL Queries (ota_analysis.sql)
Run ota_analysis.sql in MySQL 8.0+ to create the OTA_REPORT table, load the sample data, and execute queries Q8–Q11.

## Sources and tools

-- Core Video Tutorials: SS7 protocol stack, SIGTRAN architecture, MT-SMS call flow, and SIM OTA provisioning — full links are included in the References section at the end of Pyro_Assignment_Chaitanya.pdf.
--Google Search & AI (Claude / Gemini): Used for looking up protocol documentation, verifying call-flow sequences, and checking SQL/Python edge cases.ve.
