# Sp_UpdateStatsAndLoadDetails_Speech_Analytics

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Speech_Analytics | dbo | Sp_UpdateStatsAndLoadDetails_Speech_Analytics |

---

## Description

This stored procedure performs two main tasks related to database maintenance. First, it gathers current statistics about each table in the database and records that information in a dedicated logging table. It determines the most recent time any statistics object associated with a table was updated and calculates the approximate size of each table by summing the allocated pages across its partitions and converting that value to megabytes. The database name, table name, the latest statistics update date, and the computed table size are then inserted into the target table for historical tracking. 

Second, the procedure builds and executes a dynamic command that updates statistics for all tables within a specific database. It constructs a statement that switches context to the named database and invokes the built‑in routine responsible for refreshing statistics on all user‑defined tables. After assembling the command for the desired database, it runs it using the system procedure that executes Transact‑SQL strings. Overall, the procedure automates the collection of table statistics metadata and ensures those statistics are kept up to date for the designated database, supporting query optimizer effectiveness and providing a record of maintenance activities.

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
