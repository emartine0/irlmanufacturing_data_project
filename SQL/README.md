## 📋 📊 SQL (Preparación y Análisis de los Datos)
- **Data Source**: Data is imported from an .xlsx file.
- **Data Quality**: Clean and prepare data before analysis.
- **Documentation**: Show clear documentation of the model for the users.
- **Exploratory Data Analysis (EDA)**
- **Advanced Data Anlysis (ADA)**

### 🏗️ Data Architecture

The data architecture for this project follows Medallion Architecture **Bronze**, **Silver**, and **Gold**.

1. **Bronze Layer**: Stores raw data as-is from the source systems. Data is ingested from CSV Files into SQL Server Database.
2. **Silver Layer**: This layer includes data cleansing, standardization, and normalization processes to prepare data for analysis.
3. **Gold Layer**: Houses business-ready data modeled into a star schema required for reporting and analytics.

## 📂 Estructura
```
├── SQL/
    │
    ├── data/                               # Raw datasets used for the project (xlsx files)
    │
    ├── docs/                               # Project documentation and architecture details
    │   ├── data_catalog.md                 # Dataset catalog, including fiel and metadata descriptions
    │   └── naming-conventions.md           # Consistent naming guidelines for tables, columns, and files
    │
    ├── scripts/                            # SQL scripts for ETL and transformations
    │   ├── bronze/                         # Scripts for extracting and loading raw data
    │   ├── silver/                         # Scripts for cleaning and transforming data
    │   └── gold/                           # Scripts for creating analytical models
    │
    └── tests/                              # Test scripts and quality files
    │
    └── README.md                            # SQL project overview
```
