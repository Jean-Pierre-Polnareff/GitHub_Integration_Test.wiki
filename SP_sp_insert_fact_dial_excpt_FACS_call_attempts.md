# sp_insert_fact_dial_excpt_FACS_call_attempts

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_insert_fact_dial_excpt_FACS_call_attempts |

---

## Description

The stored procedure `sp_insert_fact_dial_excpt_FACS_call_attempts` processes call attempt data from the FACS portal to populate a fact table tracking dialer exceptions. It begins by removing existing records from `fact_dial_expt_call_attempts` for the last 31 days (based on the input `@StartDateTime` or current date) for specific exception IDs (1,3,5,6,7,8,29) and source system 4 (FACS). 

Next, it constructs a temporary dataset (`#calls`) by aggregating call history from `DW_MSTR_DM.dbo.CALL_HISTORY_FACT` over the same 31-day window. This involves joining customer and client stream data, filtering for outgoing calls ('NGLV' data source), and excluding invalid customer IDs. The data is further restricted to records where the customer state (derived from customer state, area code, or ZIP code mappings) matches MA, WA, NY, WV, OR (with OR limited to 'C POE PHONE' calls), or DC. The aggregation groups by client ID, call date (truncated to day), and several flag columns indicating: state-specific attributes (MA, OR, WA, NY, WV, DC), phone type categories (home, POE, other), and right-party contact status. It also includes the client parent value and counts the aggregated records.

Finally, the procedure generates exception-specific records (`#exceptions`) by applying predefined rules to the aggregated data. Each rule corresponds to a specific dialer exception (e.g., MA home phone limits, WA weekly caps, NY contact limits) and outputs rows containing the exception ID, client details, source system, call date, client parent, and the count of matching records. These exception records are then inserted into `fact_dial_expt_call_attempts`, updating the fact table with the latest exception-based call attempt counts for the FACS source system over the specified period. The procedure ensures the fact table reflects current exception compliance by first purging outdated data and then repopulating it with freshly calculated aggregates.

---

## Parameters

_No parameters._

---

## Declared Variables

_No declared variables._

---

## Data Lineage

```mermaid
flowchart LR
    PROC["sp_insert_fact_dial_excpt_FACS_call_attempts"]
    SRC1[("DW_MSTR_DM.dbo.CALL_HISTORY_FACT")] --> PROC
    SRC2[("DW_MSTR_DM.dbo.LU_CUSTOMER")] --> PROC
    SRC3[("DW_MSTR_DM.dbo.TblClientStreams")] --> PROC
    PROC --> TGT1[("client_analytics.dbo.fact_dial_expt_call_attempts")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.fact_dial_expt_call_attempts")]
```

---

## Read Tables

| Table |
|-------|
| DW_MSTR_DM.dbo.CALL_HISTORY_FACT |
| DW_MSTR_DM.dbo.LU_CUSTOMER |
| DW_MSTR_DM.dbo.TblClientStreams |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| client_analytics.dbo.fact_dial_expt_call_attempts | INSERT |
| CLIENT_ANALYTICS.dbo.fact_dial_expt_call_attempts | DELETE |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
