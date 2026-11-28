# 🏥 Medical Appointment No-Show Prediction

A Data Mining and Machine Learning project focused on analyzing medical appointment attendance patterns and predicting whether patients will miss their scheduled appointments.

## 🎯 Project Objective
The main goal is to identify patterns associated with missed medical appointments and build a machine learning model to predict potential no-shows.

## 📊 Dataset
- **Dataset:** Medical Appointment No Shows
- **Original records:** 110,527
- **Records after cleaning:** 110,521
- **Target variable:** No-show (Yes/No)

## 🛠️ Tools & Technologies
- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn
- Jupyter Notebook

## 🔍 Project Workflow
1. Data loading and exploration
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature engineering
5. Categorical encoding
6. Handling class imbalance
7. Model training and evaluation
8. Feature importance analysis

## 🤖 Machine Learning Models
- Logistic Regression
- Decision Tree
- Random Forest

The final model was a Random Forest classifier implemented using a Scikit-learn Pipeline. A patient-level train/test split was applied to avoid patient overlap between training and testing data.

## 📈 Final Model Results
- Accuracy: 59%
- No-show Precision: 31%
- No-show Recall: 80%
- No-show F1-score: 44%

## 💡 Key Findings
- WaitingDays was the most influential feature, accounting for approximately 58.2% of the model's feature importance.
- Age was the second most influential feature (17.0%).
- SMS_received was the third most influential feature (7.4%).
- Longer waiting periods were associated with higher no-show rates.

## 📝 Conclusion
This project demonstrates an end-to-end data mining workflow, from data preprocessing and exploratory analysis to machine learning and model evaluation.

The final model showed promising recall for identifying potential no-show appointments, while its precision indicates opportunities for further improvement.

**Note:** Feature importance and observed relationships do not establish causation. The model is an educational baseline and is not intended for direct operational deployment.

---
**Project Type:** Data Mining | Machine Learning | Classification
