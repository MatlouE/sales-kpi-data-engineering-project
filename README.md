# sales-kpi-data-engineering-project

This project is a data engineering pipeline solution to a made-up business problem, created to aid in my learning and understanding of data pipelining.

# Project Overview

This project addresses a critical business need by building a comprehensive data pipeline on Azure. The goal is to extract customer and sales data from an on-premises SQL database, transform it in the cloud, and generate actionable insights through a Power BI dashboard. The dashboard will highlight key performance indicators (KPIs) related to gender distribution and product category sales, allowing stakeholders to filter and analyze data by date, product category, and gender.

# Business Requirements
The business has identified a gap in understanding customer demographics—specifically gender distribution—and how it influences product purchases. The key requirements include:

Sales by Gender and Product Category: A dashboard showing the total products sold, total sales revenue, and a gender split among customers.
Data Filtering: Ability to filter the data by product category, gender, and date.
User-Friendly Interface: Stakeholders should have access to an easy-to-use interface for making queries.

# Solution Overview
To meet these requirements, the solution is broken down into the following components:

<h4> 1. Data Ingestion:</h4>
Extract customer and sales data from an on-premises SQL database.
Load the data into Azure Data Lake Storage (ADLS) using Azure Data Factory (ADF).

<h4>2. Data Transformation:</h4>
Use Azure Databricks to clean and transform the data.
Organize the data into Bronze, Silver, and Gold layers for raw, cleansed, and aggregated data respectively.

