# Data Analytics Assignment 4

👨‍🎓 **Name**: Aravindhan Mohanraj  
🆔 **Roll Number**: DA25S006  


## 📌 Objective
  
This repository contains the implementation of **Assignment 4** for the course *DA5401*.  
The project tackles the **class imbalance problem** in fraud detection using the **Credit Card Fraud Detection Dataset**.  

This notebook focuses on handling class imbalance in datasets, specifically for fraud detection.
The primary goal is to explore and apply various resampling techniques such as:
- Clustering-Based Undersampling (CBU)
- Gaussian Mixture Model (GMM)-based Synthetic Sampling
- Other balancing strategies for fraud vs. legitimate transactions.

## OBJECTIVES:

1. **Dataset Overview**
   - Load and explore the Credit Card Fraud dataset
   - Analyze class distribution (Legitimate vs Fraud cases)

2. **Data Preprocessing**
   - Cleaning and preparing the dataset
   - Train-test splitting

3. **Class Imbalance Handling**
   - Clustering-Based Undersampling (CBU) on majority class
   - GMM-based synthetic sampling for minority class
   - Creation of a balanced dataset

4. **Model Training & Evaluation**
   - Training models on original vs. balanced data
   - Comparing performance metrics (Precision, Recall, F1, AUC)

5. **Conclusion**
   - Insights on the effectiveness of rebalancing techniques

## File Structure
```
DA_Assignment_4.ipynb   # Main notebook (assignment implementation)
README.md            # Documentation
creditcard.csv       # Dataset (must be downloaded separately)
```

---

## Dataset
The notebook uses the **Kaggle Credit Card Fraud Detection Dataset**:   [Download here](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)  

- **Rows:** 284,807 transactions  
- **Features:**  
  - `V1`–`V28`: PCA-transformed features for anonymity  
  - `Time`: Seconds elapsed since first transaction  
  - `Amount`: Transaction amount  
  - `Class`: Target variable (`1` = Fraud, `0` = Legitimate)  

Place `creditcard.csv` in the same folder as the notebook before running.

---

## Running the Notebook
1. Clone/download this repository.  
2. Download the dataset `creditcard.csv` from Kaggle and place it in the working directory.  
3. Open Jupyter Notebook:
   ```bash
   jupyter notebook DA_ASSIGNMENT_4.ipynb
   ```
4. Run all cells sequentially.  

---

## ⚙️ Requirements
Make sure you have the following Python libraries installed:
- numpy
- pandas
- matplotlib
- seaborn
- scikit-learn

You can install them using:
```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```
📖 *This assignment demonstrates how advanced sampling techniques like CBU and GMM can be applied to improve fraud detection models by handling severe class imbalance.*
---


