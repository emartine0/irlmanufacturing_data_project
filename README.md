# Real Manufacturing Data Project 
Build an End-to-End manufacturing data project, from data storage and analytics to visualizations

> ⚠️ **Advertisement:** 
> This project was developed for educational and learning purposes and is currently undergoing review and optimization. Please note that the SQL and Python code, and the structure in Tableau offer opportunities for improvement.

## 📂 Repository Structure
```
manufacturing-data-project/
|
├── SQL/
|   │
|   ├── data/                               # Raw datasets used for the project (xlsx files)
|   │
|   ├── docs/                               # Project documentation and architecture details
|   │   ├── data_catalog.md                 # Dataset catalog, including fiel and metadata descriptions
|   │   └── naming-conventions.md           # Consistent naming guidelines for tables, columns, and files
|   │
|   ├── scripts/                            # SQL scripts for ETL and transformations
|   │   ├── bronze/                         # Scripts for extracting and loading raw data
|   │   ├── silver/                         # Scripts for cleaning and transforming data
|   │   └── gold/                           # Scripts for creating analytical models
|   │
|   └── tests/                              # Test scripts and quality files
|   │
|   └── README.md                            # SQL project overview
|
├── Tableau/
|   ├── M1_Dashboard.jpg            # M1_Dashboard Screnshot
|   ├── M2_Dashboard.jpg
|   ├── IRL_Manufacturing.twbx      # M1 Tableau workbook file
|   ├── IRL_Manufacturing_2.twbx
|   ├── nonzero_data_machine1.csv   # M1 dataset for visualization
|   ├── nonzero_data_machine2.csv
|   ├── historia_usuario.md         # Final user requirements
|   └── README.md                   # Project overview
|
├── Python/
|   ├── requirements.txt                     # Required libraries to install
|   ├── EDA_manufacturing_m1.ipynb           # Python machine1 EDA
|   ├── EDA_manufacturing_m2.ipynb           # Python machine2 EDA
|   ├── HP_manufacturing_m1.ipynb            # Python machine1 hypothesis testing
|   ├── HP_manufacturing_m2.ipynb            # Python machine2 hypothesis testing
|   └── README.md                            
│   
├── README.md                               # Project overview and guidelines
└── LICENSE                                 # License information for the repository
```
## 🛡️ License

This project is licensed under the [MIT License](LICENSE). You are free to use, modify, and share this project with proper attribution.

