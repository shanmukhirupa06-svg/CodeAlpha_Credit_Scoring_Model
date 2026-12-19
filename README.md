Credit Scoring Model

Project Description

This project uses Machine Learning to predict the credit risk of customers. It classifies customers into two categories: Good Credit and Bad Credit.

Dataset

- Dataset Name: German Credit Dataset
- Source: UCI Machine Learning Repository
- Total Records: 1000
- Original Input Features: 20

Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

Machine Learning Algorithm

Logistic Regression was used for credit risk classification.

Data Preprocessing

- Checked and handled missing values using SimpleImputer.
- Converted categorical data into numerical form using OneHotEncoder.
- Scaled numerical data using StandardScaler.

Feature Engineering

Created a new feature called "credit_amount_per_month" using credit amount and credit duration to provide additional financial information to the model.

Model Training

- Training Data: 80%
- Testing Data: 20%
- Algorithm: Logistic Regression

Model Evaluation

- Original Model Accuracy: 70.5%
- Improved Model Accuracy: 71.5%
- Improved Model ROC-AUC Score: 0.7615
- Evaluation Metrics: Precision, Recall, F1-score and ROC-AUC.
- ROC Curve was generated to visualize model performance.


Output

The model predicts whether a customer's credit risk is Good Credit or Bad Credit.

Conclusion

This project demonstrates how Machine Learning can be used for credit risk classification using financial data, feature engineering and model evaluation techniques.
