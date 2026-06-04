# Real-Time Current Weather Data Pipeline

## Project Overview

This project demonstrates an end-to-end real-time weather data pipeline using Apache Airflow, PostgreSQL, pgAdmin, and Metabase. The pipeline automatically retrieves current weather information for major UK cities from the OpenWeather API, stores the data in PostgreSQL, and visualizes the results through an interactive dashboard in Metabase.

## Data Pipeline Architecture

![Data Pipeline Architecture](Picture/image-5.png)

### Workflow

1. Apache Airflow schedules and orchestrates the ETL process.
2. The OpenWeather API provides real-time weather data for selected UK cities.
3. Airflow extracts weather information from the API.
4. The transformed data is loaded into PostgreSQL.
5. pgAdmin is used to manage and monitor the PostgreSQL database.
6. Metabase connects to PostgreSQL and provides real-time analytics and dashboard visualization.

---

## Technologies Used

### OpenWeather API

The OpenWeather API serves as the data source for this project. It provides current weather information including:

* Temperature
* Humidity
* Weather conditions
* Location-specific weather details

The API is called daily through an Airflow DAG, ensuring that weather information remains up-to-date.

### Apache Airflow

Apache Airflow is used as the workflow orchestration tool.

Responsibilities:

* Schedule daily weather data collection jobs
* Execute ETL tasks automatically
* Monitor task execution and failures
* Manage workflow dependencies

The DAG (`weather_etl.py`) retrieves weather data from OpenWeather and loads it into PostgreSQL.

### PostgreSQL

PostgreSQL acts as the central data warehouse for storing weather records.

Stored information includes:

* City
* Temperature
* Humidity
* Weather description
* Date collected

PostgreSQL provides reliable and scalable storage for historical weather analysis and reporting.

### pgAdmin

pgAdmin is used as the graphical administration tool for PostgreSQL.

Key functions:

* Database management
* Table inspection
* SQL query execution
* Data validation
* Performance monitoring

It provides an intuitive interface for managing the weather database without relying solely on command-line tools.

### Metabase

Metabase is used for business intelligence and data visualization.

Features:

* Connects directly to PostgreSQL
* Creates interactive dashboards
* Displays weather trends and metrics
* Supports filtering and data exploration
* Provides real-time reporting

Metabase enables users to transform raw weather data into meaningful insights through visual analytics.

---

## Project Structure

```text
.
├── dags/
│   └── weather_etl.py
├── postgres/
│   └── init.sql
├── Picture/
│   ├── image.png
│   ├── image-1.png
│   ├── image-2.png
│   ├── image-3.png
│   ├── image-4.png
│   └── image-5.png
├── docker-compose.yaml
├── .env
└── README.md
```

---

## ETL Process

### Extract

Airflow retrieves real-time weather data from the OpenWeather API for major UK cities.

### Transform

The JSON response is parsed and transformed into a structured format containing:

* City
* Temperature
* Humidity
* Weather Description
* Collection Date

### Load

The transformed data is inserted into the PostgreSQL `weather` table.

---

## Dashboard Access

Metabase Dashboard:

http://localhost:3000/public/dashboard/9455c382-de61-4dcf-8e75-87c3f3a84a27

The dashboard provides a real-time overview of weather conditions across multiple UK cities.

---

# Appendix

## Airflow DAG Execution

![Airflow](Picture/image-1.png)

*Successfully logged into Airflow and executed the weather ETL DAG.*

---

## PostgreSQL Connection via pgAdmin

![pgAdmin Connection](Picture/image-2.png)

*Successfully connected pgAdmin to the PostgreSQL weather database.*

---

## Weather Data Query

![SQL Query](Picture/image-3.png)

*Successfully queried weather records from the PostgreSQL weather table.*

---

## Metabase Database Connection

![Metabase Connection](Picture/image.png)

*Successfully connected Metabase to PostgreSQL for data visualization.*

---

## Real-Time Weather Dashboard

![Dashboard](Picture/image-4.png)

*Successfully created a real-time weather analytics dashboard using Metabase.*