# End-to-End Data Pipeline

A notebook-based data engineering project organized into setup, dimension processing, fact processing, and SQL query stages.

## Pipeline structure

| Stage | Notebooks | Purpose |
|---|---|---|
| Setup | `1_setup/` | Prepare the project environment, shared utilities, and date dimension. |
| Dimensions | `2_dimension_data_processing/` | Process customer, product, and pricing dimension data. |
| Facts | `3_fact_data_processing/` | Run a full fact load or an incremental fact load. |
| SQL | `SQL_Queries/` | Explore an enriched fact view query. |

The notebooks are grouped under [`consolidated_pipeline/`](consolidated_pipeline/). Follow the stages in order, starting with setup, and adapt source locations and catalog settings to your environment before running.

## Repository contents

- Jupyter notebooks (`.ipynb`) for each pipeline stage
- SQL query notebook for the enriched fact view

This repository does not currently include a standalone application entry point or environment-specific connection settings. Execution requirements depend on the notebook environment and data sources you configure.

## Getting started

1. Clone or download this repository.
2. Open the notebooks in an environment that supports Jupyter.
3. Configure the required data sources and catalog settings for your environment.
4. Run the setup notebooks, then the dimension and fact processing notebooks in sequence.

## Project focus

The project demonstrates a modular notebook workflow with separate dimension and fact processing, including both full and incremental fact-loading paths.
