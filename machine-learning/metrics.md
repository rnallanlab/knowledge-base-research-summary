## Model & Use cases Examples
---
1. Binary Classification
Customer Churn Prediction: Predicting if a customer will leave (churn) or stay. Binary classification is ideal because the outcome is yes/no.
Email Spam Detection: Classifying emails as spam or not spam. The model is relevant as the task is to distinguish between two categories.

2. Multiclass Classification
Handwritten Digit Recognition: Identifying digits (0–9) from images. Multiclass classification is needed since there are more than two possible classes.
Disease Diagnosis: Predicting which disease (from several possible diseases) a patient has based on symptoms. Multiple categories require multiclass classification.

3. Regression
House Price Prediction: Estimating the price of a house based on features like size, location, etc. Regression is used because the output is a continuous value.
Stock Price Forecasting: Predicting the future price of a stock. The model is relevant as it predicts a numeric value.

4. Clustering
Customer Segmentation: Grouping customers by purchasing behavior for targeted marketing. Clustering is relevant as it finds natural groupings without labels.
Image Segmentation: Dividing an image into regions with similar characteristics. Clustering helps identify similar pixel groups.

5. Ranking / Information Retrieval
Search Engine Results: Ranking web pages by relevance to a query. Ranking models are essential for ordering results by importance.
Product Recommendation: Ordering products for a user based on predicted interest. Ranking ensures the most relevant items appear first.

6. Time Series Forecasting
Energy Demand Forecasting: Predicting future electricity usage. Time series models are relevant due to temporal dependencies.
Weather Prediction: Forecasting temperature or rainfall for upcoming days. The model is suitable as it handles sequential, time-based data.

7. Anomaly Detection
Fraud Detection: Identifying unusual transactions in banking. Anomaly detection is relevant as fraud is rare and different from normal behavior.
Network Intrusion Detection: Spotting abnormal activity in network traffic. The model is ideal for finding rare, suspicious events.

--- 
## Model Types & Metrics 

1. Binary Classification
Metrics: Accuracy, Precision, Recall, F1 Score, ROC AUC, PR AUC, Log Loss, Confusion Matrix, Specificity, MCC

2. Multiclass Classification
Metrics: Accuracy, Precision (macro/micro/weighted), Recall (macro/micro/weighted), F1 Score (macro/micro/weighted), Confusion Matrix, Log Loss, Cohen’s Kappa

3. Regression
Metrics: Mean Absolute Error (MAE), Mean Squared Error (MSE), Root Mean Squared Error (RMSE), R² Score (Coefficient of Determination), Mean Absolute Percentage Error (MAPE), Explained Variance

4. Clustering
Metrics: Silhouette Score, Davies-Bouldin Index, Calinski-Harabasz Index, Adjusted Rand Index, Normalized Mutual Information

5. Ranking / Information Retrieval
Metrics: Mean Average Precision (MAP), Mean Reciprocal Rank (MRR), Normalized Discounted Cumulative Gain (NDCG), Precision@k, Recall@k

6. Time Series Forecasting
Metrics: MAE, MSE, RMSE, MAPE, Symmetric Mean Absolute Percentage Error (sMAPE), Mean Absolute Scaled Error (MASE)

7. Anomaly Detection
Metrics: Precision, Recall, F1 Score, ROC AUC, PR AUC, False Positive Rate, True Positive Rate


# Most common metrics in binary classification (like churn prediction):

- Accuracy: Proportion of correct predictions (both churned and not churned) out of all predictions. Useful when classes are balanced, but can be misleading with imbalanced data.

- Precision: Proportion of predicted churned customers that are actually churned. High precision means fewer false positives.

- Recall (Sensitivity): Proportion of actual churned customers that were correctly identified. High recall means fewer false negatives.

- F1 Score: Harmonic mean of precision and recall. Useful when you want a balance between precision and recall, especially with imbalanced classes.

- ROC AUC (Area Under the Receiver Operating Characteristic Curve): Measures the model’s ability to distinguish between classes across all thresholds. Higher AUC means better separability.

- PR AUC (Area Under the Precision-Recall Curve): Focuses on the performance with respect to the positive class (churned). More informative than ROC AUC with imbalanced data.

- Log Loss (Cross-Entropy Loss): Measures the uncertainty of predictions. Lower log loss means better calibrated probabilities.

- Confusion Matrix: Table showing counts of true positives, false positives, true negatives, and false negatives. Helps visualize model performance.

- Specificity (True Negative Rate): Proportion of actual non-churned customers correctly identified. Important when false positives are costly.

- Matthews Correlation Coefficient (MCC): Balanced measure that takes into account all four confusion matrix categories. Useful for imbalanced datasets.

# How to use the captured Eval metrics
Model Comparison: Compare metrics from different model runs (e.g., with different algorithms, hyperparameters, or data splits) to select the best-performing model.

Monitoring: Track model performance over time to detect performance degradation (model drift) when retraining with new data.

Reporting: Include metrics in reports or dashboards for stakeholders to communicate model quality and business impact.

Automation: Use metrics in automated pipelines (CI/CD for ML) to trigger actions, such as promoting a model to production only if it meets certain thresholds.

Auditing: Keep a record of model performance for compliance, reproducibility, and future reference.

# Interpreting metrics
Interpretation:

- ROC AUC (0.6926):
This means your model can distinguish between churned and non-churned customers about 69% of the time. A value of 0.5 is random guessing, while 1.0 is perfect. So, your model is better than random, but there is room for improvement.

- Average Precision (PR AUC) (0.5494):
This measures how well your model identifies actual churners, especially important if churners are rare. A value above 0.5 is better than random, but not very high, suggesting the model may miss some churners or produce some false positives.