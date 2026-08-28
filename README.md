# Credit Risk Portfolio Analytics

## Overview

A Power BI–based credit risk analytics portfolio project focused on understanding
customer risk profiles, portfolio composition, repayment behaviour, and key risk
indicators.

> **Source note:** This project is an adapted/reworked portfolio version of an
existing public credit-risk analytics project. Original source attribution is
retained in `SOURCE_ATTRIBUTION.md`. Any personal contribution should be
documented in `CONTRIBUTIONS.md`.

## Business Objective

The analysis is designed to help a lending/risk team answer questions such as:

- How is the credit portfolio distributed across risk segments?
- Which customer or loan characteristics are associated with higher risk?
- How do repayment and delinquency indicators vary across segments?
- Which KPIs should be monitored regularly by risk stakeholders?
- Where are the most important concentrations of portfolio risk?

## Tools

- Power BI
- Power Query
- DAX
- Excel/CSV data
- Data modelling and business KPI analysis

## Workflow

1. Load and inspect source data.
2. Clean and transform fields using Power Query.
3. Build the analytical data model.
4. Create calculated measures in DAX.
5. Design risk-focused KPI cards and visualisations.
6. Analyse portfolio segments and customer behaviour.
7. Translate findings into business recommendations.

## Repository Structure

```text
data/       Raw/source datasets
powerbi/    Power BI report (.pbix)
dashboard/  Dashboard preview images
docs/       Supporting project documents
```

## Power BI Report

Open:

`powerbi/Credit_Risk_Analytics.pbix`

The report can be inspected and edited in Power BI Desktop.

## Dashboard Preview

Dashboard preview images are available in the `dashboard/` directory.

## Important KPIs

Depending on the available source fields, the report can cover measures such as:

- Total customers / accounts
- Total credit or exposure
- Risk-segment distribution
- Delinquency indicators
- Average repayment-related metrics
- High-risk customer concentration

**Use only the KPI definitions and numerical findings that are actually present
in the report. Do not invent figures for a resume or interview.**

## Interview Preparation

Before listing this project on a CV, understand:

- the source data and its grain
- every transformation performed
- table relationships
- important DAX measures
- why each KPI matters
- the business meaning of the dashboard
- limitations and possible improvements

## Attribution

See `SOURCE_ATTRIBUTION.md` for the original public source and license/credit
information.

## Personal Contributions

See `CONTRIBUTIONS.md` and keep it updated with changes actually made by the
portfolio owner.
