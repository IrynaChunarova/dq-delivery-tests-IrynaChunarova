# DQ Strategy Document — DQ_Delivery

**Author:** Iryna Chunarova
**Project:** DQ_Delivery
**Last updated:** 28.12.2026
**Status:** Draft — In Progress

> This document is built incrementally throughout Course 1. Each module adds to a specific section.
> Do not delete the guiding questions — answer them inline, then remove the guidance text in italics once filled in.
> Mentor reviews this document in full at the Phase 1 → Phase 2 checkpoint (end of Block II).

---

## 1. Purpose & Scope

### 1.1 Business Goal

*What is DQ_Delivery and what business problem does the data platform solve? Who uses the Operations Dashboard and what decisions does it support?*

DQ_Delivery is a project that collects RutaRápida's operational data and displays it on the company dashboard, ensuring that the data is up to date, complete, clean and continuous.

RutaRápida operates in five regions of Spain and is growing actively. As order volume and regional coverage grew, leadership could no longer rely on ad-hoc spreadsheets and system-by-system checks to understand how the business performs. A strategy that works well in one region may fail in another, so without a single trusted view it is hard to see where problems and growth opportunities are. The platform solves this with a dashboard of three sections:

- Delivery. Shows how many orders the company receives, how many are delivered and how many are cancelled, how many arrive on time, how long delivery takes on average, how busy operations are and how orders are spread across regions. This shows whether service quality is good and where delivery problems are concentrated.
- Revenue. Shows total revenue and how it changes, the average value of an order, money lost to cancelled orders, the share of refunds and the weekly and monthly revenue trend. This shows how much revenue the company actually keeps after cancellations and refunds.
- Resource. Shows how many couriers are active, how many orders each courier handles on average, the share of orders with no courier assigned, the number of orders per courier in each region and the workload on each day of the week. This shows whether courier teams are balanced across regions and demand peaks.

The dashboard is used mainly by two leadership roles:

- Operations Lead is responsible for the courier network, delivery SLAs and regional demand. They are the main user of the Delivery and Resource sections.
- Finance Lead is responsible for revenue recognition, refunds and the economics of cancelled orders. They are the main user of the Revenue section.

Together, these insights help the company plan courier capacity by region and day of the week, and increase potential profit by identifying problem areas and growth opportunities.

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
 - Operations Lead
 - Finance Lead

Data Quality Engineer (DQE)
Responsible for:
 - writing and executing the test cases required to meet the acceptance criteria;
 - raising issues in a timely manner for prioritization;
 - maintaining the quarantine policy.

Not responsible for:
 - defining the business rules that govern the dashboards; the DQE is only responsible for flagging metric definition mismatches to the Data Owner;
 - actually defining the quarantine policy
 - developing and maintaining dashboard UI, API and analytics materialized views
 - fixing and implementing data pipelines.

### 1.4 Definition of "Done"

*What does "this project's data quality work is done" mean? Be specific — not "all bugs fixed," but a real, testable definition for a DQE engagement.*

Definition of Done: Data Quality Engagement

The data quality work is Done when all of the following are true:

Delivery Performance

- The DQE has run the test cases for all Delivery metrics, charts and region filters, and every discrepancy is either resolved or recorded as a known bug.
- The on-time delivery rate recalculated from the order status event log broadly agrees with the dashboard.
- The number of cancelled orders matches the order management system, with no silent losses caused by failed table joins.
- Every indicator shows a comparison with the previous period (or an explicit empty value if there was no previous period).
- The Analytics Engineer has confirmed that the calculation logic matches what the tests verified.
- The Operations Lead has signed off that the section can be used for staffing and SLA decisions.

Resource Load

- The DQE has run the test cases for all Resource metrics, charts and region filters, and every discrepancy is either resolved or recorded as a known bug.
- The share of unassigned orders matches a direct count of orders without a courier.
- The average number of orders per courier does not jump from week to week without an explanation in order volume.
- The region with the highest courier workload matches the result of an independent query.
- The Analytics Engineer has confirmed that the calculation logic matches what the tests verified.
- The Operations Lead has signed off that the section can be used to rebalance couriers.

Revenue

- The DQE has run the test cases for all Revenue metrics, charts and the region filter behaviour, and every discrepancy is either resolved or recorded as a known bug.
- Total revenue matches the completed payments export from the payment system for the same dates.
- The refund rate matches the finance team's own reconciliation.
- Duplicate payments in the source are either removed or openly documented, so revenue is never silently counted twice.
- The previous period in the weekly and monthly revenue trend matches the totals of the actual preceding calendar period, not a simple date shift.
- The Analytics Engineer has confirmed that the calculation logic matches what the tests verified.
- The Finance Lead has signed off that the section can be used for management reporting.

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
