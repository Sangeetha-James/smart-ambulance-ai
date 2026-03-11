# Smart Ambulance AI – Early Risk Detection Prototype

## Problem Overview

Ambulance transport is a critical phase of patient care. Patients may deteriorate quickly while being transported to the hospital. Continuous monitoring of physiological signals can help detect early signs of deterioration and alert medical staff.

This project implements a prototype AI system that monitors patient vital signals and detects abnormal patterns in real time. The system analyzes physiological signals such as heart rate, blood oxygen level, blood pressure, and motion to identify potential medical emergencies.

---

## Dataset

Since real ambulance patient data is restricted due to privacy and regulatory constraints, synthetic time-series data was generated to simulate ambulance transport conditions.

The generated dataset contains **30 minutes of patient monitoring data** with the following signals:

* Heart Rate (HR)
* Blood Oxygen Level (SpO₂)
* Systolic Blood Pressure (BP_sys)
* Motion / vibration signal

The dataset includes three conditions:

1. Normal transport conditions
2. Patient distress scenario
3. Sensor artifacts caused by motion and vibration

---

## Artifact Detection and Signal Cleaning

Ambulance environments are noisy. Motion, vibration, and sensor displacement can introduce artifacts into physiological signals.

To reduce noise:

* Rolling median filtering was applied to HR and SpO₂ signals.
* Missing values were handled using backward and forward filling.
* Cleaned signals were used for downstream anomaly detection.

---

## Anomaly Detection Model

The system uses **Isolation Forest** for anomaly detection.

Isolation Forest is suitable because:

* It works well with unlabeled data
* It isolates outliers efficiently
* It performs well on high-dimensional sensor signals

Features used for anomaly detection:

* HR_clean
* SpO2_clean
* BP_sys
* motion

The model identifies abnormal patterns that may indicate patient deterioration.

---

## Risk Scoring

A rule-based risk scoring system was implemented to estimate the severity of patient conditions.

Risk scoring rules:

* HR > 120 → +2 risk
* SpO₂ < 92 → +3 risk
* BP_sys > 150 → +2 risk

Risk levels:

* 0–2 → Low risk
* 3–5 → Medium risk
* ≥6 → Critical risk

---

## Evaluation Metrics

The system was evaluated using the following metrics:

* Precision
* Recall
* False Alert Rate
* Alert Detection Latency

These metrics help evaluate the reliability of alerts and the responsiveness of the monitoring system.

---

## Visualization

Several plots were generated to analyze system performance:

* SpO₂ signal over time
* Risk score over time
* Artifact cleaning comparison

Plots are stored in the `plots/` folder.

---

## API Service

A lightweight API was implemented using **FastAPI** to simulate a real-time prediction service.

The API accepts patient vitals and returns:

* anomaly flag
* risk score
* confidence score
* risk level

Endpoint:

POST `/predict`

Example input:

```
{
  "hr": 125,
  "spo2": 89,
  "bp_sys": 155
}
```

---

## Project Structure

```
smart_ambulance_ai/
│
├── data/
│   └── synthetic_vitals.csv
│
├── plots/
│   ├── artifact_cleaning.png
│   ├── spo2_signal.png
│   └── risk_score.png
│
├── notebook/
│   └── smart_ambulance.ipynb
│
├── api/
│   └── app.py
│
├── requirements.txt
│
└── README.md
```

---

## Conclusion

This project demonstrates a prototype AI system for early detection of patient deterioration during ambulance transport. The system integrates signal cleaning, anomaly detection, risk scoring, and real-time prediction services.

Such systems can assist medical teams in identifying high-risk patients early and improving emergency response during patient transport.
