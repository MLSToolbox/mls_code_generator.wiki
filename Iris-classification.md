This page contains an example of using the MLSToolbox Code Generator tool for graphically defining an ML pipeline and generating the corresponding Python code. The defined ML pipeline aims to train a model for predicting the species of iris flowers using the Random Forest Classifier. The selected dataset for this example is the [Iris dataset](https://github.com/Akurati-Kaustiki/MLOPS-Assignment-Group17/blob/main/data/iris.csv).

# Dataset information

The dataset is composed of 160 samples and 6 columns. The first variables describe flower characteristics (sepal lenght (cm), sepal width (cm), petal length (cm), petal width (cm)), while the two last variable represents the target code representing the species and the corresponding name.

# The pipeline

<image>

The pipeline is composed of the following stages:
* `Data Collection`: gets the iris data from the iris dataset
* `Feature Engineering`: 
* `Model Training`: splits the features data into features_train and features_test data and truth data into truth_train and truth_test data. Then, features_train and truth_train data are used to train the model and features_test, truth_test data and diabetes_model are provided as output to be used in the next stage.
* `Model Evaluation`: calculates the accuracy metric of the trained model.