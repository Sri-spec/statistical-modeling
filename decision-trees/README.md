# Decision Trees & Random Forests for Crime Prediction

## 📋 Project Overview

This project applies regression tree models and random forest ensemble methods to predict crime rates based on socioeconomic factors. The analysis goes beyond just building accurate models to interpret the results and extract meaningful insights about factors contributing to crime.

## 🎯 Objectives

1. Build regression tree model for crime rate prediction
2. Develop random forest ensemble model
3. Compare model performance (regression trees vs. random forests)
4. Interpret model results and identify key crime predictors
5. Extract actionable insights for policy implications

## 📊 Dataset

**Source**: US Crime Statistics (uscrime.txt)  
**Features**: Socioeconomic and demographic variables including:
- Population characteristics (M, So, Ed, Po1, Po2, etc.)
- Economic indicators
- Law enforcement metrics
- Target variable: Crime rate

## 🛠️ Methodology

### 1. Regression Tree Modeling

**Packages Used**: `rpart`, `tree`

**Approach**:
- Built decision tree using recursive partitioning
- Tuned complexity parameter (cp) to prevent overfitting
- Pruned tree for optimal interpretability vs. accuracy trade-off
- Visualized tree structure for easy interpretation

**Advantages**:
- Highly interpretable decision rules
- Handles non-linear relationships
- No assumptions about data distribution
- Identifies key splitting variables

### 2. Random Forest Ensemble

**Package**: `randomForest`, `caret`

**Approach**:
- Created ensemble of multiple decision trees
- Used bootstrapping and random feature selection
- Aggregated predictions across trees
- Assessed feature importance rankings

**Advantages**:
- Reduced overfitting compared to single trees
- Improved prediction accuracy
- Robust to outliers and noise
- Provides feature importance metrics

## 📈 Key Techniques

- **Regression trees**: Recursive binary splitting
- **Ensemble learning**: Bootstrap aggregating (bagging)
- **Feature importance**: Variable importance plots
- **Model comparison**: Performance metrics (RMSE, R²)
- **Hyperparameter tuning**: Number of trees, mtry, node size

## 🔧 Tools & Libraries

```r
library(rpart)         # Regression trees
library(tree)          # Tree-based models
library(randomForest)  # Random forest algorithm
library(caret)         # Machine learning framework
library(tidyverse)     # Data manipulation
```

## 📝 Files in This Directory

- `DecisionTree_LogisticRegression_uscrime.pdf` - Complete analysis with code, visualizations, and interpretations

## 💡 Key Insights

### Model Performance
- **Random forests** consistently outperformed single regression trees
- Ensemble methods provided more stable and accurate predictions
- Feature importance rankings were consistent across models

### Crime Predictors (Example Insights)
Based on model analysis:
1. **Police presence** (Po1, Po2) showed strong correlation with crime rates
2. **Economic factors** played significant role in crime prediction
3. **Educational attainment** (Ed) emerged as important protective factor

### Qualitative Takeaways
1. **Tree interpretability**: Single trees provide clear decision rules that stakeholders can understand
2. **Random forest power**: Ensemble methods sacrifice some interpretability for significantly better accuracy
3. **Feature engineering**: Variable transformations and interactions improved model performance
4. **Policy implications**: Identified actionable levers for crime reduction strategies

## 🎓 Learning Outcomes

✅ Understanding of tree-based algorithms (CART)  
✅ Ensemble learning and bootstrap aggregating  
✅ Model interpretation and feature importance analysis  
✅ Trade-offs between interpretability and accuracy  
✅ Real-world application to social science problems  
✅ Communication of technical results to non-technical stakeholders  

## 🔍 Model Comparison Summary

| Model | Interpretability | Accuracy | Overfitting Risk | Use Case |
|-------|------------------|----------|------------------|----------|
| Single Tree | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | High | Exploratory analysis |
| Random Forest | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | Low | Production predictions |

## 📧 Questions?

Feel free to reach out for discussions about tree-based models or crime analytics!

---

**Part of Statistical Modeling Portfolio** | [Back to Main README](../README.md)
