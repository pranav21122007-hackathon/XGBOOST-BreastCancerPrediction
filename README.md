# ✨ Cancer Classification using XGBoost

This project implements a machine learning pipeline using **XGBoost Classifier** to predict and classify tumors as benign or malignant based on cytological features.

##    Dataset
The model is trained on a clinical breast cancer dataset containing structural and cytological metrics:
- **Sample Size:** 683 instances
- **Features (10):** Clump Thickness, Uniformity of Cell Size, Uniformity of Cell Shape, Marginal Adhesion, Single Epithelial Cell Size, Bare Nuclei, Bland Chromatin, Normal Nucleoli, Mitoses, and Sample Code Number (ID).
- **Target variable:** `Class` (Benign vs Malignant)

## ⚙   Pipeline Steps
1. **Data Preprocessing:** Splitting features ($X$) and targets ($Y$), and performing an 80/20 Train/Test partition.
2. **Model Training:** Training an extreme gradient boosted decision tree classifier (`XGBClassifier`).
3. **Evaluation:** Assessing performance via Confusion Matrix, Accuracy metrics, and K-Fold Cross-Validation ($k=10$).
4. **Visualization:** Plotting the sequential individual decision trees to understand decision splits.

##    Model Performance
- **Holdout Test Accuracy:** ~`97.81%`
- **10-Fold Cross Validation Score:** ~`96.71%`
