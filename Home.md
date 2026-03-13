# medicaid-utils

**Open-source Python toolkit for Medicaid claims data analysis**

[![PyPI](https://img.shields.io/pypi/v/medicaid-utils)](https://pypi.org/project/medicaid-utils/)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://github.com/uc-cms/medicaid-utils/blob/master/LICENSE)

**medicaid-utils** is a Python package for constructing patient-level analytic files from Medicaid claims data published by the Centers for Medicare & Medicaid Services (CMS). It implements validated cleaning routines, variable construction methods, and public-domain clinical algorithms for both MAX (Medicaid Analytic eXtract) and TAF (Transformed Medicaid Statistical Information System) file formats.

Built on [Dask](https://www.dask.org/) for scalable, distributed processing of large-scale claims datasets.

- **Documentation**: [https://uc-cms.github.io/medicaid-utils/](https://uc-cms.github.io/medicaid-utils/)
- **PyPI**: [https://pypi.org/project/medicaid-utils/](https://pypi.org/project/medicaid-utils/)
- **Source**: [https://github.com/uc-cms/medicaid-utils](https://github.com/uc-cms/medicaid-utils)

---

## Wiki Pages

### Getting Started
- [[Installation]] — How to install and set up medicaid-utils
- [[Data Layout]] — Required folder structure for MAX and TAF Parquet files
- [[Quick Start]] — Load claims, clean them, and extract a cohort in minutes

### User Guide
- [[Preprocessing]] — What cleaning and variable construction routines do
- [[Cohort Extraction]] — Build patient-level analytic files from diagnosis and procedure codes
- [[Risk Adjustment Algorithms]] — Elixhauser, CDPS-Rx, BETOS, PQI, NYU/Billings, PMCA, low-value care
- [[MAX vs TAF]] — Key differences between MAX and TAF file formats and how the package handles them

### Recipes & How-Tos
- [[Common Recipes]] — Frequently needed operations with code examples
- [[Scaling with Dask]] — Configuring Dask clusters for local, HPC, and cloud environments
- [[Working with Geographic Data]] — RUCA, RUCC, PCSA, and ZIP code crosswalks

### Reference
- [[Glossary]] — CMS terminology, acronyms, and column name conventions
- [[Publications]] — Peer-reviewed papers built with medicaid-utils
- [[FAQ]] — Frequently asked questions
- [[Contributing]] — How to contribute to the project
