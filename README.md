Customer Behaviour Analytics Pipeline

An end-to-end customer behavior analytics project — from raw retail data to actionable business insights. Covers data cleaning, SQL-based querying, and an interactive Power BI dashboard.

Live Dashboard → https://youtu.be/g6i0CKWW8Rw

📌 Problem Statement

Retail businesses generate large volumes of customer purchase data but often fail to convert it into decisions. This project analyzes customer shopping behavior to uncover:


Which customer segments drive the most revenue
Purchase patterns across categories, seasons, and demographics
Opportunities to improve customer loyalty and retention


🖼️ Dashboard Preview

<img width="1920" height="1200" alt="Screenshot (94)" src="https://github.com/user-attachments/assets/23a481b5-5e68-4c8d-9179-33f640d9fc97" />


Show Image

🔍 Key Insights


Top 20% of customers contribute 31% of total revenue — spend is only moderately concentrated, not dominated by a small "whale" segment
73% of customers are non-subscribers, representing the primary group for retention and loyalty-program targeting
Purchase amount and repeat-purchase behavior are nearly flat across age groups and product categories (largest spend gap <3%), suggesting subscription status and discounts are stronger drivers of spend than demographics alone


🛠️ Tech Stack

LayerToolsData Cleaning & AnalysisPython, Pandas, Jupyter NotebookQueryingPostgreSQLVisualizationPower BI

🗂️ Repository Structure

Customer_behaviour/
├── Customer_Behaviour.ipynb          # Data cleaning + exploratory analysis
├── customer_behavior_sql_queries.sql # SQL queries for deeper analysis
├── customer_shopping_behavior.csv    # Raw dataset
├── Customer Behaviour Dashboard.pbix # Power BI dashboard file
└── README.md

⚙️ How It Works


Data Cleaning (Python/Pandas) — Raw shopping behavior data is cleaned, type-corrected, and prepped for analysis in Customer_Behaviour.ipynb.
Querying (PostgreSQL) — customer_behavior_sql_queries.sql contains queries for revenue breakdowns, cohort analysis, and segment-level metrics.
Visualization (Power BI) — Cleaned/queried data is modeled into an interactive dashboard (Customer Behaviour Dashboard.pbix) covering revenue drivers, customer segments, and category trends.


▶️ How to Explore This Project

You don't need to run anything locally to review this project:


Notebook — GitHub renders Customer_Behaviour.ipynb directly in-browser with all saved outputs/charts.
Dashboard — Use the live Power BI link above for the interactive version, or view the screenshot in this README.
SQL logic — customer_behavior_sql_queries.sql is browsable directly on GitHub.


If you do want to run it locally:

bashgit clone https://github.com/UtsavSuyal/Customer_behaviour.git
cd Customer_behaviour
pip install pandas jupyter
jupyter notebook Customer_Behaviour.ipynb

(PostgreSQL instance required to run the .sql file against your own database; .pbix requires Power BI Desktop.)

📈 Future Improvements

1 Customer segmentation with clustering — you noted age/category don't show strong differences; K-means clustering on spend + frequency + discount usage could reveal segments the current groupings miss
2 Discount/promo impact analysis — you have Discount Applied and Promo Code Used columns unused in your current insights — quantifying how much they lift purchase amount or frequency is a natural next analysis
3 Automate the pipeline — script the cleaning + SQL refresh so new data drops in without manual notebook re-runs (shows engineering maturity, not just analysis)

👤 Author

Utsav Suyal
https://www.linkedin.com/in/utsav-suyal-a503571aa/
