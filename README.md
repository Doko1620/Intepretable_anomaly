Project Overview

This project implements an end-to-end anomaly detection pipeline for financial transactions, with a strong emphasis on model explainability.
The goal is not only to detect anomalous or potentially fraudulent transactions, but also to explain why a transaction is flagged, enabling trust, auditability, and real-world deployment.

Traditional anomaly detection models often operate as black boxes. This project addresses that gap by integrating explainable AI (XAI) techniques to provide feature-level insights for every prediction.

Objectives

Detect anomalous transactions using unsupervised and semi-supervised models

Engineer meaningful behavioral and temporal features

Apply explainability techniques (SHAP) to interpret model decisions

Support fraud investigation, compliance, and forensic analysis

Models Used

Isolation Forest

Tree-based anomaly detection

Effective for high-dimensional data

Local Outlier Factor (LOF) (optional / experimental)

Density-based anomaly detection

Explainability

To overcome the black-box nature of anomaly detection models, this project uses:

SHAP (SHapley Additive exPlanations)

Global feature importance

Local explanations for individual transactions

Waterfall plots to show feature contribution to anomaly score