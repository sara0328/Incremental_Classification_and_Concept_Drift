# 🌊 Incremental Classification & Concept Drift Detection

Machine learning project focused on **incremental learning** and **concept drift detection** using data streams (River).
The goal is to analyze how adaptive classifiers respond to non-stationary behavior over time.

## 🎯 Objective
- Process data streams with **online** algorithms.
- Detect and analyze **concept drift** and **data drift**.
- Compare adaptive models vs. a traditional batch classifier.

## ⚙️ Methodology
- Incremental classifiers: **HAT**, **HDT**, **EFDT** (River)
- Batch baseline: Decision Tree (Scikit-learn, temporal split 70/30)
- Drift detectors: **DDM**, **EDDM**, **HDDM_A/W**, **Page-Hinkley**, **ADWIN**, **KSWIN**
- Evaluation: prequential metrics and comparative tables/plots

## 🧰 Tech Stack
Python · River · Scikit-learn · Pandas · NumPy · Matplotlib · Seaborn