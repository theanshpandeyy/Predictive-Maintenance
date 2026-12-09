**# Predictive Maintenance Dashboard with Real-Time Alerts**



**## Project Overview**



**A predictive maintenance prototype that simulates industrial sensor readings, validates incoming data, predicts machine failure probability using a Random Forest classifier, and generates alerts when failure probability reaches 70%.**



**## Technology Stack**



**- Python**

**- Pandas, Scikit-learn, Joblib**

**- Power BI**

**- Docker**

**- CSV-based sensor simulation**

**- Webhook alerts**



**## Project Structure**



**```text**

**Predictive-Maintenance/**

**├── data.csv**

**├── requirements.txt**

**├── Dockerfile**

**├── README.md**

**├── models/**

**│   └── random\_forest.pkl**

**├── notebooks/**

**├── src/**

**│   ├── data\_quality.py**

**│   ├── data\_simulator.py**

**│   ├── drift\_detection.py**

**│   ├── real\_time\_monitor.py**

**│   ├── test\_alert.py**

**│   └── webhook\_alert.py**

**├── logs/**

**│   ├── sensor\_logs.csv**

**│   └── data\_quality\_errors.csv**

**└── Predictive Performance.pbix**

**```**



**## Machine Learning Model**



**- Algorithm: Random Forest Classifier**

**- Training dataset: AI4I 2020 Predictive Maintenance Dataset**

**- Dataset records: 10,000**

**- Failure cases: 339**

**- Features: Type and five sensor measurements**



**### Model Performance**



**| Metric | Score |**

**|---|---:|**

**| Accuracy | 97.9% |**

**| Precision | 73.2% |**

**| Recall | 60.3% |**

**| F1 Score | 66.1% |**

**| ROC-AUC | 97.05% |**



**## Sensor Monitoring**



**The simulator generates readings every 2 seconds.**



**Monitored parameters:**

**- Air temperature**

**- Process temperature**

**- Rotational speed**

**- Torque**

**- Tool wear**



**Invalid readings are rejected and recorded in the data quality error log.**



**## Alert System**



**| Failure Probability | Status |**

**|---|---|**

**| Below 70% | NORMAL |**

**| 70% or above | HIGH RISK |**



**High-risk predictions trigger a webhook notification.**



**## Power BI Dashboard**



**The dashboard displays:**

**- Total sensor readings**

**- Average failure risk**

**- High-risk alerts**

**- Normal readings**

**- Failure risk trends**

**- Sensor condition analysis**



**CSV data can be refreshed manually in Power BI.**



**## Docker Deployment**



**### Build Docker Image**



**```bash**

**docker build -t predictive-maintenance .**

**```**



**### Run Container**



**```bash**

**docker run --name predictive-monitor -v "%cd%\\logs:/app/logs" predictive-maintenance**

**```**



**### Stop Monitoring**



**Press `Ctrl + C`.**



**### Remove Container**



**```bash**

**docker rm predictive-monitor**

**```**



**### View Docker Images**



**```bash**

**docker images**

**```**



**## Important Limitations**



**- Sensor readings are simulated, not collected from physical machines.**

**- The current simulator produces approximately 0.5 readings per second.**

**- The AI4I dataset contains observation-level failure labels, not validated 24-hour-ahead failure timestamps. Therefore, this prototype does not establish validated 24-hour-ahead forecasting.**

**- Drift detection is a demonstration-level statistical check.**

**- Power BI CSV refresh is manual, not automatic streaming.**



**## Conclusion**



**This project demonstrates an end-to-end predictive maintenance workflow integrating machine learning, sensor simulation, data quality validation, real-time risk monitoring, webhook alerts, Power BI visualization, and Docker containerization.**

