# Pyro Internship Assignment: SS7 / Telecom Signalling

**Submitted by:** Chaitanya Krishna Sree (`23PT1A0532`)  
**Department:** IV Year B.Tech CSE, Avanthi's Scientific Technological & Research Academy  

## Repository Contents

* **`Pyro_Assignment_Chaitanya_2.docx`** — Complete written answers for Parts A–E, including SS7 stack theory, MT-SMS and first-attach OTA sequence diagrams, SQL slot distribution results, and architectural analysis.
* **`ota_analysis.sql`** — MySQL 8 DDL/DML setup and queries (Q8–Q11) for calculating per-TIMSI delivery durations, slot distributions, and undelivered records.
* **`ota.py`** (`ota_analysis.py`) — Python script (Q13–Q14) for parsing OTA delivery logs, generating the slot distribution chart, and encoding/decoding TBCD strings.
* **`ota_report_sample.csv`** — Sample OTA delivery dataset used by both SQL and Python scripts.
* **`ota_slots.png`** — Bar chart visualizing OTA delivery time percentages across time slots.

## Quick Start

### 1. Run Python Analysis & TBCD Tests
Ensure `pandas` and `matplotlib` are installed, then run the script from the repository root:

```bash
pip install pandas matplotlib
python ota.py
```

This prints the per-TIMSI delivery durations and slot distribution table, regenerates `ota_slots.png`, and runs unit assertions for `decode_tbcd` and `encode_tbcd`.

### 2. Run MySQL 8 Queries
Execute `ota_analysis.sql` against a MySQL 8.0+ instance to create the `OTA_REPORT` table, load the 12 sample rows, and run the aggregation queries (Q8–Q11).

## References Used
* 3GPP TS 29.002 (Mobile Application Part specification)
* 3GPP TS 23.040 (Technical realization of the Short Message Service)
* MySQL 8.0 Reference Manual (`TIMESTAMPDIFF`, window functions)
* SS7, MAP, SIGTRAN (SCTP/M3UA), and Global Title technical documentation