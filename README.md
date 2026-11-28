# Churn_Prediction_Project
Customer Churn Prediction: Findings and Recommendations

Overview

This summary reviews the customer churn prediction workflow and results across 1,896 e-commerce customer records (Churn balanced at 50.0% churned / 50.0% retained). It covers data exploration, preprocessing, classification modeling (Logistic Regression and Decision Tree Classifier with max_depth=4), model evaluation using Recall as the primary metric, and actionable business recommendations for retention.

Key Findings

Complaint Status Strongly Correlates with Churn: Customers with a recorded complaint (Complain = 1) exhibit a mean churn rate of ~70.36%, compared to ~37.48% for customers without complaints (Complain = 0).

Missingness Is Concentrated in Behavioral & Tenure Fields: Out of 1,896 rows and 0 duplicates, Churn has no missing values, while Tenure (125 missing), DaySinceLastOrder (99 missing), and OrderCount (63 missing) contain missing entries handled via median imputation.

Logistic Regression Slightly Leads on Recall and Accuracy: On the test set (n = 380), Logistic Regression achieved a Recall of ~0.8579 (163 true positives, 27 false negatives), Accuracy of ~0.8263, and Precision of ~0.8069, edging out the Decision Tree (max_depth=4), which achieved a Recall of ~0.8474 (161 true positives, 29 false negatives), Accuracy of ~0.8237, and Precision of ~0.8090. (Note: The notebook's Conclusion text currently attributes the Decision Tree metrics to the winning model despite the comparison table and evaluation outputs showing Logistic Regression with higher Recall and Accuracy.)

Both Models Generalize Steadily Without Overfitting: Train-minus-test accuracy differences are small and negative for both models (-0.0169 for Logistic Regression and -0.0117 for the Decision Tree), well within the < 0.02 noise/steady generalization range.

Recommendations

Reconcile Model Selection & Conclusion Metrics (High Priority): Update the Conclusion section to align with the evaluation outputs—highlighting Logistic Regression (~0.8579 Recall, ~0.8263 Accuracy, ~0.8069 Precision) as the primary model under a Recall-first criterion, while noting the Decision Tree as a close, interpretable alternative (~0.8474 Recall). Trade-off: Prioritizing high Recall catches more at-risk customers upfront but yields more false positives (39 for Logistic Regression; 38 for Decision Tree), so retention outreach should be cost-effective.

Prioritize Proactive Follow-Up After Customer Complaints (High Priority): Trigger targeted post-complaint outreach or service recovery workflows for customers with Complain = 1, given their ~70.4% churn rate. Affects: Customer support, retention marketing, and operations teams.

Investigate Missing Tenure & Order Recency Data and Test Additional Models (Medium / Future Consideration): Audit why Tenure, DaySinceLastOrder, and OrderCount have missing values (e.g., whether missing DaySinceLastOrder reflects zero prior orders or logging gaps), evaluate additional metrics such as F1-score or ROC-AUC, and explore tree depths or ensemble classifiers in future iterations.
