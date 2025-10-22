📄 Project Overview

This project performs a complete end-to-end data analytics workflow on the Kaggle Stroke Prediction Dataset (~5,110 records), which combines demographic, clinical, and lifestyle factors to assess stroke risk.
It explores how data-driven models can support early detection and prevention of strokes, the second leading cause of death globally.

🎯 Objectives

Identify and visualize key stroke risk factors.

Build predictive models to estimate stroke likelihood.

Compare the performance of multiple supervised learning algorithms.

Prescribe actionable recommendations (e.g., BMI or glucose control) to reduce predicted risk.

⚙️ Workflow & Methodology

Data Preprocessing

Handled missing BMI values via mean imputation.

Preserved “Unknown” in smoking status (~30%) to avoid bias.

One-hot encoded categorical variables; applied Z-score scaling on numerical ones.

Used SMOTE for class imbalance (≈5% stroke cases).

Analytical Phases

Descriptive Analysis – Understanding data distributions and central tendencies.

Diagnostic Analysis – Identifying key correlations and statistical dependencies.

Predictive Analysis – Comparing Logistic Regression, SVM, Random Forest, and XGBoost.

Prescriptive Analysis – Optimizing modifiable risk factors using Differential Evolution.

Model Evaluation

Model	             Precision (Stroke=1) 	Recall (Stroke=1)	  F1	  Accuracy
XGBoost	              0.15	               0.22	              0.18  	0.90
Random Forest   	    0.13	               0.26             	0.18	  0.88
Logistic Regression 	0.13	               0.72	              0.22	  0.75
SVM	                  0.18	               0.42	              0.21	  0.81

Best Model: XGBoost (highest accuracy, strong generalization)

Best Recall: Logistic Regression (effective for screening use)

Prescriptive Analysis

Tuned XGBoost integrated with optimization to minimize stroke risk via:

BMI and Glucose Level adjustments

Hypertension control

Smoking cessation strategies

📊 Key Insights

Age, Heart Disease, and Smoking Status are the most dominant stroke predictors.

Despite achieving 90% accuracy, class imbalance remains a limitation.

Results emphasize the potential of AI-assisted medical screening tools when carefully calibrated.

⚠️ Limitations

Class imbalance leads to misleading accuracy if untreated.

Data lacks temporal and causal relationships.

Clinical validation is necessary before real-world deployment.

🚀 Future Work

Model calibration and cost-sensitive learning.

Integration into a clinical decision-support dashboard.

External validation with real patient cohorts.

🧩 Tech Stack

Python, pandas, NumPy, scikit-learn, XGBoost, matplotlib, seaborn, imbalanced-learn
