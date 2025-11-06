⚙️ Project Overview

The project covers the entire pipeline of clinical data preprocessing, feature curation, model benchmarking, and interpretability, with a strong focus on clinical validity and reproducibility.

The main stages are:

Data Preprocessing and Cleaning

LOINC-Based Feature Standardization

Clinical Threshold Label Generation

Label-Leakage Prevention and Feature Filtering

Model Training and Benchmarking

Evaluation and Visualization

Explainability and Interpretation

Each step is structured and well-documented to ensure clarity, reproducibility, and compliance with real-world medical data handling standards.


🧩 Step 1: Data Preprocessing

Raw laboratory data often contains missing values, unit inconsistencies, and redundant test identifiers.
The preprocessing step ensures a clean, clinically usable dataset.

Key actions:

Removed incomplete and duplicate records.

Standardized laboratory measurement units (e.g., mg/dL, mmol/L, U/L).

Handled missing values using median imputation within clinical ranges.

Trimmed outliers based on physiological limits (e.g., ALT < 1000 U/L).

Retained only relevant numeric biomarker fields.

This step produced a harmonized and noise-free dataset for downstream modeling.
🧬 Step 2: LOINC-Based Feature Standardization

To ensure interoperability and medical relevance, all raw test codes were mapped to standard LOINC identifiers (Logical Observation Identifiers Names and Codes).
This unifies heterogeneous lab formats from different diagnostic centers into consistent biomarker groups such as:

Liver Function Tests (ALT, AST, ALP, Bilirubin)

Renal Function Tests (Creatinine, Urea, eGFR)

Lipid Profile (HDL, LDL, Triglycerides, Cholesterol)

Thyroid Profile (TSH, T3, T4)

Complete Blood Count (RBC, Hemoglobin, Platelets)

After mapping, over 500+ raw test identifiers were reduced to ~60 standardized biomarkers.

🩸 Step 3: Clinical Threshold–Based Labeling

Binary disease labels were derived using established clinical thresholds for key biomarkers.
This ensured that labels reflected true diagnostic logic, not arbitrary values.

Examples:

Diabetes: Fasting Glucose > 126 mg/dL or HbA1c > 6.5%

Liver Dysfunction: ALT/AST > 40 U/L or Bilirubin > 1.2 mg/dL

Renal Impairment: eGFR < 60 mL/min or Creatinine > 1.3 mg/dL

Dyslipidemia: LDL > 130 mg/dL or Triglycerides > 150 mg/dL

This produced four binary outcome variables, each representing a disease category.

🚫 Step 4: Label-Leakage Prevention

To simulate real-world screening (not diagnosis), any biomarker directly used in defining the label (e.g., glucose for diabetes) was excluded from the training features.
This ensures the model learns correlated physiological patterns rather than trivial thresholds.

Leakage checks included:

Removing directly diagnostic biomarkers.

Eliminating derived or repeated features (e.g., eGFR + Creatinine).

Removing text-based flags or derived ratios.

Manual verification using medical domain rules.

This step guaranteed clinically valid and realistic evaluation.

🧠 Step 5: Model Training

Three supervised learning models were benchmarked:

Logistic Regression — interpretable baseline

XGBoost — gradient boosting ensemble model

TabNet — deep neural network designed for tabular data

Each disease was trained as an independent binary classification task.
The data was split 80–20 (train–test) using stratified sampling to preserve class balance.
All experiments used a fixed random seed for reproducibility.

📈 Step 6: Model Evaluation

Models were evaluated using clinically relevant metrics:

ROC–AUC (primary metric)

Accuracy, Precision, Recall, and F1-score

Classification Reports for all disease categories
📊 Step 7: Visualization and Explainability

To interpret and visualize model behavior, multiple plots were generated:

Combined ROC Curve: Comparing all models across diseases (combined_roc.png)

Precision–Recall Curves: Highlighting performance under class imbalance

Feature Importance Plots: Using SHAP values for XGBoost

TabNet Attention Maps: Visualizing feature relevance in deep models

Heatmaps: Showing correlation between key biomarkers and disease outcomes

Confusion Matrices: For detailed error pattern analysis

These visualizations support transparency and clinical interpretability of model predictions.

🧾 Results Summary

XGBoost achieved ROC–AUC up to 0.968 (dyslipidemia, liver dysfunction).

TabNet captured nonlinear multi-biomarker interactions effectively.

Logistic Regression remained highly interpretable and reliable as a baseline.

Feature importance consistently aligned with known clinical risk indicators.

Together, the results establish the viability of AI-based lab-only screening systems in Indian healthcare environments.

🚀 Future Work

Temporal Modeling: Integrate longitudinal lab trajectories.

Multimodal Fusion: Combine lab data with clinical notes and EMR data.

Federated Learning: Enable privacy-preserving multi-hospital model training.

Bias and Fairness Audits: Evaluate across age, gender, and demographic strata.

Real-World Deployment: Build a clinical risk scoring dashboard for lab use.
