Step 1: Collect Data X = features (inputs) y = target (continuous value you want to predict) Example: diabetes_prediction_dataset

Step 2: Split Data Divided data into: Training set (to train the model) testing set (to check performance)

step 3: from sklearn.svm import SVC

Step 4: Train the Model Teach the Model using training data: model.fit(X_train, y_train)

Step 5: Make Predictions Use the trained model to predict new values: y_pred = model.predict(X_test)

Step 6: conf_mat=metrics.confusion_matrix(y_test,svc_prediction)Accuracy_score=metrics.accuracy_score(y_test,svc_prediction)

step 7: Accuracy in Percentage : 94 %
