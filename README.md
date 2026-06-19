# AXIP (Automated XML Integration Platform) — Automated XML-to-SQL Data Pipeline Demo

Welcome to the official demonstration repository for **AXIP**, available at [axip.app](https://axip.app?utm_source=github&utm_medium=readme&utm_campaign=demo_walkthrough&utm_content=hero_link).

AXIP is a production-ready, metadata-driven, low-code platform specifically engineered to solve "XML hell" in Enterprise, Banking, and FinTech environments. It completely eliminates the need for manual DDL writing, custom parsing scripts, and brittle XSLT transformations by automatically converting complex, deeply nested XML structures into clean, fully relational SQL tables.

## 🚀 Why AXIP? Solving Complex XML Parsing
Processing modern financial and enterprise data formats like **ISO 20022** or **SWIFT MT/MX** manually can take data engineering teams days or even weeks of tedious schema mapping. AXIP automates this entire lifecycle by analyzing **XSD schemas** alongside production data to instantly generate optimized database schemas and execute high-throughput data insertion pipelines.

### Key Capabilities:
* **Automated DDL Generation:** Instantly creates normalized relational tables from deeply nested XSD files.
* **ISO 20022 & SWIFT Ready:** Built natively to handle complex banking messages (`pacs`, `camt`, `pain`).
* **Low-Code Data Pipelines:** Driven entirely by declarative configuration files, removing Java/Python parsing overhead.
* **Enterprise Scalability:** Tailored for high-performance ingestion into modern relational database management systems (RDBMS).

---

## 🛠️ The 3-Step Demo Pipeline Walkthrough

This demo showcases the core ingestion workflow: **XSD Schema + Minimal Configuration → Automated DB Schema Generation & Seamless Data Insertion**.

### Step 1: The Input Dataset (XSD & XML)
We use a standard, real-world financial message format — **pacs.008.001.08** (FIToFICstmrCdtTrf) — to demonstrate how AXIP handles multi-layered, nested structures.
* **XSD Schema:** Located in [`/xsd/pacs.008.001.08.xsd`](./xsd/)
* **Sample XML Message:** Located in [`/xml_samples/sample_pacs008.xml`](./xml_samples/)

### Step 2: The Declarative Configuration (`config.ini`)
Instead of writing complex, hard-to-maintain ETL or parsing logic, AXIP orchestrates data flows using a streamlined configuration profile. You simply define the ingestion source (File or DB table) and target storage settings.

Take a look at our core configuration blueprint in [`/config/config.ini`](./config/config.ini):

```ini
[XSD]
xsd_unpr_path = ./xsd/
xsd_pr_path = ./xsd/processed/

[PROCESSING]
mode = SEQUENTIAL
table_prefix = SWF

[SOURCES]
source_1_enabled = true

[source_1_file_pacs]
type = file
file_unprocessed_path = ./xml_samples/
file_processed_path = ./xml_samples/processed/
```

### Step 3: Automated Database Ingestion

Once executed, AXIP automatically performs the following actions:
* **Parses the source XSD schema** and dynamically constructs the corresponding relational database structure.
* **Applies the configured `table_prefix` (`SWF_`)** to ensure clear schema and workspace isolation.
* **Streams and inserts data** from the XML samples directly into the newly generated SQL tables without data truncation.

---

## 🎯 Learn More & Get Started

Ready to eliminate manual XML transformation and custom parsing logic from your data engineering stack?

* **Visit our Platform:** Explore [axip.app](https://axip.app?utm_source=github&utm_medium=readme&utm_campaign=demo_walkthrough&utm_content=footer_link) for full enterprise documentation, features checklist, and cloud onboarding.
* **Contact Support:** Reach out via our official website to request custom SQL dialect support or to schedule a deep-dive enterprise demo.