 Phone Addiction Level Prediction (ML Project)
================================================

 Overview
-----------

This project predicts a user's **phone addiction level (Low / Medium / High)** using Machine Learning based on behavioral and usage patterns.

The entire implementation is done in a single **Google Colab notebook**, covering:

*   Data analysis
    
*   Preprocessing
    
*   Model training
    
*   Evaluation
    
*   Prediction
    

 Objective
------------

To build a classification model that can identify phone addiction levels using:

*   Screen time
    
*   App usage
    
*   Sleep patterns
    
*   User behavior metrics
    

 Team Contributions
---------------------

| Member     | Role            | Work Done                                    |
|------------|-----------------|----------------------------------------------|
| Gowri Nandana | EDA             | Data analysis, visualization, insights       |
| Timmasarthi Neha | Preprocessing   | Data cleaning, feature engineering           |
| Henna H Kabeer | Modeling        | Model training & evaluation                   |
| Swathy V V | Integration     | Final pipeline & predictions                  |

 Project Files
----------------
```
  phone-addiction-ml/
  │
  ├── Phone_Addiction_Prediction.ipynb
  └── README.md
```

 Dataset
----------

*   Source: Kaggle / Survey dataset
    
*   Key features:
    
    *   Daily screen time
        
    *   Number of unlocks
        
    *   App usage categories
        
    *   Sleep duration
        
    *   Notifications
        
*   Target:
    
    *   Addiction Level (Low / Medium / High)
        

 Workflow in Notebook
-----------------------

The notebook is divided into the following sections:

### 1\. Exploratory Data Analysis

*   Missing value check
    
*   Distribution plots
    
*   Correlation analysis
    
*   Class balance check
    

### 2\. Data Preprocessing

*   Handling missing values
    
*   Encoding categorical features
    
*   Feature scaling
    
*   Feature engineering
    

### 3\. Model Training

*   Logistic Regression
    
*   Random Forest
    

### 4\. Evaluation

*   Accuracy
    
*   Precision
    
*   Recall
    
*   F1-score
    
*   Confusion matrix
    

### 5\. Prediction

*   Testing model on sample inputs
    

 Results
----------

Model    | Logistic Regression   | Random Forest
Accuracy | 0.53%                 | 0.588%

 Best Model: **Random Forest**

 How to Run
-------------

### Option 1 (Recommended)

1.  Open the notebook in **Google Colab**
    
2.  Run all cells step by step
    

### Option 2 (Local Jupyter)
```
 pip install -r requirements.txt
 jupyter notebook
```

 Key Insights
---------------

*   Increased screen time leads to higher addiction levels
    
*   Social media usage strongly influences addiction
    
*   Sleep duration negatively correlates with addiction
    

 Conclusion
-------------

This project demonstrates how Machine Learning can be used to analyze behavioral data and predict phone addiction levels effectively.

 Future Work
--------------

*   Deploy as a web application
    
*   Use larger datasets
    
*   Try advanced models (XGBoost, Neural Networks)
