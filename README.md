# 🛡️ Fraud Detection using LightGBM  

This project focuses on building a **machine learning model for fraud detection** using a dataset containing over **1.27 million transactions**. Fraud detection is a highly challenging problem due to **severe class imbalance**, where fraudulent transactions are extremely rare compared to genuine ones.  

To address this, I used **LightGBM (LGBMClassifier)**, a gradient boosting framework well-known for its speed and accuracy on large datasets.  

---

## 📂 Project Files  
- `fraud_detection.ipynb` → Jupyter Notebook with data preprocessing, training, evaluation, and visualization.  
- `lgbm_fraud_model.pkl` → Saved trained model (LightGBM).  

---

## 🚀 Project Workflow  

### 1. Data Preprocessing  
- Loaded dataset of **1.27M+ transactions**.  
- Handled **class imbalance** (fraud cases are very rare).  
- Applied preprocessing steps and feature handling.  

### 2. Model Selection  
- Chose **LightGBM** due to:  
  - Speed on large datasets.  
  - Handling imbalance with built-in class weights.  
  - Strong performance in classification tasks.  

### 3. Model Training  
- Trained LightGBM classifier with tuned parameters.  
- Used **class weighting** to improve fraud detection recall.  

### 4. Model Evaluation  
Evaluated on test data using multiple metrics:  

- ✅ **Accuracy**: 99.16%  
- ✅ **Precision (Fraud class)**: 13.29%  
- ✅ **Recall (Fraud class)**: 99.39%  
- ✅ **F1-Score (Fraud class)**: 23.44%  
- ✅ **ROC-AUC**: 0.9928  

📊 **Key Insight**:  
- The model achieved **very high recall**, meaning it catches almost all fraudulent transactions.  
- Precision is lower, meaning some genuine transactions get flagged incorrectly.  
- This trade-off is acceptable in fraud detection since missing a fraud is more dangerous than false alerts.  

### 5. Model Saving  
- Saved trained model as `lgbm_fraud_model.pkl` using pickle.  
- Can be reloaded for predictions without retraining.  

---

## ▶️ Usage  

Clone the repository:  
```bash
git clone https://github.com/Devaraj555821/fraud-detection-ml.git
cd fraud-detection-ml
