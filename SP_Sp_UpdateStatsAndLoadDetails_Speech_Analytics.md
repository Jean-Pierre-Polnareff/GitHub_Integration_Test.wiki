# Sp_UpdateStatsAndLoadDetails_Speech_Analytics

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Speech_Analytics | dbo | Sp_UpdateStatsAndLoadDetails_Speech_Analytics |

---

## Description

The procedure begins by ensuring that row‑count messages are suppressed, allowing the subsequent statements to run without extra output. It then populates a tracking table with current metadata about each table in the database. For every table it captures the database name, the table name, the most recent date any of its statistics were refreshed, and an estimate of the table’s size in megabytes derived from the allocation units associated with its partitions. This information is gathered by joining the table catalog views with statistics properties and partition/allocation details, then aggregating per table to obtain the latest update timestamp and total size.

After the insert, the procedure prepares a dynamic SQL block aimed at refreshing statistics for a specific database identified by name. It scans the list of databases, isolates the target one, and builds a command that changes the database context and executes the built‑in routine that updates statistics for all user tables within that database. The assembled command is then executed, causing the statistics for every table in the designated database to be refreshed, which helps the query optimizer make better‑informed execution plan choices. The overall purpose of the procedure is to log current statistics and table sizes, then to ensure that statistics for the specified database are up to date.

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
    PROC["Sp_UpdateStatsAndLoadDetails_Speech_Analytics"]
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
