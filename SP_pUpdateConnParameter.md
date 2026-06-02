# pUpdateConnParameter

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Speech_Analytics | dbo | pUpdateConnParameter |

---

## Description

The stored procedure manages a simple key‑value store within a specific table. When invoked, it first determines whether a record already exists for the supplied key. If such a record is found, the procedure updates the associated value column with the new information provided. If no matching record is present, it inserts a new row, storing the supplied key together with its corresponding value. This upsert behavior ensures that the table always reflects the most recent value for each key, creating entries as needed and modifying them when they already exist. The operation is performed with a locking hint that allows concurrent reads without blocking, and the procedure concludes by setting the row count option to suppress extra messages. Permissions to view the definition of this routine have been granted to several domain accounts, allowing them to inspect its implementation while keeping the underlying data manipulation logic encapsulated within the database. This pattern provides a reliable way to maintain configuration or connection‑attribute data where each entry is uniquely identified by a descriptor and may be added or changed over time.

---

## Parameters

| Parameter | Data Type | Direction |
|-----------|-----------|-----------|
| @value | VARCHAR | INPUT |

---

## Declared Variables

_No declared variables._

---

## Data Lineage

```mermaid
flowchart LR
    PROC["pUpdateConnParameter"]
    PROC --> TGT1[("Speech_Analytics.dbo.cm_connattr")]
```

---

## Read Tables

_No read tables._

---

## Write Tables

| Table | Operation |
|-------|-----------|
| Speech_Analytics.dbo.cm_connattr | INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
