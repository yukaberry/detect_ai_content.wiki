Baseline Model Report: AI vs. Human Classification on df_ai_human Dataset

Introduction

This report summarizes our initial model experiments on the df_ai_human dataset. The dataset includes texts labeled as either human-generated or AI-generated, and our goal was to develop models that can accurately classify text as either AI or human. We experimented with four models to establish baseline performance: Multinomial Naive Bayes, Support Vector Machine (SVM), XGBoost, and Random Forest.

Each model’s performance was assessed using metrics such as accuracy, precision, recall, F1-score, and a confusion matrix, which highlights how well each model distinguishes between human and AI-generated text.

Models and Findings

Model 1: Multinomial Naive Bayes with TF-IDF

	•	Description: Multinomial Naive Bayes is a probabilistic model often used for text classification tasks. Here, we combined it with TF-IDF (Term Frequency-Inverse Document Frequency) vectorization, a technique that converts text into numerical form by weighting words based on their importance.
	•	Metrics:
	•	Accuracy: 0.95
	•	Precision: 0.93 (Human), 0.98 (AI)
	•	Recall: 0.99 (Human), 0.88 (AI)
	•	F1-Score: 0.96 (Human), 0.93 (AI)
	•	Confusion Matrix:
	•	Predicted Human: 60,484 (True Negative), 628 (False Positive)
	•	Predicted AI: 4,314 (False Negative), 32,021 (True Positive)
	•	Findings: Multinomial Naive Bayes achieved strong performance with a high F1-score and precision for both classes, showing it handles this type of classification well. However, it had a slightly lower recall for the AI class, indicating some misclassifications of AI text as human.

Model 2: Support Vector Machine (SVM) with TF-IDF

	•	Description: SVM is a robust classifier that aims to find the optimal hyperplane to separate classes. It works well for high-dimensional data, such as text transformed with TF-IDF.
	•	Metrics:
	•	Accuracy: 0.99
	•	Precision: 0.99 (both classes)
	•	Recall: 1.00 (Human), 0.99 (AI)
	•	F1-Score: 0.99 (both classes)
	•	Confusion Matrix:
	•	Predicted Human: 6,116 (True Negative), 26 (False Positive)
	•	Predicted AI: 36 (False Negative), 3,601 (True Positive)
	•	Findings: SVM achieved near-perfect metrics, with high precision, recall, and F1-scores across the board. This performance suggests that SVM is effective at distinguishing between AI and human text with minimal misclassification, although it required sampling due to the large dataset size.

Model 3: XGBoost for Gradient Boosting with TF-IDF

	•	Description: XGBoost is an optimized gradient-boosting algorithm that excels at handling large datasets. It builds an ensemble of decision trees, which allows it to capture complex patterns.
	•	Metrics:
	•	Accuracy: 0.95
	•	Precision: 0.94 (Human), 0.96 (AI)
	•	Recall: 0.98 (Human), 0.90 (AI)
	•	F1-Score: 0.96 (Human), 0.93 (AI)
	•	Confusion Matrix:
	•	Predicted Human: 59,907 (True Negative), 1,205 (False Positive)
	•	Predicted AI: 3,548 (False Negative), 32,871 (True Positive)
	•	Findings: XGBoost showed solid performance with high precision and recall. The model correctly classified the majority of texts but was slightly less accurate than SVM. The small reduction in recall for the AI class suggests that XGBoost might need further tuning for the best results.

Model 4: Random Forest with TF-IDF

	•	Description: Random Forest is an ensemble of decision trees that improves classification accuracy by averaging predictions. It’s highly effective at handling various feature types and reducing overfitting.
	•	Metrics:
	•	Accuracy: 0.95
	•	Precision: 0.94 (Human), 0.96 (AI)
	•	Recall: 0.98 (Human), 0.90 (AI)
	•	F1-Score: 0.96 (Human), 0.93 (AI)
	•	Confusion Matrix:
	•	Predicted Human: 59,907 (True Negative), 1,205 (False Positive)
	•	Predicted AI: 3,548 (False Negative), 32,871 (True Positive)
	•	Findings: Random Forest performed similarly to XGBoost, with strong metrics across precision, recall, and F1-score. While slightly less accurate than SVM, Random Forest’s performance was still competitive, showing its robustness for this task.

Conclusions

	1.	Best Performance: The SVM model outperformed the other models in terms of accuracy, precision, recall, and F1-score, making it the best choice for this dataset.
	2.	Alternative Models: XGBoost and Random Forest also demonstrated strong performance, providing viable alternatives for ensemble methods that handle complex patterns well.
	3.	Multinomial Naive Bayes: While effective and computationally efficient, Multinomial Naive Bayes had lower recall for the AI class, indicating it may miss some AI-generated texts.
	4.	Recommendations: Given the findings, SVM appears to be the top choice for this classification task if computational resources allow. For a balanced trade-off between accuracy and computational cost, XGBoost or Random Forest can serve as robust alternatives.

This baseline provides a strong foundation for further tuning and model selection as we continue to refine the AI text classification system.