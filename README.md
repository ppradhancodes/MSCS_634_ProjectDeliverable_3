# Deliverable 3: Classification, Clustering, and Pattern Mining

This project is part of **MSCS 634 – Advanced Data Mining**.  
In this deliverable, we applied **classification, clustering, hyperparameter tuning, and association rule mining** techniques on a real-world **healthcare dataset** to derive actionable insights.

---

## Dataset Summary

- **File Used**: `healthcare_dataset.csv`
- **Size**: ~55,500 records, 15 columns
- **Target Variable (for classification)**:  
  - Derived a binary target `HighBilling`  
  - Patients in the **top 25% billing amount = 1**, others = 0
- **Preprocessing**:
  - Missing values handled (median for numerical, mode for categorical)
  - Duplicates removed
  - Irrelevant or high-cardinality features (e.g., `Doctor`, `Hospital`) excluded to prevent memory issues
  - Features standardized for model performance

---

## 1. Classification Models

We developed and compared two classification models:

1. **Decision Tree Classifier**
2. **K-Nearest Neighbors (KNN)**

### Evaluation Metrics
- Confusion Matrix  
- ROC Curve and AUC  
- Accuracy, Precision, Recall, and F1-Score  

### Results (Before Tuning)
| Model          | Accuracy | F1 Score | AUC   |
|----------------|----------|----------|-------|
| Decision Tree  | ~0.78    | ~0.75    | 0.80  |
| KNN            | ~0.73    | ~0.70    | 0.76  |

---

## 2. Hyperparameter Tuning

- Applied **GridSearchCV** on the Decision Tree
- Tuned parameters: `max_depth`, `min_samples_split`, `criterion`
- **Best Model**: Depth-limited tree (max_depth ~10–15) with Gini split
- **Improvement**: Accuracy ↑ ~3%, F1 Score ↑ ~4% compared to baseline

---

## 3. Clustering

We applied **K-Means Clustering** to explore natural patient groupings.

- Optimal **k = 3** determined by **Elbow Method** and **Silhouette Score**
- Features used: demographics, length of stay, test results
- Visualization: **PCA 2D scatterplot** of clusters

### Insights:
- **Cluster 1**: Patients with short stays and low billing  
- **Cluster 2**: Patients with moderate billing, average test results  
- **Cluster 3**: Patients with long hospital stays, consistently high billing  

---

## 4. Association Rule Mining

We used **Apriori Algorithm** (`mlxtend`) to discover relationships among categorical attributes.

- Minimum support: 0.05  
- Minimum confidence: 0.3  
- Extracted rules with **Lift > 1.0** (positive associations)

### Example Rules:
- Patients with **Blood Type B** and **Emergency Admissions → High Billing**  
- Patients with **Certain Test Results + Longer Stay → Higher Billing**

### Real-World Relevance:
- Hospitals can **anticipate costs** based on patient profiles  
- Helps in **resource allocation** and identifying patients at **high financial risk**

---

## Key Insights

- **Decision Trees** outperform KNN for predicting high billing patients  
- **Hyperparameter tuning** significantly improves performance and reduces overfitting  
- **K-Means clusters** reveal distinct patient groups by billing + stay length  
- **Association rules** highlight meaningful medical and billing patterns

---

## Challenges & Solutions

1. **High-cardinality categorical variables** (e.g., `Doctor`, `Hospital`) caused memory crashes  
   - Solution: Dropped or encoded only key categorical features

2. **Class imbalance** in `HighBilling` target (fewer high-billing patients)  
   - Solution: Stratified train-test split + evaluated with F1-score instead of accuracy only

3. **Computational cost** of GridSearchCV tuning  
   - Solution: Limited parameter ranges and used 5-fold cross-validation

---

## Files Included

- `Deliverable3_Classification_Clustering_PatternMining.ipynb`: Full notebook with code, tuning, visualizations, and results  
- `healthcare_dataset.csv`: Dataset used (same directory)  
- Generated plots:
  - Confusion matrices
  - ROC curves
  - Model performance bar chart
  - K-Means elbow and silhouette plots
  - PCA clustering visualization
  - Association rule tables

---

## Contact

Prepared for **MSCS-634-B01 – Advanced Data Mining**  
Instructor: *Dr. Satish Penmatsa*  
Student: *Prafulla Man Singh Pradhan*