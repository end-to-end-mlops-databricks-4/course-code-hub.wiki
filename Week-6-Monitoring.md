---
layout: default
title: Lecture 6 - Model Monitoring & Drift Detection
---

# Lecture 6: Model Monitoring & Drift Detection

## Overview

This lecture covers the implementation of a comprehensive monitoring pipeline for house price prediction models, including drift detection and alerting mechanisms.

## House Price Monitoring Pipeline

Below is an overview of the key scripts and their functionalities for creating a monitoring pipeline for our use case.

## Scripts Overview

### 1. Create Monitoring Data

**`notebooks/week6.01_create_monitoring_table.py`**

This script generates synthetic data for model inference and introduces intentional data drift to see drift monitoring.

#### Key Features:

**Data Loading:**
- Loads existing train and test datasets from the catalog
- Uses a Random Forest model to identify the most important features influencing house prices

**Synthetic Data Generation:**
- Creates two types of synthetic datasets:
  - **Skewed dataset**: Introduces data drift by modifying features like OverallQual and GrLivArea
- Generates unique IDs and adds UTC timestamps to the data

**Data Storage and Feature Updates:**
- Saves synthetic dataset to the tables: `inference_set_skewed`
- Updates the feature store table `house_features` with new synthetic records
- Triggers a pipeline update to refresh the online feature store

**Endpoint Testing:**
- Sends requests to the endpoint in two phases:
  1. **Test Set**: Simulates normal conditions
  2. **Skewed Data**: Mimics data drift over a period of 20-30 minutes

### 2. Create Monitoring Alerts

**`notebooks/week6.02_create_alert.py`**

## Key Concepts

### A/B Testing Components
1. **Control Group**: Baseline model performance
2. **Treatment Group**: New model variant
3. **Success Metrics**: Business and technical KPIs
4. **Statistical Tests**: Significance testing methods

### Monitoring Dimensions
- **Model Performance**: Accuracy, precision, recall, F1-score
- **Data Quality**: Missing values, outliers, schema changes
- **Infrastructure**: Latency, throughput, error rates
- **Business Impact**: Revenue, conversion, user satisfaction

### Drift Types
- **Data Drift**: Input data distribution changes
- **Concept Drift**: Target variable relationship changes
- **Model Drift**: Model performance degradation
- **Prediction Drift**: Output distribution changes

## Deliverable
Implement comprehensive monitoring and A/B testing:
1. Implement monitoring dashboard

