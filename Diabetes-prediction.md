This page contains an example of using the MLSToolbox Code Generator tool for graphically defining an ML pipeline and generating the corresponding Python code. The defined ML pipeline aims to train a model for diabetes prediction using the SVM-supervised machine learning algorithm from the scikit-learn library. The selected dataset for this example is the [Diabetes dataset](https://www4.stat.ncsu.edu/~boos/var.select/diabetes.html).

# Dataset information
The dataset is composed of 442 samples and 11 columns. The first variables describe patient characteristics (age, sex, body mass index, average blood pressure, and six blood serum measurements), while the last variable represents the expected progression of diabetes over one year. 

# The pipeline
<p align="center" width="100%">
   <img src="https://github.com/MLSToolbox/mls_pipeline_examples/blob/main/diabetes_prediction/media/0_main.png" alt="Main editor" width="100%">
</p>

The pipeline is composed of the following stages:
* `Data Collection`: gets the diabetes data from the diabetes dataset
* `Feature Engineering`: splits the columns into the features used to train and the truth or target values. Data cleaning is not required.
* `Model Training`: splits the features data into features_train and features_test data and truth data into truth_train and truth_test data. Then, features_train and truth_train data are used to train the model and features_test, truth_test data and diabetes_model are provided as output to be used in the next stage.
* `Model Evaluation`: calculates the accuracy metric of the diabetes_model, making predictions using the features_test, truth_test and the diabetes_model.

All the information required to reproduce the diabetes example and the generated code of the ML pipeline can be found on the [pipeline examples](https://github.com/MLSToolbox/mls_pipeline_examples/tree/main/diabetes_prediction) repository.

# Demo
This video shows how to use the MLSToolbox Pipeline Code generator to define a pipeline and generate the code to generate the model. More details about the example used in this video are available at [mls_code_generator Wiki](https://github.com/MLSToolbox/mls_code_generator/wiki/Diabetes-prediction).

https://github.com/user-attachments/assets/5c783523-529b-4cee-a7e6-7fc400e53633