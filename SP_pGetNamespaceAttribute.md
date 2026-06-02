# pGetNamespaceAttribute

---

## Metadata

| Server | Database | Schema | Procedure |
|--------|----------|--------|-----------|
| BISQL | Speech_Analytics | dbo | pGetNamespaceAttribute |

---

## Description

This stored procedure is designed to retrieve a specific attribute value associated with a given namespace and parameter combination. When executed, it accepts two input values that identify the namespace and the parameter of interest. The procedure then queries a designated table, selecting rows that correspond to the supplied identifiers and returning the associated attribute value. The operation is performed with the NOCOUNT setting enabled to suppress the message that indicates the number of rows affected, which helps keep the output clean. After the procedure definition, a series of permission statements grant the ability to view the definition of this routine to several domain accounts, allowing those users to see the code without being able to modify it. The procedure does not modify any data; it solely provides a lookup mechanism for configuration settings stored in the database. By encapsulating the lookup logic, it promotes reuse across applications and ensures consistent retrieval of attribute values. The granted view definition permissions support auditing and troubleshooting while preserving the integrity of the code. Such a routine is commonly invoked by application layers seeking configuration details, enabling centralized management of settings without hardcoding values.

---

## Parameters

| Parameter | Data Type | Direction |
|-----------|-----------|-----------|
| @parameter | VARCHAR | INPUT |

---

## Declared Variables

_No declared variables._

---

## Data Lineage

```mermaid
flowchart LR
    PROC["pGetNamespaceAttribute"]
    SRC1[("dbo.cm_connattr")] --> PROC
```

---

## Read Tables

| Table |
|-------|
| dbo.cm_connattr |

---

## Write Tables

_No write tables._

---

## Called Procedures

_No external procedures called._

---

## Point of Contact

analytics@radiusgs.com
