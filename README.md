# RCA: Root Cause Analysis of Microservice Systems with Telemetry Data

## Introduction
Modern microservices-based architectures are highly distributed, dynamic, and complex, which makes fault detection and root cause analysis (RCA) challenging.

Traditional rule-based monitoring frameworks such as **BARO**, **CIRCA**, **RANK**, and **CAUSAL** are often limited in handling:  
- Unknown anomalies  
- Cascading failures  
- Log inconsistencies  

These limitations lead to **delayed detection**, **reduced accuracy**, and **increased conflict** in decision-making during incident management.

---

## Drawbacks of Existing Systems

**Coverage Gap**  
- No NLP-based embedding of raw log text.  
- Misses semantic error context.  

**Temporal Ignorance**  
- Static Graph Neural Networks (GNNs) treat all edges equally.  
- Ignores ordering and timestamps.  

**Reconstruction-Only Anomaly Detection**  
- Autoencoder and isolation-forest methods are often not evaluated.  

**Explainability & Feedback**  
- Existing methods yield rankings but do not provide human-readable explanations or an operator feedback loop.  


---

## Objective
The project integrates advanced ML-based anomaly detection techniques to overcome existing limitations:

- **LogBERT**: Semantic log analysis and anomaly detection  
- **Graph Neural Networks (GNNs)**: Learning service dependency graphs and identifying cascading failures  
- **Autoencoders**: Unsupervised anomaly detection in high-dimensional telemetry data  

These models are embedded into the existing **decision engine** alongside rule-based modules to improve detection accuracy, coverage, and explainability.

---

## Block Diagram
The following diagram illustrates the system architecture and integration of ML models with existing rule-based modules:  

![Block Diagram](https://github.com/user-attachments/assets/1c8431f0-a06e-495c-a80d-485390fcfdbf)

---

## Workflow
The workflow of the proposed RCA system includes:  
1. Collecting telemetry and log data from microservices  
2. Semantic embedding of logs using LogBERT  
3. Building service dependency graphs with GNNs  
4. Detecting anomalies using autoencoders  
5. Integrating ML predictions with rule-based decision engine  
6. Providing ranked root cause candidates with human-readable explanations  

![Workflow](https://github.com/user-attachments/assets/dd9ea69c-fd2b-4dce-8c4c-41450098eb86)

---

## Key Features
- Enhanced anomaly detection with ML models  
- Detection of cascading failures in distributed microservices  
- Improved coverage and temporal awareness  
- Explainable RCA outputs with operator feedback loop  
- Integration with existing rule-based decision engines
