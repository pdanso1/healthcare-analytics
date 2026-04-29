# Healthcare Analytics

SQL practice, clinical data analysis, and portfolio work targeting healthcare data analyst roles.

## Overview

This repo documents my work building and querying a local clinical practice database — designed to mirror the kinds of data structures found in EHR systems and healthcare data warehouses. The focus is on writing production-quality SQL against realistic clinical data, understanding healthcare-specific metrics, and building toward HEDIS/quality measure analysis.

## Tech Stack

- **Database:** PostgreSQL 17 (local)
- **Languages:** SQL, Python, R
- **Tools:** Claude Desktop (Postgres MCP), psql, repomix
- **Data:** Synthetic only — no real PHI

## Dataset: `hospital_encounters`

A synthetic dataset of 500 hospital encounters generated to mirror real clinical data distributions.

| Column | Type | Description |
|--------|------|-------------|
| `patient_id` | VARCHAR | Synthetic patient identifier |
| `encounter_id` | VARCHAR | Unique encounter identifier |
| `encounter_date` | DATE | Date of encounter |
| `discharge_date` | DATE | Date of discharge (inpatient/ED) |
| `encounter_type` | VARCHAR | inpatient / outpatient / ED |
| `primary_diagnosis_icd10` | VARCHAR | ICD-10-CM diagnosis code |
| `attending_provider_id` | VARCHAR | Synthetic provider identifier |
| `length_of_stay_days` | NUMERIC | NULL for outpatient |
| `discharge_disposition` | VARCHAR | Home, SNF, AMA, expired, etc. |

**Distribution:** 62% outpatient, 21% inpatient, 17% ED  
**Date range:** 2023–2024  
**Avg inpatient LOS:** 5.41 days (consistent with US national average)

## Analyses

### Completed
- [x] Database setup and synthetic data generation
- [x] Encounter distribution and LOS verification

### In Progress
- [ ] Top diagnosis analysis by encounter type
- [ ] Readmission pattern identification
- [ ] Length of stay outlier analysis
- [ ] Discharge disposition breakdown by diagnosis

### Planned
- [ ] HEDIS-style quality measure queries
- [ ] Provider utilization analysis
- [ ] Population health cohort identification
- [ ] ICD-10 to condition category mapping

## Background

I'm transitioning into healthcare data analytics from an academic research background (capstone: longitudinal analysis of tau/amyloid-beta biomarkers and cognitive decline using ADNI data). This repo is where I build and document the clinical SQL skills that complement that analytical foundation.

## Contact

GitHub: [pdanso1](https://github.com/pdanso1)
