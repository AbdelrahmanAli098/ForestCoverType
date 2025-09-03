# ForestCoverType
Forest Cover Type Prediction
## 📌 Overview
This project focuses on predicting forest cover types based on cartographic variables from the **UCI Forest CoverType dataset**.  
The task is a **multi-class classification problem** with 7 different cover types as target classes.  
The project applies multiple machine learning models, compares their performance, and evaluates the effect of hyperparameter tuning.

---

## 📊 Dataset
- **Source:** UCI Machine Learning Repository – Forest CoverType dataset  
- **Features:** 55 integral variables (elevation, slope, soil type, wilderness area, etc.)  
- **Target:** 7 forest cover types (categorical classes)  

---

## ⚙️ Methodology
1. **Data Preprocessing**
   - Loaded dataset, identified features and target variable.
   - Train-test split applied.
   - Addressed feature importance for model interpretability.

2. **Models Implemented**
   - **Decision Tree Classifier**
   - **Random Forest Classifier**
   - **XGBoost Classifier**
   - Models were trained both **without tuning** and with **hyperparameter optimization** using `RandomizedSearchCV`.

3. **Evaluation Metrics**
   - Accuracy
   - Precision, Recall, F1-score (per class and weighted average)
   - Confusion Matrices
   - Feature Importance visualizations

---

## 📈 Results

| Model                  | Accuracy |
|-------------------------|----------|
| Decision Tree           | 93.9%    |
| Decision Tree (Tuned)   | 94.3%    |
| Random Forest           | 95.3%    |
| Random Forest (Tuned)   | 96.0%    |
| XGBoost                 | 86.9%    |
| XGBoost (Tuned)         | **96.8%** |

- **Best Model:** Tuned **XGBoost Classifier** achieving **96.8% accuracy** on the test set.  
- Random Forest also performed strongly, achieving **96.0% accuracy** after tuning.  
- Feature importance analysis highlighted **elevation and soil type** as top predictors of cover type.

---

## 📊 Visualizations
- Confusion Matrices for all models  
- Top 10 Feature Importances for Decision Tree, Random Forest, and XGBoost  
- Comparative performance plots  

---

## ✅ Conclusion
- Hyperparameter tuning significantly improved performance, especially for XGBoost (from 86.9% → 96.8%).  
- Ensemble models (Random Forest, XGBoost) consistently outperformed single Decision Trees.  
- Feature importance analysis provided interpretability for environmental decision-making.  

---

## 💻 Technologies Used
- **Python**  
- **scikit-learn** (Decision Tree, Random Forest, metrics, hyperparameter tuning)  
- **XGBoost**  
- **Pandas, NumPy** (data preprocessing)  
- **Seaborn, Matplotlib** (visualizations)
