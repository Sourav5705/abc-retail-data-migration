# abc-retail-data-migration
# ABC Retail – On-Premises to Azure Data Lake Migration

## Project Overview

An end-to-end Azure Data Engineering project demonstrating the migration of retail business data from an on-premises SQL Server database to Azure Data Lake Storage Gen2 using Azure Data Factory.

The solution implements a **metadata-driven incremental loading framework** using watermark-based processing to identify and transfer new records efficiently, avoiding unnecessary full-table reloads.

## Architecture

**Source:** On-Premises SQL Server  
**Orchestration:** Azure Data Factory  
**Connectivity:** Self-Hosted Integration Runtime  
**Destination:** Azure Data Lake Storage Gen2  
**Storage Format:** Apache Parquet  
**Loading Strategy:** Full and Incremental Load

### Data Flow

```text
On-Premises SQL Server
          |
          v
Azure Data Factory
          |
          v
Parent Pipeline
          |
          v
Lookup Watermark Metadata
          |
          v
ForEach – Dynamic Table Processing
          |
          v
Child Pipeline
          |
          v
Lookup MAX(Watermark Column)
          |
          v
IF Condition – New Data Available?
          |
          v
Copy Activity (Full / Incremental)
          |
          v
ADLS Gen2 – Parquet Files
          |
          v
Stored Procedure – Update Watermark
```

## Technology Stack

- Microsoft SQL Server
- Azure Data Factory (ADF)
- Self-Hosted Integration Runtime (SHIR)
- Azure Data Lake Storage Gen2
- Apache Parquet
- T-SQL and Dynamic SQL
- ADF Expressions and Parameterization

## Source Database Design

Designed an ABC Retail data warehouse using a Star Schema.

**Dimension Tables:**
- DimCustomer
- DimProduct
- DimStore
- DimDate
- DimEmployee
- DimPromotion
- DimRegion
- DimCategory
- DimPaymentMethod
- DimSupplier

**Fact Tables:**
- FactSales
- FactOrders
- FactPayments
- FactInventory
- FactReturns
- FactShipment
- FactStoreSales
- FactCustomerActivity
- FactProductPerformance
- FactDiscounts

## Key Implementation

**1. Metadata-Driven Orchestration**
- Created a watermark control table `dbo.ADF_Watermark_Table`.
- Retrieved source table metadata, watermark columns and previous load values dynamically.
- Used ForEach and Execute Pipeline activities to process multiple tables through reusable pipelines.

**2. Incremental Data Loading**
- Used Lookup activity to retrieve the maximum source watermark value.
- Implemented If Condition to determine whether new data is available.
- Supported initial full loads and subsequent incremental loads using dynamic SQL queries.

**3. Cloud Data Ingestion**
- Used Copy Data activity to transfer SQL Server data into ADLS Gen2.
- Stored data in Parquet format.
- Implemented dynamic table-based folder and file naming with date-based organization.

**4. Automated Watermark Management**
- Developed and invoked the SQL Server stored procedure `dbo.UpdateWatermark`.
- Updated the last processed watermark after successful data copying.

## ADLS Gen2 Folder Structure

**Container:** `adfdevabcretailproject`

```text
adfdevabcretailproject/
│
├── DimCustomer/YYYY/MM/DD/
├── DimProduct/YYYY/MM/DD/
├── DimStore/YYYY/MM/DD/
├── FactSales/YYYY/MM/DD/
├── FactOrders/YYYY/MM/DD/
└── ...
```

## Key Features

- Metadata-driven and reusable ADF pipelines.
- Dynamic processing of multiple SQL Server tables.
- Watermark-based incremental loading.
- Initial full-load and subsequent incremental-load support.
- Parameterized datasets and dynamic SQL queries.
- Automated watermark updates using stored procedures.
- Parquet-based storage in Azure Data Lake Storage Gen2.

## Repository Structure

```text
abc-retail-data-migration/
│
├── README.md
├── sql/
├── adf/
│   ├── pipelines/
│   ├── datasets/
│   └── linkedServices/
├── screenshots/
└── documentation/
```

## Skills Demonstrated

Azure Data Factory | SQL Server | T-SQL | Azure Data Lake Gen2 | Self-Hosted Integration Runtime | Incremental Loading | Watermark Framework | Metadata-Driven Pipelines | Parquet | ETL/ELT

## Project Outcome

Developed a reusable on-premises-to-cloud data migration framework that automates table-level ingestion, minimizes unnecessary data movement through watermark-based incremental processing, and organizes data in Azure Data Lake Storage Gen2 for downstream analytics.

**Project Domain:** Retail Data Engineering  
**Project Type:** On-Premises to Cloud Data Migration
