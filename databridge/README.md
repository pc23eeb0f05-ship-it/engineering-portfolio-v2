# DataBridge — Enterprise Data Integration Platform

**Status: In development (local foundation and prototype; core workflows are not yet complete).**

DataBridge is a modular full-stack project intended to demonstrate how business teams can move, inspect, standardise and reconcile data from different systems.

## Project goal

Provide a single workspace for importing datasets, profiling their structure, mapping fields, applying transformations, validating records and reconciling source and destination data. The long-term design also includes repeatable pipeline runs, exception review and audit history.

## Current implementation

The current local development foundation includes:

- A React + TypeScript + Vite frontend scaffold and an initial dashboard interface.
- A FastAPI backend with root and health-check endpoints.
- SQLAlchemy database setup using SQLite for local development.
- Initial database models for datasets, import jobs and data profiles.
- A modular project structure separating the frontend, backend, documentation and data folders.

**Important scope note:** The public portfolio repository currently contains this project overview only. The working application source is still being developed locally and has not yet been published here. File ingestion, profiling, schema mapping, validation, reconciliation, authentication and production deployment are planned work, not completed features.

## Planned architecture

- Frontend: React, TypeScript, Vite
- API: Python, FastAPI, Pydantic
- Persistence: SQLAlchemy, SQLite initially; PostgreSQL planned
- Data processing: Pandas and NumPy
- Testing: Pytest and HTTPX
- Future workflow capabilities: pipeline execution, retries, audit events and reviewable exceptions

## Planned milestones

1. Safe CSV and Excel ingestion with upload limits and server-generated storage names.
2. Dataset profiling: row counts, column types, nulls, distinct values and summary statistics.
3. Schema mapping and reusable transformations.
4. Configurable data-quality rules and validation reports.
5. Exact duplicate detection and assisted fuzzy-match review.
6. Source-to-target reconciliation at record and aggregate levels.
7. Job history, exception management and audit logging.
8. Automated tests, API documentation and deployment.

## Open-source architectural references

This project is an independent implementation. The following projects are references for learning about specific engineering patterns; they are not components copied wholesale into DataBridge:

- [Dagster](https://github.com/dagster-io/dagster) — data asset orchestration and observability.
- [dlt](https://github.com/dlt-hub/dlt) — data extraction, normalisation and loading.
- [OpenMetadata](https://github.com/open-metadata/OpenMetadata) — metadata, lineage and data governance.
- [Apache Airflow](https://github.com/apache/airflow) — scheduled workflow design.

## Repository status

This entry documents the current state and roadmap. The project should be described as **in progress** on resumes until the planned workflows are implemented, tested and published.
