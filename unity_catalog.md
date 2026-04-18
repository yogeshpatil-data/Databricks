# Unity Catalog – Master Guide (Deep, Structured, Production + Interview Level)

---

# 1. Introduction

Unity Catalog (UC) is Databricks' **centralized data governance layer** that provides:

- Unified metadata management
- Fine-grained access control
- Secure data access across workspaces
- Audit, lineage, and governance

👉 It sits between:
- Users / Compute (Spark, SQL)
- Cloud Storage (S3 / ADLS / GCS)

---

# 2. Core Design Principle

Unity Catalog enforces **separation of concerns**:

| Layer | Responsibility |
|------|---------------|
| Compute | Spark clusters / SQL warehouses |
| Storage | S3 / ADLS / GCS |
| Governance | Unity Catalog |

---

# 3. Object Hierarchy (Very Important)

```
Metastore
   └── Catalog
         └── Schema (Database)
               └── Objects
                    ├── Tables
                    ├── Views
                    ├── Volumes
                    ├── Functions
```

---

# 4. Metastore (Deep Understanding)

## What it is
Top-level container for all UC objects.

## What it stores
- Table definitions
- Schema
- Object hierarchy
- Permissions
- Storage locations (paths)

## What it does NOT store
- ❌ Actual data

## Example
```
Metastore: company_metastore
```

---

# 5. Storage Model (Critical Section)

UC introduces **three key abstractions**:

---

## 5.1 Storage Credential

### Definition
Represents authentication to cloud storage.

### Example
```sql
CREATE STORAGE CREDENTIAL finance_cred
WITH IAM_ROLE = 'arn:aws:iam::123:role/finance-role';
```

### Key Points
- Required for accessing external data
- Enables secure access without exposing keys
- Used by UC internally

---

## 5.2 External Location

### Definition
Combination of:
- Storage path
- Storage credential

### Example
```sql
CREATE EXTERNAL LOCATION bronze_loc
URL 's3://company-bronze/'
WITH STORAGE CREDENTIAL finance_cred;
```

### Why needed
- Registers path inside UC
- Enables permission control
- Prevents direct uncontrolled access

---

## 5.3 Managed Location

### Definition
Default storage location for managed tables.

### Defined at:
- Metastore
- Catalog
- Schema

---

# 6. Managed Storage Hierarchy

Priority order:

```
Schema > Catalog > Metastore
```

### Example

```sql
CREATE CATALOG finance
MANAGED LOCATION 's3://finance-data/';
```

```sql
CREATE SCHEMA finance.gold
MANAGED LOCATION 's3://gold-layer/';
```

👉 Table will be stored in:
```
s3://gold-layer/table_name/
```

---

# 7. Managed Tables

## Definition
Tables where UC controls:
- Storage location
- Lifecycle

## Example
```sql
CREATE TABLE finance.gold.sales (
  id INT,
  amount DOUBLE
);
```

## Storage Path Resolution
```
Schema → Catalog → Metastore
```

## Behavior
| Action | Result |
|------|--------|
| DROP TABLE | Deletes data + metadata |

---

# 8. External Tables

## Definition
Tables where user defines location.

## Example
```sql
CREATE TABLE finance.bronze.raw_data
LOCATION 's3://company-bronze/raw/';
```

## Behavior
| Action | Result |
|------|--------|
| DROP TABLE | Deletes metadata only |

---

# 9. Credential Flow (Very Important)

## Managed Tables
```
UC → Metastore IAM Role → S3
```

## External Tables
```
UC → Storage Credential → S3
```

---

# 10. Execution Flow (End-to-End)

User runs query:

```sql
SELECT * FROM finance.gold.sales;
```

### Steps:
1. UC checks permissions
2. Resolves table location
3. Resolves credential
4. Spark reads data from storage

---

# 11. Permission Model

## Privileges
- SELECT
- INSERT
- MODIFY
- USAGE
- OWNERSHIP

## Example
```sql
GRANT SELECT ON TABLE finance.gold.sales TO analyst_role;
```

---

## Inheritance

```
Catalog → Schema → Table
```

Grant at catalog applies to all schemas/tables.

---

# 12. Volumes (Important)

Used for non-tabular data.

### Example
```sql
CREATE VOLUME finance.bronze.files;
```

Access:
```
/Volumes/finance/bronze/files/
```

---

# 13. Real Production Architecture

## Recommended Layout

```
s3://company-data/
   ├── bronze/
   ├── silver/
   ├── gold/
```

---

## Catalog Design

```
dev_catalog
prod_catalog
finance_catalog
```

---

# 14. Constraints & Rules

- Managed tables cannot define LOCATION
- External locations must be registered
- IAM must allow access
- No overlapping paths allowed

---

# 15. Common Mistakes

- Using DBFS with UC
- Not setting IAM correctly
- Mixing managed and external paths
- Poor catalog design

---

# 16. Comparison with Hive Metastore

| Feature | Hive Metastore | Unity Catalog |
|--------|---------------|---------------|
| Governance | Weak | Strong |
| Credential | Cluster IAM | UC credentials |
| Security | Compute-level | Data-level |

---

# 17. Advanced Concepts

## Credential Vending
UC generates temporary credentials to access storage.

## Isolation
Different catalogs for different domains.

---

# 18. Final Mental Model

```
User → UC → Credential → Storage → Data
```

---

# 19. Interview Ready Statements

- “Metastore stores metadata, not data”
- “UC enforces access before compute reads data”
- “Managed tables use implicit credentials”
- “External tables use explicit credentials”

---

# 20. Summary

Unity Catalog provides:
- Central governance
- Secure access
- Scalable architecture
- Fine-grained control

---

END OF DOCUMENT
