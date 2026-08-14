# Sp_UpdateStatsAndLoadDetails_CLIENT_ANALYTICS

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | Sp_UpdateStatsAndLoadDetails_CLIENT_ANALYTICS |

---

## Description

The stored procedure begins by turning off the row count message. It then gathers statistics information for every table in the current database. For each table it determines the most recent date any of its statistics were updated and calculates the table size in megabytes by summing the allocated pages. These three pieces of information, together with the database name, are inserted into a logging table that tracks when statistics were last refreshed and how large each table is.

After the logging step, the procedure constructs a dynamic SQL block that targets a specific database named CLIENT_ANALYTICS. Inside that block it declares a cursor that iterates over every table‑statistics pair in the target database. For each pair it executes an UPDATE STATISTICS command with the FULLSCAN option, ensuring that statistics are rebuilt using a full scan of the underlying data. The cursor is then closed and deallocated. Finally the dynamically built SQL is executed with sp_executesql, causing all statistics in the CLIENT_ANALYTICS database to be refreshed in a single run.

---

## Parameters

_No parameters._

---

## Declared Variables

| Variable | Data Type |
|----------|-----------|
| @SQL | NVARCHAR(MAX) |

---

## Data Lineage

```mermaid
flowchart LR
    PROC["Sp_UpdateStatsAndLoadDetails_CLIENT_ANALYTICS"]
    SRC1[("sys.allocation_units")] --> PROC
    SRC2[("sys.databases")] --> PROC
    SRC3[("sys.partitions")] --> PROC
    SRC4[("sys.stats")] --> PROC
    SRC5[("sys.tables")] --> PROC
    PROC --> TGT1[("DW_RETENTION.dbo.DB_Table_Stats")]
```

---

## Read Tables

| Table |
|-------|
| sys.allocation_units |
| sys.databases |
| sys.partitions |
| sys.stats |
| sys.tables |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| DW_RETENTION.dbo.DB_Table_Stats | INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
