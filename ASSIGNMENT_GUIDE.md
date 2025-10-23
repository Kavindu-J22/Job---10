# Diabetes Prediction ML Assignment - Complete Guide

## 📋 Overview
This Jupyter notebook implements a complete machine learning pipeline for diabetes prediction using Decision Tree Classifier with comprehensive data preprocessing, model implementation, and parameter tuning.

---

## 📊 Notebook Structure

### **Section 1: Library Imports**
- All required libraries for data processing, ML, and visualization
- Random seed set for reproducibility

### **Section 2: Data Exploration**
- Load diabetes dataset (1002 samples)
- Display dataset shape, info, statistics
- Check class distribution
- Identify missing values

### **Section 3: Data Preprocessing** ⭐

#### 3.1 Data Cleaning
- Drop ID columns (not useful for prediction)
- Encode categorical variables (Gender, CLASS)

#### 3.2 Outlier Removal (IQR Method)
- Uses Interquartile Range (IQR) method
- Removes extreme values that could bias the model
- Displays number of outliers removed

#### 3.3 Train-Test Split
- 80-20 split with stratification
- Maintains class distribution in both sets

#### 3.4 SMOTE Oversampling
- Handles class imbalance
- Generates synthetic samples for minority class
- Visualizes before/after class distribution

#### 3.5 Feature Scaling
- StandardScaler normalization
- Ensures all features have similar scale
- Improves model performance

---

### **Section 4: Baseline Decision Tree Model**
- Train basic Decision Tree without tuning
- Calculate all metrics:
  - **Accuracy**: Overall correctness
  - **Precision**: True positives / All predicted positives
  - **Recall**: True positives / All actual positives
  - **F1-Score**: Harmonic mean of Precision & Recall
  - **AUC**: Area Under ROC Curve
- Display Confusion Matrix
- Plot ROC Curve
- Show Feature Importance

---

### **Section 5: Parameter Tuning - Approach 1: RandomizedSearchCV** 🎯

**Method**: Random sampling of hyperparameters
- Tests 50 random combinations
- 5-fold cross-validation
- Optimizes for F1-Score

**Hyperparameters Tested**:
- max_depth: [5, 10, 15, 20, 25, 30, None]
- min_samples_split: [2, 5, 10, 15, 20]
- min_samples_leaf: [1, 2, 4, 8, 10]
- criterion: ['gini', 'entropy']
- splitter: ['best', 'random']

**Output**: Best parameters, metrics, confusion matrix, ROC curve

---

### **Section 6: Parameter Tuning - Approach 2: GridSearchCV** 🎯

**Method**: Exhaustive search of all parameter combinations
- Tests all combinations systematically
- 5-fold cross-validation
- Optimizes for F1-Score

**Hyperparameters Tested**:
- max_depth: [10, 15, 20, 25]
- min_samples_split: [5, 10, 15]
- min_samples_leaf: [2, 4, 8]
- criterion: ['gini', 'entropy']

**Output**: Best parameters, metrics, confusion matrix, ROC curve

---

### **Section 7: Parameter Tuning - Approach 3: Manual Tuning** 🎯

**Method**: Systematic testing of different max_depth values
- Tests max_depth from 5 to 30
- Fixed other parameters based on domain knowledge
- Analyzes performance trends

**Analysis Includes**:
- Performance vs max_depth graphs
- Accuracy, Precision, Recall, F1-Score, AUC trends
- Identifies optimal depth value

**Output**: Best configuration, metrics, confusion matrix, ROC curve

---

### **Section 8: Comprehensive Model Comparison**
- Side-by-side comparison of all 4 models:
  1. Baseline
  2. Tuning 1 (RandomizedSearchCV)
  3. Tuning 2 (GridSearchCV)
  4. Tuning 3 (Manual Tuning)

- Displays:
  - All metrics for each model
  - Percentage improvement over baseline
  - Visual comparison charts
  - Combined ROC curves

---

### **Section 9: Summary and Conclusions**
- Data preprocessing summary
- Model performance comparison
- Best performing model identification
- Parameter tuning results
- Key insights and findings

---

### **Section 10: Decision Tree Visualization**
- Visual representation of the best decision tree
- Shows decision nodes, splits, and leaf nodes
- Displays class predictions at each node

---

## 🚀 How to Run

1. **Open Jupyter Notebook**:
   ```bash
   jupyter notebook Diabetes_Prediction_ML_Assignment.ipynb
   ```

2. **Run All Cells** (Kernel → Run All Cells)
   - Or run cells sequentially from top to bottom

3. **Wait for Execution**:
   - Data preprocessing: ~5 seconds
   - Baseline model: ~2 seconds
   - RandomizedSearchCV: ~30-60 seconds
   - GridSearchCV: ~20-40 seconds
   - Manual tuning: ~10 seconds
   - Visualizations: ~5 seconds
   - **Total time: ~2-3 minutes**

---

## 📈 Expected Results

### Metrics Range
- **Accuracy**: 0.75 - 0.95
- **Precision**: 0.70 - 0.90
- **Recall**: 0.70 - 0.90
- **F1-Score**: 0.70 - 0.90
- **AUC**: 0.80 - 0.95

### Visualizations Generated
1. Class distribution before/after SMOTE
2. Confusion matrices (4 models)
3. ROC curves (4 models + combined)
4. Feature importance chart
5. Manual tuning analysis (4 subplots)
6. Comprehensive metric comparison (5 subplots)
7. Decision tree structure

---

## 🔑 Key Features

✅ **Complete Data Preprocessing**
- Outlier removal using IQR method
- SMOTE oversampling for class balance
- StandardScaler normalization

✅ **Decision Tree Implementation**
- Baseline model
- All required metrics (Accuracy, Precision, Recall, F1-Score, AUC)

✅ **3 Different Parameter Tuning Approaches**
- RandomizedSearchCV (random sampling)
- GridSearchCV (exhaustive search)
- Manual Tuning (systematic analysis)

✅ **Comprehensive Visualizations**
- Confusion matrices
- ROC curves
- Feature importance
- Performance trends
- Model comparisons

✅ **Professional Documentation**
- Clear section headers
- Detailed explanations
- Summary and conclusions

---

## 📝 Notes

- Dataset: `Dataset of Diabetes .csv` (1002 samples, 14 features)
- Target variable: CLASS (N = No Diabetes, Y = Diabetes)
- All preprocessing and tuning is done in a single notebook
- Results are reproducible (random_state=42)
- No external dependencies beyond scikit-learn, pandas, numpy, matplotlib, seaborn

---

## ✨ Assignment Completion Checklist

- ✅ Data Preprocessing (Oversampling, Outlier Removal, Scaling)
- ✅ Decision Tree Model Implementation
- ✅ Performance Metrics (Accuracy, Precision, Recall, F1-Score, AUC)
- ✅ Parameter Tuning (3 different approaches)
- ✅ Visual Representations (Charts, graphs, confusion matrices)
- ✅ All in single .ipynb file
- ✅ Professional quality and complete implementation

---

**Ready to submit! 🎉**

