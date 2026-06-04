# 🌾 Crop Season Analytics — Power BI + AWS + Snowflake

A data analytics project visualizing agricultural crop data across Indian regions, seasons, and soil types. Built with **Power BI** as the reporting layer, **AWS** for cloud infrastructure, and **Snowflake** as the data warehouse.

---

## 📊 Project Overview

This dashboard explores crop production trends across 11 locations in India from **2004 to 2019**, covering 13 crop types across three agricultural seasons (Kharif, Rabi, and Zaid). Key metrics include yield, price, rainfall, temperature, humidity, and irrigation — all broken down by season, region, and soil type.

---

## 🗂️ Repository Structure

```
├── Power BI report file: https://app.powerbi.com/links/IWVCUVOF7U?ctid=7158a9ab-ddfe-406f-9a9b-4e3d7d144024&pbi_source=linkShare  
├── data_season.csv                      # Source dataset (3,158 records)
└── README.md
```

---

## 📁 Dataset —[Season Data](https://github.com/user-attachments/files/28582397/data_season.csv)

| Column | Description |
|---|---|
| `Year` | Year of record (2004–2019) |
| `Location` | District/region (11 unique locations, e.g. Mangalore, Kodagu, Raichur) |
| `Area` | Cultivated area (in hectares) |
| `Rainfall` | Rainfall received (mm) |
| `Temperature` | Average temperature (°C) |
| `Soil type` | Soil classification (28 types, e.g. Alluvial, Red, Black Cotton) |
| `Irrigation` | Irrigation method used |
| `yeilds` | Crop yield |
| `Humidity` | Average humidity (%) |
| `Crops` | Crop name (13 types: Coconut, Coffee, Cardamum, Paddy, Groundnut, etc.) |
| `price` | Crop price |
| `Season` | Agricultural season — Kharif, Rabi, or Zaid |

**Dataset Summary:**
- 3,158 records
- 11 locations across Karnataka and Kerala
- 13 crop types
- 3 seasons (Kharif, Rabi, Zaid)
- 28 soil types

---

## 🏗️ Architecture

```
Raw Data (CSV)
     │
     ▼
AWS S3  ──────────────────────►  Snowflake (Data Warehouse)
(Storage / Staging)                    │
                                       │  SQL Transformations
                                       ▼
                               Power BI (Reporting)
                                       │
                                       ▼
                               Interactive Dashboard
```

### Components

**AWS**
- S3 bucket used for raw data storage and staging
- IAM roles configured for secure Snowflake access

**Snowflake**
- Data warehouse housing the cleaned `data_season` table
- Snowflake–Power BI connector used for live or imported data access

**Power BI**
- [Power BI](https://app.powerbi.com/links/IWVCUVOF7U?ctid=7158a9ab-ddfe-406f-9a9b-4e3d7d144024&pbi_source=linkShare) report file connects to Snowflake
- Visualizations cover seasonal trends, crop pricing, yield by region, and climate correlations

---

## 🚀 Getting Started

### Prerequisites
- [Power BI Desktop](https://powerbi.microsoft.com/en-us/desktop/) installed
- Access to a Snowflake account (or use the CSV directly)
- AWS credentials (if replicating the pipeline)

### Option 1 — Open with Snowflake Connection
1. Clone this repository
2. Open `PowerBI_AWS_Snowflake_Project.pbix` in Power BI Desktop
3. When prompted, enter your Snowflake server URL and credentials
4. Refresh the data source

### Option 2 — Use CSV Directly
1. Open Power BI Desktop
2. Go to **Home → Transform Data → Data Source Settings**
3. Replace the Snowflake source with `data_season.csv` from this repo
4. Load and refresh

---

## 📈 Dashboard Highlights

- **Seasonal Comparison** — Kharif vs. Rabi vs. Zaid yield and pricing trends
- **Regional Analysis** — Production breakdown across 11 districts
- **Crop Performance** — Price and yield trends per crop (2004–2019)
- **Climate Correlation** — Impact of rainfall, temperature, and humidity on yields
- **Soil Type Breakdown** — Yield variation across 28 soil classifications

---

## 🛠️ Tech Stack

| Tool | Role |
|---|---|
| Power BI | Data visualization & reporting |
| AWS S3 | Cloud storage & data staging |
| Snowflake | Data warehouse & SQL layer |
| CSV | Source data |

---

## 📌 Notes

- The dataset covers primarily Karnataka and Kerala districts
- `yeilds` column retains original spelling from source data
- Some `Soil type` values contain trailing whitespace — cleaned in Snowflake before loading into Power BI

---

## 📄 License

This project is for educational and portfolio purposes.
