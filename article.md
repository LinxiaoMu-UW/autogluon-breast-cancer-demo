# AutoGluon for Rapid Medical Risk Prediction: A Breast Cancer Classification Case Study

## Introduction

AutoML tools are becoming increasingly useful for data scientists because they reduce the amount of manual work required to build a machine learning model. Instead of manually testing many algorithms, tuning hyperparameters, and comparing results one by one, AutoML frameworks can automate large parts of the modeling workflow. In this project, I explored AutoGluon, an open-source AutoML framework developed by Amazon, through a small but meaningful tabular classification case study.

The goal of this case study was to predict whether a breast tumor is malignant or benign using the Breast Cancer Wisconsin dataset. Although this is a standard educational dataset, it represents a realistic type of problem: using numerical diagnostic features to support a medical classification decision. This makes it useful not only for testing model performance, but also for discussing model transparency and production risks.

## What AutoGluon Does

AutoGluon follows a “fit and predict” philosophy. The user provides a tabular dataset and specifies the target column, and AutoGluon automatically trains and compares multiple machine learning models. In this project, I used `TabularPredictor`, which is designed for tabular classification and regression tasks.

The main advantage of AutoGluon is that it hides much of the repetitive modeling work. With only a few lines of code, it can train models such as random forests, gradient boosting models, neural networks, and ensemble models. It also provides a leaderboard, which makes it easy to see which models performed best, how long they took to train, and how they compare on the test set.

## Case Study: Breast Cancer Classification

The dataset used in this project was the Breast Cancer Wisconsin dataset from scikit-learn. It contains 569 observations and 30 numerical diagnostic features. The target variable has two classes: malignant and benign. I split the data into a training set and a test set using stratified sampling, so the class balance was preserved in both sets.

I trained AutoGluon using the `medium_quality` preset with accuracy as the evaluation metric. This preset was suitable for this assignment because it allowed AutoGluon to test several models within a reasonable amount of time. After training, I used the leaderboard to inspect the models AutoGluon produced.

The leaderboard showed that several models achieved very high test accuracy. Models such as LightGBM, XGBoost, random forests, neural networks, and an ensemble model were compared automatically. This was one of the clearest strengths of AutoGluon: it gave me a strong benchmark without requiring me to manually write separate pipelines for each algorithm.

## Model Evaluation and Explainability

Accuracy alone is not enough for this type of problem. In a medical context, the type of error matters. A false negative case, where a malignant tumor is predicted as benign, could be much more serious than other errors. For this reason, I also generated a confusion matrix.

The confusion matrix showed that the model correctly classified most observations, with only a small number of mistakes. In my result, the model correctly predicted 40 malignant cases and 72 benign cases, while only 2 malignant cases were predicted as benign. This suggests strong predictive performance, but it also shows why looking beyond accuracy is important.

I also used AutoGluon’s feature importance function. The most important features included variables such as worst texture, worst concave points, mean texture, worst area, worst radius, and worst perimeter. This feature importance result provides a basic explainability layer. It helps the user understand which diagnostic variables were most influential for the model’s predictions.

However, this is still not the same as fully explaining the internal logic of the model. AutoGluon may use complex models and ensembles, which makes the final prediction process harder to interpret than a simple decision tree or logistic regression model.

## Comparison with scikit-learn Pipelines

Compared with a traditional scikit-learn pipeline, AutoGluon is much faster for prototyping. In scikit-learn, I would normally need to choose a model, preprocess the data, build a pipeline, tune hyperparameters, evaluate performance, and then repeat this process for multiple algorithms. AutoGluon automates much of this process.

However, scikit-learn gives the user more direct control. When using scikit-learn, it is easier to decide exactly how preprocessing is done, which algorithm is used, what parameters are tested, and how the final model is structured. AutoGluon is more convenient, but it also feels more like a black box.

This means the choice depends on the task. If the goal is quick experimentation or building a strong baseline, AutoGluon is very useful. If the goal is a highly controlled, explainable, and regulated production model, a manual pipeline may still be better.

## Critical Reflection: Would I Use AutoGluon in Production?

I would recommend AutoGluon for rapid prototyping, benchmarking, and early-stage model development. It is especially useful when the user wants to quickly test whether a dataset has predictive value. The leaderboard and automatic model comparison make the workflow efficient and practical.

However, I would not use AutoGluon as a fully automatic production solution without further checks. In sensitive fields such as healthcare, a high accuracy score is not enough. The model would need external validation, explainability analysis, bias testing, monitoring for data drift, and careful review by domain experts.

In production, AutoGluon could be used as a starting point rather than the final answer. It can help identify strong candidate models, but the final system should still be carefully evaluated and documented.

## Conclusion

This project showed that AutoGluon can build a strong tabular classification model with very little manual code. It trained and compared multiple models, produced a useful leaderboard, and allowed basic interpretation through feature importance. For this breast cancer classification task, AutoGluon performed very well.

At the same time, the experiment also showed the limits of AutoML. Automation improves speed, but it does not remove the need for human judgment. In real-world machine learning, especially in medical or high-risk settings, performance must be balanced with transparency, reliability, and responsibility.