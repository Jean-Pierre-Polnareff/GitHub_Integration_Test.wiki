# sp_INS_RPT_Web_Waterfall_New_Monthly_Table_Pivot

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Client_Analytics | dbo | sp_INS_RPT_Web_Waterfall_New_Monthly_Table_Pivot |

---

## Description

The procedure begins by establishing a date window, defaulting to the past sixty days if none is supplied, and then removes any existing records in the target table that fall within this window. It pulls the relevant source data for the same period into a temporary staging table. From this staging set, a pivot operation transforms a series of campaign‑specific flag columns into individual binary indicators, creating a wide‑format table where each flag denotes the presence of a particular interaction type for a given session.

Next, the procedure applies a correction step that propagates the maximum flag value across all rows sharing the same session identifier, ensuring that any session‑level attributes that may have been lost after midnight are consistently reflected. Using these corrected flags, several derived columns—Channel, Payment Method, User, and PIN Method—are calculated via conditional logic that selects the first non‑generic indicator found.

A further refinement identifies sessions where the PIN Method appears generic but a payment occurred within an hour of a preceding session for the same customer; for those cases, the Channel and PIN Method values are replaced with the values from the prior session. Finally, the cleaned, enriched rows are inserted into the destination reporting table, preserving all original metrics alongside the newly computed categorical fields. The overall effect is to refresh the reporting pivot with accurate, session‑level attributions for the specified time frame.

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
    PROC["sp_INS_RPT_Web_Waterfall_New_Monthly_Table_Pivot"]
    SRC1[("CLIENT_ANALYTICS.dbo.RPT_Web_Waterfall_New_Monthly_Table")] --> PROC
    PROC --> TGT1[("CLIENT_ANALYTICS.dbo.RPT_Web_Waterfall_New_Monthly_Table_Pivot-----------------------------------------------------")]
    PROC --> TGT2[("CLIENT_ANALYTICS.dbo.RPT_Web_Waterfall_New_Monthly_Table_Pivot")]
```

---

## Read Tables

| Table |
|-------|
| CLIENT_ANALYTICS.dbo.RPT_Web_Waterfall_New_Monthly_Table |

---

## Write Tables

| Table | Operation |
|-------|-----------|
| CLIENT_ANALYTICS.dbo.RPT_Web_Waterfall_New_Monthly_Table_Pivot----------------------------------------------------- | INSERT |
| CLIENT_ANALYTICS.dbo.RPT_Web_Waterfall_New_Monthly_Table_Pivot | DELETE, INSERT |

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
