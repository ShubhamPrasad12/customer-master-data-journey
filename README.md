# Customer Master Data Journey — End-to-End Governance View

**Author:** Shubham Prasad
**GitHub:** github.com/ShubhamPrasad12
**Domain:** MDM | Data Governance | Data Architecture | Data Lineage | Business Glossary

## Project Overview

A conceptual enterprise-scale Customer Master Data governance architecture demonstrating how customer data flows from two source systems through Bronze, Silver, Gold, and MDM layers to create a single trusted Golden Customer Record — with governance controls applied at every layer.

## Architecture Layers

**Source Systems**
CRM System and Web Application — customer data created at source with PII identification, consent management, and source system inventory.

**Bronze Layer — Raw and Immutable**
Data stored exactly as received. No transformation. Source-wise segregation. Lineage initiated. PII classified in catalog. Immutable — if downstream processing fails, reprocess from Bronze.

**Silver Layer — Standardised and DQ Checked**
ETL standardisation applied — name casing, email lowercasing, date format normalisation to ISO 8601, country code expansion. DQ checks for completeness, validity, consistency, and duplicates executed before MDM.

**MDM Layer — Match Merge and Golden Record**
Deterministic matching on exact email across sources. Probabilistic matching using Match Confidence Score on name and partial identifiers. Survivorship rules applied. Steward review for uncertain matches. Golden Customer Record created with enterprise ID.

**Gold Layer — Trusted and Certified**
Single source of truth. RBAC-controlled access. Business consumption — analytics, CRM, marketing, compliance reporting. Full source lineage preserved.

## MDM Matching Strategy

Deterministic Matching — exact email match across CRM and Web. High confidence. No ambiguity.
Probabilistic Matching — Match Confidence Score on name and partial identifiers. Score above threshold — auto merge. Score below threshold — reject. Middle range — steward review.

## Survivorship Rules

Most recent Updated_Date wins for contact fields.
CRM source priority over Web for business classification fields.
Non-null value always wins over NULL regardless of source priority.
Steward override capability for ambiguous decisions.

## Golden Customer Record

Consolidates multi-source records into a single authoritative customer identity with unique enterprise ID — GC_1001, GC_1002 etc. Full source lineage preserved showing which Bronze records contributed to each Golden Record.

## Governance Infrastructure

**Data Lineage**
End-to-end traceability from source ingestion through Bronze, Silver, MDM, to Gold. Any Gold record traceable back to its exact Bronze origin and transformation history.

**Metadata Catalog**
Technical metadata — dataset names, data types, source system, record count, load timestamp.
Business metadata — data owner, data steward, sensitivity classification, certification status, usage, refresh frequency.

**Business Glossary**
Customer — Individual registered on the digital platform
Golden Customer Record — Single trusted profile after MDM match merge and survivorship
Active Customer — Customer with valid email and recent interaction
Customer Email — Primary identifier for unique identification and communication
PII — Personally Identifiable Information
Match Confidence Score — Probability score that two records represent the same customer

**Governance Operating Model**
Data Owner — Accountable for data asset. Sets governance policy. Approves CDEs and glossary terms.
Data Steward — Operational governance. Reviews MDM uncertain matches. Approves Golden Records. Monitors KPIs.
Data Custodian — Technical implementation. Manages pipelines. Maintains MDM platform.
Business Consumer — Uses certified Gold data. Raises quality concerns. Does not modify data directly.

## Governance KPIs

Silver Layer — Completeness %, Duplicate Rate %, Validity %
MDM Layer — Match Confidence Score, Duplicate Resolution Rate %
Gold Layer — Golden Record Completeness %, Certification Status
Governance Oversight — Data Quality Trend, SLA Breaches, Steward Actions

## Industry Tools Reference

Collibra — Data governance and catalog platform for stewardship and business glossary
Alation — Data catalog and intelligence platform for data discovery
Informatica MDM — Enterprise MDM platform for match merge and Golden Record creation
Reltio — Cloud-native MDM platform for real-time entity resolution
Informatica Data Quality — Enterprise DQ profiling and validation platform

Note — These tools are referenced for industry context. Hands-on implementation in this project uses SQL concepts and architecture design. For hands-on SQL and Power BI implementation see Project 1.

## How This Complements Project 1

Project 1 — Enterprise Customer Data Governance and Validation Framework — demonstrates hands-on SQL implementation with DQ rules, governed tables, and Power BI dashboard.

Project 2 — This project — demonstrates enterprise architecture thinking with Bronze Silver Gold MDM layers, Golden Record, lineage, catalog, and governance operating model.

Together they show both hands-on execution capability and big-picture architectural understanding — which is what a Data Governance Analyst role requires.
