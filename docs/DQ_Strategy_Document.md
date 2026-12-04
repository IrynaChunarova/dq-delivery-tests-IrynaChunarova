# DQ Strategy Document — DQ_Delivery

**Author:** Iryna Chunarova
**Project:** DQ_Delivery
**Last updated:** [date]
**Status:** Draft — In Progress

> This document is built incrementally throughout Course 1. Each module adds to a specific section.
> Do not delete the guiding questions — answer them inline, then remove the guidance text in italics once filled in.
> Mentor reviews this document in full at the Phase 1 → Phase 2 checkpoint (end of Block II).

---

## 1. Purpose & Scope

### 1.1 Business Goal

*What is DQ_Delivery and what business problem does the data platform solve? Who uses the Operations Dashboard and what decisions does it support?*

DQ_Delivery is a project that collects operational data and displays it on the RutaRápida company dashboard, ensuring that the data is up to date, complete, clean and continuous.

The company operates in five regions of Spain and is actively growing, but without clear visibility into regional performance, it is hard to understand why a strategy that works well in one region may fail in another. DQ_Delivery addresses this by collecting data from various sources and turning it into visual dashboards that help assess:

- whether orders are growing over time and how often customers return;
- why orders are cancelled or lost (including never being assigned to an overloaded courier) and how this affects profit;
- whether there are day-of-week patterns in successful and cancelled orders;
- how effective advertising, logistics and couriers are (delivery speed and keeping goods intact).

The dashboard is used by stakeholders. These insights support better courier planning by region and day of the week and help increase potential profit by identifying problem areas and growth opportunities.

### 1.2 Data Sources in Scope

*List the three source systems and what each one provides. One line per source is enough at this stage*

| Source System | Format | Provides |
|---|---|---|
| CRM | | |
| OMS | | |
| PMS | | |

### 1.3 Project Team & DQE Responsibilities

*Who would realistically be on a team running this kind of pipeline (even if some roles are hypothetical for this training project)? What is the DQE specifically responsible for here — and what is explicitly NOT the DQE's job?*
Team supporting the project should consist of the following roles:
 - Data Owner
 - Data Engineer
 - Analytics Engineer
 - DQE (Data Quality Engineer)

Data Quality Engineer (DQE)
Responsible for:
 - writing and executing the test cases required to meet the acceptance criteria;
 - raising issues in a timely manner for prioritization;
 - defining the quarantine policy.

Not responsible for:
 - defining the business rules that govern the dashboards; the DQE is only responsible for flagging metric definition mismatches to the Data Owner;
 - fixing data pipelines.

### 1.4 Definition of "Done"

*What does "this project's data quality work is done" mean? Be specific — not "all bugs fixed," but a real, testable definition for a DQE engagement.*

Definition of Done: Data Quality Engagement

The work is done when every metric below can be independently reproduced within its tolerance.

'Delivery'
 - Order counts (total, delivered, cancelled): match an independent count excluding quarantined records, with no cancellations lost when data is joined (0% variance).
 - On-time delivery rate: share of delivered orders arriving by the promised date, where both dates are present (≤ 2 pp vs independent count; ≤ 0.5 pp between dashboard and curated layer).
 - Average delivery time: calendar days from order creation to actual delivery (≤ 0.01 days).
 - Daily order volume: daily values sum to the total, with unique and ordered dates (0 variance).
 - Orders by customer region: regions sum to the total, and a missing region shows as "Unknown" (0 variance).
'Revenue'
 - Total revenue: reconciles with the payment system by creation date (≤ 0.5% vs source sum; ≤ 1% vs completed payments export).
 - Revenue change: matches the manual percentage change (≤ 0.1 pp).
 - Average order value: matches a manual calculation from the same components (≤ 1 EUR).
 - Revenue lost to cancellations: reconciles payments with orders (≤ 1%).
 - Refund rate: completed refunds vs completed payments, matching finance reconciliation (≤ 0.5 pp).
 - Weekly and monthly trend: buckets roll up to total revenue within the revenue tolerance, and previous values match the prior calendar period.
'Resources'
 - Active couriers: distinct active couriers with orders in the period (0 variance).
 - Average orders per courier: total orders divided by active couriers (≤ 0.01), with weekly changes explained by volume.
 - Unassigned orders: share of orders with no courier (≤ 0.1 pp).
 - Orders by courier region: the sum doesn't exceed total orders, and the top region matches an independent query (± 1 rank position).
 - Peak day of week: the label is correct for current and previous periods (exact match); illustrative bar heights are excluded.
---

## 2. Acronyms & Definitions

*Business and technical terms specific to this project. Add to this table as new terms appear in later modules — don't try to fill it all in now.*

| Term | Definition |
|---|---|
| DQE | Data Quality Engineer |
| STM | Source-to-Target Mapping |
| | |

---

## 3. Entry & Exit Criteria

### 3.1 Entry Criteria

*Under what conditions does DQ testing start in this project? What needs to exist before you can begin (data availability, environment readiness, documentation)?*

[Your answer]

### 3.2 Exit Criteria

*Under what conditions is testing considered complete for a given scope (e.g., for Phase 1, or for a specific layer)? Include measurable acceptance thresholds where possible, not just "testing is finished."*

[Your answer]

### 3.3 Four Lines of Defense — Mapped to DQ_Delivery

*Map the four lines of defense to the actual DQ_Delivery pipeline. What gets checked at each line?*

| Line of Defense | What It Checks in DQ_Delivery |
|---|---|
| Pre-Screening | |
| 1st Line of Defense | |
| 2nd Line of Defense | |
| 3rd Line of Defense | |

---

## 4. DQ Best Practices for This Project

### 4.1 Profiling Metrics to Track

*Which metrics will you track over time, and why? (e.g., row counts per layer, null rates per critical column, job run times once pipelines run on a schedule)*

[Your answer]

### 4.2 SCD Mapping

*Which tables in DQ_Delivery are candidates for Slowly Changing Dimension tracking? Which SCD type applies, and why?*

[Your answer]

### 4.3 Data Contracts

*What should a Data Contract define before data is accepted into the staging layer? Sketch the shape of a contract for one source (e.g., crm.customers_staging) — fields, types, required/optional, allowed values.*

[Your answer]

---

## 5. Testing Types & Levels

*Which testing types apply to this project, and at what level? Map them to the DQ_Delivery pipeline. If a testing type does not apply to DQ_Delivery, put a dash (—) and briefly explain why.*

| Testing Type | Level | Applies Where in DQ_Delivery | Comment |
|---|---|---|---|
| Data Contract & Schema Validation | | | |
| Business Rules Validation | | | |
| Anomaly & Outlier Detection | | | |
| Data Migration Testing | | | |
| Idempotency Testing | | | |
| Volume Testing | | | |
| Data Masking & Governance | | | |
| Timeliness / SLA Monitoring | | | |
| Smoke Testing | | | |
| Regression Testing | | | |
| Reconciliation Testing| | |

---

## 6. Test Data & Environment (TDM Strategy)

### 6.1 PII Inventory

*List every field across the schema that qualifies as PII. Classify as Sensitive or Non-Sensitive.*

| Table | Field | PII Type |
|---|---|---|
| | | |

### 6.2 TDM Approach

*How will test data be handled for this project? Masking, synthetic generation, or both? Which fields need which approach?*

[Your answer]

### 6.3 Environment Notes

*Local Docker setup specifics relevant to testing — anything a future reader of this document needs to know to reproduce your test environment.*

[Your answer]

---

## 7. DQ Dimensions & Measurement Structure

*For each dimension, identify the most critical fields in DQ_Delivery, define how quality will be measured, and set an acceptable threshold.*

| Dimension | Table | Column | Formula | Threshold | Priority | Comments |
|---|---|---|---|---|---|---|
| Completeness | | | | | | |
| Uniqueness | | | | | | |
| Validity | | | | | | |
| Accuracy | | | | | | |
| Consistency | | | | | | |
| Timeliness | | | | | | |

---

## 8. Test Cases

*Minimum 15 test cases, each traceable to a business rule.*

| ID | Table | Column | DQ Dimension | Business Rule | Expected Result |  Severity |
|---|---|---|---|---|---|---|
| TC-001 | | | | | | |
| TC-002 | | | | | | |

*Add rows as test cases are designed. Each test case implemented in SQL or pytest should reference its ID (e.g., a comment `-- TC-014` in the SQL file).*

---

## Document History

| Date | Module | Change |
|---|---|---|
| | M01 | Initial draft — Section 1 |
