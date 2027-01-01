Mini ML Pipeline with MLflow.

This project shows a small end-to-end machine learning workflow using the built-in scikit-learn breast cancer dataset. It loads the data into a pandas DataFrame, splits it into train and test sets, scales the features, trains a Logistic Regression model, and evaluates it with accuracy, precision, recall, and F1 score.

The results are strong, with test performance around 0.982 accuracy and about 0.986 for precision, recall, and F1, showing the model performs well on this dataset.

MLflow is used to log parameters, metrics, and the model artifact for each run. The model may be saved as an artifact even if it is not registered.

To run it, install the dependencies from the requirements file, open the notebook, run the cells in order, and then review the metrics and artifacts logged by MLflow.

Notes: the dataset comes from scikit-learn, so you don’t need to upload it. Avoid committing large outputs or generated files unless they’re really necessary.

## Model Performance

The Logistic Regression model was evaluated on the test dataset.

| Metric | Score |
|---|---|
| Accuracy | 98.2% |
| Precision | 98.6% |
| Recall | 98.6% |
| F1-Score | 98.6% |

## Project Screenshots

### Model Evaluation Results

![Model Evaluation Results](model_result.png.png)

### MLflow Experiment Tracking

![MLflow Experiment Tracking](mlflow_tracking.png.png)
