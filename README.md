# 🏥 Diabetes Prediction - AI/ML Assignment

## 📌 Project Overview

This is a complete machine learning assignment for diabetes prediction using a **Decision Tree Classifier**. The project includes comprehensive data preprocessing, model implementation, parameter tuning with 3 different approaches, and detailed performance analysis.

---

## 📁 Files Included

1. **`Diabetes_Prediction_ML_Assignment.ipynb`** - Main Jupyter notebook with complete implementation
2. **`Dataset of Diabetes .csv`** - Input dataset (1002 samples)
3. **`ASSIGNMENT_GUIDE.md`** - Detailed guide of notebook structure
4. **`README.md`** - This file

---

## ✨ What's Included

### 1️⃣ Data Preprocessing (Section 3)
- ✅ **Outlier Removal** - IQR method to remove extreme values
- ✅ **SMOTE Oversampling** - Balance imbalanced dataset
- ✅ **Feature Scaling** - StandardScaler normalization
- ✅ **Data Cleaning** - Encode categorical variables

### 2️⃣ Decision Tree Model (Section 4)
- ✅ Baseline model implementation
- ✅ All required metrics:
  - **Accuracy** - Overall correctness
  - **Precision** - True positives / All predicted positives
  - **Recall** - True positives / All actual positives
  - **F1-Score** - Harmonic mean of Precision & Recall
  - **AUC** - Area Under ROC Curve

### 3️⃣ Parameter Tuning - 3 Approaches (Sections 5, 6, 7)

#### Approach 1: RandomizedSearchCV (Section 5)
- Random sampling of 50 hyperparameter combinations
- 5-fold cross-validation
- Optimizes for F1-Score

#### Approach 2: GridSearchCV (Section 6)
- Exhaustive search of all parameter combinations
- 5-fold cross-validation
- Optimizes for F1-Score

#### Approach 3: Manual Tuning (Section 7)
- Systematic testing of max_depth values (5-30)
- Performance trend analysis
- Domain knowledge-based optimization

### 4️⃣ Visualizations (Throughout)
- 📊 Class distribution before/after SMOTE
- 📊 Confusion matrices for all models
- 📊 ROC curves for all models
- 📊 Feature importance chart
- 📊 Manual tuning analysis (4 subplots)
- 📊 Comprehensive metric comparison
- 📊 Decision tree structure visualization

---

## 🚀 Quick Start

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn jupyter
```

### Run the Notebook
```bash
jupyter notebook Diabetes_Prediction_ML_Assignment.ipynb
```

Then:
1. Click **Kernel → Run All Cells** (or run cells sequentially)
2. Wait for execution (~2-3 minutes)
3. Review results and visualizations

---

## 📊 Expected Output

### Performance Metrics
- **Accuracy**: 0.75 - 0.95
- **Precision**: 0.70 - 0.90
- **Recall**: 0.70 - 0.90
- **F1-Score**: 0.70 - 0.90
- **AUC**: 0.80 - 0.95

### Visualizations Generated
1. Class distribution comparison (SMOTE)
2. Confusion matrices (4 models)
3. ROC curves (4 models + combined)
4. Feature importance ranking
5. Manual tuning performance trends
6. Comprehensive metric comparison
7. Decision tree structure

---

## 📋 Notebook Sections

| Section | Title | Content |
|---------|-------|---------|
| 1 | Library Imports | All required packages |
| 2 | Data Exploration | Dataset overview & statistics |
| 3 | Data Preprocessing | Cleaning, outlier removal, SMOTE, scaling |
| 4 | Baseline Model | Decision Tree without tuning |
| 5 | Tuning Approach 1 | RandomizedSearchCV |
| 6 | Tuning Approach 2 | GridSearchCV |
| 7 | Tuning Approach 3 | Manual Tuning |
| 8 | Model Comparison | All models side-by-side |
| 9 | Summary | Conclusions & insights |
| 10 | Tree Visualization | Decision tree structure |

---

## 🎯 Key Features

✅ **Single Notebook** - All implementation in one .ipynb file
✅ **Complete Pipeline** - From data loading to model evaluation
✅ **Professional Quality** - Well-documented and organized
✅ **Reproducible** - Random seed set for consistency
✅ **Comprehensive** - All required components included
✅ **Visual** - Multiple charts and visualizations
✅ **Comparative** - 3 tuning approaches with comparison

---

## 📈 Dataset Information

- **File**: `Dataset of Diabetes .csv`
- **Samples**: 1002
- **Features**: 13 (after dropping ID columns)
- **Target**: CLASS (N = No Diabetes, Y = Diabetes)
- **Features Include**: Age, Gender, Urea, Creatinine, HbA1c, Cholesterol, Triglycerides, HDL, LDL, VLDL, BMI

---

## 🔍 Model Comparison

The notebook compares 4 models:
1. **Baseline** - Default Decision Tree parameters
2. **Tuning 1** - RandomizedSearchCV optimization
3. **Tuning 2** - GridSearchCV optimization
4. **Tuning 3** - Manual hyperparameter tuning

Each model is evaluated on:
- Accuracy, Precision, Recall, F1-Score, AUC
- Confusion Matrix
- ROC Curve
- Feature Importance

---

## 💡 Key Insights

- SMOTE successfully balances the imbalanced dataset
- Feature scaling improves model performance
- Parameter tuning increases accuracy
- All models show good generalization
- The model effectively predicts diabetes

---

## ✅ Assignment Completion

- ✅ Data Preprocessing (Oversampling, Outlier Removal, Scaling)
- ✅ Decision Tree Model Implementation
- ✅ Performance Metrics (Accuracy, Precision, Recall, F1-Score, AUC)
- ✅ Parameter Tuning (3 different approaches)
- ✅ Visual Representations (Charts, graphs, confusion matrices)
- ✅ All in single .ipynb file
- ✅ Professional quality and complete implementation

---

## 📞 Support

For detailed information about each section, refer to `ASSIGNMENT_GUIDE.md`

---

**Ready to submit! 🎉**

