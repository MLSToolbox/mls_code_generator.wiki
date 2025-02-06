This page contains an example of using the editor to generate code for a pipeline to provide a solution for a prediction in one of the toy datasets that SciKit Learn provides. The selected dataset for this example is the [Diabetes dataset](https://www4.stat.ncsu.edu/~boos/var.select/diabetes.html)

# Dataset information
The dataset is composed of 442 samples and 11 columns. The first 10 columns provide information about the patient, and the final one shows the expected progression of the diabetes in one year. 

# The pipeline
<p align="center" width="100%">
   <img src="https://github.com/MLSToolbox/mls_pipeline_examples/blob/main/diabetes_prediction/media/0_main.png" alt="Main editor" width="100%">
</p>

The pipeline is composed of the following stages:
* `Data Collection`: gets the raw data from a file
* `Feature Engineering`: splits the columns into the features used to train and the truth or target values and performs some transformations on the data to facilitate the training
* `Model Training`: splits the intro train and test subsets and trains the model
* `Model Evaluation`:gives an accuracy metric for our model

The model file used in this pipeline and the generated code can be found on the [pipeline examples](https://github.com/MLSToolbox/mls_pipeline_examples/tree/main/diabetes_prediction) repository.

# The results

By tweaking some of the parameters, this pipeline can obtain an accuracy of almost 60% while maintaining a train percentage of 70% of the dataset.