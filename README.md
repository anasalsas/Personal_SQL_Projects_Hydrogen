# Renewable Hydrogen Production Analysis

## Project Overview
This project explores a **renewable hydrogen production dataset** containing information on cities’ renewable energy potential and hydrogen production metrics. The main goal is to **practice SQL queries and data analysis techniques**, including aggregation, filtering, derived columns, grouping, and ranking.

This project is **not intended to produce a commercial solution**, but rather to demonstrate **SQL skills applied to a real-world dataset** and to extract meaningful insights from renewable energy data.

---

## Dataset
- **Source:** Kaggle ([link](https://www.kaggle.com/datasets/ziya07/renewable-hydrogen-production-dataset))  
- **Size:** 2,535 cities  
- **Columns include:**  
  - `City` — city name  
  - `Latitude`, `Longitude` — geographic coordinates  
  - `Solar_Irradiance_kWh/day` — average daily solar energy  
  - `Wind_Speed_m/s` — wind speed at 10m height  
  - `PV_Power_kW`, `Wind_Power_kW` — energy generation potential  
  - `Electrolyzer_Efficiency_%` — hydrogen production efficiency  
  - `Hydrogen_Production_kg/day` — daily hydrogen production  
  - `Desalination_Power_kW` — desalination power needed  
  - `System_Efficiency_%` — overall system efficiency  
  - `Feasibility_Score` — composite score for hydrogen production potential  

**Justification:**  
I chose this dataset because it is **autocontained, structured, and realistic**. Its purpose in this project is to **practice SQL querying skills**, explore data aggregation, binning, and insights.

---

## Setup

```bash
# Install required libraries
!pip install sqlalchemy
!pip install pandas
!pip install matplotlib

from sqlalchemy import create_engine
import pandas as pd
import matplotlib.pyplot as plt

# Database connection parameters (set in your local .env)
user = os.getenv("MYSQL_USER")
password = os.getenv("MYSQL_PASSWORD")
sqlServer = os.getenv("MYSQL_SERVER")
db_name = os.getenv("MYSQL_DB")

# Connect to MySQL and create database if needed
conn_without_db = create_engine(f"mysql+mysqlconnector://{user}:{password}@{sqlServer}").connect()
conn_without_db.execute(f"CREATE DATABASE IF NOT EXISTS {db_name}")
engine = create_engine(f"mysql+mysqlconnector://{user}:{password}@{sqlServer}/{db_name}")
conn = engine.connect()

# Connect to the database
engine = create_engine(f"mysql+mysqlconnector://{user}:{password}@{sqlServer}/{db_name}")
conn = engine.connect()

# Import CSV to SQL
df = pd.read_csv("renewable_hydrogen_dataset_2535.csv")
df.to_sql('hydrogen_production', con=engine, if_exists='append', index=False)

# Note: Create a `.env` file with your database credentials. Do NOT include passwords here.


1. Highest hydrogen production cities
SELECT MAX(`Hydrogen_Production_kg/day`) AS max_h2
FROM hydrogen_production;

2. Average electrolyzer efficiency
SELECT City, AVG(`Electrolyzer_Efficiency_%`) AS avg_efficiency
FROM hydrogen_production
GROUP BY City
ORDER BY avg_efficiency DESC;

- Cities with highest solar PV potential

- Cities with highest wind power potential

- Relationship between hydrogen production and system efficiency (explored correlation and scatter plot in Python)

- Number of cities with feasibility score > 80%

- Average desalination power for high-production cities

- Optimal combination of solar, wind, and electrolyzer efficiency

- Hydrogen production by wind speed bins using FLOOR

- Electrolyzer efficiency ranges using FLOOR

- Feasibility score categorization using CASE WHEN

- Hydrogen production categories: Low / Medium / High

- System efficiency bins with AVG hydrogen production

- Combined PV + Wind + Electrolyzer efficiency score ranking

## Techniques applied:

Aggregation: AVG(), MAX(), COUNT()

Filtering: WHERE

Derived columns: CASE WHEN, arithmetic operations

Binning: FLOOR(), CEIL()

Ordering & limiting: ORDER BY ... DESC LIMIT n

Grouping: GROUP BY + HAVING

Insights

Cities with high wind speed generally show moderate hydrogen production, highlighting the importance of balancing solar and wind potential.

Categorizing cities by feasibility and production ranges allows quick identification of promising locations.

Creating a combined score of PV, wind, and electrolyzer efficiency highlights the top cities for renewable hydrogen production potential.

## Next Steps

Incorporate additional datasets (e.g., population, energy demand) for JOIN queries and deeper analysis.

Explore Python visualizations for more intuitive insights.

Add correlation and regression analyses to understand relationships between hydrogen production, efficiency, and renewable energy potential.
