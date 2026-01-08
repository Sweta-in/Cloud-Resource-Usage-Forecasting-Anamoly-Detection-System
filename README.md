# Cloud Resource Usage Forecasting and Anomaly Detection System

## Overview

Modern cloud platforms generate massive volumes of high-frequency telemetry data across CPU, memory, and storage. Traditional monitoring systems rely heavily on static, rule-based thresholds that react after failures occur and struggle with seasonality, workload shifts, and gradual capacity saturation.

This project implements a **forward-looking cloud telemetry analytics system**, inspired by Azure-scale reliability tooling, to enable **predictive capacity planning** and **early anomaly detection** using time-series forecasting and ML-based residual analysis.

The system is designed as a production-grade analytics layer that converts raw infrastructure telemetry into actionable reliability and planning insights.

---

## Problem Statement

### Limitations of Traditional Monitoring
- Static thresholds trigger alerts **after** resource exhaustion or SLA impact.
- Hard-coded rules fail under:
  - Diurnal / weekly seasonality
  - Burst-heavy or skewed workloads
  - Gradual trend shifts and silent degradations
- Monitoring systems lack **predictive context** for capacity planning.

### Why This System
Cloud reliability requires anticipating failures, not reacting to them. This system addresses that gap by:
- Forecasting resource usage **7–30 days ahead**
- Detecting anomalies based on **deviation from expected behavior**, not absolute thresholds
- Providing early signals for capacity bottlenecks and abnormal workloads

---

## Solution Overview

At a high level, the system combines:
- **Univariate time-series forecasting** to model expected behavior
- **Residual-based anomaly detection** to identify abnormal deviations
- **APIs and dashboards** to operationalize insights for SREs and platform teams

### Design Philosophy
- Model *normal behavior first*, then detect deviations
- Separate forecasting from anomaly detection for interpretability
- Favor robust, explainable models over black-box complexity
- Optimize for reliability engineering use cases, not academic benchmarks

---

## System Architecture & Workflow

Telemetry Ingestion
↓
Exploratory Data Analysis (EDA)
↓
Time-Series Forecasting (SARIMA / Prophet)
↓
Residual Computation (Actual - Forecast)
↓
Anomaly Detection (Isolation Forest + Statistical Thresholds)
↓
REST APIs (FastAPI)
↓
Monitoring Dashboard (Streamlit)

---


### Workflow Details
- **Data Ingestion**: High-frequency CPU, memory, and storage metrics
- **EDA**:
  - Seasonality and trend decomposition
  - Burst detection and workload skew analysis
  - Missing data and sampling limitations
- **Forecasting**:
  - Generate rolling 7–30 day forecasts per metric
- **Residual Analysis**:
  - Compute deviations between observed and expected usage
- **Anomaly Detection**:
  - Identify statistically and ML-significant deviations
- **Serving Layer**:
  - APIs for forecast retrieval and anomaly scoring
  - Real-time visualization via dashboard

---

## Modeling Approach

### Forecasting Models

**SARIMA**
- Used for metrics with strong, stable seasonal patterns
- Well-suited for stationary or near-stationary signals
- High interpretability and control over seasonality

**Prophet**
- Used for metrics with:
  - Multiple seasonalities
  - Trend shifts
  - Irregular patterns
- Robust to missing data and outliers

**Model Selection**
- Metric-specific model choice based on EDA findings
- Emphasis on forecast stability over marginal accuracy gains

### Evaluation
- **MAPE** used as the primary metric
- Achieved **<10–12% MAPE** across CPU, memory, and storage forecasts
- Validated over rolling forecast windows to avoid leakage

---

## Anomaly Detection Strategy

### Residual-Based Detection
Instead of detecting anomalies directly on raw metrics:
- Forecast expected behavior
- Analyze **residuals (actual − predicted)**

This approach:
- Normalizes seasonality and trends
- Exposes subtle deviations hidden from static thresholds

### Detection Methods

**Isolation Forest**
- Detects non-linear and multivariate anomaly patterns in residuals
- Effective for bursty or non-Gaussian behavior

**Statistical Thresholds**
- Z-score / IQR-based limits on residual distributions
- Provides interpretability and guardrails

### Advantages Over Static Alerts
- Detects issues **2–3 days earlier** than threshold-based monitoring
- Reduces false positives during expected peak usage
- Captures silent degradations and abnormal workload shifts

---

## Tech Stack & Tools

- **Language**: Python
- **Data & EDA**: Pandas, NumPy, Matplotlib
- **Forecasting**: Statsmodels (SARIMA), Prophet
- **Anomaly Detection**: Scikit-learn (Isolation Forest)
- **APIs**: FastAPI
- **Visualization**: Streamlit
- **Modeling & Experimentation**: Modular pipelines for reproducibility

---

## Key Results & Impact

- **Forecast Accuracy**: <10–12% MAPE for 7–30 day horizons
- **Early Detection**: Anomalies detected 2–3 days earlier than static baselines
- **Operational Value**:
  - Proactive capacity planning
  - Reduced alert fatigue
  - Improved reliability signal quality
- **Scalability**: Designed to extend across multiple metrics and services

---

## Limitations & Failure Modes

- **Data Quality**:
  - Missing or irregular telemetry impacts forecast stability
- **Concept Drift**:
  - Sudden workload changes can degrade model accuracy
- **Univariate Modeling**:
  - Cross-metric dependencies (CPU ↔ memory) not yet captured
- **Cold Start**:
  - Limited historical data reduces forecast reliability

---

## Future Improvements

- Multivariate forecasting models for correlated resources
- Online / incremental learning to handle concept drift
- Dynamic threshold adaptation based on alert feedback
- Integration with autoscaling and capacity orchestration systems
- Cloud-native deployment (containerization, CI/CD, managed services)
- Alert routing and SRE incident workflow integration

---

## Intended Audience

- Platform Engineers
- Site Reliability Engineers (SREs)
- Cloud Infrastructure Teams
- Data Scientists working on time-series and observability systems

This system is designed as a foundation for predictive cloud reliability engineering, bridging the gap between raw telemetry and proactive operational intelligence.
