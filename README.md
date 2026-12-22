# Engineering Portfolio

A portfolio of software, applied machine-learning, analytics, embedded-systems and data-platform work. Each entry distinguishes implemented features from prototypes, simulated data and work still in progress.

## Featured projects

### 1. FaultSense AI — Vibration-Based Fault Detection
**Python · Streamlit · NumPy · SciPy · scikit-learn · signal processing**

A machine-learning workflow for analysing vibration recordings, extracting time/frequency-domain features, training classifiers and evaluating them with recording-group-aware splits to reduce data leakage. Includes data import, signal analysis, feature engineering, model training/evaluation and inference pages.

- [Open the visual project case study](faultsense-ai/index.html)
- [Open styled technical documentation](https://pc23eeb0f05-ship-it.github.io/engineering-portfolio-v2/faultsense-ai/TECHNICAL.html)
- [Source code](faultsense-ai/)
- Validation: `python -m pytest -q` — **50 tests passed** in the preparation environment.
- Scope note: automated regression tests passed; a live Streamlit launch and hosted deployment were not verified as part of this bundle. Real CWRU measurements must be imported and labelled before making dataset-performance claims.

### 2. MarketPulse — E-Commerce Analytics Dashboard
**HTML · CSS · JavaScript · Chart.js**

An interactive dashboard for e-commerce KPIs, channel and campaign analysis, customer segmentation and reporting.

- [Open the dashboard](marketpulse/index.html)
- [Read project notes](marketpulse/README.md)
- [Source code](marketpulse/)
- Data note: uses deterministic simulated data, not live business records.

### 3. FurniFind — Furniture Discovery & Comparison
**HTML · CSS · JavaScript · browser storage**

A front-end prototype for exploring a sample furniture catalogue with search, filtering, sorting, comparison and wishlist interactions.

- [Open the prototype](furnifind/index.html)
- [Read project notes](furnifind/README.md)
- [Source code](furnifind/)
- Scope note: this portfolio copy contains a sample in-page catalogue and simulated data-service function; it does not include the separate Flask/SQL scraping backend.

### 4. DataBridge — Enterprise Data Integration Platform
**React · TypeScript · Python · FastAPI · SQLAlchemy · SQLite**

An in-progress full-stack project designed to import datasets, profile schemas, apply transformations, validate records and reconcile source and destination data.

- [Read the project overview, current status and roadmap](databridge/README.md)
- Scope note: the public repository currently contains the project overview only. The local application foundation includes a React/TypeScript frontend scaffold, FastAPI health endpoints, SQLite database setup and initial Dataset, ImportJob and DataProfile models. Core ingestion, profiling, validation and reconciliation workflows are planned and are not yet complete.

## Additional project

### GPS-Based Location Tracker — MPMC Course Project
**Arduino Uno · NEO-6M GPS · SIM800L GSM · UART**

A hardware project that reads location data from a GPS module and transmits coordinates through a GSM module.

- [Open the detailed visual case study](gps-tracker/index.html)
- [Read project notes](gps-tracker/README.md)
- Scope note: the case study is included, but verified firmware and circuit source files were not available for this bundle.

## Open-source architectural references

The portfolio includes a separate [list of open-source projects reviewed as learning references](OPEN_SOURCE_REFERENCES.md). Those projects belong to their respective authors and are not presented as personal work.

## Running the projects

- FaultSense AI: see [`faultsense-ai/README.md`](faultsense-ai/README.md). Install dependencies from `requirements.txt`, then run `python -m streamlit run app.py`.
- MarketPulse: open `marketpulse/index.html` in a modern browser. Internet access is needed for its CDN-loaded libraries.
- FurniFind: open `furnifind/index.html` in a modern browser. Internet access is needed for its CDN-loaded libraries.
- DataBridge: see [`databridge/README.md`](databridge/README.md) for current implementation status. The complete app source is not yet published in this repository.
- GPS tracker: open `gps-tracker/index.html` for the illustrated case study; see its README for concise project notes.

## Portfolio principles

- Demo and simulated data are labelled clearly.
- In-progress work is distinguished from implemented functionality.
- No performance metrics are claimed unless they were produced by a recorded test.
- Third-party open-source repositories are credited and not represented as original work.
- Raw datasets, model artifacts, secrets, virtual environments and personal information are not included.
