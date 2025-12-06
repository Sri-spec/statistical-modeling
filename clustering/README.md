# K-Means Clustering & Cross-Validation

## 📋 Project Overview

This project demonstrates the application of K-Nearest Neighbors (KNN) classification with cross-validation and K-Means clustering on credit card approval data. The goal is to build a robust classifier that can predict credit card approval decisions while avoiding overfitting through proper validation techniques.

## 🎯 Objectives

1. Build a KNN classifier using cross-validation
2. Implement data splitting (training, validation, test sets)
3. Apply K-Means clustering algorithm
4. Evaluate and compare model performance
5. Select optimal hyperparameters (k value for KNN)

## 📊 Dataset

**Source**: Credit card approval data  
**Observations**: 654 instances  
**Features**: 11 variables (V1-V11)  
- Demographic information (age, employment status, etc.)
- Financial indicators
- Binary outcome variable (approved/denied)

## 🛠️ Methodology

### 1. K-Nearest Neighbors (KNN) Classification

**Approach**:
- Implemented KNN classifier using `kknn` package
- Tested various values of k (number of neighbors)
- Used cross-validation to select optimal k

**Cross-Validation**:
- K-fold cross-validation to assess model generalization
- Prevented overfitting by validating on unseen data
- Measured accuracy across different folds

### 2. Data Splitting Strategy

**Three-way split**:
- **Training Set**: Model building and parameter learning
- **Validation Set**: Hyperparameter tuning and model selection
- **Test Set**: Final unbiased performance evaluation

### 3. K-Means Clustering

**Implementation**:
- Applied K-Means algorithm to discover natural groupings in data
- Determined optimal number of clusters
- Analyzed cluster characteristics

## 📈 Key Techniques

- **Cross-validation**: K-fold CV to estimate model performance
- **Data preprocessing**: Handling missing values, scaling features
- **Model selection**: Comparing different k values for KNN
- **Performance metrics**: Accuracy, confusion matrix
- **Unsupervised learning**: K-Means clustering

## 🔧 Tools & Libraries

```r
library(kknn)      # K-Nearest Neighbors
library(caret)     # Machine learning workflow
library(class)     # Classification functions
```

## 📝 Files in This Directory

- `Crossvalidation_splitting_KMeans_HW2.pdf` - Full analysis report with R code, results, and interpretations

## 💡 Key Insights

1. **Cross-validation importance**: Proper validation prevents overfitting and provides realistic performance estimates
2. **Data splitting trade-offs**: Balance between having enough training data and sufficient validation/test sets
3. **k value selection**: Optimal k depends on data characteristics; too small = overfitting, too large = underfitting
4. **Clustering reveals patterns**: K-Means identified natural customer segments in credit data

## 🎓 Learning Outcomes

✅ Understanding of cross-validation principles and implementation  
✅ Practical experience with data splitting strategies  
✅ Hands-on KNN classification with hyperparameter tuning  
✅ Clustering analysis for pattern discovery  
✅ Model evaluation and performance assessment  

## 📧 Questions?

Feel free to reach out if you have questions about this analysis!

---

**Part of Statistical Modeling Portfolio** | [Back to Main README](../README.md)
