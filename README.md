# Statistical Modeling & Predictive Analytics Portfolio

A collection of statistical modeling projects demonstrating various analytical techniques including regression analysis, clustering, time series forecasting, and machine learning algorithms. These projects were completed as part of Georgia Tech's Master of Analytics (OMSA) program coursework in ISYE 6501 (Introduction to Analytics Modeling).

## 📊 Project Overview

This repository showcases hands-on applications of statistical modeling techniques to solve real-world problems using R and various statistical packages.

### Technologies Used
- **Language**: R
- **Key Libraries**: `caret`, `rpart`, `randomForest`, `tree`, `kknn`, `kernlab`, `tidyverse`
- **Techniques**: Cross-validation, regression trees, random forests, K-means clustering, exponential smoothing, time series analysis

---

## 📁 Repository Structure

```
statistical-modeling/
├── clustering/              # K-Means clustering and cross-validation
├── decision-trees/          # Regression trees and random forests
├── exponential-smoothing/   # Time series forecasting with exponential smoothing
├── time-series/            # Time series analysis
└── README.md               # This file
```

---

## 🎯 Projects

### 1. **Clustering & Cross-Validation**
**File**: `clustering/Crossvalidation_splitting_KMeans_HW2.pdf`

**Objective**: Build K-Nearest Neighbors (KNN) classifier using cross-validation and data splitting techniques on credit card data.

**Key Techniques**:
- K-Nearest Neighbors (KNN) classification
- K-fold cross-validation
- Training/validation/test data splitting
- K-Means clustering algorithm
- Model performance evaluation

**Dataset**: Credit card approval data (654 observations, 11 features)

**Tools**: R packages - `kknn`, `caret`, `class`

---

### 2. **Decision Trees & Random Forests**
**File**: `decision-trees/DecisionTree_LogisticRegression_uscrime.pdf`

**Objective**: Predict crime rates using regression tree models and random forest ensemble methods on US crime statistics.

**Key Techniques**:
- Regression tree modeling (`rpart`, `tree`)
- Random forest ensemble learning
- Feature importance analysis
- Model interpretation and qualitative insights
- Hyperparameter tuning

**Dataset**: US crime data with socioeconomic factors

**Tools**: R packages - `rpart`, `randomForest`, `tree`, `caret`

**Key Insights**: Models identified significant predictors of crime rates and provided interpretable decision rules for policy implications.

---

### 3. **Exponential Smoothing**
**File**: `exponential-smoothing/Exponential_smoothing.pdf`

**Objective**: Apply exponential smoothing techniques for time series forecasting, including a real-world micro-credit banking application and Atlanta temperature analysis.

**Key Techniques**:
- Simple exponential smoothing
- Holt-Winters seasonal smoothing
- Alpha parameter tuning
- Trend and seasonality analysis
- Forecasting future values

**Applications**:
1. **Micro-Credit Capital Allocation**: Forecasting loan demand for women-owned micro-enterprises in India
2. **Climate Pattern Analysis**: Analyzing Atlanta summer temperature trends (1996-2015) to detect climate shifts

**Tools**: R packages - `forecast`, `smooth`, Holt-Winters method

**Key Insights**: Demonstrated how exponential smoothing can optimize capital resource allocation in social impact organizations.

---

### 4. **Time Series Analysis**
**Files**: `time-series/Time-series-analysis.pdf`, `time-series/Time-series-analysis.docx`

**Objective**: Analyze temporal patterns in sales data across different product categories.

**Key Techniques**:
- Time series decomposition
- Trend analysis
- Seasonal pattern identification
- Sales forecasting

**Dataset**: Sales data by category (Accessories, Bikes, Clothing, Components) over multiple years

**Tools**: Time series visualization and analysis in R

---

## 💡 Key Learnings

### Cross-Validation & Model Selection
- Implemented k-fold cross-validation to prevent overfitting
- Compared model performance using validation sets
- Understood trade-offs between bias and variance

### Ensemble Methods
- Random forests significantly improved prediction accuracy over single decision trees
- Feature importance rankings helped identify key predictive variables
- Ensemble methods provide robust predictions across different data conditions

### Time Series Forecasting
- Exponential smoothing effectively captures trends and seasonality
- Alpha parameter tuning is context-dependent and requires domain knowledge
- Historical patterns can inform resource allocation and planning decisions

### Real-World Applications
- Applied statistical techniques to social impact problems (micro-credit banking)
- Translated academic knowledge into actionable business insights
- Developed interpretable models for stakeholder communication

---

## 📈 Skills Demonstrated

✅ **Statistical Modeling**: Regression, classification, clustering  
✅ **Machine Learning**: KNN, decision trees, random forests, K-means  
✅ **Time Series Analysis**: Exponential smoothing, trend analysis, forecasting  
✅ **Model Validation**: Cross-validation, train/test splitting, performance metrics  
✅ **R Programming**: Data manipulation, visualization, statistical analysis  
✅ **Business Acumen**: Translating analytical findings into business recommendations  

---

## 🎓 Academic Context

These projects were completed as part of:
- **Course**: ISYE 6501 - Introduction to Analytics Modeling
- **Program**: Master of Analytics (OMSA)
- **Institution**: Georgia Institute of Technology
- **Focus**: Industrial and Systems Engineering applications of analytics

---

## 📧 Contact

**Srividhya G Ammanur**  
Master of Analytics Student, Georgia Tech  
📧 sammanur@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/srividhya-ammanur)  
💻 [GitHub](https://github.com/Sri-spec)

---

## 📝 Notes

- All analyses use reproducible R code
- Reports include detailed methodology, results, and interpretations
- Projects demonstrate progression from basic to advanced statistical techniques
- Focus on both technical accuracy and practical business applications

---

*Last Updated: December 2024*
