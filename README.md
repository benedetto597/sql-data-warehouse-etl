# SQL Data Warehouse & ETL

![SQL Server](https://img.shields.io/badge/SQL%20Server-T--SQL%20%7C%20SSIS-CC2927)
![Oracle](https://img.shields.io/badge/Oracle-PL%2FSQL%20%7C%20SQL*Loader-F80000)
![Pentaho](https://img.shields.io/badge/ETL-Pentaho%20PDI%20%28Kettle%29-005DA6)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Three end-to-end relational-to-dimensional data warehouse builds (**star** and **snowflake** schemas) paired with **Pentaho PDI (Kettle)** and **SSIS** ETL pipelines, plus an **Oracle PL/SQL** module covering transactional packages, audit triggers, `DBMS_SCHEDULER` jobs, and `SQL*Loader` bulk ingestion.

> University coursework — UNAH IS-601 Databases II (Universidad Nacional Autónoma de Honduras, 2021). Code comments and some database object names are in Spanish; sample rows use fictional data (the maintenance OLTP reuses names from Oracle's HR sample schema).

## Overview

This repository collects practical data warehousing and database programming projects built across **Microsoft SQL Server** and **Oracle Database**. Each warehouse project follows the same five-step BI workflow:

1. **Define business questions and metrics** — identify the KPIs needed by analysts (e.g., preventive vs. corrective maintenance hours and spend, monthly payment volume, quarterly sales by employee).
2. **Design the dimensional model** — choose a star schema (denormalized dimensions) or snowflake schema (normalized geography hierarchy) around a central fact table.
3. **Map OLTP sources to DW targets** — write explicit extraction and transformation queries (`source_queries.sql`) deriving time hierarchies, concatenated attributes, and fact aggregations.
4. **Orchestrate full-reload ETL** — clear facts before dimensions to satisfy foreign keys, load all dimensions first, then populate the fact table.
5. **Deliver analytical reports** — answer the business questions with drill-down and drill-up reports over the loaded warehouse.

## Features

| Folder | Source → target | Model / scope | ETL / engine | What it demonstrates |
|---|---|---|---|---|
| [`maintenance-dw/`](maintenance-dw) | Equipment-maintenance OLTP → DW (SQL Server **and** Oracle DDL) | Star schema: `FactMaintenances` + 7 dimensions (`Time`, `Materials`, `Equipments`, `Employees`, `Maintenances`, `Orders`, `OrderItems`) | Pentaho Data Integration (Kettle): master job, dimension sub-job, 8 `.ktr` transformations | Dual-RDBMS OLTP & DW schemas, modular Kettle jobs/transformations, and 10 business reports with drill-down/drill-up in [`maintenance-dw/docs/reports/`](maintenance-dw/docs/reports) |
| [`payments-dw/`](payments-dw) | `PAGOS` OLTP → `DW_PAGOS` (SQL Server) | Snowflake schema: `HECHOS_PAGOS` + 8 dimensions including `DIRECCION` → `CIUDAD` → `DEPARTAMENTO` | SQL Server Integration Services (SSIS) | Normalized geography hierarchy, window-function metrics (`COUNT/SUM OVER PARTITION BY`), [`snowflake-model.png`](payments-dw/docs/snowflake-model.png), and [`source_queries.sql`](payments-dw/etl/source_queries.sql) |
| [`northwind-etl/`](northwind-etl) | Microsoft `NORTHWND` → `DW_NORTHWIND` (SQL Server) | Star schema: orders fact with time, product, employee, and shipper dimensions | SSIS | Sales revenue calculation (`Quantity * UnitPrice * (1 - Discount)`), [`source_queries.sql`](northwind-etl/source_queries.sql), and quarterly sales-by-employee report |
| [`plsql/`](plsql) | Oracle XE (HR, APEX `DEMO_*`, and livestock-diet schemas) | Procedural database logic & batch ingestion | Oracle PL/SQL, `DBMS_SCHEDULER`, `SQL*Loader` | Transactional packages (`COMMIT`/`ROLLBACK` & `SYS_REFCURSOR`), `PRAGMA AUTONOMOUS_TRANSACTION` audit triggers, sequences, bulk collect/associative arrays, scheduled jobs, and `.ctl` CSV loaders |

Concrete capabilities implemented in the codebase:

- **Dual-platform DDL (`maintenance-dw`)**: matching OLTP and star-schema DW definitions for both SQL Server (`[dbo].*`) and Oracle (`*_PROYECT`, `DM_*`, `FACTS_MAINTENANCES`), seeded with sample data.
- **Staged Kettle orchestration**: `ETL_Maintenance.kjb` runs `Limpiar_Hechos` → `Limpiar_Dimensiones` → `Llenar_Dimensiones.kjb` (7 dimension `.ktr` pipelines including field concatenation and type conversion) → `Llenar_Hechos.ktr`, aborting on any failure.
- **SSIS control & data flows**: `PaymentsETL` and `NorthwindETL` packages separate target-table cleanup (`Execute SQL`) from dimension and fact loads (`Data Flow`) using precedence constraints.
- **Oracle programmability & batch automation**: `INF_EMPRESA_TAREA_N3` and `PK_INF_VENTA_TAREA_N3` packages with error-handling wrappers, `AFTER`/`BEFORE` row-level audit triggers logging to `REGISTRO_LOG`, daily/monthly `DBMS_SCHEDULER` jobs, and `SQL*Loader` control files for CSV ingestion.

## Architecture

### End-to-end ETL data flow

All pipelines follow a full-refresh pattern (or bulk CSV append for `SQL*Loader`), extracting from operational schemas or flat files, staging transformations in SQL/ETL steps, and loading target schemas in referential order.

```mermaid
flowchart LR
    subgraph SRC["Operational Sources"]
        S1[("Equipment Maintenance OLTP<br/>SQL Server / Oracle")]
        S2[("PAGOS &amp; NORTHWND<br/>SQL Server OLTP")]
        S3[/"Livestock CSV Drops<br/>animals &amp; animal-diet"/]
    end

    subgraph STG["Extract, Clear &amp; Transform"]
        T1["Clear Target Tables<br/>Facts first, then dimensions"]
        T2["SQL Mappings &amp; Staging<br/>Date hierarchy, concat, casts,<br/>window &amp; aggregate metrics"]
        T3["Control Files (.ctl)<br/>Header skip, delimiter &amp; date parsing"]
    end

    subgraph ETL["ETL &amp; Ingestion Engines"]
        E1["Pentaho PDI (Kettle)<br/>ETL_Maintenance.kjb"]
        E2["SQL Server Integration Services<br/>PaymentsETL &amp; NorthwindETL"]
        E3["Oracle SQL*Loader<br/>&amp; DBMS_SCHEDULER"]
    end

    subgraph TGT["Target Warehouses &amp; Schemas"]
        D1[("Maintenance DW<br/>Star Schema")]
        D2[("DW_PAGOS &amp; DW_NORTHWIND<br/>Snowflake &amp; Star Schemas")]
        D3[("Oracle XE Tables<br/>ANIMALES, ANIMALXDIETA,<br/>ANIMALDIETAOBSOLETA")]
    end

    S1 --> T1 --> E1 --> D1
    S1 --> T2 --> E1
    S2 --> T1 --> E2 --> D2
    S2 --> T2 --> E2
    S3 --> T3 --> E3 --> D3
    D1 --> R1["10 Business Reports<br/>Drill-down &amp; Drill-up PDFs"]
    D2 --> R2["Sales by Quarter &amp; Employee<br/>Analytical Report PDF"]
```

### Maintenance DW star schema (`maintenance-dw`)

Derived directly from [`maintenance-dw/dw/sqlserver/dw_maintenance.sql`](maintenance-dw/dw/sqlserver/dw_maintenance.sql) (the Oracle counterpart in [`maintenance-dw/dw/oracle/dw_maintenance.sql`](maintenance-dw/dw/oracle/dw_maintenance.sql) defines the same model using `FACTS_MAINTENANCES` and `DM_*` table names).

```mermaid
erDiagram
    FactMaintenances {
        int FactMaintenanceID PK
        date TimeID FK
        int MaterialID FK
        int EquipmentID FK
        int EmployeeID FK
        int MaintenanceID FK
        int OrderID FK
        int OrderItemID FK
        float TotalAmountLemp
        float TotalAmountDoll
        float TotalHoursPrev
        float TotalHoursCorr
        int TotalPrev
        int TotalCorr
        int TotalMaterials
        int TotalEquipmentPrev
        int TotalEquipmentCorr
        float TotalSalary
    }
    Time {
        date TimeID PK
        int Year
        int Month
        int Week
        int Trimester
        varchar DayOfWeek
    }
    Materials {
        int MaterialID PK
        int MaterialCod
    }
    Equipments {
        int EquipmentID PK
        char EquipmentCod
        varchar Name
    }
    Employees {
        int EmployeeID PK
        nvarchar WholeName
        float Salary
    }
    Maintenances {
        int MaintenanceID PK
        varchar MaintenanceType
        float WorkedHours
    }
    Orders {
        int OrderID PK
        char OrderCod
        varchar TransactionType
        date AccountDate
    }
    OrderItems {
        int OrderItemID PK
        float AmountLemp
        float AmountDoll
        int AmountAdd
    }

    Time ||--o{ FactMaintenances : "TimeID"
    Materials ||--o{ FactMaintenances : "MaterialID"
    Equipments ||--o{ FactMaintenances : "EquipmentID"
    Employees ||--o{ FactMaintenances : "EmployeeID"
    Maintenances ||--o{ FactMaintenances : "MaintenanceID"
    Orders ||--o{ FactMaintenances : "OrderID"
    OrderItems ||--o{ FactMaintenances : "OrderItemID"
```

### Payments DW snowflake schema (`payments-dw`)

In [`payments-dw/dw/dw_payments.sql`](payments-dw/dw/dw_payments.sql), `HECHOS_PAGOS` links to `PAGO`, `TIEMPO`, `CLIENTE`, and `EMPLEADO`; both `CLIENTE` and `EMPLEADO` branch out through `TIENDA` → `DIRECCION` → `CIUDAD` → `DEPARTAMENTO`:

![Payments DW snowflake model](payments-dw/docs/snowflake-model.png)

## Tech stack

| Layer | Technology |
|---|---|
| Relational / DW Engines | Microsoft SQL Server (T-SQL), Oracle Database XE (PL/SQL) |
| ETL & Orchestration | Pentaho Data Integration (Kettle `.kjb` / `.ktr`), SQL Server Integration Services (SSIS `.dtsx` / `.dtproj`) |
| Bulk Loading & Scheduling | Oracle `SQL*Loader` (`.ctl`), Oracle `DBMS_SCHEDULER` |
| Development Tools | SQL Server Management Studio (SSMS), Visual Studio (SSIS Projects), Pentaho Spoon, Oracle SQL Developer |
| Documentation & Reports | PDF analytical reports (drill-down / drill-up) and ER/dimensional diagrams |

## Getting started

This is a multi-tool coursework repository rather than a single-command application. You only need the tools matching the module you want to run.

### Prerequisites

- **For `maintenance-dw` (SQL Server + Pentaho)**: SQL Server + SSMS, Pentaho Data Integration (Spoon) with a SQL Server JDBC driver. *(Oracle DDL scripts can be run independently in Oracle XE / SQL Developer.)*
- **For `payments-dw` and `northwind-etl` (SSIS)**: Windows, SQL Server + SSMS, and Visual Studio with the **SQL Server Integration Services Projects** extension.
- **For `plsql` (Oracle)**: Oracle Database XE, SQL Developer (or SQL\*Plus), and the `sqlldr` CLI (`SQL*Loader`).

### 1. Run `maintenance-dw` (self-contained OLTP + DW + Pentaho ETL)

1. In SSMS, create two databases matching the Pentaho connections (`BD_MAINTENANCE_PROYECT` and `DW_MAINTENANCE_PROYECT`).
2. Execute [`maintenance-dw/oltp/sqlserver/oltp_maintenance.sql`](maintenance-dw/oltp/sqlserver/oltp_maintenance.sql) to create the OLTP schema and load sample data. *(Note: line 11 declares `USE [BD_MAINTENANCES_PROYECT]`; update the database name to match `BD_MAINTENANCE_PROYECT` if needed.)*
3. Execute [`maintenance-dw/dw/sqlserver/dw_maintenance.sql`](maintenance-dw/dw/sqlserver/dw_maintenance.sql) against `DW_MAINTENANCE_PROYECT`. *(Note: `FactMaintenances.TimeID` is declared as `[int]` while `Time.TimeID` is `[date]`; change `FactMaintenances.TimeID` to `[date]` before creating the foreign key.)*
4. Open [`maintenance-dw/etl/pentaho/ETL_Maintenance.kjb`](maintenance-dw/etl/pentaho/ETL_Maintenance.kjb) in Pentaho Spoon:
   - Edit `CX_BD_MAINTENANCE` and `CX_DW_MAINTENANCE` to set your SQL Server password (left blank in the repository).
   - In [`Llenar_Dimensiones.kjb`](maintenance-dw/etl/pentaho/Llenar_Dimensiones.kjb), repoint the seven `.ktr` file paths from the original `Z:\...` coursework drive to your local `maintenance-dw/etl/pentaho/dimensions/` folder.
5. Run `ETL_Maintenance.kjb` (it clears facts → clears dimensions → loads all 7 dimensions → loads `FactMaintenances`).
6. *(Optional — Oracle)* Run [`maintenance-dw/oltp/oracle/oltp_maintenance.sql`](maintenance-dw/oltp/oracle/oltp_maintenance.sql) followed by [`maintenance-dw/dw/oracle/dw_maintenance.sql`](maintenance-dw/dw/oracle/dw_maintenance.sql) in an Oracle schema to inspect the Oracle equivalent.

### 2. Run `payments-dw` and `northwind-etl` (SSIS)

> **Honest note on external course databases:** The `PAGOS` source database (for `payments-dw`) and the `DW_NORTHWIND` target DDL (for `northwind-etl`) were supplied by the course instructor and are not distributed in this repository. You can still open both solutions in Visual Studio to inspect the control/data flows and review the full SQL mappings in `source_queries.sql`.

- **`payments-dw`**:
  1. Restore or create the `PAGOS` source database on `localhost`.
  2. Create `DW_PAGOS` and run [`payments-dw/dw/dw_payments.sql`](payments-dw/dw/dw_payments.sql).
  3. Open [`payments-dw/etl/ssis/PaymentsETL.sln`](payments-dw/etl/ssis/PaymentsETL.sln) in Visual Studio, verify the `localhost.PAGOS` and `localhost.DW_PAGOS` connection managers, and run `Package.dtsx`.
- **`northwind-etl`**:
  1. Install Microsoft's Northwind sample database (`NORTHWND`) from [microsoft/sql-server-samples](https://github.com/microsoft/sql-server-samples/tree/master/samples/databases/northwind-pubs) and provision `DW_NORTHWIND` with the tables/columns referenced in [`northwind-etl/source_queries.sql`](northwind-etl/source_queries.sql).
  2. Open [`northwind-etl/ssis/NorthwindETL.sln`](northwind-etl/ssis/NorthwindETL.sln) in Visual Studio, verify the `localhost.NORTHWND` and `localhost.DW_NORTHWIND` connections, and run `Package.dtsx`.

### 3. Run `plsql` (Oracle XE & `SQL*Loader`)

1. Connect to Oracle XE as a schema user that has the sample tables used by each script (Oracle's HR schema for `hr_package.sql` and `hr_blocks_and_triggers.sql`; APEX `DEMO_*` tables for `sales_package.sql`), and enable output (`SET SERVEROUTPUT ON;`).
2. Run the packages, triggers, and class exercises in order within each file:
   - [`plsql/packages/hr_package.sql`](plsql/packages/hr_package.sql) and [`plsql/packages/sales_package.sql`](plsql/packages/sales_package.sql)
   - [`plsql/triggers/hr_blocks_and_triggers.sql`](plsql/triggers/hr_blocks_and_triggers.sql)
   - [`plsql/class-exercises/unit1_blocks_cursors_triggers.sql`](plsql/class-exercises/unit1_blocks_cursors_triggers.sql) and [`plsql/class-exercises/unit3_jobs.sql`](plsql/class-exercises/unit3_jobs.sql)
3. For `SQL*Loader`, update the file paths from `plsql/sql-loader/*/3_run_command.txt`, replace `<password>`, and run from your terminal (on Windows CMD/PowerShell, use backslashes for local paths):

```bash
sqlldr BD_DIETAS_GANADERAS/<password>@XE \
  control=plsql/sql-loader/animals/2_Control_Animales.ctl \
  data=plsql/sql-loader/animals/1_Datos_Animales.csv

sqlldr BD_DIETAS_GANADERAS/<password>@XE \
  control=plsql/sql-loader/animal-diet/2_Control_AnimalxDieta.ctl \
  data=plsql/sql-loader/animal-diet/1_Datos_AnimalXDieta.csv
```

4. After loading `ANIMALES` and `ANIMALXDIETA` (with `DIETA` populated), run [`plsql/sql-loader/jobs_and_loader_exercises.sql`](plsql/sql-loader/jobs_and_loader_exercises.sql) to create `ANIMALDIETAOBSOLETA`, `SP_INSERTAR_DIETA_OBSOLETA`, and the monthly `JOB_INSERTAR_DIETA_OBSOLETA` scheduler job.

## Project structure

```text
maintenance-dw/
  oltp/
    sqlserver/oltp_maintenance.sql   Equipment-maintenance OLTP DDL + sample data (T-SQL)
    oracle/oltp_maintenance.sql      Equipment-maintenance OLTP DDL + sample data (Oracle)
  dw/
    sqlserver/dw_maintenance.sql     Star schema DDL: FactMaintenances + 7 dimensions (T-SQL)
    oracle/dw_maintenance.sql        Star schema DDL: FACTS_MAINTENANCES + 7 DM_* tables (Oracle)
  etl/
    source_queries.sql               Source-to-target extraction, cleanup, and metric queries
    pentaho/
      ETL_Maintenance.kjb            Master Kettle job (clear -> dimensions -> facts)
      Llenar_Dimensiones.kjb         Sub-job orchestrating all 7 dimension transformations
      Llenar_Hechos.ktr              FactMaintenances load transformation
      dimensions/*.ktr               One Pentaho transformation per dimension table
  docs/
    oltp-relational-diagram.pdf      Source OLTP relational diagram
    star-schema.pdf                  Target star-schema diagram
    reports/                         10 business-question reports (incl. drill-down / drill-up)

payments-dw/
  dw/dw_payments.sql                 Snowflake DW_PAGOS DDL (HECHOS_PAGOS + 8 dimensions)
  etl/
    source_queries.sql               Dimension mappings and window-function fact query
    ssis/PaymentsETL.sln             SSIS solution and Package.dtsx (PAGOS -> DW_PAGOS)
  docs/
    snowflake-model.png              Snowflake schema diagram (also available as PDF)

northwind-etl/
  source_queries.sql                 Time/product/employee/shipper & sales-fact queries
  ssis/NorthwindETL.sln              SSIS solution and Package.dtsx (NORTHWND -> DW_NORTHWIND)
  docs/                              Quarterly sales-by-employee report (PDF)

plsql/
  packages/                          HR and sales PL/SQL packages (cursors + COMMIT/ROLLBACK)
  triggers/                          Sequences, anonymous blocks, and audit triggers
  class-exercises/                   Unit 1 cursors/collections & Unit 3 DBMS_SCHEDULER jobs
  sql-loader/                        SQL*Loader .ctl/.csv datasets + scheduled archival job
```

## License

[MIT](LICENSE) © 2021 Edgar Benedetto

> Course statements, exams, slides, and other students' work are not included in this repository and are not covered by this license.
