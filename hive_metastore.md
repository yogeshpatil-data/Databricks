# Hive Metastore (HMS) – Complete Concept Guide

## 1. Introduction
Hive Metastore (HMS) is a central metadata repository used by Spark, Hive, and Databricks (without Unity Catalog).

It stores **metadata only**, NOT actual data.

---

## 2. Core Concepts

### Metadata vs Data

| Component | Stored Where |
|----------|-------------|
| Metadata | Hive Metastore (RDBMS) |
| Data | S3 (AWS) / ADLS / GCS |

---

## 3. Table Types

### Managed Table
- No LOCATION specified
- Stored in DBFS root
- Path:
  dbfs:/user/hive/warehouse/

Behavior:
- DROP TABLE → deletes data + metadata

---

### External Table
- LOCATION specified
- Stored in user-defined S3 path

Behavior:
- DROP TABLE → deletes only metadata

---

## 4. Storage Layer

### DBFS (Databricks File System)

- Virtual abstraction layer
- Maps to S3 internally

Example:
dbfs:/user/hive/warehouse/ → s3://workspace-root-bucket/user/hive/warehouse/

---

## 5. Hive Metastore Internals

HMS is backed by an RDBMS (MySQL/Postgres)

Key Tables:
- DBS → databases
- TBLS → tables
- SDS → storage descriptors
- COLUMNS_V2 → schema

---

## 6. Query Flow

1. User runs query
2. Spark queries HMS for metadata
3. Gets location (S3/DBFS path)
4. Reads data from S3
5. Executes computation

---

## 7. Access Control

- Controlled via IAM Role attached to cluster
- HMS does NOT enforce permissions

Problem:
- No fine-grained access control

---

## 8. Limitations of HMS

- No data-level security
- No centralized governance
- Tight coupling with compute
- No audit or lineage tracking

---

## 9. Best Practices

- Avoid DBFS for production data
- Use external S3 locations
- Separate raw, bronze, silver, gold layers

---

## 10. Summary

- HMS = metadata store
- Data = stored in S3
- DBFS = abstraction layer
- Access = IAM role based

---

## 11. Why Move to Unity Catalog?

Because HMS lacks:
- Security
- Governance
- Fine-grained access control

Unity Catalog solves these problems.

