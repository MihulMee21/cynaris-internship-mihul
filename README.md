# Week 2: Prediction model
Notebook: `02_no_show_model.ipynb` (builds on Week 1)
Logistic regression on specialty, age group and day of week. Cross-validated ROC-AUC 0.58, precision 19.6%, recall 58.9%.
Output: `no_show_risk_scores.csv`, a no-show probability for every appointment.
Limitation: weak signal (only 2,000 rows, no patient history), so use it for segments, not individual patients.
