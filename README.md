# Predictive Maintenance Dashboard with Real-Time Alerts

An end-to-end predictive maintenance prototype that simulates industrial sensor data, validates incoming readings, predicts machine failure probability using a Random Forest classifier, and triggers webhook alerts when the predicted failure probability reaches 70%.

The project integrates Machine Learning, Python-based sensor simulation, data quality validation, risk monitoring, Power BI visualization, and Docker containerization.

## Project Overview

The system demonstrates an industrial predictive maintenance workflow:

1. Generates simulated machine sensor readings every 2 seconds.
2. Validates incoming sensor data and identifies invalid readings.
3. Uses a trained Random Forest model to estimate machine failure probability.
4. Classifies machine status as `NORMAL` or `HIGH RISK`.
5. Sends webhook notifications when failure probability is 70% or higher.
6. Stores monitoring results in CSV logs for Power BI visualization.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Processing | Pandas |
| Machine Learning | Scikit-learn, Random Forest |
| Model Persistence | Joblib |
| Visualization | Power BI |
| Containerization | Docker |
| Data Simulation | Python-based CSV sensor simulation |
| Alerting | Webhook notifications |
| Version Control | Git, GitHub |

## Project Architecture

```text
Sensor Data Simulator
        |
        v
Data Quality Validation
        |
        v
Random Forest Model
